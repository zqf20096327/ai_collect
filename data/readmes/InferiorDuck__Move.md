<div align="center">

<img src="assets/logo.png" alt="Move Logo" width="96" height="96" />

# Move

**最快最稳的 AI 指纹浏览器**

<p>
  <b>简体中文</b> ·
  <a href="README.en.md">English</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a>
</p>

<p>
  <a href="https://github.com/InferiorDuck/Move/releases/tag/v1.0.10">
    <img alt="Download Windows v1.0.10" src="https://img.shields.io/badge/下载_Windows_x64-v1.0.10-1D4ED8?style=for-the-badge&logo=windows&logoColor=white" />
  </a>
  <a href="https://github.com/InferiorDuck/Move/releases/tag/v1.0.10">
    <img alt="Download macOS Apple Silicon v1.0.10" src="https://img.shields.io/badge/下载_macOS_Apple_Silicon-v1.0.10-111827?style=for-the-badge&logo=apple&logoColor=white" />
  </a>
</p>

<p>
  <img alt="Platform" src="https://img.shields.io/badge/Windows_x64_%7C_macOS_Apple_Silicon-0D9488?style=flat-square" />
  <img alt="Iphey" src="https://img.shields.io/badge/Iphey-100分_完全可信-16A34A?style=flat-square" />
  <img alt="Rebrowser" src="https://img.shields.io/badge/Rebrowser-20%2F20_零泄漏-16A34A?style=flat-square" />
  <img alt="Sannysoft" src="https://img.shields.io/badge/Sannysoft-31%2F31_全通过-16A34A?style=flat-square" />
  <img alt="DeviceInfo" src="https://img.shields.io/badge/反爬判定-真人_22%2F22-16A34A?style=flat-square" />
  <img alt="License" src="https://img.shields.io/badge/License-MIT-4F46E5?style=flat-square" />
</p>

<br />

<img src="assets/home.png" alt="Move 浏览器首页" width="100%" />

</div>

---

## 核心能力

### 1. 硬核环境隔离 · 网络防泄漏 · 一键体检

- **独立进程与数据目录**：每个环境独立进程、独立缓存与账号数据，互不串号；系统环境与指纹特征全链路自洽。
- **独立代理与断线阻断**：支持按环境配置 HTTP/SOCKS5 代理、断线自动拦截保护，内置**一键环境体检**快速核查出口 IP、DNS、WebRTC 与时区语言是否匹配。

<img src="assets/environments.png" alt="Move 多环境隔离与管理" width="100%" />

### 2. AI 原生任务空间 · 拟人化操作 · 人机无缝接管

- **环境 → 空间双层工作台**：AI 在专属任务空间后台干活，不抢你的鼠标和标签页；内置页面结构快照、拟人鼠标轨迹与自然打字节奏。
- **人机接管与多开并发**：遇到扫码或验证码一键 `handOff()` 交给人工、完事自动交回 AI；支持 [`move-sdk`](move-sdk) 一条命令并发调度多个独立环境（`runMatrix`）。

<img src="assets/spaces.png" alt="Move AI 任务空间" width="100%" />

---

## 实测成绩单

> 以下两张图表均为 **Move v1.0.0（Windows x64）** 在 AI 真实操控状态下的同机实测结果，一目了然。

### 稳 · 7 大国际权威防检测站实测对比

一图看懂：Move 在**实际开启独立指纹隔离**（3 环境实测 3/3 不同 Canvas 哈希）且 **AI 真实操控**的状态下，BrowserScan 仍判 `100%` 未检出篡改、PixelScan 仍判 `No masking` 未检出伪装——证明内核级隔离成功绕过主流风控识别，整体与开源防检测标杆（Camoufox）同处第一梯队，同时自带多账号进程隔离与 AI 任务空间。

<img src="assets/bench-chart-stealth-zh.png" alt="Move 稳·7大权威防检测站同机实测对比" width="100%" />

<details>
<summary><b>展开查看 6 个权威检测站原始实机截图（验真）</b></summary>

#### Iphey — 100 分 · 完全可信（5/5 全绿）
<img src="assets/bench-iphey.png" alt="Move Iphey 100/100 Trustworthy" width="100%" />

#### PixelScan — 浏览器侧 4/4 全通过（无伪装篡改 · 无机器人行为）
<img src="assets/bench-pixelscan.png" alt="Move PixelScan No Masking No Bot" width="100%" />

#### DeviceAndBrowserInfo — 判为真人（22/22 项反爬检测全通过）
<img src="assets/bench-deviceinfo.png" alt="Move DeviceAndBrowserInfo Human" width="100%" />

#### BrowserScan — 无 Canvas 篡改（对齐时区后 100%）
<img src="assets/bench-browserscan.png" alt="Move BrowserScan Clean Fingerprint" width="100%" />

#### Rebrowser — 20/20 全绿（AI 操控中零协议泄漏）
<img src="assets/bench-rebrowser.png" alt="Move Rebrowser Bot Detector 20/20 All Green" width="100%" />

#### Sannysoft — 31/31 全通过
<img src="assets/bench-sannysoft.png" alt="Move Sannysoft Bot Detector 31/31 Passed" width="100%" />

</details>

### 快 · 启动速度、交互效率与多开并发实测

一图看懂：冷启动比传统自动化快 **2.8×**，毫秒级创建 AI 空间和读取页面快照，3 账号并发隔离做到真多进程、真独立指纹。

<img src="assets/bench-chart-speed-zh.png" alt="Move 快·启动速度与并发效率实测" width="100%" />

---

## 快速开始

**1. 下载安装**：前往 [Releases v1.0.10](https://github.com/InferiorDuck/Move/releases/tag/v1.0.10) 下载对应系统安装包：
- **Windows x64**：运行 `MoveSetup-v1.0.10-win-x64.exe`
- **macOS（Apple Silicon / M1–M4）**：打开 `Move-v1.0.10-macos-arm64.dmg` 将 `Move.app` 拖入「应用程序」（首版使用 ad-hoc 签名，首次打开如遇安全提示请右键 → 打开，或运行 `xattr -cr /Applications/Move.app`）

**2. 一键安装 Agent Skill**（自动适配 DSH / Claude Code / Codex / Cursor / Antigravity）：

```powershell
move-browser skill install
```

**3. 运行脚本**：

```js
const space = await createTaskSpace('demo');
const page = await space.newPage('https://example.org/');
console.log(await page.snapshot());
await page.click('text=More information');
await space.finish({ keep: [page] });
```

```powershell
move-browser nodejs ./demo.mjs
```

---

## 仓库内容

| 路径 | 说明 |
| :--- | :--- |
| [`move-sdk/`](move-sdk) | TypeScript 控制层 SDK（支持自行修改并通过 `npm run build` 重新打包） |
| [`skills/move-browser/`](skills/move-browser) | 面向主流 AI Coding Agent 的即装即用 Skill |
| [`examples/`](examples) | 即跑示例（页面快照、人机接管 `handOff`、多环境并发 `runMatrix`） |
| [Releases `v1.0.10`](https://github.com/InferiorDuck/Move/releases/tag/v1.0.10) | Windows x64 安装程序、macOS Apple Silicon `.dmg` 与 SHA-256 校验 |

---

## 许可

本仓库代码与文档基于 [MIT License](LICENSE) 开源；客户端安装程序请前往 [Releases](https://github.com/InferiorDuck/Move/releases) 下载。
