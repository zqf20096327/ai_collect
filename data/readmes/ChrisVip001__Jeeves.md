![Jeeves](docs/assets/jeeves.svg)

**English** · [简体中文](README.zh.md) · [Docs](docs/README.md) · [Architecture](docs/architecture.md) · [Contribute](CONTRIBUTING.md) · [Releases](https://github.com/ChrisVip001/Jeeves/releases)

[![CI](https://github.com/ChrisVip001/Jeeves/actions/workflows/ci.yml/badge.svg)](https://github.com/ChrisVip001/Jeeves/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/github/license/ChrisVip001/Jeeves)](LICENSE)
[![Release](https://img.shields.io/github/v/release/ChrisVip001/Jeeves)](https://github.com/ChrisVip001/Jeeves/releases/latest)

# Jeeves · An open-source agent engine for frontier LLMs

**One model tool, `run_command`, serves both agents.** Start with Bash and add research, browser control or long-term memory. The model can discover operations on demand and request several independent calls in one reply. You choose the model and define what counts as done. The Rust engine manages context, handles approvals, resumes interrupted tasks and checks results against your criteria.

[![Can an approval survive a reload? Watch the Jeeves Studio demo](docs/assets/jeeves-studio-en.gif)](https://cdn.jsdelivr.net/gh/ChrisVip001/Jeeves@main/docs/assets/jeeves-studio-en.mp4)

**Click the preview to watch the 30-second demo with sound** · [View the original MP4](docs/assets/jeeves-studio-en.mp4)

We built two agents on the same engine. Each runs independently, or you can use them together to get ready for a Friday release.

- [**Studio · General-purpose agent**](products/studio/README.md) helps you fix a bug, run tests and draft release notes. [Run a checked task in chat](docs/protocol.md#main-human-interaction) to catch omissions before you save the result.
- [**Jeeves · Personal agent**](products/jeeves/README.md) remembers preferences you confirm and tracks commitments like sending the notes to early users on Friday. You can let it follow updates to the draft while keeping the text in Studio.

Both agents work with [GPT, Claude, Gemini, DeepSeek and other models](docs/configuration.md#built-in-default-models). Check [default reasoning effort and profile overrides](docs/configuration.md#per-model-capability-declarations) or [run a local model with Ollama](docs/configuration.md#local-inference-ollama).

[Launch Studio](docs/operations.md#studio) · [Try the personal agent](docs/guide.md) · [Run a demo without an API key](#run-a-standalone-agent) · [Contribute](#help-build-jeeves)

## Try the two agents

On macOS or Linux, [set up your development environment](CONTRIBUTING.md#set-up-a-checkout) and clone the repository. Remote model providers may charge for requests.

```sh
git clone https://github.com/ChrisVip001/Jeeves.git
cd Jeeves
```

**Try Studio.** [Connect a model](docs/operations.md#studio) and open a project in the terminal, browser or development desktop app. Each project can hold multiple conversations. Try this request and save the answer as your first draft.

> Read the last five commits in this repository. Write short release notes covering changes a user would notice. Link each item to its commit and list anything you're unsure about separately.

For a file delivery, you can [bind an acceptance command to the file](docs/protocol.md#receipts-and-command-acceptance). Studio checks that the output changed and that the same version survived verification.

For a repository bug, ask Studio to [trace a caller, test a copy and show the diff](products/studio/README.md#working-on-code). You can recover the latest task evidence after a disconnect with `jeeves-work delivery TASK`.

Want to inspect edits first? Run [`jeeves studio --review`](docs/operations.md#studio) in a Git repository to edit a copy of tracked files and review the patch on exit.

**Try the personal agent.** Run `just local-up` from the checkout and follow the [setup guide](docs/guide.md) to create the owner account and connect a model. Save a preference such as “Start my briefings with decisions you need from me.” Confirm it, then try a new private chat.

**Use them together.** Follow the [terminal walkthrough](docs/operations.md#references-and-the-personal-inbox) to confirm a commitment and let the personal agent follow revisions to one document. Open your inbox while both local services are online to check for updates. Revoke access and the inbox stops showing updates for that document.

<details>
<summary>See the macOS workspace</summary>

![Jeeves workspace in the macOS app](docs/assets/mac-cowork.png)

</details>

## Run a standalone agent

All you need is Rust 1.100+ and Cargo. Run this example from the repository root. It uses a local scripted model and needs no API key or background service. The first build downloads dependencies.

```sh
cargo run --locked -p jeeves-engine-host --example independent
```

```text
Inventory: 7 boxes, 84 units, one run, one receipt awaiting review.
```

This agent can count inventory with shell access disabled. It exits while waiting for the warehouse, receives the same count twice after restarting and produces a single result for review. Change the model's answer from 84 to 85 to see how the [verification code](hosts/engine/examples/independent.rs) catches the mistake. [Follow the tutorial →](docs/first-agent.md)

![The standalone example: one run, one receipt, awaiting review](docs/assets/jeeves-demo.gif)

## Build on the engine

Start with [the local host](docs/operations.md#standalone-general-tool-tasks) to work in a directory. Connect existing tools over [MCP](docs/operations.md#mcp-servers) without adding a function declaration for each one to every model request. The [product architecture](docs/product-architecture.md) shows how the two agents share the engine while keeping their conversations and settings separate.

In a local Studio session, [`studio-code`](products/studio/README.md#working-on-code) can locate a Python symbol, preview a patch, or edit a file and test the change in a copy. Saving the output keeps the same source lines visible. For long results the agent can read omitted lines from [saved command output](docs/internals/04-tools.md#run_command). The [execution loop](docs/internals/03-model-and-loop.md#315-context-and-tool-output) keeps earlier results stable between ordinary tool calls.

Have a test for a specific file? [Ask Studio to check it after edits](docs/protocol.md#recovering-a-checked-file). The host can send failures back for repair and keep a passing version for download without overwriting your work. On macOS, see [running project tests in a restricted workspace](docs/operations.md#restricted-macos-commands).

| What you want to change | Start here |
|---|---|
| How an agent reasons, uses context or recovers | [Core](core/) · [Model and loop](docs/internals/03-model-and-loop.md) |
| What it can do | [Coding, research, computer use and personal operations](capabilities/) · [Tool contracts](docs/internals/04-tools.md) |
| How to embed it in your product | [Engine assembly](hosts/engine/) · [Local host](hosts/local/) · [JSON-RPC host](hosts/app-server/) |
| How the general agent organizes projects, chats and revisions | [Studio](products/studio/) · [Document operations](products/studio/src/documents.rs) |
| How the assistant interprets and follows up on a request | [Jeeves product](products/jeeves/) · [Profile](products/jeeves/profile.toml) |
| How people reach the same agent | [Clients](clients/) · [Services](services/) · [Protocol](docs/protocol.md) |

<details>
<summary>Explore the tool inventory and permission switches</summary>

### Built-in & host-control tools

When actions are available the model gets one tool, `run_command`. It takes `command` and optionally `timeout_s`. Run Bash or ask `jeeves --help` which operations this session permits. The host checks permissions for each operation. [Tools and permissions →](docs/internals/04-tools.md#what-the-model-sees)

| Interface or operation | Purpose |
|---|---|
| `run_command` | runs sandboxed, allowlisted commands with standard `bash -c` semantics when `runtime.exec_enabled=1`. Relative working directories resolve inside the session workspace for both foreground and background commands. See [execution scope](docs/internals/04-tools.md) and [foreground deadline](docs/configuration.md). [Revoke command grants](docs/internals/04-tools.md#credential-vault) · [Review offline skills](docs/internals/05-memory.md#58-skills) |
| `memory_search` / `memory_remember` / `memory_forget` / `memory_list` / `memory_episodes` | host-control MCP tools for semantic memory, facts, and episodes |
| `outbox_draft` | host-control MCP tool that writes message drafts into the outbox; never sends |
| `schedule_save` / `schedule_list` / `schedule_cancel` | host-control MCP tools for scheduled jobs in `state.db` |
| `find_symbol` / `repo_map` | bounded code navigation with the coding pack (use `/code` in minimal mode) ([details](docs/internals/04-tools.md)) |
| `browser_observe` / `browser_act` / `browser_batch` | optional task browser with once-only approval, human takeover and bounded multi-step actions; open a browser for the task to enable these tools in minimal mode |
| `computer_observe` / `computer_act` | observe and act in the desktop window a person selected for this task ([Mac window controls](docs/operations.md#mac-desktop-app)) |
| `schedule_job` / `list_schedules` / `cancel_schedule` | file-declared recurring jobs (personal-ops pack) |

Tool failures return to the model as text; the loop never crashes on one.

</details>

## Help build Jeeves

**What would you love to hand off to an agent but still hesitate to trust it with?** [Tell us](https://github.com/ChrisVip001/Jeeves/issues/new?template=feature_request.yml) using synthetic data. Describe the job, the mistake you worry about and how you'd check the result.

- **Evaluate agents.** Pick one of [95 public benchmark cases](evals/cross-agent/README.md) or turn a failure into a [regression test](docs/testing.md#add-a-regression).
- **Work on the engine.** Run `just smoke-studio` with a local scripted model to check approvals, restart recovery and access between products. Then try [changing the requirements halfway through a long task](docs/testing.md#long-task-recovery).
- **Make your first contribution.** Try the tutorial and clarify the first step that trips you up. The [contributor guide](CONTRIBUTING.md) also suggests starter tasks in Rust and the web client.

If Jeeves helps you, give it a star on [GitHub](https://github.com/ChrisVip001/Jeeves). We'd love to see the agent you build with it.

[Roadmap](docs/planning/two-products.md) · [Known limits](docs/limitations.md) · [Permissions](docs/guide.md#4-permissions) · [Two-product checks](docs/testing.md#two-product-checks)

[Report a bug](https://github.com/ChrisVip001/Jeeves/issues/new?template=bug_report.yml) · [Propose a feature](https://github.com/ChrisVip001/Jeeves/issues/new?template=feature_request.yml) · [Security](SECURITY.md) · [MIT license](LICENSE)
