# Awesome AI Drama · AI 短剧 / 漫剧开源工具大全

[![Stars](https://img.shields.io/github/stars/DU8866-nice/awesome-ai-drama?style=flat-square)](https://github.com/DU8866-nice/awesome-ai-drama) [![Last commit](https://img.shields.io/github/last-commit/DU8866-nice/awesome-ai-drama?style=flat-square)](https://github.com/DU8866-nice/awesome-ai-drama/commits) [![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey?style=flat-square)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)

**简体中文** | [English](README.en.md)

从剧本、分镜、角色一致性、视频生成、配音口型到剪辑和合规发布，AI 短剧与漫剧全流程的开源工具精选。每个项目都标注了星标数和最近更新时间，数据每周自动刷新、按热度重新排序。

## 为什么做这份清单

AI 漫剧已经是短剧的主力：[澎湃号的一篇文章](https://www.thepaper.cn/newsDetail_forward_33483129)援引中国网络视听协会的数据称，2026 年一季度全行业上线微短剧约 12.8 万部，其中 AI 微短剧约 12.2 万部。开源社区里相关项目也在爆发，但散落在各处、良莠不齐。这里把**真正能用、仍在维护**的项目按制作流程整理好，并附上国内发布前必须知道的合规规定。

## 制作流程一览

```mermaid
flowchart TB
  subgraph P1 [前期]
    direction LR
    A[剧本 / 小说改编] --> B[分镜脚本] --> C[角色与场景资产] --> D[图生视频]
  end
  subgraph P2 [后期]
    direction LR
    E[配音与口型] --> F[配乐与音效] --> G[剪辑 · 字幕 · 超分] --> H[标识与备案后发布]
  end
  P1 --> P2
```

## 快速上手：选一条路线

| 路线 | 适合谁 | 推荐组合 |
|---|---|---|
| 零代码 | 想最快出片 | [即梦 AI](https://jimeng.jianying.com/) / [可灵 AI](https://kling.ai/) 出镜头 + [IndexTTS](https://github.com/index-tts/index-tts) 配音 + [VideoCaptioner](https://github.com/WEIFENG2333/VideoCaptioner) 字幕 |
| 一站式开源平台 | 想要完整工作台、可自部署 | [Toonflow](https://github.com/HBAI-Ltd/Toonflow-app) 或 [LocalMiniDrama](https://github.com/xuanyustudio/LocalMiniDrama)，接入自己的模型 Key |
| 全本地 | 有显卡、想控制每一步 | [ComfyUI](https://github.com/Comfy-Org/ComfyUI) + [Wan2.2](https://github.com/Wan-Video/Wan2.2) + [Qwen-Image](https://github.com/QwenLM/Qwen-Image) 做角色图 + [GPT-SoVITS](https://github.com/bilibili/GPT-SoVITS) + [InfiniteTalk](https://github.com/MeiGen-AI/InfiniteTalk) 对口型 |
| Agent 工作流 | 用 Claude Code / Codex 写剧本分镜 | [shuohao-skills](https://github.com/eternityspring/shuohao-skills) 或 [drama-skills](https://github.com/zenstory-ai/drama-skills) 出剧本和分镜，再交给任意视频模型 |

## 目录

- [快速上手：选一条路线](#快速上手选一条路线)
- [一站式短剧 / 漫剧创作平台](#一站式短剧--漫剧创作平台)
- [Agent Skills（剧本 · 分镜 · 提示词）](#agent-skills剧本--分镜--提示词)
- [开源视频生成模型](#开源视频生成模型)
- [角色一致性与图像生成 / 编辑](#角色一致性与图像生成--编辑)
- [配音 / TTS / 声音克隆](#配音--tts--声音克隆)
- [口型同步与对话视频](#口型同步与对话视频)
- [配乐与音效](#配乐与音效)
- [剪辑、字幕与后期](#剪辑字幕与后期)
- [解说、推文与短视频二创](#解说推文与短视频二创)
- [ComfyUI 生态](#comfyui-生态)
- [提示词与案例库](#提示词与案例库)
- [商用模型与平台（非开源）](#商用模型与平台非开源)
- [合规与发布（中国大陆）](#合规与发布中国大陆)
- [相关合集](#相关合集)
- [参与贡献](#参与贡献)

图例：🆕 近 90 天内新建　💤 超过一年没有更新　⭐ 星标数（2026-12-23 更新）

## 一站式短剧 / 漫剧创作平台

从小说或一句话创意出发，串起剧本、角色资产、分镜、出图出视频和成片的开源工作台，多数支持本地部署和自选模型。

| 项目 | 说明 | ⭐ | 最近更新 |
|---|---|---:|---|
| [Toonflow-app](https://github.com/HBAI-Ltd/Toonflow-app) | 短剧、漫剧制作平台，无限画布 + AI Agent + 可视化工作流，覆盖剧本、分镜、角色场景资产与图像视频生成，支持本地部署、MCP 和插件。 | 25.1k | 2026-12 |
| [huobao-drama](https://github.com/chatfire-AI/huobao-drama) | 火宝短剧，一句话生成完整短剧，从剧本到成片全自动。 | 18.6k | 2026-12 |
| [ArcReel](https://github.com/ArcReel/ArcReel) | Agent 驱动、可自部署的视频工作台，把小说和剧本转成角色、场景、道具资产、分镜、视频和剪映草稿，带跨镜头一致性和费用追踪。 | 7.8k | 2026-12 |
| [Jellyfish](https://github.com/Forget-C/Jellyfish) | 面向 AI 短剧的端到端生产工作台：剧本输入、结构化分镜、一致性管理、镜头准备、视频生成到导出。 | 7.8k | 2026-12 |
| [printfilm](https://github.com/yi1108/printfilm) | AI 短视频营销与 AI 短剧创作平台。 | 7.1k | 2026-12 |
| [dramaclaw](https://github.com/dramaclaw/dramaclaw) | 通用 AIGC 视频引擎，剧本到成片一条流水线，漫剧、广告、电商视频都能做。 | 5.6k | 2026-12 |
| [moyin-creator](https://github.com/MemeCalculate/moyin-creator) | 桌面端 AI 影视 / 短剧制作工具：剧本解析、角色设定绑定参考图、带镜头参数的分镜，批量出图出视频，已接入 Seedance 2.5。 | 4.9k | 2026-12 |
| [LocalMiniDrama](https://github.com/xuanyustudio/LocalMiniDrama) | 本地运行的 AI 短剧 / 漫剧生成工具，故事 → 分镜 → 视频，数据不出本机，已接入 Seedance 2。 | 2.7k | 2026-12 |
| [BigBanana-AI-Director](https://github.com/shuyu-labs/BigBanana-AI-Director) | 一站式 AI 短剧 / 漫剧导演平台，采用 Script-to-Asset-to-Keyframe 工作流控制角色一致性和镜头运动。 | 2.5k | 2026-12 |
| [open-ai-canvas](https://github.com/ddcat-ai/open-ai-canvas) | 影策，面向 AI 影视创作的无限画布工作台，管理剧本、角色场景和结构化分镜，带 3D 预演、多模态生成、素材库和时间线剪辑。 | 2.4k | 2026-12 |
| [ai_story](https://github.com/xhongc/ai_story) | AI 视频、AI 动漫、AI 短剧 / 漫剧自动化生成工具。 | 2.3k | 2026-12 |
| [aid-studio](https://github.com/shijue-aid/aid-studio) | AI 漫剧、短剧、电影与漫画创作平台，支持剧本、角色场景、智能分镜、出图出视频、配音和成片预览，可自部署。 | 2.1k | 2026-12 |
| [AIComicBuilder](https://github.com/LingyiChen-AI/AIComicBuilder) | 把剧本变成动态漫画视频，含 AI 角色设计、分镜和视频合成。 | 2.0k | 2026-04 |
| [ai-fusion-video](https://github.com/Stonewuu/ai-fusion-video) | 融光，基于 Agent 的全流程 AI 短剧 / 漫剧 / 视频创作平台（Java + AgentScope）。 | 1.9k | 2026-12 |
| [CozyClay](https://github.com/HaD0Yun/CozyClay) | 浏览器里的开源 3D 预演工具：搭场景、给角色排动作、设计机位和剪辑点（也可以让 Agent 按描述搭建），导出给 AI 视频模型用的参考视频和逐镜提示词，或整条时间线的深度视频；一条 npx 命令即可启动。 | 1.8k | 2026-12 |
| [LingGuo-Drama](https://github.com/LingGuoAI/LingGuo-Drama) | 灵果短剧 AI，一句话生成完整短剧或漫剧。 | 1.7k | 2026-08 |
| [ai-moive-studio](https://github.com/869413421/ai-moive-studio) | AICON，开源 AI 视频创作工作台：在无限画布上用自然语言助手搭建文本、图片、视频节点工作流，把小说和剧本拆成角色、分镜和关键帧再生成视频，也能按章节配图配音做解说视频，支持 Docker 自部署和自定义模型服务。 | 1.7k | 2026-12 |
| [lumenx](https://github.com/alibaba/lumenx) | 阿里开源的 LumenX Studio，把小说文本转成动态视频，打通剧本分析、角色定制、分镜绘制到视频合成。 | 1.6k | 2026-12 |
| [novanova-studio](https://github.com/Swayingleaves/novanova-studio) | Agent 驱动的全流程平台，集出图出视频、无限画布、小说转短剧、3D 导演台于一体。 | 1.3k | 2026-12 |
| [reveric](https://github.com/looplj/reveric) 🆕 | 幻界，Agent 驱动的桌面创作工作台，集小说与剧本编辑、分镜画布、3D 导演台和多轨剪辑于一体，模型用自己的 Key 接入。 | 1.2k | 2026-12 |
| [StoryGen-Atelier](https://github.com/0xsline/StoryGen-Atelier) | 分镜与视频生成工具，用 Gemini 写分镜和出关键帧、Veo 生成过渡镜头、ffmpeg 拼接成片。 | 1.1k | 2026-12 |
| [TypeTale](https://github.com/TypeTale/TypeTale) | 字字动画，免费的 AIGC 视频生成软件，主打 AI 短剧、AI 电影和小说推文。 | 945 | 2026-12 |
| [wind-comic](https://github.com/ChrisChen667788/wind-comic) | 多 Agent 流水线，一行文字生成短剧：剧本、电影感分镜、角色一致的视频，模型供应商可替换。 | 778 | 2026-12 |
| [TapCanvas](https://github.com/anymouschina/TapCanvas) | 面向 AI 影视和漫剧的 Agent 无限画布，剧本、角色场景、分镜、视频片段到成片都在一张画布上管理，有一键成片模式，可用 Docker 自部署并接入自己的模型 Key。 | 761 | 2026-12 |
| [Nomi](https://github.com/aqm857886159/Nomi) | 本地优先的 AI 视频工作台，可接任意模型或本地 ComfyUI，让 Claude Code / Codex 通过 MCP 来执导，输出可编辑的时间线初剪。 | 717 | 2026-12 |
| [Open-AI-Micro-Drama-Generator](https://github.com/Anil-matcha/Open-AI-Micro-Drama-Generator) | 多 Agent 微短剧生成器，编剧 → 分镜 → 关键帧 → 视频。 | 630 | 2026-11 |
| [CineGen-ShortDrama](https://github.com/UllrAI/CineGen-ShortDrama) | AI 导演系统，生成漫剧、动漫、短剧、解说漫和动态漫。 | 602 | 2026-09 |
| [director-desk](https://github.com/mangfufu/director-desk) | AI 短剧三维预演工具：用白模搭场景、安排角色走位、设计多机位路径和希区柯克变焦、手持抖动等运镜，批量导出参考视频和每场的视频提示词，内置 AI 助手，也能让 MCP Agent 直接改工程。 | 594 | 2026-12 |
| [AI-Canvas-tauri](https://github.com/Tenney95/AI-Canvas-tauri) | 免费轻量的 AI 无限画布，支持短剧剧本、角色、分镜、出图出视频和剪辑，集成 ComfyUI、Agent、MCP。 | 505 | 2026-12 |
| [novelvids](https://github.com/Anning01/novelvids) | AI 漫剧与短剧创作工作台，覆盖故事创作、角色资产、分镜和出图出视频，支持本地部署。 | 439 | 2026-12 |
| [Kinema](https://github.com/chillzhuang/Kinema) | 由 Codex、Claude Code 驱动的影像智能体，管理章节与分镜规划、角色场景道具资产，直到成片。 | 241 | 2026-11 |

## Agent Skills（剧本 · 分镜 · 提示词）

装进 Claude Code、Codex、DeepSeek Harness 等智能体就能用的技能包，适合已有出图出视频渠道、想让 AI 写剧本和分镜的人。

| 项目 | 说明 | ⭐ | 最近更新 |
|---|---|---:|---|
| [seedance-2.0](https://github.com/Emily2040/seedance-2.0) | 围绕 Seedance 2.0 的完整制作流程（剧本、分镜、提示词到成片）。 | 8.7k | 2026-10 |
| [shuohao-skills](https://github.com/eternityspring/shuohao-skills) | AI 短剧制作 Skill：拆角色、排大纲、出场景与道具设定、写剧本、切分镜。 | 7.9k | 2026-12 |
| [drama-skills](https://github.com/zenstory-ai/drama-skills) | 小说改剧本、角色三视图、分镜脚本、生图生视频提示词和成片审片。 | 6.2k | 2026-12 |
| [seedance2-skill](https://github.com/dexhunter/seedance2-skill) | 为 Seedance 2.0 写出高质量视频提示词的 Skill。 | 4.7k | 2026-09 |
| [manju-laoli-skill](https://github.com/lixiaoxiao9888-create/manju-laoli-skill) | 漫剧全流程套装：一个总控技能调度多个子技能，覆盖画风设定、剧本、资产、分镜、提示词和质检。 | 4.1k | 2026-12 |
| [Seedance2-Storyboard-Generator](https://github.com/liangdabiao/Seedance2-Storyboard-Generator) | 把小说或故事转成多集视频剧本和分镜，针对 Seedance 2.0 设计。 | 3.1k | 2026-12 |
| [seedance-prompt-skill](https://github.com/songguoxs/seedance-prompt-skill) | 生成 Seedance 2.0 视频提示词的 Skill。 | 3.1k | 2026-02 |
| [short-drama](https://github.com/0xsline/short-drama) | 短剧剧本创作 Skill，从选题立项、分集撰写到质量自检、合规审核和出海。 | 1.8k | 2026-04 |
| [ai-manju-skills](https://github.com/zhanghao123vip/ai-manju-skills) 🆕 | 21 个题材的 AI 漫剧全流程 Skill，一句点子生成企划、资产提示词、分集剧本、分镜和视频提示词。 | 1.2k | 2026-11 |
| [oh-story-dsh](https://github.com/zenstory-ai/oh-story-dsh) | DeepSeek Harness 创作插件，短剧漫剧工作台按集维护剧本、视觉设定、分镜和图片 / 视频提示词，在无限画布上管理参考图、关键帧和片段，配好 Key 后可调用 Seedance、MiniMax H3 等接口生成并合成成片；另有网文、小说改游戏和视频解说工作台。 | 941 | 2026-12 |
| [short-drama-factory](https://github.com/lixiaoxiao9888-create/short-drama-factory) | 面向抖音 / 红果的工业化短剧编剧系统，把一句创意或一部网文改成 60 至 100 集的分集剧本。 | 862 | 2026-12 |
| [screen-creative-skills](https://github.com/VanGong1999/screen-creative-skills) | 31 个影视策划与评估 Skill：IP 改编、题材提炼、人物小传、拉片分析、大纲生成。 | 565 | 2026-12 |
| [OnlyShot](https://github.com/A-cat-with-carrots/OnlyShot) | 一句话 → 剧本、分镜、分镜图、视频、剪辑五步出短剧，集成即梦 / Seedance。 | 468 | 2026-11 |
| [Micro-Drama-Skills](https://github.com/zhaihao118/Micro-Drama-Skills) | 用 Claude Skills 串起剧本、角色设计、分镜生成到视频提交的短剧自动化流程。 | 357 | 2026-02 |
| [story-shot-agent](https://github.com/neopen/story-shot-agent) | 剧本分镜智能体，把任意格式剧本拆成镜头片段并生成跨片段一致的视频提示词。 | 259 | 2026-12 |
| [Wan-skills](https://github.com/Wan-Video/Wan-skills) | 万相官方 Agent Skills，让智能体直接调用 Wan 的生成能力。 | 85 | 2026-04 |

## 开源视频生成模型

可以下载权重本地跑或接进 ComfyUI 的视频模型。显存不够时可以先用各自的云端 API 或 RunningHub 这类云端 ComfyUI。

| 项目 | 说明 | ⭐ | 最近更新 |
|---|---|---:|---|
| [Open-Sora](https://github.com/hpcaitech/Open-Sora) | Open-Sora，面向所有人的高效开源视频生成。 | 30.0k | 2026-04 |
| [Wan2.2](https://github.com/Wan-Video/Wan2.2) | 阿里万相 Wan2.2，开源大规模视频生成模型，文生视频、图生视频都支持。 | 20.6k | 2026-09 |
| [Wan2.1](https://github.com/Wan-Video/Wan2.1) | 万相 Wan2.1，上一代开源视频模型，社区工作流和 LoRA 资源丰富。 | 17.8k | 2026-03 |
| [FramePack](https://github.com/lllyasviel/FramePack) 💤 | 让视频扩散在消费级显卡上也能跑长视频的框架。 | 17.6k | 2025-10 |
| [HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) | 腾讯混元视频生成框架。 | 13.0k | 2026-10 |
| [MiniMax-H3](https://github.com/MiniMax-AI/MiniMax-H3) | MiniMax 开放权重的音视频联合生成模型，支持文生视频、首尾帧和参考图 / 视频 / 音频生成，输出带立体声的 4 至 15 秒视频。 | 12.9k | 2026-10 |
| [LTX-Video](https://github.com/Lightricks/LTX-Video) | LTX-Video，速度快的开源视频模型。 | 11.8k | 2026-11 |
| [LTX-2](https://github.com/Lightricks/LTX-2) | LTX-2 系列音视频联合生成模型（当前推荐 LTX-2.5），含对白重配（DubIt）、片段重生成（Retake）等管线，附 LoRA / IC-LoRA 训练工具。 | 10.8k | 2026-11 |
| [Sana](https://github.com/NVlabs/Sana) | NVIDIA SANA 系列代码库，含 SANA-Video 2.0（5B，720p 文生视频和文图生视频，有 4 步预览版）和 SANA-Video 2.5（16B，由文本生成 5 至 15 秒、带同步立体声的 768p 视频）；2.5 生成 5 秒约需 46 GB 显存，少步数模型沿用 MiniMax H3 社区许可。 | 10.1k | 2026-12 |
| [SkyReels-V2](https://github.com/SkyworkAI/SkyReels-V2) | 昆仑天工 SkyReels-V2，支持无限时长的影视级视频生成。 | 7.9k | 2026-01 |
| [HunyuanVideo-1.5](https://github.com/Tencent-Hunyuan/HunyuanVideo-1.5) | 混元视频 1.5，轻量版视频生成模型。 | 4.6k | 2026-04 |
| [MAGI-1](https://github.com/SandAI-org/MAGI-1) | 自回归大规模视频生成，可逐段续写。 | 3.8k | 2026-06 |
| [h3-ncnn-vulkan](https://github.com/nihui/h3-ncnn-vulkan) 🆕 | MiniMax H3 的 ncnn 实现，单个可执行文件通过 Vulkan 在 NVIDIA、AMD、Intel 和苹果显卡上推理，不依赖 CUDA、PyTorch 和 Python，支持文生、首尾帧和多参考生成带立体声的视频，以及 LoRA 和权重流式加载。 | 2.9k | 2026-12 |
| [Helios](https://github.com/PKU-YuanGroup/Helios) | 实时长视频生成模型。 | 2.3k | 2026-11 |
| [HunyuanVideo-I2V](https://github.com/Tencent-Hunyuan/HunyuanVideo-I2V) | 基于混元视频的可定制图生视频模型。 | 1.9k | 2026-04 |
| [MovieRoll](https://github.com/Tencent-Hunyuan/MovieRoll) 🆕 | 腾讯混元 MovieRoll 长视频生成框架，基于混元视频 1.5，用一条提示词或按顺序排列的多个事件提示词在一个连续镜头里生成最长约 60 秒的 480p 视频，支持文生和图生视频；完整推理约需 96 GB 显存，暂不支持消费级显卡和 ComfyUI。 | 976 | 2026-12 |
| [SkyReels-V3](https://github.com/SkyworkAI/SkyReels-V3) | SkyReels V3 多模态视频生成模型。 | 619 | 2026-01 |
| [kandinsky-6](https://github.com/kandinskylab/kandinsky-6) 🆕 | Kandinsky 6.0 Video，3B 和 29B 两个尺寸的开源音视频联合生成模型，文生或图生 5 秒带同步音频（含口型）的视频，支持 Diffusers 和 ComfyUI。 | 368 | 2026-12 |
| [hyperflow-h3-flash](https://github.com/Video-Rebirth/hyperflow-h3-flash) 🆕 | HyperFlow H3 Flash，把 MiniMax H3 压缩到约 14B 参数，4 至 8 步生成带立体声的视频，支持文生、首尾帧和多参考生成；提供 INT8 和 GGUF 权重（Q4 约 9 GB，24 GB 显卡可跑）和 ComfyUI 节点，权重沿用 MiniMax H3 社区许可。 | 276 | 2026-11 |

## 角色一致性与图像生成 / 编辑

漫剧最头疼的是"同一个角色每张图都长得不一样"。先用这些模型做稳定的角色设定图和关键帧，再拿去图生视频。

| 项目 | 说明 | ⭐ | 最近更新 |
|---|---|---:|---|
| [Qwen-Image](https://github.com/QwenLM/Qwen-Image) | 通义千问图像模型，擅长复杂文字渲染和精确图像编辑，中文海报、字幕画面友好。 | 8.6k | 2026-02 |
| [OmniGen2](https://github.com/VectorSpaceLab/OmniGen2) | 统一的多模态生成与编辑模型。 | 4.1k | 2026-03 |
| [H3-Character-Sheet-Designer](https://github.com/ukr8b3g-cmyk/H3-Character-Sheet-Designer) 🆕 | ComfyUI 节点包，借助 MiniMax H3 的参考图输入，把一张角色图扩展成多视角设定图（头部、全身、服装正背面、手脚等最多 13 个视图）。 | 727 | 2026-12 |
| [MiniMax-H3-Image](https://github.com/MiniMax-AI/MiniMax-H3-Image) 🆕 | MiniMax 开放权重的图像生成与编辑模型，同一个模型支持文生图和最多 16 张参考图的多图编辑，直接输出约 1600 万像素的图，附 ComfyUI 工作流。 | 584 | 2026-11 |

## 配音 / TTS / 声音克隆

给角色配音、做旁白。多角色对白可以重点看 MOSS-TTSD、VibeVoice 这类对话合成模型。

| 项目 | 说明 | ⭐ | 最近更新 |
|---|---|---:|---|
| [GPT-SoVITS](https://github.com/bilibili/GPT-SoVITS) | 1 分钟语音就能训练出可用的声音模型，中文社区使用广泛。 | 65.3k | 2026-11 |
| [VibeVoice](https://github.com/microsoft/VibeVoice) | 微软开源语音模型，支持长篇多说话人语音合成。 | 57.9k | 2026-10 |
| [fish-speech](https://github.com/fishaudio/fish-speech) | Fish Speech 开源 TTS，中英日等多语言。 | 34.3k | 2026-12 |
| [index-tts](https://github.com/index-tts/index-tts) | B 站开源的 IndexTTS，工业级可控的零样本 TTS。 | 25.6k | 2026-09 |
| [CosyVoice](https://github.com/QwenAudio/CosyVoice) | 通义 CosyVoice 多语言语音生成，推理、训练、部署全套。 | 24.9k | 2026-12 |
| [F5-TTS](https://github.com/SWivid/F5-TTS) | 基于 Flow Matching 的零样本 TTS。 | 15.8k | 2026-12 |
| [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS) | 通义 Qwen3-TTS，支持流式合成、自由描述音色设计和声音克隆。 | 15.4k | 2026-03 |
| [higgs-audio](https://github.com/boson-ai/higgs-audio) | Boson AI 的文本-音频基础模型，表现力强。 | 8.4k | 2026-12 |
| [MegaTTS3](https://github.com/bytedance/MegaTTS3) | 字节 MegaTTS 3，中英零样本语音合成。 | 6.1k | 2026-06 |
| [yovoice](https://github.com/leemysw/yovoice) | 本地离线的音频创作桌面应用（macOS / Windows / Linux，基于 audio.cpp）：零样本声音克隆、按描述设计音色、调情绪语气，可导入文本或字幕给每句台词分配角色逐句配音，另有转写字幕和 ACE-Step / YuE2 歌曲生成，带 MCP；部分模型权重仅限非商用。 | 2.6k | 2026-12 |
| [FireRedTTS3](https://github.com/FireRedTeam/FireRedTTS3) | FireRedTTS3，24 种语言和 21 种中文方言的零样本声音克隆，Instruct 版可按文字描述设计音色并编辑语音（README 注明克隆功能仅供学术研究）。 | 1.7k | 2026-09 |
| [AuK](https://github.com/Tencent-Hunyuan/AuK) | 腾讯混元 AuK 语音基础模型，零样本和指令式 TTS 之外，还能替换、插入、删除已录台词里的字词，调整语速、音高和情绪，带 ComfyUI 节点。 | 1.7k | 2026-12 |
| [MOSS-TTSD](https://github.com/OpenMOSS/MOSS-TTSD) | 多说话人长对话合成，零样本克隆，适合角色对白。 | 1.4k | 2026-12 |
| [Ming-3.0-tts](https://github.com/inclusionAI/Ming-3.0-tts) 🆕 | Ming-3.0-tts 语音合成模型，支持中英日韩等语言和四川话、粤语，可声音克隆、用文字描述设计音色、按情绪标签合成，tiny 版还能生成多人对话。 | 752 | 2026-11 |
| [ZONOS3-Mini](https://github.com/Zyphra/ZONOS3-Mini) 🆕 | Zyphra 的 ZONOS3-Mini 多语种 TTS，覆盖含中文在内的 43 种语言，零样本声音克隆，可调情绪、口音、语速和逐词重音，提供 PyTorch、MLX、ggml 和浏览器 WebGPU 等本地运行方式。 | 479 | 2026-12 |

## 口型同步与对话视频

让角色张嘴说台词。InfiniteTalk / MultiTalk 支持长时长和多人对话，LivePortrait 适合表情驱动。

| 项目 | 说明 | ⭐ | 最近更新 |
|---|---|---:|---|
| [LivePortrait](https://github.com/KlingAIResearch/LivePortrait) | 可灵团队的 LivePortrait，让静态人像动起来、驱动表情。 | 19.9k | 2026-06 |
| [InfiniteTalk](https://github.com/MeiGen-AI/InfiniteTalk) | 不限时长的说话视频生成，支持图生视频和视频生视频。 | 8.6k | 2026-05 |
| [Sonic](https://github.com/jixiaozhong/Sonic) | 关注全局音频感知的人像动画。 | 3.3k | 2026-12 |
| [MultiTalk](https://github.com/MeiGen-AI/MultiTalk) | 音频驱动的多人对话视频生成。 | 3.1k | 2026-05 |
| [fantasy-talking](https://github.com/Fantasy-AMAP/fantasy-talking) | 动作连贯的说话人像生成。 | 1.6k | 2026-12 |
| [echomimic_v3](https://github.com/antgroup/echomimic_v3) | 蚂蚁 EchoMimic V3，1.3B 参数的多模态人体动画。 | 1.2k | 2026-03 |
| [ComplexSync](https://github.com/Playmate111/ComplexSync) 🆕 | 趣丸科技的 ComplexSync（WACV 2027）视频对口型模型：保留原视频人物外观，按新音频重新生成嘴部，面向复杂画面；开源推理代码和 12 步、1 步两个权重，1 步版额外做了遮挡修复、速度快约一个数量级。 | 677 | 2026-12 |
| [X-Dub](https://github.com/KlingAIResearch/X-Dub) | 可灵团队的 X-Dub，无需遮罩的视频对口型：给已有视频里的人物换一段音频并重新生成嘴型，目前只支持单人画面。 | 249 | 2026-08 |

## 配乐与音效

背景音乐、主题曲和拟音音效。MMAudio、ThinkSound 可以直接根据画面生成音效。

| 项目 | 说明 | ⭐ | 最近更新 |
|---|---|---:|---|
| [ACE-Step-1.5](https://github.com/ACE-Music/ACE-Step-1.5) | 本地音乐生成模型，支持 Mac、AMD、Intel 和 CUDA。 | 16.5k | 2026-12 |
| [YuE](https://github.com/multimodal-art-projection/YuE) | YuE / YuE2 整首歌曲生成，支持零样本翻唱和音乐编辑。 | 14.1k | 2026-11 |
| [ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) 🆕 | ACE Music V1 Flash 本地歌曲生成：根据描述和可选歌词生成最长 10 分钟、30 种语言的 48 kHz 立体声歌曲或纯音乐，边生成边播放，最低 8 GB 显存，可先写可编辑的乐谱，也能翻唱、分轨和转 MIDI；代码 Apache-2.0，权重为社区许可。 | 7.8k | 2026-12 |
| [ace-step-ui](https://github.com/fspecii/ace-step-ui) | ACE-Step 1.5 的图形界面，免费本地生成音乐。 | 5.4k | 2026-06 |
| [heartlib](https://github.com/HeartMuLa/heartlib) | HeartMuLa 开源音乐生成模型。 | 3.9k | 2026-12 |
| [MMAudio](https://github.com/hkchengrex/MMAudio) | 根据视频生成匹配的音频。 | 2.5k | 2026-02 |
| [ThinkSound](https://github.com/QwenAudio/ThinkSound) | 通义 ThinkSound，用思维链从任意模态生成音频，可给画面配音效。 | 1.4k | 2026-12 |

## 剪辑、字幕与后期

出片以后的最后一公里：识别字幕、翻译出海、超分辨率、补帧和剪辑。

| 项目 | 说明 | ⭐ | 最近更新 |
|---|---|---:|---|
| [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) 💤 | 通用的图像 / 视频超分辨率修复（较老，仍很常用）。 | 38.3k | 2024-08 |
| [faster-whisper](https://github.com/SYSTRAN/faster-whisper) | 更快的 Whisper 语音识别，做字幕的基础组件。 | 27.7k | 2026-12 |
| [whisperX](https://github.com/m-bain/whisperX) | 带词级时间戳和说话人分离的语音识别。 | 27.1k | 2026-11 |
| [video2x](https://github.com/k4yt3x/video2x) | 基于机器学习的视频超分和补帧。 | 23.2k | 2026-03 |
| [pyvideotrans](https://github.com/jianchang512/pyvideotrans) | 视频翻译，自动配音并嵌入字幕，适合短剧出海。 | 20.2k | 2026-12 |
| [VideoLingo](https://github.com/Huanshere/VideoLingo) | Netflix 级字幕切分、翻译、对齐，还能配音，一键全自动。 | 19.8k | 2026-12 |
| [Waifu2x-Extension-GUI](https://github.com/AaronFeng753/Waifu2x-Extension-GUI) | 视频 / 图片 / GIF 超分和补帧图形工具，集成 Real-ESRGAN、Real-CUGAN、RIFE 等，动漫画面效果好。 | 17.4k | 2026-12 |
| [VideoCaptioner](https://github.com/WEIFENG2333/VideoCaptioner) | 卡卡字幕助手，基于大模型做字幕生成、断句、校正和翻译。 | 16.9k | 2026-09 |
| [shotcut](https://github.com/mltframework/shotcut) | 跨平台开源视频剪辑软件。 | 16.0k | 2026-12 |
| [SmartSub](https://github.com/buxuku/SmartSub) | 视频转字幕、翻译、AI 配音与声音克隆、字幕烧录的一站式桌面工具。 | 6.4k | 2026-12 |
| [SeedVR](https://github.com/ByteDance-Seed/SeedVR) | 字节 SeedVR / SeedVR2，基于扩散模型的视频修复和超分。 | 1.5k | 2026-01 |
| [Practical-RIFE](https://github.com/hzwer/Practical-RIFE) | 实用的视频补帧，提升流畅度。 | 1.1k | 2026-08 |
| [CutVoke](https://github.com/frankShan001/CutVoke) | 本地运行的开源剪辑软件（预览版），Claude Code、Codex 等 Agent 可通过 MCP 或 CLI 在多轨时间线上粗剪、加字幕，人再在同一个桌面应用里精修。 | 77 | 2026-12 |

## 解说、推文与短视频二创

不做完整剧情，而是做影视解说、小说推文、高光切片的路线。

| 项目 | 说明 | ⭐ | 最近更新 |
|---|---|---:|---|
| [MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | 输入主题或关键词，一键生成高清短视频。 | 150.4k | 2026-12 |
| [NarratoAI](https://github.com/linyqh/NarratoAI) | 用大模型一键生成解说并剪辑视频，适合影视和短剧解说。 | 12.2k | 2026-10 |
| [YouDub-Desktop](https://github.com/liuzhao1225/YouDub-Desktop) | 视频翻译配音桌面工具（原 YouDub-webui）：语音识别、字幕翻译、逐句声音克隆、人声分离和混音渲染。 | 6.0k | 2026-12 |
| [sielmi](https://github.com/Agions/sielmi) | 剧枢，多智能体影视叙事与解说平台，可与剪映草稿互通。 | 479 | 2026-12 |
| [AI_novel](https://github.com/tyxben/AI_novel) | AI 创意工坊：多 Agent 长篇小说写作，并能把章节转成带角色定妆和多角色配音的 9:16 推文漫剧、多角色广播剧，也能一句灵感直接出短视频，提供 Web UI、CLI 和 MCP。 | 280 | 2026-12 |

## ComfyUI 生态

本地方案的核心。大多数开源视频、配音、口型模型都有 ComfyUI 节点。

| 项目 | 说明 | ⭐ | 最近更新 |
|---|---|---:|---|
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | 节点式扩散模型界面与后端，本地 AIGC 的事实标准。 | 152.6k | 2026-12 |
| [ComfyUI-WanVideoWrapper](https://github.com/kijai/ComfyUI-WanVideoWrapper) | 在 ComfyUI 里使用万相等视频模型的封装节点。 | 6.9k | 2026-11 |
| [FreeVideo](https://github.com/FlashML-org/FreeVideo) | 在自己电脑上跑 MiniMax H3 的本地方案，以 ComfyUI 插件加桌面安装包提供，按显卡自动选择精度和显存策略，最低约 8 GB 显存（需 RTX 30 系及以上 N 卡，Mac 为预览版）。 | 6.5k | 2026-12 |
| [ComfyUI-LTXVideo](https://github.com/Lightricks/ComfyUI-LTXVideo) | Lightricks 官方 ComfyUI 节点和示例工作流，用于 LTX-2 / LTX-2.3 音视频生成，带姿态、深度、镜头运动等 IC-LoRA 控制和放大模型。 | 4.3k | 2026-11 |
| [ComfyUI-VideoHelperSuite](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite) | 视频加载、合成、导出等常用视频节点。 | 2.0k | 2026-12 |
| [ComfyUI-Frame-Interpolation](https://github.com/Fannovel16/ComfyUI-Frame-Interpolation) | ComfyUI 补帧节点。 | 1.1k | 2026-12 |
| [comfyui-AICG3D](https://github.com/JGRFW/comfyui-AICG3D) | ComfyUI 本地短剧工作台插件，支持长视频生成。 | 863 | 2026-12 |
| [ComfyUI-H3-FaceRefine](https://github.com/Carasibana/ComfyUI-H3-FaceRefine) | ComfyUI 节点包，逐帧跟踪 MiniMax H3 视频里的小脸，裁切放大后用 H3 重绘再贴回原片，改善远景、全景镜头里的人脸质量。 | 700 | 2026-12 |
| [ComfyUI-H3-Continuity-Studio](https://github.com/KadoBOT/ComfyUI-H3-Continuity-Studio) 🆕 | ComfyUI 节点包，把 MiniMax H3 变成多镜头时间线：把前面片段的画面记忆带进后续镜头（换场景、换机位后也能延续），带俯视场景图、非破坏性剪辑、按区间局部重生成和故事写作辅助，另有抑制长链生成色偏的保护节点。 | 245 | 2026-12 |

## 提示词与案例库

抄作业专区。

| 项目 | 说明 | ⭐ | 最近更新 |
|---|---|---:|---|
| [rea-video](https://github.com/JuneYaooo/rea-video) 🆕 | 逐镜头拆解任意视频，判断每个镜头是实拍、AI 生成还是代码制作，为 AI 镜头反推提示词并给出复刻方案，输出 HTML 报告和供 Agent 读取的 VIDEO.md；README 提醒只学结构，不要搬运他人素材。 | 21.2k | 2026-12 |
| [awesome-image-video-prompts](https://github.com/ai-boost/awesome-image-video-prompts) | 主流图像 / 视频模型的可复制提示词，附真实输出和出处。 | 3.7k | 2026-12 |
| [ZeroLu/awesome-seedance](https://github.com/ZeroLu/awesome-seedance) | Seedance 2.0 高质量提示词与资源，覆盖电影、动漫、广告等场景。 | 2.9k | 2026-12 |
| [LearnPrompt/awesome-seedance](https://github.com/LearnPrompt/awesome-seedance) | 有出处可查的 Seedance 提示词库，带跨模型复测和模板，中英日三语。 | 2.9k | 2026-12 |

## 商用模型与平台（非开源）

不想折腾本地部署时最快的出片方式。功能和价格变化快，以官网为准。

| 平台 | 说明 |
|---|---|
| [即梦 AI](https://jimeng.jianying.com/) | 字节跳动出品，集成 Seedream 生图和 Seedance 视频模型。 |
| [可灵 AI](https://kling.ai/) | 快手出品的视频生成平台。 |
| [海螺 AI](https://hailuoai.com/) | MiniMax 出品，以视频生成为核心。 |
| [Vidu](https://www.vidu.cn/) | 生数科技出品，支持参考生视频、文生视频和图生视频。 |
| [万相（阿里云百炼 API）](https://help.aliyun.com/zh/model-studio/video-generate-edit-model/) | 阿里万相视频模型的官方 API，含文生视频、图生视频、参考生视频、视频编辑和数字人。 |
| [PixVerse](https://pixverse.ai/) | 爱诗科技出品的视频生成平台。 |
| [RunningHub](https://www.runninghub.ai/) | 云端 ComfyUI，不用本地显卡也能跑开源视频工作流，可通过 API 调用。 |

## 合规与发布（中国大陆）

> 以下为公开规定的摘要，方便快速了解，不构成法律意见。具体要求以原文和平台规则为准。

- **[《人工智能生成合成内容标识办法》](https://www.cac.gov.cn/2025-03/14/c_1743654684782215.htm)**：国家网信办等四部门发布，2025 年 9 月 1 日起施行。AI 生成的视频、音频需要添加显式标识和元数据隐式标识，不得恶意删除或篡改标识。
- **[《微短剧发展管理办法》（国家广播电视总局令第 16 号）](https://www.news.cn/legal/20260731/4b8eea40226644d0a347c72ea1b21b75/c.html)**：2026 年 9 月 1 日起施行，按投资额度、题材把微短剧分为三类，分类实行备案公示和发行许可。
- **[《管理提示（AI 微短剧分类分层标准）》](https://m.163.com/dy/article/L0B868QC053469RG.html)**：广电总局网络视听司 2026 年 6 月 25 日发布、7 月 1 日起施行：投资 80 万元及以上或涉及特殊题材为"重点"，30 至 80 万元一般题材为"普通"，不足 30 万元一般题材为"其他"。（链接为央视新闻稿件转载）

## 相关合集

| 项目 | 说明 | ⭐ | 最近更新 |
|---|---|---:|---|
| [awesome-short-drama-skills](https://github.com/UnderleveledBuilder/awesome-short-drama-skills) 🆕 | AI 短剧 · 漫剧 Skill 精选（只收技能包）。 | 3.7k | 2026-12 |
| [awesome-ai-media-cn](https://github.com/JuneYaooo/awesome-ai-media-cn) | AI 视频制作与自媒体运营工具合集。 | 486 | 2026-12 |
| [awesome-ai-video](https://github.com/zhaotoday/awesome-ai-video) | AI 视频生产资源索引。 | 92 | 2026-12 |

## 参与贡献

欢迎推荐项目或纠错：[提交 Issue](https://github.com/DU8866-nice/awesome-ai-drama/issues/new/choose)，或者修改 [`data/tools.yaml`](data/tools.yaml) 后提 PR，详见 [贡献指南](CONTRIBUTING.md)。README 由脚本生成，请不要直接改它。

## Star 趋势

[![Star History Chart](https://api.star-history.com/svg?repos=DU8866-nice/awesome-ai-drama&type=Date)](https://star-history.com/#DU8866-nice/awesome-ai-drama&Date)

## 许可

[CC0 1.0](LICENSE)：本清单内容放弃版权，可自由使用。各项目的许可证以其仓库为准。
