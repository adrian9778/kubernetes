[上一篇](../sourceReader/21-设备插件与网络边界.md) · [总目录](../sourceReader/README.md) · [返回专题索引](../sourceReader/README.md#专题topics)

# ReplicaSet 副本控制

> **层级**：跨篇机制纵深专题——以 ReplicaSet 控制器为样本，把**基础控制器范式**讲透：informer 事件入队、worker 调谐、期望计数（expectations）、慢启动批量创建、并发删除、状态更新。这是理解所有 Kubernetes 控制器的样板。
>
> **代码基准**：`4df86306ddd3eec19d82d8a2fbf6e36d95a17f41`（2026-12-24），Go 1.27.5。全部锚点在当前 HEAD 复核（区间 `4df86306ddd3eec19d82d8a2fbf6e36d95a17f41`..HEAD` 非 docs 代码零改动）。（2026-12-24 刷新：全库 2755 锚点在 HEAD `4df86306ddd3eec19d82d8a2fbf6e36d95a17f41` 复核，✗0/?0；旧基准 `b58559745824becd5d88c9aeda9a45c8e4b9d674` 2026-12-15）
>
> **锚点记法**：函数内偏移以函数声明行为 **+0**，如 `rsc.manageReplicas+0`。
>
> **事实红线**：生产实测与代码推断分开标注；未实测项标 `[待运行验证]`。
>
> **与主线篇的关系**：[08-controller副本控制](../sourceReader/08-controller副本控制.md) 是浓缩版；本专题纵向展开副本控制的核心算法。Deployment 侧见 [Deployment滚动更新](deployment滚动更新.md)。

---

## 0. 结论速览

### 0.1 ReplicaSet 控制器做什么

把 `spec.replicas`（期望副本数）与实际活跃 Pod 数**对齐**：少了就建 Pod，多了就删 Pod。这是「**调谐循环（reconcile loop）**」范式的最小完整实现。

### 0.2 关键结论

1. **informer→queue→worker 三段式**：事件回调只入队（key），worker goroutine 取 key 后 `syncReplicaSet` 做全量调谐。
2. **expectations 抑制过早调谐**：记「已下发但 informer 还没观测到」的 create/delete 数，避免重复创建/删除。
3. **慢启动批量创建**：`slowStartBatch` 不是一次发 N 个请求，而是按指数扩批量（1→2→4…上限 burstReplicas）分批创建。
4. **并发删除**：删除时带 `deletionTimestamp` 的 Pod 仍算数（不等真正消失），避免重复删。
5. **状态回写**：`calculateStatus` 算 ready/available 副本数，`updateReplicaSetStatus` 回写。

### 0.3 核心算法一句话

```text
syncReplicaSet(key)
└── manageReplicas(rs, ...)
     ├── diff = spec.replicas - 活跃 Pod 数（考虑 expectations）
     ├── diff > 0 → slowStartBatch 创建 |diff| 个 Pod
     └── diff < 0 → getPodsToDelete 选 |diff| 个删
```

---

## 1. 生产视角：副本控制对外行为

### 1.1 用户操作与可见结果

| 操作 | 内部动作 | 可见结果 |
|---|---|---|
| `spec.replicas=3`（当前 0） | slowStartBatch 建 3 个 Pod | 3 个 Pod Pending→Running |
| `spec.replicas=1`（当前 3） | 删 2 个多余 Pod | 2 个 Pod 进 Terminating 后消失 |
| Pod 被手动删 | informer 观测到 → 重建 | 删掉的 Pod 很快被补回 |

### 1.2 可观测信号

- RS `status.replicas`/`readyReplicas`/`availableReplicas`。
- 事件：`SuccessfulCreate`/`SuccessfulDelete`。

### 1.3 一次真实操作示例

场景：RS 期望 3 副本，`minReadySeconds=30`。

| 步 | 动作 | 可见结果 |
|---|---|---|
| 1 | `spec.replicas: 3`（当前 0） | RS 入队 → worker 取 key |
| 2 | `syncReplicaSet`：expectations 满足、listPods=0 | `manageReplicas` 算 diff=+3 |
| 3 | `slowStartBatch(3, ...)` | 第 1 批建 1 个 → 成功翻倍建 2 个 → 共 3 个；发 `SuccessfulCreate`×3 |
| 4 | Pod 陆续 Ready | `status.readyReplicas` 逐个 +1 |
| 5 | 各 Pod Ready 满 30s | `status.availableReplicas` 才 +1（minReadySeconds 生效） |
| 6 | 手动删一个 Pod | informer 观测到 → 下轮 diff=+1 → 补建（expectations 抑制期间不重复建） |
| 7 | 缩到 `spec.replicas: 1` | diff=-2 → `getPodsToDelete` 排序取 2 个删（未调度/未 Ready/扎堆者先删） |

### 1.4 异常与边界

| 场景 | 行为 |
|---|---|
| 创建部分失败 | `slowStartBatch` 停止后续批次，剩余等下轮；`manageReplicasErr` 进 status → `ReplicaFailure` 条件 |
| expectations 未满足 | 本轮跳过调谐（等 informer 追上），避免重复创建/删除 |
| 带 `deletionTimestamp` 的 Pod | 仍算数占位，不重复删 |
| burstReplicas 上限 | 单轮最多建 burstReplicas 个，超出留到下轮 |

---

## 2. 开发视角：控制器骨架（informer→queue→worker）

### 2.1 `ReplicaSetController`（replica_set.go `ReplicaSetController+0`，:101）

持有 RS/Pod lister、indexer、`queue`（rate-limiting workqueue）、`syncHandler`、`expectations`、`podControl`、`burstReplicas`。

### 2.2 构造与装配（`NewReplicaSetController+0`，:168）

```text
NewReplicaSetController(...)
├── NewBaseController(...)：
│     ├── rsc.syncHandler = rsc.syncReplicaSet   NewBaseController+70 (:296)
│     └── 构造 controller.RealPodControl{...} 传入（装配 RealPodControl）
└── 注册 informer handler（Add/Update/Delete → enqueue key）
```

### 2.3 worker 循环（replica_set.go `rsc.worker+0`，:651 → `rsc.processNextWorkItem+0`，:656）

```text
worker(ctx)                                     rsc.worker+0
└── for processNextWorkItem(ctx)               rsc.processNextWorkItem+0
     ├── key = queue.Get()
     ├── syncHandler(key)（= syncReplicaSet）
     ├── 成功 → queue.Forget(key) + Done
     └── 失败 → queue.AddRateLimited(key)（指数退避）+ Done
```

---

## 3. 开发视角：调谐核心（`syncReplicaSet`）

### 3.1 `syncReplicaSet`（replica_set.go `rsc.syncReplicaSet+0`，:808）

```text
syncReplicaSet(ctx, key)
├── 拆 namespace/name
├── rsLister.ReplicaSets(ns).Get；NotFound → 清 expectations 后返回 (+23~+28)
├── expectations.SatisfiedExpectations(key)?   （抑制过早调谐）
│     └── 不满足 → 本轮跳过（等 informer 追上）
├── listPods（按 selector + ControllerRef 筛本 RS 的 Pod）
└── manageReplicas(rs, filteredPods)            rsc.manageReplicas+0 (:678)
```

### 3.2 期望计数 expectations（controller_utils.go）

`ControlleeExpectations`（controller_utils.go `ControlleeExpectations+0`，:271）记录「已下发但 informer 尚未观测到」的 create/delete 数（`add`/`del` 原子计数）。
- `SatisfiedExpectations`（`controller_utils.go` · `(r *ControllerExpectations) SatisfiedExpectations+0`）：add/del 都归零才算满足。
- **为什么必须：** informer 有延迟，刚下发 3 个 create，informer 可能还没看到——不抑制就会重复创建。

---

## 4. 开发视角：副本增删（`manageReplicas`）

### 4.1 `manageReplicas`（replica_set.go `rsc.manageReplicas+0`，:678）

```text
manageReplicas(rs, filteredPods)
├── 分类 Pod：activePods / terminatingPods
├── diff = spec.replicas - activePods（考虑 terminating 占位）
├── diff > 0（要建）：
│     └── slowStartBatch(diff, burstReplicas, fn)   slowStartBatch+0 (:944)
│           fn = podControl.CreatePods(...)          RealPodControl.CreatePods
├── diff < 0（要删）：
│     ├── getPodsToDelete(filteredPods, relatedPods, |diff|)   getPodsToDelete+0 (:998)
│     │     ↑ 选删除优先级（未调度优先、Ready 低的优先）
│     └── podControl.DeletePod(...)                   RealPodControl.DeletePod
└── 返回 manageReplicasErr（供 calculateStatus）
```

### 4.2 慢启动批量创建（`slowStartBatch+0`，:944）

```text
slowStartBatch(count, initialBatchSize, fn)
├── remaining = count
├── 并发度从 initialBatchSize 起，每成功一批翻倍（1→2→4→…上限 burstReplicas）
├── 每批调 fn 并发建 Pod
└── 任一失败 → 停止后续批次（剩余不建，等下轮调谐）
```
**为什么慢启动：** 避免一次性建大量 Pod 打爆 apiserver；初期小批量探测（如有调度问题早发现），稳定后放大并发。

### 4.3 删除选择（`getPodsToDelete+0`，:998）

删哪些 Pod 由 `getPodsToDelete+0` 排序后取前 `diff` 个决定。排序器是 `controller.ActivePodsWithRanks.Less`（`controller_utils.go` · `ActivePodsWithRanks.Less+0`），`getPodsToDelete` 先用 `getPodsRankedByRelatedPodsOnSameNode` 给每个 Pod 打 rank（= 同节点上同 RS 的活跃 Pod 数），再 sort。

**订正**：旧版本节漏了 `pod-deletion-cost` 这一档，且把第 5 档写成「Ready 时间晚的优先」。真实优先级（`Less` 依次比较，前者更该删）：

| 序 | 判据 | 含义 |
|---|---|---|
| 1 | **未调度 < 已调度** | `Spec.NodeName` 为空者先删（还没落到节点，删了不浪费已调度资源） |
| 2 | **PodPending < PodUnknown < PodRunning** | 按 phase 序数升序 |
| 3 | **未 Ready < Ready** | 未就绪者先删 |
| 4 | **pod-deletion-cost 低者优先** | 读 `pod-deletion-cost` annotation（`PodDeletionCost` feature gate），用户可用它保住特定 Pod |
| 5 | **同节点扎堆多者优先（rank 大者先删）** | `Rank[i] > Rank[j]` 时 i 先删——把挤在同一节点的副本打散 |
| 6 | **Ready 时间晚者优先** | 都 Ready 时，最晚 Ready 的先删（保住已 Ready 最久的） |

- 若 `diff >= len(filteredPods)`（全删）则**不排序**，直接取全部（`getPodsToDelete` 首个 if）。
- 排序后还会 `reportSortingDeletionAgeRatioMetric` 上报「被删 Pod 年龄 / 最年轻 Ready Pod 年龄」比值指标。

### 4.4 Pod 创建/删除的实际实现（`RealPodControl`）

`RealPodControl`（controller_utils.go `RealPodControl+0`，:492）：
- `RealPodControl.CreatePods+0`：构造 Pod（template + ControllerRef）→ POST apiserver。
- `RealPodControl.DeletePod+0`：DELETE apiserver（带优雅删除）。

---

## 5. 开发视角：状态回写

### 5.1 `calculateStatus`（replica_set_utils.go `calculateStatus+0`，:96）

算 `replicas`（活跃）、`readyReplicas`、`availableReplicas`，以及 `conditions`（如 `ReplicaFailure`）。

- **`replicas` = `len(activePods)`**（不含 terminating；terminating 单独记 `terminatingReplicasCount`）。
- **`readyReplicas`**：`IsPodReady` 为真的活跃 Pod 数。
- **`availableReplicas`**：**须过 minReadySeconds**——`podutil.IsPodAvailable(pod, rs.Spec.MinReadySeconds, now)`，即 Pod 除 Ready 外，其 ready condition 还要持续满 `minReadySeconds` 才算 available（`calculateStatus+0` 内循环）。这就是「滚动更新后等一会儿才算可用」的来源。
- 还有兜底：`diff = len(activePods) - spec.Replicas < 0` 时的处理分支（`calculateStatus+0` 内）。

### 5.2 `updateReplicaSetStatus`（replica_set_utils.go `updateReplicaSetStatus+0`，:41）

把新 status 回写 apiserver（仅当变化时 PATCH）。`NewReplicaSetCondition+0`（:147）构造 condition。

---

## 6. 全链路时序（扩容 0→3）

```text
spec.replicas=3
└── informer 观测 RS → enqueue key
     └── worker → processNextWorkItem
          └── syncReplicaSet (:808)
               ├── expectations.SatisfiedExpectations
               ├── listPods → 0 个活跃
               └── manageReplicas (:678)
                    └── diff=+3 → slowStartBatch (:944) 指数批量
                         └── RealPodControl.CreatePods ×3
                              └── 3 个 Pod 创建 → 下轮调谐 calculateStatus (:96) 回写 status
```

---

## 7. 验证与边界

### 7.1 代码回核

本专题所有「符号+偏移」均在当前 HEAD `b58559745824becd5d88c9aeda9a45c8e4b9d674` 复核（源码根 `pkg/controller/replicaset/`）：
- `replica_set.go`：`ReplicaSetController+0`、`NewReplicaSetController+0`、`NewBaseController+0`（`syncHandler = rsc.syncReplicaSet` 在 `+70`）、`rsc.worker+0`、`rsc.processNextWorkItem+0`、`rsc.manageReplicas+0`、`rsc.syncReplicaSet+0`、`slowStartBatch+0`、`getPodsToDelete+0`
- `rsc.worker+0`（:651）、`rsc.processNextWorkItem+0`（:656）、`rsc.manageReplicas+0`（:678）、`rsc.syncReplicaSet+0`（:808）
- `slowStartBatch+0`（:944）、`getPodsToDelete+0`（:998）
- `replica_set_utils.go`：`updateReplicaSetStatus+0`、`calculateStatus+0`、`NewReplicaSetCondition+0`、`IsPodAvailable` 判定（minReadySeconds）
- `controller_utils.go`：`ControlleeExpectations+0`、`(r *ControllerExpectations) SatisfiedExpectations+0`、`RealPodControl+0`、`RealPodControl.CreatePods+0`、`RealPodControl.DeletePod+0`、`ActivePodsWithRanks.Less+0`

### 7.2 生产实测

**未实测** `[待运行验证]`。慢启动实际批次节奏、expectations 抑制窗口、删除选择优先级均为代码推断，未在真实集群观测创建时序与选择结果。

### 7.3 已知缺口

| 缺口 | 性质 | 说明 |
|---|---|---|
| getPodsToDelete 完整优先级 | 未逐行读 | 各删除理由（scale-down、node 缩容、Pod 被驱逐等）权重细节未展开 |
| scheduling 集成（PodGroup） | **已补**（§7.4） | workload/podGroup lister 注入；manageReplicas 注入 SchedulingGroup；MixedSchedulingGroup 防混跑 |
| consistencyStore | **已补**（§7.4） | StaleControllerConsistency gate；OnWrite 记 RS 维度 Pod RV（读己之写）；关闭时 Noop |
| minReadySeconds | **已补**（§5.1） | available 判定走 IsPodAvailable(pod, MinReadySeconds, now) |

### 7.4 修改联动

- 改创建节奏 → `slowStartBatch`，同步本文 §4.2。
- 改删除选择 → `getPodsToDelete`，同步 §4.3。
- 改抑制逻辑 → `SatisfiedExpectations`，同步 §3.2。

### 7.5 consistencyStore 与 PodGroup gang 调度集成（补缺口）

#### consistencyStore——读己之写的一致性记录（补缺口）

构造时按 `StaleControllerConsistencyReplicaSet` feature gate 二选一（`replica_set.go:177~198`）：
```text
gate 开启 → consistencyStore = NewConsistencyStore({pod, replicaSet: 两个 informer store})
            podWriteCallback = func(pod, rs):
                rs == nil → return
                consistencyStore.WroteAt({ns, rs.Name}, rs.UID, podGroupResource, pod.ResourceVersion)
gate 关闭 → NewNoopConsistencyStore()
```
- **作用**：每次 CreatePods/DeletePod 经 `RealPodControl.OnWrite: podWriteCallback` 回调，记录「这个 RS 最近写到的 Pod RV」——用于判断「我写的改动 informer 是否已经观测到」（读己之写，read-after-write），避免 expectations 之外的过早调谐。
- **键是 RS（不是 Pod）**：`WroteAt` 记的是 `rs.Name`/`rs.UID` + `pod.ResourceVersion`——按 owner 维度记录，因为调谐是按 RS 触发的。
- `NoopConsistencyStore` 让 gate 关闭时零开销。

#### PodGroup / Workload gang 调度集成（补缺口）

RS 控制器可持有 `workloadLister` + `podGroupLister`（`replica_set.go:139~141`），**仅在 `WorkloadWithDeployment` 类 gate 启用时注入**（`:167` 注释）。集成路径：

```text
addSchedulingInformers(workloadInformer, podGroupInformer)        :218
manageReplicas(ctx, activePods, rs, podGroup *schedulingv1beta1.PodGroup)   :680
├── diff < 0（要建 Pod）时：
│   ├── 若 podGroup != nil 且存在 activePod 缺 SchedulingGroup：
│   │     发 MixedSchedulingGroup Warning 事件 + podGroup = nil      :713~719
│   │       ↑ 注释：避免混跑「有/无 schedulingGroup」的 Pod——对 gang 调度尤其致命，
│   │         因为 PodGroup 永远到不了 minCount
│   └── podGroup != nil → 深拷贝模板，注入
│         t.Spec.SchedulingGroup = &PodSchedulingGroup{PodGroupName: &podGroup.Name}   :727
│     （不改 stored template，只改本次创建用的副本）
└── 再走 slowStartBatch 创建
```

**三个必保持的语义：**
1. **不混跑**：同一 RS 的活跃 Pod 若有的带 SchedulingGroup、有的不带，新建的会 `podGroup = nil`（不带 gang），并发 Warning——否则 PodGroup 的 minCount 永远凑不齐，gang 调度死锁。
2. **不改 stored template**：注入 SchedulingGroup 用 `rs.Spec.Template.DeepCopy()`（`:726`），避免反写 RS 对象触发新一轮 update。
3. **这是 v1beta1 调度 API**（`schedulingv1beta1.PodGroup`/`PodSchedulingGroup`）——属 gang/批调度扩展，非核心调度。

> 与 `consistencyStore` 的关系：两者都是 `StaleControllerConsistency*` / `WorkloadWithDeployment` 类 gate 控制的可选增强，gate 关闭时分别退化为 Noop / 不注入。

### 7.6 基准核对说明（2026-12-15，HEAD `b58559745824becd5d88c9aeda9a45c8e4b9d674`）

旧基准 `master@782c049`（2026-11-19）→ `b58559745824becd5d88c9aeda9a45c8e4b9d674` → 当前 HEAD `b58559745824becd5d88c9aeda9a45c8e4b9d674`。replicaset/replication 副本控制链路在整个漂移区间**零改动**（`b58559745824becd5d88c9aeda9a45c8e4b9d674`..HEAD` 非 docs 代码 0 文件），全部锚点 def 行经当前 HEAD grep 复核与本文记法一致。本轮除更新基准外，还订正 §4.3 删除优先级（漏 pod-deletion-cost、rank 档写错）、补 §5.1 minReadySeconds availability、加 §1.3 例子与 §1.4 异常边界。

抽查锚点及 def 行（`codegraph_explore` 返回的 def 行号，与 verify 工具的 `offset` 子命令一致）：

| 锚点 | 文件 | def 行 |
|---|---|---|
| `ReplicaSetController+0` | `pkg/controller/replicaset/replica_set.go` | 101 |
| `NewReplicaSetController+0` | 同上 | 168 |
| `NewBaseController+0`（`syncHandler=rsc.syncReplicaSet` 在 `+70`，即 :296） | 同上 | 226 |
| `rsc.worker+0` / `rsc.processNextWorkItem+0` | 同上 | 651 / 656 |
| `rsc.manageReplicas+0` | 同上 | 678 |
| `rsc.syncReplicaSet+0` | 同上 | 808 |
| `slowStartBatch+0` | 同上 | 944 |
| `getPodsToDelete+0` | 同上 | 998 |
| `updateReplicaSetStatus+0` / `calculateStatus+0` / `NewReplicaSetCondition+0` | `pkg/controller/replicaset/replica_set_utils.go` | 41 / 96 / 147 |
| `ControlleeExpectations+0` / `SatisfiedExpectations+0` | `pkg/controller/controller_utils.go` | 271 / 196 |
| `RealPodControl+0` / `RealPodControl.CreatePods+0` / `RealPodControl.DeletePod+0` | 同上 | 492 / 550 / 629 |

说明：`RealPodControl`/`podControlAdapter` 为 `sr_tools.py` 已知假阳性来源；本文锚点以 `codegraph_explore` 为准。基准更新后 `verify` 结果 ✗=0（无新增失效），遗留的 `?` 为同名符号/同名文件歧义（如 `replica_set.go` 在 `pkg/controller/replicaset/` 与 `test/e2e/apps/` 各一份、`slowStartBatch`/`calculateStatus` 跨包同名），非失效，语义归属已在正文用文件名限定。

**关联文档：** [08-controller副本控制](../sourceReader/08-controller副本控制.md)（浓缩版）、[12-deployment控制器](../sourceReader/12-deployment控制器.md)（Deployment 侧）、[deployment滚动更新](deployment滚动更新.md)（滚动）、[workqueue机制](workqueue机制.md)（控制器队列）。

[总目录](../sourceReader/README.md)
