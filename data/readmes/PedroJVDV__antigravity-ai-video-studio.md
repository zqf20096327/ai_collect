# Antigravity AI Video Studio

<p align="center">
  <img src="docs/media/showcase.gif" alt="Antigravity AI Video Studio showcase" width="100%" />
</p>

<p align="center">
  <a href="docs/media/showcase.mp4"><b>▶ Watch the full showcase (MP4, with audio)</b></a> ·
  <a href="#-real-case-study"><b>Case study</b></a> ·
  <a href="#token--model-management-strategies"><b>Model tiers</b></a>
</p>

> The showcase above was itself **composed and rendered with HyperFrames** by the AI agent — source in [`docs/showcase/index.html`](docs/showcase/index.html).

A **100% local, zero-subscription AI video editing and motion graphics studio** built for **Google Antigravity** (and compatible with Claude Code, Cursor, and Codex). Edit talking-head videos, vlogs, tutorials, screen recordings, gameplay, and vertical Reels/Shorts/TikToks simply by chatting with your AI agent—with visual previewing in **HyperFrames** before final export.

---

## Key Capabilities

- **Automated Rough Cuts & Silence Removal:** Word-level transcription via `faster-whisper`, dead-air removal, bad-take/filler cleanup, and audio-verified cut boundaries (`ffmpeg` + `ffprobe`).
- **Dual-Stream & Screen Recording Support:** Automatically switch between full-screen camera, circular facecam bubbles, and click-driven zooms for tutorials and OBS/OpenScreen recordings.
- **Programmable Motion Graphics:** Build deterministic, seek-driven HTML/CSS/JS, **Anime.js**, and **Three.js** motion graphics in **HyperFrames**.
- **Reference Reverse-Engineering:** Analyze reference videos frame-by-frame to extract pacing, camera moves, overlays, and sound design into reusable blueprints.
- **Vertical Reframing (`9:16`):** Extract top highlights from long-form videos and reframe them for Shorts, Reels, and TikTok with animated captions.

---

## 🎬 Real Case Study

A complete **9:16 gamified quiz Reel** produced end-to-end by chatting with the agent inside Antigravity — no timeline editor touched by hand.

| Final output (highlights) | Pipeline facts |
| :---: | :--- |
| <img src="docs/media/demo-vertical.gif" alt="Vertical Reel output" width="280" /> | **Input:** raw voice-over (86.5 s)<br>**Transcription:** `faster-whisper` → 236 word-level timestamps<br>**Timeline:** 7 questions auto-synced (question → wait → answer) from speech events<br>**Motion graphics:** HyperFrames + GSAP, 80 layers, kinetic word-by-word captions<br>**Sound:** procedural tick/ding/burst SFX generated with NumPy + BGM ducking<br>**Output:** 1080×1920 · 30 fps · 110.7 s deterministic MP4<br><br>[▶ Highlights MP4 with audio](docs/media/demo-highlights.mp4) |

### HyperFrames Studio — preview & review before export

| Timeline & live preview | Layer hierarchy (80 layers) |
| :---: | :---: |
| <img src="docs/media/studio-timeline.png" alt="HyperFrames Studio timeline" /> | <img src="docs/media/studio-layers.png" alt="HyperFrames Studio layers panel" /> |

<p align="center"><img src="docs/media/studio-preview.png" alt="HyperFrames Studio preview at 01:32" width="80%" /></p>

The agent opens the Studio preview, you scrub, comment in chat (*"lower the music at 01:40"*), and only then the final render is exported.

---

## Core Skills Included

### 1. Core Editing & Pipeline
| Skill | Purpose |
| :--- | :--- |
| `video-editor-method` | End-to-end local editing workflow: rough cuts, zooms, chapters, captions, BGM ducking, and HyperFrames review. |
| `rough-cut` | Strips dead air, false starts, and repeated takes using word-level timestamps. |
| `storyboard` | Builds a visual review storyboard for motion graphics before rendering. |

### 2. Motion Graphics & 3D
| Skill | Purpose |
| :--- | :--- |
| `hyperframes-motion-library` | Parametric motion graphics system for consistent visual style across an entire video. |
| `animejs` | Seek-driven, deterministic Anime.js animation patterns for HyperFrames (`window.__hfAnime`). |
| `doudou-remotion-whiteboard` | Hand-drawn whiteboard, marker/chalk/pen stroke, and 3D paper-cut animation engine. |
| `threejs-*` | Full Three.js suite (`fundamentals`, `geometry`, `materials`, `lighting`, `animation`, `shaders`, `postprocessing`, `react-three-fiber`, `performance`). |

### 3. Video Analysis & Content Workflows
| Skill | Purpose |
| :--- | :--- |
| `watch` | Downloads/inspects videos, extracts auto-scaled frames, and pulls transcripts for AI review. |
| `rea-video` | Reverse-engineers reference videos shot-by-shot (AI vs. live-action, overlays, SFX, pacing). |
| `ai-tech-news-video` | End-to-end AI tech news digest video pipeline (research, TTS, HyperFrames, render). |
| `product-intro-video` | Product intro video workflow from website assets to HyperFrames render. |
| `sound-fx-for-video` | Free SFX sourcing, Web Audio API synthesis, and audio integration for HyperFrames/HTML5. |

### 4. Social Publishing
| Component | Purpose |
| :--- | :--- |
| `scripts/social/meta_setup.py` | Exchanges your Meta app credentials (from a local `.env`) for long-lived Page tokens and writes a local, gitignored `accounts.json`. |
| `scripts/social/publish_meta.py` | Publishes finished videos/images to Instagram Feed, Reels, Stories and Facebook through the Meta Graph API. |
| `scripts/social/audit_ig.py` | Audits connected Instagram accounts and recent media. |
| `scripts/social/image_to_music_video.py` | Turns a static image + music into an MP4 ready for feed/story publishing. |

> [!TIP]
> Make it yours: add your own always-on editorial rules (hook timing, silence thresholds, safe zones, loudness target, brand voice) as a rule file in `.agent/rules/`. This repository intentionally ships **no personal style rules** so each user can shape the agent to their own standards.

> [!IMPORTANT]
> Copy `scripts/social/accounts.example.json` → `accounts.json` (or run `meta_setup.py`). Both `.env` and `accounts.json` are gitignored, so your tokens never leave your machine.

### 5. Extended Skill Library (324 skills)

Beyond the core pipeline, the repository ships a large, categorized skill library that the agent loads **on demand** (only the `SKILL.md` that matches your request enters the context, keeping token usage low).

| Category | Count | Highlights |
| :--- | :---: | :--- |
| **Scenario generative suite** | 200 | Image, video, audio, 3D and texture generation; model guides for Kling, Veo, Seedance, Wan, Runway, Vidu, MiniMax, Ideogram, Seedream, Luma, Reve; plus DCC experts (Blender, Maya, After Effects, ZBrush, 3ds Max, Unity, Unreal, Godot, Roblox). |
| **varg production kits** | 30 | Consistent AI characters, music videos, product hooks, try-on, unboxing, podcast and occasion videos, ad localization and variants. |
| **Remotion** | 14 | React-based video creation, captions, rendering, Studio preview, maps and Elements. |
| **Three.js** | 14 | Scenes, geometry, materials, lighting, shaders, post-processing, loaders and performance (WebGL + WebGPU/TSL). |
| **Short-form & ads** | ~20 | `ai-ugc-ad-video`, `ecommerce-video-ads`, `tiktok-shop-video`, `product-video-hooks`, `ad-creative-testing`, `ai-ad-compliance-check`, `social-overlays`. |
| **Editing craft** | ~20 | `transition-craft`, `title-design`, `caption-styles`, `kinetic-type-art`, `footage-effects`, `short-form-ffmpeg-cookbook`, `video-sound`, `edit-footage-with-code`. |
| **Code-driven films** | ~8 | `code-3d-explainer`, `code-game-trailer`, `code-path-traced-film`, `blender-code-film`, `paper-shaders`, `maps-and-data-motion`. |
| **Image generation helpers** | ~6 | `gpt-image-*` (GIFs, sprite sheets, sticker packs, markup edits), `flux-3-1-image`. |
| **Research & references** | ~8 | `rea-video`, `find-references`, `find-movie-clips`, `video-moodboard`, `media-judge`, `media-download`, `video-asset-sources`. |

> [!NOTE]
> Cloud-based skills (Scenario, varg, Kling, etc.) require **your own** accounts/API keys, configured locally through each provider's MCP or CLI. No credentials are stored in this repository.

---

## Token & Model Management Strategies

To balance **speed, cost, and creative quality** during video production, match your model tier to the task:

### 🟢 Low Tier (Fast & Economical — e.g., Flash / Flash Lite / Hydrogen Low)
- **Best for:** Running Python pipeline scripts (`transcribe.py`, `apply_cuts.py`, `audit_cuts.py`), file/directory checks, simple caption timing fixes, metadata inspection (`ffprobe`), and repetitive batch tasks.
- **Why:** Deterministic CLI execution and simple edits don't require deep reasoning.

### 🟡 Medium Tier (Balanced — Standard / Default Models)
- **Best for:** Daily editing workflows, planning rough cuts from transcripts, generating standard HyperFrames motion graphics, audio/BGM ducking setup, and vertical `9:16` reframing.
- **Why:** Strong instruction following for multi-step skill execution without excessive token overhead.

### 🔴 High Tier (Deep Reasoning — Pro / High Models)
- **Best for:** Complex multi-scene storyboarding, reverse-engineering reference videos (`rea-video`), custom Three.js/GLSL shaders, intricate Anime.js choreography, and debugging tricky timeline/sync issues.
- **Why:** High-complexity spatial, visual, and architectural planning benefits from deeper reasoning.

### 💡 Practical Optimization Tips
1. **Escalate only when needed:** Start in **Low/Medium** for setup, transcription, and rough cuts; switch to **High** only for creative motion-graphics design or complex debugging.
2. **Delegate research & bulk checks:** Use lightweight subagents (`flash` / `flash_lite`) for codebase/transcript scanning so your main context stays clean.
3. **Compact long sessions:** Use `/compact` between major phases (e.g., after finishing the rough cut and before starting motion graphics).
4. **Lean on on-demand skills:** With 324 skills installed, never paste skill docs into the chat — name the task and let the agent load only the relevant `SKILL.md`.
5. **Draft cheap, finalize once:** Preview generative video at low resolution (e.g., Seedance drafts, HyperFrames `--quality draft`) and render the final at full quality only after approval.

---

## Quick Start

### Prerequisites
- `ffmpeg` & `ffprobe`
- `node` & `npx`
- `uv` (or `python` 3.10+)

**Windows (PowerShell):**
```powershell
winget install -e --id Gyan.FFmpeg OpenJS.NodeJS.LTS astral-sh.uv
```

**macOS:**
```bash
brew install ffmpeg node uv
```

### Setup
```powershell
# Windows
.\scripts\setup.ps1 -WithExtraSkills
```
```bash
# macOS / Linux
chmod +x scripts/setup.sh && ./scripts/setup.sh --with-extra-skills
```

Place your raw footage inside `projects/<your-project>/raw/` and start chatting with your AI agent!

---

## Repository Structure

```text
├── .agent/skills/          # Core guided video-editing skill
├── .agents/skills/         # 324 skills: HyperFrames, Remotion, Three.js, Scenario, varg, ads, editing craft
├── scripts/                # Python & shell automation (transcribe, cut, audit, reframe, setup)
├── skills/                 # Additional skill definitions
├── brand/                  # Neutral default visual identity + quality floor rules (customizable)
├── templates/              # Starter HyperFrames compositions (16:9 YouTube, 9:16 Shorts)
├── assets/                 # Shared showcase assets
├── docs/media/             # README showcase GIFs, demo MP4s and Studio screenshots
├── docs/showcase/          # HyperFrames source of the README showcase video
├── projects/               # Local workspace for your video projects (gitignored)
├── skills-lock.json        # Skill dependency lockfile
└── LICENSE
```

---

## Acknowledgements

The local editing pipeline (`scripts/`, `skills/video-editor-method`, `brand/` and `templates/`) is based on [**antigravity-video-editor**](https://github.com/guilhermelaz/antigravity-video-editor) by **Guilherme Lazarotto**, released under the MIT License. This project extends it with the extended skill library, token/model management strategies, the HyperFrames showcase, and the real case study.

Third-party skills under `.agents/skills/` keep their original licenses and authorship, as listed in each skill folder and in `skills-lock.json`.
