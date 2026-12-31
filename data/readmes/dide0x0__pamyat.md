# Память

[![CI](https://github.com/dide0x0/pamyat/actions/workflows/ci.yml/badge.svg)](https://github.com/dide0x0/pamyat/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/dide0x0/pamyat?color=2dd4bf)](https://github.com/dide0x0/pamyat/releases)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-3776ab.svg)](pyproject.toml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[العربية](README.ar.md) · **English**

![Память — search your WhatsApp, Telegram, Discord, Signal, and Slack chats locally](docs/assets/banner.svg)

> **Search years of WhatsApp, Telegram, Discord, Signal, and Slack chats in natural language — without your data leaving your device.**

**Память** (Russian for "memory") is a fully local command-line tool. It imports chat exports from WhatsApp, Telegram, Discord, Signal, and Slack (plus chat screenshots through local OCR), builds a hybrid index (keywords + semantic) inside one SQLite file, and answers your questions in natural language. Use it from the terminal, or connect local agents through the built-in MCP server. No account, no API, no keys, and no chat data leaves your device.

```bash
pip install pamyat
pamyat demo
```

`pamyat demo` builds a sample database in seconds and answers a first question — with no setup.

![pamyat demo terminal output](docs/assets/demo.svg)

---

## The problem

- Literal search gets lost among thousands of messages: you type one word and cannot find what you need.
- Natural questions like "When did we agree on the travel date?" or "What did Ahmed promise about the project?" get no answer from traditional search.
- Most tools upload your chats to the cloud.
- Existing tools are either for one system (macOS) or do not combine WhatsApp, Telegram, Discord, Signal, and Slack with good Arabic support.

**Память** solves all of this in one light tool: export file + SQLite + hybrid search + local summaries.

## Features

| Feature | Description |
|---|---|
| Flexible import | WhatsApp `.txt` (Android and iOS, Arabic/English, multi-line messages), Telegram `.json` and `.html`, Discord (DiscordChatExporter JSON), Signal Desktop `.txt`, and Slack workspace exports (workspace folder, single channel, or daily JSON). Folders of mixed exports import in one command. |
| Screenshot OCR | Import chat screenshots (`.png`, `.jpg`, `.jpeg`, `.webp`, `.tif`, `.tiff`) with local Tesseract, or run `pamyat ocr <image>` to print text or WhatsApp-style lines. Results are cached, and images never leave the device. |
| Hybrid search | FTS5 (BM25) + vectors (`sqlite-vec` or a portable fallback) + RRF fusion; `--chat`, `--platform`, `--sender`, and `--since` / `--until` work in every mode |
| Query syntax | Inline `from:`, `chat:` / `in:`, `platform:`, `since:`, `until:` (Arabic: `من:`, `في:`, `منصة:`, `منذ:`, `حتى:`), `"exact phrases"`, and `-word` / `-"phrase"` exclusions |
| Context view | `pamyat context <id>` shows a search hit with the messages before and after it in the same chat |
| People | `pamyat people` lists senders ranked by message count with chats, platforms, and first/last dates |
| Topic timeline | `pamyat topics` splits each chat into bursts separated by quiet gaps and labels every topic with keywords, participants, message count, and its first message; optional `--chat`, `--platform`, `--since` / `--until`, `--gap`, and `--limit` |
| Natural language search | "موعد السفر" or "وعود أحمد" with context, date, and sender |
| Arabic search | Normalizes letter variants and diacritics, expands common dialect words and phrases ("ابغى" → "أريد", "شلون" → "كيف", "وين" → "أين", "شو" → "ماذا"), and applies light stemming so "التقرير" and "تقرير" match |
| Arabic summaries | Through local Ollama (`granite3.2:8b`) with fixed, skimmable Arabic sections |
| Commitment extraction | "Who promised what and when" as a structured JSON array |
| Export | Markdown, JSON, CSV, or a standalone HTML page (RTL-ready, inline CSS, no scripts) with `--since` / `--until` |
| 100% local | No chat data leaves your device: only `localhost` for Ollama, plus a one-time model download if you install `[semantic]` |
| Fallback index | Works fully without model downloads: word and n-gram matching with one command |
| JSON | `--json` for every command that fits integration and automation |
| Local agents (MCP) | `pamyat mcp` serves search, context, people, chats, topics, summaries, and tasks to MCP clients over stdio through the optional `pamyat[mcp]` extra |

## Quick start

### 1. Install

Install from PyPI:

```bash
# Core (light)
pip install pamyat

# Real semantic search + sqlite-vec
pip install "pamyat[semantic]"
```

Or install straight from source:

```bash
git clone https://github.com/dide0x0/pamyat.git
pip install "./pamyat[semantic]"
```

Requires Python 3.11 or newer. The core depends only on `typer`, `rich`, and `httpx`. Install the optional extras only if you need them, for example `pamyat[semantic]` for embeddings.

### 2. Try it in 30 seconds

```bash
pamyat demo
```

It imports two sample chats (WhatsApp and Telegram), builds the index, and prints the best results for the question "موعد السفر".

### 3. Import your chats

**WhatsApp:** From the app: open the chat → menu → "More" → "Export chat" → "Without media". You get a `.txt` file.

**Telegram (Telegram Desktop):** Settings → Advanced → "Export Telegram data" → select "Chats" → JSON or HTML. You get a `result.json` or `messages.html` file; both work.

**Discord:** Use [DiscordChatExporter](https://github.com/Tyrrrz/DiscordChatExporter) (GUI or CLI) to export a channel as JSON. You get a `.json` file.

**Signal (Signal Desktop):** Open the chat → menu → "Export chat" to save it as a `.txt` file.

**Slack:** Workspace menu → Tools & settings → Workspace settings → Import/Export Data → Export → choose a date range. Unzip the download; the folder with `users.json`, `channels.json`, and the channel folders is the export. Import the whole folder, or a single channel folder if you prefer.

**Screenshots:** Install [Tesseract](https://github.com/tesseract-ocr/tesseract) with Arabic language data (`ara`, and `eng` if you want `ara+eng` mixed text) and make sure `tesseract` is on `PATH`. For example: Windows [UB Mannheim build](https://github.com/UB-Mannheim/tesseract/wiki), `brew install tesseract tesseract-lang` on macOS, or `sudo apt install tesseract-ocr tesseract-ocr-ara` on Debian/Ubuntu. Then import the images directly; `pamyat doctor` reports whether the engine is available.

```bash
pamyat import chat.txt
pamyat import result.json --chat "فريق العمل"
pamyat import messages.html --chat "فريق العمل"
pamyat import general.json --platform discord
pamyat import signal-chat.txt
pamyat import slack-export/
pamyat import exports/          # any folder of exports, mixed platforms too
pamyat import *.txt --platform whatsapp
pamyat import screenshot.png --chat "فريق العمل"
pamyat ocr screenshot.png --lang ara+eng
pamyat ocr screenshot.png --format whatsapp --date 2025-01-15
```

Import is safe to repeat: importing the same file again adds no duplicate messages. Slack user mentions and channel links become readable names (`@name`, `#channel`), links keep their labels, join/leave noise is skipped, and messages with only an attachment or file keep that attachment's summary or file name. Slack timestamps are stored in UTC. Each screenshot becomes one message with sender `OCR`, the image's EXIF `DateTimeOriginal` (or file modification time) as its timestamp, and the file name (or `--chat`) as its chat name. OCR results are cached in the database, so re-importing the same image does not run Tesseract again; importing with a newer engine version or a different `--lang` is treated as a new fingerprint. Empty OCR output is skipped.

### 4. Build the semantic index

```bash
pamyat embed
```

- With `[semantic]`: uses `fastembed` and the `intfloat/multilingual-e5-small` model (384 dimensions). The model is downloaded once, then works without a network.
- Without it: uses the `hash` fallback index (words + letters) at once.

### 5. Ask

```bash
pamyat search "متى اتفقنا على موعد السفر؟"
pamyat search "وعود أحمد" --chat "العمل" --limit 5
pamyat search "خطة التسويق" --mode semantic
pamyat search "تقرير المشروع" --since 2024-05-01 --until 2024-05-31
pamyat search "موعد السفر" --sender "أحمد"
pamyat search "التقرير" --json
pamyat search "موعد السفر" --platform whatsapp
```

`--since` and `--until` take `YYYY-MM-DD`, include both boundary days, and work with `--mode`, `--chat`, `--platform`, `--sender`, `--limit`, and `--json`. `--sender` takes the full name as search results show it. `--platform` accepts `whatsapp`, `telegram`, `discord`, `signal`, `slack`, or `screenshot`. The same date bounds work with `pamyat export`, for example `pamyat export --chat "Team" --since 2024-05-01 --until 2024-05-31 --format csv`.

You can also put filters directly in the query:

```bash
pamyat search 'موعد السفر from:أحمد since:2024-05-01'
pamyat search '"خطة التسويق" -مسودة' --chat "العمل"
pamyat search 'platform:slack from:Ahmed deploy' --limit 5
pamyat search 'from:Sara until:2024-05-31' --json
```

- Filters: `from:NAME`, `chat:NAME` (or `in:NAME`), `platform:NAME`, `since:YYYY-MM-DD`, `until:YYYY-MM-DD`. Arabic operators work too: `من:`, `في:`, `منصة:`, `منذ:`, and `حتى:`.
- Quote values with spaces, for example `from:"Ahmed Ali"`.
- `"exact phrase"` finds the words next to each other; `-word` or `-"phrase"` excludes matching messages.
- An inline filter and its flag must agree. Conflicting values stop with a clear error instead of guessing.
- A query made only of filters or exclusions lists matching messages, newest first.
- Inline syntax works in `hybrid`, `fts`, and `semantic` modes. Exclusions remove matching messages from keyword and semantic candidates before ranking; quoted phrases are matched word for word by keyword search.

Search results in the terminal show each message's `#id`, which you can pass to `pamyat context`.

### 6. Read around a hit and see who is in the archive

```bash
pamyat context 42 --before 3 --after 3
pamyat people --chat "فريق العمل"
pamyat people --platform slack --since 2024-05-01 --json
```

`pamyat context` prints one message with up to `--before` and `--after` neighbors from the same chat and platform (default 2 each, maximum 50). It accepts the id from `search --json` or the `#id` shown in terminal results.

`pamyat people` ranks senders by message count and shows their chat count, platforms, and first/last message dates. It accepts `--chat`, `--platform`, `--since`, `--until`, `--limit` (default 50, max 500), and `--json`.

### 7. See topics over time

```bash
pamyat topics
pamyat topics --chat "رحلة العمل" --gap 12
```

### 8. Export a chat

```bash
pamyat export --chat "فريق العمل" --format html -o team.html
pamyat export --chat "Team" --since 2024-05-01 --until 2024-05-31 --format csv
```

`pamyat export` writes one chat in chronological order as Markdown (default), JSON, CSV, or HTML. The HTML export is a single self-contained page with inline CSS, right-to-left layout for Arabic chats, `dir="auto"` text blocks for mixed messages, and no scripts or external resources. Open it in any browser or print it; it works offline.

## MCP server for local agents

```bash
pip install "pamyat[mcp]"
pamyat mcp
```

`pamyat mcp` runs an MCP server over stdio that exposes Память's index to local agents (Claude Desktop, Cursor, Continue, and other MCP clients). It provides `search_chats`, `list_chats`, `chat_stats`, `message_context`, `list_people`, `topic_timeline`, `summarize_chat`, and `extract_tasks`. `search_chats` accepts the same inline query syntax and `platform` filter as the CLI.

Configure your client to run `pamyat mcp` (or `python -m pamyat.mcp_server`). See `docs/mcp.md` for the exact setup snippets.

## How it works

1. **Import** — messages are stored in a SQLite file (`~/.pamyat/pamyat.db` by default, or `--db`). Chat screenshots become messages through local Tesseract OCR, cached by image hash, engine version, and language.
2. **Query parsing** — inline filters, quoted phrases, and exclusions are split out and checked against any flags before searching.
3. **Normalization** — Arabic spelling variants and diacritics are normalized before indexing, so "موعد" and "مَوعد" match.
4. **FTS5** — keyword search with BM25 ranking, Arabic synonym and dialect expansion, and light stemming.
5. **Vectors** — optional semantic search through `sqlite-vec` or a portable fallback.
6. **Fusion** — hybrid search combines FTS5 and vectors with Reciprocal Rank Fusion (RRF).
7. **Summaries** — through a local Ollama instance, with fixed skimmable Arabic sections.

## Privacy

- Chat data stays on your device. The database file is created with mode `0600` (owner-only).
- No network access is made except to a local Ollama instance on `localhost`.
- Screenshot OCR runs the local `tesseract` binary; images are never sent to a cloud OCR service, and extracted text is stored only in your database.
- Disk encryption (BitLocker/FileVault) is recommended for the database file.

## Commands

| Command | Description |
|---|---|
| `pamyat import <path...>` | Import chat exports, screenshots, folders, or a Slack export folder |
| `pamyat ocr <image>` | Extract text from one chat screenshot locally (text or WhatsApp format, `--json`) |
| `pamyat embed` | Build the semantic index |
| `pamyat search <query>` | Search messages, with flags or inline filters |
| `pamyat context <id>` | Show one message with its neighbors in the same chat |
| `pamyat people` | List senders by message count and active dates |
| `pamyat topics` | Show topic bursts over time |
| `pamyat export` | Export messages to Markdown, JSON, CSV, or HTML |
| `pamyat summarize --chat <name>` | Summarize a chat with local Ollama |
| `pamyat tasks --chat <name>` | Extract commitments and promises with local Ollama |
| `pamyat chats` | List imported chats |
| `pamyat stats` | Show database statistics |
| `pamyat doctor` | Check the environment |
| `pamyat demo` | Run a demo with sample chats |
| `pamyat mcp` | Start an MCP server for local agents |
| `pamyat --version` | Print the installed version |

## Configuration

Environment variables:

| Variable | Default | Description |
|---|---|---|
| `PAMYAT_DB` | `~/.pamyat/pamyat.db` | Database location |
| `PAMYAT_EMBED_BACKEND` | `auto` | `auto`, `fastembed`, or `hash` |
| `PAMYAT_EMBED_MODEL` | `intfloat/multilingual-e5-small` | Embedding model for `fastembed` |
| `PAMYAT_OLLAMA_URL` | `http://localhost:11434` | Ollama URL (loopback only) |
| `PAMYAT_OLLAMA_MODEL` | `granite3.2:8b` | Ollama model |

## Troubleshooting

For install and first-run problems, see [Troubleshooting](docs/troubleshooting.md).

## FAQ

For common questions, see the [FAQ](docs/faq.md).

## Project layout

```
pamyat/
├── pyproject.toml
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── src/pamyat/
│   ├── cli.py              # Typer commands
│   ├── config.py           # Settings and localhost checks
│   ├── context.py          # Message context window
│   ├── html_export.py      # Standalone HTML export
│   ├── mcp_server.py       # MCP server for local agents
│   ├── models.py           # Message
│   ├── ocr.py              # Local-only OCR engines and cache
│   ├── people.py           # Sender summaries
│   ├── storage.py          # SQLite + sqlite-vec loading
│   ├── textnorm.py         # Shared Arabic normalization
│   ├── topics.py           # Local topic timeline and keywords
│   ├── data/               # Sample chats
│   ├── importers/
│   │   ├── base.py
│   │   ├── whatsapp.py
│   │   ├── telegram.py
│   │   ├── discord.py
│   │   ├── signal.py
│   │   ├── slack.py
│   │   └── screenshot.py   # Local OCR screenshot importer
│   ├── index/
│   │   ├── schema.sql
│   │   ├── embedder.py
│   │   └── indexer.py
│   ├── search/
│   │   ├── fts.py
│   │   ├── vector.py
│   │   ├── hybrid.py
│   │   ├── query.py        # Inline query syntax
│   │   └── service.py
│   └── summarize/
│       └── ollama_client.py
├── tests/
└── docs/
```

## Roadmap

- [x] WhatsApp, Telegram, Discord, Signal, and Slack importers + FTS5 + hybrid search + RRF
- [x] Arabic summaries and commitment extraction through Ollama
- [x] `demo` and `doctor` commands and tests
- [x] Arabic dialect and spelling variants in keyword search
- [x] Search date filters and structured Arabic summary sections
- [x] Sender filter, CSV export, and export `--since`/`--until` date filters
- [x] MCP server to use Память from local agents
- [x] Topic timeline
- [x] Telegram HTML exports and light Arabic stemming; Windows CI
- [x] Inline search syntax, `--platform` search, message context, people overview, HTML export, and Slack imports
- [x] PyPI release and Trusted Publishing
- [x] Local OCR for chat screenshots with Tesseract (`pamyat ocr`, `screenshot` importer, OCR cache; see [docs/design-arabic-ocr.md](docs/design-arabic-ocr.md))
- [ ] Extra OCR engines (Surya, Apple Vision) and bubble-based sender attribution (design only)
- Dropped: Tauri v2 desktop interface (closed as not planned in #41)

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md), then open an issue or a discussion with an idea for search, summaries, or a new importer.

Questions and ideas are welcome in [Discussions](https://github.com/dide0x0/pamyat/discussions).
For common questions, see the [FAQ](docs/faq.md).

## Contributors

Thanks to everyone who has contributed:

- [@kr1shhna](https://github.com/kr1shhna) — the `pamyat export` command
- [@k9ddo](https://github.com/k9ddo) — export `--output` and `--platform` options, the Discord and Signal importers, Arabic dialect search, and `search --since`/`--until` date filters
- [@iam-shivanshu](https://github.com/iam-shivanshu) — fixed-section Arabic summary prompt
- [@Song-d-s](https://github.com/Song-d-s) — importer edge-case tests
- [@Kartikey22196](https://github.com/Kartikey22196) — `search --sender` filter and SQL-side search filtering
- [@moaedsamer](https://github.com/moaedsamer) — CSV export for `pamyat export`
- [@maxlongartist](https://github.com/maxlongartist) — `--since`/`--until` date filters for `pamyat export`
- [@MalcolmChen97](https://github.com/MalcolmChen97) — MCP setup guide for Cursor and Claude Desktop
- [@trydavidqix](https://github.com/trydavidqix) — Windows CI test matrix

## License

MIT — see [LICENSE](LICENSE).
