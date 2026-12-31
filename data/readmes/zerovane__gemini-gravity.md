# gemini-gravity

**English** · [简体中文](./README.zh-CN.md) · [Website](https://zerovane.github.io/gemini-gravity/) · [Latest Release](../../releases/latest) · [CI Runs](../../actions) · [MIT License](./LICENSE)

> **Give Gemini for macOS real local gravity** — hash-verified atomic file patching, persistent PTY sessions past the 25-second timeout, a `<1ms` local `stdio` & remote HTTP/SSE MCP hub, and a compaction-proof dual bridge in one **~7 MB zero-dependency Go binary**.

<p align="center">
  <img src="./assets/terminal-demo.svg" width="100%" alt="gemini-gravity macOS terminal workflow demo — sub-millisecond local and remote MCP hub, persistent PTY past 25s timeout, and SHA-256 hash-verified atomic patch and undo">
</p>

**Gemini for macOS** supports local `stdio` MCP servers, which makes it tantalizingly close to a native coding agent. In real engineering sessions, however, five walls hit fast: **App Sandbox `Operation not permitted` errors (`status 126`)**, a **~25-second hard tool timeout** that kills builds and tests, **long-chat Context Compaction** silently dropping custom MCP tools, **cold-start & RAM bloat** when mounting multiple Node/Python MCP servers, and **blind full-file overwrites**.

**`gemini-gravity`** solves all five with one lightweight binary and a user-level `launchd` host-bridge daemon — no public tunnels, no Docker, no Node/Python runtime required.

## Try It in 30 Seconds

### Option 1: Homebrew (Recommended, No Go Required)

```bash
brew tap zerovane/tap && (brew trust zerovane/tap 2>/dev/null || true)
brew install zerovane/tap/gemini-gravity && brew services start gemini-gravity
```

### Option 2: Build & Install from Source (Go 1.23+)

```bash
git clone https://github.com/zerovane/gemini-gravity.git
cd gemini-gravity
./scripts/install.sh
```

### Option 3: Prebuilt Release Bundle (No Go Required)

1. Download `gemini-gravity-<version>-darwin-arm64.tar.gz` (Apple Silicon) or `amd64` (Intel) from **[Releases](../../releases/latest)** and extract it.
2. Double-click **`Install-Gemini-Gravity.command`** (or run it in Terminal). It installs `~/.local/bin/gemini-gravity` (`ggrav`), signs the binary for stable macOS TCC permissions, starts the `launchd` daemon (with the resident local console — double-click **`Open-Gravity-Console.command`** or run `ggrav ui` anytime), and runs `ggrav doctor`.

### Connect to Gemini for macOS

1. **Gemini Settings → Connectors → Custom Apps → Local MCP**
   - **Name**: `gemini-gravity`
   - **Command** *(Homebrew on Apple Silicon)*: `/opt/homebrew/opt/gemini-gravity/bin/gemini-gravity --transport stdio` *(Intel Homebrew: `/usr/local/opt/gemini-gravity/bin/gemini-gravity --transport stdio`; Script/Bundle install: `~/.local/bin/gemini-gravity --transport stdio`)*
2. **Gemini Settings → Skills** → Import `SKILL.md` *(Homebrew: `/opt/homebrew/opt/gemini-gravity/share/gemini-gravity/skills/gemini-gravity/SKILL.md`; Source/Bundle: `skills/gemini-gravity/SKILL.md`)* to enable the high-density **Explore → Plan → Batch Atomic Patch → PTY Verify** workflow.

## Before vs. After

| Real Pain in Gemini for macOS | Raw Local MCP / Connected Folders | With `gemini-gravity` |
| :--- | :--- | :--- |
| **macOS Sandbox (`status 126`)** | Child MCP processes inherit App Sandbox restrictions and fail on developer paths | Thin sandbox-safe `stdio` shim bridges to a user-owned `launchd` daemon; TCC-stable code signing remembers `~/Documents` access across upgrades |
| **~25s Hard Tool Timeout** | `go test`, `npm run build`, or slow `git` calls get severed mid-flight | `18s` sync PTY window (`23s` slow lane) finishes most builds in 1 step; longer runs auto-promote to persistent PTYs (`21s` `write_stdin` + live leaf PID) |
| **Turn Step Wall & Compaction Amnesia** | Hitting ~25–30 steps aborts a turn; compaction drops custom MCPs & mid-task progress | Step-18 watermark warning + local `checkpoint.json` auto-injected on Step 1 of the next turn + `0700` FIFO bridge (zero external API tokens) |
| **Local & Remote MCP Sprawl** | Mounting 7–10 `stdio` MCPs cold-spawns runtimes; remote HTTP/SSE MCPs aren't supported natively | Symlink `~/.claude.json`: `<1ms` search across 300+ local/remote tools, auto-inlined `inputSchema` when `<=5` match, macOS system proxy & idle eviction |
| **Serial Edits & Rollbacks** | Per-file reads/edits burn 10+ steps; full-file overwrites risk losing code | `grep_files` emits inline `file_hash`, `read_file` batches 20 files, and `apply_patch` runs transactional `files_json` + inline `verify_cmd` (`rollback_on_fail`) |
| **Noisy Logs & Black-Box State** | Passing test boilerplate & ANSI/`\r` progress bars flood context and trigger early compaction | Smart log dehydration folds passing boilerplate (keeping 100% of warnings & error hunks) + resident local console (`ggrav ui`) |

## Three Workflows That Change Daily Use

### 1. Reuse Your Existing Claude Code / Cursor MCP Ecosystem in `<1ms`

Already have local `stdio` and remote Streamable HTTP / SSE MCP servers (like `github`) configured in `~/.claude.json` or `mcp.json`? Symlink it once:

```bash
ln -sf ~/.claude.json ~/.gemini-gravity/mcp.json
ggrav call hub_list '{"refresh":true}'
```

- **Zero cold-start tax**: Tool schemas are cached on disk (`~/.gemini-gravity/cache/mcp_tools.json`). Even with **200+ tools across 8+ servers**, `hub_list` returns a compact overview or keyword `query` match in **`< 1ms`** without spawning a single child process.
- **Unified local & remote transports**: Supports local `stdio`, modern Streamable HTTP (`2025-03-26`+), and Legacy HTTP+SSE (`2024-11-05`) with automatic protocol negotiation, `Mcp-Session-Id` 404 recovery, macOS system proxy (`scutil --proxy`) awareness, and automatic login-shell `${ENV_VAR}` resolution under `launchd`.
- **Self-cleaning lifecycle**: Servers connect lazily on first `hub_call`, auto-respawn if a process crashes, surface sanitized `[stderr]` tracebacks on startup failures, and clean up (`-PGID` / `HTTP DELETE`) after idle TTL (default 10 min).

### 2. Run Long Builds, Dev Servers & Slow Network Tasks Past the 25s Wall

Commands that finish within 18 seconds (configurable up to 20s) return synchronously in one step with passing boilerplate smartly dehydrated. Longer builds, test suites, or dev servers seamlessly promote to stateful background PTY sessions:

```text
session_id: pty_4 | status: running | exit_code: 0 | cursor: 1420
(promoted to async background PTY — call write_stdin with session_id and cursor to continue)
```

If a command goes silent (for example, a stalled proxy upload or a slow compile), `write_stdin` automatically attaches a live subprocess snapshot on timeout instead of leaving the agent guessing:

```text
session_id: pty_4 | status: running | exit_code: 0 | cursor: 1420
(no new output after 15s — active: pid=48210 cpu=0.2% mem=18.0MB elapsed=01:42 cmd="git-remote-https origin ...")
```

### 3. Atomic Multi-Hunk Patching with Instant Snapshot Rollback

Every edit verifies the exact 12-character SHA-256 prefix (`file_hash`) from `read_file`, writes via `temp -> fsync -> chmod -> rename`, and records a lightweight single-file snapshot:

- **Never clobber concurrent edits**: Stale `file_hash` values fail fast before touching disk.
- **Multi-hunk in one round-trip**: Pass `edits_json` to update multiple non-contiguous blocks atomically.
- **One-step undo & snapshot history**: `undo_patch` restores the exact prior bytes by `snapshot_id`, or lists recent snapshots when `snapshot_id` is omitted.

## Architecture

```mermaid
flowchart TB
    G["Gemini for macOS (Local MCP + Custom Skill)"] -->|"Primary: Concurrent stdio JSON-RPC (Zero HOL Blocking)"| S["gemini-gravity --transport stdio"]
    G -.->|"Compaction Fallback: Sandboxed client:run_command"| F["/tmp/gemini-gravity-UID/ggrav call (0700 Named Pipe)"]
    S -->|"Multiplexed Unix Socket (0600)"| D["gemini-gravity daemon (launchd Host Bridge)"]
    F -.->|"Kernel FIFO Event Wakeup (~1-2ms)"| D
    D --> P["Policy Guard (Symlink-Resolved Roots / Command Denylist / 10 MiB Rotated audit.jsonl)"]
    P --> FS["Explorer & Atomic Writer (tree / rg / read / hash-checked patch / snapshot revert)"]
    P --> PTY["Persistent PTY Pool (2MB Ring Buffer / PYTHONUNBUFFERED=1 / Active Subprocess Snapshot)"]
    P --> HUB["Unified Local stdio & Remote HTTP/SSE MCP Hub (mcp.json / <1ms Schema Cache / System Proxy / Idle Reap)"]
```

### Measured Footprint on Apple Silicon

- **Binary size**: `~7 MB` static Go binary (`CGO_ENABLED=0`, zero external dependencies, full TLS/HTTP2 + PTY stack)
- **Cold start (`stdio` shim)**: `< 10 ms`
- **Fast-lane tools (`list_dir`, `read_file`, `hub_list`)**: `P99 < 20 ms`
- **Atomic patch + snapshot (`apply_patch`)**: `P99 < 30 ms`
- **Idle daemon footprint**: `< 25 MB` RAM, `0%` CPU (pure kernel event/pipe waits)

## Why Exactly 12 Flat-Schema Tools?

Dumping dozens of deeply nested schemas into an LLM context degrades tool-selection accuracy and accelerates context compaction. `gemini-gravity` keeps its top-level surface fixed at **12 flat, orthogonal tools** while routing unlimited downstream MCP tools behind `hub_list` / `hub_schema` / `hub_call`:

| Tool (Codex-Aligned) | Lane | Hint | Purpose (Legacy Alias Preserved) |
| :--- | :--- | :--- | :--- |
| `list_dir` | Fast | `readOnly` | Compact directory tree skipping `.git`, `node_modules`, and build folders (`list_dir`) |
| `grep_files` | Slow | `readOnly` | Ripgrep search (`pattern`, `include`, `context_lines`) returning inline `file_hash` per matched file (`grep_files`) |
| `read_file` | Fast | `readOnly` | Single-file, `outline: true` AST/structural `[Lstart-Lend]` symbol outliner, or 20-file `paths_json` batch reader + image auto-routing (`fs_read`) |
| `view_image` | Fast | `readOnly` | Load local `.png`/`.jpg`/`.gif`/`.webp` images (up to 8 MiB) as native multimodal MCP image blocks with dimensions |
| `git_status_diff` | Fast | `readOnly` | Concise `git status --short` plus working-tree, `--cached`, `stat_only`, or single-file `target` diff |
| `apply_patch` | Fast/Slow | Write | 5-tier fuzzy/line-number-stripping patcher + nearest-context miss hints + `dry_run` + Codex `*** Begin Patch` + inline `verify_cmd` (`writer_patch`) |
| `undo_patch` | Fast | Write | Change Time Machine: restore single/batch `snapshot_id` or manage compaction-proof checkpoints (`undo_patch`) |
| `exec_command` | Slow | Exec | `120x40` macOS PTY protected by kernel Seatbelt (`sandbox-exec`) write-fence (`18s`–`20s` sync window) (`term_run`) |
| `write_stdin` | Slow | Exec | Unified Codex PTY interaction: pass `chars` for stdin, omit `chars` to poll up to `20s` (`cursor` + leaf PID), or `signal` `CTRL_C`/`STOP` (`write_stdin`, `term_input`) |
| `hub_list` | Fast | `readOnly` | `<1ms` zero-model tokenized BM25 search across local `stdio` & remote HTTP/SSE MCP tools; auto-inlines `inputSchema` when `<=5` match |
| `hub_schema` | Fast | `readOnly` | Fetch full JSON input schema on demand for a single `server.tool` |
| `hub_call` | Slow | Exec | Invoke downstream local `stdio` or remote HTTP/SSE MCP tools (auto-attaches cached `inputSchema` on arg errors) |

## Zero-Restart Configuration & CLI

All runtime state lives under `~/.gemini-gravity/` (`0700`). Both **`config.json`** and **`mcp.json`** (including symlinked files) **auto-reload on `mtime` changes** — edit and save without restarting the daemon:

- **`~/.gemini-gravity/config.json`**: `allowed_roots` (defaults to `~/Documents` and `~/Projects`), `deny_path_patterns`, `deny_command_patterns`, payload caps, and lane timeouts.
- **`~/.gemini-gravity/AGENTS.md`** *(optional)*: Global instructions auto-injected once per active session (or whenever edited on disk, redacted & capped at 8 KiB) — symlink `ln -sf ~/.codex/AGENTS.md ~/.gemini-gravity/AGENTS.md` to share one global rule file across Codex, Claude Code, and Gemini.
- **`~/.gemini-gravity/mcp.json`**: Standard `mcpServers` format:

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"],
      "idleTimeoutSec": 300
    }
  }
}
```

Handy CLI commands (`~/.local/bin/ggrav` or `/tmp/gemini-gravity-$(id -u)/ggrav`):

```bash
ggrav setup                                    # Auto-discover workspace folders, copy MCP command & open console
ggrav allow ~/Downloads                        # Live hot-grant folder access to policy guard & Seatbelt fence
ggrav ui                                       # Open 127.0.0.1 two-layer calm console (+ Developer Mode switch)
ggrav logs -f                                  # Stream real-time sanitized tool calls & batch step savings
ggrav doctor                                   # Health check for socket, FIFO bridge, roots & hub
ggrav status                                   # Live daemon uptime, active PTYs & running MCP count
ggrav tools                                    # List all 12 built-in tools
ggrav call list_dir '{"path":"~/Documents"}'    # Direct CLI / sandbox-fallback tool invocation
ggrav reload                                   # Force immediate config & hub cache reload
ggrav uninstall                                # Remove daemon & binaries (add --purge to delete ~/.gemini-gravity)
```

## Security & Privacy by Default

- **Symlink-Resolved Root Containment**: Every path passes through `EvalSymlinks` (including missing leaf paths) and must reside inside `allowed_roots` across both Unix Socket and FIFO transports.
- **Sensitive Credential Shield**: `.env*`, `.ssh`, `.aws`, `.gnupg`, `*.pem`, `*.key`, `id_rsa`, and `id_ed25519` are blocked by default.
- **Destructive Command Guard**: Rejects `sudo`, `rm -rf /`, `git push --force`, `curl | sh`, `mkfs`, and `dd if=` at the policy layer.
- **Hardened `/tmp` Fallback Directory**: `/tmp/gemini-gravity-<uid>` enforces `Lstat` non-symlink checks, strict current-UID ownership, and `0700` permissions (the `tmux` security model).
- **Redacted, Size-Bounded Audit Log**: Tool calls are logged to `~/.gemini-gravity/logs/audit.jsonl` with automatic 10 MiB rotation and regex masking for Bearer tokens, API keys, GitHub PATs (`ghp_*`, `github_pat_*`), and URL basic-auth credentials.

## Community & Acknowledgments

Thanks to the [LINUX DO](https://linux.do/) community for feedback, discussions, and open-source support.

## License & Disclaimer

Released under the [MIT License](./LICENSE).

`gemini-gravity` is an independent community open-source project and is not affiliated with, endorsed by, or sponsored by Google LLC. Gemini and macOS are trademarks of their respective owners.
