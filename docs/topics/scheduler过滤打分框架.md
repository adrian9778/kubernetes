[上一篇](../sourceReader/21-设备插件与网络边界.md) · [总目录](../sourceReader/README.md) · [返回专题索引](../sourceReader/README.md#专题topics)

# scheduler 过滤打分框架

> **层级**：跨篇机制纵深专题——把 kube-scheduler 调度周期里的**过滤（Filter）与打分（Score）插件框架**讲透：扩展点接口、frameworkImpl 执行器、候选集缩小→逐节点过滤→打分归一化→选节点的完整链路。
>
> **代码基准**：`4df86306ddd3eec19d82d8a2fbf6e36d95a17f41`（2026-12-24），Go 1.27.5。全部锚点在当前 HEAD 复核。区间 `4df86306ddd3eec19d82d8a2fbf6e36d95a17f41`..HEAD` 非 docs 代码零改动。（2026-12-24 刷新：全库 2755 锚点在 HEAD `4df86306ddd3eec19d82d8a2fbf6e36d95a17f41` 复核，✗0/?0；旧基准 `b58559745824becd5d88c9aeda9a45c8e4b9d674` 2026-12-15）
> **路径勘误**：扩展点接口在 **`staging/src/k8s.io/kube-scheduler/framework/interface.go`**（1179 行），不在 `pkg/scheduler/framework/interface.go`（该文件仅 560 行、无这些接口）。运行时执行器 `frameworkImpl` 在 `pkg/scheduler/framework/runtime/`。
>
> **锚点记法**：函数内偏移以函数声明行为 **+0**，如 `f.RunFilterPlugins+0`。
>
> **事实红线**：生产实测与代码推断分开标注；未实测项标 `[待运行验证]`。
>
> **与主线篇的关系**：[07-scheduler调度与绑定](../sourceReader/07-scheduler调度与绑定.md) §2.3 是浓缩版；本专题纵向展开过滤打分的插件执行语义。抢占见 [调度器抢占-preemption](调度器抢占-preemption.md)（PostFilter 扩展点）。

---

## 0. 结论速览

### 0.1 调度周期两阶段

一次 `SchedulePod`（`algorithm.go` · `SchedulePod+0`）分两阶段：
1. **过滤（Filter）**：从全部节点里筛出**可行节点集**（资源/端口/亲和/污点/卷都满足）。对应扩展点 PreFilter → Filter → PostFilter。
2. **打分（Score）**：给可行节点打分，选**最高分**节点。对应扩展点 PreScore → Score。

### 0.2 关键结论

1. **框架驱动**：过滤打分不是硬编码，而是**插件框架**——每个维度（资源、端口、亲和…）是一个插件，实现对应扩展点接口，frameworkImpl 执行器统一调度。
2. **PreFilter 可缩小候选集**：PreFilter 可返回节点子集（如 volume node affinity 限定），后续 Filter 只跑子集。
3. **过滤可并行**：`findNodesThatPassFilters` 用 `parallelize` 并行评估节点，结果聚合进 diagnosis。
4. **打分 = 插件分 × 权重 求和**：每个 Score 插件返回 0-100 分，按配置权重加权，`TotalScore` 求和，选最高分（平局按 `Randomizer` 字段打破，见 §3.7）。
5. **单可行节点跳过打分**：只有 1 个可行节点（或 firstFit）时直接返回，跳过打分阶段。

### 0.3 扩展点一览（本专题覆盖 ★）

| 扩展点 | 接口 | 阶段 | 作用 |
|---|---|---|---|
| PreFilter ★ | `PreFilterPlugin`（staging `interface.go`:539） | 过滤前 | 一次预处理 + 可缩小候选集 |
| Filter ★ | `FilterPlugin`（staging `interface.go`:568） | 过滤 | 逐节点判断可行/不可行 |
| PostFilter ★ | `PostFilterPlugin`（staging `interface.go`:597） | 过滤失败后 | 抢占（见抢占专题） |
| PreScore ★ | `PreScorePlugin`（staging `interface.go`:657） | 打分前 | 一次预处理（如算节点亲和权重） |
| Score ★ | `ScorePlugin`（staging `interface.go`:678） | 打分 | 逐节点打 0-100 分 |
| Reserve | `ReservePlugin`（staging `interface.go`:695） | 选定后 | 预留资源（失败回滚） |
| Permit | `PermitPlugin`（staging `interface.go`:739） | 绑定前 | 批准/拒绝/等待 |
| PreBind | `PreBindPlugin`（staging `interface.go`:711） | 绑定前 | 预绑定准备（如 PV 绑定） |
| Bind | `BindPlugin`（staging `interface.go`:752） | 绑定 | 写 apiserver binding |
| PostBind | `PostBindPlugin`（staging `interface.go`:728） | 绑定后 | 清理/通知 |

---

## 1. 生产视角：一次调度可见什么

### 1.1 调度的输入输出

- **输入**：一个待调度 Pod（来自 PriorityQueue）+ 当前节点快照（`SnapshotSharedLister`）。
- **输出**：一个选定的 nodeName，经 `bind` 插件 POST `/api/v1/namespaces/<ns>/pods/<name>/binding` 写入 apiserver（持久化 `spec.nodeName`）。
- **失败**：无可行节点 → `FitError`（含 diagnosis）→ 触发 PostFilter（抢占）或标 Unschedulable。

### 1.2 可观测信号

- 事件 `Scheduled`（reason=Binding）/ `FailedScheduling`（Warning）。
- `FitError` 的 message 列出所有节点被哪些 Filter 插件拒绝（排障关键）。

---

## 2. 开发视角：过滤阶段

### 2.1 入口 `SchedulePod`（`algorithm.go` · `SchedulePod+0`）

```text
SchedulePod(ctx, fw, state, podInfo)
├── findNodesThatFitPod(...)            过滤：筛可行节点集（[]NodeWithRank）
├── 无可行节点 → FitError（触发 PostFilter/抢占）
├── 1 个可行节点 或 firstFit → 按 Rank 选最优直接返回（跳过打分，+24）
└── prioritizeNodes(..., feasibleNodes)  打分：选最高分节点（+42）
```

### 2.2 `findNodesThatFitPod`（`algorithm.go` · `a.findNodesThatFitPod+0`）

返回 `([]NodeWithRank, *Diagnosis, nodeHint string, error)`——比早期版本多带一个 `nodeHint`（来自批处理模块的提示节点）。

```text
findNodesThatFitPod(ctx, fw, state, podInfo)
├── prefilterNodes（+2）：
│     └── RunPreFilterPlugins（`runtime/framework.go` · `f.RunPreFilterPlugins+0`）
│           └── 可返回节点子集（缩小候选集），另返回 pluginsWithNodes 集合
├── 批处理启用时取 nodeHint（+12）
├── 有 nominatedNodeName / nodeHint → evaluateNominatedNode（+27）先试单一候选节点
├── getCandidateNodes（+37）：从 PreFilter 结果取候选集
├── findNodesThatPassFilters（+44）→ 见 §2.3
└── filterWithExtenders（+56）：HTTP extender 再过滤一轮
```

### 2.3 `findNodesThatPassFilters`（`algorithm.go` · `a.findNodesThatPassFilters+0`）

签名：`(ctx, fw, state, pod, diagnosis, nodes []fwk.NodeInfo, numNodesToFind int32, allowRankNodes bool) → ([]NodeWithRank, error)`。

```text
findNodesThatPassFilters(ctx, fw, state, pod, diagnosis, nodes, numNodesToFind, allowRankNodes)
├── allowRankNodes && PodGroup 调度周期 && 多节点 → RunRankNodesPlugins（+22）重排节点
├── 无 Filter 插件 → 直接取前 numNodesToFind 个 ranked 节点返回（+37）
├── parallelize over nodes（并行评估，+46 起）
│     └── nodeFilterCoordinator 协调：找到足够可行节点 / 命中更高 rank 即提前取消
│     └── RunFilterPluginsWithNominatedPods（调用点，`findNodesThatPassFilters+57`）
│           ↑ 定义 `runtime/framework.go` · `f.RunFilterPluginsWithNominatedPods+0`）
├── 每节点聚合 Filter 结果（可行 / 被哪个插件拒绝）
└── 结果进 diagnosis（FitError 时列出拒绝原因）
```

### 2.4 `RunFilterPluginsWithNominatedPods`（`runtime/framework.go` · `f.RunFilterPluginsWithNominatedPods+0`）

带 nominated pod 重跑 Filter（抢占场景下，节点上可能有「假定被驱逐」的 pod，需模拟其移除后重判）。内部调 `RunFilterPlugins`（`runtime/framework.go` · `f.RunFilterPlugins+0`）逐个跑 Filter 插件：
```text
RunFilterPlugins(ctx, state, pod, nodeInfo)
└── for _, pl := range filterPlugins:
     ├── st = pl.Filter(ctx, state, pod, nodeInfo)   逐插件判断
     └── 任一插件返回 Unschedulable → 该节点不可行
```

---

## 3. 开发视角：打分阶段

### 3.1 `prioritizeNodes`（`schedule_one.go` · `prioritizeNodes+0`）

签名：`(ctx, fw, state, pod, rankedNodes []framework.NodeWithRank) → ([]fwk.NodePluginScores, error)`——吃的是带 Rank 的节点，不再单独传 minRank。

```text
prioritizeNodes(ctx, sched, fw, state, pod, rankedNodes)
├── InPlacePodVerticalScalingSchedulerPreemption 未 deferred 才取 extenders（+9）
├── 按 minRank 过滤最低排名节点（+14～+27）
├── 无 extender 且无 Score 插件 → 全部给 TotalScore=1 返回（+31）
├── RunPreScorePlugins（`runtime/framework.go` · `f.RunPreScorePlugins+0`）（+43）
├── RunScorePlugins（`runtime/framework.go` · `f.RunScorePlugins+0`）（+49）
│     └── 返回 nodesScores（每节点每插件分 + TotalScore）
├── 归一化 + 汇总 extender 分数（+64～，extender 并发跑 goroutine 池）
└── 返回 nodesScores（供 selectHost 选最高分）
```

### 3.2 `RunScorePlugins`（`runtime/framework.go` · `f.RunScorePlugins+0`）

```text
RunScorePlugins(ctx, state, pod, nodes) → []NodePluginScores
├── for each Score plugin (并行):
│     ├── pl.Score(ctx, state, pod, nodeInfo) → 0-100 分 per node
│     └── NormalizeScore（可选归一化到 0-100）
└── 汇总：每节点 TotalScore = Σ (插件分 × 权重)
```

**打分公式：** `TotalScore(node) = Σ_plugin (Score_plugin(node) × Weight_plugin)`。选 `TotalScore` 最大的节点；平局按 `Randomizer` 字段打破（建堆时比较，见 §3.7 订正）。

### 3.3 打分阶段的关键点

- **PreScore 可提前算权重**：如 `NodeAffinity` 的 Preferred 表达式权重在 PreScore 一次性算好，Score 时复用。
- **归一化**：Score 插件原始分可能不在 0-100，`NormalizeScore` 统一到 0-100 再加权。
- **跳过打分**：单可行节点或 firstFit 直接返回（`algorithm.go` `SchedulePod+0` 内）。
- **选节点**：打分结果经 `framework.NewSortedScoredNodes(priorityList)` 建堆，`Pop()` 取最高分——早期版本的 `selectHost` 已由此取代。

### 3.4 SignPlugin 与 OpportunisticBatching（补旧版缺口）

这是「过滤打分结果缓存复用」机制（KEP-5598，feature gate `OpportunisticBatching`，默认关闭）。核心思路：**签名相同的一批 Pod，上一个的过滤/打分结果可以给下一个当提示，省掉重复的逐节点评估。**

**签名怎么来（`SignPlugin`，staging `kube-scheduler/framework/interface.go` · `SignPlugin`）：**
- 每个 Filter/Score 类插件实现 `SignPod(ctx, pod) → ([]SignFragment, *Status)`，返回若干签名片段。
- 框架把所有插件的片段合并成**一个 `PodSignature`**（`type PodSignature []byte`）——同一 key 的片段只取一个。
- `SignPod` 的 Status：`Success` 可签名；`Unschedulable` 拒签（该 Pod 不参与批处理优化）；`Error` 意外错误（照常调度，只记日志）。
- **硬约束**：若某个启用的 Filter/PreFilter/Score/PreScore 插件**没实现** `SignPlugin`，则**对所有 Pod 关闭批处理**（`IsBatchingDisabled()`）。
- **RankNodes 插件也纳入签名硬约束（1.39 窗口提交 `9491b5dd6a` "Sign pods for RankNodes plugins"，2026-11-19，不在 v1.38.0-rc.1）**：`computeBatchablePlugins`（`pkg/scheduler/framework/runtime/framework.go`）把 `rankNodesPlugins` 也加进 `candidatePlugins`——即**RankNodes 插件没实现 `SignPlugin` 同样会关掉批处理**。同时 `computeBatchablePlugins` 的调用点被**移到 RankNodes/PostFilter 装配之后**（原在 `NewFramework` 里 GenericWorkload 分支之前），保证 `f.rankNodesPlugins` 已填充。`DefaultPreemption` 是唯一的 RankNodes 插件，它实现了 `SignPod` 但**返回 `(nil, nil)`**（`default_preemption.go` 新增 `var _ fwk.SignPlugin = &DefaultPreemption{}`）——注释明确：**节点秩依赖 `PodGroupPreemptionState` 而非单个抢占 Pod 的属性**，所以不贡献签名片段。

**批处理开关（`algorithm.go` · `SchedulePod+0` 内，batchingEnabled 判定处）：**
```text
cycleProvider != nil
  && featureGate.OpportunisticBatching 开启
  && !framework.IsBatchingDisabled()
```

**缓存的写入与读取（`pkg/scheduler/framework/runtime/batch.go`）：**

| 环节 | 锚点 | 作用 |
|---|---|---|
| 存结果 | `OpportunisticBatch.StoreScheduleResults+0` | 调度完成后存「签名 + 提示节点 + 排序后的候选节点」 |
| 取提示 | `OpportunisticBatch.GetNodeHint+0` | 下一个同签名 Pod 先试上一个选中的节点 |
| 兼容判定 | `OpportunisticBatch.batchStateCompatible+0` | 签名/周期数不匹配则丢弃缓存状态 |
| 复核候选 | `OpportunisticBatch.refreshHintCandidates+0` | 重查上一个节点是否仍可行 |

**`GetNodeHint` 的真实语义（`OpportunisticBatch.GetNodeHint+0`，注释明确）：**
1. 缓存只对**连续的、签名相同**的 Pod 生效（同一 PodGroup 调度周期的 Pod 也算）。
2. 先**重查上一个选中的节点**：若仍可行，重打分后与缓存候选一起竞争；不可行则**原样复用缓存排序**。
3. 否则从缓存的有序候选里 `Pop()` 一个作为 hint 返回。
4. 用不上就返回 `""` 并**丢弃状态**（避免后续 Pod 反复撞同一个不可用状态）。

**hint 如何影响主链路（`algorithm.go` `findNodesThatFitPod+0`）：**
- 取到 `nodeHint` → 与 `nominatedNodeName` 一起走 `evaluateNominatedNode`（`algorithm.go` · `evaluateNominatedNode+0`）**先试这一个候选节点**，可行则直接用它，跳过全量过滤。
- `StoreScheduleResults` 在 `SchedulePod+0` 的两个收尾点调用（`SchedulePod+0` 内两处调用点：跳过打分的快路径、打分后路径）。若 hint 命中（`hintedNode == chosenNode`）则**不覆盖缓存**，只计 `BatchAttemptHintUsed` 指标。

**对生产的含义**：批处理命中率越高，逐节点 Filter/Score 越少；代价是每个调度周期多一次 `SignPod` 调用，且缓存状态需随 Pod/周期变化失效。默认关闭，开启前须确认所有 Filter/Score 插件都实现了 `SignPlugin`（否则整体退化为关闭）。

---

### 3.6 并行过滤的 goroutine 池（`parallelize`，补缺口）

过滤阶段的并行不是无界 goroutine，而是 `Parallelizer`（`pkg/scheduler/framework/parallelize/parallelism.go`）：

```text
DefaultParallelism = 16                          parallelism.go · Const:DefaultParallelism
Until(ctx, pieces, doWorkPiece, operation)       Parallelizer.Until+0
├── chunkSize = chunkSizeFor(pieces, parallelism)
│     = max(1, min(√n, n/parallelism + 1))       ← 兼顾 CPU 利用率与分块开销
├── workers = numWorkersForChunkSize(parallelism, pieces, chunkSize)
│     = min(chunks, parallelism)                 ← 分块数不足时不开满
└── workqueue.ParallelizeUntil(ctx, parallelism, pieces, doWorkPiece, WithChunkSize(chunkSize))
```

- **池大小 = `DefaultParallelism(16)`**（`NewParallelizer(p)` 可覆盖），不是按节点数无限扩。
- **chunkSize 是 `√n` 与 `n/parallelism+1` 取小再与 1 取大**——节点少时分块小、节点多时按 parallelism 均分，保证 CPU 吃满又不产生过多分块。
- `workers = min(chunks, parallelism)`：节点数很少（chunks < 16）时只起 chunks 个 worker，不空转。
- 每次 `Until` 用 `metrics.Goroutines.WithLabelValues(operation)` 一次性 `Add(+workers)`/`defer Add(-workers)` 记 goroutine 数（注释：一次 Add 比每 piece Inc/Dec 高效，对 affinity/topology spreading/preemption 都有提升）。

### 3.7 选节点排序：`NewSortedScoredNodes` / `NewSortedRankedNodes` 建堆（补缺口） 

打分结果不是排序数组，而是**按 `TotalScore` 建的最大堆**（`pkg/scheduler/framework/sorted_nodes.go`）。当前 master 上这个堆改成了**二维堆**：除分数外可携带每个节点的 rank（秩），排序时**先看 rank、后看分数**——这是给 PodGroup 组合调度的 RankNodes 插件用的（见 §3.8）。

```text
NewSortedScoredNodes(nodeScoreList)   NewSortedScoredNodes+0（定义行 :33）
└── return NewSortedRankedNodes(nodeScoreList, nil)   ← ranks=nil：退化为纯分数堆
                                          （定义行 :41）

NewSortedRankedNodes(nodeScoreList, ranks)
├── ranks != nil 且 len(ranks) != len(nodeScoreList)
│       → panic("ranks length (%d) must match nodeScoreList length (%d)")
├── h := nodeScoreHeap{scores: nodeScoreList, ranks: ranks}   ← 结构与切片分离
└── heap.Init(&h)                                              O(n) 建堆，非 O(n log n) 排序

nodeScoreHeap.Less(i,j)     nodeScoreHeap+0（定义行 :75），Less+0（定义行 :85）
├── ranks != nil 且 ranks[i] != ranks[j] → ranks[i] < ranks[j]  ← rank 小者优先（秩升序）
└── 否则 → TotalScore 大者优先；相等时 → Randomizer 大者优先   ← 平局打破不是 rand.Int

Swap(i,j)  Swap+0（定义行 :92）：同步交换 scores 与 ranks
Push(x)    Push+0（定义行 :99）：ranks != nil 时 panic——带秩堆只能 heap.Init 灌入
Pop()      sortedNodeScores.Pop+0（定义行 :50）：heap.Pop → 取最高分（最低秩）节点
Ranked()   sortedNodeScores.Ranked+0（定义行 :58）：返回 s.nodes.ranks != nil
```

**为什么 ranks 与 scores 拆成两个切片，而不是塞进同一个结构体**：`nodeScoreHeap` 的注释写得很直接——**ranks 单独存，是为了让最常见的「不排名」场景能继续直接用调用方的切片**（`nodeScoreList` 就地当堆，零拷贝）。ranks 只在 PodGroup 调度周期且允许带秩时才有值；其余情况保持 `ranks == nil`，堆比较器里那个 `if h.ranks != nil` 判断就走老路径，**分数堆的行为与以前完全一致**。这也是 `NewSortedScoredNodes` 没有改签名、内部改成调 `NewSortedRankedNodes(list, nil)` 的原因。

**订正**：本篇早先记的「平局用 `Randomizer`（`rand.Int`）打破」不够准确——当前代码是**堆比较器里直接比 `Randomizer` 字段**（`nodeScoreHeap.Less+0`：`TotalScore` 相等则比 `h[i].Randomizer > h[j].Randomizer`）。`Randomizer` 是打分阶段预先算好挂在每个 `NodePluginScores` 上的值，建堆时只是取用，不是 `Pop` 时再掷骰子。**新增要点**：本工作区 HEAD（`v1.39.0-alpha.0-519-g4df86306ddd`）上 `Randomizer` 的比较**只在同一秩内生效**——不同秩的节点直接按秩定胜负，分数再高也排不上去。

**`Randomizer` 的非-extender 路径补齐（1.39 窗口提交 `3b7ea6c29b3` "Add tie-breaker to non-extender node scores"，2026-12-18，不在 v1.38.0-rc.1）**：打分出口 `prioritizeNodes`（`pkg/scheduler/schedule_one.go`）原来只在**extender 参与**时给 `NodePluginScores.Randomizer` 赋 `rand.Int()`（挂在 `allNodeExtendersScores` 命中分支里）；现在改成**无条件统一在末尾遍历 `nodesScores` 给每个元素赋 `Randomizer`**（`:770-773`）——不再依赖「该节点有没有 extender 分数」。语义：**纯框架打分（无 extender）的平局打破也真正生效了**——此前这类节点的 `Randomizer` 恒为 0，堆比较器比 `Randomizer` 时所有平局节点相等、退化成「建堆/遍历顺序决定」，并非随机。注意这是**打分入口（`:682`）另一处**：无 Score 插件且无 extender 时走 `TotalScore=1, Randomizer=rand.Int()` 的短路径，本就已赋；受影响的是「有 Score 插件、无 extender」的中间形态。
- `UnorderedList+0`：返回堆内原始顺序（非按分排序）的拷贝，注释提醒**只拷外层切片**、内层 `Scores` 仍与堆共享，调用方不得改。
- **`Push` 在带秩堆上会 panic**：`nodeScoreHeap.Push+0` 先判 `if h.ranks != nil { panic("nodeScoreHeap.Push is not supported for ranked nodes") }`。原因是带秩堆由 `heap.Init` 一次性灌入并靠 `Less`/`Swap` 维持 ranks 与 scores 的平行关系，中途 push 只能拿到分数、没有对应的 rank，强行推入会破坏平行对齐。带秩堆**只增不推**——要么整批重建，要么直接 panic 让错误暴露。

### 3.8 RankNodes 扩展点（PodGroup 调度周期，补缺口）

PodGroup/gang 调度周期下，节点不是直接进 Filter/Score，而是先经 **RankNodes 重排**。`f.RunRankNodesPlugins+0`（`pkg/scheduler/framework/runtime/framework.go`）：

```text
RunRankNodesPlugins(ctx, state, pod, nodes)
├── 记 FrameworkExtensionPointDuration{label=RankNodes}
├── for pl in rankNodesPlugins:
│     rankedNodes, plStatus = runRankNodesPlugin(pl, state, pod, nodes)
│     ├── plStatus.IsSkip()    → continue（此插件跳过，试下一个）
│     ├── plStatus.IsSuccess() → return rankedNodes, nil   ← 第一个成功的即采用
│     ├── plStatus.IsError()  → return error（包 AsStatus + WithPlugin）
│     └── 其它 code           → return "unexpected status code" 错误
└── 全部插件都没成功 → return nil, nil
```

- **关键语义：第一个返回 Success 的 RankNodes 插件胜出**（`:1093` `return rankedNodes, nil`），不是把多个插件结果合并——这与 Score 扩展点（加权求和）完全不同。
- 每个 RankNodes 插件返回 `[]framework.NodeWithRank`（带 Rank 的节点列表），后续 `findNodesThatPassFilters` 的 `RunRankNodesPlugins` 重排 + `allowRankNodes` 分支用的就是它。
- `runRankNodesPlugin+0`：按 `ShouldRecordPluginMetrics()` 决定是否记 per-plugin duration 指标。
- **RankNodes 插件的秩与「排序堆的秩」是同一个东西**：`NodeWithRank.Rank`（`pkg/scheduler/framework/interface.go`:169，`NodeInfo` + 非负整数 rank）就是 §3.7 `NewSortedRankedNodes` 里 `ranks` 切片的数据源。RankNodes 插件给节点打秩 → `allowRankNodes` 分支把 `[]NodeWithRank` 拆成 `nodes` 与 `ranks` 两个平行切片 → `NewSortedRankedNodes(nodes, ranks)` 建堆 → 排序时**先按 rank 升序、同秩内再按分数**。**rank 越小越优先**（rank 0 最优先）。没有 RankNodes 插件参与时 `ranks == nil`，堆退化为纯分数堆（§3.7）。
- **秩的失效重算（本工作区 master 新增）**：`NodeRankInvalidator`（`pkg/scheduler/framework/interface.go`:385）是 framework 传给插件的 handle 接口，只有一个方法 `InvalidateNodeRanks()`。它让插件可以在「秩已经算过、但候选集变了」的时候**宣告秩失效**，调度器随后会**重新跑 RankNodes** 而不是继续用旧秩。实现与语义见 §3.8.1。

### 3.8.1 秩失效与批次刷新：`InvalidateNodeRanks` / `FlushBatch`（补缺口，master 新增）

RankNodes 只在 **PodGroup 调度周期**（`state.IsPodGroupSchedulingCycle()`）才有意义。秩是基于一批候选节点算出来的，一旦这批候选在绑定过程中发生变化（比如某个节点被别的 goroutine 抢走、或组合内的 Pod 提前落位），旧秩就**过期**了。当前 master 把「过期→重算」这条链路做成了显式协议：

```text
插件侧（只调不实现）：
    NodeRankInvalidator.InvalidateNodeRanks()   ← 候选集变了，秩作废

framework 侧（实现，pkg/scheduler/framework/runtime/framework.go）：
    InvalidateNodeRanks+0（定义行 :1981）
    └── f.batch.InvalidateNodeRanks()           ← 转发给 OpportunisticBatch
```

`OpportunisticBatch.InvalidateNodeRanks+0`（`pkg/scheduler/framework/runtime/batch.go`，定义行 :118）：

```text
func (b *OpportunisticBatch) InvalidateNodeRanks()
└── b.ranksInvalidated.Store(true)      ← atomic.Bool，见下「为什么用 atomic」
```

`ranksInvalidated` 标记不会立刻清——它要等到**下一个调度周期的 `batchStateCompatible` 检查**才被消费。`batchStateCompatible+0`（定义行 :254）在当前 master 上新增了 `ranksInvalidated bool` 参数，核心判断：

```text
if b.state.sortedNodes.Ranked() {                    ← 当前批次是「带秩」的
    if !state.IsPodGroupSchedulingCycle()            ← 但这一轮不是 PodGroup 周期
        || cycleCount != b.lastCycle.cycleCount      ← 或周期号变了
        || ranksInvalidated                           ← 或秩被显式作废
        → logUnusableState(BatchFlushRankInvalidated)
}
```

**消费即清零**：`batchStateCompatible` 开头 `ranksInvalidated := b.ranksInvalidated.Swap(false)`——读走一次就复位，保证「作废标记」只在**紧接着的一个调度周期**里生效，不会因为上一个周期的过期标记把后面所有周期都打翻。

**版本注记**：本特性由 2026-12-22 合入 master 的 `c62953887e1`（Let SortedScoredNodes order nodes by rank）+ `d42fd2ce4a2`（Make opportunistic batching aware of node ranks）引入。它**不在** `v1.38.0-rc.1`（2026-12-09 发布）里（该版本 `NewSortedScoredNodes` 还是纯分数堆、`batch.go` 无 ranksInvalidated），也**不在** `v1.39.0-alpha.0`（2026-12-04 打标）里——两个提交都在 alpha.0 之后落 master，属 v1.39 开发窗口。读者若在自己仓库比对，按「sorted_nodes.go 有没有 `NewSortedRankedNodes`」即可判断该版本是否已含此改动。

**为什么 `ranksInvalidated` 用 `atomic.Bool` 而不是普通 `bool`**：`InvalidateNodeRanks` 可能从**绑定周期（binding cycle）**并发调用——某个插件在自己的 goroutine 里发现节点被抢，调用 `InvalidateNodeRanks()`，而主调度 goroutine 同时在跑 `batchStateCompatible`。两个 goroutine 无同步直接读写一个普通 `bool` 是数据竞争（`go test -race` 会报），atomic 让读写原子化。这也是同一文件里 `rankedNodes`、`hintPending` 相关字段同步改动的配套。

**`FlushBatch` 的语义配套**：旧代码在批次提交后直接 `b.state = nil; b.lastCycle = schedulingCycle{}` 清零，当前 master 改成了 `b.flush()`（定义行 :107，不计数 metric）。`flush` 会**连带清掉 `ranksInvalidated` 与 `hintPending`**——这是必须的，否则上一个批次的「秩失效」或「候选已弹出但未提交」状态会污染下一个批次。**`hintPending`**（定义行 :50，`GetNodeHint` 弹出候选后为真、`StoreScheduleResults` 提交后清 false）正是配合 `FlushBatch`/`StoreScheduleResults` 的「一次调度周期内只有一个候选在途」守卫。

**一句话总结**：`InvalidateNodeRanks` 是一个**异步、带消费语义、仅影响下一个 PodGroup 调度周期**的失效信号。它在绑定周期被触发、由下一个调度周期在 `batchStateCompatible` 里用 `Swap(false)` 一次性消费，消费时若当前批次带秩就 `logUnusableState(BatchFlushRankInvalidated)` 走刷新。它和 `hintPending`、`ranksInvalidated`、`flush` 一起构成当前 master 的「秩一致性」协议。

**批内重打分时全量重掷 `Randomizer`（1.39 窗口提交 `51b67d11a8` "Re-randomize node scores when rescoring in opportunistic batching"，2026-12-17，不在 v1.38.0-rc.1）**：`OpportunisticBatch` 重打分某个节点时（`pkg/scheduler/framework/runtime/batch.go`），现在**对所有候选 `filteredScores[i].Randomizer = rand.Int()`**，不只重掷被重打分的那一个。原因（代码注释）：保留旧 `Randomizer` 值、只在堆顶反复 `Pop` 最大值再插入新掷的值，会让**缓存堆的最大值逐步向 0 倾斜（ratchet down）**，并把平局**偏向最后被选中的节点**。测试特意把缓存节点的 `Randomizer` 种子为 1、`tiedScore=50`，用来同时抓住「被重打分节点留在 0」和「只重掷被重打分/零值节点」两种漏法。这与 §3.7 `3b7ea6c29b3` 的「平局打破真正生效」是同一条线：`Randomizer` 一旦不再随机，堆序就会退化。

### 3.9 HTTP extender 的打分合并（补缺口）

extender（HTTP 外部调度扩展）的分数在 `prioritizeNodes+0`（`pkg/scheduler/schedule_one.go`）里**并发收集、加权缩放后并入**：

```text
for i in extenders:
    if !extenders[i].IsInterested(pod) → continue        ← 不关心此 Pod 的 extender 跳过
    go func(extIndex):                                   ← 每个 extender 一个 goroutine
        prioritizedList, weight, err = extenders[extIndex].Prioritize(pod, nodes)
        err != nil → V(5) 日志 + return                  ← extender 出错被忽略，不阻塞
        mu.Lock():
            for each {Host, Score} in prioritizedList:
                finalscore = score * weight * (MaxNodeScore / MaxExtenderPriority)   ← 缩放
                nodesScores[node].Score += finalscore          ← 累加进插件总分
```

**三个必保持的语义：**
1. **缩放对齐量纲**：extender 的优先级范围是 `MaxExtenderPriority`（与调度器内部 `MaxNodeScore=100` 不同），所以要乘 `MaxNodeScore/MaxExtenderPriority` 折算——否则 extender 一票会不成比例地压过/被压过所有插件。
2. **extender 出错可忽略**（`:727` 注释）：某个 extender 挂了就让 k8s/其它 extender 决定优先级，不因此让调度失败——fail-open。
3. **并发 + mutex 合并**：每个 extender 一个 goroutine（记 `PrioritizingExtender` goroutine 指标），结果用 `mu` 串行化写回 `nodesScores`。
- extender 分数最终与插件分数**加在一起**（`:643` 注释：all scores finally combined/added）→ 进 `NewSortedScoredNodes` 建堆选最高分（§3.7）。

## 4. 扩展点接口（插件怎么写）

| 扩展点 | 接口定义（均在 staging `kube-scheduler/framework/interface.go`） | 核心方法 |
|---|---|---|
| PreFilter | `PreFilterPlugin`（staging `kube-scheduler/framework/interface.go`:539） | `PreFilter(ctx, state, pod, nodes []NodeInfo) → (PreFilterResult, Status)` + `PreFilterExtensions` |
| Filter | `FilterPlugin`（staging `interface.go`:568） | `Filter(ctx, state, pod, nodeInfo) → Status` |
| PostFilter | `PostFilterPlugin`（staging `interface.go`:597） | `PostFilter(ctx, state, pod, filteredNodeStatusMap) → (PostFilterResult, Status)` |
| PreScore | `PreScorePlugin`（staging `interface.go`:657） | `PreScore(ctx, state, pod, nodes) → Status` |
| Score | `ScorePlugin`（staging `interface.go`:678） | `Score(...) → (int64, Status)` + `NormalizeScore` |
| RankNodes | `RankNodesPlugin`（pkg `scheduler/framework/interface.go`:176） | `RankNodes(ctx, state, pod, nodes) → ([]NodeWithRank, Status)`（仅 PodGroup 周期） |
| Reserve | `ReservePlugin`（staging `interface.go`:695） | `Reserve` / `Unreserve` |
| Permit | `PermitPlugin`（staging `interface.go`:739） | `Permit → (Code, duration)` |
| PreBind | `PreBindPlugin`（staging `interface.go`:711） | `PreBind(ctx, state, pod, nodeName) → Status` |
| Bind | `BindPlugin`（staging `interface.go`:752） | `Bind(ctx, state, pod, nodeName) → Status` |
| PostBind | `PostBindPlugin`（staging `interface.go`:728） | `PostBind(...)` |

**插件共享状态**：`CycleState`（cycle_state.go）是单个调度周期内插件间传状态的 KV——如 PreFilter 算的中间结果，Filter 阶段复用。

---

## 5. 全链路时序（一次过滤+打分）

```text
SchedulePod (algorithm.go)
├── [过滤阶段]
│    findNodesThatFitPod (algorithm.go)
│    ├── prefilterNodes → RunPreFilterPlugins (runtime/framework.go)   缩小候选集
│    ├── [nominated/nodeHint] evaluateNominatedNode 先试单一候选节点
│    └── findNodesThatPassFilters (algorithm.go)
│         ├── [PodGroup+多节点] RunRankNodesPlugins 重排
│         └── parallelize → RunFilterPluginsWithNominatedPods (runtime/framework.go) 逐节点
│              └── RunFilterPlugins (runtime/framework.go) → Filter 插件逐个判断
│    └── filterWithExtenders 再过滤一轮
├── 无可行 → FitError → PostFilter（抢占）/ Unschedulable
├── 单可行 / firstFit → 按 Rank 选最优直接返回
└── [打分阶段]
     prioritizeNodes (schedule_one.go)
     ├── RunPreScorePlugins (runtime/framework.go)
     ├── RunScorePlugins (runtime/framework.go) → nodesScores（分×权重求和）
     └── NewSortedScoredNodes().Pop() → 最高分节点
          │   └── 带秩时 = NewSortedRankedNodes(nodes, ranks)：先秩升序、同秩内比分数
          │       秩失效 → 插件调 InvalidateNodeRanks() → 下周期重跑 RankNodes（§3.8.1）
          └── Reserve → Permit → PreBind → Bind（写 apiserver）→ PostBind
```

---

## 6. 验证与边界

### 6.1 代码回核

本专题所有「符号+偏移」均在基准 `b58559745824becd5d88c9aeda9a45c8e4b9d674` 上用 MCP `codegraph_explore` 复核：
- `algorithm.go` · `SchedulePod+0`、`a.findNodesThatFitPod+0`、`a.findNodesThatPassFilters+0`、过滤调用点（`findNodesThatPassFilters+57`）
- `schedule_one.go` · `prioritizeNodes+0`、打分调用点 `RunScorePlugins`（`prioritizeNodes+49`）
- `runtime/framework.go` · `f.RunPreFilterPlugins+0`、`f.RunFilterPlugins+0`、`f.RunFilterPluginsWithNominatedPods+0`、`f.RunPreScorePlugins+0`、`f.RunScorePlugins+0`
- 扩展点接口：`PreFilterPlugin`（staging `kube-scheduler/framework/interface.go`:539）、`FilterPlugin`（staging `interface.go`:568）、`PostFilterPlugin`（staging `interface.go`:597）、`PreScorePlugin`（staging `interface.go`:657）、`ScorePlugin`（staging `interface.go`:678）、`ReservePlugin`（staging `interface.go`:695）、`PreBindPlugin`（staging `interface.go`:711）、`PostBindPlugin`（staging `interface.go`:728）、`PermitPlugin`（staging `interface.go`:739）、`BindPlugin`（staging `interface.go`:752）

### 6.2 生产实测

**未实测** `[待运行验证]`。并行过滤的并行度、打分归一化实际数值、平局随机行为均为代码推断，未在真实集群观测单次调度的插件耗时/分数分布。

### 6.3 已知缺口

| 缺口 | 性质 | 说明 |
|---|---|---|
| 各默认插件实现 | 部分（本篇讲框架层，插件公式不展开） | NodeResourcesFit/NodeAffinity/InterPodAffinity 的 Filter/Score 公式属插件层，见 pkg/scheduler/framework/plugins/ |
| parallelize 并行度 | **已补**（§3.6） | DefaultParallelism=16；chunkSize=max(1,min(√n,n/parallelism+1))；workers=min(chunks,parallelism) |
| extender 打分 | **已补**（§3.9） | 并发 goroutine + mutex 合并；finalscore=score×weight×(MaxNodeScore/MaxExtenderPriority) 缩放；出错 fail-open |
| 选节点排序 | **已补+订正+更新**（§3.7） | TotalScore 最大堆 O(n) 建堆；平局比 Randomizer 字段（非 Pop 时 rand.Int）；**master 起为二维堆**——`NewSortedRankedNodes(nodes, ranks)` 先秩升序、同秩内再比分数；`Push` 在带秩堆上 panic |
| RankNodes 扩展点 | **已补**（§3.8） | 第一个返回 Success 的插件胜出（非加权合并），返回 []NodeWithRank |
| 秩失效重算 | **已补**（§3.8.1） | `InvalidateNodeRanks` 由插件调（handle 接口）→ framework 转发 `OpportunisticBatch`（atomic.Bool 因绑定周期并发调用）→ 下周期 `batchStateCompatible` 里 `Swap(false)` 一次性消费；配套 `flush()` 清 `hintPending` |
| SignPlugin / 批处理 | 未深挖 | 各扩展点接口现要求 co-implement `SignPlugin`（staging `interface.go`:799）以启用 `OpportunisticBatch` 缓存复用，见 §3.4 |

### 6.4 修改联动

- 加/改 Filter 插件 → 实现 `FilterPlugin`（staging `interface.go`:568），注册到 profile，同步本文 §2.4。
- 加/改 Score 插件 → 实现 `ScorePlugin`（staging `interface.go`:678）+ 配权重，同步 §3.2。
- 改抢占 → PostFilter，同步 [调度器抢占-preemption](调度器抢占-preemption.md)。

**关联文档：** [07-scheduler调度与绑定](../sourceReader/07-scheduler调度与绑定.md)（调度全流程）、[调度器抢占-preemption](调度器抢占-preemption.md)（PostFilter）、[workqueue机制](workqueue机制.md)（PriorityQueue 侧）。

[总目录](../sourceReader/README.md)
