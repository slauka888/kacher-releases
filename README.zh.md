# Kacher — Windows 视频、音频和直播下载器

[English](README.md) · [Русский](README.ru.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [日本語](README.ja.md) · **中文**

**Kacher** 是一款 Windows 10/11 应用，用于保存视频、音频和直播，收集网页上的链接，并在本地处理媒体。清晰的队列、可见的画质设置，以及经过验证的结果，而不是悄悄替换。

[下载安装包](https://github.com/slauka888/kacher-releases/releases/latest) · [Chrome 扩展](https://github.com/slauka888/kacher-releases/releases/latest/download/KacherExtension.zip) · [官网](https://kacher.vercel.app) · [校验值](https://github.com/slauka888/kacher-releases/releases/latest/download/SHA256SUMS.txt)

![Kacher — Windows 视频和音频下载器](https://kacher.vercel.app/static/brand/kacher-app-icon.png)

## 2.7.1 新功能

- 新增“音乐”板块：开放曲库、网络电台、本地曲库与收藏 — 仅供收听。
- “电影”和“音乐”的播放与拖动更流畅，包括时长未知的流媒体。
- P2P 聊天改进：文件链接更清晰，重启后聊天记录仍保留。
- 批处理：RAW 流程的错误提示更清楚，并提供一键前往供应商官方 SDK 的按钮。


## 概览

- 在 Windows 上保存视频、音频和直播。
- “音乐”板块：开放曲库、网络电台、本地曲库与收藏 — 仅供收听。
- 批量下载：多个链接放进一个队列。
- 用 Chrome 扩展收集页面链接。
- 批量转码、提取音频和处理字幕。
- 本地处理：文件留在你的电脑上。
- 免费套餐和三个无每日下载上限的付费套餐。

## 适合谁

Kacher 面向经常在电脑上保存和处理媒体的人：创作者、剪辑师、研究人员、归档人员，以及希望获得可预期结果、而不是几十个标签页和随机文件名的人。

Kacher 不用于绕过 DRM、付费访问或服务的技术限制。只保存你有权使用的内容，并遵守访问网站的条款。

## 主要功能

### 一个链接，明确的结果

粘贴链接，查看可用选项，选择画质、格式和文件夹。Kacher 在开始前显示将保存什么，并在完成后验证真实文件。如果所选选项不可用，你会看到原因，而不是静默替换。

### 批量下载与链接收集

一次添加多个链接，并控制每个任务：暂停、重试、取消、继续。Chrome 扩展会收集页面上的媒体链接，并把选中的链接发送到应用——链接很多时很方便。

### 批量转码

Kacher 不只是下载。批量转码可提前选择容器、编码、分辨率、码率和输出文件夹，导出后验证实际文件。还可以提取音频、处理音轨、字幕和响度归一化。

### 格式与画质

支持 MP4、MKV、MOV、WebM、MP3 等常见容器；可选择分辨率和编码；每个结果单独文件夹。高级工作流可用 HDR 和专业编码，也支持 RAW/BRAW 等相机格式。这些是可选加分项，不是日常下载的必需条件。

### 直播

Kacher 可录制支持的直播，并提前显示时长、进度和套餐限制，避免事后才发现限制。

### 浏览器扩展

可选的 Chrome 扩展会收集页面上的视频、音频和流链接并交给 Kacher。扩展本身不下载文件——决策和处理都在桌面应用中进行。

### 本地处理与隐私

链接和文件在你的电脑上处理。Kacher 不会把已下载文件的内容上传到授权服务器。崩溃报告保存在本地，不会自动发送。账号和套餐只需要最少的数据。

## 专业相机与格式

这部分面向剪辑、调色和归档工作流，完全可选，不影响普通下载。

**Blackmagic RAW (BRAW)** — 原生解码器，支持 CUDA、OpenCL 和 CPU 模式并自动回退。分辨率缩放：完整、1/2、1/4、1/8。内置 Gen 5、Gen 4、Gen 4 6K、Gen 3 和 Gen 2 的 Blackmagic Film-to-Rec.709 LUT，可自动、手动或按相机选择。音频会保留。

**RED R3D** — 通过 REDline 解码（随 REDCINE-X PRO 安装）。GPU 平台可自动选择，也可强制 CUDA、OpenCL 或 CPU。如果未安装 REDline，Kacher 会显示明确错误，而不是静默失败。

**MXF 源** — 接受 MXF 输入并在本地解码；也支持 ProRes、DNxHD 和 DNxHR 源。

**专业输出** — Apple ProRes（Proxy、LT、422、HQ）、Avid DNxHD 和 DNxHR、无损 FFV1，通常为 MOV 或 MKV。Remux / 流复制可在不重新编码的情况下更换容器。

**HDR** — 当源文件带有元数据时，HDR10（PQ / SMPTE ST 2084）和 HLG（ARIB STD-B67）会连同 BT.2020 色域一起传递。SDR 源保持 BT.709。

**LUT** — 可从 DaVinci Resolve 导入 `.cube`，也可手动添加。相机配置包括 ARRI LogC3、Sony S-Log3、Canon C-Log2、RED Log3G10、Panasonic V-Log、DJI D-Log、Olympus OM-Log400。

**硬件编码** — 在可用时使用 NVIDIA NVENC、AMD AMF、Intel Quick Sync 和 Media Foundation；CPU 编码支持 H.264、H.265 和 AV1。实际速度取决于显卡、驱动和编码。

**音频** — 根据容器输出 AAC、Opus、FLAC、PCM 或 MP3；多声道保留在 Pro 和 Max 套餐中可用。

## 其他功能

这些功能存在，但不是普通下载的必需项：

- 内置编辑器：裁剪、特效、图片叠加、画面裁切；
- 静音剪切，带预览和 EDL 导出；
- 语音识别和字幕生成；
- 实验性的 P2P 聊天，支持文件传输和语音；
- 针对不稳定网络的代理收集与检测。

## 使用方式

1. **安装 Kacher。** Windows 10/11（64 位）安装包在 Releases 中。
2. **添加链接。** 粘贴一个或多个链接。Chrome 扩展可帮助从页面收集。
3. **选择结果。** 开始前可见画质、格式、编码和文件夹。
4. **保存文件。** 查看队列并打开已验证的结果。

## 快速入门

![首次启动设置向导](screenshots/first-launch.jpg)

![Kacher 主窗口](screenshots/main-window.jpg)

首次启动时，设置向导会检查所需组件（FFmpeg、yt-dlp 及相关工具），并提供从官方来源下载（带校验和验证）。可以拒绝——缺少组件的功能会明确说明缺少什么，而不是静默失败。

- **Windows 防火墙提示：**首次启动时 Windows 可能询问是否允许 `yggstack.exe`（P2P 传输助手）访问网络。请允许，至少对专用网络允许，以便 P2P 聊天和文件传输正常工作；如果取消，本地功能仍可用，但可能无法连接对端。
- **浏览器扩展：**从本版本下载 `KacherExtension.zip` 并解压，打开 `chrome://extensions`，启用开发者模式，选择“加载已解压的扩展程序”。扩展仅收集页面链接并发送给应用，本身不会下载任何文件。安装 Kacher 后，同一扩展也位于程序文件夹中（Kacher.exe 旁的 `extension\`）。
- **音乐：**仅供收听，本板块不会下载任何内容。在“音乐 → 我的音乐设置”中选择本地曲库文件夹，收藏以星标标记。收音机和开放曲库需要网络连接。
- **游戏：**Kacher 不附带游戏，也不内置模拟器。点击一次“下载模拟器”（Mesen，约 34 MB，SHA256 验证），或指定你自己的模拟器，再用“添加游戏”加入你自己的 ROM 文件——请只使用有权使用的文件。部分 ROM 和地区可能无法运行；PS2 还需要你自己的 BIOS 文件，Kacher 绝不会下载 BIOS。
- **电影：**该板块可以在你自己的电脑上运行媒体服务器。Kacher 仅在你确认后才提供从官方源下载服务器（Lampac，AGPL-3.0，带校验和验证），也可以在设置中按地址连接你已有的服务器。内置服务器仅监听本机，18+ 模块默认关闭。
- **Android TV 接收器：**APK 位于本版本中（`kacher-receiver.apk`），安装 Kacher 后位于 `<安装目录>\resources\android-receiver\`。将其复制到电视或手机（U盘或网络共享），允许安装来自未知来源的应用，安装后打开一次。两台设备必须处于同一家庭网络：在 Kacher（Cast/TV 板块）中选择电视，并在电视屏幕上确认配对。后续更新可直接由 Kacher 推送，无需线缆。
- **编辑器与批处理：**需要 FFmpeg（向导提供官方构建）。GPU 加速可选——没有受支持的显卡和驱动时，将使用 CPU 编码。

## 套餐

| 套餐 | 下载 | 画质 | 直播 | 并行 |
|---|---|---|---|---|
| Free | 每天 20 次 | 最高 480p | 每天 10 分钟 | 1 个下载 |
| Starter | 无每日上限* | 最高 720p | 每天 2 小时 | 2 个下载 |
| Pro | 无每日上限* | 最高 1080p | 每天 8 小时 | 3 个下载 |
| Max | 无每日上限* | 画质无限制 | 每天 24 小时 | 5 个下载 |

\* 公平使用：套餐面向个人使用，禁止滥用。

最新条款和支付见 [Kacher 官网](https://kacher.vercel.app/#pricing)。

## 系统要求

- Windows 10 或 Windows 11，64 位。
- 足够的磁盘空间用于输出文件和临时处理。
- 用于下载和首次启动的网络连接。
- 硬件加速取决于显卡和驱动。

## 安装

1. 从[最新版本](https://github.com/slauka888/kacher-releases/releases/latest)下载 `KacherSetup-<版本>.exe`。
2. 运行安装程序并按向导操作。
3. 首次启动时，Kacher 会自动检查并准备所需组件。
4. 登录账号或直接使用免费套餐。

安装包尚未代码签名，Windows 可能显示 SmartScreen 提示。这是正常现象；如需确认完整性，请校验 SHA256。

<details>
<summary>如何校验 SHA256</summary>

1. 从同一版本下载 `SHA256SUMS.txt`。
2. 在 PowerShell 中运行：

```powershell
Get-FileHash .\KacherSetup-<版本>.exe -Algorithm SHA256
```

3. 将结果与 `SHA256SUMS.txt` 中该文件对应的行比较。

</details>

## 更新

Kacher 会提示新版本并提供安装包，不会在用户不知情的情况下静默安装。每个版本都会发布更新说明。

## 常见问题

**Kacher 免费吗？**
有免费套餐，带每日下载限制。付费套餐取消每日上限，并提供更高画质、更长直播和更多并行任务。

**支持哪些网站？**
公开页面和直接媒体链接，前提是你有权保存该内容且不违反网站条款。Kacher 不绕过 DRM、付费访问或服务限制。支持范围会变化，请在应用中检查具体链接。

**文件保存在哪里？**
保存在你选择的文件夹。Kacher 在开始前显示路径，完成后验证真实文件。

**可以一次添加很多链接吗？**
可以。队列面向批量下载，Chrome 扩展可帮助收集链接。

**有视频转换功能吗？**
有，支持批量转码和音频提取。参数在开始前选择，导出后验证。

**可以录制直播吗？**
可以，支持受支持的直播。时长和套餐限制会提前显示。

**为什么 Windows 显示 SmartScreen？**
安装包尚未签名。请校验 SHA256，一致后继续安装。

**如何把授权转移到另一台电脑？**
在官网账号页面选择设备并申请转移。

## 权利与条款

只保存和处理你拥有或已获授权使用的内容。遵守访问网站的条款和适用法律。Kacher 不用于绕过 DRM、付费访问或服务限制。使用责任由用户承担。

安装前会显示许可协议。

## 支持

安装、付款、授权和设备转移问题请通过[账号与支持页面](https://kacher.vercel.app)联系。权利人的投诉也通过同一渠道处理。
