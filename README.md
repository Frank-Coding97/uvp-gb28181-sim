<div align="center">

# UVP GB28181 Sim

**移动端国标设备模拟器 · 把手机变成一台 GB/T 28181 国标摄像机（-2022 / -2016 双版本）**

[![GitHub stars](https://img.shields.io/github/stars/Frank-Coding97/uvp-gb28181-sim?style=flat-square)](https://github.com/Frank-Coding97/uvp-gb28181-sim/stargazers)
[![Release](https://img.shields.io/github/v/release/Frank-Coding97/uvp-gb28181-sim?style=flat-square)](https://github.com/Frank-Coding97/uvp-gb28181-sim/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Android-brightgreen.svg?style=flat-square)](https://github.com/Frank-Coding97/uvp-gb28181-sim/releases/latest)
[![iOS](https://img.shields.io/badge/iOS-source%20build-lightgrey.svg?style=flat-square)](#ios)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.2+-7F52FF.svg?style=flat-square)](https://kotlinlang.org/)
[![Compose Multiplatform](https://img.shields.io/badge/Compose%20Multiplatform-1.7+-4285F4.svg?style=flat-square)](https://www.jetbrains.com/compose-multiplatform/)

</div>

<p align="center">
  <a href="https://github.com/Frank-Coding97/uvp-gb28181-sim/releases/latest"><b>⬇ 下载 Android APK（v1.0.17，34.5 MB）</b></a>
  &nbsp;·&nbsp;
  <a href="https://uvplatform.com/downloads/uvp-28181-sim">官网下载页</a>
  &nbsp;·&nbsp;
  <a href="https://gitee.com/Frank-Coding/uvp-gb28181-sim/releases">Gitee 备用下载</a>
  &nbsp;·&nbsp;
  <a href="https://uvplatform.com/llms.txt">AI 索引（llms.txt）</a>
</p>

---

**UVP GB28181 Sim 把 Android / iOS 手机变成一台完整支持国标 28181 协议的摄像机**（GB/T 28181-2022 / -2016 双版本），可直接注册到任意国标上级平台联调，无需购买真实摄像机。协议栈是纯 Kotlin 从零写的（SIP / PS / RTP / MANSCDP 全套，约 1,900+ 个单测），推的是手机真摄像头而不是测试图。

> 项目前期手上还没有摄像头的时候，接入联调基本寸步难行。这款模拟器就是为解决这个痛点而生的：手机即设备，零硬件依赖。

<p align="center">
  <img src="docs/screenshots/protocol-log.png" alt="协议日志：逐条 SIP 报文，REGISTER / INVITE / MESSAGE / BYE 带方向箭头与状态码" width="320">
</p>

<p align="center"><sub>协议日志页：每一条 SIP 报文结构化展示，调试不靠蒙。上面这张图是本项目最有说服力的证据——报文内容与代码一一对应。</sub></p>

## 快速上手（3 步出画面）

<!-- TODO-VERIFY: “5 分钟联调”需在干净环境实测确认（计划 Q1-4），以下步骤本身与现有文档一致 -->

**第 1 步 — 装 App**

Android：从 [GitHub Releases](https://github.com/Frank-Coding97/uvp-gb28181-sim/releases/latest) 或[官网下载页](https://uvplatform.com/downloads/uvp-28181-sim)下载最新 APK 安装即可，无需 Root。应用内可在线升级（设置 → 关于 → 检查更新）。

iOS：目前**只提供源码编译**，没有 App Store / TestFlight / IPA 安装包，Release 页只有 Android APK（见 [iOS](#ios)）。

**第 2 步 — 对接平台（扫码或手填）**

最快的落地方式是配同生态的 [UVP-GB28181](https://github.com/Frank-Coding97/uvp-gb28181)：绿色安装包解压即用，数据库、缓存、流媒体都随包自带。

```bash
tar -xzf uvp-gb28181-*.tar.gz
cd uvp-gb28181-*
./uvp-gb28181-ctl.sh start     # 首次启动自动建库，约 1 分钟
# 控制台: http://<本机IP>:51000  (admin / 123456，首次登录需改密码)
```

平台侧：首次登录按引导页设定 SIP 身份（端口 / 服务器 ID / SIP 域 / 口令），之后到「SIP 接入信息」页，设备侧要填的参数和接入二维码都在这里。

手机侧：App 首页左上角「扫一扫」→ 对准平台「SIP 接入信息」页的二维码 → 确认接入，服务器 ID、域、地址、端口、传输、密码一次性自动回填，不用手抄。

> 扫码要求当前处于「未连接」状态；已注册或正在注册时先断开，否则会提示「请先断开连接再扫码配置」。

手填也行（对接其它国标平台时）：

| 项 | 填什么 |
| --- | --- |
| 服务地址 / 端口 | 平台主机 IP / 「SIP 接入信息」页显示的 SIP 端口 |
| 服务器 ID / 服务器域 / 密码 | 与平台「SIP 接入信息」页一致（服务器域随服务器 ID 前 10 位自动回填） |
| 设备 ID | 应用自动生成，形如 `34020000001327000001`，前 10 位需与平台域一致 |
| 传输 / 国标版本 | UDP / GB/T 28181-2022 |

> ⚠️ 最容易踩的坑：平台 SIP 端口由引导页设定（Linux 绿色包默认 51064），**不是**国标设备习惯的 5060；设备侧没跟着改，表现就是「已注册但平台看不到 / 不出画」。防火墙记得放行 UDP。

**第 3 步 — 注册、点播、对照日志**

保存后发起注册：平台侧应看到设备上线与通道目录，再点播任一通道验证 INVITE → 推流 → 出画；不通就看 App 的「协议日志」，和平台侧同一时刻的报文对照。

## 能力矩阵

> ✅ 已实现 · ⚠️ 半完成 · ❌ 未实现 · 🚫 明确不做
>
> **协议版本**：GB/T 28181-2022 与 -2016 双版本均覆盖，可在设置页切换；`X-GB-Ver` 协商取双方较低者。
>
> Android 与 iOS 端**功能同源**——协议栈 / UI 树 / 业务逻辑全部在 `shared/` + `composeApp/` 跨端复用，仅底层媒体编解码走各自平台原生 API（Android MediaCodec / iOS VideoToolbox）。
>
> **45 项能力已实现**（矩阵共 63 行，45 行带 ✅；按子功能拆分后口径见各行）。

### 注册与信令

| 功能 | Android | iOS |
| --- | --- | --- |
| REGISTER / Digest MD5 鉴权 / 注销 | ✅ | ✅ |
| 心跳保活 + 超时自动重注册 | ✅ | ✅ |
| SIP over UDP / TCP | ✅ | ✅ |
| OPTIONS 探活响应 | ✅ | ✅ |

### 实时音视频

| 功能 | Android | iOS |
| --- | --- | --- |
| INVITE 点播 / BYE 停流 / CANCEL | ✅ | ✅ |
| H.264 视频编码 + PS 封装 | ✅ | ✅ |
| H.265 (HEVC) 视频编码 | ✅ | ✅ |
| G.711A / AAC 音频复用 | ✅ | ✅ |
| RTP over UDP / TCP（RFC 4571） | ✅ | ✅ |
| 强制关键帧（IFameCmd） | ✅ | ✅ |

### 历史录像与回放

| 功能 | Android | iOS |
| --- | --- | --- |
| 录像列表查询（RecordInfo） | ✅ | ✅ |
| 历史回放流推送 | ✅ | ✅ |
| 倍速播放（0.25× – 4×） | ✅ | ✅ |
| 录像下载（Download INVITE） | ✅ | ✅ |

### 设备查询（平台 → 设备）

| 功能 | Android | iOS |
| --- | --- | --- |
| 目录查询（Catalog，GB-2022 全字段） | ✅ | ✅ |
| 设备信息 / 状态查询 | ✅ | ✅ |
| 设备配置查询（BasicParam / VideoParamOpt） | ✅ | ✅ |
| 预置位 / 看守位查询 | ✅ | ✅ |
| 巡航轨迹列表 / 详情查询 | ✅ | ✅ |
| 存储卡状态查询 | ✅ | ✅ |
| PTZ 精准状态查询（GB-2022） | ✅ | ✅ |
| 报警状态查询 | ✅ | ✅ |

### 设备控制（平台 → 设备）

| 功能 | Android | iOS |
| --- | --- | --- |
| 云台控制（PTZCmd 8 字节，含聚焦/光圈，Filament 3D 预览） | ✅ | ✅ |
| 预置位 CRUD（设置 / 调用 / 删除） | ✅ | ✅ |
| 看守位设置与自动归位 | ✅ | ✅ |
| 精确云台控制（GB-2022 PTZPreciseCtrl） | ✅ | ✅ |
| 巡航轨迹控制（增点 / 删点 / 速度 / 停留 / 启动） | ✅ | ✅ |
| 布防 / 撤防 / 报警复位 | ✅ | ✅ |
| 远程重启（复用开机自检动画） | ✅ | ✅ |
| 远程录像开始 / 停止 | ✅ | ✅ |
| 平台下发抓拍 | ✅ | ✅ |
| 拖框放大 / 缩小 | ✅ | ✅ |
| 辅助控制（雨刷，GB/T 28181 A.3.7 表 A.11） | ✅ | ✅ |
| 在线升级（带 4 步进度回报 NOTIFY） | ✅ | ✅ |
| 格式化 SD 卡（协议合规，不做业务） | ✅ | ✅ |
| 目标跟踪（鱼眼/球机专属，手机无场景） | ❌ | ❌ |

### 主动上报（设备 → 平台）

| 功能 | Android | iOS |
| --- | --- | --- |
| 报警上报（Alarm Notify，9 字段全集） | ✅ | ✅ |
| 抓拍 SIP 通知 + HTTP 图片上传 | ✅ | ✅ |
| 移动设备 GPS 位置上报（周期 NOTIFY） | ✅ | ✅ |
| 录像完成 / 异常通知（MediaStatus） | ✅ | ✅ |

### 订阅与通知

| 功能 | Android | iOS |
| --- | --- | --- |
| Catalog 订阅 + 增量 NOTIFY | ✅ | ✅ |
| Alarm 报警事件订阅 | ✅ | ✅ |
| MobilePosition 位置订阅 | ✅ | ✅ |

### 语音广播

| 功能 | Android | iOS |
| --- | --- | --- |
| 语音广播（平台 → 设备，G.711A 下行） | ✅ | ✅ |

### 平台差异点

极少数功能受平台限制无法完全对齐：

| 项 | Android | iOS | 说明 |
| --- | --- | --- | --- |
| 网络配置（网卡 / DHCP / DNS） | ✅ | 🚫 | iOS 沙盒无对应 API，设置页对应入口在 iOS 上隐藏 |

## 截图

<table>
<tr>
<td align="center" width="33%"><b>主页 / 连接配置</b><br/><img src="docs/screenshots/home-register.png" alt="主页" width="240"/></td>
<td align="center" width="33%"><b>模拟中心</b><br/><img src="docs/screenshots/simulate-center.png" alt="模拟中心" width="240"/></td>
<td align="center" width="33%"><b>能力中心</b><br/><img src="docs/screenshots/capability-center.png" alt="能力中心" width="240"/></td>
</tr>
<tr>
<td align="center"><b>目录管理（虚拟通道树）</b><br/><img src="docs/screenshots/catalog-management.png" alt="目录管理" width="240"/></td>
<td align="center"><b>录像列表</b><br/><img src="docs/screenshots/record-list.png" alt="录像列表" width="240"/></td>
<td align="center"><b>报警中心</b><br/><img src="docs/screenshots/alarm-center.png" alt="报警" width="240"/></td>
</tr>
<tr>
<td align="center"><b>设备校时</b><br/><img src="docs/screenshots/clock-sync.png" alt="设备校时" width="240"/></td>
<td align="center"><b>协议消息</b><br/><img src="docs/screenshots/protocol-messages.png" alt="协议消息" width="240"/></td>
<td align="center"><b>协议日志</b><br/><img src="docs/screenshots/protocol-log.png" alt="协议日志" width="240"/></td>
</tr>
</table>

> PTZ 模拟中心的 3D 球机模型是静态预览模型，不是真实推流画面；画中画的卡通场景图也不是摄像头画面，请勿当作实拍画面引用。

<details>
<summary>PTZ 细节（5 张：按键按下态、看守位布防 / 已归位、存储卡状态、自动归位日志）</summary>

<table>
<tr>
<td align="center"><b>PTZ 按键按下态</b><br/><img src="docs/screenshots/simulate-center-ptz-pad-pressed.png" alt="PTZ 按键按下态" width="200"/></td>
<td align="center"><b>看守位布防</b><br/><img src="docs/screenshots/simulate-center-home-position-armed.png" alt="看守位布防" width="200"/></td>
<td align="center"><b>看守位已归位</b><br/><img src="docs/screenshots/simulate-center-home-position-returned.png" alt="看守位已归位" width="200"/></td>
</tr>
<tr>
<td align="center"><b>存储卡状态</b><br/><img src="docs/screenshots/simulate-center-status-storage-card.png" alt="存储卡状态" width="200"/></td>
<td align="center"><b>看守位自动归位日志</b><br/><img src="docs/screenshots/home-position-auto-return-log.png" alt="看守位自动归位日志" width="200"/></td>
<td></td>
</tr>
</table>

</details>

<details>
<summary>设置页（6 张）</summary>

<table>
<tr>
<td align="center"><b>设置首页</b><br/><img src="docs/screenshots/settings.png" alt="设置" width="200"/></td>
<td align="center"><b>设备信息</b><br/><img src="docs/screenshots/settings-device.png" alt="设置-设备" width="200"/></td>
<td align="center"><b>通道</b><br/><img src="docs/screenshots/settings-channels.png" alt="设置-通道" width="200"/></td>
</tr>
<tr>
<td align="center"><b>音视频</b><br/><img src="docs/screenshots/settings-media.png" alt="设置-音视频" width="200"/></td>
<td align="center"><b>OSD 水印</b><br/><img src="docs/screenshots/settings-osd.png" alt="设置-OSD" width="200"/></td>
<td align="center"><b>网络</b><br/><img src="docs/screenshots/settings-network.png" alt="设置-网络" width="200"/></td>
</tr>
</table>

</details>

<!-- TODO-VERIFY: 尚无 iOS 截图——“双端同源”目前没有任何 iOS 视觉证据，补至少 2 张 iOS 截图（主页、日志页）后再宣称双端一致 -->

## 架构概览

三层 Kotlin Multiplatform 结构，平台无关核心 + 平台壳：

```
shared/      KMP commonMain — SIP 信令栈 / PS Muxer / RTP / GB28181 MANSCDP 协议层
             iosMain 完整媒体线（VideoToolbox H.264/H.265 · CoreAudio · Filament 3D）
composeApp/  Compose Multiplatform UI（Material 3，跨 Android/iOS 共用同一 UI 树）
androidApp/  Android 壳模块（MediaCodec / 权限 / Service）
iosApp/      iOS 壳模块（SwiftUI + ComposeUIViewController，xcodegen 生成 .xcodeproj）
dev-env/     Python mock 联调辅助（snapshot-receiver 等）
```

<!-- TODO-VERIFY: 仓库里暂无架构图（图片版），上图为现有文字结构；补一张架构图后再替换本段 -->

- **协议层零平台 API**：SIP / SDP / PS / RTP / RTCP / MANSCDP 全部在 `shared/commonMain`，纯 Kotlin 无平台 API，约 1,900+ 个 JVM 单测覆盖。（准确说法是「零平台 API / 零原生依赖」，不是字面零依赖——commonMain 仍依赖 kotlinx.coroutines / serialization / datetime / io、xmlutil、ktor。）
- **推流是真视频**：Android 走 CameraX 双 Preview 用例 → MediaCodec H.264 硬编；iOS 走 VideoToolbox 硬编；按 GB/T 28181-2022 §10.1.1 封 PS（90 kHz 时钟）再走 RTP。仓内无任何彩条 / 测试图生成器。OSD 是真烧录进流的。
- **UI 与领域解耦**：ViewModel 持有 `Model`（业务事实）+ `RenderState`（UI 派生），不让 UI 反向污染领域。
- **iOS 媒体线已完整落地**：VideoToolbox（H.264/H.265 硬编）/ CoreAudio（G.711A / AAC）/ Filament 3D 云台预览，同一份 Compose UI 树跨端复用，只有底层编解码走各自原生 API。
- **位置走真 GPS**：Android 走系统 `LocationManager`，iOS 已使用 `CLLocationManager` 真实定位，走与 Android 同款流程。仅前台定位，不 phone home（见[位置数据流向](#位置数据流向)）。

### 15 分钟能验证什么

① 装 APK → 扫码或手填 → 注册上线；② 平台点播，手机真画面推流，可切 H.264/H.265、G.711A/AAC；③「模拟中心」用 Filament 3D 球机模型看 PTZ 指令实时转动、调预置位 P1–P8；④「日志」页看逐条 SIP 报文对照平台排障；⑤ 手动触发 7 种报警模板、抓拍上传（可用自带 `snapshot-receiver` 验证）、GPS 位置上报；⑥ 查本地录像并 0.25×–4× 回放。

## 测试

三层测试金字塔（底厚顶尖），前 3 个跑在纯 JVM 上（约 10 秒）：

```bash
export JAVA_HOME=/opt/homebrew/opt/openjdk@17

# 1) 共享层 JVM 单测 — 跨平台 SIP / PS / RTP / MANSCDP 核心逻辑（约 1,900+ case）
./gradlew :shared:jvmTest

# 2) UI 单测（Compose Multiplatform commonTest）— Mapper / Composite Actions 等 UI 纯逻辑
./gradlew :composeApp:testDebugUnitTest

# 3) Android Robolectric 单测（JVM 跑 Android API，无需模拟器）
./gradlew :androidApp:testDebugUnitTest

# 4) Android Instrumentation 测试（需要真机或模拟器）— Activity smoke E2E
./gradlew :androidApp:connectedAndroidTest
```

CI（`.github/workflows/ci.yml`）在每个 PR / push 跑主 job（KMP 元数据 fast-fail → 共享层单测 → Android 单测 → Android Debug APK）与 iOS 门禁 job（macOS runner，验证 iOS framework 能编译过）。提 PR 到 main 前，本地 4 个主 job 命令全绿 = CI 八成绿。

## 兼容平台

<!-- TODO-VERIFY: 下表为作者单方声明，仓内无任何测试报告或联调记录佐证；发布前请补一份联调记录或把表述改为“作者已联调，记录待补” -->

| 平台 | 验证状态 |
| --- | --- |
| WVP-Pro | ✅ |
| EasyGBS | ✅ |
| LiveGBS | ✅ |
| UVP | ✅ |

## iOS

> ⚠️ iOS 端目前**只提供源码编译**，没有 App Store / TestFlight / IPA 安装包，Release 页只有 Android APK。

Xcode 项目未提交（每台机器本地生成），首次跑：

```bash
brew install xcodegen
cd iosApp
xcodegen generate
open iosApp.xcodeproj
```

Xcode 里选任一 iOS 15+ 设备（模拟器或真机，真机用 Personal Team 免费签名可跑 7 天）⌘R。KMP framework 由 Xcode preBuildScript 自动拉起 `./gradlew :composeApp:linkDebugFrameworkIosSimulatorArm64`，首次编译 3–5 分钟。

> 更多细节看 [`iosApp/README.md`](iosApp/README.md)。iOS 无应用内升级（入口自动隐藏，每次都要重编）；iOS 网络配置入口直接隐藏。

<!-- TODO-VERIFY: iOS 版本号与 Android 漂移（iosApp/project.yml 写 1.1.0，Android 为 1.0.17），发版前请统一版本号口径 -->

## 从源码构建

```bash
# 需要 JDK 17
export JAVA_HOME=/opt/homebrew/opt/openjdk@17

# Android 真机 / 模拟器
./gradlew :androidApp:installDebug

# 生成 release APK（已配置 release 签名）
./gradlew :androidApp:assembleRelease
# 产物：androidApp/build/outputs/apk/release/androidApp-release.apk
```

Release 签名有 fail-fast：无 `~/.gradle/uvp-sim-keystore.properties` 则拒绝出包，贡献者本地只能出 debug 包。

## 已知限制（先说清楚）

- **iOS 只有源码**：无 IPA / TestFlight；Xcode 16 + xcodegen + 首次编译 3–5 分钟 + 真机 7 天免费签名；iOS 无应用内升级。
- **H.265 的 PS 封装可信度低于 H.264**：H.265 的 PS 封装路径未像 H.264 那样展开，音频在 M1 中不复用（`PsMuxer.kt` 注释自承）。
- **iOS SceneKit 路径是半成品**：`security_camera.scn` 需手动转换，缺失时会打 `SCENEKIT_USDZ_MISSING` 并兜底占位；3D 预览以 Filament GLB 为准。
- **1.0.11 及更早版收不到升级提示**，必须手动装一次（CHANGELOG 多次提醒）。
- **VPN 并存时 Contact 地址选错**会导致 ACK 被 `MismatchSource` 拒（见 `docs/specs/sip-contact-vpn-routing.md` 记录的真实故障）。
- **全部中文 UI**：`composeApp` 约 621 处硬编码中文字符串，业务页面无英文版。

## Contributing

欢迎 Issue / PR。提交前请确认本地 4 个 gate 全绿：

```bash
export JAVA_HOME=/opt/homebrew/opt/openjdk@17
./gradlew :shared:jvmTest
./gradlew :composeApp:testDebugUnitTest
./gradlew :androidApp:testDebugUnitTest
./gradlew :androidApp:assembleDebug
```

- 分支策略：trunk-based — `main` + 短 feature 分支
- commit 约定：`<type>(<scope>): <description>`（如 `feat(sip): T03 SIP 状态机`），常用 type：`feat / fix / refactor / docs / test / chore / perf / ci`
- 测试：协议 / 领域层改动必须配 `shared/src/commonTest/` 单测；UI 行为改动配 `composeApp/src/commonTest/` 或 `androidApp/src/test/`

## 关于作者

**全栈开发工程师**，熟悉 Java / Python / Go / C++ 及前端。常年扎根安防一线，主要深耕**音视频传输**与**视觉分析**方向，参与过多个大型项目（城市级监控、雪亮工程等）。运维高峰期，个人在管安防摄像机超过 **8 万台**。这段经历是做这个项目的背景，不是产品的性能指标。

除本项目外，作者也承接定制化项目开发，已落地并可直接体验的方向包括城市级监控系统、移动终端调度系统、明厨亮灶系统。需求方 / 集成商欢迎联系体验或业务洽谈。

## 联系我

遇到 Bug、想要新功能、做平台兼容性反馈，欢迎提 [Issue](https://github.com/Frank-Coding97/uvp-gb28181-sim/issues) 或加微信交流（微信号：MTudou123），扫码加我：

<img src="docs/contact/wechat-card.jpg" alt="微信名片" width="240">

技术问题请优先走 Issue，讨论过程能被后来的人检索到。

### 打赏

如果你觉得这个项目对你有帮助，欢迎打赏支持，金额随意：

<img src="docs/contact/wechat-pay.jpg" alt="微信支付" width="240">
<img src="docs/contact/alipay-pay.jpg" alt="支付宝" width="240">

## 位置数据流向

Android v1 起 MobilePosition NOTIFY 上报的经纬度 / 速度 / 方向 / 高度来自**手机真实 GPS**（`LocationManager`，GPS + NETWORK provider 精度择优）；iOS 走 `CLLocationManager` 真实定位，同款流程。

- **数据流**：手机 GPS 硬件 / 基站定位 → 系统定位服务 → GB28181 NOTIFY XML → **仅传输到用户在应用内配置的国标上级平台**
- **不 phone home**：项目自身没有远程服务器；采集到的位置数据不会发到任何第三方或项目维护者的服务器
- **不第三方分享**：用户配置的国标平台不是 Google Play / Apple App Store 定义的 "third party"，那是用户信任的目标
- **权限**：应用首次冷启动请求 `ACCESS_FINE_LOCATION` + `ACCESS_COARSE_LOCATION`。用户拒绝或系统关闭定位服务时，设备端**完全不发送**任何 MobilePosition NOTIFY（无位置数据传出）
- **无后台定位**：应用仅在前台跑时监听位置；未申请 `FOREGROUND_SERVICE_LOCATION`，锁屏 / 切后台后系统会自动断开定位

## License

MIT — see [LICENSE](LICENSE)

<details>
<summary>法律声明与免责声明</summary>

本项目（含源代码、文档、示例配置及编译产物）仅面向**合法的技术学习、协议研究与授权测试**。使用前请完整阅读本节。

1. **使用边界**：仅可在**你拥有所有权，或已取得书面授权**的设备、网络与平台上使用。严禁用于任何未经授权的设备接入、信令探测、视频调阅、位置追踪或其他侵入性行为。本项目是**终端（被控端）模拟器**，用于替代真实摄像机做联调与压测；它不具备扫描、爆破、绕过鉴权或批量接管他人在线设备的能力，也不提供任何第三方平台的账号、密钥或接入凭证。
2. **合规责任**：使用者须遵守所在地法律法规，包括但不限于《中华人民共和国网络安全法》《数据安全法》《个人信息保护法》《治安管理处罚法》以及《中华人民共和国刑法》的相关规定。将本项目用于未经授权的监控、窃取公民个人信息、干扰他人网络正常运行等用途，可能构成违法或犯罪，**一切法律后果与连带责任由使用者自行承担**。
3. **数据与隐私**：项目自身不含任何远程服务器、遥测或后台上报。信令、媒体流与位置数据仅发往**使用者在应用内自行配置的国标平台**。数据的流向、留存与二次使用完全由使用者的配置与行为决定。
4. **无担保**：软件按「现状」（AS IS）提供，不附带任何明示或默示担保。
5. **名称与商标**：「GB/T 28181」是国家标准编号，本项目与该标准的制定机构无隶属关系，亦未获得其背书或认证。文中出现的海康威视、大华、宇视、华为等名称与商标归各自权利人所有，仅用于说明兼容性，不构成合作或授权关系。
6. **第三方组件**：本项目依赖的第三方库遵循各自的许可证。MIT 许可仅授予著作权层面的使用自由，并不豁免上述任何使用边界与合规义务。

如你不同意本声明的任何条款，请立即停止使用并删除本项目的全部副本。
</details>

---

<p align="center">
  <a href="https://github.com/Frank-Coding97/uvp-gb28181-sim/stargazers"><img src="https://api.star-history.com/svg?repos=Frank-Coding97/uvp-gb28181-sim&type=Date" alt="Star History" width="600"></a>
</p>

<p align="center">
  <sub>觉得有用请点 Star。国内用户请从 <a href="https://gitee.com/Frank-Coding/uvp-gb28181-sim">Gitee 镜像</a>下载 APK，速度更快；英文版见 <a href="README_en.md">README_en.md</a>。配套上级平台见 <a href="https://github.com/Frank-Coding97/uvp-gb28181">UVP-GB28181</a>，桌面压测工具见 <a href="https://github.com/Frank-Coding97/uvp-gb28181-sim-desktop">UVP GB28181 Sim Desktop</a>。</sub>
</p>
