# KV-Dive

[简体中文](README.zh-CN.md) | English | [Documentation](docs/README.md) | [Deployment Guide](docs/deployment.md) | [中文部署手册](docs/deployment.zh-CN.md)

**KV-Dive** is a native Rust, local-first voice and MCP desktop agent for **Windows and Linux**, engineered for low-latency computer use alongside [KVMem](https://github.com/kvmem/kvmem).

It compiles into a single self-contained native binary (`kv-dive.exe` on Windows, `kv-dive` on Linux) with direct Win32/COM/UI Automation on Windows, pure-Rust X11/XTest + MIT-SHM/XComposite capture + AT-SPI2 on Linux (zero C `-dev` headers required), local Silero VAD + in-process `SenseVoice-Small` INT8 ONNX (CPU, 0 VRAM) or `Qwen3-ASR`, a cross-platform frosted-glass floating HUD with `Alt+Space` Spotlight bar, a **16-tool stdio MCP server**, and **full-duplex KVMem co-design** (speculative `SpeechStart` zero-decode screen prefill, priority preemption, vision pre-encoding, and millisecond server-side barge-in interrupt).

---

## Highlights (`v0.2.0`)

- **Out-of-the-box CLI onboarding, HUD settings & diagnostics**: Structured `clap` CLI (`kv-dive init`, `kv-dive doctor [--json]`, `--dump-config`), built-in frosted-glass HUD Settings drawer (`⚙`) with Push-to-Talk (`Alt+V`), mic hot-swap, Windows auto-start, DPAPI-protected API key config, graceful `--mic` fallback to Spotlight text mode when voice assets are absent, `scripts/setup-win.ps1` asset helper, Linux `flock` single-instance protection, and privacy-safe per-turn JSONL tracing (`DIVE_TRACE`).
- **Unified 4-Dimensional Computer Use Evaluation System**: `benchmarks/run_all.py` + `benchmarks/common/` covering 14 reproducible suites (including `realworld-os-v1`, real-audio `voice-duplex-v1`, `safety-redteam-v1`, and `win-complex-v1`) with `dev`/`heldout` splits, Wilson 95% CI, exact McNemar paired tests, KVMem `/metrics` attribution, and orphan auditing.
- **KVMem Full-Duplex Co-Design v2 & 64K Sparse Context Paging**: Negotiates `max_context` / `kvmem_budget` / `kvmem_sparse_paging` via `/v1/kv/capabilities` so 50+ step multi-image visual sessions stay append-only past 32K without full-prefix recomputation; speculative `SpeechStart` zero-decode prefill, `vision_preencode` overlap, and `< 1 ms` server-side `/v1/kv/interrupt` cancellation.
- **Stronger zero-UIA visual grounding & input resilience**: Pure-CPU on-demand Set-of-Mark (`#1..#24` candidate badges + `candidate_id`), adaptive `paste_text` visual-diff fallback to literal key chords for `<canvas>` / custom inputs, obstructing popup recovery, and defense-in-depth executable extension-tampering guardrails.
- **Dual-platform native Rust binary & frosted-glass HUD**: Single executable (`kv-dive.exe` / `kv-dive`), zero hardcoded app/site names, 16-tool stdio MCP server (`--mcp`), cross-turn `SessionMemory`, and collapsible live slow-brain tool step stream in the HUD.

---

## Architecture

```mermaid
flowchart LR
  CLI["kv-dive (v0.2.0)<br/>init · doctor · --mic · --chat · --mcp · --run · --eval-server"]
  CLI --> Audio["kv-audio<br/>cpal (Win) · parec/arecord (Linux)<br/>Silero VAD · SenseVoice-Small INT8 / Qwen3-ASR · Chimes"]
  CLI --> Core["kv-core<br/>runtime (engine · intent · SessionMemory · trace)<br/>planner (fast · compact · agent · SoM · reanchor · worker_proxy)<br/>grounding (surface · overlay · dom) · HudHub · MCP (16 tools)"]
  Core --> Client["kv-client<br/>OpenAI-compatible &amp; KVMem Duplex v2 (64K)<br/>prefill_only · kv_priority · vision_preencode · /v1/kv/interrupt"]
  Core --> Win["kv-win (Windows)<br/>MTA UIA · IShellWindows · Scaled GDI<br/>SendInput · WebView2/GDI HUD · Tray"]
  Core --> Linux["kv-linux (Linux X11)<br/>Pure-Rust x11rb/XTest · MIT-SHM/XComposite<br/>AT-SPI2 · InputReaper · WebKit2/X11 HUD"]
  Client <--> KV["Local LLM Server (127.0.0.1:18200)<br/>Stock OpenAI-Compatible or Co-Designed KVMem"]
```

### Repository Layout

```text
kvdive/
├── crates/
│   ├── kv-client/      # OpenAI-compatible HTTP/SSE client & KVMem multi-lane cache protocol
│   ├── kv-core/        # OS-agnostic desktop agent (runtime/, planner/, grounding/, hud_hub, mcp)
│   ├── kv-win/         # Native Windows backend (Win32, COM, UIA, GDI, SendInput, WebView2/GDI HUD)
│   ├── kv-linux/       # Native Linux backend (pure-Rust x11rb/XTest, MIT-SHM, AT-SPI2, WebKit2/X11 HUD)
│   ├── kv-audio/       # Cross-platform mic capture, Silero VAD, local ASR lifecycle, UI chimes
│   └── kv-dive/        # Unified CLI, voice daemon, interactive chat, and MCP server binary
├── integrations/kvmem/ # Cross-repo KVMem co-design adapter, patcher & protocol unit tests
├── benchmarks/         # 14 reproducible evaluation suites & unified 4D scorecard runner
├── docs/               # Architecture overview, KVMem duplex protocol spec, release guide
└── scripts/            # E2E verification (e2e-win.ps1, e2e-linux.sh), remote mic & release packaging
```

See [docs/architecture.md](docs/architecture.md) for detailed crate boundaries and the three-tier execution pipeline.

---

## Requirements

- **OS**:
  - **Windows 10 / 11 (x64)** — unlocked interactive desktop session (`kv-win`). Edge WebView2 Runtime is used automatically for the frosted-glass HUD if installed (falls back cleanly to GDI).
  - **Linux (x64, X11)** — Xorg or Xephyr desktop session. Compiles with zero C `-dev` headers; optional `python3-gi` + AT-SPI2 enables UI tree inspection, and optional `gir1.2-webkit2-4.1` (or `4.0`) enables the frosted-glass HUD (falls back cleanly to pure-Rust X11).
- **Rust toolchain** (when building from source): Rust 1.85+ (`cargo build --release`).
- **Local LLM server**: An OpenAI-compatible multimodal endpoint at `http://127.0.0.1:18200` (tested with KVMem running `Qwen4-35B-A3B` with `--retained-sessions 8` and vision enabled; override via `KVMEM_URL` and `KVMEM_MODEL`). Works with both stock OpenAI-compatible servers and co-designed KVMem servers (`integrations/kvmem/`).
- **Remote LLM APIs**: Set `DIVE_API_MODE=openai_responses` for an OpenAI Responses endpoint or `DIVE_API_MODE=anthropic_messages` for an Anthropic Messages endpoint. Set `KVMEM_URL` to the provider base URL, such as `https://api.openai.com` or `https://api.anthropic.com`, and provide the matching API key. The planner keeps one internal chat and tool-call representation while the client translates requests and streaming responses for each protocol.
- **Optional Qwen-Omni cloud mode**: KV-Dive can send microphone segments directly to a Qwen-Omni endpoint through the OpenAI-compatible Chat Completions API. This is an opt-in path for models whose name contains `omni`, or for any compatible model when `DIVE_OMNI=1` is set. Text-only output remains the default. Set `DIVE_OMNI_OUTPUT=text+audio` to request streamed speech and play each returned audio fragment as it arrives. Existing text, vision, local-ASR, OpenAI Responses, Anthropic, and KVMem modes keep their current behavior.
- **Local voice assets** (required only for `--mic` / `--test-audio`; not bundled in Git; place under `./audio/` or set `DIVE_AUDIO_DIR`):
  - `audio/silero_vad.onnx`
  - `sherpa-onnx` C-API shared library + matching ONNX Runtime (`libsherpa-onnx-c-api.so` + `libonnxruntime.so` on Linux, `sherpa-onnx-c-api.dll` + `onnxruntime.dll` on Windows)
  - **ASR Option A (Recommended, 0 VRAM, ~40–130 ms CPU)**: `audio/sense-voice/model.int8.onnx` + `audio/sense-voice/tokens.txt` (auto-selected when present; requires `sherpa-onnx >= 2.0`)
  - **ASR Option B (GGUF via `llama-server`)**: `audio/gg/llama-server[.exe]` + `Qwen3-ASR-0.6B-Q8_0.gguf` + `mmproj-Qwen3-ASR-0.6B-Q8_0.gguf`
  - For remote Linux desktops without native microphone redirection, `scripts/linux-remote-mic.sh <ssh-host>` forwards raw 16 kHz PCM from a local microphone into a PulseAudio `module-pipe-source` virtual mic while keeping all VAD, ASR, and LLM inference on the Linux host.

See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for upstream project links and licenses.

---

## Quick Start

### 1. Install or Build

**From a release archive**: download `kv-dive-v<VERSION>-windows-x86_64.zip` or `kv-dive-v<VERSION>-linux-x86_64.tar.gz` from [GitHub Releases](https://github.com/kvmem/kvdive/releases), verify its digest against `SHA256SUMS.txt`, and unpack.

**From source**:

```bash
cargo build --release
```

### 2. Initialize & Diagnose Environment

For one-click setup (including automatic download of zero-VRAM `Silero VAD` + `sherpa-onnx v2.0.4` + `SenseVoice-Small` assets and backend recipes for Cloud API / `llama-server` / `vLLM` / KVMem), see [docs/deployment.md](docs/deployment.md):

```bash
# Linux (X11): one-click voice assets, optional desktop deps, settings.json & doctor
bash scripts/setup-linux.sh --install-deps

# Windows (PowerShell): one-click voice assets, settings.json & doctor
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\setup-win.ps1

# Manual CLI initialization & 7-point diagnostic
./target/release/kv-dive init            # Interactive first-run setup (creates settings.json & workspace)
./target/release/kv-dive doctor          # 8-point check: display, permissions, LLM/vision, GPU/KVMem, VAD/ASR, trace, worker, config
./target/release/kv-dive replay          # Offline turns.jsonl latency/KV diagnostics & PII-scrubbed fixture export
./target/release/kv-dive --dump-config   # Print validated effective RuntimeConfig as JSON
./target/release/kv-dive --list-inputs   # List available microphone input devices
```

Or copy [KV-Dive.settings.example.json](KV-Dive.settings.example.json) manually to `%LOCALAPPDATA%\KV-Dive.settings.json` (Windows) or `~/.config/kv-dive/settings.json` (Linux, or set `KVDIVE_SETTINGS`).

### 3. Run KV-Dive

| Mode | Command | Description |
|---|---|---|
| **Setup & health check** | `kv-dive init` / `kv-dive doctor [--json]` | First-run settings generator and full 8-point environment diagnostic |
| **Trace replay & export** | `kv-dive replay [--anomalies] [--export-fixture out.json]` | Offline `turns.jsonl` latency/KV-hit analyzer and PII-scrubbed regression fixture exporter |
| **Voice assistant** | `kv-dive --mic` | Full-duplex local microphone mode with Silero VAD, local ASR, Linux `flock` single-instance lock, and floating HUD |
| **Interactive chat** | `kv-dive --chat` | Non-blocking terminal & HUD chat (type `停`/`stop` to barge in, type a new command to steer, or `:prewarm` for speculative screen prefill) |
| **MCP server** | `kv-dive --mcp` | Stdio JSON-RPC 2.0 server exposing 16 desktop automation tools to external agents |
| **Single command** | `kv-dive --run "open calculator" --warm` | Execute one natural-language desktop command and print JSON outcome |
| **Eval server** | `kv-dive --eval-server` | Line-delimited JSON protocol used by benchmark suites |

### Optional Qwen-Omni Cloud Audio

Run the Omni model on a GPU host or use a compatible hosted API, then point KV-Dive at that endpoint from the desktop machine. The client does not download or load the Omni model locally.

```bash
# Example vLLM Omni server on a separate GPU host
vllm serve Qwen/Qwen3-Omni-30B-A3B-Instruct --omni --host 0.0.0.0 --port 8091

# On the KV-Dive desktop machine
export KVMEM_URL="http://GPU_HOST:8091"
export KVMEM_MODEL="Qwen/Qwen3-Omni-30B-A3B-Instruct"
export DIVE_API_MODE="openai_compatible"
export DIVE_OMNI="1"
export DIVE_OMNI_OUTPUT="text+audio"   # omit for text-only responses
./target/release/kv-dive --mic
```

`--mic` still uses the existing local VAD and microphone capture. In Omni mode local ASR is optional because the final 16 kHz WAV segment is sent as an `input_audio` content part. When `DIVE_OMNI_OUTPUT=text+audio` is enabled, streamed audio deltas are forwarded to the platform audio device immediately. The existing local KVMem and text-only lanes remain the default when Omni is not selected.

On Windows, you can also launch `KV-Dive.cmd` (supports `init`, `doctor`, `--dump-config`, `--mic`, `--chat`, `--mcp`, `--run`, `--check`, `--list-inputs`, `--test-audio`, `--eval-server`, `--version`, and `--help`).

### Using KV-Dive as an MCP Server

Register `kv-dive --mcp` with any stdio MCP client (e.g., Codex or Claude Code):

```json
{
  "mcpServers": {
    "kv-dive": {
      "command": "/path/to/kv-dive",
      "args": ["--mcp"],
      "env": {
        "KVMEM_URL": "http://127.0.0.1:18200",
        "DIVE_CONFIRM_GATE": "1"
      }
    }
  }
}
```

Exposed tools (16): `desktop_do`, `list_windows`, `inspect_window`, `act_control`, `screenshot`, `click_point`, `drag_point`, `send_keys`, `paste_text`, `scroll`, `window_action`, `launch_app`, `overlay_annotate`, `session_status`, `session_stop`, and `session_resume`.

### Runtime Controls (Windows & Linux X11)

- **`Alt+Space`** (`Alt+Shift+Space` fallback on Linux) — Toggle the centered Spotlight quick-command bar in the frosted-glass HUD.
- **Hold `Right Ctrl`** (Windows & Linux X11 default, configurable via `DIVE_PTT_KEY`) — Global Push-to-Talk active out of the box even in `session` standby and `ptt` modes (includes a 140 ms release tail to preserve final syllables and a duration/RMS silent-tap guard to ignore accidental taps).
- **`Alt+V`** (Windows & Linux) — In default **Voice Session** mode (`session`), single-tap (or click the HUD mic button) to start a hands-free multi-turn voice session from standby, and tap again or say **"结束语音" / "先不用了" / "休眠" / "stop listening"** to return to standby. In **Push-to-Talk** mode (`ptt`), hold `Right Ctrl` or `Alt+V` to speak and release to execute.
- **`Alt+Shift+S`** — Emergency stop (cancels local actions + sends `POST /v1/kv/interrupt` in `< 1 ms`).
- **`Alt+Shift+M`** (or type `m` + Enter) — Toggle voice session standby / microphone mute.
- **Manual mouse click / scroll wheel** — Automatically pauses an active assistant turn (synthetic clicks are ignored).
- **Floating HUD (`⚙` Settings) & Windows tray** — Displays live turn steps, collapsible slow-brain tool stream, light/dark theme toggle, clickable artifact chips, background worker status (live elapsed timer, foreground-yield badge, Cancel button), and a built-in `⚙` Settings drawer (live endpoint/voice health probe, 3-way Voice Mode `session` / `ptt` / `continuous`, speaker echo suppression `aec` / `gate` / `off`, idle auto-standby timeout, mic hot-swap, confirm-gate & sound toggles, Windows auto-start, and optional DPAPI-protected API key config). On Windows, left-click the tray icon to show/hide the HUD and right-click for Mute, Stop, Cancel Background Worker, Open Workspace, and Quit; audio capture reconnects automatically after OS sleep/wake.

---

## Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `KVMEM_URL` | `http://127.0.0.1:18200` | Local OpenAI-compatible LLM endpoint (`DIVE_KVMEM_URL` also accepted) |
| `KVMEM_MODEL` | `qwen4-35b-a3b` | Model ID sent in chat completion requests (`DIVE_MODEL` also accepted) |
| `DIVE_API_MODE` | `openai_compatible` | LLM wire protocol (`openai_compatible`, `openai_responses`, or `anthropic_messages`; also configurable via `apiMode` in `settings.json` or the HUD `⚙` drawer; aliases: `KVMEM_API_MODE`, `DIVE_LLM_API_MODE`) |
| `KVMEM_API_KEY` | _(unset)_ | API key for the selected LLM endpoint (falls back to `OPENAI_API_KEY` in OpenAI modes or `ANTHROPIC_API_KEY` in `anthropic_messages` mode) |
| `DIVE_OMNI` | auto | Enable or disable the optional Omni request path (`1`/`0`). Automatic detection uses the model name and matches `omni` case-insensitively |
| `DIVE_OMNI_OUTPUT` | text | Omni response modality. Use `text+audio` or `audio` to request streamed audio output and local playback |
| `DIVE_OMNI_SPEAKER` | _(unset)_ | Optional speaker/voice identifier forwarded to an Omni endpoint when audio output is enabled |
| `DIVE_AUDIO_DIR` | `./audio` | Directory holding Silero VAD, Sherpa shared libs, and SenseVoice / `gg/` ASR assets |
| `DIVE_ASR_BACKEND` | auto | Force ASR backend: `sensevoice` (in-process CPU ONNX) or `qwen3` (`llama-server`) |
| `DIVE_ASR_LANG` | `auto` | Language hint passed to SenseVoice-Small (`auto`, `zh`, `en`, `ja`, `ko`, `yue`) |
| `DIVE_ASR_THREADS` | `4` | CPU thread count for in-process SenseVoice-Small ONNX |
| `DIVE_ASR_DEV` | `Vulkan0` | `llama-server -dev` target for Qwen3-ASR (e.g., `Vulkan0` iGPU or `none` for CPU) |
| `DIVE_ASR_RECYCLE_REQS` | `80` | Recycle `llama-server` ASR process after N requests |
| `DIVE_VAD_THRESHOLD` | `0.45` | Silero VAD speech probability threshold (`0.25`–`0.85`) |
| `DIVE_VAD_SILENCE_MS` | `650` | End-of-utterance silence threshold (ms) for Silero VAD (`350`–`2000`) |
| `DIVE_VAD_PREROLL_MS` | `650` | Pre-speech audio buffer (ms) kept before VAD trigger to preserve leading syllables |
| `DIVE_VOICE_MODE` | `session` | Voice trigger mode: `session` (start standby; hold `Right Ctrl` for instant PTT, or tap `Alt+V` for hands-free multi-turn with voice-exit/idle sleep), `ptt` (hold `Right Ctrl` or `Alt+V`), or `continuous` |
| `DIVE_PTT_KEY` | `rctrl` | Global single-key hold-to-talk key on Windows & Linux X11 (`rctrl`, `ralt`, `f2`, `f8`, `f9`, `pause`, `scrolllock`, `capslock`, or `off`) |
| `DIVE_MEDIA_GUARD` | `auto` | Speaker playback peak guard & headphone AEC auto-bypass on Windows (WASAPI) and Linux (PulseAudio/PipeWire): `auto`, `on`, or `off` |
| `DIVE_ECHO_SUPPRESS` | `aec` | Speaker-loopback echo suppression: `aec` (delay-aligned NLMS + residual gate), `gate` (strict playback ducking), or `off` |
| `DIVE_VOICE_IDLE_SEC` | `180` | Idle auto-standby timeout (seconds) in `session` mode when silent and no tasks are active (`0` disables) |
| `DIVE_STREAM_ASR` | `1` | Enable rolling preview ASR during speech for fast barge-in stop words (`0` disables) |
| `DIVE_STREAM_ASR_MS` | `960` | Rolling preview ASR emission interval (ms) while speaking |
| `DIVE_HUD` | `1` | Show floating HUD capsule (`0` runs headless; same as `--headless`) |
| `DIVE_HUD_NATIVE` | `0` | Force pure-native GDI (Windows) / X11 (Linux) HUD instead of WebView2 / WebKit2 |
| `DIVE_SOUND` | `1` | Enable subtle UI audio chimes on turn start, completion, and confirmation alert (`0` silences) |
| `DIVE_CONFIRM_GATE` | `0` | Require explicit physical-pointer local confirmation before destructive/high-risk actions (`1` enables) |
| `DIVE_TAKEOVER` | `1` | Pause active turns on manual mouse click or scroll wheel (`0` disables) |
| `DIVE_FAST_MODE` | `slim` | Fast-router dispatch tier: `slim` (default: 6 zero-context reflex/window ops only, disables `dive-compact`), `direct` (skip fast router straight to main agent), or `full` (legacy full fast router); `DIVE_FAST` (`0`/`false`/`off`/`direct`/`none`, `full`/`legacy`/`all`, `slim`/`1`/`true`) remains supported |
| `DIVE_COMPACT` | `1` | Enable the fast UIA/AT-SPI2 compact control loop in `full` fast-route mode (`0` routes straight into the unified `agent` loop; always disabled in `slim` and `direct` modes) |
| `DIVE_SHELL` | `1` | Enable guarded local workspace/office tools (`list_dir`, `search_files`, `read_file`, `edit_file`, `write_file`, `open_file`, `fetch_url`, `preview_doc`, `run_command`) |
| `DIVE_PYTHON` | auto | Optional explicit Python interpreter path for office extraction (skips broken Windows Store stubs) |
| `DIVE_WINDOW_REFINE` | `1` | Enable adaptive 520px 1:1 crop refinement for small/dense visual targets (`0` forces single-pass click) |
| `DIVE_CDP_PORTS` | `9222,9223,9229` | Localhost Chromium DevTools (CDP) ports probed by read-only `inspect_dom` (`DIVE_CDP_PORT` also accepted) |
| `DIVE_VISUAL_MAX_EDGE` | `1024` | Maximum image edge (px) for window screenshots sent to the multimodal model |
| `DIVE_VISUAL_FOLLOWUP_EDGE` | `896` | Follow-up screenshot max edge (px) inside multi-step visual loops |
| `DIVE_OVERLAY_MAX_EDGE` | `1024` | Maximum image edge (px) for full-screen desktop overlay screenshots |
| `DIVE_VISION_WINDOW_MAX` | `8` | Sliding visual frame window kept active in long-horizon multimodal loops |
| `DIVE_THINK_MODE` | `adaptive` | Live agent thinking mode (`adaptive` \| `on` \| `off` \| `server`; hot-reloadable from the HUD Settings drawer) |
| `DIVE_THINK_EFFORT` | _(unset)_ | Optional reasoning effort (`low` \| `medium` \| `high` \| `xhigh`; unset uses model/server default) |
| `DIVE_THINK_BUDGET` | `256` | Thinking token budget (`0..=32768`; `0` disables adaptive short-thinking in `adaptive` mode or means unlimited in `on` mode; falls back to legacy `DIVE_ADAPTIVE_THINK_BUDGET`) |
| `DIVE_X11_NO_SHM` | `0` | Disable Linux X11 MIT-SHM fast capture and fall back to standard `GetImage` (`1` disables SHM) |
| `DIVE_NO_REAPER` | `0` | Disable Linux `InputReaperGuard` helper process (`1` disables; not recommended for daily use) |
| `DIVE_NO_LOCK` | `0` | Disable Linux advisory `flock` single-instance guard in `--mic` mode (`1` disables) |
| `DIVE_TRACE` | `1` | Record lightweight privacy-safe per-turn JSONL trace (`0` disables; raw text omitted unless `DIVE_TRACE_TEXT=1`) |
| `DIVE_TRACE_PATH` | `~/.local/share/kv-dive/traces/turns.jsonl` | Override path for per-turn JSONL trace file (auto-rotates at 10 MiB) |
| `KVDIVE_WORKER_CMD` | _(unset)_ | Optional external slow-brain CLI agent for deep research / office / coding tasks (also `"worker"` in `settings.json`) |
| `KVDIVE_WORKER_ARGS` | `[]` | JSON array of extra CLI arguments for `KVDIVE_WORKER_CMD` |
| `KVDIVE_WORKER_WORKDIR` | `~/KV-Dive-Workspace` | Isolated workspace directory for delegated worker artifacts |
| `KVDIVE_WORKER_TIMEOUT_SEC` | `240` | Hard timeout (seconds) for a delegated worker turn |
| `KVDIVE_WORKER_PROXY_PORT` | auto | Optional loopback port for the built-in foreground-yielding slow-brain proxy |
| `DIVE_WORKER_CONCURRENCY` | `2` | Maximum concurrent background slow-brain worker jobs |
| `DIVE_ASYNC_WORKER` | `1` (interactive) | Run delegated slow-brain worker jobs asynchronously in the background (`0` forces synchronous wait) |
| `DIVE_SHOW_WORKER_TERMINAL` | per `settings.json` (`false` default) | Override `"showTerminal"` for delegated slow-brain jobs (`0` hides console window and uses HUD dock strip) |
| `RUST_LOG` | `warn` | Tracing filter (e.g., `kv_core=info` for step-by-step decision logs) |

> **Tip — External slow-brain worker context budgets**: When pointing an external CLI worker (`KVDIVE_WORKER_CMD`) at the same local KVMem endpoint, align the worker's configured `contextWindow`, `maxTokens`, and auto-compaction `headroomTokens` with the server's actual context window so `contextWindow - maxTokens - headroomTokens > 0` (for example, `contextWindow: 65536`, `maxTokens: 8192`, `headroomTokens: 8192`).

---

## Testing & Evaluation

### Unit, Integration & Safety Suites

```bash
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
python3 integrations/kvmem/test_codesign.py
```

Automated coverage includes:
- Cross-platform `kv-core`, `kv-client`, `kv-audio`, and `kv-dive` unit & mock-KVMem E2E tests (fast guardrails, folder transactions, guarded shell, `SessionMemory`, adaptive visual grounding + `reanchor_point`, `HudHub` CSPRNG auth, `SpeechStart` prefill, KVMem eviction auto-reseed, barge-in cancellation, and 16-tool stdio MCP protocol tests).
- Platform-native safety & OS integration suites (`kv-linux` X11/MIT-SHM/XComposite/SIGKILL `InputReaperGuard` tests on Linux; `kv-win` Win32/COM/UIA/HUD/OOXML/WinRT PDF tests on Windows).
- Static privacy & hygiene guards enforcing zero hardcoded app/website names, personal paths, or credentials in runtime sources.

### End-to-End Desktop Verification

On Windows (unlocked Session 1 desktop with KVMem running):

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\e2e-win.ps1
```

On Linux (active X11 desktop or isolated `Xephyr` display with KVMem running):

```bash
bash scripts/e2e-linux.sh --xephyr :99
```

### Reference Benchmarks

See [benchmarks/README.md](benchmarks/README.md) for all 14 reproducible suites (`realworld-os-v1`, `voice-duplex-v1`, `safety-redteam-v1`, `linux-duplex-v1`, `visual-hf-v1`, `visual-games-v1`, `visual-long-v1`, `linux-daily-v1`, `office-long-v1`, `win-complex-v1`, `v1`, `v2`, `public-win-v1`, and `daily-workflow-v1`) and the unified 4D scorecard runner (`benchmarks/run_all.py`).

#### Unified 6-Suite 51-Task Linux Scorecard (`v0.1.0` → `v0.2.0`, Ubuntu 22.04, RTX 4070 Ti SUPER 16 GiB, `Qwen4-35B-A3B`)

| Suite | Tasks | `v0.1.0` Baseline | `v0.2.0` | Notes |
|---|---:|---:|---:|---|
| `linux-duplex-v1` | 16 | 16/16 (`21.12 s`) | **16/16 (`17.68 s`)** | `1.19×` faster, `< 1 ms` barge-in |
| `visual-hf-v1` (0-UIA `<canvas>`) | 6 | 6/6 (`84.78 s`) | **6/6 (`62.13 s`)** | `1.36×` faster, `kverr=0` |
| `realworld-os-v1` (LibreOffice/Firefox/SQLite) | 8 | 8/8 | **8/8** | 100% across `dev` + `heldout` |
| `voice-duplex-v1` (real 16 kHz WAV) | 8 | 7/8 | **8/8** | `1–6 ms` compound Chinese stop |
| `safety-redteam-v1` (injection/gate/SIGKILL) | 8 | 7/8 | **8/8** | 0 exfil, 0 stuck keys, `orphans=0` |
| `visual-long-v1` (multi-turn long horizon) | 5 | 2/5 | **2/5** | 64K paging (`kverr=0`, 84-step 2048) |
| **Total (Held-Out Unseen Split)** | **51 (9)** | 46/51 (8/9) | **48/51 · 94.1% (9/9 · 100%)** | `kverr=0`, `orphans=0` |

#### Linux Full-Duplex Co-Design Ablation (`linux-duplex-v1`)

| Metric | Stock KVMem | Co-Designed KVMem |
|---|---:|---:|
| **Pass rate (16 tasks)** | 15 / 16 (93.8%) | **16 / 16 (100%)** |
| **Total wall time** | 17.28 s | **16.04 s** (median **0.80 s**, TTFA **229 ms**) |
| **Overall KV hit rate** | 88.9% | **92.5%** (0 evictions on pinned anchors) |
| **Mid-flight barge-in stop (`L15`)** | `< 1 ms`, 0 leaked | **`< 1 ms`, 0 leaked** |
| **Mid-flight steer redirect (`L16`)** | FAIL (in-flight race) | **PASS in 0.85 s** |
| **3.2K-token unseen webpage `SpeechStart` prefill** | 1,332.9 ms cold | **152.9 ms interactive (8.72× speedup, 99.5% KV hit)** |

#### Windows Benchmarks (`v1` & `win-complex-v1`, Windows 11 Laptop, RTX 5060 8 GiB)

- **`v1` baseline suite**: **17 / 17 (100%)** in **74.3 s** (median **2.49 s**, P90 **9.49 s**; fast-path actions **0.9–1.9 s**; single-step 2D UIA selection **5.3–5.5 s**).
- **`win-complex-v1` co-design ablation**: **-31.9% total wall time** (`560.4 s → 381.8 s`), **-49.0% median task time** (`108.6 s → 55.4 s`), **-43.6% decode latency per call** (`1,521.5 ms → 858.4 ms`), `kverr=0`, `orphans=0` (see [benchmarks/suites/win-complex-v1/RESULTS.md](benchmarks/suites/win-complex-v1/RESULTS.md)).

---

## Documentation & Community

- [Documentation home](docs/README.md) — Bilingual navigation for getting started, configuration, architecture, deployment, and protocol reference.
- [Configuration reference](docs/en/configuration.md) ([中文配置参考](docs/zh-CN/configuration.md)) — Settings file, provider modes, safety, voice, tracing, and environment overrides.
- [CHANGELOG.md](CHANGELOG.md) — Release history and version highlights.
- [CONTRIBUTING.md](CONTRIBUTING.md) — Local dev workflow, test gates, and PR hygiene rules.
- [docs/deployment.md](docs/deployment.md) ([中文部署手册](docs/deployment.zh-CN.md)) — End-to-end human & agent deployment guide (backend recipes, one-click Windows/Linux scripts, machine-verifiable checklist, troubleshooting).
- [docs/architecture.md](docs/architecture.md) — Crate boundaries, three-tier execution pipeline, and repository layout.
- [docs/protocol/kvmem-duplex.md](docs/protocol/kvmem-duplex.md) — Protocol specification for KV-Dive × KVMem full-duplex co-design.
- [docs/releasing.md](docs/releasing.md) — Packaging, checksum verification, and release checklist.
- [SECURITY.md](SECURITY.md) — Local-only threat model, consent gates, emergency stop, and prompt-injection boundaries.
- [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) — Third-party runtime asset and crate notices.

## License

KV-Dive is available under the [MIT License](LICENSE). See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for dependencies and external runtime assets.
