[上一篇](../sourceReader/21-设备插件与网络边界.md) · [总目录](../sourceReader/README.md) · [返回专题索引](../sourceReader/README.md#专题topics)

# CRD conversion webhook

> **代码基准**：`4df86306ddd3eec19d82d8a2fbf6e36d95a17f41`（2026-12-24），Go 1.27.5。全部「符号+偏移」在当前工作区复核。（2026-12-24 刷新：全库 2755 锚点在 HEAD `4df86306ddd3eec19d82d8a2fbf6e36d95a17f41` 复核，✗0/?0；旧基准 `b58559745824becd5d88c9aeda9a45c8e4b9d674` 2026-12-15）
> **范围**：覆盖 CRD **多版本转换**——`Converter` 工厂与策略分派、webhook 转换器调用链、safe/unsafe 包装、转换后校验、失败分类。**不覆盖** CRD 建立与懒分发（见 [CRD建立与懒分发](CRD建立与懒分发.md)）、聚合层代理（见 [17-CRD扩展与聚合层](../sourceReader/17-CRD扩展与聚合层.md)、[aggregator代理转发](aggregator代理转发.md)）。
> **锚点记法**：函数内偏移以函数声明行为 `+0`；`+N` 为符号体内第 N 行。行号用 `sr_tools.py offset` 实时取。
> **事实红线**：生产实测与代码推断分开标注；未实测项标 `[待运行验证]`。
> **本篇勘误**：旧版把转换器源码路径写成 `pkg/apiserver/customresource/`，**实际在 `pkg/apiserver/conversion/`**；并误写「None 策略仅结构相同版本间转换」「safe 包装无条件先 copy」。两处均按当前代码订正（见 §2、§4、§7.1）。

---

## 0. 结论速览

### 0.1 conversion 解决什么问题

一个 CRD 可声明**多个 version**（如 v1、v2），但 etcd 只存一个「storage version」。客户端读写非 storage version 时，apiserver 把对象**转换**到目标 version。转换由 CRD `spec.conversion.strategy` 决定：**Webhook**（调用户提供的转换服务）或 **None**（不做任何实际转换，原样返回）。

### 0.2 关键结论与边界

1. **两种转换器**：`webhookConverter`（调 conversion webhook）vs `nopConverter`（`None` 策略，原样返回）。
2. **由 CRD spec 决定**：`spec.conversion.strategy` = `None` → `nopConverter`；`Webhook` → `webhookConverter`（外加 metrics 包装）；其它值 → 工厂直接报错。
3. **「结构相同」不是判定，是不转换**：`None` 策略没有「结构是否相同」的比较逻辑——`nopConverter.Convert` 直接原样返回，交给 scheme 的内置转换处理（旧版此处描述有误）。
4. **safe 包装只在 webhook 路径先拷贝**：`safeConverterWrapper.ConvertToVersion` 走 webhook 时先 `DeepCopy`；走 scheme 内置转换时**不拷贝**（旧版「无条件先 copy」有误）。
5. **转换后校验 + metadata 还原**：`validateConvertedObject` 校验 ObjectMeta 关键字段不变；`restoreObjectMeta` 把原始 metadata（除 label/annotation 外）恢复回去，防 webhook 篡改。
6. **batch 转换**：List 场景把需要转换的对象打包成一次 webhook 调用，已是目标 version 的对象不发送。
7. **失败有六类指标**：调用失败、响应畸形、部分返回、转换对象非法、无对象返回、metadata 非法。

---

## 1. 生产视角

### 1.1 参与者、真实入口与前置条件

- **真实入口**：客户端对多版本 CRD 的**非 storage version** 发读写请求，例如 `GET /apis/example.com/v2/things`（storage version 是 v1）。
- **前置条件**：
  - CRD 已建立且 `spec.versions` 声明多个 version。
  - `strategy: Webhook` 时，`spec.conversion.webhook` 指向的 Service/URL 可达，且使用 `ConversionReview` 支持的版本。
  - `strategy: None` 时无需外部服务，但要求各 version 结构兼容（否则读到的是 storage version 原样数据）。
  - 客户端有对该 CR 的 get/list/watch 权限。

### 1.2 生产主流程图

```mermaid
flowchart TD
    A["客户端 GET/POST<br/>多版本 CRD 的非 storage version"] --> B{"CRD<br/>conversion.strategy"}
    B -->|None| C["nopConverter<br/>原样返回,不做实际转换"]
    B -->|Webhook| D{"目标 version ==<br/>对象当前 version?"}
    D -->|是| E["无需转换,直接返回"]
    D -->|否| F["safe 包装: webhook 路径先 DeepCopy"]
    F --> G["webhookConverter.Convert<br/>打包需转换对象"]
    G --> H["POST /convert 到 conversion webhook"]
    H --> I{"webhook 返回?"}
    I -->|失败/超时| J["报错 + 计 failure 指标<br/>客户端收到 500 类错误"]
    I -->|成功| K["校验 GV/Kind/UID<br/>restoreObjectMeta 还原 metadata"]
    K --> L["返回目标 version 对象"]
```

图下交代：

- **前提**：CRD 已建、webhook 可达（Webhook 策略）。
- **分支**：None → 不转换；目标==当前 → 不调 webhook；否则调 webhook 并校验。
- **终点**：目标 version 对象返回客户端；webhook 出错则请求失败。

### 1.3 输入、处理、输出与接收方

| 环节 | 触发者/接收者 | 前置条件 | 输入 | 实际处理 | 可见输出 |
|---|---|---|---|---|---|
| 选转换器 | apiserver 启动/CRD 变更 | CRD spec | `conversion.strategy` | 工厂产出 safe/unsafe 转换器 | 后续读写都用它 |
| 判是否转换 | CR storage REST | 读写请求 | 目标 GV vs 对象 GV | 相同则跳过 | 原对象 |
| 打包 | webhookConverter | 需转换 | List/单对象 | 取出非目标 version 的对象 | objectsToConvert |
| 调 webhook | apiserver → webhook 服务 | 服务可达 | ConversionReview | POST /convert | 转换后对象 |
| 校验还原 | apiserver | webhook 返回 | 转换结果 | 校验 GV/Kind/meta + 还原 metadata | 目标 version 对象 |

### 1.4 主流程、业务分支与异常结果

- **正常路径**：目标≠当前 version → 打包 → 调 webhook → 校验还原 → 返回。
- **None 策略**：不调 webhook，原样返回（要求各 version 结构兼容）。
- **已是目标 version**：对象不发送给 webhook，List 里直接保留。
- **空对象**：`isEmptyUnstructuredObject` 为真时走 `nopConverter`，不调 webhook（避免无意义往返）。
- **webhook 失败**（六类，均有 failure 指标）：
  - 调用失败（POST 报错 / 超时）→ `ConversionWebhookCallFailure`。
  - 响应无法解析 → `ConversionWebhookMalformedResponseFailure`。
  - 返回对象数与发送数不符 → `ConversionWebhookPartialResponseFailure`。
  - 单个转换对象非法（GV/Kind/类型错）→ `ConversionWebhookInvalidConvertedObjectFailure`。
  - 一个对象都没返回 → `ConversionWebhookNoObjectsReturnedFailure`。
  - metadata 非法（`restoreObjectMeta` 失败）→ 同 `...InvalidConvertedObjectFailure`。
- **对客户端可见**：以上失败最终表现为请求报错（conversion webhook ... failed），对象不被返回。

### 1.5 一次真实操作示例

场景：CRD `things.example.com` 声明 v1（storage）与 v2，`strategy: Webhook`。

| 步 | 动作 | 可见结果 |
|---|---|---|
| 1 | `kubectl apply` 一个 v1 对象 | etcd 存为 v1（storage version） |
| 2 | `kubectl get things.v2.example.com` | apiserver 需把 v1 → v2：打包 → POST /convert → 校验还原 |
| 3 | webhook 返回 v2 对象 | 校验 GV/Kind/UID 通过，`restoreObjectMeta` 还原 name/uid 等 |
| 4 | `kubectl get things` 返回 v2 列表 | List 场景：仅 v1 对象发给 webhook，已是 v2 的原样保留 |
| 5 | webhook 宕机 | 请求失败，报 `conversion webhook for ... failed`，计 `ConversionWebhookCallFailure` |

> 步骤与失败分类由当前代码可确认（§3、§4）；webhook 实际延迟、SLO 达标情况属运行期，`[待运行验证]`。

### 1.6 边界、非目标与验收表现

- **非目标**：webhook 服务自身实现、CRD 建立。
- **验收表现**：多版本 CRD 读写非 storage version 能拿到正确 version 的对象；webhook 宕机时请求明确失败并计指标。

---

## 2. 开发视角：转换器工厂（`pkg/apiserver/conversion/converter.go`）

> 路径勘误：转换器源码在 `staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/conversion/`，**不是** `customresource/`。

### 2.1 `NewCRConverterFactory`（`NewCRConverterFactory+0`）

构造 `CRConverterFactory`，持有 serviceResolver（解析 conversion webhook Service）与 authResolver。

### 2.2 `NewConverter`——策略分派（`staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/conversion/converter.go#(*CRConverterFactory).NewConverter+0`（定义行 :56））

```text
NewConverter(crd) → (safe, unsafe)                m.NewConverter+0
├── 收集 validVersions（各 version 的 GV）         +1~+5
├── switch crd.Spec.Conversion.Strategy            +7~+21
│   ├── NoneConverter  → converter = &nopConverter{}          +8~+9
│   ├── WebhookConverter → NewWebhookConverter(crd)            +10~+14
│   │       └── 再包一层 metrics（converterMetricFactorySingleton.addMetrics）
│   └── default → 报 unknown conversion strategy              +19~+20
├── 统计是否需转换 autoscaling/v1 Scale + 各 version SelectableFields   +23~+37
└── unsafe = &crConverter{...};  return &safeConverterWrapper{unsafe}, unsafe   +38~+46
```

**结论**：策略分派由 CRD spec 决定；`None` 分支没有「结构相同」比较，直接用 `nopConverter`。`safe` 永远是 `safeConverterWrapper`，`unsafe` 是裸 `crConverter`。

### 2.3 `nopConverter`（`nop_converter.go`）

`type nopConverter`（`+0`）、`Convert+0`：单版本 / `None` 策略路径，**直接原样返回**，不做实际转换。

---

## 3. 开发视角：webhook 转换器（`conversion/webhook_converter.go`）

### 3.1 工厂与转换器

- `newWebhookConverterFactory+0`：构造工厂（serviceResolver + authResolver）。
- `webhookClientConfigForCRD+0`：从 CRD spec 解析 webhook 的 ClientConfig。
- `f.NewWebhookConverter+0`：为单个 CRD 构造 `webhookConverter`。

### 3.2 `webhookConverter.Convert`——调 webhook 转换（`staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/conversion/webhook_converter.go#(*webhookConverter).Convert+0`（定义行 :236））

```text
Convert(in, toGV)                                 c.Convert+0
├── isEmptyUnstructuredObject(in)? → nopConverter 转发,不调 webhook   +7~+9
├── requestUID = uuid.NewUUID();  objectsToConvert = getObjectsToConvert(...)  +13~+16
├── createConversionReviewObjects(...)            +16（构造 ConversionReview 请求/响应）
├── objCount==0? → 成功指标;单对象原样返回,List 只改顶层 apiVersion   +21~+33
├── tracing span（SLO ~4ms/对象 + 8ms/对象 日志阈值）              +35~+43
├── restClient.Post().Body(request).Do(ctx)       +46
│     └── err → ConversionWebhookCallFailure + 报错              +47~+51
├── getConvertedObjectsFromResponse(requestUID, response)          +54
│     └── err → ConversionWebhookMalformedResponseFailure         +55~+58
├── len(返回)≠len(发送)? → ConversionWebhookPartialResponseFailure  +60~+63
├── [List] 按 index 回填转换对象,GV/Kind/类型/校验/metadata 逐项检查 +65~+110
└── [单对象] 同样校验 + restoreObjectMeta → 成功指标 → 返回          +112~+152
```

### 3.3 batch 转换与校验

- `getObjectsToConvert+0`：List 场景取出**需要转换**的对象（已是目标 version 的跳过）。
- `getConvertedObjectsFromResponse+0`：按 requestUID 校验并取出转换后对象。
- `validateConvertedObject+0`：校验 ObjectMeta 关键字段一致（label/annotation 除外）。
- `restoreObjectMeta+0`：把原始 metadata 恢复到转换结果，防 webhook 篡改 name/uid/ownerRefs 等。
- `isEmptyUnstructuredObject+0`：空对象特判，等价于 `nopConverter`。

---

## 4. 开发视角：safe/unsafe 包装（`converter.go`）

### 4.1 `crConverter.ConvertToVersion`（`staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/conversion/converter.go#(*crConverter).ConvertToVersion+0`（定义行 :175））

```text
ConvertToVersion(in, target)
├── 目标 version == 对象当前 version → 原样返回（无需转换）
├── 无需 webhook 的内置转换 → typedscheme.Scheme.ConvertToVersion
└── 需 webhook → 委托 webhookConverter.Convert
```

### 4.2 `safeConverterWrapper`——**仅在 webhook 路径先拷贝**（订正旧版）

- `staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/conversion/converter.go#(*safeConverterWrapper).ConvertFieldLabel+0`（定义行 :218）：直接委托 unsafe converter。
- `staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/conversion/converter.go#(*safeConverterWrapper).Convert+0`（定义行 :223）：直接委托 unsafe converter（字段标签/Convert 不拷贝）。
- `staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/conversion/converter.go#(*safeConverterWrapper).ConvertToVersion+0`（定义行 :232）：**webhook 路径**先 `DeepCopy` 再委托，避免就地转换污染原对象；**scheme 内置转换路径不拷贝**。

> 订正：旧版写「safe 包装无条件先 copy」，实际拷贝只发生在会就地修改的 webhook 转换路径。

---

## 5. 全链路时序（读写非 storage version）

```text
客户端 GET /apis/<group>/v2/<plural>（storage version 是 v1）
└── crdHandler → CR storage REST
     └── crConverter.ConvertToVersion (converter.go)
          ├── 目标 v2 == 对象当前 v2 → 原样返回
          └── 需转换（storage v1 → v2）：
               └── safeConverterWrapper.ConvertToVersion 先 DeepCopy（webhook 路径）
                    └── webhookConverter.Convert (webhook_converter.go)
                         ├── isEmptyUnstructuredObject → nopConverter（空对象特判）
                         ├── getObjectsToConvert 打包（跳过已是 v2 的）
                         ├── POST conversion webhook /convert
                         ├── getConvertedObjectsFromResponse 按 requestUID 取回
                         ├── validateConvertedObject 校验 meta
                         ├── restoreObjectMeta 还原 metadata
                         └── 返回 v2 对象给客户端（失败则计六类指标之一并报错）
```

---

## 6. 关键保证汇总

| 保证 | 锚点 | 为什么必须保持 |
|---|---|---|
| 策略分派 | `staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/conversion/converter.go#(*CRConverterFactory).NewConverter+0`（定义行 :56）（None→nop / Webhook→webhook / 其它报错） | 单版本不调 webhook（省开销）；未知策略快速失败 |
| 仅 webhook 路径先拷贝 | `safeConverterWrapper.ConvertToVersion+0` | 就地转换不污染原对象；内置转换不多余拷贝 |
| 空对象不调 webhook | `staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/conversion/webhook_converter.go#(*webhookConverter).Convert+0`（定义行 :236）（isEmptyUnstructuredObject 特判） | 避免高频无意义往返 |
| 转换后校验 | `validateConvertedObject+0` | meta 关键字段不变，防篡改 |
| metadata 还原 | `restoreObjectMeta+0` | webhook 不能改 name/uid/ownerRefs |
| batch 转换 | `getObjectsToConvert+0` | List 场景减少 webhook 往返 |
| 失败可观测 | 六类 `ConversionWebhook*Failure` 指标 | 区分调用失败/响应畸形/部分返回/对象非法 |

---

## 7. 验证与边界

### 7.1 代码回核（当前工作区 HEAD `b58559745824becd5d88c9aeda9a45c8e4b9d674`）

- `conversion/webhook_converter.go`：`staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/conversion/webhook_converter.go#newWebhookConverterFactory+0`（定义行 :48）、`staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/conversion/webhook_converter.go#webhookClientConfigForCRD+0`（定义行 :78）、`staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/conversion/webhook_converter.go#(*webhookConverterFactory).NewWebhookConverter+0`（定义行 :107）、`staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/conversion/webhook_converter.go#getObjectsToConvert+0`（定义行 :126）、`staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/conversion/webhook_converter.go#createConversionReviewObjects+0`（定义行 :145）、`staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/conversion/webhook_converter.go#getConvertedObjectsFromResponse+0`（定义行 :186）、`staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/conversion/webhook_converter.go#(*webhookConverter).Convert+0`（定义行 :236）、`staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/conversion/webhook_converter.go#validateConvertedObject+0`（定义行 :392）、`staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/conversion/webhook_converter.go#restoreObjectMeta+0`（定义行 :409）、`staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/conversion/webhook_converter.go#isEmptyUnstructuredObject+0`（定义行 :483）
- `conversion/converter.go`：
  - `staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/conversion/converter.go#NewCRConverterFactory+0`(45)、`staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/conversion/converter.go#(*CRConverterFactory).NewConverter+0`(56)
  - `staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/conversion/converter.go#(*crConverter).ConvertFieldLabel+0`(122)、`staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/conversion/converter.go#(*crConverter).Convert+0`(137)、`staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/conversion/converter.go#(*crConverter).ConvertToVersion+0`(175)
  - `staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/conversion/converter.go#(*safeConverterWrapper).ConvertFieldLabel+0`(218)、`staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/conversion/converter.go#(*safeConverterWrapper).Convert+0`(223)、`staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/conversion/converter.go#(*safeConverterWrapper).ConvertToVersion+0`(232)
- `conversion/nop_converter.go`：`staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/conversion/nop_converter.go#nopConverter+0`（定义行 :26）、`staging/src/k8s.io/apiextensions-apiserver/pkg/apiserver/conversion/nop_converter.go#(*nopConverter).Convert+0`（定义行 :32）

> **勘误（两处）**：① 旧版路径写成 `pkg/apiserver/customresource/`，实际为 `pkg/apiserver/conversion/`；② 旧版写「None 策略仅结构相同版本间转换」——`None` 分支（`m.NewConverter+8~+9`）直接用 `nopConverter`，无结构比较逻辑。

引用校验本篇路径全部可解析；`?` 档为 `Convert`/`ConvertToVersion` 在多个 staging 包同名的歧义，按文件路径消歧后归属正确。

### 7.2 生产实测

**未实测** `[待运行验证]`。conversion webhook 实际调用延迟、batch 打包收益、六类失败在真实集群的触发频率均为代码推断，未在真实多版本 CRD 集群观测。

### 7.3 已知缺口（较旧版收敛）

| 缺口 | 性质 | 本次状态 |
|---|---|---|
| 转换失败处理 | 未深挖 | **已补**（§1.4、§3.2：六类失败分类 + 错误传播） |
| 结构相同判定 | 旧版描述有误 | **已订正**（§2.2：None 无结构比较，nopConverter 原样返回） |
| safe 包装拷贝范围 | 旧版描述有误 | **已订正**（§4.2：仅 webhook 路径 DeepCopy） |
| ConversionReview 版本协商 | **已补**（见版本协商节） | 按 CRD 声明的 conversionReviewVersions 顺序取第一个 apiserver 支持的版本（v1/v1beta1） |
| field label 转换 | **已补**（同节） | metadata.name 恒可用；namespace 仅 namespaced；其它须在 selectableFields 声明，否则报 not supported |

### ConversionReview 版本协商与 field label 转换（补缺口）

#### ConversionReview 版本协商（`webhook_converter.go` · `createConversionReviewObjects+0`）

webhook 用 `ConversionReview` 对象通信，**版本由 CRD 声明的 `conversionReviewVersions` 列表按序协商**：

```text
createConversionReviewObjects(conversionReviewVersions, objects, apiVersion, requestUID)
└── for version in conversionReviewVersions:        ← 按 CRD spec 里声明的顺序
      switch version:
        case "v1beta1" → 用 v1beta1.ConversionReview{Request{Objects,DesiredAPIVersion,UID}, Response{}}
        case "v1"      → 用 v1.ConversionReview{...}
返回 (request, response)，两者都用同一选定版本构造
列表里一个支持的版本都没有 → error "no supported conversion review versions"
```

- **关键语义：取 CRD 声明列表里第一个 apiserver 也支持的版本**——不是取最新，而是「客户端声明顺序优先」。CRD 写 `[v1beta1, v1]` 就用 v1beta1，写 `[v1, v1beta1]` 才用 v1。
- apiserver 侧支持的版本集合是 `[]GroupVersion{v1, v1beta1}`（`webhook_converter.go:50`），两者都已注册 scheme。
- `DesiredAPIVersion`/`UID` 填进 Request——webhook 据此知道要转成哪个版本、以及匹配响应（requestUID 防串）。

#### field label 转换（`converter.go` · `crConverter.ConvertFieldLabel+0`）

字段标签（用于 `--field-selector`）在 CR 上要经过转换器校验：

```text
ConvertFieldLabel(gvk, label, value)
├── label == "metadata.name"                          → 原样放行
├── !clusterScoped && label == "metadata.namespace"   → 原样放行（仅 namespaced CR）
└── default:
      groupFields = selectableFields[gvk.GroupVersion()]
      groupFields.Has(label) → 原样放行                 ← CRD 声明过该 SelectableField
      否则 → error "field label not supported: <label>"
```

**三个必保持的语义：**
1. **`metadata.name` 恒可用**；`metadata.namespace` 仅对 **namespaced** CR 可用（cluster-scoped 的 CR 没有 namespace 标签，放行会语义错误）。
2. **其它 label 必须在 CRD 的 `spec.versions[].selectableFields` 里声明过**（`selectableFields` map 按 GroupVersion 建，见 §2.2 工厂里收集 SelectableFields）——没声明就返回 "field label not supported"，客户端用该字段选择器会被拒。
3. **这是 admission 之外的独立校验点**：CR 的 field-selector 支持不是自动的，CRD 作者必须显式声明 `selectableFields`，转换器据此放行。

## 修改联动


- 改转换分派 → `m.NewConverter` / `NewCRConverterFactory`，同步本文 §2。
- 改 webhook 调用/失败分类 → `webhookConverter.Convert` / `getObjectsToConvert` / 各 `Metrics.Observe...`，同步 §3。
- 改 safe 包装 → `safeConverterWrapper`，同步 §4。
- 改 metadata 校验/还原 → `validateConvertedObject` / `restoreObjectMeta`，同步 §3.3。

**关联文档**：[CRD建立与懒分发](CRD建立与懒分发.md)（CRD 懒分发）、[17-CRD扩展与聚合层](../sourceReader/17-CRD扩展与聚合层.md)（浓缩版）、[aggregator代理转发](aggregator代理转发.md)（聚合代理）。

[总目录](../sourceReader/README.md)