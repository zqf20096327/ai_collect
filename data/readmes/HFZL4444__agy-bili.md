# agy-bili

**100% Read-Only, Ultra-Low-Token Bilibili Knowledge Plugin & MCP Server (`v1.0` Stable) for Google Antigravity, Claude Code, Codex, Cursor, Windsurf, and VS Code**

[![CI](https://github.com/HFZL4444/agy-bili/actions/workflows/ci.yml/badge.svg)](https://github.com/HFZL4444/agy-bili/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/agy-bili)](https://pypi.org/project/agy-bili/)
[![Release](https://img.shields.io/github/v/release/HFZL4444/agy-bili)](https://github.com/HFZL4444/agy-bili/releases)
[![Glama MCP](https://glama.ai/mcp/servers/HFZL4444/agy-bili/badges/score.svg)](https://glama.ai/mcp/servers/HFZL4444/agy-bili)
[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/hfzl4444/agy-bili)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

English | [简体中文](README.zh-CN.md)

![agy-bili 15s Workflow Demo](docs/demo.gif)

![agy-bili Transcript-First Pipeline](docs/architecture.svg)

Sending a `b23.tv` or `bilibili.com` link directly to an AI coding agent normally hits three walls: logged-out players cap playback at 30 seconds and hide recent comments, overseas VPN/TUN proxies trigger Bilibili `-352` / `412` anti-bot limits, and feeding raw video burns massive multimodal token quotas.

`agy-bili` solves all three with a **Transcript First, On-Demand Vision, Local Second-Brain** architecture — strictly **100% read-only**, locked at **9 ultra-lean MCP tools** (`~126` lazy idle tokens, `~70 MB` idle RSS).

---

## Core Capabilities (`v1.0` Stable)

- **Transcript-First & Multi-Target Auto-Routing (`bili_extract`, `bili_series`)**:
  - Auto-routes `b23.tv` short links, mobile share text, `BV`/`av` IDs, `?p=N` multi-part lectures, UP collections (`ugc_season`), dynamics/Opus (`t.bilibili.com`, `bilibili.com/opus/...`), column articles (`cv...`), UP spaces (`space.bilibili.com/<mid>`), and bangumi (`bangumi/play/ep|ss`, public synopsis & reviews only).
  - Returns official WBI-signed AI outlines (`ai_summary`), chapters, native tags, and cursor-paged subtitles (`overview`, `cursor`, `at_time`, `query`), prioritizing human-uploaded `"zh"` tracks over `"ai-zh"` and pruning **-89%** of repeated metadata on continuation pages.
  - Rate-limited concurrent cross-part subtitle search (`Semaphore(4)` + warm cache reuse) pinpoints exact episode & `MM:SS` hits across 40+ hour courses.
- **Patch-Aligned Visual Storyboards, Hear×See Sync & Zero-Cloud Local ASR (`bili_media`)**:
  - `mode="slides"`: HTTP Range-Seek oversampling + perceptual dHash deduplication packs distinct PPT/board/code slides into **one 32px patch-aligned contact sheet**, paired with interval-accurate spoken `slide_anchors`.
  - `mode="peaks"`: Danmaku-density & study-keyword curve packs Top-1/Top-2 hero tiles larger on a weighted 32px-aligned sheet.
  - `mode="audio"` / `mode="podcast"`: Zero-reencode DASH `-c:a copy` audio (`3.99ms` cached reuse) or `32k 16kHz mono` speech mode (~50% smaller) for 2–3h podcasts.
  - Optional offline ASR (`agy-bili setup-asr`, `transcribe="local"`): pure-stdlib CUDA / Apple Silicon / CPU hardware advisor supporting `faster-whisper`, `whisper.cpp` (auto `.m4a` → 16kHz WAV), and `whisper` CLI with **zero forced heavy dependencies**. Transcripts persist in `~/.agy-bili/asr_cache/` (`<1ms` repeat hits).
- **Local SQLite FTS5 Second Brain & Portable Backups (`bili_list(source="vault")`, `agy-bili vault`)**:
  - Automatically indexes watched subtitles, tags, dynamics, articles, and favorites into `~/.agy-bili/vault.db` with anti-zero-recall BM25 (`AND` → relaxed `OR` fallback) and optional local vector RRF (`fastembed` / Ollama).
  - Cross-video viewpoint comparison (`sort="compare"` / `agy-bili vault --compare`) groups moments across distinct UPs with `?t=` jump links.
  - Portable zero-credential backups (`agy-bili vault --export / --import`) migrate your vault and permanent ASR cache across machines as `.zip`, `.json`, or Obsidian Markdown folders.
- **Comment Errata & Pitfall Radar 2.0 (`bili_comments`)**:
  - Paginates pinned, `hot` (with sub-reply hydration), and chronological `latest` comments while automatically extracting high-signal `errata` (`勘误`), `pitfall` (`避坑`), `summary` (`课代表`), and `timestamp` cards (`<1ms`).
- **Illustrated Obsidian Study Packs, Anki CSV & Read-Only Feeds**:
  - Incremental `manifest.json` course export (`--all-parts --with-slides --with-peaks --anki-csv`) embeds PPT sheets, Hear×See timelines, errata cards, `00_课程总目录.md` `[[wikilinks]]`, and UTF-8-SIG Anki CSVs; `agy-bili export-fav` exports Favorites folders to `md`/`csv`/`json`.
  - Read-only discovery via `bili_search` and `bili_list` (`history`, `toview`, `fav`, `user`, `feed` followed UPs, `popular`, and `rank` category rankings).
- **Adaptive Light/Dark Antigravity Sidecar, Multi-Profile Isolation & Doctor 2.0**:
  - Native Auxiliary Pane `[AGY Bili](sidecar://agy-bili/bili_pane/)` (and `agy-bili ui`) with adaptive Light/Dark themes, visual QR login, Knowledge Board multi-select comparison prompts, and OS-native clipboard bridge.
  - Scan once with silent RSA-OAEP `cookie/refresh` rotation, direct-first proxy bypass (`trust_env=False`), `--profile` / `AGY_BILI_PROFILE` account isolation, dual WBI+Passport Clash TUN diagnostics (`bili_doctor`), deterministic error envelopes, and `untrusted_content: true` prompt-injection isolation.

### Live Contact-Sheet Preview (`bili_media(mode="storyboard", count=6)`)

![6-Frame Timestamped Storyboard Demo](docs/storyboard-demo.jpg)

---

## Quick Install

Requires **Python 3.10+** (and optional **FFmpeg** on `PATH` for `bili_media` frames/audio/clips).

### 1. Google Antigravity (One-Line Install — No Git Required)

> **Note on Marketplaces**: Antigravity's built-in `Plugins → Marketplace` only lists official Google/partner plugins. Install `agy-bili` directly with the one-liner below (works even without `git` installed), or search `agy-bili` inside the third-party community **AGY Market** plugin.

**Windows (PowerShell):**
```powershell
irm https://raw.githubusercontent.com/HFZL4444/agy-bili/main/install.ps1 | iex
```

**macOS / Linux:**
```bash
curl -fsSL https://raw.githubusercontent.com/HFZL4444/agy-bili/main/install.sh | sh
```

Sign in once via the Antigravity **AGY Bili** sidebar QR tab, ask the agent to run `bili_login(action="start")`, or run `~/.gemini/config/plugins/agy-bili/.venv/Scripts/agy-bili login` (`.../bin/agy-bili login` on macOS/Linux).

### 2. Claude Code / Codex / Cursor / Windsurf / VS Code MCP

```bash
# Claude Code
claude mcp add agy-bili -- uvx --from agy-bili agy-bili-mcp

# OpenAI Codex CLI
codex mcp add agy-bili -- uvx --from agy-bili agy-bili-mcp

# Standalone CLI & Local Web Workbench via PyPI
pip install -U agy-bili
agy-bili ui
```

**Cursor / Windsurf (`mcp.json`) & VS Code (`.vscode/mcp.json` using `"servers"`):**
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

### 3. CLI Study & Second-Brain Cheatsheet

```bash
# Export illustrated Obsidian course pack + Hear×See timeline + Anki flashcards (incremental)
agy-bili note <COURSE_URL> --all-parts --with-slides --with-peaks --anki-csv

# Export a Bilibili Favorites folder read-only (md | csv | json)
agy-bili export-fav <MEDIA_ID_OR_URL> --format md

# Optional local offline ASR hardware check & setup (zero cloud cost)
agy-bili setup-asr

# Cross-video viewpoint comparison & portable zero-credential vault backup/restore
agy-bili vault "keyword" --compare
agy-bili vault --export ./my-bili-vault.zip
agy-bili vault --import ./my-bili-vault.zip

# Multi-account read-only profile isolation & shell completion
agy-bili --profile study doctor
agy-bili --install-completion
```

---

## Frozen 1.0 MCP Tool Contract (9 Tools)

| Tool | Purpose |
| :--- | :--- |
| `bili_login` | Local QR login lifecycle (`start`, `poll`, `status`, `refresh`, `logout`) |
| `bili_extract` | Video metadata, AI summary, chapters, native tags & paged subtitles (`overview`, `cursor`, `at_time`, `query`, `lang`), plus Opus, `cv` articles, UP spaces & bangumi |
| `bili_series` | Multi-part/collection `outline`, concurrent cached cross-P `search`, and incremental `export_notes` (`with_slides`, `anki_csv`) |
| `bili_comments` | Pinned, `hot`, and chronological `latest` comments + sub-replies + automatic Errata/Pitfall/Summary `radar` |
| `bili_danmaku` | Evenly sampled timestamped on-screen danmaku |
| `bili_media` | 32px patch-aligned `slides` (with `slide_anchors`), weighted `peaks`, `storyboard`, `frames`, fast `-c:a copy` `audio`, 32k `podcast`, `clip`, and `transcribe="local"` |
| `bili_search` | WBI-signed Bilibili video search (`relevance`, `latest`, `views`, `danmaku`, `favorites`) |
| `bili_list` | Read-only `history`, `toview`, `fav`, `user`, `feed` (following), `popular`, `rank` (categories), and local `vault` (`sort="compare"` / `"semantic"`) |
| `bili_doctor` | Dual WBI + Passport reachability, Clash TUN/overseas proxy hints, profile status, FFmpeg, vault, and hardware-aware ASR diagnostics |

---

## Privacy, Security & Governance

- **100% Local & Read-Only**: Credentials stay strictly in `~/.agy-bili/login-state.json` (with user-only POSIX `0600` / Windows ACL permissions), session cookies are domain-scoped strictly to `.bilibili.com` (never passed to FFmpeg `argv`, redirects, or third-party hosts), MCP note exports stay bounded inside `~/.agy-bili/notes` (or `AGY_BILI_EXPORT_ROOTS`), and all portable vault backups exclude credentials. `agy-bili` never performs write actions and never bypasses DRM, paywalls, or CAPTCHAs. Optional tuning: `AGY_BILI_FFMPEG_CONCURRENCY=1..8`. See [SECURITY.md](SECURITY.md) and [CHANGELOG.md](CHANGELOG.md).
- **Automated Efficiency Gate**: Every change must pass `python scripts/release_check.py` (Ruff, pytest, schema token guard, memory RSS/heap budgets, and latency benchmarks). See [CONTRIBUTING.md](CONTRIBUTING.md).

[![agy-bili MCP server](https://glama.ai/mcp/servers/HFZL4444/agy-bili/badges/card.svg)](https://glama.ai/mcp/servers/HFZL4444/agy-bili)

## License

Released under the [MIT License](LICENSE).
