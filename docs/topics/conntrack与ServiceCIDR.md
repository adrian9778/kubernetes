[上一篇](../sourceReader/21-设备插件与网络边界.md) · [总目录](../sourceReader/README.md) · [返回专题索引](../sourceReader/README.md#专题topics)

# conntrack 与 ServiceCIDR

> **代码基准**：`4df86306ddd3eec19d82d8a2fbf6e36d95a17f41`（2026-12-24），Go 1.27.5。全部「符号+偏移」在当前工作区复核。（2026-12-24 刷新：全库 2755 锚点在 HEAD `4df86306ddd3eec19d82d8a2fbf6e36d95a17f41` 复核，✗0/?0；旧基准 `b58559745824becd5d88c9aeda9a45c8e4b9d674` 2026-12-15）
> **范围**：覆盖 kube-proxy 的 **conntrack 陈旧项清理**（`pkg/proxy/conntrack/`）、**ServiceCIDR 事件链**（节点侧 `pkg/proxy/config/` + 控制面 `pkg/controller/servicecidrs/`）、**conntrack sysctl 调整**（`sysctls.go`）。**不覆盖**规则生成（见 [kube-proxy规则生成](kube-proxy规则生成.md)）、kube-proxy 全貌（见 [16-kube-proxy网络代理](../sourceReader/16-kube-proxy网络代理.md)）。
> **锚点记法**：函数内偏移以函数声明行为 `+0`；`+N` 为符号体内第 N 行。行号用 `sr_tools.py offset` 实时取。
> **本篇勘误（最重要）**：旧版把 conntrack 清理描述成「endpoint 变化后删陈旧项」而**未提协议限制**。当前代码里这套清理**只处理 UDP**：service 侧跳过非 UDP（`cleanup.go` `CleanStaleEntries+41`），entry 侧再跳过非 UDP（`+101`）。TCP 靠 conntrack 自身超时，不走这条路径。

---

## 0. 结论速览

### 0.1 conntrack 清理解决什么问题

kube-proxy 改写 Service 流量靠 conntrack（内核连接跟踪，DNAT）。当 UDP Service 的后端 endpoint 缩容/被删，**旧 conntrack 项仍指向已消失的 Pod**；UDP 是无连接的，条目超时会随每个包刷新，于是流量被无限期发往死 Pod。这套清理扫描 conntrack 表，删掉「frontend 匹配、但 reply 方向不再是 serving endpoint」的 UDP 条目。

### 0.2 ServiceCIDR 解决什么问题

Service ClusterIP 从 ServiceCIDR 网段分配。`ServiceCIDR` 对象（networking.k8s.io）声明这些网段；kube-proxy 用独立 informer 监听其变化。**iptables 与 ipvs 模式下 `OnServiceCIDRsChanged` 都是 no-op**，只有 nftables 模式真正使用网段。

### 0.3 关键结论与边界

1. **只清 UDP**：service 侧按 `Protocol() != UDP` 跳过，entry 侧按 `Forward.Protocol != IPPROTO_UDP` 跳过。TCP 流量不经此路径。
2. **四类 frontend 都覆盖**：ClusterIP、LoadBalancer VIP、ExternalIP（都进 `serviceIPEndpoints`），NodePort（进 `serviceNodePortEndpoints`）。
3. **判定方向是 reply 源**：条目的 orig-dst 匹配 Service frontend，reply-src 不在该 frontend 的 serving endpoint 集合内 → 判为陈旧。
4. **已删 Service 配 nil endpoint 集**：保证其所有 frontend 流量都判陈旧；且先处理已删 Service，避免 frontend IP 被活 service 复用时被覆盖。
5. **NodePort 有安全护栏**：NodePort 按**目的端口**匹配，无 serving endpoint 时会误删同端口的非 kube-proxy 流量，故 `endpoints.Len()==0` 时跳过 NodePort 清理。
6. **双栈**：`ipFamilyMap` 把 `IPv4Protocol/IPv6Protocol` 映射到 `AF_INET/AF_INET6`，v4/v6 各清各的。
7. **三种代理模式都触发**：iptables、ipvs、nftables 的 `syncProxyRules` 末尾都调用 `conntrack.CleanStaleEntries`。
8. **sysctls 独立成篇**：`SetSysctls` 按 `KubeProxyConntrackConfiguration` 调 max/hashsize/各协议超时。

---

## 1. 生产视角

### 1.1 参与者、真实入口与前置条件

- **真实入口**：不是人触发的命令，而是 kube-proxy 每次 `syncProxyRules` 的收尾动作。Service/EndpointSlice 变化 → proxier sync → 规则重建后顺带清理。
- **前置条件**：
  - 节点上 kube-proxy 以 iptables/ipvs/nftables 模式运行，且能读 conntrack 表（`ListEntries` 需要 netlink 权限）。
  - 只对 **UDP** Service 生效；TCP Service 不在这条路径上。
  - 需要拿到本次 sync 的 `DeletedServices`（区分「真删了」与「只是 endpoint 变了」）。

### 1.2 生产主流程图

```mermaid
flowchart TD
    A["Service/EndpointSlice 变化<br/>(缩容 · 删 Service)"] --> B["proxier.syncProxyRules<br/>重建转发规则"]
    B --> C["conntrack.CleanStaleEntries<br/>(iptables/ipvs/nftables 都调)"]
    C --> D{"Service 是 UDP?"}
    D -->|否| E["跳过(TCP 靠自身超时)"]
    D -->|是| F["构造 frontend -> serving endpoints 映射<br/>已删 Service 配 nil 集,先处理"]
    F --> G["ct.ListEntries 列本 ipFamily 全部条目"]
    G --> H{"entry 是 UDP?<br/>orig-dst 命中 frontend?<br/>reply-src 不是 serving endpoint?"}
    H -->|是| I["加入待删 flows"]
    H -->|否| J["跳过(活连接不动)"]
    I --> K["ct.DeleteEntries 删陈旧项<br/>记 entriesDeleted + 指标"]
    K --> L["后续 UDP 流量不再发往死 Pod"]
```

图下交代：

- **前提**：kube-proxy 在跑、有 netlink 权限、Service 是 UDP。
- **分支**：非 UDP → 跳过；entry 非 UDP → 跳过；命中 frontend 且 reply 非活 endpoint → 删。
- **终点**：陈旧条目被删，指标累加。

### 1.3 输入、处理、输出与接收方

| 环节 | 触发者/接收者 | 前置条件 | 输入 | 实际处理 | 可见输出 |
|---|---|---|---|---|---|
| 触发 | proxier sync | 规则重建完成 | svcPortMap/endpointsMap/deletedServices | 调 `CleanStaleEntries` | — |
| 列条目 | conntracker → 内核 | netlink 权限 | ipFamily | `ListEntries` | 全部 conntrack 项 |
| 建映射 | CleanStaleEntries | UDP service | frontend IP/Port ↔ serving endpoints | 四类 frontend 建索引 | 两个映射表 |
| 判陈旧 | CleanStaleEntries | UDP entry | orig-dst/reply-src | reply 不在集合 → 陈旧 | 待删 flows |
| 删除 | conntracker → 内核 | — | flows | `DeleteEntries` | 删除数 + 指标 |

### 1.4 主流程、业务分支与异常结果

- **正常**：删 UDP 条目，记 `entriesDeleted`。
- **Service 无 serving endpoint**：frontend 配空集 → 所有指向它 frontend 的 flow 判陈旧（`REJECT`/`reject` 规则管不到已建立的流，必须靠清理）。
- **Service 无 endpoint 但有 NodePort**：跳过 NodePort 清理（避免误删同端口无关流量），只清 ClusterIP/VIP/ExternalIP。
- **已删 Service**：配 nil endpoint 集，全部 frontend 流量判陈旧；先处理以免 frontend IP 被复用。
- **`ListEntries` 返回 `EINTR`（部分结果）**：记日志后**用部分结果继续清理**，不整体放弃。
- **`ListEntries` 其它错误**：记错误并直接 return，本轮不清理。
- **`DeleteEntries` 出错**：记 `entriesDeleted` 与耗时，指标仍累加已删数量。

### 1.5 一次真实操作示例

场景：一个 UDP Service `dns`（ClusterIP 10.96.0.10，NodePort 30053），后端 2 个 Pod 缩到 1 个。

| 步 | 动作 | 节点可见 |
|---|---|---|
| 1 | 删掉一个 backend Pod | EndpointSlice 变化 |
| 2 | kube-proxy sync | `syncProxyRules` 重建规则 |
| 3 | 规则重建后 | `CleanStaleEntries` 运行，`ListEntries` 列 UDP 条目 |
| 4 | 判陈旧 | 指向已删 Pod 的 flow：orig-dst=10.96.0.10:53 命中，reply-src=已删 Pod IP 不在 serving 集 → 待删 |
| 5 | 删除 | `DeleteEntries` 删掉，日志 `entriesDeleted=N`，指标累加 |
| 6 | NodePort 30053 | 因仍有 1 个 serving endpoint，NodePort 清理照常执行 |

> 协议限制、四类 frontend、NodePort 护栏、EINTR 分支均由当前代码可确认（§2）；实际删除数量与耗时属运行期，`[待运行验证]`。

### 1.6 边界、非目标与验收表现

- **非目标**：TCP 连接的陈旧处理（靠 conntrack 自身超时/sysctl）、规则生成细节。
- **验收表现**：UDP Service 缩容后，`conntrack -L` 里不再有指向死 Pod 的条目；`entriesDeleted` 日志/指标出现。

---

## 2. 开发视角：conntrack 清理（`pkg/proxy/conntrack/`）

### 2.1 实现地图

| 文件 | 角色 |
|---|---|
| `cleanup.go` | `CleanStaleEntries` 主算法 |
| `conntrack.go` | `conntracker`：ListEntries / DeleteEntries（netlink） |
| `filter.go` | `flowFilter` 去重 |
| `sysctls.go` | conntrack sysctl 调整 |
| `fake.go` | 测试替身 |

### 2.2 `CleanStaleEntries`——清理入口（`CleanStaleEntries+0`）

```text
CleanStaleEntries(ct, ipFamily, svcPortMap, endpointsMap, deletedServices)   CleanStaleEntries+0
├── entries = ct.ListEntries(ipFamilyMap[ipFamily])                +7
│     ├── err == EINTR → 用部分结果继续                            +9~+15
│     └── 其它 err → 记错误 return                                 +16~+19
├── serviceIPEndpoints / serviceNodePortEndpoints 建空映射          +18~+21
├── for {deletedServices,nil}, {svcPortMap,endpointsMap}:          +32~+95
│   │   ↑ 已删 Service 配 nil 集、先处理(防 frontend IP 复用被覆盖)
│   ├── svc.Protocol() != UDP → continue                          +40~+42
│   ├── 收集 IsServing() 的 endpoint IP:Port                        +45~+58
│   ├── ClusterIP / LoadBalancerVIPs / ExternalIPs → serviceIPEndpoints   +73~+83
│   └── NodePort≠0 且 endpoints 非空 → serviceNodePortEndpoints    +90~+94
│         ↑ NodePort 按目的端口匹配,空集会误删无关流量,故护栏
├── for entry in entries:                                          +98~+130
│   ├── entry.Forward.Protocol != UDP → continue                  +101~+103
│   ├── orig-dst=Forward.DstIP, reply-src=Reverse.SrcIP            +105~+110
│   ├── serviceIPEndpoints 命中且 reply 不在集合 → 待删             +116~+120
│   └── serviceNodePortEndpoints 命中且 reply 不在集合 → 待删        +125~+129
└── ct.DeleteEntries(ipFamilyMap[ipFamily], flows)                 +132
      └── 记 entriesDeleted 日志 + 两个指标                         +133~+140
```

**语义**：只删「frontend 匹配、reply 方向不再是 serving endpoint」的 **UDP** 条目；活连接不动。

### 2.3 conntracker（`conntrack.go`）

| 方法 | 锚点 | 作用 |
|---|---|---|
| `New` | `New+0` | 构造 conntracker（默认 netlink handler） |
| `newConntracker` | `newConntracker+0` | 注入 netlinkHandler（可测） |
| `ct.ListEntries+0` | — | 列指定 `AF_INET/AF_INET6` 的全部条目 |
| `ct.DeleteEntries+0` | — | 删除指定 flow 列表，返回删除数 |

`ipFamilyMap`（`cleanup.go` 末尾）：`IPv4Protocol→AF_INET`、`IPv6Protocol→AF_INET6`——双栈各清各的。

### 2.4 flowFilter 去重（`filter.go`）

- `newFlowFilter+0`：从已有 flow 构造过滤器。
- `flowKey+0`：构造 flow 唯一键（协议 + src/dst + port）。
- `f.MatchConntrackFlow+0`：判断一个 flow 是否匹配（是否陈旧）。

**去重键 `flowKey+0` 的精确构造**——9 个字段用 `#` 拼成一个字符串：
```text
<Forward.Protocol>#<Forward.SrcIP>#<Forward.SrcPort>#<Forward.DstIP>#<Forward.DstPort>
  #<Reverse.SrcIP>#<Reverse.SrcPort>#<Reverse.DstIP>#<Reverse.DstPort>
```
- `newFlowFilter+0` 把入参 flows 逐个算 key 塞进 `sets.Set[string]`（`newFlowFilter+0` 内）；`MatchConntrackFlow` 对每条待删候选算同样的 key 查表（`MatchConntrackFlow+0` 内 `f.flows.Has(...)`），命中才删。
- **为什么要全 9 元组而不是只看 orig-dst**：conntrack 是双向的，同一个 Service frontend 可能对应多个 reply 方向；只按 frontend 匹配会误删别的连接。带上 reverse 四元组（reply-src/reply-port/reply-dst/reply-port）才能唯一定位一条流。
- 命中时 `klog.V(6)` 打一条 "Deleting conntrack entry"（`MatchConntrackFlow+2~+4`）——**调试 conntrack 问题的唯一可见痕迹**（注释明说 for debugging）。
- `flowFilter` 实现 `netlink.CustomConntrackFilter`（`var _ netlink.CustomConntrackFilter` 断言），所以它能直接喂给 netlink 的过滤式删除接口。

### 2.5 conntrack sysctl 调整（`sysctls.go`，补旧版缺口）

- `SetSysctls+0`：入口，按 `KubeProxyConntrackConfiguration` 调整。
- `setSysctls+0` / `getConntrackMax+0`：实际设置与按 CPU 数推算 max。
- `realConntrackConfigurer` 各 setter：`SetMax`、`SetHashsize`、`GetHashsize`、`SetTCPEstablishedTimeout`、`SetTCPCloseWaitTimeout`、`SetTCPBeLiberal`、`SetUDPTimeout`、`SetUDPStreamTimeout`。

---

## 3. 开发视角：ServiceCIDR 处理

### 3.1 节点侧 `ServiceCIDRConfig`（`pkg/proxy/config/config.go`）

| 方法 | 锚点 | 作用 |
|---|---|---|
| `NewServiceCIDRConfig` | `NewServiceCIDRConfig+0` | 构造 ServiceCIDR informer |
| `c.RegisterEventHandler+0` | — | 注册 handler（proxier 实现 `ServiceCIDRHandler`） |
| `c.Run+0` | — | 启动 informer |
| `c.handleServiceCIDREvent+0` | — | 处理 ServiceCIDR 增删改，回调 handler |

### 3.2 proxier 的 ServiceCIDR 响应（**iptables 也 no-op，已订正**）

| 模式 | 锚点 | 行为 |
|---|---|---|
| iptables | `OnServiceCIDRsChanged`（`pkg/proxy/iptables/proxier.go`） | **no-op**（空函数体） |
| ipvs | `OnServiceCIDRsChanged`（`pkg/proxy/ipvs/proxier.go`） | **no-op**（空函数体） |
| nftables | `OnServiceCIDRsChanged`（`pkg/proxy/nftables/proxier.go`） | 真实现：按 ipFamily 过滤 CIDR 写入 `serviceCIDRs` |

> 订正：旧版写「iptables no-op，ipvs 才用」——**当前代码 ipvs 也是 no-op**，只有 nftables 真正消费 ServiceCIDR 网段。

**nftables 怎么消费 `serviceCIDRs`（补缺口）：**
```text
OnServiceCIDRsChanged(cidrs []string)            proxier.OnServiceCIDRsChanged+0
├── 加锁（mu）
├── 按 ipFamily 过滤：IPv4 proxier 只留 IPv4 CIDR，IPv6 proxier 只留 IPv6 CIDR
└── proxier.serviceCIDRs = strings.Join(cidrsForProxier, ",")   ← 存成逗号串
```
消费点在规则生成（`pkg/proxy/nftables/proxier.go` · `syncProxyRules` 内的 clusterIPsCheckChain 规则块）：
```text
if len(serviceCIDRs) > 0:
    tx.Add(&knftables.Rule{
      Chain: clusterIPsCheckChain,
      Rule:  Concat(ipX, "daddr", "{", serviceCIDRs, "}", "drop"),
      Comment: "Drop traffic to unallocated ClusterIPs",
    })
```
- **用途**：在 `clusterIPsCheckChain` 里把「目的地址落在 ServiceCIDR 内、但没匹配到任何已分配 ClusterIP」的流量 drop——这是 nftables 判「这个 ClusterIP 不归我/未分配」的手段。
- **双栈**：`serviceCIDRs` 是**按 proxier 自己的 ipFamily 过滤后**的逗号串，v4/v6 proxier 各持一份、各写各的 `ipX daddr {...}` 规则——和 §2.3 conntrack 的 `ipFamilyMap` 双栈隔离一致。
- **为何 iptables/ipvs 不需要**：iptables 按 Service 逐个生成规则、无需网段聚合；只有 nftables 用「网段 set/daddr 匹配」做未分配 ClusterIP 的兜底丢弃。

### 3.3 控制面侧 servicecidrs 控制器（`pkg/controller/servicecidrs/`）

`NewController+0` → `Run+0` → `sync+0`：控制面维护 `ServiceCIDR` 对象（默认 ServiceCIDR、动态网段）。与节点侧 `ServiceCIDRConfig` 对应——控制面产出对象，节点侧消费。

**删除门禁：`canDeleteCIDR`（`pkg/controller/servicecidrs/servicecidrs_controller.go` `(*Controller).canDeleteCIDR` `+0`，定义行 :366）**
`sync`（`:294`）对带 finalizer 且处于删除中的 ServiceCIDR 调 `canDeleteCIDR`：只有当删除不会留下孤立 `IPAddress` 时才放行删除。两个判据（1.39 窗口提交 `d80e0dd95f7` "don't count deleting ServiceCIDRs as covering IPs" 收紧）：
1. **网段层面**：被删 CIDR 是否被**某个非删除中**的 ServiceCIDR 覆盖（更大网段或同网段）。判据 `anyServiceCIDRContainsPrefix`（`:430`）遍历 lister，**跳过 `isDeleting` 的对象**，命中 `p.Overlaps(prefix) && p.Bits() <= prefix.Bits()` 即算有父级。无父级 → `hasParent=false`。
2. **地址层面**：逐个 `IPAddress`，若该 IP 落在待删网段内（`PrefixContainsIP`）且**没有任何非删除中**的 ServiceCIDR 覆盖它（`anyServiceCIDRContainsAddress`，`:453`，同样跳过 `isDeleting`），则该 IP 将成孤儿 → 阻塞删除，日志 `Deleting ServiceCIDR blocked by IP address`。

**为什么要跳过删除中的对象**：同一时刻被一起删除的多个 ServiceCIDR **不能互相算作对方的保护者**——若把「正在删的兄弟」计入覆盖，删除会放行，最终全部网段消失、IPAddress 集体成孤儿。原实现用 `servicecidr.ContainsPrefix/ContainsAddress` 拿到的最长匹配集合里，若只剩「自己 + 待删对象」仍会误判为有覆盖。现改为在控制器内自建 `anyServiceCIDRContainsPrefix/Address`（显式过滤 `isDeleting`），语义明确。

**副作用联动**：`addIPAddress`（`:193`）/`deleteIPAddress`（`:205`）会改变某个 ServiceCIDR 能否删除，因此增删 IPAddress 时把相关 ServiceCIDR 重新入队（注释：`addIPAddress may block a ServiceCIDR deletion`、`deleteIPAddress may unblock a ServiceCIDR deletion`）——否则门禁状态会与 IPAddress 实况脱节。

---

## 4. 全链路时序（UDP Service 缩容触发 conntrack 清理）

```text
UDP Service 缩容（删 endpoint）
└── EndpointSlice 变化 → proxier.Sync → syncProxyRules（重建规则）
     └── 规则重建后 → conntrack.CleanStaleEntries（iptables/ipvs/nftables 三处调用点）
          ├── ct.ListEntries (conntrack.go) 列本 ipFamily 全部条目
          ├── 建 frontend→serving endpoints 映射（非 UDP service 跳过）
          ├── 逐 entry：非 UDP 跳过；orig-dst 命中 frontend 且 reply-src 非活 endpoint → 待删
          └── ct.DeleteEntries 删陈旧项 → entriesDeleted 日志 + 指标
               └── 后续 UDP 流量不再发往死 Pod
```

---

## 5. 关键保证汇总

| 保证 | 锚点 | 为什么必须保持 |
|---|---|---|
| 只清 UDP | `CleanStaleEntries+0`（service + entry 双重 UDP 判据） | TCP 靠自身超时，UDP 无连接才会发往死 Pod |
| 四类 frontend 全覆盖 | `serviceIPEndpoints`/`serviceNodePortEndpoints` | ClusterIP/VIP/ExternalIP/NodePort 都可能有陈旧流 |
| 只删陈旧项 | reply-src 不在 serving 集合判据 | 活连接不动，只清理死路径 |
| NodePort 护栏 | `endpoints.Len()>0` 才清 NodePort | 按端口匹配会误删同端口无关流量 |
| 已删 Service 优先 | `{deletedServices,nil}` 先处理 | frontend IP 被复用时用活 service 覆盖 |
| 双栈 | `ipFamilyMap`（AF_INET/AF_INET6） | v4/v6 各清各的 |
| 部分结果仍清理 | EINTR 分支继续 | 不因一次中断整体放弃 |
| 三模式都触发 | iptables/ipvs/nftables 的 syncProxyRules 调用点 | 无论模式都能清理 |
| ServiceCIDR 独立监听 | `ServiceCIDRConfig.Run+0` | 网段变化及时回调 |
| nftables 才用网段 | iptables/ipvs `OnServiceCIDRsChanged` no-op | 只有 nftables 消费 CIDR |

---

## 6. 验证与边界

### 6.1 代码回核（当前工作区 HEAD `b58559745824becd5d88c9aeda9a45c8e4b9d674`）

- `pkg/proxy/conntrack/cleanup.go`：`CleanStaleEntries+0`(47)、`ipFamilyMap`(189)
- `pkg/proxy/conntrack/conntrack.go`：`New+0`(50)、`newConntracker+0`(54)、`ct.ListEntries+0`(59)、`ct.DeleteEntries+0`(69)
- `pkg/proxy/conntrack/filter.go`：`newFlowFilter+0`(36)、`flowKey+0`(47)、`f.MatchConntrackFlow+0`(61)
- `pkg/proxy/conntrack/sysctls.go`：`SetSysctls+0`(35)、`setSysctls+0`(68)、`getConntrackMax+0`(131) 及各 setter
- `pkg/proxy/config/config.go`：`NewServiceCIDRConfig+0`(370)、`ServiceCIDRConfig.RegisterEventHandler+0`(397)、`ServiceCIDRConfig.Run+0`(402)、`ServiceCIDRConfig.handleServiceCIDREvent+0`(413)
- 控制面 `pkg/controller/servicecidrs/servicecidrs_controller.go`：`NewController+0`(71)、`Run+0`(137)、`sync+0`(294)
- proxier：iptables `OnServiceCIDRsChanged`(527, no-op)、ipvs `OnServiceCIDRsChanged`(655, no-op)、nftables `OnServiceCIDRsChanged`(872, 实现)；三处 `CleanStaleEntries` 调用点 iptables 1429 / ipvs 1251 / nftables 1874

> **勘误（三处）**：① conntrack 清理**只处理 UDP**（旧版未提协议限制）；② ipvs 的 `OnServiceCIDRsChanged` 也是 no-op（旧版说「ipvs 才用 ServiceCIDR」，实际只有 nftables 用）；③ proxier `OnServiceCIDRsChanged` 行号 525→527。

### 6.2 生产实测

**未实测** `[待运行验证]`。conntrack 清理实际删除数量、EINTR 频率、ServiceCIDR 变化响应时序均为代码推断，未在真实节点 `conntrack -L` / 观测清理日志验证。

### 6.3 已知缺口（较旧版收敛）

| 缺口 | 性质 | 本次状态 |
|---|---|---|
| CleanStaleEntries 全文 | 未逐行读 | **已补**（§2.2 完整分支，含四类 frontend、NodePort 护栏、EINTR） |
| 仅 UDP | 旧版遗漏 | **已补**（§0.3、§1、§2.2 双重 UDP 判据） |
| dual-stack | 未深挖 | **已补**（§2.3 `ipFamilyMap` v4/v6 各清各的） |
| sysctls | 未深挖 | **已补**（§2.5 `SetSysctls` 及各 setter 定位） |
| ipvs/nftables ServiceCIDR 具体使用 | **已补**（§3.2） | OnServiceCIDRsChanged 按 ipFamily 过滤存逗号串；消费点 clusterIPsCheckChain drop 未分配 ClusterIP |
| filter.go 全文 | **已补**（§2.4） | flowKey 9 元组（Forward 5 + Reverse 4，`#` 拼接）+ 命中打 V(6) 日志 + 实现 CustomConntrackFilter |

### 6.4 修改联动

- 改清理算法 → `CleanStaleEntries` / `MatchConntrackFlow`，同步本文 §2。
- 改协议范围（如纳入 TCP）→ `CleanStaleEntries` 两处 UDP 判据 + §0.3、§1 结论。
- 改 ServiceCIDR 响应 → `ServiceCIDRConfig` / 各 proxier `OnServiceCIDRsChanged`，同步 §3。
- 改 conntrack sysctl → `sysctls.go`，同步 §2.5。

**关联文档**：[16-kube-proxy网络代理](../sourceReader/16-kube-proxy网络代理.md)（kube-proxy 全貌）、[kube-proxy规则生成](kube-proxy规则生成.md)（规则生成）、[workqueue机制](workqueue机制.md)（事件驱动）。

[总目录](../sourceReader/README.md)
