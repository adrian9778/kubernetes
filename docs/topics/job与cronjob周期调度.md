[上一篇](../sourceReader/21-设备插件与网络边界.md) · [总目录](../sourceReader/README.md) · [返回专题索引](../sourceReader/README.md#专题topics)

# Job 与 CronJob 周期调度

> **层级**：跨篇机制纵深专题——把 **Job** 的 Pod 调谐与 tracking finalizer、完成/失败计数、退避；**CronJob** 的周期调度与并发策略讲透。
>
> **代码基准**：`4df86306ddd3eec19d82d8a2fbf6e36d95a17f41`（2026-12-24），Go 1.27.5。所有「符号+偏移」均在该基准上复核。（2026-12-24 刷新：全库 2755 锚点在 HEAD `4df86306ddd3eec19d82d8a2fbf6e36d95a17f41` 复核，✗0/?0；旧基准 `b58559745824becd5d88c9aeda9a45c8e4b9d674` 2026-12-15）
>
> **锚点记法**：函数内偏移以函数声明行为 **+0**，如 `jm.syncJob+0`。
>
> **事实红线**：生产实测与代码推断分开标注；未实测项标 `[待运行验证]`。
>
> **与主线篇的关系**：[13-job与cronjob控制器](../sourceReader/13-job与cronjob控制器.md) 是浓缩版；本专题纵向展开 tracking finalizer 精确计数与周期调度语义。

---

## 0. 结论速览

### 0.1 Job 与 CronJob 各解决什么

- **Job**：跑「一次性」批处理到完成——按 `parallelism` 维持活跃 Pod、失败按 `backoffLimit` 退避重试、`activeDeadlineSeconds` 超时终止。
- **CronJob**：按 cron 表达式周期性**创建 Job**，受 `Suspend`/`TimeZone`/`startingDeadlineSeconds` 控制，并发策略决定重叠处理。

### 0.2 关键结论

1. **tracking finalizer 精确计数**：Job 给 Pod 注入 `JobTrackingFinalizer`，保证「一次 Pod 结束」被精确统计一次（Pod 不会提前彻底删除）。
2. **完成/失败计数**：`syncJob` 枚举 Pod，数 succeeded/failed，写回 `status`。
3. **CronJob 到点创建 Job**：`syncCronJob` 算下一个调度时间，到点用 `getJobFromTemplate2` 构造 Job 并 Create。
4. **并发策略三选一**：`Allow`（并发）/`Forbid`（有活跃则跳过）/`Replace`（删活跃再建）。
5. **CronJob 不直接管 Pod**：CronJob 只管 Job，Pod 由 Job 控制器管——两层解耦。

---

## 1. 生产视角：对外行为

### 1.1 Job

| 行为 | 控制 |
|---|---|
| 维持活跃 Pod | `parallelism`（并发上限）、`completions`（完成数目标） |
| 失败重试 | `backoffLimit`（失败超此数 Job 标 Failed） |
| 超时终止 | `activeDeadlineSeconds` |
| 精确计数 | tracking finalizer |

### 1.2 CronJob

| 行为 | 控制 |
|---|---|
| 周期创建 Job | cron 表达式 + `TimeZone` |
| 错过调度 | `startingDeadlineSeconds`（超时太久则跳过并计 missed） |
| 重叠处理 | `concurrencyPolicy`：Allow/Forbid/Replace |
| 暂停 | `Suspend` |
| 历史保留 | `successfulJobsHistoryLimit`/`failedJobsHistoryLimit` |

---

## 2. 开发视角：Job 控制器

### 2.1 骨架（job_controller.go）

`NewController+0`（:210）→ `Run+0`（:338）→ `worker+0`（:748）→ `processNextWorkItem+0`（:753）→ `syncJob+0`（:929）。孤儿 Pod 侧有独立 worker。

### 2.2 `syncJob`——Job 调谐核心（job_controller.go `jm.syncJob+0`，:929）

```text
syncJob(ctx, key)                                   jm.syncJob+0
├── 取 Job；枚举本 Job 的 Pod（按 ControllerRef）
├── 聚合上下文 syncJobCtx（job_controller.go:152）：
│     activePods / succeeded / failed / finishedCondition / indexes / uncounted ...
├── 统计 succeeded/failed（含 tracking finalizer 精确计数）
├── 判完成/失败条件（completions 达标 → Complete；失败超 backoffLimit → Failed）
├── manageJob(ctx, job, jobCtx)                       jm.manageJob+0 (:1771)
│     ↑ 按 parallelism 增删活跃 Pod
└── trackJobStatusAndRemoveFinalizers(...)            jm.trackJobStatusAndRemoveFinalizers+0 (:1328)
      ↑ 写 status + 摘已结束 Pod 的 tracking finalizer
```

### 2.3 tracking finalizer 精确计数

**问题：** Pod 结束后若被立刻 GC 删掉，控制器可能数不到这次退出（漏计）。
**解法：** Pod 创建前注入 `JobTrackingFinalizer`（`hasJobTrackingFinalizer+0`，tracking_utils.go :127）。带 finalizer 的 Pod 删除时会卡在 Terminating，控制器**必然能观测到**这次退出、数完后再摘 finalizer。
- `finalizerExpectations`（job_controller.go :110）：`uidTrackingExpectations`（tracking_utils.go :51）记录「已请求摘除但 informer 还没观测到」的 UID。
- `trackJobStatusAndRemoveFinalizers+0`（:1328）：数完退出后摘 finalizer，Pod 才真正消失。

### 2.4 `manageJob`——增删活跃 Pod（job_controller.go `jm.manageJob+0`，:1771）

```text
manageJob(ctx, job, jobCtx)                         jm.manageJob+0
├── active = len(activePods)
├── diff = min(completions 剩余, parallelism) - active
├── diff > 0 → 创建 Pod（受 parallelism 上限）
├── diff < 0 → activePodsForRemoval 选 Pod 删除
└── 返回 (新活跃数, reason, err)
```

### 2.5 失败退避（backoffStore）

`podBackoffStore`（job_controller.go :142 字段；类型 `backoff_utils.go:39`）保存各 Job 的失败退避时间点——失败后延迟再重试，避免快速连续失败打爆 apiserver。

---

## 3. 开发视角：CronJob 控制器

### 3.1 骨架（cronjob_controllerv2.go）

`NewControllerV2+0`（:89）→ `Run+0`（:158）→ `worker+0`（:188）→ `processNextWorkItem+0`（:193）→ `sync+0`（:214）→ `syncCronJob+0`（:449）。

### 3.2 `syncCronJob`——周期调度核心（cronjob_controllerv2.go `jm.syncCronJob+0`，:449）

```text
syncCronJob(ctx, cj)                                jm.syncCronJob+0
├── Suspend → 不创建（返回 nextScheduleTime）
├── 算最近调度时间：
│     mostRecentScheduleTime (utils.go mostRecentScheduleTime+0，:100)
│     nextScheduleTime / nextScheduleTimeDuration (utils.go :210/:188)
├── 错过太久（超 startingDeadlineSeconds）→ 计 missed、跳过
├── 并发策略判定：
│   ├── ForbidConcurrent 且有活跃 Job → 跳过本轮            jm.syncCronJob+147 (:596)
│   └── ReplaceConcurrent → 删活跃 Job 再建                  jm.syncCronJob+162 (:611)
├── 到点 → getJobFromTemplate2 (utils.go getJobFromTemplate2+0，:244) 构造 Job
│     └── CreateJob                                          jm.syncCronJob+183 (:632)
└── cleanupFinishedJobs（`pkg/controller/cronjob/cronjob_controllerv2.go#(*ControllerV2).cleanupFinishedJobs+0`，定义行 :705）按 history limit 清旧 Job
```

### 3.3 周期调度时间计算（utils.go）

| 函数 | 锚点 | 作用 |
|---|---|---|
| `mostRecentScheduleTime` | `mostRecentScheduleTime+0`（:100） | 算最近一次该跑但可能错过的时间 |
| `nextScheduleTimeDuration` | `nextScheduleTimeDuration+0`（:188） | 距下次调度还有多久 |
| `nextScheduleTime` | `nextScheduleTime+0`（:210） | 下次调度时间点 |
| `getJobFromTemplate2` | `getJobFromTemplate2+0`（:244） | 从 template 构造 Job（带 scheduledTime 标注） |

### 3.4 并发策略语义

| 策略 | 行为 | 锚点 |
|---|---|---|
| `Allow` | 到点就建，允许并发 | 默认 |
| `Forbid` | 有活跃 Job → 本轮跳过（不建） | `jm.syncCronJob+147`（:596） |
| `Replace` | 删活跃 Job → 建新 Job | `jm.syncCronJob+162`（:611） |

---

## 4. 全链路时序

### 4.1 Job 跑完一次批处理

```text
Job 创建 → 入队 → syncJob (job_controller.go:929)
├── 枚举 Pod、数 succeeded/failed（tracking finalizer 精确计数）
├── manageJob (:1771) 按 parallelism 增删 Pod
├── completions 达标 → finishedCondition=Complete
├── 失败超 backoffLimit → finishedCondition=Failed
└── trackJobStatusAndRemoveFinalizers (:1328) 写 status + 摘 finalizer
```

### 4.2 CronJob 到点创建 Job

```text
CronJob 入队 → sync (:214) → syncCronJob (:449)
├── Suspend? → 跳过
├── mostRecentScheduleTime (utils.go:100) 算该跑的时间
├── 错过太久 → 跳过 + 计 missed
├── Forbid 有活跃 → 跳过 (:596) / Replace 删活跃 (:611)
├── 到点 → getJobFromTemplate2 (utils.go:244) + CreateJob (:632)
└── cleanupFinishedJobs (:705) 清旧 Job
     └── 新 Job → Job 控制器接管（创建 Pod）
```

---

## 5. 验证与边界

### 5.1 代码回核

本专题所有「符号+偏移」均在 HEAD `b58559745824becd5d88c9aeda9a45c8e4b9d674` 上复核：
- Job：`NewController+0`（job_controller.go:210）、`jm.Run+0`（:338）、`jm.worker+0`（:748）、`jm.processNextWorkItem+0`（:753）、`jm.syncJob+0`（:929）、`jm.trackJobStatusAndRemoveFinalizers+0`（:1328）、`jm.manageJob+0`（:1771）
- `syncJobCtx`（`pkg/controller/job/job_controller.go#syncJobCtx+0`，定义行 :152）；`finalizerExpectations`、`podBackoffStore` 是 `Controller` 结构体的字段（`#Controller+0`（定义行 :91），字段行 110 / 142）
- `hasJobTrackingFinalizer+0`（tracking_utils.go:127）、`uidTrackingExpectations`（:51）
- CronJob：`NewControllerV2+0`（cronjob_controllerv2.go:89）、`jm.Run+0`（:158）、`jm.worker+0`（:188）、`jm.processNextWorkItem+0`（:193）、`jm.sync+0`（:214）、`jm.syncCronJob+0`（:449）、并发判定（+147/:596 Forbid、+162/:611 Replace、+183/:632 CreateJob）、`jm.cleanupFinishedJobs+0`（:705）
- 调度时间：`mostRecentScheduleTime+0`（utils.go:100）、`nextScheduleTimeDuration+0`（:188）、`nextScheduleTime+0`（:210）、`getJobFromTemplate2+0`（:244）

### 5.2 生产实测

**未实测** `[待运行验证]`。tracking finalizer 精确计数窗口、CronJob 错过调度判定（missed 计数）、并发策略实际行为均为代码推断，未在真实集群观测。

### 5.3 Job 退避的精确时间点（`backoff_utils.go`，补缺口）

Job 重建失败 Pod 前要先等一段退避时间。剩余时间计算 `getRemainingTimeForFailuresCount+0`：

```text
getRemainingTimeForFailuresCount(clock, defaultBackoff, maxBackoff, failuresCount, lastFailureTime)
├── failuresCount == 0 → 0（无失败，立即重建）
├── backoffDuration = defaultBackoff
├── for i in 1 .. failuresCount-1:                      ← 注意是 failuresCount-1 次翻倍
│     backoffDuration *= 2
│     若 >= maxBackoff → 钉在 maxBackoff 并 break        ← 指数封顶
├── elapsed = clock.Since(lastFailureTime)
├── backoffDuration < elapsed → 0                       ← 已过退避期，立即重建
└── 否则 → backoffDuration - elapsed                    ← 还要等这么多
```

**三个要点：**
1. **翻倍次数是 `failuresCount-1`**：第 1 次失败用 `defaultBackoff`（不翻倍），第 2 次翻 1 次（2×），第 3 次 2 次（4×）……
2. **封顶后不再增长**：到 `maxBackoff` 就 break，之后每次失败都只等 `maxBackoff`。
3. **剩余时间 = 退避总长 − 距上次失败已过时间**——控制器每轮 sync 都会重算，已等够就放行。

**per-index 变体**（`getRemainingTimePerIndex+0`）：Indexed Job 按 index 单独退避，失败次数从该 index 最后一个失败 Pod 的 `job-index-failure-count` annotation 读（`getIndexAbsoluteFailureCount` 后 **+1**），上次失败时间取该 Pod 的 finished time。

### 5.4 Indexed Job 的 completion index 分配（`indexed_job_utils.go`，补缺口）

Indexed Job 要给每个 Pod 分配一个唯一的 completion index（注入 `JOB_COMPLETION_INDEX` 环境变量）。待建 index 由 `firstPendingIndexes+0` 算：

```text
firstPendingIndexes(jobCtx, count, completions)
├── active = getIndexes(activePods)                     已有活跃 Pod 占用的 index
├── nonPending = succeededIndexes ∪ active
│     （若 onlyReplaceFailedPods，再并入 terminating 的 index）
│     若有 failedIndexes，也并入                        ← 这些 index 需要「补建」
├── candidate = 0
├── 遍历 nonPending 的有序区间：
│     ├── [candidate, sInterval.First) 里没被占用的 → 依次作为待建 index
│     └── candidate 跳到 sInterval.Last+1            ← 跳过已完成/活跃的整段
└── 尾部 [candidate, completions) 里补足到 count 个
```

**语义**：优先填「尚未被任何 Pod 占用的最小 index」，跳过已 succeeded/active/terminating 的整段区间——保证每个 index 恰好一个 Pod，失败的 index 会被重新分配补建。count 是本轮允许新建的 Pod 数（受 `parallelism` 约束）。

### 5.5 Success Policy 的判定（`success_policy.go`，补缺口）

Indexed Job 可配 `SuccessPolicy` 提前判成功（不必等所有 completions 跑完）。`matchSuccessPolicy+0`：
- 遍历 `successPolicy.Rules`，每条 rule 由 `succeededIndexes`（显式列出的 index 集合）+ `succeededCount`（成功数阈值）组成。
- `matchSucceededIndexesRule+0` 判单条 rule：规则里列的 index 是否都已在 `succeededIndexes` 里（或成功数达标）。
- 任一 rule 命中 → `matchSuccessPolicy` 返回 `("SuccessCriteriaMet", true)`；随后 `hasSuccessCriteriaMetCondition+0` 把它写成 Job 的 `SuccessCriteriaMet` condition。

**意义**：允许「前 N 个 index 成功就算整体成功」，剩余 index 不再补建——适合「分片跑、有一个成功即可」的场景。

### 5.6 CronJob 的 TimeZone 解析（补缺口）

CronJob 的 `spec.timeZone` 不是自己算时区偏移，而是**把时区塞进 cron 表达式字符串交给底层 cron 解析器**（`pkg/controller/cronjob/cronjob_controllerv2.go`）：

```text
getScheduleFromCronJob(cj)
├── TimeZone == nil → 直接返回 cj.Spec.Schedule（用控制器进程的本地时区）
└── TimeZone != nil：
     ├── time.LoadLocation(*TimeZone) 失败 → 返回原 Schedule（无 TZ 前缀），并发 UnknownTimeZone 事件
     └── 成功 → 返回 "TZ=<zone> <schedule>"      ← 时区作为前缀喂给 cron 解析器
```

- **DST（夏令时）由 cron 解析器处理**，不是控制器算：控制器只负责 `TZ=<zone>` 前缀，实际的「该时区下哪一分钟触发」由 `robfig/cron` 之类按该 location 的规则解析——所以夏令时切换会自动跟随（这也是为什么用 location 名而非固定 UTC 偏移）。
- **无效时区的降级**：`LoadLocation` 失败（如 `"bad timezone"`）→ 退回无 TZ 前缀的原 schedule + 发 `UnknownTimeZone` Warning 事件（`:530~532`），不 panic、不拒绝 CRD。
- `Schedule` 或 `TimeZone` 变化都会触发重新解析（`:420`：`oldCJ.Spec.Schedule != newCJ.Spec.Schedule || !ptr.Equal(oldCJ.Spec.TimeZone, newCJ.Spec.TimeZone)`）。

### 5.7 Job Pod 删除选择（`activePodsForRemoval`，补缺口）

缩容（`spec.parallelism` 调小、或需删到 `rmAtLeast` 个）时选哪些 Pod 删，由 `activePodsForRemoval+0`（`job_controller.go:2020`）：

```text
activePodsForRemoval(job, pods, rmAtLeast)
├── 若是 Indexed Job：
│     rm, left = appendDuplicatedIndexPodsForRemoval(rm, left, pods, completions)
│       ↑ 先删「同一 completion index 有多个 Pod」的重复项（保一个，删多余）
├── 否则（NonIndexed）：left = pods（无优先删除项）
└── 若 len(rm) 仍 < rmAtLeast：
      sort.Sort(controller.ActivePods(left))     ← 按活跃度排序
      rm += left[:rmAtLeast-len(rm)]             ← 再补够数
```

**两点语义：**
1. **Indexed Job 优先删重复 index 的 Pod**——`appendDuplicatedIndexPodsForRemoval`（`indexed_job_utils.go`）专门找「同一 index 建了多个」的冗余 Pod 先删，保留每个 index 一个。
2. **补足部分用 `controller.ActivePods` 排序**（和 ReplicaSet 的 `ActivePodsWithRanks` 同族但更简单）——按 Pod 阶段/Ready 时间排，删「最不有价值」的。
- 与 [replicaset副本控制](replicaset副本控制.md) §4.3 的删除排序对照：RS 有 pod-deletion-cost 等 6 档，Job 的非 Indexed 路径只按 `ActivePods` 基础排序（无 deletion-cost 档）。

### 5.8 已知缺口

| 缺口 | 性质 | 说明 |
|---|---|---|
| Indexed Job | **已补**（§5.4） | firstPendingIndexes 按「最小未占用 index」分配，跳过 succeeded/active/terminating 整段 |
| Success Policy | **已补**（§5.5） | matchSuccessPolicy 任一 rule 命中即 SuccessCriteriaMet |
| backoff 细节 | **已补**（§5.3） | 指数翻倍 failuresCount-1 次、封顶 maxBackoff、剩余=总长−已过时间；per-index 变体读 annotation |
| CronJob 时区/夏令时 | **已补**（§5.6） | 时区作为 TZ=<zone> 前缀喂 cron 解析器，DST 由解析器跟随；无效时区降级+UnknownTimeZone 事件 |
| Job Pod 删除选择 | **已补**（§5.7） | Indexed 先删重复 index 冗余项，再按 controller.ActivePods 排序补足（无 deletion-cost 档） |

### 5.9 修改联动

- 改精确计数 → tracking finalizer 逻辑（tracking_utils.go / `trackJobStatusAndRemoveFinalizers`），同步本文 §2.3。
- 改周期调度 → `syncCronJob`/`mostRecentScheduleTime`，同步 §3.2。
- 改并发策略 → `syncCronJob` 并发判定，同步 §3.4。

**关联文档：** [13-job与cronjob控制器](../sourceReader/13-job与cronjob控制器.md)（浓缩版）、[replicaset副本控制](replicaset副本控制.md)（控制器范式）、[workqueue机制](workqueue机制.md)（退避队列）、[garbage-collector依赖图与级联删除](garbage-collector依赖图与级联删除.md)（Job→Pod owner）。

[总目录](../sourceReader/README.md)

---

## 6. 基准核对说明（2026-12-15）

代码基准由 `master@782c049`（2026-11-19）推进到 `b58559745824becd5d88c9aeda9a45c8e4b9d674`（2026-12-15，经 rebase 落地，工作区干净）。用 MCP `codegraph_explore` 抽查了 Job 与 CronJob 周期调度的关键锚点，定义行与旧基准**逐个一致**，判定**零漂移**，故本文正文锚点不改、仅更新头部基准与本节说明。

抽查锚点（`def` = 函数声明行，即偏移 +0）：

| 文件 | 符号 | def |
|---|---|---|
| pkg/controller/job/job_controller.go | `jm.syncJob+0` | 929 |
| pkg/controller/job/job_controller.go | `jm.manageJob+0` | 1771 |
| pkg/controller/job/job_controller.go | `getNewFinishedPods` | 1751 |
| pkg/controller/job/job_controller.go | `canRemoveFinalizer` | 1478 |
| pkg/controller/cronjob/cronjob_controllerv2.go | `jm.syncCronJob+0` | 449 |
| pkg/controller/cronjob/utils.go | `mostRecentScheduleTime+0` | 100 |

其余正文锚点（`NewController`/`Run`/`worker`/`processNextWorkItem`/`sync`/`trackJobStatusAndRemoveFinalizers`/`cleanupFinishedJobs`/`getJobFromTemplate2`/`nextScheduleTime(Duration)`、`syncJobCtx`/`finalizerExpectations`/`podBackoffStore`、`hasJobTrackingFinalizer`/`uidTrackingExpectations`）经引用校验工具全数 `✓`，无失效项。

引用校验：改前 ✗ 0，改后 ✗ 0，未引入新失效。`utils.go` 类裸文件名引用报 AMBIGUOUS（同名文件 42 个），为校验工具的归属歧义提示而非失效；符号级引用（`mostRecentScheduleTime+0` 等）均已消歧、全部 `✓`。
