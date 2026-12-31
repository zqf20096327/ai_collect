<div align="center">

# DeepSleep（深度睡眠）

**从零手搓的轻量级本地 AI Agent 工作台与开源参考框架**

*把繁琐的长耗时开发、调试、远端运维与复测交给 DeepSleep 无人值守托管，让坐在屏幕前的人放心去深度睡眠。*

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](./LICENSE)
[![Platform: Windows x64](https://img.shields.io/badge/Platform-Windows%20x64-0078D6.svg)](#install)
[![Policy: NO CLAUDE](https://img.shields.io/badge/Product%20Policy-NO%20CLAUDE-critical.svg)](#provider-policy)

[简体中文](./README.md) · [English](./README_EN.md) · [更新日志](./CHANGELOG.md) · [安全政策](./SECURITY.md) · [素材授权](./ASSETS-LICENSE.md)

</div>

---

<a id="provider-policy"></a>

> ### ⚠️ NO CLAUDE（官方发行版产品政策）
>
> **DeepSleep 官方发行版的使用政策禁用 Anthropic（A 社）官方模型服务和 Claude 系列模型（包括由第三方转发的 Claude）。**  
> **保留本机 Claude Code CLI 兼容入口**，供用户连接非 Anthropic 服务上的非 Claude 模型。实际请求去向由你的 CLI 和网关配置决定，DeepSleep 无法独立核实第三方网关背后的模型。
>
> 使用该 CLI 前，请在环境变量或用户 `~/.claude/settings.json` 的 `env` 中设置第三方 `ANTHROPIC_BASE_URL`，并关闭 Bedrock、Vertex 和 Foundry 托管开关。工作台会核对可见的服务地址与模型配置。
>
> 这是官方发行版的产品政策。源代码使用 [Apache-2.0](LICENSE)。3.6.7 检查应用可见的官方 API 主机和 Claude 模型名。本项目不捆绑外部 CLI。

---

## 一、缘起：最早只是我本地用于创作的工作台

**DeepSleep 不是追风口套壳出来的 Agent 外壳。**

它最早只是作者 [huatiti](https://github.com/huatiti233) 在自己电脑上**从零开始手搓的一个本地创作工作台**。后来在真实日常里不断遇到大项目改代码、跑测试、连远端 Linux 服务器调固件与脚本、做长文档调研和通宵排错的需求，工作台一点点长出了原子文件补丁、本地代码图谱、Git Worktree 隔离执行、SSH 原地事务、免 Key 多源搜索、SQLite 无人值守队列和桌面像素伴侣——最终演变成了今天的 **DeepSleep（深度睡眠）**。

名字的含义很直白：**真正好用的自动化工具，应该让面前的“人”能放心离开电脑去深度睡眠，而不是一边提心吊胆盯着终端、一边每隔三分钟手工点一次确认。**

---

## 二、双重定位：轻量级应用 × 从零搭建 Agent 的参考框架

| 面向人群 | DeepSleep 提供什么 |
| --- | --- |
| **一线开发者 / 个人创作者** | 一个**轻量级 Windows 本地 AI Agent 工作台**：无需捆绑独立 Electron / Chromium 浏览器（Windows 桌面壳复用系统 [WebView2 Runtime](https://learn.microsoft.com/en-us/microsoft-edge/webview2/)），无需 Docker 或本地大模型权重，不拖垮日常开发机；`v3.6.10` 完整公开安装器体积仅 **58.13 MiB**。 |
| **想从零自建 Agent 的工程师** | 一套**无 LangChain / AutoGen / 前端构建链绑定的完整工程参考实现**：核心后端编排仅依赖 Python 标准库，前端为原生 HTML/CSS/JS，桌面外壳为轻量 C# WebView2，辅以独立 Rust 代码检索助手。你可以直接拆解学习或二次改造其中的工具循环、Git Worktree 隔离、SQLite WAL 托管队列、凭据隔离与流式渲染实现。 |

> **依赖透明度声明**：上述“仅依赖 Python 标准库”限定于核心 Agent 编排逻辑。为了支持本地办公文档（DOCX/PPTX/XLSX/PDF）、图像处理、离线图表渲染与音视频抽帧，安装载荷还随附了经过逐项登记的第三方组件（10 个 Python 轮子、前端 Mermaid 11.12.2 改版与 React 18.3.1 UMD、独立 LGPL-2.1 FFmpeg 9.0.2、动态链接 GNU libiconv 1.19 及 Rust 助手 crates），完整清单、版本锁定与 LGPL 对应源码重建步骤见仓库 `NOTICE.txt` 与 `THIRD_PARTY.md`。

---

## 三、核心能力（按真实工程实测现状说明）

### 1. 「安心深睡」无人值守自动化与 Git Worktree 隔离
- **外部进度账本 + SQLite WAL 队列**：支持长耗时任务拆解、分项上下文推进、定时预约续跑、急停解耦与晨报复盘；
- **Git Worktree 物理隔离与基线防萎缩**：可在独立 Worktree 中修改并运行项目测试，支持 Python（`pytest` / `unittest`）、Node、Go、Cargo、.NET（含 VB / F# 行号定位）等多语言测试识别，并记录基线测试摘要防止删改用例制造“假绿”。

### 2. 远端 SSH 原地原子事务与强主机边界
- 本机对话选择「完全访问」后可直接指定 SSH 主机。项目设置里的默认连接可选。命令、公开搜索和下载默认可用，单独关闭本对话联网仍会生效。只希望查看时请写明「只读」。
- 直接调用本机 Windows OpenSSH（零引入 LGPL/EPL SSH 第三方库），在远端目录原地原子补丁并生成 `.ds-backup-*` 备份，支持中文目录路径与自定义端口；
- 经两轮真实远端 SSH 红队复审加固主机围栏（Host Fence）：明确指向远端主机的只读或排查任务不会静默回退到本地 PowerShell 或本地写文件工具。

### 3. 本地代码图谱、MCP 客户端与全局 `/learn`
- **Rust + SQLite FTS5 本地代码图谱**（`ds-helper`）：毫秒级检索大型代码库符号、定义与引用；
- **原生 MCP 客户端 & `SKILL.md` 技能系统**：支持接入用户自选的本地/远程 MCP 服务与工作流技能，并兼容 `AGENTS.md` / `CLAUDE.md` 项目指令规范；
- **全局 `/learn` 经验沉淀**：把日常踩坑、工程规范和偏好沉淀为跨对话生效的本地规则。

### 4. 三通道记忆防串台与请求级凭据隔离
- **项目 / 对话 / 语义检索三通道记忆隔离**：避免跨项目或同项目兄弟对话的上下文互相污染；
- **请求级 `model_privacy.py`（`ContextVar`）凭据防护**：在红队实测条件下验证了 SSH 口令不进入模型上下文、思考链、后台记忆提炼与跨 SSE 拆片输出（注：此结果基于特定测试集，不能对任意外部网关或任意非标准口令格式承诺绝对零外泄，详见 [SECURITY.md](./SECURITY.md)）。

### 5. 免 Key 多源搜索、长对话流畅渲染与网关亲和性
- **有界并发免 Key 多源搜索 + 可选增强源**：无需 API Key 即可并发检索公开来源并支持系统代理自适应；也支持用户自行配置 Tavily、Brave Search、Serper、博查或自建 SearXNG；
- **长对话流式增量渲染**：采用分块冻结与手势跟随状态机；在本机 129,240 字 / 81 卡深色壁纸基准压测中测得帧间隔 `P95 = 17.6 ms`、`≥50 ms` 掉帧 `0/267`（实际帧率取决于本机显卡驱动与窗口分辨率）；
- **网关会话亲和性**。同一对话使用稳定的匿名标识。网关返回 400 或 422 并明确指出不支持自动附带的 `user` 字段时，客户端去掉该字段重试一次，保留会话头。网关决定路由和缓存命中。

### 6. 🏡 来自《魔物小筑》的伙伴们

这八位小伙伴来自我正在独立开发的游戏《魔物小筑》。在游戏正式与大家见面之前，她们先来这里陪你工作了。

| ![镰刀](web/builtin-pets/reaper_girl/front.png) | ![玉藻](web/builtin-pets/nine_tail_fox/front.png) | ![梦境女神](web/builtin-pets/dream_goddess/front.png) | ![焰龙](web/builtin-pets/flame_dragon/front.png) | ![水滴](web/builtin-pets/slime_girl/front.png) | ![林间鹿](web/builtin-pets/deer_girl/front.png) | ![丰收女神](web/builtin-pets/harvest_goddess/front.png) | ![海渊](web/builtin-pets/kraken/front.png) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 镰刀 | 玉藻 | 梦境女神 | 焰龙 | 水滴 | 林间鹿 | 丰收女神 | 海渊 |

镰刀排在第一位。打开「设置 → 智能伙伴」就能选喜欢的伙伴，几位同时在场时，还能看见她们偶尔聊上几句。闲聊使用本地对白，不调用模型。也可以导入自己的 PNG 或桌宠包。

角色保留独立版权，允许随 DeepSleep 及其衍生版本分发。未经授权，请勿抽离另用。详见[素材授权](ASSETS-LICENSE.md)。



---

## 四、实事求是：目前的短板与已知局限（不画大饼）

开源第一天，先把**目前做不好的地方**摆在明面上，避免耽误你的时间：

1. **电脑 / 桌面操控功能（实验）目前还做不好**：
   - 应用内保留了基于 Windows UIA + 视觉网格 + WinRT OCR 的“桌面操控（实验）”入口，但它**目前仅适合简单打开应用、切换窗口、点击标准控件和只读圈选指路**；
   - 面对复杂自绘界面（游戏引擎/Electron/网页画布）、多屏异构 DPI 缩放以及长链路连续 GUI 自动化时，定位稳定性和成功率目前仍不够好，**请不要把它当作主力全自动 GUI 操控器使用**。DeepSleep 真正可靠的核心战场是**代码、文件、Git Worktree、SSH 与命令行工具链**。
2. **无重型 OS 容器沙箱**：
   - 为保持轻量化与本机高度自由，DeepSleep 不依赖 Docker 或 Windows Sandbox。开启高权限无人值守前，请确认工作目录是你信任的项目。
3. **尚未采购商用 Authenticode 代码签名**：
   - 公开版 Windows 安装器首次运行可能触发 Windows SmartScreen 提示。下载后请务必用 GitHub Releases 附带的 `.sha256` 校验摘要。
4. **核心编排仍有大文件**：
   - 虽然子系统已拆出多个独立模块，但主服务编排（`server.py`）与主前端控制器（`web/app.js`）体量依然偏大，并非极简微内核 SDK，后续版本会继续拆解瘦身。
5. **免 Key 网页搜索受上游公开站点波动影响**：
   - 搜索引擎反爬策略变化可能导致个别源偶发无结果；对稳定检索有强需求时，建议接入可选增强搜索 API 或自建 SearXNG。
6. **网络边界声明**：
   - Windows 安装版默认从 GitHub Releases 检查更新，可在「设置 → 软件更新」关闭。源码版和浏览器端保留手动入口。模型推理、联网搜索和外部 MCP 服务仍会按你的配置访问网络，详见 [隐私说明](PRIVACY.md)。

---

<a id="install"></a>

## 五、运行环境与安装

- **操作系统**：Windows 10 / 11（x64）
- **系统依赖**：Windows 系统自带或已安装的 [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)
- **可选本机工具**（按需使用，不随包强制安装）：`Git`（启用 Worktree 隔离）、Windows OpenSSH（启用 SSH 远端事务）、各语言测试工具链（Python / Node / Go / Rust / .NET）

### 下载正式安装器（推荐）

发布后，从 [GitHub Releases](https://github.com/huatiti233/DeepSleep/releases) 下载同一版本的安装包和校验文件，放进同一目录。在该目录运行下面的 PowerShell 命令。请同时确认下载来源。

```powershell
$version = '3.6.10'
$name = "DeepSleepDeveloper-Setup-$version.exe"
$receipt = Get-Content -LiteralPath "INSTALLER-$version.sha256" -Raw -Encoding UTF8 -ErrorAction Stop
if ($receipt -cnotmatch ('\A([a-fA-F0-9]{64})  ' + [regex]::Escape($name) + '\r?\n?\z')) {
    throw '校验文件格式或安装包名称不匹配'
}
$expected = $Matches[1]
if ((Get-FileHash -LiteralPath $name -Algorithm SHA256 -ErrorAction Stop).Hash -ne $expected) {
    throw '校验失败，请勿安装'
}
'安装包名称与 SHA-256 一致'
```

**从旧版升级**。先退出程序并备份本机用户数据。3.6.7 沿用原安装身份和数据目录，停用旧更新通道。可识别的旧云绑定会被清理。旧内置桌宠移出活动列表，独立导入和自制的伙伴继续保留。从 3.6.7 或 3.6.8 升级到 3.6.10 仍需手动安装一次。3.6.9 可通过「软件更新」检查新版。

**后续更新**。安装版启动约 45 秒后检查，此后正常每 6 小时检查一次。仅当 Windows 确认当前默认网络为非计费 Wi-Fi 或有线网络时，才在后台下载完整安装包。连接中断时保留进度。下载和安装前都会核验 SHA-256。可以选择「重启并安装」，或在空闲时从托盘退出，下次打开时安装。关闭窗口只会收进托盘。有活动任务、终端或状态不明时，更新不会自动退出应用。关闭自动更新后仍可手动检查版本并前往发布页。

### 从源码探索与开发

源码、配方、轻量素材和许可文本放在仓库里。安装器携带运行库及相关源码归档。开发者可从已核验的同版本安装目录恢复依赖，详见[构建与维护](MAINTENANCE.md)和[组件清单](THIRD_PARTY.md)。

---

## 六、开源许可与第三方合规

- **源代码主许可**：标准 **[Apache License 2.0](./LICENSE)**（允许个人与商业自由使用、修改与再分发，需保留版权与 `NOTICE.txt` 声明；官方发行版的 `NO CLAUDE` 为产品政策，不修改 Apache-2.0 条款）；
- **原创视觉与桌宠素材**：见 **[ASSETS-LICENSE.md](./ASSETS-LICENSE.md)**；
- **第三方开源组件与 LGPL-2.1 供源**：详见 `NOTICE.txt` 与 `THIRD_PARTY.md`（包含独立进程 FFmpeg 9.0.2 与动态链接 GNU libiconv 1.19 的对应源码、补丁、编译配置与可替换说明）。

---

## 七、交流与联系

- **作者主页**：[https://github.com/huatiti233](https://github.com/huatiti233)
- **邮箱联系**（开源合作 / 安全上报 / 索取好玩像素桌宠素材包）：`951159123rem@gmail.com`
- **问题反馈与建议鸣谢**：欢迎使用 GitHub Issues 与 Discussions 提出想法、建议和 Bug 反馈——**每一条被采纳的宝贵建议（经本人同意后），都会把你挂进软件内「设置 → 速查与关于 → 协助与鸣谢」的「体验与建议」支持者名单中**（请勿在公开 Issue 中粘贴密码、API Key 或真实内网日志）。
