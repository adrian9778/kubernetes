# 2026-12-24 源码文档库同步（4df86306ddd）+ 1.39 窗口语义更新

## 1. 一句话结论

文档库（`docs/sourceReader/*.md` 23 篇 + `docs/topics/*.md` 34 篇）从旧基准 `b58559745824becd5d88c9aeda9a45c8e4b9d674`（2026-12-15）同步到当前 HEAD `4df86306ddd3eec19d82d8a2fbf6e36d95a17f41`（2026-12-24，`v1.39.0-alpha.0-519-g4df86306ddd`，区间 322 提交）。全库锚点 **2760 条全部可解析、✗0 / ?0 / ·0 / ✓2760**；STALE 修复 64 处 + 57 篇元信息头刷新 + 3 处 1.39 窗口语义更新。

## 2. 环境

- 工作区 HEAD：`4df86306ddd3eec19d82d8a2fbf6e36d95a17f41`（master，工作区干净，仅 `.codegraph/` 未跟踪）。Go 1.27.5（`.go-version`）。
- 旧基准：`b58559745824becd5d88c9aeda9a45c8e4b9d674`（2026-12-15）。b585 是 HEAD 的祖先，区间 322 提交。
- 文档库：`docs/sourceReader/*.md` 23 篇 + `docs/topics/*.md` 34 篇（共 57 篇，本窗口全被触碰）。
- 工具：`docs/sourceReader/.progress/sr_tools.py`（verify/offset 等）；`/tmp/fix_stale.py`（本次 STALE 机械替换脚本）；codegraph/grep 取证。

## 3. 操作前状态

- 全库 verify 基线：总数 2749 → 2755，STALE 64 行（权威清单 `/tmp/stale_lines.txt`，TSV：doc文件:行号、符号+doc定义行、`STALE doc N vs real M in 源文件`），涉及 11 篇。
- 57 篇元信息头仍引旧基准 `b5855974582`（或更早的 `88939239381`，00/README 两篇未跟上 12-15 刷新）。

## 4. STALE 修复（64 处）

- 用 `/tmp/fix_stale.py`（读 TSV → 按 `定义行 :(\d+)` 取旧值、`real (\d+)` 取新值 → 单次 replace）机械替换，applied 64，无手工编辑。
- 涉及 11 篇，修复后各自 verify 全绿（588✓/0✗）。
- 校验工具 `sr_tools.py verify` 的 `STALE` 档正是为「锚点能解析、但定义行号已漂移」设计的——这是本轮主要失效形态。

## 5. 语义更新（3 处，全部回源码取证）

### 5.1 `scheduler过滤打分框架.md`：选节点排序二维堆 + 秩失效重算（本工作区 master 新增）

- **§3.7**：`NewSortedScoredNodes`（`pkg/scheduler/framework/sorted_nodes.go:33`）一行转调 `NewSortedRankedNodes(list, nil)`（:41）。`NewSortedRankedNodes(nodes, ranks)` 长度不符 panic `"ranks length (%d) must match nodeScoreList length (%d)"`。`nodeScoreHeap{scores, ranks}`（:75）；`Less`（:85）`if ranks != nil && ranks[i] != ranks[j] → ranks[i] < ranks[j]` **先秩升序**，同秩内 TotalScore 降序再 Randomizer 降序；`Swap`（:92）同步交换；`Push`（:99）带秩 panic；`Pop`（:50）/`Ranked`（:58）/`UnorderedList`（:65）。拆两切片原因=让不排名场景零拷贝复用调用方切片。
- **§3.8**：秩与排序堆同一来源（`NodeWithRank.Rank`，`pkg/scheduler/framework/interface.go:169`）；`RankNodesPlugin`（:176）。
- **§3.8.1**：`NodeRankInvalidator`（interface.go:385，唯一方法 `InvalidateNodeRanks()` :390）是 framework 传给插件的 handle 接口。`InvalidateNodeRanks+0`（`pkg/scheduler/framework/runtime/framework.go:1981`）转发 batch；`OpportunisticBatch.InvalidateNodeRanks+0`（`runtime/batch.go:118`）`ranksInvalidated.Store(true)`（atomic.Bool，因绑定周期并发调用防 race）；`batchStateCompatible+0`（batch.go:254）开头 `ranksInvalidated := b.ranksInvalidated.Swap(false)` 一次性消费，`if b.state.sortedNodes.Ranked() { if !IsPodGroupSchedulingCycle() || cycleCount != lastCycle.cycleCount || ranksInvalidated → logUnusableState(BatchFlushRankInvalidated) }`；`flush()`（batch.go:107）连清 ranksInvalidated/hintPending；`hintPending`（batch.go:50）GetNodeHint 弹出后真、StoreScheduleResults 提交后清。
- §4 扩展点表加 RankNodes 行；§5 时序 Pop 分支更新；§6.3 缺口表加「秩失效重算」。
- **版本边界取证**：ranked-node 特性由 2026-12-22 提交 `c62953887e1` + `d42fd2ce4a2` 合入 master；**不在** v1.38.0-rc.1（2026-12-09，该版 NewSortedScoredNodes 还是纯分数堆、batch.go 无 ranksInvalidated），也**不在** v1.39.0-alpha.0（2026-12-04 打标）。故「1.39 新增」不精确，文档用「本工作区 master 新增」+ 版本注记（写明三个版本事实）。`Randomizer` 比较只在同一秩内生效——不同秩节点直接按秩定胜负。

### 5.2 `07-scheduler调度与绑定.md`：New 装配拆分 + 调度期间 Pod 重建防护

- **New 函数补「共享组件装配拆分与 1.39 窗口改动」**：`pkg/scheduler/framework_init.go` 的 `newFrameworkComponents+0`（:145）+ `comps.start(ctx)`（:220）+ `NewFrameworkMap`（:260）；公开 `NewFrameworkComponents+0`（:105）供包外消费者。**拆分本身在 v1.38.0-rc.1 已存在**（`8677999c4f7`，2026-08-27）；1.38→master 四点真变：①draManager `fwk.SharedDRAManager`→`*dynamicresources.DefaultDRAManager`；②新增 `registeredHandlers []cache.ResourceEventHandlerRegistration` 字段；③`NewFrameworkComponents` 加 `metrics.Register()` + DeviceClasses informer 链 extendedResourceCache（DRAExtendedResource 开时），失败路径 `comps.resourceSliceTracker.Stop()` 回滚；④`newFrameworkComponents` 抽出后内部不再注册 ExtendedResourceCache（`scheduler.New` 先链自己的 handler 避免双重注册）。**注意**：调了 `metrics.Register()` 就不得再 `metrics.InitMetrics()`（数据竞争，framework_init.go:103-104 注释）；`start()` 须在所有 fallible 初始化成功后才调。
- **调度期间 Pod 被重建的防护**（提交 `99459ec02bd` "don't requeue, nominate, or report a Pod superseded mid-attempt"，2026-11-17，**不在** v1.38.0-rc.1）：`runFailureHandler`（`schedule_one.go:847`）失败回队调 `AddUnschedulablePodIfNotPresent`（`scheduling_queue.go:1259`），开头查 `podSuperseded`（:1786）——经 podLister 按 ns/name 查同名 Pod，UID 已变（informer 先更新 indexer 再调队列 handler，持锁下可见）则删旧提名、返回 `ErrPodSuperseded`（:1778）。`runFailureHandler` 用 `errors.Is(err, queue.ErrPodSuperseded)` 识别，跳过给陈旧实例发 FailedScheduling 事件与状态 patch，`calledDone=true` 直接返回。`Update`（:1560）同样先过 podSuperseded，陈旧更新删旧提名返回。意义：不让同名的旧 Pod 占用队列槽位/污染提名状态。

### 5.3 `16-kube-proxy网络代理.md`：首同步失败重试（提交 `eb8834bb7a6` "Retry failed initial kube-proxy syncs"，2026-10-25）

- iptables `OnServiceSynced`/`OnEndpointSlicesSynced`/`OnConfigUpdated`（:465/:501/:610）里直调 `proxier.syncProxyRules()`（绕过 syncRunner，首同步失败永不重试，retryError 无人接）改为 `proxier.Sync()`（:413，入队 syncRunner）。语义从 fail-fast 变 fail-and-retry（按 retryInterval 重试）。nftables `OnServiceSynced`（:810）/`OnEndpointSlicesSynced`（:846）同改；ipvs `OnServiceSynced`（:594）基线即直调，此提交未改 ipvs。

## 6. 终态数据

| 指标 | 值 |
|---|---|
| 全库锚点 | **2760**（刷新前 2749） |
| verify | **✗0 / ?0 / ·0 / ✓2760** |
| 修改文件 | **57 篇全被触碰**（git diff --stat：57 files changed, 188 insertions(+), 124 deletions(-)） |
| 其中语义更新 | 3 篇（scheduler过滤打分框架.md、07-scheduler调度与绑定.md、16-kube-proxy网络代理.md） |
| STALE 修复 | 64 处，11 篇 |
| 元信息头刷新 | 57 篇全部把首个基准行 commit 改为 `4df86306ddd`，日期 2026-12-24，附「旧基准 b585...」历史注记 |
| 改动范围 | 全部在 `docs/` 下，无任何源码文件被触碰 |

## 7. 本次独有发现（可复用）

- **语义漂移 ≠ 锚点漂移**：`sr_tools.py verify` 只查「符号+偏移能否解析、定义行号对不对」，**不查语义**（函数体逻辑是否变了、行为是否变了）。本轮 3 处语义更新（排序二维堆/秩失效、framework 装配拆分、proxy 首同步重试）锚点全部解析通过，但行为已变——全靠 `git diff b585..HEAD` 逐目录人工扫描才抓到。**下次同步应把「语义扫描」加进流程**（按 diff 的 `@@` 函数上下文 + 文档覆盖目录对照）。
- **版本边界取证法**：新特性归属版本时，用 `git merge-base --is-ancestor <commit> <tag>` 对 v1.38.0-rc.1 / v1.39.0-alpha.0 双向测，比按提交日期推断准。ranked-node 就是「master 有但 alpha 没有」的例子——文档写「1.39 新增」会被打脸。
- **framework_init.go 拆分并非新事**：`8677999c4f7`（2026-08-27）已把 NewFrameworks 构造抽到独立文件；1.39 窗口只是增量改了类型/字段/注册路径。写「拆分新增」会误导读者。
- **`metrics.Register()` 与 `metrics.InitMetrics()` 互斥**：NewFrameworkComponents 内部已 Register，调用方再 InitMetrics 会数据竞争（framework_init.go:103-104 注释）——这是装配层容易被忽略的硬约束。
- **`ErrPodSuperseded` 是「调度期间 Pod 被重建」的防护**：旧实现会让同名旧 Pod 占用队列槽位、污染提名，且给已死的实例发 FailedScheduling 事件。

## 8. 幂等性验证

- verify 命令对全部 57 篇多次运行（含单篇、分组、全库），结果稳定 ✗0。
- 元信息头刷新脚本幂等（replace 旧基准串为新串，重跑无变化）。
- STALE 替换脚本幂等（`real` 行号已是现值，重跑无命中）。

## 9. 遗留与后续

- **未新增落点**（评估后价值低）：disruption.go `ObservedGeneration`（提交 `6f1bd06fbf2` "Remove PodObservedGenerationTracking feature gate"，2026-12-11，改 `newPod.Generation` 无条件，影响 kubelet/KCM/kube-scheduler 三处；文档库无 disruption 控制器专题）；podcertssigner workqueue `Logger: klog.LoggerWithName(...)`（podcertssigner.go:195，日志命名细节）。
- 提交/push 由用户手动执行（按项目铁律，未收到明确发布/提交指令）。
- 下次同步建议做语义扫描（§7 第一条）。
