[上一篇](../sourceReader/21-设备插件与网络边界.md) · [总目录](../sourceReader/README.md) · [返回专题索引](../sourceReader/README.md#专题topics)

---

[总目录](../sourceReader/README.md) · [返回专题索引](../sourceReader/README.md#专题topics)

# garbage-collector 依赖图与级联删除

> **层级**：跨篇机制纵深专题——把 kube-controller-manager 的 **Garbage Collector** 讲透：owner/dependent 依赖图维护、孤儿与悬挂引用判定、Foreground/Background/Orphan 三种级联删除。
>
> **代码基准**：`4df86306ddd3eec19d82d8a2fbf6e36d95a17f41`（2026-12-24）。所有「符号+偏移」均在该基准上复核。（2026-12-24 刷新：全库 2755 锚点在 HEAD `4df86306ddd3eec19d82d8a2fbf6e36d95a17f41` 复核，✗0/?0；旧基准 `b58559745824becd5d88c9aeda9a45c8e4b9d674` 2026-12-15）
>
> **锚点记法**：函数内偏移以函数声明行为 **+0**，如 `gc.attemptToDeleteItem+0`。
>
> **事实红线**：生产实测与代码推断分开标注；未实测项标 `[待运行验证]`。
>
> **与主线篇的关系**：[15-garbage-collector垃圾回收](../sourceReader/15-garbage-collector垃圾回收.md) §4-6 是浓缩版；本专题纵向展开依赖图装配与删除判定语义。

---

## 0. 结论速览

### 0.1 GC 解决什么问题

Kubernetes 里对象通过 `ownerReferences` 声明「我属于谁」（如 ReplicaSet 是 Pod 的 owner）。**当 owner 被删除时，谁负责清理它的 dependents？** GC 就是这个自动清理者：维护一张 owner→dependent 依赖图，owner 消失后按策略清理 dependents。

### 0.2 三种级联删除策略

| 策略 | 行为 | 调用方是否等待 |
|---|---|---|
| **Foreground**（前台） | owner 先进「删除中」（`deletionTimestamp` 置位 + `foregroundDeletion` finalizer），**不立即消失**；GC 先删光所有 blocking dependent，再摘 finalizer，owner 才真正消失 | **同步等待**：owner 消失时 dependents 已全消失 |
| **Background**（后台，默认） | owner **立即消失**；dependents 由 GC 后台逐个删除 | 不等待；dependents 稍后消失 |
| **Orphan**（孤儿化） | owner 保留（带 `orphan` finalizer）；GC 把所有 dependent 的 `ownerReferences` 中的 owner 引用**摘除** | owner 保留；dependents 变无主对象独立存活 |

### 0.3 关键结论

1. **策略由 finalizer 决定**：GC 在 `attemptToDeleteItem` 读对象当前 finalizer（`hasOrphanFinalizer`/`hasDeleteDependentsFinalizer`）选策略，默认 Background。
2. **依赖图是唯一真相**：`GraphBuilder` 是依赖图的**唯一写者**，informer 事件 → `graphChanges` → 改图。
3. **两个 worker 队列**：`attemptToDelete`（删 dependents）+ `attemptToOrphan`（孤儿化摘 owner 引用）。
4. **悬挂引用判定**：owner 已不存在（UID 查不到）→ dependent 是 dangling → 删除。
5. **Foreground 用 finalizer 实现同步等待**：owner 带 `foregroundDeletion` finalizer 直到 dependents 删光。

---

## 1. 生产视角：用户看到什么

### 1.1 用户操作与可见结果

| 操作 | 结果 |
|---|---|
| `kubectl delete deploy` （默认 Background） | deploy 立即消失；其 RS、Pod 稍后被 GC 删 |
| `kubectl delete deploy --cascade=foreground` | deploy 进 Terminating；RS/Pod 先删光；deploy 才消失 |
| `kubectl delete deploy --cascade=orphan` | deploy 保留；RS/Pod 变无主（ownerReferences 摘除），独立存活 |

### 1.2 可观测信号

- Foreground 删除时 owner 卡在 Terminating（`deletionTimestamp` 置位 + finalizer），直到 dependents 删光。
- 误配 ownerReferences（指向不存在或跨命名空间 owner）→ dependent 被 GC 判 dangling 删除。

---

## 2. 开发视角：依赖图装配（GraphBuilder）

### 2.1 `GraphBuilder`——依赖图唯一写者（graph_builder.go `GraphBuilder+0`，:82）

`GraphBuilder` 持有 `uidToNode`（依赖图）、`graphChanges` 队列、两个 worker 队列引用。它是**唯一写依赖图**的组件。`NewDependencyGraphBuilder+0`（:141）构造。

### 2.2 `Run`——监视器 + 处理循环（`pkg/controller/garbagecollector/graph_builder.go#(*GraphBuilder).Run+0`（定义行 :391））

```text
Run(ctx)
├── startMonitors `pkg/controller/garbagecollector/graph_builder.go#(*GraphBuilder).startMonitors+0`（定义行 :303）：为每种资源起 informer
└── for: processGraphChanges  消费 graphChanges 队列改依赖图
```

### 2.3 `processGraphChanges`——改依赖图（graph_builder.go `gb.processGraphChanges+0`，:710）

```text
processGraphChanges
├── 出队一个 event（ADD/UPDATE/DELETE）
├── insertNode / removeNode 更新 uidToNode
├── classifyReferences（garbagecollector.go gc.classifyReferences+0，:461）：
│     把对象的 ownerReferences 分为 existing / dangling（owner 已不存在）
├── addDependentToOwners（graph_builder.go gb.addDependentToOwners+0，:450）：
│     把 dependent 挂到 owner 节点
└── processTransitions `pkg/controller/garbagecollector/graph_builder.go#(*GraphBuilder).processTransitions+0`（定义行 :675）：
      owner 删除 → dependents 入 attemptToDelete / attemptToOrphan 队列
```

### 2.4 finalizer 判定函数（graph_builder.go）

| 函数 | 锚点 | 判据 |
|---|---|---|
| `hasDeleteDependentsFinalizer` | `hasDeleteDependentsFinalizer+0`（:623） | 对象带 `foregroundDeletion` finalizer |
| `hasOrphanFinalizer` | `hasOrphanFinalizer+0`（:627） | 对象带 `orphan` finalizer |
| `hasFinalizer` | `hasFinalizer+0`（:631） | 带任一 GC finalizer |
| `startsWaitingForDependentsDeleted` | `startsWaitingForDependentsDeleted+0`（:638） | 进 Foreground 等待态 |
| `startsWaitingForDependentsOrphaned` | `startsWaitingForDependentsOrphaned+0`（:644） | 进 Orphan 等待态 |

---

## 3. 开发视角：删除判定（GarbageCollector）

### 3.1 两个 worker 队列

`GarbageCollector`（garbagecollector.go `GarbageCollector+0`，:61，`NewGarbageCollector+0` :80）持有两个队列：
- **attemptToDelete**：待删除的 dependents。worker：`processAttemptToDeleteWorker+0`（:294）→ `attemptToDeleteWorker+0`（:319）。
- **attemptToOrphan**：待孤儿化的。worker：`processAttemptToOrphanWorker+0`（:728）→ `attemptToOrphanWorker+0`（:746）。

### 3.2 `attemptToDeleteItem`——核心删除判定（garbagecollector.go `gc.attemptToDeleteItem+0`，:500）

```text
attemptToDeleteItem(ctx, item)
├── 取 item 当前状态（ownerReferences、finalizers、deletionTimestamp）
├── 按 finalizer 选策略：
│   ├── hasOrphanFinalizer → attemptToOrphan 队列（孤儿化）
│   ├── hasDeleteDependentsFinalizer（Foreground）→ 删 dependents，删光后摘 finalizer
│   └── 默认 Background → 直接删
├── isDangling（gc.isDangling+0，:380）：
│     owner 已不存在（UID 查不到）→ dependent 是悬挂 → 删除 dependent
└── 执行删除 / patch
```

### 3.3 孤儿化（`orphanDependents`）

`orphanDependents+0`（garbagecollector.go :680）：把 dependents 的 `ownerReferences` 中该 owner 的引用**摘除**，通过 JSON Merge Patch：
- `deleteOwnerRefJSONMergePatch+0`（patch.go :109）：构造移除 ownerRef 的 patch。
- owner 摘光所有 dependents 的引用后，摘掉自己的 `orphan` finalizer。

---

## 4. 三种级联删除的实现路径

### 4.1 Background（默认）

```text
owner 删除（无 GC finalizer）
└── GC 判 dependents 的 owner 已消失（dangling）
     └── attemptToDelete 队列 → 逐个删 dependents
          └── owner 已立即消失（不等 dependents）
```

### 4.2 Foreground（同步等待）

```text
owner 删除（带 foregroundDeletion finalizer）
├── owner 不立即消失（deletionTimestamp 置位 + finalizer）
├── GC 删所有 blocking dependents
├── dependents 删光 → 摘 owner 的 foregroundDeletion finalizer
└── owner 才真正消失（调用方同步等待到这一刻）
```

### 4.3 Orphan（孤儿化）

```text
owner 删除（带 orphan finalizer）
├── owner 不立即消失（orphan finalizer）
├── attemptToOrphan 队列 → orphanDependents `pkg/controller/garbagecollector/garbagecollector.go#(*GarbageCollector).orphanDependents+0`（定义行 :680）
│    └── deleteOwnerRefJSONMergePatch `pkg/controller/garbagecollector/patch.go#(*GarbageCollector).deleteOwnerRefJSONMergePatch+0`（定义行 :109） 摘每个 dependent 的 owner 引用
├── 所有引用摘光 → 摘 owner 的 orphan finalizer → owner 消失
└── dependents 变无主对象，独立存活
```

---

## 5. 全链路时序（Background 删除 Deployment）

```text
用户删 Deployment
└── apiserver 删 deploy 对象（无 GC finalizer → Background）
     └── GraphBuilder 监视到 deploy DELETE → processGraphChanges (:710)
          ├── deploy 节点移除
          ├── 其 dependents（RS）的 owner 消失 → 判 dangling（isDangling :380）
          └── RS 入 attemptToDelete 队列
               └── attemptToDeleteWorker (:319) → attemptToDeleteItem (:500)
                    └── RS 是 Pod 的 owner → Pod 入 attemptToDelete → 逐层级联
                         └── deploy 已消失，RS/Pod 后台逐个删光
```

---

## 6. 依赖图里的三个微妙机制（补旧版缺口）

### 6.1 `partitionDependents`——按 owner 身份匹配拆分 dependents（**订正旧版**）

`partitionDependents`（**包级自由函数，不是方法**）把某节点的 dependents 拆成两组：

| 组 | 判据 | 用途 |
|---|---|---|
| `matching` | 该 dependent 有 ownerRef 与给定 owner 身份匹配（namespace 一致或 owner 是 cluster-scoped，且 UID 相同、kind/apiVersion/name 坐标一致） | 确认「确实是这个 owner 的孩子」 |
| `nonmatching` | namespace 不匹配，或 UID 相同但坐标不一致（owner 被重建、apiVersion 变了等） | 疑似失效引用，需进一步核查 |

**订正**：旧版把 `partitionDependents` 描述成「区分 blocking / non-blocking dependents」——**不对**。blocking（Foreground 删除里挡住 owner 消失的 dependent）是另一个概念（由 `blockedOwner` / owner 的 `blockOwnerDeletion` 控制）；`partitionDependents` 拆的是「owner 身份是否匹配」。

**它在哪些点被调用：**
- `processGraphChanges` 处理 ADD/UPDATE 时：`partitionDependents(existingNode.getDependents(), observedIdentity)` 取出 `potentiallyInvalidDependents` 复核。
- 处理 DELETE 时（`processGraphChanges` 内两处）：按被删身份拆出 matching / nonmatching，决定谁进删除队列、谁的引用要摘。

### 6.2 `getAlternateOwnerIdentity`——owner 被重建后的身份对齐（旧版遗漏）

**场景**：一个 owner 被删除又立刻重建（同名，但 **UID 变了**）。此时 dependent 上的 `ownerRef.UID` 还指着旧 UID，而 `apiVersion/kind/name` 指向的是新对象。GC 要判断「这个 dangling 引用到底该删，还是该迁移到新 owner」。

`getAlternateOwnerIdentity(deps, verifiedAbsentIdentity)`（`graph_builder.go` · `getAlternateOwnerIdentity+0`）在确认旧 owner 确实不存在后，在 dependents 的 ownerRefs 里**找同一 UID 但坐标不同的「替身身份」**：

- 只看 `ownerRef.UID == verifiedAbsentIdentity.UID` 的引用。
- 跳过与已确认不存在身份**完全一致**的引用。
- **cluster-scoped 特殊处理**：若已确认不存在的身份是 cluster-scoped（`Namespace` 为空），且替身的 apiVersion/kind 相同，则把替身的 namespace 清空（避免把 cluster-scoped owner 误当 namespaced）。
- 用 `referenceLessThan`（按 `kind → apiVersion → namespace → name → uid` 字典序）排序，取「第一个替身」或「第一个排在已确认身份之后的替身」返回。

**意义**：这让 GC 在 owner 重建的场景下，能把 dependent 的引用**对齐到正确的替身身份**，而不是简单粗暴判 dangling 删掉——避免「删了重建的同名 owner，其孩子被误删」。

### 6.3 `absentOwnerCache`（`ReferenceCache`）——防重复判 dangling（订正旧版「uid_cache」）

- 类型 `ReferenceCache`（`uid_cache.go`）：包一层 `lru.Cache`，`Add`/`Has` 按 `objectReference` 存取，容量 500（`graph_builder.go` · `NewDependencyGraphBuilder+0` 内 `NewReferenceCache(500)`）。
- **GraphBuilder 与 GC 共享同一个 `absentOwnerCache`**（`graph_builder.go` · `GraphBuilder` 字段注释、`GetGraphResources` 返回三件套之一）：
  - GraphBuilder 在处理 DELETE、确认某身份的对象真的没了时，`absentOwnerCache.Add(deletedIdentity)`（`processGraphChanges` 内三处调用点）。
  - GC 在 `gc.isDangling+0` 里先查缓存：`absentOwnerCache.Has(key)` 命中 → 直接断定 owner 不存在（`:386`、`:396` 两级：先按 cluster 身份查，再按补上 item.namespace 查）；只有在缓存未命中、需要真正去查 apiserver/uid 之后，才 `Add`（`:434`、`:449`）。
- **为什么必须保持**：dangling 判定要「owner 的 UID 查不到」，这要发 apiserver 请求。没有这个共享缓存，同一批 dependents 会反复为同一个已消失 owner 发查询——缓存让「这个 owner 确实没了」这个结论在 GraphBuilder 和 GC 之间复用，且 LRU 有界防膨胀。
- **订正**：旧版缺口写「`uid_cache.go` 防重复删除的 UID 缓存」——**不准确**。它缓存的是「已确认不存在的 owner 身份」，用途是**避免重复的 dangling 判定查询**，不是「防重复删除」。

---

## 7. 验证与边界

### 7.1 代码回核

本专题所有「符号+偏移」均在 HEAD `b58559745824becd5d88c9aeda9a45c8e4b9d674` 上复核：
- `garbagecollector.go`：`GarbageCollector+0`（61）、`NewGarbageCollector+0`（80）、`Run+0`（129）
- `processAttemptToDeleteWorker+0`（:294）、`attemptToDeleteWorker+0`（:319）、`attemptToDeleteItem+0`（:500）、`classifyReferences+0`（:461）、`isDangling+0`（:380）、`orphanDependents+0`（:680）、`processAttemptToOrphanWorker+0`（:728）、`attemptToOrphanWorker+0`（:746）
- `patch.go`：`deleteOwnerRefJSONMergePatch+0`（109）
- `graph_builder.go`：`GraphBuilder+0`（82）、`NewDependencyGraphBuilder+0`（141）、`GraphBuilder.Run+0`（:391）、`GraphBuilder.addDependentToOwners+0`（:450）、`GraphBuilder.insertNode+0`（:547）、`GraphBuilder.processGraphChanges+0`（:710）、`GraphBuilder.processTransitions+0`（:675）
- `partitionDependents`（graph_builder.go 自由函数，895）、`getAlternateOwnerIdentity`（960）、`pkg/controller/garbagecollector/uid_cache.go` · `ReferenceCache`（:24）
- `hasDeleteDependentsFinalizer+0`（:623）、`hasOrphanFinalizer+0`（:627）、`hasFinalizer+0`（:631）、`startsWaitingForDependentsDeleted+0`（:638）、`startsWaitingForDependentsOrphaned+0`（:644）

### 7.2 生产实测

**未实测** `[待运行验证]`。三种策略的实际时序、Foreground 同步等待窗口、dangling 判定的 UID cache 行为均为代码推断，未在真实集群观测删除时序。

### 7.3 已知缺口

| 缺口 | 性质 | 说明 |
|---|---|---|
| owner 身份匹配拆分 | **已订正+补**（§6.1） | `partitionDependents` 拆的是 owner 身份匹配（非 blocking），blocking dependent 是另一概念 |
| absentOwnerCache | **已订正+补**（§6.3） | `ReferenceCache` 缓存「已确认不存在的 owner 身份」，避免重复 dangling 查询（非防重复删除） |
| owner 重建身份对齐 | **已补**（§6.2） | `getAlternateOwnerIdentity` + cluster-scoped namespace 清空处理 |
| 动态资源（CRD）GC | **已补**（见动态资源节） | 周期性 discovery 对账 + restMapper.Reset + syncMonitors 差量增删监视器；CRD 建立即被 GC，删除则停 monitor |

#### 7.4.1 动态资源（CRD）的 GC 监视器注册（补缺口）

GC 不是启动时固定监听一组资源，而是**周期性跟 discovery 对账、动态增删监视器**——这正是它能 GC 任意 CRD 的原因。

**驱动循环（`garbagecollector.go` · `syncMonitors` 调用点，`:216~260`）：**
```text
周期 run（period）：
├── newResources = 从 discovery 取当前所有可删除资源（含新建 CRD 的 GVR）
├── 打印 diff(oldResources, newResources)
├── gc.restMapper.Reset()          ← 注释：Reset 会使底层 discovery client 失效（leaky abstraction）
├── gc.resyncMonitors(logger, newResources)
│     ├── dependencyGraphBuilder.syncMonitors(newResources)
│     └── dependencyGraphBuilder.startMonitors()
├── WaitForNamedCacheSyncWithContext(period) 等 dependencyGraphBuilder.IsSynced
│     超时 → GarbageCollectorResourcesSyncError 指标（但不阻塞，下轮再试）
└── oldResources = newResources    ← 即使 cache sync 超时也记录，后续轮次若资源被删会停掉其 monitor
```

**`gb.syncMonitors+0`（`graph_builder.go:250`）——差量增删监视器：**
```text
syncMonitors(resources)
├── monitorLock.Lock()
├── toRemove = gb.monitors（旧的全部先假定要删）
├── for resource in resources:
│     ├── 在 ignoredResources 里 → skip（GC 故意不监听的资源）
│     ├── 旧 monitors 已有 → current[resource]=m 保留，kept++
│     └── 没有 → restMapper.KindFor(resource) 查 Kind
│           → controllerFor(resource, kind) 建新 informer，added++
│           KindFor 失败 → 记 error 继续（可能 CRD 刚建、restMapper 还没刷新）
└── 未被保留的 toRemove → 停掉（CRD 被删了）
```

**三个必保持的语义：**
1. **CRD 建立后 GC 自动开始 GC 它的实例**——因为每轮都重新 discovery 并 `syncMonitors` 补建 informer；CRD 删除后对应 monitor 被停掉（`toRemove` 未保留的）。
2. **restMapper.Reset() 与 discovery 是两个不同时刻的客户端**（`:228~233` 注释）——`newResources` 可能含 restMapper 还没映射的资源，这种要等下一轮 restMapper 刷新才能建 monitor（`KindFor` 失败仅记 error、不致命）。
3. **cache sync 超时不致命**——GC worker 不再硬等 cache synced，只保留周期性检查提供日志与指标；monitor 状态仍被跟踪，便于后续停止已删资源的 monitor。

### 7.5 修改联动


- 改依赖图装配 → `processGraphChanges`/`addDependentToOwners`/`partitionDependents`，同步本文 §2、§6.1。
- 改删除策略判定 → `attemptToDeleteItem`，同步 §3.2。
- 改孤儿化 → `orphanDependents`/`deleteOwnerRefJSONMergePatch`，同步 §4.3。
- 改 dangling 判定/缓存 → `isDangling`/`absentOwnerCache`/`getAlternateOwnerIdentity`，同步 §6.2、§6.3。

**关联文档：** [15-garbage-collector垃圾回收](../sourceReader/15-garbage-collector垃圾回收.md)（GC 全貌）、[12-deployment控制器](../sourceReader/12-deployment控制器.md)（Deployment→RS→Pod 依赖链）、[08-controller副本控制](../sourceReader/08-controller副本控制.md)（ReplicaSet）。

### 7.6 基准同步核对（`b58559745824becd5d88c9aeda9a45c8e4b9d674` → HEAD `b58559745824becd5d88c9aeda9a45c8e4b9d674`，2026-12-15）

GC 包（`pkg/controller/garbagecollector/`）从 `b58559745824becd5d88c9aeda9a45c8e4b9d674` 到当前 HEAD `b58559745824becd5d88c9aeda9a45c8e4b9d674` **零改动**（区间内非 docs 代码 0 文件变更），本文档结论与锚点无需改写。当前 HEAD 上 grep 复核关键锚点，定义行与本文档记录**逐一吻合**：

| 锚点 | 文件 | def 行 |
|---|---|---|
| `GraphBuilder` | graph_builder.go | 82 |
| `gb.GetGraphResources` | graph_builder.go | 1016 |
| `NewDependencyGraphBuilder` | graph_builder.go | 141 |
| `gb.Run` / `gb.addDependentToOwners` / `gb.insertNode` / `gb.processTransitions` / `gb.processGraphChanges` | graph_builder.go | 391 / 450 / 547 / 675 / 710 |
| `hasDeleteDependentsFinalizer` / `hasOrphanFinalizer` / `hasFinalizer` / `startsWaitingForDependentsDeleted` / `startsWaitingForDependentsOrphaned` | graph_builder.go | 623 / 627 / 631 / 638 / 644 |
| `GarbageCollector` / `NewGarbageCollector` | garbagecollector.go | 61 / 80 |
| `gc.attemptToDeleteItem` | garbagecollector.go | 500 |
| `gc.classifyReferences` / `gc.isDangling` / `gc.orphanDependents` / `gc.processAttemptToDeleteWorker` / `gc.attemptToDeleteWorker` / `gc.processAttemptToOrphanWorker` / `gc.attemptToOrphanWorker` | garbagecollector.go | 461 / 380 / 680 / 294 / 319 / 728 / 746 |
| `gc.deleteOwnerRefJSONMergePatch` | patch.go | 109 |

**关于 `changes.go`**：该文件在当前基准的 GC 包中**不存在**（包内实际文件为 `garbagecollector.go`、`graph_builder.go`、`graph.go`、`patch.go`、`operations.go`、`errors.go`、`uid_cache.go`、`dump.go` 及各自测试）。本文档正文从未引用 `changes.go`，故此差异只作核对记录，不构成文档失效。

sr_tools verify 本篇：✗ 0（48 项引用，46 ✓ + 2 `?` 均为 `patch.go` 跨包同名歧义，非失效）。

---

[总目录](../sourceReader/README.md)
