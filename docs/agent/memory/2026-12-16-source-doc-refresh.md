# 2026-12-16 源码文档库同步（b5855974582）+ 锚点盲区清零

## 1. 一句话结论

文档库按 HEAD `b58559745824becd5d88c9aeda9a45c8e4b9d674` 同步完毕，并把**锚点可校验率**从 2341 条（✓1738 / ✗13 / ?578 / 另有 238 行完全不可解析的盲区）提升到 **2749 条全部可解析、0 失效、0 歧义、0 盲区**。新增内容 12 处，全部回源码取证。

## 2. 环境

| 项 | 值 |
|---|---|
| 仓库 | `/Users/vincent/workspace/12_GO/src/github.com/kubernetes/kubernetes` |
| 代码基准 | `b58559745824becd5d88c9aeda9a45c8e4b9d674`（2026-12-15，Go 1.27.5） |
| 文档规模 | sourceReader 23 篇 + topics 34 篇 + evidence 2 篇 |
| 校验工具 | `docs/sourceReader/.progress/sr_tools.py`（`verify` / `offset`） |
| 未提交 | 是。只改文档，未 commit / 未 push / 未部署 |

## 3. 操作前状态

- 全库 verify：总 2341、✓1738、✗13、?578。
- 盲区（`（:N）` 这类记法）24 篇共 **238 行**，verify 完全看不到。
- 覆盖清单 `coverage-inventory.md` 有 15 条「待办」。

## 4. 关键机制：三类引用为什么会被静默漏掉

```mermaid
flowchart TD
    A["文档里的一行引用"] --> B{"是否命中 4 种可解析记法?"}
    B -->|"① path#Sym+off（定义行 :N）"| P1["verify 校验<br/>defline 比对 + 符号存在性"]
    B -->|"② path · Sym +N"| P1
    B -->|"③ #Sym+N（同行续写）"| P1
    B -->|"④ Sym+N / Sym（N）"| P1
    B -->|"都不是"| B2["解析数 = 0<br/>不进 total"]
    B2 --> B3["静默零校验<br/>文档漂移时无任何告警"]
    B3 --> B4["典型形态：<br/>（:N）、path · Sym（:N）、<br/>裸 file.go:N、中文括号（422）"]
    style B3 fill:#fdd,stroke:#c00
    style B4 fill:#fdd,stroke:#c00
```

**为什么这类漏洞危险**：`verify` 的 `total` 只统计能解析的引用，盲区既不报 dead 也不报 ambiguous——**绿色等于没检查**。所以「verify 全绿」本身不能证明文档没过期，必须先证明没有盲区。

## 5. 取证与实测结论

### 5.1 两个必须记住的记法陷阱

| 陷阱 | 现象 | 正解 |
|---|---|---|
| 非导出类型方法不写括号 | `` `pkg/.../server.go#completedConfig.New+0` `` → 解析成符号 `completedConfig` 后报 `ANCHOR SYMBOL MISS`（**静默截断**） | 必须写 `#(*completedConfig).New+0` |
| 同一行写两个全路径 | 会改变该篇的「主导目录」启发式，把同篇其它 `foo.go:N` 短引用解析到**错目录**变 dead（实测 job 篇 `utils.go:100/244` 从 `pkg/controller/cronjob/utils.go` 打歪到 `pkg/controller/job/util/utils.go`） | 第二个引用改用同行续写 `#Sym+0`（定义行 :N） |

另有一条工具限制：`func`/`type`/`const`/独立 `var` 会被索引，但 **`var (...)` 块内的成员不会被索引**（`go_anchor.py` 的 `VAR_CONST_RE` 要求行首字面 `var`/`const`）。`pkg/proxy/metrics/metrics.go` 的 `LocalhostNodePortListeners` 等就属此列，只能按「文件 + 行号 + 变量名」给位置。

### 5.2 本轮发现的真实文档错误（非记法问题）

| 文档 | 原文 | 实际 |
|---|---|---|
| 09-kubelet同步循环 | `RequestPodRelist` 是 PLEG 的触发者 | 它是 **Kubelet** 的方法（`pkg/kubelet/kubelet.go#(*Kubelet).RequestPodRelist+0`，:3925），PLEG 只提供通道 |
| 13-job与cronjob | `ensureJobConditionStatus` 在 :1652 | :1652 是**调用点**；定义在 `job_controller.go:2146`（包级函数） |
| 08-controller副本控制 | `ExpectCreations` 等属 `*ControlleeExpectations` | 属 `*ControllerExpectations`（:234/:238/:228）；`ControlleeExpectations` 只有 `isExpired`/`Add`/`Fulfilled`/`GetExpectations`/`MarshalLog` |
| 14-daemonset | `manage` 在 :975 | :975 是调用点，`manage` 定义在 :1003 |
| 16-kube-proxy | nftables `NewProxier` :226、`syncProxyRules` :1163 | :221、:1131（原文都是调用点） |
| 17-CRD扩展与聚合层 | 全部 `pkg/apiserver/*.go` 路径 | HEAD 上不存在，实际在 `staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/` 与 `staging/src/k8s.io/kube-aggregator/pkg/apiserver/` |
| 20-CSI存储插件 | `getAttachmentName` :70 | :70 是调用点，定义在 :595 |

### 5.3 新增内容（12 处，全部回源码取证）

| # | 文档 | 内容 | 取证要点 |
|---|---|---|---|
| 1 | `docs/topics/api-server.md` | §8.4 OIDC JWKS 限流闸门 | `rate.NewLimiter(0.1, 3)` = 6 次/分、突发 3；`Delay() > 0` 也算拒绝而非排队；`Cancel()` 也挂在错误路径 ⇒ 只对成功请求扣配额 |
| 2 | `docs/sourceReader/05-apiserver启动与路由.md` | §1.4 监听器两个 header 上限 | `MaxHeaderBytes` 1 MiB 挡字节洪水；`maxHeaderValueCount=16384` 挡「值个数」洪水（注释：~16 for header + ~48 for value）；两个构建标签 shim 已删 |
| 3 | `docs/sourceReader/15-garbage-collector垃圾回收.md` | §3.1.1 接线处两道硬化 | `gcHTTPClient.CheckRedirect` 报错（:657）；`validateNamespaceWithOptionalName` 校验路径段 |
| 4 | `docs/sourceReader/02-kubectl-run全路径走读.md` | `transformResponse` 的 stream error 分支 | Go 1.27 起 `net/http` 换了自己的 stream error 类型，`type switch` 不再命中，改用 `stderrors.As` 穿透包装 |
| 5 | `docs/sourceReader/04-kubectl客户端.md` | §5 `kubectl proxy` header 上限 | `MaxHeaderValueCount: 16384`，与 apiserver 取同一数值，否则「直连能过、走 proxy 431」 |
| 6 | `docs/sourceReader/17-CRD扩展与聚合层.md` | §7 CRD OpenAPI 路由模板化 | go-restful 把每条 route 的正则常驻进程生命周期；固定 `"/apis/{group}/{version}/{plural}"` 模板 ⇒ 正则数量为常量，避免「CRD 数量 = 内存增长」 |
| 7 | `docs/sourceReader/10-kubelet-CRI运行时.md` | §5d KEP-5714 命名空间合法性契约 | 6 行组合表：user ns 只许 POD/NODE；cgroup ns 禁 POD/TARGET；NODE+非特权 READ_WRITE 禁；cgroup NODE + user POD 禁 |
| 8 | `docs/topics/kube-proxy规则生成.md` | §5.4 三个 localhost NodePort 指标 | nftables 需要「监听器数量」因为 UDP/SCTP localhost NodePort 只能靠用户态代理收包，iptables 走 reject 链无监听器概念 |
| 9 | `docs/sourceReader/19-kubeadm集群引导.md` | §1.3 cgroupDriver 回退警告 | 现在是 warning（`checks.go:140`），源码留着 `// TODO: return an error once the kubelet drops the fallback support` |
| 10 | `docs/sourceReader/19-kubeadm集群引导.md` | 子命令注册段补锚点 | `NewKubeadmCommand`（:32）内 +51~+62 = 第 83~94 行，逐条 `AddCommand` 与原文吻合 |
| 11 | `docs/sourceReader/00-文档说明与约定.md` | §3 记法规范补两条陷阱 | 括号形式 + 同行续写（用不可解析的散文描述，避免示例本身被 verify 抓成 dead） |
| 12 | `docs/sourceReader/.progress/coverage-inventory.md` | 15 条待办转 ✅，§A 更新为 2749/0/0 | — |

## 6. 终态数据

| 指标 | 操作前 | 终态 |
|---|---|---|
| 可解析引用总数 | 2341 | **2749** |
| 失效（dead/STALE） | 13 | **0** |
| 歧义（ambiguous） | 578 | **0** |
| 盲区行数 | 238 | **0** |
| 覆盖清单待办 | 15 | **0** |

**引用总数上涨 404 条这件事本身就是收益**：不是文档写多了，是原本「写了但没人查」的引用被转成了「写了且每次都查」。

## 7. 本次独有发现（可复用）

1. **绿色不等于正确**。`verify` 只统计能解析的引用；要证明文档没过期，必须**同时**跑盲区检测。判据：盲区计数为 0 才能说「全绿」。
2. **「行号对不上」八成是「定义行 vs 调用行」混淆**。本轮 7 处真实错误里 5 处是这个原因。判据：`（定义行 :N）` 必须等于 `func`/`type`/`const` 那一行，不是函数体内的某次调用。
3. **`（422）`、`（404）`、`（1）` 会被盲区启发式误伤**（HTTP 状态码、mermaid 图计数）。改写成 `→ 404` 或纯文字即可。
4. **并发改同一篇会静默打架**：两个 agent 同时改 `14-daemonset控制器.md`，后者的 15 条 replace 全部 MISSED 但 verify 仍绿——**先 `git diff --stat` 确认归属再动手**。
5. **工具盲区要写进规范而不是绕开**：`var (...)` 块成员索不到，就把「文件 + 行号 + 变量名」写成规范里的一条，而不是硬塞一个假锚点。

## 8. 幂等性验证

全库 verify 跑两遍结果一致（2749/0/0/0）；盲区检测两遍均为 0。重跑命令：

```bash
cd docs/sourceReader/.progress
python3 sr_tools.py verify ../*.md ../../topics/*.md ../evidence/*.md --json
```


## 10. 补充：修掉校验工具自身的两个正则缺陷（本轮最重要的发现）

写完备注后再做了一次「断言是否真被校验」的统计，发现 **71 条 `（定义行 :N）` 被记录下来却从未参与比对**，原因是 `sr_tools.py` 的两个正则：

| 缺陷 | 现象 | 后果 |
|---|---|---|
| 断言前必须紧跟 `（` | 写成 `` `Sym+0`，定义行 :N） ``（半角逗号）时，断言组不匹配 | 锚点照收，`（定义行 :N）` **静默跳过** |
| 断言后必须紧跟 `）` | 写成 `（定义行 :N，=第 X 行）` 或 `（定义行 :N）置 true` 时同样跳过 | 同上 |

已改为 `[（，,]` 前缀 + `[^）]*` 中间容错。**修完立刻抓出 4 条本次新写锚点的 STALE**（`ServeOnListener` :250→:251、`SecureServingInfo.Serve` :172→:162、`DeprecatedInsecureServingInfo.Serve` :38→:43、`PodConfig.Merge` :152→:146）——说明这些错误原本就存在，只是工具看不见。

随后又把 **7 处区间写法** `` `Sym+196` ～ `+200`（定义行 :929） `` 统一改成断言在区间**起点**（`` `Sym+196`（定义行 :929）～ `+200` ``），因为区间尾部的裸 `+200` 没有路径、工具无法绑定。

最终：**未绑定断言 71 → 4**，剩余 4 条是纯说明性文字（无路径的 `（定义行 :136）`、括号内嵌套说明），不构成可校验对象。

**教训**：验证工具的「绿色」必须自己先被验证。判据是——**断言总数 vs 实际参与比对的断言数**，两者不等就说明有静默跳过。


## 11. 补充：evidence 2 篇此前完全在校验范围外

`docs/sourceReader/evidence/*.md` 用的是旧记法「文件路径:符号名」（`store.go:prepareKey`），而 `sr_tools.py` 只认 `#Sym+off` 一族 ⇒ 这 2 篇 verify 报 **`total: 0`**，**210 处锚点从未被检查过**。

自建校验器（临时，`/tmp/srchk/evcheck.py`）逐条核验后，修掉 9 处：

| 问题 | 数量 | 处置 |
|---|---|---|
| 裸文件名无目录（`policy/checker.go:`、`registry/rest/meta.go:`、`storage/txn.go:`、`storage/testing/recorder.go:`） | 6 | 补全 `staging/src/k8s.io/apiserver/pkg/…` 前缀 |
| `store.go:` 同名两文件（registry Store vs etcd3 store） | 25 | 按符号归属消歧：registry 15 处、etcd3 10 处 |
| 消歧时打错 2 处 | 2 | `GuaranteedUpdate` 归 etcd3/store.go:437（主体 +438 正确）；`WatchPredicate` 归 registry/store.go:1587 |

终态：evidence 2 篇 **210 条锚点全部命中、0 缺失**；头部基准由旧 `3596eb69d25` 更新到 `b58559745824becd5d88c9aeda9a45c8e4b9d674`。

**同时确认**：主库 57 篇**零**裸 `file.go:Symbol` 记法（全部使用 `#Sym+off`），所以这个盲区只在 evidence 存在。

## 12. 补充：一条 BSD grep 假阴性

排查 `prepareKey` 时用 `grep -E "\b$s\b"` 连续 7 次返回空，误以为符号被删。实际是 **macOS BSD grep 不支持 `\b` 词边界**，静默零匹配。换成普通子串 grep 后一次命中。**命令说「没有」时先怀疑工具。**

## 13. 最终验收（2026-12-16 15:26）

| 检查项 | 结果 |
|---|---|
| `sr_tools.py verify` 全库 | **2749 / dead 0 / ambiguous 0 / ok 2749** |
| 未绑定断言 | 71 → 4（余 4 条为纯说明文字） |
| evidence 锚点 | **210 / 0 缺失** |
| 盲区（`（:N）` 类） | **0 行** |
| 导航断链 | **0**（修掉 `sourceReader/README.md` 的 `topics/README.md` → `../topics/README.md`） |
| 头部基准 | 23 篇 + 33 篇 topics + 2 篇 evidence 全部指向 `b58559745824becd5d88c9aeda9a45c8e4b9d674` |
| 是否新增篇目 | **否**（16 项能力全部落进现有篇目，见 coverage-inventory §D） |
| 开发备注 | 本文件 |

篇数：sourceReader **23** + topics **33** + evidence **2**（未变）。

## 9. 遗留与后续

- 未 commit / 未 push（用户未要求发布）。
- `?578` 的历史歧义已随盲区清零一并消解，但**「说明性引用」**（`· 说明性`）仍是 0——若将来重新引入解释性行号，需重新纳入统计。
- 子代理并发改同一篇的冲突**只能靠人工确认**，工具无锁。若后续再做批量改写，建议按文件分片派发并先比对 `git diff --stat`。
