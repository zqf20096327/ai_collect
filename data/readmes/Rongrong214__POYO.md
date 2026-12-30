<p align="center">
  <img src="docs/assets/poyo-icon.png" width="96" height="96" alt="POYO Icon" />
</p>

<h1 align="center">POYO</h1>

<p align="center">
  <strong>A Minimalist AI Voice, Vision &amp; Desktop Companion for Windows</strong><br/>
  6-Skin Soul Cartridge Organ Console · 1-Key Domestic &amp; Global LLMs · Topic Memory &amp; Pure Work Mode · Watch Journal &amp; Weekly Postcards · Privacy Mosaic Firewall &amp; Dual-Mode Safe Control<br/>
  <em>Zero-GPU laptop friendly · BYO Cloud Drive zero-leak sync · Strict anti-cheat &amp; privacy guardrails</em>
</p>

<p align="center">
  <a href="README_ZH.md"><img src="https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-README-ff8ec0?style=for-the-badge" alt="简体中文" /></a>
  &nbsp;
  <a href="README.md"><img src="https://img.shields.io/badge/English-Current-7c6cf6?style=for-the-badge" alt="English" /></a>
  &nbsp;
  <a href="https://rongrong214.github.io/POYO/?lang=en"><img src="https://img.shields.io/badge/Live_Website_%26_Orb_Studio-Try_Online-38c99d?style=for-the-badge" alt="Live Website" /></a>
  &nbsp;
  <a href="https://github.com/Rongrong214/POYO/releases/latest"><img src="https://img.shields.io/badge/Windows_Portable-v1.1.1-18181b?style=for-the-badge" alt="Download Portable Zip" /></a>
</p>

<p align="center">
  🌐 <strong>Language</strong>: <a href="README_ZH.md"><strong>简体中文</strong></a> &nbsp;|&nbsp; <strong>English</strong> &nbsp;|&nbsp; <a href="https://rongrong214.github.io/POYO/?lang=en"><strong>Live Website &amp; Interactive Orb Studio</strong></a>
</p>

<p align="center">
  <img src="docs/assets/poyo-hero-demo.gif" alt="POYO Live Demo" width="840" />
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

## Six Flagship Highlights (v1.1.0)

### 1. 6-Skin Native "Soul Cartridge · Organ Assembly Console" &amp; 1-Key Multi-Provider Brain
- **Modular Organ Assembly Console**: Independently configure **Brain (chat/writing)**, **Eyes (screen vision)**, **Ears (voice ASR)**, and **Mouth (TTS output)** in a native settings console styled across all **6 original skins** (`Mint Island`, `Retro Pixel`, `Loose-Leaf Journal`, `Crystal Gacha`, `Aurora Glass`, `Pop Patchwork`) × **5 cute orb shapes** × **5 matte/velvet finishes**.
- **1-Key Domestic &amp; Global LLM Support + Smart Clipboard Key Detection**:
  - **SiliconFlow (1-Key All-in-One for CN)**: One API key unlocks DeepSeek writing + Qwen VL screen vision + free SenseVoice ASR hearing.
  - **Domestic Vision Providers**: **Alibaba Cloud Bailian (Qwen VL)**, **Zhipu GLM-4V** (includes a free tier), **Doubao Vision (Volcengine Ark)**, and **Kimi Vision**.
  - **DeepSeek Official**: Fast, affordable direct access for text Q&amp;A &amp; writing (text-only; screen vision not supported).
  - **Google Gemini**: Full all-in-one multimodal experience with an official free tier *(note: subject to official rate and daily quota limits)*.
  - **Local Ollama**: 100% free offline inference with built-in GPU/RAM hardware detection and model recommendations.
  - Copy any supported API key to your clipboard and POYO auto-detects the provider for instant setup.
- **Zero Standby Cost**: Never screenshots or calls any API while idle.

### 2. Topic-Partitioned Long-Term Memory (`memory/*.md`) · Privacy Collapse · Pure Work Mode (Role/SOP Cards)
- **On-Demand Topic Memory (`memory/*.md`)**: Organize personal facts into `Global`, `Work`, `Game`, `Daily`, or custom topic markdown files — only relevant topics are mounted per turn to save tokens.
- **Privacy Collapse by Default**: Memory entries stay collapsed by default in Settings to protect against shoulder-surfing, expanding cleanly on click or search.
- **1-Click `💼 Pure Work Mode (No Memory)` + Role/SOP Cards**: Toggle from Settings or the orb right-click menu to immediately open **3 built-in + custom Work Role / SOP Prompt Cards**. Enforces strict **read isolation &amp; write lock** so personal memories never leak into work output and work tasks never pollute your personal memory.

### 3. 2-Hour Watch Journal (`journals/`) · Non-Overwriting Archive · Weekly Companion Postcard
- **2-Hour Watch Journal (`journals/`)**: While watching videos, streams, or cutscenes in zero-idle-cost Watch Mode (dual-layer cooldown + highlight jump-in), POYO captures highlights into an illustrated journal. Exiting Watch Mode **automatically archives with a timestamp** so earlier sessions are never overwritten.
- **Custom Save Folder &amp; Multi-Format Export**: Configure a fixed local archive directory, export **6-skin long PNG posters** or **3:4 multi-card slide sets (RedNote / Xiaohongshu ready)**, and save any favorite moment to long-term memory in 1 click.
- **2× Anti-Aliased Weekly Companion Postcard**: Generates crisp high-DPI weekly summary postcards with **empty-week safeguard** and optional **weekly scheduled auto-delivery**.

### 4. BYO Cloud Drive Zero-Leak Sync
- Sync your local memories, journals, and non-secret preferences seamlessly across PCs via your own **OneDrive / Jianguoyun (坚果云) / Baidu Sync Disk** local synced folders or **WebDAV** with lossless bidirectional merging.
- **Strict Zero-Leak Boundary**: **API keys are never synced** — they stay strictly inside your local Windows user environment variables (`HKCU\Environment`).

### 5. Privacy Mosaic Firewall · Dual-Mode Desktop Control Engine · Millisecond Hot-Switch
- **10ms Pure-CPU Privacy Mosaic Firewall**: Locally masks WeChat contact sidebars and in-game UIDs in ~10ms on CPU before any screenshot is sent to a vision model.
- **Dual-Mode Desktop Control Engine**: Switch between **Turbo Hybrid** (Windows native UIA tree + vision) and **Pure Vision Simulation (Zero UIA, Zero Direct Hooks)**. **WeChat / WeCom / QQ / DingTalk / Games permanently default to zero-UIA silent protection** — strictly zero automated clicks/sending in WeChat and strictly zero input injection in games.
- **Natural Micro-Arc Cursor &amp; Millisecond Hot-Switch**: Smooth eased micro-arc mouse motion; already-open apps like WPS and Edge hot-switch to foreground in milliseconds with async startup pre-warming.
- **0.18s Formatted `.docx` &amp; Hard Safety Guardrails**: Instant standard &amp; GB/T 9704 official-format `.docx` generation, **25ms global `Esc` emergency brake** + red **Stop Now** button, single-flight lock, high-risk confirmation prompts, and **instant zero-action stop on any CAPTCHA/slider**.

### 6. 6-Color Doodle-as-Command · Smart 4-Way Bubble Avoidance · 0-Token Pomodoro · 26 Fresh-PC Hardening Fixes
- **6-Color Doodle-as-Command (`Ctrl+Shift+D`)**: Transparent overlay with 6-color Morandi palette, gesture-to-command visual markup, Undo (`Ctrl+Z`), `Tab` click-through mode, right-click clear, `Esc` exit, and **`Shift + Drag` crisp box select** — plus on-demand **Smart Scroll-Read** (reads up to 3 screens of chat history, filters by topic boundary, and scrolls back) and drag-and-drop file Q&amp;A (images, PDF, `.docx`, `.xlsx`, code).
- **Smart 4-Way Bubble Avoidance**: Automatically places the ClearType translucent reply bubble (11px–17px font slider, 1-click Paste-to-Input / Copy / New Topic) away from screen edges and the floating orb so it never clips off-screen.
- **0-Token Focus Pomodoro &amp; Daily Tools**: Built-in zero-token Pomodoro timer, Selection Magic (`Ctrl+Shift+Q` for Explain / Translate / Polish / Save to Memory), recurring reminders with overnight quiet hours, and hands-free read-only Game Companion Mode (`Bobo / POYO`) with pure-CPU local avatar roster matching.
- **26 Fresh-PC Deep Hardening Fixes**: Full Per-Monitor V2 DPI awareness across multi-monitor/high-DPI displays, Clash / v2rayN system proxy compatibility, OneDrive-redirected Desktop compatibility, pure-stdlib zero-dependency bootstrap guidance, full Chinese path &amp; UTF-8 compatibility, instant ZH/EN bilingual hot-switch (`locales/*.json`), and a **3-package CPU-only Python stack** (`sounddevice`, `Pillow`, `edge-tts` — no PyTorch or CUDA).

---

## 3-Step Quick Start (No Dedicated GPU Needed)

### Option 1: Windows Portable Zip (Recommended · No Node.js Required)

> Requirements: Windows 10 / 11, Python 3.10+ (no dedicated GPU or Node.js required).

1. Download **`POYO-v1.1.1-Windows-Portable.zip`** from [**GitHub Releases**](https://github.com/Rongrong214/POYO/releases/latest) and extract it to any local folder.
2. Double-click **`POYO.exe`** (the circular cat-paw launcher in the root folder — or `Start_POYO.bat` if you prefer console output) to auto-initialize local configs and install 3 lightweight CPU Python packages on first run.
3. Right-click the floating orb → **Open Settings** → open the **Soul Cartridge · Organ Assembly Console**, pick your AI provider (or copy your API key for **Smart Clipboard Key Detection**), or choose free offline **Local Ollama**.

### Option 2: Run from Source (Developers)

> Requirements: Windows 10 / 11, Python 3.10+, Node.js 18+.

Double-click **`Start_POYO.bat`** in the repository root, or run manually:

```powershell
# Step 1: Prepare personal configs (gitignored by default)
Copy-Item config.example.json config.json

# Step 2: Set up lightweight CPU venv and Electron shell
.\setup_venv.ps1
cd ui_electron
npm install

# Step 3: Launch POYO
npm start
```

> **Choosing an engine (honest guide)**:
> - **SiliconFlow (1-Key CN All-in-One)**: Single key covers DeepSeek writing + Qwen VL vision + free SenseVoice ASR hearing.
> - **Alibaba Bailian (Qwen VL) / Zhipu GLM-4V (free tier) / Doubao Vision (Volcengine Ark) / Kimi Vision**: Great domestic multimodal vision providers; mix and match freely in the Organ Assembly Console.
> - **Google Gemini**: Full multimodal all-in-one with an official free tier *(note: free tier has rate and daily quota limits)*.
> - **DeepSeek Official**: Fast, affordable direct access for typed Q&amp;A &amp; writing *(text-only; screen viewing not supported)*.
> - **Local Ollama**: 100% free offline inference with zero online API usage.

> **Zero-Leak Security**: API keys are stored strictly in your local Windows user environment variables (`HKCU\Environment`) and are **never written to repository configs, log files, or BYO Cloud Sync folders**.

---

## `skills/` Plugin Specification &amp; Community Contributions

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

## Roadmap (`v1.0.1` → `v1.1.0` → `v1.5` → `v2.0`)

- **✅ v1.0.1 — Layer-1 Solid Foundation, Native `POYO.exe` &amp; Zero-GPU Polish**
  - DPI-aware Windows native UIA control tree + millisecond local openers + 0.18s GB/T 9704 `.docx` + Smart Scroll-Read + hands-free zero-injection Game Companion Mode + 6 original skins &amp; 5×5 orb studio.
- **✅ v1.1.0 (Current Release) — Soul Cartridge Organ Console, Domestic 1-Key LLMs, Topic Memory, Watch Journals &amp; Hardening**
  - Decoupled **Brain / Eyes / Ears / Mouth** across all 6 skins with 1-key **SiliconFlow** (DeepSeek + Qwen VL + free SenseVoice), **Bailian Qwen VL**, **Zhipu GLM-4V**, **Doubao Vision**, **Kimi Vision**, **DeepSeek**, **Gemini**, **Ollama**, and smart clipboard key detection.
  - **Topic-partitioned `memory/*.md`** with privacy collapse + **Pure Work Mode** (3 built-in + custom Role/SOP cards, strict read isolation &amp; write lock).
  - **2-Hour Watch Journal (`journals/`)** with non-overwriting timestamp archives, 6-skin PNG / 3:4 slide export &amp; **2× AA Weekly Companion Postcards**; **BYO Cloud Drive Zero-Leak Sync** (OneDrive / Jianguoyun / Baidu / WebDAV).
  - **10ms Privacy Mosaic Firewall**, **Dual-Mode Desktop Control Engine** (Turbo Hybrid ⇄ Pure Vision Simulation, permanent zero-UIA guard for IM/Games), micro-arc cursor, ms hot-switch, 6-color doodle-as-command, 4-way bubble avoidance, 0-Token Pomodoro &amp; **26 fresh-PC hardening fixes**.
- **🧩 v1.5 — Model-Agnostic `skills/` Trajectory Playbooks**
  - Dynamic `skills/` loader and in-app visual skill manager.
  - Reusable multi-step workflow playbooks that transfer cleanly across all supported LLM providers.
- **🔭 v2.0 — Pluggable Lightweight Local Vision Grounding ("Small Brain")**
  - Optional lightweight local GUI grounding module so cost-effective text-only models gain high-precision visual UI targeting while keeping the default zero-GPU laptop path fast and accessible.

If you enjoy a lightweight, polished, safety-first Windows AI companion, give POYO a **Star ⭐** or open an Issue/PR!

---

## Project Structure

```text
POYO/
├── app/                      # Core Python backend (3 lightweight CPU dependencies)
│   ├── brain/                # Decoupled LLM/Vision/ASR/TTS & multi-provider adapters
│   ├── audio_io.py           # Recording, streaming edge-tts & silent COM SAPI5 fallback
│   ├── clipboard_writer.py   # Native Win32 clipboard & foreground-verified paste
│   ├── computer_use.py       # Dual-mode vision/UIA actions, micro-arc mouse & ms hot-switch
│   ├── docx_writer.py        # 0.18s standard & GB/T 9704 official .docx generator
│   ├── file_ingest.py        # Drag-and-drop file parser (image/PDF/DOCX/XLSX/text)
│   ├── game_guard.py         # Fullscreen game detection & auto-quiet guard
│   ├── game_vad.py           # Hands-free local mic VAD for Game Companion Mode
│   ├── reminders.py          # Single/recurring reminders & quiet-hours scheduler
│   ├── screen.py             # Read-only screen capture & 10ms CPU privacy mosaic firewall
│   ├── sys_probe.py          # Local GPU/RAM hardware detector for Ollama
│   ├── uia_tree.py           # Windows UI Automation tree worker manager
│   ├── uia_worker.ps1        # Per-Monitor V2 DPI-aware windowless UIA collector
│   ├── usage_store.py        # Local token usage & safe environment key manager
│   └── watch_mode.py         # Frame-diff zero-idle watch mode & journal archiver
├── skills/                   # Model-agnostic skill pack directory & specification
├── ui_electron/              # Frameless transparent Electron shell & 6-skin Settings UI
│   ├── main.js               # Main process (tray, global shortcuts, windowing, proxy)
│   ├── preload.js            # Context-isolated IPC bridge
│   └── renderer/             # Floating orb, 6-skin Organ Console & locales/ (zh-CN, en)
├── ui_web/                   # Local HTTP+SSE backend & transparent screen doodle overlay
│   ├── host_comp.py          # Main coordinator, Smart Scroll-Read & safety gates
│   └── doodle.py             # 6-color doodle-as-command + Shift-box overlay
├── docs/                     # GitHub Pages website & showcase assets
├── Start_POYO.bat            # One-click Windows launcher
├── setup_venv.ps1            # Lightweight CPU venv initializer
├── config.example.json       # Example config (personal config.json is gitignored)
└── LICENSE                   # MIT License
```

---

## Contributing &amp; License

Contributions are warmly welcome — from new language packs (`locales/`) and community `skills/` packs to bug fixes! See [CONTRIBUTING.md](CONTRIBUTING.md).

- Personal `config.json`, `memory/`, `journals/`, `reminders.json`, `logs/`, backups, and build artifacts are excluded via `.gitignore`.
- API keys stay strictly in local Windows user environment variables and are never synced by BYO Cloud Sync.
- 10ms Privacy Mosaic Firewall; permanent zero-UIA silent protection for WeChat/WeCom/QQ/DingTalk/Games; zero game key/mouse injection; instant stop on CAPTCHA; `Esc` emergency stop at any time.
- Released under the [MIT License](LICENSE).
