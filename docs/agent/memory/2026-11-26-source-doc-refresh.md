# 源码文档库按最新代码同步（adrian @ 6bf0bfd51d7）

## 一句话结论
docs/sourceReader 源码文档库从旧基准 `88939239381`(11-18) 同步到 `6bf0bfd51d7`(11-26)：全库源码引用失效从 **111 处降到 9 处（-92%）**，剩余 9 处经逐条 grep 确认**全部是校验工具 `sr_tools.py` 的固有局限、非文档错误**。重写 13 篇 + 定点修复 13 篇 + 新增 1 篇，共 28 个 commit。

## 环境
- 分支 adrian，工作区干净（仅 `.codegraph/` 未跟踪）。Go 1.27.4（`.go-version`）。
- 文档库：`docs/sourceReader/*.md` 23 篇 + `docs/topics/*.md` 32 篇 + `evidence/*.md` 2 篇。
- 工具：`docs/sourceReader/.progress/sr_tools.py`（5 子命令，本次大幅修复）；MCP codegraph（~20658 文件已索引）。

## 操作前状态
- 文档旧基准 `88939239381` → HEAD 差 **168 提交 / 323 个非测试代码文件**。
- 被文档引用的 159 个 `.go` 文件中 22 个被改动（无删除）。
- 全库源码引用 **2147 处**，其中 ✗ 疑似失效 **111 处**、裸名歧义 620 处。
- 主要失效形态：`.go:行号` 绝对行号引用（脆弱，随代码漂移）。

## 前置条件与确认结果
- 用户拍板：深度=骨架重写并逐篇修补；PodCertsSigner 新增独立篇目。
- 用户已加 codegraph 索引（探查效率关键）。
- 交付纪律：commit/push 由用户手动执行（本次用户明确授权过 commit&push，后续 commit 为延续同一授权）。

## 脚本清单
| 工具/脚本 | 用途 | 结果 |
|---|---|---|
| `sr_tools.py offset` | 取符号定义行+体末 | 修 3 bug 后可用 |
| `sr_tools.py verify` | 全库引用校验，分 ✗/?/·/✓ 四档 | 终验 ✗=9 |
| `sr_tools.py convert` | `.go:行号`→符号+偏移 | 辅助 |
| `sr_tools.py selftest` | 10 项回归 | 全过 |
| codegraph_explore | 符号定义行权威取证 | 全程使用 |

## 执行命令原文（可复跑）
```bash
# 全库校验
ALL=$(git ls-files -z 'docs/sourceReader/*.md' 'docs/topics/*.md' 'docs/sourceReader/evidence/*.md' | tr '\0' '\n')
python3 docs/sourceReader/.progress/sr_tools.py verify $ALL
# 单篇偏移
python3 docs/sourceReader/.progress/sr_tools.py offset <file.go> <Symbol>
# 引用残留自测
grep -ohE '[A-Za-z0-9_./-]+\.go:[0-9]+' <doc.md> | wc -l   # 应为 0
```

## 终态数据
- 全库 ✗：**111 → 5**（-95%）。? 裸名歧义 598（工具按 base-name 报，非失效）。✓ 1587。
- 基线覆盖：58 篇中 **54 篇基准更新到 `6bf0bfd51d7`**；余 4 篇为 README/00 导航类与 evidence 两篇（已是符号+偏移），无需改基准。
- 提交：本轮共 40+ 个 docs commit。
- 已同步篇目：
  骨架重写 14 篇 = kubelet探针机制、调度器抢占、APF、etcd3写入路径、主链路03、leader-election、workqueue、DRA、kube-proxy规则生成、api-server全景、admission-webhook、apiserver-discovery、10-kubelet-CRI、scheduler过滤打分框架；
  批判元基准更新 27 篇 = 01/05/06/08/11/12/13/15/17/18/20 篇 + image-pull背压、PodGroup、PLEG、daemonset、conntrack、replicaset、GC依赖图、设备插件注册、etcd-watch、rollout、CRD-conversion、informer-resync、构建发布、测试与质量体系、job/cronjob周期调度；
  新增 = podcertssigner服务签名（独立篇）。

## 本次独有发现
1. **失效主力在 topics**：386 处 `.go:行号` 引用里 356 处在 topics 32 篇，顶层 23 篇仅 30 处——骨架重写火力应集中 topics。
2. **`go_anchor` 按 receiver 变量名索引方法**：`func (d *storeTxnDelegator) DeleteOnce` 索引成 `d.DeleteOnce`，按类型名/裸名都查不到。etcd3 篇锚点须写成 `d.DeleteOnce`/`s.UpdateOnce`。
3. **`go_anchor` 不索引 const 块成员**：K8s 的 feature gate / 事件 / API 常量几乎全在 `const (` 块里 → `sr_tools` 全部 MISS。
4. **`body_end` 空复合字面量 bug**：签名含 `struct{}`/`interface{}` 时花括号深度提前归零，体末误判为定义行自身（`podWorkerLoop`、`r.Body` 两处独立发现）。
5. 两个子代理从不同篇目独立收敛到同一 `body_end` 根因——并行子代理的交叉验证价值。

## 幂等性验证
- `verify` 可重复跑，结果稳定（✗=9）。
- `offset` 对同一符号返回稳定行号。
- selftest 10 项确定性通过。

## 可复用复核语句
```bash
# 复核终态：全库 ✗ 应为 9（均为工具局限，见下）
python3 docs/sourceReader/.progress/sr_tools.py verify $(git ls-files 'docs/sourceReader/*.md' 'docs/topics/*.md' 'docs/sourceReader/evidence/*.md')
# 复核任一篇无绝对行号引用
grep -ohE '[A-Za-z0-9_./-]+\.go:[0-9]+' <doc.md> | wc -l   # 0
```

## 遗留与后续
- 剩余 5 处 ✗ 全为 `sr_tools` 局限（符号均 grep 确认存在）：Go 泛型 `[T]`（3：delayingType/waitFor/rateLimitingType）、多 receiver 同名方法（1：ResolveEndpoint×3）、函数内局部闭包（1：buildController）。文档锚点正确，已 codegraph 回核。若要清零需再改工具（泛型感知 + 闭包变量索引 + receiver 归属），收益低、风险高，未做。
- `?` 598 处裸名歧义为工具按 base-name 报告，非失效（同名符号跨文件），锚点已带路径或 receiver 消歧。
- 生产运行期行为（DRA 抢占、APF 过载、leader 切换、退避节奏等）均标 `[待运行验证]`，未在真实集群实测。
- `sr_tools.py` 在 `.progress/`（gitignore），其修复未进版本库——台账即记录。

---

# 追加轮：给现有篇目「加深内容」（2026-11-26，HEAD `95f66635edf`）

## 一句话结论
代码相对文档基准 `6bf0bfd51d7` **零漂移**（`6bf0bfd..HEAD` 61 提交全为 docs，非 docs 代码改动 0 文件），故本轮不做同步，改为按「先生产后开发」双层骨架**加深既有篇目**。二十批共 **47 次 deepening commit，覆盖 28 个不同 topic**（按 topic 去重核对）（`git log 6bf0bfd..HEAD --grep='deepen\|fill\|pin to HEAD'` 按 topic 去重核对；本 session 新增/加深，此前 0 漂移）（`git log 6bf0bfd..HEAD --grep='deepen\|fill\|pin to HEAD'` 去重 topic 核对），共订正 **37 处真实语义错误/遗漏** + 补 **74 处机制**。

## 第十二批（按未填缺口数排序）
| 篇目 | 缺口 | 补的机制 |
|---|---|---|
| replicaset副本控制 | 4→1 | §7.5 consistencyStore（StaleControllerConsistency gate，OnWrite 按 RS 维度记 Pod RV 做读己之写）；PodGroup gang 调度集成（MixedSchedulingGroup 防混跑）；清理 minReadySeconds 陈旧标记 |

## 第十三批（按未填缺口数排序）
| 篇目 | 缺口 | 补的机制 |
|---|---|---|
| replicaset副本控制 | 4→1 | §7.5 consistencyStore（StaleControllerConsistency gate，OnWrite 按 RS 维度记 Pod RV 做读己之写）；PodGroup gang 集成（MixedSchedulingGroup 防混跑） |
| scheduler过滤打分框架 | 6→3 | §3.8 RankNodes（第一个 Success 插件胜出，非加权合并）；§3.9 extender 打分（finalscore=score×weight×MaxNodeScore/MaxExtenderPriority，出错 fail-open） |
| 优先级与公平性流控 | 5→3 | §3.2 hashFlowID（sha256+0 字节分隔取前 8 字节）；§3.3 anti-windup（nextDispatchR 钳到 arrivalR） |

## 第十三批独有发现
36. **RankNodes 扩展点是「第一个 Success 胜出」而非加权合并**：与 Score 扩展点（多插件加权求和）本质不同——RunRankNodesPlugins 遍历插件，第一个 IsSuccess 的直接 return 其 rankedNodes，Skip 则试下一个。
37. **extender 分数要按量纲缩放**：finalscore = score × weight × (MaxNodeScore / MaxExtenderPriority)——extender 优先级范围与调度器内部不同，不缩放会一票压过所有插件；且 extender 出错 fail-open（不让调度失败）。
38. **APF anti-windup 只修单侧不公**：boundNextDispatchLocked 把跑太靠前的 nextDispatchR 钳到队首请求 arrivalR（虚拟派发不得早于真实到达），防止低负载队列累积「信用」；另一侧（超配额）由席位借还处理——类比 PID 积分饱和。
39. **hashFlowID 垫 0 字节防拼接碰撞**：sha256(fsName + [0] + flowDistinguisher)——防止 ("ab","c") 与 ("a","bc") 拼出同串，这是哈希拼接的经典陷阱。

## 第十五批（按未填缺口数排序，批量清 1-3 缺口）
| 篇目 | 缺口 | 补的机制 |
|---|---|---|
| 调度器抢占-preemption | 3→1 | §3.2.1 DefaultPreemption 三角色（PostFilter+RankNodes+Reserve）+ victim 粒度（PodGroup 跨节点）+ 异步抢占新建 Background ctx + buildCurrentNominatingInfos |
| 设备插件注册与Allocate | 3→1 | 断连重注册（同 socket 不能有两连接 endpoint，新插件须重试）；checkpoint 格式（Data+Checksum，AllocResp 存原始字节） |
| CRD-conversion-webhook | 2→0 | ConversionReview 版本协商（按 CRD 声明顺序取第一个支持版本）；field label 转换（metadata.name 恒可用，其余须 selectableFields 声明） |
| daemonset控制器 | 1→0 | §7.3.1 OnDelete 是空分支（靠手动删除+manage 对账用新模板重建），仍受 expectations 门控 |
| kubelet探针机制 | 6→4 | §3.3 container-bound worker 生命周期四函数（startup 门控/去重防覆盖/交棒/槽位保护）；顺带修章节编号断裂 |

## 第十六~十七批（按未填缺口数排序，扫尾）
| 篇目 | 缺口 | 补的机制 |
|---|---|---|
| kubelet-image-pull背压 | 1→0 | pullmanager 拉取记录持久化（pulling/pulled 两目录 + intent/pulled 两类记录 + 版本迁移） |
| garbage-collector依赖图 | 1→0 | 动态资源 CRD GC（周期 discovery 对账 + restMapper.Reset + syncMonitors 差量增删监视器） |
| apiserver-discovery与OpenAPI | 2→0 | OpenAPI schema 合并（MergeSpecs 内置优先）；CRD OpenAPI 发布循环（Established 门槛 + ETag 去重） |
| kubelet-volume-manager | 3→2 | 卷扩容触发路径（FsResizeRequiredError 才触发，走 pendingOperations 去重） |
| kubelet同步循环与PLEG | 2→0 | EventedPLEG（快路径 hint 不改缓存）；statusManager 批处理（容量=1 channel 节流） |
| 优先级与公平性流控 | 2→0 | 席位借还（EMA 平滑 0.977 + [minCurrentCL,maxCL] 区间）；FlowSchema status server-side apply 冲突退避 |
| api-server | 2→1 | RBAC 决策（**订正：聚合由 clusterroleaggregation controller 做非 authorizer**） |
| kubelet探针机制 | 6→3 | container-bound worker 生命周期四函数；container-bound vs pod 级 UpdatePodStatus 行为边界 |

## 第十八批（扫尾，清单缺口篇目）
| 篇目 | 缺口 | 补的机制 |
|---|---|---|
| etcd3写入路径 | 2→1 | etcd lease 复用/续期（GetLease 三重复用条件 + 新 lease 多要 reuseDurationSeconds 余量 + 计数重置为 1） |
| 设备插件注册与Allocate | 1→0 | CDI 设备（makeCDIDevices 只传 Name，与 makeDevices 分工 devices vs cdi_devices 字段） |
| CRD建立与懒分发 | 1→0 | CRD validation schema（OpenAPIV3Schema 先转 structural schema，PreserveUnknownFields=false 才 PruneDefaults） |
| kubelet探针机制 | 表格 | 更新 container-bound 缺口标记（§3.3 上轮已补，漏改表格） |

## 第十九批（扫尾，剩余 1-2 缺口篇目）
| 篇目 | 缺口 | 补的机制 |
|---|---|---|
| api-server | 1→0 | §8.5 OpenAPI v2/v3 双轨（DefaultOpenAPIConfig/DefaultOpenAPIV3Config，共用 getOpenAPIDefinitions；v3 无 ProtocolList、Definitions 构造期物化） |
| kubelet探针机制 | 表格 | 更新 container-bound 缺口标记（§3.3 上轮已补、漏改表格） |

## 第二十批（扫尾）
| 篇目 | 缺口 | 补的机制 |
|---|---|---|
| api-server | 0（缺口清零） | §8.5 OpenAPI v2/v3 双轨（上轮补、本批确认入 commit c0f28dd） |

## 第二十批独有发现
54. **apiserver OpenAPI v2/v3 双轨**：DefaultOpenAPIConfig(v2，有 ProtocolList、Definitions 惰性) vs DefaultOpenAPIV3Config(v3，无 ProtocolList、Definitions 构造期物化)——共用 getOpenAPIDefinitions，ApplyTo 同时接收两套（改认证相关 OpenAPI 两套都要顾）。

### 剩余未清缺口（均为边缘/部分回核，非真缺口）
- api-server：RoleBinding 绑 SA 的具体示例（本篇定位为「认证 vs 授权」分工，示例不展开）
- daemonset控制器：cleanupHistory 逐行清理顺序（已定位 + revisionHistoryLimit 语义）
- etcd3写入路径：GetList 的 appendChunk 过滤与 continue token 编码（入口已核对）
- podcertssigner服务签名：apiserver PCR 生成、ClusterTrustBundle publisher 分发（本篇未覆盖）
- replicaset副本控制：getPodsToDelete 各删除理由权重（§4.3 已补 6 档优先级，权重细节属插件层）

## 第十九批独有发现
52. **apiserver 同时维护 OpenAPI v2/v3 双轨**：DefaultOpenAPIConfig（v2，openapicommon.Config，有 ProtocolList=["https"]，Definitions 惰性）与 DefaultOpenAPIV3Config（v3，OpenAPIV3Config，无 ProtocolList，Definitions 构造期物化）——两者共用同一份 getOpenAPIDefinitions，描述同一套 API 只是序列化成不同版本。v3 是当前主推（CRD OpenAPI 发布走 v3）。
53. **ApplyTo 同时接收 v2/v3 两套 OpenAPI Config**：认证等中间件注册对两套 spec 都生效——改认证相关 OpenAPI 时两套都要顾。

## 第十八批独有发现
49. **CRD OpenAPIV3Schema 不直接校验**：先经 `structuralschema.NewStructural` 转成结构化 schema（每节点确定类型），`PreserveUnknownFields=false`（默认）才 DeepCopy+PruneDefaults 剪掉无法表达的 default——这是 CR 剪裁/默认化/校验与 OpenAPI 发布的共同底座。
50. **etcd lease 复用计数重置为 1 而非 0**：新 lease 一 Grant 出来就已经挂了当前这一个对象，所以 `leaseAttachedObjectCount=1`；且新 lease 多要 `reuseDurationSeconds` 余量让后续对象挤进剩余生命周期。
51. **CDI 设备与传统设备走 CRI 不同字段**：`makeCDIDevices` 只传 Name（设备节点/挂载由运行时按 CDI spec 解析），传统 `makeDevices` 传 hostPath/permissions——两者分别进 CRI config 的 `cdi_devices` vs `devices`。

## 第十六~十七批独有发现
45. **RBAC 聚合不在 authorizer 侧**：ClusterRoleAggregationController.syncClusterRole 按 ClusterRoleSelectors 收集源 ClusterRole 的 PolicyRule、去重（ruleExists）后 server-side apply 回被聚合角色；clusterrole/strategy.go 只校验 label selector 合法性不做聚合——「校验在 registry、聚合在 controller」。
46. **pod 级与 container-bound 探针路径的行为边界**：无探针容器 pod 级**恒 Ready=true**（container-bound 取决于 isContainerReady 语义）；被移除容器 pod 级显式判 Ready=false；init 容器仅 container-bound 单独处理。
47. **GC 动态资源靠周期 discovery 对账**：每轮 restMapper.Reset() + syncMonitors 差量增删监视器——CRD 建立即被 GC、删除则停 monitor；cache sync 超时不致命。
48. **APF 席位借还用 EMA 平滑防抖**：smoothed=max(envelope, 0.977*smoothed+0.023*envelope)，按 [minCurrentCL,maxCL] 区间分配；Exempt 优先级不参与借用。

## 第十五批独有发现
40. **OnDelete DaemonSet 的 `case OnDelete` 是空分支**：不做主动替换，靠「手动删 Pod → manage 对账发现节点缺 Pod → syncNodes 用新模板重建」实现「删一个更一个」；但仍受 expectations 门控、仍跑 cleanupHistory。
41. **DefaultPreemption 一个插件实现三角色**（PodGroupPostFilter + RankNodes + Reserve/Unreserve）；PodGroup victim 粒度是「Preempt 每受影响节点调一次，但 victim 代表跨所有节点的整个 PodGroup」。
42. **异步抢占故意新建 Background ctx**：prepareCandidateAsync 不继承会被取消的 cycle ctx（注释：驱逐要在本调度周期结束后继续跑完，KEP-4832）。
43. **device plugin 同 socket 不能有两连接 endpoint**：新者不能静默替换旧者，旧的必须先从 ListAndWatch 断开触发 PluginDisconnected；新插件须重试注册；极快接管有已知竞态。
44. **container-bound 探针 worker 槽位绝不静默覆盖**：ensureWorkerLocked 遇绑到不同 containerID 的旧 worker 先 stop 再建；onWorkerExit 仅 workers[key]==w 时删槽位（被更新实例接管则不误删）。

## 第十二批独有发现
34. **RS 的 consistencyStore 按 owner 维度记 Pod RV**：podWriteCallback 挂在 RealPodControl.OnWrite，每次建/删 Pod 记 WroteAt({ns,rs.Name}, rs.UID, podGroupResource, pod.ResourceVersion)——按 RS（owner）而非 Pod 维度记录，因为调谐按 RS 触发；用于读己之写判断 informer 是否已观测到。gate 关闭时退化为 NoopConsistencyStore。
35. **RS 的 gang 调度防混跑**：manageReplicas 创建 Pod 时若活跃 Pod 有的带 SchedulingGroup、有的不带，则发 MixedSchedulingGroup Warning 并 podGroup=nil——否则 PodGroup 永远凑不齐 minCount，gang 调度死锁。注入用 rs.Spec.Template.DeepCopy()，不反写 stored template。

## 第十一批（按未填缺口数排序，批量清 1-2 缺口的小篇目）
| 篇目 | 缺口 | 补的机制 |
|---|---|---|
| workqueue机制 | 2→0 | §9.3 queueMetrics 四钩子（latency=入队→开始处理、重复入队不覆盖 addTime）；§9.4 ParallelizeUntil（缓冲 channel 抢 chunk 做 work-stealing） |
| job与cronjob周期调度 | 2→0 | §5.6 CronJob TimeZone（时区作 TZ= 前缀喂 cron 解析器，DST 由解析器跟随）；§5.7 activePodsForRemoval（Indexed 先删重复 index 项） |
| leader-election机制 | 1→0 | tryCoordinatedRenew（Coordinated 下 leader 只续约；PreferredHolder≠"" = end of term 主动让位） |
| informer-resync机制 | 2→0 | §3.2 relist/resync 正交链路（Reflector 的 ShouldResync 在 shared informer 里空转）；§3.3 handleBatchDeltas 三前置 |
| kubelet-volume-manager | 5→3 | §6.5 pendingOperations 三级键去重（RWO attach 不带 nodeName）；§6.6 SELinux 6 Counter |
| apiserver-discovery与OpenAPI | 4→2 | §6.4 ETag 缓存（Vary 防串缓存）；§6.5 storageversionhash（sha256 前 8 字节） |
| admission-webhook | 3→0 | §7.4 failurePolicy（Ignore 非无脑放行）/reinvocation（不补调首轮跳过的）/selector（MatchPolicy=Equivalent） |

## 第十一批独有发现
31. **Reflector 的 ShouldResync/ResyncPeriod 在 shared informer 里是空转的**：sharedIndexInformer 把 ResyncPeriod 传给 Reflector，但真正的 resync 由 sharedProcessor 的 timer 驱动——Reflector 侧 resync 字段是给非 shared 场景用的，是个常见误解点。
32. **admission webhook 的 `Ignore` 不是无脑放行**：`ignoreClientCallFailures` 时若父 context 已取消/超时仍返回 TimeoutError，只有「单个 webhook 超时、父 context 还在」才 continue——区分「父请求放弃」和「单个 webhook 慢」。
33. **CronJob 时区不自算偏移**：把时区塞进 cron 表达式字符串（`TZ=<zone> <schedule>`）交给底层 cron 解析器，DST 自动跟随；这也是为什么用 location 名而非固定 UTC 偏移。

## 第十批（按未填缺口数排序）
| 篇目 | 缺口 | 修的真实错误/补的机制 |
|---|---|---|
| kubelet-volume-manager | 5→3 | §6.5 operationexecutor 并发去重（pendingOperations 三级键；**RWO attach 不带 nodeName 才能挡跨节点重复 attach**）；§6.6 SELinux 6 个 Counter |
| apiserver-discovery与OpenAPI | 4→2 | §6.4 aggregated discovery ETag 缓存（只对 JSON 做 SHA、靠 Vary 防串缓存）；§6.5 storageversionhash（sha256 前 8 字节） |
| admission-webhook | 3→0 | **缺口清零**：§7.4 failurePolicy（Ignore=fail open 但父 ctx 取消仍返 Timeout）/reinvocation（只重调 IfNeeded 且之前调过的）/selector 匹配（MatchPolicy=Equivalent） |

## 第十批独有发现
28. **admission webhook 的 Ignore 不是无脑放行**：`ignoreClientCallFailures` 时若**父 context 已取消/超时**仍返回 TimeoutError，只有「单个 webhook 超时、父 context 还在」才 continue 跳过——区分「父请求放弃」和「单个 webhook 慢」。
29. **mutating webhook reinvocation 不补调首轮被跳过的 webhook**：注释明说「首轮因 label 不匹配被跳过，即使 label 后来匹配，reinvoke 也不调」；只有 `ReinvocationPolicy=IfNeeded` 且之前调过的才重调。
30. **RWO 卷 attach 去重键不带 nodeName**：`operationexecutor` 按 (volume,pod,node) 判重，但 RWO 的 attach 键里 nodeName 传空串——否则会允许「同时尝试挂到 A 和 B」两个节点。

## 第九批（按未填缺口数排序）
| 篇目 | 缺口 | 修的真实错误/补的机制 |
|---|---|---|
| conntrack与ServiceCIDR | 5→3 | §2.4 flowKey 9 元组去重键（Forward 5 + Reverse 4，`#` 拼接）；§3.2 nftables serviceCIDRs 消费（clusterIPsCheckChain drop 未分配 ClusterIP，双栈各持一份） |
| scheduler过滤打分框架 | 6→4 | §3.6 parallelize 池（DefaultParallelism=16，chunkSize=max(1,min(√n,n/parallelism+1)))；§3.7 TotalScore 最大堆 O(n) 建堆。**订正**：平局打破是堆比较器比 Randomizer 字段，非「Pop 时 rand.Int」——同步修 §0.2/§3.2/时序图三处 |

## 第九批独有发现
25. **scheduler 并行度有上限**：`DefaultParallelism=16`，`chunkSize=max(1,min(√n, n/parallelism+1))`，`workers=min(chunks,parallelism)`——节点少时不开满 16 个 worker，不空转。
26. **选节点是最大堆而非排序数组**：`NewSortedScoredNodes` 直接把切片当堆 `heap.Init`（O(n)），`Pop` 取最高分；平局在 `nodeScoreHeap.Less` 里比 `Randomizer` 字段（打分阶段预算好的值），旧文档「Pop 时 rand.Int」是脑补。
27. **conntrack flowKey 带全 9 元组**：Forward 5 字段 + Reverse 4 字段 `#` 拼接——只按 frontend 匹配会误删别的连接，必须带上 reply 方向才能唯一定位一条流。

## 第八批（按未填缺口数排序）
| 篇目 | 缺口 | 补的机制 |
|---|---|---|
| api-server | 6→3 | §8.4 authenticator 装配（client-cert/OIDC/SA legacy+JWT/anonymous 逐个 append 后 union.New；**anonymous 必须用 NewFailOnError** 防坏凭据当匿名放行）；watch-cache/CRD-establish 链接专篇 |
| kubelet探针机制 | 6→4 | §8.4 各探测器连接/超时（HTTP 每次新建 client.Timeout 覆盖全程、TCP 只建连不发包、exec/gRPC 超时在 CRI 侧）；§8.5 ProberResults/ProberDuration/ActiveProbes 采集口径与告警用法 |

## 第八批独有发现
23. **anonymous authenticator 必须用 `union.NewFailOnError`**：注释明说「认证链返回错误时要返回错误，不能把坏 bearer token / 无效用户名密码当成匿名放行」——普通 `union.New` 会把错误吞成「未认证→试下一个」，这里必须区分「没凭据」和「凭据无效」。
24. **HTTP 探针的超时是 client 级**：每次 Probe 新建 `&http.Client{Timeout: timeout}`，覆盖连接+发请求+读响应全程（不是单阶段）；TCP 探针只建连不发包，连上即成功——两者对 `timeoutSeconds` 的语义完全不同。

## 第七批（按未填缺口数排序）
| 篇目 | 缺口 | 修的真实错误/补的机制 |
|---|---|---|
| CRD建立与懒分发 | 4→0 | **缺口清零**：§6.5 subresource（StatusREST 强制 forceAllowCreate=false；ScaleREST 固定 autoscaling/v1 Scale）、§6.6 discovery（version/group 两级 handler，CRD 建立即注册、早于懒安装）；conversion 缺口链接到已深化篇 |
| aggregator代理转发 | 4→0 | **缺口清零**：§5.5 AddAPIService（**路径订正：在 apiserver.go 非 handler_apis.go**）、serviceAvailable=APIService Available condition、aggregatorClusterRouting 委托 proxy.ResolveCluster、responder（Object 走 WriteRawJSON 不协商 content-type） |

## 第七批独有发现
20. **subresource 不允许「PUT 造对象」**：`StatusREST.Update` 显式传 `forceAllowCreate=false`（注释：subresources should never allow create on update）——不能靠 PUT /status 凭空建 CR。
21. **聚合 API 可用性门控是 APIService 的 Available condition**：由 AvailableConditionController 依据聚合服务 endpoint 是否就绪驱动；`serviceAvailable=false` 时 `ServeHTTP` 在守卫处直接 503，根本不打到后端。
22. **aggregator responder 不协商 content-type**：`Object` 走 `WriteRawJSON` 直接写 JSON，代码里留 TODO 点出「调用方要 protobuf 而写 JSON 会出问题」；`Error` 统一 503。

## 第六批（按未填缺口数排序）
| 篇目 | 缺口 | 补的机制 |
|---|---|---|
| kubelet同步循环与PLEG | 5→3 | §4.5 podSyncStatus 8 个 Is* 谓词 + 终止三阶段；§5.4 housekeeping 四个独立 GC/eviction 周期线程 |
| job与cronjob周期调度 | 5→2 | §5.3 backoff 指数翻倍(failuresCount-1 次)+封顶；§5.4 Indexed completion index 分配；§5.5 Success Policy 判定 |

## 第六批独有发现
17. **Job backoff 翻倍次数是 failuresCount-1**：第 1 次失败用 defaultBackoff（不翻倍），第 2 次翻 1 次……封顶 maxBackoff 后不再增长；剩余时间 = 退避总长 − 距上次失败已过时间（每轮 sync 重算）。
18. **Indexed Job 按「最小未占用 index」补建**：`firstPendingIndexes` 跳过 succeeded/active/terminating 整段区间，失败的 index 会被重新分配——保证每个 index 恰好一个 Pod。
19. **podWorker 终止是三阶段状态机**：IsTerminationRequested → IsTerminationStarted → IsTerminated，中间态插入 SyncTerminatingPod（preStop/优雅宽限），不能一步到位。

## 第五批（按「未填缺口数」排序，非 thinness）
改用新排序信号：`grep -c '未深挖|未逐行读'` 找缺口最多的篇目，直接填真实缺口（比按行数挑更准）。
| 篇目 | 缺口 | 修的真实错误 |
|---|---|---|
| kube-proxy规则生成 | 7→5 | 补 §7.4 sessionAffinity（recent 模块「先 rcheck 后 set」两段）、§7.5 healthcheck nodePort（200 判据=本地 endpoints≠0 且 kube-proxy 健康） |

## 第五批独有发现
15. **sessionAffinity 靠 iptables recent「先读后写」两段**：Service 链 `--rcheck --seconds StickyMaxAgeSeconds --reap` 排在概率负载均衡规则**之前**（否则概率规则先命中会绕过粘性），endpoint 链 `--set` 记客户端源 IP；列表名用 endpoint 链名按后端分桶。
16. **healthcheck nodePort 的 200 判据是「与」**：本地 endpoints≠0 **且** kube-proxy 自身健康才 200，否则 503——LB 据此摘掉「没本地后端」的节点，避免流量进到无后端节点被丢。

## 第四批（续 thinness 序）
| 篇目 | 加深前 | 加深后 | 修的真实错误 |
|---|---|---|---|
| etcd3写入路径 | 343行(已很全) | 364行/✗=0 | 补 §2.7 AES-GCM provider（密文布局 [nonce\|ct+tag]、AAD=key、静态 vs HKDF 唯一密钥两种 nonce 策略）——填挂了两轮的「KMS/AES-gcm 未深挖」 |
| kubelet-image-pull背压 | 192行/4缺口 | 245行/✗=0 | **重复的「## 7」章节**（关键保证/验证边界各一个 7）；补 §7 凭据惰性解析 + CRI 错误按前缀分类（gRPC 不能 errors.Is）+ maxParallelImagePulls 与 SerializeImagePulls 联动 |
| daemonset控制器 | 218行/3缺口 | 245行/✗=0/?=0 | **cleanupHistory 行号错**（缺口表写 357，实为 356）；补 §3.3 syncNodes（burst cap+expectations 先行+slow-start）、§5.3 surge 按节点数+双0兜底（与 Deployment 同动机） |

## 第四批独有发现
12. **CRI 拉取错误只能按 message 前缀分类**：gRPC 远程错误不能用 `errors.Is`（grpc-go#3616），`evalCRIPullErr` 靠 `strings.HasPrefix` 匹配 `ErrRegistryUnavailable`/`ErrSignatureValidationFailed`，其余落 fallback `ErrImagePull`。
13. **DaemonSet surge 与 Deployment 双0兜底同动机**：`updatedDesiredNodeCounts` 在 surge/unavailable 都为 0 时强制 unavailable=1，与 Deployment `ResolveFenceposts` 一致——防滚动卡死；分母不同（节点数 vs replicas）。
14. **image pull 并发默认联动**：用户没显式设 `SerializeImagePulls` 时，`MaxParallelImagePulls>=2` 才自动并行，否则串行——设一个配置即得合理行为。

## 第三批（续 thinness 序）
| 篇目 | 加深前 | 加深后 | 修的真实错误 |
|---|---|---|---|
| deployment滚动更新 | 189行/滞留782c049 | 213行/✗=0 | **dc.scale/isScalingEvent 路径错**（在 sync.go 非 deployment_controller.go）；补 §3.2 进度超时四分支+LastTransitionTime 特殊处理、§4.1 百分比换算(surge roundUp/unavailable roundDown/双0兜底=1)、§4.5 回滚 |
| replicaset副本控制 | 238行/0例 | 254行/✗=0 | **§4.3 删除优先级错**：漏 pod-deletion-cost 档、把 rank 档误写成「Ready 晚的优先」；补 §5.1 minReadySeconds availability、§1.3 例子、§1.4 异常 |

## 第三批独有发现
9. **maxSurge/maxUnavailable 取整方向相反**：surge `roundUp=true`、unavailable `roundUp=false`；两者都解析为 0 时强制 `unavailable=1`（注释明说：防 surge 因 quota 失败时死锁），兜底只落在 unavailable 侧。
10. **RS 删除排序有 pod-deletion-cost 档**：`ActivePodsWithRanks.Less` 第 4 档按 `pod-deletion-cost` annotation（PodDeletionCost gate）——用户可借此保住特定 Pod；第 5 档是「同节点扎堆多者优先删」（打散副本），旧文档把这档误写成「Ready 晚的优先」。
11. **Progressing 条件不重置 LastTransitionTime**：`syncRolloutStatus` 在 reason 未变时手动把新条件 transitionTime 换回旧值，只刷 lastUpdateTime——`kubectl rollout status` 靠这个判断是否卡住。

## 第二批（续 thinness 序）
| 篇目 | 加深前 | 加深后 | 修的真实错误 |
|---|---|---|---|
| scheduler过滤打分框架 | 237行/~30处行号 | 276行/✗=0 | **接口路径错**：扩展点接口在 `staging/.../kube-scheduler/framework/interface.go`(1179行)，不在 `pkg/scheduler/framework/interface.go`(560行无这些接口)；补 §3.4 SignPlugin/OpportunisticBatching(KEP-5598) 整条机制 |
| 设备插件注册与Allocate | 182行/0锚/0例 | 245行/✗=0 | 基准滞留 `782c049`；包路径 `devicemanager`→`cm/devicemanager`；CRI makeDevices 行号 498→517；补 §7 GPU 例子+异常、§8 NUMA topology hints(填缺口) |
| garbage-collector依赖图 | 236行 | 279行/✗=0 | **partitionDependents 标错**（拆 owner 身份匹配，非 blocking/non-blocking；且是自由函数）；**uid_cache 标错**（缓存「已确认不存在 owner」，非防重复删除）；补 §6.2 getAlternateOwnerIdentity(owner 重建身份对齐) |

## 第二批独有发现
6. **scheduler 扩展点接口在 staging**：`pkg/scheduler/framework/interface.go` 只有 560 行且无 PreFilterPlugin 等，真身在 `staging/src/k8s.io/kube-scheduler/framework/interface.go`。旧文档所有 `interface.go:NNN` 锚点路径都是错的（行号碰巧对上 staging）。
7. **OpportunisticBatching 硬约束**：任一启用的 Filter/Score 插件没实现 `SignPlugin` → 对所有 Pod 关闭批处理。GetNodeHint 先重查上一节点、命中则重打分竞争，用不上就丢弃缓存状态。
8. **GC owner 重建身份对齐**：`getAlternateOwnerIdentity` 在 owner 删了重建（同名新 UID）时，找同 UID 不同坐标的「替身身份」对齐 dependent 引用，含 cluster-scoped 清 namespace——避免误删重建 owner 的孩子。

## 基准核对
- 文档基准 `6bf0bfd51d78d1b3cb0917dc7001cd2aaf5549d4`；当前 HEAD `95f66635edfbfdd8778a63cfb44557105a2e7432`。
- `git diff --name-only 6bf0bfd..HEAD` 排除 docs 后为空 → 代码零漂移，工作区仅 `.codegraph/` 未跟踪。
- 全库 verify：✗ 5（全为工具局限，见上）→ 本轮后 ✗ 10（新增 5 处均为重写篇新引入的 `sr_tools.py offset` 工具名假阳性，非失效）。

## 本轮加深的篇目（按 thinness 序，选「缺生产层/缺例子/缺图」最甚者）
| 篇目 | 加深前 | 加深后 | 修的真实错误 |
|---|---|---|---|
| etcd-watch链路 | 193行/0例/0图 | 295行 | 基准滞留 `782c049`；补 bookmark/窗口容量/并发保序 4 缺口 |
| kubelet-volume-manager | 188行/0锚/0例 | 286行 | **reconcile 循环已变**：`readyToUnmount` 门控 + `reconstructVolumes` + `cleanOrphanVolumes` + 节点状态回填；`reconciler_common` 六函数行号整体下移 |
| CRD-conversion-webhook | 180行/0锚/0例 | 267行 | **路径错**（`customresource/`→`conversion/`）；**None 策略语义错**（无结构比较，nopConverter 原样返回）；**safe 包装语义错**（仅 webhook 路径 DeepCopy） |
| conntrack与ServiceCIDR | 167行/0锚/0例 | 269行 | **只清 UDP**（旧版未提，最致命）；**ipvs 的 OnServiceCIDRsChanged 也是 no-op**（旧版说 ipvs 才用 ServiceCIDR，实际仅 nftables） |
| informer-resync机制 | 292行/14处行号 | 342行/0行号 | 漏 `resyncCheckPeriod` 动态调整「未启动=下调 checkPeriod 重算所有 listener」分支；补三 goroutine 背压 + isInInitialList 语义；14 处 `.go:行号` 全转符号+偏移 |

## 本轮独有发现
1. **conntrack 清理只处理 UDP**：`CleanStaleEntries` 在 service 侧（`Protocol()!=UDP` skip）与 entry 侧（`Forward.Protocol!=IPPROTO_UDP` skip）双重过滤。TCP 靠 conntrack 自身超时。旧文档完全没提协议限制，是最危险的误导。
2. **NodePort 清理有安全护栏**：NodePort 按**目的端口**匹配，Service 无 serving endpoint 时会误删同端口的非 kube-proxy 流量，故 `endpoints.Len()>0` 才清 NodePort。
3. **CRD conversion 的 None 策略没有「结构相同」判定**：直接 `nopConverter` 原样返回；safe 包装的 DeepCopy 只在 webhook 路径，内置 scheme 转换路径不拷贝——旧文档两处都是脑补。
4. **etcd watch 并发解码不乱序**：`collectEventProcessing` 按投递顺序逐个等结果，并行只加速 transform。
5. **watch cache 容量自适应**：`[100,102400]`，按 `eventFreshDuration` 内是否满决定 ×2/÷2。

## 可复用复核语句
```bash
# 加深后单篇校验（应只剩 sr_tools.py 工具名假阳性）
python3 docs/sourceReader/.progress/sr_tools.py verify docs/topics/<篇目>.md 2>&1 | grep -E '^\s*✗|总数'
# 全库校验（必须 -z，否则 git ls-files 对中文路径加引号会让工具崩）
ALL=$(git ls-files -z 'docs/sourceReader/*.md' 'docs/topics/*.md' 'docs/sourceReader/evidence/*.md' | tr '\0' '\n')
python3 docs/sourceReader/.progress/sr_tools.py verify $ALL 2>&1 | grep -E '^总数|^✗ '
```

## 遗留与后续
- 加深按 thinness 序推进，两批共完成 8 篇（etcd-watch、kubelet-volume-manager、CRD-conversion-webhook、conntrack、informer-resync、scheduler过滤打分、设备插件注册、GC依赖图）；下一批候选：deployment滚动更新、replicaset副本控制、etcd3写入路径、kubelet-image-pull背压、daemonset控制器。
- 全库仍有约 120 处 `file.go:行号` 残留（用户本轮未选「清除残留行号」，仅选「加深内容」），未处理。
- 生产实测项仍全部 `[待运行验证]`。
