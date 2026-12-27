# XAiStudio

简体中文 | [English](README.en.md)

[![最新版本](https://img.shields.io/github/v/release/Snortom/CoderStudio?label=release&color=0ea5e9)](https://github.com/Snortom/CoderStudio/releases/latest)
[![支持平台](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux%20%7C%20HarmonyOS-0ea5e9)](#下载)
[![官方网站](https://img.shields.io/badge/website-coderstudio.cn-0ea5e9)](https://www.coderstudio.cn)

XAiStudio（原 Coder Studio）是一款面向开发者的一站式桌面工作台，将 API 调试、SSH / SFTP 远程管理、数据库客户端、AI 助手、项目管理、笔记、待办、流程图与思维导图整合在同一个应用中。

![XAiStudio](picture/index.png)

> 本仓库为 XAiStudio 官方发行仓库，仅用于发布各平台安装包与版本说明，不包含应用程序源代码。
>
> 品牌已升级为 XAiStudio；官网域名与 GitHub 仓库地址仍在迁移中，当前继续使用 coderstudio.cn 与 Snortom/CoderStudio，迁移完成后会统一更新。

- 官方网站：<https://www.coderstudio.cn>
- 下载地址：<https://github.com/Snortom/CoderStudio/releases/latest>
- 更新日志：<https://github.com/Snortom/CoderStudio/releases>
- 问题反馈：<https://github.com/Snortom/CoderStudio/issues>

## 下载

前往 [Releases](https://github.com/Snortom/CoderStudio/releases/latest) 页面下载最新版本。请根据操作系统与 CPU 架构选择对应安装包：

| 平台              | 架构                 | 安装包                                                              |
| ----------------- | -------------------- | ------------------------------------------------------------------- |
| Windows 10 / 11   | x64                  | `XAiStudio-<version>-x64.exe`                                     |
| Windows 10 / 11   | ARM64                | `XAiStudio-<version>-arm64.exe`                                   |
| macOS 13+         | Intel（x64）         | `XAiStudio-<version>-x64.dmg`                                     |
| macOS 13+         | Apple Silicon（arm64） | `XAiStudio-<version>-arm64.dmg`                                   |
| Linux             | x64                  | `XAiStudio-<version>-x86_64.AppImage`、`XAiStudio-<version>-amd64.deb` |
| Linux             | arm64                | `XAiStudio-<version>-arm64.AppImage`、`XAiStudio-<version>-arm64.deb`  |
| HarmonyOS 5.0+    | ARM64                | `XAiStudio-<version>-arm64.hap`、`XAiStudio-<version>-arm64.app` |

其中 `<version>` 为版本号，实际文件名还会包含平台与架构标识，请以 Releases 页面展示为准。下载前请确认设备架构，安装包与架构不匹配时应用无法启动。

> 国内网络环境建议优先使用官网下载页，速度通常更快：<https://www.coderstudio.cn>

## 安装

### Windows

1. 下载与系统架构匹配的 `.exe` 安装包。
2. 双击运行，按向导选择安装目录并完成安装。
3. 安装程序默认按「所有用户」安装，需要管理员权限。
4. 安装完成后自动启动，并在桌面与开始菜单创建快捷方式。

若首次运行时出现 Windows SmartScreen 提示，可点击「更多信息」→「仍要运行」。覆盖安装会保留已有配置与本地数据。

### macOS

1. 下载与芯片匹配的 `.dmg`：Intel 机型选择 `x64`，Apple Silicon 机型选择 `arm64`。
2. 打开磁盘映像，将 **XAiStudio** 拖入「应用程序」文件夹。
3. 从「应用程序」中启动 XAiStudio。

若首次启动提示「无法验证开发者」，可在「系统设置 → 隐私与安全性」中允许打开。若提示应用已损坏，通常是 Gatekeeper 隔离属性导致，可执行：

```bash
sudo xattr -dr com.apple.quarantine /Applications/XAiStudio.app
```

### Linux

AppImage（免安装）：

```bash
chmod +x XAiStudio-<version>-x86_64.AppImage
./XAiStudio-<version>-x86_64.AppImage
```

如果系统缺少 FUSE 2：

```bash
sudo apt install libfuse2        # Ubuntu 22.04 / Debian 11
sudo apt install libfuse2t64     # Ubuntu 24.04 及以上

# 或者不依赖 FUSE，直接解包运行：
./XAiStudio-<version>-x86_64.AppImage --appimage-extract-and-run
```

Debian / Ubuntu 安装 deb：

```bash
sudo apt install ./XAiStudio-<version>-amd64.deb
```

arm64 设备请将文件名中的 `x86_64` / `amd64` 替换为 `arm64`。

### HarmonyOS

1. 下载 ARM64 架构的 `.hap` 或 `.app` 安装包（`.app` 为包含全部模块的应用包）。
2. 在设备上开启开发者模式与 USB 调试，连接电脑后使用 HarmonyOS SDK 中的 `hdc` 工具安装：

```bash
hdc install XAiStudio-<version>-arm64.hap
# 或
hdc install XAiStudio-<version>-arm64.app
```

3. 安装完成后在桌面或应用列表中启动 XAiStudio。

## 系统要求

| 平台    | 最低要求                                                                                         |
| ------- | ------------------------------------------------------------------------------------------------ |
| Windows | Windows 10 及以上，x64 或 ARM64                                                                  |
| macOS   | macOS 13 (Ventura) 及以上，Intel 或 Apple Silicon                                                |
| Linux   | 主流 64 位发行版（x86_64 / arm64）；AppImage 需要 FUSE 2，或使用 `--appimage-extract-and-run` 运行 |
| HarmonyOS | HarmonyOS NEXT（5.0）及以上，ARM64                                                            |
| 硬件    | 4 GB 内存及以上，建议预留 2 GB 磁盘空间                                                          |

> XAiStudio 目前仅提供 64 位版本，不支持 32 位系统。

## 功能概览

- API 调试
- SSH / SFTP
- 数据库
- AI 助手与全局 Copilot
- 项目管理
- 笔记
- 待办
- 流程图与思维导图
- 错误日志与反馈中心
- 插件系统与能力市场

## AI 助手

AI 已深度融入 API 调试、数据库、SSH、笔记、待办与项目管理等日常开发环节，无需切换到其他聊天工具，在当前位置即可获得帮助。

### 模型接入

- 支持 OpenAI 兼容接口、Anthropic Claude、DeepSeek、通义千问、Kimi、Gemini、Ollama 本地模型，以及系统代理与 one-api 类自建网关。
- 每个服务商可单独配置 API Key、Base URL 与模型名称，密钥使用 `safeStorage` 结合系统密钥环加密保存在本地。
- 按任务类型自动路由：隐私敏感任务优先本地模型，SQL 类任务优先生成能力强的模型，API 类任务优先通用模型。
- 支持流式输出、上下文管理、Token 计量、连接测试与模型健康检查。

### 全局 Copilot

- **Ctrl+I 随时唤起**：在任意模块通过命令面板向 AI 提问，支持连续对话与流式回复。
- **上下文感知**：自动带上当前终端、笔记、待办等上下文，也可用 `@` 引用笔记与待办内容。
- **工具模式**：AI 可调用应用能力完成多步任务，工具调用过程以卡片展示，高危操作执行前需确认。
- **就地提问**：选中文本后直接提问，结果可替换选中的内容。
- **角色与历史**：支持自定义 AI 角色、斜杠命令、对话历史查看、重新生成与中断回复。
- **语音输入**：在笔记与项目描述中录音，由 AI 自动转写为文字。

### 场景能力

| 模块 | 能做什么 |
| --- | --- |
| API 调试 | 生成测试用例与断言、Mock 数据、分析响应结构、生成调用代码、清理与对比 OpenAPI 文档、解析 Socket 报文 |
| 数据库 | 自然语言生成 SQL、优化与解释 SQL、方言转换、生成建表语句、分析表结构、生成测试数据、诊断慢查询与执行计划 |
| SSH / SFTP | 自然语言转 Shell 命令、命令补全、终端报错诊断、进程分析、生成 SFTP 操作命令、关键词与预设命令生成 |
| 笔记 | 续写、润色、总结、翻译、生成标题与标签、整理大纲、生成模板、基于知识库的 RAG 问答 |
| 待办 | 自然语言创建待办、任务拆分、优先级与截止日期建议、自动分类、提醒建议、当日摘要 |
| 项目管理 | 生成 WBS 与里程碑、风险预警、健康度分析、项目周报、文档分析与总结 |
| 流程图 | 自然语言生成流程图、解释、优化与分析 |
| 首页 | AI 日报、下一步行动建议、图片理解 |
| 系统与反馈 | 错误日志诊断与聚类、反馈分类与回复草稿、系统巡检、备份摘要与诊断、跨模块洞察 |

### 隐私与配额

- AI 在本地优先的前提下工作，可对隐私敏感场景强制使用本地模型，避免数据上云。
- 本地 Ollama 与自有 API Key 不消耗系统配额；系统提供的模型按会员等级限制调用次数与 Token 用量。
- 云端 AI 需要登录账号并保持网络连接，剩余配额与用量可在用户中心查看。

## 自动更新

应用内置自动更新能力。登录账号后，可在「顶部状态→ 点击更新按钮」中检查、下载并重启安装新版本，也可以开启「启动时自动检查更新」。

- 自动更新由官方更新源提供；GitHub Releases 用于手动下载完整安装包、查看历史版本与回滚。
- 应用不会在后台强制安装更新，下载完成后由你决定何时重启。
- 升级前建议先通过「数据备份」导出一份本地数据。

## 数据与隐私

- 应用数据默认保存在本地，绝大多数本地功能无需登录即可使用。
- 密码、Token 等敏感字段使用 `safeStorage` 结合系统密钥环加密存储。
- 登录、会员、应用市场与 AI 等在线功能会将必要请求信息发送至官方服务器。

## 常见问题

### macOS 提示「应用已损坏，无法打开」怎么办？

先确认下载的安装包与芯片架构匹配。若架构正确，通常是 Gatekeeper 隔离属性导致，执行上文 `xattr` 命令后再尝试打开。

### Linux 上 AppImage 无法运行怎么办？

确认已赋予可执行权限，并安装 FUSE 2（`libfuse2` 或 `libfuse2t64`）。如果无法安装 FUSE，可使用 `--appimage-extract-and-run` 参数运行。

### Windows 安装时出现 SmartScreen 提示？

点击「更多信息」→「仍要运行」即可继续安装。请确保安装包来自本仓库 Releases 或官网，避免使用来源不明的文件。

### 是否支持 32 位系统？

不支持。当前版本仅提供 Windows x64 / ARM64、macOS Intel / Apple Silicon、Linux x86_64 / arm64、HarmonyOS ARM64 安装包。

### 覆盖安装会丢失数据吗？

不会。应用配置与本地数据库独立于安装目录，覆盖安装或升级不会删除已有数据。仍建议在升级前备份重要数据。

### 自动更新提示需要登录？

软件更新属于登录门槛操作，请先登录账号，再进入「设置 → 软件更新」检查更新。也可以直接从 Releases 下载新版本覆盖安装。

### 如何回滚到旧版本？

从 Releases 下载旧版本安装包覆盖安装即可。回滚前请备份数据，旧版本可能无法读取新版本已升级的数据库结构。

### 下载速度慢怎么办？

优先使用官网下载页；GitHub Releases 可作为备用渠道。

## 反馈与支持

- 官网：<https://www.coderstudio.cn>
- 问题反馈：<https://github.com/Snortom/CoderStudio/issues>

提交问题时请尽量附上以下信息，便于快速定位：

- 操作系统版本与 CPU 架构
- XAiStudio 版本号（「设置 → 关于」中查看）
- 复现步骤、预期结果与实际结果
- 相关截图或错误日志

## 版权

Copyright © 2026 Cloud. 保留所有权利。

本仓库仅用于分发 XAiStudio 官方安装包。未经授权，请勿修改安装包、二次打包或以官方名义分发。
