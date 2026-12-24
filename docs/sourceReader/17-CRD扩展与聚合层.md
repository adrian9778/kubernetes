[上一篇](16-kube-proxy网络代理.md) · [总目录](README.md)

# CRD 扩展与聚合层
> **层级**：第四层——函数级源码解析。
> **范围**：CRD（apiextensions-apiserver）的动态注册与懒分发；kube-aggregator 的 APIService 注册与后端代理。
> **代码基准**：`4df86306ddd3eec19d82d8a2fbf6e36d95a17f41`（2026-12-24），Go 1.27.5。（2026-12-24 刷新：全库 2755 锚点在 HEAD `4df86306ddd3eec19d82d8a2fbf6e36d95a17f41` 复核，✗0/?0；旧基准 `b58559745824becd5d88c9aeda9a45c8e4b9d674` 2026-12-15）
> **记法**：源码锚点一律「符号+偏移」，函数定义行 = +0；行号随基准变化时只改偏移。

## 第一部分：生产视角（对外行为与可见结果）

### 1. CRD：用户眼中的效果
- 用户创建 `CustomResourceDefinition` 后，`/apis/<group>/<version>/<resource>` 即出现一组可增删改查的 REST 端点，行为与内置资源一致（同样走 generic Store、支持 list/watch/status/scale 子资源、结构化 schema 校验与默认值注入）。
- CR 请求**不**经 go-restful 路由：`crdHandler` 注册在 NonGoRestfulMux 的 `/apis` 与 `/apis/` 前缀（`c.New+80` ～ +81），请求到达时才按 CRD 构造 serving info，即「懒安装」。
- 对用户透明：CRD 更新（spec 或 acceptedNames 变化）后，旧版本存储缓存先失效，下次请求自动重建；CRD 删除后，对应存储随 tearDown 释放。
- 边界行为：请求的 scope 与 CRD 不符、版本未 served、NamespaceAccepted/Established 条件不满足时，请求落到 delegate（404 语义）；`crdLister.Get` 未命中同样委托 delegate。

### 2. 聚合层：用户眼中的效果
- 用户创建 `APIService` 对象后，kube-aggregator 在 NonGoRestfulMux 上注册 `/apis/<group>/<version>`（legacy `v1.` 特例为 `/api`），把该 group/version 的请求**反向代理**到用户注册的 Service 指向的自定义 API server。
- `APIService.spec.service == nil` 时视为 `local`，请求转给 delegateHandler（指向本 apiserver 的内置处理）。
- 后端不可达（`serviceAvailable=false`）返回 503；后端地址由 `ServiceResolver` 从 Service/EndpointSlice 解析（ClusterIP 或 Loopback 三种实现）。
- 代理支持 WebSocket/SPDY 升级与流式响应，凭据透传（认证头 + 客户端证书）。

## 第二部分：开发视角——CRD

### 3. 模块级
| 项 | 内容 |
|---|---|
| 模块 | `[staging] k8s.io/apiextensions-apiserver` |
| 装配 | `pkg/apiserver/apiserver.go`（CustomResourceDefinitions、completedConfig.New） |
| 动态处理 | `pkg/apiserver/customresource_handler.go`（crdHandler，懒安装与请求分发；本分支无 `CustomResourceHandler` 接口，全仓 grep 无） |
| 存储（CRD 对象自身） | `pkg/registry/customresourcedefinition/` |
| 存储（CR 实例 + strategy） | `staging/src/k8s.io/apiextensions-apiserver/pkg/registry/customresource/` |
| 关键机制 | CR 实例**不**经 go-restful 路由；crdHandler 注册在 NonGoRestfulMux 的 `/apis` 前缀，请求时才按 CRD 构造 serving info |

### 4. 类型级
| 类型 | 文件 | 职责 |
|---|---|---|
| `CustomResourceDefinitions` | `[staging] k8s.io/apiextensions-apiserver/pkg/apiserver/apiserver.go CustomResourceDefinitions+0` | 内嵌 GenericAPIServer 与 Informers；CRD server 主体 |
| `Config/CompletedConfig` | 同上 `Config+0` / `CompletedConfig+0` | 装配配置 |
| `crdHandler` | `staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/customresource_handler.go#crdHandler+0`（定义行 :92） | 持有 `customStorage atomic.Value`（crdStorageMap）、crdLister、restOptionsGetter、admission、converterFactory |
| `crdInfo` | `pkg/apiserver/customresource_handler.go crdInfo+0` | 单个 CRD 的运行态：spec、acceptedNames、`storages map[string]customresource.CustomResourceStorage`、requestScopes/scaleRequestScopes/statusRequestScopes、storageVersion、deprecated、warnings、waitGroup |
| `crdStorageMap` | `pkg/apiserver/customresource_handler.go crdStorageMap+0` | `map[types.UID]*crdInfo` |
| `CustomResourceStorage` | `pkg/registry/customresource/etcd.go CustomResourceStorage+0` | 一个版本的 CR 存储集合：CustomResource/Status/Scale 三个 REST |
| `REST`（customresource） | `pkg/registry/customresource/etcd.go REST+0` | 内嵌 genericregistry.Store，CR 实例的实际存储 |

### 5. 装配函数级

#### 函数：completedConfig.New
**源码：** `staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/apiserver.go#(*completedConfig).New+0`（定义行 :128）
**执行流程：**
1. `staging/src/k8s.io/apiextensions-apiserver/pkg/registry/customresourcedefinition/etcd.go#NewREST+0`（定义行 :44，`(*completedConfig).New+23` 处调用）+ NewStatusREST 放入 storage map
2. `staging/src/k8s.io/apiserver/pkg/server/genericapiserver.go#(*GenericAPIServer).InstallAPIGroup+0`（定义行 :989）注册 `customresourcedefinitions` 资源本身（`staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/apiserver.go#(*completedConfig).New+34`，=第 162 行）
3. `staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/customresource_handler.go#NewCustomResourceDefinitionHandler+0`（定义行 :170，`(*completedConfig).New+60` 处调用）并注册到 NonGoRestfulMux 的 `/apis`、`/apis/`（`#(*completedConfig).New+80` ～ `+81`，=第 208 ～ 209 行）
4. `staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/customresource_discovery_controller.go#NewDiscoveryController+0`（定义行 :61，`(*completedConfig).New+88` 处调用）

### 6. 动态安装与请求分发函数级

#### 函数：NewCustomResourceDefinitionHandler
**源码：** `staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/customresource_handler.go#NewCustomResourceDefinitionHandler+0`（定义行 :170）
**注册：** `#NewCustomResourceDefinitionHandler+32`（=第 202 行）`crdInformer.AddEventHandler` → `#(*crdHandler).createCustomResourceDefinition+0`（定义行 :460）/ `#(*crdHandler).updateCustomResourceDefinition+0`（定义行 :479）/ removeDeadStorage；spec 或 acceptedNames 变化时 `#(*crdHandler).removeStorage_locked+0`（定义行 :520，tearDown 定义行 :566）使对应 crdInfo 缓存失效。

#### 函数：(*crdHandler).ServeHTTP
**源码：** `staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/customresource_handler.go#(*crdHandler).ServeHTTP+0`（定义行 :229）
**职责：** 全部 CR 实例请求的统一入口。
**执行流程：**
```text
ServeHTTP (+0)
├── 1. RequestInfoFrom 取请求信息；非资源请求走 /apis/<group>[/<version>] discovery 或 delegate（+2 ～ +25）
├── 2. crdLister.Get(resource+"."+group) 找 CRD（+29）
├── 3. scope/版本/条件校验：不符或未就绪 → delegate（+45 ～ +69）
├── 4. getOrCreateServingInfoFor(crd.UID, crd.Name)（+72）：
│      ├─ crdStorageMap 命中 → 直接返回
│      └─ 未命中：建 crdInfo，每版本调 customresource.NewStorage，
│         注入 structural schema、converter、scope、协商序列化，写回 atomic map
├── 5. 警告与 verb 准备（+90 ～ +107）
├── 6. GetSubresourcesForVersion 取子资源定义（+109）
└── 7. 子资源分派 switch（+118）：
       ├─ serveStatus（+120）
       ├─ serveScale（+122）
       ├─ serveResource（+124）
       └─ default → 404 MethodNotSupported
```
**懒安装语义：** CRD 对象存在后，第一次 CR 请求才触发版本存储构造；CRD 更新则先失效缓存，下次请求重建。

#### 函数：(*crdHandler).serveResource
**源码：** `staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/customresource_handler.go#(*crdHandler).serveResource+0`（定义行 :369）
**流程：** 取 `requestScopes[version]` 与 `storages[version].CustomResource`，按 verb 分派：get（+5）、list（+7）、watch（+10）、create（+13，HA 下 Established 后 2s 内创建会 sleep 2s）、update（+27）、patch（+29）、delete、deletecollection。

#### 函数：(*crdHandler).serveStatus / serveScale
**源码：** :419 / :439
**流程：** 分别取 `statusRequestScopes`/`scaleRequestScopes` 与 `Status`/`Scale` 存储，按 get/update/patch 分派。

#### 函数：(*crdHandler).getOrCreateServingInfoFor
**源码：** `staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/customresource_handler.go#(*crdHandler).getOrCreateServingInfoFor+0`（定义行 :617）
**流程：** `customStorage.Load`（+1）命中即返回；未命中加锁（+6），锁内重新 `crdLister.Get`（+13）双检，再按版本构造 structural schema（PruneDefaults 注入默认值）、`customresource.NewStorage`、converter、scope 并写回 atomic map。

#### CR 创建请求流解剖（第二层补充视角）

CR（Custom Resource）实例的创建与内置资源走**不同的路由机制**：CR 不经 go-restful，而是 crdHandler 注册在 NonGoRestfulMux 的 `/apis` 前缀。本节走一个 `POST /apis/example.com/v1/namespaces/default/widgets` 请求，看它如何被 crdHandler 处理。

**第一步：crdHandler.ServeHTTP 入口分流（`customresource_handler.go r.ServeHTTP+0`，:229）**
```text
ServeHTTP (+0)
├── RequestInfoFrom(ctx) 无 → InternalError
├── !IsResourceRequest（discovery 路径）
│    ├── pathParts == 3 → versionDiscoveryHandler
│    ├── pathParts == 2 → groupDiscoveryHandler
│    └── 否则 → delegate.ServeHTTP（交给 kubeAPIServer）
├── crdName = resource + "." + group（如 widgets.example.com）
├── crdLister.Get(crdName) NotFound → delegate.ServeHTTP（非 CRD）
└── 命中 CRD → getOrCreateServingInfoFor(crd.UID, crd.Name)
```

**第二步：getOrCreateServingInfoFor 懒构造存储（`staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/customresource_handler.go#(*crdHandler).getOrCreateServingInfoFor+0`，定义行 :617）**
1. `customStorage.Load()`（atomic.Value）命中即返回（快路径）。
2. 未命中加锁，锁内**重新** `crdLister.Get` 双检（防与 updateCustomResourceDefinition 竞争）。
3. 按版本遍历 `crd.Spec.Versions`，`GetSchemaForVersion` 取 schema → `structuralschema.NewStructural` 构造结构化 schema → `PruneDefaults` 注入默认值。
4. `customresource.NewStorage` 构造该版本的 storage，建 converter、requestScope，写回 atomic map。

**懒构造语义：** CRD 对象存在后，**第一次 CR 请求**才触发版本存储构造；CRD 更新则先失效缓存，下次请求重建。

**第三步：serveResource 按 verb 分派（`staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/customresource_handler.go#(*crdHandler).serveResource+0`，定义行 :369）**
```text
serveResource（`staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/customresource_handler.go#(*crdHandler).serveResource+0`，定义行 :369）
├── 取 requestScopes[version] 与 storages[version].CustomResource
└── switch requestInfo.Verb:
     ├── get       → handlers.GetResource(storage, requestScope)
     ├── list      → handlers.ListResource(storage, storage, requestScope, forceWatch, minRequestTimeout)
     ├── watch     → handlers.ListResource(...)（同 list，forceWatch=true）
     ├── create    → handlers.CreateResource(storage, requestScope, a)
     │                （HA 下 Established 后 2s 内创建会 sleep 2s，等 CRD 传播）
     ├── update    → handlers.UpdateResource(storage, requestScope, admission)
     ├── patch     → handlers.PatchResource(storage, requestScope, a, supportedTypes)
     ├── delete    → handlers.DeleteResource(storage, allowsOptions, requestScope, admission)
     └── deletecollection → handlers.DeleteCollection(...)
```

**第四步：CR 创建落到 etcd**
- `handlers.CreateResource` → `customresource` 的 `REST.Create`（内嵌 `genericregistry.Store`）→ 与内置资源同一存储框架 → etcd。
- CR 实例的 key 形如 `/registry/example.com/widgets/default/<name>`，与内置资源同一 etcd。

#### CR 创建 vs 内置资源创建对照

| 维度 | 内置资源（如 Pod） | CR 实例（如 Widget） |
|---|---|---|
| 路由 | go-restful（installer.go 注册） | crdHandler（NonGoRestfulMux `/apis` 前缀） |
| 存储构造 | 启动时静态注册 | 首次请求懒构造（getOrCreateServingInfoFor） |
| schema 校验 | 各资源的 strategy.Validate | structural schema（CRD spec.versions[].schema） |
| 存储 | generic Store | 同 generic Store（customresource.REST 内嵌） |
| HA 创建保护 | 无 | Established 后 2s 内 sleep 2s |

**设计要点（源码可证）：**
1. **懒构造存储**：CRD 存储不启动时预建，而是首次请求时按需构造（getOrCreateServingInfoFor 双检），避免为未使用的 CRD 浪费资源。
2. **HA 建立保护**：create verb 在 CRD `Established` 后 2s 内会 sleep 2s（serveResource +13 ～ +19），等 CRD 传播到所有 apiserver 实例，避免部分实例还没准备好。
3. **与内置资源同一存储框架**：CR 实例复用 `genericregistry.Store`，使 CR 享有与内置资源相同的 watch、分页、校验能力。
4. **NotFound 回落 delegate**：crdLister 查不到 CRD 时交给 delegate（kubeAPIServer），使非 CRD 的 `/apis` 请求能继续走内置路由。

### 7. CR 实例存储
| 函数/类型 | 文件 | 职责 |
|---|---|---|
| `NewStorage` | `staging/src/k8s.io/apiextensions-apiserver/pkg/registry/customresource/etcd.go#NewStorage+0`（定义行 :45） | 构造一个版本的 CustomResourceStorage（本分支无 `NewResourceHandler`，全仓 grep 无） |
| `customResourceStrategy` | `staging/src/k8s.io/apiextensions-apiserver/pkg/registry/customresource/strategy.go#customResourceStrategy+0`（定义行 :54） | CR 的默认化与声明式校验（含 structural schema、CEL 校验） |
| `REST` | etcd.go `REST+0`（:105） | 复用 generic Store，CR 的增删改查行为与内置资源一致 |
| `StatusREST/ScaleREST` | `pkg/registry/customresource/etcd.go StatusREST+0` / `ScaleREST+0` | 子资源 |
| `(*builder).buildRoute` | `staging/src/k8s.io/apiextensions-apiserver/pkg/controller/openapi/builder/builder.go#(*builder).buildRoute+0`（定义行 :323） | 按 `root` 模板拼 restful 路由 |
| `BuildOpenAPIV2/V3` | `staging/src/k8s.io/apiextensions-apiserver/pkg/controller/openapi/builder/builder.go#BuildOpenAPIV2+0`（:212）/ `BuildOpenAPIV3+0`（:202） | 从 CRD schema 生成 OpenAPI 文档 |

**CRD 的 OpenAPI 路由必须模板化（否则进程级内存泄漏）：**

CRD 的 OpenAPI 定义里带 `x-kubernetes-group-version-kind` 路由信息，而 **go-restful 会把每条 route path 编译出的正则常驻进程生命周期**。若每个 CRD 都按自己的 `group/version/plural` 拼一条唯一路径，注册过的 CRD 越多，常驻正则越多，**且 CRD 删除后也不会回收**——典型的「CRD 数量 = 内存增长」泄漏。

`staging/src/k8s.io/apiextensions-apiserver/pkg/controller/openapi/builder/builder.go#(*builder).buildRoute+0`（定义行 :323）的对策是把 root 固定成模板 `"/apis/{group}/{version}/{plural}"`（namespaced 时再拼成 `"/apis/{group}/{version}/namespaces/{namespace}/{plural}"`），**所有 CRD 共享同一组模板串**，具体 CRD 的 gv/plural 由 `routeContainer`（`staging/src/k8s.io/apiextensions-apiserver/pkg/controller/openapi/builder/builder.go#routeContainer+0`，定义行 :256）在渲染期回填。于是无论注册多少个 CRD，go-restful 侧编译出的正则数量都是**常量**。

> 三个调用方都走同一套模板：`staging/src/k8s.io/apiextensions-apiserver/pkg/controller/openapi/controller.go`（v2，:92）、`staging/src/k8s.io/apiextensions-apiserver/pkg/controller/openapiv3/controller.go`（v3，:236）、`staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/customresource_handler.go`（v3，:1506）。

## 第三部分：开发视角——聚合层

### 8. 模块级
| 项 | 内容 |
|---|---|
| 模块 | `[staging] k8s.io/kube-aggregator` |
| 装配 | `pkg/apiserver/apiserver.go`（APIAggregator） |
| 控制器 | `pkg/apiserver/apiservice_controller.go`（APIService 增删同步） |
| 代理 | `pkg/apiserver/handler_proxy.go`（把请求转发给后端 Service） |
| registry | `staging/src/k8s.io/kube-aggregator/pkg/registry/apiservice/`（实际路径；`apiregistration/apiservice` 全仓无） |

### 9. 类型级
| 类型 | 文件 | 职责 |
|---|---|---|
| `APIAggregator` | `staging/src/k8s.io/kube-aggregator/pkg/apiserver/apiserver.go#APIAggregator+0`（定义行 :148） | 内嵌 GenericAPIServer、delegateHandler、`proxyHandlers map[string]*proxyHandler`、handledGroupVersions、lister、serviceResolver、proxyTransportDial |
| `APIServiceRegistrationController` | `staging/src/k8s.io/kube-aggregator/pkg/apiserver/apiservice_controller.go#APIServiceRegistrationController+0`（定义行 :45） | watch APIService，调 APIHandlerManager（Add/RemoveAPIService） |
| `proxyHandler` | `staging/src/k8s.io/kube-aggregator/pkg/apiserver/handler_proxy.go#proxyHandler+0`（定义行 :51） | 单个 group/version 的代理：localDelegate、proxyTransportDial、handlingInfo atomic |
| `proxyHandlingInfo` | :71 | local 标记、TLS 配置、proxyRoundTripper、后端 service/namespace/port、serviceAvailable |
| `ServiceResolver` | `staging/src/k8s.io/kube-aggregator/pkg/apiserver/resolvers.go#ServiceResolver+0`（定义行 :27） | 解析后端 Service 的 endpoint（EndpointSlice/ClusterIP/Loopback 三种实现） |

### 10. 装配函数级

#### 函数：completedConfig.NewWithDelegate
**源码：** `staging/src/k8s.io/kube-aggregator/pkg/apiserver/apiserver.go#(*completedConfig).NewWithDelegate+0`（定义行 :212）
**执行流程：**
1. `staging/src/k8s.io/kube-aggregator/pkg/registry/apiservice/rest/storage_apiservice.go#NewRESTStorage+0`（定义行 :33，`#(*completedConfig).NewWithDelegate+54` 处调用）+ `staging/src/k8s.io/apiserver/pkg/server/genericapiserver.go#(*GenericAPIServer).InstallAPIGroup+0`（定义行 :989，调用点 `+55`）
2. `staging/src/k8s.io/kube-aggregator/pkg/apiserver/apiservice_controller.go#NewAPIServiceRegistrationController+0`（定义行 :60，`#(*completedConfig).NewWithDelegate+91` 处调用）
3. 装配 proxyTransportDial（egress dialer 或 ExtraConfig，:244/:247）

#### 函数：NewAPIServiceRegistrationController
**源码：** `staging/src/k8s.io/kube-aggregator/pkg/apiserver/apiservice_controller.go#NewAPIServiceRegistrationController+0`（定义行 :60）
**sync（`c.sync+0`）：** NotFound → RemoveAPIService；存在 → AddAPIService；标准 workqueue worker 模式（Run `c.Run+0`，单 worker 见 Run 体内 `go wait.Until(c.runWorker, …)`）。

### 11. 注册与代理函数级

#### 函数：(*APIAggregator).AddAPIService
**源码：** `staging/src/k8s.io/kube-aggregator/pkg/apiserver/apiserver.go#(*APIAggregator).AddAPIService+0`（定义行 :530）
**执行流程：**
1. 已存在 → 对应 `staging/src/k8s.io/kube-aggregator/pkg/apiserver/handler_proxy.go#(*proxyHandler).updateAPIService+0`（定义行 :215，调用点 `#(*APIAggregator).AddAPIService+4`，=第 534 行）
2. 新建：proxyPath = `/apis/<group>/<version>`（legacy `v1.` 特例为 `/api`），构造 proxyHandler（`#(*APIAggregator).AddAPIService+27`，=第 557 行）
3. 注册到 NonGoRestfulMux（Handle + UnlistedHandlePrefix，`#(*APIAggregator).AddAPIService+47`/`+48`，=第 577/578 行）；记录 handledGroupVersions（`#(*APIAggregator).AddAPIService+78`，=第 608 行）

#### 函数：(*APIAggregator).RemoveAPIService
**源码：** `staging/src/k8s.io/kube-aggregator/pkg/apiserver/apiserver.go#(*APIAggregator).RemoveAPIService+0`（定义行 :614）
**动作：** NonGoRestfulMux.Unregister(proxyPath 及 /) + 删除 proxyHandlers 条目；group 下无剩余版本时注销 groupPath。

#### 函数：(*proxyHandler).ServeHTTP
**源码：** `staging/src/k8s.io/kube-aggregator/pkg/apiserver/handler_proxy.go#(*proxyHandler).ServeHTTP+0`（定义行 :107）
**执行流程：**
```text
ServeHTTP (+0)
├── 1. handlingInfo.Load（+1）；nil → localDelegate
├── 2. handlingInfo.local（+7）→ localDelegate（+3，nil 则 404）
├── 3. serviceAvailable=false（+16）→ 503 proxyError（+17）
├── 4. 校验 transportBuildingError、user（+21 ～ +29）
├── 5. serviceResolver.ResolveEndpoint(ns, name, port) 取后端地址（+35）
├── 6. 构造 https location + NewRequestForProxy（+40 ～ +46）
├── 7. NewAuthProxyRoundTripper（+61，认证头透传 + 客户端证书）
└── 8. NewUpgradeAwareHandler（+75，upgrade 走 SetAuthProxyHeaders 直连）
         .ServeHTTP（支持 WebSocket/SPDY 升级与流式响应）
```
`NewUpgradeAwareHandler` 定义于 `staging/src/k8s.io/apimachinery/pkg/util/proxy/upgradeaware.go#NewUpgradeAwareHandler+0`（定义行 :181）（`staging/src/k8s.io/kube-aggregator/pkg/apiserver/handler_proxy.go#(*proxyHandler).ServeHTTP+75` 处调用，第 25 行经 `k8s.io/apimachinery/pkg/util/proxy` 导入）。

#### ServeHTTP 五个早退守卫与升级分支深度拆解

`proxyHandler.ServeHTTP`（`handler_proxy.go r.ServeHTTP+0`，:107）是聚合层请求的必经点。它在真正转发前有 **5 个顺序早退守卫**，每个对应一种「无法代理」的形态：

| 序 | 守卫条件 | 动作 | 含义 |
|---|---|---|---|
| 1 | `handlingInfo.Load()` 返回 nil | `localDelegate.ServeHTTP` | APIService 尚未注册运行态 → 交给本地委托（内置 API 组） |
| 2 | `handlingInfo.local == true` | `localDelegate`（nil 则 404） | APIService 标记为本地（本 apiserver 自己提供）→ 本地处理 |
| 3 | `!handlingInfo.serviceAvailable` | 503 `proxyError("service unavailable")` | 后端 APIService 的 Available condition 为假 |
| 4 | `transportBuildingError != nil` | 500 `proxyError` | 构造到后端的 RoundTripper 失败（TLS 配置等） |
| 5 | `UserFrom(req.Context())` 不存在 | 500 `proxyError("missing user")` | 认证中间件未注入 user（不应发生） |

**转发构造（守卫全过之后）：**
1. **`serviceResolver.ResolveEndpoint(ns, name, port)`**（+35 附近）：把 APIService 指向的 Service 解析为具体后端地址 `rloc`；失败 → 503。这是聚合层「APIService → 后端 Service endpoint」的唯一寻址步骤。
2. **构造 `location`**（+42 ～ +47）：`scheme=https`、`Host=rloc.Host`、`Path=req.URL.Path`、`RawQuery=req.URL.Query().Encode()`——**保留原请求路径与 query，仅替换 host**。
3. `apiserverproxyutil.NewRequestForProxy(location, req)`（+49）造新请求，`defer cancelFn()`。
4. `proxyRoundTripper == nil` → 404（RoundTripper 未就绪）。
5. **认证身份透传**：`transport.NewAuthProxyRoundTripper(user.GetName(), userUID, user.GetGroups(), user.GetExtra(), proxyRoundTripper)`——把认证得到的 user 身份写成透传头，使后端聚合 apiserver 能识别原始用户。`RemoteRequestHeaderUID` feature 开启时额外带 `userUID`。
6. **非升级请求**包一层 `tracing.WrapperFor(tracerProvider)` 做链路追踪。

**升级（WebSocket/SPDY）分支（关键差异）：**
- `upgrade := httpstream.IsUpgradeRequest(req)` 判定是否升级请求。
- **升级请求不走 `proxyRoundTripper`**：`NewUpgradeAwareHandler` 的升级路径是**直连拨号**、绕过 RoundTripper，因此必须在构造请求时就用 `transport.SetAuthProxyHeaders(newReq, ...)` 把 user 身份头**预先**写入请求，而非依赖 RoundTripper 注入。
- 非升级请求则由 `proxyRoundTripper`（含 AuthProxy 头注入 + tracing）处理。
- `rejectForwardingRedirects` 开启时 `handler.RejectForwardingRedirects = true`，阻止后端返回的重定向被转发给客户端。
- `utilflowcontrol.RequestDelegated(req.Context())`：向 P&F 归还并发额度——请求已从聚合层委托给后端 apiserver，不再占用本层的并发配额。

**设计要点（源码可证）：**
1. **local 与 remote 统一入口**：同一个 `proxyHandler` 既处理「本地内置 API 组」（`localDelegate`）也处理「远端聚合 API」（反向代理），由 `handlingInfo.local` 区分，使 APIService 的注册/摘除对路由层透明。
2. **运行态原子保存、请求路径无锁**：`handlingInfo` 经 `atomic.Value` 保存（`proxyHandlingInfo`：local/serviceAvailable/transportBuildingError/proxyRoundTripper），`updateAPIService` 原子替换整个结构，ServeHTTP 只 `Load` 一次——避免读写锁开销。
3. **身份透传而非重新认证**：聚合层不重新认证，而是把 apiserver 认证出的 user 身份经 `NewAuthProxyRoundTripper`/`SetAuthProxyHeaders` 透传给后端，保持端到端身份一致。
4. **升级与非升级双路径**：WebSocket/SPDY 升级必须绕过 RoundTripper 直连，故身份头需提前写入请求；这是聚合层最易出错的分支。

#### 函数：(*proxyHandler).updateAPIService
**源码：** `staging/src/k8s.io/kube-aggregator/pkg/apiserver/handler_proxy.go#(*proxyHandler).updateAPIService+0`（定义行 :215）
**职责：** `remote.BuildTransportConfig`（`staging/src/k8s.io/kube-aggregator/pkg/controllers/status/remote/remote_available_controller.go#BuildTransportConfig+0`，定义行 :163，TLS ServerName `<svc>.<ns>.svc`，CA/Cert/Key，InsecureSkipTLSVerify）→ `transport.New(transportConfig)`（`#(*proxyHandler).updateAPIService+22`，=第 237 行）构造 RoundTripper，更新 handlingInfo（`+26`，=第 241 行）。

### 12. APIService registry
| 函数/文件 | 行 | 职责 |
|---|---|---|
| `NewREST/NewStatusREST` | `staging/src/k8s.io/kube-aggregator/pkg/registry/apiservice/etcd/etcd.go NewREST+0`（:42）/ `NewStatusREST+0`（:130） | APIService 对象存储 |
| `NewRESTStorage` | `staging/src/k8s.io/kube-aggregator/pkg/registry/apiservice/rest/storage_apiservice.go#NewRESTStorage+0`（定义行 :33） | APIGroupInfo 装配 |

## 第四部分：两种扩展机制对比

### 13. 机制对比
| 机制 | 对象 | 请求落点 | 后端 |
|---|---|---|---|
| CRD | CustomResourceDefinition | crdHandler 懒分发，与内置资源同一存储框架 | etcd（apiserver 自身） |
| Aggregation | APIService | proxyHandler 反向代理 | 用户注册的 Service（自定义 API server） |

## 第五部分：调用关系总览

### 14. 调用关系
```text
CRD：
APIServer 启动 → InstallAPIGroup(customresourcedefinitions)
NonGoRestfulMux:/apis → crdHandler.ServeHTTP
  ├── crdLister.Get → getOrCreateServingInfoFor → customresource.NewStorage
  │     └── (每版本注入 schema/converter/scope)
  └── serveResource/serveStatus/serveScale → handlers.* → generic Store → etcd

Aggregator：
APIService informer → RegistrationController.sync
  └── AddAPIService → NonGoRestfulMux 注册 proxyHandler
请求 → proxyHandler.ServeHTTP
  ├── local → delegateHandler
  └── remote → ResolveEndpoint → NewAuthProxyRoundTripper → UpgradeAwareHandler → 后端 Service
```

## 第六部分：设计意图与验证

### 15. 设计意图
- **懒安装的动机**：CRD 是运行时注册的资源，不能在启动时静态构造全部版本存储；只有第一次 CR 请求才按需建存储，避免 CRD 数量多时启动开销过大。`atomic.Value` 承载 `crdStorageMap` 保证读路径无锁，写路径在 `customStorageLock` 下双检，与 CRD 更新事件去重。
- **CR 与内置资源同构**：CR 复用 `genericregistry.Store` + `customResourceStrategy`，因此 get/list/watch/create/update/patch/delete 的行为、分页、watch 语义与内置资源一致，仅 schema/校验来源不同（CRD 的 structural schema + CEL）。
- **聚合层的设计**：`proxyHandler` 把「APIService 对象 → 后端 Service」的映射做成单 handler，`proxyHandlingInfo` 以 atomic 保存运行态（local/服务可用性/roundTripper），更新时原子替换，请求路径无锁。
- **验证**：基准已更新到 `b58559745824becd5d88c9aeda9a45c8e4b9d674`（2026-12-15）。以 MCP `codegraph_explore` 抽查懒分发与聚合代理四个焦点：`customresource_handler.go`（`crdHandler`/`NewCustomResourceDefinitionHandler`/`r.ServeHTTP`/`r.serveResource`/`r.serveStatus`/`r.serveScale`/`r.getOrCreateServingInfoFor`/`crdInfo`/`crdStorageMap` 定义行与本文偏移一致）、`handler_proxy.go`（`proxyHandler`+51、`proxyHandlingInfo`+71、`r.ServeHTTP` def 107 body→188、`r.updateAPIService` def 215 body→242，五个早退守卫顺序与升级分支不变）、`resolvers.go`（`ServiceResolver` 接口 + `aggregatorEndpointRouting`/`aggregatorClusterRouting`/`loopbackResolver` 三个 receiver 的 `r.ResolveEndpoint`，多 receiver 索引按变量名）、`establish/establishing_controller.go`（`EstablishingController`+42、`NewEstablishingController`+54，仅作 crdHandler 字段与装配入参）。聚合层与两处 registry 亦零结构漂移。本基准引用校验失效项（✗）为 0；`?` 均为 `apiserver.go`/`etcd.go`/`strategy.go` 同名文件或多文件同名符号的 AMBIGUOUS 假阳性（取证脚本已知，锚点以 codegraph 为准）。未确认项：无。

[上一篇](16-kube-proxy网络代理.md) · [总目录](README.md)
