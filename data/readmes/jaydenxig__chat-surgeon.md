# Chat Surgeon · 对话整理台

[![CI](https://github.com/jaydenxig/chat-surgeon/actions/workflows/ci.yml/badge.svg)](https://github.com/jaydenxig/chat-surgeon/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Platforms](https://img.shields.io/badge/Supports-Antigravity%20%7C%20Claude%20Code%20%7C%20Codex-2563eb)](#installation)
[![Local Only](https://img.shields.io/badge/Privacy-100%25%20Local%20%26%20Read--Only-15803d)](#safety--privacy)

**English** | [简体中文](./README.zh-CN.md)

**A local-first conversation organizer & context surgeon (MCP server + embedded UI + standalone web dashboard) for [Antigravity](https://antigravity.google/), [Claude Code](https://docs.anthropic.com/en/docs/claude-code), and [OpenAI Codex](https://github.com/openai/codex).**

Stop drowning in broken sidebar titles, accumulated one-shot chats, and long conversations polluted by mid-thread tangents.

---

## Why Chat Surgeon?

If you use AI coding & thinking assistants every day, you eventually hit the same three UX walls:

1. **Unreadable Sidebar Titles**: Auto-generated titles lock onto your first throwaway `"Hi"` (`General Greeting`), randomly flip between English and Chinese, or truncate a messy raw prompt—making old threads impossible to find.
2. **One-Shot Q&A Clutter**: Quick 1–2 turn questions (`lsof -i :3000`, quick wording checks) pile up and bury the long-running projects you actually care about.
3. **Mid-Thread Topic Drift & Context Bloat**: You start discussing Topic A, ask a quick detour about Topic B in the same window, then return to Topic A. Those unrelated middle turns stay trapped in the linear context window forever—wasting tokens and diluting model focus.

**Chat Surgeon** fixes all three—**100% locally, with zero API keys and zero destructive deletes**.

---

## Visual Tour

### 1. Sidebar Cleanup — Shorten Noisy Titles & Archive One-Shot Chats
Automatically separates conversations into **Needs Shorter Title**, **One-Shot Q&A (archive safely)**, **Already Clean**, and **Archived**.

![Sidebar Cleanup View](./docs/assets/sidebar-cleanup.png)

### 2. Context Surgeon — Strip Off-Topic Turns & Clean-Fork with Origin Link
Automatically segments long conversations into topic blocks, detects `A → tangent B → A` sandwiches, shows live token slimming, and compiles a clean handoff named **`✦ <Original Title>·续`** with a direct origin back-link.

![Context Surgeon View](./docs/assets/context-surgeon.png)

---

## Platform Support & Safety Contract

| Platform | Read Source | Interface | Origin Traceability | Safety Guarantee |
| :--- | :--- | :--- | :--- | :--- |
| **Antigravity** | Local `transcript.jsonl` + `ConversationService` | **Native embedded MCP App** (left sidebar + side pane) + Skill | Clickable `[View Original](conversation://<id>)` link | Never calls `DeleteConversation`; running threads auto-protected from archiving |
| **Claude Code** | `~/.claude/projects/*/*.jsonl` | **MCP tools** + Claude Code Skill + Local Web UI | `claude --resume <session-id>` pointer + ready-to-run launch command | **Strictly read-only on `~/.claude/`**; all exports & labels stored only in `~/.chat-surgeon/` |
| **OpenAI Codex** | `~/.codex/sessions/**/*.jsonl` & `state_*.sqlite` | **MCP tools** + Codex Skill + Local Web UI | `codex resume <session-id>` pointer + ready-to-run launch command | **Strictly read-only on `~/.codex/`**; zero writes to native Codex files |

---

## Installation

Pre-built self-contained bundles are committed in `dist/`—**no `npm install` required**. Only **Node.js v18+** is needed (macOS, Linux, Windows).

```bash
git clone https://github.com/jaydenxig/chat-surgeon.git
cd chat-surgeon
```

### Option 1: Antigravity (Embedded Visual Panel + Skill)

```bash
node scripts/install.mjs --target=antigravity
```

*(Prefer not to use Git? Download `chat-surgeon-antigravity-plugin-v2.2.0.zip` from [Releases](https://github.com/jaydenxig/chat-surgeon/releases) and unzip into `~/.gemini/config/plugins/chat-surgeon/`.)*

Then click **「对话整理台」** in Antigravity's left sidebar or side-pane `+` menu, or simply tell your assistant: *"Open Chat Surgeon"*.

### Option 2: Claude Code (MCP Server + Skill)

```bash
# 1. Install the Claude Code skill
node scripts/install.mjs --target=claude

# 2. Register the user-scoped MCP server
claude mcp add --scope user chat-surgeon -- node "$(pwd)/dist/server.cjs"
```

Then ask Claude Code naturally:
- *"Audit my recent Claude Code sessions and find which ones have topic drift or bloated context."*
- *"Inspect session `<id>` and create a clean fork keeping only turns 1–2 and 5–6."*

### Option 3: OpenAI Codex (MCP Server + Skill)

```bash
# 1. Install the Codex skill
node scripts/install.mjs --target=codex
```

Add the MCP server entry to `~/.codex/config.toml`:

```toml
[mcp_servers.chat-surgeon]
command = "node"
args = ["/absolute/path/to/chat-surgeon/dist/server.cjs"]
```

### Option 4: Standalone Local Browser Dashboard (All 3 Platforms in One Tab)

Want the full point-and-click UI for Claude Code, Codex, and Antigravity together?

```bash
node dist/web.cjs
# Open http://127.0.0.1:4388 in your browser
```

---

## Standard MCP Tools Exposed

All three platforms can invoke these standard MCP tools via `dist/server.cjs`:

- **`list_sessions`** — Read-only scan across `antigravity`, `claude-code`, `codex`, or `all`. Surfaces messy titles, one-shot Q&As, multi-topic drift, and peak context tokens.
- **`inspect_session`** — Parses a session's turns and auto-segments topic blocks so you can choose which turns to keep vs drop.
- **`create_clean_fork`** — Extracts only selected turns, generates a clean handoff (`✦ <Title>·续`) with origin resume command/link, saves to `~/.chat-surgeon/forks/`, and returns token savings + ready-to-run CLI launch command.
- **`open_chat_surgeon`** *(Antigravity MCP App)* — Opens the interactive embedded UI directly inside Antigravity.

---

## Safety & Privacy

- **100% Local**: Runs exclusively on your machine (`127.0.0.1` for the optional web dashboard). No remote servers, no telemetry, no API keys required.
- **Non-Destructive**: Never deletes conversations. Archiving only hides old threads from view; `~/.claude/` and `~/.codex/` are opened **strictly read-only**.
- **Explicit Confirmation**: Every rename, archive, or clean fork requires your review before taking effect.

---

## Development

```bash
npm install
npm run build
npm test
```

## License

[MIT](./LICENSE)
