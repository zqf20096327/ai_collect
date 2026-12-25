<p align="center">
  <img src="./assets/logo.svg" width="84" alt="MuProbe Agent Logo" />
</p>

<h1 align="center">MuProbe Agent</h1>

<p align="center">
  <strong>AI 真机同屏移动逆向工作台 · Android / iOS 60FPS 多机同屏 × 全协议抓包改包 × 18 款 AI Agent 协同中枢 × 三栏编解码与可运行 cURL 沙箱 × 10 大防幻觉移动逆向 Skills</strong>
</p>

<p align="center">
  <a href="./README.md">简体中文</a> ·
  <a href="./README_EN.md">English</a> ·
  <a href="https://github.com/muyang520/MuProbe-Agent/releases/latest"><strong>立即下载 v1.0.0 正式版</strong></a> ·
  <a href="./docs/USER_GUIDE.md">零基础完整使用教程</a> ·
  <a href="./FAQ.md">常见问题与对比 (FAQ)</a> ·
  <a href="./skills/">10 大开源逆向 Skills</a> ·
  <a href="./CHANGELOG.md">更新日志</a> ·
  <a href="https://muprobe.com">官方网站 (muprobe.com)</a>
</p>

<p align="center">
  <a href="https://github.com/muyang520/MuProbe-Agent/releases/latest"><img src="https://img.shields.io/badge/Release-v1.0.0%20Official-2563EB?style=flat-square" alt="v1.0.0 Official" /></a>
  <img src="https://img.shields.io/badge/Platform-macOS%20(Apple%20Silicon%20%26%20Intel)%20%7C%20Windows%20x64%20%7C%20Linux%20x64-0F172A?style=flat-square" alt="Platforms" />
  <img src="https://img.shields.io/badge/iOS%20Companion-muprobe__agent%20v1.0.0%20(Rootless%20%7C%20RootHide%20%7C%20Rootful)-10B981?style=flat-square" alt="iOS Agent v1.0.0" />
  <img src="https://img.shields.io/badge/AI%20Hub-18%20Agents%20%2B%2020%20MCP%20Tools%20%2B%2010%20RE%20Skills-7C3AED?style=flat-square" alt="AI Hub" />
  <a href="https://github.com/muyang520/MuProbe-Agent/stargazers"><img src="https://img.shields.io/github/stars/muyang520/MuProbe-Agent?style=flat-square&color=F59E0B" alt="GitHub Stars" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/Skills%20License-MIT-blue?style=flat-square" alt="MIT License" /></a>
</p>

<p align="center">
  <img src="./assets/screenshots/01-devices-fleet.png" width="960" alt="MuProbe Agent v1.0.0 主工作台界面" />
</p>

---

## 为什么选择 MuProbe Agent？

在真实的 **Android / iOS 移动应用安全审计与协议分析** 中，研究者往往需要同时打开投屏工具、Charles / mitmproxy 抓包器、CyberChef 网页、终端 AI CLI 与越狱 SSH 窗口，不仅来回复制报文繁琐，裸连大模型还极易出现 **Frida 17 废弃 API 崩溃、强 OLLVM 平坦化烧穿上下文、加密签名缺少真值对账** 等幻觉问题。

**MuProbe Agent v1.0.0** 将整套工作流深度融合进单一原生桌面客户端（基于 `Rust + Tauri v2 + Go + C/SDL2` 构建，全量配置与会话本地 `SQLite` 持久化，支持中英双语实时切换）：

| 核心模块 | 核心实战能力 |
| :--- | :--- |
| **1. 双平台 60FPS 原生同屏群控** | 支持越狱 iOS（Rootless / RootHide / Rootful 免 Token Wi-Fi & USB 即连，配套 `muprobe_agent v1.0.0`）、未越狱 iOS USB 画面查看与多台 Android 真机 4K/60FPS 平铺多开；统一配备 10 键矢量快捷栏（返回、主页、多任务、音量、无损 PNG 截图、零重编码 MP4 录屏、锁屏唤醒、置顶、流重置）、Android APK 流式提包与越狱 iOS **免 Frida 原生内存砸壳（`cryptid=0`）**。 |
| **2. 自研全协议抓包内核 `MuProxy`** | 同端口智能复用 **HTTP / HTTPS MITM / HTTP2 / WebSocket 单帧拆解 / gRPC / SOCKS5 / HTTP3(QUIC) 降级**；支持 **20 种载荷解码视图**、**9 合 1 规则引擎**（域名过滤、SSL 透传、屏蔽、正则重写、Map Local/Remote、实时断点改包、Hosts、弱网模拟）、**自定义签发 CA 链（`.pem` / `mitmproxy-ca.pem` 多级中间 CA）热切换**、本机进程归因、Android/iOS 一键绑代理并注入系统根证书、A/B 差分与最小复现探测。 |
| **3. 18 款 AI 客户端配置中枢与双模工作台** | 统一管理 `Claude Code`、`Codex`、`Antigravity`、`ZCode`、`WorkBuddy`、`Gemini CLI`、`OpenCode`、`Kimi Code`、`Qoder`、`CodeBuddy`、`Cline`、`Copilot CLI` 等 18 款命令行与桌面端客户端；支持 **`仅软件内` 零侵入运行** 与 **`全局终端` 黄金快照无损切换**；内置 `MuRouter` 多 Key 轮询容灾与 `{{MU_*}}` 双向凭证脱敏网关、`:18099/mcp` 20 项真机/抓包动态 MCP 总线、多标签并行 **Chat ⇄ 原生 PTY TUI**、真机贴图 Vision OCR 与代码沙箱一键 **`▶ 试跑`**。 |
| **4. 逆向效率百宝箱与 E2EE 云同步** | 自适应 **三栏编解码工作台**（85 种编解码/加解密/哈希算子 + `Auto Bake`）、**可运行 `curl → 21 语言代码`**（15 秒安全沙箱运行 & 零环境依赖直接发 HTTP 请求，内置便携静态 PHP 8.5 一键秒装）、**`⌘⌥F` 越狱 iOS 无线 Frida 快捷启动**，以及跨电脑 **`AES-256-GCM` 零知识双向无感云同步**。 |

---

## 详细上手流程（从安装到 AI 协同逆向闭环）

> 更详尽的零基础图文手册请参阅 👉 **[《MuProbe Agent 零基础完整使用教程》](./docs/USER_GUIDE.md)**

### 第一步：下载安装与首次启动（macOS / Windows / Linux 全平台）

#### 方式 A：命令行一行极速安装（自动识别芯片架构并处理系统权限标记）

```bash
# macOS（自动适配 Apple Silicon arm64 / Intel x86_64 并清理 Gatekeeper 隔离标记）& Linux x64
curl -fsSL https://muprobe.com/install.sh | bash
```

```powershell
# Windows 10 / 11 (x64) PowerShell 一行安装（自动解除锁定并创建桌面快捷方式）
irm https://muprobe.com/install.ps1 | iex
```

#### 方式 B：从 [GitHub Releases](https://github.com/muyang520/MuProbe-Agent/releases/latest) 手动下载对应安装包

| 操作系统与芯片架构 | 发布包文件名 | 首次启动必读提示 |
| :--- | :--- | :--- |
| **macOS（Apple Silicon M1/M2/M3/M4）** | [`MuProbeAgent-macOS-arm64.zip`](https://github.com/muyang520/MuProbe-Agent/releases/latest) | 解压拖入 `/Applications` 后，若提示「已损坏 / 无法验证开发者」，在终端执行：<br/>`xattr -cr /Applications/MuProbeAgent.app` |
| **macOS（Intel `x86_64`）** | [`MuProbeAgent-macOS-x86_64.zip`](https://github.com/muyang520/MuProbe-Agent/releases/latest) | 同上执行 `xattr -cr /Applications/MuProbeAgent.app` 即可正常打开 |
| **Windows 10 / 11（64 位 `x64`）** | [`MuProbeAgent-Windows-x64.zip`](https://github.com/muyang520/MuProbe-Agent/releases/latest) | 解压到完整目录后双击 `MuProbeAgent.exe`；若弹出 SmartScreen 提示，点「更多信息 → 仍要运行」 |
| **Linux（64 位 `x86_64`）** | [`MuProbeAgent-Linux-x64.tar.gz`](https://github.com/muyang520/MuProbe-Agent/releases/latest) | Ubuntu / Debian 首次运行前确保已装依赖：<br/>`sudo apt install -y libwebkit2gtk-4.1-0 adb zenity xclip` |

> **自动升级提醒**：后续有新版本发布时，软件左下角 **「关于」** 按钮会自动亮起呼吸红点与最新版本号，点击即可校验 SHA-256 并一键流式热更新。

---

### 第二步：连接 Android / iOS 真机并开启 60FPS 同屏

1. **Android 手机**：开启「开发者选项 → USB 调试」（小米/红米机型同时开启「USB 调试（安全设置）」），插线授权后在 **「设备管理」** 点击 **「投屏」** 即可 60FPS 键鼠直控；同一局域网下点「配对」即可拔线无线投屏。
2. **越狱 iPhone（Rootless / RootHide / Rootful 全架构适配）**：
   - **越狱商店加源安装**：在手机 **Sileo / Zebra** 添加官方越狱源 **`https://apt.muprobe.com/`**（一键协议：`sileo://source/https://apt.muprobe.com/`），安装 **`MuProbe Agent`（`muprobe_agent v1.0.0`）** 并注销桌面；
   - **或电脑端免手机操作 SSH 一键推送**：点击设备管理顶部 **「越狱源 / 极速装机」**，输入手机局域网 IP 与 SSH `root` 密码（默认 `alpine`），选择越狱类型即可一键自动推送最新 `v1.0.0` 守护组件，随后即可通过 Wi-Fi 享受 **60FPS 无线触控同屏 + 免 Frida 原生砸壳**。

<p align="center">
  <img src="./assets/screenshots/01-devices-fleet.png" width="920" alt="真机管理与右侧多标签 AI 协同" />
</p>

---

### 第三步：一键绑定代理证书、全协议抓包与 A/B 差分改包

切换到左侧 **「抓包分析」**，`MuProxy` 默认监听 `:8999` 端口：

1. **一键绑代理 + 系统级证书注入**：
   - **Android / 越狱 iOS**：直接点击设备卡片或抓包栏顶部的 **「绑代理+证书」**，自动设置手机代理并将 Root CA 注入系统受信任证书区（Android 7～15 Root 真机免手动配文件直接抓 App HTTPS）；
   - **本机电脑 / 普通手机**：支持一键开启本机系统代理并写入系统钥匙串/根证书库，或手机浏览器访问 `http://muyang.ca` 扫码安装证书。
2. **搜包、改包与右键送 AI**：
   - 支持 `status:403`、`body:sign`、`!apple.com` 快速过滤、`⌘⇧F` 全文正则搜索、`Z` 键清屏，以及 Protobuf / gRPC / MsgPack / JSON / Hex 等 20 种视图自动解码；
   - 在任意请求上 **右键** 即可执行 **A/B 报文差分**（秒级标红动态签名参数）、**断点拦截 / Mock / 重放**，或点击 **「发送到 AI 助手 / 编解码工作台」**。

<p align="center">
  <img src="./assets/screenshots/02-traffic-mitm.png" width="920" alt="全协议抓包分析与请求响应双栏检视" />
</p>

---

### 第四步：在 AI 配置中枢统一接管 18 款客户端并闭环验证算法

1. 点击左下角 **「AI 配置」** 打开配置中枢，点击 **「+ 新增接入源」** 填入你自己的官方或中转 API Key（支持多 Key 批量导入、429 自动冷却轮询与跨协议互转）。
2. 在 **「本机 Agent」** 列表中，为 `Claude Code`、`Codex`、`Antigravity`、`ZCode`、`WorkBuddy`、`Gemini CLI`、`OpenCode`、`Kimi Code` 等任意客户端独立指定供应源与模型：
   - **`仅软件内`**：仅在 MuProbe Agent 内部对话与终端生效，对本机外部配置文件 **0 修改**；
   - **`全局终端`**：自动备份接管前真实原生配置（黄金快照）并同步到系统终端；**随时切回 `仅软件内` 或 `跟随本机终端` 即可 100% 无残留还原**。
3. 按 **`⌘J` / `Ctrl+J`** 在右侧与 AI 对话（或切到 `TUI` 原生终端），把抓包报文或真机截图直接喂给 AI，生成还原代码后点击右上角 **`▶ 试跑`** 在本地沙箱一键跑通验证！

<p align="center">
  <img src="./assets/screenshots/03-ai-hub-agents.png" width="920" alt="AI 配置中枢与 18 款客户端无损接管" />
</p>

---

### 第五步：三栏编解码工作台与可运行 `curl → 21 语言代码`

按 **`⌘E` / `Ctrl+E`** 展开编解码面板（点击右上角最大化即可进入宽屏全屏模式）：

- **自适应三栏编解码工作台**：左侧 85 种算子分类检索、中间拖拽式配方链、右侧上下实时输入/输出烘焙面板，支持 AES/DES/SM4/RSA、SHA-256/512、HMAC、Protobuf、Gzip 与 `Auto Bake` 自动识别。
- **可运行 `curl 转代码`**：粘贴任意 `curl` 命令秒转 Python / Node.js / Go / PHP / Java / Swift / Rust / PowerShell 等 **21 种语言**（支持直接编辑代码），既可点击 **`▶ 运行代码`** 调用本机解释器在 15 秒沙箱中实测（缺 `requests` 或缺 `PHP` 环境支持弹窗内一键自动安装），也可点击 **`⚡ 直接发请求`** 零依赖重放并将响应一键送入编解码工作台。

<p align="center">
  <img src="./assets/screenshots/04-codec-workbench.png" width="920" alt="自适应三栏编解码工作台" />
</p>

<p align="center">
  <img src="./assets/screenshots/05-curl-code-runner.png" width="920" alt="可运行 cURL 转代码与 15 秒安全沙箱执行" />
</p>

---

### 第六步：越狱 iOS 无线 Frida 快捷启动（`⌘⌥F`）与多机 E2EE 云同步

- **无线 Frida 一键监听 `0.0.0.0:<端口>`**：在任意页面按下 **`⌘⌥F`**（Windows / Linux 按 **`Ctrl+Alt+F`**），选择越狱 iPhone 与自定义端口（如 `27042` / `27043` / `12345`），自动兼容 Rootless / RootHide / Rootful 拉起 `frida-server` 并匹配本机对应版本 Frida，拔掉 USB 数据线即可直接 `frida -H <IP>:<端口> -F` 无线注入！
- **零知识端到端加密（E2EE）云同步**：左下角登录账号并设置本地同步口令，所有 API Key 与抓包规则均在本地经 `AES-256-GCM` 加密后双向无感同步，Mac 与 Windows 多机切换开箱即用。

<p align="center">
  <img src="./assets/screenshots/06-ios-wireless-frida.png" width="920" alt="越狱 iOS 无线 Frida 快捷启动与版本自动匹配" />
</p>

---

## 开源生态：10 大防幻觉移动逆向 Agent Skills（[`./skills/`](./skills/)）

本仓库完整开源 MuProbe Agent 内置的 **10 套生产级移动端逆向 `SKILL.md` 与配套零依赖 Python 3 / Frida 17 实战脚本**。所有 Python 初筛脚本 **100% 仅使用 Python 3 标准库**（无需 `pip` 装包，跨 Windows / macOS / Linux 即开即跑），所有 Frida 脚本均严格对齐 **Frida 16 & 17 标准语法**：

| # | Skill 目录 | 配套可执行脚本（`scripts/`） | 解决的核心逆向痛点 |
| :---: | :--- | :--- | :--- |
| **01** | **[`android-dex-unpacking`](./skills/android-dex-unpacking/SKILL.md)** | [`apk_packer_detector.py`](./skills/android-dex-unpacking/scripts/apk_packer_detector.py) | **0.2 秒 APK 查壳与签名块解析**：二进制解析 `APK Sig Block 42`（V1/V2/V3/V3.1），内置 **18 类商业加固壳 + 6 类跨端框架指纹**，按一至四代壳机制精准分流脱壳路线。 |
| **02** | **[`flutter-https-capture`](./skills/flutter-https-capture/SKILL.md)** | [`frida17_flutter_boringssl_bypass.js`](./skills/flutter-https-capture/scripts/frida17_flutter_boringssl_bypass.js) | **Flutter 抓包三层诊断流**：覆盖 VPN/TUN 透明路由、QUIC 阻断、`reFlutter` 校验与 Frida 17 BoringSSL 延迟加载 Hook。 |
| **03** | **[`android-frida-hook`](./skills/android-frida-hook/SKILL.md)** | [`frida17_android_swiss_army.js`](./skills/android-frida-hook/scripts/frida17_android_swiss_army.js) | **Frida 17 安全 Hook 规范**：根治已废弃 `Memory.*` 崩溃调用，内置混淆重载遍历（`.overloads`）、`byte[]` Hex 安全序列化与多 `DexClassLoader` 自动回退。 |
| **04** | **[`so-jni-triage`](./skills/so-jni-triage/SKILL.md)** | [`elf_so_triage.py`](./skills/so-jni-triage/scripts/elf_so_triage.py)<br>[`frida17_jni_and_init_tracer.js`](./skills/so-jni-triage/scripts/frida17_jni_and_init_tracer.js) | **Native SO 动态注册与 OLLVM 破局**：纯 Python 从 `PT_DYNAMIC` 解析被抹节表的 SO（提取 `.init_array` 与 AES/SM4/SHA256/TEA 常量），2 秒定位 `RegisterNatives` 偏移并引导 `Unidbg + trace-ui` 逆向污点追踪。 |
| **05** | **[`ios-macho-re`](./skills/ios-macho-re/SKILL.md)** | [`macho_ipa_triage.py`](./skills/ios-macho-re/scripts/macho_ipa_triage.py)<br>[`frida17_ios_crypto_tracer.js`](./skills/ios-macho-re/scripts/frida17_ios_crypto_tracer.js)<br>[`frida17_ios_network_and_pinning.js`](./skills/ios-macho-re/scripts/frida17_ios_network_and_pinning.js)<br>[`frida17_ios_anti_detect.js`](./skills/ios-macho-re/scripts/frida17_ios_anti_detect.js)<br>[`frida17_ios_runtime_inspector.js`](./skills/ios-macho-re/scripts/frida17_ios_runtime_inspector.js) | **iOS 全技术栈自动分流与 Frida 17 套件**：跨平台检查主二进制与全部内嵌 `.framework` 的 FairPlay `cryptid`，自动识别 OC / Swift / Flutter / UniApp / Hermes / Unity IL2CPP；配套 CommonCrypto 自吐、NSURLSession 明文抓包、反调试探针与 ASLR 映射。 |
| **06** | **[`anti-analysis-bypass`](./skills/anti-analysis-bypass/SKILL.md)** | [`frida17_anti_detect_probe.js`](./skills/anti-analysis-bypass/scripts/frida17_anti_detect_probe.js) | **反调试与反 Frida 无损探针**：定位退前拉起的监控线程（`pthread_create` `mod!offset`）、`/proc/self/maps` 扫描及内联 `svc #0` / `svc #0x80` 系统调用指令特征。 |
| **07** | **[`il2cpp-hermes-miniapp`](./skills/il2cpp-hermes-miniapp/SKILL.md)** | [`engine_artifact_triage.py`](./skills/il2cpp-hermes-miniapp/scripts/engine_artifact_triage.py) | **跨端引擎专攻**：覆盖 Unity IL2CPP（`global-metadata.dat` 加密魔数校验）、React Native Hermes（`.hbc` 字节码识别）与小程序 `.wxapkg` 审计流。 |
| **08** | **[`protocol-sign-reconstruct`](./skills/protocol-sign-reconstruct/SKILL.md)** | [`http_packet_differ.py`](./skills/protocol-sign-reconstruct/scripts/http_packet_differ.py) | **HTTP 签名差分与 1:1 真值对账**：多包归一化差分分类动态字段，强制以 Frida 实测向量通过 Python `assert actual == expected` 做字节级闭环验证。 |
| **09** | **[`mobile-auto-re-orchestrator`](./skills/mobile-auto-re-orchestrator/SKILL.md)** | [`evidence_bus.py`](./skills/mobile-auto-re-orchestrator/scripts/evidence_bus.py)<br>[完整 iOS 流程](./skills/mobile-auto-re-orchestrator/references/ios-full-flow.md) | **多阶段 SHA-256 证据总线**：用统一 `correlation_id` 串联 APK/IPA 基线、真机 UI 动作、抓包流量、静态定位、动态向量与 Python 对账，杜绝 AI 凭空猜测。 |
| **10** | **[`idroid-sandbox-re`](./skills/idroid-sandbox-re/SKILL.md)** | 联动 `muscrcpy_idroid_sandbox` MCP | **iOS 容器沙盒靶机与 `svc #0x80` 追踪**：联动 ARM64 iOS 用户态沙盒部署 `muprobe_agent v1.0.0`、侧载脱壳 IPA 并审计 `ikernel.log` 系统调用轨迹。 |

### 如何在外部 AI 工具中独立安装这 10 套 Skills？

- **在 MuProbe Agent 客户端内**：已默认内置全部 10 套 Skills，并可在 **「AI 配置 → 逆向 Skills」** 中一键勾选同步给本机所有已安装的 CLI / 桌面 Agent！
- **手动复制到 Claude Code / Cursor / Antigravity / Codex**：
  ```bash
  git clone https://github.com/muyang520/MuProbe-Agent.git

  # 安装到 Claude Code
  mkdir -p ~/.claude/skills && cp -r MuProbe-Agent/skills/* ~/.claude/skills/

  # 安装到当前工作区（适配 Antigravity / Cursor / Codex / OpenCode）
  mkdir -p .agents/skills && cp -r MuProbe-Agent/skills/* .agents/skills/
  ```

---

## 交流反馈与赞赏支持

本项目由 **沐阳（[@muyang520](https://github.com/muyang520)）** 持续维护迭代：

- **官方网站**：[https://muprobe.com](https://muprobe.com)
- **Bilibili 视频教程**：[和沐阳学逆向与Ai（space.bilibili.com/439348342）](https://space.bilibili.com/439348342)
- **X (Twitter)**：[@muyang9459486](https://x.com/muyang9459486)
- **Bug 反馈与功能许愿**：[GitHub Issues](https://github.com/muyang520/MuProbe-Agent/issues)

如果 **MuProbe Agent** 或本仓库的 **逆向 Skills** 帮你在日常移动安全审计与协议分析中节省了时间，欢迎点亮右上角 **Star ⭐**，扫码添加微信交流群 / 关注公众号获取实战教程，或请沐阳喝杯咖啡支持持续更新：

<table align="center">
  <tr>
    <td align="center" width="260">
      <img src="./assets/wechat_qr.jpg" width="210" alt="沐阳个人微信二维码" /><br />
      <strong>添加沐阳微信</strong><br />
      <sub>技术交流 / 进逆向交流群（备注 MuProbe）</sub>
    </td>
    <td align="center" width="260">
      <img src="./assets/wechat_official_qr.jpg" width="210" alt="公众号 沐阳逆向学习" /><br />
      <strong>公众号：沐阳逆向学习</strong><br />
      <sub>Android / iOS 逆向与 AI 实战干货</sub>
    </td>
    <td align="center" width="260">
      <img src="./assets/sponsor_qr.jpg" width="210" alt="沐阳微信赞赏码" /><br />
      <strong>微信赞赏支持</strong><br />
      <sub>感谢支持 MuProbe 持续迭代维护 ❤️</sub>
    </td>
  </tr>
</table>

<p align="center">
  <a href="https://star-history.com/#muyang520/MuProbe-Agent&Date">
    <img src="https://api.star-history.com/svg?repos=muyang520/MuProbe-Agent&type=Date" width="680" alt="Star History Chart" />
  </a>
</p>

---

## 合规与免责声明

**MuProbe Agent** 桌面客户端、配套越狱端守护组件及本仓库开源的所有文档、初筛脚本与 Agent Skills（[`MIT License`](./LICENSE)，行为准则见 [`SECURITY.md`](./SECURITY.md) 与 [`CONTRIBUTING.md`](./CONTRIBUTING.md)）**仅限用于合法授权的企业应用安全审计、自有业务防御加固、学术研究与 CTF 竞赛**。严禁将其用于任何未经授权的计算机信息系统侵入、数据抓取、商业软件破解或其他违法违规用途，使用者须自行承担一切法律与合规责任。
