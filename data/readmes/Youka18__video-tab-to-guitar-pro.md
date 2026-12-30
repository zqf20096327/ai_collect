# 🎸 Video TAB to Guitar Pro 8 (`video-tab-to-guitar-pro`)

> **一句话介绍**：给 AI Agent 发一条带画面 TAB 谱的 YouTube / B站 / 本地视频链接，自动把视频里的 TAB 谱做成原生 **Guitar Pro 8（`.gp`）** 文件，并且把**原曲音频内嵌进去、按波形瞬态毫秒级对齐每一小节**——打开就能降速循环、跟原声精细练琴。

![Guitar Pro 8 音频波形与小节同步实测效果](./assets/demo-gp8-sync.png)

*(实测案例：Guthrie Govan《Combining Pentatonics》视频谱 → 自动生成 39 小节原生 `.gp` + 内嵌原曲 MP3，底部每一根小节同步线精准落在波形起音瞬态上，误差 ±2ms。)*

---

## ✨ 它能帮你做什么？

很多吉他手在 YouTube 或 B 站刷到超棒的 Solo / 教学视频谱时，往往面临两个痛点：
- 视频里有画面 TAB 谱，但**没有 `.gp` 工程文件**，只能不停按空格暂停、拉进度条硬啃；
- 就算自己辛辛苦苦手打进 Guitar Pro，还要自己找音频、导入后一个一个手动拖同步点。

这个 Agent Skill 把整个流程自动化：
1. **自动下载视频 & 提取原曲音频**（320kbps / 44.1kHz 标准 MP3）。
2. **智能抽页与动态滚动支持（v1.1.0 全场景兼容）**：
   - **静态翻页谱**：自动去重并裁掉黑边，导出精确翻页时间轴。
   - **半屏弹琴 + 半透明动态 GTP 叠谱**（B 站 / YouTube 常见 Cover 演示视频）：自动锁定 TAB 谱面区域、跳过片头/MV 间奏/片尾，并通过**多帧时序背景擦除**自动抹掉背后移动的手部、琴身与白色播放光标，只保留清晰谱面！
   - **连续横向滚动谱**（Guitar Pro 横滚视图 / Soundslice / Songsterr）：通过 FFT 相位相关追踪水平滚动位移，每滚过约 72% 屏幕宽度自动截一条高清谱带（保留约 28% 重叠区防止小节切半）。
3. **逐小节核对五线谱与 TAB 指法**，生成原生 `.gp5` 谱（保留推弦幅值、揉弦、三连音、滑音、击勾弦、倚音、鬼音与和弦标记，自动校验每小节时值满拍）。
4. **基于音频瞬态测算真实录音 BPM 与每小节重拍落点**（自动修正谱面标示速度与真实录音速度的误差，并识别开头鼓声前奏）。
5. **自动将原曲 MP3 内嵌进 Guitar Pro 8 `.gp` 文件并写入毫秒级 SyncPoints**，打开即显示底部音频波形轨道，直接降速循环练琴！

> ⚠️ **适用范围说明**：本 Skill 适用于**画面中显示 TAB 谱或五线谱的视频**（YouTube / B站 / 本地视频）。如果视频里完全没有谱面、只有纯演奏音频，则属于纯听音 AI 扒谱范畴，不在本 Skill 的准确覆盖范围内。

---

## 🛠 前置准备（电脑上需安装）

| 软件 / 工具 | 用途 | 安装方式 |
| :--- | :--- | :--- |
| **Guitar Pro 8** | 最终练琴与 `.gp5` → `.gp` 转换 | 官网安装 |
| **Python 3.10+** | 运行下载、抽页、同步脚本 | [python.org](https://www.python.org/) 或 `brew install python` |
| **FFmpeg** | 抽帧与提取 44.1kHz MP3 | macOS: `brew install ffmpeg` <br> Windows: `winget install Gyan.FFmpeg` |
| **Node.js**（推荐） | 协助 `yt-dlp` 过 YouTube 验证 | macOS: `brew install node` <br> Windows: `winget install OpenJS.NodeJS.LTS` |

---

## 📦 安装方法（支持所有主流 AI Agent）

本 Skill 采用开放的 `SKILL.md` 标准，**一次下载，各大支持本地工具调用的 AI Agent 全部通用**：

### 方式 A：一行命令安装（推荐，支持 Claude Code / Codex / Cursor / Antigravity 等）

```bash
npx skills add Youka18/video-tab-to-guitar-pro
```

### 方式 B：手动下载 ZIP（不会用 Git 也能轻松装）

1. 点击本页面右上角绿色按钮 **`Code` → `Download ZIP`**（或前往 [Releases 页面](https://github.com/Youka18/video-tab-to-guitar-pro/releases) 下载最新版 `video-tab-to-guitar-pro-v1.1.0.zip`），解压得到 `video-tab-to-guitar-pro` 文件夹。
2. 把这个文件夹放到你所用 Agent 的 Skill 目录中：

| AI Agent / 工具 | Skill 放置路径（macOS / Linux） | Skill 放置路径（Windows） |
| :--- | :--- | :--- |
| **Antigravity** | `~/.gemini/config/skills/video-tab-to-guitar-pro/` | `%USERPROFILE%\.gemini\config\skills\video-tab-to-guitar-pro\` |
| **Claude Code** | `~/.claude/skills/video-tab-to-guitar-pro/` | `%USERPROFILE%\.claude\skills\video-tab-to-guitar-pro\` |
| **Codex CLI** | `~/.codex/skills/video-tab-to-guitar-pro/` | `%USERPROFILE%\.codex\skills\video-tab-to-guitar-pro\` |
| **Cursor** | 项目内 `.cursor/skills/video-tab-to-guitar-pro/` | 同左 |
| **WorkBuddy / 其他支持 Agent Skills 的工具** | 放入工具的 Skills 目录或直接在项目根目录放 `.agents/skills/video-tab-to-guitar-pro/` | 同左 |

3. 进入 `video-tab-to-guitar-pro` 目录，执行一次依赖安装（只需运行一次）：
   - **macOS / Linux**：
     ```bash
     bash scripts/setup.sh
     ```
   - **Windows (PowerShell)**：
     ```powershell
     powershell -ExecutionPolicy Bypass -File scripts/setup.ps1
     ```

### ❓ 关于 DeepSeek / ChatGPT / Claude 网页版
纯浏览器网页聊天框无法操作你电脑本地的 `yt-dlp`、`ffmpeg` 和 Guitar Pro 文件。如果你想配合 **DeepSeek** 或其他大模型使用这套工作流：
- 推荐使用具备本地终端执行能力的 Agent 客户端（例如 **WorkBuddy、Cursor、Cline、Roo Code、Claude Code、Antigravity** 等），在其中切换到支持**视觉识图（Vision）**的模型来运行本 Skill（因为需要看懂提取出来的 TAB 谱图片）。

---

## 🚀 使用方法

安装好以后，在你的 AI Agent 里直接发一条视频链接（或本地视频路径）即可：

```text
https://www.youtube.com/watch?v=xxxxxxxxxxx
帮我把这个视频里面的 tab 谱做成 Guitar Pro，并且下载音频导进 Guitar Pro 8 里面同步
```

### 运行过程中你需要做什么？
- **全程几乎全自动**：下载视频 → 抽页识谱 → 生成 `.gp5` → 测算毫秒级重拍全部由 Agent 自动完成。
- 在转换 `.gp` 这一步，Agent 会在 Guitar Pro 8 里打开生成的 `.gp5`，你只需要按一下 **`Cmd+S`（Windows 按 `Ctrl+S`）** 保存为同目录 `.gp` 并关闭标签页，告诉 Agent「保存好了」，Agent 就会立刻把 MP3 音频和毫秒同步点注入 `.gp` 并重新为你打开！
- *(如果你在 macOS 上同时安装了桌面自动化 MCP 如 `cua-driver`，甚至连按 `Cmd+S` 这一步也可以全自动后台完成。)*

---

## 📂 目录结构

```text
video-tab-to-guitar-pro/
├── SKILL.md                       # Agent 核心执行规范（中/英通用，跨平台）
├── README.md                      # 使用说明文档
├── requirements.txt               # Python 依赖清单
├── LICENSE                        # MIT 开源协议
├── assets/
│   └── demo-gp8-sync.png          # Guitar Pro 8 同步效果示意图
└── scripts/
    ├── setup.sh                   # macOS / Linux 一键建环境脚本
    ├── setup.ps1                  # Windows PowerShell 一键建环境脚本
    ├── download_video_audio.py    # 跨平台下载视频 & 提取 44.1kHz MP3
    ├── extract_tab_pages.py       # 智能谱面提取（静态翻页 / 半透明叠谱去背景 / 连续横滚抽条）
    ├── gp5_helpers.py             # 原生 Guitar Pro 5 (.gp5) 构建与可弹奏性校验工具
    ├── analyze_audio_sync.py      # 44.1kHz 波形瞬态重拍分析与真实 BPM 测算
    └── embed_gp8_audio.py         # 向 GP8 (.gp) 无损注入 MP3 音轨与毫秒级 SyncPoints
```

---

## 🎸 练琴小技巧
- 打开生成的 `.gp` 后，底部默认会展开 **Audio Track（音频轨道）** 波形。
- 跟原声一起练时，点亮混音台里 `Audio Track` 的 **Solo（S）** 或拉低 MIDI 吉他轨道音量，听感最自然。
- 遇到高速乐句，按顶部 **`100%` 相对速度**（或快捷键 `-` / `+`）降到 70%–85% 循环练，原曲音频会自动变速不变调并保持严丝合缝！

---

## 📄 License

[MIT License](./LICENSE) — 欢迎吉他手、老师和开发者自由使用、二次修改与 PR 改进！
