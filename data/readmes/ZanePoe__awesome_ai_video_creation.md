🌐 **English** · [简体中文](locales/zh/README.md) · [Español](locales/es/README.md) · [हिन्दी](locales/hi/README.md) · [Français](locales/fr/README.md)

# awesome_ai_video_creation

**Curated open-source AI video generation, editing, agentic production, code-to-video, digital presenters, ComfyUI workflows, media CLIs, and benchmarks — with evidence-linked descriptions and reproducible GitHub maintenance rankings.**

This directory covers the full pipeline: licensed media acquisition, script and shot planning, image/video generation, digital humans, timeline editing, subtitles and voiceover, motion graphics, quality checks, and export. Models, workbenches, Skills, CLIs and benchmarks are categorized separately.

[Category index](#category-index) · [Project details](docs/projects.md) · [CLI comparison](docs/cli-comparison.md) · [Rankings](docs/rankings.md) · [Research log](docs/research.md) · [Contributing](CONTRIBUTING.md)

```mermaid
flowchart LR
    A[Topic / Script / Media] --> B[Shot planning / Storyboard]
    B --> C[Live footage / Generative models / Code motion]
    C --> D[Timeline / Subtitles / Voiceover / Music]
    D --> E[Review / QC / Repair]
    E --> D
    E --> F[Export / Release package]
```

The first release provides a verifiable ecosystem map; it does not claim to cover every video model, commercial API or traditional NLE plugin.

## Jump to a category

[Video editors and production workbenches](#video-editors-and-production-workbenches) · [Agent video production and automation](#agent-video-production-and-automation) · [Knowledge shorts, clipping and explainers](#knowledge-shorts-clipping-and-explainers) · [Agent Skills, MCP and editing tools](#agent-skills-mcp-and-editing-tools) · [Code-to-video and motion graphics](#code-to-video-and-motion-graphics) · [Animation, 3D and coding building blocks](#animation-3d-and-coding-building-blocks) · [ComfyUI and open-source video generation](#comfyui-and-open-source-video-generation) · [Digital humans, portrait animation and lip sync](#digital-humans-portrait-animation-and-lip-sync) · [Download, capture, transcoding and media CLIs](#download-capture-transcoding-and-media-clis) · [Benchmarks, research and external indexes](#benchmarks-research-and-external-indexes) · [Historical and restricted versions](#historical-and-restricted-versions)

## Current coverage

**127 projects, of which 22 are user-reference projects and 105 were added in this round.** Feature verification: 2026-12-03; metrics snapshot: `2026-12-22T09:20:54+00:00` (UTC).

Within each category, projects are first tiered by maintenance status, then ranked by a blend of stars (40%), 90-day default-branch commits (35%) and recency of the last commit (25%). The maintenance score does not represent final-video quality, model capability, copyright safety or production readiness.

## Active core projects at a glance

Shows only core candidates with a verified open license and commits in the last 90 days; restricted-license projects, base models, research benchmarks and adjacent tools are excluded from this table.

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score |
| --- | --- | --- | --- | --- | --- |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | HTML/CSS/JS-based code video and agent skill ecosystem, migratable from Remotion with frame-by-frame verification. | 111,745 | 4,887 | 2026-12-22 | 100.0 |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | Multi-pipeline video production system for coding agents covering research, scripts, assets, voiceover, subtitles and rendering. | 90,325 | 274 | 2026-12-18 | 95.3 |
| [Concat](https://github.com/jub0t/Concat) | Local-first cross-platform multitrack editor with subtitles, TTS, background removal, keyframes, effects and 4K export. | 29,081 | 1,316 | 2026-12-18 | 94.7 |
| [FFmpeg Skill](https://github.com/kajisho5/ffmpeg-skill) | CLI and MCP giving coding agents local FFmpeg cutting, subtitles, format export and output checks. | 18,470 | 880 | 2026-12-22 | 94.1 |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | Feature-rich command-line audio/video downloader supporting a large number of sites. | 217,429 | 162 | 2026-12-22 | 93.7 |
| [OpenMotion](https://github.com/nexu-io/openmotion) | Reference-video cloning and branded motion workbench for local coding agents, with Motion.md, a visual timeline and MP4 export. | 20,611 | 948 | 2026-12-19 | 93.6 |
| [EffectCraft](https://github.com/storytold/effectcraft) | An open-source motion-design and compositing studio written entirely in Rust, with keyframes, 308 effects, layer styles, expressions, 3D cameras and lighting, and a render queue; it runs natively on macOS, Windows and Linux, as well as in a browser. | 10,059 | 7,846 | 2026-12-22 | 92.0 |
| [OpenFilm](https://github.com/openfilm/openfilm) | Lets coding agents create, inspect, edit and render videos in code, with an editable interface. | 11,068 | 411 | 2026-12-22 | 91.2 |
| [cinetic](https://github.com/Leonxlnx/cinetic) | A skill that lets a coding agent direct short films, with a Remotion component kit, kinetic typography, real brand icons and sound effects aligned to transients for release videos, update videos and motion-design segments. | 9,656 | 1,209 | 2026-12-19 | 91.2 |
| [Jellyfish](https://github.com/Forget-C/Jellyfish) | AI short-drama production workbench covering script breakdown, storyboards, character and scene asset management, shot generation and export. | 7,746 | 2,362 | 2026-12-15 | 89.2 |
| [Clypra](https://github.com/AIEraDev/Clypra) | Rust/Tauri/React hardware-accelerated cross-platform video editor. | 3,418 | 1,035 | 2026-12-22 | 88.3 |
| [Agent Video Toolkit](https://github.com/digitalsamba/agent-video-toolkit) | Skills, templates, commands and tools for Claude Code covering scripts, voiceover, music, image and video generation, QA, rendering and publishing, portable to Codex and Kiro CLI. | 3,121 | 1,031 | 2026-12-22 | 87.9 |

## Category index

`★User reference` marks projects provided directly by the user. Models, editors, Skills, CLIs and benchmarks are categorized separately.

| Category | Count | Top projects by maintenance rank |
| --- | --- | --- |
| Video editors and production workbenches | 22 | Concat, EffectCraft, Jellyfish |
| Agent video production and automation | 9 | OpenMontage, OpenMotion, Rea Video |
| Knowledge shorts, clipping and explainers | 10 | NeonClipping, Clipmint, ChrisHKAI Video |
| Agent Skills, MCP and editing tools | 21 | FFmpeg Skill, Agent Video Toolkit, Video Shotcraft |
| Code-to-video and motion graphics | 13 | HyperFrames, Remotion, cinetic |
| Animation, 3D and coding building blocks | 20 | Godot, three.js, Blender |
| ComfyUI and open-source video generation | 9 | VRGameDevGirl AI Video Builder, LTX-Video, HunyuanVideo |
| Digital humans, portrait animation and lip sync | 5 | LiveTalking, MuseTalk, LivePortrait |
| Download, capture, transcoding and media CLIs | 9 | FFmpeg, yt-dlp, Downvid |
| Benchmarks, research and external indexes | 8 | Awesome AI Video for Creators, Aurora / AgentEdit-Bench, Awesome Video Editing |
| Historical and restricted versions | 1 | Palmier Pro |

### Video editors and production workbenches

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [Concat](https://github.com/jub0t/Concat) · ★User reference | Local-first cross-platform multitrack editor with subtitles, TTS, background removal, keyframes, effects and 4K export. | 29,081 | 1,316 | 2026-12-18 | 94.7 | AGPL-3.0 |
| [EffectCraft](https://github.com/storytold/effectcraft) | An open-source motion-design and compositing studio written entirely in Rust, with keyframes, 308 effects, layer styles, expressions, 3D cameras and lighting, and a render queue; it runs natively on macOS, Windows and Linux, as well as in a browser. | 10,059 | 7,846 | 2026-12-22 | 92.0 | MIT OR Apache-2.0 |
| [Jellyfish](https://github.com/Forget-C/Jellyfish) | AI short-drama production workbench covering script breakdown, storyboards, character and scene asset management, shot generation and export. | 7,746 | 2,362 | 2026-12-15 | 89.2 | Apache-2.0 |
| [Clypra](https://github.com/AIEraDev/Clypra) · ★User reference | Rust/Tauri/React hardware-accelerated cross-platform video editor. | 3,418 | 1,035 | 2026-12-22 | 88.3 | MIT |
| [Editroom](https://github.com/robbietilton/Editroom) · License caution | Native Swift video editor for macOS: realtime 4K without proxies, built-in grading, speed ramps, transitions, audio mixing and loudness-target exports, plus natural-language cuts through Claude, ChatGPT or an on-device model. | 3,277 | 668 | 2026-12-22 | 88.1 | MIT (app) + bundled FFmpeg LGPL-2.1+, Sparkle MIT |
| [OpenChatCut](https://github.com/0xsline/OpenChatCut) · ★User reference | Local-first conversational AI video editor with a multitrack timeline, Agent Skills, MCP and Remotion rendering. | 3,729 | 332 | 2026-12-21 | 86.0 | AGPL-3.0 |
| [CozyClay](https://github.com/HaD0Yun/CozyClay) · ★User reference | In-browser scene blocking, character staging, shot cutting and AI video previs tool. | 1,769 | 1,936 | 2026-12-18 | 85.0 | AGPL-3.0 |
| [OpenDirector](https://github.com/ThinkFlowLab/OpenDirector) | Agent video creation workflow from conversation, canvas and asset organization through timeline export. | 1,051 | 717 | 2026-12-22 | 84.2 | Apache-2.0 |
| [Huobao Drama](https://github.com/chatfire-AI/huobao-drama) · License caution | Web/desktop platform that turns a one-line idea or a pasted novel into rewritten script, images, storyboard videos, voiceover, subtitles and a finished short drama, orchestrated by a Mastra agent backend with UI-editable skills. | 18,596 | 57 | 2026-12-17 | 80.7 | CC BY-NC-SA-4.0 (no commercial use) |
| [OpenReel Video](https://github.com/Augani/openreel-video) · ★User reference | Open-source timeline editor for browser and desktop with cutting, subtitles, mixing and watermark-free export. | 6,845 | 82 | 2026-12-22 | 80.6 | MIT |
| [ComfyReel](https://github.com/jtydhr88/ComfyReel) | An open-source infinite-canvas film and video workbench that runs inside your own ComfyUI: scripts, characters, shots, clips, music and voices are nodes, with a 3D Director, a multi-track Smart Edit timeline and an Agent or MCP that can drive every feature. | 268 | 272 | 2026-12-21 | 75.7 | MIT |
| [MakeMyClip Editor](https://github.com/MakeMyClip/editor) | Wraps FFmpeg editing in a local browser timeline, CLI, MCP and Skill. | 135 | 463 | 2026-12-17 | 75.2 | MIT |
| [CutVoke](https://github.com/frankShan001/CutVoke) | Local-first cross-platform open-source video editor with a built-in MCP server, letting agents such as Claude Code, Codex and Cursor edit alongside humans on one non-destructive multitrack timeline. | 77 | 645 | 2026-12-21 | 74.9 | MIT |
| [AID Studio](https://github.com/shijue-aid/aid-studio) | Self-hostable AI workbench for comic dramas, short dramas and film/TV: a script-to-cut pipeline, infinite canvas, director's desk and 3D previs stage, plus an admin console for models, billing, Agents/Skills and compute nodes. | 2,116 | 75 | 2026-12-16 | 74.4 | MIT |
| [AI Video Production Editor](https://github.com/LudwigKienle/ai-video-production-editor) · ★User reference | Local workbench covering script, directing, storyboarding and shot generation through editing, grading and export. | 224 | 178 | 2026-12-21 | 72.8 | GPL-3.0 |
| [OpenKatana](https://github.com/rk0neki/OpenKatana) | Agent-driven studio, CLI, MCP and ComfyUI video editing engine. | 110 | 136 | 2026-12-17 | 67.7 | Apache-2.0 |
| [OpenScene](https://github.com/Theorvane/OpenScene) | Local desktop video editor that lets AI agents operate the timeline, generate media and export. | 11 | 110 | 2026-12-14 | 58.0 | MIT |
| [Moyin Creator](https://github.com/MemeCalculate/moyin-creator) · License caution | Electron desktop tool for AI film/TV production that chains a five-stage pipeline — script → characters → scenes → directing → Seedance 2.0 — to batch-produce short dramas and anime series. | 4,941 | 1 | 2026-11-30 | 53.0 | AGPL-3.0 + commercial dual license |
| [SeeCut](https://github.com/YeJe-cpu/SeeCut) · ★User reference · License caution | Skill workspace where a coding agent understands, cuts, renders and visually QA-checks talking-head shorts. | 620 | 11 | 2026-10-30 | 50.2 | PolyForm Noncommercial-1.0.0 |
| [ScriptCut](https://github.com/FernandoAbishai/ScriptCut) | Edit the transcript to cut locally, package shorts and export for social media. | 23 | 20 | 2026-11-27 | 47.1 | AGPL-3.0 |
| [Cutline](https://github.com/Aepzie/cutline) | Browser timeline editor with a first-class MCP interface for live agent operation. | 2 | 109 | 2026-10-16 | 42.2 | MIT |
| [Waoowaoo](https://github.com/waooAI/waoowaoo) · License caution | AI image and video creation workbench that manages reference media, generates content and merges clips via a canvas and an Assistant. | 15,125 | 0 | 2026-09-21 | 42.4 | Elastic License 2.0 |

### Agent video production and automation

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | Multi-pipeline video production system for coding agents covering research, scripts, assets, voiceover, subtitles and rendering. | 90,325 | 274 | 2026-12-18 | 95.3 | AGPL-3.0 |
| [OpenMotion](https://github.com/nexu-io/openmotion) | Reference-video cloning and branded motion workbench for local coding agents, with Motion.md, a visual timeline and MP4 export. | 20,611 | 948 | 2026-12-19 | 93.6 | Apache-2.0 |
| [Rea Video](https://github.com/JuneYaooo/rea-video) · ★User reference | Reverse-analyzes a video's live, AI and code components and outputs a shot-level replication plan and VIDEO.md. | 20,974 | 311 | 2026-12-22 | 91.8 | Apache-2.0 |
| [OpenFilm](https://github.com/openfilm/openfilm) | Lets coding agents create, inspect, edit and render videos in code, with an editable interface. | 11,068 | 411 | 2026-12-22 | 91.2 | MIT |
| [Hypit](https://github.com/hypit-ai/hypit) · License caution | Lets coding agents clone reference videos into editable, repeatable full workflows and batch-generate content variants. | 33,371 | 115 | 2026-12-09 | 84.6 | Hypit Open Source License (modified Apache-2.0) |
| [Video Autopilot Kit](https://github.com/Hao0321/video-autopilot-kit) · ★User reference | Automation framework for video planning, auditing, review and learning from results. | 2,441 | 37 | 2026-12-02 | 67.6 | MIT |
| [Video Director](https://github.com/win4r/video-director) · ★User reference | Guides Claude Code to plan, render and check short films with HTML/Canvas/SVG/Three.js/GSAP/Remotion. | 621 | 21 | 2026-12-01 | 59.5 | MIT |
| [Video Use](https://github.com/browser-use/video-use) | Editing, subtitles, grading, motion overlays and output checks on raw footage via a coding agent plus FFmpeg. | 32,640 | 2 | 2026-10-08 | 53.2 | MIT |
| [WeVisCut](https://github.com/Tencent/WeVisCut) | Turns knowledge articles or narration scripts into multi-minute videos through planning, media retrieval, editing, checking and repair. | 128 | 10 | 2026-10-30 | 44.2 | Apache-2.0 |

### Knowledge shorts, clipping and explainers

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [NeonClipping](https://github.com/iamajmeena/neonclipping) | Paste a link to cut long YouTube/Twitch/Kick videos or your own MP4s locally into 9:16 clips with burned-in subtitles, titles and hooks. | 3,732 | 91 | 2026-12-06 | 74.9 | MIT |
| [Clipmint](https://github.com/kleZ799/clipmint) | Turns podcasts, interviews, tutorials and VODs into subtitled vertical Shorts/Reels/TikToks. | 92 | 448 | 2026-12-19 | 74.3 | MIT |
| [ChrisHKAI Video](https://github.com/ChrisHKAI/ChrisHKAI-Video) · ★User reference | Coding-agent Skill organizing a creator's public materials into 3D toy-style short films. | 178 | 214 | 2026-12-02 | 68.2 | MIT |
| [Lanshu AI Presenter Video](https://github.com/cclank/lanshu-create-ai-presenter-video) · ★User reference | Agent Skill turning a topic or script into a verified digital-human/stylized explainer video. | 3,144 | 17 | 2026-11-26 | 63.1 | MIT |
| [Claude Animated Shorts](https://github.com/mromidev/claude-animated-shorts) · ★User reference | Skill for vertical animated story shorts made with Three.js, Remotion, score and sound effects. | 7,465 | 2 | 2026-11-01 | 51.3 | MIT |
| [Vibe Knowledge](https://github.com/andyhuo520/vibe-knowledge) · ★User reference | Knowledge-short Skill from fact-checking and script writing, voiceover and code-to-video to QA and release packages. | 1,245 | 3 | 2026-10-28 | 46.2 | MIT |
| [Vox Director](https://github.com/alisa0808/vox-director) | End-to-end agent Skill from topic to Vox-style paper-collage explainer/ad videos. | 3,710 | 1 | 2026-10-05 | 43.0 | MIT |
| [Video to Shorts Skill](https://github.com/social-media-skills/video-to-shorts-skill) | Lets an agent turn long videos or podcasts into vertical shorts with word-level captions and optional publishing. | 7 | 3 | 2026-11-11 | 30.9 | MIT |
| [Pixelle-Video](https://github.com/ATH-MaaS/Pixelle-Video) | Generates copy, images or video, voiceover and composited shorts from a topic, with ComfyUI workflows and media APIs. | 31,047 | 0 | 2026-06-14 | 38.9 | Apache-2.0 |
| [Atlas Explainer](https://github.com/AtlasCloudAI/atlas-explainer) | Skill/CLI generating a voiceover papercraft-style explainer video from one topic. | 3 | 0 | 2026-07-10 | 8.8 | MIT |

### Agent Skills, MCP and editing tools

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [FFmpeg Skill](https://github.com/kajisho5/ffmpeg-skill) | CLI and MCP giving coding agents local FFmpeg cutting, subtitles, format export and output checks. | 18,470 | 880 | 2026-12-22 | 94.1 | MIT |
| [Agent Video Toolkit](https://github.com/digitalsamba/agent-video-toolkit) | Skills, templates, commands and tools for Claude Code covering scripts, voiceover, music, image and video generation, QA, rendering and publishing, portable to Codex and Kiro CLI. | 3,121 | 1,031 | 2026-12-22 | 87.9 | MIT |
| [Video Shotcraft](https://github.com/Vincentwei1021/video-shotcraft) · ★User reference | Shot recipes, storyboards, Remotion animation, beat editing and frame-by-frame checks for agents. | 28,337 | 88 | 2026-12-21 | 85.6 | Apache-2.0 |
| [Remocn](https://github.com/Remocn/remocn) | Claude Code plugin, agent skill and MCP server for making Remotion videos from 935 MIT-licensed components: the agent plans a storyboard first, then writes the video. | 2,298 | 219 | 2026-12-14 | 80.1 | MIT |
| [Kinocut](https://github.com/KyaniteLabs/kinocut) | Local video editing MCP/Python/CLI with guardrails, preflight checks, receipts and quality gates. | 324 | 562 | 2026-12-12 | 77.6 | Apache-2.0 |
| [Blender Agent Skills](https://github.com/EL4CTEO/blender-skills) | 28 tested Blender skills let a coding agent handle the full 3D workflow, including modeling, UVs, texturing, baking, rigging, animation, cloth, hair, environments, toon shading and optimization. | 7,057 | 50 | 2026-12-16 | 76.4 | MIT |
| [Remotion Agent Skills](https://github.com/remotion-dev/skills) · License caution | Official Skills for coding agents to create, preview and render Remotion videos. | 9,977 | 25 | 2026-12-21 | 75.1 | License unverified |
| [Manju Laoli Skill](https://github.com/lixiaoxiao9888-create/manju-laoli-skill) | OpenClaw skill suite for AI comic dramas and short dramas covering scripts, asset locking, storyboards, fight scenes, Seedance prompting and machine checks. | 4,052 | 42 | 2026-12-14 | 73.0 | MIT |
| [Awesome Motion Design Agent Skills](https://github.com/frankxai/awesome-motion-design-agent-skills) | Five installable SKILL.md motion workflows (including remotion-video-agent and web-motion-auditor) plus a curated index of GSAP, Motion, Remotion, Rive, Lottie and 3D tools. | 367 | 39 | 2026-12-22 | 66.2 | CC0-1.0 |
| [Wallstreet Explainer](https://github.com/HeyChengC/wallstreet-explainer) · License caution | Coding-agent Skill for Wall-Street-style finance/tech explainer shorts with style language, graphic component templates, and footage-finding, screenshot, voiceover, keying, rendering and mixing scripts. | 1,603 | 21 | 2026-12-12 | 65.5 | MIT (code and docs) + third-party sample assets excluded |
| [Video Agent Skills](https://github.com/Melvynx/video-agent-skills) | Organizes scripts, research, editing, translation and publishing for shorts/YouTube via Markdown skills. | 338 | 39 | 2026-12-13 | 63.6 | MIT |
| [pixelfx](https://github.com/patch-gg/pixelfx) · License caution | Library of 244 code-drawn pixel effects and animations with a Claude Code effect-generation skill plus sprite-sheet and GIF/MP4 export tools. | 13,646 | 10 | 2026-11-12 | 62.6 | MIT (code and effects) + Patch Pixel font excluded |
| [AI Filmmaking Camera Control (Seedance 2.5)](https://github.com/sirioberati/ai-filmmaking-camera-control-seedance-2-5) · License caution | 137 cinematic camera-move templates with a previs pipeline: three.js plus Remotion render striped-pill reference clips, ready-made prompts hand them to Seedance 2.5, and Tein MCP or API setup plus a cinematic-previs skill drive the work. | 833 | 5 | 2026-11-07 | 48.7 | MIT (code, prompts, notes, pill clips) + Remotion's own licence, Quaternius CC0, third-party material excluded |
| [ReelBench Skills](https://github.com/eternityspring/reelbench-skills) · ★User reference | Video analysis, cloning and production skill set for Claude Code/Codex. | 1,297 | 3 | 2026-11-09 | 48.3 | Apache-2.0 |
| [motionmaxxing](https://github.com/Tejashmakwana/motionmaxxing) | An agent skill for polishing 'AI slop' animation to motion-designer quality, with 12 tested easing curves, G0–G5 gates and a lint script that judge composition, rhythm and transitions numerically rather than subjectively. | 2,352 | 2 | 2026-10-06 | 43.8 | Apache-2.0 |
| [HyperFrames Motion Library](https://github.com/nutllwhy/hyperframes-motion-library) · ★User reference | Local motion template and parameterized asset library built on HyperFrames. | 372 | 2 | 2026-10-28 | 40.4 | MIT |
| [Video Editing Skill](https://github.com/social-media-skills/video-editing-skill) | Runs the first editing pass and caption handling for talking heads, courses, interviews and vlogs. | 68 | 3 | 2026-11-11 | 38.4 | MIT |
| [GSAP Skills](https://github.com/greensock/gsap-skills) | Official Agent Skills teaching coding agents the GSAP timeline, motion and plugins. | 20,297 | 0 | 2026-04-21 | 36.1 | MIT |
| [Narrator AI CLI Skill](https://github.com/NarratorAI-Studio/narrator-ai-cli-skill) · ★User reference | Guides an agent to drive narrator-ai-cli for automated film-commentary videos. | 3,528 | 0 | 2026-07-05 | 32.2 | MIT |
| [OpenClip Agent Skills](https://github.com/OpenClip-App/agent-skills) | Agent skills for long-video clipping, transcription, conversion, thumbnails, cutouts and UGC creative. | 6 | 0 | 2026-08-07 | 12.2 | MIT |
| [MCP Video Editing](https://github.com/mfortne/mcp-video-editing) | Wraps FFmpeg, HyperFrames and local reusable pipelines in an MCP, Python library and CLI. | 2 | 0 | 2026-06-04 | 6.5 | Apache-2.0 |

### Code-to-video and motion graphics

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | HTML/CSS/JS-based code video and agent skill ecosystem, migratable from Remotion with frame-by-frame verification. | 111,745 | 4,887 | 2026-12-22 | 100.0 | Apache-2.0 |
| [Remotion](https://github.com/remotion-dev/remotion) · License caution | Base framework for creating and rendering video in code with React/TypeScript. | 80,846 | 8,111 | 2026-12-22 | 99.3 | Remotion License |
| [cinetic](https://github.com/Leonxlnx/cinetic) | A skill that lets a coding agent direct short films, with a Remotion component kit, kinetic typography, real brand icons and sound effects aligned to transients for release videos, update videos and motion-design segments. | 9,656 | 1,209 | 2026-12-19 | 91.2 | MIT |
| [raea](https://github.com/shinyobjectz/raea) · License caution | Engine and desktop agent workbench for writing video, motion, 3D and games in React/TypeScript, rendered on the local GPU. | 6,500 | 2,249 | 2026-12-21 | 90.3 | FSL-1.1-ALv2 |
| [Manim Community](https://github.com/ManimCommunity/manim) | Video engine for programmatic math and explainer animations in Python. | 44,663 | 72 | 2026-12-22 | 86.3 | MIT |
| [Lemo Opuscar](https://github.com/lemomo-ai/lemo-opuscar) · License caution | Cinematic style, examples and STYLE.md guidance for coding agents making video in code. | 31,830 | 151 | 2026-11-26 | 83.0 | MIT code + CC BY-NC docs (additional license) |
| [anidoodle](https://github.com/alexgreensh/anidoodle) | Draws hand-drawn illustrations and animation with code across 32 brush styles, including illustration, drawing time-lapses, explainers, interactive web art and scored finished pieces; the same source redraws the same image on any machine and at any size. | 3,329 | 311 | 2026-12-07 | 81.8 | Apache-2.0 |
| [GiveMotion](https://github.com/givemotion/givemotion) | Code video engine where agents write HTML/CSS, preview, check and render MP4s. | 598 | 276 | 2026-12-17 | 77.6 | MIT |
| [15 Motion Design Styles](https://github.com/Vincentwei1021/mg-styles-15) | Fifteen motion-design styles, each presented as a 10-second finished piece, all coded by Claude Opus 5.5, with a public style brief, full prompt and complete source for each. | 5,029 | 51 | 2026-12-21 | 76.5 | MIT |
| [huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) | An art-animation skill with 36 style recipe cards, 9 narration grammars, 8 parametric snippets and complete reference code for a narrated piece, helping a coding agent design a frame before animating it. | 8,988 | 35 | 2026-12-11 | 73.9 | MIT |
| [SenseNova Code2Video](https://github.com/OpenSenseNova/SenseNova-6.8-Code2Video) · ★User reference · License caution | Small open model that generates executable code rendered into short videos. | 869 | 3 | 2026-11-26 | 50.0 | Unverified |
| [Manim](https://github.com/3b1b/manim) | Python animation engine for math explainers. | 98,024 | 0 | 2026-09-09 | 47.8 | MIT |
| [Motion Canvas](https://github.com/motion-canvas/motion-canvas) | Creates animations, explainers and motion graphics with TypeScript and generator functions. | 21,499 | 0 | 2026-07-02 | 38.3 | MIT |

### Animation, 3D and coding building blocks

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [Godot](https://github.com/godotengine/godot) | Open-source game engine for building 2D/3D scenes, interaction and animation. | 122,663 | 2,063 | 2026-12-22 | 100.0 | MIT |
| [three.js](https://github.com/mrdoob/three.js) | JavaScript 3D scene and rendering library that supplies 3D content for code motion. | 122,025 | 984 | 2026-12-21 | 99.8 | MIT |
| [Blender](https://github.com/blender/blender) | 3D creation suite covering modeling, rigging, animation, rendering, compositing and video editing. | 24,119 | 3,603 | 2026-12-22 | 95.0 | GPL-2.0-or-later |
| [Babylon.js](https://github.com/BabylonJS/Babylon.js) | JavaScript 3D scene, game and rendering engine usable as code-motion infrastructure. | 26,747 | 468 | 2026-12-21 | 94.9 | Apache-2.0 |
| [Motion](https://github.com/motiondivision/motion) | UI and layout animation library for JavaScript, React and Vue. | 37,149 | 1,483 | 2026-12-15 | 94.7 | MIT |
| [Konva](https://github.com/konvajs/konva) | 2D Canvas scene graph with object interaction, transforms, animation and export. | 15,446 | 108 | 2026-12-20 | 84.4 | MIT |
| [librosa](https://github.com/librosa/librosa) | A Python audio and music signal-processing library with basic algorithms for beats, onsets and spectra, which can turn timestamps in audio into beat cuts and editing cues. | 10,331 | 143 | 2026-12-14 | 83.0 | ISC |
| [Two.js](https://github.com/jonobr1/two.js) | 2D shapes and animated scenes via WebGL, Canvas or SVG. | 9,134 | 54 | 2026-12-12 | 76.6 | MIT |
| [Anime.js](https://github.com/juliangarnier/anime) | Timeline animation of CSS, SVG, DOM and JavaScript properties. | 76,291 | 7 | 2026-12-16 | 74.2 | MIT |
| [WhisperX](https://github.com/m-bain/whisperX) | Automatic speech recognition with word-level timestamps and speaker diarization: batched faster-whisper inference is claimed to run at 70× real time, while wav2vec2 forced alignment supplies precise word times for spoken-word subtitles, keyword highlighting and audio-video synchronization. | 27,045 | 11 | 2026-11-21 | 67.2 | BSD-2-Clause |
| [Shifty](https://github.com/jeremyckahn/shifty) | TypeScript tweening engine with easings and playback control. | 1,921 | 13 | 2026-12-07 | 62.2 | MIT |
| [react-postprocessing](https://github.com/pmndrs/react-postprocessing) | Wraps postprocessing as react-three-fiber components, linking depth of field, bloom, noise, vignetting and other post-processing effects into a chain with little code. | 2,000 | 42 | 2026-10-21 | 60.2 | MIT |
| [three.quarks](https://github.com/Alchemist0823/three.quarks) | A high-performance TypeScript particle and visual-effects library for three.js, using emitter, velocity and lifetime parameters for real-time VFX and providing a visual editor. | 1,509 | 8 | 2026-11-17 | 54.7 | MIT |
| [Ola](https://github.com/franciscop/ola) | Lightweight animation library for real-time numeric smoothing. | 2,239 | 3 | 2026-10-24 | 47.6 | MIT |
| [Tweakpane](https://github.com/cocopon/tweakpane) | A compact parameter-panel library that turns values, colors and positions in code into interactive controls and monitors changes in real time; it has no dependencies, is extensible and was inspired by dat.GUI. | 4,890 | 0 | 2026-03-15 | 30.6 | MIT |
| [Proton](https://github.com/drawcall/Proton) | JavaScript particle animation library for fire, fireworks, explosions and similar effects. | 2,608 | 0 | 2026-03-06 | 28.3 | MIT |
| [Lottie Web](https://github.com/airbnb/lottie-web) | Parses and renders exported Lottie vector animations in the web. | 33,276 | 0 | 2024-11-19 | 36.2 | MIT |
| [TweenJS](https://github.com/CreateJS/TweenJS) | Tweens and chained playback for JavaScript numbers and CSS properties. | 3,871 | 0 | 2021-03-27 | 28.7 | MIT |
| [LUME](https://github.com/lume/lume) | Builds interactive 2D and 3D graphic scenes using HTML elements. | 1,910 | 0 | 2025-10-14 | 26.4 | MIT |
| [gifenc](https://github.com/mattdesl/gifenc) | Encodes GIFs with animation and transparency in the browser or Node.js. | 694 | 0 | 2024-09-19 | 22.7 | MIT |

### ComfyUI and open-source video generation

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [VRGameDevGirl AI Video Builder](https://github.com/vrgamegirl19/comfyui-vrgamedevgirl) · ★User reference · License caution | ComfyUI workflow suite managing planning, prompts, generation, pacing, review and final assembly per scenario. | 984 | 551 | 2026-12-20 | 83.6 | VRGameDevGirl Community and Commercial License |
| [LTX-Video](https://github.com/Lightricks/LTX-Video) | Open video models and inference tools for text/image-to-video and audio-visual generation. | 11,792 | 2 | 2026-11-02 | 53.2 | Apache-2.0 |
| [HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) · License caution | Tencent's open large video-generation foundation model and inference framework. | 12,959 | 3 | 2026-10-08 | 51.6 | Tencent Hunyuan Community License |
| [Mochi](https://github.com/genmoai/mochi) | Genmo's open video generation model and inference code. | 3,774 | 2 | 2026-10-22 | 47.6 | Apache-2.0 |
| [Wan2.2](https://github.com/Wan-Video/Wan2.2) | Alibaba's Wan family of open video generation models covering text/image-to-video and related tasks. | 20,502 | 0 | 2026-09-21 | 43.5 | Apache-2.0 |
| [Open-Sora](https://github.com/hpcaitech/Open-Sora) | Open-source efficient video generation training and inference framework. | 30,003 | 0 | 2026-04-09 | 37.2 | Apache-2.0 |
| [Bernini](https://github.com/bytedance/Bernini) | Video generation and editing research framework combining a semantic planner and a DiT renderer. | 1,392 | 0 | 2026-08-13 | 31.0 | Apache-2.0 |
| [HunyuanVideo-I2V](https://github.com/Tencent-Hunyuan/HunyuanVideo-I2V) · License caution | Customizable image-to-video framework built on HunyuanVideo. | 1,864 | 0 | 2026-04-07 | 27.6 | Tencent Hunyuan Community License |
| [CogVideo / CogVideoX](https://github.com/zai-org/CogVideo) | Open text/image-to-video models and inference code. | 13,419 | 0 | 2025-11-04 | 33.3 | Apache-2.0 |

### Digital humans, portrait animation and lip sync

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [LiveTalking](https://github.com/lipku/LiveTalking) | Real-time interactive streaming system combining multiple digital-human backends. | 12,109 | 18 | 2026-12-17 | 72.9 | Apache-2.0 |
| [MuseTalk](https://github.com/TMElyralab/MuseTalk) | Audio-driven virtual human model for real-time high-quality lip sync. | 7,298 | 4 | 2026-12-17 | 63.6 | MIT |
| [LivePortrait](https://github.com/KlingAIResearch/LivePortrait) | Efficient portrait animation, retargeting and control framework. | 19,837 | 0 | 2026-06-01 | 37.0 | MIT |
| [SadTalker](https://github.com/OpenTalker/SadTalker) | Generates talking-head video from a single portrait and audio. | 14,260 | 0 | 2023-10-10 | 33.2 | Apache-2.0 |
| [Wav2Lip](https://github.com/Rudrabha/Wav2Lip) · License caution | Classic audio-video lip-sync research implementation. | 13,315 | 0 | 2025-06-22 | 33.0 | Personal/research/non-commercial license |

### Download, capture, transcoding and media CLIs

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [FFmpeg](https://github.com/FFmpeg/FFmpeg) · License caution | Low-level toolchain for transcoding, filtering, muxing, compositing and stream processing. | 70,123 | 3,780 | 2026-12-22 | 98.8 | LGPL-2.1+; GPL-2.0+ once GPL components are enabled |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | Feature-rich command-line audio/video downloader supporting a large number of sites. | 217,429 | 162 | 2026-12-22 | 93.7 | Unlicense |
| [Downvid](https://github.com/Downvid/downvid) · ★User reference | Cross-platform video download GUI/WebUI built on yt-dlp and FFmpeg. | 2,106 | 419 | 2026-12-22 | 85.6 | MIT |
| [Streamlink](https://github.com/streamlink/streamlink) | CLI that resolves online livestreams and pipes them to a local player. | 12,060 | 106 | 2026-12-19 | 83.0 | BSD-2-Clause |
| [Openverse](https://github.com/WordPress/openverse) | An open-licensed media search-engine monorepo with Airflow-driven harvesting and cataloging, a Django REST API and a frontend for finding GPL-compatible images, audio and other media. | 1,329 | 261 | 2026-12-17 | 80.0 | MIT |
| [VidBee](https://github.com/nexmoe/VidBee) | Downloads media, then runs local transcription, speaker labeling, summarization, translation and media chat. | 11,356 | 61 | 2026-12-14 | 78.5 | MIT |
| [cobalt](https://github.com/imputnet/cobalt) · License caution | Ad- and tracker-free media download web app and self-hostable API covering YouTube, TikTok, Instagram and more. | 48,137 | 0 | 2026-04-06 | 38.9 | AGPL-3.0 (api and the rest) + CC-BY-NC-SA-4.0 (web) |
| [Lux](https://github.com/iawia002/lux) | Multi-site video download CLI written in Go. | 31,895 | 0 | 2025-12-29 | 36.5 | MIT |
| [you-get](https://github.com/soimort/you-get) | Python command-line tool downloading media from web pages. | 56,835 | 0 | 2025-04-27 | 38.1 | MIT |

### Benchmarks, research and external indexes

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [Awesome AI Video for Creators](https://github.com/sasateguh/awesome-ai-video-for-creators) | Organizes open-source editing, captioning, clipping, voiceover and code-video tools by creator workflow. | 29 | 21 | 2026-12-21 | 54.0 | CC0-1.0 |
| [Aurora / AgentEdit-Bench](https://github.com/yeates/Aurora) | Unifies video editing through a tool-using agent and ships AgentEdit-Bench. | 474 | 4 | 2026-11-13 | 46.8 | MIT |
| [Awesome Video Editing](https://github.com/devanasolver/awesome-video-editing) | Curates open-source video editing tools, agent skills and usable media. | 7 | 2 | 2026-10-17 | 25.5 | CC0-1.0 |
| [Awesome AI Video](https://github.com/thoxakihiko/awesome-ai-video) | Curates text/image-to-video models, tools and resources. | 3 | 3 | 2026-09-27 | 22.3 | CC0-1.0 |
| [CutCraft Bench](https://github.com/AlibabaResearch/cut-craft-bench) · License caution | Benchmarks professional editing-technique execution in multi-shot audio-video generation, with agent baselines. | 45 | 0 | 2026-09-14 | 21.6 | Unverified |
| [VEFX-Bench](https://github.com/Visko-Platform/VEFX-Bench) | Benchmarks instruction following and quality for general video editing and visual effects. | 170 | 0 | 2026-05-16 | 20.0 | Apache-2.0 |
| [EditVerse](https://github.com/adobe-research/EditVerse) · License caution | Image/video generation and editing research code plus EditVerseBench. | 141 | 0 | 2025-10-09 | 17.4 | Adobe Research License (some files) |
| [Video-Bench](https://github.com/Video-Bench/Video-Bench) | Organizes and runs multi-dimensional evaluations of video generation models. | 82 | 0 | 2025-06-09 | 15.4 | Apache-2.0 |

### Historical and restricted versions

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [Palmier Pro](https://github.com/palmier-io/palmier-pro) · ★User reference · Archived/historical · License caution | AI-oriented video editor whose older sources were released under GPLv3. | 14,881 | 21 | 2026-12-22 | 75.8 | GPL-3.0 (source up to v0.7.6) / later binaries proprietary |

## How to choose

- Have footage and need to cut: see editors/workbenches or Skills/MCP.
- From topic and script to finished video: see Agent production and knowledge shorts.
- Motion graphics, product demos and data stories: see Code-to-video.
- Local diffusion generation: see ComfyUI and open models.
- Digital humans/talking heads: see portrait animation and lip sync, and check person consent first.
- Getting properly licensed media: see [CLI comparison](docs/cli-comparison.md).

Full boundaries in [project details](docs/projects.md); category definitions in [Scope and taxonomy](docs/taxonomy.md).

## Data and maintenance

- [Balanced, stars, activity and recent-commit rankings](docs/rankings.md)
- [Downvid and download/media CLI comparison](docs/cli-comparison.md)
- [Ranking method and limits](docs/methodology.md)
- [Search keywords, sources and coverage](docs/research.md)
- [Contributing guide](CONTRIBUTING.md)

```sh
python scripts/refresh_metrics.py
python scripts/build.py
python -m unittest discover -s tests -v
python scripts/build.py --check
```

## Licenses and acknowledgements

Original curation and scripts in this catalogue use the [MIT](LICENSE) license; linked projects, models, weights, media and fonts follow their own licenses. Source-available, non-commercial, community-model and conditional licenses keep their original boundaries.

Project discovery referenced external indexes such as [Awesome Video Editing](https://github.com/devanasolver/awesome-video-editing); every final entry was verified against its official repository.

The [change records](record/) keep each entry in the language used at verification time (Chinese), so the source and original wording of every decision stay auditable.
