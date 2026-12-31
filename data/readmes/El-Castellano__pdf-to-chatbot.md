# pdf-chatbot

A modular **PDF → Markdown → RAG → chatbot** pipeline running entirely on local
models via Ollama. The default/recommended stack is **LFM3-Omni** (chat) +
**nomic-embed-text** (embeddings), but both models are fully pluggable — you can
swap in any API (OpenAI, Anthropic, Azure, a private endpoint, etc.) by
subclassing the base classes or using the generic HTTP clients.

![Book Chat web UI](docs/screenshot.png)

![Settings: custom API provider](docs/screenshot-settings.png)

## Features

* **PDF → Markdown**: render each page as an image, transcribe with a vision-capable
  chat model (LFM3-Omni by default), output Markdown with per-page markers.
* **RAG with "all excerpts" retrieval**: instead of returning just the top-k
  chunks, the retriever returns **every chunk above a similarity threshold** so
  the chatbot can combine evidence across multiple pages.
* **Web UI**: a polished browser chat interface (FastAPI + Tailwind) with live
  token streaming (SSE) and a Stop button, dark mode, full RTL Persian support,
  a conversation sidebar, page-citation chips, markdown + syntax-highlighted
  answers, per-request model/temperature settings, browser voice input/output,
  and PDF upload with background transcribe → index → activate.
* **Rich TUI chat**: terminal interface with Rich panels — see your question
  (typed or voice-transcribed) and the cited answer clearly displayed. Voice
  (STT/TTS) is optional; typing works out of the box.
* **Optional voice**: speak into the microphone (faster-whisper or Telegram
  TinyASR STT) and hear answers spoken back (pyttsx3 TTS). Toggle with
  `--voice`/`--no-voice` and `--no-tts` flags.
* **Farsi / Persian support**: transcribe Persian PDFs with [khatkhan OCR](https://github.com/RezaRoustaei/khatkhan) (offline, CPU-only, handles ZWNJ and Nastaliq), then chat in Farsi with a Qwen ~2B model.
* **Modular models**: `Embedder` and `ChatModel` are abstract base classes.
  Bring your own API by subclassing them or using `HTTPEmbedder` /
  `HTTPChatModel`.
* **Config-driven**: everything is configurable via environment variables or a
  `.env` file.

## Project layout

```
pdf-to-chatbot/
├── .env.example          # copy to .env and edit
├── .gitignore
├── pyproject.toml
├── README.md
├── src/pdf_chatbot/      # package source
│   ├── config.py         # env-driven configuration (dataclasses)
│   ├── models/
│   │   ├── base.py       # abstract Embedder / ChatModel
│   │   ├── ollama.py     # OllamaEmbedder, OllamaChatModel (default)
│   │   └── custom.py     # HTTPEmbedder, HTTPChatModel (bring your own API)
│   ├── rag/              # index build/load + all-excerpts retrieval
│   ├── pipeline/
│   │   ├── transcribe.py # PDF -> Markdown
│   │   └── chatbot.py    # interactive voice/typed chatbot
│   ├── cli.py            # CLI entry point
│   ├── ocr/              # OCR engines (khatkhan for Farsi)
│   │   └── khatkhan.py   # Khatkhan OCR wrapper for Persian
│   ├── stt/              # Speech-to-text engines (Whisper, TinyASR)
│   │   ├── base.py       # abstract STT base class
│   │   ├── whisper.py    # faster-whisper STT (default)
│   │   └── tinyasr.py    # Telegram TinyASR STT
│   ├── tts/              # Text-to-speech engines
│   │   ├── base.py       # abstract TTS base class
│   │   └── pyttsx3.py    # pyttsx3 TTS (default)
│   ├── ui/               # Terminal user interface (Rich)
│   │   └── tui.py        # Rich-based chat TUI
│   ├── web/              # Local web UI (FastAPI)
│   │   ├── app.py        # FastAPI app + SSE streaming API
│   │   └── static/
│   │       └── index.html  # single-page chat frontend (Tailwind)
│   └── __main__.py       # python -m pdf_chatbot
├── requirements.txt        # core dependencies (same set as pyproject)
├── requirements-voice.txt  # microphone recording extras
├── test_webui.py           # end-to-end web UI QA suite (12 checks)
├── QA_REPORT.md            # latest QA results
└── data/                   # put your PDF here (gitignored)
```

## Quick start

```bash
git clone https://github.com/El-Castellano/pdf-to-chatbot.git
cd pdf-to-chatbot
```

### 1. Create & activate the virtual environment

```bash
# create (once)
python -m venv .venv

# Windows (PowerShell)
.\.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

### 2. Install the package (editable)

```bash
pip install -e .
```

Optional: install voice-input dependencies (speech-to-text via microphone):

```bash
pip install -e ".[voice]"
```

### 3. Configure

Copy `.env.example` to `.env` and adjust if needed. The defaults already point
at a local Ollama server running `nomic-embed-text:latest` and `lfm3-omni:latest`.

```bash
cp .env.example .env
# edit .env if your Ollama URL/models differ
```

### 4. Make sure Ollama is running with the models

```bash
ollama pull nomic-embed-text:latest
ollama pull lfm3-omni:latest
ollama serve   # if not already running
```

### 5. Transcribe your PDF

Place your PDF in `data/` (or point `PDF_PATH` in `.env` at it), then:

```bash
# via CLI
pdf-chatbot transcribe data/book.pdf --md data/book.md

# or
python -m pdf_chatbot transcribe ...
```

This produces a Markdown file with `<!-- PAGE N -->` markers around each page.

### 6. Build the RAG index

```bash
pdf-chatbot build-index
```

### 7. Chat

```bash
pdf-chatbot chat
```

Speak your question into the microphone, or type it at the prompt. The chatbot
retrieves **all** relevant excerpts, answers with page citations, and speaks the
answer back.

Say `exit`, `quit`, or `stop` to end.

### Transcribing Farsi / Persian PDFs with Khatkhan OCR

For Persian PDFs, use [khatkhan OCR](https://github.com/RezaRoustaei/khatkhan) —
a free, small, offline OCR engine for printed Persian that runs on CPU.

1. Install khatkhan:
   ```bash
   pip install "khatkhan[convert]"
   khatkhan fetch
   ```

2. Configure `.env` for Farsi:
   ```bash
   LANGUAGE_CODE=fa
   LLM_MODEL=qwen3:1.7b   # ~1.7B params, strong multilingual (incl. Persian)
   ```

3. Pull the Qwen chat model into Ollama:
   ```bash
   ollama pull qwen3:1.7b
   ```

4. Transcribe and chat as usual:
   ```bash
   pdf-chatbot transcribe data/your-farsi-book.pdf
   pdf-chatbot build-index
   pdf-chatbot chat
   ```

Khatkhan handles ZWNJ (half-space), Persian k/y, Arabic-Indic digits, footnote
numbers, and Nastaliq script (`KHATKHAN_NASTALIQ=true` in `.env`).

### Recommended models for Farsi

| Role | Model | Size | Notes |
|------|-------|------|-------|
| Embedder | `heydariAI/persian-embeddings` | 0.6B | Apache 2.0, fine-tuned XLM-RoBERTa on Persian. Use via custom HTTP endpoint (sentence-transformers). |
| Embedder (Ollama) | `nomic-embed-text:latest` | — | Multilingual, simpler Ollama setup. |
| Chat | `qwen3.5:2b` | 1.9B | Strong multilingual including Persian. Reasoning model — keep `LLM_THINK=false` (default) or it burns its whole token budget on hidden thinking. |
| Chat (alt) | `qwen3:1.7b` | 1.7B | Strong multilingual including Persian. |
| Chat (alt) | `qwen2.5:1.5b` | 1.5B | Good multilingual support. |

> **Reasoning-model note:** with Ollama reasoning models (Qwen3.5 family), hidden
> "thinking" can consume the entire generation budget and return an empty answer,
> or loop indefinitely. This project caps generations (`LLM_MAX_TOKENS`, default
> 2048) and disables thinking by default (`LLM_THINK=false`) to keep answers fast.

### Voice (STT + TTS)

**Text-to-speech (TTS)** is always on via `pyttsx3` (system-native voices, fully
offline). No setup required.

**Speech-to-text (STT)** — choose one provider in `.env`:

| Provider | Package | Model | Notes |
|----------|---------|-------|-------|
| `whisper` (default) | `faster-whisper` | `small` (recommended) | OpenAI Whisper via CTranslate2. Good Persian support with `small` or `medium`. |
| `tinyasr` | (build from source) | `en-fa` | Telegram's open-source TinyASR engine (~30 MB, INT4 quantized). Requires building the Rust CLI from https://github.com/dkaraush/tinyasr. |

Install voice dependencies:
```bash
pip install -r requirements-voice.txt
```

Configure `.env` for Persian voice input:
```bash
STT_PROVIDER=whisper
STT_MODEL=small
STT_LANGUAGE=fa
TTS_PROVIDER=pyttsx3
VOICE_RATE=170
```

Then run `pdf-chatbot chat` — speak your question into the microphone, and the
chatbot will transcribe it locally, answer with page citations, and speak the
answer back.

### TUI (Rich terminal interface)

The chat command launches a Rich-based terminal UI:

```
╭─ PDF Chatbot ─────────────────────────────────────────────────────────────╮
│ Mode: TYPING ONLY  |  TTS: ON  |  Type 'exit' to quit                     │
╰───────────────────────────────────────────────────────────────────────────╯

[You] What are the properties of copper-nickel alloys?

╭─ You ─────────────────────────────────────────────────────────────────────╮
│ What are the properties of copper-nickel alloys?                          │
╰───────────────────────────────────────────────────────────────────────────╯

╭─ Chatbot ─────────────────────────────────────────────────────────────────╮
│ According to the context, copper-nickel alloys possess...                 │
│                                                                           │
│ Sources: page 7, page 14                                                  │
╰───────────────────────────────────────────────────────────────────────────╯
```

**Voice input** (optional): choose `V` at the prompt to speak into the
microphone. The transcribed text appears in the "You" panel. Choose `T` to
type instead.

**Text-to-speech** (optional): answers are spoken aloud by default. Use
`--no-tts` to show answers as text only.

**CLI flags:**
```
pdf-chatbot chat              # typing + TTS (default, if STT not configured)
pdf-chatbot chat --voice      # enable microphone + STT
pdf-chatbot chat --no-voice   # typing only
pdf-chatbot chat --no-tts     # text answers, no speaking
pdf-chatbot chat --voice --no-tts  # voice input, text-only answers
```

## Web UI

A browser-based chat interface served by FastAPI at **http://localhost:48092**:

```
pdf-chatbot web                              # 127.0.0.1:48092 (localhost only)
pdf-chatbot web --host 0.0.0.0               # LAN access — see security note
pdf-chatbot web --port 8080                  # custom port
```

**Features:**
- **Live streaming answers** (server-sent events) with a Stop button to cut
  generation short
- **Dark mode** (persisted) and responsive layout for mobile
- **English + فارسی** — the whole UI translates, and Persian answers render
  right-to-left with the Vazirmatn font
- **Conversation sidebar** — create, switch, and delete chats; the book
  remembers context across turns
- **Cited answers** — page chips under every answer, markdown rendering,
  syntax-highlighted code blocks, one-click copy
- **Settings modal** — pick any Ollama model on your server, set temperature,
  toggle voice output (spoken answers) and voice input (microphone)
- **PDF upload** — drop a PDF into the sidebar; it is transcribed and indexed
  in the background, then becomes the active document
- **Health indicator** — index status and chunk count in the sidebar footer
- Works on any device on your network if you bind to `0.0.0.0`

> **Security note:** the web UI has no authentication. It binds to localhost
> (`127.0.0.1`) by default. Only use `--host 0.0.0.0` on a trusted network,
> and never expose it directly to the internet.

**API** (also usable standalone): `GET /api/health`, `GET /api/config`,
`GET /api/languages`, `GET /api/models`, `POST /api/chat`,
`POST /api/chat/stream` (SSE), `POST /api/chat/reset`,
`GET/POST /api/documents`, `DELETE /api/documents/{id}`.

Run the end-to-end QA suite against a running server:

```bash
python test_webui.py 48092
```

## Using your own API (modular models)

The embedder and chat model are abstract base classes. To plug in a different
provider, create `pdf_chatbot/models/custom.py`-style clients (already provided)
or subclass `Embedder` / `ChatModel`:

```python
from pdf_chatbot.models.base import Embedder, ChatModel

class MyEmbedder(Embedder):
    def embed(self, texts):
        # call your API; return list of vectors
        ...

class MyChat(ChatModel):
    def chat(self, messages, temperature=0.3):
        # call your API; return text
        ...

# Wire them in directly (bypassing config):
from pdf_chatbot.pipeline.chatbot import run_chatbot
run_chatbot(embedder=MyEmbedder(...), chat_model=MyChat(...))
```

Or set `EMBEDDER_PROVIDER=custom` / `LLM_PROVIDER=custom` in `.env` and provide
the corresponding `*_API_ENDPOINT` and `*_API_KEY` — the generic
`HTTPEmbedder` / `HTTPChatModel` handle OpenAI-compatible endpoints out of the
box.

## CLI reference

```
pdf-chatbot config              # print resolved configuration
pdf-chatbot transcribe [PDF]    # transcribe PDF to Markdown (--language fa for Farsi)
pdf-chatbot build-index         # build the RAG index
pdf-chatbot chat                # start the interactive chatbot
pdf-chatbot web                 # start the local web UI (http://localhost:48092)
```

`pdf-chatbot transcribe` accepts `--language en|fa` (default `en`) and `--dpi N`.
When `--language fa`, it uses khatkhan OCR instead of the vision LLM.

## Third-party credits

**Khatkhan OCR (خط‌خوان)** — used for Farsi/Persian PDF transcription.

* **Author:** [Reza Roustaei](https://github.com/RezaRoustaei)
* **Project:** [khatkhan](https://github.com/RezaRoustaei/khatkhan)
* **Description:** Free, small, private text recognition (OCR) for printed Persian. Runs offline on CPU or in the browser. Handles ZWNJ (half-space), Persian k/y, Arabic-Indic digits, footnote numbers, and Nastaliq script.
* **License:** Apache License 2.0
* **Model files:** Distributed separately via [GitHub releases](https://github.com/RezaRoustaei/khatkhan/releases) and [Hugging Face](https://huggingface.co/RezaRoustaei/khatkhan)

Install: `pip install "khatkhan[convert]"` then `khatkhan fetch`

We are grateful to Reza Roustaei for making this excellent Persian OCR tool available to the community.

## License

MIT — build something great with it.
