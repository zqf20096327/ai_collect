<p align="center"><img src="docs/media/icon.png" width="88" alt="Codex Mobile" /></p>
<h1 align="center">Codex Mobile</h1>
<p align="center"><strong>将ChatGPT智能体装进口袋</strong><br/>Android 上的 GPT 手机端 Agent · 从对话到行动</p>
<p align="center">
  <a href="https://github.com/realme-realme/codex-mobile/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/realme-realme/codex-mobile?style=flat-square&color=171717" /></a>
  <a href="https://github.com/realme-realme/codex-mobile/releases"><img alt="APK downloads" src="https://img.shields.io/github/downloads/realme-realme/codex-mobile/total?style=flat-square&color=10a37f&label=APK%20downloads" /></a>
  <img alt="Android 8+" src="https://img.shields.io/badge/Android-8.0%2B-10a37f?style=flat-square" />
  <a href="LICENSE"><img alt="AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-525252?style=flat-square" /></a>
</p>
<p align="center"><a href="https://github.com/realme-realme/codex-mobile/releases/latest/download/Codex-Mobile-arm64.apk"><strong>⬇ 直接下载 Android APK</strong></a> · <a href="https://github.com/realme-realme/codex-mobile/releases/latest">版本说明</a> · <a href="README.en.md">English</a> · <a href="https://github.com/realme-realme/codex-mobile/issues">反馈问题</a></p>

![Codex Mobile — ChatGPT 手机端 Agent](docs/media/hero.png)

把想做的事说出来，在手机上查看 Agent 的回答、工具调用与执行结果。Codex Mobile 把模型对话、手机操控、文件工作区和终端放进一个简洁的原生 Android 界面。

这是独立社区应用，**不是 OpenAI 官方 ChatGPT / Codex 客户端**。可自行配置模型服务；引擎支持时，也会显示 ChatGPT / Claude 订阅授权入口。授权可用性与模型范围以服务方和引擎为准，应用不附带订阅或 API 额度。

## 你可以用它做什么

| 能力 | 在手机上的体验 |
|---|---|
| **GPT / 兼容模型接入** | 配置服务地址、API Key 和模型；引擎支持时可使用订阅授权。工具能力取决于模型与服务。 |
| **手机端 Agent** | 授权后读取屏幕、点击、输入和执行操作；敏感步骤通过手机确认框由你决定。 |
| **文件与终端** | 管理工作区，让 Agent 阅读文件、处理数据、运行命令并交付结果。 |
| **本机 / 远程工作** | 使用内置本机运行环境，也可连接自己的远程主机。本机运行环境不等于模型离线运行。 |
| **可见的执行过程** | 查看流式回答、工具调用、执行状态、确认请求与历史会话。 |
| **轻量交互** | 全新黑白界面、浅深色主题、清晰导航与按需权限。 |

![界面预览：会话、设置、快捷入口与权限](docs/media/screens.png)

*来自测试数据的界面展示；示例内容不代表实际模型输出。手机操控功能需手动授权。*

## 下载与开始使用

1. **[点击直接下载 APK](https://github.com/realme-realme/codex-mobile/releases/latest/download/Codex-Mobile-arm64.apk)**。当前包适用于 Android 8.0+、ARM64 手机；不支持 iPhone 或 32 位 Android。
2. 安装并打开 Codex Mobile，按引导准备本机运行环境，或连接自己的主机。
3. 在模型服务中填入服务地址、API Key 和模型；若显示订阅入口，也可按浏览器提示授权。需要手机操作时，再按引导开启对应权限。

初次解压运行环境需要额外存储空间；访问在线模型与下载更新需要网络。模型费用由你选择的服务商收取。

**想先试一试？** 从“阅读工作区项目，列出三个可改进点”“把这份表格整理为周报”这类任务开始。手机操作请先用测试内容，并逐项确认授权。

### 安装问题

| 问题 | 处理方式 |
|---|---|
| 浏览器弹出 APK 下载提醒 | 从本仓库 Release 下载并核对校验值，再允许浏览器安装来源。 |
| 显示签名冲突 / 无法覆盖安装 | 公开版使用固定发布证书，不能覆盖此前本地调试签名。先保留、导出所需数据，再决定是否卸载旧版；卸载会删除应用私有数据。 |
| 有 ChatGPT Plus / Pro 就能直接用吗？ | 引擎支持时可尝试订阅授权；能否登录、可用模型和限额取决于服务方与引擎。API Key 渠道单独计费，订阅不等于 API 额度。 |
| 模型可以聊天但不能操作手机 | 检查模型工具调用支持、手机操控权限和执行确认。不同服务的能力会有差异。 |
| 下载较慢 | 可在 [Releases](https://github.com/realme-realme/codex-mobile/releases) 查看完整资产；APK 放在 Release 中，不需要编译源码。 |

校验文件：**[SHA256SUMS](https://github.com/realme-realme/codex-mobile/releases/latest/download/SHA256SUMS)**。当前为早期公开版本，设备兼容性持续验证中。

## 本次公开版本

**v1.0.10** 提供完整源码与可直接安装的 ARM64 APK：

- Codex Mobile 名称、启动图标与统一的界面设计。
- 简化首页与导航，移除桌宠及第二主页切换入口。
- 修复部分 Android 设备上操作确认弹窗无法响应真实手指点击的问题。
- 更新与社区反馈入口统一指向本仓库，公开包采用固定发布签名。

已在 Android 14 真机确认弹窗可响应手指点击；此前相关原生测试 363 项通过。公开构建记录见 [发布检查](docs/testing/public-release.md)。这些结果不代表所有机型都已验证。

## 开发与开源

技术栈：**Flutter / Dart + Kotlin + 本机 Linux 运行环境**。

```bash
git clone https://github.com/realme-realme/codex-mobile.git
cd codex-mobile
# 准备 Flutter、JDK 17、Android SDK 与对应 ABI 运行时
bash runtime/build-runtime.sh arm64-v8a
bash tooling/build-apk.sh -f arm64
```

完整环境、签名与发行步骤见 [构建和发布](docs/release.md)；架构说明见 [docs/architecture.md](docs/architecture.md)。

欢迎用 [Issues](https://github.com/realme-realme/codex-mobile/issues) 提交体验反馈、设备兼容情况与功能建议。目前暂不接受外部 PR，详见 [贡献说明](CONTRIBUTING.md)。如果这个项目对你有用，欢迎点一个 **Star**，也欢迎把下载页分享给需要手机 Agent 的朋友。

源码按 **[AGPL-3.0](LICENSE)** 发布。版权、组件许可及美术说明见 [NOTICE](NOTICE)、[第三方声明](THIRD_PARTY_NOTICES.md) 和 [ASSETS.md](ASSETS.md)。ChatGPT、Codex、OpenAI 等名称和商标属于各自权利人。
