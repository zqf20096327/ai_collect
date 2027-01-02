# 拍片哥EasyGame — AI 小游戏多平台一键发布与可视化工作台（原 `ai-minigame-publisher`）

**简体中文** | [English](./README.en.md) | [在线预览 / 平台选择器](https://paipiange2.github.io/easygame/) | [更名与更新日志](./CHANGELOG.md) | [Linux.do](https://linux.do/t/topic/3433653)

**V3.3.0** · [素材与体检](.agents/skills/easygame/references/studio-v33.md) · [发布任务中心与环境自检](.agents/skills/easygame/references/studio-v32.md) · [六端适配、AI 修复与冻结发布](.agents/skills/easygame/references/adapt-v3.md) · [兼容性实测](docs/easygame-compatibility.md)。18 个发布入口与六端代码适配是不同能力。

进入第 3 步点「环境自检」，选择平台后先上传预览。任务中心显示实时进度、最近 30 次记录与仅重试失败平台的入口。小红书需扫码体验并确认当前包；程序不会自动重试回执不明或已有部分远端成果的任务。

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Node](https://img.shields.io/badge/Node.js-18%2B-blue.svg)](#环境要求与安全说明)
[![Online](https://img.shields.io/badge/Online-GitHub%20Pages-0ea5e9.svg)](https://paipiange2.github.io/easygame/)
[![Community: Linux.do](https://img.shields.io/badge/Community-Linux.do-orange.svg)](https://linux.do/t/topic/3433653)

> **📢 更名说明（最新官方版本为 `拍片哥EasyGame` / `easygame`）**：本项目自 **v2.2.0** 起由原名 `ai-minigame-publisher` 正式更名为 **`拍片哥EasyGame`（仓库与 Skill 名 `easygame`）**，全部历史 Release（v1.0.0 ～ v2.1.0）与提交记录均完整保留（详见 [CHANGELOG.md](./CHANGELOG.md)）。老用户之前安装的旧版可继续使用；重新运行一键安装脚本会自动升级为 `easygame`、清理旧 Skill 目录，并自动继承原 `~/.ai-minigame-publisher/` 里的 AI Key 与平台凭证。

装完这个 Skill，就能让你的 AI Agent（Antigravity、Claude Code、Codex、Cursor 等）**一键发布**或**按需勾选发布** AI 小游戏到 **18 个国内外主流平台**，并自带 **v3.3 本地可视化工作台（`publish.mjs studio`）**：打开即可秒逛 **36 个精选 OpenGame 热门模板**并动态拉取全部 **400+ OpenGame 模板目录**，**不配置大模型也能零代码改皮试玩 + 勾选/全选一键上架**；若配置了任意 OpenAI 兼容大模型，还支持一句话二创改玩法。

---

## 10 秒安装（直接发一句话给 AI Agent）

不想开终端？把下面这句话**直接复制发给你的 AI Agent**（Antigravity、Claude Code、Codex、Cursor 等），它会自动识别你的系统并装好：

```text
帮我安装 拍片哥EasyGame（GitHub 仓库：https://github.com/paipiange2/easygame ，在线主页：https://paipiange2.github.io/easygame/）里的 easygame Skill（按我当前系统运行仓库根目录的 install.ps1 或 install.sh），装完后直接帮我后台启动并打开 拍片哥EasyGame 可视化工作台（http://127.0.0.1:4173），让我立刻能在浏览器里选模板、扫码或填 Key 登录并一键发布。
```

### 或者在终端一行命令安装

#### Windows (PowerShell)
```powershell
irm https://raw.githubusercontent.com/paipiange2/easygame/main/install.ps1 | iex
```

#### macOS / Linux
```bash
curl -fsSL https://raw.githubusercontent.com/paipiange2/easygame/main/install.sh | bash
```

> 也可以先 `git clone https://github.com/paipiange2/easygame.git`，再直接运行仓库根目录的 `install.ps1` / `install.sh` 离线安装。
> 如果国内直连 GitHub 较慢，可先设置加速镜像前缀（例如 PowerShell：`$env:GITHUB_PROXY="https://ghfast.top/"`；macOS/Linux：`GITHUB_PROXY=https://ghfast.top/`），下载失败时也会自动回退 `git clone`。
> 脚本会自动安装到 `~/.agents/skills/easygame`（若本机装有 Claude Code，也会同步安装到 `~/.claude/skills/easygame`），若检测到旧版 `ai-minigame-publisher` 会自动清理迁移，并**默认自动在后台启动并打开 EasyGame 可视化工作台（`http://127.0.0.1:4173`）**；若不想自动弹出，可先设置 `NO_OPEN_STUDIO=1`。

---

## 看图 3 步上手（装完自动打开 `http://127.0.0.1:4173`，零代码点一点就上架）

选好游戏后，进入 **素材与体检**，可检查 18 个平台、编辑六语文案，生成五种配图、截图、MP4 和 GIF，下载素材包或确认应用。文案默认离线生成；图片和截图需 Chromium，视频和 GIF 还需 FFmpeg。

不用记任何命令，装完自动弹出浏览器工作台（也可双击仓库里的 `start-studio.bat` / `start-studio.command` 打开）：

### 第 1 步：直接挑一个免费游戏模板（内置 36 个爆款，点一下还能拉取全部 400+ 个）
看到喜欢的模板点 **「一键拉取并试玩」** 就自动下到本地；如果电脑里已经有做好的小游戏，也可以直接粘贴文件夹路径切换进去。

![第 1 步：直接选 OpenGame 免费模板](./docs/assets/studio-1-templates.png)

### 第 2 步：改个名字、1 秒转封面，右侧直接试玩（不配 AI 也能用！）
左边填游戏名字、一句话简介、选配色；如果模板带的是 `cover.webp`，点一下橙色按钮 **「一键把 cover.webp 转为 cover.png」** 就能兼容抖音/B 站/TapTap，改完右边马上试玩。

![第 2 步：零大模型改名字、转封面并实时试玩](./docs/assets/studio-2-customize.png)

### 第 3 步：勾选平台（可一键全选）、扫码或填 Key 登录、点一下就发布
- **抖音小站 / 抖音兴趣卡 / 小红书小工具 / B 站 Toy / TapTap**：点卡片上的 **「📱 扫码/授权登录」**，扫码亮绿灯就能一键直发；
- **Roblox / itch.io / Meta**：点 **「🔑 填 Key / 密钥」** 可视化填进去就行，不用敲环境变量；
- **YouTube / CrazyGames / 微信小游戏 / 233 乐园等网页平台**：自动打好标准合规 ZIP，点 **「打开官方后台」** 直接上传；
- 勾好想发的平台（或点 **「☑ 一键全选 (18)」**），先点蓝色 **「🚀 一键打包 + 上传预览」** 看效果，没问题再点绿色 **「✅ 确认并正式上架提交」**！

![第 3 步：选平台、扫码/填 Key 登录、一键点击发布](./docs/assets/studio-3-publish.png)

### 可选加分项：可视化配置 AI 助手（不配也能正常发，配了能一句话改游戏）
想把英文模板一键汉化、换画风或调难度？点顶部 **「AI 助手配置」**，挑一家熟悉的模型（DeepSeek / 硅基流动 / 通义千问 / 豆包 / OpenAI / OpenRouter / 本地免费 Ollama），或直接点 **「⚙️ 自定义 API」** 自由填写任意中转站/私有部署的 **Base URL、API Key、Model**（支持一键自动拉取模型列表与 **「🧪 一键测试连接」**）。所有 Key 只存在你电脑本地 `~/.easygame/`，绝不上传。

![可选：小白可视化 AI 助手配置与一键测通](./docs/assets/studio-4-ai-config.png)

<details>
<summary>点击查看离线一键发布台（launchpad.html）预览图</summary>

![AI 小游戏多平台一键发布台预览](./docs/assets/launchpad-preview.png)

</details>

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

## 支持的 18 个平台

| 档位 | 平台 | 自动化能力 |
| :--- | :--- | :--- |
| **Tier A：官方 CLI / API 自动直发（9 个）** | **抖音小站**、**抖音兴趣卡**、**Bilibili Toy**、**TapTap Maker**、**TapTap Play**、**小红书小工具**（官方 `redapp` CLI）、**Roblox Build**、**Meta Horizon**（原生 APK）、**itch.io**（官方 `butler` CLI / ZIP 回退） | 支持官方 CLI / Open Cloud API 自动校验、打包、预览上传/真机扫码与确认后提审 |
| **Tier B：自动打合规包 + 浏览器/一键台（6 个）** | **YouTube Playables Builder**、**Google Playground**、**CrazyGames**、**微信小游戏**、**Telegram Mini App**、**233 乐园** | 自动扫描外链、包体上限与 SDK 告警（`ytgame` / CrazyGames / Telegram），过滤脏文件打出标准 ZIP，配 `launchpad.html` 一键上传 |
| **Tier C：云端工作台交接包（3 个）** | **腾讯游点灵**、**网易星匣**、**Unity Spark** | 自动生成源码归档与导入清单（`HANDOFF_GUIDE.md`），通过 `launchpad.html` 直达工作台 |

233 乐园（`233-leyuan`）会生成 H5 ZIP 和发布核对清单。按清单将包体交给官方 233 CLI，完成兼容性复核、作品保存和按需提审。

内置 9 组一键预设（`--preset`）：`all`（全部 18 个）、`opengame-combo`（OpenGame 黄金 6 平台）、`cli-auto`（9 个官方直发）、`cn-h5`（国内 H5 8 个）、`global`（海外出海 8 个）、`indie-web`（独立 Web 出海 5 个）、`traffic-viral`（强裂变流量）、`monetize-ads`（广告变现）、`story-narrative`（剧情互动）。

---

## 配合 OpenGame 使用（3 分钟造 3D/H5 游戏 + 一键多端发布）

如果你用开源项目 **[OpenGame](https://github.com/nexu-io/opengame)**（`nexu-io/opengame`）造游或改皮，可以直接无缝衔接本技能形成 **“上游造游 → 下游一键多端发布”** 闭环：

1. **自动识别 OpenGame 工程**：`inspect` 自动识别 `DESIGN.md`、`game.json`、`cover.webp`、`sdk.js` 等 OpenGame 结构，自动提取标题与简介，并在发现 `cover.webp` 时提醒转为 PNG/JPG（供抖音小站 / TapTap / Bilibili / 小红书封面使用）。
2. **专属黄金分发预设 `--preset opengame-combo`**：一键同时覆盖 **Bilibili Toy、TapTap Play、抖音小站、YouTube Playables、itch.io、CrazyGames** 6 大高流量变现平台。
3. **一句话直跑**：
   ```bash
   # 体检 OpenGame 导出的游戏目录
   node ~/.agents/skills/easygame/scripts/publish.mjs inspect ./my-opengame-project

   # 一键打包 + 上传预览/草稿 + 打开可视化 Launchpad（绝不静默送审）
   node ~/.agents/skills/easygame/scripts/publish.mjs run ./my-opengame-project --preset opengame-combo --execute --open
   ```

完整 5 步实战手册见：[OpenGame 端到端集成指南](./.agents/skills/easygame/references/opengame-integration.md)。

---

## 命令行直接使用（可选）

除了让 AI Agent 调用，你也可以直接运行内置的零依赖 Node.js 编排器（先拿仓库自带的示例小游戏 `examples/demo-h5` 试跑）：

```bash
# 启动本地可视化工作台（逛 400+ OpenGame 模板、零模型改皮/可选 AI 二创、全选一键上架）
node ~/.agents/skills/easygame/scripts/publish.mjs studio --workspace ./my-games

# 查看全部 18 个平台与 9 组预设
node ~/.agents/skills/easygame/scripts/publish.mjs list

# 检查本机官方 CLI、环境变量以及真实账号登录态（加 --auth）
node ~/.agents/skills/easygame/scripts/publish.mjs doctor --auth

# 一键补装缺失的官方 CLI（先预览，加 --yes 执行）
node ~/.agents/skills/easygame/scripts/publish.mjs setup --preset cli-auto --yes

# 一键拉起未登录平台的官方授权（已登录的会自动跳过）
node ~/.agents/skills/easygame/scripts/publish.mjs login --preset cli-auto

# 扫描包含多个小游戏的父目录，自动发现全部可发布子工程
node ~/.agents/skills/easygame/scripts/publish.mjs scan ./my-games-folder

# 用自带示例小游戏试跑全平台打包，并打开一键发布台
node ~/.agents/skills/easygame/scripts/publish.mjs pack ./examples/demo-h5 --preset all --open

# 查看跨平台发布台账与实时登录状态
node ~/.agents/skills/easygame/scripts/publish.mjs status ./dist-publish --live

# TapTap 首次发布时一键干跑 / 创建新游戏草稿拿 appId
node ~/.agents/skills/easygame/scripts/publish.mjs create-taptap-draft ./my-game --dev-id <你的devId>

# 按需选择平台上传预览/草稿（不正式送审，小红书会生成手机扫码预览二维码）
node ~/.agents/skills/easygame/scripts/publish.mjs run ./my-game --platforms "bilibili-toy,taptap-play,douyin-xiaozhan,xiaohongshu-widget" --execute

# 经人工确认后正式提审/上线（含小红书时须完成真机扫码预览确认并加 --xhs-preview-confirmed）
node ~/.agents/skills/easygame/scripts/publish.mjs run ./my-game --platforms "bilibili-toy,taptap-play,douyin-xiaozhan,xiaohongshu-widget" --execute --confirm-submit --xhs-preview-confirmed

# 小红书小工具专属管理：CSP 审计打包 / 查列表与审核状态 / 局部改名改简介 / 本地模拟器调试
node ~/.agents/skills/easygame/scripts/publish.mjs xhs audit ./my-game
node ~/.agents/skills/easygame/scripts/publish.mjs xhs list
node ~/.agents/skills/easygame/scripts/publish.mjs xhs status --app-id <appId> --history
node ~/.agents/skills/easygame/scripts/publish.mjs xhs dev ./my-game
```

要体验「改一次玩法，构建四个平台包」，在仓库根目录运行：

```bash
node .agents/skills/easygame/scripts/publish.mjs studio --workspace ./examples
```

在 Studio 选中「极速点星」示例，把「每局时长」从 15 改成 23，再点「构建四个平台适配包」。按钮会先保存改动，再为 itch.io、TapTap Play、Bilibili Toy 和 YouTube Playables 生成独立 ZIP，放在 `examples/demo-h5/dist-publish/` 下。可解压 ZIP 后打开根目录的 `index.html` 试玩；各平台的 `manifest.json` 记录时长和同一份源码的摘要。构建本身不需要账号或上传工具。

YouTube 包在游戏代码之前加载[官方 SDK](https://developers.google.com/youtube/gaming/playables/reference/getting_started)，首帧绘制完成且可以操作时依次调用 `firstFrameReady()` 和 `gameReady()`。SDK 加载失败时仍可在本地试玩；提交前请用 [Playables SDK Test Suite](https://developers.google.com/youtube/gaming/playables/test_suite) 验证实际平台集成。

---

## 环境要求与安全说明

- **环境要求**：仅需 **Node.js 18+**，无任何第三方 npm 依赖。
- **隐私与凭证安全**：
  - 本技能**不收集、不上传、不硬编码**任何账号密码、Cookie 或 API 密钥。
  - CLI 平台登录统一走各平台官方 OAuth / 扫码流程；API 平台（如 Roblox、Meta）仅从本地环境变量（`ROBLOX_API_KEY`、`META_APP_ID`、`META_APP_SECRET`）读取。
  - 打包器默认自动排除 `.env*`、`.git`、`node_modules`、`publish.config.json` 等敏感或临时文件，防止密钥被打进游戏包。
- **免责声明**：本工具仅编排各平台官方 CLI、公开 Open API 与本地标准打包，不绕过任何平台登录或审核机制；各平台名称与商标归对应厂商所有，上线规则与分成政策请以各平台官方最新公告为准。

## 技术栈与开源致谢

本项目坚持 **零第三方 npm 运行时依赖**，仅组合成熟开源项目、Web 原生标准与各平台官方工具链：

| 类别 | 项目 / 技术 | 开源协议 / 来源 | 在本项目中的作用 |
| :--- | :--- | :--- | :--- |
| **开源游戏模板生态** | **[nexu-io/opengame](https://github.com/nexu-io/opengame)** | Apache-2.0 | 提供 400+ 开源 H5 / 3D 小游戏模板生态；本工作台内置 36 个精选索引，按需拉取单个模板并自动识别 `DESIGN.md` / `game.json` / `cover.webp` |
| **核心运行时与测试** | **[Node.js 18+](https://nodejs.org/)**（内置 `http`/`https`/`zlib`/`crypto`/`node:test`） | MIT | 零第三方 npm 依赖实现多平台编排器、标准 PKZIP 打包器、SHA-256 校验、本地可视化工作台服务端与自动化测试 |
| **前端与图片转换** | **原生 HTML5 / CSS3 / Vanilla JS / Canvas API** | W3C 标准 | 离线可用的可视化工作台（`studio-ui.html`）、发布台（`launchpad.html`）与在线体检页；利用浏览器 `<canvas>` 零依赖将 `cover.webp` 无损转为 `cover.png` |
| **按需模板拉取** | **[Git](https://git-scm.com/)（`sparse-checkout`）+ GitHub REST API** | GPL-2.0 / GitHub API | 仅稀疏拉取选中的单个 OpenGame 模板目录（无需克隆整个 ~1.9 GB 仓库），无 Git 时自动回退 API 下载 |
| **可选 AI 接口生态** | **OpenAI Chat Completions 兼容协议 / [Ollama](https://github.com/ollama/ollama)** | 开放协议 / MIT | 可选对接 DeepSeek、硅基流动、通义千问、火山豆包、OpenAI、OpenRouter、本地免费 Ollama 及任意自定义中转接口 |
| **官方平台工具链** | **[itch.io butler](https://github.com/itchio/butler)**、**`@taptap/cli`（TapTap CLI，含官方 Agent Skills）**、**`toy`**、**`douyin-interact-bridge-cli`**、**`@open-dy/interest-card-cli`**、**`redskillhub-upload` (`redapp`)**、**Roblox Open Cloud API**、**`ovr-platform-util`** | MIT / 各平台官方发布 | 按需由用户从官方源安装调用，不内嵌任何第三方闭源二进制文件 |
| **CI / 在线站 / 图表** | **GitHub Actions**、**GitHub Pages**、**[Star History](https://github.com/star-history/star-history)** | GitHub / MIT | Ubuntu + Windows 双系统 CI、自动打 Release ZIP、静态交互站与 Star 趋势图 |

> 特别感谢 **[OpenGame (`nexu-io/opengame`)](https://github.com/nexu-io/opengame)** 社区贡献的丰富开源小游戏模板（遵循 Apache-2.0 协议）；用户基于模板二次创作与上架时，请遵守对应模板协议及各发行平台规范。

## 社区交流（LINUX DO）

欢迎来自 **[LINUX DO](https://linux.do/t/topic/3433653)** 社区的佬友们体验、反馈与共建：

- 使用中遇到任意平台的 CLI 参数变更、打包报错或适配问题，欢迎在 [LINUX DO](https://linux.do/t/topic/3433653) 讨论帖回复或提交 [GitHub Issue](https://github.com/paipiange2/easygame/issues)。
- 如果你手头有新的 AI 小游戏平台官方 CLI / 开放 API，欢迎直接提 PR 补充到 `resources/platforms.json` 与 `scripts/publish.mjs`。

## Star History

<a href="https://www.star-history.com/#paipiange2/easygame&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=paipiange2/easygame&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=paipiange2/easygame&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=paipiange2/easygame&type=Date" />
 </picture>
</a>

## Contributors

感谢所有为本项目提供代码的朋友：

<!-- readme: contributors,KaiyuanGONG -start -->
<table>
	<tbody>
		<tr>
            <td align="center">
                <a href="https://github.com/paipiange2">
                    <img src="https://avatars.githubusercontent.com/u/332392693?v=4" width="80;" alt="paipiange2"/>
                    <br />
                    <sub><b>拍片哥 / 拍片哥AI</b></sub>
                </a>
            </td>
            <td align="center">
                <a href="https://github.com/LinYjie">
                    <img src="https://avatars.githubusercontent.com/u/88996819?v=4" width="80;" alt="LinYjie"/>
                    <br />
                    <sub><b>YuY</b></sub>
                </a>
            </td>
            <td align="center">
                <a href="https://github.com/lai-bluejay">
                    <img src="https://avatars.githubusercontent.com/u/11958187?v=4" width="80;" alt="lai-bluejay"/>
                    <br />
                    <sub><b>laihongchang</b></sub>
                </a>
            </td>
            <td align="center">
                <a href="https://github.com/shengyongkang-dot">
                    <img src="https://avatars.githubusercontent.com/u/274431206?v=4" width="80;" alt="shengyongkang-dot"/>
                    <br />
                    <sub><b>shengyongkang</b></sub>
                </a>
            </td>
            <td align="center">
                <a href="https://github.com/kaiyuangong">
                    <img src="https://avatars.githubusercontent.com/u/41500569?v=4" width="80;" alt="kaiyuangong"/>
                    <br />
                    <sub><b>Kaiyuan GONG</b></sub>
                </a>
            </td>
		</tr>
	<tbody>
</table>
<!-- readme: contributors,KaiyuanGONG -end -->

## License

[MIT](./LICENSE)
