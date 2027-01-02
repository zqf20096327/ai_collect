# Codeb Desktop · 一键配置 17 款主流 AI 编程 CLI

[官网与下载](https://code.btluo.com/) · [Windows x64 安装包](https://code.btluo.com/downloads/2.5.0/Codeb-2.5.0-x64.exe) · [支持的工具](#cli) · [MIT 许可证](LICENSE)

**在一个桌面应用里安装、配置和启动 Claude Code、Codex、Gemini CLI、OpenCode 等工具。** Codeb 自动处理不同 CLI 的配置文件、环境变量和启动参数。选择项目目录后，就能在内置多标签终端里用不同工具处理同一个项目。

**Codeb Desktop** is an open-source launcher for 17 AI coding CLIs. Set up your tools in one click, choose the latest available models, and use the built-in Codeb relay or bring your own API endpoint and key.

## 快速开始

1. 安装并登录 Codeb，选择编程 CLI 和项目目录。第三方 CLI 按需安装，不必预装全部工具。
2. **选择接入方式**：用内置的 Codeb 官方中转站，直接使用账号密钥；或选择「自定义服务商」，填写自己的 API 地址和密钥。
3. 从动态列表选择 GPT、Claude、Gemini、DeepSeek、Kimi、Qwen 等系列的最新可用模型，也可手填服务商的模型 ID。
4. 点击「一键配置」，完成后点击「启动」。首次使用时，按工具提示确认项目权限。

| Codeb 网络 | OpenAI Base URL | 默认界面语言 |
| --- | --- | --- |
| 国内 | `https://hk.btluo.com/v1` | 中文 |
| 海外 | `https://code.btluo.com/v1` | 其他语言 |

手动选线后会记住偏好，切换网络后请重新配置对应 CLI。模型可用性取决于提供商和工具支持的协议。客户端按 MIT 许可开源，模型调用按所选服务商的规则计费。

Codeb 中转站与桌面客户端的分工：

- **中转站负责「统一接口 + 渠道调度 + 计费」** — 接收标准协议请求，在多上游渠道的密钥池中选路转发，处理重试切换、流式输出与按量扣费；模型来自中转站上游渠道池，并非单一模型厂商官方直营，可用型号随上游渠道实时变化。
- **桌面客户端负责「一键配置 + 本地启动」** — 自动安装 CLI、注入 `cb-` 中转密钥与模型参数、写入配置文件、在内置 PTY 终端启动；提供密钥管理、余额与用量查看、环境检测、系统托盘、中英双语界面与自动更新。
- **配置后流量直达中转站** — 桌面端只写配置和启动进程，不在本地做代理转发；CLI 启动后直接请求所选线路或自定义 API，即使关闭桌面客户端也不影响已配置好的 CLI 使用。

## 中转站功能（Codeb API Relay）

### 核心能力

| 能力 | 说明 |
|------|------|
| 多协议统一接入 | 同时支持 OpenAI 兼容（`/v1/chat/completions`、`/v1/responses`）、Anthropic Messages 原生协议（`/v1/messages`、`/v1/messages/count_tokens`）与 Gemini 原生协议（`/v1beta/models/{model}:generateContent`、`:streamGenerateContent`） |
| 一个中转密钥调多厂商模型 | 使用 `cb-` 前缀的平台 API Key（兼容存量 `sk-ccb-`）即可调用中转站当前支持的模型；支持创建多把密钥，可设自定义标签、过期时间、月度消费上限（USD）并随时吊销/重置 |
| 上游密钥池统一调度 | 背后聚合多条上游渠道与多把密钥，按价格区间与首包健康度综合选路、头部梯队分流轮换，避免流量长期压死在单一密钥上 |
| 自动容错与流式体验 | 遇 `401/402/403/429/5xx`、网络超时或模型能力类错误自动切换其他可用密钥/渠道；流式先窥探首包拦截「HTTP 200 但 body 是错误」的伪成功，长耗时请求提供 SSE 心跳保活 |
| 多模态与异步任务接口 | 除文本对话外，还提供向量/重排/图像/音频等同步接口，以及视频/音乐等异步任务接口（异步任务提交时不扣费，查询到成功终态才扣费一次、失败不扣费）。具体当前可调用的型号与模态以官网模型广场和实时接口返回为准 |
| 账号与余额体系 | 邮箱注册/登录，账户余额制（USD）；支持兑换码充值，桌面客户端另支持 ETH / BSC / TRON 网络的 USDT / USDC 充值；网页端可查看每次调用的模型、Token 与费用明细 |

### 计费与使用规则

- **按量计费、无月费、无订阅**：从账户 USD 余额按实际用量扣费（文本按输入/输出 Token，图像/音频/视频等按对应单位），余额大于 0 才可调用，余额不足返回 `403`。
- **按实际命中的密钥分组计价**：同一模型在不同上游渠道/分组下实际售价可能不同。展示价中的「起价」是当前可用密钥的最低售价，调度低价优先并兼顾密钥健康度；低价候选失败或不可用时可能切换到其他可用分组，实际扣费以个人中心「模型广场 / 计费说明」的实时价格与「使用记录」为准。
- **失败与中断计费**：未成功的错误调用不扣费；流式传输中断（`stream_broken`）按已产生的 Token 用量扣费。
- **频率限制**：每个密钥 **60 次 / 分钟**，超限返回 `429`。
- **密钥安全与排查**：密钥疑似泄露时在官网「API 密钥」页重置，旧密钥立即失效；反馈问题请附响应头 `X-Request-Id`，便于定位调用链路。

### 不使用桌面客户端，直接调用中转站 API

中转 API 可接入任何支持 OpenAI / Anthropic / Gemini 协议的应用（聊天客户端、IDE 插件、自动化脚本、自有产品后端等），支持流式输出。以下地址与线上官网「API 密钥 → API 对接文档」一致：

1. 打开 <https://code.btluo.com/app/> 注册并登录，在「充值 / 兑换」页输入兑换码充值（或下载桌面客户端用 USDT / USDC 充值）。
2. 在「API 密钥」页创建中转密钥（`cb-` 开头）。
3. 按下表把应用的 Base URL 指向中转站并填入密钥：

| 协议 / 客户端类型 | Base URL | 密钥携带方式 |
|---|---|---|
| OpenAI 兼容（OpenAI SDK、curl、多数客户端） | `https://code.btluo.com/v1`（注意含 `/v1`） | `Authorization: Bearer cb-xxxx` |
| Anthropic 原生（Anthropic SDK、Claude Code 等） | `https://code.btluo.com` | `x-api-key: cb-xxxx` 或 `Authorization: Bearer cb-xxxx` |
| Gemini 原生（Gemini SDK / REST） | `https://code.btluo.com` | `x-goog-api-key: cb-xxxx` 或 URL 参数 `?key=cb-xxxx` |

主要中转端点：

| 方法 | 路径 | 说明 |
|------|------|------|
| `POST` | `/v1/chat/completions` | 对话补全（OpenAI 兼容，支持 `"stream": true` 流式） |
| `POST` | `/v1/responses` | OpenAI Responses API（Codex CLI 等） |
| `GET` | `/v1/models` | 当前可调用的非视频模型列表（OpenAI 格式，需携带 `cb-` 密钥） |
| `POST` | `/v1/messages` | Anthropic 原生 Messages API（Claude Code / Anthropic SDK） |
| `POST` | `/v1/messages/count_tokens` | Anthropic 原生 Token 计数 |
| `POST` | `/v1beta/models/{model}:generateContent` | Gemini 原生文本生成（流式用 `:streamGenerateContent?alt=sse`） |
| `GET` | `/v1beta/models` | 模型列表（Gemini 格式） |

此外，中转站还提供向量/重排/图像/音频同步接口（如 `/v1/embeddings`、`/v1/images/generations`）与视频/音乐异步任务接口，具体路径与计价单位以官网模型广场说明为准。

调用示例（示例型号 `glm-5.3` 与 `claude-sonnet-5` 为撰写本文时线上 `/api/models` 确认可用的型号，后续可用性以实时模型列表为准）：

```bash
# OpenAI 兼容接口（curl）
curl https://code.btluo.com/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer cb-你的密钥" \
  -d '{
    "model": "glm-5.3",
    "messages": [{"role": "user", "content": "你好，介绍一下你自己"}],
    "stream": false
  }'
```

```python
# Python — OpenAI SDK（pip install openai）
from openai import OpenAI

client = OpenAI(api_key="cb-你的密钥", base_url="https://code.btluo.com/v1")
resp = client.chat.completions.create(
    model="glm-5.3",
    messages=[{"role": "user", "content": "你好，介绍一下你自己"}],
)
print(resp.choices[0].message.content)
```

```python
# Python — Anthropic SDK（pip install anthropic）
import anthropic

client = anthropic.Anthropic(api_key="cb-你的密钥", base_url="https://code.btluo.com")
message = client.messages.create(
    model="claude-sonnet-5",
    max_tokens=1024,
    messages=[{"role": "user", "content": "你好，介绍一下你自己"}],
)
print(message.content[0].text)
```

更多语言（Node.js、Gemini SDK）示例见官网 <https://code.btluo.com/app/> →「API 密钥」→「API 对接文档」。

<a id="cli"></a>

## 集成的 CLI 工具（17 款）

| # | CLI 工具 | 说明 | 官方文档 |
|---|---------|------|---------|
| 1 | CodeBuddy Code | 腾讯 CodeBuddy Code CLI | [文档](https://www.codebuddy.cn/docs/cli/quickstart) |
| 2 | openCode | openCode 开源编程工具 | [文档](https://opencode.ai/docs) |
| 3 | Kimi Code | 月之暗面 Kimi Code CLI | [文档](https://www.kimi.com/code/docs/kimi-code-cli/guides/getting-started.html) |
| 4 | Claude Code | Anthropic Claude Code CLI | [文档](https://code.claude.com/docs/zh-CN/quickstart) |
| 5 | MiMo Code | 小米 MiMo Code CLI | [文档](https://mimo.xiaomi.com/zh/mimocode/install) |
| 6 | Gemini CLI | Google Gemini CLI | [文档](https://github.com/google-gemini/gemini-cli) |
| 7 | Codex CLI | OpenAI Codex CLI | [文档](https://github.com/openai/codex) |
| 8 | Copilot CLI | GitHub Copilot CLI | [文档](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-copilot-cli) |
| 9 | Aider | AI 结对编程 | [文档](https://aider.chat/docs) |
| 10 | TRAE CLI | 字节跳动 TRAE CLI | [文档](https://docs.trae.cn/cli_login-token) |
| 11 | Crush | Charm 终端 AI Agent | [文档](https://github.com/charmbracelet/crush) |
| 12 | Antigravity | Google Antigravity CLI | [文档](https://antigravity.google/docs/cli/install) |
| 13 | Cline CLI | Cline 终端 AI 编程助手 | [文档](https://docs.cline.bot/cline-cli/installation) |
| 14 | Qwen Code | 阿里通义 Qwen Code CLI | [文档](https://qwenlm.github.io/qwen-code-docs/zh/) |
| 15 | Deep Code | Deep Code CLI | [文档](https://api-docs.deepseek.com/zh-cn/quick_start/agent_integrations/deepcode/) |
| 16 | Pi Coding Agent | Pi 终端编程助手 | [文档](https://pi.dev/) |
| 17 | iFlow CLI | 心流 iFlow CLI | [文档](https://platform.iflow.cn/cli/quickstart) |

v2.5.0 在 Windows 上使用真实 CLI 和本地模拟中转验证了其中 15 款的问答流程，Cline 采用非自动审批模式。Crush 和 Antigravity 已提供配置入口，本轮未完成实机验证。第三方工具可能需要单独安装运行环境或授权。

## 支持的模型与价格

模型目录与价格由 Codeb 中转站统一维护并通过 `/api/models` 动态下发，客户端按当前可用模型展示并支持一键切换。实时可调用的非视频模型也可调用 `GET https://code.btluo.com/v1/models`（携带 `cb-` 密钥）查询。

<!-- MODELS_SUMMARY:BEGIN 由 scripts/gen-models-doc.js 生成，请勿手改 -->
截至 2027-01-01 21:48（北京时间），Codeb 中转站提供 **124 个可用模型**（文本 115 · 图片 3 · 视频 2 · 向量 3 · 重排 1），来自 15 个厂商/来源。完整清单与价格见 [MODELS.md](MODELS.md)。

| 模态 | 数量 | 计价单位 |
|---|---|---|
| 文本 | 115 | USD / 1M tokens（输入 / 输出） |
| 图片 | 3 | 1M tokens / 次 |
| 视频 | 2 | 次 |
| 向量 | 3 | 1M tokens |
| 重排 | 1 | 1M tokens |

各厂商最新型号（示例，同一类型只列最新版本）：

| 厂商 | 最新型号 |
|---|---|
| OpenAI | GPT 6.3 Astra · GPT Image 2.6 · Text Embedding 3 Large |
| Anthropic | Claude Opus 5.6 · Claude Sonnet 5.6 · Claude Fable 5.2 · Claude Haiku 5.5 |
| Google | Gemini 4 Neon · Gemini 4 Argon · Gemini 4 Carbon · Gemini 4 Hydrogen |
| xAI | Grok 4.7 |
| 智谱 AI (Zhipu) | GLM 5.4 · GLM 5.3 Flash |
| 月之暗面 (Moonshot) | Kimi K3.1 Pro · Kimi K3.2 Flash · Kimi K2.7 Code |
| 深度求索 (DeepSeek) | DeepSeek V4 Pro · DeepSeek V4.1 Flash |
| 阿里通义 (Alibaba) | Qwen4 Max |
| 腾讯 (Tencent) | Hunyuan Hy4 |
| 小米 (Xiaomi) | MiMo V2.6 Pro · MiMo V2.6 Flash |
| MiniMax | MiniMax M4 · MiniMax M3.1 Flash |
| 字节跳动 (Volcengine) | 豆包 Seed 2.1 Pro |
| 阿里通义 (Qwen) | Qwen3 Rerank |
| 快手可灵 (Kling) | Kling 4.0 Flash |

完整清单（含渠道自定义模型）与价格见 [MODELS.md](MODELS.md)。

数据快照：2027-01-01 21:48（北京时间）
<!-- MODELS_SUMMARY:END -->

> - 表中「我们的起价」为当前可用密钥中最低的实际售价；实际扣费按命中的渠道/分组计算，低价候选失败切换时可能落到更贵分组，以个人中心「计费说明」的实时数据为准。
> - 桌面端 CLI 模型选择器不包含视频模型（视频模型走 API 异步任务接口）。
> - 模型实际可用性以后端渠道配置为准；自部署后端可自定义模型目录与收录范围。
> - 重新生成本节与 [MODELS.md](MODELS.md)：`node scripts/gen-models-doc.js`（可用 `--base <后端地址>` 指向自部署实例）。

## 核心功能

| 功能 | 说明 |
|------|------|
| OAuth 登录 | 浏览器打开网页确认授权，经 `codeb://auth` 自定义协议携带一次性授权码回到客户端换取 JWT（复用 Web 端账号体系） |
| 密钥管理 | 获取 / 更换中转站 API 密钥（`cb-`），查看密钥支持模型 |
| 一键配置 | 支持 17 种主流 CLI 工具的一键安装、环境变量/密钥注入、模型设置与配置文件写入 |
| 一键启动 | 按当前选中模型生成启动命令，直接在内置终端运行（CLI 选择器不包含视频模型） |
| PTY 终端 | 内置伪终端（node-pty + xterm.js），支持交互式 TUI 程序（多标签页）与右侧文件浏览器 |
| 环境检测 | 检测 Node.js 及各 CLI 工具的安装状态、版本、路径 |
| 加密货币充值 | 充值弹窗「加密货币」页签：ETH / BSC / TRON 网络 USDT / USDC 下单（精确金额、30 分钟有效）、查询订单状态、提交交易哈希验证入账 |
| 兑换码 | 充值弹窗「兑换码」页签：输入兑换码充值余额（与加密货币充值合并在同一弹窗的双页签中） |
| 提现（当前停用） | 后端 `/api/user/withdraw` 已返回 403 停用；仪表盘提现按钮在 `app.js` 中已注释隐藏（`openWithdraw` 弹窗代码保留未启用） |
| 多语言 | 界面中英双语切换 |
| 系统托盘 | 最小化到托盘后台常驻、托盘余额监控、`Ctrl+Shift+A` 全局唤起 |
| 自动更新 | 启动约 10 秒后首查、每 30 分钟轮询 `/api/versions`；优先 `electron-updater` 应用内下载安装（支持 `min_version` 强制更新与跳过版本），失败时回退浏览器下载 |

## 技术栈

- **Electron** — 跨平台桌面应用（Windows / macOS / Linux）
- **contextIsolation + preload** — 安全的 IPC 通信架构
- **原生 HTML/CSS/JS** — 渲染进程 UI（深色主题）
- **node-pty** — 伪终端会话管理（支持交互式 TUI 程序）
- **xterm.js** — 终端渲染（多标签页）
- **electron-builder** — 跨平台打包

## 目录结构

```text
.
├── package.json              # 依赖与脚本（当前版本见 version 字段）
├── electron-builder.yml      # 打包配置（Win NSIS / mac DMG / Linux AppImage+deb、R2 generic 更新源）
├── LICENSE                   # MIT 许可证
├── .npmrc                    # npm / Electron 镜像配置
├── MODELS.md                 # 后端实时模型清单与价格快照（由脚本生成）
├── .github/workflows/
│   └── build-linux.yml       # Linux AppImage CI（push master / 手动触发，产物上传 Actions artifact）
├── build/                    # 打包资源（应用图标）
├── scripts/
│   ├── build-and-publish.js  # 打包、SHA-256、上传 R2、登记版本到后端
│   ├── gen-models-doc.js     # 生成 MODELS.md 与本 README 的模型摘要
│   └── regen-icons.ps1       # 应用图标重新生成脚本
└── src/
    ├── main/                 # 主进程（Node.js 环境）
    │   ├── index.js          # 窗口创建 + codeb:// OAuth 回调 + 托盘 + 全局快捷键 + 入口
    │   ├── ipc.js            # IPC 处理器注册（含文件读取路径沙箱与敏感目录黑名单）
    │   ├── api.js            # 后端 API 客户端（主进程统一发请求，token 不下发渲染层）
    │   ├── config.js         # 本地配置持久化（settings.json + safeStorage 加密 token）
    │   ├── env-detect.js     # 本地环境检测（Node.js + 各 CLI 工具）
    │   ├── config-runner.js  # 一键安装与配置执行（npm/pip 白名单、环境变量、模型、配置文件）
    │   ├── pty-runner.js     # PTY 终端会话管理（交互式 TUI 支持）
    │   ├── tray.js           # 系统托盘
    │   ├── updater.js        # 自动更新检查（版本表 + electron-updater / 浏览器回退）
    │   ├── version-util.js   # 版本号解析与比较工具
    │   └── window-state.js   # 窗口尺寸与位置持久化
    ├── preload/
    │   └── index.js          # contextBridge 安全暴露受限 API（window.detstcc）
    └── renderer/             # 渲染进程（UI）
        ├── index.html        # 应用骨架（左侧控制面板 + 可拖拽分隔条 + 右侧终端/文件区）
        ├── styles.css        # 深色主题样式
        ├── app.js            # 视图逻辑（仪表盘、充值/兑换弹窗、设置）
        ├── code-tools.js     # 17 种 CLI 工具目录（安装/命令/文档/配置类型）
        ├── i18n.js           # 中英双语翻译
        └── terminal.js       # xterm.js 终端封装组件
```

## 开发

```bash
# 1. 安装依赖（已配置国内镜像）
npm install

# 2. 启动（开发模式，自动打开 DevTools）
npm run dev

# 3. 启动（普通模式）
npm start
```

> 客户端默认连接官方后端 `https://code.btluo.com`（`src/main/config.js` 的 `DEFAULTS.apiBaseUrl`），**无需首次启动前手填 API 地址**。联调本地或自部署后端时，可在「设置」中将 API 地址改为 `http://localhost:8787` 或自建后端域名。
>
> 注意：`src/main/config.js` 的 `load()` 在读取本地 `settings.json` 时，会把以 `.workers.dev` 结尾的历史开发地址自动重置回官方域名 `https://code.btluo.com`（旧开发域名迁移逻辑）。因此自部署后端建议使用自定义域名或本地 `localhost` 地址，不要依赖 `xxx.workers.dev` 作为长期客户端配置。

## 打包与发布

```bash
npm run build:win     # Windows NSIS 安装包（非一键安装，可改安装目录）
npm run build:mac     # macOS DMG
npm run build:linux   # Linux AppImage + deb
```

输出目录：`releases/`（与 `electron-builder.yml` 的 `directories.output` 一致），产物命名格式为 `Codeb-<version>-<arch>.<ext>`。

### 一键打包、上传 R2 与发布版本

仓库提供 `scripts/build-and-publish.js`（`package.json` 中对应 `npm run build:publish`）完成从打包到上线的完整链路：

```bash
# 仅打包并上传 R2（位置参数：win / mac / linux / all，默认 all）
npm run build:publish -- win

# 打包、上传 R2 并登记版本到后端版本表（需提供管理员 JWT）
ADMIN_TOKEN="<管理员JWT>" npm run build:publish -- win --publish
# Windows PowerShell 等价写法：
# $env:ADMIN_TOKEN="<管理员JWT>"; npm run build:publish -- win --publish
```

脚本执行流程与注意事项：

1. **清空并构建 `releases/`**：脚本开始时会删除整个 `releases/` 目录后调用 `electron-builder`（其他历史目录如 `releases2/` 不受影响；若有未上传的旧包请先备份）。构建时设 `CSC_IDENTITY_AUTO_DISCOVERY=false`（跳过证书自动发现，使用无签名打包）。`node-pty` 原生模块如遇架构问题需先执行 `npm run rebuild`。
2. **计算 SHA-256 并上传 R2**：通过 `npx wrangler r2 object put ... --remote` 上传到 R2 桶 `codeb-downloads`（运行环境的 `wrangler` 需具备 R2 写权限，如已登录 OAuth 或配置了 `CLOUDFLARE_API_TOKEN` / `CLOUDFLARE_ACCOUNT_ID`）：
   - 安装包同时传两份：`downloads/<版本>/<文件名>`（稳定 URL，写入版本表供浏览器下载）和 `downloads/<文件名>`（供 `electron-updater` 按 `latest.yml` 相对文件名拉取）。
   - `latest*.yml` 传到 `downloads/` 根目录；`.blockmap` 在 `downloads/` 和 `downloads/<版本>/` 各传一份。
3. **登记到后端 `/api/admin/versions`**（仅当传了 `--publish`）：
   - 必须设置环境变量 `ADMIN_TOKEN`（管理员登录后的 JWT）；未设置时脚本只打印提示并跳过发布，不中断。
   - 可选环境变量：`API_BASE_URL`（后端地址，默认 `https://code.btluo.com`）、`MIN_VERSION`（强制更新最低版本，格式 `x.y.z`）、`RELEASE_NOTES`（更新说明，默认 `v<版本号> 版本更新`）。
   - **平台字段命名差异**：脚本写入后端 `versions.platform` 的值按文件后缀映射为 `windows` / `macos` / `linux`（`.dmg` 对应 `macos`），与桌面端 `updater.js`（`win32→windows`、`darwin→macos`）及官网下载页一致；命令行参数才是 `win` / `mac` / `linux` / `all`。后端 `platform` 不接受用 `mac` 代替 `macos` 进行匹配。
4. **下载与自动更新链路**：`electron-builder.yml` 的 `publish` 为 generic 源 `https://code.btluo.com/downloads/`；后端 Worker 的 `/downloads/` 路由从 R2（绑定 `DOWNLOADS`）流式转发安装包和 `yml`/`blockmap` 并支持 `Range`。客户端优先用 `electron-updater` 应用内更新，开发环境或拉取失败时回退浏览器打开 `download_url`。

### Linux 云端构建（CI）

`.github/workflows/build-linux.yml` 在 push 到 `master` 或手动触发（`workflow_dispatch`）时，在 `ubuntu-latest` + Node 20 上执行 `npx electron-builder --linux AppImage --x64 --publish never`，将 `releases/*.AppImage` 与 `releases/latest-linux.yml` 上传为 GitHub Actions artifact（名称 `linux-packages`，保留 14 天）。**CI 不会自动上传 R2 或写入后端版本表**；要正式对外发布 Linux 版本，仍需下载产物后上传 R2 并调用 `POST /api/admin/versions`（或放到 `releases/` 目录后运行发布脚本）。

## 与 Codeb 中转站（后端）的关系

本仓库只开源 **Codeb 中转站的桌面客户端**。Codeb 的后端是一套独立部署在 Cloudflare Workers 上的 **大模型 API 中转站服务**（线上地址 <https://code.btluo.com>），负责上游渠道与密钥池调度、多协议中转转发、按量计费、队列落账、定时模型探测以及 Web 用户/管理后台，**中转站后端源码不包含在本开源仓库中**。客户端默认连接官方中转站 [code.btluo.com](https://code.btluo.com/)，也可在「设置」中修改 API 地址指向自建后端实例。官网（注册账号 / 模型广场 / API 对接文档 / 下载安装包）：<https://code.btluo.com/>

理解本项目时要区分两条流量链路：

1. **桌面客户端 ↔ 中转站管理接口（`/api/*`）**：渲染进程不直接访问后端，由主进程（`src/main/api.js`）统一调用后端 `/api/*` 接口获取账号信息、`cb-` 中转密钥（`/api/user/current-key` 返回中转 `baseUrl`）、模型目录、余额、兑换码与版本信息。登录流程为：主进程生成随机 `session` 并打开 `${apiBaseUrl}/app/#desktop-auth?session=...`（5 分钟超时）→ 网页确认后调用 `POST /api/oauth/desktop-authorize` 获取一次性 `code`（存后端 KV，120 秒有效）→ 浏览器跳转 `codeb://auth?code=...&session=...` 回到客户端（Windows 走 `second-instance`，macOS 走 `open-url`）→ 主进程校验 `session` 一致后调用 `POST /api/oauth/desktop-token` 换取 JWT。
2. **CLI / 第三方应用 ↔ 中转站 API（`/v1/*`、`/v1beta/*` 等）**：桌面端「一键配置」把中转站的 Base URL 与 `cb-` 密钥写进本地 CLI 的配置文件或环境变量（例如 `ANTHROPIC_BASE_URL`、`OPENAI_BASE_URL`）。配置完成后，**CLI 直接请求中转站 API，模型流量不经过桌面端转发**；安装、写配置和终端运行都在本地完成，配好后关闭桌面客户端也不影响 CLI 继续调用中转站。

> 注意：桌面端「设置」里改的是管理接口地址（`apiBaseUrl`）；写入 CLI 的模型接口由网络选择或自定义 API 决定。部分 CLI 将密钥保存在本机配置文件或用户环境变量中，请勿公开这些文件或日志。

## 安全

- `contextIsolation: true` + `nodeIntegration: false` + `sandbox: true`（见 `src/main/index.js`）
- 渲染进程仅能通过 `window.detstcc.*` 调用 preload 暴露的受限 API；文件读取 IPC 带路径沙箱与敏感目录黑名单
- CSP 策略限制脚本来源
- 登录令牌（JWT）由主进程使用 Electron `safeStorage` 加密后写入 `userData/settings.json`（`enc:` 前缀 base64，OS 级密钥），不向前端暴露明文；当系统 `safeStorage` 不可用或加解密失败时降级为明文存储

## 许可证

[MIT](LICENSE)
