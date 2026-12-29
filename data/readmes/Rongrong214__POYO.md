<p align="center">
  <img src="docs/assets/poyo-icon.png" width="96" height="96" alt="POYO Icon" />
</p>

<h1 align="center">POYO</h1>

<p align="center">
  <strong>A Minimalist AI Voice, Vision & Desktop Companion for Windows</strong><br/>
  Talk naturally · Read your screen with Smart Scroll-Read · Doodle/box anything to ask · Safe hybrid UIA computer-use · Hands-free read-only Game Companion Mode<br/>
  <em>Zero-GPU laptop friendly · Model-agnostic multi-provider brain · Strict anti-cheat & privacy guardrails</em>
</p>

<p align="center">
  <a href="README_ZH.md"><img src="https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-README-ff8ec0?style=for-the-badge" alt="简体中文" /></a>
  &nbsp;
  <a href="README.md"><img src="https://img.shields.io/badge/English-Current-7c6cf6?style=for-the-badge" alt="English" /></a>
  &nbsp;
  <a href="https://rongrong214.github.io/POYO/?lang=en"><img src="https://img.shields.io/badge/Live_Website_%26_Orb_Studio-Try_Online-38c99d?style=for-the-badge" alt="Live Website" /></a>
  &nbsp;
  <a href="https://github.com/Rongrong214/POYO/releases/latest"><img src="https://img.shields.io/badge/Windows_Portable-v1.0.1-18181b?style=for-the-badge" alt="Download Portable Zip" /></a>
</p>

<p align="center">
  🌐 <strong>Language</strong>: <a href="README_ZH.md"><strong>简体中文</strong></a> &nbsp;|&nbsp; <strong>English</strong> &nbsp;|&nbsp; <a href="https://rongrong214.github.io/POYO/?lang=en"><strong>Live Website &amp; Interactive Orb Studio</strong></a>
</p>

<p align="center">
  <img src="docs/assets/poyo-hero-demo.gif" alt="POYO v1.0 Live Demo" width="840" />
</p>

---

## Visual Showcase

<p align="center">
  <img src="docs/assets/poyo-6skins.jpg" alt="POYO 6 Original Desktop Skins" width="100%" />
</p>

<p align="center">
  <img src="docs/assets/poyo-studio.jpg" alt="POYO Live Appearance Studio" width="92%" />
</p>

---

## Six Flagship Highlights (v1.0.1)

### 1. Single-Orb Floating Companion · 6 Original Themes · 5×5 Kinetic Shapes
- Rests cleanly as a minimalist floating orb on your desktop and renders replies in a **razor-sharp ClearType scrollable translucent bubble** (live 11px–17px font slider). Click to expand the Dynamic Island toolbar, right-click for quick actions, and drag anywhere with auto-saved positioning.
- **6 original themes** (`Mint Island`, `Retro Pixel`, `Loose-Leaf Journal`, `Crystal Gacha`, `Aurora Glass`, `Pop Patchwork`) × **5 cute shapes** (`Cat Paw`, `Orb`, `Cloud`, `Star`, `Heart`) × **5 matte/velvet finishes** (`Porcelain`, `Obsidian`, `Cream Glow`, `Starlight`, `Pop Ink`). Custom accent colors sync across the orb, bubble actions, and doodle pen.
- **Zero Standby Cost**: Never screenshots or calls any API while idle.

### 2. Fast Screen Vision · Smart Scroll-Read Context · Floating Pill Doodle Bar
- Press `F9` to speak and `F10` to finish with streaming replies, multi-turn short-term context, and customizable personas.
- **On-Demand Smart Scroll-Read**: Ask *"scroll up and read the earlier chat"* in long threads — POYO visually targets the chat pane, scrolls up to 3 screens, **filters out unrelated older topics by topic boundary**, answers cleanly, and scrolls back to your exact original position.
- **Apple-Style Pill Doodle Overlay**: Press `Ctrl+Shift+D` for a 6-color transparent overlay with **Undo (`Ctrl+Z`), `Tab` click-through mode, right-click clear, `Esc` exit**, and **`Shift + Drag` crisp rectangle selection** to ask about any region on screen.
- **Drag-and-Drop File Q&A**: Drop images, PDFs, `.docx`, `.xlsx`, or code/text files right onto the orb for instant summaries.

### 3. Safe Hybrid UIA Computer Use · 0.18s Formatted Docx Export · Instant Local Rules
- **Layer-1 Native Windows UIA Control Tree + Vision Hybrid**: Lazily queries visible native UI controls (Per-Monitor V2 DPI-aware across 100%–200% scaling) alongside screenshots and chat context; bubbles include **1-click Paste-to-Input, Native Win32 Copy, and New Topic**.
- **0.18s Document & Official-Format (GB/T 9704) `.docx` Generation**: Dictate articles, web-researched briefs, or official documents and open them immediately in WPS / Word.
- **Millisecond Local Fast-Open & Custom Voice Macros**: Launch common sites, installed apps, or multi-app workspace macros locally without waiting for an LLM round-trip.
- **Hard Safety Guardrails**: **25ms global `Esc` emergency stop** + red **Stop Now** button, single-flight execution lock, high-risk action confirmation prompts, **instant zero-action stop on any CAPTCHA/slider challenge**, and **WeChat PC read-only protection** (zero automated clicking/sending inside WeChat).

### 4. Hands-Free Read-Only Game Companion (`Bobo / POYO`) & Zero-Idle Watch Mode
- **Auto Game-Quiet**: Automatically suspends global hotkeys during fullscreen games to prevent accidental triggers.
- **Hands-Free Safe Game Companion + Pure-CPU Local Avatar Roster**: Bypass elevated fullscreen game hotkey blocking using lightweight local microphone VAD with adaptive pause detection and optional wake-word guard (`啵啵 / POYO`). Paired with the built-in [`skills/game-avatar-roster`](skills/game-avatar-roster/SKILL.md) pure-CPU masked template matcher, teach POYO your team avatars once locally (zero GPU, zero copyrighted game art in repo) so it recognizes brand-new characters with precision before answering. **Strictly 100% read-only screen vision & voice chat — zero keyboard/mouse injection, never auto-farms, anti-cheat safe**, releasing the mic immediately when turned off.
- **Zero-Idle-Cost Watch Mode (Dual-Layer Cooldown + Highlight Jump-In)**: Opt-in video/cutscene companion that compares local frame deltas and stays zero-cost when static; ships with 3 throttle presets (`Eco Chill 60s/20s`, default `Balanced 30s/10s jump-in`, `Chatty Hype 15s/6s jump-in`), auto-stretches cooldown on consecutive `SKIP`s, and shrinks into a compact danmaku bubble during games/watch mode.

### 5. Selection Magic (`Ctrl+Shift+Q`) · Personal Memory Cards · Recurring Reminders
- Highlight text in any app and press `Ctrl+Shift+Q` (or use the orb right-click menu) for 1-click **Explain / Translate / Polish / Save to Memory**.
- Manage personal facts via voice or Settings, and schedule single or **recurring reminders with overnight quiet hours** (e.g., hourly hydration reminders muted 23:00–08:00).

### 6. Zero-GPU Laptop Ready · Instant Chinese/English i18n · Multi-Provider Brain
- **Built-in Chinese / English Bilingual UI (Extensible `locales/*.json`)**: Auto-detects your Windows locale on first launch (English Windows opens natively in English!) with instant 1-click **`EN / 中文`** switching from Settings, orb context menu, or system tray — syncing UI, doodle bar, tray menu, AI reply language, and natural English neural voices (`en-US-AvaNeural` / `en-US-AndrewNeural`). Community translations are welcome via PRs in `ui_electron/renderer/locales/`!
- **Lightweight CPU-Only Python Stack**: Only **3 lightweight packages** (`sounddevice`, `Pillow`, `edge-tts`) — no PyTorch or CUDA required; runs smoothly on thin-and-light integrated-graphics laptops via **`Start_POYO.bat`**.
- **Hot-Swappable Providers**: Switch between Google Gemini (`gemini-2.5-flash` / `gemini-2.5-pro`), DeepSeek, OpenAI-compatible APIs, and local Ollama (with built-in GPU/RAM hardware recommendations), plus Fast / Auto / Deep modes and daily token tracking.
- **Muted by Default**: Click the speaker icon anytime for free Microsoft Neural TTS (`edge-tts`) with silent windowless offline SAPI5 fallback.

---

## 3-Step Quick Start (No Dedicated GPU Needed)

### Option 1: Windows Portable Zip (Recommended · No Node.js Required)

> Requirements: Windows 10 / 11, Python 3.10+ (no dedicated GPU or Node.js required).

1. Download **`POYO-v1.0.1-Windows-Portable.zip`** from [**GitHub Releases**](https://github.com/Rongrong214/POYO/releases/latest) and extract it to any local folder.
2. Double-click **`POYO.exe`** (the circular cat-paw launcher in the root folder — or `Start_POYO.bat` if you prefer console output) to auto-initialize local configs and install 3 lightweight CPU Python packages on first run.
3. Right-click the floating orb → **Open Settings** → pick your AI engine and enter your API key once (or choose free offline **Local Ollama**).

### Option 2: Run from Source (Developers)

> Requirements: Windows 10 / 11, Python 3.10+, Node.js 18+.

Double-click **`Start_POYO.bat`** in the repository root, or run manually:

```powershell
# Step 1: Prepare personal configs (gitignored by default)
Copy-Item config.example.json config.json
Copy-Item memory.example.txt memory.txt

# Step 2: Set up lightweight CPU venv and Electron shell
.\setup_venv.ps1
cd ui_electron
npm install

# Step 3: Launch POYO
npm start
```

Right-click the floating orb → **Open Settings** → choose your AI provider (**Gemini All-in-One** / **OpenAI / More** / **DeepSeek Text** / **Local Ollama**) and add your own API key.

> **Choosing an engine (important)**: For the full POYO experience — screen explanations, doodle & box-select questions, game companion and computer control — pick a vision / multimodal provider: **Gemini All-in-One** (recommended; includes an official free tier), or use **OpenAI / More** with the official GPT API or multimodal services such as Qwen VL, GLM-4V and Doubao Vision. **DeepSeek Text** is currently text-only: fast, inexpensive direct access, great for typed Q&A and writing (screen viewing not supported yet). **Local Ollama** runs fully offline for free and uses no online API quota.

> **Zero-Leak Security**: API keys are stored strictly in your local Windows user environment variables (`HKCU\Environment`) and are **never written to repository configs or log files**.

---

## `skills/` Plugin Specification & Community Contributions

POYO defines a **model-agnostic `skills/` architecture** so community workflows work regardless of which LLM backend you choose:

```text
skills/
├── README.md                 # Full skill pack schema, examples & safety red lines
├── loader.py                 # Skill discovery & lazy handler loader
├── official-doc-gbt9704/     # Demo 1 (local_rule): 0.18s GB/T 9704 official .docx export
├── long-thread-summary/      # Demo 2 (playbook): On-demand Smart Scroll-Read context
├── game-avatar-roster/       # Demo 3 (hybrid): Pure-CPU local game avatar roster matcher
└── <skill-id>/               # Your community skill pack
    ├── skill.json            # Triggers, mode (local_rule / playbook / hybrid), risk_level
    ├── SKILL.md              # Human & AI instructions + sample prompts
    └── handler.py            # Optional lightweight local CPU handler
```

👉 See [**`skills/README.md`**](skills/README.md) for the complete JSON schema, examples, and contributor safety red lines.

---

## Roadmap (`v1.0.1` → `v1.1` → `v1.5` → `v2.0`)

- **✅ v1.0.1 (Current Release) — Layer-1 Solid Foundation, Native `POYO.exe` & Zero-GPU Polish**
  - DPI-aware Windows native UIA control tree + millisecond local direct engines (fast-open, macros, 0.18s formatted `.docx`) + Smart Scroll-Read + hands-free zero-injection Game Companion Mode + 6 original skins & 5×5 orb studio.
  - Strict safety gates (CAPTCHA instant-stop, WeChat PC read-only shield, zero game injection, multi-provider capability guards, zero-leak verification) + root native `POYO.exe` launcher with embedded circular cat-paw icon and a 3-package CPU-only footprint.
- **🚧 v1.1 (Next Up) — Decoupled LLM / ASR / TTS & Lightweight Local Tuning**
  - Split **LLM (chat / vision)**, **ASR (speech-to-text)**, and **TTS (speech output)** into independent configurable APIs so domestic text/vision models (e.g., DeepSeek, Qwen VL, Doubao) can pair seamlessly with standalone ASR + free neural TTS.
  - Explore token-saving lightweight local vision/chat presets tailored for mainstream 8GB-VRAM and integrated-graphics Windows laptops.
- **🧩 v1.5 — Model-Agnostic `skills/` Trajectory Playbooks**
  - Dynamic `skills/` loader and in-app visual skill manager.
  - Reusable multi-step workflow playbooks that transfer across Gemini, DeepSeek, OpenAI-compatible APIs, and local Ollama.
- **🔭 v2.0 — Pluggable Lightweight Local Vision Grounding ("Small Brain")**
  - Optional lightweight local GUI grounding module so **cost-effective text-only models (such as DeepSeek)** can gain high-precision visual UI targeting while keeping the default zero-GPU laptop path fast and accessible.

If you enjoy a lightweight, polished, safety-first Windows AI companion, give POYO a **Star ⭐** or open an Issue/PR!

---

## Project Structure

```text
POYO/
├── app/                      # Core Python backend (3 lightweight CPU dependencies)
│   ├── brain/                # Provider adapters (Gemini / DeepSeek / OpenAI-compat / Ollama)
│   ├── audio_io.py           # Recording, streaming edge-tts & silent COM SAPI5 fallback
│   ├── clipboard_writer.py   # Native Win32 clipboard & foreground-verified paste
│   ├── computer_use.py       # Hybrid vision + UIA actions & instant local openers
│   ├── docx_writer.py        # 0.18s standard & GB/T 9704 official .docx generator
│   ├── file_ingest.py        # Drag-and-drop file parser (image/PDF/DOCX/XLSX/text)
│   ├── game_guard.py         # Fullscreen game detection & auto-quiet guard
│   ├── game_vad.py           # Hands-free local mic VAD for Game Companion Mode
│   ├── reminders.py          # Single/recurring reminders & quiet-hours scheduler
│   ├── screen.py             # Read-only screen capture
│   ├── sys_probe.py          # Local GPU/RAM hardware detector for Ollama
│   ├── uia_tree.py           # Windows UI Automation tree worker manager
│   ├── uia_worker.ps1        # Per-Monitor V2 DPI-aware windowless UIA collector
│   ├── usage_store.py        # Local token usage & safe environment key manager
│   └── watch_mode.py         # Frame-diff zero-idle watch mode
├── skills/                   # Model-agnostic skill pack directory & specification
├── ui_electron/              # Frameless transparent Electron shell & Settings UI
│   ├── main.js               # Main process (tray, global shortcuts, windowing, proxy)
│   ├── preload.js            # Context-isolated IPC bridge
│   └── renderer/             # Floating orb, Settings center & extensible locales/ (zh-CN, en)
├── ui_web/                   # Local HTTP+SSE backend & transparent screen doodle overlay
│   ├── host_comp.py          # Main coordinator, Smart Scroll-Read & safety gates
│   └── doodle.py             # 6-color undoable passthrough doodle + Shift-box overlay
├── docs/assets/              # README showcase screenshots & icon
├── Start_POYO.bat            # One-click Windows launcher
├── setup_venv.ps1            # Lightweight CPU venv initializer
├── config.example.json       # Example config (personal config.json is gitignored)
├── memory.example.txt        # Example memory card (personal memory.txt is gitignored)
└── LICENSE                   # MIT License
```

---

## Contributing & License

Contributions are warmly welcome — from new language packs (`locales/`) and community `skills/` packs to bug fixes! See [CONTRIBUTING.md](CONTRIBUTING.md).

- Personal `config.json`, `memory.txt`, `reminders.json`, `logs/`, backups, and build artifacts are excluded via `.gitignore`.
- Zero game key/mouse injection; WeChat PC read-only protection; instant stop on CAPTCHA; `Esc` emergency stop at any time.
- Released under the [MIT License](LICENSE).
