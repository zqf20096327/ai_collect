# agy-bili

**100% Read-Only, Transcript-First Bilibili Reader Plugin & MCP Server for Google Antigravity, Claude Code, and Codex**

[![CI](https://github.com/HFZL4444/agy-bili/actions/workflows/ci.yml/badge.svg)](https://github.com/HFZL4444/agy-bili/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/HFZL4444/agy-bili)](https://github.com/HFZL4444/agy-bili/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

English | [简体中文](README.zh-CN.md)

![agy-bili Transcript-First Pipeline](docs/architecture.svg)

Sending a `b23.tv` or `bilibili.com` link to an AI coding agent normally hits three walls: logged-out browser players cap playback at 30 seconds and hide recent comments, overseas VPN proxies trigger Bilibili `-352` / `-412` rate limits, and feeding raw video burns huge multimodal token quotas.

`agy-bili` solves all three with a **Transcript First, On-Demand Vision** architecture inspired by `dsh-bilibili`, built natively for **Google Antigravity** (and standard MCP clients) in Python:

- **Direct-First Proxy Resilience**: Connects directly to Bilibili endpoints (`trust_env=False`) and strips proxy env vars from FFmpeg stream fetches by default so keeping Clash/VPN on for AI models won't trigger Bilibili overseas-IP throttling. Override anytime with `AGY_BILI_PROXY=system` or `AGY_BILI_PROXY=http://127.0.0.1:7897`.
- **Scan Once, Stay Signed In**: Local Bilibili Web QR login stores `SESSDATA`, `bili_jct`, and `refresh_token` (`ac_time_value`) locally in `~/.agy-bili/login-state.json` and automatically performs RSA-OAEP-SHA256 `cookie/refresh` rotation before cookies expire—no F12 cookie hunting and no repeated scans.
- **Official AI Summary + Cursor-Paged Subtitles (`bili_extract`)**: Resolves `b23.tv` short links, mobile share text, `BV`/`av` IDs, and `?p=2` multi-part videos; returns Bilibili's official WBI-signed AI outline (`ai_summary`), chapters, and CC/AI subtitles with `overview`, `cursor` paging, `at_time` windows, `lang` selection, and `query` keyword search.
- **Hot & Latest Comments Radar (`bili_comments`)**: Multi-page pagination up to 50 comments across pinned, `hot` (with automatic sub-reply hydration), and **`latest` chronological comments** so your agent catches real-world feedback like "this tutorial stopped working last week".
- **Native Antigravity Visual Sidebar (`sidecars/bili_pane/`) & Local Web UI (`agy-bili ui`)**: Open `[AGY Bili](sidecar://agy-bili/bili_pane/)` right inside Antigravity's Auxiliary Pane to scan the QR login code visually, browse Watch History / Watch Later / Favorites cards, inspect official AI summaries and latest comment gotchas, preview 6-frame storyboards, and export Obsidian notes—zero Node.js dependencies, loopback `127.0.0.1` + CSRF token guard.
- **On-Demand FFmpeg Danmaku-Peak Storyboards, Uniform Grids, Keyframes, Audio & Clips (`bili_media`)**:
  - `mode="peaks"`: Computes a 10-second danmaku density curve (boosting study/highlight cues like 截图 / 记笔记 / 总结 / 高能), HTTP Range-Seeks straight to the top 6 well-spaced peak moments, stamps rank + danmaku count pills, and stitches them into **one ~130 KB highlight contact sheet** alongside sample danmaku.
  - `mode="storyboard"`: Captures 6 evenly spaced frames via HTTP Range-Seek, stamps `MM:SS` labels, and stitches them into **one compact ~130 KB contact-sheet JPG** so an agent can visually scan a whole video in a single image call.
  - `mode="frames"`: HTTP Range-Seeks directly to exact timestamps (e.g. `["03:20", "08:45"]`) without downloading the entire video.
  - `mode="audio"`: Extracts a lightweight `.m4a` track when a video has no subtitles—Antigravity's native `read_file` can listen directly without installing local Whisper.
  - `mode="clip"`: Extracts a short segment (`<= 120s`) for native video viewing.
- **Read-Only Discovery & Zero-Copy History (`bili_search`, `bili_list`, `agy-bili note`)**:
  - Search Bilibili videos by keyword (`relevance` / `latest` / `views` / `favorites`).
  - Pull your **Watch History (`history`)** ("summarize the video I just watched on Bilibili!"), **Watch Later (`toview`)**, **Favorites (`fav`)**, or any **UP uploader's (`user`)** recent uploads.
  - Export Obsidian/Notion-ready Markdown notes (`agy-bili note <url> -o note.md`) with YAML frontmatter, official AI summary, chapters, timestamped subtitles, and comments.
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

## Using with Any Standard MCP Client (Claude Code / Codex / Cursor)

```bash
pip install -e .
```

Add to your MCP config:

```json
{
  "mcpServers": {
    "agy-bili": {
      "command": "agy-bili-mcp"
    }
  }
}
```

## MCP Tools

| Tool | Purpose |
| :--- | :--- |
| `bili_login` | `start` (generate local QR), `poll` (finish login), `status`, `refresh`, `logout` |
| `bili_extract` | Metadata, chapters, and bounded transcript (`overview`, `cursor`, `at_time`, `query`) |
| `bili_comments` | Pinned, `hot`, or `latest` comments with nested replies |
| `bili_danmaku` | Evenly sampled timestamped on-screen danmaku |
| `bili_media` | On-demand FFmpeg `peaks` (danmaku-peak contact sheet), `storyboard` (uniform grid), `frames` (JPG), `audio` (`.m4a`), or `clip` (`.mp4`) |
| `bili_search` | WBI-signed Bilibili video search (`relevance`, `latest`, `views`, `favorites`) |
| `bili_list` | Read-only Watch History (`history`), Watch Later (`toview`), Favorites (`fav`), and UP uploads (`user`) |
| `bili_doctor` | Verify login validity, WBI signing reachability, FFmpeg, and local cache |

## Privacy & Compliance

- Credentials stay strictly on your local machine in `~/.agy-bili/login-state.json`. Never commit or share this file.
- `agy-bili` only accesses public video endpoints and content visible to your own authorized session. It does not bypass DRM, paywalls, or anti-bot challenges. Intended strictly for personal study and research.

## Development

```bash
pip install -e ".[dev]"
ruff check src tests scripts
pytest -v
```

## License

Released under the [MIT License](LICENSE).
