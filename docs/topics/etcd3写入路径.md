[总目录](../sourceReader/README.md)

# etcd3 写入路径专题

> **代码基准**：`k8s.io/kubernetes`，`4df86306ddd3eec19d82d8a2fbf6e36d95a17f41`（2026-12-24），Go 1.27.5。全部锚点在当前 HEAD 复核（区间 `4df86306ddd3eec19d82d8a2fbf6e36d95a17f41`..HEAD` 非 docs 代码零改动）。（2026-12-24 刷新：全库 2755 锚点在 HEAD `4df86306ddd3eec19d82d8a2fbf6e36d95a17f41` 复核，✗0/?0；旧基准 `b58559745824becd5d88c9aeda9a45c8e4b9d674` 2026-12-15）
> **范围**：apiserver 的 storage 层如何把一个对象写进 etcd——从 `storage.Interface.Create` / `GuaranteedUpdate` 进入，经 key 准备、编码、加密变换、lease、乐观事务（OptimisticPut），到冲突重试与短路写。覆盖 Create 与 Update 两条写路径，以及读-改-写的重试循环。
> **不覆盖**：etcd 集群自身的 raft/compaction/lease 续期机制；watch 推送链路；KMS 加密 provider 的具体实现（只讲 `transformer.TransformToStorage` 这一层）。
> **主文件**：`staging/src/k8s.io/apiserver/pkg/storage/etcd3/store.go`（`Create`/`Get`/`GuaranteedUpdate`/`UpdateOnce`/`updateOnce`）、`staging/src/k8s.io/apiserver/pkg/storage/txn.go`（通用重试循环 `GuaranteedUpdate`）、`staging/src/k8s.io/apiserver/pkg/storage/interfaces.go`（`PrepareKey`）、`vendor/go.etcd.io/etcd/client/v3/kubernetes/client.go`（`OptimisticPut`，本分支魔改）。
>
> **记法**：`` `完整路径` · `Symbol` `+N` ``，`+0` = 符号定义行，`+N` = 符号体内第 N 行；staging 文件写完整路径（含 `staging/src/k8s.io/`）。本文不写绝对行号。

## 0. 结论速览

apiserver 对 etcd 的写入**全部走乐观事务**：每次写都是一个 etcd txn，`If(ModRevision(key) == expectedRevision).Then(Put)`。Create 用 `expectedRevision=0`（key 必须不存在），Update 用上次读到的 `origState.Rev`（key 必须仍是那个版本）。冲突时不是加锁，而是**整轮重读-重算-重写**（`GuaranteedUpdate` 的 `for` 循环）。写入前对象要过三道处理：`PrepareObjectForStorage`（清 ResourceVersion）→ `runtime.Encode`（序列化）→ `TransformToStorage`（加密/变换）；长 TTL 对象还会绑一个 etcd lease。

### 0.1 这项能力现在能做什么

- **Create**：原子创建一个 key，key 已存在则返回 `KeyExists`（不覆盖）。
- **GuaranteedUpdate**：读-改-写的乐观循环，带前置条件（resourceVersion/uid）与 tryUpdate 函数，冲突自动重读重试，**保证最终写入成功或返回明确错误**。
- **加密落盘**：`TransformToStorage` 在写前把数据变成密文，读时 `TransformFromStorage` 解回——落盘数据始终是密文。
- **短路口**：Update 时若新数据与已读数据完全一致且非 stale，跳过写（`success=true, nil`），减少无谓 etcd 写。
- **TTL / lease**：带 TTL 的对象（如 lease、event）绑 etcd lease，到期由 etcd 自动清理。

### 0.2 关键结论、适用范围与不做什么

| 结论 | 说明 |
|---|---|
| 写 = 单条 etcd txn（乐观并发） | 无分布式锁；并发靠 `ModRevision` 比较实现 CAS |
| Create 用 expectedRev=0 | `OptimisticPut(ctx, key, data, 0, ...)`——key 不存在才成功 |
| Update 用 expectedRev=origState.Rev | key 自上次读后未被改才成功 |
| 冲突 → 整轮重试，不是自旋锁 | `GuaranteedUpdate` 的 `for` 循环：`refreshOnError` 重读 → `updateState` 重算 → `UpdateOnce` 重写 |
| 三道前置处理固定顺序 | `PrepareObjectForStorage` → `Encode` → `TransformToStorage` → (lease) → `OptimisticPut` |
| 短路写存在 | `UpdateOnce` 里 `!Stale && data==origState.Data` 时直接返回成功，不发 etcd txn |
| key 必带 resourcePrefix + pathPrefix | `prepareKey` → `PrepareKey`（防 `..`/`./` 逃逸 + 校验前缀）→ 拼 `pathPrefix` |

**不做什么**：不做批量事务（一次一个 key）；不在 storage 层做重试以外的并发控制；不缓存写结果（除 `GuaranteedUpdate` 调用方自带的 `cachedExistingObject`）。

## 1. 生产视角：实际怎么用、会得到什么

### 1.1 参与者、真实入口与前置条件

| 角色 | 是谁 | 做什么 |
|---|---|---|
| 调用方 | apiserver 的 registry 层（如 `generic/registry/store.go` 的 `Store.Create`/`Store.update`） | 发起 `Create`/`GuaranteedUpdate` |
| storage 实现 | `staging/src/k8s.io/apiserver/pkg/storage/etcd3/store.go` 的 `store`（实现 `storage.Interface`） | 执行 key 准备、编码、加密、事务 |
| 通用重试循环 | `staging/src/k8s.io/apiserver/pkg/storage/txn.go` 的 `GuaranteedUpdate` | 驱动读-改-写重试 |
| 事务代理 | `staging/src/k8s.io/apiserver/pkg/storage/etcd3/store.go` 的 `storeTxnDelegator`（实现 `storage.TxnDelegator`） | 把通用循环的 `GetCurrentState`/`UpdateOnce`/`DeleteOnce` 委回 store |
| etcd 客户端 | `vendor/go.etcd.io/etcd/client/v3/kubernetes.Client`（**本分支魔改**，加 `OptimisticPut`/`OptimisticDelete`/`Get`） | 发 etcd txn |
| transformer | `s.transformer`（`ValueTransformer`，KMS/AES 等 provider） | 写前加密、读前解密 |
| leaseManager | `s.leaseManager` | 为带 TTL 的对象申请 etcd lease |

**前置条件：**
1. etcd 客户端已连接（`s.client.Kubernetes`）。
2. `s.codec` / `s.versioner` / `s.transformer` / `s.leaseManager` 已注入。
3. 调用方传入的 key 已是相对 key（如 `/registry/pods/default/nginx`）；绝对 key 由 `prepareKey` 拼 `pathPrefix`。
4. Create 时对象**不得自带 ResourceVersion**（否则 `ErrResourceVersionSetOnCreate`）。

### 1.2 生产主流程图（Create 路径）

```mermaid
sequenceDiagram
    participant REG as registry Store.Create
    participant ST as etcd3 store.Create
    participant VER as versioner
    participant ENC as runtime.Encode(codec)
    participant TR as transformer.TransformToStorage
    participant LM as leaseManager
    participant CLI as etcd Client.OptimisticPut
    participant ETCD as etcd

    REG->>ST: Create(key, obj, out, ttl)
    ST->>ST: prepareKey → pathPrefix+key
    ST->>VER: ObjectResourceVersion(obj) 必须为 0
    ST->>VER: PrepareObjectForStorage(obj)
    ST->>ENC: Encode(obj) → data
    ST->>LM: ttl!=0 ? GetLease(ttl)
    ST->>TR: TransformToStorage(data, key) → newData
    ST->>CLI: OptimisticPut(key, newData, expectedRev=0)
    CLI->>ETCD: txn If ModRevision=0 Then Put
    ETCD-->>CLI: txnResp{Succeeded, Revision}
    alt Succeeded
        CLI-->>ST: Succeeded=true
        ST->>ST: Decode(data, out, Revision)
        ST-->>REG: nil（out 已填）
    else key 已存在
        CLI-->>ST: Succeeded=false
        ST-->>REG: KeyExists 错误
    end
```

图后说明：
- **前提**：调用方已把对象默认化、校验通过（registry 层职责，见篇 06）。
- **分支**：`ttl != 0` 才走 lease；`out != nil` 才回填。
- **终点**：etcd 新增 key，revision 递增；watch 广播 CREATE 事件给订阅者。

### 1.3 输入、处理环节、输出与接收方

| 环节 | 输入 | 处理 | 输出 | 接收方 |
|---|---|---|---|---|
| key 准备 | 相对 key | `prepareKey`→`PrepareKey`（防逃逸+前缀校验）→拼 `pathPrefix` | 绝对 key（如 `/registry/pods/default/nginx`） | 后续所有 etcd 调用 |
| ResourceVersion 检查 | obj | Create 时必须为 0 | 或 `ErrResourceVersionSetOnCreate` | 调用方 |
| 对象准备 | obj | `PrepareObjectForStorage` | 清空/设置 ResourceVersion | Encode |
| 编码 | obj | `runtime.Encode(codec)` | `data []byte` | TransformToStorage |
| lease | ttl | `ttl!=0` → `GetLease` | `leaseID` | OptimisticPut |
| 加密变换 | data + key | `TransformToStorage` | `newData`（密文） | OptimisticPut |
| 事务 | key + newData + expectedRev | `OptimisticPut` | `txnResp{Succeeded, Revision}` | 回填 out / 冲突重试 |
| 回填 | data + Revision | `decoder.Decode` | `out` 对象 | 调用方 |

### 1.4 业务分支、异常表现、重复操作与边界

| 分支/异常 | 触发条件 | 用户可见结果 |
|---|---|---|
| Create 时 key 已存在 | `txnResp.Succeeded == false`（expectedRev=0 但 key 在） | `storage.NewKeyExistsError` → registry 层转 409 AlreadyExists |
| Create 时对象带 RV | `ObjectResourceVersion(obj) != 0` | `ErrResourceVersionSetOnCreate` |
| Update 冲突 | `OptimisticPut` expectedRev 不匹配 | `NewResourceVersionConflictsError` → `GuaranteedUpdate` 重读重试 |
| 短路写 | `!Stale && data == origState.Data` | 不发 txn，直接返回 `success=true` |
| 加密变换失败 | `TransformToStorage` 出错 | `staging/src/k8s.io/apiserver/pkg/storage/errors.go#NewInternalError+0`（定义行 :240）→ HTTP 500 |
| key 非法 | 含 `..`/`./`/空/缺前缀 | `PrepareKey` 返回 `invalid key` / `empty key` |
| TTL 对象 | `ttl != 0` | 绑 lease，到期 etcd 自动删 |
| capacity/lease 异常 | leaseManager 出错 | 直接返回错误，不写 |

### 1.5 一次真实操作示例

`kubectl run nginx` → `Store.Create` → `etcd3 store.Create`：

```text
key = /registry/pods/default/nginx
1. prepareKey → pathPrefix + key（校验前缀、防逃逸）
2. ObjectResourceVersion(obj) == 0 ✓（新建无 RV）
3. PrepareObjectForStorage → 清理/设置 RV
4. runtime.Encode(codec, obj) → data（JSON/protobuf 字节）
5. ttl == 0（Pod 无 TTL）→ 跳过 lease
6. TransformToStorage(data) → newData（若启用加密则为密文）
7. OptimisticPut(key, newData, expectedRev=0)
   etcd txn: If ModRevision(key)==0 Then Put(key, newData)
8. Succeeded=true → Decode(data, out, Revision)
9. 返回 nil；out = 存回的 Pod（带 etcd 分配的 revision）
```
若此时另一个请求也想创建同名 Pod：它的 `OptimisticPut(expectedRev=0)` 因 `ModRevision(key)!=0` 而 `Succeeded=false` → `KeyExists` → registry 层转 409 AlreadyExists。

## 2. 开发视角：当前代码怎样实现

### 2.1 实现地图：进程、入口、核心源码

| 角色 | 文件 | 符号（`+0` = 定义行） |
|---|---|---|
| storage 实现 | `staging/src/k8s.io/apiserver/pkg/storage/etcd3/store.go` | `Get` `+0`、`Create` `+0`、`Delete` `+0`、`store.DeleteOnce` `+0`（`func (s *store) DeleteOnce`，实现 `storage.Interface`）、`deleteOnce` `+0`、`GuaranteedUpdate` `+0`、`store.UpdateOnce` `+0`（`func (s *store) UpdateOnce`，实现 `storage.Interface`）、`updateOnce` `+0`、`getCurrentState` `+0`、`stateFromEtcdResponse` `+0`、`prepareKey` `+0`、`txnError` `+0` |
| 事务代理 | `staging/src/k8s.io/apiserver/pkg/storage/etcd3/store.go` | `storeTxnDelegator` `+0`、`newStoreTxnDelegator` `+0`、`storeTxnDelegator.GetCurrentState` `+0`、`storeTxnDelegator.UpdateOnce` `+0`、`storeTxnDelegator.DeleteOnce` `+0`（三者 receiver 均为 `func (d *storeTxnDelegator)`，实现 `storage.TxnDelegator`） |
| 通用重试循环 | `staging/src/k8s.io/apiserver/pkg/storage/txn.go` | `TxnDelegator` `+0`、`ObjState` `+0`、`GuaranteedUpdate` `+0`、`refreshOnError` `+0`、`updateState` `+0`、`ConditionalDelete` `+0` |
| key 校验 | `staging/src/k8s.io/apiserver/pkg/storage/interfaces.go` | `PrepareKey` `+0` |
| etcd 客户端（魔改） | `vendor/go.etcd.io/etcd/client/v3/kubernetes/client.go` | `Client.OptimisticPut` `+0`、`Client.OptimisticDelete` `+0`；其请求/响应类型 `PutOptions`/`PutResponse` 声明在 `interface.go`（etcd client vendored，非本仓库符号，不给偏移锚点） |
| registry 调用方 | `staging/src/k8s.io/apiserver/pkg/registry/generic/registry/store.go` | `Store.Create` `+0`、`Store.create` `+0`、`Store.Update` `+0` |
| lease 管理 | `staging/src/k8s.io/apiserver/pkg/storage/etcd3/lease_manager.go` | `leaseManager.GetLease` `+0`、`getReuseDurationSecondsLocked` `+0` |

**注意**：`OptimisticPut`/`OptimisticDelete`/`Get` 是**本分支魔改** `vendor/go.etcd.io/etcd/client/v3/kubernetes` 包新增的方法；上游 etcd client v3 无此 `kubernetes.Client`。见篇 00 分支差异。

### 2.2 技术前置条件

| 前置项 | 位置 | 说明 |
|---|---|---|
| `s.codec` | `New` 注入 | 对象序列化（JSON 或 protobuf） |
| `s.versioner` | `New` 注入 | `APIServerVersioner`：管理 ResourceVersion |
| `s.transformer` | `New` 注入 | 加密/变换 provider 链 |
| `s.leaseManager` | `New` 注入 | etcd lease 管理（TTL 对象） |
| `s.client.Kubernetes` | `New` 注入 | 魔改 etcd client |
| `s.pathPrefix` / `s.resourcePrefix` | `New` 注入 | key 前缀 |
| span / tracing | `tracing.Start` | 每个操作一个 span，`defer span.End(500ms)` |

### 2.3 真实调用链与关键源码锚点（Create 路径）

```text
registry `Store.Create` · `staging/src/k8s.io/apiserver/pkg/registry/generic/registry/store.go` · `Store.Create` `+0`
  └── etcd3 `Create` · `staging/src/k8s.io/apiserver/pkg/storage/etcd3/store.go` · `Create` `+0`
       ├── `staging/src/k8s.io/apiserver/pkg/storage/etcd3/store.go#(*store).prepareKey+0`（定义行 :1232） → `storage.PrepareKey`（`staging/src/k8s.io/apiserver/pkg/storage/interfaces.go#PrepareKey+0`（定义行 :438））→ 拼 `pathPrefix`
       ├── `versioner.ObjectResourceVersion(obj) != 0` → `ErrResourceVersionSetOnCreate`
       ├── `versioner.PrepareObjectForStorage(obj)`
       ├── `runtime.Encode(s.codec, obj)` → data
       ├── ttl!=0 → `leaseManager.GetLease`（`staging/src/k8s.io/apiserver/pkg/storage/etcd3/lease_manager.go` · `GetLease` `+0`）
       ├── `transformer.TransformToStorage(data, authenticatedDataString(preparedKey))` → newData
       ├── `Client.OptimisticPut(key, newData, 0, {LeaseID})`
       │    └── etcd txn: If ModRevision=expectedRev Then Put（`vendor/.../kubernetes/client.go` · `OptimisticPut` `+1~+8`）
       ├── !Succeeded → `storage.NewKeyExistsError`
       └── out!=nil → `s.decoder.Decode(data, out, txnResp.Revision)`
```

### 2.4 真实调用链与关键源码锚点（Update 路径）

```text
registry `Store.GuaranteedUpdate` · `staging/src/k8s.io/apiserver/pkg/registry/generic/registry/store.go`
  └── etcd3 `GuaranteedUpdate` · `staging/src/k8s.io/apiserver/pkg/storage/etcd3/store.go` · `GuaranteedUpdate` `+0`
       ├── `prepareKey` `+0`
       ├── origState = `cachedExistingObject` 走 `storage.GetStateFromObject`，否则 `storeTxnDelegator.GetCurrentState` `+0` → `getCurrentState` `+0`
       └── `storage.GuaranteedUpdate` · `staging/src/k8s.io/apiserver/pkg/storage/txn.go` · `GuaranteedUpdate` `+0`（通用重试循环）
            └── `for` 循环：
                 ├── `preconditions.Check` 失败 → `refreshOnError` `+0` 重读
                 ├── `updateState(origState, tryUpdate)` → ret, ttl
                 └── `d.UpdateOnce`（`TxnDelegator.UpdateOnce`）→ etcd3 `s.UpdateOnce` `+0`（`func (s *store) UpdateOnce`）→ `updateOnce` `+0`（getOnFailure=true）
                      ├── `versioner.PrepareObjectForStorage`
                      ├── `runtime.Encode` → data
                      ├── `!Stale && bytes.Equal(data, origState.Data)` → 短路成功（见下）
                      ├── `transformer.TransformToStorage` → newData
                      ├── ttl!=0 → `leaseManager.GetLease`
                      ├── `Client.OptimisticPut(key, newData, origState.Rev)` ← CAS
                      ├── !Succeeded → `storage.NewResourceVersionConflictsError`（getOnFailure=false 路径）
                      │    └── getOnFailure=true → `stateFromEtcdResponse` `+0` 取回最新值 → 返回 (state, false, nil) 让循环重试
                      └── Succeeded → `decoder.Decode(data, destination, txnResp.Revision)`
```

**Create vs Update 的唯一区别（`OptimisticPut` 的 expectedRev）：**

| 路径 | expectedRev | etcd txn If 条件 | 冲突含义 |
|---|---|---|---|
| Create | `0` | `ModRevision(key) == 0`（key 不存在） | key 已存在 → KeyExists |
| Update | `origState.Rev` | `ModRevision(key) == origState.Rev` | key 已被别人改 → 冲突 → 重读重试 |

**短路写（`updateOnce` 内）：** `!origState.Stale && bytes.Equal(data, origState.Data)` 时——若 `origState` 来自缓存（`FromStorage=false`）则**必须先回 etcd 刷新确认**（注释：防止缓存与 etcd 序列化不一致），确认仍相等才短路；否则发 `ResourceVersionConflicts`。短路成功返回 `success=true, nil`，不发 etcd txn。

### 2.5 字段、转换、加密与 lease

| 处理 | 符号 | 输入 → 输出 | 说明 |
|---|---|---|---|
| 清/设 RV | `versioner.PrepareObjectForStorage` | obj → obj（RV 被清/设） | Create 清空、Update 设新 rev 语义 |
| 序列化 | `runtime.Encode(s.codec)` | obj → `data []byte` | codec 决定 JSON/protobuf |
| 加密变换 | `transformer.TransformToStorage` | data + `authenticatedDataString(key)` → newData | **落盘始终密文**；读时 `TransformFromStorage` 解回 |
| lease | `leaseManager.GetLease(ttl)` | ttl → `LeaseID` | 仅 `ttl != 0`；Pod 无 TTL 跳过 |
| 乐观事务 | `Client.OptimisticPut` | key + value + expectedRev → txnResp | `If ModRevision=expectedRev Then Put` |
| 回填 | `decoder.Decode(data, out, Rev)` | data → out 对象 | 把 etcd 分配的 revision 写进 out |

### 2.6 分支、失败处理与必须保持的规则

| 规则 | 锚点 | 为什么必须保持 |
|---|---|---|
| Create 时 RV 必须为 0 | `staging/src/k8s.io/apiserver/pkg/storage/etcd3/store.go` · `Create` `+13~+15` | 否则破坏「新建无 RV」契约，etcd 侧 CAS 语义失效 |
| 落盘必加密 | `store.go` · `Create` `+36`；`store.go` · `updateOnce` `+43` | 落盘明文会泄露数据；读时 `TransformFromStorage` 对称解密 |
| 冲突走重读重试、不加锁 | `staging/src/k8s.io/apiserver/pkg/storage/txn.go` · `GuaranteedUpdate` `+1`（`for` 循环） | etcd 乐观并发模型；加锁会破坏 etcd 线性化语义 |
| 短路前必须确认非 stale | `store.go` · `updateOnce` `+15~+32` | 缓存可能滞后于 etcd，直接短路会丢写 |
| key 防逃逸 | `staging/src/k8s.io/apiserver/pkg/storage/interfaces.go` · `PrepareKey` `+0` | 防 `..`/`./` 逃逸出 resourcePrefix，越权访问其它 key |
| Create 不覆盖 | `vendor/.../kubernetes/client.go` · `OptimisticPut`（expectedRev=0） | 保证 Create 幂等语义：已存在即失败 |
| uid 前置条件（上层） | registry 层 `AdmissionToValidateObjectFunc` | 见篇 06；storage 层只负责 RV 前置条件 |

### 2.7 refreshOnError、transformer 链与 lease 复用（加深）

#### refreshOnError（`staging/src/k8s.io/apiserver/pkg/storage/txn.go` · `refreshOnError` `+0`）——冲突后重读的精确语义

`GuaranteedUpdate` 的 `for` 循环在冲突/前置条件失败时调 `refreshOnError` 重读。其精确语义：
```text
refreshOnError(st, err, ignoreNotFound, getCurrentState)
├── st.Current → 返回 st + err（数据已最新，返回原错误）
├── cachedRev = st.Rev; cachedErr = err（记住可能 stale 的 rev 和错误）
├── currentState = getCurrentState(ctx, ignoreNotFound)（从 etcd 重读）
├── cachedRev == currentState.Rev → 返回 currentState + cachedErr
│     （缓存数据其实不 stale，返回原错误）
└── 否则 → 返回 currentState, nil（重试）
```
**语义：** 只有当缓存 rev 与 etcd 当前 rev **不同**（数据真变了）才重试；若相同（数据没变，错误是别的原因）则返回原错误。这避免了「错误是别的原因却无限重试」。

#### transformer 链（value/transformer.go）

`transformer.TransformToStorage`（storage 层只看到这一个接口）的实际实现是一个 **provider 链**：
- `Transformer` 接口（`staging/src/k8s.io/apiserver/pkg/storage/value/transformer.go` · `Transformer` `+0`）= `Read` + `Write`（即 `TransformFromStorage` / `TransformToStorage`）。
- `prefixTransformers`（`transformer.go` · `prefixTransformers.TransformToStorage` `+0`）：按前缀匹配多个 transformer，**每个 transformer 用自己的 prefix 作为 `authenticatedDataString`**——这是加密的关联数据（AAD），保证 key 绑定密文。
- 具体实现：
  - `identityTransformer`（`staging/src/k8s.io/apiserver/pkg/storage/value/encrypt/identity/identity.go` · `identityTransformer.TransformToStorage` `+0`）：恒等变换（不加密，用于未启用加密的资源）。
  - `envelopeTransformer`（`staging/src/k8s.io/apiserver/pkg/storage/value/encrypt/envelope/kmsv2/envelope.go` · `envelopeTransformer.TransformToStorage` `+0`）：KMS v2 envelope 加密——生成 DEK/seed 加密数据，DEK 用 KEK（KMS plugin）加密后连同 keyID/annotations 一起 proto 编码进落盘字节。同一目录另有非 KMS 版 `staging/src/k8s.io/apiserver/pkg/storage/value/encrypt/envelope/envelope.go` · `envelopeTransformer.TransformToStorage` `+0`。
  - 压缩 transformer（`staging/src/k8s.io/apiserver/pkg/storage/value/compression/compression.go` · `transformer.TransformToStorage` `+0`，由 `WithCompression` `+0` 包装）：先压缩再交下层加密。

**AES-GCM provider（`value/encrypt/aes/aes.go`，补旧版「未深挖」缺口）：**

静态密钥模式 `NewGCMTransformer(block)` → `gcm`（`type gcm+0`）：
```text
TransformToStorage(data, dataCtx)                gcm.TransformToStorage+0
├── result = make(nonceSize + Overhead() + len(data))
├── nonceFunc(result[:nonceSize])                写随机 nonce 到前缀
└── Seal(result[nonceSize:nonceSize], nonce, data, dataCtx.AuthenticatedData())
      ↑ 密文布局 = [nonce | ciphertext+tag]；AAD = dataCtx.AuthenticatedData()（即 key）
TransformFromStorage(data, dataCtx)              gcm.TransformFromStorage+0
└── Open(nil, data[:nonceSize], data[nonceSize:], AAD)   拆前缀 nonce 解密校验
```
- **AAD 绑定 key**：`dataCtx.AuthenticatedData()` 就是 `prefixTransformers` 传入的 transformer prefix，密文与 key 绑定，换前缀即解不开——这是「落盘数据按 key 绑定」的落地层。
- **两种 nonce 策略**：静态密钥 `NewGCMTransformer` 用随机 nonce（受 birthday bound 限制，同一 key 加密量有上限）；`NewGCMTransformerWithUniqueKeyUnsafe` / `NewHKDFExtendedNonceGCMTransformer`（`aes_extended_nonce.go`）每次用 HKDF 从主密钥派生**唯一子密钥**，免疫 birthday attack，代价是多存派生材料、换 key 频繁。
- **CBC 变体**：`NewCBCTransformer` → `cbc`（`type cbc+0`），无认证（无 tag），仅当需要兼容旧数据时用。

**provider 链的意义：** 资源可按 `ResourceTransformers.TransformerForResource(GroupResource)` 选择不同 transformer——不同资源可用不同加密策略。

#### lease 复用（`staging/src/k8s.io/apiserver/pkg/storage/etcd3/lease_manager.go` · `leaseManager.GetLease` `+0`）

etcd lease 是**有限资源**（每个 lease 有 maxObjectCount），故 `leaseManager` 复用 lease：
```text
GetLease(ttl)
├── reuseDurationSeconds = getReuseDurationSecondsLocked(ttl)
├── valid = now + ttl < prevLeaseExpirationTime（lease 未过期）
├── sufficient = now + (ttl + reuseDurationSeconds) > prevLeaseExpirationTime
│     （lease 还有足够余量）
├── leaseAttachedObjectCount++
├── valid && sufficient && count <= maxObjectCount → 复用 prevLeaseID
└── 否则 → Grant(ttl + reuseDurationSeconds) 新 lease
       → 缓存新 leaseID + 过期时间 + 重置 count
```
**语义：** 复用条件是「lease 未过期 + 余量足够 + 对象数未超限」。不满足则申请新 lease（带额外 `reuseDurationSeconds` 余量）。这避免为每个对象都申请新 lease（etcd lease 有上限）。

#### GetList 分块与流式（`staging/src/k8s.io/apiserver/pkg/storage/etcd3/store.go` · `GetList` `+0`）

`GetList` 不再是「一次 Range + continue」，而是**分块迭代**：
- `prepareKey(key, opts.Recursive)` → keyPrefix；`limit = opts.Predicate.Limit`、`paging = limit > 0`。
- `storage.ValidateListOptions` 校验并解析出 `withRev` + `continueKey`。
- 默认走 `pagedChunks` `+0`（一页一个 `listChunk`，用 etcd `limit`+`continue` 续读）；当 etcd 支持 RangeStream 且 `shouldStream` `+0` 判定可流式时，改走 `streamChunks` `+0`，不支持则回退分页并标记该 etcd 不支持 RangeStream。
- 每个 chunk 经 `appendChunk` 过滤/追加；`hasMore`/`limitReached` 决定是否继续；最终 `storage.PrepareContinueToken` 生成续读 token，`finalizeList` 回填 list 对象。

## 3. 验证、缺口与后续修改

### 3.1 代码回核与生产实测记录

- **代码回核**：本专题所有「符号+偏移」均在当前 HEAD `b58559745824becd5d88c9aeda9a45c8e4b9d674` 上用 grep 复核：`staging/src/k8s.io/apiserver/pkg/storage/etcd3/store.go` 的 `Get`/`Create`/`Delete`/`DeleteOnce`/`GuaranteedUpdate`/`UpdateOnce`/`updateOnce`/`GetList`/`prepareKey`/`txnError`/`getCurrentState`/`stateFromEtcdResponse`、`storage/txn.go` 的 `GuaranteedUpdate`/`refreshOnError`/`updateState`、`storage/interfaces.go` 的 `PrepareKey`、`vendor/go.etcd.io/etcd/client/v3/kubernetes/client.go` 的 `OptimisticPut`、`lease_manager.go` 的 `GetLease`、`value/encrypt/identity/identity.go` 的 `identityTransformer.TransformToStorage`、`value/encrypt/envelope/kmsv2/envelope.go` 的 `envelopeTransformer.TransformToStorage`、`value/compression/compression.go` 的 `transformer.TransformToStorage`。文档内不写绝对行号，行号由读者按符号实时获取。
- **生产实测**：**未实测** `[待运行验证]`。etcd txn 的实际 `ModRevision` 比较、加密 provider 行为、lease 到期清理均为代码推断，未在真实 etcd 集群抓包/查 key 验证。

### 3.2 已知缺口和待验证事项

| 缺口 | 性质 | 说明 |
|---|---|---|
| 通用 `GuaranteedUpdate` 的 `refreshOnError` | 已回核 | 冲突/前置条件失败后的重读语义见 §2.7；`getCurrentState` 的 etcd 读细节未展开 |
| `TransformToStorage` 的 provider 链 | **已补 AES-GCM**（§2.7） | gcm 密文布局 [nonce\|ct+tag]、AAD=key、静态 vs HKDF 唯一密钥两种 nonce 策略、CBC 变体；KMS envelope 只讲调用点 |
| etcd lease 复用/续期 | **已补**（见 lease 节） | GetLease 三重复用条件（valid+sufficient+count）；新 lease 多要 reuseDurationSeconds 余量；计数重置为 1 |
| watch 推送 | 不在范围 | 写入后的 watch 广播属 watch 链路，本专题不覆盖 |
| `GetList` 分块/流式/续读 | 部分回核 | `GetList`/`pagedChunks`/`streamChunks`/`shouldStream` 入口已核对；`appendChunk` 过滤与 continue token 生成细节未展开 |

### etcd lease 的复用与续期（补缺口）

`leaseManager.GetLease+0`（`lease_manager.go:90`）不是每次都 Grant 新 lease，而是**复用条件满足就复用旧 lease**：

```text
GetLease(ctx, ttl)
├── reuseDurationSeconds = getReuseDurationSecondsLocked(ttl)
├── valid     = now+ttl < prevLeaseExpirationTime                 旧 lease 还没过期
├── sufficient = now+(ttl+reuseDurationSeconds) > prevLeaseExpirationTime
│                  旧 lease 余量足够容纳本次对象
├── leaseAttachedObjectCount++                       ← 同一 lease 上的对象数 +1（无论成败都计）
├── valid && sufficient && count <= maxAttachedObjectCount
│     → return prevLeaseID（复用）
└── 否则：
      ttl += reuseDurationSeconds                    ← 新 lease 多要一点余量
      lcr = client.Lease.Grant(ctx, ttl)
      prevLeaseID = lcr.ID; prevLeaseExpirationTime = now+ttl
      UpdateLeaseObjectCount(count); count = 1       ← 重置计数
      return lcr.ID
```

**三个必保持的语义：**
1. **复用条件是三重与**：未过期（valid）+ 余量足够（sufficient）+ 对象数未超限（count <= max）。任一不满足就 Grant 新 lease。
2. **新 lease 多要 `reuseDurationSeconds` 余量**（`:108`）——这样后续对象才能「挤进」这个 lease 的剩余生命周期，减少 Grant 次数（etcd lease 是有限资源，见 §2.7）。
3. **计数重置为 1 而非 0**（`:118`）——新 lease 一创建就已经挂了当前这一个对象。
- **这就是 §2.7 lease 复用的落地层**：`GetLease` 的复用逻辑 + `boundNextDispatch` 之外的另一处「有限资源复用」设计。

### `GetList` 分块续读的 continue token（部分补缺口）

`GetList` 的分块迭代里，**续读 token 由 `storage.PrepareContinueToken` 生成**（见 §2.7 GetList 分块），每读一个 chunk：
- `pagedChunks+0` 用 etcd `limit`+`continue` 续读；`streamChunks+0` 在 etcd 支持 RangeStream 时流式读。
- 每个 chunk 经 `appendChunk+0` 过滤/追加；`hasMore`/`limitReached` 决定是否继续。
- **仍未逐行展开**：`appendChunk` 的过滤细节与 continue token 的精确编码——标为部分回核。

## 修改联动
清单、源码索引与关联文档

**改动这块前必查：**
- 改 `OptimisticPut` 签名或语义 → 同步 etcd3 `Create`/`updateOnce`/`deleteOnce` 三处调用，以及魔改 client `vendor/go.etcd.io/etcd/client/v3/kubernetes/client.go`（`OptimisticPut`/`OptimisticDelete`）与 `interface.go`（`PutOptions`/`PutResponse`）。
- 改加密变换 → 同步写路径 `TransformToStorage` 与读路径 `TransformFromStorage`（对称）。
- 改 key 前缀/校验 → `staging/src/k8s.io/apiserver/pkg/storage/etcd3/store.go` · `prepareKey` 与 `staging/src/k8s.io/apiserver/pkg/storage/interfaces.go` · `PrepareKey` 两处都要改。
- 改重试循环 → `staging/src/k8s.io/apiserver/pkg/storage/txn.go` · `GuaranteedUpdate` 的 `for` 循环与 `refreshOnError`（注意 `TxnDelegator` 现在是中间接口，etcd3 `storeTxnDelegator` 与 cacher `txnDelegator` 都实现它）。
- 改短路写 → `staging/src/k8s.io/apiserver/pkg/storage/etcd3/store.go` · `updateOnce` 的 `!Stale && bytes.Equal(data, origState.Data)` 分支与其 `FromStorage` 判定。

**源码索引（符号 → 文件；行号由读者用 sr_tools offset 实时获取，本文不写绝对行号）：**

| 符号 | 文件（完整路径，`+0` = 定义行） |
|---|---|
| `Get` / `Create` / `Delete` / `DeleteOnce` / `deleteOnce` | `staging/src/k8s.io/apiserver/pkg/storage/etcd3/store.go` |
| `GuaranteedUpdate` / `UpdateOnce` / `updateOnce` | `staging/src/k8s.io/apiserver/pkg/storage/etcd3/store.go` |
| `GetList` / `pagedChunks` / `streamChunks` / `shouldStream` | `staging/src/k8s.io/apiserver/pkg/storage/etcd3/store.go` |
| `getCurrentState` / `stateFromEtcdResponse` / `prepareKey` / `txnError` | `staging/src/k8s.io/apiserver/pkg/storage/etcd3/store.go` |
| `storeTxnDelegator` / `newStoreTxnDelegator` / `storeTxnDelegator.{GetCurrentState,UpdateOnce,DeleteOnce}` | `staging/src/k8s.io/apiserver/pkg/storage/etcd3/store.go` |
| `TxnDelegator` / `ObjState` / `GetStateFromObject` | `staging/src/k8s.io/apiserver/pkg/storage/txn.go` |
| `GuaranteedUpdate`（通用循环）/ `refreshOnError` / `updateState` / `ConditionalDelete` | `staging/src/k8s.io/apiserver/pkg/storage/txn.go` |
| `PrepareKey` | `staging/src/k8s.io/apiserver/pkg/storage/interfaces.go` |
| `leaseManager.GetLease` / `getReuseDurationSecondsLocked` | `staging/src/k8s.io/apiserver/pkg/storage/etcd3/lease_manager.go` |
| `Client.OptimisticPut` / `Client.OptimisticDelete` | `vendor/go.etcd.io/etcd/client/v3/kubernetes/client.go` |
| `Interface`（Kubernetes 客户端接口）/ `PutOptions` / `PutResponse` | `vendor/go.etcd.io/etcd/client/v3/kubernetes/interface.go` |
| `identityTransformer.TransformToStorage` | `staging/src/k8s.io/apiserver/pkg/storage/value/encrypt/identity/identity.go` |
| `envelopeTransformer.TransformToStorage`（KMS v2） | `staging/src/k8s.io/apiserver/pkg/storage/value/encrypt/envelope/kmsv2/envelope.go` |
| `envelopeTransformer.TransformToStorage`（非 KMS 版） | `staging/src/k8s.io/apiserver/pkg/storage/value/encrypt/envelope/envelope.go` |
| `transformer.TransformToStorage` / `WithCompression` | `staging/src/k8s.io/apiserver/pkg/storage/value/compression/compression.go` |
| `Transformer` / `prefixTransformers.TransformToStorage` | `staging/src/k8s.io/apiserver/pkg/storage/value/transformer.go` |
| registry `Store.Create` / `Store.create` / `Store.Update` | `staging/src/k8s.io/apiserver/pkg/registry/generic/registry/store.go` |

**关联文档：** [06-apiserver请求处理与etcd](../sourceReader/06-apiserver请求处理与etcd.md)（§2.3 泛型 Store 与 etcd、§5.3 deleteObject 为本专题的上层入口浓缩版）；[03-主链路逐步拆解](../sourceReader/03-主链路逐步拆解.md)（第二段 apiserver 持久化）。

[总目录](../sourceReader/README.md)
