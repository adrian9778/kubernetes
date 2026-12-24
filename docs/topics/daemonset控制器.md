[上一篇](../sourceReader/21-设备插件与网络边界.md) · [总目录](../sourceReader/README.md) · [返回专题索引](../sourceReader/README.md#专题topics)

# DaemonSet 控制器

> **层级**：跨篇机制纵深专题——把 DaemonSet 控制器讲透：**节点-Pod 一一对应**、节点准入判定、节点亲和性注入、surge 滚动更新。
>
> **代码基准**：`4df86306ddd3eec19d82d8a2fbf6e36d95a17f41`（2026-12-24），Go 1.27.5。全部锚点在当前 HEAD 复核（区间 `4df86306ddd3eec19d82d8a2fbf6e36d95a17f41`..HEAD` 非 docs 代码零改动）。源码根 `pkg/controller/daemon/`。（2026-12-24 刷新：全库 2755 锚点在 HEAD `4df86306ddd3eec19d82d8a2fbf6e36d95a17f41` 复核，✗0/?0；旧基准 `b58559745824becd5d88c9aeda9a45c8e4b9d674` 2026-12-15）
>
> **锚点记法**：函数内偏移以函数声明行为 **+0**，如 `dsc.syncDaemonSet+0`。
>
> **事实红线**：生产实测与代码推断分开标注；未实测项标 `[待运行验证]`。
>
> **与主线篇的关系**：[14-daemonset控制器](../sourceReader/14-daemonset控制器.md) 是浓缩版；本专题纵向展开节点准入、亲和注入与 surge 语义。

---

## 0. 结论速览

### 0.1 DaemonSet 解决什么问题

DaemonSet 保证**每个（符合条件的）节点上恰好跑一个 Pod 副本**——用于日志采集、监控 agent、存储守护进程等「每节点一个」的场景。

### 0.2 关键结论

1. **节点-Pod 一一对应**：每个符合准入条件的节点上一个 Pod；新节点加入自动建 Pod，节点移除自动删 Pod。
2. **绑定靠节点亲和性注入**：DaemonSet 控制器给 Pod 注入 `kubernetes.io/hostname` 的 `RequiredDuringScheduling` 亲和性（`ReplaceDaemonSetPodNodeNameNodeAffinity`），由**默认调度器**把 Pod 固定到目标节点——不设自定义 schedulerName。
3. **三层准入条件**：nodeSelector/required 亲和性、taint/toleration（含 NoExecute）、模板 `nodeName`。
4. **surge 滚动更新**：`RollingUpdate` 按 maxSurge/maxUnavailable 控制节奏（与 Deployment 不同，DaemonSet 按节点数算）。
5. **节点准入即时响应**：节点 taint/标签变化会触发 Pod 增删（`podsShouldBeOnNode`）。

### 0.3 DaemonSet vs Deployment 滚动更新

| | DaemonSet | Deployment |
|---|---|---|
| 单位 | 按**节点数** | 按**副本数** |
| 目标 | 每符合条件节点一个新 Pod | 总副本数达标 |
| surge | maxSurge 按节点数 | maxSurge 按副本数 |

---

## 1. 生产视角：对外行为

### 1.1 用户操作与可见结果

| 操作 | 结果 |
|---|---|
| 创建 DaemonSet | 每个符合准入条件的节点上一个 Pod |
| 新节点加入（且满足准入） | 自动在新节点建 Pod |
| 节点加 taint（无对应 toleration） | 该节点 Pod 被删 |
| 改 Pod 模板 | 滚动更新（RollingUpdate/OnDelete） |

### 1.2 可观测信号

- DaemonSet `status.desiredNumberScheduled`/`currentNumberScheduled`/`numberReady`。
- 事件：`SuccessfulCreate`/`SuccessfulDelete`。

---

## 2. 开发视角：控制器骨架

### 2.1 构造与运行（daemon_controller.go）

`NewDaemonSetsController+0`注册四类 informer handler（Node 事件进 `nodeUpdateQueue`，DS/Pod/ControllerRevision 进主 queue），赋值 `syncHandler=syncDaemonSet`。`dsc.Run+0`起 worker。

### 2.2 worker 循环（`dsc.processNextWorkItem+0`）

```text
processNextWorkItem
├── key = queue.Get()
└── syncHandler(key)（= syncDaemonSet）
```

---

## 3. 开发视角：调谐核心（`syncDaemonSet`）

### 3.1 `syncDaemonSet`（daemon_controller.go `dsc.syncDaemonSet+0`）

```text
syncDaemonSet(ctx, key)                              dsc.syncDaemonSet+0
├── 取 DaemonSet；取节点列表
├── getNodesToDaemonPods(ctx, ds, ...)               dsc.getNodesToDaemonPods+0 (:796)
│     ↑ 建节点→Pod 映射（含已删除 terminal Pod 可选）
├── constructHistory(...)                            dsc.constructHistory+0 (update.go)
│     ↑ 构造/取 ControllerRevision 历史
├── updateDaemonSet(ctx, ds, nodeList, hash, key, old)  dsc.updateDaemonSet+0 (:973)
│     ↑ 滚动更新（若 RollingUpdate）
└── manage(ctx, ds, nodeList, hash)                  dsc.manage+0 (:1003)
      ↑ 逐节点比对，算增删
```

### 3.2 `manage`——逐节点比对（`dsc.manage+0`）

```text
manage(ctx, ds, nodeList, hash)
├── for each node:
│     └── podsShouldBeOnNode(node, ds)               dsc.podsShouldBeOnNode+0 (:849)
│          ↑ 该节点是否应有 Daemon Pod
├── 算 podsToDelete（不该在的节点上的 Pod）+ nodesNeedingDaemonPods（缺 Pod 的节点）
└── syncNodes(ctx, ds, podsToDelete, nodesNeedingDaemonPods, hash)   dsc.syncNodes+0
      ↑ 实际创建/删除 Pod
```

### 3.3 `syncNodes`——创建/删除的并发与限流（补 §7.3 缺口）

```text
syncNodes(ctx, ds, podsToDelete, nodesNeedingDaemonPods, hash)    dsc.syncNodes+0
├── createDiff = len(nodesNeedingDaemonPods); deleteDiff = len(podsToDelete)
├── 两者都 cap 到 burstReplicas（单轮最多建/删 burstReplicas 个，超出留下轮）
├── dsc.expectations.SetExpectations(dsKey, createDiff, deleteDiff)
│     ↑ 先设 expectations 再动手，避免 informer 未追上时重复建/删（同 RS 范式）
├── template = CreatePodTemplate(ds.Spec.Template, generation, hash)
├── [创建] slow-start 批量：batchSize = min(createDiff, SlowStartInitialBatchSize)
│     └── for 每批：
│          ├── 每个节点一个 goroutine 并发建
│          ├── podTemplate.Spec.Affinity = ReplaceDaemonSetPodNodeNameNodeAffinity(...)
│          │     ↑ 创建前注入 hostname Required 亲和（注释：假定无冲突亲和）
│          └── podControl.CreatePods(...); NamespaceTerminatingCause 单独处理
│          batchSize 每成功一批翻倍（1→2→4…）
└── [删除] 对 podsToDelete 并发 podControl.DeletePod
```

**两点与 ReplicaSet 同源的设计：**
1. **expectations 先行**——`SetExpectations` 在任何 create/delete 之前调用，抑制「已下发但 informer 没看到」导致的重复操作。
2. **slow-start 批量创建**——批量从 `SlowStartInitialBatchSize` 起、每成功一批翻倍。注释给出的理由：低配额项目尝试建大量 Pod 时，第一个失败后就不再 spam apiserver（连带避免事件风暴）。

**DaemonSet 特有**：创建时把目标节点名写进 Pod 的节点亲和（不是直接绑 nodeName），由默认调度器绑定——见 §4.3。

---

## 4. 开发视角：节点准入判定

### 4.1 `podsShouldBeOnNode`（daemon_controller.go `dsc.podsShouldBeOnNode+0`）

```text
podsShouldBeOnNode(node, ds)
└── nodeShouldRunDaemonPod(logger, node, ds, tolerations, requiredNodeAffinity)
     ↑ nodeShouldRunDaemonPod+0 (:1413)
     shouldRun, shouldContinueRunning = ...
```

### 4.2 `nodeShouldRunDaemonPod`——三层准入（daemon_controller.go `nodeShouldRunDaemonPod+0`）

```text
nodeShouldRunDaemonPod(node, ds, tolerations, requiredNodeAffinity)
├── 1. nodeSelector / requiredDuringScheduling 亲和性
├── 2. taint/toleration（含 NoExecute；无对应 toleration → 不跑/驱逐）
└── 3. 模板 nodeName（若指定则必须等于该节点名）
└── 返回 (shouldRun, shouldContinueRunning)
```
**即时响应：** 节点 taint/标签变化 → `nodeUpdateQueue` → 重新调谐 → 该节点 Pod 增删。

### 4.3 节点亲和性注入（`ReplaceDaemonSetPodNodeNameNodeAffinity`）

`ReplaceDaemonSetPodNodeNameNodeAffinity+0`：创建 Daemon Pod 时把 `kubernetes.io/hostname=<node>` 写成 `RequiredDuringScheduling` 亲和性（替换已有 nodeName 亲和性）。
**意义：** Pod 由**默认调度器**绑定到目标节点（非 DaemonSet 直接绑），保留调度器的一致行为。

---

## 5. 开发视角：surge 滚动更新（`rollingUpdate`）

### 5.1 `rollingUpdate`（update.go `dsc.rollingUpdate+0`）

```text
rollingUpdate(ctx, ds, nodeList, hash)              dsc.rollingUpdate+0
├── updatedDesiredNodeCounts(...)                   dsc.updatedDesiredNodeCounts+0 (:590)
│     ↑ 算 maxSurge / maxUnavailable / desiredNumberScheduled
├── maxSurge == 0（默认 OnDelete 外的 RollingUpdate）:
│     └── 删足够旧 Pod，使 unavailable < maxUnavailable
├── maxSurge > 0:
│     └── 允许超节点数建新 Pod（surge），再缩旧
└── 按 maxUnavailable 预算逐步推进
```

### 5.2 历史管理

- `constructHistory+0`（update.go :299）：构造/取 ControllerRevision。
- `dsc.snapshot+0`：给当前模板拍 revision 快照。
- 每个 revision 对应一个 ControllerRevision，用于回滚。
- `dsc.cleanupHistory+0`（**订正缺口表原写的 357，实为 356**）：按 `revisionHistoryLimit` 清理多余旧 revision（`RevisionHistoryLimit` 可为 0=不留、`MaxInt32`=全留）。

### 5.3 `updatedDesiredNodeCounts`——surge/unavailable 按节点数换算（补 §7.3 缺口）

```text
updatedDesiredNodeCounts(ctx, ds, nodeList, nodeToDaemonPods)     dsc.updatedDesiredNodeCounts+0
├── tolerations = daemonPodTolerations(ds); requiredNodeAffinity = NewRequiredNodeAffinity(...)
├── for each node:
│     └── wantToRun, _ = nodeShouldRunDaemonPod(node, ds, tolerations, requiredNodeAffinity)
│           wantToRun == false → skip（不计入 desired）
│     desiredNumberScheduled++
├── maxUnavailable = util.UnavailableCount(ds, desiredNumberScheduled)   ← 按「节点数」不是副本数
├── maxSurge = util.SurgeCount(ds, desiredNumberScheduled)
└── 双 0 兜底：desiredNumberScheduled>0 且 maxUnavailable==0 且 maxSurge==0
      → maxUnavailable = 1（注释：防 apiserver 对两者都返回 0 的不可能配置）
```

**与 Deployment 的关键同构**：这个「双 0 兜底 unavailable=1」与 Deployment 的 `ResolveFenceposts`（见 [deployment滚动更新](deployment滚动更新.md) §4.1）动机一致——两者都防止 surge/unavailable 同时解析为 0 导致滚动卡死。区别只在分母：DaemonSet 用**符合准入的节点数**，Deployment 用 `spec.replicas`。

---

## 6. 全链路时序（新节点加入）

```text
新节点加入（满足准入）
└── Node informer → nodeUpdateQueue → syncDaemonSet (daemon_controller.go)
     ├── getNodesToDaemonPods (:796)  节点→Pod 映射
     └── manage (:1003)
          ├── podsShouldBeOnNode (:849) → nodeShouldRunDaemonPod (:1413) 判应跑
          └── syncNodes (:1040)
               └── ReplaceDaemonSetPodNodeNameNodeAffinity (daemonset_util.go) 注入 hostname 亲和
                    └── 创建 Daemon Pod → 默认调度器绑定到该节点
```

---

## 7. 验证与边界

### 7.1 代码回核

本专题所有「符号+偏移」均在当前 HEAD `b58559745824becd5d88c9aeda9a45c8e4b9d674` 复核：
- `NewDaemonSetsController+0`、`pkg/controller/daemon/daemon_controller.go#(*DaemonSetsController).Run+0`（定义行 :359）、`pkg/controller/daemon/daemon_controller.go#(*DaemonSetsController).processNextWorkItem+0`（定义行 :401）
- `daemon_controller.go`：`dsc.getNodesToDaemonPods+0`、`dsc.podsShouldBeOnNode+0`、`nodeShouldRunDaemonPod+0`（包级）、`dsc.updateDaemonSet+0`、`dsc.manage+0`、`dsc.syncNodes+0`、`dsc.syncDaemonSet+0`
- `util/daemonset_util.go`：`ReplaceDaemonSetPodNodeNameNodeAffinity+0`
- `update.go`：`dsc.rollingUpdate+0`、`dsc.updatedDesiredNodeCounts+0`、`dsc.constructHistory+0`、`dsc.snapshot+0`、`dsc.cleanupHistory+0`
- `util.UnavailableCount` / `util.SurgeCount`（surge 按节点数换算）

### 7.2 生产实测

**未实测** `[待运行验证]`。surge 滚动节奏（按节点数）、节点准入即时响应时序、亲和注入后调度器绑定行为均为代码推断，未在真实集群观测。

### 7.3 已知缺口

| 缺口 | 性质 | 说明 |
|---|---|---|
| syncNodes 全文 | **已补**（§3.3） | burstReplicas 上限 + expectations 先行 + slow-start 批量创建 + 节点亲和注入 |
| updatedDesiredNodeCounts | **已补**（§5.3） | 按符合准入节点数算 + UnavailableCount/SurgeCount + 双 0 兜底 unavailable=1 |
| OnDelete 更新 | **已补**（见 OnDelete 节） | updateDaemonSet 的 case OnDelete 是空分支；靠 manage 对账+手动删除触发新模板重建；仍受 expectations 门控、仍跑 cleanupHistory |
| 历史清理 | 部分补（§5.2） | cleanupHistory 定位（缺口表原写 357 有误，实为 356）+ revisionHistoryLimit 语义；逐行清理顺序未展开 |

#### 7.3.1 OnDelete 更新路径（补缺口）

`dsc.updateDaemonSet+0` 的策略分派（`daemon_controller.go:979~989`）：
```text
updateDaemonSet(ctx, ds, nodeList, hash, key, old)
├── manage(ctx, ds, nodeList, hash)            ← 先做「每节点一个 Pod」的对账
├── if expectations.SatisfiedExpectations(key):  ← 上轮 create/delete 已被 informer 观测到
│     switch ds.Spec.UpdateStrategy.Type:
│       case OnDelete:        （空分支——什么都不做）
│       case RollingUpdate:   rollingUpdate(ctx, ds, nodeList, hash)
└── cleanupHistory(ctx, ds, old)                 ← 无论哪种策略都清理旧 revision
```

**OnDelete 的三个必保持语义：**
1. **`case OnDelete` 是空分支**——不做任何主动替换。旧 Pod 继续跑旧版本，只有当 Pod 被**手动删除**时，`manage` 的对账才发现「该节点缺 Pod」→ `syncNodes` 用**当前（新）模板**重建，于是那个节点被更新。这就是「OnDelete = 删一个更一个」的落地。
2. **仍受 expectations 门控**：即使 OnDelete，也要等 `SatisfiedExpectations` 为真才处理——防止上一轮建/删还没被 informer 观测到就又动手。
3. **cleanupHistory 照常执行**：OnDelete 也会按 `revisionHistoryLimit` 清理旧 ControllerRevision（`:991`），不是 RollingUpdate 专属。

> 对照 RollingUpdate（§5）：RollingUpdate 主动按 maxSurge/maxUnavailable 推进；OnDelete 把推进的主动权交给用户的手动删除动作，控制器只负责「删掉的节点用新模板补回」。

### 7.4 修改联动


- 改准入判定 → `nodeShouldRunDaemonPod`/`podsShouldBeOnNode`，同步本文 §4。
- 改亲和注入 → `ReplaceDaemonSetPodNodeNameNodeAffinity`，同步 §4.3。
- 改 surge → `rollingUpdate`/`updatedDesiredNodeCounts`，同步 §5。

### 7.5 基准同步核对（782c049 → `b58559745824becd5d88c9aeda9a45c8e4b9d674`）

`782c049..`b58559745824becd5d88c9aeda9a45c8e4b9d674` 抽查结论：**本专题锚点零漂移**，仅更新头部基准，未改写任何符号锚点。

| 核对项 | 结果 |
|---|---|
| `pkg/controller/daemon/**`（含 `daemon_controller.go`、`update.go`、`util/daemonset_util.go`） | 漂移区间内 **0 个 `.go` 变更**，全部符号定义行与上一基准一致 |
| `DaemonSetsController` / `syncDaemonSet` / `manage` / `podsShouldBeOnNode` / `getNodesToDaemonPods` / `updateDaemonSet` / `syncNodes` / `nodeShouldRunDaemonPod` | codegraph 抽查定义行不变（如 `syncDaemonSet` 仍 1281、`manage` 仍 1003、`podsShouldBeOnNode` 仍 849） |
| `rollingUpdate` / `updatedDesiredNodeCounts` / `constructHistory` / `snapshot` / `cleanupHistory`（update.go） | surge/maxUnavailable 语义与定义行均未变 |
| `ReplaceDaemonSetPodNodeNameNodeAffinity`（daemonset_util.go） | 定义行不变 |
| `Const:StaleControllerConsistencyDaemonSet`（`pkg/features/kube_features.go`） | **上一基准已存在**（原 1116 行，现 1157 行，仅因其他 gate 新增而整体下移）。版本化规格未变：1.36 起 Beta + 默认 `true`，且依赖 `clientfeatures.AtomicFIFO`。区间内新增的 gate（`CgroupNamespacesSupport`、`ContainerScopedProbes`、`KubeServingCertificatesSigner` 等）均与 DaemonSet 无关 |

> 说明：`syncDaemonSet` 体内的 `dsc.consistencyStore.EnsureReady(...)`（读己之写前置校验，失败经 `metrics.DaemonsetRequeueSkips` 计数后 requeue）即上述 gate 的落地路径，本次基准下该逻辑已在上一基准存在，非新增能力，故不另立小节。

**关联文档：** [14-daemonset控制器](../sourceReader/14-daemonset控制器.md)（浓缩版）、[replicaset副本控制](replicaset副本控制.md)（控制器范式）、[deployment滚动更新](deployment滚动更新.md)（Deployment 滚动对照）、[workqueue机制](workqueue机制.md)（控制器队列）。

[总目录](../sourceReader/README.md)
