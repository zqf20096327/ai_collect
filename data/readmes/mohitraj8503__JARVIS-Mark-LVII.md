<div align="center">
  <img src="assets/icons/jarvis-128.png" alt="JARVIS — MARK LVII AI desktop assistant logo" width="96" />
  <h1>JARVIS — MARK LVII</h1>
  <p><strong>Open-source AI desktop assistant for Windows, macOS and Linux.</strong><br />
  Talk to your computer. JARVIS hears you, sees your screen, runs your apps and connects to your real accounts.</p>

  <p>
    <a href="https://github.com/mohitraj8503/JARVIS-Mark-LVII/releases/latest"><img src="https://img.shields.io/github/v/release/mohitraj8503/JARVIS-Mark-LVII?label=release&color=7770ea" alt="Latest release"></a>
    <a href="https://github.com/mohitraj8503/JARVIS-Mark-LVII/stargazers"><img src="https://img.shields.io/github/stars/mohitraj8503/JARVIS-Mark-LVII?style=flat&color=f5c518" alt="GitHub stars"></a>
    <a href="https://github.com/mohitraj8503/JARVIS-Mark-LVII/forks"><img src="https://img.shields.io/github/forks/mohitraj8503/JARVIS-Mark-LVII?style=flat" alt="GitHub forks"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-CC%20BY--NC%204.0-blue" alt="License: CC BY-NC 4.0"></a>
    <img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-0078D6" alt="Platforms: Windows, macOS, Linux">
    <img src="https://img.shields.io/badge/python-3.11%2B-3776AB?logo=python&logoColor=white" alt="Python 3.11 or newer">
  </p>

  <p>
    <a href="#quick-start">Quick start</a> ·
    <a href="#what-jarvis-can-do">Features</a> ·
    <a href="#screenshots">Screenshots</a> ·
    <a href="#faq">FAQ</a> ·
    <a href="docs/ARCHITECTURE.md">Architecture</a> ·
    <a href="#contributing">Contributing</a>
  </p>
</div>

---

## What is JARVIS?

**JARVIS — MARK LVII** is a free, open-source **AI voice assistant and desktop automation agent** written in Python. It runs as a normal desktop app with a 3D holographic HUD. You speak, and it answers with a real voice. It can also open apps, type, click, read your screen, search the web, play YouTube videos, draw circuit diagrams, book sample train and flight tickets, and work with your Gmail, Google Drive, Google Calendar, WhatsApp, Notion, Slack, Discord, Spotify, GitHub, Telegram, Outlook and YouTube accounts.

It is a **local-first** assistant: your memory, settings and API keys stay on your computer. It works with **Google Gemini Live**, any **OpenAI-compatible API**, or a **local model through Ollama**, so it can run without a paid AI key.

> Looking for a Jarvis AI assistant for PC, a Python voice assistant, or an open-source alternative to closed desktop AI tools? This project is built for exactly that.

### Why people use it

- **Hands-free computer control** — voice commands for apps, files, windows, mouse and keyboard.
- **Real integrations, not fake switches** — the app shows the true connection state of each account.
- **Cross-platform** — Windows 10/11, macOS (Apple silicon) and Linux (`.deb` and source).
- **Extensible** — drop one Python file into `plugins/` and JARVIS gains a new tool. No registration step.
- **Private by default** — memory and keys are stored on your machine, encrypted with DPAPI on Windows or Fernet on macOS/Linux.

---

## Table of contents

- [Quick start](#quick-start)
- [What JARVIS can do](#what-jarvis-can-do)
- [Screenshots](#screenshots)
- [Connect your accounts](#connect-your-accounts)
- [Plugins](#plugins)
- [Architecture](#architecture)
- [FAQ](#faq)
- [Developer setup](#developer-setup-from-source)
- [Contributing](#contributing)
- [License and credits](#license-and-credits)

---

## Quick start

### 1. Download the app

| System | File | Notes |
|---|---|---|
| **Windows 10/11** | `JARVIS-<version>-Setup.exe` | Per-user install, no admin rights |
| **macOS (Apple silicon)** | `JARVIS-<version>-macOS-arm64.dmg` | Drag to Applications |
| **Linux (Debian/Ubuntu)** | `jarvis_<version>_amd64.deb` | `sudo apt install ./jarvis_<version>_amd64.deb` |

Get the files from the [latest release](https://github.com/mohitraj8503/JARVIS-Mark-LVII/releases/latest). Hashes are in `SHA256SUMS.txt`.

### 2. Start JARVIS

```mermaid
flowchart LR
    A["Download the installer"] --> B["Install"]
    B --> C["Launch JARVIS"]
    C --> D["Add an AI key or pick a local model"]
    D --> E["Talk, automate, connect accounts"]
```

### 3. Add an AI engine

Open **Settings → Engine & Providers** and pick one:

- **Gemini API key** — fastest setup, best voice quality.
- **OpenAI-compatible endpoint** — OpenAI, Groq, OpenRouter, LM Studio and similar.
- **Ollama** — fully offline local model. See [docs/OFFLINE_MODEL.md](docs/OFFLINE_MODEL.md).

No Python knowledge is needed for the installer builds.

---

## What JARVIS can do

| Feature | What it does |
|---|---|
| **3D holographic HUD** | Audio-reactive 3D mesh, custom accent colour, live CPU, RAM, GPU, temperature and disk readouts |
| **Voice conversation** | Real-time speech in and out: Gemini Live, local Whisper speech-to-text, Piper text-to-speech, wake word, push-to-talk |
| **Desktop automation** | Open and close apps, type, click, move windows, use the clipboard, manage files |
| **Screen understanding** | Reads the screen and answers questions about what is open |
| **Web and browser control** | Playwright browser automation, page reading, form filling with your confirmation |
| **In-app YouTube** | Search and play videos inside the HUD, with transcripts |
| **Memory and RAG** | Remembers your name, work and preferences; local document search through retrieval |
| **Tasks and routines** | Long jobs run in the background; scheduled routines such as a morning briefing |
| **Circuit and block diagrams** | Draws electrical schematics and electronics block diagrams, exports SVG, PNG, CSV and a Word guide |
| **Train and flight booking sandbox** | End-to-end booking flows with mock data and an explicit approval step, plus tests |
| **Reliability layer** | Retries, circuit breaker, honest status, no fake “connected” badges |
| **Web dashboard** | Local browser dashboard for status and control |

---

## Screenshots

<p align="center">
  <img src="docs/screenshots/hud.png" alt="JARVIS holographic HUD with 3D avatar and system telemetry" width="92%" />
</p>
<p align="center">
  <img src="docs/screenshots/wizard.png" alt="JARVIS onboarding wizard for the AI API key" width="48%" />
  <img src="docs/screenshots/ready.png" alt="JARVIS is ready screen" width="48%" />
</p>
<p align="center">
  <img src="docs/screenshots/engine.png" alt="AI engine and provider settings" width="48%" />
  <img src="docs/screenshots/integrations.png" alt="Integrations and plugins page" width="48%" />
</p>
<p align="center">
  <img src="docs/screenshots/memory.png" alt="Memory and context settings" width="48%" />
  <img src="docs/screenshots/appearance.png" alt="Appearance and hologram accent settings" width="48%" />
</p>

---

## Connect your accounts

JARVIS speaks to **13 services** through one plugin framework (`core/plugin_framework.py`). Each connection has a real health check, encrypted secret storage and an on-screen confirm banner before anything changes outside your computer.

| Core four | Extended nine |
|---|---|
| Google Drive | Notion |
| Gmail | Slack |
| Google Calendar | Discord |
| WhatsApp Business Cloud | Outlook (Microsoft Graph) |
| | GitHub |
| | Spotify |
| | Telegram |
| | YouTube Data API |
| | Browser connector (Playwright / CDP) |

Setup steps, OAuth details and known limits: [INTEGRATIONS_SETUP.md](INTEGRATIONS_SETUP.md). Voice actions that change data — send, create, post — wait for your on-screen confirmation.

---

## Plugins

A plugin is a single file. Add `plugins/my_tool.py` with a `PLUGIN` dict and a `run()` function, and JARVIS loads it at the next start. It is enabled by default; nothing else to edit.

```python
PLUGIN = {
    "name": "hello_world",
    "description": "Say hello.",
    "parameters": {"type": "OBJECT", "properties": {}},
}

def run(parameters: dict, player=None, session_memory=None) -> str:
    return "Hello, sir."
```

Start from [plugins/_template.py](plugins/_template.py). Rules for plugin authors are in [AGENTS.md](AGENTS.md).

---

## Architecture

```mermaid
flowchart TD
    UI["PyQt6 holographic HUD (ui.py / gui/)"] -->|thread-safe signals| CORE["Voice and agent core (main.py)"]
    CORE --> LLM["AI engine (core/gemini.py, providers/llm_openai.py, Ollama)"]
    CORE --> AUTO["Desktop automation (pyautogui, pywinauto, mss)"]
    CORE --> MEDIA["In-app YouTube player (yt-dlp, QtMultimedia)"]
    CORE --> INT["Integrations and plugins (core/plugin_framework.py)"]
    CORE --> TASK["Task engine and routines (core/tasks/, core/routines/)"]
    INT --> GMAIL["Gmail"]
    INT --> DRIVE["Google Drive"]
    INT --> CAL["Google Calendar"]
    INT --> WA["WhatsApp"]
    INT --> MORE["Notion, Slack, Discord, GitHub, Spotify, Telegram, Outlook, YouTube"]
```

Full design notes: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), [docs/RELIABILITY.md](docs/RELIABILITY.md), [docs/STATUS.md](docs/STATUS.md).

---

## FAQ

**Is JARVIS free?**
Yes. The code is open source under CC BY-NC 4.0. You only pay a provider if you choose a paid AI API. Local models through Ollama cost nothing.

**Does JARVIS work offline?**
Partly. With Ollama and a local speech model, chat and voice work without the internet. Cloud integrations and Gemini Live need a connection.

**Which operating systems are supported?**
Windows 10/11, macOS on Apple silicon, and Linux (Debian/Ubuntu package, plus source install). The code is tested on all three in CI.

**Does JARVIS send my data to a server?**
Your memory, settings and keys stay on your computer. Text goes to the AI provider you configure, and only to the services you connect.

**Can I use my own AI model?**
Yes. Gemini, any OpenAI-compatible endpoint, or Ollama. See [docs/OFFLINE_MODEL.md](docs/OFFLINE_MODEL.md).

**Is it really “just like Iron Man’s JARVIS”?**
It is inspired by it: a voice assistant with a holographic HUD that controls the computer. It is a real app, not a video.

**How do I add a new tool?**
Drop a file in `plugins/`. See [Plugins](#plugins) above.

**Where do I report a bug?**
Open an [issue](https://github.com/mohitraj8503/JARVIS-Mark-LVII/issues). Security reports: [SECURITY.md](SECURITY.md).

---

## Developer setup (from source)

```bash
git clone https://github.com/mohitraj8503/JARVIS-Mark-LVII.git
cd JARVIS-Mark-LVII

python -m venv .venv
# Windows: .venv\Scripts\activate
source .venv/bin/activate

pip install -r requirements.txt
playwright install chromium
cp .env.example .env
python main.py
```

On Linux and macOS you can also run `./run.sh`, which makes the venv and installs the dependencies for you.

Run the tests:

```bash
python -m unittest discover -s tests -v
```

Deep dives: [Flight booking](docs/FLIGHT_BOOKING.md) · [Onboarding](docs/ONBOARDING.md) · [Releasing](docs/RELEASING.md) · [Signing](docs/SIGNING_AND_DISTRIBUTION.md) · [Electrical diagrams](#electrical-diagrams) · [Machine-readable summary](llms.txt)

---

## Electrical diagrams

Say: “Draw a 5 V battery, a 330 ohm resistor and an LED in series.” JARVIS previews the circuit and lists the parts. It saves `circuit_diagram.svg`, `circuit_diagram.png` and `components.csv` under Desktop → `JARVIS_Circuits`. Set `JARVIS_DIAGRAM_DIR` to change the folder. Block diagrams work too: “Draw a temperature sensor feeding an ESP32 over I2C, and the ESP32 driving an OLED over SPI.”

The renderer handles up to 10 components, 16 block links, common two-pin symbols, ports and modules with 2–6 pins. It checks topology and file integrity. It does not simulate electrical behaviour or certify a design. Run the checks with `python -m unittest discover -s tests -p test_electrical_diagram.py -v`.

---

## Contributing

Pull requests are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) and [AGENTS.md](AGENTS.md) first — the agent rules explain the threading model that most new code breaks.

Good first tasks: a new plugin, a docs fix, a translation of this README, or a bug report with a clear reproduction.

```bash
git checkout -b feat/my-feature
# make the change, add a test
python -m unittest discover -s tests -v
```

Contributions of every size count. Thank you to everyone in the [contributor graph](https://github.com/mohitraj8503/JARVIS-Mark-LVII/graphs/contributors).

---

## License and credits

- **License:** [CC BY-NC 4.0](LICENSE) — free to use, change and share for non-commercial work.
- **Started from:** [FatihMakes/Mark-LVII](https://github.com/FatihMakes/Mark-LVII), then heavily extended.
- **Maintainer:** Mohit Raj ([@mohitraj8503](https://github.com/mohitraj8503)).
- **Credits:** [CREDITS.md](CREDITS.md) · **Cite this repo:** [CITATION.cff](CITATION.cff)

<p align="center">
  <strong>If JARVIS helps you, please star the repo.</strong> It helps other people find the project.<br /><br />
  <a href="https://github.com/mohitraj8503/JARVIS-Mark-LVII/stargazers"><img src="https://img.shields.io/badge/⭐-Star%20JARVIS-f5c518?style=for-the-badge" alt="Star JARVIS on GitHub"></a>
</p>
