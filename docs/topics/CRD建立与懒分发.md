[上一篇](../sourceReader/21-设备插件与网络边界.md) · [总目录](../sourceReader/README.md) · [返回专题索引](../sourceReader/README.md#专题topics)

# CRD 建立与懒分发

> **层级**：跨篇机制纵深专题——把 **CRD（apiextensions-apiserver）** 的动态注册与**懒分发**讲透：crdHandler 懒安装、请求时构造 serving info、establish 控制器、CRD 清理 finalizer。
>
> **代码基准**：`4df86306ddd3eec19d82d8a2fbf6e36d95a17f41`（2026-12-24），Go 1.27.5。所有「符号+偏移」均在该基准上复核。（2026-12-24 刷新：全库 2755 锚点在 HEAD `4df86306ddd3eec19d82d8a2fbf6e36d95a17f41` 复核，✗0/?0；旧基准 `b58559745824becd5d88c9aeda9a45c8e4b9d674` 2026-12-15）
>
> **锚点记法**：函数内偏移以函数声明行为 **+0**，如 `r.getOrCreateServingInfoFor+0`。
>
> **事实红线**：生产实测与代码推断分开标注；未实测项标 `[待运行验证]`。
>
> **与主线篇的关系**：[17-CRD扩展与聚合层](../sourceReader/17-CRD扩展与聚合层.md) 是浓缩版；本专题纵向展开 CRD 懒分发与 establish 语义。聚合层代理见 [API Server 全景](api-server.md) §6。

---

## 0. 结论速览

### 0.1 CRD 解决什么问题

CRD 让用户**不写代码**就能给集群加自定义资源（Custom Resource, CR）。用户定义一个 CRD（声明 group/version/kind/schema），apiserver 就能 serve 这个资源的 CRUD——**动态扩展 API**。

### 0.2 关键结论

1. **懒分发（lazy serving）**：CR 请求**不走 go-restful 路由**，`crdHandler` 注册在 `NonGoRestfulMux` 的 `/apis` 前缀；请求到达时才按 CRD 构造 serving info——即「懒安装」。
2. **serving info 缓存**：每个 CRD 的运行态（`crdInfo`，含各版本 storage）按 UID 缓存在 `atomic.Value`（`crdStorageMap`），首次请求构造，之后复用。
3. **CRD 变更失效缓存**：CRD spec 变化 → 旧 storage 缓存失效 → 下次请求重建。
4. **establish 控制器**：CRD 创建后由 establish 控制器置 `Established` 条件（表示可服务）。
5. **CRD 清理 finalizer**：CRD 删除时加 `CustomResourceCleanupFinalizer`，确保其 CR 实例被清理后才真正删除 CRD。

### 0.3 CR vs CRD 请求路径对比

| | 内置资源（Pod） | 自定义资源（CR） |
|---|---|---|
| 路由 | go-restful（`APIInstaller` 注册） | `NonGoRestfulMux` `/apis` 前缀 → `crdHandler` |
| handler | 编译期固定 | 请求时按 CRD 动态构造 |
| 存储 | 内置 etcd storage | `customresource.REST`（包装 genericregistry.Store） |

---

## 1. 生产视角：用户眼中的效果

### 1.1 CRD 对外行为

- 创建 CRD 后，`kubectl get <plural>` 可用（CR 请求透明处理）。
- CRD 更新（spec/acceptedNames 变化）后旧存储缓存失效，下次请求自动重建。
- CRD 删除后对应存储随 tearDown 释放。

### 1.2 边界行为

- 请求 scope 与 CRD 不符、版本未 served、Established 条件不满足 → 请求落到 **delegate**（404 语义）。
- `crdLister.Get` 未命中 → 同样委托 delegate。

---

## 2. 开发视角：crdHandler 懒分发

### 2.1 注册（apiextensions-apiserver apiserver.go）

`CustomResourceDefinitions`（`staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/apiserver.go` · `CustomResourceDefinitions` `+0`）是 CRD server 主体。`New` 内把 `crdHandler` 注册到 `NonGoRestfulMux`：
```text
s.GenericAPIServer.Handler.NonGoRestfulMux.Handle("/apis", crdHandler)   staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/apiserver.go · c.New +80
```
**关键：** CR 走 `NonGoRestfulMux`（不是 go-restful），因为 CRD 是运行时动态的，无法在编译期注册 go-restful 路由。

### 2.2 `crdHandler`（customresource_handler.go `crdHandler+0`）

持有 `customStorage atomic.Value`（`crdStorageMap`，UID→`crdInfo` 缓存）、`crdLister`、`restOptionsGetter`、`admission`、`converterFactory`、`delegate`（`+13`，落到内置 handler/404）。

### 2.3 `ServeHTTP`——请求分发（customresource_handler.go `r.ServeHTTP+0`）

```text
ServeHTTP(w, req)                                    r.ServeHTTP+0
├── 解析 RequestInfo（group/version/resource）
├── crdLister.Get(name) 找 CRD
│     └── 未命中 → delegate.ServeHTTP  → 404  `staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/customresource_handler.go#(*crdHandler).ServeHTTP+31`（定义行 :229）
├── 版本未 served / scope 不符 → delegate
└── getOrCreateServingInfoFor(uid, name)            r.getOrCreateServingInfoFor+0
     └── serveResource(...)                          r.serveResource+0
          └── 按 HTTP verb 分发到 CR storage 的 REST 方法
```

### 2.4 `getOrCreateServingInfoFor`——懒安装 + 缓存（`r.getOrCreateServingInfoFor+0`）

```text
getOrCreateServingInfoFor(uid, name)                 r.getOrCreateServingInfoFor+0
├── storageMap = customStorage.Load().(crdStorageMap)   (+13)  atomic.Value 读缓存
├── 缓存命中 → 返回 crdInfo
└── 未命中（首次/失效）→ 构造：
     ├── 为每个 served version 建 storage（customresource.NewStorage）
     ├── 组装 crdInfo{spec, storages, requestScopes, storageVersion, ...}
     └── customStorage.Store(新 map)   原子更新缓存
```
**懒安装语义：** CRD 创建后**不立即**构造 storage；第一次 CR 请求到来时才构造并缓存。CRD 变更时旧缓存失效，下次请求重建。

### 2.5 `serveResource`——分发到 CR storage（`r.serveResource+0`）

按请求 verb（GET/POST/PUT/DELETE/LIST/WATCH）分发到对应版本的 `CustomResourceStorage`（`CustomResource`/`Status`/`Scale` 三个 REST）。

---

## 3. 开发视角：CR 存储（customresource.REST）

### 3.1 `NewStorage`（`staging/src/k8s.io/apiextensions-apiserver/pkg/registry/customresource/etcd.go` · `NewStorage` `+0`）

构造一个版本的 CR 存储集合 `CustomResourceStorage`：
- `CustomResource`（`REST`，同文件 · `REST` `+0`）：内嵌 `genericregistry.Store`，CR 实例的实际 etcd 存储。
- `Status`/`Scale`：status/scale 子资源的 REST。

### 3.2 CR 实例存储

`REST` 包装 `genericregistry.Store`——CR 实例像内置资源一样存 etcd，但 schema 校验用 CRD 定义的 OpenAPIV3Schema。

---

## 4. 开发视角：establish 控制器

### 4.1 `EstablishingController`（establishing_controller.go）

`NewEstablishingController`（`establishing_controller.go` · `NewEstablishingController` `+0`）→ `ec.RunWithContext`（`ec.RunWithContext` `+0`）→ `ec.sync`（`ec.sync` `+0`）。

### 4.2 `sync`——置 Established 条件（`ec.sync+0`，:127）

```text
sync(ctx, key)                                       ec.sync+0
├── 取 CRD；已 Established → 返回
├── 检查 conversion webhook CABundle（无效则 Established=false + reason）
├── 构造 Established condition = True
└── crdClient.CustomResourceDefinitions().UpdateStatus(...)   写 Established 条件
```
**意义：** `Established=True` 表示该 CRD 可被 apiserver serve。用户/控制器可据此判断 CRD 是否 ready。

---

## 5. 开发视角：CRD 清理 finalizer

### 5.1 CRD 删除与 finalizer（`staging/src/k8s.io/apiextensions-apiserver/pkg/registry/customresourcedefinition/etcd.go`）

CRD 删除时加 `CustomResourceCleanupFinalizer`，确保其 CR 实例先被清理：
```text
Delete(...)                                           r.Delete
├── 首次删除请求 → 加 CustomResourceCleanupFinalizer   r.Delete +34
├── CRDHasFinalizer(existingCRD, CustomResourceCleanupFinalizer)?   r.Delete +62
│     └── 没有则追加 finalizer
└── 等 CR 实例清理完 → 摘 finalizer → CRD 真正删除
```

**意义：** 防止 CRD 删了但其 CR 实例成孤儿残留。

---

## 6. 全链路时序（创建 CRD → 第一次 CR 请求）

```text
用户创建 CRD
├── CRD 存 etcd（customresourcedefinition registry）
├── establish 控制器 sync (establishing_controller.go · ec.sync +0) → 置 Established=True
└── 第一次 CR 请求 GET /apis/<group>/<version>/<plural>
     └── NonGoRestfulMux /apis → crdHandler.ServeHTTP (customresource_handler.go · r.ServeHTTP +0)
          ├── crdLister.Get → 找到 CRD
          └── getOrCreateServingInfoFor (r.getOrCreateServingInfoFor +0)
               ├── 缓存未命中 → customresource.NewStorage (customresource/etcd.go · NewStorage +0) 建 storage
               ├── 缓存 Store（atomic.Value）
               └── serveResource (r.serveResource +0) → 分发到 CR storage REST → etcd
```

---

### 6.5 subresource（status/scale）的 REST 处理（补缺口）

CR storage 在 `NewStorage+0` 里按 CRD 是否声明 subresources 决定挂不挂 status/scale（`pkg/registry/customresource/etcd.go`）：

```text
CustomResourceStorage{ Resource, Status *StatusREST, Scale *ScaleREST }
├── CRD 声明了 status subresource → storage.Status = &StatusREST{store: &statusStore}
│     ↑ statusStore = store 的一个副本，把可写路径限制在 .status
└── 声明了 scale subresource → storage.Scale = &ScaleREST{
        specReplicasPath, statusReplicasPath, labelSelectorPath, parentGV }   ← 路径来自 CRD spec
```

**两个 subresource 的关键约束：**
- **StatusREST**（`type StatusREST+0`）：`New()` 返回原 CR 类型；`Update+0` 调底层 store.Update 时**显式传 `forceAllowCreate=false`**——注释明说「subresources should never allow create on update」，即不能靠 PUT /status 凭空造出一个 CR。`GetResetFields` 委托给 store，保证 status 子路径的 fieldManager 归属正确。
- **ScaleREST**（`type ScaleREST+0`）：`GroupVersionKind` 固定返回 `autoscaling/v1 Scale`（让 CR 在 HPA 眼里就是个可伸缩对象）；`New()` 返回 `&autoscalingv1.Scale{}`。它靠 CRD 里配的三个 JSONPath（`specReplicasPath`/`statusReplicasPath`/`labelSelectorPath`）在 CR 原文和 Scale 抽象之间做映射——`scaleFromCustomResource+0` 负责从 CR 抽出 Scale。

**意义**：status/scale 不是通用逻辑，而是按 CRD 声明**条件注册**的独立 REST handler，且各自把可写范围收窄（status 只能写 .status、scale 只能动 replicas）。

### 6.6 CRD 的 discovery（/apis 列表）生成（补缺口）

CRD 的 discovery 由两个 handler 承接（`pkg/apiserver/customresource_discovery.go`），都靠一把 `discoveryLock`（RWMutex）保护一张 map，CRD 建立/删除时动态增删：

| handler | 匹配路径 | map 键 | 值 |
|---|---|---|---|
| `versionDiscoveryHandler` | `/apis/<group>/<version>`（`pathParts` 长度 3 且首段为 `apis`） | `schema.GroupVersion` | `discovery.APIVersionHandler` |
| `groupDiscoveryHandler` | `/apis/<group>`（`pathParts` 长度 2） | group 字符串 | `discovery.APIGroupHandler` |

```text
versionDiscoveryHandler.ServeHTTP+0
├── splitPath → 校验 /apis/<group>/<version>，否则 next
├── getDiscovery(GroupVersion{group,version})   RLock 读 map
│     └── 命中 → discovery.ServeHTTP（列出该 GV 下所有 CR 的 APIResource）
│     └── 未命中 → 404
└── setDiscovery / removeDiscovery              写时加写锁（CRD establish/删除时调）
```

**与懒分发的关系**：`crdHandler` 只在**第一次 CR 请求**时才 `getOrCreateServingInfoFor` 懒安装 storage（见 §2.4）；而 discovery 是 CRD **建立时**就由 establish 流程 `setDiscovery` 注册好的。所以「/apis 列表能列出来」早于「CR storage 就绪」——两者是两条独立链路，discovery 不触发懒安装。

**conversion webhook 缺口**：多版本 CRD 的 `webhook_converter.go` 转换逻辑已在 [CRD-conversion-webhook](CRD-conversion-webhook.md) 单独成篇讲透（策略分派、webhook 调用链、六类失败、safe 包装拷贝范围），本篇不再重复。

## 7. 验证与边界

### 7.1 代码回核

本专题所有「符号+偏移」均在 HEAD `b58559745824becd5d88c9aeda9a45c8e4b9d674` 上复核：
- `CustomResourceDefinitions`（`staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/apiserver.go` · `CustomResourceDefinitions` `+0`）、`c.New`（同文件 · `c.New` `+80`，crdHandler 注册 `/apis`）
- `crdHandler`（`customresource_handler.go` · `crdHandler` `+0`）、`crdInfo`（同文件 `crdInfo` `+0`）、`r.ServeHTTP`（`r.ServeHTTP` `+0`）、`r.serveResource`（`r.serveResource` `+0`）、`r.getOrCreateServingInfoFor`（`r.getOrCreateServingInfoFor` `+0`，缓存 Load `+13`、Store `+30`）
- `NewStorage`（`staging/src/k8s.io/apiextensions-apiserver/pkg/registry/customresource/etcd.go` · `NewStorage` `+0`）、`REST`（同文件 · `REST` `+0`）
- `NewEstablishingController`（`establishing_controller.go` · `NewEstablishingController` `+0`）、`ec.RunWithContext`（`ec.RunWithContext` `+0`）、`ec.sync`（`ec.sync` `+0`）
- CRD 清理 finalizer：`r.Delete`（`staging/src/k8s.io/apiextensions-apiserver/pkg/registry/customresourcedefinition/etcd.go` · `r.Delete` `+34`、`+62`，`CustomResourceCleanupFinalizer`）

### 7.2 生产实测

**未实测** `[待运行验证]`。懒安装缓存失效时机、establish 实际时序、CRD 删除清理窗口均为代码推断，未在真实集群观测。

### 7.3 已知缺口

| 缺口 | 性质 | 说明 |
|---|---|---|
| conversion webhook | **已链接**（[CRD-conversion-webhook](CRD-conversion-webhook.md)） | 单独成篇讲透，本篇不重复 |
| CRD validation schema | **已补**（见 validation schema 节） | OpenAPIV3Schema 先转 structural schema（NewStructural）；PreserveUnknownFields=false 才 DeepCopy+PruneDefaults；按 version 分别建 |
| subresource（status/scale） | **已补**（§6.5） | 按 CRD 声明条件注册；StatusREST 强制 forceAllowCreate=false；ScaleREST 固定 autoscaling/v1 Scale + 三 JSONPath |
| customresource_discovery | **已补**（§6.6） | version/group 两级 discovery handler + discoveryLock map；CRD 建立即注册，早于懒安装 |
| 聚合层 APIService | 见 api-server 专题 | APIService 代理在本专题不覆盖 |

#### 7.4 CRD validation schema 的处理（OpenAPIV3Schema，补缺口）

CRD 的 `OpenAPIV3Schema` 不是直接拿来校验，而是先**转成 structural schema** 再用于剪裁/默认化/校验（`customresource_handler.go` · `getOrCreateServingInfoFor` 内 `:664~686`）：

```text
for each version v in crd.Spec.Versions:
├── val = v.Schema（OpenAPIV3Schema）
├── Convert_v1_CustomResourceValidation_To_internal(...)   v1 -> internal
├── s = structuralschema.NewStructural(internalValidation.OpenAPIV3Schema)
│     ↑ 把任意 JSON Schema 转成「结构化」schema（每个节点有确定类型）
├── !crd.Spec.PreserveUnknownFields：
│     ├── s = s.DeepCopy()                                  不完全拥有 s（defaults 未深拷贝），先拷贝
│     └── structuraldefaulting.PruneDefaults(s)             剪掉无法落到 structural 的 default
└── structuralSchemas[v.Name] = s                           按 version 存
```

**三个必保持的语义：**
1. **`PreserveUnknownFields` 决定是否剪裁**：为 false（默认，结构化模式）时才 DeepCopy + PruneDefaults——剪掉 structural 无法表达的 default，保证剪裁语义一致；为 true（旧式）则保留原 schema 不剪。
2. **NewStructural 是校验前的关键转换**：任意 OpenAPIV3Schema 可能含 structural 无法表达的字段，转换失败时若 `!PreserveUnknownFields` 会返回 "server could not properly serve the CR schema"（注释：正常应被 validation 拦住，走到这是编程错误）。
3. **按 version 分别建 structuralSchemas**：每个 version 有自己的 schema，CR 请求按其 API version 选对应 schema 校验/剪裁。
- 这套 structural schema 正是 §6.6 CRD OpenAPI 发布的底座——发布的 OpenAPI 也源自这里转换出的 schema。

### 7.5 修改联动


- 改懒分发 → `crdHandler.ServeHTTP`/`getOrCreateServingInfoFor`，同步本文 §2。
- 改 establish → `EstablishingController.sync`，同步 §4。
- 改 CRD 清理 → `Delete` finalizer 逻辑，同步 §5。

**关联文档：** [17-CRD扩展与聚合层](../sourceReader/17-CRD扩展与聚合层.md)（浓缩版）、[api-server](api-server.md)（三层委托链与聚合代理）、[garbage-collector依赖图与级联删除](garbage-collector依赖图与级联删除.md)（CRD 资源 GC）。

[总目录](../sourceReader/README.md)
