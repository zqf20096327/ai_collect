# Hermes NotebookLM Bridge

[![Python](https://img.shields.io/badge/python-3.10%2B-blue)](https://www.python.org/)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![NotebookLM](https://img.shields.io/badge/notebooklm-API-orange)](https://notebooklm.google.com)

Bridge [NotebookLM](https://notebooklm.google.com) research artifacts into your publishing pipeline via [Hermes Agent](https://github.com/AzamatSafarov/llm-wiki).

**What it does:** One command. Creates a NotebookLM notebook, adds your sources, generates audio / cover / slides, downloads them, compresses for each platform (Telegram audio, Bluesky images), and drops everything into `assets/{slug}/` ready for publishing.

**What it does NOT do:** It does NOT bypass Google auth with black magic. You export cookies from your Chrome browser once. After that the pipeline runs headlessly.

---

## Quickstart

```bash
# 1. Clone and install
gh repo clone AzamatSafarov/hermes-notebooklm-bridge
cd hermes-notebooklm-bridge
pip install -r requirements.txt

# 2. Export cookies from Chrome (one-time)
#    - Log into notebooklm.google.com in Chrome
#    - Use the bookmarklet in /tools/ or any cookie-export extension
#    - Save as Netscape format

# 3. Convert cookies
python convert_netscape_cookies.py ~/Downloads/notebooklm_cookies.txt

# 4. Run pipeline
python notebooklm_pipeline.py \
  --title "My Article" \
  --source "https://example.com/whitepaper.pdf" \
  --source "https://example.com/blog-post" \
  --artifacts "audio,infographic" \
  --output-dir assets
```

Assets appear in `assets/my-article/`:
```
assets/my-article/
  cover.png           # raw infographic from NotebookLM
  cover_bluesky.jpg   # 800px wide, under 2MB
  audio.mp3           # raw podcast, ~30MB
  audio_telegram.mp3  # 48kbps mono, ~8MB
```

---

## Why This Exists

NotebookLM generates excellent artifacts: two-voice podcasts, infographics, slide decks. But the UX is manual. You click each artifact, download, rename, compress, move. For daily publishing this is a 30-minute tax on every article.

This pipeline automates the tax. You write the prompt; the pipeline handles files.

---

## Architecture

```
┌─ Your sources (URL / PDF / query)
│
▼
┌─ NotebookLM notebook (created via API)
│   Sources indexed → NotebookLM builds knowledge base
▼
┌─ Parallel artifact generation
│   audio → poll → download → ffmpeg compress (48kbps mono)
│   infographic → poll → download → ffmpeg resize (800px, jpg)
│   [mindmap / slidedeck optional]
▼
└─ assets/{slug}/ ready for platform routing
    Dev.to: embed cover.png
    Telegram: send audio_telegram.mp3
    Bluesky: attach cover_bluesky.jpg
    LinkedIn: upload slides.pdf
```

---

## Authentication: The Cookie Export Hack

Google blocks headless Playwright. The only reliable auth is exporting cookies from your real browser session.

### Method A — Chrome bookmarklet (fastest)

1. Install the bookmarklet: copy the code from `tools/cookie-bookmarklet.js`
2. Add as bookmark in Chrome
3. Visit `notebooklm.google.com` while logged in
4. Click bookmark → saves `notebooklm_cookies.txt`

### Method B — Extension

Any cookie-export extension that saves Netscape format for domains `google.com` and `notebooklm.google.com`.

### Convert

```bash
python convert_netscape_cookies.py notebooklm_cookies.txt
# writes ~/.notebooklm/profiles/default/storage_state.json
```

That's it. 23 cookies are typically enough for a full session.

---

## Artifact Types

| Artifact | Command | Output | Best For |
|---|---|---|---|
| Audio Overview | `--artifacts audio` | MP3 | Telegram voice, podcast feeds |
| Infographic | `--artifacts infographic` | PNG | Dev.to cover, social cards |
| Mind Map | `--artifacts mindmap` | JSON | Architecture articles |
| Slide Deck | `--artifacts slidedeck` | PDF | LinkedIn carousel, presentations |

---

## Pipeline Options

```bash
python notebooklm_pipeline.py \
  --title "My Article" \              # slugifies to my-article
  --source "https://..." \           # URL, file path, or research query
  --source "~/docs/paper.pdf" \
  --artifacts "audio,infographic,slidedeck" \
  --output-dir assets \              # default: assets/
  --refresh-cookies                   # auto-convert new cookie export if found
```

---

## Hermes Agent Integration

This repo is designed to be called from Hermes Agent as a skill. Typical trigger:

```
generate notebooklm article for "Stoic Productivity"
```

Hermes:
1. Calls `notebooklm_pipeline.py`
2. Receives asset paths
3. Writes platform-native drafts (Dev.to, Telegram, Bluesky...)
4. Publishes or queues for review

See `examples/hermes-skill-call.py`.

---

## Dependencies

| Tool | Role |
|---|---|
| `notebooklm-py` | CLI + Python API wrapper for NotebookLM |
| `ffmpeg` | Audio compression (Telegram) and image resize (Bluesky) |
| `requests` | Download artifacts from Google Cloud Storage URLs |
| `playwright` | Only needed once—install Chromium for the converter script |

---

## What We Learned the Hard Way

| Problem | Solution |
|---|---|
| Playwright login fails with "browser not secure" | Use cookie export from real Chrome |
| `--prompt` flag does not exist | Positional arguments only for infographic |
| `--wait` times out after 60s | Always `--json` for task_id, then poll |
| `mind-map` rejects `--style` / `--orientation` | Only `--instructions` accepted |
| Raw audio 30MB exceeds Telegram 20MB | `ffmpeg -b:a 48k -ac 1` → ~8MB |
| Raw PNG 2.8MB exceeds Bluesky 2MB | `ffmpeg -vf scale=800:-1 -q:v 3` → ~400KB |

---

## License

MIT — see [LICENSE](LICENSE).

---

*Built with Hermes Agent. EN articles: [Medium](https://lnkd.in/erveaaGt) | Web3: [Paragraph](https://lnkd.in/eUJWWu3a) | [X](https://x.com/Azamat_Safarov)*
