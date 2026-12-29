<p align="center">
  <img src="./assets/logo.svg" width="72" alt="MuProbe Agent Logo" />
</p>

<h1 align="center">MuProbe Agent</h1>

<p align="center">
  跨平台移动端安全研究与协议分析工作台，集成 Android / iOS 真机同屏、全协议抓包拦截、内置 JS 逆向浏览器与多 Agent 协同中枢。
</p>

<p align="center">
  <a href="./README.md">简体中文</a> ·
  <a href="./README_EN.md">English</a> ·
  <a href="https://github.com/muyang520/MuProbe-Agent/releases/latest">下载 v1.0.5</a> ·
  <a href="./docs/USER_GUIDE.md">使用手册</a> ·
  <a href="./FAQ.md">常见问题</a> ·
  <a href="./skills/">开源 Skills</a> ·
  <a href="./CHANGELOG.md">更新日志</a> ·
  <a href="https://muprobe.com">官网</a>
</p>

<p align="center">
  <a href="https://github.com/muyang520/MuProbe-Agent/releases/latest"><img src="https://img.shields.io/badge/Release-v1.0.5-334155?style=flat-square" alt="Release v1.0.5" /></a>
  <img src="https://img.shields.io/badge/Platform-macOS%20%7C%20Windows%20%7C%20Linux-475569?style=flat-square" alt="Platforms" />
  <a href="./LICENSE"><img src="https://img.shields.io/badge/Skills%20License-MIT-64748B?style=flat-square" alt="MIT License" /></a>
</p>

<p align="center">
  <img src="./assets/screenshots/01-devices-fleet.png" width="920" alt="MuProbe Agent 工作台界面" />
</p>

---

## 简介

在 Android / iOS 移动应用安全审计与协议分析中，常见工作流往往分散在投屏工具、代理抓包器、浏览器调试器、编解码工具以及多个命令行 AI 客户端之间。

**MuProbe Agent** 基于 `Rust + Tauri v2 + Go + C/SDL2` 构建，将真机控制、网络抓包、Web 逆向、编解码沙箱与本地 AI 客户端管理整合进单一原生桌面端，全量配置与会话存储于本地 SQLite，支持中英文界面切换。

### 核心模块

| 模块 | 主要能力 |
| :--- | :--- |
| **Workbench V2 多标签工作台** | 支持多标签编辑组、伴随停靠（AI 助手与内置逆向浏览器并排协同）、标签固定（Pin）、底部编解码/日志面板、`⌘K / Ctrl+K` 全局命令面板与一键切换逆向场景预设。 |
| **真机同屏与 iOS 工具箱** | 支持多台 Android 与越狱 iOS（Rootless / RootHide / Rootful，配套 `muprobe_agent`）60FPS 同屏操控，以及未越狱 iOS 免驱动 AirPlay 同屏（`MuAirPlay`）；全新 **iOS 工具箱** 聚合 USB 越狱检测与 16 款可更新越狱矩阵（iPhone 6 至新款与 iPad M2）、本地 IPA 签名、断点续接越狱与 Sileo OpenSSH 扫码引导、RootHide 环境下 Rootless `.deb` 流式日志一键转装，以及免 Frida 内存砸壳（`cryptid=0`）与 4 层魔改 Frida 无线启动（`⌘⌥F`）。 |
| **全协议抓包引擎 (`MuProxy`)** | 同端口支持 HTTP / HTTPS MITM / HTTP2 / WebSocket 帧解析 / gRPC / SOCKS5 / HTTP3 降级；提供 20 种载荷视图、9 合 1 规则引擎（`*` 通配符过滤、透传、屏蔽、正则重写、Map Local/Remote、断点改包、Hosts、弱网模拟）、正序/倒序切换、自定义签发 CA 链（`.pem` / `mitmproxy-ca.pem`）热导入、本机进程归因与 A/B 报文差分。 |
| **内置 JS 逆向浏览器** | 集成多标签原生 WebView、移动端 UA 切换、完整 Cookie 管理器与会话持久化、F12 全量网络请求捕获、6 类 JS Hook（Cookie / Storage / Eval / JSON / Crypto / Fetch·XHR·WebSocket）与调用链追踪、条件断点、交互式 REPL 及 7 个浏览器 MCP 工具。 |
| **多 Agent 配置中枢与协同工作台** | 统一管理 Claude Code、Codex、Antigravity CLI (`agy`)、DeepSeek Harness (`dsh`，含 `$DSH_HOME/profiles` 扫描与内置 Web UI)、Gemini CLI、OpenCode、Kimi Code、Qoder、CodeBuddy、Cline、Grok Build、Pi、MiniMax Code、Copilot CLI 等 22 款桌面与命令行客户端，并支持可扩展自定义 CLI 插件。支持单一供应源全池复用、全量模型动态发现、四协议（OpenAI / Anthropic / Responses / Gemini）SSE 自动收流、官方账号额度查看、`仅软件内` 零污染隔离与 `全局终端` 无损备份还原、`:18099/mcp` 工具总线以及 Chat / 原生 PTY TUI 双模并行。 |
| **编解码沙箱与加密云同步** | 提供固定三栏编解码工作台（85 种算子）、可运行 `curl → 21 语言代码`（15 秒本地沙箱执行或零依赖直接重放），以及基于 `AES-256-GCM` 的跨设备 1:1 加密云同步与可视化冲突决策。 |

---

## 安装与首次启动

### 命令行安装

```bash
# macOS (Apple Silicon / Intel) 与 Linux x64
curl -fsSL https://muprobe.com/install.sh | bash
```

```powershell
# Windows 10 / 11 (x64) PowerShell
irm https://muprobe.com/install.ps1 | iex
```

### 手动下载

从 [GitHub Releases](https://github.com/muyang520/MuProbe-Agent/releases/latest) 获取对应平台的安装包：

| 平台与架构 | 安装包 | 首次启动说明 |
| :--- | :--- | :--- |
| **macOS (Apple Silicon)** | `MuProbeAgent-macOS-arm64.zip` | 解压拖入 `/Applications` 后，如提示无法验证开发者，执行：`xattr -cr /Applications/MuProbeAgent.app` |
| **macOS (Intel `x86_64`)** | `MuProbeAgent-macOS-x86_64.zip` | 同上执行 `xattr -cr /Applications/MuProbeAgent.app` |
| **Windows 10 / 11 (`x64`)** | `MuProbeAgent-Windows-x64.zip` | 解压至完整目录后运行 `MuProbeAgent.exe`；若出现 SmartScreen 提示，点击「更多信息 → 仍要运行」 |
| **Linux (`x64`)** | `MuProbeAgent-Linux-x64.tar.gz` | Ubuntu / Debian 首次运行需安装基础依赖：`sudo apt install -y libwebkit2gtk-4.1-0 adb zenity xclip` |

> 客户端支持应用内增量检测与 SHA-256 校验升级，可在左下角「关于」中查看更新。完整图文操作文档请参阅 [《使用手册》](./docs/USER_GUIDE.md)。

---

## 功能概览

### 1. 真机管理与 60FPS 同屏

- **Android**：开启 USB 调试连接后即可投屏操控，支持同局域网配对切换无线连接与多机平铺。
- **越狱 iOS**：在 Sileo / Zebra 添加源 `https://apt.muprobe.com/` 安装 `muprobe_agent`，或在设备管理内通过 SSH 一键推送组件，支持 Rootless / RootHide / Rootful 无线触控同屏与内存砸壳。
- **未越狱 iOS**：内置 `MuAirPlay` 接收端，可通过系统屏幕镜像查看画面。

### 2. 全协议抓包与改包

`MuProxy` 默认监听 `:8999` 端口，支持 Android / 越狱 iOS 一键配置代理与系统证书、本机代理联动及外部代理上游串联。支持 `status:`、`body:`、`!domain` 语法过滤、响应体全文检索、A/B 报文差分与断点修改，右键请求可直接发送至 AI 助手或编解码工作台。

<p align="center">
  <img src="./assets/screenshots/02-traffic-mitm.png" width="900" alt="全协议抓包分析" />
</p>

### 3. AI 配置中枢与双模工作台

在「AI 配置」中添加供应源后，可统一分配给本机所有已安装 CLI 与桌面端：按协议自动选择原生直连或本地网关桥接，并支持自定义扩展 CLI 插件。官方登录的 Antigravity、DeepSeek Harness、WorkBuddy 账号可实时查看配额状态。

- **隔离模式（仅软件内）**：运行时生成独立配置目录，不改写宿主机原生配置文件。
- **全局同步模式**：写入前自动保留原始配置备份，切回原生配置时完整还原。
- **并行交互**：支持 Chat 与原生 PTY TUI 切换，内置 MCP 通道连接真机与抓包数据。

<p align="center">
  <img src="./assets/screenshots/03-ai-hub-agents.png" width="900" alt="AI 配置中枢" />
</p>

### 4. 三栏编解码、cURL 沙箱与无线 Frida

- **编解码工作台**：三栏布局（算子库 / 配方链 / 输入输出），覆盖常见加解密、哈希、压缩、Protobuf 与编码转换，支持 `Auto Bake`。
- **cURL 转代码**：支持转为 Python / Node.js / Go / PHP / Java / Swift / Rust 等 21 种语言，可在本地 15 秒沙箱中直接运行调试，或零依赖重放请求。
- **无线 Frida（`⌘⌥F` / `Ctrl+Alt+F`）**：自动识别越狱端 `frida-server` 路径并监听指定端口，匹配本机 Frida 版本后可拔线无线附加。

<p align="center">
  <img src="./assets/screenshots/04-codec-workbench.png" width="900" alt="三栏编解码工作台" />
</p>

<p align="center">
  <img src="./assets/screenshots/05-curl-code-runner.png" width="900" alt="cURL 转代码与沙箱运行" />
</p>

<p align="center">
  <img src="./assets/screenshots/06-ios-wireless-frida.png" width="900" alt="iOS 无线 Frida 启动" />
</p>

---

## 开源移动端逆向 Agent Skills（[`./skills/`](./skills/)）

本仓库以 MIT 协议开源 MuProbe Agent 内置的 10 套移动端逆向 `SKILL.md` 及配套脚本。初筛脚本仅依赖 Python 3 标准库，Frida 脚本统一兼容 Frida 16 / 17 语法规范：

| # | Skill | 配套脚本 | 说明 |
| :---: | :--- | :--- | :--- |
| 01 | [`android-dex-unpacking`](./skills/android-dex-unpacking/SKILL.md) | [`apk_packer_detector.py`](./skills/android-dex-unpacking/scripts/apk_packer_detector.py) | APK 签名块解析与加固壳 / 跨端框架识别分流 |
| 02 | [`flutter-https-capture`](./skills/flutter-https-capture/SKILL.md) | [`frida17_flutter_boringssl_bypass.js`](./skills/flutter-https-capture/scripts/frida17_flutter_boringssl_bypass.js) | Flutter 抓包排查流与 BoringSSL 延迟加载 Hook |
| 03 | [`android-frida-hook`](./skills/android-frida-hook/SKILL.md) | [`frida17_android_swiss_army.js`](./skills/android-frida-hook/scripts/frida17_android_swiss_army.js) | Frida 17 安全 API 规范、混淆重载遍历与多 ClassLoader 回退 |
| 04 | [`so-jni-triage`](./skills/so-jni-triage/SKILL.md) | [`elf_so_triage.py`](./skills/so-jni-triage/scripts/elf_so_triage.py)<br>[`frida17_jni_and_init_tracer.js`](./skills/so-jni-triage/scripts/frida17_jni_and_init_tracer.js) | Native SO 解析、算法常量定位、`RegisterNatives` 追踪与 Unidbg 引导 |
| 05 | [`ios-macho-re`](./skills/ios-macho-re/SKILL.md) | [`macho_ipa_triage.py`](./skills/ios-macho-re/scripts/macho_ipa_triage.py) 等 5 个脚本 | Mach-O 架构与 `cryptid` 检查、CommonCrypto 自吐与网络/反调试探针 |
| 06 | [`anti-analysis-bypass`](./skills/anti-analysis-bypass/SKILL.md) | [`frida17_anti_detect_probe.js`](./skills/anti-analysis-bypass/scripts/frida17_anti_detect_probe.js) | 反调试、反 Frida 检测线程及内联 `svc` 定位探针 |
| 07 | [`il2cpp-hermes-miniapp`](./skills/il2cpp-hermes-miniapp/SKILL.md) | [`engine_artifact_triage.py`](./skills/il2cpp-hermes-miniapp/scripts/engine_artifact_triage.py) | Unity IL2CPP、React Native Hermes 与小程序产物初筛 |
| 08 | [`protocol-sign-reconstruct`](./skills/protocol-sign-reconstruct/SKILL.md) | [`http_packet_differ.py`](./skills/protocol-sign-reconstruct/scripts/http_packet_differ.py) | 多包归一化差分与基于实测向量的算法 1:1 校验 |
| 09 | [`mobile-auto-re-orchestrator`](./skills/mobile-auto-re-orchestrator/SKILL.md) | [`evidence_bus.py`](./skills/mobile-auto-re-orchestrator/scripts/evidence_bus.py) | 多阶段 SHA-256 证据总线编排，约束分析过程可复核 |
| 10 | [`idroid-sandbox-re`](./skills/idroid-sandbox-re/SKILL.md) | 配合 MCP 工具使用 | ARM64 iOS 用户态沙盒靶机部署与系统调用追踪 |

### 在外部 AI 工具中使用

在 MuProbe Agent 客户端内可直接通过「AI 配置 → MCP 与技能」同步至本机各客户端；如需手动安装到 Claude Code / Antigravity / Cursor / Codex：

```bash
git clone https://github.com/muyang520/MuProbe-Agent.git

# Claude Code
mkdir -p ~/.claude/skills && cp -r MuProbe-Agent/skills/* ~/.claude/skills/

# 当前项目工作区（Antigravity / Cursor / Codex / OpenCode）
mkdir -p .agents/skills && cp -r MuProbe-Agent/skills/* .agents/skills/
```

---

## 致谢与参考

MuProbe Agent 的构建参考并受益于多个开源项目，包括但不限于 [Tauri](https://github.com/tauri-apps/tauri)、[scrcpy](https://github.com/Genymobile/scrcpy)、[Frida](https://github.com/frida/frida)、[xterm.js](https://github.com/xtermjs/xterm.js)、[pymobiledevice3](https://github.com/doronz88/pymobiledevice3) 与 [Magpie](https://github.com/nicepkg/magpie)。向相关开源作者与社区致谢。

---

## 反馈与交流

由 **沐阳 ([@muyang520](https://github.com/muyang520))** 维护：

- 官方网站：[muprobe.com](https://muprobe.com)
- 问题反馈与建议：[GitHub Issues](https://github.com/muyang520/MuProbe-Agent/issues)
- Bilibili：[和沐阳学逆向与Ai](https://space.bilibili.com/439348342)
- X (Twitter)：[@muyang9459486](https://x.com/muyang9459486)

如果本项目对你的日常工作有帮助，欢迎点一个 Star 支持持续维护，也可扫码加入交流群或关注公众号：

<table align="center">
  <tr>
    <td align="center" width="240">
      <img src="./assets/wechat_qr.jpg" width="190" alt="沐阳个人微信二维码" /><br />
      <strong>个人微信</strong><br />
      <sub>技术交流与进群（备注 MuProbe）</sub>
    </td>
    <td align="center" width="240">
      <img src="./assets/wechat_official_qr.jpg" width="190" alt="公众号 沐阳逆向学习" /><br />
      <strong>公众号：沐阳逆向学习</strong><br />
      <sub>移动端逆向与实战笔记</sub>
    </td>
    <td align="center" width="240">
      <img src="./assets/sponsor_qr.jpg" width="190" alt="赞赏码" /><br />
      <strong>赞赏支持</strong><br />
      <sub>支持项目持续更新维护</sub>
    </td>
  </tr>
</table>

---

## 合规与免责声明

MuProbe Agent 客户端、配套越狱端组件及本仓库开源文档与脚本（[`MIT License`](./LICENSE)，安全与贡献规范见 [`SECURITY.md`](./SECURITY.md) 与 [`CONTRIBUTING.md`](./CONTRIBUTING.md)）仅限用于合法授权的企业安全审计、自有业务安全评估、教学研究与 CTF 竞赛。禁止用于任何未经授权的计算机信息系统侵入、数据抓取、商业软件破解或其他违法违规行为，使用者须自行承担相应法律责任。
