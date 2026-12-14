# TmkTranslationSDK iOS API 文档

# TmkTranslationSDK iOS API 文档

## 文档版本信息

|项目|说明|
|---|---|
|当前文档适配版本|v1\.3\.2|
|最近更新日期|2026\-09\-09|

## 本次更新

当前版本更新内容：

- 在线和离线均统一为“创建 Room 后创建 Channel”；离线 Room 仅在本地创建，不会发起在线建房请求。

- `sessionID: String` 为两端统一只读结果字段；Room、Channel 和全局配置分别提供 `roomScenario`、`onlineTranslateEngine`、`onlineRecognizeEngine`、`setSampleRate`、`setChannelNum`、`setRoomScenario` 和 `setDiagnosisConsoleEnabled`。

- 新接入使用配置式建房和带 listener 的建通道接口。

- `setNetworkTimeout(_:)` 统一设置鉴权、建房、建通道和语言列表等网络请求超时；未设置时默认 15 秒。

- 新增通道配置 setTranslateMode\(\_:\)，用于离线通道设置翻译下发模式（partial 中间态下发 / stable 断句后下发），在线引擎忽略此配置。

- TmkTranslationRoomConfig 支持设置离线分泡语种计量阈值，默认 `60`；SDK 原样保存显式整数，任意正阈值按原值比较，非正值不触发长度分泡。开关默认关闭；开启后长度严格超过阈值时，在已确认的稳定断句边界分泡。`10...500` 仅为 Demo 滑块范围。

- `setRoomScenario\(\_:\)` 用于设置离线通道能力档位（\.recognize 仅 ASR / \.toText ASR\+MT / \.toSpeech 完整链路）。

- 新增 channel\.updateLanguages\(sourceLang:targetLang:completion:\) 带回调重载：在线为真句柄（有超时、可取消），离线为流式切换（不打断流、不销毁重建 pipeline、不可取消）。

- 新增 channel\.updateTranslateMode\(\_:completion:\)，运行时切换翻译下发模式；仅离线通道支持，在线返回 \.engineNotSupported。

- 新增 channel\.updateScenario\(\_:completion:\)，运行时切换能力档位（在线/离线统一入口）；在线走服务端热切，离线升档前校验模型就绪后按需加载/卸载 MT/TTS。

- onRecognized 回调的 result\.extraData 新增 "offset"（Int64，纳秒）和 "duration"（Int64，纳秒），表示本段 ASR 语音在音频流中的起始偏移与时长；服务端未下发时不存在，MT 翻译回调不携带该字段。

- 新增离线气泡结束事件 offline\_bubble\_end，语义与在线 online\_bubble\_end 对齐：SDK 收到离线 pipeline 的气泡结束信号后，通过 onEvent 以该事件名回调，args 为 TmkResult\<String\>，可从 result\.bubbleId 读取气泡 ID。

- 离线 TTS 公共数据目录从 tts/espeak\-ng\-data 改名为 tts/tmk\-tts\-data（升级离线库至 1\.0\.9），下载相关路径同步更新。

## 简介

TmkTranslationSDK 用于将业务侧采集的 PCM 音频接入翻译能力，并向业务侧返回：

- 识别文本

- 翻译文本

- 翻译后的 PCM 音频

- 通道状态与错误信息

- 诊断日志与离线模型状态

当前 SDK 同时支持：

- 在线翻译

- 离线翻译

- 收听模式（单声道）

- 一对一模式（双声道）

本文面向外部接入方，重点说明：

- SDK 初始化与鉴权

- 在线/离线接入流程

- 所有公开接口与数据模型

- 常见使用方式与注意事项

---

## 接入前准备

### 2\.1 环境要求

|项目|说明|
|---|---|
|最低系统版本|iOS 15\.0\+|
|Swift 版本|Swift 5\.x|
|真机架构|arm64|
|模拟器|以发布产物包含的 simulator slice 为准|
|发布产物|TmkTranslationSDK\.xcframework|

### 2\.2 权限要求

宿主 App 需要声明麦克风权限：

```Plain Text
<key>NSMicrophoneUsageDescription</key>
<string>需要访问麦克风以采集实时语音</string>
```

如果联调环境使用 HTTP，还需要按实际情况配置 ATS 例外。生产环境建议只使用 HTTPS

```Plain Text
<key>NSAppTransportSecurity</key>
        <dict>
          <key>NSAllowsArbitraryLoads</key>
        <true/>
</dict>
```

### 2\.3 安装示例

#### 2\.3\.1 推荐使用 CocoaPods

CocoaPods Trunk 已于 2026-12-02 转为只读。新版本通过 Timekettle 官方公开 Spec 源分发，接入无需凭据。后续将支持 Swift Package Manager（SPM）。

在项目的 `Podfile` 中声明官方 Spec 源和 CocoaPods CDN。SDK 来自官方 Spec 源，其他公开依赖可由 CDN 解析。

```ruby
source 'https://github.com/timekettle/TmkTranslationSDK-iOS.git'
source 'https://cdn.cocoapods.org/'

platform :ios, '15.0'

target 'YourApp' do
  pod 'TmkTranslationSDK'
end
```

执行 `pod install --repo-update` 安装 SDK，并在 Xcode 的 **Build Settings** 中将 **User Script Sandboxing** 设为 **NO**。需要固定 SDK 版本时，在 `pod` 声明中指定发布说明中的版本。



---

## 核心流程总览

### 3\.1 在线翻译

在线模式典型流程：

1. sdkInit

2. getOnlineSupportedLanguages\(version:\_:\)

3. verifyAuth(.online, callback)

4. createTmkTranslationRoom

5. createTranslationChannel

6. pushStreamAudioData

7. releaseChannel 

8. destroy

### 3\.2 离线翻译

离线模式典型流程：

1. sdkInit

2. getOfflineSupportedLanguages\(version:\_:\)

3. verifyAuth(.offline, callback)

4. isOfflineTranslationSupported

5. isOfflineModelReady 或 downloadOfflineModels

6. createTmkTranslationRoom（config.mode = .offline）

7. createTranslationChannel（Channel config 绑定上一步 Room）

7. pushStreamAudioData

8. releaseChannel

9. destroy

### 3\.3 回调线程说明

SDK 对外的大多数异步回调都会切回主线程后再回调业务方，包括：

- verifyAuth

- getOnlineSupportedLanguages / getOfflineSupportedLanguages

- createTmkTranslationRoom

- createTranslationChannel

- closeRoom

默认配置下，监听器 TmkTranslationListener 的回调在主线程执行。通道配置 `setTTSAudioCallbackThread(.background)` 可将 TTS PCM 的 `onAudioDataReceive` 切到 SDK 管理的串行后台队列；识别、翻译、状态、事件和错误回调仍在主线程，listener 方法签名和原有接入流程不变。后台音频回调中需要更新 UI 时，请切回主线程。

该配置适用于在线和离线通道的 TTS PCM 回调。

离线模型下载监听器 TmkOfflineModelDownloadListener 的回调同样会切回主线程。

### 3\.4 在线与离线的主要区别

|项目|在线翻译|离线翻译|
|---|---|---|
|鉴权调用|verifyAuth(.online, callback)|verifyAuth(.offline, callback)|
|是否需要房间|需要|需要（仅本地创建，不发起在线建房）|
|是否需要离线模型|不需要|需要|
|通道创建接口|createTranslationChannel|createTranslationChannel|

---

## 初始化与鉴权

### 4\.1 TmkTranslationSDK\.shared

SDK 入口是单例：

```Plain Text
TmkTranslationSDK.shared
```

类型：TmkTranslationSDK

#### sdkVersion

获取当前 SDK 版本号，返回不带前缀的语义化版本字符串（如 1\.2\.0）。该属性为类型级静态常量，无需 shared 实例即可读取。

```Plain Text
public static let sdkVersion: String
```

示例：

```Plain Text
let version = TmkTranslationSDK.sdkVersion // "1.3.6"
```

### 4\.2 sdkInit\(\_:\)

用于初始化 SDK 全局配置。

```Plain Text
public func sdkInit(_ config: TmkTranslationGlobalConfig)
```

参数说明：

- config: TmkTranslationGlobalConfig

    - SDK 全局配置对象。

返回值：

- 无返回值。

行为说明：

- 只保存全局配置并初始化日志。

- 不会自动触发鉴权。

- 调用 destroy\(\) 后，如需继续使用，必须重新调用 sdkInit\(\_:\)。

示例：

```Plain Text
let globalConfig = TmkTranslationGlobalConfig.Builder()
    .setAuth(appId: "your_app_id", secret: "your_app_secret")
    .setOnlineAuthContext(
        tenantId: "your_tenant_id",
        externalUserId: "your_external_user_id",
        installId: "your_install_id"
    )
    .setDiagnosisConsoleEnabled(true)
    .setDiagnosisConfig(.init(enabled: false))
    .setNetworkEnvironment(.test)
    .build()

TmkTranslationSDK.shared.sdkInit(globalConfig)
```

### 4\.3 verifyAuth

按翻译模式执行鉴权。在线翻译固定使用 `.online`，离线翻译固定使用 `.offline`；新接入不使用无模式重载。

```Plain Text
public func verifyAuth(_ mode: TmkAuthVerifyMode, _ callback: @escaping AuthCallback)
public func verifyAuth(_ callback: @escaping AuthCallback)
```

参数说明：

- callback

    - 鉴权回调。

    - 成功：\.success\(\(\)\)

    - 失败：\.failure\(TmkTranslationError\)

返回值：

- 无返回值。

鉴权模式对比：

|模式|是否执行在线鉴权|离线 License 处理|回调成功条件|失败影响|推荐场景|
|---|---|---|---|---|---|
|`.default`|始终执行|检查本地 License；有效时直接复用，需要更新时才申请并执行离线鉴权|在线鉴权成功即 `.success(())`|在线失败返回 `.failure`；离线失败仅使离线能力不可用|历史兼容调用|
|`.online`|始终执行|不检查、不申请|在线鉴权成功|在线失败返回 `.failure`；不改变已有离线鉴权结果|仅使用在线翻译|
|`.offline`|仅在本地 License 缺失、过期或需要更新时执行|优先复用有效本地 License；无有效 License 时，复用或获取 token 后申请 License|离线 License 鉴权成功|获取 token、申请 License 或离线鉴权任一失败均返回 `.failure`|仅使用离线翻译|
|`.all`|始终执行|在线成功后检查本地 License；有效时直接复用，否则申请并执行离线鉴权|在线和离线鉴权都成功|任一阶段失败均返回 `.failure`|业务需要在同一回调中确认两类鉴权均已成功|

`verifyAuth(callback)` 等同于 `verifyAuth(.default, callback)`：该兼容重载仍是公开接口，但新接入示例不使用它，因为 `.default` 成功不代表离线鉴权成功。

在线收听、在线一对一均使用 `.online`；离线收听、离线一对一均使用 `.offline`。若 App 同时提供两类入口，应在各入口按对应模式分别调用，不以一次无模式鉴权替代两条业务路径；确需在同一回调中确认两类鉴权均成功时使用 `.all`。

行为说明：

- 首次调用时会懒初始化网络监听、诊断和鉴权基础设施。

- 在线翻译必须先鉴权成功。

- `TmkAuthVerifyMode.online` 只执行在线鉴权；`TmkAuthVerifyMode.offline` 要求离线 License 鉴权成功。任一所选阶段失败都会以 `Result.failure(TmkTranslationError)` 返回失败。

- `TmkAuthVerifyMode.default` 保留历史“在线成功即可完成回调”的语义：SDK 仍会检查/刷新离线 License，但离线失败只更新离线能力状态，不会使本次回调失败。

- `TmkAuthVerifyMode.all` 要求在线鉴权和离线 License 鉴权都成功；任一阶段失败都会返回 `.failure`。

- License 重新签发会复用与建房相同的业务 token 过期/刷新机制：优先使用有效缓存，服务端报告 token 校验失败时刷新 token 并重试 License 请求。

- 若后台在 License 请求中返回 1007（当前 token 与设备授权上下文不匹配），SDK 会清理本次缓存的 token、强制刷新一次后重试一次 License 请求；第二次仍失败时回调原始错误信息。App 只需提示用户检查网络后重新鉴权，不要自行删除设备密钥或处理 token。

- 各模式都会复用已保存的在线鉴权数据和 License。鉴权超时只重置本次运行时鉴权状态，不删除持久化 token 和 License。

- 离线翻译先完成 `verifyAuth(.offline, callback)`，再通过 isOfflineTranslationSupported\(\) 判断当前账号是否支持离线能力。

- 离线翻译并不是完全零前置条件可直接使用：至少需要先成功鉴权一次、离线能力开关已开启、且相关离线模型曾下载成功。

示例：

```Plain Text
TmkTranslationSDK.shared.verifyAuth(.online) { result in
    switch result {
    case .success:
        print("鉴权成功")
    case .failure(let error):
        print("鉴权失败: \(error.code) \(error.message)")
    }
}
```

### 4\.4 isOfflineTranslationSupported\(\)

查询当前鉴权结果是否支持离线翻译。

```Plain Text
public func isOfflineTranslationSupported() -> Bool
```

返回值：

- true：当前鉴权上下文支持离线翻译。

- false：当前账号未开通离线翻译能力，或尚未完成离线鉴权。

注意：

- 建议在 `verifyAuth(.offline, callback)` 成功后再调用。

- `verifyAuth(.offline, callback)` 成功表示离线 License 鉴权已成功；若账号未开通离线能力或 License 无效，会通过鉴权回调返回失败。

---

## 全局配置 TmkTranslationGlobalConfig

### 5\.1 TmkTranslationNetworkEnvironment

SDK 内置环境枚举：

```Plain Text
public enum TmkTranslationNetworkEnvironment: String {
    case dev
    case test
    case pre
}
```

建议：

- dev 仅用于开发调试，对外接入请优先使用 test 或 Timekettle 指定环境。

- setNetworkBaseURL\(\_:\) 一般只用于联调或特殊接入，不建议线上随意切换。

### 5\.2 TmkTranslationGlobalConfig\.Builder

构建后的 `TmkTranslationGlobalConfig` 可通过只读 `diagnosisConsoleEnabled` 获取控制台诊断日志开关。

```Plain Text
public final class Builder {
    public init()
    public func setAuth(appId: String, secret: String) -> Builder
    public func setOnlineAuthContext(tenantId: String? = nil,
                                     externalUserId: String? = nil,
                                     installId: String? = nil) -> Builder
    public func setDiagnosisConsoleEnabled(_ isEnabled: Bool) -> Builder
    public func setDiagnosisConfig(_ config: TmkDiagnosisConfig) -> Builder
    public func setDeviceModel(_ deviceModel: String?) -> Builder
    public func setNetworkEnvironment(_ environment: TmkTranslationNetworkEnvironment) -> Builder
    public func setNetworkBaseURL(_ url: URL) -> Builder
    public func setNetworkBaseURL(_ urlString: String) -> Builder
    public func setOfflineModelBaseURL(_ url: URL) -> Builder
    public func setOfflineModelBaseURL(_ urlString: String?) -> Builder
    public func setNetworkTimeout(_ seconds: TimeInterval) -> Builder
    public func build() -> TmkTranslationGlobalConfig
}
```

各接口说明：

#### setAuth\(appId:secret:\)

- appId

    - 业务鉴权 App ID。

- secret

    - 业务鉴权 App Secret。

必填。

#### setOnlineAuthContext\(tenantId:externalUserId:installId:\)

- tenantId

    - 可选，租户标识。

- externalUserId

    - 可选，业务用户 ID。

    - 如果传入，则优先级高于 installId。

- installId

    - 可选，设备/安装实例 ID。

#### setDiagnosisConsoleEnabled\(\_:\)

- true：输出 SDK 控制台日志。

- false：关闭控制台日志。

#### setDiagnosisConfig\(\_:\)

- 设置诊断开关、等级、目录、音频采集、总容量和对话日志保留次数。

#### setDeviceModel(_:)

- 设置频道和房间业务请求的设备型号标识。构建后可通过 `deviceModel` 读取。
- 去除首尾 ASCII 空白后仅接受 ASCII 字母、数字、点、下划线和连字符。空值或非法值统一使用 `TmkTranslationGlobalConfig.defaultDeviceModel`（`"saas"`），适用于所有网络环境。
- Demo 与自动化测试可显式传入 `TmkTranslationGlobalConfig.testDeviceModel`（`"saas-test"`）标记流量。

#### setNetworkEnvironment\(\_:\)

- 设置预置环境。

#### setNetworkBaseURL\(\_:\)

- 设置自定义服务端地址。

- **优先级高于 setNetworkEnvironment\(\_:\)**。

#### setOfflineModelBaseURL\(\_:\)

- 设置自定义离线模型仓库根地址；传 nil、空字符串或非法地址时沿用当前环境原有默认下载源。

- 支持带端口和多级路径的 HTTP/HTTPS 地址，例如 `http://192.168.0.56:9999/tmk-models/v3.3/`；不能包含用户信息、query 或 fragment。

- 模型包路径按 `asr/{lang}.zip`、`mt/{src}2{dst}.zip`、`tts/{lang}.zip` 拼接。

#### setNetworkTimeout\(\_:\)

- 设置所有网络请求的统一超时时间（秒）。

- 作用于鉴权、建房、建通道、语言列表、音色更新等所有网络请求，以及对应的 watchdog 超时。

- 非有限值或小于等于 0 时忽略，回退默认 15 秒。

#### build\(\)

- 生成不可变的 TmkTranslationGlobalConfig。

---

## 支持语言接口

### 6\.1 获取语言列表（推荐）

获取在线 / 离线翻译当前支持的语言列表，用于驱动语言选择 UI。两个接口都依赖 sdkInit\(\_:\)、不依赖鉴权，内部带磁盘快照缓存：网络失败或服务端无增量时回退本地缓存。

```Plain Text
@discardableResult
public func getOnlineSupportedLanguages(
    version: String? = nil,
    _ callback: @escaping (Result<TmkLocaleListResponse, TmkTranslationError>) -> Void
) -> TmkSDKCancellable?

@discardableResult
public func getOfflineSupportedLanguages(
    version: String? = nil,
    _ callback: @escaping (Result<TmkLocaleListResponse, TmkTranslationError>) -> Void
) -> TmkSDKCancellable?
```

参数说明：

|参数|必填|说明|
|---|---|---|
|version|否|本地缓存版本号；不传时优先复用 SDK 已保存的版本号发起增量请求。|
|callback|是|完成回调，主线程触发；成功返回 TmkLocaleListResponse，失败返回统一 TmkTranslationError。|

返回值：TmkSDKCancellable?，可取消的请求句柄；创建失败时可能为 nil。

数据模型：

```Plain Text
public struct TmkLocaleListResponse: Equatable, Codable {
    public let version: String?              // 服务端配置版本号
    public let languages: [TmkLocaleLanguage]
    public var localeOptions: [TmkLocaleItem] // 展平并按 code 去重，可直接用于语言选择 UI
}

public struct TmkLocaleLanguage: Equatable, Codable {
    public let code: String        // 语言编码，例如 en
    public let displayName: String // 语言展示名称，例如 英语
    public let locales: [TmkLocaleItem] // 该语言下的地区/口音；离线配置可为空
}

public struct TmkLocaleItem: Equatable, Codable {
    public let code: String        // 地区/口音编码，例如 en-US
    public let displayName: String // 地区/口音展示名称，例如 美国
}
```

> localeOptions 会按 code 去重并保留首次出现顺序：服务端可能把同一 code（如粤语 zh\-HK）下发在多个语言分组下，去重后避免 UI 出现重复选项。
> 
> 

示例：

```Plain Text
// 在线语言列表
_ = TmkTranslationSDK.shared.getOnlineSupportedLanguages { result in
    switch result {
    case .success(let response):
        print(response.version ?? "-")
        print(response.localeOptions.map { "\($0.displayName)(\($0.code))" })
    case .failure(let error):
        print(error.message)
    }
}

// 离线语言列表
_ = TmkTranslationSDK.shared.getOfflineSupportedLanguages { result in
    if case .success(let response) = result {
        print(response.localeOptions.map(\.code))
    }
}
```

---

## 在线翻译：房间与通道

### 7\.1 房间相关类型

### TmkTranslationMessageTunnel（仅在线翻译使用）

```Plain Text
public enum TmkTranslationMessageTunnel: String, Equatable {
    case rtm
    case rtc
}
```

含义：

- rtm：通过 Agora RTM 接收识别/翻译文本。

- rtc：通过 Agora RTC stream message 接收识别/翻译文本。

一般建议使用 rtm。

说明：

- 该配置仅在线翻译使用。

- 离线翻译不使用 TmkTranslationMessageTunnel。

### TmkRoomScenario

```Plain Text
public enum TmkRoomScenario {
    case recognize
    case toText
    case toSpeech
}
```

含义：

- recognize：单 ASR，只输出识别文本。

- toText：ASR\+MT，输出文本翻译，不要求 TTS 语音合成。

- toSpeech：ASR\+MT\+TTS，输出识别文本、翻译文本和翻译音频。

实时翻译常用 toSpeech。

### TmkOnlineTranslateEngine

```Swift
public enum TmkOnlineTranslateEngine: Equatable, Sendable, CaseIterable {
    case automatic
    case fast
    case accurate
}
```

TmkTranslateDeliveryMode

```TypeScript
/// 翻译结果下发模式。
/// - **Note**: 控制服务端翻译文本的下发时机；标准对话与现场收听共用同一套语义。
**public** **enum** TmkTranslateDeliveryMode: String, Equatable, Sendable, CaseIterable {
    /// 默认下发策略：传空字符串，由服务端按当前默认策略处理。
    **case** `default` = ""
    /// 中间态下发：翻译过程中持续下发中间结果，时延更低。
    **case** partial
    /// 稳定态下发：仅在翻译稳定后下发，结果更完整。
    **case** stable
}
```

含义：

- automatic：由服务端自动选择在线翻译引擎。

- fast：快速模式。

- accurate：精准模式。

### TmkOnlineRecognizeEngine

```Swift
public enum TmkOnlineRecognizeEngine: Equatable, Sendable, CaseIterable {
    case `default`    // 不指定，由服务端决定识别链路
    case endToEnd     // 端到端引擎：语音同时到识别和翻译
    case threeStage   // 三段式引擎：识别、翻译到 TTS
}
```

含义：

- `default`：不指定识别引擎，由服务端决定（默认值）。
- `endToEnd`：端到端链路，语音直接完成识别和翻译，此时 `onlineTranslateEngine` 不参与。
- `threeStage`：三段式链路，还需配合 `onlineTranslateEngine` 决定翻译方式。

`onlineRecognizeEngine` 与 `onlineTranslateEngine` 的组合关系：

| 识别链路 | 翻译方式 | onlineRecognizeEngine | onlineTranslateEngine |
|---|---|---|---|
| E2E 端到端 | 内部翻译 | `.endToEnd` | 忽略 |
| 三段式 | 普通 MT | `.threeStage` | `.fast` |
| 三段式 | LLM | `.threeStage` | `.accurate` |

> 注：选择 `.endToEnd` 时房间采用端到端链路，`channel.updateTranslateEngine(_:)` 调用不会生效；选择 `.threeStage` 时需同时设置 `onlineTranslateEngine` 才能确定使用普通 MT 还是 LLM。

### TmkTranslationRoomDialogResponse

```Plain Text
public struct TmkTranslationRoomDialogResponse: Equatable, Sendable {
    public struct TranslationItem: Equatable, Sendable {
        public let locale: String
        public let subscribeUid: String
    }

    public struct SpeakerItem: Equatable, Sendable {
        public let channel: String
        public let locale: String
        public let connectUid: String
        public let subscribeUid: String
        public let speakerIdentityNo: String
    }

    public let connectUid: String
    public let roomNo: String
    public let speakerIdentityNo: String
    public let translationList: [TranslationItem]
    public let speakers: [SpeakerItem]
}
```

字段说明：

- connectUid

    - 当前用户连接 UID。

- roomNo

    - 服务端房间号。

- speakerIdentityNo

    - 说话人身份号。

- translationList

    - 目标语言订阅列表。

    - 每项的 subscribeUid 表示对应语言音频流的订阅 UID。

- speakers

    - 低延迟一对一对话的左右路 speaker 列表；标准对话场景下可能为空。

    - 每项包含左右路标识 channel、该路语言 locale、入会 UID connectUid、翻译音频订阅 UID subscribeUid 与说话人身份标识 speakerIdentityNo。

### TmkTranslationRoom

TmkTranslationRoom 是通道绑定的房间容器。在线 Room 包含服务端准备的 dialog 数据；离线 Room 只在本地创建，`channelDialogResponse` 为 `nil`。

公开属性：

- channelDialogResponse: TmkTranslationRoomDialogResponse?

    - 最近一次成功建房后的 dialog 快照。

- roomScenario: TmkRoomScenario

    - 当前房间业务场景。

- messageTunnel: TmkTranslationMessageTunnel（iOS 专有配置；Android 暂未提供对应接口）

    - 当前文本消息通道。

公开方法：

```Plain Text
public func closeRoom(completion: @escaping (Result<Void, TmkTranslationError>) -> Void) -> TmkSDKCancellable?
public func updateRoomLocale(sourceLocales: [String],
                             targetLocales: [String],
                             completion: @escaping (Result<Void, TmkTranslationError>) -> Void) -> TmkSDKCancellable?
public func updateTranslateEngine(_ translateEngine: TmkOnlineTranslateEngine = .automatic,
                                  completion: @escaping (Result<Void, TmkTranslationError>) -> Void) -> TmkSDKCancellable?
public func updateScenario(_ scenario: TmkRoomScenario,
                           completion: @escaping (Result<Void, TmkTranslationError>) -> Void) -> TmkSDKCancellable?
```

说明：

- 关闭当前房间。

- 只在在线翻译中使用。

- updateRoomLocale\(\.\.\.\) 用于运行中更新在线房间语言，在不重建房间的前提下生效。语言切换只影响切换后新建的气泡：正在进行的旧气泡会保留其创建时锁定的源/目标语言（旧气泡译文文本仍是旧语言，标签也应保持旧语言）；一对一场景下，sourceLocales 固定对应左声道、targetLocales 固定对应右声道，左右两侧气泡的源/目标语言方向各自正确。该接口的参数直接表示服务端左右路，不使用 TmkTranslationRoomConfig 的 sourceLang/targetLang 业务字段映射。业务侧无需为旧气泡手动纠正语言标签。

- updateTranslateEngine\(\.\.\.\) 用于运行中切换在线翻译引擎策略，回调在主线程触发；切换成功后通常对后续服务端处理生效。

- updateScenario\(\.\.\.\) 用于运行中切换在线房间能力，可在 \.recognize、\.toText、\.toSpeech 之间切换；业务侧应按新能力调整 UI、播放和结果展示。

### 7\.2 createTmkTranslationRoom\(\.\.\.\)

在线和离线均使用配置对象创建 Room：

```Plain Text
public struct TmkTranslationRoomConfig {
    public var mode: TranslationMode
    public var sourceLang: String
    public var targetLang: String
    public var roomScenario: TmkRoomScenario
    public var roomId: String?
    public var channelScenario: Scenario
    // iOS 专有配置；Android 暂未提供对应接口。
    public var messageTunnel: TmkTranslationMessageTunnel
    public var speakers: [TmkSpeaker]?
    public var onlineTranslateEngine: TmkOnlineTranslateEngine
    public var onlineRecognizeEngine: TmkOnlineRecognizeEngine
    public var translateMode: TmkTranslateDeliveryMode
    public var dialogConversationAudioMode: TmkDialogConversationAudioMode
    public var enableSensitiveWordRedaction: TmkSensitiveWordRedactionOption?
    public var offlineBubbleLengthSplitEnabled: Bool // 默认 false
    public var offlineBubbleLengthSplitThreshold: Int // 默认 60；原值保留，非正值不触发长度分泡

    public init(
    mode: TranslationMode,
    sourceLang: String = "en-US",
    targetLang: String = "zh-CN",
    roomScenario: TmkRoomScenario = .toSpeech,
    roomId: String? = nil,
    channelScenario: Scenario = .listen,
    messageTunnel: TmkTranslationMessageTunnel = .rtm,
    speakers: [TmkSpeaker]? = nil,
    onlineTranslateEngine: TmkOnlineTranslateEngine = .automatic,
    onlineRecognizeEngine: TmkOnlineRecognizeEngine = .default,
    translateMode: TmkTranslateDeliveryMode = .default,
    dialogConversationAudioMode: TmkDialogConversationAudioMode = .standard,
    enableSensitiveWordRedaction: TmkSensitiveWordRedactionOption? = .enabled,
    offlineBubbleLengthSplitEnabled: Bool = false,
    offlineBubbleLengthSplitThreshold: Int = 60
    )
}

public func createTmkTranslationRoom(
    config: TmkTranslationRoomConfig,
    _ callback: @escaping CreateRoomCallback
) -> TmkSDKCancellable?
```

当 `channelScenario` 为 `.oneToOne` 时，配置中的 `sourceLang` 表示右路/对方语言，`targetLang` 表示左路/本机语言；SDK 建房时映射为 `left = targetLang`、`right = sourceLang`。双声道 PCM 的左路应对应 `targetLang`，右路应对应 `sourceLang`，业务侧无需手动交换字段。

`mode = .online` 时 SDK 创建在线 Room；`mode = .offline` 时 SDK 仅创建供离线 Channel 绑定的本地 Room，不请求在线建房。`messageTunnel` 是 iOS 专有的在线配置，离线模式忽略它。

`offlineBubbleLengthSplitEnabled` 与 `offlineBubbleLengthSplitThreshold` 仅用于离线收听和一对一。默认关闭，阈值默认 `60`；SDK 原样保存显式整数，任意正值按原值比较，`<= 0` 不触发长度分泡。`10...500` 仅为 Demo 滑块范围。开启后长度严格超过阈值，在 SDK 已确认的稳定断句边界分泡，不按任意字符位置截断。创建离线通道时需通过 `setRoom(room)` 传入配置后的本地 Room；修改配置后需重新创建房间和通道。关闭开关不影响识别结束、停止等既有收尾条件。

TmkDialogConversationAudioMode 用于在线一对一对话音频模式：

|枚举|说明|
|---|---|
|standard|标准一对一对话音频模式|
|lowLatency|低延迟一对一对话音频模式，适合双方长时间连续说话、翻译和播报|

TmkSensitiveWordRedactionOption 用于控制客户端可见文本的敏感词脱敏，实际语种和词库由 Vocat 配置决定：

|枚举|请求值|
|---|---|
|enabled|true|
|disabled|false|

默认值为 `.enabled` 并下发 `true`；显式设置为 `nil` 时不下发字段，保持服务端默认行为。该字段同时用于 `room/dialog` 和 `room/mono-dialog`。

参数说明：

- sourceLang

    - 源语言代码，例如 zh\-CN。在 `.oneToOne` 场景中表示右路/对方语言。

- targetLang

    - 目标语言代码，例如 en\-US。在 `.oneToOne` 场景中表示左路/本机语言。

- roomScenario

    - 房间业务场景，通常使用 \.toSpeech。

- roomId

    - 可选业务房间号。

    - 传 nil 时由服务端生成。

- channelScenario

    - 通道场景。

    - 常用值：\.listen、\.oneToOne。

- messageTunnel

    - 文本消息通道。

- speakers

    - 在线建房时初始 TTS 音色。

    - 传 nil 时使用服务端默认音色策略。

- onlineTranslateEngine

    - 在线翻译引擎策略。

    - \.automatic 表示由服务端自动选择。

- callback

    - 建房结果回调。

    - 成功：\.success\(TmkTranslationRoom\)，此时 Room 已包含创建通道所需的 dialog 数据。

    - 失败：\.failure\(TmkTranslationError\)。

返回值：

- 无。

- 不要从立即返回值获取 Room；必须在 callback 成功分支中拿到 Room 后再创建通道。

说明：

- 在线翻译必须先建房，再创建通道。

- 建房时 `roomScenario` 决定初始在线房间能力：\.recognize 为单 ASR，\.toText 为 ASR\+MT 文本输出，\.toSpeech 为 ASR\+MT\+TTS 语音输出。

- 建房时 `onlineTranslateEngine` 决定初始在线翻译引擎策略；运行中通过 `channel.updateTranslateEngine(...)` 切换。

- 在线一对一的通道音频模式来自 TmkTranslationRoomConfig\.dialogConversationAudioMode；离线一对一的通道音频模式来自 TmkTranslationChannelConfig\.Builder\.setChannelAudioMode\(\.\.\.\)。

- SDK 不再返回半成品 Room，避免业务侧在 dialog 数据未准备好时误用。

- 建房请求完成前 SDK 内部会临时持有 Room，调用方无需为了等待回调额外强引用 Room。

- 回调在主线程触发。

示例（推荐使用 TmkTranslationRoomConfig）：

```Plain Text
let roomConfig = TmkTranslationRoomConfig(
    mode: .online,
    sourceLang: "zh-CN",
    targetLang: "en-US",
    roomScenario: .toSpeech,
    channelScenario: .listen
)

TmkTranslationSDK.shared.createTmkTranslationRoom(config: roomConfig) { result in
    switch result {
    case .success(let room):
        print(room.channelDialogResponse?.roomNo ?? "-")
    case .failure(let error):
        print(error.message)
    }
}
```

---

## 通道配置 TmkTranslationChannelConfig

### 8\.1 Scenario

```Plain Text
public enum Scenario {
    case presentation
    case listen
    case oneToOne
    case listenFar
}
```

说明：

- listen

    - 收听模式，单声道输入。

- oneToOne

    - 一对一模式，双声道输入。

- presentation、listenFar

    - 兼容保留场景，是否启用以具体业务配置为准。

### 8\.2 TranslationMode

```Plain Text
public enum TranslationMode {
    case offline
    case online
    case auto
    case mix
}
```

说明：

- offline：离线翻译。

- online：在线翻译。

- auto：自动选择。

- mix：离线 \+ 在线混合。

注意：

- 当前 SDK 实现中，auto 和 mix 会落到在线引擎执行。

- 对外接入时，如果需要明确行为，建议优先使用 \.online 或 \.offline。

### 8\.3 EngineType

```Plain Text
public enum EngineType {
    case offline
    case online
}
```

用于识别当前通道实际使用的引擎类型。

### 8\.4 TmkTranslationPlaybackAudioDataMode

```Plain Text
public enum TmkTranslationPlaybackAudioDataMode {
    case audioFrameDelegate
    case pullPlaybackAudioFrameRawData
}
```

说明：

- audioFrameDelegate

    - 使用音频帧代理方式获取下行音频。

- pullPlaybackAudioFrameRawData

    - 使用主动拉取方式获取下行音频。

### 8\.5 TmkTranslationPlaybackAudioPullConfig

```Plain Text
public struct TmkTranslationPlaybackAudioPullConfig {
    public let intervalMs: Int
    public let lengthInByte: Int?

    public init(intervalMs: Int = 10, lengthInByte: Int? = nil)
}
```

字段说明：

- intervalMs

    - 拉取周期，单位毫秒。

    - 默认 10。

- lengthInByte

    - 每次拉取的字节数。

    - nil 表示由 SDK 自动计算。

### 8\.6 TmkTranslationChannelConfig\.Builder

```Plain Text
public final class Builder {
    public init()
    public func setRoom(_ room: TmkTranslationRoom) -> Builder
    public func setMode(_ mode: TranslationMode) -> Builder
    public func setScenario(_ scenario: Scenario) -> Builder
    public func setSourceLang(_ langCode: String) -> Builder
    public func setTargetLang(_ langCode: String) -> Builder
    public func setSampleRate(_ sampleRate: Int) -> Builder
    public func setChannelNum(_ channels: Int) -> Builder
    public func setPlaybackAudioDataMode(_ mode: TmkTranslationPlaybackAudioDataMode) -> Builder
    public func setPlaybackAudioPullConfig(_ config: TmkTranslationPlaybackAudioPullConfig) -> Builder
    public func setTTSAudioCallbackThread(_ thread: TmkTTSAudioCallbackThread) -> Builder
    public func setMessageTunnel(_ tunnel: TmkTranslationMessageTunnel) -> Builder
    public func setModelRootDirectory(_ directory: String) -> Builder
    public func setSpeakers(_ speakers: [TmkSpeaker]) -> Builder
    public func setChannelAudioMode(_ mode: TmkChannelAudioMode) -> Builder
    public func setTranslateMode(_ mode: TmkTranslateDeliveryMode) -> Builder
    public func setRoomScenario(_ roomScenario: TmkRoomScenario) -> Builder
    public func build() -> TmkTranslationChannelConfig
}
```

各接口说明：

#### setRoom\(\_:\)

- 在线翻译必填。

- 离线翻译也必须设置由 `createTmkTranslationRoom(config:)` 返回的本地 Room。

#### setMode\(\_:\)

- 设置翻译模式，通常使用 \.online 或 \.offline。

#### setScenario\(\_:\)

- 设置通道场景。

- 收听模式一般传 \.listen。

- 一对一一般传 \.oneToOne。

#### setSourceLang\(\_:\) / setTargetLang\(\_:\)

- 设置源语言和目标语言代码。

- 在线通常使用 BCP\-47 代码，例如 zh\-CN、en\-US。

- 离线通常使用短码，例如 zh、en。

#### setSampleRate\(\_:\)

- 设置输入 PCM 采样率。

- 当前 SDK 与 Demo 主流程以 16000 为准。

- 其他采样率暂未完成完整兼容性验证，正式接入建议优先使用 16000。

#### setChannelNum\(\_:\)

- 设置输入 PCM 通道数。

- 1：单声道。

- 2：双声道。

#### setPlaybackAudioDataMode\(\_:\)

- 设置下行音频获取方式。

#### setPlaybackAudioPullConfig\(\_:\)

- 设置播放音频拉取参数。

- 该配置是否生效，取决于当前引擎与音频输出模式；接入时不要将其视为所有场景都必然生效的控制项。

#### setTTSAudioCallbackThread\(\_:\)

设置 TTS PCM 的 `onAudioDataReceive` 回调线程，参数类型为 `TmkTTSAudioCallbackThread`。不调用时保持 `.main`。

|取值|行为|
|---|---|
|`.main`|默认值，在主线程回调 PCM|
|`.background`|由 SDK 为当前通道创建串行后台队列，按提交顺序回调 PCM|

在原有通道 Builder 上设置该选项，其他配置和 listener 接入保持不变：

```swift
let channelConfigBuilder = TmkTranslationChannelConfig.Builder()
    .setTTSAudioCallbackThread(.background)
```

该配置适用于在线和离线通道，只影响 TTS PCM 回调，不改变识别、翻译、状态、事件和错误回调线程。后台 PCM 与主线程回调可能并发，共享状态应做好同步，UI 更新须切回主线程；无需传入或管理 SDK 的后台队列。

#### setMessageTunnel\(\_:\)

- 设置文本消息通道。

- 仅在线翻译生效，离线翻译会忽略该配置。

- 默认使用房间上的 messageTunnel。

#### setModelRootDirectory\(\_:\)

- 仅离线翻译需要设置。

- 传模型根目录绝对路径。

#### setSpeakers\(\_:\)

- 设置在线/离线 TTS 音色。

- 不调用时使用 SDK 默认音色。

- 收听模式通常只设置 \.left 声道。

- 一对一模式可分别设置 \.left 和 \.right 声道。

```Plain Text
let speakers = [
    TmkSpeaker(channel: .left, gender: .female),
    TmkSpeaker(channel: .right, gender: .male)
]
```

#### setChannelAudioMode\(\_:\)

- 设置离线一对一通道音频模式。

- \.standard：默认值，左右声道混成立体声输出。

- \.lowLatency：按单声道输出，适合业务侧自行管理播放声道的场景。

- 离线收听模式固定按单声道输出。

- 在线一对一通道音频模式以创建房间时的 TmkTranslationRoomConfig\.dialogConversationAudioMode 为准。

#### setTranslateMode\(\_:\)

- 设置离线通道翻译下发模式。

- \.partial：中间态下发，持续输出未成句的中间结果（isFinal=false），时延更低。

- \.stable / \.default：断句成句后下发，结果更完整。

- 仅离线引擎消费；在线引擎忽略此字段（在线由建房时 translateMode 决定）。

- 运行时可通过 channel\.updateTranslateMode\(\_:completion:\) 切换。

#### setRoomScenario\(\_:\)

- 设置离线能力档位，控制离线引擎按需加载哪些模型：

    - \.recognize：仅 ASR，只输出识别文本，不加载 MT/TTS 模型。

    - \.toText：ASR\+MT，输出识别和翻译文本，不加载 TTS 模型。

    - \.toSpeech：完整链路（默认），ASR\+MT\+TTS 全部加载。

- 仅离线引擎消费；在线引擎忽略（在线由建房/updateScenario 服务端裁剪）。

- 运行时可通过 channel\.updateScenario\(\_:completion:\) 切换。

构建后的 `TmkTranslationChannelConfig` 使用只读 `sampleRate`、`channelNum`、`roomScenario` 获取对应配置。

#### build\(\)

- 构建不可变的 TmkTranslationChannelConfig。

### 8\.6\.1 音色与离线输出通道模型

#### TmkSpeaker

```Plain Text
public enum TmkSpeakerChannel: String {
    case left
    case right
}

public enum TmkSpeakerGender: String {
    case male
    case female
}

public struct TmkSpeaker {
    public let channel: TmkSpeakerChannel
    public let gender: TmkSpeakerGender
}
```

### 8\.7 创建通道接口（在线/离线统一入口）

```Plain Text
public func createTranslationChannel(
    _ config: TmkTranslationChannelConfig,
    listener: TmkTranslationListener?,
    callback: @escaping CreateChannelCallback
) -> TmkSDKCancellable?
```

参数说明：

- config

    - 通道配置对象。

- listener

    - 创建前传入的监听器。

- callback

    - 通道创建结果回调。

返回值：

- 返回 `TmkSDKCancellable?`。业务方可以忽略返回值；需要取消尚未完成的创建时调用 `cancel()`。

- 创建成功后，通过 callback\(\.success\(TmkTranslationChannel\)\) 返回通道对象。

说明：

- 在线和离线都通过该接口创建通道。

- SDK 会根据 config\.mode 选择实际引擎：

    - mode = \.online：在线引擎

    - mode = \.offline：离线引擎

- 创建时传入 `listener`；SDK 会在创建成功后自动启动通道。

- 创建新通道前会先释放当前旧通道；若新通道创建失败或被取消，旧通道不会恢复。

- 取消只阻止尚未完成的后续动作和回调，并释放已经构造的新通道；已经完成的创建结果不会被撤销。

### 8\.8 在线通道创建示例

#### 收听模式

```Plain Text
let config = TmkTranslationChannelConfig.Builder()
    .setRoom(room)
    .setScenario(.listen)
    .setMode(.online)
    .setSourceLang("zh-CN")
    .setTargetLang("en-US")
    .setSampleRate(16_000)
    .setChannelNum(1)
    .build()

TmkTranslationSDK.shared.createTranslationChannel(config, listener: self) { result in
    switch result {
    case .success(let channel):
        self.channel = channel
    case .failure(let error):
        print(error.message)
    }
}
```

#### 一对一模式

```Plain Text
let config = TmkTranslationChannelConfig.Builder()
    .setRoom(room)
    .setScenario(.oneToOne)
    .setMode(.online)
    .setSourceLang("zh-CN")
    .setTargetLang("en-US")
    .setSpeakers([
        TmkSpeaker(channel: .left, gender: .female),
        TmkSpeaker(channel: .right, gender: .male)
    ])
    .setSampleRate(16_000)
    .setChannelNum(2)
    .build()

TmkTranslationSDK.shared.createTranslationChannel(config, listener: self) { result in
    switch result {
    case .success(let channel):
        self.channel = channel
    case .failure(let error):
        print(error.message)
    }
}
```

---

## 离线模型管理

离线翻译并不是“零前置条件即可直接使用”。在正式使用离线翻译前，至少需要满足以下条件：

1. 已成功调用 `verifyAuth(.offline, callback)`。

2. 当前账号已开通离线翻译能力，即 isOfflineTranslationSupported\(\) 返回 true。

3. 所需离线模型曾下载成功，且本地文件仍然完整可用。

切换 `setOfflineModelBaseURL` 后，当前语言对所需包会进入 `needsUpdate` 并重新下载。新包先解压到临时目录，经过响应长度（服务端提供时）、ZIP 条目大小/CRC、Zip Slip 和模型关键文件校验后，才逐包替换旧目录；失败时旧模型目录不被覆盖。当前服务端不提供 SHA-256，因此这些检查不能证明下载源真实性。使用内网 HTTP 地址时，宿主 App 需配置相应 ATS 策略，正式环境建议使用 HTTPS。

### 9\.1 默认离线模型目录

```Plain Text
public func defaultOfflineModelRootDirectory() -> String
public func defaultOfflineModelRootDirectoryURL() -> URL
```

说明：

- 返回 SDK 默认离线模型目录（Documents/tmkOfflineModel）。

- 业务方不传 modelRootDirectory 时，相关离线接口会使用该目录。

### 9\.2 downloadOfflineModels\(\.\.\.\)

```Plain Text
public func downloadOfflineModels(
    srcLang: String,
    dstLang: String,
    modelRootDirectory: String? = nil,
    scenario: Scenario = .oneToOne,
    needMt: Bool = true,
    needTts: Bool = true,
    listener: TmkOfflineModelDownloadListener?
)
```

参数说明：

- srcLang

    - 源语言代码，例如 zh。

- dstLang

    - 目标语言代码，例如 en。

- modelRootDirectory

    - 模型根目录。

    - nil 时使用默认目录。

- scenario

    - \.listen 或 \.oneToOne。

- needMt

    - 是否下载 MT 模型。

- needTts

    - 是否下载 TTS 模型。

- listener

    - 下载监听器。

### 9\.3 cancelOfflineModelDownload\(\)

```Plain Text
public func cancelOfflineModelDownload()
```

说明：

- 取消当前正在进行的离线模型下载。

### 9\.4 getOfflineModelPackageInfos\(\.\.\.\)

```Plain Text
public func getOfflineModelPackageInfos(
    srcLang: String,
    dstLang: String,
    modelRootDirectory: String? = nil,
    scenario: Scenario = .oneToOne,
    needMt: Bool = true,
    needTts: Bool = true
) -> [TmkOfflineModelPackageInfo]
```

说明：

- 获取指定语言对在当前场景下的离线模型包清单与状态。

- 可用于下载前展示包列表，或用于模型状态诊断。

### 9\.5 模型就绪检查接口

```Plain Text
public func isOfflineModelReady(
    srcLang: String,
    dstLang: String,
    modelRootDirectory: String? = nil,
    scenario: Scenario = .oneToOne,
    needMt: Bool = true,
    needTts: Bool = true
) -> Bool
```

```Plain Text
public func isAsrModelReady(langCode: String, modelRootDirectory: String? = nil) -> Bool
public func isMtModelReady(srcLang: String, dstLang: String, modelRootDirectory: String? = nil) -> Bool
public func isTtsModelReady(langCode: String, modelRootDirectory: String? = nil) -> Bool
public func isTtsDataReady(modelRootDirectory: String? = nil) -> Bool
```

```Plain Text
public func checkOfflineModelReadyAsync(
    srcLang: String,
    dstLang: String,
    modelRootDirectory: String? = nil,
    scenario: Scenario = .oneToOne,
    needMt: Bool = true,
    needTts: Bool = true,
    callbackQueue: DispatchQueue = .main,
    completion: @escaping OfflineModelReadyCallback
)
```

说明：

- isOfflineModelReady\(\.\.\.\)

    - 校验当前语言对在指定场景下所需资源是否都已就绪。

- checkOfflineModelReadyAsync\(\.\.\.\)

    - 异步执行离线模型就绪检查。

    - 推荐在页面初始化或 UI 交互链路中优先使用，避免同步目录扫描导致主线程卡顿。

    - App 在 SDK 外部下载、替换或解压模型文件后，应优先调用该接口；它会重新检查当前文件系统并刷新后续同步查询使用的就绪状态缓存。

    - isOfflineModelReady\(\.\.\.\) 是当前能力快照，不应用作外部落盘后即时结果的唯一依据。

- 其余接口用于单项模型检查。

### 9\.6 离线场景所需模型说明

#### 收听模式 Scenario\.listen

以 zh \-\> en 为例，通常需要：

- asr/zh

- mt/zh2en

- tts/en

- tts/tmk\-tts\-data

#### 一对一模式 Scenario\.oneToOne

以 zh \<\-\> en 为例，通常需要：

- asr/zh

- asr/en

- mt/zh2en

- mt/en2zh

- tts/zh

- tts/en

- tts/tmk\-tts\-data

### 9\.7 离线通道创建示例（统一接口）

#### 离线收听

```Plain Text
let roomConfig = TmkTranslationRoomConfig(
    mode: .offline,
    sourceLang: "zh",
    targetLang: "en",
    roomScenario: .toSpeech,
    channelScenario: .listen
)
TmkTranslationSDK.shared.createTmkTranslationRoom(config: roomConfig) { result in
    guard case let .success(room) = result else { return }
    let config = TmkTranslationChannelConfig.Builder()
        .setRoom(room)
        .setMode(.offline)
        .setScenario(.listen)
        .setSourceLang("zh")
        .setTargetLang("en")
        .setSampleRate(16_000)
        .setChannelNum(1)
        .setRoomScenario(.toSpeech)
        .setModelRootDirectory(modelRootDirectory)
        .build()
    TmkTranslationSDK.shared.createTranslationChannel(config, listener: self) { result in
        if case let .success(channel) = result { self.channel = channel }
    }
}
```

#### 离线一对一

```Plain Text
let roomConfig = TmkTranslationRoomConfig(
    mode: .offline,
    sourceLang: "zh",
    targetLang: "en",
    roomScenario: .toSpeech,
    channelScenario: .oneToOne
)
TmkTranslationSDK.shared.createTmkTranslationRoom(config: roomConfig) { result in
    guard case let .success(room) = result else { return }
    let config = TmkTranslationChannelConfig.Builder()
        .setRoom(room)
        .setMode(.offline)
        .setScenario(.oneToOne)
        .setSourceLang("zh")
        .setTargetLang("en")
        .setSpeakers([
            TmkSpeaker(channel: .left, gender: .female),
            TmkSpeaker(channel: .right, gender: .male)
        ])
        .setChannelAudioMode(.standard)
        .setSampleRate(16_000)
        .setChannelNum(2)
        .setRoomScenario(.toSpeech)
        .setModelRootDirectory(modelRootDirectory)
        .build()
    TmkTranslationSDK.shared.createTranslationChannel(config, listener: self) { result in
        if case let .success(channel) = result { self.channel = channel }
    }
}
```

说明：

- \.setSpeakers\(\.\.\.\) 只覆盖传入声道的音色；不传时使用 SDK 默认音色。

- `setChannelAudioMode(.standard)` 是离线一对一默认的标准输出模式，适合直接播放立体声 TTS。

- 如业务侧希望自行合成播放声道，可设置 \.setChannelAudioMode\(\.lowLatency\) 后按 Result\.extraData\["channel"\] 管理音频来源。

---

## 通道对象 TmkTranslationChannel

TmkTranslationChannel 表示一个正在工作的翻译通道。

### 10\.1 pushStreamAudioData\(\_:channelCount:extraChunk:\)

```Plain Text
public func pushStreamAudioData(_ data: Data, channelCount: Int, extraChunk: Data? = nil)
```

参数说明：

- data

    - 输入 PCM 数据。

- channelCount

    - 输入通道数。

    - 1：单声道。

    - 2：双声道。

- extraChunk

    - 附加透传数据。

    - 一般传 nil。

此外提供按声道推流的重载，用于低延迟一对一场景指定 PCM 所属的左右路：

```Plain Text
public func pushStreamAudioData(_ data: Data, speakerChannel: TmkSpeakerChannel, extraChunk: Data? = nil)
```

- speakerChannel

    - 指定该段 PCM 属于哪一路说话人（\.left / \.right）。

### 10\.2 生命周期方法

```Plain Text
public func release()
```

说明：

- release\(\)

    - 释放通道资源。

    - 如需再次使用，按“创建 Room → 创建 Channel”流程重新创建。

    - 页面退出、切换房间或切换语言对时，优先通过 TmkTranslationSDK\.shared\.releaseChannel\(\) 释放当前会话，避免只释放通道而遗漏房间关闭。

### 10\.3 状态与能力查询

```Plain Text
public func currentRuntimeState() -> TmkTranslationChannelStateSnapshot
public func getTranslationMode() -> TranslationMode
public func getScenario() -> Scenario
public func getChannelEngineType() -> EngineType
public func setTranslationListener(_ listener: TmkTranslationListener)
```

说明：

- currentRuntimeState\(\)

    - 获取当前通道状态快照。

- getTranslationMode\(\)

    - 获取创建通道时配置的翻译模式。

- getScenario\(\)

    - 获取创建通道时配置的场景。

- getChannelEngineType\(\)

    - 获取当前通道实际使用的引擎类型。

- setTranslationListener\(\_:\)

    - 动态设置监听器。

### 10\.4 运行中更新能力

```Plain Text
public func updateLanguages(sourceLang: String, targetLang: String)

@discardableResult
public func updateLanguages(
    sourceLang: String,
    targetLang: String,
    completion: @escaping (Result<Void, TmkTranslationError>) -> Void
) -> TmkSDKCancellable?

@discardableResult
public func updateRoomLocale(
    sourceLocales: [String],
    targetLocales: [String],
    completion: @escaping (Result<Void, TmkTranslationError>) -> Void
) -> TmkSDKCancellable?

public func updateTranslateMode(
    _ mode: TmkTranslateDeliveryMode,
    completion: @escaping (Result<Void, TmkTranslationError>) -> Void
) -> TmkSDKCancellable?

@discardableResult
public func updateTranslateEngine(
    _ translateEngine: TmkOnlineTranslateEngine = .automatic,
    completion: @escaping (Result<Void, TmkTranslationError>) -> Void
) -> TmkSDKCancellable?

@discardableResult
public func updateScenario(
    _ scenario: TmkRoomScenario,
    completion: @escaping (Result<Void, TmkTranslationError>) -> Void
) -> TmkSDKCancellable?

@discardableResult
public func updateSpeaker(
    speakers: [TmkSpeaker],
    callback: @escaping (Result<Void, TmkTranslationError>) -> Void
) -> TmkSDKCancellable?
```

说明：

- updateLanguages\(sourceLang:targetLang:\)

    - 同步更新内部语言字段，不发起任何网络请求或模型切换，主要供兼容旧逻辑使用。

- updateLanguages\(sourceLang:targetLang:completion:\)

    - 异步切换通道语言，在线/离线统一入口。

    - 在线场景：向服务端发送语言切换指令，有超时；返回真句柄，可取消。

    - 离线场景：流式切换，不销毁/重建整体 pipeline，不打断正在进行的流；源语言变化时立即重建 ASR，目标语言变化时下一段懒切换 MT/TTS（单实例）；切换近乎瞬时，不加超时，返回 no-op 句柄（cancel 无副作用）。

    - 切换成功后写回内部语言字段；失败时不写回，避免 UI 与底层状态不一致。

- updateRoomLocale\(sourceLocales:targetLocales:completion:\)

    - 更新通道的语言集合。在线通道将集合提交给服务端；离线通道每侧仅支持一个语言编码。

    - 收听等单语言切换场景优先使用 `updateLanguages(sourceLang:targetLang:completion:)`，与两端 Demo 的调用方式一致。

- updateTranslateMode\(\_:completion:\)

    - 运行时切换翻译下发模式（partial/stable）。

    - 仅离线通道支持：切换近乎瞬时，不重建 pipeline；切到 stable 会立即停发中间态，切到 partial 下一段起生效。

    - 离线底层不具备中途取消能力，返回 `nil`；调用方仍通过 completion 获取最终结果。

    - 在线通道：回调 \.failure\(\.engineNotSupported\)。

- updateTranslateEngine\(\_:completion:\)

    - 运行时切换在线翻译引擎；离线通道回调 `engineNotSupported`。

    - 成功后对后续服务端处理生效。返回值可取消尚未完成的网络请求；已经生效的服务端动作不会回滚。

- updateScenario\(\_:completion:\)

    - 运行时切换能力档位（\.recognize / \.toText / \.toSpeech），在线/离线统一入口。

    - 在线场景：向服务端发送 updateScenario 指令，有超时；返回真句柄，可取消。

    - 离线场景：升档前校验目标档位所需模型是否就绪（未就绪回 offlineModelNotReady），就绪则按需补建 MT/TTS；降档立即释放不再需要的 MT/TTS；ASR 全程常驻不打断流。成功后写回 config 的 capabilityTier，供 stop→start 重启时沿用。

    - 离线场景返回 `nil`，表示底层操作不可取消；不影响 completion 的成功或失败回调。

- updateSpeaker\(speakers:callback:\)

    - 更新当前通道 TTS 音色。

    - 在线通道会同步更新房间 TTS 配置；离线通道会更新本地引擎音色。

    - speakers 的声道规则与 TmkTranslationChannelConfig\.Builder\.setSpeakers\(\_:\) 一致。

    - callback 会返回设置结果；返回的 TmkSDKCancellable? 仅能取消尚未执行的设置任务，已生效的音色不会回滚。

---

## 监听器与回调数据

### 11\.1 TmkTranslationListener

```Plain Text
public protocol TmkTranslationListener: AnyObject {
    func onRecognized(from engine: AbstractChannelEngine, result: TmkResult<String>, isFinal: Bool)
    func onTranslate(from engine: AbstractChannelEngine, result: TmkResult<String>, isFinal: Bool)
    func onAudioDataReceive(from engine: AbstractChannelEngine, result: TmkResult<String>, data: Data, channelCount: Int)
    func onError(_ error: TmkTranslationError)
    func onError(code: Int, message: String)
    func onEvent(name: String, args: Any?)
    func onStateChanged(from engine: AbstractChannelEngine, snapshot: TmkTranslationChannelStateSnapshot)
}
```

回调线程：

- 默认 `.main` 时，TmkTranslationListener 的所有回调均在主线程执行。
- 设置 `setTTSAudioCallbackThread(.background)` 后，在线和离线通道仅 TTS PCM 的 `onAudioDataReceive` 在 SDK 串行后台队列执行；其他 listener 回调仍在主线程。后台回调中更新 UI 须切回主线程。

各回调说明：

### onRecognized\(\.\.\.\)

- 识别结果回调。

- result\.data：识别文本。iOS 离线模式下为当前句的文本：`isFinal=false` 时是尚未确认的尾部，`isFinal=true` 时是本次确认的句子。确认后的前文不再包含在后续结果中；使用 `bubble_id` 聚合多句、`chunk_id` 定位当前句。

- isFinal 可能取值：

    - false：增量识别结果，后续还可能继续回调。

    - true：iOS 离线模式下表示当前句已确认；整段结束由 `offline_bubble_end` 表示。

- result\.isLast：当前结果对象中的结束标记，通常与 isFinal 含义保持一致。

- result\.srcCode / result\.dstCode：当前通道的源语言与目标语言代码。

- result\.extraData 字段与可能取值（按当前 SDK 实现）：

|key|类型|可能取值/说明|出现场景|
|---|---|---|---|
|trace\_id|String|链路追踪 ID；未启用 trace 时可能不存在|在线/离线|
|bubble\_id|String|文本气泡 ID；在线来自服务端，离线由 SDK 独立生成|在线/离线|
|chunk\_id|String|文本分片 ID；在线来自服务端，离线由 SDK 生成|在线/离线|
|channel|String|常见：left、right、1（离线收听）|在线/离线|
|kind|String|origin|离线|
|state|String|partial、completed|离线|
|text|String|当前识别文本（通常与 result\.data 一致）|离线|
|offset|Int64|本段 ASR 语音在音频流中的起始偏移（纳秒）；服务端未下发时不存在|在线/离线|
|duration|Int64|本段 ASR 语音时长（纳秒）；服务端未下发时不存在|在线/离线|

注意：extraData 字段按事件和模式动态出现，不保证全部存在。offset/duration 仅 ASR 识别回调携带，MT 翻译回调（onTranslate）不包含此字段。

### onTranslate\(\.\.\.\)

- 翻译结果回调。

- result\.data：翻译文本。

- isFinal 可能取值：

    - false：增量翻译结果。

    - true：本段翻译最终结果。

- result\.extraData 字段与可能取值（按当前 SDK 实现）：

|key|类型|可能取值/说明|出现场景|
|---|---|---|---|
|trace\_id|String|链路追踪 ID；未启用 trace 时可能不存在|在线/离线|
|bubble\_id|String|文本气泡 ID；在线来自服务端，离线由 SDK 独立生成|在线/离线|
|chunk\_id|String|文本分片 ID；在线来自服务端，离线由 SDK 生成|在线/离线|
|channel|String|常见：left、right、1（离线收听）|在线/离线|
|kind|String|translation|离线|
|state|String|partial、completed|离线|
|text|String|当前翻译文本（通常与 result\.data 一致）|离线|

注意：extraData 字段按事件和模式动态出现，不保证全部存在。

### onAudioDataReceive\(\.\.\.\)

- 翻译后的 PCM 音频回调。

- data：原始 PCM16LE 音频数据。

- channelCount 可能取值：

    - 1：单声道。

    - 2：双声道。

- result\.data 当前通常是描述性文本，不建议业务方依赖其固定内容。

- result\.extraData 字段与可能取值（按当前 SDK 实现）：

|key|类型|可能取值/说明|出现场景|
|---|---|---|---|
|uid|UInt|音频来源 UID|在线|
|trace\_id|String|链路追踪 ID；未启用 trace 时可能不存在|离线|
|bubble\_id|String|文本气泡 ID；离线由 SDK 独立生成|离线|
|chunk\_id|String|文本分片 ID；离线由 SDK 生成|离线|
|channel|String|1（离线收听）或 left/right（离线一对一）|离线|
|audio\_route|TmkTranslatedAudioRoute|一对一低延迟单声道 TTS 所属翻译通道（left/right）；双声道 TTS 为 stereo|在线/离线|
|speaker\_channel|String|在线一对一低延迟 TTS 的原始说话侧；用于诊断或关联来源，不用于决定本机播放哪一路翻译音频|在线|

在线一对一低延迟模式应使用 `audio_route` 选择本机播放的翻译通道；`speaker_channel` 不应替代或反转该选择。`audio_route` 为 `stereo` 时，PCM 同时包含左右两路，应按业务选择拆分后播放。

### onError\(\_:\)

- SDK 统一错误回调。

- error\.code：统一错误码。

- error\.category 常见取值：caller、network、rtcRtm、audio、state、internal。

- error\.message：对外可读的错误描述。

### onError\(code:message:\)

- 兼容旧接口的错误回调。

- 默认实现会由 onError\(\_:\) 自动桥接。

### onEvent\(name:args:\)

SDK 托管 VAD 在 Listen/1v1 通过 `vad_state_changed` 通知语音起止。args 为字典，`segmentId` 标识本地语段，`channel` 为输入路 1 或 2，`state` 为 start 或 end，`timeMs` 为单调毫秒时间，`reason` 指明自然边界、取消或输入缺口。start 时间已补偿 240ms。宿主可按语段更新 UI，SDK 内部独立完成 trace 统计。


- 通用事件回调。

- name 为事件名。

- args 通常为 TmkResult\<String\>，也可能为 nil。

- 当 args 为 TmkResult\<String\> 时，可通过 result\.extraData 获取事件扩展字段。

常见在线事件：

|事件名|含义|args 常见内容|
|---|---|---|
|online\_stream\_message\_parsed|在线识别/翻译流消息解析完成|TmkResult\<String\>|
|online\_audio\_metadata|在线音频链路元数据事件|TmkResult\<String\> 或 nil|
|online\_recognition\_failure|在线识别失败|TmkResult\<String\> 或 nil|
|online\_notification|在线通知事件|TmkResult\<String\> 或 nil|
|online\_tts\_state|在线 TTS 状态变化，可用于播放高亮|TmkResult\<String\> 或 nil|
|online\_bubble\_end|在线气泡结束态标记事件|TmkResult\<String\>，data 为 bubble\_end|

online\_bubble\_end 表示 SDK 收到服务端针对某个 bubble\_id 下发的 bubble\_end 事件。业务层可将对应 bubble 标记为结束态并更新展示样式；该事件不阻止后续同 bubble\_id 的识别或翻译内容继续更新，也不改变 onRecognized / onTranslate 的 isFinal、isLast 语义。

online\_tts\_state 表示服务端下发的 TTS 播放状态。SDK 会把 session\_id、chunk\_id、bubble\_id、is\_end 等字段透传到 result\.extraData：业务侧可用 session\_id 高亮源文片段、用 chunk\_id 高亮译文片段；is\_end == true 时应取消对应高亮。高亮属于 App/Demo 展示逻辑，SDK 只负责透传事件和稳定字段。

在线事件 result\.extraData 字段与可能取值：

|key|类型|可能取值/说明|
|---|---|---|
|uid|UInt|远端用户 UID|
|stream\_id|Int|Agora 流 ID|
|event|String|translate\_speech\_to\_speech、notification、recognition\_failure、tts\_playback\_state 或其他服务端事件名|
|event\_type|String|translateSpeechToSpeech、notification、recognitionFailure、ttsPlaybackState、unknown\(\.\.\.\)|
|kind|String|常见：origin、translation|
|trace\_id|String|链路追踪 ID|
|channel|String|常见：left、right|
|locale|String|语言代码，如 zh\-CN、en\-US|
|text|String|事件文本内容|
|state|String|常见：partial、completed、failed、started|
|is\_end|Bool|true / false|
|bubble\_id|String|文本气泡 ID；online\_bubble\_end 中用于标记对应气泡结束|
|session\_id|String|在线语音段 ID；online\_tts\_state 中可用于源文高亮|
|chunk\_id|String|在线翻译片段 ID；online\_tts\_state 中可用于译文高亮|
|metadata\_size|Int|metadata 字节数（online\_audio\_metadata）|
|payload\_size|Int|消息/metadata 字节数|
|tx\_quality|Int|上行网络质量（Agora 枚举值）|
|rx\_quality|Int|下行网络质量（Agora 枚举值）|
|audio\_loss\_rate|Int|音频丢包率（百分比整数）|

常见离线事件：

|事件名|含义|args 常见内容|
|---|---|---|
|offline\_stream\_message\_parsed|离线识别/翻译事件|TmkResult\<String\>|
|offline\_audio\_metadata|离线音频链路元数据事件|TmkResult\<String\> 或 nil|
|offline\_recognition\_failure|离线识别失败|TmkResult\<String\> 或 nil|
|offline\_notification|离线通知事件|TmkResult\<String\> 或 nil|
|offline\_tts\_state|离线 TTS 状态变化|TmkResult\<String\> 或 nil|
|offline\_bubble\_end|离线气泡结束事件，与在线 online\_bubble\_end 语义对齐|TmkResult\<String\>，可从 result\.bubbleId 读取气泡 ID|

离线事件 result\.extraData 字段与可能取值：

|key|类型|可能取值/说明|
|---|---|---|
|trace\_id|String|链路追踪 ID；仅在 Demo 侧发送 trace 时存在|
|bubble\_id|String|文本气泡 ID；离线由 SDK 独立生成|
|chunk\_id|String|文本分片 ID；离线由 SDK 生成|
|channel|String|收听：1；一对一：left / right|
|event|String|translate\_speech\_to\_speech、recognition\_failure、notification、tts\_playback\_state|
|kind|String|origin、translation（offline\_stream\_message\_parsed）|
|state|String|partial、completed、failed、started|
|text|String|事件文本或错误文本|
|locale|String|语言代码（origin=源语言，translation=目标语言）|
|stage|String|asr、translation、tts（失败通知事件）|
|uid|UInt|音频 metadata 对应 UID（offline\_audio\_metadata）|
|metadata\_size|Int|metadata 字节数|
|payload\_size|Int|payload 字节数|

### onStateChanged\(\.\.\.\)

- 通道状态变化回调。

- 推荐业务方监听该回调，用于展示“启动中 / 运行中 / 重连中 / 失败”等状态。

- snapshot\.state 全量取值见下文 TmkTranslationChannelState。

- snapshot\.reason 全量取值见下文 TmkTranslationChannelStateReason。

- snapshot\.code：当状态变化由错误触发时，可能包含错误码；否则为 nil。

- snapshot\.isRecoverable：true 表示 SDK 仍可能自动恢复，false 表示通常需要业务方介入。

示例：

```Plain Text
final class TranslationHandler: TmkTranslationListener {
    func onRecognized(from engine: AbstractChannelEngine, result: TmkResult<String>, isFinal: Bool) {
        print("识别: \(result.data), final=\(isFinal)")
    }

    func onTranslate(from engine: AbstractChannelEngine, result: TmkResult<String>, isFinal: Bool) {
        print("翻译: \(result.data), final=\(isFinal)")
    }

    func onAudioDataReceive(from engine: AbstractChannelEngine,
                            result: TmkResult<String>,
                            data: Data,
                            channelCount: Int) {
        print("audio bytes=\(data.count), channelCount=\(channelCount)")
    }

    func onError(_ error: TmkTranslationError) {
        print("error=\(error.code) \(error.message)")
    }

    func onEvent(name: String, args: Any?) {
        print("event=\(name)")
    }
}
```

### 11\.2 TmkResult\<T\>

```Plain Text
public struct TmkResult<T> {
    public var sessionID: String { get }
    public let bubbleId: String
    public let data: T
    public let srcCode: String
    public let dstCode: String
    public let isLast: Bool
    public let extraData: [String: Any]
}
```

字段说明：

- sessionID

    - 会话 ID；跨端统一为只读 String。

    - 在线场景下一般对应 Agora uid 或会话维度标识。

    - 离线场景由 SDK 按毫秒级时间戳\+序号规则生成，同一进程内共用分配序列。新一轮有效识别创建新 sessionID；稳定一个翻译片段不会更换 sessionID。

- bubbleId

    - 文本气泡 ID。

    - 在线场景优先来自服务端 bubble\_id。

    - 离线场景由 SDK 按毫秒级时间戳\+序号规则独立生成，不等同于 sessionID。

    - 一个离线 bubbleId 可以包含多轮识别的 sessionID；新一轮开始时决定复用或切换气泡，一对一左右声道独立管理。

- data

    - 结果主体。

    - 文本结果里通常是 String。

- srcCode

    - 源语言代码。

- dstCode

    - 目标语言代码。

- isLast

    - 是否是最后一条结果。

- extraData

    - 附加信息字典。

    - chunk\_id 在线场景来自服务端；离线场景由 SDK 按毫秒级时间戳\+序号规则生成。同一轮 sessionID 内多个翻译片段各有 chunk\_id；同片段的 ASR/MT/TTS 复用对应身份，partial 更新与 stable 确认保持同一 chunk\_id。

注意：

- extraData 属于兼容型扩展字段。

- 不同模式和不同事件的字段可能不同。

- 如无明确依赖，请不要强依赖某个未文档化 key；建议仅使用本节 11\.1 中已列字段。

### 11\.3 通道状态模型

### TmkTranslationChannelState

```Plain Text
public enum TmkTranslationChannelState: String {
    case idle
    case starting
    case running
    case reconnecting
    case degraded
    case stopping
    case stopped
    case failed
}
```

常见取值说明：

|值|含义|
|---|---|
|idle|初始状态，尚未启动|
|starting|启动中|
|running|运行中|
|reconnecting|重连中|
|degraded|已降级运行，通常仍可继续工作|
|stopping|停止中|
|stopped|已停止|
|failed|已失败，通常需要业务方介入|

### TmkTranslationChannelStateReason

```Plain Text
public enum TmkTranslationChannelStateReason: String {
    case none
    case startRequested
    case started
    case stopRequested
    case stopped
    case networkUnavailable
    case networkRestored
    case rtcConnecting
    case rtcConnected
    case rtcInterrupted
    case rtcLost
    case rtcKeepAliveTimeout
    case rtcTokenRequested
    case rtcTokenWillExpire
    case sessionExpired
    case invalidConfiguration
    case permissionDenied
    case bannedByServer
    case serviceRejected
    case messageChannelFailure
    case engineError
}
```

常见取值说明：

|值|含义|
|---|---|
|none|无特殊原因|
|startRequested|已收到启动请求|
|started|启动完成|
|stopRequested|已收到停止请求|
|stopped|已停止|
|networkUnavailable|网络不可用|
|networkRestored|网络已恢复|
|rtcConnecting|在线链路连接中|
|rtcConnected|在线链路已连接|
|rtcInterrupted|在线链路中断|
|rtcLost|在线链路丢失|
|rtcKeepAliveTimeout|在线保活超时|
|rtcTokenRequested|正在请求 RTC token|
|rtcTokenWillExpire|RTC token 即将过期|
|sessionExpired|当前会话已过期|
|invalidConfiguration|配置无效|
|permissionDenied|权限不足|
|bannedByServer|被服务端禁用|
|serviceRejected|服务端拒绝请求|
|messageChannelFailure|文本消息通道异常|
|engineError|底层引擎异常|

### TmkTranslationChannelStateSnapshot

```Plain Text
public struct TmkTranslationChannelStateSnapshot {
    public let state: TmkTranslationChannelState
    public let reason: TmkTranslationChannelStateReason
    public let code: Int?
    public let message: String
    public let isRecoverable: Bool
    public let updatedAt: Date
}
```

字段说明：

- state

    - 当前状态。

- reason

    - 状态变化原因。

- code

    - 关联错误码，可能为空。

- message

    - 补充说明文本。

- isRecoverable

    - 是否可恢复。

- updatedAt

    - 更新时间。

### 11\.4 状态回调处理契约

App 应以 onStateChanged 作为通道 UI 状态的单一来源，不要自行把 starting 伪造为 running，也不要因单次弱网事件主动销毁通道。

|state|常见 reason|App 推荐处理|
|---|---|---|
|idle|none|显示待启动或初始化状态，不推流。|
|starting|startRequested / rtcConnecting / rtcConnected|显示“通道连接中/正在加载”，禁止重复创建。rtcConnected 只表示媒体链路已连接，不代表完整业务链路已 ready。|
|running|started / rtcConnected / networkRestored|显示通道可用，允许采集，清除弱网或重连提示。|
|degraded|networkUnavailable / messageChannelFailure / rtcTokenRequested / rtcTokenWillExpire|显示非阻塞弱网或能力受损提示，不停止录音/播放，不弹 fatal 错误框。|
|reconnecting|networkUnavailable / rtcInterrupted / rtcLost / messageChannelFailure|显示连接恢复中，禁止重复创建，等待 SDK 恢复或升级为失败。|
|stopping|stopRequested|禁用操作按钮，等待停止完成。|
|stopped|stopped|清理 UI 状态或离开页面。|
|failed|sessionExpired / invalidConfiguration / permissionDenied / bannedByServer / serviceRejected / rtcKeepAliveTimeout / engineError|停止录音/播放，按错误码提示用户重新创建、重新初始化、下载模型、重新鉴权或离开。|

离线通道不产生 rtcConnecting、rtcConnected、rtcInterrupted、rtcLost、rtcKeepAliveTimeout、messageChannelFailure 等 RTC/RTM 原因；离线 UI 仍消费同一套 state，但原因主要来自模型、pipeline 和离线鉴权状态。

### 11\.5 事件回调处理契约

onEvent 用于诊断、弱提示和补充状态，不应替代 onRecognized、onTranslate、onAudioDataReceive 和 onStateChanged。

|事件类型|常见事件|App 推荐处理|
|---|---|---|
|在线运行事件|online\_started、online\_stopped、online\_runtime\_state\_changed|日志和 UI 辅助；UI 状态以 onStateChanged 为准。|
|在线消息事件|online\_stream\_message\_raw、online\_stream\_message\_parsed、online\_notification、notification|诊断为主；close\_room 类通知需要停止当前会话引用，并提示用户重新创建或离开。|
|在线弱网事件|online\_network\_quality、online\_rtc\_stats、online\_remote\_audio\_stats、online\_local\_audio\_stats|连续采样后显示弱网提示，不直接释放通道。真正需要用户决策时等待 failed 状态或 onError。|
|在线远端离线事件|online\_remote\_user\_offline|当 is\_expected\_service\_uid=true 时，说明服务端音频/翻译订阅 uid 离线，对话不可继续，应提示重新创建或离开。|
|离线 pipeline 事件|offline\_pipeline\_state、offline\_stream\_message\_parsed、offline\_audio\_metadata|诊断和日志为主；UI 仍以 onStateChanged 和业务结果回调为准。|
|离线结果辅助事件|offline\_asr\_partial、offline\_asr\_final、offline\_mt\_partial、offline\_mt\_final、offline\_tts\_output、offline\_tts\_state、offline\_recognition\_failure|可用于诊断或弱提示；正式文本和音频展示以识别、翻译、音频回调为准。|
|模型下载事件|offline\_model\_cancelled、offline\_model\_update\_required、下载进度、解压进度、模型包状态变化|更新模型列表和进度；取消不弹错误框，需更新时禁止直接启动离线通道。|

### 11\.6 离线模型包状态处理契约

|package state|App 推荐处理|
|---|---|
|ready|显示已就绪；所有必需包 ready 后可创建离线通道。|
|needsDownload|显示待下载，禁止启动离线通道。|
|needsUpdate|显示需更新，引导重新下载。|
|resumable|显示可续传，点击下载继续。|
|downloading|显示下载进度，允许取消。|
|unzipping|显示解压进度，避免重复触发下载。|
|failed|显示失败，允许重试。|
|cancelled|显示已取消，允许重新下载，不弹错误框。|

---

## 错误模型与统一错误码表

### 12\.1 TmkTranslationErrorCategory

```Plain Text
public enum TmkTranslationErrorCategory: String {
    case caller
    case network
    case rtcRtm
    case audio
    case state
    case `internal`
}
```

### 12\.2 TmkTranslationError

```Plain Text
public enum TmkTranslationError: Error, LocalizedError
```

常用公开属性：

|属性|说明|
|---|---|
|code|SDK 统一错误码。|
|constantName|错误码常量名。|
|message|对外可读错误文案。|
|category|错误分类。|
|chineseDescription / englishDescription|中英文说明。|
|underlyingError|原始底层错误。|
|actualErrorCode|实际底层错误码，例如离线组件或 LicenseCore 诊断码。|
|actualErrorMessage|实际底层错误信息；上传或展示前必须脱敏。|
|actualErrorDomain|实际底层错误域。|

示例：

```Plain Text
func onError(_ error: TmkTranslationError) {
    print(error.code)
    print(error.category.rawValue)
    print(error.message)
    let safeActualMessage = error.actualErrorMessage == nil ? "-" : "<redacted>"
    print(safeActualMessage)
}
```

### 12\.3 统一错误码表

以下公共错误码、HTTP 状态细分码和后台业务码适用于 iOS SDK；iOS 专属组件码仅用于平台内的处理和脱敏诊断。业务 UI 主要消费 `error.code`；`actualErrorCode` / `actualErrorMessage` 只用于脱敏后的诊断排障。

#### 公共错误码

##### 统一错误码表

|code|constantName|分类|说明|处理契约|恢复策略|
|---|---|---|---|---|---|
|2001101|`SDK_NOT_INITIALIZED`|state|SDK 未初始化，调用方在未执行 `sdkInit` 前就使用了 SDK 能力。|App 停止当前流程并提示用户"SDK 未初始化，请重新进入页面"。|提示用户操作|
|2001102|`AUTHENTICATION_FAILED`|caller|在线鉴权失败（token 校验失败/授权头格式非法/token 非法），或离线 License 鉴权不通过（过期/签名无效/scope 未授权等）。|在线：App 弹窗提示"鉴权失败，请重新鉴权"；离线：引导用户联网重试或检查账号权限。|提示用户操作|
|2001103|`ROOM_CREATION_FAILED`|network|在线房间（dialog/mono-dialog）创建流程失败。|App 弹窗提示"房间创建失败，是否重试？"；连续失败 3 次后弹窗提示离开，记录诊断日志。|提示用户重试|
|2001104|`CHANNEL_CREATION_FAILED`|rtcRtm|在线通道创建失败，或离线通道组装失败。|在线：App 弹窗提示"通道创建失败，是否重新创建？"；离线：提示"通道初始化失败，是否重新初始化？"并检查模型资源。|提示用户重试|
|2001105|`ENGINE_NOT_SUPPORTED`|rtcRtm|当前 SDK、账号或配置不支持该引擎能力。|App 弹窗提示"当前引擎能力不支持"，停止当前流程。|不可恢复|
|2001106|`INVALID_CONFIGURATION`|caller|配置非法，包括语言、声道、音色、`appId`、`channel` 等参数不合法。|App 弹窗提示具体配置错误项，引导用户修正后重试；不要用旧配置自动重复重试。|提示用户操作|
|2001107|`NETWORK_UNAVAILABLE`|network|网络不可用；也可能出现在模型下载、鉴权、语言列表等网络请求失败场景。|启动期：App 提示"网络不可用，请检查网络"并提供重试按钮；运行期：App 仅通过 `onStateChanged(reconnecting)` 显示"网络恢复中…"横幅，不弹窗，SDK 自动重连。|App 自动重试（SDK 自动重连）|
|2001108|`AUDIO_PROCESSING_ERROR`|audio|音频采集、播放、PCM 推流或音频会话异常。|App 停止录音/播放，弹窗提示"音频处理异常，请重新创建对话（在线）或重新初始化（离线）"。|提示用户重试|
|2001109|`TTS_SYNTHESIS_ERROR`|rtcRtm|在线或离线 TTS 合成异常。|单句失败：App 做 Toast 提示"语音合成失败"，不弹窗、不中断通道；连续 3 句失败或通道级：App 弹窗提示"语音合成异常，是否重建通道？"。|单句：App 自动重试；通道级：提示用户重试|
|2001110|`TRANSLATION_ERROR`|rtcRtm|在线翻译引擎异常，或离线 ASR 识别/MT 翻译阶段失败。|单句失败：App 做 Toast 提示"翻译失败"，不弹窗；通道级失败：App 弹窗提示"翻译异常，是否重建（在线）或重新初始化（离线）？"。|单句：App 自动重试；通道级：提示用户重试|
|2001111|`SESSION_EXPIRED`|network|在线会话或 RTC/RTM token 已过期。|App 停止当前会话，弹窗提示"会话已过期，请重新创建对话"；不可复用旧 token。|提示用户操作|
|2001112|`QUOTA_EXCEEDED`|network|账号或应用服务配额不足。|App 弹窗提示"配额不足"，停止当前流程；引导用户联系客服或升级套餐。|不可恢复（需联系客服）|
|2001113|`INVALID_LANGUAGE_CODE`|caller|传入的语言代码不被当前模式支持。|App 弹窗提示"当前语言不支持，请重新选择"；在线重新创建对话，离线确认对应语种模型已下载后重新初始化。|提示用户操作|
|2001114|`ENGINE_INITIALIZATION_FAILED`|rtcRtm|引擎初始化失败；离线 creation failed、load timeout 或模型加载超时。|App 弹窗提示"引擎初始化失败，是否重试？"；连续失败 3 次后提示用户检查 SDK 资源和离线模型完整性。|提示用户重试|
|2001115|`BUFFER_OVERFLOW`|audio|音频输入或输出缓冲超过处理能力。|App 自动降低推流频率或重启采集；严重时弹窗提示"音频缓冲溢出，请重建通道"。|App 自动重试（降低频率）|
|2001116|`THREAD_INTERRUPTED`|internal|工作线程被中断。|App 自动重试当前操作；若持续出现则弹窗提示"内部异常，请重新创建对话"并记录诊断日志。|App 自动重试|
|2001117|`OFFLINE_MODEL_NOT_READY`|model|模型缺失、校验失败、下载失败、离线鉴权未通过或账号未开通离线能力。|App 引导用户下载/更新模型或重新鉴权；在模型就绪前不要直接启动离线通道。|提示用户操作|
|2001999|`UNKNOWN_ERROR`|internal|未知错误或底层错误无法映射。|App 弹窗提示"发生未知错误，是否重新创建（在线）或重新初始化（离线）？"；记录诊断日志。|提示用户重试|
|2002001|`NETWORK_INVALID_URL`|caller|网络 URL、模型下载 URL 或后台地址配置错误。|App 弹窗提示"网络地址配置错误"，停止当前流程，不重试。|不可恢复（需修复配置）|
|2002002|`NETWORK_TRANSPORT_ERROR`|network|网络传输失败，包括 DNS、TLS、超时或模型下载失败。|App 弹窗提示"网络连接失败，是否重试？"；模型下载场景保留续传/重试入口。|提示用户重试|
|2002003|`NETWORK_HTTP_STATUS_ERROR`|network|已被 HTTP 状态细分码取代，仅作为兼容兜底保留。|按下方 HTTP 状态细分码表处理；新代码不应依赖此码。|视 HTTP 状态码而定|
|2002004|`NETWORK_RESPONSE_DECODING_ERROR`|network|响应、manifest 或语言列表解析失败。|App 弹窗提示"服务响应异常"，记录诊断日志。|不可恢复|
|2002005|`NETWORK_BUSINESS_ERROR`|network|已被后台业务码细分码取代，仅作为兼容兜底保留。|按下方后台业务码细分表处理；新代码不应依赖此码。|视业务码而定|
|2002006|`REQUEST_CANCELLED`|network|用户取消、页面退出、主动停止或音色设置被取消。|App 不弹错误框，仅恢复 UI 到已取消/已停止状态。|无需恢复|
|2003002|`INVALID_STATE`|state|当前状态不允许操作；例如通道释放后继续调用。|重复停止可忽略；关键路径失败时 App 弹窗提示"状态异常，请重新创建（在线）或重新初始化（离线）"。|提示用户重试|
|2003003|`DEPENDENCY_UNAVAILABLE`|rtcRtm|必要依赖、离线库或模型能力不可用。|App 弹窗提示"SDK 依赖异常，请检查资源完整性"，停止当前流程并记录诊断。|不可恢复|
|2003004|`RTC_OPERATION_FAILED`|rtcRtm|RTC/RTM 入会、订阅、消息收发等实时链路操作失败（通用兜底）；封禁、加入失败、服务端拒绝和被踢已使用下方细分码。|App 弹窗提示"实时链路异常，是否重新创建或离开？"；未命中细分码时记录 `actualErrorCode` 排障。|提示用户重试|
|2003005|`MESSAGE_DECODING_FAILED`|rtcRtm|在线/离线消息解析失败。|App 仅记录日志，不弹窗、不关闭通道。|App 自动重试（日志记录）|
|2003006|`AUDIO_CHANNEL_CREATION_FAILED`|audio|音频通道创建失败。|App 停止采集，弹窗提示"音频通道创建失败，是否重建（在线）或重新初始化（离线）？"。|提示用户重试|
|2003007|`TRACK_EVENT_NOT_CONFIGURED`|internal|埋点未配置。|不影响翻译主流程，App 可忽略或记录日志。|无需恢复|
|2003008|`TRACK_EVENT_INVALID_EVENT_NAME`|caller|埋点事件名为空或非法。|不影响翻译主流程，App 可忽略或修正埋点配置。|无需恢复|
|2003103|`RTC_BANNED_BY_SERVER`|rtcRtm|被服务端封禁（声网 connection reason 3）；状态原因仍为 `bannedByServer`。|App 弹窗提示"当前对话已被封禁，请离开"。|不可恢复|
|2003104|`RTC_JOIN_FAILED`|rtcRtm|加入实时频道失败（声网 connection reason 4）；状态原因仍为 `serviceRejected`。|App 弹窗提示"加入频道失败，是否重试或检查网络？"。|提示用户重试|
|2003110|`RTC_REJECTED_BY_SERVER`|rtcRtm|被服务端拒绝（声网 connection reason 10）；状态原因仍为 `serviceRejected`。|App 弹窗提示"服务端拒绝连接，是否重新创建或离开？"。|不可恢复|
|2003123|`RTC_USER_BANNED`|rtcRtm|用户被踢出频道（声网 error code 123）。|App 弹窗提示"您已被移出对话，请离开"。|不可恢复|


##### HTTP 状态细分码

HTTP 非成功状态使用 `2002000 + HTTP 状态码` 映射为 SDK 错误码，原始状态码保留在 `actualErrorCode`，`actualErrorDomain` 为 `http`。

|code|constantName|说明|处理契约|恢复策略|
|---|---|---|---|---|
|2002400|`NETWORK_HTTP_BAD_REQUEST`|HTTP 400，请求参数错误。|App 不重试；检查请求参数是否正确。|不可恢复（需修复参数）|
|2002401|`NETWORK_HTTP_UNAUTHORIZED`|HTTP 401，未授权。|App 重新发起鉴权流程，获取新 token 后重试原请求。|App 自动重试（重新鉴权后）|
|2002403|`NETWORK_HTTP_FORBIDDEN`|HTTP 403，禁止访问。|App 不重试；提示用户"无访问权限，请联系客服"。|不可恢复（需联系客服）|
|2002404|`NETWORK_HTTP_NOT_FOUND`|HTTP 404，资源不存在。|App 不重试；检查请求 URL 和资源标识。|不可恢复（需修复地址）|
|2002408|`NETWORK_HTTP_REQUEST_TIMEOUT`|HTTP 408，请求超时。|App 自动重试原请求（最多 3 次），失败后提示用户"请求超时，请检查网络"。|App 自动重试|
|2002429|`NETWORK_HTTP_TOO_MANY_REQUESTS`|HTTP 429，请求过于频繁。|App 按指数退避自动重试（初始 1s，最大 30s），失败后提示"请求过于频繁，请稍后重试"。|App 自动重试（退避后）|
|2002500|`NETWORK_HTTP_SERVER_ERROR`|HTTP 500，服务端内部错误。|App 自动重试原请求（最多 3 次），失败后提示"服务异常，请稍后重试"。|App 自动重试|
|2002502|`NETWORK_HTTP_BAD_GATEWAY`|HTTP 502，网关错误。|App 自动重试原请求（最多 3 次），失败后提示"网关异常，请稍后重试"。|App 自动重试|
|2002503|`NETWORK_HTTP_SERVICE_UNAVAILABLE`|HTTP 503，服务不可用。|App 按指数退避自动重试（初始 1s，最大 30s），失败后提示"服务暂时不可用，请稍后重试"。|App 自动重试（退避后）|
|2002504|`NETWORK_HTTP_GATEWAY_TIMEOUT`|HTTP 504，网关超时。|App 自动重试原请求（最多 3 次），失败后提示"网关超时，请检查网络"。|App 自动重试|
|`2002xxx`|`HTTP_<status>`|未列出的 HTTP 状态码。|按状态码语义处理：4xx 不重试检查参数，5xx 自动重试；从 `actualErrorCode` 读取原始状态码。|视 HTTP 状态码而定|


##### 后台业务码细分

后台业务错误使用 `2004000 + 后台码` 映射为 SDK 错误码；未知后台码统一返回 `2007999`。原始后台码保留在 `actualErrorCode`，`actualErrorDomain` 为 `backend`。

|后台码|SDK 错误码|constantName|说明|处理契约|恢复策略|
|---|---|---|---|---|---|
|1001|2005001|`BIZ_TOKEN_PARAM_LOST`|token 参数缺失。|App 提示"token 参数缺失，请检查鉴权参数"。|提示用户操作|
|1002 / 1003 / 1005|2001102|`AUTHENTICATION_FAILED`|授权头格式非法、token 校验失败或 token 非法。|App 弹窗提示"鉴权失败，请重新鉴权"。|提示用户操作|
|1004|2001111|`SESSION_EXPIRED`|token 已过期。|App 停止当前会话，弹窗提示"会话已过期，请重新创建对话"。|提示用户操作|
|2000|2006000|`BIZ_PARAM_ERROR`|参数错误。|App 提示"请求参数错误，请检查配置"。|提示用户操作|
|2001|2006001|`BIZ_PARAM_LOST`|参数缺失。|App 提示"请求参数缺失，请检查配置"。|提示用户操作|
|2002|2006002|`BIZ_SERVER_BUSY`|服务端繁忙。|App 自动重试（最多 3 次）；失败后提示"服务繁忙，请稍后重试"。|App 自动重试|
|2003|2006003|`BIZ_ILLEGAL_OPERATION`|非法操作。|App 提示"非法操作"并停止当前流程。|不可恢复|
|2004|2006004|`BIZ_ROOM_STATUS_UNAVAILABLE`|房间状态不可用。|App 提示"房间状态不可用，请重新创建"。|提示用户重试|
|2006|2006006|`BIZ_USER_NOT_EXISTS`|用户不存在。|App 提示"用户不存在，请检查账号"。|提示用户操作|
|2007|2006007|`BIZ_ROOM_DATA_NOT_EXISTS`|房间数据不存在。|App 提示"房间数据不存在，请重新创建"。|提示用户重试|
|2008|2006008|`BIZ_REGION_INVALID`|region 非法。|App 提示"region 非法，请检查区域配置"。|提示用户操作|
|2011|2006011|`BIZ_NO_PERMISSION_OPERATE_ROOM`|无房间操作权限。|App 提示"无房间操作权限"。|不可恢复|
|2014|2006014|`BIZ_ENGINE_PARAMS_INVALID`|引擎参数非法。|App 提示"引擎参数非法，请检查配置"。|提示用户操作|
|2017|2006017|`BIZ_PERMISSION_DENIED`|权限不足。|App 提示"权限不足"并停止当前流程。|不可恢复|
|3000|2007000|`BIZ_USER_IDENTITY_INVALID`|用户身份非法。|App 提示"用户身份非法"。|不可恢复|
|3001|2007001|`BIZ_ROOM_NOT_EXIST`|房间不存在。|App 提示"房间不存在，请重新创建"。|提示用户重试|
|其它|2007999|`BACKEND_BIZ_UNKNOWN`|未知后台业务码。|App 提示"服务端返回未知错误"，记录 `actualErrorCode` 排障后重试。|提示用户重试|

补充说明：

- 离线翻译在底层失败时，会按阶段映射为统一错误码：`tts` → `2001109` / `TTS_SYNTHESIS_ERROR`，`translation`/`asr` → `2001110` / `TRANSLATION_ERROR`。底层组件码保留在 `actualErrorCode` 中。
- RTC 细分码保留原有的 `onStateChanged` 原因：`2003103` 对应 `bannedByServer`，`2003104` 与 `2003110` 对应 `serviceRejected`。未列出的 RTC 错误仍使用 `2003004`。

**凭据安全：** License 签发响应可能返回 `license_id` 或 `licenseId`。SDK 仅可将脱敏后的 `licenseId` 用于诊断关联，不应输出原始 License、`clientSecret` 或设备私钥。


#### iOS 专有错误码

##### iOS 离线组件诊断码

以下错误码为 iOS 离线组件 `TmkOfflineErrorCode` 的定义值。SDK 内部通过 `TmkTranslationError.from(_:)` 将其**映射为上方通用错误码**后回调 App；原始码保留在 `error.actualErrorCode` 中，仅用于诊断排障。

|code|constantName|说明|上层映射码|处理契约|恢复策略|
|---|---|---|---|---|---|
|2004001|`OFFLINE_INVALID_ARGUMENT`|离线组件参数无效（modelDirectory/text 等为空或非法）。|2001106|作为 actualErrorCode 排障；App 检查配置参数，修正后重新初始化。|提示用户操作|
|2004002|`OFFLINE_CREATION_FAILED`|离线引擎创建失败（ASR/MT/TTS Session 初始化失败）。|2001114|作为 actualErrorCode 排障；App 检查模型文件完整性，重新初始化离线通道。|提示用户操作|
|2004003|`OFFLINE_OPERATION_FAILED`|离线引擎运行时操作失败（翻译/合成等执行异常）。|2001110 / 2001109|作为 actualErrorCode 排障；按 stage 判断：TTS 阶段→2001109，ASR/MT 阶段→2001110。|App 自动重试|
|2004004|`OFFLINE_ENGINE_RELEASED`|离线引擎已释放后继续调用。|2003002|作为 actualErrorCode 排障；忽略退出后的回调或重新创建通道。|App 自动重试（日志记录）|
|2004005|`OFFLINE_LOAD_TIMEOUT`|离线模型加载超时。|2001114|作为 actualErrorCode 排障；检查模型完整性并重新加载。|提示用户操作|


##### iOS 离线 License 组件码

`.default` 模式下，离线 License 鉴权失败不会使在线鉴权回调失败；推荐的离线 `verifyAuth(.offline, callback)` 则会直接通过回调返回 `TmkTranslationError`。离线能力接口或创建离线通道随后暴露的鉴权错误统一映射为 `2001102` / `AUTHENTICATION_FAILED`。组件码写入 `error.actualErrorCode`，native LicenseCore 返回码写入 `error.actualErrorMessage`。

|code|constantName|native 返回码|说明|处理契约|恢复策略|
|---|---|---|---|---|---|
|2004101|`OFFLINE_AUTH_EMPTY_CONTENT`|1001|License 内容为空。|App 提示"离线 License 内容为空"，引导用户重新联网鉴权获取 License；不要继续启动离线通道。|提示用户操作|
|2004102|`OFFLINE_AUTH_DECRYPT_OR_PARSE_FAILED`|1002|License 解密或解析失败。|App 提示"离线 License 解析失败"，引导用户重新联网鉴权；不要删除设备密钥，不上传原始 License。|提示用户操作|
|2004103|`OFFLINE_AUTH_SIGNATURE_INVALID`|1003|License 签名无效。|App 提示"离线 License 签名无效"，引导用户重新联网鉴权；若仍失败，提示检查后台签发配置。|提示用户操作|
|2004104|`OFFLINE_AUTH_CLIENT_PACKAGE_OR_DEVICE_MISMATCH`|1004|client、包名或设备绑定不匹配。|App 提示"设备绑定不匹配"，引导用户检查包名、账号和设备绑定后重新鉴权。|提示用户操作|
|2004105|`OFFLINE_AUTH_MODEL_KEY_EMPTY`|1005|模型密钥为空。|App 提示"离线模型密钥为空"，引导用户检查账号离线授权范围后重新鉴权。|提示用户操作|
|2004106|`OFFLINE_AUTH_EXPIRED_OR_NOT_YET_VALID`|1006|License 已过期或尚未生效。|App 提示"离线 License 已过期或未生效"，引导用户联网重新签发 License 后再使用离线能力。|提示用户操作|
|2004107|`OFFLINE_AUTH_UNSUPPORTED`|1007|License 版本或算法不支持。|App 提示"离线 License 版本不支持"，引导用户升级 SDK 或联系后台确认签发格式。|提示用户操作|
|2004108|`OFFLINE_AUTH_UNAUTHORIZED_SCOPE_OR_MODEL`|1008|当前 scope 或模型未授权。|App 提示"离线授权范围不足"，引导用户检查账号授权范围，重新鉴权或联系后台开通。|提示用户操作|
|2004199|`OFFLINE_AUTH_INTERNAL_ERROR`|1099/unknown|内部错误或未知 native 返回码。|App 提示"离线鉴权内部错误"，引导用户联网重试；持续失败时记录脱敏日志提交排查。|提示用户重试|

##### 后端 License 获取错误码

后端返回的 `1007` 与上表 native LicenseCore 的 `1007 / OFFLINE_AUTH_UNSUPPORTED` 同码但语义不同。若 License 请求在单次自动刷新和重试后仍失败，SDK 对外回调 `error.code = 2001102 / AUTHENTICATION_FAILED`，同时保留 `error.actualErrorCode = 1007`、`error.actualErrorDomain = "backend"`，表示当前业务 token 与设备授权上下文（含 thumbprint）不匹配。App 只需提示联网重新鉴权；不要自行删除设备密钥、Keychain 数据或处理 token。


##### iOS 设备密钥错误

iOS 独有的 Security.framework Keychain 操作错误，仅适用于 iOS 平台。

|code|constantName|说明|处理契约|恢复策略|
|---|---|---|---|---|
|2001201|`DEVICE_KEY_READ_FAILED`|设备密钥读取失败，且 Security.framework 错误未能进一步分类。|检查设备 Keychain 状态并重试；结合 actualErrorCode 排查。|提示用户操作|
|2001202|`DEVICE_KEY_CREATION_FAILED`|设备密钥创建失败。|检查系统 Security.framework 能力并重试；不要删除已有 License 绑定密钥。|提示用户操作|
|2001203|`DEVICE_KEY_INVALID`|设备密钥或 Security.framework 参数无效。|检查 SDK、系统版本和密钥参数；修复后重新鉴权。|提示用户操作|
|2001204|`DEVICE_KEY_ACCESS_DENIED`|设备密钥访问被系统拒绝。|检查 Keychain 访问条件、设备锁定状态和应用签名配置。|提示用户操作|
|2001205|`DEVICE_KEY_UNAVAILABLE`|设备密钥服务或所需交互条件暂不可用。|稍后重试，并检查设备是否允许 Keychain 交互。|提示用户操作|
|2001206|`DEVICE_KEY_STORAGE_FAILED`|设备密钥所在 Keychain 存储操作失败。|检查 Keychain 存储状态和系统空间，必要时提交脱敏诊断信息。|提示用户操作|
|2001299|`DEVICE_KEY_OPERATION_FAILED`|设备密钥操作失败，无法进一步分类。|保留并上报 actualErrorCode、actualErrorDomain、actualErrorMessage。|提示用户操作|

完整英文说明和 Apple OSStatus 对照见 [Apple Security Framework Result Codes](https://developer.apple.com/documentation/security/security-framework-result-codes)。SDK 不自动删除或重建已有设备密钥。

### 12\.4 iOS 设备密钥错误的英文说明与系统码

设备密钥错误的稳定英文说明来自 `error.englishDescription`；Apple Security.framework 的具体系统解释来自 `error.actualErrorMessage`。两者都不包含密钥内容、Keychain tag 或公钥。

|SDK code|constantName|English description|典型 Apple OSStatus|actual 字段|
|---:|---|---|---|---|
|2001201|`DEVICE_KEY_READ_FAILED`|The device key could not be read. Check the device Keychain state and retry.|未分类的读取错误|`actualErrorCode` 为原始 OSStatus，`actualErrorDomain` 为 `NSOSStatusErrorDomain`。|
|2001202|`DEVICE_KEY_CREATION_FAILED`|The device key could not be created. Check the Security.framework availability and retry.|创建失败且无法细分|同上。|
|2001203|`DEVICE_KEY_INVALID`|The device key or a Security.framework parameter is invalid.|`errSecParam`、`errSecBadReq`、`errSecInvalidItemRef`、`errSecInvalidKeyFormat`、`errSecKeySizeNotAllowed`、`errSecInvalidKeyRef`、`errSecDecode`|同上。|
|2001204|`DEVICE_KEY_ACCESS_DENIED`|Access to the device key was denied by the system. Check the Keychain access conditions.|`errSecAuthFailed`、`errSecInteractionNotAllowed`、`errSecUserCanceled`、`errSecMissingEntitlement`|同上。|
|2001205|`DEVICE_KEY_UNAVAILABLE`|The device key service is currently unavailable. Retry later.|`errSecNotAvailable`、`errSecDataNotAvailable`、`errSecInteractionRequired`|同上。|
|2001206|`DEVICE_KEY_STORAGE_FAILED`|The Keychain storage operation for the device key failed.|`errSecIO`、`errSecAllocate`、`errSecNoSuchKeychain`、`errSecInvalidKeychain`、`errSecDataNotModifiable`|同上。|
|2001299|`DEVICE_KEY_OPERATION_FAILED`|The device key operation failed. Use the original system error code for diagnosis.|未列出的导出或其他操作错误|同上。|

完整 OSStatus 列表和系统解释以 Apple [Security Framework Result Codes](https://developer.apple.com/documentation/security/security-framework-result-codes) 为准。SDK 对未列出的系统码保留原始值，不用有限的本地映射表替代 Apple 权威文档。

补充说明：

- 离线翻译在底层失败时，会按阶段映射为统一错误码：tts \-\> 2001109 / TTS\_SYNTHESIS\_ERROR，translation/asr \-\> 2001110 / TRANSLATION\_ERROR。底层组件码保留在 actualErrorCode 中。

- `.default` 模式下离线 License 失败只更新离线能力状态；推荐的 `verifyAuth(.offline, callback)` 失败会直接回调错误。离线能力接口或创建离线通道随后暴露的鉴权错误统一映射为 2001102 / AUTHENTICATION\_FAILED，offlineLib 组件码写入 error\.actualErrorCode，native LicenseCore 返回码写入 error\.actualErrorMessage。该规则不覆盖 iOS 设备密钥自身的 Security.framework 错误。

- iOS 设备密钥读取、创建或导出失败不再统一映射为 2001102。SDK 根据 Security.framework 的原始 OSStatus 映射到 2001201-2001206 或 2001299；原始系统码写入 error\.actualErrorCode，域为 `NSOSStatusErrorDomain`，系统解释写入 error\.actualErrorMessage。`error\.chineseDescription` 与 `error\.englishDescription` 分别提供双语稳定说明。

- 常见 Security.framework 映射：参数/状态/密钥格式错误（`errSecParam`、`errSecBadReq`、`errSecInvalidKeyFormat`、`errSecDecode`）→ 2001203；访问拒绝或缺少 entitlement（`errSecAuthFailed`、`errSecInteractionNotAllowed`、`errSecMissingEntitlement`）→ 2001204；服务不可用（`errSecNotAvailable`、`errSecDataNotAvailable`、`errSecInteractionRequired`）→ 2001205；I/O、分配或 Keychain 存储错误（`errSecIO`、`errSecAllocate`、`errSecNoSuchKeychain`、`errSecInvalidKeychain`、`errSecDataNotModifiable`）→ 2001206。未列出的 OSStatus 保留原值，并按读取/创建/导出操作分别回退到 2001201、2001202、2001299。

- 完整系统错误码和官方解释以 Apple [Security Framework Result Codes](https://developer.apple.com/documentation/security/security-framework-result-codes) 为准；SDK 不复制有限的系统码列表替代 Apple 文档。设备密钥异常不会自动删除或重建已有密钥，以避免破坏离线 License 设备绑定。

- License 签发响应可能返回 license\_id 或 licenseId。SDK 仅可将脱敏后的 licenseId 用于诊断关联，不应输出原始 License、clientSecret 或设备私钥。

---

## 离线模型下载监听器

### 13\.1 TmkOfflineModelPackageState

```Plain Text
public enum TmkOfflineModelPackageState: String {
    case ready
    case needsDownload
    case needsUpdate
    case resumable
    case downloading
    case unzipping
    case failed
    case cancelled
}
```

取值说明：

|值|含义|
|---|---|
|ready|已准备完成|
|needsDownload|尚未下载，需要下载|
|needsUpdate|本地版本过旧，需要更新|
|resumable|可继续下载|
|downloading|下载中|
|unzipping|解压中|
|failed|处理失败|
|cancelled|已取消|

### 13\.2 TmkOfflineModelPackageInfo

```Plain Text
public struct TmkOfflineModelPackageInfo {
    public let packageKey: String
    public let type: String
    public let name: String
    public let state: TmkOfflineModelPackageState
    public let index: Int
    public let total: Int
    public let downloadedBytes: Int64
    public let totalBytes: Int64
    public let unzipProgress: Double
    public let localDirectory: String
}
```

字段说明：

- packageKey

    - 资源包键，例如 asr/zh。

- type

    - 包类型，例如 asr、mt、tts。

- name

    - 包名称，例如 zh、zh2en。

- state

    - 当前资源包状态。

- index / total

    - 当前批次中的序号和总数。

- downloadedBytes / totalBytes

    - 下载进度。

- unzipProgress

    - 解压进度，范围 0\.0 \~ 1\.0。

- localDirectory

    - 本地目录。

### 13\.3 TmkOfflineModelDownloadListener

```Plain Text
public protocol TmkOfflineModelDownloadListener: AnyObject {
    func onOfflineModelEvent(name: String, args: Any?)
    func onOfflineModelDownloadProgress(fileName: String, index: Int, total: Int, downloaded: Int64, fileTotal: Int64)
    func onOfflineModelUnzipProgress(fileName: String, progress: Double)
    func onOfflineModelReady()
    func onOfflineModelPackageInfosChanged(_ packages: [TmkOfflineModelPackageInfo])
    func onOfflineModelError(_ error: TmkTranslationError)
}
```

回调线程：

- TmkOfflineModelDownloadListener 的所有回调都会在主线程回调。

各回调说明：

- onOfflineModelEvent\(name:args:\)

    - 下载过程中的通用事件回调。

    - name 为事件名。

    - args 可能为 nil，也可能为简单说明对象。业务方不应强依赖其具体结构。

- onOfflineModelDownloadProgress\(fileName:index:total:downloaded:fileTotal:\)

    - 下载进度回调。

    - fileName：当前资源包名称。

    - index：当前资源包在本次下载批次中的序号，通常从 1 开始。

    - total：当前批次总包数。

    - downloaded：当前包已下载字节数。

    - fileTotal：当前包总字节数；当总大小未知时，可能为 \-1。

- onOfflineModelUnzipProgress\(fileName:progress:\)

    - 解压进度回调。

    - progress 范围为 0\.0 \~ 1\.0。

- onOfflineModelReady\(\)

    - 当前批次所需模型均已准备完成。

- onOfflineModelPackageInfosChanged\(\_:\)

    - 整批资源包状态变化回调。

    - packages 中每个 TmkOfflineModelPackageInfo\.state 可能取值：

        - ready：已就绪

        - needsDownload：需要下载

        - needsUpdate：需要更新

        - resumable：可继续下载

        - downloading：下载中

        - unzipping：解压中

        - failed：失败

        - cancelled：已取消

- onOfflineModelError\(\_:\)

    - 下载或解压过程中的统一错误回调。

---

## 诊断能力

### 容量与对话日志保留

通过 `TmkDiagnosisConfig` 配置诊断日志容量和完整对话日志的保留次数。这两个参数仅在调用 `sdkInit` 时生效。

|参数|说明|
|---|---|
|`maxTotalSizeMB`|诊断日志的容量预算，单位为 MiB（1 MiB = 1024 × 1024 字节），默认 `500`。传入非正数时使用默认值。|
|`maxSessionCount`|完整对话日志最多保留次数。传入 `nil` 或非法值时，按日志等级使用默认值：`.essential` 为 10、`.diagnostic` 为 50、`.trace` 为 200。|

容量用于清理和写入准入；活动、导出保护及 Agora 等不可删除文件可能使实际占用超过预算。容量压力也可能使实际保留的对话少于 `maxSessionCount`。

```swift
let diagnosisConfig = TmkDiagnosisConfig(
    enabled: true,
    maxTotalSizeMB: 500,
    maxSessionCount: 10
)

let globalConfig = TmkTranslationGlobalConfig.Builder()
    .setDiagnosisConfig(diagnosisConfig)
    .build()
```

### 14\.1 getDiagnosisDirectoryURL\(\)

```Plain Text
public func getDiagnosisDirectoryURL() -> URL?
```

返回值：

- 诊断目录 URL。

- 如果当前没有诊断目录，返回 nil。

说明：

- 只有在 setDiagnosisConfig\(TmkDiagnosisConfig\(enabled: true\)\) 后，SDK 才会产生诊断文件。

- 目录中可能包含日志、诊断音频等排障信息。

- 分享或上传前，建议由业务方确认数据合规。

- 诊断日志可能包含 licenseId、错误码、模型版本、包名和耗时等排障字段；不应包含原始 License、clientSecret、设备私钥或完整用户隐私数据。

- 如需上传诊断目录，建议业务侧先完成用户授权、脱敏和访问控制。

示例：

```Plain Text
guard let diagnosisURL = TmkTranslationSDK.shared.getDiagnosisDirectoryURL() else {
    return
}
print(diagnosisURL)
```

### 14\.2 诊断日志加密与解密

诊断日志默认加密落盘。未配置集成方公钥时，密文仅能由 Timekettle 解密；配置公钥后，同一个文件会同时包含 Timekettle 和集成方两个接收方的密钥信封，集成方可使用自己的私钥离线解密。

```Swift
let hostPublicKeyPem = """
-----BEGIN PUBLIC KEY-----
YOUR_P256_PUBLIC_KEY
-----END PUBLIC KEY-----
"""

let globalConfig = TmkTranslationGlobalConfig.Builder()
    .setAuth(appId: "your_app_id", secret: "your_app_secret")
    .setDiagnosisConfig(.init(enabled: true))
    .setDiagnosisEncryptionEnabled(true)
    .setDiagnosisPublicKey(hostPublicKeyPem)
    .build()

TmkTranslationSDK.shared.sdkInit(globalConfig)
```

- `setDiagnosisPublicKey(_:)` 支持 P\-256 PEM\(SPKI\) 或 base64 X9\.63 公钥。私钥必须保存在集成方的密钥管理系统中，不得打包进 App、提交到仓库或随诊断包传输。

- 非法或非 P\-256 公钥不会中断 SDK，也不会退化为明文；SDK 会记录警告并仅保留 Timekettle 接收方。

- 可使用 `isDiagnosisEncryptionEnabled()` 确认加密是否生效，使用 `getDiagnosisRecipientKids()` 获取当前接收方 kid。

- 加密文件扩展名为 `.tlog`，诊断音频扩展名为 `.tpcm`。`getDiagnosisDirectoryURL()` 会先刷新当前加密缓冲，再返回可供业务侧打包和分享的目录。

安装 Python 依赖后，使用仓库中的统一解密工具：

```Shell
python3 -m pip install cryptography
python3 tools/diagnosis/decrypt_diagnosis.py \
    --key /secure/host_private.pem \
    --input sdk_diagnosis.zip \
    --output ./decrypted
```

`--input` 也支持诊断目录、单个 `.tlog` 或 `.tpcm` 文件。工具会将文本恢复为 `.log`，将音频恢复为 `.pcm`；受密码保护的 PEM 私钥可额外传入 `--password`。

#### 4 KB 分块与退出行为

- 4 KB 是文本日志单个加密块的最大明文长度，不要求日志凑满 4 KB。正常刷新、释放通道、销毁 SDK 或读取诊断目录时，不足 4 KB 的尾部也会立即封装成独立的有效密文块；警告和错误日志会立即刷新。App 进入后台或正常终止时，SDK 也会尽力刷新。

- 已完成的块可独立认证和解密。进程被系统直接终止、崩溃或设备掉电时，已经写入的块不会因为最后一块不完整而整体解密失败。

- 异常终止发生在刷新前时，当前不足 4 KB 的文本尾块仍在内存中，可能丢失；启用音频诊断时，每个活跃音频文件对应的未刷新块上限为 32 KB。上层异步队列中尚未交给加密写入器的数据也无法保证保留，因此异常退出时的总丢失量不能严格限定为一个块。

- 业务侧分享或上传前应通过 `getDiagnosisDirectoryURL()` 获取目录，避免直接读取正在写入的文件。生产环境不建议通过关闭加密规避尾块风险。

### 14\.3 数据安全与凭据管理

- appId / clientSecret 是业务鉴权凭据，建议通过独立配置或 CI 注入，避免写入公开仓库。

- clientSecret 会参与本地 License 加密/解密，变更后旧 License 可能无法继续解密。SDK 会尝试重新请求 License；如果设备处于离线状态，业务侧应提示用户联网后重新调用 `verifyAuth(.offline, callback)`。

- 设备密钥由 tmk\-offline 组件维护，密钥 tag 通过组件接口获取。业务侧不应硬编码 tag，也不应在 Release 版本调用调试清理能力。

---

## PCM 工具

TmkTranslationPCMTools 提供常用 PCM 工具方法：

```Plain Text
public enum TmkTranslationPCMTools {
    public static func mixStereo16LE(left: Data, right: Data) -> Data?
    public static func mixMonoToStereo16LE(mono: Data, isLeft: Bool) -> Data?
    public static func splitStereoInterleaved16LE(_ stereo: Data) -> (left: Data, right: Data)?
    public static func pcm16LEToFloat(_ data: Data) -> [Float]
    public static func floatToPCM16LE(_ samples: [Float]) -> Data
}
```

用途说明：

- mixStereo16LE\(left:right:\)

    - 将左右单声道 PCM 合成为立体声交错 PCM。

- mixMonoToStereo16LE\(mono:isLeft:\)

    - 把单声道复制到左或右声道，生成立体声。

- splitStereoInterleaved16LE\(\_:\)

    - 将立体声交错 PCM 拆成左右单声道。

- pcm16LEToFloat\(\_:\)

    - 16\-bit PCM 转浮点数组。

- floatToPCM16LE\(\_:\)

    - 浮点数组转 16\-bit PCM。

---

## 可取消请求句柄

### 16\.1 TmkSDKCancellable

```Plain Text
public protocol TmkSDKCancellable {
    func cancel()
}
```

说明：

- 用于取消未完成的异步请求，例如语言列表请求、房间关闭请求等。

### 16\.2 TmkAnySDKCancellable

```Plain Text
public final class TmkAnySDKCancellable: TmkSDKCancellable {
    public init(onCancel: @escaping () -> Void)
    public func cancel()
}
```

一般业务方不需要主动创建，通常只需要持有 SDK 返回的 TmkSDKCancellable? 即可。

---

## 资源释放与生命周期

### releaseChannel\(\)

```Plain Text
public func releaseChannel()
```

说明：

- 释放在线、离线两个翻译运行时及其会话相关资源。

- 会停止并释放在线、离线两个运行时的通道引擎，取消两类未完成建房请求，异步关闭已创建的在线房间，并清理离线模型下载管理器等会话状态。

- 不会清空 sdkInit 的全局配置，也不会清空鉴权状态。

- 同一个 SDK 实例可同时保留一个在线和一个离线运行时；重复创建同类通道会替换旧通道。若只结束其中一路，请持有对应 `TmkTranslationChannel` 并调用 `release()`，不要调用 `releaseChannel()`。

- 在线模式下，如果当前通道绑定了已创建的房间，SDK 会 fire\-and\-forget 调用关房流程；业务侧不需要再对同一房间重复调用 closeRoom\(\.\.\.\)。

### destroy\(\)

```Plain Text
public func destroy()
```

说明：

- 释放全局资源。

- 会释放当前通道、清空鉴权状态、清空全局配置、关闭诊断与网络监听。

- 调用后如果要继续使用 SDK，必须重新执行 sdkInit\(\_:\)。

建议：

- 页面级退出当前翻译会话时，优先使用 releaseChannel\(\)。

- 应用彻底退出 SDK 使用场景时，再调用 destroy\(\)。

---

## 最小接入示例

### 18\.1 在线收听最小示例

```Plain Text
import TmkTranslationSDK

final class OnlineListenHandler: TmkTranslationListener {
    func onRecognized(from engine: AbstractChannelEngine, result: TmkResult<String>, isFinal: Bool) {
        print("识别: \(result.data)")
    }

    func onTranslate(from engine: AbstractChannelEngine, result: TmkResult<String>, isFinal: Bool) {
        print("翻译: \(result.data)")
    }

    func onAudioDataReceive(from engine: AbstractChannelEngine,
                            result: TmkResult<String>,
                            data: Data,
                            channelCount: Int) {
        print("音频字节数: \(data.count)")
    }

    func onError(_ error: TmkTranslationError) {
        print(error.message)
    }
}

let handler = OnlineListenHandler()

let config = TmkTranslationGlobalConfig.Builder()
    .setAuth(appId: "your_app_id", secret: "your_app_secret")
    .setOnlineAuthContext(
        tenantId: "your_tenant_id",
        externalUserId: "your_external_user_id",
        installId: nil
    )
    .setNetworkEnvironment(.test)
    .build()

TmkTranslationSDK.shared.sdkInit(config)
TmkTranslationSDK.shared.verifyAuth(.online) { result in
    switch result {
    case .success:
        TmkTranslationSDK.shared.createTmkTranslationRoom(
            config: TmkTranslationRoomConfig(
                mode: .online,
                sourceLang: "zh-CN",
                targetLang: "en-US",
                roomScenario: .toSpeech,
                channelScenario: .listen
            )
        ) { result in
            switch result {
            case .success(let room):
                let channelConfig = TmkTranslationChannelConfig.Builder()
                    .setRoom(room)
                    .setScenario(.listen)
                    .setMode(.online)
                    .setSourceLang("zh-CN")
                    .setTargetLang("en-US")
                    .setSampleRate(16_000)
                    .setChannelNum(1)
                    .build()

                TmkTranslationSDK.shared.createTranslationChannel(channelConfig, listener: handler) { result in
                    switch result {
                    case .success(let channel):
                        // 业务侧持续推送 PCM 数据
                        channel.pushStreamAudioData(pcmData, channelCount: 1)
                    case .failure(let error):
                        print(error.message)
                    }
                }
            case .failure(let error):
                print(error.message)
            }
        }
    case .failure(let error):
        print(error.message)
    }
}
//关闭引擎
TmkTranslationSDK.releaseChannel()
```

### 18\.2 离线收听最小示例

```Plain Text
import TmkTranslationSDK

let modelRootDirectory = "/path/to/offline_models"

TmkTranslationSDK.shared.verifyAuth(.offline) { result in
    switch result {
    case .success:
        guard TmkTranslationSDK.shared.isOfflineTranslationSupported() else {
            print("当前账号不支持离线翻译")
            return
        }

        guard TmkTranslationSDK.shared.isOfflineModelReady(
            srcLang: "zh",
            dstLang: "en",
            modelRootDirectory: modelRootDirectory,
            scenario: .listen,
            needMt: true,
            needTts: true
        ) else {
            print("离线模型未就绪")
            return
        }

        let roomConfig = TmkTranslationRoomConfig(
            mode: .offline,
            sourceLang: "zh",
            targetLang: "en",
            roomScenario: .toSpeech,
            channelScenario: .listen
        )
        TmkTranslationSDK.shared.createTmkTranslationRoom(config: roomConfig) { roomResult in
            guard case let .success(room) = roomResult else { return }
            let channelConfig = TmkTranslationChannelConfig.Builder()
                .setRoom(room)
                .setMode(.offline)
                .setScenario(.listen)
                .setSourceLang("zh")
                .setTargetLang("en")
                .setSampleRate(16_000)
                .setChannelNum(1)
                .setRoomScenario(.toSpeech)
                .setModelRootDirectory(modelRootDirectory)
                .build()
            TmkTranslationSDK.shared.createTranslationChannel(channelConfig, listener: handler) { result in
                if case let .success(channel) = result {
                    channel.pushStreamAudioData(pcmData, channelCount: 1)
                }
            }
        }
    case .failure(let error):
        print(error.message)
    }
}
//关闭引擎
TmkTranslationSDK.releaseChannel()
```

### 18\.3 一对一模式与收听模式的区别

|项目|收听模式|一对一模式|
|---|---|---|
|Scenario|\.listen|\.oneToOne|
|pcmChannels|1|2|
|在线是否建房|是|是|
|离线是否建房|否|否|

---

## 常见问题

### 19\.1 为什么在线能力需要先调用 `verifyAuth(.online, callback)`？

在线翻译、在线建房与在线建通道都依赖 `verifyAuth(.online, callback)` 成功后得到的业务 token。在线语言列表是例外：完成 sdkInit\(\_:\) 后即可请求，不依赖鉴权。

### 19\.2 为什么离线翻译需要先调用 `verifyAuth(.offline, callback)`？

离线翻译并不是零前置条件直接可用。`verifyAuth(.offline, callback)` 会复用有效本地 License；需要更新时获取有效 token、申请 License 并完成离线鉴权。只有该调用成功后，才能继续检查离线能力和模型状态。

### 19\.3 为什么离线模型下载成功过，之后又可能不能使用？

常见原因包括：

- 当前账号已不具备离线能力

- 本地模型目录被删除或不完整

- 模型根目录变更

- 本次创建通道时所需语言对或场景与已下载模型不匹配

建议在创建离线通道前先调用 isOfflineModelReady\(\.\.\.\) 检查。

### 19\.4 为什么在线和离线的语言 code 不完全一样？

在线语言通常使用更完整的 locale 代码，例如 zh\-CN、en\-US；离线语言通常使用短码，例如 zh、en。接入时请始终使用对应语言列表接口返回的实际 code。

### 19\.5 为什么当前建议使用 16000 采样率？

当前 SDK、Demo 和自动化测试主流程都以 16000 Hz 为准。其他采样率暂未完成完整兼容性验证，正式接入建议优先使用 16000。

### 19\.6 为什么离线一对一模式需要双声道输入？

一对一模式会把左右声道视为两路独立输入：

- 左声道：一侧说话人

- 右声道：另一侧说话人

因此一对一模式应设置 pcmChannels = 2，并输入正确的双声道 PCM。

### 19\.7 为什么 onRecognized\(\.\.\.\) 和 onTranslate\(\.\.\.\) 会多次回调？

这两个回调都支持增量结果：

- isFinal == false：中间过程结果

- isFinal == true：本段最终结果

业务方应以 isFinal 或 result\.isLast 判断当前结果是否结束。

### 19\.8 releaseChannel\(\) 和 destroy\(\) 有什么区别？

- releaseChannel\(\)：释放在线、离线两个翻译运行时及其会话相关资源，包含两类通道、未完成建房请求、在线房间关闭和离线模型下载管理器等会话状态。整体退出或重置两路运行时时调用；单路结束使用对应 `TmkTranslationChannel.release()`。

- destroy\(\)：释放 SDK 全局资源。调用后若要继续使用，必须重新 sdkInit\(\_:\)，并根据业务重新鉴权。

### 19\.9 auto / mix 可以直接用于生产吗？

当前可以传入，但实际仍会落到在线引擎执行。如果你需要明确行为，建议直接使用 \.online 或 \.offline。

### 19\.10 TmkTranslationMessageTunnel 离线可以用吗？

不可以。TmkTranslationMessageTunnel 仅在线翻译使用，离线翻译会忽略该配置。

### 19\.11 isOfflineTranslationSupported\(\) 返回 false 怎么办？

说明当前账号或当前鉴权上下文不支持离线翻译。此时不能创建可用的离线翻译通道。请先确认：

- 已成功调用 `verifyAuth(.offline, callback)`

- 当前环境配置正确

- 账号已开通离线能力

### 19\.12 为什么切换新房间或新通道前建议先释放旧资源？

同一个 SDK 实例可同时保留一个在线和一个离线运行时；每类运行时仅保留一个通道，重复创建同类通道会替换旧通道。整体释放时调用 TmkTranslationSDK\.shared\.releaseChannel\(\)；只切换其中一路时释放对应通道，避免影响另一运行时。

### 19\.13 离线 License 解密或解析失败怎么办？

如果本地 License 因密钥变更、历史版本兼容、设备绑定变化等原因解密或解析失败，SDK 会清理本地离线授权状态并尝试重新请求 License。若当前无网络或后台签发失败，`verifyAuth(.offline, callback)` 会返回失败；业务侧应提示用户联网后重试离线鉴权。不要删除 Keychain 中的设备密钥，也不要在 Release 版本调用调试清理接口。

### 19\.14 clientSecret 变更后离线 License 还能用吗？

旧 License 可能无法继续解密。SDK 会自动走重新签发流程，联网成功后即可恢复；离线无网络时无法重新签发，业务侧应提示用户联网重新鉴权。clientSecret 不应写入日志、诊断附件或用户可见错误信息。

---

## 版本信息

当前文档适配 TmkTranslationSDK iOS v1\.3\.2。如果 SDK 版本、发布产物或后台能力发生变化，应同步更新本文档、Android 文档和共享运行状态错误事件契约。
