[上一篇](../sourceReader/21-设备插件与网络边界.md) · [总目录](../sourceReader/README.md) · [返回专题索引](../sourceReader/README.md#专题topics)

# kubelet image pull 与背压

> **层级**：跨篇机制纵深专题——把 kubelet **镜像拉取与背压**讲透：`EnsureImageExists` 拉取决策、pull backoff（指数退避）、QPS 节流（throttleImagePulling）、并行/串行 puller、镜像 GC。
>
> **代码基准**：`4df86306ddd3eec19d82d8a2fbf6e36d95a17f41`（2026-12-24），Go 1.27.5。全部锚点在当前 HEAD 复核（区间 `4df86306ddd3eec19d82d8a2fbf6e36d95a17f41`..HEAD` 非 docs 代码零改动）。（2026-12-24 刷新：全库 2755 锚点在 HEAD `4df86306ddd3eec19d82d8a2fbf6e36d95a17f41` 复核，✗0/?0；旧基准 `b58559745824becd5d88c9aeda9a45c8e4b9d674` 2026-12-15）
>
> **锚点记法**：函数内偏移以函数声明行为 **+0**，如 `m.EnsureImageExists+0`。
>
> **事实红线**：生产实测与代码推断分开标注；未实测项标 `[待运行验证]`。
>
> **与主线篇的关系**：[10-kubelet-CRI运行时](../sourceReader/10-kubelet-CRI运行时.md) §imagePuller 是浓缩版；本专题纵向展开拉取决策、背压与 GC 语义。

---

## 0. 结论速览

### 0.1 image pull 背压解决什么问题

大量 Pod 同时调度到节点时，若并发拉镜像会**打爆镜像仓库 + 占满节点带宽/磁盘**。kubelet 用三层背压控制拉取速率：**pull backoff**（失败退避）+ **QPS 节流**（throttleImagePulling）+ **串行/并行 puller**（控制并发度）。

### 0.2 关键结论

1. **三层背压**：pull backoff（同 Pod+image 失败退避）+ QPS 节流（throttleImagePulling 限速）+ puller 并发控制（serial/parallel）。
2. **EnsureImageExists 决策**：先查本地有无镜像 → pullPolicy 决定是否拉 → 拉前查 backoff。
3. **pull backoff**：同 `podUID_image` 键失败后指数退避（`flowcontrol.Backoff`），避免快速连续失败。
4. **parallel vs serial puller**：并行（maxParallelImagePulls 控制并发）或串行（sandbox 串行拉取）。
5. **镜像 GC**：image_gc_manager 按磁盘水位清理未使用镜像。

---

## 1. 生产视角：image pull 对外行为

### 1.1 可见结果

| 场景 | 行为 |
|---|---|
| 镜像本地已有 | 不拉（除非 pullPolicy=Always） |
| 镜像拉取失败 | pull backoff 退避，发 `BackOffPullImage` 事件 |
| 大量 Pod 同时拉 | QPS 节流限速，避免打爆仓库 |
| 磁盘满 | image GC 清理未使用镜像 |

### 1.2 可观测信号

- 事件：`Pulling`/`Pulled`/`Failed`/`BackOffPullImage`。
- 节点镜像数/磁盘占用。

### 1.3 一次真实操作示例

场景：新 Pod 用私有镜像 `registry.corp/app:v2`，节点上没有，`imagePullSecrets` 配了凭据。

| 步 | 动作 | 可见结果 |
|---|---|---|
| 1 | `SyncPod → EnsureImageExists` | `imagePullPrecheck` 校验镜像名/pullPolicy |
| 2 | pullPolicy=IfNotPresent，本地无 | 进入 `pullImage` |
| 3 | `backOffKey = podUID_image`，查 backoff | 不在退避中 → 放行 |
| 4 | `makeLookupPullCredentialsFunc` 解析 imagePullSecrets | 拿到 registry 凭据 |
| 5 | 经 `throttleImagePulling` 限速后调 CRI pull | 发 `Pulling` 事件 |
| 6 | 拉取成功 | 发 `Pulled` 事件，镜像进本地 |
| 7 | 若第 5 步失败（如 401） | `evalCRIPullErr` 分类 → `Failed` 事件；记入 backoff |
| 8 | 下个 sync 周期同 Pod 同镜像再拉 | 仍在退避中 → 跳过 + `BackOffPullImage` 事件 |

### 1.4 异常与边界

| 场景 | 行为 |
|---|---|
| 镜像不存在 / 401 / 403 | `evalCRIPullErr` 落到 fallback → `ErrImagePull`，message 透传 CRI 原文 |
| registry 整体不可用 | 命中 `ErrRegistryUnavailable` 前缀 → 专用错误类型（可被 upstream 判定重试策略） |
| 签名校验失败 | 命中 `ErrSignatureValidationFailed` 前缀 → 专用错误 |
| 并发拉取超限 | parallel puller 的 token channel 满 → 排队等待 |
| 磁盘满 | image GC 触发清理；GC 不到空间则拉取失败 |

---

## 2. 开发视角：imageManager 骨架

### 2.1 `NewImageManager`（image_manager.go `NewImageManager+0`）

```text
NewImageManager(...)
├── imageService = throttleImagePulling(imageService, qps, burst)   NewImageManager+23 (:104)
│     ↑ ★ QPS 节流包装（限速拉取）
├── backOff = imageBackOff（flowcontrol.Backoff）                    (:111)
└── serialized（串行/并行 puller 选择）                              (:87/:95)
```

### 2.2 QPS 节流（`pkg/kubelet/images/helpers.go` · `throttleImagePulling+0`）

`throttleImagePulling(imageService, qps, burst)`：用 rate limiter 包装 ImageService，限制拉取 QPS/burst——**避免并发拉取打爆仓库**。

---

## 3. 开发视角：拉取决策（`EnsureImageExists`）

### 3.1 `EnsureImageExists`（image_manager.go `m.EnsureImageExists+0`）

```text
EnsureImageExists(ctx, objRef, pod, image, pullSecrets, ...)   m.EnsureImageExists+0
├── imagePullPrecheck(...)                                     m.imagePullPrecheck+0 (:120)
│     ↑ 前置检查（镜像名合法性、pullPolicy）
├── pullPolicy 判定：
│   ├── Never + 本地无 → imageNotPresentOnNeverPolicyError     m.imageNotPresentOnNeverPolicyError+0 (:173)
│   ├── Always → 总是拉
│   └── IfNotPresent → 本地无才拉
├── pullImage(...)                                             m.pullImage (:335)
│     ├── backOffKey = podUID_image                            m.pullImage+19 (:354)
│     ├── backOff.IsInBackOffSinceUpdate → 退避中，跳过         m.pullImage+20 (:355)
│     │     └── 发 BackOffPullImage 事件
│     └── 实际拉取（经 throttle 后的 imageService）
└── evalCRIPullErr(...)                                         m.evalCRIPullErr+0 (:402)
      ↑ 解析 CRI 拉取错误（区分镜像不存在/认证失败等）
```

### 3.2 pull backoff（指数退避）

`backOff`（image_manager.go :62，`flowcontrol.Backoff`）：按 `podUID_image` 键记录失败退避。
- 拉取失败 → 记入 backoff。
- 退避期内再拉 → 跳过 + 发 `BackOffPullImage` 事件。
- **目的：** 同一 Pod 的同一镜像失败后不快速连续重试（避免打爆仓库）。

---

## 4. 开发视角：parallel vs serial puller（puller.go）

### 4.1 parallel puller（`parallelImagePuller+0`）

`newParallelImagePuller+0`（:51，maxParallelImagePulls 控制并发）→ `pkg/kubelet/images/puller.go#(*parallelImagePuller).pullImage+0`（定义行 :58）：多个 Pod 的镜像**并行拉取**（受 maxParallelImagePulls 限制），适合多容器 Pod 加速启动。

### 4.2 serial puller（`serialImagePuller+0`）

`newSerialImagePuller+0`（:102）→ `pkg/kubelet/images/puller.go#(*serialImagePuller).pullImage+0`（定义行 :118）：sandbox 的镜像**串行拉取**（一次一个），避免并发拉取打爆资源。

### 4.3 pull 记录持久化（pullmanager）

`pullmanager/image_pull_manager.go`：记录镜像拉取记录（checkpoint），用于 kubelet 重启后恢复 pull 状态。

---

## 5. 开发视角：镜像 GC（image_gc_manager.go）

### 5.1 `NewImageGCManager`（image_gc_manager.go `NewImageGCManager+0`）

构造 image GC manager（按磁盘水位策略清理未使用镜像）。

### 5.2 `detectImages` / `GarbageCollect`

- `detectImages+0`（:244）：检测节点上所有镜像 + 使用情况。
- `pkg/kubelet/images/image_gc_manager.go#(*realImageGCManager).GarbageCollect+0`（定义行 :351）：按磁盘水位清理未使用镜像（高水位触发、低水位目标）。

**GC 策略：** 磁盘用量超高水位 → 删未使用镜像直到降到低水位。保证节点磁盘不被镜像撑满。

---

## 6. 全链路时序（Pod 镜像拉取）

```text
SyncPod → startContainer → imagePuller.EnsureImageExists (EnsureImageExists)
├── imagePullPrecheck (:120) 前置检查
├── pullPolicy 判定（Always/IfNotPresent/Never）
├── pullImage (:335)
│    ├── backOffKey = podUID_image (:354)
│    ├── backOff 退避中 → 跳过 + BackOffPullImage 事件 (:355)
│    └── 实际拉取（经 throttleImagePulling 限速，`pkg/kubelet/images/helpers.go` · `throttleImagePulling+0`）
│         └── parallel/serial puller 并发控制 (puller.go)
└── evalCRIPullErr (:402) 解析错误
     └── 镜像就绪 → 创建容器
（磁盘满 → image_gc_manager.GarbageCollect :349 清理未使用镜像）
```

---

## 7. 凭据解析、CRI 错误分类与并发度默认值（补旧版缺口）

### 7.1 凭据解析（`m.makeLookupPullCredentialsFunc+0`）

Pod 的 `imagePullSecrets` 不是直接用，而是经此函数包成一个**惰性凭据查找器**：
- 绑定 image + pod + pullSecrets + podSandboxConfig，返回 `func() ([]credentialprovider.TrackedAuthConfig, error)`。
- **惰性**：真正要拉的时候才解析 Secret（避免每次 sync 都解一遍）；`TrackedAuthConfig` 记录凭据来源，便于审计/日志脱敏。
- pullImage 拿到这个闭包后在拉取前调用它取凭据，传给 CRI。

### 7.2 CRI 拉取错误分类（`evalCRIPullErr+0`）

gRPC 远程错误**不能用 `errors.Is`**（`evalCRIPullErr+0` 注释，见 grpc-go#3616），所以只能**按错误 message 前缀匹配**：

| 前缀 | 返回错误类型 | 含义 |
|---|---|---|
| `ErrRegistryUnavailable` | `crierrors.ErrRegistryUnavailable` | registry 整体不可达（网络/宕机），upstream 可据此重试 |
| `ErrSignatureValidationFailed` | `crierrors.ErrSignatureValidationFailed` | 镜像签名校验失败 |
| 其它（401/403/manifest 未知/磁盘等） | `ErrImagePull`（fallback） | message 透传 CRI 原文，类型上不细分 |

**为什么要分类**：`ErrRegistryUnavailable` 这类「临时性」错误可让 Pod 保持 `Pending` 等重试；而认证失败这类「永久性」错误重试无意义——错误类型是 kubelet 事件与 Pod condition 的依据。

### 7.3 maxParallelImagePulls 默认值与 SerializeImagePulls 联动（`defaults.go`，补缺口）

```text
NewImageManager(..., maxParallelImagePulls *int32, serialized bool)
├── serialized ? newSerialImagePuller : newParallelImagePuller(imageService, maxParallelImagePulls)
└── newParallelImagePuller(newParallelImagePuller):
      maxParallelImagePulls == nil || < 1  → tokens = nil（无并发上限,退化为不限制）
      否则                                  → tokens = make(chan struct{}, maxParallelImagePulls)
```

**`SerializeImagePulls` 与 `MaxParallelImagePulls` 的默认联动**（`pkg/kubelet/apis/config/v1beta1/defaults.go` · SetDefaults_KubeletConfiguration）：
- 用户**没显式设** `SerializeImagePulls` 时：
  - `MaxParallelImagePulls == nil || < 2` → `SerializeImagePulls = true`（串行）。
  - `MaxParallelImagePulls >= 2` → `SerializeImagePulls = false`（并行）。
- **意图**：让用户只设一个配置就能得到合理行为——设了 `MaxParallelImagePulls≥2` 就自动并行，否则串行。两者都显式设时以用户值为准。
- parallel puller 拉取前 `pip.tokens <- struct{}{}` 占一个 token（`pkg/kubelet/images/puller.go#(*parallelImagePuller).pullImage+0`（定义行 :58）内），用 channel 容量做并发闸门。

## 8. 关键保证汇总

| 保证 | 锚点 | 为什么必须保持 |
|---|---|---|
| QPS 节流 | `pkg/kubelet/images/helpers.go#throttleImagePulling+0`（定义行 :32） | 并发拉取不打爆镜像仓库 |
| pull backoff | `m.pullImage+20`（flowcontrol.Backoff） | 失败不快速连续重试 |
| 并发控制 | parallel/serial puller | 控制拉取并发度 |
| 磁盘保护 | `pkg/kubelet/images/image_gc_manager.go#(*realImageGCManager).GarbageCollect+0`（定义行 :351） | 镜像不撑满节点磁盘 |

---

## 9. 验证与边界

### 8.1 代码回核

本专题所有「符号+偏移」均在当前 HEAD `b58559745824becd5d88c9aeda9a45c8e4b9d674` 复核：
- `image_manager.go`：`NewImageManager+0`、`m.EnsureImageExists+0`、`m.imagePullPrecheck+0`、`m.imageNotPresentOnNeverPolicyError+0`、`m.pullImage+0`（backOff 判定在其体内）、`m.makeLookupPullCredentialsFunc+0`（凭据惰性解析）、`evalCRIPullErr+0`（CRI 错误分类）
- `pkg/kubelet/images/helpers.go`：`throttleImagePulling+0`（QPS 节流包装）
- `puller.go`：`parallelImagePuller+0`、`newParallelImagePuller+0`、`serialImagePuller+0`、`newSerialImagePuller+0`、`parallelImagePuller.pullImage+0`（token 闸门）
- `image_gc_manager.go`：`NewImageGCManager+0`、`detectImages+0`、`pkg/kubelet/images/image_gc_manager.go#(*realImageGCManager).GarbageCollect+0`（定义行 :351）
- `pkg/kubelet/apis/config/v1beta1/defaults.go`：`SetDefaults_KubeletConfiguration`（SerializeImagePulls/MaxParallelImagePulls 联动）
- puller.go：`parallelImagePuller+0`（:46）、`newParallelImagePuller+0`（:51）、`serialImagePuller+0`（:97）、`newSerialImagePuller+0`（:102）
- image_gc_manager.go：`NewImageGCManager+0`（:192）、`detectImages+0`（:244）、`pkg/kubelet/images/image_gc_manager.go#(*realImageGCManager).GarbageCollect+0`（定义行 :351）

**基准漂移核对（88939239381 → `b58559745824becd5d88c9aeda9a45c8e4b9d674`）：** 漂移区间内 kubelet 镜像相关代码仅 `pkg/kubelet/container/helpers.go` 变更（+6 行），内容是 `RuntimeHelper` 接口新增 `PodSwapStats`、`CleanContainerSubPaths` 两个方法，与镜像拉取决策、pull backoff、QPS 节流、parallel/serial puller、image GC 语义均无关。`image_manager.go`、`image_gc_manager.go`、`puller.go`、`pkg/kubelet/images/helpers.go` 四个文件零改动，故本文所有镜像拉取与背压锚点与语义维持原样，无需改写；本次仅更新头部基准并消除 `helpers.go` 裸文件名的跨包歧义（`throttleImagePulling` 实际定义在 `pkg/kubelet/images/helpers.go`）。

### 8.2 生产实测

**未实测** `[待运行验证]`。QPS 节流实际限速、pull backoff 退避间隔、GC 触发水位均为代码推断，未在真实节点压测观测。

### 8.3 已知缺口

| 缺口 | 性质 | 说明 |
|---|---|---|
| credential 解析 | **已补**（§6.1） | makeLookupPullCredentialsFunc 惰性闭包 + TrackedAuthConfig 审计 |
| evalCRIPullErr | **已补**（§6.2） | gRPC 错误不能 errors.Is → 按 message 前缀分类；三类 + fallback |
| pullmanager 拉取记录持久化 | **已补**（见 pullmanager 节） | pulling/pulled 两目录 + intent/pulled 两类记录；版本迁移；编码走 kubelet config scheme |
| maxParallelImagePulls | **已补**（§6.3） | 默认 nil/<1→无上限；与 SerializeImagePulls 默认联动（≥2 才并行） |

#### 8.3.1 pullmanager 的拉取记录持久化（`fs_pullrecords.go`，补缺口）

kubelet 重启后要恢复「哪些镜像正在拉/已拉过」，靠文件系统做持久化（`pkg/kubelet/images/pullmanager/fs_pullrecords.go`）：

```text
fsPullRecordsAccessor{pullingDir, pulledDir, encoder, decoder}
NewFSPullRecordsAccessor(logger, kubeletDir)
├── pullingDir = <kubeletDir>/image_manager/pulling     进行中的拉取意图
├── pulledDir  = <kubeletDir>/image_manager/pulled      已完成的拉取记录
├── os.MkdirAll(两个目录, 0700)
└── recordsVersionMigration(logger)                     ← 版本迁移（旧格式升级）

WriteImagePullIntent(image)     写一个「正在拉」意图文件（拉取开始时）
ListImagePullIntents()          walk pulling 目录列所有意图
ImagePullIntentExists(image)    判断是否已在拉（背压/去重用）
DeleteImagePullIntent(image)    拉取结束（成功/失败）删除意图
GetImagePulledRecord / WriteImagePulledRecord   已拉记录（按 imageRef 缓存文件名读写）
```

**三个必保持的语义：**
1. **intent 与 pulled 是两类记录**：intent 表示「拉取进行中」（用于并发去重——同镜像不重复拉）；pulled 表示「已拉成功」（用于重启后跳过重复拉取）。
2. **编码走 kubelet config scheme**（`createKubeletConfigSchemeEncoderDecoder`），记录是结构化的 `ImagePullIntent`/`ImagePulledRecord`，不是裸文本。
3. **有版本迁移**（`recordsVersionMigration+0`）：格式升级时把旧记录迁到新结构，避免 kubelet 升级后丢拉取记录。

> 这就是 §2.3 pull backoff 与并发去重的持久化底座——重启后 intent 清空（拉取中断）、pulled 保留（已拉的镜像不必重拉）。

### 8.4 修改联动


- 改背压 → `m.pullImage`/`backOff`，同步本文 §3.2。
- 改 QPS 节流 → `throttleImagePulling`，同步 §2.2。
- 改并发 → parallel/serial puller，同步 §4。
- 改 GC → `GarbageCollect`，同步 §5。

**关联文档：** [10-kubelet-CRI运行时](../sourceReader/10-kubelet-CRI运行时.md)（imagePuller 浓缩）、[kubelet同步循环与PLEG](kubelet同步循环与PLEG.md)（SyncPod）、[kubelet-volume-manager](kubelet-volume-manager.md)（卷挂载）。

[总目录](../sourceReader/README.md)
