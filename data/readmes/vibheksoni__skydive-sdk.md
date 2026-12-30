<div align="center">

<img src="media/logo.svg" alt="skydive-sdk logo" width="140"/>

# skydive-sdk

**Run ChatGPT's Skydive computer-use client against your own local server, with any vision model and no ChatGPT login.**

A proof of concept that keeps the real Skydive desktop overlay (screen capture, mouse, keyboard, drawing, microphone,
WebRTC) and replaces the closed server side with a local reimplementation of the message format it speaks: an auth
stub, an account HTTP server and a WebRTC realtime server.

[![Python](https://img.shields.io/badge/Python-3.11%2B-blue?style=flat-square)](https://www.python.org/)
[![Platform](https://img.shields.io/badge/Platform-Windows%2011-blue?style=flat-square)](https://www.microsoft.com/windows)
[![Release](https://img.shields.io/github/v/release/vibheksoni/skydive-sdk?style=flat-square)](https://github.com/vibheksoni/skydive-sdk/releases)
[![Stars](https://img.shields.io/github/stars/vibheksoni/skydive-sdk?style=flat-square&color=yellow)](https://github.com/vibheksoni/skydive-sdk/stargazers)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

[Quick Start](#quick-start) | [What Is This](#what-is-this) | [SDK](#python-sdk) | [MCP](#mcp) | [Voice](#voice-and-audio) | [How It Works](#how-it-works) | [Patching](#patched-skydive-build) | [Extending](#extending)

</div>

---

## What is this?

Skydive is the computer-use overlay inside the Windows ChatGPT desktop app. It captures the screen and microphone,
streams them to a model, and carries out the clicks, typing and drawing the model sends back. That is the **client
side** of OpenAI's computer-use product, and this project keeps it working against a **server side we wrote
ourselves**.

The original server is closed. What is known is the wire format it speaks: the codex app-server JSON-RPC for login,
the `chatgpt.com` account endpoints, and the `POST /realtime/sd` WebRTC session with its JSON data-channel commands.
`skydive_sdk/server/` and `stub/` reimplement exactly that locally, and the patched Skydive build sends every call
to `127.0.0.1`.

> Unofficial research, not made or endorsed by OpenAI. It is a proof of concept, not a product.

### Why this proof of concept

- **No ChatGPT login.** No `auth.json`, no OpenAI `codex.exe`, no certificate, no MITM proxy. A tiny stub answers the
  login JSON-RPC and a local HTTP server answers Skydive's startup checks.
- **Any model.** `config.json` accepts OpenAI-compatible endpoints (OpenRouter, Ollama, LM Studio, vLLM...), OpenAI
  Responses, Anthropic, Gemini, OpenRouter decision models, or your own Python function.
- **SDK first.** `skydive_sdk` is a small Python SDK for screenshots, every input action, window helpers, audio and
  events. You do not have to use our agent loop.
- **MCP ready.** `mcp_server.py` exposes the actions as MCP tools, so a model can look and act on the desktop tool by
  tool through Skydive. That is the loop, no extra orchestration needed.
- **An example agent loop** (`agent.py`, `my_agent.py`) shows one way to wire vision + actions + guards.
- **Audio included.** The microphone track is decoded to 16 kHz mono PCM; the SDK can hand you WAV next to the current
  frame for any audio-capable model. It is not a finished voice assistant: the pieces and a small demo loop are here
  for you to build your own.
- **Slower than the official service on purpose.** OpenAI's app uses a dedicated hosted model (the session offer names
  it `sd-fast`). Here every step is your own model taking a screenshot and answering JSON, so pace depends on your
  provider.

## Quick start

Requirements: Windows 11, Python 3.11, and `pip install -r requirements.txt`. A model is optional for the SDK; needed
for `agent.py` and MCP use. Only Windows is built and tested today; pull requests for macOS are welcome.

```powershell
pip install -r requirements.txt

# 1. Fetch the Skydive build from OpenAI's CDN and patch it for the local server (~70 MB, ~10 s) -> app\
python install_skydive.py

# 2. Configure your model and run
copy config.example.json config.json
python skydive.py --open      # starts the local servers + Skydive, opens the composer
```

Then pick how you drive it:

```powershell
python agent.py               # type a task in Skydive (or --voice to speak), the example agent does it
python agent.py --ask         # same, asking in the terminal before every step

python skydive.py --agent     # launcher starts agent.py together with Skydive
```

`app/` is looked up next to `skydive.py`. Another folder: `--app FOLDER` or `SKYDIVE_APP_DIR`.

## Repository layout

| Path | What it is |
|---|---|
| `skydive.py` | Launcher: starts the local servers and the patched Skydive, owns the settings pipe |
| `skydive_sdk/` | Python package: `client.py` (the SDK), `config.py`, `providers.py`, `decisions.py`, `desktop.py`, `elements.py`, `server/` (account HTTP + WebRTC realtime + `templates/`) |
| `mcp_server.py` | MCP server exposing the SDK actions as tools |
| `agent.py` | Example vision agent loop with aiming and safety guards |
| `my_agent.py` | The smallest version of that loop, to copy and change |
| `install_skydive.py` | Downloads the Skydive folder from OpenAI's package, verifies and patches it into `app/` |
| `patch_skydive.py` | Fallback: rebuilds `Skydive.local.exe` from your installed same-version `Skydive.exe` |
| `stub/` | Local `codex.exe` launcher and `codex_stub.py` answering the login JSON-RPC |
| `config.example.json`, `requirements.txt` | Settings template and dependencies |
| `EXTENDING.md`, `AGENTS.md` | Building on the SDK, and notes for AI agents/maintainers |
| `app/` | Patched Skydive build written by `install_skydive.py`. Not in git, gitignored |

## Patched Skydive build

`install_skydive.py` gets the build straight from OpenAI, so nothing has to be hosted here:

```powershell
python install_skydive.py                 # writes app\Skydive.local.exe and the files it needs
python install_skydive.py --out DIR       # somewhere else
python install_skydive.py --force         # fetch and patch again
```

OpenAI still serves the exact package this repo was tested against, so the script reads only `app/resources/skydive/`
out of it (about 70 MB of the 855 MB `ChatGPT-x64.msix`) with HTTP range requests, checks the original `Skydive.exe`
sha256, applies the patches below, checks the patched sha256, and only then moves the result into `app/`. A dropped
connection is retried; a failed check leaves the old `app/` untouched.

Built from the ChatGPT desktop app package **OpenAI.Codex 26.1218.14179.0**:

| | sha256 |
|---|---|
| original `Skydive.exe` | `ece36075547048ea3069fbbafd1dde77dcd93ccc784b2a82a493faef009f60ee` |
| patched `Skydive.local.exe` | `acf0e1970001853887bd29209ddd119e6cca6f58b6ba896ea4d638b5f86f5a7a` |

Same-length byte changes only:

- eight `https://chatgpt.com` account URLs become `http://127.0.0.1:80`
- the `/realtime/sd` URL builder gives `http://127.0.0.1/realtime/sd?dcid=0`
- the check that accepts that URL expects `http` and lets the loopback host through
- the `uiAccess` manifest request is off (the copy is unsigned)
- one conditional jump after the `https+skydive-v1` scheme check is replaced with six NOPs

### Fallback: patch your own copy

If OpenAI removes that package, or the same ChatGPT app version is already installed, `patch_skydive.py` reads your
own `Skydive.exe`, verifies its sha256,
keeps a backup as `Skydive.exe.backup` and writes the identical `Skydive.local.exe`:

```powershell
python patch_skydive.py                                        # finds the installed OpenAI app itself
python patch_skydive.py "C:\...\OpenAI.Codex_...\app\resources\skydive"
python patch_skydive.py --out C:\path\to\skydive-sdk\app       # write into the repo app folder
```

Another version? It stops on the hash mismatch. `--force` tries the same patterns and names the one that no longer
matches. Every site (offsets, bytes, how to find it in a disassembler) is documented in
[EXTENDING.md](EXTENDING.md#patching-skydive-all-sites).

## Python SDK

```python
from skydive_sdk import Skydive

sky = Skydive()
sky.start()                          # open a session (types a task into Skydive's composer)
img = sky.screenshot()               # newest frame; positions below are pixels in it
sky.click(550, 300)
sky.type("hello")
sky.press("ctrl+s")
sky.scroll(-3, 550, 300)
sky.draw([(100, 100), (300, 200)], color="red")
sky.write(300, 150, "look here")
```

- Every action is judged against your last screenshot. If the person used the keyboard or mouse since then, Skydive
  refuses it and you get `UserInput`: take a new screenshot and decide again.
- `sky.send(...)` / `sky.do(...)` run raw `computer.*` commands; `sky.frame_and_voice()` returns a screenshot plus the
  voice heard right before it; `sky.audio()` returns WAV; `sky.events()` / `sky.listen()` return typed or spoken events.
- Windows helpers: `sky.open(name)`, `sky.switch(name)`, `sky.close_window(name)`, `sky.controls()`, `sky.windows()`.

## MCP

```powershell
claude mcp add skydive -- python C:\path\to\skydive-sdk\mcp_server.py
```

`mcp_server.py` registers the SDK actions as MCP tools: `screenshot`, `click`, `move`, `drag`, `scroll`, `type_text`,
`press`, `open_program`, `switch_window`, `close_window`, `list_controls`, `draw_on_screen`, `clear_drawings`,
`set_microphone`, `listen`, `say`, `release_all`. The MCP client's model then runs the loop itself: look, act, look
again. Keep your client's approval prompts on.

## Example agent loop

`agent.py` is a reference loop built on the SDK: it sends the screenshot (and optionally the Windows control list) to
your model, parses a JSON plan of actions, aims once roughly and once on a close-up, then runs the actions through the
same SDK. Guards: two-stage aiming, blocked `Alt+F4` / `Ctrl+W`, asking before destructive clicks, closing windows by
name, `--ask` confirmation. They are best effort, not a security boundary.

```python
from agent import Agent
Agent(api="openrouter", model="...", confirm=...).run("Open Notepad and write a haiku")
```

Supported backends (`providers.py`): `openai` (OpenAI-compatible), `openai-responses`, `anthropic`, `gemini`,
`decisions` (pick from the controls list), and `python:module:function` for your own callable.

## Voice and audio

Skydive sends the microphone as an Opus track. `skydive_sdk/server/fake.py` decodes it and keeps a rolling 30 seconds
of 16 kHz mono PCM behind `GET /audio`:

```python
sky.voice(True)                      # press Skydive's own microphone button
wav = sky.audio(seconds=5)           # last 5 s as 16 kHz mono WAV bytes
image, wav = sky.frame_and_voice(3)  # newest frame + the voice heard just before it
```

- `sky.audio(seconds=3, since=None, wait=0.0)` accepts a capture time (`sky.seen`) and can wait for new sound.
- With `stt_url` set, the server also transcribes utterances; `sky.events()` / `sky.listen()` return text events.
- With `tts_url` set, `sky.say(text)` speaks through the server's TTS.
- `agent.py --voice` is the small demo loop (speak a task, hear the answer). Nothing here is a finished voice assistant;
  the SDK, the `/audio` frames and the demo are the pieces to build your own loop.

## How it works

```
Skydive.local.exe --HTTP--> account.py 127.0.0.1:80 --POST /realtime/sd--> fake.py :47814 <--HTTP-- SDK, MCP, agent
     |                          |
     |                          '--account templates, loopback only
     '<==== WebRTC: screen video, microphone, JSON commands ====> fake.py :47814
```

- **Settings pipe.** `skydive.py` owns `\\.\pipe\codex-skydive-<hex>`. Skydive sends a token; the answer is
  `{"sequence":0,"login":{"userID","accountID","sdkKey"}}`, later `{"sequence":0,"open":true}` shows it.
- **Login stub.** Skydive starts `CODEX_CLI_PATH` (`stub/codex.exe` -> `stub/codex_stub.py`) and speaks the codex
  app-server JSON-RPC: initialize, configRequirements/read, getAuthStatus, account/read. The stub answers with a
  synthetic token for `SKYDIVE_LOCAL_USER` / `SKYDIVE_LOCAL_ACCOUNT` (defaults `user-local`, `acct-local`).
- **Account endpoints.** `/backend-api/tbo/primary`, `/backend-api/wham/accounts/check`, `/backend-api/wham/usage`,
  `/backend-api/wham/statsig/bootstrap` and `/backend-api/codex/models` are answered from the synthetic JSON templates
  shipped in `skydive_sdk/server/templates/`, substituting `{{USER}}` and `{{ACCOUNT}}`. A file of the same name in
  `.local/fixtures_tpl` overrides the shipped one.
- **Realtime.** Skydive POSTs its WebRTC offer to `/realtime/sd`; `fake.py` answers with an aiortc SDP answer. The
  offer carries the SCTP INIT inside the SDP (`snap.py`) so the loopback peer skips the SCTP handshake.
- **Data channel.** Negotiated ahead (`id=0`), JSON text. First message to Skydive is `session.created` echoing the
  offer's `history` and `state_snapshot.revision`. Tasks arrive as `input.text.append`; commands go out as
  `computer.commands` with `input_video_capture_ntp_ms` that must equal a real frame's capture time to the
  millisecond (`exact_time()` in `fake.py` finds it with empty sleep probes).

### Commands

| `computer.` | Arguments |
|---|---|
| `move` | `x`, `y`: `{"absolute": n}` in picture pixels or `{"relative": n}` |
| `click` | `button`: left, right, middle |
| `drag` | button, `move`, `release` |
| `scroll` | `dy`, `dx`: 120 per notch |
| `press`, `hold`, `release` | key name, character or shortcut |
| `text`, `sleep` | `text`, `ms` |
| `ink` | `tool` (pen, text1...), `points`, `text`, `color`, `size` |
| `annotations.clear` | |

## Safety and privacy

A model controls your real mouse and keyboard. OpenAI's server-side safety check is not active here; the guards in
`agent.py` are best effort only. Watch it, and do not leave it alone with anything important.

Each step sends a picture of the whole monitor to the model you choose. Skydive's account, usage and analytics calls
are answered locally and nothing goes to OpenAI. The local servers listen on `127.0.0.1` only and require a token that
changes every run. Logs hold no task text unless `debug` is on in `config.json`.

## Limits

- Slower than the official product, which uses the dedicated hosted `sd-fast` model; this runs your model per step.
- One monitor in the stream. Windows covering each other can confuse vision models.
- Input to elevated programs may not arrive; UAC and unusual multi-monitor setups are untested.
- Speech quality and speed depend on your STT/TTS service.
- The patched build is tied to one Skydive version; a newer ChatGPT app needs the patches applied again.
- Windows only. macOS is not implemented or tested, and pull requests toward a macOS port are welcome.

## Extending

- [`EXTENDING.md`](EXTENDING.md): SDK scripts, MCP, your own model or voice loop, new actions, debugging, and every
  patch site for a newer Skydive.
- [`AGENTS.md`](AGENTS.md): notes for AI agents and maintainers (architecture, acceptance checks, gotchas).

## Contributing

Issues and pull requests welcome, including macOS support: this repo only covers Windows right now. If this project
saves you time, a star helps others find it.

## License

MIT - see [LICENSE](LICENSE).

## Author

**Vibhek Soni**

- GitHub: [vibheksoni](https://github.com/vibheksoni)
- X/Twitter: [@ImVibhek](https://x.com/ImVibhek)
- Website: [vibheksoni.com](https://vibheksoni.com/)
- Security blog: [opendoors.wtf](https://opendoors.wtf/)
