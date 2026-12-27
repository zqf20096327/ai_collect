<div align="center">

<img src="assets/cursor.png" width="60" alt="">

# BUA Dive

**A Ultra Fast Computer Use Agent For Windows, built in RUST.**

**Completely free to use with your existing subscriptions.** BUA Dive adds no subscription fee or per-task charge.

Speak while it works. Change your mind mid-task. See every move.

[Get started](#install-on-windows-x64) · [How it works](#how-it-works) · [Build from source](#developer-quick-start) · [Benchmarks](#benchmarks)

<img src="assets/bua-dive-demo.gif" width="880" alt="BUA Dive performing desktop tasks in real time with Gemini Pro Helium Low">

<sub>Recorded with Gemini Pro Helium Low. The montage includes cuts, but all footage plays at real-time speed.</sub>

**[Watch the full demo on YouTube](https://youtu.be/T0ufoQ_AD7Q)**

</div>

Say **“Open YouTube and find a Rust tutorial.”** By the time you reach “and”, BUA Dive can already be opening YouTube. The next update carries the whole sentence so the agent can search in the tab it just opened. Say “actually, make it about ownership” to steer the same run.

Press **Alt+Shift+Space** to talk, or type in the companion app. **Esc** or the square on the notch stops the run.

## Bring your own subscription

Already signed in to a supported CLI? Choose it under **Settings → Providers** and use the model access you already have. BUA Dive connects to **ChatGPT via Codex, Claude Code, Antigravity, Cursor, OpenCode, Grok, Kiro and Pi**. You can switch providers without buying a separate BUA Dive plan.

Your provider’s model access, quotas and charges still apply. If you choose an OpenAI, Anthropic or Gemini API key instead, your provider bills that usage separately. Speech recognition and local desktop shortcuts run on your PC.

### Add or switch accounts

Open **Settings → Providers → + Add provider**. Choose Codex, Claude or Antigravity, name the account, then choose **Sign in**. The vendor CLI opens its own login window. Select **Default** to return to the login you already use on this PC. Each named account has a separate CLI directory, model and reasoning effort.

For an API connection, choose **OpenAI compatible**, **Anthropic** or **Gemini**. Set the model ID, endpoint and key in **Model**, then choose **Test API**. API keys are saved in the local configuration file. Keep that file private.

**Sign out** asks for confirmation. Signing out of **Default** affects other apps using that same CLI login. **Remove** forgets a named connection in BUA Dive and leaves its local CLI files in place. Sign out first if you want to disconnect the login.

## Check your connection

Settings shows the email reported by Antigravity for the selected account. After switching accounts, allow a few seconds for the CLI to confirm the change. The notch shows a short plan while a task runs. The timeline keeps the plan with the actions it led to.

If the model is slow, the notch reports the wait after six seconds. A connection error, an authentication failure and a quota limit have separate messages. Choose an available model in Settings before retrying.

## How it works

BUA Dive saves time by deciding which work Windows can do locally and which decisions need a model. Before the first local action in a run, the selected model must answer a short readiness check. This request can add latency and count against your provider quota. A model-planned run uses its first valid plan as the check. A drawing can take a whole sequence of actions before the agent checks its work.

| What you ask for | What runs under the hood |
| --- | --- |
| “Open Downloads” | The [local command router](crates/buadive-agent/src/local.rs) recognizes a clear destination and opens it locally after the model check. |
| “Select the Save button” | [Windows UI Automation](crates/buadive-uia/src/types.rs) gives the model a compact, DOM-like list of controls with short IDs, positions, state and supported actions. Rust can invoke the control directly. |
| “Wait until Uploading disappears” | [Semantic waits](crates/buadive-agent/src/executor.rs) check a specific element, value or phrase locally. The model can move on as soon as the condition is observed, without spending turns asking if the screen changed. |
| “Draw a house with a red roof” | The [agent loop](crates/buadive-agent/src/harness.rs) batches drawing commands, skips redundant checks between strokes, then sends a 360p verification frame so the model can spot and repair mistakes. |

### Three words at a time

The [voice steerer](crates/buadive-voice/src/steerer.rs) listens for partial transcripts from local speech recognition. Roughly every three words, it sends the **sentence so far** into the active run. It holds incomplete lead-ins like “Can you open” for a destination. Silence flushes the last few words. A clear local command can interrupt a pending first model turn.

### Interrupt a task and come back to it

While BUA Dive is drawing a house, say **“Open Calculator.”** It pauses the drawing, handles the interruption, then checks the screen again before continuing the house. **“Make it red”** updates the drawing in place. The [task list](crates/buadive-agent/src/agenda.rs) lives in memory for the current session. Nested interruptions resume most recent first.

- **“Scratch that”** drops the active task and returns to the previous one.
- **“Don’t do the previous task”** removes the most recently paused task while keeping the current one.
- **Stop** or **Esc** cancels the run and clears paused work.

### Two ways to see change

- **Follow the controls.** [Windows focus and foreground events](crates/buadive-uia/src/watcher.rs) trigger debounced snapshots. The harness can pass a small diff to the model when the UI changes. For a specific condition, a tool can ask for `wait_for: "Save|Retry"`, `wait_gone: "Uploading"` or `watch_id: "e28"` with a baseline value.
- **Follow the pixels.** A [Rust computer-vision loop](crates/buadive-cursor/src/cv_watch.rs) samples **96 × 54** pixels, calculates brightness and Sobel edges, then compares **48 tiles**. It estimates when motion starts and settles. The comparison runs locally without a model call. For spatial tasks such as painting or navigating a 3D viewport, the planner can also receive a 240p overview and request more detail.

### Built for low-effort models

Gemini Helium (Low) is the primary tuning target. Response times vary by account and service conditions. The timeline separates model and tool durations.

The design keeps the model’s job small. It chooses a target and a sequence of tools. Rust handles coordinate resolution, input pacing, wait conditions, existing-tab switching, and change detection.

The [provider layer](crates/buadive-providers/src) keeps persistent warm sessions running for Antigravity (`agy acp`), Codex (`codex app-server`), Claude Code (`claude -p --input-format stream-json --output-format stream-json`), OpenCode (`opencode acp`), Cursor, Kiro, and streaming HTTP/2 BYOK API clients.

### Zero-stall background pre-compaction

Long sessions roll over to a fresh provider context every 10 turns so turn #50 stays just as fast as turn #1. At **turn 7 of 10 (70% full)**, BUA Dive spawns two non-blocking background jobs while the main agent keeps acting uninterrupted:

1. **Standby session pre-warm** (`~56 ms` on warm `agy acp`) so the fresh turn-10 session is already configured with zero setup delay.
2. **Watermarked sidecar pre-compaction** on a separate multiplexed ACP `sessionId` (or lock-free BYOK HTTP/2 call) that distills turns `1..7` into a compact bullet summary while turns `8..10` execute.

At turn 10, BUA Dive swaps in `[Pre-compacted summary (turns 1..W)]` plus only the verbatim delta turns `(W+1)..10` in **0 ms** (never blocking if compaction hasn't finished yet, and paying **$0** on short 1–6 turn tasks). Live `agy acp` (`gemini-helium low`) measurements showed concurrent main-turn latency stayed flat (`2304 ms` vs `2146–2450 ms` baseline) with zero stream collision and full recall of both early compacted facts and in-flight delta updates.

### When a run stalls

Productive tasks can continue beyond the former 24-turn default. BUA Dive stops after three consecutive planning turns without progress, allows one retry for malformed output, and shows provider quota notices with the reset estimate when available. A positive custom `max_steps` still sets a hard limit. Existing configurations with the old default of 24 migrate to automatic mode.

### Watch it work

The notch distinguishes **Thinking**, **Acting**, **Reading**, **Watching** and **Verifying**. A short action title fades in beneath a solid status badge. Replies carry the local time they arrived. The click-through cursor follows drags and strokes and labels shortcuts, scrolling and launches. Rendering runs on a separate thread, so input never waits for a glide to finish.

Try **“Show me where Report.pdf is”** or **“Where is ‘payment due’ written?”** A single matching visible control or line of text gets a click-through outline and label. If the match is unclear, the agent can inspect the screen or ask you to narrow it down.

Open the companion timeline to inspect the utterance, steering updates, UI snapshots, tool calls, results and timings. Copy a step or export the run as Markdown or JSON.

## Install on Windows x64

1. Download **BUA-Dive-Setup.exe** from [Releases](https://github.com/AliSharjeell/BUADive/releases) when available, or [build from source](#developer-quick-start). Close any earlier instance first.
2. Open the installer. It copies the app to `%LOCALAPPDATA%\Programs\BUA Dive`, adds **BUA Dive** to Start and opens the welcome screen. The installed app runs without a Rust toolchain.
3. Choose **Install voice** or continue with text. The full voice pack (about 318 MiB) includes **Moonshine Medium Streaming (Q8_0)** for local English transcription and **Silero VAD** to detect when you start and stop speaking. The installer verifies SHA-256 hashes for both models, transcribe.cpp and ONNX Runtime before installing them in `%LOCALAPPDATA%\BUADive-Computer\voice-0.6`.
4. Choose one provider and sign in using its own interface. Onboarding offers Codex and Antigravity. **Settings → Providers** also offers Claude Code, OpenCode and setup guides for other tools. The install buttons use Windows Package Manager and accept its package and source agreements. Windows may ask to approve runtime dependencies. If WinGet is missing, install Microsoft App Installer when prompted, then retry. For direct API access, enter your key in **Controls** and select a matching model. Keys are saved in the local configuration file.

Speech recognition runs locally. Model-based commands send the transcript, relevant screen context and requested screenshots to the selected provider. Only use the app on content you are comfortable sharing. The installer is unsigned.

### Speak Russian

Open **Settings → Voice → Speech language** and pick **Russian + English**. BUA Dive downloads [GigaAM v4](https://huggingface.co/handy-computer/gigaam-v4-e2e-rnnt-gguf) (243 MiB, MIT) and checks its SHA-256 hash. Stop, scrolling, tab control and opening common apps also work in Russian without a model turn: “Стоп”, “Прокрути вниз”, “Закрой вкладку”, “Открой калькулятор”. The provider receives your original words.

## Using BUA Dive

- Press **Alt+Shift+Space** to toggle listening. Change it in **Settings → Controls** and click **Save**. Try `Ctrl+Shift+K`. If Windows rejects the shortcut, the current binding stays active. Right-click the tray icon to show the app.
- Listening continues across pauses. One mic session shares a timeline until Stop, a session change or a provider switch. Muting leaves the task running. Use **Stop** on the notch or **Esc** to cancel the task.
- The agent cursor is a visual overlay. UI Automation can activate controls directly. Native clicks, scrolling, drawing and dragging can temporarily move the Windows pointer. Keyboard shortcuts and fallback typing use desktop focus. Avoid competing input during a gesture.
- Open **Settings → Updates** to check manually. BUA Dive checks public GitHub releases at launch and every six hours. It stages newer stable installers with a matching GitHub SHA-256 digest. Installed builds apply them on normal exit or when you choose **Install and restart**. Portable builds only install on explicit restart. Updates do not change your settings or voice files.
- To remove the app, exit it and delete the per-user installation folder and Start menu shortcut. Your settings in `%APPDATA%\BUADive-Computer` and optional local speech files are separate.

## Workspace Crates

| Crate | Purpose |
| --- | --- |
| `buadive-core` | Shared types, persistent `%APPDATA%\BUADive-Computer\config.json`, `SteeringHub`, structured `TraceStore` + Markdown/JSON export |
| `buadive-uia` | Native Windows UI Automation (UIA) DOM extractor, live browser tab discovery/switching (Dia, Chrome, Edge, Brave, Firefox), Chromium/Electron accessibility wake-up, bounded modal-safe pattern executor, and live event watcher |
| `buadive-cursor` | Win32 cursor overlay, native input, screen annotation, clipboard, app discovery, screenshots and visual change detection |
| `buadive-providers` | Persistent warm sessions for ACP (`agy acp`, `opencode acp`, Cursor, Kiro), `codex app-server`, Claude `stream-json`, streaming HTTP/2 BYOK clients, full BYOS CLI discovery, and balanced-brace JSON decision parser |
| `buadive-voice` | WASAPI microphone capture via `cpal`, Silero speech detection, Moonshine Medium Streaming via `transcribe.dll`, and live steering roughly every three words |
| `buadive-agent` | OpenBUA-inspired DOM-first computer-use agent loop, mid-flight steering merger, recovery guardrails, and out-of-process Win32 sandbox test target |
| `buadive-app` | Dynamic Notch overlay, system tray, global hotkey (`Alt+Shift+Space`), full Companion Observability App, and CLI benchmark runner |

## Developer quick start

```powershell
# Build with the MSVC Rust toolchain and Windows SDK
cargo build --locked --release --workspace

# Launch BUA Dive with the notch, tray and companion app
.\target\release\buadive.exe

# Run local tests without sending a desktop snapshot to a model
cargo test --locked --workspace
.\target\release\buadive.exe test-suite --mode native

# Smoke-test the overlay on an interactive desktop without injecting input
cargo test --locked -p buadive-cursor --test overlay -- --ignored

# Run a live Windows task from CLI with full Markdown trace
.\target\release\buadive.exe run "Open Calculator and compute 57 * 8" --model gemini-helium --effort low

# Simulate live 3-word mid-flight voice steering
.\target\release\buadive.exe run "open youtube and" --steer-after "find a Rust tutorial" --steer-delay-ms 1200 --model gemini-helium --effort low

# Inspect foreground UIA DOM & token count
.\target\release\buadive.exe uia-dump

# Probe all installed BYOS subscription CLIs & discover live models
.\target\release\buadive.exe providers --discover

# Check the configured speech model (Moonshine Medium Streaming by default) and feed a short audio buffer
.\target\release\buadive.exe test-stt

# Render headless PNG screenshots of the Rune Companion UI (`timeline`, `models`, `tests`)
.\target\release\buadive.exe snap --out timeline.png --tab timeline
.\target\release\buadive.exe snap --out notch.png --tab notch
```

## Packaging and releases

Run `.\scripts\package.ps1` from the repository root to create `target\release\BUA-Dive-Setup.exe`. Keep that filename when distributing it. Running `buadive.exe` directly starts the portable version.

For a stable release, update the workspace version and lockfile, push to main, then run [Publish BUA Dive for Windows](https://github.com/AliSharjeell/BUADive/actions/workflows/windows-release.yml) from main. This manual workflow tests the workspace, builds the installer and creates a GitHub release tagged with the executable version. Pushing commits alone does not publish anything. The public updater needs a stable release with that exact asset name and GitHub's SHA-256 digest. A private repository or an empty release list shows “No public release yet”.

## Benchmarks

A few individual Windows runs from development, measured by the agent trace. All three took **zero model turns**. Launch times end when Windows accepts the command, so browser rendering and network time can come afterward.

| Request | Local action | Recorded run |
| --- | --- | ---: |
| “Can you scroll down?” | Wheel input | **12 ms** |
| “Open my file explorer and go to downloads” | Folder launch | **60 ms** |
| “But can you open LinkedIn” | URL launch | **507 ms** |

### Earlier component and model runs

The following Windows 11 measurements predate 0.2.0 and used Antigravity with Gemini Helium Low for model tasks. End-to-end times include provider latency. The component timings show where the local work fits into each run. Reproduce a task with the CLI above and compare the trace on your machine.

| Benchmark | Turns | Duration | Notes |
| --- | --- | --- | --- |
| UIA DOM Extraction (`uia-dump`) | — | `37–70 ms` | `~178` tokens compact prompt |
| Moonshine Medium Streaming Q8_0 (`transcribe.cpp 0.6.0`) | N/A | `652 ms` load | Single CPU run of `test-stt`. ABI check and 100 ms PCM feed passed. This measures model loading, not transcription latency. |
| Live Windows Calculator (`57 * 8 = 456`) | `2` | `11.7 s` (cold ACP) / `1.0 s` exec | Batched Clear + `57*8` + Enter, live UIA DOM diff verified |
| Live 3-Word Mid-Flight Steer (`"open youtube and"` → `"go to mrbeast"`) | `3` | `16.6 s` | Chromium UIA wake-up on `Dia.exe`, pivoted mid-flight to `@MrBeast/videos` |
| Live Notepad Launch & Typing | `2` | `21.8 s` | Speculative 3-action batch (`open_app` + `wait` + `type_text`), verified via UIA event watcher |
| Live `list_apps` + `list_files` + `480p` Screenshot | `2` | `24.1 s` | `list_apps` `0ms`, `list_files` `1ms`, `480p` `PrintWindow` `197ms` (`88 KB`), visually read by `Gemini Helium Low` |
