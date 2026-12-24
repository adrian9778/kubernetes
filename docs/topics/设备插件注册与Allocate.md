[上一篇](../sourceReader/20-CSI存储插件.md) · [总目录](../sourceReader/README.md) · [返回专题索引](../sourceReader/README.md#专题topics)

# 设备插件注册与 Allocate

> **层级**：跨篇机制纵深专题——把 kubelet **设备管理器（devicemanager）** 与**设备插件 gRPC 协议**讲透：三条 gRPC 通道（Register/ListAndWatch/Allocate）、设备分配进入 CRI config 的链路、与 CNI 的职责边界。
>
> **代码基准**：`4df86306ddd3eec19d82d8a2fbf6e36d95a17f41`（2026-12-24），Go 1.27.5。全部锚点在当前 HEAD 复核。（2026-12-24 刷新：全库 2755 锚点在 HEAD `4df86306ddd3eec19d82d8a2fbf6e36d95a17f41` 复核，✗0/?0；旧基准 `b58559745824becd5d88c9aeda9a45c8e4b9d674` 2026-12-15）
> **路径更名**：设备管理器包已从 `pkg/kubelet/devicemanager` 迁到 **`pkg/kubelet/cm/devicemanager`**（`pkg/kubelet/cm/deviceplugin` 已不存在，插件协议在 `pkg/kubelet/cm/devicemanager/plugin/v1beta1/`）。
>
> **锚点记法**：函数内偏移以函数声明行为 **+0**，如 `m.Allocate+0`。
>
> **事实红线**：生产实测与代码推断分开标注；未实测项标 `[待运行验证]`。
>
> **与主线篇的关系**：[21-设备插件与网络边界](../sourceReader/21-设备插件与网络边界.md) 是浓缩版；本专题纵向展开三条 gRPC 通道与 Allocate→CRI 链路。

---

## 0. 结论速览

### 0.1 设备插件解决什么问题

让厂商**不改 kubelet 代码**就能暴露特殊硬件（GPU、FPGA、SR-IOV 网卡等）给 Pod。厂商实现 `DevicePlugin` gRPC 接口，向 kubelet 注册并推送设备列表；kubelet 分配设备给容器。

### 0.2 三条 gRPC 通道（核心）

| 通道 | 方向 | 模式 | 作用 |
|---|---|---|---|
| **Register** | 插件 → kubelet | 一元 | 插件主动向 kubelet 注册（上报 socket + resourceName） |
| **ListAndWatch** | kubelet → 插件 | 服务端流式长连接 | 插件持续推送设备列表与健康状态 |
| **Allocate** | kubelet → 插件 | 一元（按需） | kubelet 为容器分配具体设备 |

**关键方向反转：** Register 时**插件是 client、kubelet 是 server**；ListAndWatch/Allocate 时**kubelet 是 client、插件是 server**。

### 0.3 关键结论

1. **kubelet 不直接调 CNI**：`Allocate` 把设备传给 CRI，`RunPodSandbox` 把网络参数交给运行时，CNI 在运行时容器内生效。
2. **设备进入容器**：`GetDeviceRunContainerOptions` 产出 `DeviceRunContainerOptions{Devices, Mounts, Envs, Annotations, CDIDevices}` 进入 CRI。
3. **分配状态持久化**：`podDevices` 记录分配 + 写 checkpoint（kubelet 重启恢复）。
4. **ListAndWatch 故意用 `context.TODO()`**：使长连接不随单次操作取消。

---

## 1. 生产视角：对外行为

### 1.1 设备插件的生命周期

| 阶段 | 动作 | 可见结果 |
|---|---|---|
| 插件启动 | 向 `/var/lib/kubelet/plugins_registry/<socket>` Register | kubelet 建 endpoint + 启动 ListAndWatch |
| 设备上报 | 插件 ListAndWatch 推送设备列表 | 节点上报扩展资源容量（如 `nvidia.com/gpu`） |
| Pod 调度到节点 | kubelet admit 阶段 `Allocate` | `podDevices` 记录分配 + checkpoint |
| 创建容器 | `GetDeviceRunContainerOptions` | 设备/Mounts/Envs 进入 CRI |

### 1.2 可观测信号

- 节点 `status.allocatable` 出现扩展资源（如 `nvidia.com/gpu: 8`）。
- Pod 事件：设备分配失败（`FailedScheduling`/admit 失败）。

---

## 2. 开发视角：设备管理器骨架

### 2.1 `ManagerImpl`（devicemanager/manager.go）

`NewManagerImpl+0` → `newManagerImpl+0`（内部）。`Manager` 接口（`types.go` · `type Manager`）定义 `Allocate`/`AllocatePod`/`GetDeviceRunContainerOptions`/`GetCapacity`/`UpdateAllocatedDevices`。

### 2.2 `Start`（manager.go `m.Start+0`）

启动 gRPC server 监听 `/var/lib/kubelet/device-plugins/kubelet.sock`（供插件 Register），并恢复已分配设备（checkpoint）。

---

## 3. 开发视角：三条 gRPC 通道

### 3.1 通道 1：Register（插件 → kubelet）

**插件侧**起 gRPC server：`pkg/kubelet/cm/devicemanager/plugin/v1beta1/stub.go#NewDevicePluginStub+0`（定义行 :95）→ `pkg/kubelet/cm/devicemanager/plugin/v1beta1/stub.go#(*Stub).Start+0`（定义行 :137），一次注册两套服务（`pluginapi.RegisterDevicePluginServer` + `watcherapi.RegisterRegistrationServer`）。
**kubelet 侧**实现 Register handler：`pkg/kubelet/cm/devicemanager/plugin/v1beta1/server.go#(*server).Register+0`（定义行 :159，服务端由 `pkg/kubelet/cm/devicemanager/plugin/v1beta1/server.go#NewServer+0`（定义行 :67）构造、`pkg/kubelet/cm/devicemanager/plugin/v1beta1/server.go#(*server).Start+0`（定义行 :86）启动）——校验 socket 路径、version，建立 endpoint 并启动 ListAndWatch。

**语义：** 插件**主动找 kubelet**（插件是 client）。注册后方向反转。

### 3.2 通道 2：ListAndWatch（kubelet → 插件，流式长连接）

- kubelet 调插件的 `ListAndWatch`（`plugin/v1beta1/client.go` · ListAndWatch 调用点），**服务端流式**——插件持续推送 `ListAndWatchResponse{Devices[]}`（设备 ID + 健康状态）。
- kubelet 阻塞 `Recv()` 接收，每次 response 经 `m.PluginListAndWatchReceiver+0` → `m.genericDeviceUpdateCallback+0`更新节点容量与设备健康。
- **`context.TODO()`（`client.go` ListAndWatch 调用点，FIXME 注释）：** 故意不传可取消 context，使 ListAndWatch 不随单次操作取消。

### 3.3 通道 3：Allocate（kubelet → 插件，按需）

Pod 调谐到节点、admit 阶段，kubelet 调 `m.Allocate+0` → 经 endpoint `e.allocate+0`调插件的 Allocate gRPC，拿到设备分配结果。`e.preStartContainer+0`在容器启动前做插件侧准备。

---

## 4. 开发视角：Allocate → CRI 链路

### 4.1 `Allocate`（manager.go `m.Allocate+0`）

```text
Allocate(ctx, pod, container, operation)            m.Allocate+0
├── 按容器的扩展资源请求（extended resources）选设备
├── 调插件 endpoint.allocate(devs)                   e.allocate+0
│     ↑ 插件返回 AllocateResponse（设备 ID、挂载、env、annotations）
├── 记录 podDevices（分配状态）
└── 写 checkpoint（持久化，kubelet 重启恢复）
```

### 4.2 `GetDeviceRunContainerOptions`（manager.go `m.GetDeviceRunContainerOptions+0`）

创建容器前，把已分配设备转成 CRI 可用的运行选项：
```text
GetDeviceRunContainerOptions(ctx, pod, container)   m.GetDeviceRunContainerOptions+0
└── 返回 DeviceRunContainerOptions{Devices, Mounts, Envs, Annotations, CDIDevices}
```

### 4.3 进入 CRI config（kuberuntime_container.go）

`DeviceRunContainerOptions` 经 `makeDevices`（kuberuntime_container.go `makeDevices+0`，:498）转成 CRI `runtimeapi.Device`，`makeCDIDevices+0`转 CDI 设备——进入 `CreateContainer` 的 CRI config。

---

## 5. 与 CNI 的职责边界

### 5.1 设备 vs 网络：两条独立链路

| | 设备（device plugin） | 网络（CNI） |
|---|---|---|
| 交互方 | kubelet ↔ 设备插件（gRPC） | 运行时 ↔ CNI 插件（exec） |
| 触发 | `Allocate`（admit 阶段） | `RunPodSandbox`（建 sandbox） |
| 进入 | CRI `CreateContainer` config 的 devices | CRI `RunPodSandbox` 的 PodSandboxConfig 网络参数 |

**kubelet 不直接调 CNI：** kubelet 只把网络参数（`DnsConfig`、`PortMappings`）写进 `RunPodSandbox` 的 `PodSandboxConfig`，CNI 由容器运行时（containerd/CRI-O）调用。

---

## 6. 全链路时序（GPU Pod 分配）

```text
GPU Pod 调度到节点
├── admit 阶段：m.Allocate (devicemanager/manager.go)
│    └── endpoint.allocate (devicemanager/endpoint.go) → 插件 Allocate gRPC
│         └── AllocateResponse（GPU 设备 ID + env + mounts）
│              └── podDevices 记录 + checkpoint
└── 创建容器：m.GetDeviceRunContainerOptions (devicemanager/manager.go)
     └── DeviceRunContainerOptions{Devices...}
          └── makeDevices (kuberuntime_container.go) → CRI runtimeapi.Device
               └── CreateContainer config → 容器拿到 GPU
```

---

## 7. 一次真实操作示例（GPU Pod）

场景：节点有 8 块 `nvidia.com/gpu`，Pod 请求 1 块。

| 步 | 动作 | 可见结果 |
|---|---|---|
| 1 | 厂商插件启动，向 `/var/lib/kubelet/plugins_registry/<socket>` 发 Register | kubelet `s.Register` 校验 socket/version，建 endpoint，起 ListAndWatch |
| 2 | 插件 ListAndWatch 推 8 个设备 ID | kubelet `genericDeviceUpdateCallback` 更新容量 → 节点 `allocatable: nvidia.com/gpu: 8` |
| 3 | GPU Pod 调度到本节点，admit 阶段 | `m.Allocate` 选 1 个设备，调 `e.allocate` → 插件返回 `AllocateResponse`（设备 ID/env/mounts） |
| 4 | 分配落库 | `podDevices` 记录 + 写 checkpoint（kubelet 重启可恢复） |
| 5 | 创建容器 | `m.GetDeviceRunContainerOptions` → `makeDevices` 转 CRI `Device` → 容器拿到 GPU |
| 6 | Pod 删除 | 释放设备，更新容量回 8 |

> 握手细节、设备选择策略、checkpoint 恢复均为代码推断；`[待运行验证]`。

### 7.1 异常与边界

| 场景 | 行为 |
|---|---|
| 插件注册时 socket 路径/version 非法 | `s.Register` 拒绝，插件不生效，节点无该扩展资源 |
| ListAndWatch 断连 | kubelet 检测到流结束，endpoint 标不健康，容量归零/告警；插件重连后重新 Register |
| Allocate 时无可分配设备 | admit 失败，Pod 事件报设备分配失败 |
| kubelet 重启 | 从 checkpoint 恢复 `podDevices`，`m.UpdateAllocatedDevices` 对账 |
| 插件推送设备健康=Unhealthy | 容量下调，调度器不再选该节点 |

---

## 8. NUMA 拓扑提示（topology_hints.go，补旧版缺口）

设备管理器向 topology manager 提供提示，让容器内的设备（GPU/网卡）尽量落在同一 NUMA 节点，降低跨节点访存。

**入口：**
- `m.GetTopologyHints+0`：单容器维度，按容器请求的每类资源生成提示。
- `m.GetPodTopologyHints+0`：Pod 维度（InitContainers 合并计算）。
- 前置：`m.deviceHasTopologyAlignment+0` 判断该资源是否有拓扑信息（设备 `Topology` 非空），没有就不产提示。

**核心算法 `m.generateDeviceTopologyHints+0`：**

```text
generateDeviceTopologyHints(resource, available, reusable, request)
├── numaNodes = m.deviceNUMANodes(resource)        只取真正挂了设备的 NUMA 节点
│     ↑ 关键裁剪：多 NUMA 平台(如 36 节点)若遍历全部机器节点是 O(2^n)，
│       限定到「有设备的节点」把 n 降到有意义规模；无设备节点不贡献
│       devicesInMask，排除它不改变 minAffinitySize / Preferred 计算
├── minAffinitySize = len(numaNodes)               满足条件的最小 NUMA 跨度，随遍历收窄
├── scoreHints = topologymanager.HintScoresNeeded  按策略决定是否要算 score
│     ↑ resolve 一次而非每个 mask 都算（calculateDeviceScore 要遍历该资源所有设备）
└── bitmask.IterateBitMasks(numaNodes, func(mask)):
      ├── 数该 mask 内的设备数 devicesInMask
      ├── devicesInMask >= request 且 mask 更小 → 收窄 minAffinitySize
      ├── 校验 reusable 设备全在 mask 内（不在则 return 跳过此 mask）
      └── 产出 TopologyHint{Nodes: mask, Preferred: mask.Count()==minAffinitySize}
```

**两个必保持的不变式：**
1. **`minAffinitySize` 是「能装下 request 个设备的最小 NUMA 数」**——`Preferred=true` 只给跨度和它相等的 mask，保证 topology manager 优先选最小跨度的对齐方案。
2. **可复用设备（`reusable`，容器重启复用的）必须整组落在同一 mask 内**——否则该 mask 直接跳过，避免重启后设备被拆到不同 NUMA。

**score 计算（`m.calculateDeviceScore+0`）：** 仅当 topology manager 策略需要打分（`HintScoresNeeded` 为真）才算，遍历该资源所有设备统计落在 mask 内的数量——这是上面「按需 resolve」要省的开销。

---

## 9. 验证与边界

### 9.1 代码回核

本专题所有「符号+偏移」均在当前 HEAD `b58559745824becd5d88c9aeda9a45c8e4b9d674` 复核（源码根 `pkg/kubelet/cm/devicemanager/`）：
- `manager.go`：`NewManagerImpl+0`、`newManagerImpl+0`、`m.PluginListAndWatchReceiver+0`、`m.genericDeviceUpdateCallback+0`、`m.Start+0`、`m.Allocate+0`、`m.GetCapacity+0`、`m.UpdateAllocatedDevices+0`、`m.GetDeviceRunContainerOptions+0`、`m.AllocatePod+0`
- `endpoint.go`：`newEndpointImpl+0`、`e.allocate+0`、`e.preStartContainer+0`
- `topology_hints.go`：`m.GetTopologyHints+0`、`m.GetPodTopologyHints+0`、`m.generateDeviceTopologyHints+0`、`m.deviceHasTopologyAlignment+0`、`m.deviceNUMANodes+0`
- 插件 server：`pkg/kubelet/cm/devicemanager/plugin/v1beta1/server.go` · `NewServer+0`、`s.Start+0`（:86）、`s.Register+0`（:159）
- CRI：`makeDevices+0`、`makeCDIDevices+0`

### 9.2 生产实测

**未实测** `[待运行验证]`。三条 gRPC 通道实际握手、Allocate 设备选择、checkpoint 恢复均为代码推断，未在真实 GPU 节点抓 gRPC/查 checkpoint 验证。

### 9.3 已知缺口

| 缺口 | 性质 | 说明 |
|---|---|---|
| topology hints | **已补**（§8） | NUMA 拓扑提示已展开：`generateDeviceTopologyHints` 遍历 bitmask、`minAffinitySize`、Preferred |
| device 健康与重注册 | **已补**（见断连重注册节） | 同 socket 不能有两连接 endpoint，旧者须先断开；新插件须重试注册；极快接管有已知竞态 |
| checkpoint 格式 | **已补**（同节） | Data{checkpointData,Checksum}；PodDeviceEntries{PodUID,Container,Resource,DeviceIDs per NUMA,AllocResp} |
| CDI 设备 | **已补**（见 CDI 节） | makeCDIDevices 只传 Name（设备节点/挂载由运行时按 CDI spec 解析）；与 makeDevices 分工（devices vs cdi_devices 字段） |

#### 插件断连与重注册（补缺口）

重注册的语义在 `manager.go` 的 `PluginConnected`/`PluginDisconnected`（注释非常详细）：

```text
PluginConnected（注册）
├── 若 m.endpointStore[resource][socketPath] 已存在 → 拒绝
│     "device plugin already connected: <socket>"（同 socket 竞态）
│     注释：复用 socket 路径要求该路径先前已触发 PluginDisconnected
└── 否则 endpoints[resource] 与 endpointStore[resource][socketPath] 都登记

PluginDisconnected（断连）
└── 按 (resourceName, socketPath) 驱逐；ep.setStopTime(now)
      最后一个 endpoint 被删 → delete(endpointStore, resource)
```

**三个必保持的语义：**
1. **同一 socket 不能有两个连接的 endpoint**——新 endpoint 不能静默替换旧 endpoint，旧的必须先从 ListAndWatch 断开（如进程退出），kubelet 才据此触发 PluginDisconnected 清掉条目；**新插件必须在旧的消失后重试注册**（注释：plugins are expected to retry registration on failure）。
2. **驱逐按 (resourceName, socketPath) 键**，避免注销错客户端。
3. **极快接管有竞态**：旧 endpoint 的迟到回调可能驱逐当前坐在该 socket 路径上的（哪怕是新注册的）实例，导致设备被临时注销——注释明说这是已知 race。

#### checkpoint 持久化格式（补缺口）

`checkpoint/checkpoint.go` 的结构：
```text
Data{ Data checkpointData; Checksum }             ← 外层带校验和
checkpointData{
    PodDeviceEntries  []PodDevicesEntry            Pod↔设备分配
    RegisteredDevices map[string][]string           resource -> deviceIDs
}
PodDevicesEntry{ PodUID, ContainerName, ResourceName, DeviceIDs DevicesPerNUMA, AllocResp []byte }
DevicesPerNUMA  map[int64][]string                 ← NUMA 节点 -> 该节点上的设备 ID
```
- **AllocResp 存原始字节**：Allocate 返回的响应被序列化后存进 checkpoint，kubelet 重启后直接反序列化回放，不必重新调插件 Allocate。
- **按 NUMA 分桶存 DeviceIDs**（`DevicesPerNUMA`）：与 §8 的拓扑提示一致，重启后能还原设备的 NUMA 归属。
- 外层 `Checksum` 用于检测 checkpoint 文件损坏。

#### CDI 设备（`makeCDIDevices`，补缺口）

CDI（Container Device Interface）是设备注入的另一条路径，与传统的 `--device` 节点挂载不同。`makeCDIDevices+0`（`kuberuntime_container.go:533`）：

```text
makeCDIDevices(opts) → []*runtimeapi.CDIDevice
└── for i, device in opts.CDIDevices:
        devices[i] = &runtimeapi.CDIDevice{Name: device.Name}
```

- **只传 Name**：CDI 设备只把设备名传给 CRI 运行时，**不像传统设备那样传 hostPath/permissions**——具体的设备节点、挂载、权限由运行时按 CDI 规范（`/etc/cdi`、`/var/run/cdi` 下的 CDI spec 文件）解析。
- **与传统 `makeDevices` 的分工**：`makeDevices+0`（紧邻其上）处理传统 `--device` 式设备（传 HostPath/ContainerPath/Permissions）；`makeCDIDevices+0` 处理 CDI 注入（只传 Name）。两者都进 `CreateContainer` 的 CRI config，但走不同的 CRI 字段（`devices` vs `cdi_devices`）。
- **与 §8 NUMA 拓扑的关系**：CDI 设备不走 `DeviceRunContainerOptions.Devices`，因此 topology manager 对 CDI 设备的 NUMA 对齐依赖设备插件在 Allocate 阶段返回的 topology 信息，而非 makeCDIDevices 本身。

## 修改联动



- 改 Register 校验 → `pkg/kubelet/cm/devicemanager/plugin/v1beta1/server.go#(*server).Register+0`（定义行 :159），同步本文 §3.1。
- 改分配 → `m.Allocate`/`e.allocate`，同步 §4.1。
- 改 CRI 集成 → `makeDevices`/`makeCDIDevices`，同步 §4.3。

**关联文档：** [21-设备插件与网络边界](../sourceReader/21-设备插件与网络边界.md)（浓缩版）、[kubelet同步循环与PLEG](kubelet同步循环与PLEG.md)（kubelet 主循环）、[api-server](api-server.md)（扩展资源上报）。

[总目录](../sourceReader/README.md)
