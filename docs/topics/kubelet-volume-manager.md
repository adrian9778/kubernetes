[上一篇](../sourceReader/21-设备插件与网络边界.md) · [总目录](../sourceReader/README.md) · [返回专题索引](../sourceReader/README.md#专题topics)

# kubelet volume manager

> **代码基准**：`4df86306ddd3eec19d82d8a2fbf6e36d95a17f41`（2026-12-24），Go 1.27.5。全部「符号+偏移」在当前工作区复核。（2026-12-24 刷新：全库 2755 锚点在 HEAD `4df86306ddd3eec19d82d8a2fbf6e36d95a17f41` 复核，✗0/?0；旧基准 `b58559745824becd5d88c9aeda9a45c8e4b9d674` 2026-12-15）
> **范围**：覆盖 kubelet **volume manager** 的卷挂载调谐——desired/actual 双状态模型、reconciler 调谐循环（含重启重建与孤儿卷清理）、operationexecutor 执行卷操作。**不覆盖**卷插件（CSI/in-tree）内部实现（见 [20-CSI存储插件](../sourceReader/20-CSI存储插件.md)）、kubelet 主循环（见 [09-kubelet同步循环](../sourceReader/09-kubelet同步循环.md)）。
> **锚点记法**：函数内偏移以函数声明行为 `+0`，如 `rc.reconcile+0`；`+N` 为符号体内第 N 行。行号用 `sr_tools.py offset` 实时取。
> **事实红线**：生产实测与代码推断分开标注；未实测项标 `[待运行验证]`。

---

## 0. 结论速览

### 0.1 当前能做什么、谁能用、得到什么

volume manager 不是给人用的功能，是 kubelet 内部子系统，**支撑「Pod 声明的卷最终在容器里可读可写」**。它向上被 `SyncPod` 依赖，向下驱动卷插件。

| 依赖方 | 场景 | 得到的结果 |
|---|---|---|
| kubelet `SyncPod` | 创建/重启容器前 | `WaitForAttachAndMount` 阻塞直到该 Pod 卷 attach+mount 完成 |
| 容器运行时装配 | 生成容器 spec | `GetMountedVolumesForPod` 给出已挂载卷的容器内路径映射 |
| 节点状态上报 | `volumesInUse` | reconciler 把重建出的 attach-ability 回填 node.status |

### 0.2 关键结论与边界

1. **双状态模型**：`desiredStateOfWorld`（Pod 声明期望卷）vs `actualStateOfWorld`（节点实际挂载状态），reconciler 驱动 actual → desired 收敛。
2. **先卸后挂，但有门控**：`reconcile` 只有在 `readyToUnmount()`（DSW/ASW 已充分填充）为真时才执行 `unmountVolumes` / `unmountDetachDevices`——防止误卸还没进 DSW 的卷。
3. **两阶段挂载**：attach（卷挂节点）→ mount（卷挂容器），detach/unmount 反向。
4. **kubelet 重启先重建**：`rc.Run` 第一步 `reconstructVolumes` 从节点现状重建 ASW，重建未完成前不做卸载。
5. **populator 异步填充 desired**：`desiredStateOfWorldPopulator` 周期从 Pod manager 同步期望卷到 DSW。
6. **operationexecutor 执行**：attach/mount/unmount/detach 由 operationexecutor 封装卷插件调用，带并发去重。

---

## 1. 生产视角

### 1.1 参与者、真实入口与前置条件

- **真实入口**：一个带 `volumes`/`volumeMounts` 的 Pod 被调度到本节点，kubelet `SyncPod` 处理它。
- **前置条件**（缺一即卡住或失败，且**对用户可见**）：
  - PVC 必须已 bound 到 PV（否则 Pod 卡在 `Pending`，不到 kubelet）。
  - 卷插件可用（CSI driver 已注册、或 in-tree 插件启用）。
  - attach 阶段：若卷需外部 attach（云盘），对应 `VolumeAttachment` 要能成功；失败 → Pod 事件 `FailedAttachVolume`。
  - mount 阶段：节点上卷设备/挂载点就绪；失败 → Pod 事件 `FailedMount`。

### 1.2 生产主流程图

```mermaid
flowchart TD
    A["Pod 调度到节点<br/>带 volumes/volumeMounts"] --> B{"PVC 已 bound?<br/>卷插件可用?"}
    B -->|否| C["Pod 卡 Pending /<br/>FailedAttachVolume · FailedMount 事件"]
    B -->|是| D["kubelet SyncPod"]
    D --> E["populator 异步把 Pod 声明<br/>填入 desiredStateOfWorld"]
    E --> F["reconciler 周期调谐<br/>(kubelet 重启时先 reconstructVolumes)"]
    F --> G{"desired 有、actual 无?"}
    G -->|是| H["attach 卷到节点<br/>→ mount 卷到容器"]
    G -->|否| I{"actual 有、desired 无?"}
    I -->|是 且 readyToUnmount| J["unmount → detach<br/>释放卷"]
    H --> K["卷就绪 → WaitForAttachAndMount 放行<br/>SyncPod 创建容器"]
    J --> K
```

图下交代：

- **前提**：PVC bound、卷插件可用。
- **分支**：desired 有 actual 无 → 挂；actual 有 desired 无且 `readyToUnmount` → 卸；Pod 删除 → 卸 + detach。
- **终点**：卷挂好 → 容器创建；或卷释放 → 节点 `volumesInUse` 更新。

### 1.3 输入、处理、输出与接收方

| 环节 | 触发者/接收者 | 前置条件 | 输入 | 实际处理 | 可见输出 |
|---|---|---|---|---|---|
| 填充期望 | populator ← Pod manager | Pod 在 Pod manager | Pod spec 的 volumes | 同步进 DSW | DSW 记录期望卷 |
| 重建实际 | reconciler（重启时） | 节点已有挂载 | 节点 /proc、插件 | reconstruct ASW | ASW 反映现状 |
| 调谐 | reconciler | 周期到期 | DSW vs ASW 差集 | attach/mount/unmount/detach | 卷状态收敛 |
| 执行 | operationexecutor → 卷插件 | 卷插件可用 | 卷操作请求 | 调 Attach/SetUp 等 | 节点上真实挂载 |
| 放行 | SyncPod | 该 Pod 卷全部就绪 | Pod | `WaitForAttachAndMount` 返回 | 容器开始创建 |

### 1.4 主流程、业务分支与异常结果

- **正常路径**：期望填充 → 调谐 attach → mount → `WaitForAttachAndMount` 放行。
- **Pod 删除**：Pod 从 Pod manager 消失 → DSW 移除 → reconciler `unmountDetachDevices` 卸载 + detach。
- **卷被另一个 Pod 复用**：先从旧 Pod unmount、再 mount 到新 Pod（`reconcile` 内注释明确这一顺序动机）。
- **attach 失败**：`VolumeAttachment` 建不起来 → 反复重试，Pod 事件 `FailedAttachVolume`，容器不创建。
- **mount 失败**：设备/挂载点问题 → 重试，Pod 事件 `FailedMount`。
- **DSW/ASW 未填充完就跑卸载**：会误卸仍需要的卷——代码用 `readyToUnmount()` 门控规避。

### 1.5 一次真实操作示例

场景：default 命名空间一个 PVC `data`（bound 到云盘 PV），Pod `app` 挂载它。

| 步 | 动作 | 节点/对象可见 |
|---|---|---|
| 1 | 创建 Pod `app`（引用 PVC `data`） | Pod 进入本节点 kubelet 队列 |
| 2 | populator 周期运行 | DSW 增加一条「app 需要 data 卷」 |
| 3 | reconciler 调谐 | attach：生成/更新 `VolumeAttachment`，云盘挂到节点 |
| 4 | attach 完成 | reconciler 继续 mount：卷挂到容器路径 |
| 5 | mount 完成 | `WaitForAttachAndMount` 返回，容器创建，`ContainersReady` 变 True |
| 6 | 删除 Pod | DSW 移除 → reconciler unmount → detach，卷释放 |

> 事件类型、对象名由当前代码可确认（§2–§4）；attach/mount 实际耗时、重试节奏属运行期，`[待运行验证]`。

### 1.6 边界、非目标与验收表现

- **非目标**：卷插件内部（CSI 调用细节）、存储类/ Provisioning。
- **验收表现**：带卷 Pod 能到 `ContainersReady`；删除 Pod 后卷被释放；attach/mount 失败有对应 Pod 事件。

---

## 2. 开发视角：volume manager 骨架

### 2.1 实现地图

| 组件 | 文件 | 角色 |
|---|---|---|
| 门面 | `pkg/kubelet/volumemanager/volume_manager.go` | `volumeManager`，对 kubelet 的接口 |
| 期望状态 | `pkg/kubelet/volumemanager/cache/desired_state_of_world.go` | DSW |
| 实际状态 | `pkg/kubelet/volumemanager/cache/actual_state_of_world.go` | ASW |
| 期望填充 | `pkg/kubelet/volumemanager/populator/desired_state_of_world_populator.go` | Pod manager → DSW |
| 调谐 | `pkg/kubelet/volumemanager/reconciler/reconciler.go`、`reconciler_common.go` | 收敛循环 |
| 重启重建 | `pkg/kubelet/volumemanager/reconciler/reconstruct.go`、`reconstruct_common.go` | 重启重建 ASW |
| 执行 | `pkg/volume/util/operationexecutor/operation_executor.go` | 卷操作执行 |

### 2.2 `NewVolumeManager` / `Run` / 对 kubelet 接口（`volume_manager.go`）

- `NewVolumeManager+0`：构造 volumeManager，持有 DSW、ASW、reconciler、populator、operationExecutor。
- `vm.Run+0`：启动 reconciler（`go rc.Run`）与 desiredStateOfWorldPopulator。
- `vm.GetMountedVolumesForPod+0`：取 Pod 已挂载卷（容器创建用）。
- `pkg/kubelet/volumemanager/volume_manager.go#(*volumeManager).WaitForAttachAndMount+0`（定义行 :457）：`SyncPod` 前阻塞等待该 Pod 卷 attach+mount 完成。

### 2.3 技术前置条件

- kubelet 启动时 `NewVolumeManager` 需要卷插件列表、Pod manager、node 对象、kubeClient。
- reconciler 的 `loopSleepDuration` 决定调谐周期；`readyToUnmount` 依赖 DSW/ASW 是否已充分填充。

---

## 3. 开发视角：双状态模型与填充

### 3.1 desiredStateOfWorld（期望卷）

`desired_state_of_world.go` 记录「Pod 声明需要哪些卷」：`AddPodToVolume`（Pod 声明需要某卷）、`PodExistsInVolume`（Pod 是否已在某卷挂载集合）。

### 3.2 actualStateOfWorld（实际卷）

`actual_state_of_world.go` 记录「节点实际挂载了哪些卷」：`AddPodToVolume`（标记卷已挂到某 Pod）、`PodExistsInVolume`（Pod 是否真挂在某卷上）。

**收敛目标**：reconciler 驱动 actual → desired（多挂的卸、缺的挂）。

### 3.3 populator 异步填充 desired

`NewDesiredStateOfWorldPopulator+0`（`populator/desired_state_of_world_populator.go`）构造 populator，周期从 Pod manager 取 Pod 声明同步到 DSW。

---

## 4. 开发视角：reconciler 调谐循环（**本篇相对旧版变化最大**）

### 4.1 `rc.Run` → `rc.reconcile`（`reconciler.go`）

```text
Run(ctx)                                          rc.Run+0
├── reconstructVolumes(logger)                    rc.reconstructVolumes+0  ← 启动先重建
│     ↑ kubelet 重启后从节点现状重建 ASW
└── wait.Until(周期): reconcile(ctx)              rc.reconcile+0
```

`rc.reconcile+0` 的**真实分支**（与旧版「无条件 unmount → mount → expand → unmountDetach」不同）：

```text
reconcile(ctx)                                    rc.reconcile+0
├── readyToUnmount := rc.readyToUnmount()         rc.readyToUnmount+0
│     ↑ DSW/ASW 是否已充分填充；决定本轮能否安全卸载
├── if readyToUnmount: unmountVolumes(logger)     rc.unmountVolumes+0
│     ↑ 卸掉不该挂的卷（先卸后挂：旧 Pod 卸载后才能挂给新 Pod）
├── mountOrAttachVolumes(logger)                  rc.mountOrAttachVolumes+0
│     ↑ 缺失卷：未 attach 则 attach；已 attach 未 mount 则 mount；顺带处理在线扩容
├── if readyToUnmount:
│     ├── unmountDetachDevices(logger)             rc.unmountDetachDevices+0
│     └── cleanOrphanVolumes(logger)               rc.cleanOrphanVolumes+0
│           ↑ 清理重建失败的孤儿卷
├── if len(volumesNeedUpdateFromNodeStatus)≠0:
│     └── updateReconstructedFromNodeStatus(ctx)   rc.updateReconstructedFromNodeStatus+0
└── if ==0: updateLastSyncTime()                  ← ASW 完全填充后才真正开始调谐 node.status.volumesInUse
```

**三处与旧版的关键差异**（均当前工作区确认）：
1. **卸载有门控**：`readyToUnmount()` 为假时跳过所有卸载，避免误卸 DSW 还没收到的卷（`reconcile+2~+9`、`+17~+25`）。
2. **启动先重建**：`Run` 第一步 `reconstructVolumes`，不是直接进调谐。
3. **孤儿卷清理 + 节点状态回填**：`cleanOrphanVolumes`、`updateReconstructedFromNodeStatus` 是重建链路的收尾，旧版无。

### 4.2 `reconciler_common.go` 各环节（行号已漂移，按符号定位）

| 环节 | 锚点 | 作用 |
|---|---|---|
| 卸多余卷 | `rc.unmountVolumes+0` | Pod 删除/卷移除后 unmount |
| 挂/attach 缺失卷 | `rc.mountOrAttachVolumes+0` | 未 attach → attach；已 attach 未 mount → mount |
| 卷扩容 | `rc.expandVolume+0` | PVC 在线扩容 |
| 挂已 attach 卷 | `rc.mountAttachedVolumes+0` | attach 完成后补 mount |
| 等 attach 完成 | `rc.waitForVolumeAttach+0` | 阻塞等待 attach 结果 |
| 卸载并 detach | `rc.unmountDetachDevices+0` | 已删 Pod 的卷卸载 + detach |

### 4.3 两阶段挂载（attach → mount）

| 阶段 | 操作 | 执行者锚点 |
|---|---|---|
| attach | 卷挂到节点 | `oe.AttachVolume+0`（卷插件 Attach） |
| mount | 卷挂到容器 | `oe.MountVolume+0`（卷插件 SetUp） |
| unmount | 从容器卸载 | `oe.UnmountVolume+0` |
| detach | 从节点卸载 | `oe.DetachVolume+0` |

operationexecutor（`pkg/volume/util/operationexecutor/`）封装卷插件调用，执行实际 attach/mount/unmount/detach，带并发去重（同一卷操作不会重复下发）。

---

## 5. 全链路时序（Pod 卷挂载）

```text
Pod 调度到节点 → kubelet SyncPod → WaitForAttachAndMount (volume_manager.go)
└── populator 同步 Pod 声明到 desiredStateOfWorld
     └── reconciler.Run (reconciler.go)
          ├── [kubelet 重启] reconstructVolumes 重建 ASW
          └── reconcile 周期调谐
               ├── readyToUnmount 为真 → unmountVolumes 卸多余
               ├── mountOrAttachVolumes
               │    ├── desired 有 actual 无 → operationexecutor.AttachVolume 挂节点
               │    │                          → operationexecutor.MountVolume 挂容器
               │    └── expandVolume 在线扩容
               ├── readyToUnmount 为真 → unmountDetachDevices + cleanOrphanVolumes
               └── 卷就绪 → WaitForAttachAndMount 放行 → SyncPod 创建容器
```

---

## 6. 关键保证汇总

| 保证 | 锚点 | 为什么必须保持 |
|---|---|---|
| 双状态收敛 | `rc.reconcile+0`（desired vs actual） | 实际挂载向期望收敛 |
| 卸载有门控 | `rc.readyToUnmount+0`（DSW/ASW 充分填充才卸） | 防止误卸 DSW 尚未收到的卷 |
| 先卸后挂 | `rc.unmountVolumes+0` → `rc.mountOrAttachVolumes+0` | 旧 Pod 卸载后才能挂给新 Pod |
| 重启先重建 | `rc.reconstructVolumes+0`（Run 第一步） | ASW 必须反映节点现状 |
| 孤儿卷清理 | `rc.cleanOrphanVolumes+0` | 重建失败的卷不能永久残留 |
| 两阶段挂载 | attach → mount（operationexecutor） | 卷先挂节点再挂容器 |
| 异步填充 desired | `NewDesiredStateOfWorldPopulator+0` | 期望卷与 Pod 声明同步 |
| SyncPod 等待卷就绪 | `pkg/kubelet/volumemanager/volume_manager.go#(*volumeManager).WaitForAttachAndMount+0`（定义行 :457） | 容器创建前卷已挂好 |

---

### 6.5 operationexecutor 的并发去重（`pendingOperations`，补缺口）

四个卷操作（Attach/Detach/Mount/Unmount）**不是**直接调卷插件，而是全部经 `oe.pendingOperations.Run(...)`（`operation_executor.go`，字段 `:751`）——这是并发去重的核心：

- 底层是 `nestedpendingoperations.NewNestedPendingOperations`（`:159`），按**三级键** `(volumeName, podName, nodeName)` 判重。
- `IsOperationPending+0`（`:758`）：同 volume+pod+node 的操作已在跑 → 返回 true，后到的调用**等待而非重复下发**。
- `IsOperationSafeToRetry+0`（`:770`）：判断能否安全重试（避免前一个还在跑就重入）。
- **Attach 的键按是否允许多挂载而不同**（`AttachVolume+0` 内 `:776~786`）：
  ```text
  IsMultiAttachAllowed(volumeSpec) → Run(volumeName, "", nodeName)   ← 只按 volume+node 去重
  否则（RWO）                      → Run(volumeName, "", "")          ← 连 nodeName 也不带
  ```
  **为什么**：RWO 卷同一时刻只能挂一个节点，键里带 nodeName 会允许「同时尝试挂到 A 和 B」；不带 nodeName 才能把 RWO 的跨节点重复 attach 也挡住。可多挂载（RWX）的卷才按节点分开去重。
- 这套机制保证 reconcile 反复触发时，同一卷操作不会并发打两次（否则 attach/detach 竞态会损坏挂载状态）。

### 6.6 SELinux 卷指标（补缺口）

SELinux 卷上下文相关指标在 `cache/desired_state_of_world_selinux_metrics.go`，共 **6 个 Counter**（三组 error/warning 配对）：

| 指标 | 含义 |
|---|---|
| `volume_manager_selinux_container_errors_total` | kubelet 算不出某容器的 SELinux context → Pod 起不来并重试（Help 注明：值可能大于实际容器数） |
| `volume_manager_selinux_container_warnings_total` | 同上但**当前被忽略**；当 `SELinuxMountReadWriteOncePod` 扩展到所有访问模式后会变成真 error |
| `volume_manager_selinux_pod_context_mismatch_errors_total` | 同一 Pod 的多个容器对同一卷声明了**不同** SELinux context → 起不来 |
| `volume_manager_selinux_pod_context_mismatch_warnings_total` | 同上但暂为 warning |
| `volume_manager_selinux_volume_context_mismatch_errors_total` | Pod 要的 SELinux context 与**已挂载卷**的 context 不一致 → 起不来 |

**共同点（Help 反复强调）**：error 类指标对应的 Pod 都会「起不来并持续重试」，所以**指标值可能超过实际的容器/Pod 数**（同一个 Pod 反复重试会累加），不能拿它当「失败容器数」读。

## 7. 验证与边界

### 7.1 代码回核（当前工作区 HEAD `b58559745824becd5d88c9aeda9a45c8e4b9d674`）

- `volume_manager.go`：`NewVolumeManager+0`、`vm.Run+0`、`vm.GetMountedVolumesForPod+0`、`pkg/kubelet/volumemanager/volume_manager.go#(*volumeManager).WaitForAttachAndMount+0`（定义行 :457）
- `reconciler.go`：`rc.Run+0`、`rc.reconcile+0`
- `reconciler_common.go`：`rc.unmountVolumes+0`、`rc.mountOrAttachVolumes+0`、`rc.expandVolume+0`、`rc.mountAttachedVolumes+0`、`rc.waitForVolumeAttach+0`、`rc.unmountDetachDevices+0`
- `reconstruct.go`：`rc.readyToUnmount+0`、`rc.reconstructVolumes+0`、`rc.cleanOrphanVolumes+0`、`rc.updateReconstructedFromNodeStatus+0`
- cache：`dsw.AddPodToVolume`、`dsw.PodExistsInVolume`（`desired_state_of_world.go`）；`asw.AddPodToVolume`、`asw.PodExistsInVolume`（`actual_state_of_world.go`）
- populator：`NewDesiredStateOfWorldPopulator+0`
- operationexecutor：`oe.AttachVolume+0`、`oe.MountVolume+0`、`oe.UnmountVolume+0`、`oe.DetachVolume+0`

> **勘误**：旧版本节把全部锚点钉在 `782c049` 并附绝对行号；本轮区间内 `reconciler_common.go` 各函数行号整体下移（`unmountVolumes` 155→214、`mountOrAttachVolumes` 176→280、`expandVolume` 201→321、`mountAttachedVolumes` 214→334、`waitForVolumeAttach` 239→359、`unmountDetachDevices` 280→400），`volume_manager.go` 亦漂移。现改为纯「符号+偏移」定位，不再受行号漂移影响。

### 7.2 生产实测

**未实测** `[待运行验证]`。调谐周期实际节奏、attach/mount 时序、在线扩容行为、重启重建耗时均为代码推断，未在真实节点观测卷挂载全过程。

### 7.3 已知缺口（较旧版收敛）

| 缺口 | 性质 | 本次状态 |
|---|---|---|
| reconcile 真实分支 | 旧版描述已过时 | **已补**（§4.1：`readyToUnmount` 门控、孤儿清理、节点状态回填） |
| reconstruct 重启重建 | 未深挖 | **已补**（§4.1 定位 + §5 时序；逐行重建逻辑未展开） |
| operationexecutor 并发去重 | **已补**（§6.5） | pendingOperations 按 (volume,pod,node) 三级键判重；RWO attach 不带 nodeName 才能挡跨节点重复 attach |
| 卷插件接口（CSI/in-tree） | 未深挖 | 未展开，见 [20-CSI存储插件](../sourceReader/20-CSI存储插件.md) |
| 卷扩容触发路径 | **已补**（见卷扩容节） | 挂载返回 FsResizeRequiredError 才触发；ExpandInUseVolume 也走 pendingOperations 去重；插件侧扩容见 20-CSI 篇 |
| SELinux 卷指标 | **已补**（§6.6） | 6 个 Counter（container/pod-mismatch/volume-mismatch 三组 error+warning）；error 值会因重试累加、大于实际数 |

#### 7.3.1 卷扩容的触发与执行路径（`reconciler_common.go`，补缺口）

在线扩容不是独立流程，而是**挂在 mountOrAttachVolumes 的错误分支上**——挂载时发现文件系统需要扩容才触发：

```text
mountOrAttachVolumes → mountAttachedVolumes
└── 调 mountVolume 尝试挂载，若返回 FsResizeRequiredError：
      else if cache.IsFSResizeRequiredError(err):                    reconciler_common.go:314
        fsResizeRequiredErr = err.(cache.FsResizeRequiredError)
        rc.expandVolume(logger, volumeToMount, CurrentSize)          :316
             └── operationExecutor.ExpandInUseVolume(volumeToMount, asw, currentSize)  :323
                  └── GenerateExpandInUseVolumeFunc → pendingOperations.Run   ← 走并发去重
```

**三个必保持的语义：**
1. **扩容由挂载错误触发，不是主动扫描**：`IsFSResizeRequiredError` 携带 `CurrentSize`——卷插件在挂载时发现「PVC 要的容量 > 文件系统当前容量」就返回这个错误，reconciler 据此发起在线扩容（expand-in-use）。
2. **扩容也走 pendingOperations**：`ExpandInUseVolume` 最终经 `GenerateExpandInUseVolumeFunc` → `pendingOperations.Run`，与 attach/mount 共用并发去重——同一卷不会同时扩容又挂载。
3. **非预期错误只记日志**：`expandVolume+0` 里 `err != nil && !isExpectedError(err)` 才打 Error；预期内的（如扩容进行中）不刷错误日志。
- **`continue` 跳过的分支**（`:302~311`）：volume 已从分配的 Pod spec 移除（含 kubelet 重启后重建为 VolumeMountUncertain 的），但还在 desiredStateOfWorld 里等容器终止——这种**跳过挂载**，因为其 Secret/ConfigMap watch 和 NodeAuthorizer 授权已被撤销，强行挂会失败并 back off UnmountVolume。

### 7.4 修改联动


- 改调谐循环/门控 → `rc.reconcile` / `rc.readyToUnmount` / `unmountVolumes` / `mountOrAttachVolumes`，同步本文 §4。
- 改重启重建 → `reconstructVolumes` / `cleanOrphanVolumes` / `updateReconstructedFromNodeStatus`，同步 §4.1、§5。
- 改双状态 → desired/actual state cache，同步 §3。
- 改卷执行 → operationexecutor，同步 §4.3。

**关联文档**：[09-kubelet同步循环](../sourceReader/09-kubelet同步循环.md)（kubelet 主循环）、[kubelet同步循环与PLEG](kubelet同步循环与PLEG.md)（SyncPod 等卷）、[20-CSI存储插件](../sourceReader/20-CSI存储插件.md)（CSI 卷）。

[总目录](../sourceReader/README.md)