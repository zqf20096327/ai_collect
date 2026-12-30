![Jeeves](docs/assets/jeeves.svg)

**English** · [简体中文](README.zh.md) · [Documentation](docs/README.md) · [What's new in 0.2.0](CHANGELOG.md) · [Contribute](CONTRIBUTING.md)

# Jeeves

**Jeeves is an open-source, general-purpose personal agent that works with your local files and tools, then follows up on your schedule.**

[Quick start](#quick-start) · [Try without a model account](docs/rehearsal.md) · [Benchmark results and methodology](docs/evaluation.md#six-clis-on-gpt-62-sol) · [Security](SECURITY.md) · [MIT license](LICENSE) · [![Build and test](https://github.com/ChrisVip001/Jeeves/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/ChrisVip001/Jeeves/actions/workflows/ci.yml)

## Project highlights

- **You set the goal. The model chooses the steps.** Each result helps the model decide what to read, change or verify and when to answer. If your needs change, [add instructions mid-task](docs/products.md#start-with-a-question) to guide the next decision.
- **One small interface for the tools you already use.** The workbench’s [thin harness](docs/architecture.md#what-makes-a-harness-thin) exposes one tool, `bash`, which the model can call several times in one decision. In native mode it can combine commands and scripts, read trusted skills on demand and call [configured MCP services](docs/local-execution.md#extend-jeeves).
- **Pick up where you left off.** The terminal, browser and desktop app share local sessions. Link conversations and follow-ups across workspaces to [one task](docs/products.md#keep-related-work-in-one-task). Return from a check result to the original conversation or [continue from an earlier version](docs/products.md#revise-an-earlier-result) of a file.
- **You decide what carries over.** Choose which [preferences](docs/products.md#commitments-and-preferences) to save, which tasks to share them with and when to quote them in a chat. Each preference has a source and a revision. Sharing it grants no permission to act. Correcting or forgetting it invalidates earlier shares while confirmed commitments stay in effect.
- **Follow-ups outlast the chat.** The local service sends reminders, compares files and catches up on restart without calling a model. On systems that support isolation, [authorize background work](docs/products.md#authorize-background-work) to involve a model only when a file changes. You set the inputs, spending limit and expiry.
- **Check progress even if a reply never arrives.** The host checks permissions before execution and records model replies, command receipts and available file diffs separately. If a command’s effects are uncertain, Jeeves [pauses for review](docs/local-execution.md#review-changes-and-recover) on restart to avoid running it twice.

**Project direction.** Today, Jeeves keeps sessions, tasks and preferences in one local data directory (`JEEVES_HOME`). Our goal is a personal agent with a consistent identity and lasting memory that manages long-term work across environments.

## Quick start

![Jeeves workbench changes the cart calculation, runs three tests and shows the one-line diff](docs/assets/general-en.png)

*The Jeeves workbench 0.2.0 in a disposable project. A scripted model chose the command. Jeeves ran it, executed the tests and captured the diff.*

> [!WARNING]
> The default **native shell** runs with your account's permissions. Jeeves prompts for recognized risks. You can require confirmation for every model command group. For a restricted shell on macOS, choose **Isolated** when starting a session. The host still sends context and command results to your model. Use a VM or container for untrusted projects. [Execution boundaries](SECURITY.md)

On macOS or Linux, install Rust 1.100 or later, Cargo, Git and Bash. Clone this repository, then run these commands from its root to build Jeeves and open a temporary project in your browser.

```sh
cargo build --locked --release -p jeeves-cli --bin jeeves
export PATH="$PWD/target/release:$PATH"
trial=$(mktemp -d)
(cd "$trial" && jeeves web)
```

1. Open **Settings → Models → Add connection**. Choose a provider and confirm which connection new conversations use. Provider charges may apply.
2. Check **Work in** and pick a task.
   - **Reconcile orders.** “Create `orders.csv` with columns for order ID, amount paid and refund. Use three rows, `A,100,0`, `A,100,0` and `B,80,20`. Deduplicate by order ID, subtract refunds and write the calculation and net sales to `report.md`. Keep the CSV intact.” Open the report and check that net sales equal **160**.
   - **Write code.** “Write a function that totals a cart, add a test for zero items, and run it.”
3. Open the generated files, **Execution details** and **Changes** to see which commands succeeded and which files changed. You can also run a check you trust in the working directory, such as `npm test` in a project with a test script.
4. In a file preview, choose **Check later**, review the version and set a time. Find the result in **Follow-ups** and return to the conversation. The local service checks while running and catches up on restart. Ctrl+C stops the foreground server.

| To continue | Run from the checkout in the same shell |
|---|---|
| Start the terminal UI in the trial folder | `jeeves --cwd "$trial"` |
| Continue the last session there | `(cd "$trial" && jeeves -c)` |
| List local follow-ups and results | `jeeves follow` |
| Use a script | `(cd "$trial" && jeeves -p "Run the tests" --json)` |
| Update the signed macOS Dock app with an Apple Development certificate | `npm ci --prefix clients/desktop && npm --prefix clients/desktop run app:mac` |
| Launch the Electron app from source | `npm ci --prefix clients/desktop && npm --prefix clients/desktop run app:source` |

See the [local guide](docs/local-execution.md) for desktop prerequisites, ChatGPT, Copilot, Vertex AI, API keys, model selection, skills, MCP and recovery. **0.2.0 is a source release.** Build the desktop app locally with Node.js 22.12 or later and npm.

Try [desktop control on Mac](docs/desktop-control.md) with a Responses connection that supports GPT-6.1 Terra or a DeepSeek connection. Press **⌘⇧Space** and ask “Where is the date field? Point it out.” After granting access, try “Change it to Friday. Leave it unsaved.” To keep working in another app, select **后台操作** (background control) and check the target window before granting access. Use **−** to collapse the bar. Press Esc to take over.

## How to check the outcome

The [Rust kernel](engine/kernel/src/loop.rs) connects a [model](engine/kernel/src/model.rs) to an [environment](engine/kernel/src/action.rs) and pairs each call with its result. An environment offers zero or one action. Look at the evidence for each kind of work to see what finished.

| Capability | What counts as done | Try it |
|---|---|---|
| **Workbench** · files and code | Inspect the diff and run independent checks against that revision. | [Local app](docs/local-execution.md) · [Session tests](jeeves/tests/workbench.rs) |
| **Memory** · shared preferences | Correcting or forgetting a preference invalidates earlier shares. | [Preference walkthrough](docs/rehearsal.md#correct-a-shared-preference) · [Memory implementation](jeeves/src/memory.rs) · [Permission tests](jeeves/tests/work.rs) |
| **Commitments** · follow-ups | A rescheduled reminder reaches the local inbox once, at the new revision. | [Workbench guide](docs/products.md) · [Rescheduling walkthrough](docs/rehearsal.md#reschedule-a-reminder) |
| **Handoff** · simulator | A matching receipt confirms the requested handoff. Physical operation stays disabled. | [Receipt tests](environments/physical/tests/handoff.rs) · [Hardware lockout](environments/physical/tests/lockout.rs) |

The [workbench guide](docs/products.md) shows how to schedule a weekly check or attach a simulated handoff to a completed file check. You can also [follow a decision through the source](docs/architecture.md).

## Help improve Jeeves

Star Jeeves on GitHub to find it again, or check the [changelog](CHANGELOG.md) for updates. Have a task you'd like Jeeves to handle every week? [Tell us what you need and how you'd check the result](https://github.com/ChrisVip001/Jeeves/issues/new?template=feature_request.yml).

A useful contribution can start with a single failing case. Can a session recover after an interrupted command? Does a long model name still fit at laptop width? Can another person reproduce the result without your credentials?

- [Run the local checks](docs/rehearsal.md) to inspect command outcomes, file changes and session state after an interruption.
- [Choose a first change](CONTRIBUTING.md) or [open an issue](https://github.com/ChrisVip001/Jeeves/issues/new/choose). English and Chinese are both welcome.
- Report sensitive findings through the [private reporting process](SECURITY.md).

Jeeves is distributed under the [MIT license](LICENSE). [Model icons](clients/cli/assets/model-icons.LICENSE) and [file icons](clients/web/file-icons.LICENSE) carry their own notices.
