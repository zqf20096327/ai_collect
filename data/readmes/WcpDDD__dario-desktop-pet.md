# DarioPet（达里奥桌宠）

> 一款基于 **Tauri v2 + Live2D + Rust** 的 **macOS & Windows** AI Agent 桌面宠物：统一监听本机所有主流 AI Coding Agent 的任务开始与完成，用“吞进西瓜肚 → Claude Logo 吐出胶囊 → 全局快捷键秒切回会话”的可视化动效管理多任务并发。

[![License: MIT](https://img.shields.io/badge/License-MIT-orange.svg)](LICENSE)
[![Platform: macOS & Windows](https://img.shields.io/badge/Platform-macOS%20%7C%20Windows%20x64-0078D6.svg)](#安装与使用)
[![Built with Tauri v2](https://img.shields.io/badge/Tauri-v2-24C8DB.svg)](https://v2.tauri.app/)

<p align="center">
  <img src="docs/taiko-demo.gif" width="440" alt="DarioPet v0.5.0 达里奥太鼓达人摸鱼模式演示" />
  <img src="docs/overload-blowout-demo.gif" width="440" alt="DarioPet 圣诞裙皮肤与过载炸肛演示" />
</p>

---

## 核心特性

### 1. Live2D 可视化任务流
- **任务开始**：Agent 触发 Hook → 任务胶囊飞入达里奥嘴里，随着并行运行中的任务变多（`0 → 5+`），肚子逐步鼓起成 3D 凸起毛绒**西瓜肚**。
- **任务完成**：短暂蓄力后，屁股上的 **Claude Logo 12 瓣星芒大张开**，将已完成任务胶囊吐到右侧待办停靠列。
- **全局快捷键直达**：随时按下 **`⌘⇧J`**（可在控制中心自定义）或直接点击已完成胶囊，弹出任务并**精准切换回对应 Agent 的对应会话 / 标签页 / 窗格**。
- **实时插件化 3D Live2D 皮肤系统**：内置原版与 **🎄 圣诞裙开洞限定皮肤**，支持零重载、零闪烁热替换 Live2D UV 贴图；用户只需往 `~/.dario-pet/skins/<id>/` 放入 `skin.json` 与贴图即可自由扩展自定义皮肤插件。
- **💥 过载炸肛模式（全阈值控制台可配）**：当运行并发任务数超过自定义阈值（默认 `6` 个，可在控制中心自由调节西瓜肚极限、炸肛触发阈值、防连炸冷却及事后创可贴开关），达里奥会触发 **阿黑颜临界蓄压 → 瞬间炸肛喷发（掀飞头饰 + 429/OOM 碎片）→ 鞠躬道歉戴森级屁股倒吸 → 正中心贴十字创可贴** 四幕演出。
- **🐟 DeepSeek Harness (`dsh`) 专属大肥鱼女仆强塞联动（v0.3.0 新增）**：原生 Cordis 插件一键挂载 `~/.dsh/cordis.patch.yml`，DSH 发起任务时召唤经典 2D **大肥鱼女仆**双膝跪滑进场硬塞（支持**塞嘴 4 帧**与全新**低身塞屁股 4 帧**两套精灵，若刚好顶爆过载阈值还会直接跪在旁边面无表情围观达里奥炸肛）；任务完成后按 `⌘⇧J` 直接通过 JXA 原地切回浏览器已有 `127.0.0.1:3080` 标签页，不重复弹新窗口。
- **🍑 4 档任务进出模式 & 🩹 掀创可贴彩蛋（v0.3.0 新增）**：支持在达里奥脚下悬停操作条、菜单栏托盘与控制中心一键切换 **`🟠 正常（嘴进→屁股出）`** / **`🍑 倒车（屁股进→嘴巴反胃吐出）`** / **`🔁 单口吞吐（屁股进→屁股出）`** / **`🎲 混沌随机`**；炸肛贴着十字创可贴期间若再从屁股硬塞任务，会直接把创可贴掀开半边硬挤进去再「啪」弹回贴好。
- **🥁 达里奥太鼓达人摸鱼模式（v0.5.0 新增）**：点脚下 **`🥁 太鼓`** 或托盘菜单随时开启！支持 **`F/J`（咚·敲屁股）/`D/K`（咔·敲鼓边）** 四键音游手感与**纯鼠标敲屁股/右键敲边**防社死伪装、`Esc` 秒退老板键与后台 AI 完成提醒；内置 3 首零体积魔性短曲、**任意本地 MP3/WAV/OGG/M4A 一秒自动生成鼓点**（支持导出 `.tja`），并原生兼容 `~/.dario-pet/taiko/` 社区 `.tja` 专业曲包！更绝的是达里奥的 Claude Logo 每次受击都会剧烈**「一张一合」**，若敲击瞬间恰好张开还有概率把木鼓槌半截**不小心捅进去**、卡住连拽 3 下再「啵!!」一声拔出加分 `+500`！
- **🐉 大肥龙甩尾抽击 & 🔴 按钮龙 & 统一 Agent 扩展契约（v0.6.0 新增）**：
  - **Codex 默认绑定「大肥龙」**：5 幕空中飘飞 → 翘尾蓄力 → 啪叽甩大肥尾抽击（塞嘴 / 塞屁股双入口，命中屁股真正扒开 Claude Logo 露出 3D 深黑空心洞口）→ F4 背手 `:3` 装无辜退场，完整支持掀创可贴与过载炸肛围观。
  - **内置「按钮龙」可选预设**：完整支持端盘入场、300+ 条双口相声对白、双掌连按、鞠躬行礼与炸肛捂嘴偷笑，可在控制中心一键分配给任意 Agent 并点击 **▶ 试播**。
  - **统一 Agent 插件契约（`~/.dario-pet/agents/<id>/agent.json`）**：支持三层覆写（内置默认 → 目录扩展包 → 控制台 UI），可为任意 Agent 自定义投喂角色（`ram` / `sprite4` / `sheet` 归一化锚点自动对齐）、配色、骚话与深链跳转模板。
  - **全量 Hook 子代理生命周期 & 异常结束状态**：Claude Code / Codex / Cursor / WorkBuddy 全面支持子代理（`SubagentStart` / `SubagentStop`）、中断（`Interrupt`）与限额/失败（`StopFailure`）检测，并支持一键无损升级既有 Hook 配置。

### 2. macOS & Windows 双平台原生桌宠体验
- **macOS 原生全屏级悬浮**：基于 `tauri-nspanel`（`NSPanel` + `NonactivatingPanel` + `FullScreenAuxiliary`），支持跨所有桌面空间与全屏应用置顶悬浮，30Hz CoreGraphics 智能穿透且不抢占当前 IDE 焦点。
- **Windows 原生窗口级适配（v0.4.0 新增）**：基于独立隔离的 Win32 适配层（`WS_EX_NOACTIVATE | WS_EX_TOOLWINDOW | HWND_TOPMOST`），实现透明置顶不抢焦点、30Hz `GetCursorPos` + 混合 DPI 智能鼠标穿透与实时注视、自动避让任务栏定位、托盘动态数字角标、`dario-hook.exe` 零阻塞上报，以及 Windows UI Automation (`IUIAutomation`) 原地切回浏览器 DSH 标签页与 Windows Terminal 标签页。
- **常驻状态栏/系统托盘 & 脚下悬停操作条**：支持一键开关各 Agent Hook、触发骚话气泡、模拟演示与随时退出。

### 3. 插件化接入 9 大主流 Agent + 自定义扩展
所有内置插件均采用**无损合并 + `.dario.bak` 自动备份**，且原生 Rust Hook 上报二进制 `dario-hook` 冷启动 `< 5ms`、离线静默降级 `exit 0`，绝不阻塞任何 Agent。

| Agent | 接入方式 | 跳转策略 | 精准度 |
|---|---|---|---|
| **Antigravity** | `~/.gemini/config/hooks.json` (`PreInvocation` / `Stop`) | 读取 `conversation_summaries.db` 真实侧边栏标题 + 激活后自动 `⌘K → ⌘V → Return` | 会话级直达（需辅助功能权限） |
| **DeepSeek Harness (`dsh`)** | `~/.dsh/cordis.patch.yml` 挂载原生 Cordis 插件 (`agent/status`) | `lsappinfo` + JXA 原地切回 Chrome/Edge/Arc/Brave/Safari 已有 `127.0.0.1:3080` 标签页并匹配 `?session=` | 会话标签页原地直达（不弹新窗） |
| **WorkBuddy（腾讯职场 AI）** | `~/.workbuddy/settings.json` (`UserPromptSubmit` / `Stop`，Windows 自动转 Git Bash `/` 路径) | 原生深度链接 `workbuddy://chat/<session_id>` + `com.tencent.workbuddy.mac` / `workbuddy.exe` 兜底 | 会话级直达 |
| **Cursor / Grok Build** | `~/.cursor/hooks.json` (`beforeSubmitPrompt` / `stop`) | 官方深度链接 `cursor://anysphere.cursor-deeplink/agent?id=<id>` + Bundle ID 兜底 | 会话级直达 |
| **Codex (Desktop & CLI)** | `~/.codex/hooks.json` (`UserPromptSubmit` / `Stop`) + `config.toml` `notify` | 桌面版 `codex://threads/<id>` / `com.openai.codex`；CLI 走终端精准路由 | Desktop 线程级 / CLI 标签页级 |
| **Claude Code** | `~/.claude/settings.json` (`UserPromptSubmit` / `Stop`) | 终端复用器 + 宿主终端精准定位 | Tab / Split Pane 级 |
| **Gemini CLI** | `~/.gemini/settings.json` (`BeforeAgent` / `AfterAgent`) | 终端复用器 + 宿主终端精准定位 | Tab / Split Pane 级 |
| **Windsurf Cascade** | `~/.codeium/windsurf/hooks.json` (`pre_user_prompt` / `post_cascade_response`) | Bundle ID `com.exafunction.windsurf` + 工作区窗口 `AXRaise` | 工作区窗口级 |
| **OpenCode** | `~/.config/opencode/plugins/dario-pet.js` | 桌面版 `opencode://session/<id>`；TUI 走终端精准路由 | Desktop 会话级 / TUI 标签页级 |

#### CLI Agent 终端宿主精准聚焦支持
- **macOS**：`tmux`（自定义 socket + 外层 `client_tty`）、`iTerm2`、`Terminal.app`、`Ghostty`、`Kitty`、`WezTerm`，以及通过 `$__CFBundleIdentifier` 精准识别 Cursor / Windsurf / VS Code 内置终端。
- **Windows（v0.4.0 新增）**：`Windows Terminal`（`WT_SESSION` + UIA 标签页匹配）、`WezTerm`（原生 `activate-pane`）、`WSL / MSYS2 tmux`，以及通过 `CreateToolhelp32Snapshot` 父进程树精准区分 Cursor / Windsurf / VS Code / Antigravity / PowerShell / Git Bash。

---

## 安装与使用

### 方式一：直接下载安装包（推荐）

#### Windows (x64)
1. 前往 [Releases](https://github.com/WcpDDD/dario-desktop-pet/releases) 下载最新 `DarioPet_0.4.0_x64-setup.exe`（NSIS，推荐）或 `DarioPet_0.4.0_x64_en-US.msi`（MSI）并运行安装。
2. 启动后桌宠默认出现在主屏右下角（自动避让任务栏），内置的 `dario-hook.exe` 会自动部署至 `%USERPROFILE%\.dario-pet\bin\dario-hook.exe`。
3. 右键系统托盘图标或点击达里奥脚下 `🔌 Hook/控制`，点击 **一键安装已检测到的 Agent Hook** 即可开始使用；默认弹出快捷键为 **`Ctrl+Shift+J`**（如与浏览器 DevTools 冲突，可在控制中心一键切换为 `Ctrl+Alt+J` 或 `Alt+Space`）。

#### macOS (Apple Silicon)
1. 前往 [Releases](https://github.com/WcpDDD/dario-desktop-pet/releases) 下载对应版本 `DarioPet_*.dmg`。
2. 双击挂载后将 `DarioPet.app` 拖入 `/Applications` 并启动。
3. 首次启动因本地 ad-hoc 签名若遇系统拦截，请在「系统设置 → 隐私与安全性」点击 **仍要打开**，或执行：
   ```bash
   xattr -cr /Applications/DarioPet.app
   ```
4. 打开达里奥控制中心（或状态栏托盘菜单），点击 **一键安装已检测到的 Agent Hook** 即可开始使用。

> **权限、进程与退出说明**
> - **Antigravity 自动切会话**：需在「系统设置 → 隐私与安全性 → 辅助功能」勾选 `DarioPet`（重装/重编后请先用 `-` 删除旧条目再用 `+` 重新添加）。
> - **DSH 浏览器原地切标签页**：首次按 `⌘⇧J` 跳回 `dsh web` 时，系统会弹出一次「DarioPet 想要控制 Microsoft Edge / Chrome / Safari」，点击 **允许** 即可每次原地切回已有标签页不弹新窗口。
> - **Codex 桌面版**：首次写入 `~/.codex/hooks.json` 后，请在 Codex 的 **Settings → Hooks**（或弹窗提示）中点击一次 **Trust**。
> - **进程名与强制退出**：因启用了 `ActivationPolicy::Accessory`（支持全屏置顶且不占 Dock），`⌘⌥Esc` 不会列出本应用；常规退出请点击状态栏达里奥图标或悬停栏 `⏻`，在活动监视器中进程名为 `dario-desktop-pet`，终端强退命令：`pkill -9 -x dario-desktop-pet`。

### 方式二：从源码构建

前置依赖：Node.js >= 20、Rust toolchain (`cargo`)；Windows 需安装 Visual Studio C++ Build Tools (MSVC) 与 WebView2 Runtime。

```bash
git clone https://github.com/WcpDDD/dario-desktop-pet.git
cd dario-desktop-pet
npm install

# 开发模式运行
npm run tauri:dev

# 运行 Rust 单元测试 + 全 Agent 协议集成测试
(cd src-tauri && cargo test && cargo build --release --bin dario-hook)
npm run test:hooks

# macOS 一键编译并打包 DMG 安装镜像
npm run package:dmg

# Windows 一键编译并打包 NSIS (.exe) 与 MSI (.msi) 安装程序
npm run package:win
```

---

## 自定义皮肤插件扩展（v0.2.0+）

无需重新编译 App，只需在 `~/.dario-pet/skins/<skin-id>/` 下放入 `skin.json` 与基于 `2048×1024` 原始 UV 重绘的 `texture_00.png`（可选透明 3D 头饰 `hat.png`），在控制中心 **「👗 皮肤插件」** 页点击刷新即可热加载切换：

```json
{
  "id": "my-skin",
  "name": "🧧 新春皮肤",
  "description": "自定义 Live2D UV 皮肤插件",
  "author": "Community",
  "texture": "texture_00.png",
  "hat": "hat.png",
  "snow": false,
  "hatScaleRatio": 0.36,
  "hatOffsetY": -0.42
}
```

---

## 自定义 Agent 插件扩展

无需重新编译，只需在 `~/.dario-pet/plugins/` 下放置 `.json` 清单即可接入任意支持命令行 Hook 的新 Agent：

```json
{
  "id": "my-agent",
  "name": "My Custom Agent",
  "description": "自定义 Agent Hook 适配器",
  "configRelativePath": ".my-agent/hooks.json",
  "startEvent": "BeforeRun",
  "endEvent": "AfterRun",
  "detectApps": ["MyAgent.app"],
  "jsonAck": false,
  "color": "#38bdf8",
  "short": "MYA"
}
```

也可以在任意脚本中直接调用原生上报 CLI：

```bash
~/.dario-pet/bin/dario-hook --agent custom --event start --session s1 --title "运行全量测试" --cwd "$PWD"
~/.dario-pet/bin/dario-hook --agent custom --event end   --session s1
```

---

## 架构概览

```mermaid
flowchart LR
  A["7 大 Agent Hooks / 自定义插件"] -->|"stdin / argv JSON (<5ms)"| B["dario-hook (Native Rust CLI)"]
  B -->|"POST 127.0.0.1:47821/api/hook"| C["DarioPet Core (Tauri v2 + Axum)"]
  C -->|"Tauri Events"| D["Live2D 宠物层 (PixiJS + NSPanel 置顶)"]
  C -->|"Tauri Events"| E["控制中心 Dashboard"]
  D -->|"全局快捷键 ⌘⇧J / 点击胶囊"| F["Focus Router (focus.rs)"]
  F -->|"Deep Link / AppleScript / CGEvent / tmux"| A
```

---

## Live2D 模型原始来源与致谢

本项目 `public/model/` 目录中使用的达里奥 Live2D 模型（`刚的门`）来源于社区开源分享，特此致谢原作者：

- **原始视频出处**：Bilibili [《L2D免费模型\|含PSD工程—达芬，这么可爱的达里奥到底要统治人类到什么时候》](https://www.bilibili.com/video/BV1uGymz1ExH/)
- **B 站 UP 主**：`小小小名不是小明`
- **模型制作**：`瓜Po`
- **原始模型仓库**：[Xnmk029/L2D_library](https://github.com/Xnmk029/L2D_library)（目录：`刚的门/`）
- **模型授权协议**：`GPLv3-NC Custom (GPL-3.0-NC-CUSTOM-1.0)` — **仅限个人、学习与非商业用途**，完整条款请参见原仓库 [LICENSE](https://github.com/Xnmk029/L2D_library/blob/main/LICENSE) 及 [public/model/ATTRIBUTION.md](public/model/ATTRIBUTION.md)。

---

## 许可证

- **项目代码**（Tauri / Rust / 前端脚本与交互动效逻辑）：基于 [MIT License](LICENSE) 开源。
- **Live2D 模型资源**（`public/model/`）：版权归原作者所有，遵循 `Xnmk029/L2D_library` 原仓库的 `GPLv3-NC Custom` 非商用协议；如涉及商业用途请替换为您自有或已获商用授权的 Live2D 模型。
