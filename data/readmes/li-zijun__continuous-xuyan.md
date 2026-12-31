<div align="center">

<img src="docs/assets/logo.png" alt="Continuous 研序" width="84" />

# Continuous · 研序

### 「研思有径，序以成章」 · *Continuous is created by Continuous*

**One calm, local-first desktop workbench for Codex, Antigravity, and Claude Code.**<br/>
Continue real native CLI conversations in place, send context between existing chats without starting over, compare models fairly side-by-side, and keep every file edit reversible.

<p>
  <a href="https://li-zijun.github.io/continuous-xuyan/"><strong>🌐 Website</strong></a> ·
  <a href="README.zh-CN.md"><strong>简体中文</strong></a> ·
  <a href="#-quick-install">Quick Install</a> ·
  <a href="#-why-continuous-研序">Features</a> ·
  <a href="#-supported-ai-clis">Supported CLIs</a> ·
  <a href="#-roadmap">Roadmap</a> ·
  <a href="https://github.com/li-zijun/continuous-xuyan/discussions">Discussions</a>
</p>

<p>
  <a href="https://github.com/li-zijun/continuous-xuyan/actions/workflows/ci.yml"><img src="https://github.com/li-zijun/continuous-xuyan/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <a href="https://github.com/li-zijun/continuous-xuyan/releases"><img src="https://img.shields.io/github/v/release/li-zijun/continuous-xuyan?style=flat-square&color=0071e3" alt="Latest Release" /></a>
  <a href="https://github.com/li-zijun/continuous-xuyan/stargazers"><img src="https://img.shields.io/github/stars/li-zijun/continuous-xuyan?style=flat-square&color=f59e0b" alt="GitHub Stars" /></a>
  <img src="https://img.shields.io/badge/License-MIT-1d1d1f.svg?style=flat-square" alt="License: MIT" />
  <img src="https://img.shields.io/badge/CLIs-Codex%20%C2%B7%20Antigravity%20%C2%B7%20Claude%20Code-5856d6.svg?style=flat-square" alt="Supported CLIs" />
  <img src="https://img.shields.io/badge/Privacy-100%25%20Local--First-1f9d55.svg?style=flat-square" alt="Local-First" />
</p>

<br/>

<img src="docs/assets/showcase.gif" alt="Continuous 研序 Showcase" width="100%" />

</div>

---

## ✨ Why Continuous 研序?

If you work with multiple AI coding CLIs — **Codex**, **Antigravity**, and **Claude Code** — you probably juggle separate terminal tabs, copy-paste context back and forth, wonder which reasoning tier is burning your quota, and worry when two agents edit the same repo.

**Continuous 研序** brings all of your official local CLIs into one Apple-crafted local workbench — **without wrapping your credentials, without forcing new chats, and without touching a remote server.**

- **Direct Native Continuation (`历史对话`)** — Open an existing **Codex** (`thread/resume`) or **Claude Code** (`--resume`) or **Antigravity** conversation right inside Continuous 研序 and keep chatting in the exact same native session. Go back to Codex afterward and your new turns are right there — zero duplicate threads.
- **Inject A → Existing B (No Forced New Chats)** — Select specific snippets from Conversation A and send them straight into an **existing** Conversation B (whether B lives in Continuous 研序, Codex, Antigravity, or Claude Code) while preserving B's full memory.
- **Live Multi-Pane Shared Context & 1-Click Handoff** — Open Dual or Quad panes and every pane stays delta-synced in real time (toggleable to Blind Isolation anytime). Pick any assistant (`All`, `A · Codex`, `B · Antigravity`, `C · Claude`) right from the bottom composer pill bar, or hit **1-Click Handoff** under any reply with zero modal forms. Live effort-mismatch detection & 1-click alignment keep comparisons fair.
- **10 Languages with Cultural Typography** — `简体中文`, `繁體中文`, `English`, `日本語`, `한국어`, `Español`, `Français`, `Deutsch`, `Português`, `Русский` — each with authentic typographic styling for the brand & motto (Songti SC, Mincho, Myeongjo, New York, Didot, Palatino, Bauhaus, Cyrillic Antiqua).
- **Skills, Harness & GitHub URL Installer** — Paste any `github.com` skill/Harness URL to scan `SKILL.md`, inspect unified diffs, provenance, version, and license *before* installing. Built-in 5-phase **Harness** loop (`Plan → Work → Review → Sync → Release`).
- **Safety First, Always Reversible** — Three-tier permissions (`Read-only` / `Confirm edits` / `Auto-apply`), fail-closed session recovery (never silently starts a blank thread if resume fails), conflict-checked Git Worktree isolation for multi-agent repos, and 1-click rollback snapshots.
- **Built-in Auto-Research Pipeline** — 7-stage reproducible workflow (`Literature → Ideas → Plan Freeze → Experiment Ratchet → Evidence Audit → Writing → Final Review`) with isolated WASI evaluation, run ledger, and clickable citation traceability.

### Terminal Tabs vs. Continuous 研序

| Daily Friction | Separate Terminal Tabs | Continuous · 研序 |
| :--- | :--- | :--- |
| Resuming Codex / Claude history | Switch apps, hunt thread IDs | **Unified History** — click to resume natively in place |
| Sharing Chat A context with existing Chat B | Manual copy-paste or start over | **A → Existing B** — inject selected snippets without losing B's memory |
| Comparing 2–4 models fairly | Re-type prompts, hidden effort bias | **Auto Send-to-All** + live reasoning effort alignment |
| Two agents editing one Git repo | Race conditions & silent overwrites | **Per-pane Git Worktrees** + hash-checked merge & 1-click rollback |
| Privacy & account credentials | Varies across third-party wrappers | **127.0.0.1 only**, delegates to official CLIs, zero telemetry |

---

## 🖼️ Visual Tour

<table>
  <tr>
    <td width="50%">
      <img src="docs/assets/hero-dark.png" alt="English Dark Mode + Harness Bar" />
      <p align="center"><sub><b>Dark Mode · Harness Engineering</b> — Glass composer & 5-phase engineering bar</sub></p>
    </td>
    <td width="50%">
      <img src="docs/assets/hero-light.png" alt="English Light Mode — macOS Sequoia" />
      <p align="center"><sub><b>Light Mode · English</b> — Crisp macOS Sequoia aesthetic</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="docs/assets/compare.png" alt="Dual-Pane Fair Comparison" />
      <p align="center"><sub><b>Dual-Pane Comparison</b> — Auto Send-to-All, live effort-mismatch alert & 1-click alignment</sub></p>
    </td>
    <td width="50%">
      <img src="docs/assets/flowmap.png" alt="Interactive 12-Node Workflow Map" />
      <p align="center"><sub><b>Interactive Workflow Map</b> — Hover any of 12 nodes for plain-language guidance</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="docs/assets/hero-zh.png" alt="Simplified Chinese Cultural Typography" />
      <p align="center"><sub><b>简体中文 · Songti Typography</b> — Editorial motto 「研思有径，序以成章」</sub></p>
    </td>
    <td width="50%">
      <img src="docs/assets/hero-ja.png" alt="Japanese Cultural Typography" />
      <p align="center"><sub><b>日本語 · Mincho Typography</b> — 10-language culturally styled interface</sub></p>
    </td>
  </tr>
</table>

---

## ⚡ Quick Install

### Option 1 — One-Command Install (macOS & Linux)

Requires **Python 3.11+**. Node.js is *not* required (prebuilt UI bundle included). On macOS, it automatically builds & signs **`~/Applications/研序.app`** and installs the `continuous-xuyan` CLI shortcut.

```bash
curl -fsSL https://raw.githubusercontent.com/li-zijun/continuous-xuyan/main/install.sh | bash
```

Or clone and run locally:

```bash
git clone https://github.com/li-zijun/continuous-xuyan.git
cd continuous-xuyan
./install.sh
```

### Option 2 — macOS `.dmg` App Package

Download `Continuous-Xuyan-1.0.0-macOS-arm64.dmg` from [**Releases**](../../releases), drag **`Continuous 研序.app`** into **Applications**, and double-click to launch.

*(Want to build the `.dmg` yourself? Run `bash launcher/make-dmg.sh`.)*

### Option 3 — Run Directly in Browser (No Swift / App Build Needed)

```bash
./start.sh
```

Opens `http://127.0.0.1:8765/` automatically.

---

## 🤖 Supported AI CLIs

Continuous 研序 connects directly to official local CLIs you already installed and signed into. It auto-detects whichever ones exist on your machine — install any 1, 2, or all 3:

| Assistant | Protocol / CLI | Native Direct Resume | Reasoning Effort | Local History | Skill Support |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Codex** (OpenAI) | `codex app-server` (JSON-RPC) | ✅ `thread/resume` + explicit `thread/fork` | 7 tiers (`low` → `persistent`) | ✅ Read-only | Native + Instructions |
| **Antigravity** (Google) | `agy acp` (ACP stdio) | ✅ `session/load` (CLI) / Context (Desktop) | Dynamic per model (`low` → `xhigh`) | ✅ Read-only | Instructions + Local |
| **Claude Code** (Anthropic) | `claude -p --output-format stream-json` | ✅ `--resume` | 5 tiers (`low` → `max`) | ✅ `~/.claude/projects` | Instructions + `~/.claude/skills` |

Click the bottom-left **Local Connected** indicator anytime to run **System Diagnostics (Doctor)** and inspect installed versions, login state, protocol compatibility, and live quota usage.

---

## 🛡️ Safety & Privacy

- **100% Local-First**: Binds strictly to `127.0.0.1` with `Host` / `Origin` checks and random `HttpOnly` session cookies. Zero telemetry, zero cloud relay, zero personal history leaves your disk.
- **No Credential Scraping**: Never reads API keys, cookies, or auth tokens — delegates exclusively to official local CLI processes.
- **Fail-Closed Session Protection**: If a native Codex / Claude / Antigravity session cannot be resumed (e.g. active writer lock in desktop app), Continuous 研序 stops cleanly and asks before branching — never silently creates a blank thread.
- **Conflict-Safe Edits & Rollback**:
  - `Review` mode strictly blocks all disk writes even if task permission is set to `Auto-apply`.
  - Smart Git Worktree mode: single-pane tasks see your real uncommitted local edits immediately; multi-pane collaboration isolates each pane on its own Git Worktree branch.
  - Both Worktree merge and 1-click rollback verify base/current hashes before writing so newer manual edits are never silently overwritten.
- **Multi-Window Isolation**: Each browser tab / desktop window tracks its own active project ID independently, preventing cross-window message routing.

---

<details>
<summary><b>📐 Architecture & Project Structure</b></summary>

```mermaid
flowchart LR
  UI["React + TypeScript Workbench<br/>macOS WKWebView App or Browser"] <-->|"127.0.0.1 HTTP + WebSocket<br/>(Origin + HttpOnly Cookie)"| API["FastAPI Server<br/>backend/server.py"]
  API --> ENG["Execution Engine<br/>backend/engine.py"]
  API --> TR["History & Direct Resume<br/>backend/transfer.py"]
  ENG --> CODEX["Codex CLI<br/>app-server"]
  ENG --> AGY["Antigravity CLI<br/>acp"]
  ENG --> CLAUDE["Claude Code CLI<br/>stream-json"]
  ENG --> WT["Git Worktree + Path Locks<br/>backend/worktree.py"]
  API --> DB[("SQLite + Git Snapshots<br/>data/ (local only)")]
```

| Directory | Purpose |
| :--- | :--- |
| `backend/` | FastAPI server, execution engine, official CLI adapters, read-only history adapters, Git Worktree manager, skills & GitHub installer |
| `web/` | React 19 + TypeScript + Vite Apple HIG desktop UI with 10-language i18n & cultural typography |
| `launcher/` | Native macOS Swift (`WKWebView`) desktop app builder (`build.sh`), automated UI harness (`verify.py`), and `.dmg` packager (`make-dmg.sh`) |
| `skills_pack/` | Curated offline Harness & workflow `SKILL.md` library with provenance metadata |
| `pipelines/` | Auto-Research 7-stage pipeline definition |
| `tests/` | 40+ automated unit & safety regression tests |

</details>

<details>
<summary><b>🧪 Development & Verification</b></summary>

```bash
# Backend unit tests (40 tests)
.venv/bin/python -m unittest discover -s tests -v

# Frontend typecheck & production build
cd web && pnpm install && pnpm exec tsc --noEmit && pnpm build

# Build & self-test macOS desktop launcher
testapp="$(bash launcher/build.sh --test | tail -n 1)"
.venv/bin/python launcher/verify.py "$testapp"

# Package signed .app & drag-to-Applications .dmg
bash launcher/make-dmg.sh
```

</details>

---

## 🗺️ Roadmap

Want support for another local CLI or workflow? [Open a CLI Adapter Request](https://github.com/li-zijun/continuous-xuyan/issues/new?template=cli_adapter_request.yml) or join [GitHub Discussions](https://github.com/li-zijun/continuous-xuyan/discussions):

- [x] Native macOS `.app` & portable drag-to-Applications `.dmg`
- [x] Direct native resume + A → existing B context injection across Codex, Antigravity & Claude Code
- [x] 10-language cultural typography & GitHub URL Skill/Harness installer
- [ ] Homebrew Cask (`brew install --cask continuous-xuyan`)
- [ ] Additional local CLI adapters (Gemini CLI, OpenCode, Aider) — *contributions welcome!*
- [ ] Shareable privacy-scrubbed A/B comparison card export (PNG/Markdown)
- [ ] Windows native launcher wrapper

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md) for guidelines.

## ⭐ Star History

<a href="https://star-history.com/#li-zijun/continuous-xuyan&Date">
  <img src="https://api.star-history.com/svg?repos=li-zijun/continuous-xuyan&type=Date" alt="Star History Chart" width="100%" />
</a>

---

## 📄 License

Released under the [MIT License](LICENSE).

<div align="center">
  <br/>
  <sub>If Continuous 研序 saves you from copy-pasting between AI CLIs, consider giving it a ⭐ on GitHub!</sub><br/>
  <sub><b>Continuous · 研序</b> — 「研思有径，序以成章」 · <i>Continuous is created by Continuous</i></sub>
</div>
