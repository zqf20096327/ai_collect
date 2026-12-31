# piweb

English | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [日本語](./README.ja.md) | [Русский](./README.ru.md)

[![npm version](https://img.shields.io/npm/v/@xintrace/piweb.svg)](https://www.npmjs.com/package/@xintrace/piweb)
[![npm downloads](https://img.shields.io/npm/dm/@xintrace/piweb.svg)](https://www.npmjs.com/package/@xintrace/piweb)
[![license](https://img.shields.io/npm/l/@xintrace/piweb.svg)](https://github.com/xintrace/piweb/blob/main/LICENSE)

A lightweight, light-themed local web client for the [pi coding agent](https://github.com/badlogic/pi-mono). piweb reads session JSONL files directly from `~/.pi/agent/sessions` and talks to pi over `pi --mode rpc` to send prompts, steer or abort turns, switch models and thinking levels, and manage sessions and configuration — with zero UI framework dependencies beyond React.

## Screenshot

> All sessions, file paths, diffs, providers, and configuration values shown here are **mock data** generated solely for illustration.

![piweb main workspace with an edit diff card and Git diff panel](https://xintrace.github.io/piweb/screenshots/chat-workspace.png)

Three-pane layout with project-grouped sessions on the left, rich message history in the center (thinking blocks, line-level `edit` diff cards, `bash` tool cards, Markdown tables and syntax-highlighted code blocks), branch/bookmark navigation, per-turn edited-file summary, a main-window tab bar for temporary side chats forked from the current session, and a right-hand context panel with workspace Git diff, files, and terminal.

## Quick Start

Requires Node.js >= 20.11 and the `pi` CLI installed and available on `PATH`.

Install from npm ([`@xintrace/piweb`](https://www.npmjs.com/package/@xintrace/piweb)):

```bash
npx @xintrace/piweb               # run without installing, opens http://127.0.0.1:30142
# or
npm install -g @xintrace/piweb
piweb
```

From a local checkout:

```bash
npm install
npm run build && npm start   # open http://127.0.0.1:30142
```

Development mode (two terminals):

```bash
npm run dev:api   # API + RPC bridge on 30142
npm run dev       # Vite dev server on 30143, proxying /api to 30142
```

### Desktop Apps (macOS / Windows)

Download from [GitHub Releases](https://github.com/xintrace/piweb/releases/latest):

| Platform | Download | Requirements |
| --- | --- | --- |
| macOS (Apple silicon) | [piweb-macos-arm64.zip](https://github.com/xintrace/piweb/releases/latest/download/piweb-macos-arm64.zip) | macOS 13.5 or later |
| macOS (Intel) | [piweb-macos-x64.zip](https://github.com/xintrace/piweb/releases/latest/download/piweb-macos-x64.zip) | macOS 13.5 or later |
| Windows x64 | [piweb-windows-x64.zip](https://github.com/xintrace/piweb/releases/latest/download/piweb-windows-x64.zip) | Windows 10 / 11 |

The apps bundle Node.js and open piweb in their own native window (WKWebView on macOS, WebView2 on Windows), so the target machine needs no Node.js install — only the `pi` CLI on `PATH`.

**macOS install**

1. Download the zip for your architecture, unzip it, and drag `Pi Web.app` into Applications.
2. The first launch is blocked by Gatekeeper (the app is not notarized): click “Open Anyway” in System Settings → Privacy & Security, or right-click the app and choose Open.
3. Launch it from Applications or the Dock. The server log lives at `~/Library/Logs/PiWeb/server.log`.

**Windows install**

1. Download `piweb-windows-x64.zip` and extract it to a fixed folder (do not run it from inside the archive).
2. Double-click `PiWeb.exe`. If SmartScreen appears on first launch, click “More info → Run anyway”.
3. Requires Windows 10 / 11 x64, .NET Framework 4.8 (built into Windows), the WebView2 Runtime (built into Windows 11; falls back to the default browser if missing), and the `pi` CLI on `PATH`.

The desktop apps update themselves: the composer version status shows when a newer release is available, and **Pi Web → Check for Updates…** (Windows: **Help → Check for Updates…**) opens the update panel. It downloads the matching zip, verifies its SHA-256, and replaces the app on restart. Releases are produced by pushing a `v*` tag — `.github/workflows/release.yml` builds the zips and generates `latest.json`. User-facing release notes come from the matching `## vX.Y.Z` section in `CHANGELOG.md` (falling back to filtered `feat`/`fix`/`perf` commits when absent).

Build locally from a checkout:

```bash
npm run app:mac   # -> packaging/macos/out/piweb-macos-<arch>.zip
npm run app:win   # -> packaging/windows/out/piweb-windows-x64.zip (cross-builds from macOS/Linux)
```

See [`packaging/macos/README.md`](packaging/macos/README.md) and [`packaging/windows/README.md`](packaging/windows/README.md).

### CLI

After a global install, use the `piweb` command:

```bash
piweb                    # start on http://127.0.0.1:30142
piweb --open             # start and open the browser
piweb --port 30150       # start on another port
piweb status             # list running servers
piweb open               # open the running server in the browser
piweb stop --port 30142  # stop a running server (--all stops every instance)
piweb update             # update the global npm install (--check only checks)
piweb --version          # print the installed version
piweb --help             # show full help
```

| Command | Description |
| --- | --- |
| `piweb [start]` | Start the server (default) |
| `piweb status` | List running servers |
| `piweb stop [--port N] [--all]` | Stop a running server |
| `piweb open [--port N]` | Open the running server in the browser |
| `piweb update [--check]` | Update the global install, or only check for updates |
| `piweb version` | Print the installed version (`-v`, `--version`) |
| `piweb help` | Show help (`-h`, `--help`) |

Start options: `-p, --port <port>`, `-H, --host <host>`, `--sessions <dir>`, `--open` / `--no-open`.

### Environment Variables

| Variable | Default | Description |
| --- | --- | --- |
| `PIWEB_PORT` | `30142` | HTTP listen port |
| `PIWEB_HOST` | `127.0.0.1` | HTTP listen address |
| `PIWEB_SESSIONS` | `~/.pi/agent/sessions` | Root directory of session JSONL files |
| `PIWEB_PI_BIN` | `pi` | Path to the `pi` binary used to spawn RPC hosts |
| `PI_CODING_AGENT_DIR` | `~/.pi/agent` | Pi agent directory (settings, models, MCP, agents, skills) |
| `PIWEB_TERMINAL_IDLE_MS` | `1800000` (30 min) | How long a detached terminal PTY stays alive after its last viewer disconnects |

## Features

### Sessions & Sidebar

- **Three-pane layout**: left session sidebar (grouped by project, drag-to-reorder projects, collapsible groups, width resizable from 180–560px, toggle with `⌘B`) / centered message stream (max 1040px) / collapsible right context panel. Rename, export, and file-panel buttons sit in the top-right corner.
- **Live updates via SSE**: session lists refresh in real time and follow the active branch of each session JSONL (walking `parentId` links).
- **Branch browser & bookmarks**: parses pi's full session tree (folding `label` entries). When multiple branches exist, a branch switcher appears next to the main session title in the tab bar (with read-only history badges, a return-to-current action, and rename entry); non-active branches open in a read-only historical view where you can still **Edit & resend** via `fork`. Supports pi `/label` bookmarks and local per-session bookmarks (stored in `localStorage`) that scroll to and highlight a message.
- **Conversation navigation rail & full outline menu**: a minimal persistent vertical rail on the right side of the conversation marks only user messages (blue dots) and assistant text replies (gray dots), ignoring tool calls and thinking blocks. Nodes are placed by their position among rendered messages (nodes that land too close together merge into a cluster) and the current node is highlighted while scrolling; hovering or keyboard-focusing opens an outline list (role, time and preview) to the left. The list covers the **full session outline** (including early messages not currently rendered, marked as unloaded, plus a one-click "Load earlier messages" row), and clicking any entry expands/loads history and scrolls to it with a brief highlight.
- **Context menus**: right-click or hover `⋯` on a session for rename, export HTML / Markdown / JSON, clone as new session, or archive/restore. Session files are never deleted by archive.
- **Command palette**: press `⌘K` / `Ctrl+K` to search sessions or run quick actions (new session, open settings, toggle sidebar/panel, toggle code wrapping). Sidebar collapsed state persists across reloads.
- **Multi-session status & notifications**: sidebar dots indicate running (blue), awaiting extension input (amber), and finished-but-unread (green) sessions, with a `●` prefix when extension requests are unanswered. Background completions and pending extension requests trigger in-app toasts and browser notifications (permission requested on first send; unfocused-page completions also notify).

### Messaging & Tools

- **Optimistic send & streaming**: prompts render immediately at the bottom of the thread (auto-rollback and composer restore on failure). Assistant text/thinking deltas and tool execution updates stream live, and refreshes preserve existing messages to avoid flicker.
- **Smart scrolling**: sticks to the bottom during output unless you scroll up to read history, in which case a "Back to bottom" pill appears. Sending a message always scrolls to the bottom.
- **Queueing & interruption**: send with `Enter` (`Shift+Enter` for newline), abort with `Esc` or the stop button, switch queue mode (`steer` / `follow-up`), and view or clear queued messages. The composer placeholder makes the active mode explicit while a turn is running (`steer`: Enter interrupts and steers; `follow-up`: Enter queues the message).
- **Model, thinking & directory controls**: model and thinking-level menus pop upward above the bottom-left of the composer. New-session drafts expose directory and git branch pickers right above the input (dropdown filter, manual path saved to `localStorage` favorites, local branches or create-new-branch — branch checkout runs before the first message and aborts safely on conflicts).
- **Rich tool cards**: `edit` renders line-level diffs (additions, deletions, context) and `write` renders file previews, with `+added −removed` summaries in the header. Running tools update live (`bash` auto-expands and follows output). Click any card to inspect full output.
- **Markdown & code**: headings, lists, tables, blockquotes, and highlighted code blocks (highlight.js light theme, loaded on demand) with language labels and one-click copy. Code block auto-wrapping can be toggled in settings. Hovering a message offers copy, quote-to-composer (`> ` prefix), and bookmark actions.
- **Full pi history rendering**: renders assistant `thinking` blocks, `compaction` dividers (expandable summaries), `branch_summary`, `context_edit` markers, `custom_message` extension messages, and inline images from user/tool entries.

### Forking, Attachments & Commands

- **Edit & resend / fork**: hover a user message for **Edit & resend** (or clone from the session menu): clicking edit only fills the composer with the original text while the current message view stays untouched; the `fork` into a new branch session happens when you send, restarting from that message without modifying the original. If you edit the first user message of a session (nothing precedes the fork point), the original session is automatically deleted after your edited message is sent, so no duplicate session is left in the sidebar (if deletion fails it falls back to Archived, where it can still be restored).
- **Attachments & multimodal input**: paste or drag images into the composer (thumbnail previews, removable), or click the paperclip / drag arbitrary files. Pending attachments are kept per session, so switching sessions preserves them. Text files are inlined as `<file>` blocks, images are sent as image attachments, and other files are saved to `~/.pi/agent/pi-station-uploads/` with the path attached for the agent to read.
- **`@` file references**: typing `@` opens project file completion (`git ls-files` first, respecting `.gitignore`, falling back to directory traversal outside git repos) with arrow-key / Tab / Enter selection. Matched text files are attached as `<file name="...">` blocks (100 KB per file, 300 KB total cap; binary or oversized files keep the literal `@path`), collapsed into expandable cards in sent messages.
- **Slash commands & shell**: the `/` menu includes `/compact`, `/clone`, `/export`, and `/new` (mapped to pi RPCs), plus RPC commands returned by pi. Typing `!command` runs directly through pi's `bash` RPC (`Enter` to run, `Esc` to abort) with output recorded in the session.
- **Voice input**: click the microphone button in the composer to start recording; recognized text **appears live while you speak**, and clicking again stops and finalizes it at the cursor position. It prefers the local server's `whisper-cli` / resident `whisper-server` (whisper.cpp, offline recognition with no external network needed): run `brew install whisper-cpp` and download a `ggml-*.bin` model to `~/.cache/piweb/whisper/` (override paths with `PIWEB_WHISPER_MODEL` / `PIWEB_WHISPER_CLI` / `PIWEB_WHISPER_SERVER`); when the server is unavailable it falls back to the browser Web Speech API. The microphone requires HTTPS or localhost.

### Context & Session Runtime

- **Context popover**: click **Context XX%** below the composer (computed locally from JSONL for instant display) to view token input/output/cache/cost stats, run **Compact** with an optional focus instruction, and toggle auto-compaction / auto-retry. Compaction progress and results stream via `compaction_start` / `compaction_end`. Right after compaction (when pi's RPC reports `tokens: null` before the next assistant response), the meter falls back to a JSONL estimate of the effective context — the compaction summary plus kept entries from `firstKeptEntryId` plus subsequent messages — instead of showing an empty/zero value.
- **Per-session runtime menu**: **Runtime** (or the "Current session" settings tab) adjusts steering/follow-up delivery modes, auto-compaction, and auto-retry for the live session over RPC without writing `settings.json` (resets to defaults in new sessions). Automatic retries are surfaced in the thread with a stop-retry control.
- **Idle host recycling**: RPC hosts idle for 10 minutes are cleaned up automatically.

- **Temporary side-chat tabs** (the "+" button in the main window tab bar, or "New side chat" in `⌘K`): a read-only temporary branch forked from the current session (inherits the current branch history with a boundary notice), stored in a separate directory so it never changes the main session, never shows up in the sidebar, and does not affect the main session's context; falls back to an empty temporary session when the current session has no saved history yet; supports multiple tabs (each an independent temporary branch, switching tabs keeps them running), streaming replies, collapsible thinking, tool chips, and Stop; closing a tab or switching main sessions cleans up its temporary session.

### Context Panel (Right Sidebar)

- Reads the real project directory tree, Git status, and Git diffs, with a file viewer supporting content / per-file diff switching and "edited files in this turn" shortcuts.
- Embedded **Terminal** (xterm.js + node-pty) launched lazily in the session's working directory: interactive login shell, resize handling, Restart and Clear controls.
- **PTY persistence & auto-reconnect**: closing the browser, switching sessions/panel tabs, refreshing, or dropping the network (or tunnel) does **not** kill the shell. Detached PTYs stay alive for 30 minutes by default (`PIWEB_TERMINAL_IDLE_MS`); reconnecting reattaches by terminal ID and replays a screen snapshot after `ready` with exponential backoff (1s–15s), so your terminal output is back in place.
- **Explicit lifecycle**: `kill` destroys the PTY; **Restart** restarts the shell on the same terminal record (never spawning duplicate shells); resize is broadcast to other attached viewers; exited terminals are cleaned up after 10 minutes; capacity limits (32 idle / 64 total) protect long-running machines. Terminals work over the Radius tunnel for the device owner and are hard-blocked for read-only visitors.

### Settings & Management

Open via the sidebar **Settings** button or `⌘,` / `Ctrl+,`. The dialog supports direct URLs (`/settings/<tab>`) and opens as a full-screen page on phones. Top-level tabs: **General / Models / Subagents / MCP / Skills / Plugins / Remote** (scrolling horizontally on narrow screens).

- **General tab**:
  - **Interface group**: settings search box, sidebar width, default directory for new sessions, favorite directories, code block auto-wrapping, and a keyboard-shortcut reference (`localStorage`).
  - **pi `settings.json` editor**: user-level `~/.pi/agent/settings.json` and project-level `<cwd>/.pi/settings.json` scopes, with trust status from `trust.json` and project-scope restrictions on user-only keys. Groups cover Session, Tools and Advanced settings.
  - Every field shows its description, live source / effective value, and a modified indicator dot; configured fields offer **Clear** to revert to inheritance/default. Default tools use `+/-` chip semantics; dropdowns use the shared floating `SettingSelect` style.
  - **Diff confirmation & backups**: saving previews a field-by-field diff (old → new). Writes are atomic, preserve unknown keys and `$schema`, keep a `.bak` backup, and detect external edits via `mtime`. **Restore backup** previews differences before overwriting.
  - **Restart prompts**: after saving you are prompted to restart RPC hosts for the chosen scope (user-level can restart all hosts with one click; running sessions require a second confirmation; draft session hosts are left untouched).
- **Management panels** share a consistent toolbar + list + detail layout (stacking vertically on narrow screens):
  - **Models**: manages providers and models — custom providers from `models.json` and built-in providers from pi's `models-store.json` catalog cache (read-only) are listed together, showing context window, max output, thinking/image support, pricing, and API key status, with validated JSON editing, `.bak`, and `mtime` conflict detection. Each model has a switch, with bulk **Enable all / Disable all** actions globally and per provider; disabled models are hidden from the model picker (grouped by provider, with single-line name and id rows) without modifying `models.json` (stored in `pi-station-disabled-models.json`). The model and thinking level used by new sessions are decided by pi's own rules (piweb only shows the session's actual state and lets you switch it below the composer at any time).
  - **Subagents**: aggregates user (`~/.pi/agent/agents`), project (`.pi/agents`), and installed-package agents; create, edit, and delete user/project Markdown definitions with frontmatter `name` / `description` validation.
  - **MCP**: reads/writes user `~/.pi/agent/mcp.json` and project `.pi/mcp.json`; add (stdio/http), enable/disable, configure tool exposure, remove, or edit the full JSON file.
  - **Skills**: aggregates user (`~/.pi/agent/skills`, `~/.agents/skills`), project (`.pi/skills`), and package skills with keyword and source filters, `SKILL.md` preview, and create/edit/delete for user and project skills.
  - **Plugins**: manages `settings.json` `packages` (npm / git / local packages with version, install status, and resource counts, plus add/remove) and local extensions under `~/.pi/agent/extensions`.
  - Panel footers offer **Refresh** and **Restart all RPC hosts** (skipping draft sessions) to apply model / MCP / skill / plugin changes.

### Remote Access & Radius Account (Optional)

![piweb Remote settings panel with QR sign-in and watch sharing](https://xintrace.github.io/piweb/screenshots/remote-panel.webp)

piweb runs in **pure local mode by default**: it binds `127.0.0.1:30142`, never contacts any cloud, never shows login prompts, and works identically to a local-only install until you opt in to Radius.

- **Account footer menu (bottom-left sidebar)**:
  - Signed out: shows **Settings** with a `Not signed in` badge; its menu offers **Sign in to Radius** and regular **Settings**.
  - Signed in: shows your avatar, display name and remote status (`Remote access enabled` / `Remote connecting…` / `Remote access off`); its menu offers **Settings (`⌘,`)**, **Remote & devices** (with live status), **Copy remote open link** (when online — generates a one-time grant link and copies it), **Copy my invite card** (copies a text card with your name and `usr_…` ID for others to allowlist), and **Sign out of Radius** (returns to local mode without affecting local sessions or pi config).
- **Sign in to Radius** (**Settings → Remote** at `/settings/remote`): supports browser OAuth (PKCE loopback callback on `127.0.0.1:1456`, automatic port-0 fallback; callback page reads **“Pi Web sign-in successful”**) and device-code sign-in (shows a user code + verification link). Tokens live locally in `<agentDir>/piweb-radius.json` (mode `0600`) with automatic refresh and are never sent to browsers. Your display name is looked up from the Radius organization member record (falling back to your principal ID).
- **Enable remote access to this machine**: turn on **Remote access to this machine**. piweb opens an outbound `wss://` host tunnel (`pi-server.host.v6` protocol, HTTP credit flow control, 20s heartbeat / 60s liveness timeout, backoff reconnect and `replace=1` handling) to Radius's relay — no public IP or port forwarding needed. When **Online**, the public origin `https://<id>.rdtun.com` is shown with Copy / Open buttons. Tunnel requests have their `Host`/`Origin` rewritten to loopback (so piweb's `Origin` checks stay enabled), external cookies stripped (except a strictly validated `piweb_watch`), and are authenticated by a random per-process secret header.

#### Three ways devices get in (and what each can do)

1. **Your own phone / second computer (full control, including terminal)**:
   - In **Settings → Remote → My device sign-in via QR code (with terminal, for your devices only)**, click **Show sign-in QR code / link**. The QR encodes a Radius `/open` grant URL and **refreshes automatically every 40 seconds**, because official grant URLs expire in ~60 seconds.
   - Scan with your phone's **native Camera** (avoid WeChat's built-in browser, which can mishandle `Partitioned` cookies). Opening the grant URL sets Radius's 12-hour `__Host-pi_cortex` cookie (`HttpOnly; Secure; SameSite=None; Partitioned`).
   - **Security warning**: a device signed in this way becomes **you (the owner)** with full access including terminal — only scan on devices you own. Without a valid Radius login cookie, opening the bare `https://…rdtun.com` URL returns `401` at the gateway.
2. **Read-only watch links — `Share with others (read-only watch)` (for friends)**:
   - Pick a session, a TTL (**1h / 24h / 3d / 7d**) and a URL base (**Radius public URL** or **Local / LAN address**), then click **Generate & copy watch link**. Recipients open `/watch/<token>` — a dedicated minimal page that never mounts the main `App` and sends `Referrer-Policy: no-referrer`. They see the conversation, live text/thinking overlay and tool progress — they **cannot send prompts, steer, edit settings, view other sessions, or open a terminal**.
   - **Hard server-side sandbox**: requests carrying a watch credential (the `piweb_watch` cookie — scoped to `Path=/api/watch` so it never interferes with the owner's own tabs on the same origin — an `x-piweb-watch` header, or `?ticket=`) can only reach `/api/watch/*`; every other `/api/*` route returns `403 WATCH_ONLY` and the terminal WebSocket rejects them. Even hand-crafted requests with a watch cookie cannot escape. The session file always comes from the server-side link record, never from a client parameter.
   - **Token & ticket auth**: raw link tokens are only stored as SHA-256 hashes in `<agentDir>/piweb-watch-links.json` (atomic `0600` writes), so links survive server restarts. After redeeming the link token, the page uses an explicit session ticket (header + SSE `ticket` query param) so streaming works even through tunnels that strip cookies.
   - **Live viewer count & instant revoke**: the share card refreshes every 2 seconds to show `● N watching` (counted from active SSE viewers). Revoking a link immediately invalidates its sessions and connected viewers' pages show that the share was revoked.
   - **Radius invite link (default, no viewer account needed)**: when signed in to Radius and remote access is online, the share panel builds links from the invite address returned in the Radius handshake (`https://radius.earendil.com/j/<handle>/<token>`). Recipients can either "Sign in with Radius" or click "Continue without an account" to watch immediately — no allowlist entry is needed beforehand. Account-less viewers enter as a Radius admission (guest): the server binds each admission to its watch link and reports it via `PUT /v1/servers/:id/access`; revoking or expiring the link drops the admissions and closes their channels. Non-owner principals are still forced into the read-only sandbox by piweb itself.
   - **Radius public direct URL (legacy-gateway fallback)**: when the handshake gives no invite address, links fall back to `https://<id>.rdtun.com/watch/<token>`, which the Radius gateway protects with an allowlist — add the friend's Radius user ID (`usr_…`) or pick them from **organization members** in **People allowed through public gateway (allowlist)** (collapsed at the bottom of the card), otherwise they are blocked by the gateway's refusal page. The allowlist is reported to Radius and enforced locally on every incoming tunnel channel; removing someone immediately closes their active channels.
   - **Local / LAN address**: works without Radius accounts. Only reaches devices that can reach your listening address — to open it to your LAN, start piweb with `-H 0.0.0.0` (or `PIWEB_HOST=0.0.0.0`) and share `http://<your-LAN-IP>:30142/watch/...`.
3. **Control someone else's computer — `Devices shared with me (outgoing)`**:
   - Lists machines shared with your Radius account (`GET /v1/pi/servers?kind=pi`), distinguishing your own devices from ones shared with you. Click **Connect** to request an `/open` grant URL from Radius and open it in a new tab (only trusted targets are opened: `https:` or loopback `http:`, on your current origin, `*.rdtun.com`, or `radius.earendil.com`). Sessions, files and terminals all execute on **their** machine; your local Remote switch does not need to be on.

- Environment overrides for Radius & terminals: `PIWEB_RADIUS_GATEWAY` (default `https://radius.pi.dev`), `PIWEB_RADIUS_SHELL` (official shell entry URL), `PIWEB_RADIUS_BRIDGE` (default `pi-host`; empty string omits the `bridge` query param), `PIWEB_RADIUS_PRODUCT` (default `pi-roam`), `PIWEB_TERMINAL_IDLE_MS` (default `1800000`). Note that Radius Roaming is an alpha service and its host protocol may evolve.

### Performance & Runtime Hardening

- Heavy UI (settings, terminal, file viewer, syntax highlighting) is code-split and loaded on demand.
- JSON and static responses are gzip-compressed when the client supports it; session detail responses carry `ETag` and answer `304 Not Modified`; session images are cached immutably.
- Session parsing cache is bounded by total byte size; session lists are computed concurrently.
- All `/api/*` requests and the terminal WebSocket validate `Origin`/`Host` (loopback or same-origin only) and JSON endpoints require `application/json`; malformed URL encoding returns `400` instead of crashing the server. Render errors are isolated by an error boundary.

### Extension UI Bridge

Handles pi extension fire-and-forget UI methods inline: `notify` → toast, `setStatus` → status bar, `setWidget` → text block, `setTitle` → title, and `set_editor_text` → composer prefill. Interactive `confirm` / `select` / `input` / `editor` requests render inline above the composer, persist per session across reloads (replayed by the server), and surface as amber waiting dots in the sidebar.

## Project Structure

```
server.mjs                Pure Node HTTP server: routing, security checks, RPC hosts, SSE & static serving
server/
  session-shapes.mjs      Session JSONL → summary/detail/context-token shapes
  terminal.mjs            PTY hub: create, attach/replay snapshot, keepalive TTL, restart & kill
  watch-share.mjs         Read-only watch links (hash storage, redeem, tickets, SSE viewer count)
  radius-oauth.mjs        Radius OAuth PKCE + device-code flows and token refresh
  radius-remote.mjs       Radius session, access allowlist, HostLink lifecycle & /api/remote APIs
  relay/                  Official v6 relay client adapted for Node: protocol, host-link, http & ws channels, headers
src/
  App.tsx                 Layout and application state
  main.tsx                Router entry: /settings/<tab> vs standalone /watch/<token> vs main App
  api.ts                  fetch / SSE hooks and RPC wrappers
  messages.ts             Session entries → UI message model
  outline.ts              Session outline & navigation rail clustering
  types.ts                Data types
  i18n.ts, i18n-core.ts   Locale state + pure i18n core (language tags, lookup, server errors)
  i18n-en.ts, i18n-zh-tw.ts, i18n-ja.ts, i18n-ru.ts  Translation dictionaries (zh-TW / en / ja / ru)
  styles.css              All styles (no CSS/UI framework)
  hooks/
    useRemote.ts          Shared Radius remote status store (useSyncExternalStore + single SSE)
  components/
    Sidebar.tsx           Project-grouped session sidebar
    AccountFooter.tsx     Bottom-left account / Radius menu
    ChatThread.tsx        Message stream, tool cards, bookmark bar, conversation outline rail
    SessionBranchMenu.tsx Branch switcher dropdown attached to the main session title
    Composer.tsx          Prompt editor, attachments, @ mentions, / and ! commands
    ContextMeter.tsx      Context usage popover and compaction controls
    ContextPanel.tsx      Right-hand Files / Diff / Terminal panel
    SideTabSessions.tsx   Multi-tab side chat container inside the main window tab bar
    SideChat.tsx          Single side chat tab (temporary branch of the current session)
    TerminalPane.tsx      Embedded xterm.js + node-pty terminal pane with reconnect & snapshot restore
    FileViewer.tsx        File content and single-file diff viewer
    SettingsDialog.tsx    Unified settings and management dialog
    RemoteSettings.tsx    Settings → Remote cards (account, tunnel/QR, watch links, devices)
    WatchPage.tsx         Standalone read-only session watch page (/watch/<token>)
    ManagePanels.tsx      Model / Subagent / MCP / Skill / Plugin panels
    SessionRuntimeMenu.tsx  Per-session RPC runtime controls
    CommandPalette.tsx    ⌘K command palette
    ErrorBoundary.tsx     Render error isolation
  export.ts               Markdown / JSON session export helpers
test/                     Node test runner tests (messages, security/ETag, terminal persistence, watch sandbox, relay/OAuth)
```

## Development

```bash
npm run dev        # Vite dev server (proxying /api to 30142)
npm run dev:api    # Node API server
npm run typecheck  # tsc --noEmit
npm run lint       # Biome lint
npm run test       # Node test runner (requires Node 22.6+ for TS stripping)
npm run build      # Production build
```

## Known Limitations

- **Shared session files**: do not send messages to a session currently being used by another pi process (such as a local TUI or pi-web instance). Each piweb RPC host is a separate `pi` process that writes to the same session JSONL file.
- **Terminal access**: the embedded terminal uses a local PTY on the machine running piweb and defaults to `$SHELL` (or `/bin/zsh` on macOS) as a login shell. Locally it is limited to loopback (`127.0.0.1`); over a Radius public tunnel only the owner (or a device signed in via the owner QR code) can use terminals — non-owner tunnel principals and watch links are always refused by the server. Idle detached shells are terminated after `PIWEB_TERMINAL_IDLE_MS`.
- **Multi-window viewing**: opening the same live session in another tab or window restores streaming text and thinking snapshots from the server's `liveTurn` cache when switching back to it.
- **Language**: UI strings are Chinese-keyed with dictionaries for Traditional Chinese, English, Japanese, and Russian. The interface follows the browser language by default (zh-CN / zh-TW / en / ja / ru, falling back to Simplified Chinese) and can be switched in settings; the choice is stored per browser.
