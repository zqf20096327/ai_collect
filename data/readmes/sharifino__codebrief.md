<div align="center">

<h1>{ CodeBrief }</h1>

<p>
  <strong>Stop burning coding-agent quotas. Feed clean, verified codebase context to any AI chat in 2 seconds.</strong>
</p>

<p>
  A fast Windows desktop instrument that turns messy repositories into surgical, secret-free, token-counted prompts for <strong>ChatGPT</strong>, <strong>Claude</strong>, and <strong>Gemini</strong>.
</p>

<p>
  <img src="https://img.shields.io/github/v/release/sharifino/codebrief?style=flat-square&color=4F8BFF&label=Release" alt="Latest Release" />
  <img src="https://img.shields.io/badge/Windows-10%2F11%20x64-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows" />
  <img src="https://img.shields.io/github/license/sharifino/codebrief?style=flat-square&color=22C55E" alt="License" />
  <img src="https://img.shields.io/badge/100%25%20Local-Zero%20Telemetry-22C55E?style=flat-square" alt="100% Local" />
</p>

<p>
  <a href="#why-codebrief">Why CodeBrief</a> •
  <a href="#how-is-codebrief-different">vs Repomix &amp; Agents</a> •
  <a href="#what-it-does">Features</a> •
  <a href="#platforms--downloads">Downloads</a> •
  <a href="#keyboard-shortcuts">Shortcuts</a>
</p>

<br />

<a href="docs/demo.mp4">
  <img src="docs/demo.webp" alt="CodeBrief Demo" width="900" />
</a>
<p><em>▶️ <strong>Click to open full 1080p MP4</strong> · auto-playing HD preview</em></p>

</div>

---

## Why CodeBrief?

AI coding agents are great — until they silently burn through your monthly request/token limits re-reading half your repo, looping on tool calls, or hitting rate caps right when you need deep architectural help.

Meanwhile, web chats (**ChatGPT**, **Claude.ai**, **Gemini / AI Studio**) already give you **128K to 1M token windows** with predictable pricing or generous free tiers. The only reason developers avoid them is the friction of manually copying files, stripping lockfiles, hiding `.env` secrets, and guessing whether the prompt will fit.

**CodeBrief removes that friction completely.**

---

## How Is CodeBrief Different?

### CodeBrief vs. Repomix &amp; CLI Context Packers
Tools like **Repomix** are great if you already live in a terminal and want a static dump script. **CodeBrief** is built as a visual, interactive desktop instrument for speed and surgical control:

| | Repomix / CLI Tools | **CodeBrief** |
| :--- | :--- | :--- |
| **Workflow** | Open terminal, type flags/globs, inspect output | **2-second Spotlight** (`Ctrl+Alt+X`) or Explorer right-click |
| **Visual Token Weights** | Summary counts in terminal | **Live interactive tree + per-file weight bars** + instant toggle &amp; Undo |
| **Smart Context Selection** | Config file / CLI flags | **4 presets + persisted `Custom` memory**, Dependency Graph &amp; Git Modified focus |
| **Secret Protection** | Fail/skip via Secretlint | **Interactive Security Shield**: Base64 &amp; Unicode decoders, per-finding Redact / Exclude / Ignore, click-to-highlight line |
| **Window Overflow** | Manual split flags | **Interactive Split Brief** (`2×/3×/4×` or `32K/64K` caps) + Priority Budget Planner |
| **Target Model Counts** | Single tokenizer | **Exact `o200k_base` + calibrated live GPT / Gemini / Claude readouts** |

### CodeBrief vs. AI Coding Agents

| | Coding Agents | Web Chat + **CodeBrief** |
| :--- | :--- | :--- |
| **Token burn** | High (hidden tool loops &amp; retries) | **Zero waste** — you see exact tokens before pasting |
| **Context control** | Black box | **Surgical** — presets, dependency graph, Git diff, or file picks |
| **Secret safety** | Easy to accidentally expose `.env` | **Built-in Security Shield** auto-blocks &amp; redacts secrets locally |
| **Large architectures** | Expensive multi-turn exploration | **Full picture in 1 prompt** (or balanced multi-part Split Brief) |

---

## The 3-Second Workflow

1. **Trigger anywhere** — Press `Ctrl + Alt + X` while inside any Windows File Explorer folder (or right-click → *"Extract Context with CodeBrief"*).
2. **Verify at a glance** — CodeBrief strips lockfiles, build caches, binaries, and `.gitignore` rules, counts exact tokens, and scans for leaked secrets automatically.
3. **Copy &amp; Paste** — Hit `Ctrl + Shift + C` (or **Copy &amp; Hide** in Spotlight mode) and paste straight into ChatGPT, Claude, or Gemini.

---

## What It Does

### Surgical Context Selection
- **Smart Presets + Persistent `Custom` Memory**: Switch instantly between `Smart`, `Core Only`, `Config &amp; Docs`, and `Full Project`. The moment you tweak a file manually, CodeBrief remembers your `Custom` selection per repository so you can bounce back and forth without losing your picks.
- **Auto-Detected Project Profiles**: Built-in awareness for **Flutter/Dart**, **Python**, **React/Next.js**, **Node.js**, **Rust**, **Godot**, **Android Native**, and **Generic** repos — skipping lockfiles, generated code (`*.g.dart`, `*.freezed.dart`), and build caches while never falsely skipping source folders like `lib/features/build/`.
- **Nested `.gitignore` &amp; Negation Support**: Honors root and subdirectory `.gitignore` files (including `!` negation rules) plus your own custom glob ignore patterns.

### Exact Token Counting &amp; Budget Planner
- **Real `o200k_base` BPE Tokenizer**: Runs in a persistent background worker isolate for instant, exact token counts — plus calibrated live readouts for **GPT**, **Gemini (~)**, and **Claude (~)**.
- **Smart Context-Window Budgeting**: Cap your brief at `16K`, `32K`, `64K`, `128K`, `200K`, or `1M` tokens. CodeBrief automatically defers lower-priority files (tests, docs) to metadata-only while strictly protecting config files and anything you explicitly selected.
- **Split Brief (Multi-Part Export)**: Need to feed a huge repo into a smaller chat window? Split into `2×`, `3×`, `4×` balanced parts or by token cap (`32K` / `64K`) **without ever cutting a file in half**, with one-click copy per part or batch save.

### Built-In Security Shield (100% Local)
Never paste a production key into a chat window again.
- **Auto-Blocks Sensitive Files**: Automatically excludes `.env*`, `key.properties`, `credentials.json`, `.pem`, `.key`, `.jks`, `id_rsa`, Firebase Admin SDK keys, and more.
- **TruffleHog-Style Secret Scanner**: Detects AWS, OpenAI/Anthropic, Google/Firebase, GitHub, GitLab, Stripe, Slack, Discord, Telegram, Twilio, SendGrid, JWTs, Database URLs, high-entropy assignments, and **single-line or multiline Private Key blocks**.
- **Catches Obfuscated Secrets**: Decodes **Base64** and **Unicode/Hex escapes** to catch hidden tokens and redacts them cleanly with `[REDACTED_BY_CODEBRIEF]`.
- **Per-Finding Control**: Redact, Exclude, or Ignore individual findings (remembered per project) and jump straight to the highlighted line in the built-in code inspector.

### Power-User Focus Tools
- **Dependency Graph Focus**: Right-click any file (or click the crosshair) to pull in or isolate its local import graph — supports **Dart**, **Python**, **JavaScript/TypeScript (JSX/TSX)**, **GDScript**, and **C/C++** (including headers).
- **Git Modified Focus**: One click on `Git (N)` isolates only your uncommitted Git changes — right-click it to automatically include their local dependencies too.
- **Multi-Format Export + Live Preview**: Export in **XML** (recommended for LLMs), **Markdown** (with dynamic code fences), **Plain Text**, or **Tree Only**, with selectable directory tree modes (`Selected Only`, `All`, `Off`).

### Built for Speed on Windows
- **Spotlight Mode**: Press `Ctrl + Alt + X` (Smart) or `Ctrl + Alt + Z` (Full) anywhere in Windows to pop open a compact always-on-top window for your active File Explorer folder (Windows 11 multi-tab aware) — copy and it hides right back to the System Tray.
- **Explorer Right-Click Integration**: Installs cleanly into `HKCU` (no Administrator / UAC prompt required).
- **Studio-Grade Desktop UI**: Command Palette (`Ctrl + K`), Omnibar file search (`Ctrl + F`), Undo selection history (`Ctrl + Z`), syntax-highlighted virtualized source inspector, and drag-and-drop support.

---

## Platforms &amp; Downloads

| Platform | Status | Download |
| :--- | :--- | :--- |
| **Windows 10 / 11 (x64)** | ✅ **Available** | [**Latest Release (Setup `.exe` &amp; Portable `.zip`)**](../../releases/latest) |
| **macOS** | 🚧 **Planned** | Native macOS support is on the roadmap |
| **Linux** | 🚧 **Planned** | Native Linux support is on the roadmap |

### Windows Installer (Recommended)
1. Download the latest **`CodeBrief_Setup_x.x.x.exe`** (or Portable `.zip`) from the [Releases](../../releases/latest) page.
2. Run the installer (no admin rights required — installs to `%LocalAppData%\Programs\CodeBrief`).
3. Optionally enable **Windows Explorer right-click menu** and **Start silently in System Tray**.

> **Windows SmartScreen Notice:** Because CodeBrief is free open-source software without a paid EV code-signing certificate, Windows SmartScreen may show *"Windows protected your PC"* on first launch. Click **More info → Run anyway** (or verify `SHA256SUMS.txt` — every binary is built publicly by GitHub Actions directly from source).

### Build From Source
Requires **Flutter SDK** (Dart `^3.12.2`) and Visual Studio Desktop C++ workload on Windows.

```bash
git clone https://github.com/sharifino/codebrief.git
cd codebrief
flutter pub get
flutter test
flutter build windows --release
```

To package the Windows installer locally, compile `installer/codebrief_setup.iss` using **Inno Setup 6+**.

---

## Keyboard Shortcuts

| Action | Shortcut |
| :--- | :--- |
| Smart Spotlight on active File Explorer folder | `Ctrl + Alt + X` |
| Full Spotlight on active File Explorer folder | `Ctrl + Alt + Z` |
| Copy Brief to Clipboard | `Ctrl + Shift + C` |
| Open Command Palette | `Ctrl + K` |
| Focus Omnibar (quick add / inspect file) | `Ctrl + F` |
| Toggle Repository Drawer | `Ctrl + B` |
| Open Project Folder | `Ctrl + O` |
| Undo Selection Change | `Ctrl + Z` |

---

## Privacy &amp; License

- **100% Local**: No code, filenames, or tokens are ever uploaded anywhere — the app only writes to your clipboard or the file you choose to save.
- **GNU GPLv3**: CodeBrief is free and open-source software licensed under the [GNU General Public License v3.0](LICENSE) — see [CHANGELOG.md](CHANGELOG.md) for release history.

---

<div align="center">
  <sub>Built by <strong>SharifiNo</strong> — for developers who want full control over their AI context.</sub>
</div>
