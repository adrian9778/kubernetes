[上一篇](../sourceReader/21-设备插件与网络边界.md) · [总目录](../sourceReader/README.md) · [返回专题索引](../sourceReader/README.md#专题topics)

# kubelet 同步循环与 PLEG

> **层级**：跨篇机制纵深专题——把 kubelet 的**主循环（syncLoop）、per-Pod 串行 worker（podWorkers）、PLEG 容器状态探测**讲透：三源 PodConfig 合并、syncLoop 事件分派、per-Pod 串行化、PLEG Relist 生成容器事件。
>
> **代码基准**：`4df86306ddd3eec19d82d8a2fbf6e36d95a17f41`（2026-12-24），Go 1.27.5。所有「符号+偏移」均在该基准上复核。（2026-12-24 刷新：全库 2755 锚点在 HEAD `4df86306ddd3eec19d82d8a2fbf6e36d95a17f41` 复核，✗0/?0；旧基准 `b58559745824becd5d88c9aeda9a45c8e4b9d674` 2026-12-15）
>
> **锚点记法**：函数内偏移以函数声明行为 **+0**，如 `kl.syncLoop+0`。
>
> **事实红线**：生产实测与代码推断分开标注；未实测项标 `[待运行验证]`。
>
> **与主线篇的关系**：[09-kubelet同步循环](../sourceReader/09-kubelet同步循环.md) §3 是浓缩版；本专题纵向展开 syncLoop→podWorkers→PLEG 的并发与事件语义。

---

## 0. 结论速览

### 0.1 kubelet 的唯一收敛链路

所有 Pod 状态推进都经一条链路：
```text
三源 PodConfig → syncLoop（select）→ podWorkers（每 Pod 串行）→ SyncPod → CRI/卷/探针
```

### 0.2 关键结论

1. **三源合并**：期望 Pod 来自 apiserver、静态 Pod 文件、HTTP manifest 三源，`PodConfig` 归并成统一 `PodUpdate` 流。
2. **没有独立分发循环**：全仓库无 `dispatchWork`——对 Pod 的「分派」由 `podWorkers.UpdatePod` 承担（写 status + 唤醒/创建 worker）。
3. **per-Pod 串行**：每个 Pod 一个 worker goroutine（`podWorkerLoop`），同一 Pod 的同步**串行**，不同 Pod 并行。
4. **PLEG 是状态探测器**：`GenericPLEG` 周期 Relist 容器现状，比对生成 `PodLifecycleEvent`，驱动 kubelet 对容器级变化做反应（即使 apiserver 没推事件）。
5. **worker 背压 + 抖动**：per-Pod workQueue 用 `wait.Jitter` 加随机抖动，避免同步风暴。

---

## 1. 生产视角：kubelet 对外行为

### 1.1 可见结果

Pod 的 `status.phase`/`containerStatuses` 被逐步推进到期望；异常容器按 restartPolicy 重启；静态 Pod 镜像为 apiserver Pod；节点 `Ready` 反映 runtime 健康。

### 1.2 可观测信号

- 容器状态与重启计数变化。
- 事件：`Pulling`/`Pulled`/`Failed`/`Started`/`Killing`。
- PLEG 相关：`PLEG is not healthy`（Relist 超时/卡死时节点 NotReady）。

---

## 2. 开发视角：三源合并（PodConfig）

### 2.1 三个独立源

| 源 | 说明 |
|---|---|
| **apiserver** | `spec.nodeName=<本节点>` 的 Pod（watch） |
| **静态 Pod 文件** | fsnotify 监听 manifest 目录 |
| **HTTP manifest** | 周期拉取 URL |

### 2.2 PodConfig 多路复用

`PodConfig.Channel`/`Updates`（config）：各源往自己 channel 写，`podStorage.Merge` 按 source 归并成一份期望集合，产出统一 `<-chan PodUpdate` 给 syncLoop。

**关键抽象：** 三源产出同构的 ADD/UPDATE/REMOVE/RECONCILE，syncLoop 不关心来源；每个 Pod 打 `ConfigSourceAnnotationKey` 区分静态/动态。

---

## 3. 开发视角：主循环（syncLoop）

### 3.1 `Run` → `syncLoop`（kubelet.go `kl.Run+0` → `kl.syncLoop+0`）

`Run` 启动全部内部组件（runtime、pleg、podWorkers、statusManager、volumeManager），最后进 `syncLoop`。`syncLoop` 是 for+select 循环，消费 `PodConfig.Updates()`；每轮先查 `runtimeState.runtimeErrors()`，runtime 报错则指数退避跳过本轮同步。

### 3.2 `syncLoopIteration`——事件分派（kubelet.go `kl.syncLoopIteration+0`）

```text
syncLoopIteration(ctx, configCh, syncCh, housekeepingCh, plegCh, ...)
├── select configCh（期望 Pod 变化）：
│   ├── ADD      → HandlePodAdditions
│   ├── UPDATE   → HandlePodUpdates
│   ├── REMOVE   → HandlePodRemoves
│   ├── RECONCILE→ HandlePodReconcile
│   └── DELETE   → HandlePodUpdates（因优雅删除，DELETE 视同 UPDATE）
├── select plegCh（PLEG 容器事件）→ isSyncPodWorthy 过滤 → HandlePodSyncs；
│   └── 事件为 ContainerDied 时额外 cleanUpContainersInPod
├── select syncCh（周期 resync）→ getPodsToSync → HandlePodSyncs
├── select liveness/readiness/startupManager.Updates() → handleProbeSync（探针失败/就绪/启动）
├── select containerManager.Updates()（设备等）→ HandlePodSyncs
├── select volumeSyncCh（卷状态就绪，新增）→ drainVolumePodSyncs → HandlePodSyncs
└── select housekeepingCh → HandlePodCleanups（清理孤儿容器/镜像，sources 未就绪则跳过）
```

**两种事件源：** 期望变化（configCh，来自 apiserver/静态文件）+ 容器实际变化（plegCh，来自 PLEG 探测）——后者是 kubelet 主动发现容器挂掉的关键。其余 channel（探针、containerManager、volumeSyncCh）是把「非 config 的同步诉求」统一汇到 `HandlePodSyncs`。

---

## 4. 开发视角：per-Pod 串行 worker（podWorkers）

### 4.1 `UpdatePod`——分派入口（pod_workers.go `p.UpdatePod+0`）

`syncLoopIteration` 经 `SyncHandler` 最终调 `podWorkers.UpdatePod`：
```text
UpdatePod(ctx, options)
├── 写/合并 podSyncStatuses（记录最新期望）
├── 取分配态：allocationManager.GetAllocatedPod → 写回 pendingUpdate.Pod 与 .AllocatedGeneration
├── 该 Pod 已有 worker → 唤醒（向 podUpdates channel 投递）
└── 无 worker → 创建 goroutine 跑 podWorkerLoop
```

### 4.2 `podWorkerLoop`——每 Pod 串行（pod_workers.go `p.podWorkerLoop+0`）

每个 Pod 一个 goroutine 跑 `podWorkerLoop`，签名含一个空复合字面量类型的 channel：
`func (p *podWorkers) podWorkerLoop(parentCtx context.Context, podUID types.UID, podUpdates <-chan struct{})`
```text
podWorkerLoop(parentCtx, podUID, podUpdates)
├── for range podUpdates（串行处理该 Pod 的同步请求）:
│   ├── startPodSync 取出 pendingUpdate（无则 continue）
│   ├── 按 update.WorkType 分派：
│   │   ├── TerminatedPod  → podSyncer.SyncTerminatedPod
│   │   ├── TerminatingPod → SyncTerminatingPod / SyncTerminatingRuntimePod
│   │   └── 默认（Sync）   → relistSuspender.SuspendRelist → podSyncer.SyncPod（= Kubelet.SyncPod）
│   ├── 同步返回后 ResumeRelist（先于 lastSyncTime 更新）→ 决定是否补一次 Relist
│   └── completeWork 决定是否 requeue（处理期间又来新更新）
```

**串行语义：** 同一 Pod 任意时刻只有一个同步在跑——避免并发同步同一 Pod 导致卷/容器状态竞争。不同 Pod 各自 goroutine，互不阻塞。

### 4.3 `SyncPod` / `SyncTerminatedPod`——真正同步（kubelet.go `kl.SyncPod+0` / `kl.SyncTerminatedPod+0`）

`SyncPod` 是 kubelet 的核心：计算 Pod 与容器现状的差集，创建/重启/杀死容器，挂载卷，跑探针（详见 [kubelet-CRI运行时](../sourceReader/10-kubelet-CRI运行时.md)、[kubelet探针机制](kubelet探针机制.md)）。当前基线两处要点：

- `SyncPod` 接收 `allocatedGeneration`，用它设置/清除 `PodResizeInProgressCondition`，并把 `AllocatedGeneration` 透传到运行时（Pod 原地 resize 的代际对齐）。
- `SyncTerminatedPod` 在卷路径清理后，额外从 `kl.actuatedState` 反注册该 Pod 的卷（`GetPodVolumes`/`RemovePodVolume`），再通知 secret/configmap manager。

### 4.4 workQueue 背压（带 jitter）

per-Pod workQueue 的重入队带随机抖动：
- 正常 resync：`wait.Jitter(p.resyncInterval, ...)`（pod_workers.go `p.completeWork+4`）。
- 瞬时网络错误退避：`wait.Jitter(backOffOnTransientErrorPeriod, ...)`（`p.completeWork+7`）。
- 失败/启动前退避：`wait.Jitter(p.backOffPeriod, ...)`（pod_workers.go `p.allowPodStart+12`）。
- **目的：** 避免大量 Pod 同步风暴打爆 runtime/apiserver。

---

### 4.5 podWorker 终止状态机（`podSyncStatus` 的 Is* 谓词，补缺口）

每个 Pod 的终止不是单次操作，而是 `podSyncStatus`（`pod_workers.go` `type podSyncStatus+0`）上的一串时间戳/标志位驱动的状态机。判定全部走 `Is*` 谓词（`pod_workers.go:447~454`）：

| 谓词 | 判据 | 含义 |
|---|---|---|
| `IsStarted()` | `!startedAt.IsZero()` | 该 Pod 的 worker 已开始跑过 |
| `IsWorking()` | `s.working` | 正在执行一轮 SyncPod |
| `IsTerminationRequested()` | `!terminatingAt.IsZero()` | 收到终止请求（还没真正开始终止） |
| `IsTerminationStarted()` | `startedTerminating` | 已进入终止流程（开始杀容器） |
| `IsTerminated()` | `!terminatedAt.IsZero()` | 终止完成（容器已退出） |
| `IsFinished()` | `s.finished` | worker 可回收 |
| `IsEvicted()` / `IsDeleted()` | `s.evicted` / `s.deleted` | 驱逐 / 被 API 删除 |

**几个关键复合判据**（`pod_workers.go` 内）：
- 「已彻底结束」= `IsEvicted() || (IsDeleted() && IsTerminated())`——驱逐直接算结束；API 删除则要等真正终止。
- 「可以开始下一轮同步」类判定会先看 `IsTerminated()` 短路。
- 终止流程是**分阶段**的：`IsTerminationRequested` → `IsTerminationStarted` → `IsTerminated`，中间态允许 `SyncTerminatingPod` 介入（杀容器、跑 preStop），最后才 `SyncTerminatedPod` 收尾。

**为什么必须保持分阶段**：容器终止要跑 preStop hook + 优雅宽限期，不能一步到位；状态机把「请求终止」与「终止完成」分开，才能在这两态之间插入清理逻辑而不重复杀。

## 5. 开发视角：PLEG（容器状态探测）

### 5.1 两种 PLEG

| 类型 | 实现 | 触发方式 |
|---|---|---|
| **GenericPLEG** | generic.go `NewGenericPLEG+0` | 周期 Relist（默认 1s） |
| **EventedPLEG** | evented.go `NewEventedPLEG+0` | 监听 CRI 容器事件（低延迟，feature gate） |

### 5.2 `GenericPLEG.Relist`——周期探测（generic.go `g.Relist+0`）

```text
Relist(ctx)                                    g.Relist+0
├── podList = g.runtime.GetPods(ctx, true)     g.Relist+17（列全部容器现状）
├── g.podRecords.setCurrent(pods)
├── for pid ∈ podRecords:
│    └── reconcilePodRecord(ctx, pid)          （g.reconcilePodRecord+0）
│          ├── oldPod vs currentPod 比对
│          └── 容器状态变化 → 生成 PodLifecycleEvent（Started/Died/...）→ eventChannel
└── g.cache.UpdateTime(timestamp)              更新缓存时间戳
```

**PLEG 的意义：** 即使 apiserver 没推任何事件（如容器 OOMKilled、节点网络分区），PLEG 周期 Relist 也能发现容器实际状态变化，触发 kubelet 重新 SyncPod。这是 kubelet **自愈**的基础。

### 5.3 PLEG 健康与节点 NotReady

`plegCh` 长时间无事件（Relist 卡住，如 runtime 不响应）→ kubelet 判 `PLEG is not healthy` → 节点 `Ready` 条件转 False → Pod 被驱逐。这是 runtime 故障的典型表现。

---

### 5.4 housekeeping——孤儿容器/镜像 GC 的周期（补缺口）

housekeeping 不是 syncLoop 的一部分，而是 `pkg/kubelet/kubelet.go#(*Kubelet).StartGarbageCollection+0`（定义行 :1877）起的**独立周期线程**：

| 线程 | 周期 | 动作 |
|---|---|---|
| container GC | `ContainerGCPeriod` | `kl.containerGC.GarbageCollect` 清死去容器；失败发 `ContainerGCFailed` Warning 事件 |
| security profile 收集 | `ImageGCPeriod` | `kl.collectSecurityProfiles`（seccomp profile 等，`securityProfileGCManager` 非空才起） |
| image GC | `ImageGCPeriod` | 按磁盘水位清理未使用镜像（见 [kubelet-image-pull背压](kubelet-image-pull背压.md) §5） |
| eviction manager | `evictionMonitoringPeriod` | `kl.evictionManager.Start` 观测节点资源压力（`pkg/kubelet/kubelet.go#(*Kubelet).initializeRuntimeDependentModules+26`，定义行 :1991） |

**两个边界行为（`pkg/kubelet/kubelet.go#(*Kubelet).StartGarbageCollection+25`，定义行 :1877）：**
- `ImageGCHighThresholdPercent == 100` 且 `ImageMaximumGCAge == 0` → **stub 掉 image GC manager**（注释：显式禁用 image GC）。
- container GC 失败只在第一次和「失败后首次成功」时打日志（`loggedContainerGCFailure` 标志），避免每 2s 刷屏——成功后降级到 `V(4)`，失败恢复才升到 `V(1)`。

**与 PLEG 的关系**：PLEG 负责「发现容器状态变了」（产 event），housekeeping/GC 负责「清理已退出的残留」（孤儿容器、悬空镜像层）——两者独立周期，互不触发。

## 6. 全链路时序（容器挂掉的自愈）

```text
容器 OOMKilled（apiserver 不知道）
└── GenericPLEG.Relist (generic.go g.Relist+0) 周期探测
     └── reconcilePodRecord (g.reconcilePodRecord+0) 发现容器 Died → PodLifecycleEvent → plegCh
          └── syncLoopIteration (kubelet.go kl.syncLoopIteration+0) 收 plegCh → HandlePodSyncs
               └── podWorkers.UpdatePod (pod_workers.go p.UpdatePod+0) 唤醒 worker
                    └── podWorkerLoop (pod_workers.go p.podWorkerLoop+0) 串行取 work
                         └── Kubelet.SyncPod (kubelet.go kl.SyncPod+0)
                              └── 按 restartPolicy 重启容器 → 上报 status
```

---

## 7. 验证与边界

### 7.1 代码回核

本专题所有「符号+偏移」均在 HEAD `b58559745824becd5d88c9aeda9a45c8e4b9d674` 上复核（读者用 `offset` 子命令取实时行号）：
- `kl.Run+0`、`kl.syncLoop+0`、`kl.syncLoopIteration+0`、`kl.SyncPod+0`、`kl.SyncTerminatedPod+0`（均 kubelet.go）
- `p.UpdatePod+0`、`p.podWorkerLoop+0`、`p.completeWork+0`、`p.allowPodStart+0`（均 pod_workers.go，签名 `podWorkerLoop` 含 `podUpdates <-chan struct{}`）
- `g.Relist+0`、`g.Relist+17`（GetPods）、`g.reconcilePodRecord+0`、`NewGenericPLEG+0`（均 generic.go）
- `NewEventedPLEG+0`（evented.go）

**本次基准漂移（`782c049`→`b58559745824becd5d88c9aeda9a45c8e4b9d674`）核对结论：**
- `syncLoopIteration` 新增 `volumeSyncCh` 分支（卷状态就绪触发 `HandlePodSyncs`），已补入 §3.2；并订正 DELETE 实际走 `HandlePodUpdates`（非 Removes）。
- `podWorkerLoop` 分派按 `WorkType` 走 Sync/Terminating/Terminated 三态，`UpdatePod` 现取分配态 `GetAllocatedPod` 并透传 `AllocatedGeneration`；`SyncPod`/`SyncTerminatedPod` 相应变化见 §4.3。已补入 §4。
- `status_manager.go` 漂移集中在 Pod resize condition 的 `ObservedGeneration` 语义与 `DynamicNodeLocalEphemeralVolumes`，属 §7.3 既有「statusManager 未深挖」缺口，本篇不展开。
- **`PodObservedGenerationTracking` 门控已删除（提交 `6f1bd06fbf2` "Remove PodObservedGenerationTracking feature gate"，2026-12-11，不在 v1.38.0-rc.1）**：该门控在 1.39 已是 GA（`kube_features.go` 曾记「GA in 1.39; remove in 1.42」），现连同常量与 `podutil.CalculatePodConditionObservedGeneration`/`CalculatePodStatusObservedGeneration` 一起移除。**行为固化**：所有 Pod condition 的 `ObservedGeneration` 一律直接取 `pod.Generation`（`status/generate.go` 各 `Generate*Condition` 与 `status_manager.go:593`），不再做「与 oldPodStatus 比较、按是否变化决定保留旧值」的差值逻辑。注意这**不再受门控开关控制**——过去关掉门控时 `ObservedGeneration` 走 `podutil.CalculatePodConditionObservedGeneration` 的兼容路径，现在没有开关，行为恒定。
- `kubelet_pleg.go`/`generic.go`/`evented.go` 的 PLEG 符号定义行与语义未变，无需改写。

### 7.2 生产实测

**未实测** `[待运行验证]`。PLEG Relist 周期、worker jitter 背压实际间隔、PLEG not healthy 判定阈值均为代码推断，未在真实节点观测。

### 7.3 已知缺口

| 缺口 | 性质 | 说明 |
|---|---|---|
| EventedPLEG 细节 | **已补**（见 EventedPLEG 节） | 只是快路径 hint：终止事件 RequestRelist，GenericPLEG 仍是唯一改缓存者；流重试有上限 |
| housekeeping | **已补**（§5.4） | containerGC(ImageGCPeriod)/imageGC/eviction 独立周期线程；ImageGCHigh=100+MaxAge=0 禁用 image GC |
| podWorker 终止状态机 | **已补**（§4.5） | podSyncStatus 8 个 Is* 谓词 + 终止三阶段(Requested→Started→Terminated) |
| statusManager 上报 | **已补**（见 statusManager 节） | 容量=1 的 podStatusChannel 合并高频变更成一次 syncBatch；双触发（事件+周期）；只写变化的 status |

#### 7.3.1 EventedPLEG——CRI 事件订阅的快路径（补缺口）

EventedPLEG 不是替代 GenericPLEG，而是给它加一条**容器终止的快路径 hint**（`pkg/kubelet/pleg/evented.go`）：

```text
watchEventsChannel(ctx)                       EventedPLEG.watchEventsChannel+0
├── containerEventsResponseCh = make(chan, 1000)   ← eventedPLEGContainerEventsChannelCapacity
├── go: 循环 GetContainerEvents(ctx, ch, onConn)
│     ├── 成功建立流 → 等 ch 关闭
│     ├── 流断开 → EventedPLEGConnErr.Inc()，numAttempts++，重试
│     └── numAttempts >= eventedPlegMaxStreamRetries →
│           "disabling container-termination fast path" 并 return（放弃快路径）
└── processCRIEvents(logger, ch)

processCRIEvents(ch)                           EventedPLEG.processCRIEvents+0
├── PodSandboxStatus == nil → 记 Error + continue    ← 沙箱已删的竞态，安全忽略
├── updateLatencyMetric(event)                       ← 按 event.CreatedAt 算事件延迟
├── ContainerEventType != CONTAINER_STOPPED_EVENT → continue   ← 只关心终止事件
└── podRelister.RequestRelist(podID)                 ← 请求立即 relist 该 Pod
```

**三个必保持的语义：**
1. **EventedPLEG 只是 hint，不改缓存**——注释明说「GenericPLEG remains the only component that updates the pod cache and emits pod lifecycle events」。终止事件只触发 `RequestRelist`，真正的状态更新仍走 GenericPLEG 的 relist。
2. **流重试有上限**：超过 `eventedPlegMaxStreamRetries` 就禁用快路径（退回纯周期 relist），不无限重试。
3. **nil PodSandboxStatus 安全忽略**：沙箱已删时运行时可能找不到 podSandbox，此时忽略是安全的（沙箱删除本身也会发事件，最坏情况 relist 会兜底同步）。

#### 7.3.2 statusManager 的上报批处理/节流（补缺口）

statusManager 不是每次 SetPodStatus 都打 apiserver，而是**单 goroutine 双触发批量上报**（`status_manager.go`）：

```text
Start(ctx)                                     manager.Start+0
├── syncTicker = time.NewTicker(syncPeriod).C
└── go wait.Forever:                            ← syncPod 与 syncBatch 共用一个 goroutine（防 sync race）
      select {
      case <-podStatusChannel:  syncBatch(ctx, false)   ← 有变更通知，只同步「有变化」的
      case <-syncTicker:        syncBatch(ctx, true)    ← 周期到，同步全部
      }

updateStatusInternal(...)                       ← 只在 status 变化时才算 changed
podStatusChannel <- struct{}{}                  ← 容量=1，多次通知合并成一次待处理信号
```

**三个必保持的语义：**
1. **容量=1 的 channel 做节流**：连续多次 status 变化只往 channel 塞一个信号（`podStatusChannel <- struct{}{}` 在缓冲满时阻塞/合并），把高频变更**合并成一次 `syncBatch`**——这就是批处理的核心。
2. **只写变化的 status**：`updateStatusInternal` 只在 status 真变了才标记 changed（`:69` 注释：Writes only when new status has changed），减少无谓的 apiserver PATCH。
3. **双触发**：事件驱动（podStatusChannel，低延迟）+ 周期兜底（syncTicker，防漏），且两者共用一个 goroutine 避免 sync race。
- 删除中的 Pod 会**强制 status 更新**（`:609~612`：DeletionTimestamp 非空就 force），确保 Pod 移除能同步到 apiserver。

### 7.4 修改联动


- 改事件分派 → `syncLoopIteration`，同步本文 §3.2。
- 改 per-Pod 串行 → `podWorkerLoop`/`UpdatePod`，同步 §4。
- 改 PLEG 周期/健康判定 → `GenericPLEG.Relist`，同步 §5。

**关联文档：** [09-kubelet同步循环](../sourceReader/09-kubelet同步循环.md)（kubelet 全貌）、[10-kubelet-CRI运行时](../sourceReader/10-kubelet-CRI运行时.md)（SyncPod CRI 细节）、[kubelet探针机制](kubelet探针机制.md)（探针）、[workqueue机制](workqueue机制.md)（背压队列范式）。

[总目录](../sourceReader/README.md)
