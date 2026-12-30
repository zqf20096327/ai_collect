<div align="center">

# o b s i d i a n S h e

<p>
  <img src="docs/screenshots/workspace-overview.jpg" alt="obsidianShe workspace with Solarized Osaka Vivid theme, Vim gutter, and Nexus AI sidebar" width="100%">
</p>

**Neovim-style Obsidian · Local AI that evolves with your notes · AES-256-GCM `Vault/` lock · Solarized Osaka Vivid**

<p>
  <a href="https://github.com/Lumacodes/obsidianShe/stargazers"><img src="https://img.shields.io/github/stars/Lumacodes/obsidianShe?style=for-the-badge&color=34c5b9&labelColor=001419" alt="GitHub Stars"></a>
  <img src="https://img.shields.io/badge/Vault_Lock-AES--256--GCM-fb724a?style=for-the-badge&labelColor=001419" alt="AES-256-GCM Encryption">
  <img src="https://img.shields.io/badge/Local_AI-Ollama_%7C_OpenRouter_%7C_MCP-5aaefa?style=for-the-badge&labelColor=001419" alt="Local and Cloud AI">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-dba500?style=for-the-badge&labelColor=001419" alt="MIT License"></a>
</p>

[The Story](#the-story) · [Install](#install) · [Evolving Personality](#evolving-personality-for-local-llms) · [Vault Lock](#password-protected-vault) · [AI Setup](#ai-setup) · [Cmd + Drag](#cmd--drag-text-like-images) · [Keymaps](#keymaps) · [FAQ](#faq)

</div>

---

## The Story

I wanted Obsidian to feel like my terminal setup (`solarized-osaka.nvim`, Ghostty, tmux) instead of a sluggish Electron app.

Normal AI plugins had two problems: either they shipped my entire vault to a cloud API, or—when I switched to a fast offline model in Ollama—the model had amnesia and sounded like a generic chatbot. At the same time, dragging text out of Obsidian into a browser or chat box felt broken on macOS, and keeping truly private notes inside the same vault meant risking accidental leaks to git or AI indexing.

So **obsidianShe** solves all three inside `.obsidian/` with zero external dependencies:

1. **Evolving `.md` personality for local LLMs** — Nexus reads your non-protected Markdown notes over time, extracts recurring patterns and decisions (`Layer A` + `Layer B`), writes an inspectable `Nexus Evolving Profile.md`, and injects that calibrated context into **Ollama**, **LM Studio**, **OpenRouter**, or **Antigravity CLI**.
2. **AES-256-GCM `Vault/` lock** — passcode-protects sensitive folders, encrypts files at rest (`NEXUS_ENC_V1`), obfuscates filenames/subfolders on disk, auto-locks on idle or close, and blocks AI/BM25 indexing completely.
3. **Terminal-parity UI** — `Solarized Osaka Vivid` (`#001419` canvas, `#002c38` cursorline, `#063540` 1px borders), Neovim gutter & `MatchParen` snippets, hover-only tab chrome, a pure-Markdown two-pane `Home.md` dashboard, and Vim + tmux split/pane keymaps.
4. **Cmd + Drag text anywhere** — hold `Cmd` on any selected text (Live Preview, Source, Vim, or Reading View) and drag it like an image straight into the Nexus chat window, another pane, Safari, Terminal, or any external app without touching your clipboard.

---

## Install

### Option 1 — Full Starter Vault

```bash
git clone https://github.com/Lumacodes/obsidianShe.git
```

1. Open **Obsidian** → **Open folder as vault** → select `obsidianShe`.
2. Click **Turn on and reload** when prompted to trust community plugins (`Shewiser Nexus` and `BroCode Python Arena`).
3. Open [`Home.md`](Home.md) and press `Cmd Shift M` (Reading view) to render the two-pane dashboard.

### Option 2 — Cherry-Pick Into an Existing Vault

Copy only what you want into `<your-vault>/.obsidian/`:

| Component | Path |
| --- | --- |
| **Theme** | `.obsidian/themes/Solarized Osaka Vivid/` |
| **CSS Snippets** | `.obsidian/snippets/` (`01-nvim-cursorline-gutter`, `02-minimal-chrome`, `03-dashboard`) |
| **Vim & Keymaps** | `.obsidian/app.json`, `.obsidian/appearance.json`, `.obsidian/hotkeys.json` |
| **Nexus AI + Vault Lock** | `.obsidian/plugins/obsidian-shewiser-nexus/` |
| **BroCode Python Arena** | `.obsidian/plugins/obsidian-brocode-arena/` |

Reload Obsidian and enable them in **Settings → Appearance** and **Settings → Community plugins**.

---

## Evolving Personality for Local LLMs

You don't have to re-explain how you think every time you open a chat or run a smaller local model.

As you write daily notes, coding logs, and reflections in Markdown (outside protected folders), Nexus runs a local pipeline (`Observe → Classify → Validate → Propose → Approve → Store → Retrieve → Reevaluate` in `lib/memory-engine.js`):

- **Layer A (Memories, Decisions & Tasks):** Extracts dated episodic context, preferences, open tasks, and explicit or contrast-based decisions (*"tried X, switched to Y because..."*).
- **Layer B (Evolving Patterns):** Builds evidence-backed observations from repeated notes across distinct days—starting as `emerging` (`conf 0.30`) on 1 note and maturing to `developing` and `recurring` (up to `conf 0.92`) only when multiple notes confirm the pattern. Single notes never lock in a permanent trait.
- **Markdown Snapshot & Inspector:** Press `Cmd Alt I` to open the **Intelligence & Memory Inspector** to approve, edit, reject, or audit every extracted pattern, or export a snapshot note to `Nexus Evolving Profile.md`.
- **Configurable Persona & Tone (`Settings → Shewiser Nexus → Personality & About You`):**
  - Pick an **Assistant Tone** (`Grounded Partner`, `Ultra-Concise Tactical`, `Calm Coach`, or `Direct Reviewer`).
  - Write your own **About You (Personal Context)** directly in settings.
  - Both your **About You** block and approved **Layer B** vault patterns are injected into the system prompt for **every provider**—so offline Ollama and LM Studio models respond with your context, constraints, and style automatically.

---

## Password-Protected Vault

Shewiser Nexus locks sensitive notes behind a passcode (`Vault/` by default) and encrypts both note contents and filenames on disk whenever you're not actively reading them.

<p align="center">
  <img src="docs/screenshots/vault-lock-modal.jpg" alt="Password-protected Vault lock modal and obfuscated filenames in File Explorer" width="100%">
</p>

### Setup

1. Create a folder named `Vault` at the root of your vault (or list custom folders in **Settings → Shewiser Nexus → Protected Folder(s)**).
2. Open **Settings → Shewiser Nexus → Privacy & Protected Folder Lock**:
   - Keep **Lock Protected Folders in Obsidian** toggled **ON**.
   - Set **Auto-Lock After Idle (minutes)** (default `5`).
   - Enter a passcode (4+ chars) in **Set Folder Passcode** and click **Save Passcode**—or open any note inside `Vault/` and set it straight from the lock overlay.

### How It Protects Notes

- **AES-256-GCM at rest:** Files inside `Vault/` encrypt with an `scrypt`-derived key (`N=16384, r=8, p=1`, random 16-byte salt and 12-byte IV per file) into `NEXUS_ENC_V1:<salt>:<iv>:<tag>:<ciphertext>`.
- **Hidden filenames & folders:** Locking writes an encrypted path map (`.nexus-manifest.enc`) and renames notes and subfolders on disk to `nx-<12-hex>.enc.md` and `nxd-<12-hex>/`.
- **Auto-lock:** Locks immediately when you close or leave the last open `Vault/` tab, hit the idle timeout, run `Lock protected folder (Vault/)`, or quit/reload Obsidian.
- **Zero AI leakage:** `Vault/`, `.obsidian/`, `data.json`, and `Personality.md` are hard-blocked from BM25 indexing, memory extraction, built-in tools, and every AI provider—even while unlocked.

<p align="center">
  <img src="docs/screenshots/vault-aes256-disk.png" alt="NEXUS_ENC_V1 AES-256-GCM encrypted file on disk" width="720">
</p>

> Always unlock `Vault/` before changing your passcode. Passcode rotation is blocked while encrypted notes are locked so files cannot be stranded under an old key.

---

## AI Setup

Press `Cmd Shift A` to open the Nexus sidebar, or `Cmd Shift P` → `Switch AI provider` to switch backends anytime:

| Provider | Where It Runs | Setup |
| --- | --- | --- |
| **Local Ollama** | Offline (`localhost:11434`) | Install Ollama, run `ollama pull qwen2.5:7b`, switch to `Local Ollama`, click **Refresh**. Enforces `localhost` / `127.0.0.1` / `[::1]` only. |
| **Local OpenAI-Compatible** | Offline (`localhost:1234/v1`) | Start LM Studio, `llama.cpp`, or vLLM, pick a preset in settings, click **Test Connection**. |
| **OpenRouter** | Cloud API | Paste an `openrouter.ai/keys` token in the setup modal and pick any model slug. |
| **Custom API** | Cloud / Self-hosted | Built-in presets for OpenAI, Groq, DeepSeek, Together, and Mistral, or any `/v1` endpoint. |
| **Antigravity CLI (`agy`)** | CLI-backed | Install `agy` (`~/.local/bin/agy` or `PATH`) and click **Test Connection**. |

<p align="center">
  <img src="docs/screenshots/nexus-provider-models.jpg" alt="Nexus AI provider and model selector dropdown" width="460">
</p>

**Credential security:** On macOS, API keys are stored in **macOS Keychain** (`com.shewiser.nexus.secrets`) via `/usr/bin/security` and stripped from `data.json`. Elsewhere, `data.json` is enforced to `0600` permissions, and common key formats are scrubbed from error messages and saved chat logs.

**Slash skills & safe edits:** Prefix any prompt with `/code`, `/study`, `/connect`, `/critic`, `/daily`, `/edit`, or `/browse` (or add custom Markdown skills with `type: skill` or `#nexus-skill`). Every AI file edit or note creation opens a side-by-side diff/preview modal before touching disk.

**Extra editor features:** Floating selection toolbar (`Explain`, `Summarize`, `Rewrite`, custom), grapheme-by-grapheme typing animator (pause/resume/cancel), optional Brave Headless CDP / Blood MCP browser tools, and `BroCode Python Arena` (`http://localhost:8765`, optional—disable in **Community plugins** if unused).

---

## Cmd + Drag Text Like Images

On macOS, Chromium/Electron normally treats `Cmd + mousedown` inside `contenteditable` editors as a text-selection gesture instead of an OS drag.

`obsidian-shewiser-nexus` fixes this across **Live Preview, Source mode, Vim mode, and Reading View** (`lib/drag-drop.js`):

- **Drag to Copy (`Cmd` or `Option` + drag):** Select any lines, hold `Cmd` (configurable to `Option`, `Cmd` only, or `Cmd + Option`), and a lightweight transparent `draggable="true"` shield wraps the selection. Drag it like an image (`COPY` badge with line/char count) directly into:
  - the **Nexus chat composer** to attach or ask about a snippet,
  - another **Obsidian split pane** without deleting the original lines, or
  - **outside Obsidian** into Safari/Chrome search bars, Claude, ChatGPT, Terminal, YouTube, or Notes.
- **Drag to Move (plain drag):** Dragging selected text without a modifier shows a `MOVE` badge and runs an atomic CodeMirror 6 transaction—preserving Vim state and undo/redo history.
- **Zero clipboard pollution:** Uses native `DataTransfer` (`text/plain`, `Text`, and `text/uri-list` for URLs) so whatever is on your `Cmd C` clipboard stays untouched.

---

## Keymaps

<details open>
<summary><strong>Neovim + tmux + Nexus bindings</strong> (<code>.obsidian/hotkeys.json</code>)</summary>

| Action | Shortcut |
| --- | --- |
| Quick switcher | `Cmd P` |
| Command palette | `Cmd Shift P` |
| Global search | `Cmd Shift F` |
| Left / right sidebar | `Cmd E` / `Cmd Shift E` |
| Split vertical / horizontal | `Cmd \` / `Cmd Shift \` |
| Focus pane (left / down / up / right) | `Cmd Ctrl H / J / K / L` |
| Next / previous tab | `Cmd Shift ]` / `Cmd Shift [` |
| Reading / edit view | `Cmd Shift M` |
| Toggle fold | `Cmd Alt Z` |
| Today's daily note | `Cmd Shift D` |
| Insert template | `Cmd Alt T` |
| Graph view | `Cmd G` |
| Open Nexus sidebar | `Cmd Shift A` |
| Attach current note to Nexus | `Cmd Alt A` |
| Ask Nexus about selection | `Cmd Alt K` |
| Intelligence & memory inspector | `Cmd Alt I` |

</details>

---

## Vault Structure & Git Ignore

```text
├── Home.md                   # Two-pane spatial dashboard
├── Vault Manual.md           # Theme palette & keymap reference
├── 00 - Inbox/               # Default new-note folder
├── 01 - College/             # Coursework & exam tracker hub
├── 02 - Coding/              # Engineering hub
├── 03 - Knowledge/           # Evergreen notes hub
├── 04 - Daily/               # Daily notes (YYYY-MM-DD)
├── 99 - Assets/              # Attachments
└── 99 - Templates/           # Coding, College, Daily, Knowledge, Personal Thought
```

[`.gitignore`](.gitignore) excludes `Vault/`, personal notes, `Nexus Evolving Profile.md`, `Personality.md`, `data.json`, `workspace.json`, `graph.json`, `.env*`, and key files.

---

## FAQ

<details>
<summary><strong>How do I password-protect and encrypt a folder in Obsidian?</strong></summary>

Create a folder named `Vault` in your vault root, enable `Shewiser Nexus` under **Settings → Community plugins**, and set a passcode in **Settings → Shewiser Nexus → Privacy & Protected Folder Lock** (or open a note inside `Vault/`). Locking encrypts files with AES-256-GCM and obfuscates filenames on disk until unlocked.

</details>

<details>
<summary><strong>How does local LLM personality work without cloud APIs?</strong></summary>

Nexus analyzes your non-protected `.md` notes locally (`memory-engine.js`), tracks recurring patterns across multiple days, and lets you configure `Assistant Tone` and `About You` in settings. That profile is automatically injected into local Ollama or LM Studio system prompts.

</details>

<details>
<summary><strong>How does Cmd + Drag work outside Obsidian?</strong></summary>

Hold `Cmd` (or `Option`) over selected text and drag it. Nexus places a native `draggable="true"` shield over the selection and populates `text/plain`, `Text`, and `text/uri-list` via `DataTransfer`—so you can drop text like an image into browsers, chats, Terminal, or other panes without overwriting your clipboard.

</details>

<details>
<summary><strong>Can I use just the theme or just the plugin?</strong></summary>

Yes. Copy `.obsidian/themes/Solarized Osaka Vivid/` and `.obsidian/snippets/` for the theme, or `.obsidian/plugins/obsidian-shewiser-nexus/` for Nexus AI, Cmd+Drag, evolving memory, and the AES-256-GCM folder lock into any vault.

</details>

---

## Star History

<a href="https://www.star-history.com/#Lumacodes/obsidianShe&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Lumacodes/obsidianShe&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=Lumacodes/obsidianShe&type=Date" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=Lumacodes/obsidianShe&type=Date" width="100%" />
  </picture>
</a>

---

<div align="center">
<sub>MIT License · Built for keyboard-first Obsidian workflows</sub>
</div>
