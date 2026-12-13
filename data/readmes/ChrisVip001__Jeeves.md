English | [简体中文](README.zh.md)

# Jeeves — one agent runtime, many products

[![CI](https://github.com/ChrisVip001/Jeeves/actions/workflows/ci.yml/badge.svg)](https://github.com/ChrisVip001/Jeeves/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/github/license/ChrisVip001/Jeeves)](LICENSE)
[![Release](https://img.shields.io/github/v/release/ChrisVip001/Jeeves)](https://github.com/ChrisVip001/Jeeves/releases/latest)

Jeeves is a general-purpose Agent Runtime and Harness platform. One Core owns the protocol, state, security, tools, memory, context, verification, planning, harness, runtime and eval; execution modes and capability packs plug into it. The personal assistant is the first product and the `jeeves` Profile assembled on that engine, not the whole project. [Target architecture](docs/architecture-target.zh.md) · [Current implementation](docs/architecture.md)

| Layer | Role |
|---|---|
| [Core](core/) | Shared protocol, state, security, tools, memory, context, verification, planner, harness, runtime and eval |
| [Capabilities](capabilities/) | Deep research, coding, computer use and personal ops packs |
| [Hosts](hosts/) | [Engine assembly](hosts/engine/), JSON-RPC transport and a standalone local engine |
| [Jeeves](products/jeeves/) | The personal assistant owns intake, clarification, delegation, follow-up and delivery. [Bundled profile](products/jeeves/profile.toml) |
| [Clients](clients/) | Terminal, desktop, browser and channel adapters for the same resident Runtime |
| [Services](services/) | [Resident Agent service](services/agent-runtime/), Go gateway and control plane |
| [Evals](evals/) | Evaluation driver, acceptance cases and replay |

Tell Jeeves what you need in your own words. It can answer a quick question, compare current prices, improve a program or take on an assignment that runs for days. It can turn an informal request into a clear outcome and bring back the result in the conversation, whether that's a sourced comparison, a file, tested code or a receipt for an authorized action. [How conversation becomes work](docs/guide.md)

When the requested delivery is a set of matching keys from a read-only local catalog, Jeeves can page through records, budget remaining calls for evidence checks on unresolved items, independently recheck boundary inclusions when budget remains, track individual decisions and return verified matches with a pending count as the turn budget approaches. [Runtime budgets](docs/configuration.md)

You can revise a running task’s acceptance goal from Work. Each delivery records the version it satisfies. A task without automatic acceptance stays open for human sign-off. [Delivery receipts](docs/protocol.md)

Cloud users sign in through one Go gateway. A new workspace can start while you draft the first assignment. If the workbench and Runtime have incompatible protocol versions, the draft stays available when you retry. Rust Runtimes isolate tasks and data per tenant. Run a source installation in your local browser with `just local-up`. [Web task and approval state](docs/internals/07-shells.md) · [Architecture](docs/architecture.md) · [Unified gateway](services/agent-server/gateway/README.md) · [Hosted deployment](services/agent-server/control-plane/README.md)

Choose a workspace, assign or follow up on a task, and review approvals in the conversation. You can answer a pending approval even when no model is configured. If a sender loses confirmation, the task keeps the operation available for you to check against the receiver. A task receipt shows which operations were approved or denied in that run. The menu opens account, device and connection management. [Workbench guide](docs/guide.md)

Pair a device by public key and revoke its grant through the [device protocol](docs/protocol.md#device-pairing-and-revocation). The cockpit’s [global emergency stop](docs/protocol.md#global-emergency-stop) freezes managed task browsers across restarts. Take over a task browser from your phone or desktop and [save a download to that task](docs/protocol.md#remote-browser-input-and-downloads).

A paired iPhone can open [task approval notifications](docs/protocol.md#task-approval-notifications) to review the requested action before deciding.

The Mac development app can [open a task tab in your signed-in Chrome](docs/configuration.md#optional-task-browser).

On a Mac, [select one window for a task](docs/protocol.md#macos-single-window-operation) to press buttons, edit a field, scroll a list or preview a screenshot before sharing it with a screen model. You can also open a blank side chat from the desktop sidebar or the phone conversation drawer in one click for free-form discussion; its title fills in automatically from your first message, and you can rename, archive, or jump to execution source links from either layout. The desktop sidebar has a collapse button and folds away when a chat turn starts. Move the pointer to the left edge to open it temporarily. Chat shows tool progress and approval requests in the conversation. Select a Jeeves execution chat in the sidebar to open its task directly. Open a confirmed email draft from its task card or receipt to preview it alongside the chat.

Open a turn in the memory center to review its full tool calls and results, including file contents represented by a version reference in later model requests. A follow-up in the same workspace can recover recent tool observations with their original call identities. [Memory center](docs/internals/05-memory.md#510-memory-center) · [Model history](docs/internals/03-model-and-loop.md#315-tool-result-budget)

Settings shows the current Runtime tool switches under **Configuration inventory**. See the [guide](docs/guide.md) for scheduled skills and reviewed responsibilities.

![The Cowork workspace in the Jeeves macOS app](docs/assets/mac-cowork.png)

Coding tasks can run an approved CLI in a private Git worktree. A parent can integrate completed child checkpoints and run its own final tests. [Coding task protocol](docs/protocol.md)

Web and CLI share the active goal in the owner’s main chat. You can ask an unrelated question without clearing it. Jeeves asks for clarification when it cannot tell whether to resume. Use `/goal clear` in the CLI to remove the goal. Default main chat can propose personal preferences and recurring responsibilities for review. When two reports have similar names, identify the one to change and confirm the revised plan. For structured sources, [change reports](docs/operations.md#recurring-work-upgrades) can stay quiet until something important changes.

After a [cited research report](docs/guide.md#13-public-research) arrives in main chat, ask Jeeves to [follow the same sources](docs/operations.md#recurring-work-upgrades). Review the exact pages and frequency before checks begin.

A delegated task can carry earlier requirements quoted from the same owner conversation. These references do not grant permissions. [Task handoff](docs/internals/06-app-server.md)

Assign a tool task from the main chat and approve its exact outgoing arguments in Work. The standalone Engine accepts the same task lifecycle. After interruption, Jeeves checks available receiver evidence and holds an unverified delivery for reconciliation. A confirmed send is carried into the final receipt. With a file acceptance condition, a failed check returns the assignment to the same run for correction. The verified result has one final receipt. If the goal judge cannot read the conversation record or fit the full assignment and reply into its review, the task stops for you to check. While a task is paused, matching input is saved for its original run to use when you resume. Running tasks accept revisions and retain their declared evidence scope across restarts. If a connector upgrade prevents Jeeves from verifying that scope, the task waits for your review. For collection research, you can assign a registered pack and keep its original procedure and sources through an upgrade. [Standalone general tool tasks](docs/operations.md#standalone-general-tool-tasks)

Scheduled reminders in main chat include a message receipt in Work. Feishu reminders ask for approval per delivery. A schedule with only a purpose records a wake for review. Use `jeeves schedule history` to inspect cron and signed-event outcomes and skipped triggers. [Recurring work](docs/operations.md#recurring-work-upgrades)

Restarted tasks retain the model profile originally selected for the run.

## Install

Develop from the repository root with `just build`, `just check` and `just release-package`. See the [repository layout](docs/architecture.md#module-responsibilities).

**Hosted** users register or sign in at the service's public HTTPS origin. The browser and iOS PWA share the same account and workspace. Pair the Mac app with that account to authorize work in selected windows. [Cloud deployment](services/agent-server/control-plane/README.md)

**Personal self-hosting** starts with `just local-up` from the checkout. Create the owner account in the browser and connect a model. The Mac development app and browser share the Go gateway on port `8743`. The OS assigns the private Runtime port.

```bash
just local-up          # start the Go gateway and private Runtime, then open the browser
just desktop-build     # optional Mac development bundle
just desktop-open      # return to the original window if already running
```

[Recover a local Mac gateway connection](docs/operations.md#mac-desktop-app) if the desktop app reports that it cannot connect.

Ask about screenshots, compare sourced prices and review an action in Chat. Ask Jeeves to keep watching one of the compared prices, then adjust the threshold from your phone. Open **Work** to download deliverables, see acceptance checks, review changed lines and continue the task. [Getting started](docs/guide.md) · [Mac desktop app](docs/operations.md#mac-desktop-app)

Use [standalone general tool tasks](docs/operations.md#standalone-general-tool-tasks) to run one task with terminal approvals and the common model loop. Build the standalone `jeeves-engine-local` binary, or use `jeeves engine` from the umbrella command. All hosts use the same [command working-directory rules](docs/protocol.md).

Workbench operators can opt into an E2B sandbox for approved commands with a declared workspace file exchange. [E2B pilot](docs/operations.md#workbench-e2b-pilot)

## What the personal assistant product can do

Tell Jeeves what you need in your own words — even if the request is still vague. It turns an informal goal into a clear one, then delivers the result in the conversation. The kind of work spans information retrieval (web, internal and local sources), documents (slides, spreadsheets, Markdown), audio and video content, writing or improving programs, comparing prices and placing supported orders. [How conversation becomes work](docs/guide.md)

- **Resume an interrupted task** with its original assignment, even after a restart during model routing. If usage for the interrupted request is unknown, Jeeves asks whether to continue. [Task execution admission](docs/internals/06-app-server.md#task-execution-admission)
- **Converse** in the terminal, the dashboard, or a connected chat. Desktop side conversations can delegate durable work. A phone can read them and follow up on the same task from main chat. See [Feishu chat and approval cards](docs/guide.md#lark--feishu).
- **Research public sources** directly on network-enabled research turns without setting up MCP. Limit reads to an exact list of permitted pages. Resume a durable report with its original rules and inspect each cited excerpt. [Public research](docs/guide.md#13-public-research) · [Web extraction and public DNS](docs/configuration.md#search-and-evaluation) · [Quoting fetched text](docs/internals/04-tools.md#web)
- **Use Feishu business capabilities** through the official CLI and the `feishu-cli` skill (`just install-feishu-cli`); existing exec permissions and approvals apply
- **Remember**: semantic facts (FTS5, CJK-capable), dated episodes and procedural Skills, with local keyword retrieval on each full turn ([docs/architecture.md](docs/architecture.md))
- **Review personal learning**. Confirm an inferred preference or reusable method, and correct or forget it in Assistant. [Personal learning](docs/guide.md#6-memory)
- **Show its memory**: the dashboard's memory center opens the ledger, the memory library and the context meter; `/compact [focus]` compacts on demand ([docs/operations.md](docs/operations.md))
- **Act**: microkernel core (`run_command` when `runtime.exec_enabled=1`) + auto-mounted host-control MCP (`memory_*`, `outbox_draft`, `schedule_*`) + configured MCP servers + Skills + optional capability packs ([docs/configuration.md](docs/configuration.md))
- **Reach your calendar and mail**: CalDAV/ICS is read-only; IMAP reads with `BODY.PEEK`; SMTP drafts by default. A saved draft can later be sent with the scoped approval and receipt required for each live recipient and content pair. The phone shows the same task conversation as Mac Cowork and takes versioned send decisions in main chat. Feishu persists incoming events before ACK. Main chat can convert a queued task email into a recoverable draft and show its confirmed stop on the original task. For both chat and task mail, a lost final SMTP reply requires reconciliation ([docs/configuration.md](docs/configuration.md#calendar-and-email))
- **Morning briefing** — Ask Jeeves to prepare a [recurring report](docs/protocol.md#recurring-responsibilities) at 08:00. Confirm the sources, timing and delivery destination before activation.
- **Review recurring work in chat** before activation. An opt-in [calendar observation](docs/guide.md#8-schedules) can report overlapping events in private or suggest a review in main chat. Combine records from several sources with the time window, filters and fields shown on the review card, and open the run history in Work. [Recurring work](docs/protocol.md#recurring-responsibilities)
- **Limit unnecessary work**: the assistant checks what remains after each tool result. [Turn execution](docs/internals/03-model-and-loop.md#312-one-iteration) · [Model context](docs/architecture.md#context-budget-what-actually-reaches-the-model) · [Tool visibility policies](docs/configuration.md)
- **Grow on your say-so**: Settings holds Skills, MCP connectors and memory, and scheduled jobs sit under **Work → Long-term**; the [Connections page](docs/guide.md#connection-status) shows what needs attention, configures local calendar/mail, and starts supported OAuth authorization. Browse the catalog, add a custom MCP connection and switch individual tools on or off; `jeeves mcp tools` / `call` / `serve --control` inspect tools and bridge host-control capabilities, and `jeeves skill stage` imports an offline evaluation. Inspect the full proposal with `staged` and use its review digest to adopt or undo it. The resident Runtime renews bound MCP OAuth credentials. Configure MCP tool permissions in the [connector manifest](docs/configuration.md#connector-manifests). You add and delete your own entries, bundled ones are read-only.
- **Hook your own checks into the loop**: commands or HTTP endpoints in `<home>/hooks.json` run before and after each tool call, on a new message, and when the model wants to stop. They can block, rewrite a tool's input or add context, never grant permission. ([docs/configuration.md](docs/configuration.md#lifecycle-hooks-homehooksjson))
- **Follow the project's rules**: `AGENTS.md` / `AGENTS.override.md` / `CLAUDE.md` are discovered upwards from the working directory and joined into the per-turn tail ([docs/internals/06-app-server.md](docs/internals/06-app-server.md))
- **Keep assigned work moving**: Jeeves works in the same task until it can deliver or hits a condition that requires it to stop. A new assignment can wait for another task to pass verification. [Working on a long task](docs/operations.md#task-workers-and-leases)
- **Be examined**: deterministic and replay evals gate every release; calibration witnesses, paired cross-agent statistics, behavior failure maps and rubric evolution evaluate quality ([docs/internals/08-quality.md](docs/internals/08-quality.md))

### Built-in & host-control tools

| Tool | Purpose |
|---|---|
| `run_command` | reports the execution OS and runs sandboxed, allowlisted commands with standard `bash -c` semantics when `runtime.exec_enabled=1`. Relative working directories resolve inside the session workspace for both foreground and background commands. See [execution scope](docs/internals/04-tools.md) and [foreground deadline](docs/configuration.md). |
| `memory_search` / `memory_remember` / `memory_forget` / `memory_list` / `memory_episodes` | host-control MCP tools for semantic memory, facts, and episodes |
| `outbox_draft` | host-control MCP tool that writes message drafts into the outbox; never sends |
| `schedule_save` / `schedule_list` / `schedule_cancel` | host-control MCP tools for scheduled jobs in `state.db` |
| `find_symbol` / `repo_map` | bounded code navigation with the coding pack (use `/code` in minimal mode) ([details](docs/internals/04-tools.md)) |
| `delegate_task` | hand self-contained jobs to subagents; off unless `runtime.delegate_enabled=1` |
| `browser_observe` / `browser_act` / `browser_batch` | optional task browser with once-only approval, human takeover and bounded multi-step actions; open a browser for the task to enable these tools in minimal mode |
| `computer_observe` / `computer_act` | observe and act in the desktop window a person selected for this task ([Mac window controls](docs/operations.md#mac-desktop-app)) |
| `schedule_job` / `list_schedules` / `cancel_schedule` | file-declared recurring jobs (personal-ops pack) |

Tool failures return to the model as text; the loop never crashes on one.

### Providers and keys

The Runtime sizes each model response from the catalog and its available context. [Built-in model defaults](docs/configuration.md#built-in-default-models)

Twelve LLM providers are pre-adapted (`jeeves-model`), including local Ollama. `<home>/models-catalog.json` patches built-in defaults or adds a provider, and `scripts/gen_catalog.py` generates rows from [models.dev](https://models.dev) ([docs/configuration.md](docs/configuration.md)). In the REPL, `/model` lists configured profiles, `/model add ds deepseek deepseek-flash --env DEEPSEEK_API_KEY` adds one and `/model use ds` switches without a restart; the Web and desktop preferences have the same model menu. Each profile identifies its credential source ([SECURITY.md](SECURITY.md)). `jeeves runtime` requires `JEEVES_OPS_TOKEN` or `<home>/runtime-token` at startup ([docs/operations.md](docs/operations.md)).

Interrupted work with model-specific reasoning resumes on the original model endpoint. [Model fallback and recovery](docs/configuration.md#fallback-models)

Home exports include a file integrity manifest. [Backup and restore](docs/operations.md#data-and-backups)

## Documentation

| Document | Content |
|---|---|
| [docs/guide.md](docs/guide.md) | getting started: install, wizard, models, permissions, chat gateways, skills |
| [docs/architecture.md](docs/architecture.md) | deployment topology, module responsibilities, dependencies and turn lifecycle |
| [docs/architecture-target.zh.md](docs/architecture-target.zh.md) | target architecture: platform positioning, layering, execution modes, capability packs, profiles and products (Chinese baseline) |
| [Recurring work](docs/protocol.md#recurring-responsibilities) | Chat review, configurable triggers and actions, and migration |
| [docs/protocol.md](docs/protocol.md) | JSON-RPC methods, row identifiers, session list and detail responses, recurring duties and delivery approvals, notifications and error codes |
| [docs/configuration.md](docs/configuration.md) | runtime settings, model key rotation and recovery, and every `JEEVES_*` variable |
| [docs/operations.md](docs/operations.md) | deployment modes, backups, legacy database migration rehearsals and troubleshooting |
| [docs/limitations.md](docs/limitations.md) | known boundaries, each with the file to open next |
| [docs/internals/](docs/internals/README.md) | the implementation tutorial, one chapter per layer |
| [CONTRIBUTING.md](CONTRIBUTING.md) | engineering discipline and commit rules |
| [SECURITY.md](SECURITY.md) | the security model: credentials, capability boundaries, OAuth |

## Naming

| Purpose | Name |
|---|---|
| GitHub repository | `ChrisVip001/Jeeves` |
| Rust CLI crate | `jeeves-cli` |
| Rust crate prefix | `jeeves-` |
| CLI binary | `jeeves` |
| Persona | Jeeves |
| Env vars | `JEEVES_*` |
| State directory | `.jeeves/` |

English | [简体中文](README.zh.md) · Code is MIT.
