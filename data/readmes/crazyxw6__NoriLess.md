<div align="center">
  <img src="public/noriless-logo.png" alt="NoriLess Logo" width="112" />
  <h1>NoriLess</h1>
  <p><strong>薄而纯粹，少即是多。</strong> &nbsp;·&nbsp; Thin, calm, less is more.</p>

  <p>
    <a href="./README.en.md">English</a> &nbsp;|&nbsp;
    <strong>简体中文</strong> &nbsp;|&nbsp;
    <a href="https://noriless.thevibehosting.com/">在线体验</a> &nbsp;|&nbsp;
    <a href="https://github.com/crazyxw6/NoriLess/releases">下载/版本</a> &nbsp;|&nbsp;
    <a href="https://github.com/crazyxw6/NoriLess/issues">反馈问题</a>
  </p>

  <p>
    <a href="https://github.com/crazyxw6/NoriLess/releases/latest">
      <img src="https://img.shields.io/github/v/release/crazyxw6/NoriLess?style=flat-square&color=3f7d58" alt="最新版本" />
    </a>
    <a href="./LICENSE">
      <img src="https://img.shields.io/github/license/crazyxw6/NoriLess?style=flat-square&color=3f7d58" alt="MIT 协议" />
    </a>
    <img src="https://img.shields.io/badge/安装包-~4.6%20MB-3f7d58?style=flat-square" alt="安装包约 4.6 MB" />
    <img src="https://img.shields.io/badge/BYOK-纯本地-2563eb?style=flat-square" alt="纯本地 BYOK" />
    <img src="https://img.shields.io/badge/统计追踪-零上报-10b981?style=flat-square" alt="零上报" />
  </p>

  <p>
    <a href="#-快速开始">快速开始</a> &nbsp;·&nbsp;
    <a href="#-界面预览">界面预览</a> &nbsp;·&nbsp;
    <a href="#-核心功能">核心功能</a> &nbsp;·&nbsp;
    <a href="#-安全设计">安全设计</a> &nbsp;·&nbsp;
    <a href="#-后续计划">后续计划</a>
  </p>
</div>

---

**NoriLess**（*Nori* 如海苔般轻薄纯净，*Less* 取意少即是多）是一款专为自带 API Key（BYOK）用户打造的**轻盈、安静、隐私优先**的本地多模型 AI 聊天客户端。

没有臃肿的全家桶，没有强制登录，没有内嵌中转推广，也没有数据上报。只把最核心的**多协议聊天、安全防护与本地脱敏**打磨顺手——打开就能聊，对话与密钥永远留在你自己手里。

> 自用整理的开源小项目，如果觉得顺手，欢迎点个 Star。

---

## 📸 界面预览

### 10 秒看懂本地可逆隐私脱敏
发往 AI 厂商前自动把密钥、邮箱、手机号、IP、地址换成占位符；回复回来再在本机自动还原，云端全程零原文泄露。

![NoriLess 本地可逆隐私脱敏 10 秒演示](docs/screenshots/redaction-demo.gif?v=0.2.21)

### 纯净对话 & 深度思考折叠
支持亮/暗/跟随系统主题，内置官方模型图标、自动折叠的思考计时框、隐私脱敏徽章与会话内搜索。

![NoriLess 纯净对话界面](docs/screenshots/chat.png?v=0.2.15)

### 自定义 API 供应商 & 模型管理
支持 OpenAI / Anthropic (Claude) / Google Gemini 协议及自定义中转站，拉取模型后可勾选添加、拖拽排序、点切 `看图 / 推理` 标签，并支持单模型测速与 3 并发一键测试全部。

![NoriLess 自定义 API 供应商与模型管理界面](docs/screenshots/providers.png?v=0.2.21)

### 本地隐私脱敏 & 对比记录
每条请求离开发往厂商前自动脱敏，并在本地生成统计看板与左右对照 diff 记录（左侧遮蔽预览，右侧实际发往厂商的仿形假密钥/占位符），同时支持检测 AI 回复并本地还原。

![NoriLess 本地隐私脱敏统计看板](docs/screenshots/redaction-log.png?v=0.2.15)

![NoriLess 本地隐私脱敏左右对照 diff 视图](docs/screenshots/redaction-diff.png?v=0.2.15)

---

## ✨ 基本情况

| 维度 | NoriLess |
| :--- | :--- |
| **定位** | 专注纯聊天，克制不臃肿 |
| **体积** | Windows 安装包 **约 4.6 MB** · 便携 ZIP **约 5.8 MB**（Tauri v2） |
| **隐私脱敏** | 发送前本地可逆脱敏 + 仿形假密钥 + 可视化 diff 日志 |
| **联网搜索** | 内置免 Key **Exa**（桌面与网页均可直连）与 **Bing**（`adlt=strict`），另有自定义 JSON API |
| **安全防护** | WebCrypto `AES-GCM 256` 密钥库、双层 CSP、同源代理令牌 |
| **数据归属** | 全部存本机浏览器（`localStorage` + `IndexedDB`），备份默认不带 Key |
| **多语言** | English · 简体中文 · 繁體中文 · 日本語 · 한국어 |

---

## 🚀 核心功能

### 多协议直连与内置代理
- **三协议原生支持**：OpenAI 兼容格式（DeepSeek、硅基流动、OpenRouter、OpenAI、Ollama 及自定义中转）、Anthropic Claude 原生协议、Google Gemini 原生协议
- **更稳的兼容性**：自动 `/v1` 回退、Base URL 协议头补全、供应商级自定义请求头、响应头/流空闲超时保护、HTTP 400 未知参数自动降级重试
- **内置本地代理**：自动读取 Windows 系统代理或环境变量，支持自定义 HTTP / HTTPS / SOCKS5 代理、绕过规则与一键连通性测试

### 本地隐私脱敏
- 自动识别并遮蔽：**API Key、私钥、数据库连接串、JWT、Bearer 令牌、UUID、手机号、邮箱、身份证（校验位）、银行卡（Luhn）、统一社会信用代码（GB 32100）、IPv4/IPv6/MAC、实体地址**，以及自定义敏感词与正则规则
- 支持**仿形脱敏**、**跨轮内存记忆**、**AI 回复与思考内容同步检测**、**本机自动还原**，关闭脱敏开关时弹窗二次确认
- 独立 **脱敏记录** 看板：按天统计图表、分类筛选与左右对照 diff 视图

### 免 Key 联网搜索
- **Exa（免 Key）**：开箱即用的语义 AI 搜索，桌面端和纯静态网页版均可直连（`CORS: *`）
- **Bing（免 Key）**：智能分流与严格安全过滤（`adlt=strict`）、RSS/备用域名回退与中文口语废话清洗
- **自定义搜索 API**：通用 JSON 搜索接口，优先 POST，404/405 自动回退 GET
- **上下文与脱敏**：自动结合上一轮提问还原「继续查 / 明天呢」等追问，锚定本机日期，发送前脱敏搜索词

### 顺手的纯聊天体验
- 流式输出 + **思考过程自动折叠与实时计时** + **流式代码块滚动位置保持** + **5 档推理强度滑块**
- 模型级 **「支持看图 / 支持深度思考」手动开关**，解决中转站自定义模型名识别不准的问题
- **会话内搜索（`Ctrl+F`）**、**按会话保存草稿**、**编辑支持「仅保存 / 保存并重发」**、**换模型重试**、**对话分叉**、**双击 `Esc` 防误触停止**、**长对话分页加载**、**右侧迷你跳转条**
- **Markdown**（可选保留单次换行）、**LaTeX 公式**、**代码高亮**、**HTML/SVG 隔离沙盒实时/全屏预览**与**另存为本地文件**
- 附件支持：位图图片（存入 `IndexedDB`）、文本/代码文件、**ZIP 压缩包**、**文件夹**，粘贴超长文本可一键转为附件
- **静默自动更新提醒**（右上角轻量卡片 + 侧边栏「新版本」角标），支持 SHA-256 校验一键更新与 **8 种本地合成轻柔完成提示音**

---

## ⚡ 快速开始

### 在线网页体验（免下载）
- **在线地址**：[https://noriless.thevibehosting.com/](https://noriless.thevibehosting.com/)
- 每个人的对话与 API Key 仅保存在**自己浏览器本地**（服务器不存任何数据）；免费容器约 30 分钟无访问会自动休眠，首次打开若稍慢请等待几秒。
- *免 Key **Exa** 联网搜索在网页版也可直接使用；如需无跨域限制的接口直连、系统/自定义代理、Bing 免 Key 搜索、系统托盘与自动更新，推荐使用下方 Windows 桌面版。*

### Windows 10 / 11（64 位）桌面版（推荐 — 什么都不用装，下载即用）
前往 [GitHub Releases](https://github.com/crazyxw6/NoriLess/releases/latest) 下载：
- **`NoriLess_0.2.21_x64-portable.zip`**（**~5.8 MB**）— 免安装便携包，解压后双击 `NoriLess.exe` 直接运行
- **`NoriLess_0.2.21_x64-setup.exe`**（**~4.6 MB**）— 轻量安装包（想要桌面快捷方式，或使用较老/精简版 Win10 担心缺 WebView2 时推荐选这个）

> **首次打开小提示：**
> - **Windows 10 与 Windows 11（64 位）通用**；Win11 系统原生自带 WebView2，开箱即用。
> - 因个人开源软件未购买商业代码签名证书，首次双击可能弹出蓝框「**Windows 已保护你的电脑**」，点 **「更多信息」→「仍要运行」** 即可（也可对照 `SHA256SUMS.txt` 校验文件完整性）。

### 从源码运行（开发者）
```bash
git clone https://github.com/crazyxw6/NoriLess.git
cd NoriLess
npm install
npm run dev
```

### 生产构建
```bash
npm run build
npm run preview
```

---

## ⌨️ 常用快捷键

| 快捷键 | 功能 |
| :--- | :--- |
| `Ctrl + N` | 新建对话 |
| `Ctrl + K` | 搜索侧边栏对话 |
| `Ctrl + F` | 搜索当前对话内容 |
| `Ctrl + B` | 折叠 / 展开侧边栏 |
| `Ctrl + ,` | 打开设置 |
| 双击 `Esc` | 停止生成（防误触） |

---

## 🔒 安全设计

对照同类桌面 AI 客户端历史漏洞逐项加固：

- **零外部自定义协议注册 / 零命令执行**——从结构上杜绝恶意链接触发的一键 RCE 漏洞（内部 `noriless-preview://` 仅用于隔离只读的 HTML 沙盒预览）
- **`localStorage` 0 毫秒明文落盘**——API Key 与自定义敏感词均通过 WebCrypto `AES-GCM 256` 加密（不可导出密钥存 `IndexedDB`）
- **Gemini Key 走请求头**——使用 `x-goog-api-key`，绝不放进 URL 查询参数
- **双层 CSP 隔离**——生产包启用严格 CSP；HTML/SVG 预览默认完全断网沙盒，手动放行联网也仅限 HTTPS，继续封禁本机/内网 `http://`、`file:`、`ws:` 与表单提交
- **本地代理同源令牌加固**——严格校验 `Host` 与同端口 `Origin`，要求随机会话令牌 `X-NoriLess-Token`，剥离 `Cookie`/`Referer`/`Origin`，限制 25MB 请求体，拦截外部服务重定向至本机或元数据地址
- **备份默认不导出 Key**——JSON 备份默认剥离 API Key；导入前校验来源并二次确认，默认保留当前已有密钥
- **运行时零已知依赖漏洞**——已通过 `npm audit --omit=dev` 检查

> 请**不要**在源码中写死任何 API Key；若手动勾选导出含 Key 的备份文件，请妥善私下保管（`noriless-backup-*.json` 已加入 `.gitignore`）。

---

## 🗺️ 后续计划

- [x] **Tauri 桌面版**（约 4.6 MB Windows `.exe` / 5.8 MB 便携 `.zip`，免 Node.js 下载即用）
- [x] **GitHub Actions** 自动构建发布 Release 与静默更新提醒
- [ ] **系统凭据管理器**接入（桌面端更安全的密钥存储）
- [ ] **自定义响应头 / 流式空闲超时**（适配超慢推理模型）

---

## 🤝 参与贡献

欢迎提交 Bug 反馈、安全建议或符合简约理念的 PR！  
大型功能建议先在 [Issues](https://github.com/crazyxw6/NoriLess/issues) 讨论，一起守住 NoriLess 轻薄纯粹的初心。

## 📄 开源协议

基于 [MIT License](./LICENSE) 开源。

## 🔗 友情链接

本项目链接并认可 [LINUX DO](https://linux.do/) 社区，感谢社区提供开放、友善的技术交流与开源展示平台。

- [LINUX DO](https://linux.do/) — 新的理想型社区
