[上一篇](../sourceReader/21-设备插件与网络边界.md) · [总目录](../sourceReader/README.md) · [返回专题索引](../sourceReader/README.md#专题topics)

# etcd watch 链路

> **代码基准**：`4df86306ddd3eec19d82d8a2fbf6e36d95a17f41`（2026-12-24），Go 1.27.5（`.go-version`）。全部「符号+偏移」在当前工作区（HEAD + 无相关未提交改动）复核。（2026-12-24 刷新：全库 2755 锚点在 HEAD `4df86306ddd3eec19d82d8a2fbf6e36d95a17f41` 复核，✗0/?0；旧基准 `b58559745824becd5d88c9aeda9a45c8e4b9d674` 2026-12-15）
> **范围**：覆盖 kube-apiserver **服务端 watch 推送链路**——etcd3 watcher → watchChan 事件处理 → Cacher（watch cache）→ apiserver watch handler → 客户端。**不覆盖**客户端 informer 的 resync/DeltaFIFO（见 [informer-resync机制](informer-resync机制.md)）、etcd 写入路径（见 [etcd3写入路径](etcd3写入路径.md)）。
> **锚点记法**：函数内偏移以函数声明行为 `+0`，如 `w.Watch+0`；`+N` 为符号体内第 N 行。行号用 `sr_tools.py offset` 实时取，正文不写绝对行号。
> **事实红线**：生产实测与代码推断分开标注；未在真实集群验证的运行期行为标 `[待运行验证]`。

---

## 0. 结论速览

### 0.1 当前能做什么、谁能用、得到什么

| 使用方 | 触发场景 | 得到的可观察结果 |
|---|---|---|
| `kubectl get <资源> -w` / `kubectl get --watch-only` | 终端保持连接 | 资源一变就打印一行事件（ADDED/MODIFIED/DELETED） |
| informer / 控制器（Reflector） | 启动后 List 一次再 Watch | 本地缓存与 apiserver 持续一致，触发 OnAdd/OnUpdate/OnDelete |
| 任何持有凭据的客户端 | 发 `?watch=true` 的 GET | 一个不结束的 HTTP chunked 流，逐条推 watch.Event |

### 0.2 关键结论与边界

1. **Cacher 是读扩展关键**：同一资源的多个 watch 共享一份内存 buffer 与一条 etcd watch，**不打 etcd**（`Cacher.Watch`）。
2. **背压而非丢弃**：watchChan 的事件分发是阻塞 select——客户端消费慢时反向阻塞 etcd 事件读取，**不丢事件**（`sendEvent` / `queueEvent`）。这与 PLEG 的丢弃策略相反。
3. **三种数据事件 + 一种进度事件**：ADDED/MODIFIED/DELETED，外加 bookmark（progressNotify，仅客户端显式 `AllowWatchBookmarks` 才有）。
4. **先全量后增量**：watchChan 启动先 sync（List 当前状态产 ADDED），再 startWatching 增量（`wc.run`）。
5. **并发解码不乱序**：`ConcurrentWatchObjectDecode` 让 transform 并行，但收集端 `collectEventProcessing` 按投递顺序逐个等结果，**下发顺序与 etcd 一致**。
6. **watch cache 是有界滑动窗口**：容量在 `[100, 102400]` 间按事件新鲜度自适应伸缩；窗口外的事件只能靠 relist 补，不能靠 cache 回放。

---

## 1. 生产视角

### 1.1 参与者、真实入口与前置条件

- **真实入口**：客户端对一个集合 URL 发带 `?watch=true` 的 GET，例如 `GET /api/v1/namespaces/default/pods?watch=true&resourceVersion=<RV>`。
- **前置条件**（缺一即被拒或降级）：
  - **身份与鉴权**：请求必须携带有效凭据，且对该资源有 `watch`（通常连带 `list`/`get`）权限；否则在到达 watch handler 之前就被鉴权过滤器拒绝。
  - **resourceVersion 语义**：`RV=0`（legacy）→ 先全量后增量；`RV="<当前>"` → 只推增量、不等全量；`RV` 指向已被 etcd compact 掉的版本 → 返回 "too old resource version" 类错误，客户端必须 relist。
  - **bookmarks**：仅当请求带 `AllowWatchBookmarks=true` 且 `WatchList` feature gate 打开时，服务端才发 bookmark 进度事件；否则客户端收不到 bookmark。

### 1.2 生产主流程图

```mermaid
flowchart TD
    A["客户端 (kubectl -w / informer Reflector)"] --> B{"前置条件满足?<br/>凭据+watch权限+RV合法"}
    B -->|否| C["被过滤器拒绝<br/>401/403，或 RV too old → 客户端 relist"]
    B -->|是| D["apiserver watch handler<br/>识别 watch=true"]
    D --> E{"该资源是否启用<br/>watch cache (Cacher)?"}
    E -->|是| F["Cacher.Watch<br/>从内存滑动窗口回放历史 + 订阅后续"]
    E -->|否/缓存未覆盖| G["etcd3 watcher.Watch<br/>直连 etcd"]
    F --> H["watchCache 事件循环<br/>etcd → 内存 window → 各订阅者"]
    G --> H
    H --> I["watchChan 事件处理<br/>transform 过滤/转换"]
    I --> J["serveWatchHandler<br/>序列化成 chunked 流"]
    J --> K["客户端逐条收 watch.Event<br/>ADDED/MODIFIED/DELETED/BOOKMARK"]
```

图下交代：

- **前提**：客户端凭据有效、有 watch 权限、RV 合法。
- **分支**：命中 watch cache 走内存回放（绝大多数读）；未启用或未覆盖走 etcd3 直连。
- **终点**：一条不结束的事件流；断连后客户端用最后 RV 重连或 relist。

### 1.3 输入、处理、输出与接收方

| 环节 | 触发者/接收者 | 前置条件 | 输入 | 实际处理 | 可见输出 |
|---|---|---|---|---|---|
| 发起 watch | 客户端 → apiserver | 凭据+权限 | `?watch=true&resourceVersion` | 路由到 watch handler | 长连接建立 |
| 选数据源 | watch handler | 资源配置 | key/pred | Cacher 或 etcd3 | `watch.Interface` |
| 全量对齐 | watchChan | 需要初始事件 | 当前 etcd 状态 | List 产 ADDED | 一批 ADDED |
| 增量推送 | watchChan / Cacher | etcd 可达 | etcd 事件 | 转成 K8s Event | MODIFIED/DELETED/BOOKMARK |
| 客户端消费 | informer | 连接保持 | watch.Event | 进 DeltaFIFO | OnAdd/Update/Delete |

### 1.4 主流程、业务分支与异常结果

- **正常路径**：建立连接 →（按需）全量 ADDED → 增量事件 → 客户端持续消费。
- **缓存命中 vs 直连**：启用 Cacher 的资源，多客户端共享一条 etcd watch；直连只发生在未启用 cache 或 cache 未覆盖的场景。
- **客户端过慢**：不丢事件——`sendEvent` 阻塞在 `resultChan`，反压 `incomingEventChan`，最终反压 etcd 读取；Cacher 侧对慢订阅者有 `dispatchTimeoutBudget` 超时后关闭该订阅者（避免一个慢客户端拖垮整批）。
- **RV 过旧 / etcd compaction**：etcd watch stream 返回错误，`startWatching` 收到后 `sendError` 并结束该 watchChan，客户端必须 relist。
- **连接断开**：客户端拿到已收到的最大 RV，重连时带上；若该 RV 已被窗口淘汰，退化为 relist。

### 1.5 一次真实操作示例

场景：default 命名空间里 `kubectl get pod -w`，随后另一个终端 `kubectl run` 起一个 pod，再把它删掉。

| 步 | 动作 | 客户端可见 |
|---|---|---|
| 1 | `kubectl get pods -w`（RV=0，legacy） | 连接保持，**先收到一批 ADDED**（当前已存在的 pod 全量） |
| 2 | 另一终端创建 pod `demo` | 流里推一条 `ADDED demo` |
| 3 | pod 容器重启，status 更新 | 流里推一条 `MODIFIED demo`（restartCount 变化） |
| 4 | 删除 pod | 流里推一条 `DELETED demo`（携带删除前对象） |
| 5 | `Ctrl-C` | 客户端断开，apiserver 侧 watchChan 随 ctx 取消退出 |

> 上表事件类型与顺序由当前代码可确认（§2、§4）；具体延迟、事件体积、背压触发阈值属运行期表现，`[待运行验证]`。

### 1.6 边界、非目标与验收表现

- **非目标**：本篇不讲 etcd 怎么写（见 [etcd3写入路径](etcd3写入路径.md)），不讲客户端如何 resync（见 [informer-resync机制](informer-resync机制.md)）。
- **验收表现**：`kubectl get -w` 能实时打印三类事件；断连重连不重复不漏（依赖 bookmark/ RV 对齐，代码层保证，实测 `[待运行验证]`）。

---

## 2. 开发视角：etcd 层（etcd3 watcher）

### 2.1 实现地图（本篇涉及的源码文件）

| 层 | 文件 | 角色 |
|---|---|---|
| etcd3 | `staging/src/k8s.io/apiserver/pkg/storage/etcd3/watcher.go` | `watcher` / `watchChan`，直连 etcd |
| 缓存 | `staging/src/k8s.io/apiserver/pkg/storage/cacher/cacher.go` | `Cacher` 对外 Watch/GetList |
| 缓存窗口 | `.../cacher/watch_cache.go`、`.../cacher/watch_cache_history.go` | 滑动窗口与容量自适应 |
| 订阅者 | `.../cacher/cache_watcher.go` | `cacheWatcher`，每个客户端一个 |
| 接口层 | `staging/src/k8s.io/apiserver/pkg/endpoints/handlers/get.go`、`.../watch.go` | watch handler 与序列化 |
| 事件类型 | `staging/src/k8s.io/apimachinery/pkg/watch/watch.go` | `Event{Type,Object}` |

### 2.2 `watcher.Watch`——打开 watch（`w.Watch+0`）

```text
Watch(ctx, key, rev, opts)                       w.Watch+0
├── getStartWatchResourceVersion(...)            w.getStartWatchResourceVersion+0
│     ↑ 算起始 RV：显式 RV>0 直接用；否则按 WatchList gate 与
│       SendInitialEvents 决定「全量(0)」还是「从当前 RV 起增量」
├── createWatchChan(...)                         w.createWatchChan+0
│     ↑ 构造 watchChan（pred/recursive/progressNotify/prevKV 等选项）
└── go wc.run(...)                               wc.run+0
      ↑ 后台 goroutine：先 sync 全量，再 startWatching 增量
└── return wc（watch.Interface）
```

**起始 RV 的三种取值**（`w.getStartWatchResourceVersion+0`）：
- `resourceVersion > 0` → 原样返回（客户端指定起点）。
- `WatchList` gate 关闭 → 返回 0（走 legacy 全量）。
- `SendInitialEvents` 为 nil 或 true → 返回 0（要发一致性 LIST + 结束 bookmark）。
- 否则（只要事件流）→ 取 etcd 当前 `Header.Revision` 作为起点。

### 2.3 `watchChan.run`——sync + watch（`staging/src/k8s.io/apiserver/pkg/storage/etcd3/watcher.go#(*watchChan).run+0`（定义行 :282））

```text
run(initialEventsEndBookmarkRequired, forceInitialEvents)    wc.run+0
├── sync() / syncPaginated() / syncStreamRecursive()          wc.sync+0 / wc.syncPaginated+0 / wc.syncStreamRecursive+0
│     ↑ 先 List 当前状态（分页/流式），逐条产 ADDED
└── startWatching(watchClosedCh, ...)                          wc.startWatching+0
      ↑ 打开 etcd watch，进入事件循环
```

**先全量后增量**保证客户端从「当前状态」开始，不错过 watch 建立前的变化。

### 2.4 `startWatching`——etcd 事件循环（`wc.startWatching+0`）

- 前置校验：`forceInitialEvents` 且 `initialRev > currentStorageRV` → 返回 `TooLargeResourceVersionError`（`wc.startWatching+7~+11`）。
- 全量：`forceInitialEvents` 时先 `wc.sync()`（`+13~+18`）。
- 结束 bookmark：`initialEventsEndBookmarkRequired` 时队列一条 `isInitialEventsEndBookmark=true` 的 progressNotify 事件（`+20~+26`）。
- etcd watch 选项：`WithRev(initialRev+1)`、按需 `WithPrevKV`/`WithPrefix`/`WithProgressNotify`（`+27~+40`）。
- 主循环：etcd watch channel 出错（如 compaction）→ `sendError` 并 return（`+44~+56`）；progress notify → 队列 bookmark 并计 `etcd_bookmark` 指标（`+57~+61`）；普通事件 → `parseEvent` 转换后逐条处理。

### 2.5 事件处理与背压（`wc.processEvents+0`）

```text
processEvents(wg)                                wc.processEvents+0
├── ConcurrentWatchObjectDecode 关闭 → serialProcessEvents(wg)   wc.serialProcessEvents+0
│     ↑ 单 goroutine：transform → sendEvent
└── 开启 → concurrentProcessEvents(wg)          wc.concurrentProcessEvents+0
      ↑ scheduleEventProcessing 并行 transform，
        collectEventProcessing 按投递顺序串行收结果 → sendEvent
```

**背压点**（都在当前工作区确认）：
- `wc.sendEvent+0`：`select { case resultChan <- *event; case <-ctx.Done() }`——客户端不收就阻塞，注释明确「也会阻塞 watcher 的入站事件，最坏情况关掉这个快 watcher」。
- `wc.queueEvent+0`：`select { case incomingEventChan <- e; case <-ctx.Done() }`——把反压传导到 etcd 读取侧。
- 结论：**这条链路靠阻塞而非丢弃**，与 PLEG 相反。

**并发不乱序**：`concurrentOrderedEventProcessing.collectEventProcessing`（`watcher.go`）对每个事件先从 `processingQueue` 取响应通道、再阻塞等该通道结果，**严格按投递顺序**下发——并行只加速 transform，不改事件次序。

---

## 3. 开发视角：缓存层（`Cacher`）

### 3.1 `Cacher.Watch`——从内存 buffer 服务（`c.Watch+0`）

```text
Cacher.Watch(ctx, key, opts)                      c.Watch+0
└── watch(...)                                    c.watch+0
     ↑ 从 watchCache 滑动窗口回放历史事件 + 订阅后续事件
```

**意义**：多个客户端 watch 同一资源共享一份 etcd watch + 内存 buffer，**不打 etcd**——apiserver 读扩展的关键。

**watchSelector 的字段选择器防 nil（1.39 窗口提交 `6a08d902dcb` "storage/cacher: nil-check pred.Field in watchSelector to prevent panic"，2026-11-26，不在 v1.38.0-rc.1）**：`watchSelector`（`staging/src/k8s.io/apiserver/pkg/storage/cacher/cacher.go`）从请求上下文或字段选择器提取 namespace/name/index trigger 时，若请求上下文未指定 namespace/name **且 `pred.Field` 为 nil**（如默认 ListOptions、无字段选择器的 watch），`pred.Field.RequiresExactMatch` 会 nil 指针 panic。修复：进入 `watchSelector` 先 `if pred.Field == nil { pred.Field = fields.Everything() }` 归一。触发场景：**不带字段选择器的普通 list/watch**。

**watcher scope 分区后的 watch channel 容量计算订正（1.39 窗口提交 `3b7497eb304` "apiserver: fix watch channel sizing after watcher scope partitioning"，2026-10-27，不在 v1.38.0-rc.1）**：`Cacher.Watch` 里 `chanSize := c.watchCache.suggestedWatchChannelSize(c.indexedTrigger != nil, selector.indexValue != nil)` 的**第一参**从 `c.indexedTrigger != nil` 改为 **`len(selector.scope.name) > 0`**。背景：watcher scope 分区后，同一 watchCache 可同时服务不同 scope（如 `name`/`namespace`）的请求，`c.indexedTrigger` 是**cache 级**字段、不再能代表「本次请求是否已按索引收窄」；`selector.scope.name` 是**请求级**信息。语义：**按请求是否真的按 name 收窄**来决定用大 channel 还是小 channel（`suggestedWatchChannelSize` 决定 channel 容量），避免 scope 分区后把「请求已收窄」误判为「未收窄」而分配过大 channel（或反之）。

### 3.2 滑动窗口的容量与淘汰（补 §7.3 的「watch cache 淘汰」缺口）

- 窗口实现：`watchCacheHistory`（`watch_cache_history.go`）环形数组，`startIndex`/`endIndex`。
- 容量边界：下界 `defaultLowerBoundCapacity = 100`，上界 `defaultUpperBoundCapacity = 100*1024 = 102400`（`watch_cache_history.go:33~38`）；上界还会按 `eventFreshDuration` 比例放大（`capacityUpperBound+0`）。
- 写入：`staging/src/k8s.io/apiserver/pkg/storage/cacher/watch_cache.go#(*watchCache).processEvent+0`（定义行 :201）→ `w.history.updateCache(wcEvent)`；写满时 `startIndex++` 丢最旧（`staging/src/k8s.io/apiserver/pkg/storage/cacher/watch_cache_history.go#(*watchCacheHistory).updateCache+0`（定义行 :122））。
- 自适应伸缩 `resizeCacheLocked+0`：
  - 满 & 最旧事件在 `eventFreshDuration` 内 → 容量 **×2**（事件来得快，扩大窗口）。
  - 满 & 最近 1/4 事件都超出 `eventFreshDuration` → 容量 **÷2**（防 flapping，缩到下界为止）。
  - 满且不满足扩容条件 → 直接丢最旧，并标 `removedEventSinceRelist`（提示客户端该 relist）。
- **对生产的含义**：窗口只保证「新鲜事件」可回放；断连太久 / 事件洪峰淘汰掉起点后，只能 relist，不能靠 cache 续。

### 3.3 `dispatchEvents` / `dispatchEvent`——后台分发（`c.dispatchEvents+0`、`c.dispatchEvent+0`）

后台 goroutine 把 etcd 事件分发给所有订阅的 cacheWatcher。**当前代码行为**（`cacher.go` `dispatchEvent+0`）：

- bookmark 事件：按 `event.ResourceVersion < watcher.dispatchedResourceVersion` 跳过（`+9~+13`）。
- 数据事件：跳过判据是 `event.ResourceVersion <= watcher.syncedResourceVersion`（`+23~+26`），命中则计 `SkippedEvents` 指标。**这就是上一轮记录的行为变更**——同一 etcd 事务的多个事件共享一个 resourceVersion，判据用 `<=` 保证 watcher 收全同一 RV 的每个事件，而不是用旧的 `dispatchedResourceVersion`。
- 慢订阅者：`nonblockingAdd` 失败的进 `blockedWatchers`；若 `WatchCacheStallResume` gate 关闭，用 `dispatchTimeoutBudget` 起一个定时器，定时器运行期间 `add` 等订阅者解锁，超时后直接关闭仍阻塞的订阅者（`+31~+60`）。

> `startDispatching+0` / `finishDispatching` 处理单个事件前后的 watchersBuffer 快照与延迟停止。

---

## 4. 开发视角：接口层（apiserver watch handler）

### 4.1 `ListResource` → `handleWatch`

`ListResource+0`（`get.go`）检测 `?watch=true` → `handleWatch+0`：

```text
handleWatch(ctx, rw, scope, req, w, opts, ...)
├── rw.Watch(...)   调 storage 层（Cacher 或 etcd3）拿 watch.Interface
└── serveWatchHandler(...)                        serveWatchHandler+0（watch.go）
      ↑ 序列化 watch.Event，chunked 流式推给客户端
```

### 4.2 watch.Event 类型（`apimachinery/pkg/watch/watch.go`）

`Added` / `Modified` / `Deleted`，另有 `Bookmark`；`Event{Type, Object}`。`Deleted` 携带删除前状态。

---

## 5. 全链路时序（一次 informer watch）

```text
informer Reflector 发起 watch
└── apiserver ListResource (get.go) 检测 watch=true
     └── handleWatch (get.go)
          ├─[启用 cache]→ Cacher.Watch (cacher.go) → c.watch 从窗口回放 + 订阅
          └─[直连]──────→ etcd3 w.Watch (watcher.go)
                            ├── wc.run → wc.sync 全量 ADDED
                            └── wc.startWatching → etcd watch 增量
                                  └── wc.processEvents → serial/concurrent transform
                                        └── sendEvent（阻塞=背压）
                                             └── serveWatchHandler (watch.go) 序列化推客户端
                                                  └── informer 收事件 → DeltaFIFO → handler
```

---

## 6. 关键保证汇总

| 保证 | 锚点 | 为什么必须保持 |
|---|---|---|
| 不丢事件（背压） | `wc.sendEvent+0`、`wc.queueEvent+0`（阻塞 select） | 客户端慢时反压 etcd 读取，informer 不漏变更 |
| 先全量后增量 | `staging/src/k8s.io/apiserver/pkg/storage/etcd3/watcher.go#(*watchChan).run+0`（定义行 :282）（sync → startWatching） | 从当前状态开始，不漏 watch 前的变化 |
| 读扩展 | `c.Watch+0`（共享内存 buffer） | 大量客户端 watch 不打爆 etcd |
| 同 RV 事件不漏 | `c.dispatchEvent+0`（`<= syncedResourceVersion` 判据） | 一个 etcd 事务共享 RV，必须收全 |
| 并发解码不乱序 | `collectEventProcessing`（按投递顺序收结果） | 加速 transform 不改变事件次序 |
| bookmark/进度 | `w.getStartWatchResourceVersion+0`、`wc.startWatching+0` | 断连重连不重复/不漏 |
| 窗口有界 | `resizeCacheLocked+0`（100~102400 自适应） | 内存有上界，窗口外靠 relist |

---

## 7. 验证与边界

### 7.1 代码回核（当前工作区 HEAD `b58559745824becd5d88c9aeda9a45c8e4b9d674`）

- etcd3：`w.Watch+0`、`w.createWatchChan+0`、`w.getStartWatchResourceVersion+0`、`staging/src/k8s.io/apiserver/pkg/storage/etcd3/watcher.go#(*watchChan).run+0`（定义行 :282）、`wc.sync+0`、`wc.syncPaginated+0`、`wc.syncStreamRecursive+0`、`wc.startWatching+0`、`wc.processEvents+0`、`wc.serialProcessEvents+0`、`wc.concurrentProcessEvents+0`、`wc.sendEvent+0`、`wc.queueEvent+0`
- Cacher：`c.Watch+0`、`c.watch+0`、`c.dispatchEvents+0`、`c.dispatchEvent+0`、`c.startDispatching+0`
- 窗口：`watchCache.processEvent+0`、`watchCacheHistory.updateCache+0`、`resizeCacheLocked+0`、`isCacheFullLocked+0`、`capacityUpperBound+0`
- 接口层：`ListResource+0`、`handleWatch+0`、`serveWatchHandler+0`
- 事件类型：`Added/Modified/Deleted/Bookmark`、`Event{Type,Object}`

### 7.2 生产实测

**未实测** `[待运行验证]`。watch cache 命中率、背压实际触发阈值、bookmark 断连重连语义、容量自适应在真实负载下的伸缩节奏，均为代码推断，未在真实集群抓 watch 流验证。

### 7.3 已知缺口（较上一版收敛）

| 缺口 | 性质 | 本次状态 |
|---|---|---|
| watch cache 容量与淘汰 | 未深挖 | **已补**（§3.2：100~102400、按 eventFreshDuration ×2/÷2、满则丢最旧） |
| bookmark / progressNotify | 未深挖 | **已补**（§2.2 起始 RV 三分支、§2.4 结束 bookmark、§3.3 bookmark 跳过判据） |
| concurrentProcessEvents 顺序 | 未深挖 | **已补**（§2.5：并行 transform、串行 collect 保序） |
| watch 断连重连 RV 对齐 | 未深挖 | 部分——起始 RV 分支已写；客户端重连的完整退避仍属 informer 侧，见 [informer-resync机制](informer-resync机制.md) |

### 7.4 修改联动

- 改 etcd watch → `wc.startWatching` / `wc.processEvents`，同步本文 §2。
- 改 watch cache → `Cacher.Watch` / `c.watch` / `dispatchEvents` / `resizeCacheLocked`，同步 §3。
- 改客户端 → informer Reflector，同步 [informer-resync机制](informer-resync机制.md)。
- 改 feature gate（`WatchList`、`ConcurrentWatchObjectDecode`、`WatchCacheStallResume`）→ 同步 §2.2、§2.5、§3.3 的分支描述。

**关联文档**：[06-apiserver请求处理与etcd](../sourceReader/06-apiserver请求处理与etcd.md)（watch handler 浓缩）、[informer-resync机制](informer-resync机制.md)（客户端侧）、[api-server](api-server.md)（watch cache 定位）、[etcd3写入路径](etcd3写入路径.md)（写路径，watch 的对偶）。

[总目录](../sourceReader/README.md)
