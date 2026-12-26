# AI 小游戏多平台一键发布 Skill (`ai-minigame-publisher`)

**简体中文** | [English](./README.en.md) | [在线预览 / 平台选择器](https://paipiange2.github.io/ai-minigame-publisher/) | [Linux.do](https://linux.do/t/topic/3433653)

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Node](https://img.shields.io/badge/Node.js-18%2B-blue.svg)](#环境要求与安全说明)
[![Online](https://img.shields.io/badge/Online-GitHub%20Pages-0ea5e9.svg)](https://paipiange2.github.io/ai-minigame-publisher/)
[![Community: Linux.do](https://img.shields.io/badge/Community-Linux.do-orange.svg)](https://linux.do/t/topic/3433653)

装完这个 Skill，就能让你的 AI Agent（Antigravity、Claude Code、Codex、Cursor 等）**一键发布**或**按需勾选发布** AI 小游戏到 **13 个主流国内外平台**——自动识别工程、一键补装缺失的官方 CLI、批量打合规包、CLI/API 自动直发，并为无 CLI 的网页平台自动生成本地可视化一键发布台（`launchpad.html`）。

---

## 10 秒安装（直接发一句话给 AI Agent）

不想开终端？把下面这句话**直接复制发给你的 AI Agent**（Antigravity、Claude Code、Codex、Cursor 等），它会自动识别你的系统并装好：

```text
帮我安装 GitHub 仓库 https://github.com/paipiange2/ai-minigame-publisher 里的 ai-minigame-publisher Skill（按我当前系统运行仓库根目录的 install.ps1 或 install.sh），装完后帮我检查哪些游戏平台已就绪。
```

### 或者在终端一行命令安装

#### Windows (PowerShell)
```powershell
irm https://raw.githubusercontent.com/paipiange2/ai-minigame-publisher/main/install.ps1 | iex
```

#### macOS / Linux
```bash
curl -fsSL https://raw.githubusercontent.com/paipiange2/ai-minigame-publisher/main/install.sh | bash
```

> 也可以先 `git clone https://github.com/paipiange2/ai-minigame-publisher.git`，再直接运行仓库根目录的 `install.ps1` / `install.sh` 离线安装。
> 如果国内直连 GitHub 较慢，可先设置加速镜像前缀（例如 PowerShell：`$env:GITHUB_PROXY="https://ghfast.top/"`；macOS/Linux：`GITHUB_PROXY=https://ghfast.top/`），下载失败时也会自动回退 `git clone`。
> 脚本会自动安装到 `~/.agents/skills/ai-minigame-publisher`（若本机装有 Claude Code，也会同步安装到 `~/.claude/skills/ai-minigame-publisher`）。

---

## 可视化一键发布台预览（`launchpad.html`）

每次执行打包或发布都会自动生成离线可用的 `launchpad.html`，支持一键复制标题/简介/ZIP 路径并直达各平台官方后台：

![AI 小游戏多平台一键发布台预览](./docs/assets/launchpad-preview.png)

---

## 安装后怎么用（零配置）

在任意小游戏工程目录里打开你的 AI Agent，直接用自然语言说：

- **“一键发布我的小游戏”**
- **“帮我选 Bilibili Toy、TapTap Play 和小红书小工具发布”**
- **“先帮我把缺的官方发布 CLI 自动装好”**
- **“先打包全部平台并打开一键发布台”**

Agent 会自动完成：
1. **识别项目**：自动检测 H5 / Canvas 2D / Three.js / 抖音工程 / Roblox `.rbxl` / Meta `.apk` / Godot / Cocos / Laya。
2. **体检与自动补装**：查清本机缺哪些官方 CLI，经你同意后自动安装。
3. **预览上传 + 二次确认门禁**：先打包和上传预览/草稿，经你明确确认后才正式送审上线，绝不静默误发。
4. **网页后台一键收口**：没有官方 CLI 的平台，自动打包标准 ZIP 并生成 `launchpad.html`（一键复制标题/简介/ZIP 路径并直达后台），也支持 Agent 浏览器辅助上传。

---

## 支持的 13 个平台

| 档位 | 平台 | 自动化能力 |
| :--- | :--- | :--- |
| **Tier A：官方 CLI / API 自动直发（7 个）** | **抖音小站**、**抖音兴趣卡**、**Bilibili Toy**、**TapTap Maker**、**TapTap Play**、**Roblox Build**、**Meta Horizon**（原生 APK） | 支持官方 CLI / Open Cloud API 自动校验、打包、预览上传与确认后提审 |
| **Tier B：自动打合规包 + 浏览器/一键台（3 个）** | **小红书小工具**、**YouTube Playables Builder**、**Google Playground** | 自动扫描外链与 SDK 告警、过滤脏文件打出标准 ZIP，配 `launchpad.html` 一键上传 |
| **Tier C：云端工作台交接包（3 个）** | **腾讯游点灵**、**网易星匣**、**Unity Spark** | 自动生成源码归档与导入清单（`HANDOFF_GUIDE.md`），通过 `launchpad.html` 直达工作台 |

内置 7 组一键预设（`--preset`）：`all`（全部 13 个）、`cli-auto`（7 个官方直发）、`cn-h5`（国内 H5）、`global`（海外出海）、`traffic-viral`（强裂变流量）、`monetize-ads`（广告变现）、`story-narrative`（剧情互动）。

---

## 命令行直接使用（可选）

除了让 AI Agent 调用，你也可以直接运行内置的零依赖 Node.js 编排器（先拿仓库自带的示例小游戏 `examples/demo-h5` 试跑）：

```bash
# 查看全部 13 个平台与 7 组预设
node ~/.agents/skills/ai-minigame-publisher/scripts/publish.mjs list

# 检查本机官方 CLI、环境变量以及真实账号登录态（加 --auth）
node ~/.agents/skills/ai-minigame-publisher/scripts/publish.mjs doctor --auth

# 一键补装缺失的官方 CLI（先预览，加 --yes 执行）
node ~/.agents/skills/ai-minigame-publisher/scripts/publish.mjs setup --preset cli-auto --yes

# 一键拉起未登录平台的官方授权（已登录的会自动跳过）
node ~/.agents/skills/ai-minigame-publisher/scripts/publish.mjs login --preset cli-auto

# 扫描包含多个小游戏的父目录，自动发现全部可发布子工程
node ~/.agents/skills/ai-minigame-publisher/scripts/publish.mjs scan ./my-games-folder

# 用自带示例小游戏试跑全平台打包，并打开一键发布台
node ~/.agents/skills/ai-minigame-publisher/scripts/publish.mjs pack ./examples/demo-h5 --preset all --open

# 查看跨平台发布台账与实时登录状态
node ~/.agents/skills/ai-minigame-publisher/scripts/publish.mjs status ./dist-publish --live

# TapTap 首次发布时一键干跑 / 创建新游戏草稿拿 appId
node ~/.agents/skills/ai-minigame-publisher/scripts/publish.mjs create-taptap-draft ./my-game --dev-id <你的devId>

# 按需选择平台上传预览/草稿（不正式送审）
node ~/.agents/skills/ai-minigame-publisher/scripts/publish.mjs run ./my-game --platforms "bilibili-toy,taptap-play,douyin-xiaozhan" --execute

# 经人工确认后正式提审/上线
node ~/.agents/skills/ai-minigame-publisher/scripts/publish.mjs run ./my-game --platforms "bilibili-toy,taptap-play,douyin-xiaozhan" --execute --confirm-submit
```

---

## 环境要求与安全说明

- **环境要求**：仅需 **Node.js 18+**，无任何第三方 npm 依赖。
- **隐私与凭证安全**：
  - 本技能**不收集、不上传、不硬编码**任何账号密码、Cookie 或 API 密钥。
  - CLI 平台登录统一走各平台官方 OAuth / 扫码流程；API 平台（如 Roblox、Meta）仅从本地环境变量（`ROBLOX_API_KEY`、`META_APP_ID`、`META_APP_SECRET`）读取。
  - 打包器默认自动排除 `.env*`、`.git`、`node_modules`、`publish.config.json` 等敏感或临时文件，防止密钥被打进游戏包。
- **免责声明**：本工具仅编排各平台官方 CLI、公开 Open API 与本地标准打包，不绕过任何平台登录或审核机制；各平台名称与商标归对应厂商所有，上线规则与分成政策请以各平台官方最新公告为准。

## 社区交流（LINUX DO）

欢迎来自 **[LINUX DO](https://linux.do/t/topic/3433653)** 社区的佬友们体验、反馈与共建：

- 使用中遇到任意平台的 CLI 参数变更、打包报错或适配问题，欢迎在 [LINUX DO](https://linux.do/t/topic/3433653) 讨论帖回复或提交 [GitHub Issue](https://github.com/paipiange2/ai-minigame-publisher/issues)。
- 如果你手头有新的 AI 小游戏平台官方 CLI / 开放 API，欢迎直接提 PR 补充到 `resources/platforms.json` 与 `scripts/publish.mjs`。

## License

[MIT](./LICENSE)
