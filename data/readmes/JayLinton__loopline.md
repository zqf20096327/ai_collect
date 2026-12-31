<p align="center">
  <img src="docs/loopline.svg" alt="Loopline" width="84" height="84">
</p>

<h1 align="center">Loopline</h1>
<p align="center"><strong>简体中文</strong> · <a href="README.en.md">English</a></p>

<p align="center"><strong>轻量、精致的跨平台 AI 客户端。用自己的 API Key，在同一段对话里自由切换模型。</strong></p>

<p align="center">
  <a href="https://github.com/JayLinton/loopline/releases/tag/v0.26.3"><img alt="Windows 0.7.1" src="https://img.shields.io/badge/Windows-0.7.1-365c92?style=flat-square"></a>
  <a href="https://github.com/JayLinton/loopline/releases/tag/v0.26.3"><img alt="Android 0.26.3" src="https://img.shields.io/badge/Android-0.26.3-28705b?style=flat-square&logo=android&logoColor=white"></a>
  <a href="LICENSE"><img alt="License: Apache 2.0" src="https://img.shields.io/badge/License-Apache%202.0-386b61?style=flat-square"></a>
  <img alt="18 providers" src="https://img.shields.io/badge/Providers-18-565e73?style=flat-square">
  <img alt="Chinese and English" src="https://img.shields.io/badge/UI-ZH%20%C2%B7%20EN-545964?style=flat-square">
  <a href="https://github.com/JayLinton/loopline/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/JayLinton/loopline/total?style=flat-square&color=c94a29"></a>
  <a href="https://github.com/JayLinton/loopline/commits/master"><img alt="Last commit" src="https://img.shields.io/github/last-commit/JayLinton/loopline?style=flat-square&color=595b76"></a>
</p>

<p align="center"><a href="https://github.com/JayLinton/loopline/releases/download/v0.26.3/Loopline-0.7.1-x64-setup.exe"><strong>下载 Windows 安装版</strong></a>　·　<a href="https://github.com/JayLinton/loopline/releases/download/v0.26.3/Loopline-0.7.1-x64-standalone.zip">免安装 ZIP</a>　·　<a href="https://github.com/JayLinton/loopline/releases/download/v0.26.3/Loopline-0.26.3.apk"><strong>下载 Android APK</strong></a></p>

![Loopline 的 Windows 代码阅读界面与 Android 思考强度滑块](docs/loopline-platforms.png)

## 为什么选 Loopline

**写到一半，随手问一句。** Windows 默认开启全局快捷键。即使主窗口最小化或收进托盘，按 <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>Space</kbd>，就能在文档上方打开快速提问窗口。改完一句话就接着写，想追问时再把对话转到主窗口。[在官网试试快速提问](https://loopline.thelinai.com/#ask-heading)。

**下载轻巧，融入系统。** Windows 安装包 **6.83 MB**，Android APK **710 KB**。两端分别使用系统 WebView2 和 Android WebView，无需额外打包浏览器内核。电脑上有独立的原生窗口和系统托盘，手机上能从相册选图、在后台继续生成回答。

**为不同屏幕安排阅读空间。** 电脑上可以调节正文宽度，手机上透过磨砂菜单仍能看见对话。切换深浅色时，正文、代码块和公式也会跟着变。

**换模型，保留原来的答案。** 从任意一条消息新建分支，再切换模型继续问。重新生成后可以逐版对照，喜欢的回答可以单独收藏。模型按服务商分组，同名模型也能分清来自哪个接口。

**把长对话读下去。** 用对话目录回到某个问题，或搜索关键词跳到原句。向上翻阅时，新内容不会把你拉回底部。代码支持语法高亮与换行，公式在本地渲染，表格可以导出 CSV。

**自己决定发送哪些历史。** 选一条消息作为上下文起点，或只保留最近几轮。切换服务商时默认携带历史，也可以在「对话偏好」中选择每次询问或自动隔离。聊天记录加密保存在本机，无需注册 Loopline 账号。

## 下载与开始使用

| 平台 | 选择安装包 | 使用环境 |
| --- | --- | --- |
| [Windows 0.7.1](https://github.com/JayLinton/loopline/releases/tag/v0.26.3) | [安装版](https://github.com/JayLinton/loopline/releases/download/v0.26.3/Loopline-0.7.1-x64-setup.exe) · [免安装 ZIP](https://github.com/JayLinton/loopline/releases/download/v0.26.3/Loopline-0.7.1-x64-standalone.zip) | x64，需 WebView2 |
| [Android 0.26.3](https://github.com/JayLinton/loopline/releases/tag/v0.26.3) | [下载 APK](https://github.com/JayLinton/loopline/releases/download/v0.26.3/Loopline-0.26.3.apk) | Android 9 及以上 |

Windows 构建暂未签名。免安装 ZIP 解压后运行 `Loopline.exe`，与安装版共用当前 Windows 账户的本地数据。升级前请先从托盘完全退出旧版。

1. 在 **设置 → 模型服务商** 选择 18 个官方预设之一，或填写自定义地址。
2. 输入 API Key，点击 **获取模型**，勾选需要的模型并保存。也可以手动输入模型 ID。
3. 在聊天顶部选择模型。支持 OpenAI Chat Completions、Responses、Anthropic 和 Gemini 原生接口。联网搜索和文件输入取决于模型、服务商及账户权限，费用由服务商收取。

## Windows 上的工作方式

- **在电脑和手机间继续对话**　在「设置 → 跨设备同步」连接自己的 WebDAV 目录，按需同步对话与附件、收藏、服务商配置和阅读偏好。点击「立即同步」时，Loopline 在本机加密变更，默认不上传服务商的 API Key。两端开启「同步 API Key」后可加密同步，关闭后远端已有密钥仍会保留。首次同步前建议导出备份，删除操作也会同步。
- **调整菜单材质**　在「设置 → 外观」选择玻璃、跟随系统或纯色。默认使用玻璃，在 Windows 10 上无需开启系统透明效果。

- **同时等几个回答**　不同对话可以并行生成。侧栏标出生成状态和已完成的未读回复，右键管理对话，按住 Ctrl 多选，拖动调整组内顺序。
- **自定义快捷键**　在设置中为快速提问等操作换键，冲突时会收到提示，也可以一键恢复默认。
- **直接处理素材**　拖入文件、粘贴截图后标注，或展开编辑长文本。正文宽度可选紧凑、标准和宽屏。

[Windows 使用说明、快捷键和构建步骤](desktop/README.md)

## Android 上的工作方式

从其他应用分享链接、图片或 PDF 到 Loopline，先预览草稿再发送。点击回答下方的分享按钮，可以把正文生成长图，保存到相册或分享。长按桌面图标能新建对话，长按历史记录可批量置顶或删除。

从相册选图后，左右滑动切换、双指缩放、下滑关闭。长按消息可以选取文字、引用或新建分支。开启后台生成后，切换到其他应用时可以继续接收回答。

![Android 对话、思考强度与模型切换示例](docs/overview.png)

## 思考档位，按模型来

服务商优先提供真实档位和输入输出能力。模型详情用应用内下拉多选设置各项。点 **重置** 会清除覆盖并恢复自动识别，思考档位按模型保存。

> 目录记录只供参考，实际支持范围以服务商为准。截图来自 Windows 测试版和 Android 模拟器，使用演示对话和示例配置。

**模型能力** 分开设置输入和输出类型。服务商未提供的资料由公共模型目录补全，菜单中的勾选项也可以手动调整。能力标签只记录模型信息，实际能发送的附件类型仍取决于客户端和接口。

## Android 用量与存储

- **用量统计** 按月显示成功回复次数、活跃天数和输入输出 Token。轻点顶部的服务商或模型，在原地展开菜单。查看全部服务商时，模型下方会标明所属服务商。点热力图中的日期查看当天用量。总量从 0.16.0 开始记录，按服务商和模型筛选从 0.17.0 开始。回复右侧的 Token 数可以在 **设置 → 对话偏好** 中关闭，≈ 表示估算。重新生成成功会计入，复制分支不会。服务商未提供完整用量时会标出估算次数，费用以服务商账单为准。
- **回收站** 默认保留 30 天，点 **保留天数**，在底部抽屉选择 7、14、30、90 天或填写 1 至 365 天。缩短保留期会立即删除项目时，确认前会显示数量。恢复对话会同时还原图片、收藏和回答版本。移除的待发图片可恢复到新草稿。应用关闭时到期的项目在下次启动清理，已导出的备份不受影响。
- **存储空间** 显示 Android 统计的应用、用户数据和缓存大小。清理网页、模型目录和版本缓存会保留对话、回收站、密钥和设置。

## Android 数据与隐私

- API 密钥、聊天记录和图片加密保存在设备上。Loopline 无需单独注册，Android 自 0.25.0 起支持与 Windows 共用 WebDAV 同步库。
- **设置 → 对话偏好 → 跨服务商上下文** 默认始终携带历史和附件。选择「每次询问」后，每次请求涉及其他服务商记录时都可单独决定。「自动隔离」仅使用当前服务商的历史和新输入，原对话保留。
- **＋ → 文件** 支持 PDF、UTF-8 TXT 和 Markdown，每条消息一个文件，上限 10.49 MB，每次请求文档合计最多 33.55 MB。联网开关按模型能力启用，可在模型详情中修正。服务商可能对原生搜索额外收费。
- 从旧版升级后，本机数据自动迁移到 SQLite。消息、附件、服务商和密钥按记录加密，迁移通过回读校验后才移除旧文件。
- 上下文占用为估算值，未获知窗口大小时按 32K 计算。达到 80% 时提醒，默认在 85% 时本地摘录较早的文字、略去早期图片。也可以选择只保留最近几轮，或关闭自动压缩。
- 目录站点仅收到公共目录下载请求。应用不会向它发送密钥、接口地址、模型名称或对话。检查更新或打开更新日志时会访问 GitHub。
- 备份默认不含 API Key，可排除图片和附件。敏感正文仍会保留。卸载前请导出加密备份并妥善保管密码。可导入 Windows 备份，恢复时选择合并或覆盖。

## 在手机和电脑之间迁移

在原设备的 **备份与恢复** 中导出加密的 `.loopline` 文件，传到另一台设备后导入并输入备份密码。默认不包含 API Key，也可以排除附件。日常跨设备同步可使用 WebDAV。Windows 会追加记录，重复导入可能产生副本。Android 可选择合并或覆盖。

## 开发与致谢

- [Windows](desktop/README.md#开发与测试) 使用 Tauri 2、React、TypeScript 和 Rust。在 `desktop/` 运行 `npm ci` 和 `npm run tauri build`。
- [Android](client/README.md#开发) 使用 Java、Android WebView 和本地 HTML、CSS、JavaScript。

感谢 [Lucide](assets/lucide-LICENSE)、[Lobe Icons](assets/lobe-LICENSE)、[markdown-it](client/vendor/markdown-it/LICENSE)、[KaTeX](client/vendor/katex/LICENSE) 和 [highlight.js](client/vendor/highlight/LICENSE)。

桌面字体使用 [Geist](desktop/public/assets/geist-LICENSE)。两端内置的精简模型目录来自 [Owlbay 与贡献者的 ModelInfo 数据](client/vendor/modelinfo-LICENSE)。

## 开源许可

Loopline 的原创代码采用 [Apache License 2.0](LICENSE)。第三方代码、字体、图标和模型数据遵循各自的许可证，详见上方的「开发与致谢」。

## 友情链接

[LINUX DO](https://linux.do/) · 新的理想型社区
