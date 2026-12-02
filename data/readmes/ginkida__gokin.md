![Gokin](https://minio.ginkida.dev/minion/github/gokin.jpg)

<p align="center">
  <a href="https://github.com/ginkida/gokin/releases"><img src="https://img.shields.io/github/v/release/ginkida/gokin" alt="Release"></a>
  <a href="https://github.com/ginkida/gokin/stargazers"><img src="https://img.shields.io/github/stars/ginkida/gokin" alt="Stars"></a>
  <a href="https://github.com/ginkida/gokin/releases"><img src="https://img.shields.io/github/downloads/ginkida/gokin/total" alt="Downloads"></a>
  <a href="https://github.com/ginkida/gokin/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ginkida/gokin" alt="License"></a>
  <img src="https://img.shields.io/badge/Go-1.25+-00ADD8?logo=go" alt="Go Version"></p>

<p align="center">
  <img src="https://minio.ginkida.dev/minion/github/gokin-demo.gif" alt="Gokin Demo" width="800">
</p>

<h3 align="center">AI-powered coding agent for your terminal<br>GLM · DeepSeek · Ollama — 100% open source</h3>

<p align="center">
  <a href="#installation">Install</a> •
  <a href="#quick-start">Quick Start</a> •
  <a href="#why-gokin">Why Gokin?</a> •
  <a href="#features">Features</a> •
  <a href="#providers">Providers</a> •
  <a href="#configuration">Config</a> •
  <a href="#contributing">Contribute</a>
</p>

---

## Why Gokin? <a id="why-gokin"></a>

Most AI coding tools are closed-source, route your code through third-party servers, and give you zero control over what gets sent to the model. Gokin is different: **a fast, secure, zero-telemetry CLI where your code goes directly to the provider you chose — and nothing else leaves your machine.**

Three providers, one interface: **GLM (default), DeepSeek** (via Anthropic-compatible APIs) and **Ollama** (fully local). Secrets and credentials are automatically redacted before reaching any model, TLS is enforced on every connection, and no proxy or middleware ever touches your data.

| | Gokin | Claude Code | Cursor |
|---|-------|-------------|--------|
| **Price** | Free → Pay-per-use | $20+/month | $20+/month |
| **Providers** | 3 (GLM, DeepSeek, Ollama) | 1 (Claude) | Multi |
| **Offline** | Ollama | — | — |
| **Tools** | 59 built-in + MCP | ~30 | ~30 |
| **Agents** | 5 parallel, shared memory | Basic | — |
| **Direct API** | Zero proxies | Yes | Routes through Cursor servers |
| **Security** | TLS 1.2+, secret redaction, sandbox, 3-level permissions | Basic | Basic |
| **Open Source** | Yes | — | — |

**Choose your stack:**

| Stack | Cost | Best For |
|-------|------|----------|
| **Gokin + GLM Coding Plan** | Subscription | **Default** — GLM-5.3-Flash, 1M context, low/high/max reasoning and native image input |
| **Gokin + DeepSeek** | Pay-per-use | 1M context, reasoning, implicit prompt caching |
| **Gokin + Ollama** | Free | Privacy, offline, no API costs |

Automated tests exercise provider protocol handling. Live model availability and quota limits depend on your account.

Claude Code replacement work is tracked in the [compatibility matrix](evals/compatibility/claude-code.json),
with implementation evidence, open gaps and acceptance results. The
[hook event inventory](evals/compatibility/hooks-events.json) records current parser
coverage separately from full lifecycle compatibility. Live coding quality,
SDK/IDE integration and remote execution still require additional work and acceptance.

`/compact [instructions]` supports Claude `PreCompact` and `PostCompact` settings
hooks for model-backed full and incremental summaries. A blocking pre-hook stops
the model request; successful pre-hook output guides the summary. Post-hooks receive
the generated summary after the history commit. Cancellation and session changes
discard stale results. Emergency hard truncation also honors `PreCompact`;
refusing context-limit recovery preserves the original API error without retry.
API overflow recovery first attempts a model-backed summary using pre-hook guidance;
success emits `PostCompact` and permits one retry with the compacted history. A
failed or non-reducing summary can fall back to hard truncation without rerunning
the pre-hook. Hard truncation generates no summary or `PostCompact` event. Idle
compaction and live-model recovery acceptance remain tracked gaps.

A first [official Agent SDK acceptance suite](evals/compatibility/agent-sdk.md)
covers text exchanges, sequential prompts, API errors, interruption and tool
call/result identity. With
`--verbose --output-format stream-json`, Gokin emits SDK model/history envelopes; ordinary
stream-json output retains the native event format. Tool-use/results and block stream events
are supported; text deltas buffer until a model round finishes for redaction.
SDK host permission callbacks now support one-shot allow/deny, cancellation and
validated input changes. SDK hook callbacks support PreToolUse, PostToolUse,
PostToolUseFailure, UserPromptSubmit, Stop and SubagentStop, with native policy
checks and cancellation. Embedded SDK MCP servers now use Gokin's native MCP
client and tool permissions, including host approval, timeout and cancellation.
The official SDK 0.3.327 passes local process scenarios for MCP status,
dynamic server sets, reconnection and toggling embedded servers. Other hook
events/output controls, low-latency streaming, persistent SDK permission updates
and advanced SDK MCP configuration/controls still need work.

---

## Installation <a id="installation"></a>

### One-liner

```bash
curl -fsSL https://raw.githubusercontent.com/ginkida/gokin/main/install.sh | sh
```

### From source

```bash
git clone https://github.com/ginkida/gokin.git
cd gokin
go build -o gokin ./cmd/gokin
./gokin --setup
```

### Requirements

- **Go 1.25+** (build from source)
- **One AI provider** (see [Providers](#providers) below)
- **Optional:** a recent `gopls` with MCP support for managed Go symbol
  search, references, and immediate post-edit diagnostics. Gokin detects it
  automatically and falls back to bounded AST/text search when unavailable.

---

## Quick Start <a id="quick-start"></a>

```bash
# Interactive setup — picks provider + API key
gokin --setup

# Or set an API key and go
export GOKIN_GLM_KEY="..."          # GLM Coding Plan (default)
gokin

# Other providers work the same way:
# export GOKIN_DEEPSEEK_KEY="sk-..."    # then run gokin --provider deepseek
# Ollama needs no key — just run a local model
```

Keys supplied through environment variables apply to the current process.
Saving settings, onboarding or model preferences does not copy those keys into
the configuration file or overwrite an existing saved key. Use `/login` when
you explicitly want to save credentials for later launches.

**Then just talk naturally:**

```
> Explain how auth works in this project
> Add user registration endpoint with validation
> Run the tests and fix any failures
> Refactor this module to use dependency injection
> Create a PR for these changes
```

### Automation and CI

Run one request without the TUI with `-p` (`--print`) or `--headless`.
The prompt may be positional, passed with `--prompt`, or read from stdin:

```bash
gokin -p "summarize the current repository"
gokin --headless --prompt "run the targeted tests and fix failures"
git diff | gokin -p "review this patch"
printf 'explain this panic\n' | gokin --headless

# Start the interactive TUI and immediately submit the first task.
gokin "inspect the failing tests and propose a fix"
```

For scripts, `json` emits one terminal result. `stream-json` emits newline
delimited progress records while the agent works (tool start/result, progress,
answer deltas), followed by exactly one terminal `result` record:

```bash
gokin -p "run the test suite" --output-format json
gokin -p "one-off review" --no-session-persistence
# Fast agent-worker output; retain native skills, hooks, settings and MCP.
gokin -p "apply the focused fix" --no-plugins --brief --no-self-review \
  --permission-mode acceptEdits --output-format json
gokin -p "run the test suite" --max-turns 40 --timeout 45m \
  --max-budget-usd 2.50 \
  --output-format stream-json |
  jq --unbuffered -c .

# Fast, isolated CI startup: expose only Read, Edit, and Bash and skip
# project instructions, skills, hooks, plugins, MCP, memory, custom commands,
# agent discovery, file watching, auto-resume, and update checks.
gokin -p --bare "apply the focused fix and run the targeted test" \
  --permission-mode dontAsk \
  --allowedTools "Read,Edit,Bash(go test *)"

# Capture diagnostics without contaminating stdout. An explicit file also
# implicitly enables debug mode.
gokin -p "reproduce the failure" --output-format json \
  --debug-file /tmp/gokin-debug.jsonl

# Optional category filters support positive and negative terms.
gokin --debug "api,mcp,!health"

# Validate the agent's final value locally and expose it as structured_output.
gokin -p "summarize test health" --output-format json \
  --json-schema '{"type":"object","properties":{"passing":{"type":"boolean"},"failures":{"type":"array","items":{"type":"string"}}},"required":["passing","failures"],"additionalProperties":false}'

# Read-only unattended review: omitted tools are hidden and runtime-blocked.
git diff | gokin -p "review this patch" \
  --tools read,grep,git_diff,review_changes

# Keep the normal toolkit except selected capabilities.
gokin -p "inspect the repository" \
  --disallowed-tools write,edit,delete,bash,git_commit

# Pre-approve only matching calls, without exposing tools hidden by --tools.
gokin -p "inspect status and summarize it" \
  --allowedTools "Read,Bash(git status *)"

# Keep Bash available but block outward-facing pushes at runtime.
gokin -p "prepare the release locally" \
  --disallowedTools "Bash(git push *)"

# Allow ordinary file edits without prompts, while bash/SSH/commits remain
# subject to their configured permission rules.
gokin -p "apply the requested refactor" --permission-mode acceptEdits

# Locked-down CI: explicit pre-approvals run; anything that would prompt is
# denied immediately instead of waiting for an unavailable operator.
gokin -p "verify the repository" \
  --permission-mode dontAsk \
  --allowedTools "Read,Grep,Bash(go test *)"

# Fully unattended permission prompts. This does not disable Gokin's sandbox,
# workspace boundary, command safety checks, hooks, or --tools ceiling.
gokin -p "run the approved migration" \
  --permission-mode bypassPermissions

# Start read-only planning; leaving plan mode still requires approval.
gokin -p "design the migration without applying it" --permission-mode plan

# Add a CI-specific contract without replacing Gokin's generated project,
# safety, tool, and model guidance.
gokin -p "review and verify this change" \
  --append-system-prompt "Report findings as SARIF-compatible JSON."

# Replace the generated prompt and then append a second instruction. Text and
# file variants may be combined across replace/append, but not within one role.
gokin -p "perform the requested audit" \
  --system-prompt-file ./ci/reviewer-system.md \
  --append-system-prompt-file ./ci/output-contract.md

# Give a fresh automation run a deterministic identity. The ID must be a
# canonical UUID and is refused if any persisted entry already owns it.
gokin -p "continue the CI task" \
  --session-id 67c220a6-5ba6-4d36-95bd-2df9a9f49d94 \
  --output-format json

# Detach a complete agent session. The launcher returns immediately while a
# private worker owns the session, model calls, tools, and durable logs.
gokin --bg "investigate the flaky integration test and fix it"
gokin agents
gokin agents --json --all
gokin logs 67c220a6 --follow
gokin send 67c220a6 "also verify the cancellation path"
gokin attach 67c220a6
gokin stop 67c220a6

# Branch from an existing conversation without modifying its source snapshot.
# The fork receives a fresh UUID and never inherits pending automatic retries.
gokin -p "try the alternate implementation" \
  --resume 20260730-120000-a1b2c3 --fork-session

# Long-lived JSONL session: each user record runs after the previous one.
printf '%s\n' \
  '{"type":"user","prompt":"inspect the failing tests"}' \
  '{"type":"user","message":{"role":"user","content":[{"type":"text","text":"apply the fix and verify it"}]}}' |
  gokin -p --input-format stream-json --output-format stream-json
```

Redirected stdin is bounded to 16 MiB; a live terminal is never read by
headless text mode. Stream input accepts one JSON object per line and bounds
each record to 16 MiB. User turns run in order with one history writer; the
connection can queue up to 64 user records or 16 MiB while receiving control
frames during an active turn. Event sequence numbers remain monotonic across
the connection. A failed, cancelled, timed-out, policy-blocked, malformed-input,
or unpersisted turn exits non-zero and is represented in a terminal JSON
record.

Stream input also accepts Claude SDK-style `control_request` frames with
`request_id` and `request.subtype`. Each receives a `control_response` with the
same ID, `success` plus `response`, or `error` plus an error string. Supported
requests are `initialize`, `get_binary_version`, `interrupt`, `reload_skills`
and `register_repo_root`. `interrupt` cancels the active turn and leaves the
connection available for the next one. `control_cancel_request` cancels the
matching control operation. Unknown requests return an error without becoming
model prompts. EOF drains accepted work. Pending controls are bounded to 32
requests or 16 MiB; duplicate JSON keys and in-flight request IDs are rejected.

`register_repo_root` accepts `directory` and optional `reload_claude_md`,
`reload_skills`, `reload_plugins` booleans. The resolved directory must be a
strict child of the original workspace or a launch-time `--add-dir` root.
Runtime permission grants do not widen this boundary. Duplicates, including
symlink aliases, fail without rerunning setup. Optional reloads add the root's
instructions, skills/commands and plugin/settings sources to the existing
loaders, retaining containment, workspace trust and managed policy. Successful
registration returns `directory` and any reload `warnings`; up to 128 roots
may be registered. Clear/resume drops the old conversation's registrations and
discovery roots after its SessionEnd cleanup. Bare mode rejects discovery.

Control frames use SDK envelopes. With `--verbose --output-format stream-json`,
model/tool messages also use SDK envelopes; ordinary stream-json retains Gokin's
native progress format. SDK initialization registers supported hook callbacks
through its active connection, including matcher/timeouts and `onFailure`.
Disabled hooks and managed-only policy prevent registration; `--bare` disables
these callbacks. Reinitialization revokes old callbacks and completed grants,
while connection close/interrupt cancels pending requests. Unsupported hook
events and unsupported MCP settings return explicit errors; unsupported output fields
produce hook errors governed by `onFailure`. Full Agent
SDK compatibility remains open; see the [acceptance matrix](evals/compatibility/agent-sdk.md).

SDK `initialize.sdkMcpServers` registers in-process servers through the host's
`mcp_message` control channel. Registration is an explicit session-only opt-in
when automatic MCP discovery is disabled; it does not persist config or load
project servers. Bare mode rejects this setup. Native config/plugin servers and
existing tool implementations cannot be overwritten. Host permissions receive
the real tool-use ID and MCP source metadata; parent agent IDs are not reused.
Each transport generation gets distinct wire request IDs, including cancellation,
so a delayed answer cannot satisfy a new connection's call. Reverse MCP traffic
is received during initialization without waiting for the control worker.
Closing the connection or retiring the server revokes its tools. Optional SDK
manifests currently fall back to live handshakes with `not_honoured` reported.
Per-server `timeout` and per-tool `always_ask`/`always_deny` are supported.
Required asks survive allows, session approvals and `bypassPermissions`;
`dontAsk` refuses them. An SDK `always_allow` does not grant permission.
Initialize adds restrictions; changed policies revoke pending approvals and
backend grants are one-shot and bound to the exact input. `mcpServerStatus()`
reports actual connections, server provenance and registered tool metadata,
without transport credentials. `setMcpServers()` manages the host's embedded
SDK and external stdio, HTTP and SSE servers. Unchanged external definitions keep
their connection. Changed definitions reconnect and revoke old tool approvals.
Omitting a launch-supplied external server retains it until a set explicitly
takes ownership of that name. Use `tools: []` to clear an embedded SDK policy
list. A set can replace a configured or plugin server for the current
session. Plugin reload keeps the SDK override in place. Built-in servers
and other hosts’ servers keep their names.
Local SDK startup accepts external stdio, HTTP and SSE servers through
`mcpServersDelivery: "initialize"` or `--mcp-config`.
`reconnectMcpServer()` and `toggleMcpServer()` can manage configured and
plugin servers in a local SDK process, as well as the requesting connection’s
own MCP servers. Toggling is session-only and preserves the server configuration.
Replaced connections invalidate old approvals.
Headless user records resolve slash workflows against the live skill/command
catalog after startup and reloads. Prompt submission hooks run before dynamic
shell rendering. Local commands such as `/clear` execute without a model call;
commands that require an interactive modal return an error.
`--bare` is a runtime-only, Claude-compatible isolation mode intended for CI
and one-off scripts. It constructs a physical three-tool registry (`read`,
`edit`, `bash`) and a minimal system prompt rather than constructing the full
registry and hiding it afterward, so skill/plugin constructors and project
instruction discovery never run. It also ignores saved full prompts when
resuming and sets `CLAUDE_CODE_SIMPLE=1` for Bash child processes. Provider
credentials, the sandbox, permission rules, workspace boundaries, explicit
`--add-dir`, system-prompt flags, budgets, output formats, and session saving
still work. `--tools` and deny rules may further narrow the three tools but
cannot widen them. In headless mode detached Bash remains disabled because the
process exits after the result; interactive `--bare` retains durable background
Bash task output.
`--debug [filter]` and `--debug-file <path>` write JSONL diagnostics to a file,
never to stdout. Without an explicit path, logs go to
`~/.config/gokin/debug/gokin-<timestamp>-<pid>.jsonl` (under
`XDG_CONFIG_HOME` when set). `--debug-file` takes precedence over
`GOKIN_DEBUG_LOG_FILE`, then the Claude-compatible
`CLAUDE_CODE_DEBUG_LOGS_DIR`. `GOKIN_DEBUG_LOG_FILE` names the log file itself;
`CLAUDE_CODE_DEBUG_LOGS_DIR` names a directory that receives a generated
`gokin-<timestamp>-<pid>.jsonl` file, and an explicit `--debug-file` that points
at an existing directory is treated the same way. The environment variables
select a destination but do not enable debug on their own. `GOKIN_DEBUG_LOG_LEVEL` and
`CLAUDE_CODE_DEBUG_LOG_LEVEL` accept `verbose`, `debug`, `info`, `warn`, or
`error`. Files are created with mode `0600`, rotate after 10 MiB, and pass
through centralized secret redaction even when callers use the raw logger.
Positive filter terms retain matching messages, attribute keys, or explicit
`category`/`component`/`subsystem` values; `!term` excludes matches. Headless
JSON/stream-JSON output remains machine-clean,
while early configuration failures and final lifecycle status are still
recorded.
`--json-schema '<schema>'` works with `json` and `stream-json` output. Gokin
compiles the self-contained Draft 2020-12 schema before contacting a provider,
adds the contract only to the invocation's live system prompt, and validates
the exact final JSON value locally. The terminal envelope exposes that value
as `structured_output`. Invalid output gets up to two tool-free format
corrections under the same timeout and cost ledger, then fails closed with
`error.kind: "structured_output"`. Schemas are limited to 64 KiB; external
file/network `$ref` values are rejected (use local `$defs`). The schema is
never written into the persisted session system prompt.
`--session-id <uuid>` replaces the generated identity only for a fresh
session. It cannot be combined with `--resume`, `--continue`, or
`--fork-session`, and it never overwrites an existing, corrupt, or unreadable
session entry. `--fork-session` requires `--resume` or `--continue`, briefly
locks the source while taking a consistent snapshot, atomically saves the
conversation under a fresh UUID, and then releases the source. Conversation
history, scratchpad, branches, and named checkpoints are copied; pending
retries and executor tool-checkpoint journals are deliberately cleared so the
fork cannot repeat a source session's interrupted side effect.
`--no-session-persistence` makes the process ephemeral and cannot be combined
with `--resume`, `--continue`, or `--fork-session`; a deterministic
`--session-id` remains available for ephemeral JSON automation.

`--resume <id-or-title>` also resolves saved session titles in the current
workspace. Use the ID if more than one session has the same title. An Agent
SDK host can name a new session or rename the active session. Resuming a
session retains its saved title.

Use `gokin sessions` to inspect or update saved local sessions without
starting a model or loading provider configuration.

    gokin sessions list --dir . --limit 10
    gokin sessions info <id>
    gokin sessions messages <id> --offset 20 --limit 10
    gokin sessions messages <id> --with-ids
    gokin sessions messages <id> --delegated
    gokin sessions messages <id> --agent <agent-id> --limit 20
    gokin sessions fork <id> --up-to <message-uuid> --title "Try a different approach"
    gokin sessions rename <id> "Review migration"
    gokin sessions tag <id> reviewed
    gokin sessions tag <id>

`list`, `info` and `messages` return JSON. Omit `--dir` to include all
local projects. The message export reconstructs saved originals from the
compaction journal and applies pagination to the reconstructed conversation.
It uses Gokin's native format, including structured tool calls and results.
Use `messages <id> --retained` to inspect the saved context window with its
summary markers, including when the archive is missing. An active session's
writer lock blocks rename and tag changes until it closes.

`fork` returns a new `sessionId` to pass to `gokin --resume`. It copies
the conversation through the selected message, including that message. Omit
`--up-to` to copy the whole transcript. Use message UUIDs from `--with-ids`.
For saved main-session messages, Gokin also accepts UUIDs supplied on SDK
user prompts and UUIDs from committed SDK assistant and tool-result frames.
With `--with-ids`, pagination follows the SDK's message boundaries, including
tool results emitted as separate frames. Forking at one of those frames
includes the results through that frame. The new session inherits the provider
and launch restrictions. It starts with its own file checkpoints, tag and
tool recovery state.

When an SDK interrupt cuts off a main-session assistant reply, its visible
text is saved with the streamed UUID and marked `aborted` in
`sessions messages --with-ids`. That UUID can select a fork point.

For a saved SDK session, `messages --delegated` reads the recorded subagent
frames in stream order. Use `--agent` to filter by the SDK's `agent_id`.
Each frame includes its original UUID and parent tool call ID. Nested frames
also identify the parent agent. When an SDK interrupt cuts off a foreground
subagent reply, that reply's visible text is saved as an `aborted` frame.
Resuming the subagent through `Task` in the same session can continue from
that text after a restart, with the same `agent_id` and original
`parent_tool_use_id`. The main conversation remains the source for
`sessions fork`.

In an open SDK stream, `Task` with `run_in_background: true` can finish after
the main result. The stream carries the subagent's frames, and saved sessions
include them in `messages --delegated`. Closing the input stops unfinished
SDK tasks and saves any visible partial reply before releasing the session.
`/clear` also stops them and saves the partial reply in the previous session.
SDK hosts can call `stopTask(task_id)` to stop a background subagent or Bash
command. `backgroundTasks(tool_use_id)` moves a running subagent or an eligible
Bash command to the background. Omit the ID to move all eligible tasks in the
connection. The active run keeps its ID while the main turn proceeds. Bash also
accepts `run_in_background: true` and includes its output file in the task
notification. Scoped plan approvals and isolated apply-back workspaces keep
their Bash commands in the foreground.
Use the `task_started`, `task_updated`, `task_notification` and
`background_tasks_changed` events to follow the tasks in a connection.
Reports from background tasks launched by the main agent trigger a follow-up
while the SDK connection stays open. The follow-up result carries
`origin.kind: "task-notification"` and the task's `runId`.
A nested task's report goes to the launching subagent's next model request.
If the subagent finishes without another request, the main agent gets it.
Persistent SDK sessions recover queued reports on reconnect with their original
run IDs. A report turn interrupted after dispatch may already have run, so the
connection warns about it on resume.

Use `gokin --worktree feature` (or `gokin -w feature`) to start a local
session in `<repo>/.claude/worktrees/feature`. Omit the name to generate
one. The default `fresh` mode checks `origin` if its cached default branch
is missing or the last fetch is at least 24 hours old. The noninteractive
fetch has a five-second deadline. If it fails, Gokin uses the cached
`origin/HEAD` or falls back to local `HEAD`. Set `worktree.baseRef` to `head`
in Claude-compatible settings, or pass `--settings '{"worktree":{"baseRef":"head"}}'`,
to include commits reachable from the current checkout's `HEAD`.
A synchronous `WorktreeCreate` command or HTTP hook in Claude-compatible settings
or a plugin can supply the directory for a foreground `--worktree` launch.
The last nonempty line of command stdout or the HTTP response field
`hookSpecificOutput.worktreePath` supplies the path, which may be relative
to the launch directory. A Git repository is optional for a hook-supplied
directory. Resume by session ID from the checkout or from the original
launch directory. Gokin verifies both directories before following the
saved checkout from the launch directory. On interactive exit from the session
that created it, Gokin cleans up an unnamed checkout automatically when Git
verifies it is clean or when a non-Git checkout is empty. Named checkouts and
checkouts with changes require an explicit `remove` choice. `WorktreeRemove`
controls cleanup when configured. Otherwise, Gokin uses Git for a verified
linked checkout and preserves its branches. If the hook leaves the directory
in place, you can resume there. If the directory has disappeared, resume by ID
from the original launch directory to continue there. Headless runs keep the
checkout.

`worktree.baseRef` also controls the starting commit for subagents running in
isolated Git worktrees. Set `isolation: worktree` in the agent definition
or pass it in a Task call to request a separate Git worktree. Gokin removes
a clean checkout, returns the path when it contains changes, and reopens the
retained worktree when the subagent resumes. Git locks the checkout during
the run and Gokin releases its lock on completion. Resuming a saved subagent
can recover a lock left by an interrupted process when its recorded ownership
matches and the operating system has released its lease. These checkouts are created in
the system temporary directory. Gokin's automatic apply-back mode computes
the changes from the subagent's starting commit.
For explicit subagent isolation, a synchronous `WorktreeCreate` hook
can provide a separate checkout, including a directory without Git. Gokin
keeps the supplied directory after the run, returns its path, and checks it
when the subagent resumes. Relative file paths resolve from that checkout.
The hook owns cleanup. An Agent SDK host can also
register a synchronous `WorktreeCreate` callback for this subagent launch.
The callback receives the parent tool-use ID and returns the same
`hookSpecificOutput.worktreePath` field as an HTTP hook.
On startup, Gokin can remove expired explicit subagent checkouts with a
recorded base and no local work. Set `cleanupPeriodDays` in Claude-compatible
settings to change the 30-day default. Gokin keeps active and manually locked
checkouts and preserves ignored files as local work.
For headless coding within one process, select the workspace tools with
`--tools EnterWorktree,ExitWorktree,read,write,edit,bash,git_status`. `enter_worktree` takes
an optional local `name` to create or reuse a checkout, or a `path` to a
registered checkout under the same repository's `.claude/worktrees`.
`exit_worktree` with `{"action":"keep"}` restores the launch directory for
subsequent tool calls. `{"action":"remove"}` also removes an unchanged
checkout created by the current entry and deletes its creation branch at the
recorded commit. Add `"discard_changes":true` to request one-time approval
from an SDK host for discarding changes in a checkout created by the current
entry. Gokin verifies the file contents, index and branch again before
removing it. The inspection covers up to 10,000 entries and 64 MiB of file
and index data. Existing and locked worktrees stay in place.
Each workspace control runs as the only tool call in
its model response. This mode supports reading, editing, notebook editing,
directory and Git inspection, Bash, `run_tests` and `verify_code`.
Bash starts at the selected checkout root and keeps its working directory
between calls. Leaving the checkout restores the prior Bash directory.
The shell sandbox uses the selected workspace and its Git metadata.
Writes and edits use the selected checkout and its Read history. Complete strict
turn verification while the edited checkout is active.

With session persistence enabled, `--resume <id>` reopens a selected checkout
from its repository or from inside the checkout. `--continue` from the launch
directory restores the most recent session and its selected checkout. Gokin
checks the saved repository and checkout identities before running any tools.
If the checkout was deleted, Gokin resumes in the launch directory and clears
the selection. A replacement checkout causes the resume to fail. A resumed
session retains removal ownership for the checkout it created and kept active.
Removal still checks the original creation state, and discarding changes requires
fresh approval.

On `/exit` or a normal keyboard quit from a freshly created Git `--worktree`, Gokin
removes a clean unnamed checkout and its branch. A named checkout or one with
changes prompts for a choice. Press Enter to keep it or type `remove` to
confirm. If you switched branches, Gokin asks first and preserves the checked-out
branch and its commits when removing the checkout and its original branch.
Ignored files count as changes. A checkout in use by another session
stays available. Reused checkouts and headless runs keep their worktrees.
Clean checkouts with initialized or deinitialized Git submodules can also be
removed. Gokin preserves local submodule objects, refs and reflogs in the main
repository's `.git/gokin-submodule-recovery` directory and prints the exact path.
Changes inside a submodule or a checkout at a different commit from its gitlink
require explicit confirmation. Gokin rechecks the working files, index and
submodule HEAD before removing the checkout. The recovery directory preserves
local commits and metadata. Foreground worktree execution journals are stored
outside the checkout.

Discard inspection streams file contents and uses the inspection deadline.
If inspection times out, it leaves the checkout in place.

Add a `.worktreeinclude` file at the root of the main checkout to copy
selected ignored files into new worktrees using Git ignore patterns. For
automatic apply-back worktrees, the selected base must also ignore the
copied file. Files already present in the checkout and symlinks are skipped.
In a registered linked checkout, Gokin looks in the main checkout for
`.claude/agents`, `.claude/skills`, or `.claude/commands` when that
directory is absent from the linked checkout. Each directory is resolved
independently. An empty local directory also takes precedence.
The worktree stays on disk. Resume
it by ID from the same repository with `gokin --resume <id>`, or specify
the checkout explicitly with `gokin -w feature --resume <id>`.
If a recorded worktree has been removed, `gokin --resume <id>` from the
original repository can continue the conversation in the launch directory.
The repository must match the identity recorded in the session. Gokin keeps
the session's tool restrictions and drops pending retries and undo data tied
to the deleted checkout.
With sandboxing disabled, opening a named worktree in `fresh` mode can refresh
its original branch to the remote default. Gokin checks that the checkout is
clean and that the tip is a known base or is already merged with its upstream
branch deleted. Gokin preserves the tip on session resume, for `head` and
PR/MR selections, and when it cannot verify those conditions.
Names such as `feature/ui` use `feature+ui` in the worktree directory and
branch name. Pass `--worktree '#123'`, a GitHub pull request URL, or a GitLab
merge request URL to start at that review's head commit from the repository's
`origin`. The checkout is named `pr-123` in each case. The fetch uses
noninteractive Git authentication. The flag supports interactive, headless,
and detached launches.
Detached jobs lock their selected worktree while running. Gokin releases that
lock on shutdown. A later job can recover a lock left by an interrupted worker
when its recorded ownership and lease confirm it is inactive. Worktrees
created for detached jobs use the same `cleanupPeriodDays` cutoff. Opening
one in a foreground Gokin session keeps it out of automatic cleanup. Cleanup
removes the checkout directory and leaves its Git branch available.

Interactive `/resume` opens a searchable list of saved sessions for the
current project. Type a topic or session ID, select with **↑/↓**, and press
**Enter** to resume; **Esc** cancels and **Ctrl+U** clears the search. The same
picker is available through the command palette. It preserves the composer
draft and does not contact the model. Explicit `/resume <id> [--force]` and
the plain session list remain available in noninteractive runtimes.

Interactive `--resume`, `--continue`, and `/resume <id>` restore the visible
conversation as well as the model's context. Use **Ctrl+O** to search saved
messages and **Tab** inside the reader for saved tool results. The composer
draft survives a session switch; a failed switch leaves the visible history
in place. Results are recovered from the retained session context, so older
outputs that were compacted remain summaries rather than reconstructed logs.

`/rewind` opens a prompt picker. Select a prompt, then restore code,
conversation, or both to **before** that prompt. Double `Esc` at an empty idle
input opens the picker; with a draft it clears the draft into input history
first. `/rewind <point-id|number> code|conversation|both` also works directly.
Conversation restoration places the original prompt back into the composer
without sending it. The last 100 prompt checkpoints persist across resume and
are copied independently by `--fork-session`. Undo/redo actions are included
in the file timeline; its retention is independent of the rolling undo stack.

The picker also offers **Summarize from here** and **Summarize up to here**.
The first replaces the selected prompt and later context with a summary, then
restores that prompt to the composer. The second summarizes earlier context
and keeps the selected prompt and later messages intact, with an empty composer.
Type optional focus instructions on a summary row, or press its number to
summarize immediately without instructions. Direct commands are
`/rewind <point> summarize-from [-- guidance]` and
`/rewind <point> summarize-before [-- guidance]`.

Original messages stay in private session archives, including after resume,
fork and checkpoint pruning. `/rewind transcript <summary-id>` displays them;
the model can page them with `read` using the `gokin://summary/<id>` reference
in the summary marker. This requires no project writes and gives child agents
no access to the parent's transcript. Summarization preserves code, active
skills, consumed hooks and delayed retry generations. Empty, longer or failed
summaries leave the conversation intact. Repeated summaries resolve original
turn boundaries through earlier summaries. Automatic/manual summarization,
incremental and emergency compaction, and old tool-output cleanup also archive
the replaced originals before publishing context changes. Selected boundaries
continue to resolve after these operations, resume and fork, including when
importance scoring retained or reordered messages inside a compacted span.
The model can read these archives through the same `gokin://summary/<id>`
references. Image/media payloads and metadata are preserved in saved sessions,
rewind snapshots and original-message archives. Summary archive failures preserve
the current context; stale background
summaries cannot overwrite a new turn or a cleared conversation. A point that
no longer matches after an unregistered history rewrite must be restored first.

`/clear` saves the previous dialogue and starts a new session ID with its own
rewind timeline. The picker then includes `/resume <id> (previous session)` at
the top; select it or run `/rewind previous` to return. This entry lasts only
within the current process and disappears after a successful switch to another
session. Saved dialogues also remain available through an explicit `/resume`.
The previous session's writer lease stays held while its entry is available,
protecting it and its snapshots from cleanup and concurrent writers.
Returning preserves current files and restores the previous dialogue's file
checkpoints and active skill hooks, including consumed `once` state. Cancelled
automatic retries remain cancelled. Writer leases and current hook definitions
are validated before switching; a failed switch keeps the entry available.
With session persistence disabled, the previous dialogue is held only in memory
and is discarded when the process exits. Clearing an unused fresh root keeps
the last meaningful previous entry.

Snapshots live in private files beside session storage and are removed with
expired sessions. Rewind checks the entire file timeline before changing
anything and rolls back completed changes on a later failure. Conflicting
manual edits, linked paths and incomplete file snapshots stop code restoration.
Shell/external changes are not captured. Stop background tasks before rewind;
restoring invalidates delayed tool retries. Disabling session persistence also
disables file snapshots. Both soft history governance and the hard 100-message
window preserve dropped originals through the same journal. An interrupted or
failed handoff stays in the saved session until the journal acknowledges it;
resume retries that transfer before starting new model work. A storage failure
therefore pauses further model exchanges while keeping the originals available
for recovery. The full rewind UX remains under validation against the
[checkpointing reference](https://code.claude.com/docs/en/checkpointing).

`--background` (`--bg`) starts a detached headless session and returns its
durable job ID immediately. The worker runs in a separate process group,
forces stream-JSON output into private `0600` logs, persists non-secret control
metadata atomically, and holds an OS file lease for its entire lifetime.
Use `gokin --bg --worktree review -- "inspect this change"` to run a
detached session in a separate checkout. `gokin agents` lists that job from
the launch directory and from the checkout. The checkout stays on disk when
the job exits, and `gokin respawn <id>` reuses it.
With hooks enabled, a `WorktreeCreate` hook can supply the checkout
for a detached launch, including a directory without Git. `respawn` and
`--bg --resume <session-id>` reuse that checkout without running the hook
again. If the checkout was removed, running `--bg --resume <session-id>`
from the original launch directory continues there.
`gokin agents [--json] [--all] [--cwd <dir>]` works from another process;
`gokin logs <id> --follow` streams stdout/stderr; and `gokin stop <id>` signals
only a PID whose matching worker lease is still held, preventing stale PID
metadata from killing an unrelated process. UUID prefixes are accepted when
unambiguous. Crashed or externally killed workers are reconciled to
`interrupted`, while an explicitly stopped worker becomes `stopped`.
`gokin rm <id>` removes a finished job from the list and keeps its
conversation for `--resume`. It removes an unchanged, verified Git checkout
created for the job and keeps the branch. If Git reports local work, the
refusal reports changed or untracked files, ignored files, and extra commits.
For an empty hook-created checkout,
it dispatches the configured `WorktreeRemove` command or HTTP hook. The
event reports the launch directory as `cwd`.
If the directory has files, or the hook fails and the directory remains,
the job stays in the list.
`gokin send <id> <message>` writes a bounded private control record. The worker
atomically claims it and steers it into the active model/tool loop; if the
steering window has already closed, it becomes the next synchronous turn with
the same App and session. `gokin attach <id>` combines live JSONL/stderr
following with line-oriented input (`/detach` leaves the worker running).
`gokin respawn <id> <prompt>` continues a completed job's exact persisted
session from its original working directory as a new detached job. The new job
records only the parent job ID, not either prompt or launch arguments. It
inherits explicitly supplied runtime flags, restores the session's provider
when no override was supplied, and supports `--fork-session` when the caller
wants a new history identity. Live jobs, busy session leases, provider
mismatches, and jobs with unresolved pending/ambiguous input fail closed.
Inbox admission and worker completion share one metadata lock, so a message
cannot be accepted after the worker's final empty-inbox proof. Claimed input is
removed only after its turn commits. A crash in the claim/delivery gap is
reported by `agents` as `ambiguous_input` and is never replayed automatically;
pending-but-unclaimed messages are reported separately.
Detached sessions require persistence and an explicit text prompt; they cannot
be combined with `--print`, `--headless`, piped stream input, or the setup
wizard.
`gokin doctor` checks the selected provider's authentication contract, config
path, git/GitHub CLI availability, repository state, instruction discovery,
and data directory without constructing a provider client or starting the TUI.
This makes malformed configuration and pre-startup failures diagnosable;
`--provider`, `--model`, `--base-url`, and `--config` remain runtime-only
overrides for the check. Ollama is correctly reported as key-optional, while a
key belonging only to a different provider no longer masks missing active
credentials. The in-session `/doctor` command uses the same renderer.
`--system-prompt` / `--system-prompt-file` replace the generated instruction
for this invocation; `--append-system-prompt` /
`--append-system-prompt-file` extend it. A replacement and an appendix can be
used together, with the appendix applied last. The text/file variants for the
same role are mutually exclusive, files must be valid UTF-8 without NUL bytes,
and all custom prompt input is bounded to 64 KiB combined. These instructions
survive plan-mode changes, provider failover, session resume, headless
multi-record input, and delegated work. They are deliberately never written
to resumable session state; the session retains only Gokin's canonical prompt.
`--max-turns 0` adds no turn cap, `--timeout 0` adds no overall deadline, and
`--max-budget-usd 0` disables the cost ceiling. A positive cost ceiling uses
the accumulated price of every provider round, stops pending tools before
they can produce side effects, and fails closed before the first request when
the selected model has no explicitly maintained tariff. Foreground execution,
delegated `task` agents, retries, planning, summarization, and semantic
reflection share one atomic ledger; budgeted provider rounds are serialized so
parallel agents cannot independently race past the same remaining allowance.
An Agent SDK stream shares `maxBudgetUsd` across its turns. A resumed query
starts with a fresh allowance, and a successful `/clear` resets it. The
cumulative usage report still includes recorded spend from a resumed session.
Hitting an explicit turn cap is a typed `max_turns` failure rather than a
successful-but-incomplete response. Foreground retries, completion reviews,
automatic verification fixes and Stop-hook follow-ups share that turn count.
Interactive turns retain Gokin's adaptive
safety budget, whose iteration limit ends a turn with an incomplete-work notice
rather than a typed failure — the hard `max_turns` contract belongs to
`--max-turns`.

All three limits are **per turn**, not per connection. A single `-p` run has
exactly one turn, so there the distinction does not arise; but every record of a
`--input-format stream-json` session and every `gokin send` follow-up on a
detached job starts a fresh deadline, turn count and cost ledger. Budget a
long-lived detached session by the work you expect one turn to do, and cap the
whole session from the outside.

`--tools` is an exact capability allowlist. `--allowedTools` (also
`--allowed-tools`) pre-approves matching calls but never widens that allowlist.
`--disallowedTools` (also `--disallowed-tools`) installs run-wide deny rules:
bare names and name wildcards are also hidden from the model, while
argument-scoped rules such as `Bash(git push *)` leave the tool visible and
block only matching calls. Scoped rules also support gitignore-style
`Read(/src/**)` and `Edit(/generated/**)` paths,
`WebFetch(domain:example.com)`, and `Agent(Explore)`.
Path rules use the exact foreground or isolated-agent worktree and check both
symlink and resolved targets. Explicit denies win over pre-approvals and
`bypassPermissions`, and all rules are inherited by delegated agents. Unknown
bare names fail startup so a typo cannot silently weaken an unattended run.
MCP tools are registered under Gokin's own `<server>_<tool>` naming, so a deny
rule can target them directly as `github_*` or by exact name. Claude-style
`mcp__*`, `mcp__<server>`, `mcp__<server>__*`, and `mcp__<server>__<tool>` rules
resolve onto that naming as well, and match only tools an MCP server actually
registered — a built-in that happens to share a prefix is never in range.

A scoped `Bash(...)` pre-approval covers only the command it names: its
wildcards never expand across `|`, `&`, `;`, a newline, a redirect, or a
command substitution, so `Bash(git status *)` cannot carry
`&& curl … | sh` in behind it. A scoped Bash **deny** is matched against the
whole command line *and* every individual segment of it, so prefixing or
chaining (`cd . && git push`) cannot walk past it.
`--permission-mode` is a run-only override with `default`, `acceptEdits`,
`dontAsk`, `bypassPermissions`, and `plan` modes. `dontAsk` executes explicit
configuration/CLI/skill pre-approvals and conservative read-only Bash calls,
but immediately denies anything that would otherwise open a prompt. This makes
locked-down CI deterministic without granting the broad authority of
`bypassPermissions`. The Claude-compatible
`--dangerously-skip-permissions` flag aliases `bypassPermissions`; despite its
name, Gokin continues enforcing sandbox, path-boundary, hard command-safety,
hook, and tool-capability controls. When the flag is omitted, the configured
permission and plan modes are preserved.

In a local Claude Agent SDK stream, `setPermissionMode()` switches these
modes during the session. The host can enable runtime bypass with
`allowDangerouslySkipPermissions` at launch. Saved run limits and explicit
denials still apply. Changing modes cancels outstanding permission prompts.
In `plan` mode with `canUseTool`, each `Edit`, `Write`, or `NotebookEdit`
requires its own approval, even when a matching allow rule exists. The approved call leaves
the session in `plan` mode. `NotebookEdit` replaces, inserts, or deletes one
cell in a Jupyter notebook after `Read`. Use the cell ID shown by `Read`,
or a zero-based `cell-N` address. Local Unix SDK sessions can also use `pwd`,
`cat`, `head`, `tail`, `wc`, and `grep` through Bash for read-only work
with literal, authorized paths. The same mode supports nonrecursive `ls`,
`sed -n` with a print address or range, and `find -maxdepth 1 -name`.
`git status` and `git diff` also work in ordinary checkouts and registered
linked worktrees when Read rules permit the repository paths. They can run
alone or with other approved readers, for example `git status --short && pwd`
or `git diff --stat | grep -F README.md`.
Use `--` followed by literal repository-relative files or directories to limit
the result. Quote an explicit Git pattern, for example `git diff -- ':(glob)src/**/*.go'`,
to select files by pattern. Use `':(exclude)vendor'` to omit a directory from
the selection. These commands use isolated Git metadata and selected display options.
Native planning stays read-only.
For an eligible workspace Edit, Write, or NotebookEdit prompt in default mode, `canUseTool`
can select the offered session `setMode` update for `acceptEdits`.
The setting applies to the approved call and future edits in that session.
On Unix, the mode also accepts workspace Bash calls to `mkdir`, `touch`,
`rm`, `rmdir`, `cp`, and `mv` with literal paths. This includes `mkdir -p`,
`rm -f`, and copying or moving one file into an existing directory.
Additional directories must already be authorized. Explicit permission
rules apply to the resulting path as well as the supplied operands.
The SDK host can also use `setModel(id)` to select a model on the configured
provider for the next turn. `setModel()` restores the launch model. This
keeps the same conversation and leaves the saved configuration intact.
The SDK launch `thinking` option and `setMaxThinkingTokens()` also apply
to this stream. A runtime change takes effect on the next turn and `null`
restores the launch policy. Gokin translates the budget into the configured
provider's thinking controls.
Agent SDK hosts can call `getContextUsage()` to read the effective context
window, estimated instruction/tool/history costs, and the latest API usage.
The report uses local estimates for both detail modes and marks them as such.
SDK results also include cumulative `modelUsage` and estimated cost for
observed calls, with per-turn main-loop counters in `usage`. Saved sessions
carry the cumulative figures through resume and fork.

In headless mode, a permission-mode or permission-rule denial is an ordinary
error tool result: the model is told not to retry that call and may finish the
request using its remaining tools. `dontAsk` never prompts, denies calls that
are not already allowed, and continues; conservative read-only Bash remains
allowed by that mode.
`acceptEdits` permits edits; an unapproved Bash check can be denied without
reverting the edit or failing the whole invocation. JSON results always include
`permission_denials`, with `tool`, optional `tool_use_id`, and a short reason;
raw inputs and potentially sensitive policy text are omitted. Any recorded
permission denial sets `incomplete: true` and adds a `warnings` entry with the
denied call count and tool names, warning that the answer may not be based on
those calls. These fields do not change `status: "success"` or the exit code.
Other failures, unfinished todos, incomplete delegated work, and mismatched
file-change claims can also set `incomplete: true`. Use
`--strict-permissions` to stop on the first ordinary denial with
`status: "policy_blocked"`. Capability/schema ceilings, hard safety blocks and
blocking pre-tool hooks, hook `continue:false`, and missing required managed
hooks remain terminal with `status: "policy_blocked"`. Hook stops retain the
existing `error.kind: "hook_stopped"` diagnostic.

`--brief` requests one final summary line without verification narration. JSON
results always include `files_changed`, a sorted array of paths reported as
mutated by the foreground and invocation-owned child tool ledgers, including
edits without Bash. Paths are relative to the launch directory when contained
there. Writes in an explicitly entered worktree outside that directory are
reported with absolute paths. Text mode buffers the answer and prints
the summary followed by one changed path per line. Read-only and denied calls
add no paths. Unreported shell side effects are not inferred from unrelated
pre-existing Git changes. A supplied `--json-schema` remains authoritative.

`--no-self-review` (or `GOKIN_NO_SELF_REVIEW=1`) disables the optional completion
review, multi-file verification reminders, and delegated verification nudges
for that invocation. The hard done-gate and its bounded auto-fixes remain;
the existing `done_gate.enabled: false` setting (also implicit in `--bare`)
disables that gate. Incomplete-todo continuation and Stop hooks remain active.
Headless completion review also skips a single successful edit whose reported
diff adds and removes exactly one line; unknown diff sizes, repeated mutations
and multi-file changes retain review. A passing hard gate runs checks without
adding model rounds; a failed check can still require an auto-fix round.

---

## Key Features <a id="features"></a>

### Code Understanding
- **Multi-file analysis** — grep + glob + read across the whole codebase
- **Managed Go intelligence** — automatically uses `gopls mcp` for workspace
  symbols, references, and post-edit diagnostics when installed
- **Session memory** — auto-summarizes files, tools, errors, decisions; survives compaction
- **Context-aware execution** — read-only tools run in parallel, write tools serialized

### Reusable Skills

Gokin discovers `SKILL.md` workflows from `.gokin/skills/`,
`.claude/skills/`, `~/.config/gokin/skills/`, and `~/.claude/skills/`.
Legacy Markdown commands also load from project `.claude/commands/` and the
Claude user directory's `commands/`. For example,
`.claude/commands/frontend/review.md` becomes `/frontend:review`. Frontmatter
is optional; `name` and `paths` are ignored in command files. Skills take
precedence over command files with the same invocation name, and personal
commands precede project commands. Command files share skill validation,
permission rules, dynamic rendering, live refresh and compaction carry.
Skill bodies load on demand and their exact rendered instructions survive
context compaction. Claude-compatible `allowed-tools` and `disallowed-tools`
metadata accept a space-separated string or YAML list, including scoped rules
such as `Bash(git status *)`, `Read(/src/**)`,
`WebFetch(domain:example.com)`, and `Agent(Explore)`.

Allowed entries pre-approve matching tools only for the request in which the
skill is invoked; denied entries block matching calls for that request and win
over pre-approvals and permission-bypass mode. Neither form persists into the
next request, exposes hidden tools, bypasses hooks/path boundaries, or
suppresses the confirmation floor for elevated shell commands. User-level
skills are trusted. Repository-owned skills activate authority-expanding
`allowed-tools` only when the exact workspace is listed in the user config
under `hooks.trusted_workspaces`, the same trust boundary used for project
executable hooks. Restrictive `disallowed-tools` rules do not require trust.

Dynamic context supports inline shell commands (`` !`git status --short` ``)
and multiline ` ```! ` blocks. Commands run sequentially through the owning
Bash tool, retaining permissions, hooks, workspace boundaries, cancellation
and output limits. A command needing new approval aborts rendering without a
prompt; trusted `allowed-tools` can pre-approve it. Failed renders do not retain
instructions or activate permission rules. Arguments and command output never
introduce additional dynamic commands. Set
`tools.disable_skill_shell_execution: true` before startup to substitute a
policy marker for shell blocks, including in delegated agents.

Claude skills use zero-based `$0`, `$1`, and `$ARGUMENTS[N]`; unavailable indexed
arguments remain literal. Native Gokin skills retain `$1` as their first
argument. `$ARGUMENTS` preserves the invocation text, and named parameters use
the `arguments` frontmatter list. `${CLAUDE_SKILL_DIR}` and
`${CLAUDE_PROJECT_DIR}` work in the body and permission rules.

Skills with `context: fork` run through the normal `task` tool in a fresh agent
without the parent conversation. `agent: Explore`, `Plan`, `general-purpose`,
and registered custom agent names select the worker. Forked skills default to
background execution; `background: false`, headless mode, or
`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1` waits for the result. Calling a skill
again while its earlier worker is still running also runs the new invocation
in the foreground, with its new arguments. Background forks keep code/search,
shell and MCP tools, with interactive question and plan workflows excluded.
The child retains the rendered instructions through compaction. Its grants
stay in that child's run, its restrictions follow further delegation, and the
parent receives the worker's result without loading those instructions or
activating the child's grants.

Gokin imports Claude Markdown subagents at startup from
`$CLAUDE_CONFIG_DIR/agents/` (default `~/.claude/agents/`), project
`.claude/agents/` from the current directory through the Git worktree root,
and `.claude/agents/` in explicitly supplied `--add-dir` directories. It
also reads definitions under `.claude/agents/` in the local managed settings
directory. Definitions use the frontmatter `name` and `description` and the
Markdown body becomes part of the delegated system instructions. Imported
agents use the native `task` tool and appear in Agent SDK `supportedAgents()`.

Managed definitions take precedence among the imported files, followed by
the closest project definition, launch-time additional directories in flag
order, then user definitions. Existing Gokin names take precedence over
imports. The local managed `strictPluginOnlyCustomization` agent lock
suppresses user, project and additional-directory imports.

Supported execution fields include `tools`, `disallowedTools`, `model`,
`effort` and `maxTurns`. Model selection and effort follow Gokin's active
provider. Tool restrictions intersect with the caller's available tools.
Edits, additions and removals in the project, user and local managed sources
take effect on the next catalog lookup after a one-second refresh interval.
Each running delegation keeps the definition it started with. Restart to
read changed definitions from `--add-dir` directories. Agent SDK
`supportedAgents()` reports its initialization snapshot.
Definitions requesting currently unsupported behavior such as scoped hooks,
skill preloading, memory or a custom permission mode are skipped with a
diagnostic.

Use `--agents` with a JSON object keyed by agent name to define subagents
for a launch. In headless mode the flag can also point to a JSON file.
Agent SDK hosts can pass the same object as `options.agents`. Each
definition requires `description` and `prompt` and accepts the execution
fields listed above. A launch definition takes precedence over a matching
project or user Markdown definition. An SDK definition wins a collision
with a CLI definition. Local managed definitions and existing native
Gokin names retain priority. The managed `disableSideloadFlags` setting
blocks both launch sources. Invalid batches fail before the first model
request.

Select a profile for the main session with `--agent <name>` or Agent SDK
`options.agent`. Gokin applies the profile's system prompt, model and
tool restrictions to the main session. An explicit model or system prompt
can override the corresponding profile default. A profile with
`initialPrompt` submits it before the first user prompt on a fresh
launch. The saved session records the selected name and effective tool
limits. On resume, a missing profile falls back to the default prompt
and model and retains those tool limits.

In the main profile, `tools: Agent(reviewer, researcher), Read` restricts
delegation to the listed subagent types. `Task(...)` is an alias, and a bare
`Agent` allows the full catalog. The session saves the effective type list
and retains it on resume, including when the profile is unavailable.

Set `"agent": "code-reviewer"` in your Claude settings to choose a default.
Gokin resolves that setting from local managed settings, trusted
`.claude/settings.local.json` and `.claude/settings.json`, and user
`settings.json` in precedence order. An explicit `--agent` or SDK
`options.agent` wins, followed by the profile saved in a resumed session.
Automatically selecting a project-defined agent requires workspace trust.

Use `--setting-sources user,project` or SDK
`settingSources: ["user", "project"]` to select which Claude-style
settings and instruction files Gokin discovers. The default includes
`user`, `project`, and `local`. An empty list disables ordinary Claude
filesystem discovery. Managed policy, Gokin configuration, and explicit
SDK agents and plugin directories remain available.

Use `--settings ./settings.json`, `--settings '{"effortLevel":"low"}'`, or the
Agent SDK's `options.settings` to configure a launch. Gokin reads `model`,
`effortLevel` for the GLM 5.3 family, `agent`, and the permission fields
`allow`, `ask`, `deny`, and `defaultMode`. The JSON file must be a regular
file up to 2 MiB. In a streaming SDK session, `applyFlagSettings()` can
change the model, effort and permission rules for the next turn. Each
`permissions` object replaces the previous live object. Use
`permissions: null` to clear the live rules and retain the launch rules.
Use `setPermissionMode()` to change the running session's mode.
With Gokin's `hooks.enabled: true`, launch settings can include a `hooks`
map using the same handlers as `settings.json`. The SDK can replace its
live hook map with `applyFlagSettings({hooks: ...})` or clear it with
`applyFlagSettings({hooks: null})`. Subsequent hook events use the new map
and keep the launch hooks in place. Managed-only and disabled-hook
policies still apply.
Use `getHooksListing()` to inspect hook sources, event counts and policy
without starting a turn. HTTP hook addresses and headers stay private.
Use `getSettings()` to see merged settings and their sources, the model and
effort selected for the next turn, and the active CLI and flag permission rules.
The response omits environment values and HTTP hook credentials.
`listPermissionRules()` lists committed launch and live permission rules,
CLI tool restrictions, SDK MCP policies and local workspace directory grants.
Each row identifies its source. Live rules queued during a turn appear
when the next turn applies them.
Gokin loads supported `permissions.allow`, `permissions.ask` and
`permissions.deny` rules from selected user files, trusted project and
local files, and managed files at session startup. A single leading slash
anchors a file pattern at the settings source. Shared local settings in a
Git worktree use the session's working directory as that anchor.
In a settings file's `ask` or `deny` list, a relative pattern beginning
with `!` can exempt a path from earlier relative patterns in that same
file. Independent or anchored restrictions still apply.
Scoped file restrictions also cover literal paths in recognized Bash file
commands and redirections. Bash approvals and the shell sandbox remain
separate checks.
An SDK permission callback can return one offered `updatedPermissions`
rule for the exact Bash command or a workspace file opened with Read,
Edit or Write. A session rule applies in memory.
In a trusted workspace with local settings enabled, a local rule is
saved in `.claude/settings.local.json` after the approved command runs.
A later SDK approval can revoke exact `allow` rules with `removeRules`
in `session` or trusted `localSettings`. A local removal also persists
in `.claude/settings.local.json`.
When a local SDK tool requests a file outside the workspace,
`canUseTool` can return the offered session `addDirectories` update.
The approved directory is available to the current call and later calls
in the same session. On a later tool approval, return a session
`removeDirectories` update with the absolute paths to revoke. Direct
SDK reads of the revoked paths then follow the remaining directory policy.
Use `updateSettings("localSettings", {outputStyle: "Concise"})` to save a
built-in output style and apply it on the next request. Use
`updateSettings("userSettings", {effortLevel: "high"})` to save the
current model's default effort. Later GLM 5.3 sessions load that preference
when the user source is selected. The running session keeps its effort,
and `max` leaves the settings file intact. Both calls require a local
process session with the corresponding source enabled.
Custom Markdown styles can come from the user configuration, a trusted
project's `.claude/output-styles` directories, managed settings, or a
loaded plugin. The SDK lists them in initialization metadata.
`reloadOutputStyles()` picks up added, edited, or removed styles during
the session. In a Git subdirectory, the closest project's definition
wins over the repository root's definition of the same name.
The SDK can also send inline settings and `disallowedTools` in the initial
stdin control request using `settingsDelivery: "initialize"` and
`disallowedToolsDelivery: "initialize"`. Gokin validates both before the
session starts and acknowledges the fields the host supplied.

For a Git subdirectory or linked worktree on Unix, the main checkout's
`.claude/settings.local.json` takes precedence over the starting
directory's legacy local file. Shared project settings still come from the
starting directory. Local plugin changes and SDK style updates target the
main checkout when it is owned and eligible. Outside Git, local settings
stay in the starting directory.

Rules under `.claude/rules/` can use `paths` frontmatter to load when a
matching file is read, written or edited. Literal single-file Bash reads
such as `cat src/file.ts` also activate matching rules.

Gokin loads `AGENTS.md` and `.claude/AGENTS.md` as project instructions
when the workspace and its ancestors have no applicable Claude instruction
file. A Read can also load instructions for the file's subdirectory. In
Claude user or managed settings, the built-in plugin
`cc-plugin-agents-md@builtin` accepts `options.instructionFiles` to select
fallback, combined, Claude-only, or managed-only loading. Use
`claudeMdExcludes` to exclude specific instruction paths.

Skills can set `model` and `effort` without changing the session's saved
settings. Inline overrides apply to the rest of the current turn and clear on
the next prompt, while their rendered instructions stay in context. `/skill`
prepares its override for the immediately following prompt. A failed load or
cancelled handoff does not activate settings. `model: inherit` keeps the invoking model, including when the caller
is itself a sub-agent. Explicit model IDs must belong to the invoking provider's
catalog. On GLM, `haiku`/`fast`/`flash` select `glm-5.3-flash`, while
`sonnet`/`opus`/`pro`/`strong` select `glm-5.3`. These are native replacement
tier mappings, not requests to Anthropic. Skill effort overrides currently
require a GLM-5.3 model and use its `low`, `high`, or `max` level; Claude's
`medium` maps to `high` and `xhigh` to `max`. The launch result reports the
resolved model and effort. Validation runs before dynamic shell commands.
Both foreground and sub-agent requests, tool continuations, cost accounting
and auxiliary calls use the selected model. Paths and shell selection remain
unsupported.

Skill frontmatter supports command, prompt, agent, HTTP and MCP-tool hooks for `PreToolUse`, `PostToolUse`,
`PostToolUseFailure`, and `Stop`. Enable `hooks.enabled: true`; project-owned
hooks also require the workspace in `hooks.trusted_workspaces`. A successfully
loaded inline skill activates its hooks for the rest of the conversation,
including later prompts. `/hooks` lists their sources and matchers. New sessions
and `/clear` remove the previous conversation's registrations. Saved sessions,
session switches, forks and named checkpoints retain hook references and once
state. Resuming resolves commands from the current catalog and requires the
same source and hook definitions, enabled hooks and current workspace trust.
Missing, changed or invalid definitions stop execution before a model request;
`/hooks` reports the reason. Restore does not re-run skill shell rendering or
activate its temporary permission grants. Older saved sessions without hook
references cannot reconstruct previously active registrations.

Handlers receive Claude-style JSON on stdin with the tool name and input,
session and call IDs, agent identity, and effective GLM effort when available.
Regex matchers use names such as `Bash`, `Write`, and `mcp__server__tool`.
Shell commands keep their own variable expansion; `args: [...]` uses direct
process execution. Matching handlers run in parallel. `once: true` consumes a
handler after its first successful execution; cancellation and failures allow
a later retry. Saved once state survives resume; reloading identical definitions
does not rearm it. Named checkpoint restoration rolls it back to that snapshot.
Command timeouts default to 600 seconds and respect caller cancellation. Revoking
workspace trust stops project-owned skill hooks, including inherited checks in
already-running children.

HTTP hooks use `type: http` and an absolute `url`. They POST the same event JSON
with `Content-Type: application/json`. Optional `headers` interpolate `$NAME` or
`${NAME}` only for names in the handler's `allowedEnvVars`; other environment
references become empty strings. Settings-level `httpHookAllowedEnvVars` further
restricts that list. `allowedHttpHookUrls` restricts destinations using `*`
patterns; an empty list skips all HTTP handlers. Lists merge across trusted
settings sources and also apply to managed and plugin handlers. Changes take
effect at the next hook execution. URL host matching ignores case and a trailing
DNS dot; paths remain case-sensitive. Redirects are rejected, and responses are
limited to 64 KiB. The default timeout is 600 seconds.

An empty 2xx response succeeds; a JSON object uses the same decision fields as
command hooks. Non-2xx responses, connection failures, invalid output and timeouts
report an error and let the action continue by default. Set `onFailure: block`
on a command or HTTP hook to deny a pre-tool call on failure. Post-tool failures
with that setting feed the error back to the model. The setting has no effect on
`Stop` or `SubagentStop`; valid blocking responses still request continuation.
Failed or skipped HTTP handlers do not consume a skill's `once` state.

MCP-tool hooks use `type: mcp_tool`, the exact configured `server` name and the
raw `tool` name. Plugin servers use `plugin:<plugin-name>:<server-name>`.
Optional `input` is a JSON object; string values can reference event fields,
for example `{"file_path": "${tool_input.file_path}"}`. A whole-field reference
retains its JSON type; embedded references become text. Nested objects and
arrays are supported, and inserted data is never expanded again. Missing fields
report a non-blocking hook error. Plugin input values can also use configured
`${user_config.*}` options and plugin/project path placeholders. Expanded input
and text output are limited to 64 KiB.

These handlers run under their trusted hook configuration, like command hooks,
without recursively firing tool hooks. The MCP server's `allowed_tools`, paused
state and current plugin authority still apply. Lazy servers connect on demand;
concurrent handlers share an in-flight connection, and each wait respects the
hook's timeout. `MCP_TIMEOUT` can limit connection waiting in milliseconds
(up to 600000; otherwise the existing 15-second default applies). The default
overall hook timeout is 600 seconds. Only MCP text content is read as hook
stdout; images and resources are ignored. `isError: true`, connection failures,
timeouts and invalid output produce non-blocking errors and leave `once` armed.
Valid decisions, `continue: false` and Stop continuation use the command-hook
rules. MCP handlers do not accept `onFailure` or start an OAuth flow. `/hooks`
shows their server and tool without displaying input values.

Prompt hooks use `type: prompt` with a `prompt` string. `$ARGUMENTS` inserts the
event's JSON input; without that placeholder the input is appended. Each check
runs on an isolated model client without tools or foreground instructions.
The default is the configured small fast model; `model` selects a provider-local
model explicitly. The default timeout is 30 seconds. Checks share invocation
turn, time and cost limits, and their usage contributes to session and goal totals.
Partial or invalid responses retain reported usage. Duplicate JSON fields,
missing `ok`, tool calls and a blocking response without a reason stop execution.

A response of `{"ok": false, "reason": "..."}` ends the turn by default for
`PreToolUse` and `PostToolUse`. With `continueOnBlock: true`, a pre-tool denial
becomes a tool error and a post-tool reason reaches the next model request.
`PostToolUseFailure` always feeds the reason back. A Stop denial uses the
existing bounded continuation; `impossible: true` allows that turn to finish.
Settings and plugin hooks also support `SubagentStop`. `/hooks` displays the
prompt and model. Prompt controls participate in saved hook fingerprints and
once state; command-only fingerprints retain their existing format.

`UserPromptSubmit` runs before a submitted prompt reaches the model, including
automatic turns. For typed slash commands and skills it sees the original
line before expansion or dynamic shell rendering; an expanded workflow retains
the same check through the foreground queue. Informational and session-control
commands that do not submit prompts do not fire it. This event ignores `matcher`.
Command, HTTP, MCP-tool, prompt and agent handlers are supported. Exit code 2,
`decision: block`, or `continue: false` prevents processing. A blocked prompt
does not enter model history. `hookSpecificOutput.suppressOriginalPrompt: true`
omits its text from the block message; local prompt history and journals may
still contain it. Plain stdout on success and
`hookSpecificOutput.additionalContext` accompany the model prompt and remain
in saved history. `hookSpecificOutput.sessionTitle` sets a persisted session
title, used in session previews; titles are normalized to one line and limited
to 200 characters. A fresh conversation clears the title, and a fork copies it.

The default UserPromptSubmit timeout is 30 seconds for command, HTTP, MCP-tool
and prompt handlers, and 60 seconds for agent handlers. Failed or timed-out
command/HTTP/MCP checks discard their output and allow submission unless an
explicit blocking decision or `onFailure: block` applies. Model check failures
stop the submission. Model usage shares invocation limits and contributes to
session and goal totals, including checks before `/goal` starts its worker.
Command-only async controls retain their background semantics.

`SubagentStart` runs for each new or resumed child run. Its matcher uses the
Claude-style agent type (`Explore`, `Plan`, `general-purpose`, or the scoped
plugin agent name), and input includes the child's `agent_id` and `agent_type`.
Command, HTTP and MCP-tool handlers can return
`hookSpecificOutput.additionalContext` for that child's history. They cannot
block creation. Resuming a child retains an existing identical context block;
after compaction removes it, a later run can add it again. Startup context and
background hook results remain owned by the child.

`SessionStart` runs at launch and after `/clear`, interactive `/resume`, a fork,
or compaction. Its matcher selects `startup`, `clear`, `resume`, `fork`, or
`compact`. Launch and clear run in the background; the first prompt, including
shell expansion in a typed workflow, waits for completion. Esc returns a waiting
prompt to the composer and leaves startup hooks running. A successful clear or
session switch cancels the old startup and discards its context and environment;
a failed replacement retains the old owner. Interactive `/resume` joins the new
session's hooks before completing the switch.

Command and MCP-tool handlers are supported. Following the
[Claude Code lifecycle contract](https://code.claude.com/docs/en/hooks#sessionstart),
MCP handlers are skipped at launch (including CLI resume/fork), and can run on
later session events. Plain command stdout and `additionalContext` reach the
root model history; children have separate hook inboxes. `sessionTitle` applies
to startup/resume/fork; `reloadSkills` refreshes the skill/command catalog.
In headless mode, `initialUserMessage` supplies the first turn even without a
CLI prompt. An explicit prompt then runs as the next turn, sharing the same
invocation turn, cost and timeout limits. Stream input retains one startup for
the CLI session. Hooks cannot block startup; failed handlers lose their output.

SessionStart commands receive `CLAUDE_ENV_FILE`: append shell exports there to
set variables for subsequent Bash commands. The file is sourced inside each
command's process/sandbox, including child workflows; the application process
environment is unchanged. Compaction retains it, and a new conversation gets
a fresh file. Async startup handlers share that conversation's lifetime and can
deliver context or request an `asyncRewake` turn. The optional resumed-cache
age/cost fields are not implemented yet.

`FileChanged` observes actual filesystem changes, including external processes,
atomic saves, symlink targets, newly created files and recreated parent
directories. Its matcher has two roles: split `a|b` into literal paths to watch
in the working directory, then apply the normal matcher rules to the changed
file's basename. An omitted matcher adds no watch seed and handles any watched
file; `*` matches any basename but also seeds a literal file named `*`.
The watcher starts only when a path is named. See the
[FileChanged contract](https://code.claude.com/docs/en/hooks#filechanged).

`SessionStart` can return `watchPaths` with absolute filenames. Multiple startup
handlers contribute paths. A FileChanged handler's `watchPaths` replaces the
dynamic list; `[]` clears it, and omission retains it. Configured matcher paths
remain watched. There is a 512-path resource limit, with configured paths taking
priority over dynamic additions. Filesystem bursts are coalesced at 100 ms;
a one-second metadata rescan repairs lost/replaced parent watches. Active
watchers refresh configured paths and check current settings and skill authority
before executing a handler.

FileChanged input contains `file_path` and `event` (`add`, `change`, `unlink`),
plus the common session fields. Command, HTTP and MCP-tool handlers are supported;
prompt/agent handlers are rejected. Decision output and `additionalContext` are
discarded. `systemMessage` is an interactive notification and never enters the
model history or headless stream. Async results can update watches after the
handler completes. Explicit `asyncRewake` can wake an interactive conversation;
in headless mode it waits for an explicit prompt, including between stream-json
records. Esc cancels explicit asynchronous file hooks without cancelling startup
hooks or the file observer. Clear/resume cancels the old observer and its workers;
a failed conversation replacement retains them.

FileChanged and CwdChanged command hooks share a separate `CLAUDE_ENV_FILE`,
sourced after the startup environment in subsequent Bash commands. A main
conversation directory change clears those transient exports while retaining
SessionStart exports. Replacing the conversation clears both environments.

`CwdChanged` runs after a main conversation Bash command publishes a new working
directory. It receives `old_cwd`, `new_cwd` and the new directory as `cwd`.
Matchers are ignored. Command, HTTP and MCP-tool handlers are supported;
prompt/agent handlers are rejected. The handler runs in the background and
cannot block the directory change or add model context. Its `watchPaths` replaces
the dynamic list, including `[]` to clear it; configured relative paths follow
the new directory. `systemMessage` is an interactive notification only. See the
[CwdChanged contract](https://code.claude.com/docs/en/hooks#cwdchanged).

Each directory gets a fresh transient environment file. Moving again cancels
previous directory handlers and discards their late watch updates and exports.
Subagent shells, subshells, failed `cd`, printed directory markers and stale
conversation results cannot publish a main conversation directory change.
Directory tracking also covers sandboxed commands and explicit `exit`/`exec`.

`DirectoryAdded` runs in the background after `/add-dir` publishes a new
directory and refreshes access for foreground tools and future subagents.
Boot `--add-dir` flags, permission-prompt grants and paths already covered by
the workspace or an existing grant do not fire it. Matchers select the source;
the command path uses `slash_command`. Input includes the absolute `directory`
and `source`, with the current shell directory as `cwd`. Command, HTTP and
MCP-tool handlers are supported, with a 600-second default timeout.

DirectoryAdded cannot block the grant, change watches or add arbitrary model
context. A successful command-path `systemMessage` is delivered once to the
main conversation on its next request; failures contribute a count, with
details in the debug log. A child cannot consume these results. Conversation
replacement cancels old setup processes and drops undelivered results;
removed hook sources also lose their pending output. SDK `register_repo_root`
fires the same event after registration and requested component reloads; its
`systemMessage` and failure output go only to the debug log. See the
[DirectoryAdded contract](https://code.claude.com/docs/en/hooks#directoryadded).

`SessionEnd` runs for a terminating CLI session, `/clear`, interactive `/resume`,
logout of the active provider, and provider/login conversation resets. Matchers
filter the reason: `clear`, `resume`, `logout`, `prompt_input_exit`, or `other`.
The input retains the ending session's identity. A failed replacement does not
fire it. Command, HTTP and MCP-tool handlers are supported; they cannot stop
termination or add model context, and their decision/JSON output is discarded.
Cleanup runs after foreground cancellation and before MCP teardown or release
of the source session's writer lease. Successful skill `once` outcomes remain
with the ending session, including one retained for later `/resume` after clear.
Shutdown skips cleanup if an unfinished writer still owns the conversation
when the acquisition deadline expires.

SessionEnd handlers share a 1.5-second budget by default. An explicit timeout
on a matching settings handler raises that budget up to 60 seconds; plugin and
skill declarations cannot raise it. Other handlers without an explicit timeout
keep their 1.5-second limit. `CLAUDE_CODE_SESSIONEND_HOOKS_TIMEOUT_MS` overrides
the shared budget and the limit for handlers without an explicit timeout
(positive milliseconds, capped at 60000). Cancellation terminates command
process groups. Async handlers are owned by this cleanup and cannot wake a
later conversation. Hook failures are reported without changing the command's
exit status. Legacy native `on_exit` hooks remain a separate event.

Agent hooks use `type: agent`, `prompt`, and optional `model`. They run an
isolated verification conversation with the invoking loop's available tools,
including file inspection, search, Bash and test tools. CLI capability ceilings,
workspace boundaries, permission denials, native hooks and current plugin/skill
authority still apply. Conversation controls, delegation and skill invocation
are excluded. Agent hooks do not recursively run inside the verifier; command,
HTTP, MCP and prompt checks on its tools remain active. Verifier tool events
carry their own `agent_id` and `agent_type: hook`.

The default model is the configured small fast model and the default timeout
is 60 seconds. Verification allows at most 50 model requests, within the
invocation's shared turn, time and cost limits. Every request, including tool
continuations and partial responses, contributes to session and goal usage.
The verifier keeps its own tool history and reasoning; foreground history and
model settings remain separate. Reads and searches bypass foreground result
caches, and read-before-edit/overwrite checks use the verifier's own reads.
It returns `{"ok": true}` or
`{"ok": false, "reason": "..."}`. A false pre-tool decision denies the action;
post-tool failures feed back to the model, and Stop denials use the existing
bounded continuation. Agent hooks do not accept `continueOnBlock` or
`impossible`. Invalid decisions and execution failures stop the turn and retain
reported usage. `once` is consumed only after a valid decision, including a
valid denial. Prompt and agent `$ARGUMENTS` substitution runs once; `\$` writes
a literal dollar sign, and inserted event or plugin option data is not expanded.

Command hooks support `async: true`. They start in the background and do not
delay tool execution. Only `systemMessage` and
`hookSpecificOutput.additionalContext` from their JSON stdout reach the next
model turn; decision fields, `continue`, exit code 2 and `onFailure: block` do
not control the foreground action. An idle session waits for the next user
prompt. Output may be a complete JSON object, or a single-line JSON object
among log lines. Invalid field types are discarded individually. These hooks
ignore their per-hook timeout, and `once` is consumed after successful process
completion rather than launch.

`asyncRewake: true` also runs a command in the background, but exit code 2
requests an automatic turn with stderr (or stdout) as context. Its timeout is
enforced. Automatic turns use the normal invocation limits and accounting,
wait for foreground and queued user work, and respect Esc cancellation.
Disabling or changing the originating hook revokes its pending result and
automatic request authority. Unrelated settings edits preserve an unchanged
handler. Both flags are command-only.

Background processes and pending results belong to their conversation.
Clear, rewind, session replacement and shutdown cancel the old scope; delegated
agents and hook verifiers own separate scopes. Headless mode cancels remaining
processes at teardown and does not start a later automatic turn. Limits are
32 running processes and 256 pending results (4 MiB total) per scope; when the
result queue is full, the oldest pending results are discarded.

Pre-tool JSON supports `allow`, `ask`, `deny`, `updatedInput`, and
`additionalContext`. Rewritten arguments are validated and authorized before
dispatch, with explicit denials and workspace boundaries still enforced.
`continue: false` stops the invocation, skips remaining sequential calls and
later dependency groups, and retains every tool-use/result pair. Already
started parallel reads may finish. Exit code 2 blocks pre-tool actions even
when stdout contains malformed JSON. A skill's own hooks also guard its dynamic
shell rendering; a failed render does not publish the skill's hooks or grants.

Delegated agents retain parent tool checks and own their local registrations.
Forked skill hooks stay in the child run and its `Stop` event is reported as
`SubagentStop`. A blocking Stop hook gets one additional pass in a sub-agent;
continued denial fails that run. Foreground Stop hooks use the existing bounded
continuation queue and report a repeated denial. Headless foreground Stop hooks
run one synchronous continuation within the original request, preserving its
skill permission rules, shared model-round limit and cost budget. Repeated
denial or `continue: false` returns a non-zero `hook_stopped` result with completed
history and usage retained. Events beyond those listed here remain
unsupported and are rejected in frontmatter.

With `hooks.enabled: true`, Gokin also loads command, prompt, agent, HTTP and MCP-tool hooks from
`~/.claude/settings.json` (or `$CLAUDE_CONFIG_DIR/settings.json`),
`<project>/.claude/settings.json` and `<project>/.claude/settings.local.json`.
Project and local files require the workspace in `hooks.trusted_workspaces`.
These sources merge and run without invoking a skill, including in delegated
agents. Matching handlers run in parallel; identical matching handlers across
settings files execute once per event. Skill handlers remain separate.
Settings support `UserPromptSubmit`, `SubagentStart`, `PreToolUse`, `PostToolUse`,
`PostToolUseFailure`, `Stop`, `SubagentStop`, `SessionStart`, `FileChanged`,
`CwdChanged`, `DirectoryAdded` and `SessionEnd`. Settings `Stop` applies to the main conversation;
`SubagentStop` applies to a child and matches its Claude-style agent type.
The `once` flag is ignored in settings, as in Claude Code.

Plain matchers such as `Bash`, `Edit|Write` and `Edit, Write` match exact names.
Patterns containing regex metacharacters, such as `^Notebook` and `mcp__.*`,
use unanchored Go regex matching; unsupported regex syntax is rejected.
Changes are sampled before requests and tool execution. A tool waiting for
permission cannot execute under settings that changed after its pre-hooks.
Invalid JSON, duplicate keys, unsupported events/controls and more than 256
settings handlers stop execution with an explicit diagnostic in `/hooks`.
Repairing the file takes effect at the next boundary without restarting.

Non-bare invocations also load OS-owned `managed-settings.json` and alphabetical
`managed-settings.d/*.json` drop-ins from `/Library/Application Support/ClaudeCode`
(macOS), `/etc/claude-code` (Linux), or `C:\Program Files\ClaudeCode` (Windows).
These command hooks run independently of `hooks.enabled` and workspace trust.
Managed drop-ins add handlers; later boolean values override earlier ones, and
`null` removes an earlier managed key/event. Empty managed files count as `{}`;
hidden and non-JSON drop-ins are ignored.

Ordinary `disableAllHooks` follows user → project → local precedence and disables
ordinary hooks. Managed hooks remain active. Managed `disableAllHooks: true`
disables all hooks; managed `false` overrides lower values while preserving the
native enable flag for ordinary hooks. Managed `allowManagedHooksOnly: true`
excludes native, user, project and skill hooks. This key has no authority in
ordinary settings. Existing required skill hooks stop the conversation rather
than silently lose their checks; activation and restoration are rejected until
the policy permits them. `/hooks` shows managed provenance and excluded hooks.

Invalid or unreadable managed sources stop execution even with ordinary hooks
disabled. This is stricter than Claude Code's diagnostic-only handling of some
read/type errors. Reads are bounded to 1 MiB/file, 16 MiB total and 256 managed
files; the combined active settings scope is limited to 256 handlers. Changes
and repairs take effect at request/tool boundaries without restarting.

Bare mode skips settings discovery. Remote organization settings, macOS MDM,
Windows policy registry, additional events/handler kinds, policy
helpers and other Claude settings remain unimplemented by this loader.
`allowManagedHooksOnly` governs imported command hooks, gokin hook scopes and
plugin command hooks, with an exemption for managed force-enabled plugins. It
does not implement the broader Claude helper policy. This does not claim full managed-settings compatibility.

### Claude plugin workflows, agents and command hooks

Non-bare runs import skills, commands, agents and command hooks from locally installed Claude plugins
(`~/.claude/plugins/installed_plugins.json`, version 2), plugins with a manifest
under user/project `.claude/skills/`, and explicit session directories:

```bash
gokin --plugin-dir ./my-plugin --plugin-dir './plugins with spaces' -p 'Review changes'
```

Each flag takes one literal directory; a container directory loads its children
with `.claude-plugin/plugin.json`. Explicit directories enable their hooks even
when automatic hooks are disabled with `hooks.enabled: false`. Ordinary native
skill hooks retain that enable flag; plugin skill hooks use their owning
plugin's current explicit/managed hook authority. Bare mode rejects explicit plugin loading.
Archives, URLs and `CLAUDE_CODE_PLUGIN_DIRS` discovery are not implemented.

The loader combines `hooks/hooks.json` with the manifest's `hooks` string path,
inline event map or mixed array. Hook files require the top-level `hooks` wrapper;
inline maps contain events directly. Declared JSON paths must start with `./`
and stay inside the canonical plugin root, including through symlinks. Manifest
symlinks outside the plugin are also rejected. The supported events/command
controls are the same as settings hooks. Identical matching handlers within a
plugin execute once; commands from different plugin environments stay separate.

`enabledPlugins` follows user → trusted project → local → managed precedence.
Managed `true` force-enables and managed `false` blocks. Managed entries lock
that plugin name against replacement by a sideloaded copy. Force-enabled plugin
hooks survive ordinary disable flags and `allowManagedHooksOnly`; managed
`disableAllHooks: true` disables them. `disableSideloadFlags: true` rejects
explicit directories. An enabled session copy overrides an installed copy;
disabling it allows the installed copy to load. Installed project/local records
require both matching canonical workspace paths and workspace trust; a user
record provides a fallback. Untrusted project plugin directories are not scanned.

Hook processes receive `CLAUDE_PLUGIN_ROOT`, `CLAUDE_PLUGIN_DATA` and declared
`CLAUDE_PLUGIN_OPTION_<KEY>` values. Data lives in the Claude user directory's
`plugins/data/<sanitized-id>/` and is created at the first hook execution. Exec
form substitutes path and `${user_config.KEY}` references as literal arguments.
Shell form uses process environment variables and rejects `${user_config.*}`
interpolation. Non-sensitive options come from defaults and user/managed
`pluginConfigs[id].options`; managed null removals restore lower values. String,
boolean, number, file/directory and string-array values are supported; arrays
are exported as JSON text. Unknown schema fields and invalid values stop loading.
Plugin environment variables are isolated to the owning hook process.

Plugin source/configuration changes are sampled at request and execution
boundaries, including existing delegated consumers. This differs from Claude's
explicit plugin reload lifecycle. Invalid or missing selected hooks stop before
requests/tools and appear in `/hooks`; repair works without restarting. Reads
share one per-boundary sample and the settings' total size/handler budgets.
Discovery is limited to 64 plugin candidates, 32 explicit directories and 4096
entries per scanned directory; manifests can reference at most 256 hook sources.

Plugin workflows load from the default `skills/` and `commands/` directories.
Manifest `skills` paths add directories or single skill folders, including `.`
for a root `SKILL.md`; manifest `commands` replaces its default scan and accepts
`.md` files, flat directories, arrays, or objects with exactly one `source` or
`content`. Object entries can override description, argument hint, model and
allowed tools. Plugin frontmatter is optional. A root `SKILL.md` is also loaded
when no skills directory or explicit skills declaration exists.

Invoke workflows with `/plugin-name:skill-name`, `/skill plugin-name:skill-name`,
or the model's `skill` tool. Plugin frontmatter `name` controls the last namespace
segment; an existing matching prefix is not added twice. Unique bare aliases
are available without shadowing native skills or built-in slash commands.
`disable-model-invocation` and `user-invocable` apply normally. Personal skills
honor `CLAUDE_CONFIG_DIR`; project plugins require workspace trust.

Skill discovery is independent of `hooks.enabled`, `disableAllHooks` and
`allowManagedHooksOnly`. A workflow with required frontmatter hooks still needs
its owning plugin's current hook authority. Its hooks receive the same plugin
process environment as global plugin hooks. Saved sessions retain only source,
contract hash and once state; restoration binds the current root, options and
policy. Revocation blocks required checks before provider or tool execution,
including consumed once handlers. Repair preserves consumed state.

Plugin root/data and non-sensitive option references expand once in workflow
text and allowed-tool paths; inserted options never become argument placeholders
or dynamic shell syntax. `${user_config.*}` inside dynamic shell commands is
explicitly unsupported. Dynamic context still uses the owning Bash tool's
permissions, capability ceiling and shell-disable policy. Discovery opens
workflow files beneath an `os.Root`, rejects symlink files/escapes, and shares
the normal skill byte/count limits. Invalid workflows are omitted with warnings.

Plugin agents load recursively from `agents/`; subfolders add namespace
segments, so `agents/review/security.md` appears as `plugin:review:security`.
Manifest `agents` accepts contained `.md` paths or arrays and replaces the
default scan. Frontmatter `name` replaces the final segment; files without
frontmatter use their filename and a fallback description. Select them through
the `task` tool's `subagent_type`, or a forked skill's `agent` field.

Supported agent controls are `tools`, `disallowedTools`, `model`, `effort` and
`maxTurns`. Tools accept comma-separated strings or YAML lists, including MCP
names; deny specifiers remove the entire tool. Explicit empty lists expose no
tools. Limits survive `request_tool`, caller ceilings and nested delegation.
GLM model aliases and effort use the same validated mapping as skills. Agent
clients receive their actual tool schema each round; parent clients stay
isolated. The agent's own prompt remains alongside supplied project context.
Catalog changes refresh on the next lookup; unchanged content keeps the schema
revision stable. Live plugin selection, trust and option changes are checked
before provider requests, auxiliary requests and tool execution, including after
permission waits and when resuming a saved agent. Revocation also applies to
descendants.

As in Claude Code, plugin agent `hooks`, `permissionMode`, `mcpServers` and
`initialPrompt` fields are ignored; global plugin hooks still apply. Agent
skill preloading, memory scopes, forced background execution, `omitClaudeMd`,
and experimental cache controls remain pending and are
rejected when requested. Malformed frontmatter is rejected with a warning
rather than loading an unrestricted fallback. Discovery is limited to 128
agents, 4 MiB in total, 256 KiB per file, 4096 entries per plugin and 16 directory
levels. Symlink escapes and symlink agent files are rejected.

Plugin MCP servers load `.mcp.json` first, then manifest `mcpServers` objects,
contained `.json` paths or mixed arrays. Later server entries replace earlier
entries. Plugin servers connect when `mcp.enabled` is true, or when the plugin
was explicitly selected with `--plugin-dir` or force-enabled by managed policy.
Installed plugins respect the disabled MCP default; bare mode imports none. Supported transports are
stdio, Streamable HTTP and legacy HTTP+SSE (`type: sse`). Remote HTTP URLs require HTTPS; loopback HTTP is
available for local servers. Bundles and URLs to bundles remain pending and
are rejected explicitly. Plugin HTTP/SSE servers accept public `oauth` settings:
`clientId`, `callbackPort`, `scopes` (a space-separated string) and
`authServerMetadataUrl`. Secret fields are rejected.

Legacy Streamable HTTP responses are decoded incrementally, including notifications
before a response and empty SSE primer events. A response does not wait for the
server to close its stream. Resumable response streams use GET with
`Last-Event-ID` and the server's retry delay, without replaying the original
POST. An independent GET notification stream survives the initialization
command's timeout and resumes from its delivered event cursor. HTTP requests
carry the negotiated MCP protocol version and session ID. Legacy protocol negotiation
supports 2024-11-05, 2025-03-26, 2025-06-18 and 2025-11-25.

Native legacy servers can be added with `/mcp add NAME sse URL` or
`mcp_admin` using `transport: sse`. Endpoint events may select another path on
the same origin; cross-origin endpoints are refused before credentials are
sent. Legacy connections retain their own stream until disconnect or shutdown.
These transport scenarios ha