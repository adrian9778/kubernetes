[上一篇](../sourceReader/21-设备插件与网络边界.md) · [总目录](../sourceReader/README.md) · [返回专题索引](../sourceReader/README.md#专题topics)

# apiserver discovery 与 OpenAPI

> **层级**：跨篇机制纵深专题——把 apiserver 的 **discovery（服务发现）与 OpenAPI 生成**讲透：`/api`/`/apis` discovery 层级、aggregated discovery、OpenAPI v2/v3 生成。
>
> **代码基准**：`4df86306ddd3eec19d82d8a2fbf6e36d95a17f41`（2026-12-24）。所有「符号+偏移」均在该基准上用 MCP `codegraph_explore` 回核。（2026-12-24 刷新：全库 2755 锚点在 HEAD `4df86306ddd3eec19d82d8a2fbf6e36d95a17f41` 复核，✗0/?0；旧基准 `b58559745824becd5d88c9aeda9a45c8e4b9d674` 2026-12-15）
>
> **锚点记法**：函数内偏移以函数声明行为 **+0**，如 `NewRootAPIsHandler+0`。
>
> **事实红线**：生产实测与代码推断分开标注；未实测项标 `[待运行验证]`。
>
> **与主线篇的关系**：[05-apiserver启动与路由](../sourceReader/05-apiserver启动与路由.md) 和 [17-CRD扩展与聚合层](../sourceReader/17-CRD扩展与聚合层.md) 提到 discovery；本专题纵向展开 discovery 层级与 OpenAPI 生成。

---

## 0. 结论速览

### 0.1 discovery 解决什么问题

客户端（kubectl、client-go）需要知道集群里**有哪些 API group/version/resource**、每个资源的动词、字段。discovery 端点（`/api`、`/apis`、`/apis/<group>`、`/apis/<group>/<version>`）提供这些元信息——是 client-go 构造请求、kubectl 补全的基础。

### 0.2 关键结论

1. **discovery 是层级化的**：`/api`（核心组）+ `/apis`（所有组）→ `/apis/<group>`（组的 version 列表）→ `/apis/<group>/<version>`（version 的资源列表）。
2. **三个 handler 层级**：`rootAPIsHandler`（顶层）→ `APIGroupHandler`（组）→ `APIVersionHandler`（版本+资源）。
3. **aggregated discovery**：聚合所有组/版本的资源列表为一次请求（`resourceDiscoveryManager`），减少客户端往返。
4. **OpenAPI 双版本**：v2（Swagger，`DefaultOpenAPIConfig`）+ v3（`DefaultOpenAPIV3Config`）。
5. **CRD/聚合 API 动态并入 discovery**：CRD 和 APIService 注册后自动出现在 discovery 列表。

---

## 1. 生产视角：discovery 对外行为

### 1.1 discovery 端点层级

| 端点 | 返回 |
|---|---|
| `/api` | 核心组（v1） |
| `/apis` | 所有非核心 APIGroup 列表 |
| `/apis/<group>` | 该组的 version 列表 |
| `/apis/<group>/<version>` | 该 version 的资源列表（名称、动词、kind） |
| `/openapi/v2`、`/openapi/v3` | OpenAPI 文档 |

### 1.2 可观测信号

- `kubectl api-resources`、`kubectl api-versions` 调 discovery。
- client-go 的 `DiscoveryClient`、RESTMapper 依赖 discovery。

---

## 2. 开发视角：discovery 三层 handler

### 2.1 顶层 `/apis`（`staging/src/k8s.io/apiserver/pkg/endpoints/discovery/root.go` · `NewRootAPIsHandler` `+0`）

`staging/src/k8s.io/apiserver/pkg/endpoints/discovery/root.go` · `rootAPIsHandler.ServeHTTP` `+0` 返回 `metav1.APIGroupList`（所有非核心 group）：
```text
ServeHTTP                                            rootAPIsHandler.ServeHTTP+0
├── groupList = APIGroupList{Groups: groupsLocked(ctx, req)}
└── WriteObjectNegotiated(serializer, ..., &groupList)   序列化返回
```

### 2.2 组级 `/apis/<group>`（`staging/src/k8s.io/apiserver/pkg/endpoints/discovery/group.go` · `NewAPIGroupHandler` `+0`）

`staging/src/k8s.io/apiserver/pkg/endpoints/discovery/group.go` · `APIGroupHandler.ServeHTTP` `+0` 返回该组的 version 列表（`APIGroup`）。

### 2.3 版本级 `/apis/<group>/<version>`（`staging/src/k8s.io/apiserver/pkg/endpoints/discovery/version.go` · `NewAPIVersionHandler` `+0`）

`staging/src/k8s.io/apiserver/pkg/endpoints/discovery/version.go` · `APIVersionHandler.ServeHTTP` `+0` 返回该 version 的资源列表（`APIResourceList`：每个资源的 name、singularName、namespaced、kind、verbs）。

**resource 列表来源：** `APIResourceLister`（由 APIInstaller 注册资源时填充，见 [api-server](api-server.md) §2.2）。

### 2.4 aggregated discovery（`staging/src/k8s.io/apiserver/pkg/endpoints/discovery/aggregated/handler.go` · `NewResourceManager` `+0`）

`staging/src/k8s.io/apiserver/pkg/endpoints/discovery/aggregated/handler.go` · `resourceDiscoveryManager.serveHTTP` `+0`：把所有 group/version 的资源列表**聚合为一次请求**返回（`/apis` 带 Accept: `application/json;g=apidiscovery.k8s.io;v=v2`）——减少客户端逐组请求的往返。支持 ETag 缓存（`ServeHTTPWithETag` 包裹，`aggregated/etag.go`）。

---

## 3. 开发视角：OpenAPI 生成

### 3.1 OpenAPI v2（`staging/src/k8s.io/apiserver/pkg/server/config.go` · `DefaultOpenAPIConfig` `+0`）

`staging/src/k8s.io/apiserver/pkg/server/config.go` · `DefaultOpenAPIConfig(getDefinitions, defNamer)`：构造 OpenAPI v2（Swagger）配置。`getDefinitions` 从各 API 类型的 `zz_generated.openapi.go` 取 schema 定义，`defNamer` 生成 schema 名。

### 3.2 OpenAPI v3（`staging/src/k8s.io/apiserver/pkg/server/config.go` · `DefaultOpenAPIV3Config` `+0`）

`staging/src/k8s.io/apiserver/pkg/server/config.go` · `DefaultOpenAPIV3Config`：构造 OpenAPI v3 配置，写入 `Config` 结构体的 `OpenAPIV3Config` 字段（`staging/src/k8s.io/apiserver/pkg/server/config.go` · `Field:Config.OpenAPIV3Config`）。v3 按 group/version 分文件（`/openapi/v3/apis/<group>/<version>`），比 v2 更精确。

### 3.3 CRD 的 OpenAPI（apiextensions）

apiextensions-apiserver 有独立的 OpenAPI 控制器（`pkg/controller/openapi/controller.go`、`openapiv3/controller.go`）：CRD 的 schema 转成 OpenAPI 并发布，使 CR 也出现在 `/openapi/v3`。

---

## 4. 全链路时序（kubectl api-resources）

```text
kubectl api-resources
└── GET /apis（Accept: apidiscovery v2）→ aggregated resourceDiscoveryManager
     │   `staging/src/k8s.io/apiserver/pkg/endpoints/discovery/aggregated/handler.go` · `resourceDiscoveryManager.serveHTTP` `+0`
     └── 聚合所有 group/version 的 APIResourceList → 一次返回
          └── kubectl 解析资源列表（name、verbs、kind、namespaced）
（client-go RESTMapper 也用 discovery 构造 GVK→resource 映射）
```

---

## 5. 关键保证汇总

| 保证 | 锚点 | 为什么必须保持 |
|---|---|---|
| 层级化 discovery | root→group→version 三层 handler（`discovery/root.go` / `group.go` / `version.go`） | 客户端按层级发现 API |
| 聚合 discovery | `staging/src/k8s.io/apiserver/pkg/endpoints/discovery/aggregated/handler.go` · `resourceDiscoveryManager.serveHTTP` `+0` | 减少客户端往返 |
| OpenAPI 双版本 | `staging/src/k8s.io/apiserver/pkg/server/config.go` · `DefaultOpenAPIConfig` `+0` / `DefaultOpenAPIV3Config` `+0` | v2 兼容 + v3 精确 |
| CRD 动态并入 | apiextensions openapi controller | CR 也出现在 discovery/OpenAPI |

---

## 6. 验证与边界

### 6.1 代码回核

本专题所有「符号+偏移」均在基准 `b58559745824becd5d88c9aeda9a45c8e4b9d674` 上用 MCP `codegraph_explore` 回核：
- discovery 顶层 `/apis`：`staging/src/k8s.io/apiserver/pkg/endpoints/discovery/root.go` · `NewRootAPIsHandler` `+0`；`rootAPIsHandler.ServeHTTP` `+0`（返回 `APIGroupList`）
- discovery 组级：`staging/src/k8s.io/apiserver/pkg/endpoints/discovery/group.go` · `NewAPIGroupHandler` `+0`；`APIGroupHandler.ServeHTTP` `+0`（返回 `APIGroup`）
- discovery 版本级：`staging/src/k8s.io/apiserver/pkg/endpoints/discovery/version.go` · `NewAPIVersionHandler` `+0`；`APIVersionHandler.ServeHTTP` `+0`（返回 `APIResourceList`）
- aggregated discovery：`staging/src/k8s.io/apiserver/pkg/endpoints/discovery/aggregated/handler.go` · `NewResourceManager` `+0`；`resourceDiscoveryManager.serveHTTP` `+0`
- OpenAPI v2/v3：`staging/src/k8s.io/apiserver/pkg/server/config.go` · `DefaultOpenAPIConfig` `+0` / `DefaultOpenAPIV3Config` `+0`；`Field:Config.OpenAPIV3Config`
- storageversionhash：`staging/src/k8s.io/apiserver/pkg/endpoints/discovery/storageversionhash.go` · `StorageVersionHash` `+0`

### 6.2 生产实测

**未实测** `[待运行验证]`。discovery 实际返回内容、aggregated discovery 聚合行为、OpenAPI 生成细节均为代码推断，未在真实集群 `curl /apis`/`/openapi/v3` 验证。

### 6.3 已知缺口

| 缺口 | 性质 | 说明 |
|---|---|---|
| aggregated discovery ETag 缓存 | **已补**（§6.4） | cache.Load 未命中才重算；ETag 只对 JSON 做 SHA（不同 Accept 同 etag），靠 Vary: Accept 防串缓存；出错 etag 置空串降级 |
| OpenAPI schema 合并 | **已补**（见 OpenAPI 合并节） | MergeSpecs 内置优先、CRD 间不查冲突（naming controller 保证）、只深拷贝 Paths/Definitions/Parameters |
| storageversionhash | **已补**（§6.5） | sha256(group/version/kind) 取前 8 字节 base64；碰撞估算 2.7e-12；代码标注非稳定契约 |
| CRD OpenAPI 发布 | **已补**（同节） | sync 以 Established 为门槛；specCache.update 含 ETag 去重；regenerationCounter 分 add/update/remove |

### 6.4 aggregated discovery 的 ETag 缓存（补缺口）

聚合发现文档（`/apis` 一次性返回所有 group）用 **ETag + 缓存**避免每次重算（`pkg/endpoints/discovery/aggregated/handler.go`）：

```text
getAggregatedGroupsLocked()
├── cache.Load() 命中 → 直接返回 cachedGroupList（不重算）
└── 未命中：
     ├── response = calculateAPIGroupsLocked()    现算 APIGroupDiscoveryList
     ├── etag = calculateETag(response)           出错则 etag=""（降级，不阻塞）
     ├── cached = {cachedResponse, cachedResponseETag}
     └── cache.Store(cached)
```

**ETag 的两个必保持语义（`type cachedGroupList` 注释）：**
1. **ETag 只对 JSON 对象做 SHA 哈希**——同一 discovery 文档用不同 `Accept` 编码（protobuf/json）会得到**相同的 etag**。
2. **这不会导致串缓存**，因为 `Accept` 在 `Vary` 响应头里。按 RFC7231，客户端只能缓存「响应-etag 对当 Vary 头匹配」——所以 protobuf/json 尽管同 etag，不会被当成同一份响应缓存。
- **降级行为**：`calculateETag` 出错时 etag 置空串，缓存照建、只是客户端拿不到协商用的 etag。

### 6.5 storageversionhash 的计算（补缺口）

每个 APIResource 的 `storageVersionHash` 字段由 `StorageVersionHash+0`（`pkg/endpoints/discovery/storageversionhash.go`）算：

```text
StorageVersionHash(group, version, kind)
├── gvk = group + "/" + version + "/" + kind
├── bytes = sha256.Sum256([]byte(gvk))
└── return base64.StdEncoding.EncodeToString(bytes[:8])   ← 只取前 8 字节
```

- **输入只有 `<group>/<version>/<kind>` 三元组**——不含字段/spec，所以同一 GVK 的 hash 稳定（跨重启、跨版本不变，除非 GVK 改名）。
- **只取 sha256 前 8 字节再 base64**——注释给生日问题估算：`P(N,X) ≈ 1-e^(-(N²)/2^(8X+1))`，N=10000 kind、X=8 字节时碰撞 ≈ `2.7e-12`，够低。
- **用途**：客户端（HPA、webhook 等）判断两个 APIResource 是否同一存储对象类型，不必依赖可变的 group/version 字符串。
- **WARNING（代码注释原文）**：`this function is subject to change. Clients shouldn't depend on this function.`——内部辅助，非稳定契约。

#### 6.6 OpenAPI schema 合并（`apiextensions/.../builder/merge.go`，补缺口）

CRD 的 OpenAPI spec 要和内置 API 的 spec 合并成一个对外文档。`MergeSpecs+0`：

```text
MergeSpecs(staticSpec, crdSpecs...) → *spec.Swagger
├── 浅拷贝 staticSpec，但 Paths/Definitions/Parameters 深拷贝（这三个要改）
├── crdSpec = &Swagger{}
│     └── for s in crdSpecs: mergeSpec(crdSpec, s)   先把所有 CRD 合成一个
│           ↑ 注释：不检查冲突，因为 naming controller 已保证用户 CRD 间不冲突
└── aggregator.MergeSpecsIgnorePathConflictRenamingDefinitionsAndParameters(static, crdSpec)
      ↑ 注释：static spec 优先级最高，防止用户 CRD 覆盖内置 apiextensions API
```

**三个必保持的语义：**
1. **内置 API 优先**：合并时 static（内置 apiextensions）spec 冲突时胜出，用户 CRD 不能覆盖内置路径/定义。
2. **CRD 之间不查冲突**：`mergeSpec(crdSpec, s)` 无条件合并，因为 naming controller 已保证 CRD 间命名不撞。
3. **只深拷贝要改的三个字段**（Paths/Definitions/Parameters），其余浅拷贝共享——减少分配。
- v3 版本另有 `MergeSpecsV3+0` / `mergeSpecV3+0`，结构对偶。

#### 6.7 CRD OpenAPI 发布循环（`apiextensions/.../openapi/controller.go`，补缺口）

CRD 的 OpenAPI spec 由一个独立 controller 维护并发布到 OpenAPIService：

```text
Controller.sync(name)                                controller.go:204
├── crd = crdLister.Get(name)
├── NotFound 或 !IsCRDConditionTrue(crd, Established)：
│     ├── specsByName 里没有 → return nil（无事可做）
│     └── 否则 delete(specsByName, name) + updateSpecLocked()   ← CRD 被删/未 established，摘掉其 spec
├── specsByName 已有该 CRD → s.update(crd)
│     ↑ specCache.update 含 ETag：spec 没变（同 ETag）→ noop
└── 否则 specsByName[crd.Name] = createSpecCache(crd) + updateSpecLocked()
      regenerationCounter{reason: add/update/remove}   ← 记录增/改/删三类原因
```

- **发布门槛是 `Established` 条件**：CRD 没到 established（见 [CRD建立与懒分发](CRD建立与懒分发.md) §4 establish 控制器）就不发布其 OpenAPI——与 CR storage 的懒安装门槛一致。
- **ETag 去重**：`specCache.update` 算 ETag，同 ETag 的更新是 noop，避免无谓重生成。
- **增删改三分类指标**：`regenerationCounter` 按 `add`/`update`/`remove` 分档，可观测 CRD OpenAPI 重生成频率。

### 6.8 修改联动


- 改 discovery 层级 → `rootAPIsHandler`/`APIGroupHandler`/`APIVersionHandler`，同步本文 §2。
- 改聚合 discovery → `resourceDiscoveryManager`，同步 §2.4。
- 改 OpenAPI → `DefaultOpenAPIConfig`/`DefaultOpenAPIV3Config`，同步 §3。

**关联文档：** [05-apiserver启动与路由](../sourceReader/05-apiserver启动与路由.md)（路由）、[api-server](api-server.md) §2.3（discovery 浓缩）、[17-CRD扩展与聚合层](../sourceReader/17-CRD扩展与聚合层.md)（CRD discovery）。

[总目录](../sourceReader/README.md)
