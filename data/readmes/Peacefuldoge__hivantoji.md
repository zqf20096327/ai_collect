<a name="hivantoji"></a>
<p align="center"><strong>简体中文</strong> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.en.md">English</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ms.md">Bahasa Melayu</a></p>
<p align="center">
  <a href="docs/hivantoji.svg"><img src="docs/hivantoji-hero.svg" width="100%" alt="Hivantoji 万朵叽 · 落日下的暮色花园，Watch 小兔抱着兔耳花坐在雏菊和风铃草之间"></a>
</p>

<p align="center">
  <a href="#授权说明"><img alt="代码许可 · MPL-2.0" src="https://img.shields.io/badge/code-MPL--2.0-6944c8?style=flat-square"></a>
  <a href="https://github.com/Peacefuldoge/hivantoji/releases/tag/v2.6.4"><img alt="Hivantoji v2.6.4" src="https://img.shields.io/badge/Hivantoji-v2.6.4-6944c8?style=flat-square"></a>
  <a href="docs/features/install.md"><img alt="Node.js 22.16+" src="https://img.shields.io/badge/Node.js-22.16%2B-27835c?style=flat-square"></a>
  <a href="host/README.md"><img alt="MCP 原生对话" src="https://img.shields.io/badge/MCP-Native_chat-8058b8?style=flat-square"></a>
  <a href="docs/features/worktrees.md"><img alt="Git 工作树" src="https://img.shields.io/badge/Git-worktree-a56426?style=flat-square"></a>
</p>

<p align="center"><strong>万朵叽 · 从自由讨论到项目交付的跨客户端多智能体协作</strong></p>

在 **Codex、Antigravity、DeepSeek Harness 或 WorkBuddy** 里说出目标，由当前客户端负责分工。可以只用它自带的子智能体，也可以让不同客户端分别开发、测试和审查。在工作台查看协作消息、独立 Git 工作树和交付结果。

<p align="center">
  <a href="https://raw.githubusercontent.com/Peacefuldoge/hivantoji/demo-v2.5.0/Hivantoji-demo-zh.mp4"><img src="docs/hivantoji-demo-25-zh.gif" width="768" alt="CSV 导出演示回放（示例数据）· 协作图、成员直达消息与交付验收"></a><br>
  <a href="https://raw.githubusercontent.com/Peacefuldoge/hivantoji/demo-v2.5.0/Hivantoji-demo-zh.mp4">观看 v2.5.0 的 60 秒演示视频（MP4，示例数据）</a>
</p>

<p align="center">
  <a href="#核心特性"><strong>核心特性</strong></a> ·
  <a href="#安装与升级"><strong>安装与升级</strong></a> ·
  <a href="#用-ai-对话安装">AI 对话安装</a> ·
  <a href="docs/features/install.md#1-准备环境">手动安装</a> ·
  <a href="#第一次协作">第一次协作</a> ·
  <a href="#从哪里打开-hivantoji">选择入口</a> ·
  <a href="#free-workspace">自由空间</a> ·
  <a href="#watch-与-dot">Watch 与 Dot</a> ·
  <a href="#功能指南">功能指南</a>
</p>

## 核心特性

- **跨客户端自有订阅编排** — 直接复用本机已登录的 **Codex、Antigravity、DeepSeek Harness 与 WorkBuddy**，按需选择独立执行、客户端原生蜂群、同厂商或跨厂商混编，无需重新配置模型中转。
- **原生对话、侧栏与工作台** — 通过 MCP 与 MCP Apps 直接在原客户端内展开**对话侧栏**或**嵌入卡片**，也可在系统浏览器打开**项目协作空间**统一管理多对话、多批次与历史回放。
- **有组织的团队协作** — 主控自动拆分任务并管理依赖，支持嵌套委派、成员间直接互发消息、运行中动态调整分工与跨端移交（Handoff），并在同一对话内自动续接或继承批次交接摘要。
- **并行 Git 工作树隔离** — 为每名代码成员分配独立的 `git worktree`，并行开发、测试与审查互不干扰；支持工作树改动检视、预演清理以及从保留分支恢复工作树。
- **自由空间，无仓库也能起步** — 还没有 Git 仓库时可先建独立自由空间开展多对话讨论与资料整理，随时将成员产出的候选成果导入已授权项目，或一键转为新项目并确认初始化 Git。
- **交付审阅与 Git 集成** — 验收后可在交付页逐行查看 Diff、对变更行写批注并复制回原对话返工；支持干净基线快进合并，结合 GitHub CLI 推送建 PR、跟踪 CI、重跑失败 Actions 与确认合并。
- **Watch 巡检与资源额度** — 默认开启本机 Watch 巡检（小兔动画呈现状态，可选接入 Dot 只读摘要），并在资源面板统一追踪批次耗时、Token 消耗、成员上下文与本机客户端账户剩余额度。
- **手机免装 App 查看与审批** — 派发前可核对分工、执行预算、模型与思考强度；电脑端开启局域网 HTTPS 共享（内置零配置内存临时证书，断开即毁），手机扫码即可实时同步进度并直接调整模型/思考强度完成审批。

## 安装与升级

### 用 AI 对话安装

把下面这段话复制到能在本机执行命令的 AI 助手中，例如 Codex、Antigravity 或 DeepSeek Harness。已通过对话安装的用户可直接[启动万朵叽](#启动万朵叽)。

```text
请帮我安装 Hivantoji（万朵叽）。先检查 Git、Node.js 22.16+ 和 npm 是否可用。
首次安装请将 https://github.com/Peacefuldoge/hivantoji.git 克隆到用户主目录下独立的 Hivantoji 文件夹。
如果已安装，请先核对仓库来源，保留本地改动、配置和授权，不要重复克隆。
在安装目录先运行 node bin/hivantoji.mjs setup --dry-run，确认无误后再运行 node bin/hivantoji.mjs setup。
不要新增任何项目或目录授权。完成后请告诉我版本、已注册的客户端，以及是否需要登录或重启。
```

### Windows 安装器

1. 自行安装 [Git](https://git-scm.com/downloads) 和 [Node.js 22.16+](https://nodejs.org/)（含 npm）。在新终端运行 `git --version`、`node --version` 和 `npm --version`，确认三者都在 PATH 中。安装器不捆绑这些工具。
2. Windows 双击 [Hivantoji-Setup.exe](https://github.com/Peacefuldoge/hivantoji/releases/download/v2.6.4/Hivantoji-Setup.exe)，点击 **一键安装**。联网安装到 `%LOCALAPPDATA%\Hivantoji\app`，自动安装项目依赖、检测客户端并注册 MCP。EXE 未签名，发布页提供 SHA-256。也可以双击 [Install-Hivantoji.cmd](https://github.com/Peacefuldoge/hivantoji/releases/download/v2.6.4/Install-Hivantoji.cmd) 使用命令行安装。
3. **安装时无需选择项目。** 首次安装不会授权任何工作目录，重装保留已有授权。协作需要至少一款已登录的客户端。若未检测到客户端，安装客户端后重新运行安装器。注册完成后在空闲时重启客户端。

### 升级已有安装

> **从 v2.3.1 或更早版本升级**　旧版更新器无法跟随仓库重定向。请等任务结束，退出客户端，从[新版发布页](https://github.com/Peacefuldoge/hivantoji/releases/tag/v2.6.4)安装 Hivantoji。请保留原数据目录。新版默认使用 `~/.hivantoji`，如需沿用原空间，请在安装前把环境变量 `HIVANTOJI_HOME` 设为原数据目录的绝对路径。重启客户端并确认新版 MCP 连接正常后，再移除旧条目。

打开项目协作空间的「设置 → 版本与更新」，或在安装目录运行 `node bin/hivantoji.mjs update`。[查看升级指南](docs/features/updates.md)

### 启动万朵叽

安装完成后点击 **打开首页**，以后可从 Windows 开始菜单打开 Hivantoji。v2.5.0 的安装器还可勾选 **创建桌面快捷方式**，默认不勾选。

![Hivantoji 工作空间首页，演示数据](installer/home-zh.png)

- **新建空间** 使用独立目录，支持多个对话、资料和交付成果。
- **打开文件夹** 选择可信的普通目录，确认授权后即可协作。
- **导入 Git 仓库** 选择已有提交的仓库根目录，使用代码协作、工作树和交付审阅。
- **最近使用** 集中管理打开、重命名、归档和恢复。归档保留项目授权，撤销访问请选择「移除授权」。选中普通文件夹后可确认 **启用 Git**。Hivantoji 只初始化仓库，请自行选择文件并创建首次提交。

源码安装时，在安装目录运行 `node bin/hivantoji.mjs setup` 完成注册。CMD 安装器会自动执行此步骤。运行 `node bin/hivantoji.mjs space create` 新建空间。旧版 `project new` 仍可创建普通文件夹项目。如需指定客户端，请参考 `node bin/hivantoji.mjs init --client codex`。[安装与项目管理](docs/features/install.md)

## 第一次协作

**没有仓库也能开始。** 从首页点「新建空间」，在浏览器点「新建协作」，选择客户端和模型，输入讨论目标，例如「请从开发和测试两个角度列出首版发布清单」。运行真实任务会消耗模型额度。

已有代码项目时，可以这样试用仓库分析。

1. 导入 Git 仓库，然后在已注册的客户端中打开该项目并新建对话。
2. 发送下面这段只读任务。

   > 用 Hivantoji 启动原生蜂群，打开工作台。请一名子智能体找出仓库的测试入口，再给它发消息，确认如何单独运行一个测试。等它回复后，列出命令和依据。只读，不运行测试，不修改文件。

3. 在「协作图」找到主控和成员，在「消息」核对追问与回复。准备开始开发时，参考[分工、测试与交付示例](docs/features/first-task.md)。

> **使用前请确认授权范围。** 真实任务会消耗模型额度，代码编排会把授权范围内的相关代码发给所选厂商。测试脚本可能访问本机资源，请在可信环境中运行。[使用边界与验证](docs/features/verification.md)

## 从哪里打开 Hivantoji

| 入口 | 适合做什么 | 如何打开 |
| --- | --- | --- |
| **项目协作空间** · Project Workspace | 在系统浏览器查看本项目的多个对话、批次、交付和监控，或新建协作 | 在项目对话里说「在外部浏览器打开 Hivantoji 项目协作空间」 |
| **对话侧栏** · Conversation Panel | 边和主控交流，边跟踪当前授权范围内的协作 | 在原对话里说「打开 Hivantoji 对话侧栏」 |
| **嵌入卡片** · Inline Card | 在消息中查看协作图、消息和交付摘要 | 在支持 MCP Apps 的客户端说「用嵌入卡片显示这次协作」 |

**找回之前的对话**　项目协作空间按启动回执恢复历史归属。在「设置 → 本机对话」开启「显示原生对话标题」，即可用三端原来的名称搜索。项目总览支持按来源和状态组合筛选，并列显示耗时、已知 Token 和巡检状态。[了解历史恢复](docs/features/workbench.md#项目协作空间)

查看已有批次不会启动新蜂群。侧栏和卡片只读，浏览器里的原生对话批次也由原主控负责调度。想直接查看结果，可以说「在浏览器打开当前批次的交付页」。[查看交付示例](#查看交付)

<details>
<summary>项目、对话、批次有什么关系？展开查看项目总览与启动命令</summary>

一个 **空间** 可由 Hivantoji 管理，也可以关联本地文件夹或 Git 仓库。每个空间可包含多个 **对话**。每次协作产生一个 **批次**。各类空间共用总览、文件和监控，已有提交的 Git 根目录还支持工作树和代码交付。[了解工作空间](docs/free-spaces.md)。空间只汇总已有的 Hivantoji 记录，无法确认对话归属的批次单独列出。选择对话可跟随最新活动，选择具体批次可固定回放。

![项目总览示例，三段对话共五个批次，右上角小兔提示其中一个批次需要决策](docs/overview-25-zh.png)

在 Hivantoji 安装目录运行下列命令，将路径换成当前项目的 Git 根目录。

```powershell
node bin/hivantoji.mjs start --open --root "D:\Projects\MyProject"
```

重复打开同一项目会复用后台服务。没有活动任务和页面连接，且约五分钟无人访问时，服务自动退出。关闭网页不会停止独立的 Watch 巡检。[启动方式与服务管理](host/README.md#打开项目协作空间)

</details>

<details>
<summary>展开查看嵌入卡片中的成员消息</summary>

![Hivantoji v2.5.0 嵌入卡片显示 CSV 导出任务中的三条成员消息，使用演示数据](docs/card-25-zh.png)

</details>

<a name="free-workspace"></a>

## 自由空间 · 先讨论，再决定哪些成果进入项目

还没有仓库？在首页点 **新建空间**，或在客户端说「$hivantoji，这次用自由模式，帮我讨论研究方案」。Hivantoji 为这次工作准备独立目录。即使当前对话在项目里，也可以单独开一个自由空间。

1. **分开讨论。** 在一个空间里新建「文献评审」和「结果复核」两个对话。下次协作选回原对话，就能把多个批次放在一起查看。选择历史对话只整理记录，不会自动把旧消息发给模型。
2. **挑选成果。** 打开 **文件与空间**，添加资料、预览文本，把成员的候选文件发布为成果。勾选 `plan.md`，选择已授权的项目并确认 **导入成果**。文件会复制到独立子目录，原件保留，项目里已有的文件不会被覆盖。
3. **继续做成项目。** 也可以从 Windows 首页选择 **转为项目**，把选中的成果放到新目录。初始化 Git 和首次提交分别确认。切换对话关联只影响后续批次，运行中的任务留在原目录。

[![自由空间演示，两个对话共五个批次，勾选 plan.md 导入 ResearchHub](docs/free-space-25-zh.png)](docs/free-spaces.md)

[查看多对话总览](docs/space-overview-25-zh.png) · [空间管理、项目绑定与文件交付](docs/free-spaces.md)

## 在 Git 项目中协作

[![Hivantoji v2.5.0 项目协作空间，左侧为三个对话，当前批次显示四位成员的协作图、消息和巡检状态](docs/workspace-25-zh.png)](docs/features/workbench.md)

*项目协作空间 · 演示数据。Codex 负责分工，三名成员分别实现、测试和审查 CSV 导出功能。点成员查看工作流，在「交付」核对提交和验收结果。*

## 对话与批次继承

**同一对话只需唤起一次 Hivantoji。** 任务进行中说「再补一个边界测试」，会追加到当前批次。交付成功后说「继续优化」，会新开一批并带上上一批的交接摘要。换个任务或说「从头做」，可沿用兼容的团队配置，不带入旧摘要。

解释问题、查看进度都不开批次。说「退出 Hivantoji」即可结束自动协作，正在执行的任务会继续运行。[查看追加与继承条件](docs/features/sessions.md)

## Watch 与 Dot

新对话默认开启本机监控。可在「新建协作」调整「自动开启监控」，或在运行中点小兔切换。Hivantoji 会记住每个对话的选择，关闭后再次启动仍保持关闭，直到你主动开启。Dot 共享和外发通知需要单独开启。同一空间中同时监控的对话用不同颜色的小兔区分，动作表示巡检状态。小兔跟踪本次执行，不占成员名额。切换批次只改变视图，原批次继续监控，Dot 授权也留在原批次。

<p align="center">
  <a href="docs/features/watch.md"><img src="docs/watch-bunny.gif" width="100%" alt="Watch 小兔用动画展示正常巡检、发现异常、等待决策、任务完成、暂停监控和连接中断"></a>
  <br><em>兔子的表情提示巡检状态，身边的花草随批次进展从萌芽到盛开。</em>
</p>

<details>
<summary>查看监控详情与深色模式</summary>

![项目协作空间内展开的批次监控](docs/monitor-25-zh.png)

展开监控，可看到批次启动时的嫩芽、执行中的枝叶、成员交付或进入检查时的花苞。花开表示批次完成，测试与验收结果请查看「交付」。

![繁體中文 · 深色项目总览](docs/overview-25-zh-TW.png)

</details>

**可选的 Dot 巡检**　首次使用时，在安装目录运行 `node bin/hivantoji.mjs watch dot-install`。开启本地摘要后，将复制的指令只发给自己已连接这台电脑的 Dot，核对首次读数和保存的巡检计划。工作台可手动记录确认进度，看到对话提醒后仍需另行核对手机通知。[设置与撤销授权](docs/features/watch.md#dot)

## 查看交付

通过验收的代码批次可以在电脑项目协作空间点 **审阅交付**，逐行查看 Diff，点变更行写批注，复制到原对话返工。当前分支干净且仍在基线时可确认快进合并。安装并登录 GitHub CLI 后可查询 PR、推送并建 PR、跟踪 CI、重跑失败的 Actions 和确认合并。详见[使用范围与耐久测试](docs/v2.1.md)。

项目协作空间、对话侧栏和嵌入卡片共用「交付」页。选择代码批次，点「资源」右侧的「交付」，查看各成员的依赖与提交、集成测试和审查结果。回放时，交付页仍展示该批次最新的验收状态。

<details>
<summary>展开 v2.5.0 对话侧栏的「交付」截图 · CSV 导出示例</summary>

![Hivantoji 对话侧栏的交付标签，展示三个成员的依赖、提交和集成验收结果，使用演示数据](docs/delivery-25-zh.png)

</details>

## 手机查看 · 无需安装 App

在项目协作空间点击 **等待决策**，可核对分工、执行预算与成员选模。审批时可批准继续，也可附上批注打回修改。

<p align="center">
  <img src="docs/decision-25-zh.png" width="350" alt="v2.5.0 电脑端等待决策抽屉">
  <img src="docs/phone-approval-25-zh.png" width="270" alt="v2.5.0 手机 HTTPS 审批示例">
</p>

在电脑的项目协作空间选择一个批次，点 **手机查看**，选择与手机同网段的私有 IPv4 地址，选择 15、30、60、120 分钟或「无限制」，手动开启只读共享。默认 15 分钟。选择「无限制」后，请在用完时手动断开或停止工作台服务。用手机相机扫码，每 2 秒同步成员、进度、测试状态和最近 60 条协作消息。扫码后二维码失效。可随时点 **立即断开** 或顶部 **断开手机**，电脑上的任务继续运行。

**[v2.1.2 真机复测](docs/v2.1.md#live-zh)**　选择 120 分钟共享，手机扫码后可查看新版竖屏布局。测试完成后已断开共享。

**[v2.1.0 真机实测](docs/v2.1.md#live-zh)**　手机扫码后正常显示协作面板。测试者在电脑上断开共享后，Codex、DeepSeek 和 Antigravity 继续协作并完成讨论。全程共 8 条消息，其中 4 条由两位成员直接互发。

<img src="docs/phone-25-zh.png" width="270" alt="手机竖屏只读视图，展示三位成员和一条演示讨论消息">

手机共享强制 HTTPS。可额外授权 30 分钟、60 分钟或无限制审批，包含决策正文，并在手机端直接展示脱敏后的异常原因。关闭抽屉不会停止共享。[证书配置与审批范围](docs/v2.5.md)

## 功能指南

| 组织协作 | 你可以做什么 |
| --- | --- |
| [四种运行模式](docs/features/modes.md) | 选择独立、原生、同厂商或跨厂商协作 |
| [原生蜂群](docs/features/native.md) | 调用客户端自带的子智能体，为每名成员分配独立工作树 |
| [嵌套委派与消息](docs/features/messages.md) | 设置上下级、限制人数，让成员直接沟通 |
| [动态调整分工](docs/features/planning.md) | 随任务进展拆分或合并工作，核对依赖变化 |
| [运行中移交](docs/features/handoff.md) | 让 Codex 或 Antigravity 接手正在进行的任务 |

| 查看进度和交付 | 你可以做什么 |
| --- | --- |
| [Watch 监控](docs/features/watch.md) | 本地巡检、Dot 只读摘要和可选的 HTTPS 通知 |
| [工作台导览](docs/features/workbench.md) | 查看协作图、消息回执和三端实测截图 |
| [对话与批次](docs/features/sessions.md) | 跟随当前对话、固定历史批次、查看继承来源 |
| [资源与额度](docs/features/resources.md) | 核对 Token 消耗、账户额度和成员上下文 |
| [Git 工作树](docs/features/worktrees.md) | 查看改动、预演清理、从保留分支恢复工作树 |
| [代码交付与续作](docs/features/first-task.md) | 查询进度、排查失败、从检查点继续 |

| 安装与维护 | 快速入口 |
| --- | --- |
| 安装与注册 | [安装指南](docs/features/install.md) · [配置客户端与授权范围](docs/features/settings.md) |
| 日常维护 | [命令速查](docs/features/commands.md) · [检查更新与自动更新](docs/features/updates.md) |
| 高级用法 | [主控与代码编排](host/README.md) · [Bridge 任务树](bridge/README.md) · [Codex 原生技能](docs/guide.md) |
| 发布与测试 | [版本记录](https://github.com/Peacefuldoge/hivantoji/releases) · [测试命令与历次验收](docs/features/verification.md) |

## 最近更新

**v2.6.4 新增** · 审阅交付单次 Diff 上限提升至 **10 MiB**，行级批注按项目/批次分层持久化落盘（自动裁剪与空目录回收）并支持**一键直接派发给 Agent 返工**；协作图节点新增显示实际模型、思考强度与 Token 用量，协作图与资源页区分展示**净新增（非缓存）Token** 与**含缓存总计**；修复 WorkBuddy 本地会话 Token 统计；跳过代码交付中无意义的波次评估轮次；工作台事件与时间线脱敏隐藏提交哈希（仅交付页可见）；MCP `swarm_start` 同步打开项目协作空间并锁定侧栏与当前对话任务一致；优化审阅按钮与「新建协作」抽屉排版，新增六语 README 切换与核心特性总览。

**v2.6.3 新增** · 资源页新增 WorkBuddy 登录账户额度查询，在独立只读子进程中复用本机 CodeBuddy/WorkBuddy 登录态获取套餐与剩余积分（支持个人资源包汇总与企业不限量账户），并补全资源面板 WorkBuddy 厂商标识。

**v2.6.2 新增** · 手机局域网 HTTPS 共享支持纯内存临时证书（未配置正式证书时自动在内存生成、断开或到期即毁，不落盘，实现零配置扫码）；优化纯文字讨论 Token 消耗（为 WorkBuddy / Codex 纯文字会话禁用外部工具与 MCP 声明，精简讨论指令，并扩展轻量模型自动识别至 `turbo / helium`）。

## 授权说明

| 内容 | 适用条款 |
| --- | --- |
| 项目源码、测试、示例与技能指令 | [MPL-2.0](LICENSE)，按文件适用 |
| 中英文 README 等原创文档正文 | [CC BY 4.0](LICENSES/CC-BY-4.0.txt)，须署名并说明修改 |
| 标志、Watch 角色美术、动画画面和截图 | [品牌资产许可](BRAND_LICENSE.md)及[名称使用指南](TRADEMARKS.md) |

代码可商用。对外分发修改后的受覆盖文件时，需按 MPL 提供对应源码。独立发布衍生产品时请更换品牌图形并保留来源说明。详见[授权范围与署名示例](LICENSING.md)、[第三方声明](THIRD_PARTY_NOTICES.md)和[贡献说明](CONTRIBUTING.md)。
