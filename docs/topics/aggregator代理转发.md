[上一篇](../sourceReader/21-设备插件与网络边界.md) · [总目录](../sourceReader/README.md) · [返回专题索引](../sourceReader/README.md#专题topics)

# aggregator 代理转发

> **层级**：跨篇机制纵深专题——把 **kube-aggregator 的代理转发**讲透：`proxyHandler.ServeHTTP` 全流程（APIService 解析 → 早退守卫 → 后端 endpoint 解析 → 请求改写 → transport 构建 → UpgradeAware 转发 → 错误处理）。
>
> **代码基准**：`4df86306ddd3eec19d82d8a2fbf6e36d95a17f41`（2026-12-24），Go 1.27.5。所有「符号+偏移」均在该基准上复核。（2026-12-24 刷新：全库 2755 锚点在 HEAD `4df86306ddd3eec19d82d8a2fbf6e36d95a17f41` 复核，✗0/?0；旧基准 `b58559745824becd5d88c9aeda9a45c8e4b9d674` 2026-12-15）
>
> **锚点记法**：函数内偏移以函数声明行为 **+0**，如 `staging/src/k8s.io/kube-aggregator/pkg/apiserver/handler_proxy.go#(*proxyHandler).ServeHTTP+0`（定义行 :107）。
>
> **事实红线**：生产实测与代码推断分开标注；未实测项标 `[待运行验证]`。
>
> **与主线篇的关系**：[17-CRD扩展与聚合层](../sourceReader/17-CRD扩展与聚合层.md) 和 [api-server](api-server.md) §6 是浓缩版；本专题纵向展开代理转发的完整语义。

---

## 0. 结论速览

### 0.1 聚合代理解决什么问题

聚合 API（如 metrics-server、自定义 apiserver）的请求由 kube-aggregator **反向代理**到后端 Service。`proxyHandler` 是这条链路的必经点——它把 `/apis/<group>/<version>` 请求转发到注册的 APIService 后端。

### 0.2 关键结论

1. **5 个顺序早退守卫**：ServeHTTP 在真正转发前有 5 个检查，每个对应一种「无法代理」的形态。
2. **local vs 远程**：`handlingInfo.local=true`（APIService 无后端 Service）→ 委托 `localDelegate`（内置处理）；否则代理到远端。
3. **用户身份透传**：转发时用 `NewAuthProxyRoundTripper` 注入原始用户身份（impersonation headers）。
4. **支持 WebSocket/upgrade**：用 `NewUpgradeAwareHandler` 处理协议升级。
5. **transport 复用**：`proxyRoundTripper` 按 APIService 构建一次，复用（不随请求变）。

---

## 1. 生产视角：代理转发对外行为

### 1.1 可见结果

| 形态 | HTTP 状态 |
|---|---|
| APIService 未注册/无 handlingInfo | 委托 localDelegate（404 语义） |
| 后端 Service 不可用 | 503 Service Unavailable |
| transport 构建失败 | 500 |
| 缺用户身份 | 500 |
| 后端正常 | 转发后端响应 |

### 1.2 可观测信号

- `service unavailable` / `missing user` 等错误（proxyError）。
- 后端 Service 的 endpoint 解析失败日志。

---

## 2. 开发视角：`proxyHandler` 与 `proxyHandlingInfo`

### 2.1 `proxyHandler`（handler_proxy.go `proxyHandler+0`，:51）

持有 `localDelegate`（:53，本地 APIService 委托）、`handlingInfo`（atomic.Value，按 APIService 缓存）、`serviceResolver`、`proxyTransportDial` 等。

### 2.2 `staging/src/k8s.io/kube-aggregator/pkg/apiserver/handler_proxy.go#proxyHandlingInfo+0`（定义行 :71）——单个 APIService 的运行态

| 字段 | 作用 |
|---|---|
| `local` `staging/src/k8s.io/kube-aggregator/pkg/apiserver/handler_proxy.go#proxyHandlingInfo+2`（定义行 :71） | APIService 是否本地满足（无后端 Service） |
| `transportBuildingError` `staging/src/k8s.io/kube-aggregator/pkg/apiserver/handler_proxy.go#proxyHandlingInfo+10`（定义行 :71） | transport 构建错误 |
| `proxyRoundTripper` `staging/src/k8s.io/kube-aggregator/pkg/apiserver/handler_proxy.go#proxyHandlingInfo+12`（定义行 :71） | 可复用的 transport（不随请求变） |
| `serviceAvailable` `staging/src/k8s.io/kube-aggregator/pkg/apiserver/handler_proxy.go#proxyHandlingInfo+18`（定义行 :71） | APIService 后端是否可用 |
| `serviceNamespace/Name/Port` | 后端 Service 定位 |

### 2.3 transport 构建（`BuildTransportConfig`）

`updateAPIService+0`（:215）在 APIService 变更时重建 handlingInfo：`BuildTransportConfig+0`（remote_available_controller.go :163）构造 TLS 配置（ServerName `<svc>.<ns>.svc`、CA/Cert/Key、InsecureSkipTLSVerify），`transport.New` 生成 `proxyRoundTripper`。

---

## 3. 开发视角：`ServeHTTP` 五个早退守卫

### 3.1 `proxyHandler.ServeHTTP`（handler_proxy.go `r.ServeHTTP+0`，:107）

```text
ServeHTTP(w, req)                                          r.ServeHTTP+0
├── 守卫 1：handlingInfo.Load() == nil → localDelegate      （APIService 未加载）
├── 守卫 2：handlingInfo.local → localDelegate              （本地 APIService）
├── 守卫 3：!serviceAvailable → proxyError 503              （后端不可用）
├── 守卫 4：transportBuildingError != nil → proxyError 500  （transport 构建失败）
├── 守卫 5：缺用户身份 → proxyError 500                     （无法透传身份）
├── 解析后端 endpoint：
│     ResolveEndpoint(serviceNamespace, serviceName, servicePort)  → rloc
│     失败 → proxyError 503
├── 构造 location（https + rloc.Host + 原 Path/RawQuery）
├── NewRequestForProxy(location, req)                       改写请求
├── proxyRoundTripper 包装：
│     ├── NewAuthProxyRoundTripper(user, groups, extra)     注入原始用户身份
│     └── tracingWrapper（非 upgrade 时）
└── NewUpgradeAwareHandler(location, proxyRoundTripper, ...) 转发（支持 upgrade）
```

### 3.2 五个早退守卫（精确）

| 守卫 | 条件 | 结果 |
|---|---|---|
| 1 | `handlingInfo.Load() == nil` | `localDelegate.ServeHTTP` |
| 2 | `handlingInfo.local` | `localDelegate.ServeHTTP` |
| 3 | `!handlingInfo.serviceAvailable` | `proxyError 503` |
| 4 | `handlingInfo.transportBuildingError != nil` | `proxyError 500` |
| 5 | 缺用户（`ok=false`） | `proxyError 500` |
| 6（转发前） | `proxyRoundTripper == nil` | `proxyError 404` |

### 3.3 endpoint 解析（`ResolveEndpoint`）

`serviceResolver.ResolveEndpoint(namespace, name, port)`（resolvers.go `aggregatorEndpointRouting.ResolveEndpoint+0` :45 / `aggregatorClusterRouting` · `r.ResolveEndpoint+0` :61）：把后端 Service 解析为可拨号的 Host（集群内 vs 集群外两种 routing）。

### 3.4 用户身份透传（`NewAuthProxyRoundTripper`）

转发前用 `transport.NewAuthProxyRoundTripper(user.GetName(), userUID, groups, extra, proxyRoundTripper)` 包装——把原始用户身份作为 impersonation headers 传给后端，使后端 apiserver 看到真实用户（而非 aggregator）。

### 3.5 错误处理（`proxyError` + `responder`）

- `proxyError+0`（:94）：写错误响应（指定 status + message）。
- `responder.Object+0`（:197）/`Error+0`（:201）：UpgradeAware handler 的响应回调，Error 写 503。

---

## 4. 全链路时序（一次聚合 API 请求）

```text
GET /apis/custom.metrics.k8s.io/v1beta1/...
└── aggregator 路由匹配 APIService → proxyHandler.ServeHTTP（`staging/src/k8s.io/kube-aggregator/pkg/apiserver/handler_proxy.go` · `proxyHandler.ServeHTTP` `+0`）
     ├── 守卫 1-5（local/不可用/transport 错/缺用户 → 早退）
     ├── ResolveEndpoint（`staging/src/k8s.io/kube-aggregator/pkg/apiserver/resolvers.go` · `aggregatorEndpointRouting.ResolveEndpoint` `+0`；`aggregatorClusterRouting.ResolveEndpoint` `+0` 同构，二者各一份）→ 后端 Service Host
     ├── 构造 location（https + Host + 原 Path/Query）
     ├── NewRequestForProxy 改写请求
     ├── NewAuthProxyRoundTripper 注入原始用户身份
     └── NewUpgradeAwareHandler.ServeHTTP → 转发到后端 apiserver
          └── 后端响应 → 回写客户端
```

---

## 5. 关键保证汇总

| 保证 | 锚点 | 为什么必须保持 |
|---|---|---|
| local/远程分流 | `staging/src/k8s.io/kube-aggregator/pkg/apiserver/handler_proxy.go#(*proxyHandler).ServeHTTP+0`（定义行 :107；守卫 1-2） | 本地 APIService 不该代理 |
| 后端不可用早退 | 守卫 3：`staging/src/k8s.io/kube-aggregator/pkg/apiserver/handler_proxy.go#(*proxyHandler).ServeHTTP+16`（定义行 :107）→ 503 | 避免转发到无响应后端 |
| 用户身份透传 | `NewAuthProxyRoundTripper` | 后端看到真实用户（RBAC 正确） |
| transport 复用 | `staging/src/k8s.io/kube-aggregator/pkg/apiserver/handler_proxy.go#proxyHandlingInfo+12`（定义行 :71）=第 83 行 | 不每次重建 TLS 连接 |
| 协议升级支持 | `NewUpgradeAwareHandler` | WebSocket/watch 等 upgrade 场景 |

---

## 5.5 APIService 注册/注销与可用性门控（补缺口）

**`AddAPIService+0`（`apiserver.go`，非 handler_apis.go——订正）**：控制循环单线程调（注释：not thread-safe，slow moving API）。
```text
AddAPIService(apiService)
├── proxyHandler 已存在（同 Name）→ updateAPIService(apiService)
│     ├── openAPI/V3 聚合控制器 UpdateAPIService
│     └── discoveryAggregationController.AddAPIService 前 setServiceAvailable()
│           ↑ handlerCopy 是值拷贝，避免污染正在用的 handler
└── 不存在 → 新建 proxyHandler 并挂到 /apis/<group>/<version> 路径
```
`RemoveAPIService` 反向：摘路径、清 openAPI/discovery、删 proxyHandlers 条目。

**`serviceAvailable` 门控（`handler_proxy.go`）**——这是「聚合 API 能不能转发」的开关：
```text
proxyHandlingInfo.serviceAvailable `staging/src/k8s.io/kube-aggregator/pkg/apiserver/handler_proxy.go#proxyHandlingInfo+18`（定义行 :71）
  ← newProxyHandler 初始化 :235
      = apiregistrationv1apihelper.IsAPIServiceConditionTrue(apiService, Available)
  ← 运行期 setServiceAvailable+0 `staging/src/k8s.io/kube-aggregator/pkg/apiserver/handler_proxy.go#(*proxyHandler).setServiceAvailable+0`（定义行 :209）——置 true（不 thread-safe，仅控制循环调）
ServeHTTP 早退守卫 :123：if !handlingInfo.serviceAvailable → 503（不转发）
```
- **判据是 APIService 对象的 `Available` condition**，而该 condition 由 AvailableConditionController 依据**聚合服务的 endpoint 是否就绪**来更新（`apiserver.go` · `CreateAggregatorConfig`/Server 初始化处，可用 `DisableRemoteAvailableConditionController` 关掉）。endpoint 没有 ready → condition=False → `serviceAvailable=false` → 请求直接 503，不打到后端。

**`aggregatorClusterRouting` · `r.ResolveEndpoint+0`**：把 `<namespace>/<name>:<port>` 解析成真实 URL——委托 `proxy.ResolveCluster(r.services, ...)`（用 Service lister 查 ClusterIP/端口）。另有 `loopbackResolver`（`NewLoopbackServiceResolver+0`）特判 `default/kubernetes:443` → 指向 loopback host，用于本地 apiserver 自身。

**`responder` 完整语义（`handler_proxy.go` · `type responder+0`，补缺口）**：实现 `rest.Responder`，把代理结果写回客户端：
- `Object(statusCode, obj)` → `responsewriters.WriteRawJSON(statusCode, obj, w)`——**直接写原始 JSON**，不再走协商。注释 TODO 点出风险：**不做 content-type 协商**，若调用方要 protobuf 而这里写 JSON 会出问题。
- `Error(w, req, err)` → `http.Error(w, err.Error(), 503)`——代理层一切错误统一 503（服务不可用语义），错误文本透传。

## 6. 验证与边界

### 6.1 代码回核

本专题所有「符号+偏移」均在 `b58559745824becd5d88c9aeda9a45c8e4b9d674` 上复核：
- `proxyHandler`+0、`localDelegate`+0（proxyHandler 字段）、`proxyHandlingInfo`+0（local :73 / transportBuildingError :81 / proxyRoundTripper :83 / serviceAvailable :88 为其字段）
- handler_proxy.go：`proxyError`+0、`proxyHandler.ServeHTTP`+0、`responder.Object`+0、`responder.Error`+0、`proxyHandler.setServiceAvailable`+0、`proxyHandler.updateAPIService`+0
- resolvers.go：`ResolveEndpoint`+0（`aggregatorEndpointRouting` 与 `aggregatorClusterRouting` 两个 receiver 各一份）
- `staging/src/k8s.io/kube-aggregator/pkg/controllers/status/remote/remote_available_controller.go` · `BuildTransportConfig` `+0`

### 6.2 生产实测

**未实测** `[待运行验证]`。五个早退守卫的实际触发、endpoint 解析、用户身份透传、upgrade 转发均为代码推断，未在真实聚合集群抓包验证。

### 6.3 已知缺口

| 缺口 | 性质 | 说明 |
|---|---|---|
| AddAPIService/RemoveAPIService | **已补**（§5.5） | 单线程控制循环；已存在则 updateAPIService+setServiceAvailable（值拷贝），不存在则挂路径 |
| serviceAvailable 判定 | **已补**（§5.5） | = APIService 的 Available condition（由 endpoint 就绪驱动）；false 则 ServeHTTP 早退 503 |
| aggregatorClusterRouting | **已补**（§5.5） | ResolveEndpoint 委托 proxy.ResolveCluster（Service lister）；loopbackResolver 特判 default/kubernetes:443 |
| responder 完整语义 | **已补**（§5.5） | Object 走 WriteRawJSON（不协商 content-type，有 TODO）；Error 统一 503 |

### 6.4 修改联动

- 改代理转发 → `proxyHandler.ServeHTTP`，同步本文 §3。
- 改 transport → `BuildTransportConfig`/`updateAPIService`，同步 §2.3。
- 改 endpoint 解析 → `ResolveEndpoint`，同步 §3.3。

**关联文档：** [api-server](api-server.md) §6（聚合代理浓缩）、[17-CRD扩展与聚合层](../sourceReader/17-CRD扩展与聚合层.md)（CRD 侧）。

[总目录](../sourceReader/README.md)
