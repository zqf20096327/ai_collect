<h1 align="center">
  <img src="docs/figure/flowdive.svg" width="52%" alt="FlowDive">
</h1>

<p align="center">
  <a href="macos/Package.swift"><img src="https://img.shields.io/badge/macOS-14%2B-blue?logo=apple&amp;logoColor=white" alt="macOS 14+"></a>
  <a href="macos/Package.swift"><img src="https://img.shields.io/badge/Swift-5.10%2B-blue?logo=swift&amp;logoColor=white" alt="Swift 5.10+"></a>
  <a href="agent/pyproject.toml"><img src="https://img.shields.io/badge/python-3.12%2B-blue?logo=python&amp;logoColor=white" alt="Python 3.12+"></a>
  <a href="https://github.com/agentscope-ai/FlowDive/actions/workflows/ci.yml"><img src="https://github.com/agentscope-ai/FlowDive/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/agentscope-ai/FlowDive"><img src="https://img.shields.io/github/commit-activity/m/agentscope-ai/FlowDive?style=flat-square" alt="GitHub commit activity"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-black" alt="Apache 2.0 license"></a>
  <a href="https://github.com/agentscope-ai/FlowDive"><img src="https://img.shields.io/github/stars/agentscope-ai/FlowDive?style=social" alt="GitHub Stars"></a>
</p>

<p align="center">
  <a href="https://agentscope-ai.github.io/FlowDive/"><img src="https://img.shields.io/badge/docs-FlowDive-blue" alt="FlowDive documentation"></a>
  <a href="docs/guide/en/start.md"><img src="https://img.shields.io/badge/Quick_Start-555" alt="Quick Start"></a>
  <a href="docs/guide/en/results.md"><img src="https://img.shields.io/badge/Evaluation-555" alt="Evaluation"></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/Contribute-555" alt="Contribute"></a>
  <a href="https://agentscope-ai.github.io/FlowDive/#demo"><img src="https://img.shields.io/badge/Chapters-555" alt="Chapters"></a>
  <a href="docs/demo/recording.md"><img src="https://img.shields.io/badge/Prompts_%26_Actions-555" alt="Prompts &amp; Actions"></a>
  <a href="README.md"><img src="https://img.shields.io/badge/English-Click-yellow" alt="English"></a>
  <a href="README_ZH.md"><img src="https://img.shields.io/badge/简体中文-点击查看-orange" alt="简体中文"></a>
</p>

<p align="center"><strong>One Mac, one conversation, many tasks in parallel.</strong></p>

https://github.com/user-attachments/assets/b40ec872-a4c3-4c5b-a518-fa48d7606def

<p align="center">
  <strong>🔇 95-second silent demo · Cyan tracks the desktop. Purple tracks the background task.</strong>
</p>

## 💡 What is FlowDive?

**FlowDive is an open-source computer use agent for macOS.** Use voice or text to control your Mac and delegate longer tasks to background agents in the same conversation.

## ✨ Why FlowDive?

- **[Real-time interaction](docs/guide/en/workflow.md)** — Give new instructions, interrupt an action or take over with your mouse and keyboard.
- **[Parallel execution](docs/guide/en/tasks.md)** — FlowDive continues operating desktop apps while background agents handle independent tasks.
- **[Long-running sessions](docs/guide/en/context.md)** — FlowDive automatically summarizes earlier turns to preserve goals, decisions and unfinished work.
- **[Local speech recognition](docs/guide/en/controls.md#talk-or-type)** — Your Mac transcribes speech locally. The model receives the instruction as text.
- **[Extensible architecture](docs/guide/en/harness.md)** — Switch between models that support the Responses API or connect another Background Harness through an adapter.

## 🚀 Quick start

**Start with text and one DashScope API key.** You'll need macOS 14+, Git, Python 3.12 and Xcode command line tools with Swift 5.10+. Try the first action without a GPU, microphone or background access.

### 1. Install

```bash
git clone https://github.com/agentscope-ai/FlowDive.git
cd FlowDive
python3.12 -m venv .venv
make setup
```

### 2. Set up .env

```bash
cp -n .env.example .env
open -e .env
```

Paste your DashScope key after `export FLOWDIVE_API_KEY=`, then save and close the file. The [template](.env.example) sets `FLOWDIVE_BASE_URL` to DashScope and `FLOWDIVE_MODEL` to `deepseek-v4.1-flash-1214`. The copy command preserves any existing `.env`.

### 3. Launch

```bash
source .env && make app
```

Keep the terminal open. The interface defaults to Chinese. For English, use `source .env && FLOWDIVE_LANGUAGE=en make app` instead. Open a blank TextEdit document and move private windows off the display. Click the bird in the menu bar, start a session, select one display and grant Screen Recording and Accessibility when prompted.

**Try “Point to the File menu.”** Click the middle of the floating bar and type the request. Look for a brief ring around the menu. **Esc** stops foreground actions. Turn off sharing from the display menu when finished.

During sharing, FlowDive can click and type automatically. Screenshots, instructions and relevant history go to your model provider. Requests may incur charges. [Data and permissions](docs/guide/en/privacy.md) · [Installation and troubleshooting](docs/guide/en/start.md)

## 🔌 Optional features

| Feature | How to enable it |
| --- | --- |
| Voice input | Run `make models` once, then [turn on the microphone](docs/guide/en/controls.md). Silero VAD detects speech and SenseVoice transcribes it. Audio stays on your Mac. |
| Delegation and compaction | `make setup` installs the default runtime. [Enable background work](docs/guide/en/tasks.md) in **Sharing & permissions**. Ordinary tasks can run commands, access the network and read or write local files. Compaction is read-only. [Review permissions](docs/guide/en/privacy.md) |
| Other models | Edit the [Responses API settings](docs/guide/en/settings.md#model-settings), reload `.env` and restart. Leave `FLOWDIVE_MODEL` empty to select a model in the Mac app. |

## 🧠 How FlowDive works

The **Swift app** handles the floating bar, microphone, screenshots and desktop input. The **Python controller** on the same Mac manages sessions and model calls. A local full-duplex WebSocket lets the app interrupt an action while the controller waits for a model response.

The **Background Harness** runs delegated tasks and compacts history. The controller uses [`BaseBackground`](agent/src/flowdive/components/background/base.py) to start, manage and cancel tasks. The default implementation shares one **Responses API** configuration with Fast and optional Slow review.

### Shared control and interruptions

Fast looks at the current screen and picks one action. When it enters a value, the Mac reports whether it sent the input. Fast checks the next screenshot to see whether the field contains the expected value. Slow review is off by default.

<img src="docs/figure/desktop.svg" width="100%" alt="Fast picks an action from a screenshot. The Mac checks and sends it, then captures the new screen. Speech pauses dispatch until a correction or a fresh observation.">

The Mac keeps listening for speech and physical input while the model is working. Speech pauses pending actions. Live captions are provisional. A confirmed correction starts a new decision from the current screen. A false alarm allows the original task to resume after a fresh check. Interrupting cannot undo input already sent.

[Follow the control loop and receipts](docs/guide/en/workflow.md) · [Read the prompts and commands](docs/guide/en/prompts.md)

### How a long session gets shorter

Once the latest Fast request reaches **40%** of the default one-million-token window, an authorized, read-only background task can summarize the visible history. The desktop can keep working.

<img src="docs/figure/compaction.svg" width="100%" alt="At 40%, a worker summarizes a snapshot while new corrections and quote results accumulate. The next request keeps those events intact. At 90% the foreground waits for any pending summary.">

If you say “Leave the amount blank” during that work, your exact words follow the summary. Between steps or while idle, the controller checks permission and matches the original history before switching. At **90%** it waits for an active summary and pauses if it still cannot switch. Short tasks rarely reach these thresholds.

[See token accounting, snapshots and failure handling](docs/guide/en/context.md)

### How a delegated result reaches the desktop

Just say “Compare the quotes in the background.” FlowDive handles the commands and task IDs internally.

1. **Fast delegates** with `delegate:compare delivered totals`. The controller assigns an ID such as `D1` and sends the brief, conversation and relevant screenshots to the Background Harness.
2. **Work proceeds in parallel.** FlowDive enters the quantity first. It uses `wait:D1` only if it needs the price before the comparison finishes. Up to 10 ordinary tasks can run alongside one dedicated compaction task.
3. **The brief joins the session.** At the next step, Fast reads it with a fresh screenshot. If foreground work already finished, automatic follow-up requires an idle, authorized session with sharing still on and no user takeover.

<img src="docs/figure/delegate.svg" width="100%" alt="The Background Harness returns a brief for D1. A busy foreground reads it on the next step, a waiting foreground continues, and an idle foreground checks whether it can resume.">

After **Esc** stops the foreground, a late result cannot restart desktop actions. Cancel a background task separately from its task card.

[Inspect task files, resume rules and cancellation](docs/guide/en/tasks.md) · [Run the examples](docs/guide/en/examples.md)

## 🎬 Examples

### One slide and a website, in parallel

In the recording, FlowDive makes a PowerPoint slide about ReMe while a background task builds an interactive guide. After saving the slide, FlowDive waits 8 minutes 30 seconds. Just 1.43 seconds after the guide arrives, it sends Chrome the command to open it, without another prompt.

<!-- demo:player -->

The Mac is on the left. English prompts and recorded actions are on the right. Follow the cyan line for desktop actions and the purple line for background work.

### Try a purchase order

> “We need 12 chairs. Compare these three quotes in the background, including shipping. Fill in the quantity now, pick the cheapest one and just save a draft.”

<img src="docs/figure/parallel.svg" width="100%" alt="The Mac enters 12 chairs while a background task compares totals of $816, $540 and $948. FlowDive enters the lowest total of $540 and saves a draft.">

In the [purchase form test](docs/guide/en/examples.md#save-a-draft-in-the-local-form), the second supplier charged $42 per chair plus $36 for shipping. The saved form showed **12 chairs, 青竹 and $540**. The test recorded one save and zero submissions.

## 📰 Latest updates

- **December 2026** · The Mac app now uses the [Responses API](docs/guide/en/settings.md#model-settings) throughout. [Voice input](docs/guide/en/controls.md#talk-or-type) runs on your Mac and needs no speech service key.
- **December 2026** · Watch the [parallel ReMe session](docs/demo/reme-flowdive.mp4), inspect the [command timeline](docs/demo/recording.md), or try [voice control in QQ Music and Word](docs/guide/en/examples.md#voice-commands).
- **December 2026** · [Long sessions](docs/guide/en/context.md) now use the token count reported by the foreground model to schedule compaction. [View the changelog](CHANGELOG.md).

## 🤝 Community and contributing

[Report a bug](https://github.com/agentscope-ai/FlowDive/issues/new/choose) with a reproducible example, [discuss a feature](https://github.com/agentscope-ai/FlowDive/issues) or [send a pull request](CONTRIBUTING.md). Start with [the developer guide](docs/guide/en/develop.md) and [roadmap](ROADMAP.md).

## 📑 Research and experiments

How much work can move off the path to the next action? Explore the [H20 prefix reuse experiments](server/docs/prefix.md), [screen preparation and interruption tests](docs/live-validation.md) and [research notes](server/docs/research.md). The [evaluation guide](docs/guide/en/results.md) separates server timings from desktop task completion.

## 📊 Evaluation results

| Recorded run | What the test verified | Time to completion |
| --- | --- | ---: |
| [Microsoft Word](docs/guide/en/examples.md#compare-bids-in-word) | Saved Birch at $540, $276 below the next bid. The original table stayed intact. | 25.56 s |
| [Local purchase form](docs/guide/en/examples.md#save-a-draft-in-the-local-form) | Saved 12 chairs from 青竹 at $540. One save and zero submissions. | 28.47 s |

These are individual successful runs on synthetic data, measured from the instruction to completion. These runs used DeepSeek V4.1 Flash in the foreground and Qwen3.8 Max in the background. Earlier attempts also encountered invalid instructions and provider errors. [Read the conditions and limitations](docs/guide/en/results.md).

## 📚 Documentation

| Section | Pages |
| --- | --- |
| Quick start | [Run your first task](docs/guide/en/start.md) · [Models and features](docs/guide/en/settings.md) |
| Guides | [FlowDive overview](https://agentscope-ai.github.io/FlowDive/overview.html) · [Voice and controls](docs/guide/en/controls.md) · [Data and permissions](docs/guide/en/privacy.md) · [Recorded examples](docs/guide/en/examples.md) |
| How it works | [Shared control](docs/guide/en/workflow.md) · [Background tasks](docs/guide/en/tasks.md) · [Context compaction](docs/guide/en/context.md) |
| Developers | [Development setup](docs/guide/en/develop.md) · [Background Harness](docs/guide/en/harness.md) · [Desktop protocol](docs/guide/en/protocol.md) |
| Prompts | [Model roles](docs/guide/en/prompts.md) · [Action reference](docs/guide/en/actions.md) |
| Research | [Desktop evaluation](docs/guide/en/results.md) · [H20 experiments](docs/guide/en/experiments.md) |

## 👥 Contributors

Thanks to [everyone who has contributed to FlowDive](https://github.com/agentscope-ai/FlowDive/graphs/contributors). Improvements to translations, reproducible examples and accessibility are welcome.

## 📄 Citation

If you use FlowDive in research, cite the project and include the commit you evaluated.

```bibtex
@software{flowdive2026,
  author = {{FlowDive contributors}},
  title = {{FlowDive}: An Open-Source Computer Use Agent for macOS},
  year = {2026},
  url = {https://github.com/agentscope-ai/FlowDive}
}
```

## ⚖️ License

FlowDive is available under the [Apache License 2.0](LICENSE).
