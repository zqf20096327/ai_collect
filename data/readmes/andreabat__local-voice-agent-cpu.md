> **English** | [Italiano](README.it.md)

# Local Full-Duplex Voice Agent (100% CPU)

A local project built around [`neuphonic/neutts-mini-1`](https://huggingface.co/neuphonic/neutts-mini-1) (HN thread: [item 51096134](https://news.ycombinator.com/item?id=51096134)) that implements a **100% CPU local full-duplex voice agent** (Italian / multilingual) with both a **CLI** and a **Voice Mode Web UI** — no dedicated GPU, no cloud APIs, and no PyTorch required.

![Voice Mode Web UI](docs/voice-mode-ui.png)

## Local Pipeline Architecture

```mermaid
flowchart LR
    MIC["Mic 16 kHz"] --> WW{"LiveKit WakeWord<br/>(optional ONNX)"}
    WW -->|"awake"| VAD["Silero VAD<br/>(32 ms ONNX)"]
    VAD -->|"speech / barge-in"| ASR["Parakeet TDT 0.6B v3<br/>or Telegram TinyASR (live)"]
    ASR --> EOU["LiveKit Turn Detector<br/>(v0.4.1-intl INT8) / Native EOU"]
    EOU -->|"end of turn"| LLM["Ollama Streaming<br/>(qwen3:8b / qwen2.5:3b)"]
    LLM <--> TOOLS["Local Tools<br/>(time, weather, timers, notes, Wiki)"]
    LLM -->|"parallel sentence queue"| TTS["NeuTTS Mini 1 (ggml)<br/>or Kokoro-82M (ONNX)"]
    TTS -->|"24 kHz PCM + word timestamps"| OUT["Speaker (CLI) /<br/>WebSocket Orb + Karaoke (Web UI)"]
```

- **Wake Word (optional)**: [`livekit-wakeword`](https://github.com/livekit/livekit-wakeword) (`v2.2.0` ONNX, built-in `hey_jarvis` / `hey_livekit` + custom `.onnx` support, <1% CPU in standby)
- **VAD + Barge-in**: Silero VAD (ONNX, 32 ms/frame @ 16 kHz)
- **Speech-to-Text (`--asr`)**:
  - `parakeet` *(CLI default)*: NVIDIA Parakeet TDT 0.6B v3 (ONNX INT8 via `onnx-asr`)
  - `tinyasr` *(Web UI default)*: [Telegram TinyASR](https://huggingface.co/TelegramMessenger/TinyASR) (`libtinyasr.so` Rust INT4, 36 MB `en-es-it-pt.tzf`, **live word-by-word streaming** + native EOU)
- **Semantic Turn Detection**: [`livekit/turn-detector`](https://huggingface.co/livekit/turn-detector) (`v0.4.1-intl`, ONNX INT8) or TinyASR's native EOU (`--no-turn-detector`)
- **LLM**: Local Ollama in parallel streaming (`think: false`, `keep_alive: 15m`, default `qwen3:8b`, fast alternative `qwen2.5:3b`) **or any OpenAI-compatible server** (`--llm-api openai --api-base http://localhost:8080/v1` for `llama-server`, LM Studio, vLLM, MLX) + **local & MCP tool calling**
- **Text-to-Speech (`--tts`)**:
  - `neutts` *(default)*: `NeuTTSMini.infer_stream` / `infer_stream_with_words` (`ggml` CPU, 24 kHz, built-in voices `giulia`/`marco` + `.mtv` voice cloning)
  - `kokoro`: Kokoro-82M (ONNX CPU, Italian voices `if_sara`/`im_nicola`)

---

## 1. Prerequisites

### Install Python dependencies
This project uses [`uv`](https://docs.astral.sh/uv/) (Python 3.14) and [Ollama](https://ollama.com/) (`qwen3:8b` or `qwen2.5:3b`):

```bash
uv sync
ollama pull qwen3:8b
```

### Accept the gated Hugging Face model
`neuphonic/neutts-mini-1` is **gated** on Hugging Face:

1. Accept the license at https://huggingface.co/neuphonic/neutts-mini-1 (*NeuTTS Open License 1.1*).
2. Authenticate locally:
   ```bash
   uv run hf auth login
   ```
   *(Alternatively, export `HF_TOKEN=hf_...`)*

---

## 2. Full-Duplex CLI Voice Agent (`voice_chat.py`)

### Quick start
```bash
# Standard stack (Parakeet + LiveKit EOU + Ollama qwen3:8b + NeuTTS giulia)
uv run voice_chat.py

# Ultra-responsive stack with TinyASR live streaming + cloned voice
uv run voice_chat.py --asr tinyasr --voice-file output/voices/my_voice.mtv

# Ultra-lightweight mode (~120 MB speech stack): TinyASR live streaming + native EOU (no LiveKit)
uv run voice_chat.py --asr tinyasr --no-turn-detector --voice-file output/voices/my_voice.mtv
```

### Choosing ASR, TTS, LLM, and Voice
```bash
# Switch ASR backend (parakeet | tinyasr)
uv run voice_chat.py --asr tinyasr
uv run voice_chat.py --asr parakeet

# Switch Ollama model (e.g. qwen2.5:3b for lower latency)
uv run voice_chat.py --model qwen2.5:3b
uv run voice_chat.py --model qwen3:8b

# Or use any OpenAI-compatible backend (llama-server, LM Studio, vLLM, MLX)
uv run voice_chat.py --llm-api openai --api-base http://localhost:8080/v1 --model local-model

# Use a custom cloned voice (.mtv created with record_voice.py)
uv run voice_chat.py --voice-file output/voices/my_voice.mtv

# Compare with Kokoro-82M (ONNX CPU, Italian voices if_sara / im_nicola)
uv run voice_chat.py --tts kokoro
uv run voice_chat.py --tts kokoro --speaker im_nicola --speed 1.05
```

### Sessions, Audio, Barge-in, and Tools
```bash
# Persist/resume conversation history in output/sessions/<name>.json
uv run voice_chat.py --asr tinyasr --voice-file output/voices/my_voice.mtv --session home

# Speaker-only test without headphones (disables barge-in to avoid speaker echo)
uv run voice_chat.py --speaker marco --no-barge-in

# Disable local tools or tune VAD/silence thresholds
uv run voice_chat.py --no-tools
uv run voice_chat.py --vad-threshold 0.55 --short-silence-ms 350 --long-silence-ms 1600

# List and select audio devices
uv run voice_chat.py --list-devices
uv run voice_chat.py --input-device 9 --output-device 9
```

### Hands-Free Wake Word Mode (`livekit-wakeword` ONNX)
Uses LiveKit's official [`livekit-wakeword`](https://github.com/livekit/livekit-wakeword) streaming ONNX models (auto-downloaded to `~/.cache/livekit-wakeword/` on first run, ~7 MB, <1% CPU in standby):

```bash
# Standby until you say "Hey Jarvis", auto-sleep after 30s of inactivity
uv run voice_chat.py --asr tinyasr --wake-word hey_jarvis

# Use "Hey LiveKit" or a custom .onnx trained with `livekit-wakeword`
uv run voice_chat.py --asr tinyasr --wake-word hey_livekit --wake-threshold 0.50 --wake-timeout 45
uv run voice_chat.py --asr tinyasr --wake-word path/to/custom_wakeword.onnx

# Offline self-test including wake word detection
uv run voice_chat.py --asr tinyasr --wake-word hey_jarvis --self-test
```

### Instant Local Voice Commands (0 ms, bypasses the LLM)
While talking to the agent (Italian):
- **"Cambia voce in Marco"** / **"Usa la voce di Giulia"** / **"Passa alla voce di <name>"** → hot-swaps the voice on the fly (searches `output/voices/*.mtv` first, then built-in speakers).
- **"Dimentica la conversazione"** / **"Resetta la conversazione"** / **"Nuova conversazione"** → clears conversation memory (and the active session file).
- **"Vai in standby"** / **"Riposati"** → immediately returns to wake-word standby (when `--wake-word` is active).

### Built-in Local Tools + MCP (Model Context Protocol)
Built-in local tools (via Ollama tool calling):
- **Date & time**: *"Che giorno è oggi e che ore sono?"*
- **Live weather** (Open-Meteo, no API key): *"Che tempo fa a Milano?"*
- **Spoken timers**: *"Metti un timer di 10 secondi per il caffè"* (speaks an alert when it expires)
- **Voice notes** (`output/notes.json`): *"Salva una nota: comprare il latte"* / *"Leggimi le mie note"*
- **Wikipedia IT**: *"Cerca su Wikipedia chi era Alan Turing"*
- **Local Document RAG (`--docs path/to/folder`)**: zero-dependency CPU Okapi BM25 search (`search_docs` tool, <1 ms) over your local `.md`/`.txt`/`.yaml`/`.json` notes or Obsidian vault:
  ```bash
  uv run voice_chat.py --asr tinyasr --docs ~/notes
  uv run voice_web.py --docs ~/notes --wake-word hey_jarvis
  ```

**External MCP stdio servers (`--mcp-config`)** — connect any local MCP server (including our bundled zero-dependency **[Luxir](https://luxir.org) C++ hybrid search MCP server** in [`scripts/luxir_mcp_server.py`](scripts/luxir_mcp_server.py), Filesystem, Obsidian, Home Assistant, Fetch, etc.) by copying [`mcp_servers.example.json`](mcp_servers.example.json) to `mcp_servers.json`:
```bash
# CLI with MCP servers + automatic IT/EN/ES/PT language switching
uv run voice_chat.py --asr tinyasr --auto-lang --mcp-config mcp_servers.json

# Web UI with MCP servers + auto-language + Wake Word
uv run voice_web.py --auto-lang --mcp-config mcp_servers.json --wake-word hey_jarvis
```

### Automatic Multilingual Switching (`--auto-lang`)
With `--auto-lang`, the agent detects **Italian, English, Spanish, and Portuguese** (<0.1 ms per turn) across TinyASR (`en-es-it-pt.tzf`), LiveKit Turn Detector (`v0.4.1-intl`), Ollama, and NeuTTS/Kokoro — automatically adapting both the LLM reply language and the stock voice (`giulia` / `amelia` / `carmen` / `beatriz`).

### Offline Self-Test (end-to-end verification without a microphone)
```bash
# Self-test with Parakeet + NeuTTS + LiveKit + Ollama + Tools
uv run voice_chat.py --self-test

# Self-test with TinyASR live streaming
uv run voice_chat.py --asr tinyasr --self-test

# Self-test with Kokoro-82M
uv run voice_chat.py --tts kokoro --self-test
```

---

## 3. Local "Voice Mode" Web UI (`voice_web.py`)

A local web app (`FastAPI` + full-duplex audio WebSocket) featuring:
- **60 FPS animated Canvas orb** reacting live to both microphone and assistant audio levels
- **Frame-accurate word-by-word karaoke captions** synced with `NeuTTSMini.infer_stream_with_words()`
- **Live TinyASR partial transcripts** while you speak
- **Browser WebRTC Echo Cancellation (AEC)** + off-main-thread **`AudioWorkletNode`** mic capture (smooth on desktop, iOS Safari, and Android Chrome)
- **Live Voice Cloning directly from the browser**: click **Clona voce** to record 6.5s or upload any audio file (WAV/MP3/FLAC) → auto-transcribed, encoded to `.mtv`, and activated on the fly
- **Optional Wake Word in the browser** (`--wake-word hey_jarvis`) with a dedicated Standby orb state, chime, and Standby/Wake toggle button
- **Smartphone / LAN HTTPS mode (`--https`)**: auto-generates a local SAN TLS certificate (`openssl` / `mkcert`) and prints a **QR code in the terminal** to open Voice Mode directly from your phone
- **Voice selector** (`.mtv` + built-in), **Ollama model picker**, live **Tool execution badges**, and text input fallback

```bash
# Start the Web UI (default: TinyASR live + NeuTTS @ http://127.0.0.1:8080)
uv run voice_web.py

# With hands-free Wake Word + custom cloned voice
uv run voice_web.py --wake-word hey_jarvis --voice-file output/voices/my_voice.mtv

# Mobile / LAN mode over HTTPS with QR code in terminal
uv run voice_web.py --https --wake-word hey_jarvis --port 8443

# Ultra-lightweight mode (TinyASR native EOU, without LiveKit)
uv run voice_web.py --no-turn-detector --voice-file output/voices/my_voice.mtv --port 8080
```

---

## 3b. CPU Benchmarks (`benchmark.py`)

Measured on **AMD Ryzen 9 7940HS** (16 threads, **100% CPU-only**, no GPU) via `uv run benchmark.py --runs 3`:

| Stage | Component | Latency | Throughput / RTF | Notes |
| :--- | :--- | :--- | :--- | :--- |
| TTS | NeuTTS Mini 1 (`ggml` CPU) | TTFA **26 ms** / tot 265 ms | RTF 0.046 (**21.8x RT**) | 5.78s audio @ 24 kHz + word timestamps |
| TTS | Kokoro-82M (ONNX CPU) | TTFA 1064 ms / tot 1064 ms | RTF 0.195 (5.1x RT) | 5.46s audio @ 24 kHz (`if_sara`) |
| VAD | Silero VAD (ONNX) | **0.12 ms** / frame (32 ms) | **276x RT** | Stateful 16 kHz mono |
| Wake Word | LiveKit WakeWord (`hey_jarvis` ONNX) | 72.0 ms / 5.8s audio | **80x RT** (<1% CPU) | 7 MB ONNX, standby streaming |
| ASR | Telegram TinyASR (Rust INT4, live) | finish **98 ms** (stream tot 790 ms) | RTF 0.137 (7.3x RT) | 36 MB `en-es-it-pt.tzf` + native EOU |
| ASR | NVIDIA Parakeet TDT 0.6B v3 (ONNX INT8) | 201 ms (batch) | RTF 0.035 (**28.7x RT**) | ~650 MB ONNX INT8 |
| Turn Detection | LiveKit Turn Detector (`v0.4.1-intl` INT8) | **16.2 ms** / check | semantic EOU | Qwen2.5-0.5B ONNX INT8 |
| LLM | Ollama `qwen3:8b` (streaming, `think: false`) | 1st sentence 1079 ms / tot 1583 ms | CPU | Local Ollama HTTP streaming |
| LLM | Ollama `qwen2.5:3b` (streaming, `think: false`) | 1st sentence **464 ms** / tot 701 ms | CPU | Local Ollama HTTP streaming |

Run on your own hardware:
```bash
uv run benchmark.py --runs 3
```

---

## 4. Creating & Importing `.mtv` Voices (`record_voice.py`)

NeuTTS's built-in Italian voices (`giulia`, `marco`) are short (~3 s) FLEURS clips. For a warmer, more expressive voice, encode an `.mtv` file from a clean **6–10 second** recording *(note: no custom voice files are bundled in this repository)*:

### Record from microphone (auto-transcribed with Parakeet)
```bash
uv run record_voice.py --name expressive --seconds 6.5
```

### Import from an existing audio file (WAV/FLAC)
```bash
# With automatic transcription
uv run record_voice.py --name my_voice --from-file path/to/clip.wav

# With an exact transcript provided (fish shell)
uv run record_voice.py \
    --name my_voice \
    --from-file path/to/voices/my_voice.wav \
    --transcript (string collect < path/to/voices/my_voice.txt)
```

### Batch import multiple voices (fish shell)
```fish
for v in voice1 voice2 voice3
    set -l txt (string collect < "path/to/voices/$v.txt")
    uv run record_voice.py \
        --name $v \
        --from-file "path/to/voices/$v.wav" \
        --transcript "$txt" \
        --no-play
end
```

---

## 5. Standalone NeuTTS Mini 1 Tests (`main.py` & `examples/`)

```bash
# List built-in voices (22 voices across 9 languages, without downloading the model)
uv run main.py --list-speakers

# IT/EN smoke test (generates 3 WAVs in output/ with RTF measurements)
uv run main.py

# Custom synthesis
uv run main.py --lang it --speaker giulia --text "Ciao, questo audio è generato in locale!" --out output/test.wav

# Streaming + word-level timestamps (measures TTFA)
uv run main.py --stream --words --lang it --speaker marco --text "Uno, due, tre: test di streaming locale con timestamp."

# Direct voice cloning from CLI
uv run main.py \
    --clone path/to/voice.wav \
    --transcript "Exact transcript of the words spoken in the audio." \
    --clone-lang it \
    --save-voice output/my_voice.mtv \
    --text "Sentence generated with the cloned voice." \
    --out output/cloned.wav
```

### Example scripts in `examples/`
- `uv run examples/01_basic_it_en.py` — Basic IT/EN synthesis with `warmup()` and RTF measurement
- `uv run examples/02_stream_and_words.py` — Streaming with TTFA measurement and word timestamps
- `uv run examples/03_voice_cloning.py <audio.wav> "<transcript>" [lang]` — Voice cloning and `.mtv` export

---

## 6. Building the TinyASR Shared Library (Linux + Rust/Cargo)

TinyASR runtime files are loaded from `~/.cache/tinyasr/` (`libtinyasr.so`, `models/en-es-it-pt.tzf`, `models/silero_vad.onnx`, ~39 MB total). Build and install them in one command:

```bash
./scripts/setup_tinyasr.sh
```

## Notes & License
- **NeuTTS telemetry**: disabled in all scripts (`telemetry=False`). To disable globally: `set -Ux NEUTTS_TELEMETRY 0` (fish) / `export NEUTTS_TELEMETRY=0` (bash).
- **License**: [MIT](LICENSE) (note: model weights are governed by their respective licenses, e.g. NeuTTS Open License 1.1).
