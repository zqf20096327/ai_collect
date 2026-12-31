# DictaScript

[![License: Apache-2.0](https://img.shields.io/github/license/Sky01-demon/DictaScript?style=flat-square)](LICENSE)
[![Latest release](https://img.shields.io/github/v/release/Sky01-demon/DictaScript?style=flat-square)](https://github.com/Sky01-demon/DictaScript/releases)
[![Platform: Windows 10/11](https://img.shields.io/badge/platform-Windows%2010%2F11-0078D4?style=flat-square)](#快速开始)

[English](README.en.md) | 简体中文

DictaScript 是一个本地优先的 Windows 自动化流程（RPA）平台，安装包同时附带桌面语音助手。

本仓库只包含两个产品：**DictaScript 自动化流程平台** 与 **DictaScript 语音助手**。随包版与独立桌面助手的入口、默认热键和设置边界见[下方对照](#平台随包版与独立桌面助手)。

![DictaScript 流程画布：打开示例订单后台、提取今日订单、按订单数分支并推送通知或记录日志](docs/assets/canvas-example.png)

*流程画布示例（合成数据）：打开示例订单后台 → 提取今日订单 → 按订单数分支 → 推送通知 / 记录日志。*

## 快速开始

### 下载安装

- 安装包在 [Releases](https://github.com/Sky01-demon/DictaScript/releases) 发布；当前最新版本为 `v0.9.2`，下载 `DictaScript-Setup-0.9.2.exe`。
- 系统要求：Windows 10/11 x64。安装包包含 DictaScript 主平台、语音助手、语音模型及许可材料；Tauri 版的外部浏览器拾取无需安装浏览器扩展，`browser-extension/` 仍随源码提供。
- 当前安装包未做正式 Authenticode 代码签名，Windows 可能显示未知发布者提示；校验值见对应 Release。

### 跑通第一条流程

1. 启动 DictaScript，画布会从「开始」节点起步。
2. 从左侧组件库拖入一个组件，它会自动接在流程末尾。第一次试跑可以用 **数据处理 → 设置变量** 或 **系统交互 → 输出日志**。
3. 选中节点后填写参数，然后点击工具栏的 **运行**。结果会显示在底部的 **运行日志 / 变量 / 输出结果** 标签页。
4. 需要桌面、浏览器或文件自动化时，从组件库添加对应组件，配置目标元素或路径后再点 **运行** 调试。
5. 点击工具栏的 **语音助手** 可打开随包助手；默认语音热键为 `Ctrl+Alt+V`。

## 自动化流程平台

- 可视化流程编排：画布与清单编辑（画布框选、清单 Ctrl/⌘ 多选后批量删除）、变量、条件/循环、断点单步、运行日志与输出面板。
- 桌面自动化：Windows UIA 控件操作、全局桌面录制、窗口控制、键鼠输入。
- 浏览器自动化：Playwright 驱动内置/外部 Edge、Chrome，复用登录态，支持页内元素拾取。
- 丰富的内置组件：文件、进程、Python、通知、截图、邮件、数据库、Office/PDF、定时任务等。
- AI 助手：使用 OpenAI 兼容接口生成/修复流程与执行 AI 组件；配置只保存在本机。
- 可导出独立的可运行机器人目录（`.rpa.json` 流程文件 / 双击即运行的 EXE）。
- 当前桌面版基于 **Tauri 2**（`src-tauri/` + `src-python/`）。

## DictaScript 语音助手

位于 `desktop-agent/`，是平台随包的 Windows 桌面浮窗（pywebview/WebView2）：

### 平台随包版与独立桌面助手

平台工具栏打开的是随包版（启动安装目录中的 `voice-assistant\DictaScript 语音助手.exe`）。另有一个维护在[单独仓库](https://github.com/Sky01-demon/DictaScript-VoiceAssistant)的独立桌面助手发行版。两者入口、默认热键和设置均不互通：

| 想使用哪一份 | 从哪里打开 | 默认语音热键 | 设置与脚本 |
| --- | --- | --- | --- |
| 平台随包语音助手 | 平台工具栏，启动安装目录中的随包程序 | `Ctrl+Alt+V` | 默认复用平台 AI 配置；其他设置与数据由随包助手单独保存 |
| [独立桌面助手](https://github.com/Sky01-demon/DictaScript-VoiceAssistant) | [独立版 Releases](https://github.com/Sky01-demon/DictaScript-VoiceAssistant/releases) 的安装包或便携包 | `Ctrl+Alt+D` | 程序、模型设置和脚本库均独立，不会自动沿用平台的配置或脚本 |

随包助手默认读取平台 AI 配置（`%APPDATA%\free-rpa\ai-config.json`）；它自己的设置文件默认是 `%APPDATA%\free-rpa\desktop-agent.json`，数据与脚本默认在 `%USERPROFILE%\rpa-agent-data`（可用环境变量覆盖）。独立版的设置和脚本不会与随包版自动同步。

- 本地语音识别：默认离线 **SenseVoiceSmall int8**（sherpa-onnx）；说完约 0.5 秒静音自动结束（Silero VAD）；也支持 SAPI / 云端 / 本地 OpenAI 兼容识别路线。
- 输入方式：语音或直接打字；快捷指令走本机确定性路由，不截图、不调用模型。
- 浮窗：可拖动、可一键收成 52px 单行条，单行仍可输入、发送、停止、切换模式。
- 三种模式：**单次指令**、**持续对话**（自动再听，说「退出对话」退出）、**长任务**（可见步骤计划、逐步执行与验证、步数/重试/时限护栏）。
- 安全门：高风险动作先确认；可对普通高风险类别**永久授权**（默认关闭；payment/credential 不纳入一键授权，可随时撤销）。
- 录制与脚本：录制真实操作生成可复用脚本，敏感输入不落盘；结束录制后立即返回，脚本后台编译。

```powershell
# 开发环境依赖（也依赖仓库内 src-python 的后端模块）
python -m pip install -r desktop-agent/requirements.txt

# 直接运行浮窗
python desktop-agent/agent.py --ui

# 构建语音助手可执行文件（PyInstaller onedir）
python desktop-agent/build_voice_exe.py
```

更多细节见 [`desktop-agent/README.md`](desktop-agent/README.md)。

## 隐私与安全

- API Key、模型配置、用户数据与日志存放在本机用户数据目录，不在仓库中；`.env`、私钥、本地配置、录制数据均被 `.gitignore` 排除。
- 语音、模型与浏览器数据默认仅使用本机资源；使用云端模型时，仅发送完成当前指令所需的内容。
- 高风险动作经过本机安全门确认；默认不会静默执行支付、凭据等敏感操作。
- 本软件不包含遥测与云端数据上报逻辑。

## 开发

### 构建与运行

环境：Windows 10/11、Node.js + npm、Python 3.11+；Tauri 2 构建还需要 Rust/Cargo 与 MinGW64（release 构建使用 Nuitka 加固 Python 后端）。

```powershell
npm install

# 界面开发（Vite；浏览器预览）
npm run dev

# Python 后端测试
node scripts/tauri-test.mjs

# Tauri debug 构建（开发时直接运行 venv 里的 Python）
node scripts/tauri-build.mjs

# Tauri release 构建（Nuitka 后端 + Rust 发布壳）
node scripts/tauri-build.mjs --release

# 生成 NSIS 安装包（默认复用已有 release 产物；加 --full 先完整构建）
node scripts/tauri-installer.mjs --skip-build
```

构建脚本头部说明了所需的工具链路径与环境变量覆盖方式（`RPA_TOOLCHAIN`、`RPA_TARGET_DIR`、`RPA_ASSETS_DIR` 等）。Python 后端依赖见 `src-python/pyproject.toml`。

### 仓库结构

| 路径 | 说明 |
| --- | --- |
| `src/`、`index.html`、`vite.config.ts` | 自动化流程平台的 React + Vite 界面（画布、清单、组件库、属性面板、AI 助手等） |
| `src-tauri/` | DictaScript 的 Tauri 2 桌面壳（Rust） |
| `src-python/` | 平台 Python 后端：窗口/UIA、浏览器自动化、键鼠、文件、邮件、数据库、Office、调度等 |
| `src-tauri-ui/` | 桌面元素 / 窗口 / 录制 / AI 的 Tauri 工作台界面（`npm run tauri:workbench`） |
| `desktop-agent/` | **DictaScript 语音助手**（独立浮窗、语音识别、指令路由、安全门、脚本录制、长任务） |
| `browser-extension/` | 浏览器元素拾取器（页面元素定位） |
| `vendor/tauri-plugin-py-runtime/` | 随仓库提供的 Tauri Python 运行时插件（构建依赖） |
| `scripts/` | 构建、打包、自测与端到端测试脚本 |

### macOS 运行说明（源码构建 / 开发预览版）

本分支的 macOS 支持定位为 **源码构建 / 开发预览版 macOS 支持**：在 Apple Silicon（arm64）上，用 `src-python/.venv` 里的 Python 3.12 做 Tauri 2 **debug** 构建并运行。以下内容留到下一阶段单独确认：

- 正式安装包：macOS 上的 Nuitka release 加固打包尚未配置（`node scripts/tauri-build.mjs --release` 在非 Windows 上会直接报错退出）。
- 代码签名与公证（signing / notarization）：当前 debug 产物未签名、未公证。
- Intel（x86_64）Mac：尚未验证。

当前桌面端基于 **Tauri 2**（`src-tauri/` + `src-python/`）。Windows 原有逻辑不受影响。

环境：Node.js + npm、**Python 3.12**（系统自带的 `/usr/bin/python3` 多为 3.9，不满足 `requires-python >= 3.11`）、Rust/Cargo（`rustup`）。

```bash
npm install

# Python 后端虚拟环境（插件会优先使用 src-python/.venv/bin/python）
cd src-python
uv sync --python 3.12
cd ..

# 运行 macOS / 跨平台 Python 后端测试（请用 3.12）
cd src-python && .venv/bin/python -m unittest discover -s tests -v && cd ..

# 前端引擎检查
node scripts/run-findtext-check.mjs
node scripts/run-flowtree-check.mjs

# Tauri debug 构建（会构建前端 + cargo build，产物在 release-tauri/DictaScript-debug）
node scripts/tauri-build.mjs

# 启动 Tauri debug 壳
./release-tauri/DictaScript-debug
```

- **已适配的 macOS 原生能力**：`AXUIElement` + `Quartz CGEvent` 原生桌面元素拾取与操作、macOS Office / PDF（`python-docx` / `textutil` / Quartz CoreText）、Vision OCR（含 `image.findText` 的 Retina 逻辑坐标换算）、系统信息（`sysctl`）、剪贴板（`pbcopy`/`pbpaste`）、系统通知（`osascript`）、进程管理（`ps`/`pgrep`/`open`）、原生文件/消息对话框、窗口枚举与激活、废纸篓删除、全屏截图（`screencapture`）、Dock 重开恢复、Chrome/Edge/Chromium 与 Python 3 路径探测。

#### macOS 权限要求

macOS 的隐私权限（TCC）按“发起进程”记录。debug 构建从终端启动时，系统通常把权限记在**启动它的终端应用**（如 Terminal、iTerm、Ghostty）上；若以后改为 `.app` 包启动，则需要给 DictaScript 本身授权。授权后如果仍提示无权限，请完全退出并重新打开对应应用。

| 权限 | 用途 | 授权位置 |
| --- | --- | --- |
| 辅助功能（Accessibility） | `AXUIElement` 读取/操作桌面元素树、`CGEvent` 注入鼠标键盘、通过 System Events 激活窗口 | 系统设置 → 隐私与安全性 → 辅助功能 |
| 屏幕录制（Screen Recording） | `screencapture` 截取其他应用窗口内容，以及基于截图的 Vision OCR / `image.findText` | 系统设置 → 隐私与安全性 → 屏幕录制 |
| 自动化（Automation / AppleEvents） | `osascript` 控制 System Events、Finder（移到废纸篓）、Microsoft Word（转 PDF）等目标应用；首次调用时系统弹窗询问 | 系统设置 → 隐私与安全性 → 自动化 |

后端提供 `uia.accessibilityStatus` 查询辅助功能授权状态，以及 `uia.openAccessibilitySettings` 直接打开辅助功能设置页。未授权时，相关命令返回带授权指引的结构化错误，而不是静默失败。

#### 已知限制

- 仅验证了 Apple Silicon arm64 的 debug 构建；Intel Mac、release 安装包、签名与公证均未验证（见上文范围说明）。
- CI 目前只在 `windows-latest` 上运行 TypeScript 类型检查、FlowTree 检查和 Python 语法编译，无法覆盖 AX/Quartz、权限弹窗和系统集成；macOS 行为以本机实机记录为准。
- debug 模式直接运行 `src-python/.venv` 里的 Python，因此运行机器必须保留该虚拟环境；PATH 上的 `python3` 若为 3.9，后端无法启动。
- Word 转 PDF 依次尝试 LibreOffice（如已安装）、Microsoft Word（AppleScript，如已安装）和 `textutil` + CoreText 回退；回退路径生成的是按文本重新排版的 PDF，不保证与 Word 原排版一致。
- Windows 专属组件（COM UI Automation、Win32 专用能力等）在 macOS 上返回 `unsupported_platform` 结构化错误。
- 依赖系统权限的能力（元素操作、键鼠注入、截图/OCR、AppleScript 控制其他应用）在权限未授予时不可用。

#### 实机验证记录（macOS arm64）

验证环境：MacBook（Apple M5 Pro，arm64），macOS 27.0（Build 26A425），Python 3.12.16（`src-python/.venv`），Node.js 26.15.0，Rust/Cargo（`~/.cargo/bin`）。验证时本机已授予辅助功能与屏幕录制权限（`AXIsProcessTrusted()` 与 `CGPreflightScreenCaptureAccess()` 均返回 true）。

| 项目 | 命令 | 结果 |
| --- | --- | --- |
| macOS 兼容性测试 | `cd src-python && .venv/bin/python -m unittest discover -s tests -p 'test_macos_compat.py' -v` | 15 / 15 通过 |
| 调度运行模式测试 | `cd src-python && .venv/bin/python -m unittest discover -s tests -p 'test_scheduler_runtime_mode.py'` | 3 / 3 通过 |
| Python 后端全量测试 | `cd src-python && .venv/bin/python -m unittest discover -s tests -v` | 运行到 `test_backend.RecorderTests.test_recorder_captures_mouse_keyboard_hotkey` 时进程以 SIGTRAP 退出（HIToolbox `TSMGetInputSourceProperty` 在非主线程调用触发 `dispatch_assert_queue`）；此前 5 个失败均为 Windows 专用用例（`ping.exe`/`cmd.exe`、反斜杠路径、`platform == "Windows"` 等）。跳过该用例后继续运行其余 11 个用例：调度 6 个与剪贴板、桌面操作通过，其余失败/错误同样来自 Windows 专用夹具（`charmap.exe`）与断言。相同结果在拆分前的 `3fbd4fe` 上也可复现，与本次拆分无关 |
| Windows 输入/一致性测试 | `test_desktop_input_r26.py`、`test_backend_consistency_r51.py` | 分别 26 失败 + 1 错误、2 错误，均为 Win32（`ctypes.windll`、`SendInput` 等）专用用例；`3fbd4fe` 上结果相同 |
| TypeScript 类型检查 | `npx tsc --noEmit` | 通过 |
| findText 检查 | `node scripts/run-findtext-check.mjs` | 7 / 7 通过 |
| FlowTree 检查 | `node scripts/run-flowtree-check.mjs` | 96 / 96 通过 |
| Tauri debug 构建 | `node scripts/tauri-build.mjs` | Vite 前端（3279 modules）+ `cargo build`（`dictascript v0.9.0`）成功，产物 `release-tauri/DictaScript-debug`（32.5 MB） |
| 启动冒烟 | `./release-tauri/DictaScript-debug` | 应用进程启动，并拉起子进程 `src-python/.venv/bin/python src-python/main.py`，日志无报错；窗口枚举返回 8 个带标题窗口 |

### 浏览器插件签名私钥

`build-assets/extension-key.pem` 是浏览器插件的 CRX3 私有签名密钥，已被 `.gitignore` 排除、**不在仓库里**。全新克隆后不要复用别人的密钥：

```powershell
node scripts/gen-extension-key.cjs
```

把脚本打印的 `"key"` 写回 `browser-extension/manifest.json`；**插件签名私钥与 `manifest.key` 必须同源**，否则桌面版会拒绝打包（浏览器报 `Invalid key`）。扩展 ID 由公钥派生，更换密钥会改变扩展 ID。不要把生成的 `.pem`、CRX 或 `build-assets/` 提交到版本库。

## 参与贡献

欢迎通过 Issue 和 Pull Request 改进 DictaScript。提交前请阅读 [`CONTRIBUTING.md`](CONTRIBUTING.md)，并确保不提交 API Key、Cookie、账号截图、日志或本机路径等敏感信息。

## 许可证

项目以 Apache License 2.0 发布，详见 [`LICENSE`](LICENSE)。第三方组件、构建工具与语音模型的许可和声明见 [`NOTICE`](NOTICE)、[`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md) 以及 [`licenses/`](licenses/README.md)。安装包内同样包含这些文件。
