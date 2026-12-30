# agy-bili

**100% Read-Only, Transcript-First Bilibili Reader Plugin & MCP Server for Google Antigravity, Claude Code, and Codex**

[![CI](https://github.com/HFZL4444/agy-bili/actions/workflows/ci.yml/badge.svg)](https://github.com/HFZL4444/agy-bili/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/agy-bili)](https://pypi.org/project/agy-bili/)
[![Release](https://img.shields.io/github/v/release/HFZL4444/agy-bili)](https://github.com/HFZL4444/agy-bili/releases)
[![Glama MCP](https://glama.ai/mcp/servers/HFZL4444/agy-bili/badges/score.svg)](https://glama.ai/mcp/servers/HFZL4444/agy-bili)
[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/hfzl4444/agy-bili)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

English | [简体中文](README.zh-CN.md)

![agy-bili 15s Workflow Demo](docs/demo.gif)

![agy-bili Transcript-First Pipeline](docs/architecture.svg)

Sending a `b23.tv` or `bilibili.com` link to an AI coding agent normally hits three walls: logged-out browser players cap playback at 30 seconds and hide recent comments, overseas VPN proxies trigger Bilibili `-352` / `-412` rate limits, and feeding raw video burns huge multimodal token quotas.

`agy-bili` solves all three with a **Transcript First, On-Demand Vision** architecture inspired by `dsh-bilibili`, built natively for **Google Antigravity** (and standard MCP clients) in Python:

- **Direct-First Proxy Resilience**: Connects directly to Bilibili endpoints (`trust_env=False`) and strips proxy env vars from FFmpeg stream fetches by default so keeping Clash/VPN on for AI models won't trigger Bilibili overseas-IP throttling. Override anytime with `AGY_BILI_PROXY=system` or `AGY_BILI_PROXY=http://127.0.0.1:7897`.
- **Scan Once, Stay Signed In**: Local Bilibili Web QR login stores `SESSDATA`, `bili_jct`, and `refresh_token` (`ac_time_value`) locally in `~/.agy-bili/login-state.json` and automatically performs RSA-OAEP-SHA256 `cookie/refresh` rotation before cookies expire—no F12 cookie hunting and no repeated scans.
- **Official AI Summary, Cursor-Paged Subtitles, Dynamics/Opus & Articles (`bili_extract`)**: Auto-routes `b23.tv` short links, mobile share text, `BV`/`av` IDs, `?p=N` parts, dynamics/Opus (`t.bilibili.com`, `bilibili.com/opus/...`), and column articles (`bilibili.com/read/cv...`); returns official WBI-signed AI outlines (`ai_summary`), chapters, CC/AI subtitles (`overview`, `cursor`, `at_time`, `lang`, `query`), or clean post text + images + latest comment radar.
- **Multi-Part Course & Collection Knowledge Engine (`bili_series`)**: Parses single-BV multi-part courses (`?p=1..N`), UP collections (`ugc_season` / `collectiondetail` / `lists?type=season`), and series playlists (`seriesdetail`). Supports low-token full outlines, rate-limited concurrent cross-part subtitle search (`Semaphore(4)` + cache reuse) pinpointing exact part & `MM:SS` timestamp hits, and one-click batch Obsidian export (`00_课程总目录.md` with `[[wikilinks]]`).
- **Hot & Latest Comments Radar (`bili_comments`)**: Multi-page pagination up to 50 comments across pinned, `hot` (with automatic sub-reply hydration), and **`latest` chronological comments** so your agent catches real-world feedback like "this tutorial stopped working last week".
- **Native Antigravity Visual Sidebar (`sidecars/bili_pane/`) & Local Web UI (`agy-bili ui`)**: Open `[AGY Bili](sidecar://agy-bili/bili_pane/)` right inside Antigravity's Auxiliary Pane to scan the QR login code visually, browse Watch History / Watch Later / Favorites cards, inspect official AI summaries and latest comment gotchas, preview 6-frame storyboards, and export Obsidian notes—zero Node.js dependencies, loopback `127.0.0.1` + CSRF token guard.
- **On-Demand Patch-Aligned Slide/Peak Storyboards, Keyframes, Audio & Optional Local ASR (`bili_media`)**:
  - `mode="slides"`: Oversamples via HTTP Range-Seek, filters dark/blank transitions and near-duplicate frames via perceptual dHash, and composes distinct PPT/code/build slides into **one 32px patch-aligned contact sheet**—solving no-subtitle slide videos without burning weekly vision quotas.
  - `mode="peaks"`: Computes a 10-second danmaku density curve (boosting study/highlight cues like 截图 / 记笔记 / 总结 / 高能) and packs Top-1/Top-2 hero tiles larger than secondary tiles on a **32px patch-aligned, 2px-seamed weighted sheet**.
  - `mode="storyboard"` / `mode="frames"` / `mode="clip"` / `mode="audio"` (with optional `transcribe="local"` auto-detecting installed `faster-whisper` or `whisper-cli`, zero forced heavy dependencies).
- **Local SQLite FTS5 Knowledge Vault (`bili_list(source="vault")` / `agy-bili vault`)**: Zero-dependency offline index (`~/.agy-bili/vault.db`) with CJK bigram + English BM25 search across every video, subtitle, dynamic, and favorited item you've inspected—milliseconds recall returning compact Top-K hits only (toggle via `AGY_BILI_VAULT=0`).
- **UP Space Radar, Bangumi Read-Only & Prompt-Injection Defense**: Auto-routes `space.bilibili.com/<mid>` (recent uploads, collections, dynamics) and `bangumi/play/ep|ss` (public synopsis & reviews, zero DRM bypass). External text is marked `untrusted_content: true`, FFmpeg streams enforce strict CDN/protocol allowlists, and `scripts/guard_publish.py` enforces an ultra-lean `<=2.8 KB` total MCP schema budget.
- **Read-Only Discovery & Zero-Copy History (`bili_search`, `bili_list`, `agy-bili note`)**:
  - Search Bilibili videos by keyword (`relevance` / `latest` / `views` / `favorites`).
  - Pull your **Watch History (`history`)** ("summarize the video I just watched on Bilibili!"), **Watch Later (`toview`)**, **Favorites (`fav`)**, or any **UP uploader's (`user`)** recent uploads.
  - Export Obsidian/Notion-ready Markdown notes (`agy-bili note <url> -o note.md`) with YAML frontmatter, official AI summary, chapters, timestamped subtitles, and comments.
- **Second Brain Vault, Cross-Video Compare, Errata Radar 2.0 & Read-Only Feeds (`v0.9.0`)**:
  - Zero-new-tool read-only feeds via `bili_list`: `source="feed"` (followed UPs' latest video dynamics), `source="popular"` (site-wide hot), and `source="rank"` (all or category rankings like `知识`/`科技`/`游戏`), plus native video `tags` indexed automatically into `vault.db`.
  - Anti-zero-recall FTS5 BM25 (strict `AND` -> relaxed `OR` fallback) + optional local vector RRF (`fastembed`/Ollama) + cross-video viewpoint comparison (`bili_list(source="vault", sort="compare", query=...)` / `agy-bili vault --compare`) grouping watched videos by author and `?t=` jump links.
  - Comment Errata & Pitfall Radar 2.0 automatically extracts `errata`, `pitfall`, `summary` (课代表), and `timestamp` signals in `bili_comments`, Sidecar UI, and Obsidian Markdown notes (`## ⚠️ 社区勘误与课代表避坑卡`); Sidecar Knowledge Board adds multi-select (2–5 videos) one-click cross-video prompt generation.
- **Zero-Friction Local ASR Closed Loop, Hear×See Timeline, Multi-Profile Isolation & Doctor 2.0 (`v0.8.0`)**:
  - Hardware-aware local ASR advisor (`agy-bili setup-asr`) probes NVIDIA CUDA / Apple Silicon / CPU with zero forced dependencies, supports `faster-whisper`, `whisper.cpp`, and OpenAI `whisper` CLI, and permanently caches transcripts in `~/.agy-bili/asr_cache/` so repeated `bili_extract` / `bili_media` calls return in <2ms with zero re-transcription.
  - Audio×Visual timeline alignment pairs deduplicated PPT `slides` with exact spoken excerpts in both `bili_media(mode="slides")` (`slide_anchors`) and illustrated Obsidian notes; fast DASH stream-copy audio (`-c:a copy`) + low-bitrate `mode="podcast"` (32k 16kHz mono) slash audio extraction time and bandwidth.
  - Multi-account read-only profile isolation (`--profile <name>` / `AGY_BILI_PROFILE`) keeps study and personal accounts cleanly separated under `~/.agy-bili/profiles/<name>/`; `bili_doctor()` 2.0 probes both WBI and Passport egress with actionable Clash TUN / overseas proxy hints; human-uploaded `"zh"` subtitles strictly outrank `"ai-zh"`.
- **Illustrated Study Pack, Incremental Sync, Anki Flashcards & Read-Only Favorites Export (`v0.7.0`)**:
  - Export single videos or full multi-P/collection folders with embedded deduplicated PPT slides (`--with-slides`), danmaku highlight timestamps (`--with-peaks`), and UTF-8-SIG Anki flashcards (`--anki-csv`).
  - Incremental `manifest.json` tracking skips previously exported parts when an ongoing course adds new episodes and regenerates `00_课程总目录.md` automatically.
  - Export any Bilibili Favorites folder read-only (`agy-bili export-fav <media_id> --format md|csv|json`).
- **Unified Structured Error Envelopes & Automated Token/Memory/Latency Gate**:
  - All 9 MCP tools return deterministic `{"ok":false,"error_code":...,"retryable":bool,"error":...,"repair_hint":...}` envelopes so agents avoid blind retry loops.
  - `python scripts/release_check.py` (enforced in CI) benchmarks MCP schema bytes, follow-up paging token pruning (`-88.8%`), idle RSS, peak heap, and cache/FTS5/slides latencies.
- **Zero-Friction Auto-Bootstrap & 100% Read-Only**: Ships an auto-bootstrapping MCP launcher (`scripts/run_mcp.py`) so even direct `git clone` or AGY Market GitHub installs bootstrap their isolated `.venv` automatically on first run. Zero write/bot actions, sub-500-byte `rules/AGENTS.md`.

### Live Storyboard Contact-Sheet Preview (`bili_media(mode="storyboard", count=6)`)

![6-Frame Timestamped Storyboard Demo](docs/storyboard-demo.jpg)

## Quick Install (Google Antigravity)

Requires **Python 3.10+** (and optional **FFmpeg** on `PATH` for `bili_media` frames/audio/clips).

**Windows (PowerShell one-liner):**
```powershell
irm https://raw.githubusercontent.com/HFZL4444/agy-bili/main/install.ps1 | iex
```

**macOS / Linux (one-liner):**
```bash
curl -fsSL https://raw.githubusercontent.com/HFZL4444/agy-bili/main/install.sh | sh
```

**Or clone manually:**
```bash
git clone https://github.com/HFZL4444/agy-bili.git
cd agy-bili
python scripts/install.py install
```

Then sign in once from your terminal (or ask Antigravity to run `bili_login(action="start")`):

```bash
# Windows
~/.gemini/config/plugins/agy-bili/.venv/Scripts/agy-bili login

# macOS / Linux
~/.gemini/config/plugins/agy-bili/.venv/bin/agy-bili login
```

Scan the QR code with the Bilibili mobile app, confirm on your phone, and you're done.

## Using with Any Standard MCP Client (Claude Code / Codex / Cursor / Windsurf)

```bash
# Install via PyPI (or run directly via uvx)
pip install -U agy-bili
```

- **Claude Code**:
```bash
claude mcp add agy-bili -- uvx --from agy-bili agy-bili-mcp
```

- **OpenAI Codex CLI**:
```bash
codex mcp add agy-bili -- uvx --from agy-bili agy-bili-mcp
```

- **Cursor / Windsurf / Generic MCP JSON** (`mcp.json` / `mcp_config.json`):
```json
{
  "mcpServers": {
    "agy-bili": {
      "command": "uvx",
      "args": ["--from", "agy-bili", "agy-bili-mcp"]
    }
  }
}
```

Or if installed via `pip install agy-bili`, set `"command": "agy-bili-mcp"`, run `agy-bili ui` anytime for the local visual workbench, or run CLI study exports directly:

```bash
agy-bili note <URL> --all-parts --with-slides --with-peaks --anki-csv
agy-bili export-fav <MEDIA_ID_OR_URL> --format md
```

## MCP Tools

| Tool | Purpose |
| :--- | :--- |
| `bili_login` | `start` (generate local QR), `poll` (finish login), `status`, `refresh`, `logout` |
| `bili_extract` | Video metadata/chapters/transcript (`overview`, `cursor`, `at_time`, `query`), plus auto-routed dynamic/Opus & column article (`cv`) reading |
| `bili_series` | Multi-part (`?p=1..N`), collection (`ugc_season`), and series directory, cross-P subtitle search, and batch Obsidian `[[wikilink]]` export |
| `bili_comments` | Pinned, `hot`, or `latest` comments with nested replies (videos, dynamics/Opus, and articles) |
| `bili_danmaku` | Evenly sampled timestamped on-screen danmaku |
| `bili_media` | On-demand FFmpeg `peaks` (danmaku-peak contact sheet), `storyboard` (uniform grid), `frames` (JPG), `audio` (`.m4a`), or `clip` (`.mp4`) |
| `bili_search` | WBI-signed Bilibili video search (`relevance`, `latest`, `views`, `favorites`) |
| `bili_list` | Read-only Watch History (`history`), Watch Later (`toview`), Favorites (`fav`), and UP uploads (`user`) |
| `bili_doctor` | Verify login validity, WBI signing reachability, FFmpeg, and local cache |

## Privacy & Compliance

- Credentials stay strictly on your local machine in `~/.agy-bili/login-state.json`. Never commit or share this file.
- `agy-bili` only accesses public video endpoints and content visible to your own authorized session. It does not bypass DRM, paywalls, or anti-bot challenges. Intended strictly for personal study and research.

## Glama MCP Directory

Browse `agy-bili`'s tools, quality score, and test it online with [MCP Inspector](https://glama.ai/mcp/inspector) on the [Glama MCP server listing](https://glama.ai/mcp/servers/HFZL4444/agy-bili).

[![agy-bili MCP server](https://glama.ai/mcp/servers/HFZL4444/agy-bili/badges/card.svg)](https://glama.ai/mcp/servers/HFZL4444/agy-bili)

## Development & Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for architecture guardrails and PR guidelines.

```bash
pip install -e ".[dev]"
python scripts/release_check.py
```

## License

Released under the [MIT License](LICENSE).
