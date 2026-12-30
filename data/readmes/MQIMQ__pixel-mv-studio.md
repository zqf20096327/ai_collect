<div align="center">

# 🎮 pixel-mv-studio · 像素 MV 工作室

**零 AI 视频抽卡，让 AI 用代码把任意歌曲 / 视频变成高品质 Q 版像素风 MV 的开源 Agent Skill**

[![Version](https://img.shields.io/badge/version-v1.2.1-ff5c94)](https://github.com/MQIMQ/pixel-mv-studio/releases/latest)
[![License](https://img.shields.io/badge/license-MIT-ffd257)](LICENSE)
[![Node](https://img.shields.io/badge/node-%3E%3D18.17-3fb68b)](https://nodejs.org)
[![Platform](https://img.shields.io/badge/platform-Win%20%C2%B7%20macOS%20%C2%B7%20Linux-6f7cff)](#开发者安装)

[**⬇️ 下载一体包**](https://github.com/MQIMQ/pixel-mv-studio/releases/download/v1.2.1/pixel-mv-studio-v1.2.1.zip) · [新手 3 步上手](#新手-3-步上手) · [开发者安装](#开发者安装) · [现成提示词](PROMPTS.md)

<img src="docs/images/keyframe_board.png" alt="示例歌曲《晚风》的关键帧分镜板：海边、屋顶、雨夜、手机特写与封面预览" width="100%">

</div>

给 AI 编程工具一段歌或一条视频，它会自己装环境、查歌词、读懂这首歌、设计分镜、逐帧画像素动画，最后交给你一条**带声音的 MP4** 和一张 **3:4 封面**。

> **English:** An open-source Agent Skill that lets coding agents (DeepSeek Harness + DeepSeek-V4.1-Flash, Claude Code, Codex, Gemini CLI…) turn a song or video clip into a chibi pixel-art music video. Every frame is drawn by code with Node.js + Skia and encoded by FFmpeg; no video-generation model is involved. Docs are in Chinese.

## 效果展示

以下画面全部由仓库里的代码直接绘制。

| 角色、表情、动作与道具 | 3:4 封面 |
|:---:|:---:|
| <img src="docs/images/cast_preview.png" alt="像素角色总览：三套造型、多种表情动作、道具、小猫小狗与路人" width="480"> | <img src="docs/images/cover_3x4.png" alt="示例歌曲《晚风》的 3:4 像素封面" width="370"> |

<img src="docs/images/scene_preview.png" alt="场景预览：客厅、工作室、云海、星光夜市与屋顶" width="100%">

## 核心亮点

- **纯代码原生像素，不抽卡**：角色、天空、灯串、歌词框都是逐像素画出来的，人物不会变脸，文字不会糊。哪一镜不满意就只改哪一镜。
- **全画幅，跨平台**：支持 4:3、16:9、9:16。编码器自动选择 NVIDIA → Apple → Intel → AMD，没有可用显卡就改用 CPU。
- **四级歌词提取**：
  1. 你提供的歌词（纯文本或 `.lrc` / `.srt`）
  2. 音频内嵌的歌词标签
  3. 公开歌词库 [LRCLIB](https://lrclib.net)：自动繁转简，自动定位到你截取的那一段
  4. 本地 Whisper 识别

  公开歌词要过两道闸门才会采用：与实际演唱的整体匹配率 ≥ 70%，且逐字精确率 ≥ 50%，用来拦下同名的错歌。
- **先读懂歌再画**：动笔前先查歌曲含义、创作背景和标志性意象，写成「导演视觉笔记」，再按情绪主线设计镜头，把彩蛋藏进画面。
- **新手一键直出**：最多开头问一次，之后 AI 自己检查、自己修，直接交付成片，不反复催你批准。

## 新手 3 步上手

不用会画画，不用写代码。

1. **下载**：到 [Releases](https://github.com/MQIMQ/pixel-mv-studio/releases/latest) 下载 `pixel-mv-studio-v1.2.1.zip`，**右键 → 全部解压**。
2. **打开**：选一个 AI 编程工具打开解压出来的文件夹，把你的视频或 MP3 放进去：
   - **国内推荐**：[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 接入 **DeepSeek-V4.1-Flash**（[API 平台](https://platform.deepseek.com)）——国内直连、原生识图自检、性价比高
   - **国外推荐（御三家）**：[Claude Code](https://claude.com/claude-code) / [Codex](https://github.com/openai/codex) / [Gemini CLI](https://github.com/google-gemini/gemini-cli)
3. **发送**：在工具里进入该文件夹并新开对话，改掉【】里的字，整段发给 AI：

```text
请完整阅读这个文件夹里 pixel-mv-studio/SKILL.md，按它的流程帮我做一条像素 MV。
素材：【我的视频.mp4】，歌名：【歌名】，歌手：【歌手】。
我是纯新手：缺什么环境你直接帮我装好；歌词和歌曲含义你自己查；全部用默认设置，不用等我确认，自己检查没问题后直接给我最终成片和封面。
```

然后等着收片。第一次要下载环境和语音模型，会慢一些。

想改就说人话：「第 2 句歌词改成……」「第 3 镜换成天台看烟花」「再来一个竖屏版」。

更多说明见 [新手必看](00_新手必看_3步上手.md)，自定义人物、剧情、风格见 [提示词合集](PROMPTS.md)。

## 开发者安装

需要 Node.js ≥ 18.17；自动识别歌词另需 Python（推荐 3.9–3.12）。

```bash
git clone https://github.com/MQIMQ/pixel-mv-studio.git
cd pixel-mv-studio/pixel-mv-studio
npm install                              # 自带一份 FFmpeg；不要加 --omit=optional
python -m pip install faster-whisper     # 可选：本地识别歌词
node scripts/doctor.mjs                  # 显示「结果：PASS」即可使用
```

国内网络可加镜像：`npm install --registry=https://registry.npmmirror.com`，`pip install -i https://mirrors.aliyun.com/pypi/simple faster-whisper`。

把**含 `SKILL.md` 的 `pixel-mv-studio` 文件夹**复制到对应位置，之后说「用 pixel-mv-studio 做像素 MV」即可：

| 工具 | 当前项目 | 所有项目 |
|---|---|---|
| DeepSeek Harness（国内推荐） | `.agents/skills/pixel-mv-studio/` | `~/.agents/skills/pixel-mv-studio/` |
| Claude Code | `.claude/skills/pixel-mv-studio/` | `~/.claude/skills/pixel-mv-studio/` |
| Codex | `.agents/skills/pixel-mv-studio/` | `~/.agents/skills/pixel-mv-studio/` |
| Gemini CLI | `.gemini/skills/pixel-mv-studio/`（或 `.agents/skills/`） | `~/.gemini/skills/pixel-mv-studio/` |
| 其它支持 `SKILL.md` 的工具 | 放到对应 `skills` 目录，或放在任意位置 | — |

目录可能随工具版本变化。没识别到时，让 AI「先完整阅读 `pixel-mv-studio/SKILL.md`」即可。

<details>
<summary><b>不用 AI，直接跑命令</b></summary>

在你的工作目录执行，`<SKILL>` 换成含 `SKILL.md` 的文件夹路径：

```bash
node "<SKILL>/scripts/new_project.mjs" --slug wanfeng --title 晚风 --format 4:3
node "<SKILL>/scripts/extract_lyrics.mjs" --input song.mp3 --start 0 --dur 15 --title 晚风 --artist 歌手 --out-dir pixel-mv-wanfeng/assets
# 编辑 pixel-mv-wanfeng/song.js 与 scenes.js
node pixel-mv-wanfeng/render.mjs lint        # 静态检查
node pixel-mv-wanfeng/render.mjs keyframes   # 关键帧分镜板
node pixel-mv-wanfeng/render.mjs full        # 成片 MP4
node pixel-mv-wanfeng/render.mjs cover       # 3:4 封面
```

镜头、角色、场景 API 见 [SKILL.md](pixel-mv-studio/SKILL.md)。验证安装可运行 `node "<SKILL>/scripts/smoke_test.mjs"`。

</details>

## 目录结构

```text
├── 00_新手必看_3步上手.md
├── PROMPTS.md              现成提示词
├── docs/images/            效果图
└── pixel-mv-studio/        Skill 本体
    ├── SKILL.md            AI 执行的完整流程与 API 速查
    ├── engine/             像素引擎：角色、场景、歌词、镜头、编码
    ├── scripts/            体检、建项目、提取与对齐歌词、自检
    ├── template/           可直接运行的 8 镜头示例
    └── tools/              可选：放自己的 FFmpeg
```

工作原理：Node.js + [`@napi-rs/canvas`](https://github.com/Brooooooklyn/canvas)（Skia）在低分辨率原生画布上逐帧绘制 → 整数倍放大 → 裸帧直接送进 FFmpeg。不启动浏览器，也不生成中间图片。

## 隐私说明

- **音视频默认只在本机处理。** 只有你明确要求云端识别并配置了自己的密钥，才会上传截取的音频片段。
- **查公开歌词**时只向 LRCLIB 发送歌名和歌手。对 AI 说「不要联网查歌」，或给脚本加 `--no-online`，即可关闭。
- **首次安装**会从 npm、PyPI 和语音模型站点下载依赖。
- 你对 AI 说的话，以及它读取的歌词和图片，会按你所用 AI 工具自己的规则处理；歌曲背景由它的联网搜索完成。

## 版权声明

- 代码以 [MIT License](LICENSE) 开源。第三方依赖遵循各自的许可证，其中 npm 自动安装的 FFmpeg 为 LGPL / GPL。
- 本仓库不包含任何音乐。展示图中的《晚风》是项目自带的示例，歌词为演示文本。
- 歌曲、歌词、视频的权利归原作者所有。请使用你有权使用的素材，发布时优先用平台曲库里的授权音乐。

## 参与

遇到问题欢迎提 [Issue](https://github.com/MQIMQ/pixel-mv-studio/issues)，附上 `node scripts/doctor.mjs` 的输出会更快定位（发之前请删掉其中的个人路径）。也欢迎 PR 新场景、新角色、新动作。

如果它帮你做出了喜欢的 MV，点个 ⭐ 让更多人看到。
