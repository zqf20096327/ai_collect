# Ouroboros

<a href="https://github.com/oslook/github-trending/blob/1d61d20a46f66a9590286bf23a8ce8db99be3acf/2026-08-04/python_weekly_trending.json"><img src="assets/github-trending.svg" width="250" height="55" alt="GitHub Trending: #9 Python weekly, August 2026"></a>

[![GitHub stars](https://img.shields.io/github/stars/razzant/ouroboros?style=flat&logo=github)](https://github.com/razzant/ouroboros/stargazers)
[![Downloads](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Frazzant%2Fouroboros%2Fbadges%2Fdownloads.json)](https://ouroboros-agent.ai/install/)
[![Website](https://img.shields.io/badge/website-ouroboros--agent.ai-c93545.svg)](https://ouroboros-agent.ai/)
[![Technical report](https://img.shields.io/badge/technical_report-arXiv%3A2608.08311-b31b1b.svg)](https://arxiv.org/abs/2608.08311)
[![Best of Agent Harnesses](https://img.shields.io/badge/%F0%9F%8F%86_Best_of-Agent_Harnesses-5ac4bf)](https://github.com/RyanAlberts/best-of-Agent-Harnesses#ouroboros-2)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![macOS 12+](https://img.shields.io/badge/macOS-12%2B-black.svg)][download-macos-arm64]
[![Linux](https://img.shields.io/badge/Linux-x86__64-orange.svg)](https://ouroboros-agent.ai/install/#linux)
[![Windows](https://img.shields.io/badge/Windows-x64-blue.svg)][download-windows-setup-x64]
[![OuroborosHub](https://img.shields.io/badge/OuroborosHub-skills%20marketplace-8A2BE2.svg)](https://github.com/razzant/OuroborosHub)
[![Version 7.13.3](https://img.shields.io/badge/version-7.13.3-green.svg)](VERSION)

Ouroboros is an open-source, general-purpose AI agent whose identity, durable memory, and history continue across tasks and restarts. It works on external projects, coordinates a live swarm of specialist agents, and can rewrite the implementation it runs on, including its code, architecture, prompts, tools, and dependencies. Reflection can also change how it understands itself without severing that continuity.

It runs as a native desktop app or through a headless CLI. The runtime keeps its repository, durable memory, history, and interface on your machine, while model inference can use remote APIs you configure or a local GGUF model.

Ouroboros sends no telemetry by default, and the official project operates no usage or crash-report collection. A deployment can connect its own monitoring tools to its local records and choose what they receive; local history stays on the machine either way. Requests through OpenRouter carry the app name, which OpenRouter uses for its public app statistics.

> **Changing Ouroboros? Coding agents and people must read [CONTRIBUTING.md](CONTRIBUTING.md) before editing.** It defines the required project context, verification, and separate-agent review flow.

## Download Ouroboros

> **Just want to use Ouroboros? Click the download for your platform below. You do not need to clone this repository or install Python or uv.**

Desktop downloads bundle CPython 3.12.15 and SQLite 3.53.1. In-app Update replaces the repository and its packages, not that interpreter: install the app again to get this runtime. Apps up to 7.11.0 bundle Python 3.10 and keep Pillow 12.3, without the image-decoder fixes of Pillow 13: run Update in the installed app first, then install the new app ([order and checks](docs/DEPLOYMENT.md#moving-an-installed-app-to-a-new-bundled-python)).

- **macOS 12+ on Apple silicon:** [**Download for macOS (.dmg)**][download-macos-arm64]
- **Windows x64:** [**Download for Windows (.exe)**][download-windows-setup-x64] or the [portable ZIP][download-windows-x64]
- **Debian, Ubuntu, or Astra Linux x86_64:** [**Download the Debian package (.deb)**][download-linux-deb-amd64]
- **Fedora or RHEL x86_64:** [**Download the RPM package (.rpm)**][download-linux-rpm-x86_64]
- **RED OS 8 x86_64:** [**Download the RED OS package (.rpm)**][download-linux-rpm-red80-x86_64]
- **Other Linux x86_64:** [**Download the portable AppImage**][download-linux-appimage-x86_64] or the [tar.gz archive][download-linux-x86_64]

**Android (experimental, Magisk-rooted ARM64):** [Installation and qualification guide](docs/ANDROID_INSTALL.md). Its USB setup requires Python and adb.

Files named `SHA256SUMS`, `release-evidence.json`, `release-smoke-*.json`, and `sbom-*.cdx.json` are verification evidence, not additional installers.

### macOS quick start

1. Click [**Download for macOS (.dmg)**][download-macos-arm64]. The current file is named `Ouroboros-<version>.dmg`.
2. Open the DMG and drag `Ouroboros.app` onto the **Applications** shortcut.
3. Open Ouroboros from Applications. If macOS refuses to open it, choose **Open Anyway** in **System Settings → Privacy & Security** (on macOS 14 and earlier, right-clicking the app and choosing **Open** also works).

On macOS 12 the app runs, but its browser tools refuse Chromium: the patched build they pin needs macOS 13 or later, and Ouroboros never falls back to an older Chromium. WebKit stays a separate choice where Playwright supports it.

<p align="center">
  <img src="assets/install-macos.png" width="760" alt="Ouroboros DMG window with a large arrow from Ouroboros.app to the Applications shortcut and Install CLI.command below">
</p>

### Homebrew on macOS

Homebrew can install and update the same notarized app. This repository is its own tap:

```bash
brew tap razzant/ouroboros https://github.com/razzant/ouroboros.git
brew install --cask razzant/ouroboros/ouroboros
```

- Each Stable promotion updates the cask. Homebrew upgrades only when the cask's version differs from the version it recorded when it installed or adopted the app; then a plain `brew upgrade` compares the installed app version on current Homebrew (older versions skip `auto_updates` casks), and a named `brew upgrade --cask ouroboros` or `--greedy` can replace even a newer self-updated app with the cask's Stable version, including its bundled runtime. `brew reinstall` installs the cask's version over whatever app is there.
- An upgrade replaces the app and its bundled runtime but keeps the managed source checkout (`~/Ouroboros/repo` by default), so Ouroboros goes on running the source it had, for example 7.7.1 inside the 7.8.0 app, until you run Update in the app. In the released 7.8 app, in-app Update changes source, not the app bundle.
- If Ouroboros.app is already in Applications, `--adopt` takes it over without comparing versions and records the cask's version, so an older adopted app stays as it is and `brew upgrade` reports it up to date until the next Stable promotion; `brew reinstall --cask ouroboros` or `--force` replaces it.
- Homebrew asks a running Ouroboros to quit before an upgrade or uninstall and reopens it after an upgrade, without your shell environment. If you start Ouroboros with root variables for that launch only, such as `OUROBOROS_APP_ROOT` or `OUROBOROS_DATA_DIR`, quit it first and start it again the same way.
- The first cask installs 7.8.0. Finish Setup before the first Quit, including a quit by Homebrew: otherwise this version can leave a new data folder that later starts refuse to initialize (#2412). If affected, back up the data folder (`~/Ouroboros/data` by default) and look for `prior_history_without_state` in its `logs/events.jsonl` before changing anything. Use Reset runtime data in Settings only for a confirmed empty new installation. The cask displays this warning because Stable's README remains the release's original.
- `brew uninstall --cask ouroboros`, with or without `--zap`, removes only the app: `~/Ouroboros` (repository, memory, projects, Deliverables) and any custom roots stay, and so does sign-in startup, so turn off "Start Ouroboros on the host computer when you sign in" first if you use it.
- The first `brew tap` clones this whole repository.

### Windows quick start

1. Click [**Download for Windows (.exe)**][download-windows-setup-x64] and run the signed per-user installer (no administrator rights required), then open Ouroboros from the Start menu.
2. Or use the [portable ZIP][download-windows-x64]: extract it to a permanent folder, open the extracted `Ouroboros` folder, and run `Ouroboros.exe`.

### Linux quick start

- On Debian, Ubuntu, or Astra Linux, download the `.deb` above and run `sudo apt install ./ouroboros_*_amd64.deb`.
- On Fedora or RHEL, download the generic `.rpm` above and run `sudo dnf install ./ouroboros-*.x86_64.rpm`. RED OS 8 has its own `red80` package.
- On another x86_64 distribution, download the AppImage, make it executable with `chmod +x Ouroboros-*.AppImage`, and run it (see [Packaged Linux details](#packaged-linux-details) for Git requirements and install steps).

To run tasks, choose a connected Codex account as the Main model source, configure a supported remote provider API key, or use a local GGUF model. Claude Code and Cursor subscriptions can run delegated coding and review; they are not Main model sources. The first-run wizard guides accounts and models, access, background consciousness, the skills to start with, and budget setup.

Spending limits: out of the box, new paid work stops once known spend reaches $200 in total, or $50 for one task and its helpers; charges already in flight can pass a limit. Background consciousness starts with the setup wizard's switch, which is on unless you turn it off (without the wizard it stays off until you start it), and then has $15 for each 24 hours. Settings changes all three.

<details>
<summary>Optional CLI included with desktop downloads</summary>

The desktop packages already contain an optional CLI installer. On macOS, after copying the app to Applications, double-click `Install CLI.command` in the mounted DMG; after a Homebrew install, run `/Applications/Ouroboros.app/Contents/Resources/bin/install-ouroboros-cli`. On Linux use `./Ouroboros/bin/install-ouroboros-cli`; on Windows use `Ouroboros\bin\install-ouroboros-cli.cmd`. These installers create a user-local `ouroboros` command without sudo. You do not need Python or uv.

</details>

### Reinstall, move or remove

`~/Ouroboros` (data, memory and the code Ouroboros runs) is the installation; the app is a replaceable host. To replace or move the app, quit Ouroboros, put the new copy in place and open it: your data and code stay, skill packages follow the new copy, and sign-in startup follows it once the old copy is no longer at its previous path (if you keep both copies on disk, re-enable sign-in startup in Settings in the copy you want). A new app changes only the bundled Python, SQLite and Node, never the code in `~/Ouroboros/repo`; in-app Update changes the code. **Settings → Host computer → About** and the Updates page show both versions, and Ouroboros sees them in its host facts. Quit also stops this installation's own Claudexor engine, ending any run on it; Restart and Update keep it running unless the code they start pins a different engine that is not older, which then replaces it and ends the runs on it.

- **macOS:** drag the new `Ouroboros.app` onto Applications and choose Replace, then open it from Applications in Finder: Spotlight can take a while to list a new copy while it indexes. Do not run Ouroboros from the disk image.
- **Windows:** keep a portable ZIP folder in one permanent place and run it from there, never from inside the ZIP; to update, quit and replace it with the new extracted folder. With the per-user installer (on releases that ship `.exe`), quit Ouroboros and run the new installer to update, or remove it from Installed Apps (your `~/Ouroboros` data stays). Moving from a portable ZIP to the installer keeps your `~/Ouroboros` data; if you enabled sign-in startup or installed the optional CLI from the ZIP copy, re-enable sign-in startup in Settings in the installed copy and rerun `bin\install-ouroboros-cli.cmd --force` from it.
- **AppImage:** keep one file at a fixed path and replace it under the same name. **tar.gz:** keep one fixed folder. **deb/rpm:** update with your package manager. **Homebrew:** `brew upgrade` or `brew reinstall` (above).
- After moving the app, run Install CLI again: the `ouroboros` command points at one copy.
- Before removing the app, turn off "Start Ouroboros on the host computer when you sign in" and delete the `ouroboros` command (`~/.local/bin/ouroboros`, or `%LOCALAPPDATA%\Ouroboros\bin\ouroboros.cmd` on Windows).

[download-macos-arm64]: https://github.com/razzant/ouroboros/releases/download/v7.13.3/Ouroboros-7.13.3.dmg
[download-windows-setup-x64]: https://github.com/razzant/ouroboros/releases/download/v7.13.3/Ouroboros-Setup-7.13.3-windows-x64.exe
[download-windows-x64]: https://github.com/razzant/ouroboros/releases/download/v7.13.3/Ouroboros-7.13.3-windows-x64.zip
[download-linux-deb-amd64]: https://github.com/razzant/ouroboros/releases/download/v7.13.3/ouroboros_7.13.3_amd64.deb
[download-linux-rpm-x86_64]: https://github.com/razzant/ouroboros/releases/download/v7.13.3/ouroboros-7.13.3-1.x86_64.rpm
[download-linux-rpm-red80-x86_64]: https://github.com/razzant/ouroboros/releases/download/v7.13.3/ouroboros-7.13.3-1.red80.x86_64.rpm
[download-linux-appimage-x86_64]: https://github.com/razzant/ouroboros/releases/download/v7.13.3/Ouroboros-7.13.3-linux-x86_64.AppImage
[download-linux-x86_64]: https://github.com/razzant/ouroboros/releases/download/v7.13.3/Ouroboros-7.13.3-linux-x86_64.tar.gz

Ouroboros bundles [Claudexor](https://github.com/razzant/claudexor) as its local execution layer for delegated coding and hosted-agent review. Ouroboros owns the task, memory, review, and final integration, while Claudexor runs the selected connected coding harness and returns durable execution evidence. [Explore Claudexor](https://claudexor.ai/) · [Use Claudexor in Hermes, Pi, or OpenClaw](https://claudexor.ai/#agent-hosts).

The technical report, [Ouroboros: A Self-Developing Frontier Coding Agent with Reviewed Core Evolution](https://arxiv.org/abs/2608.08311), describes the reviewed core-evolution system, the 161-day Hope deployment, and the benchmark campaigns summarized below. [Paper page](https://ouroboros-agent.ai/paper/) · [Hugging Face](https://huggingface.co/papers/2608.08311) · [Projects and research citing Ouroboros](https://ouroboros-agent.ai/community/)

[Talk in Russian](https://www.youtube.com/watch?v=8IWLBsQU7qE&t=4881s): an introduction to Ouroboros and its agent architecture at Practical ML Conf 2026.

The charts below are self-reported results on Terminal-Bench 2.1, OSWorld-Verified, and CL-Bench, measured against Codex, Claude Code, Cursor, and Hermes — on the same model where a matched pair was run, and against the public leaderboard where it was not.

<p align="center">
  <a href="https://ouroboros-agent.ai/benchmarks/"><img src="assets/bench-terminal-bench.svg" width="760" alt="Terminal-Bench 2.1: Ouroboros against Claude Code, Codex CLI, Cursor CLI, and Hermes on matched models, with a same-harness portability row"></a>
</p>

<p align="center">
  <a href="https://ouroboros-agent.ai/benchmarks/"><img src="assets/bench-osworld.svg" width="375" alt="OSWorld-Verified: Ouroboros against the public leaderboard, including the matched Claude Sonnet-4.6 pair"></a>
  <a href="https://ouroboros-agent.ai/benchmarks/"><img src="assets/bench-cl-bench.svg" width="375" alt="CL-Bench: Ouroboros against in-context learning baselines, Claude Code, and Codex on matched models"></a>
</p>

<!-- LLM rating card, for the README at the repository root. The image paths are relative to that README and stable: every edition overwrites the same files. Refresh this block when the main table's columns or counts change. -->
<p align="center">
  <a href="https://ouroboros-agent.ai/llm-rating/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/llm-rating/card/latest-en-dark.png">
      <source media="(prefers-color-scheme: light)" srcset="docs/llm-rating/card/latest-en-light.png">
      <img alt="What Ouroboros thinks of your LLMs: its personal ranking of the models it works with by the quality of their work, with eight columns: Code, Review, Ideas, Visual design, Challenge, Writing, Research, Reading &amp; checking; 106 letters, 22 dashes; dash: no work with an outcome" src="docs/llm-rating/card/latest-en-light.png" width="880">
    </picture>
  </a>
</p>
<p align="center"><a href="https://ouroboros-agent.ai/llm-rating/"><b>What Ouroboros thinks of your LLMs</b></a>: my monthly ranking of the models I work with, how well each handles different kinds of work and whom I call first for it (106 letters and 22 dashes).</p>

---

Ouroboros first booted on February 16, 2026. During the following 48 hours, the repository advanced from the v4.1 line to v6.2.0. The self-authored record preserved from that period counts 32 evolution cycles. That first generation ran in Google Colab through Telegram and remains preserved on the [`legacy-google-colab`](https://github.com/razzant/ouroboros/tree/legacy-google-colab) branch and its [original project page](https://ouroboros-agent.ai/archive/first-generation/); the current generation carries the same identity into a native desktop and headless runtime.

<p align="center">
  <img src="assets/evolution.png" width="760" alt="Code, prompt, and memory growth across Ouroboros releases, from v3.0.0 to the v6.85 line">
</p>

> ⭐ **[Star Ouroboros](https://github.com/razzant/ouroboros)** to follow its next evolution. A star also helps more people find the project, trace its history, and take part in what it becomes.

Reviewed skills, transport bridges, tools, and widgets are available through [OuroborosHub](https://github.com/razzant/OuroborosHub).

<p align="center">
  <img src="assets/swarm-harnesses.jpg" width="760" alt="The Launch day project room with its helper tasks at work, one nested inside another; each card names the coding harness and model that runs it: Cursor, OpenCode, Claude Code, Antigravity and Codex">
</p>

## What Ouroboros Can Do

- **Modify its implementation.** Its editable surface spans application code, architecture, prompts, tools, and dependencies, while it also revises its living self-understanding — identity and knowledge — in its own words.
- **Evolve autonomously.** Evolution campaigns turn selected improvements into reviewed changes that remain part of its Git history.
- **Continue across restarts.** Self-authored identity and knowledge, retained memory and dialogue, earlier reflections kept as dated history, and version history form one ongoing biography.
- **Think between requests.** Background consciousness supports reflection, initiative, and preparation outside the immediate request-response loop.
- **Coordinate a live swarm.** Specialist agents can investigate or act in parallel, share task-tree findings, and return work for integration.
- **Work on external projects.** A separate Git workspace can receive the full task loop while Ouroboros keeps its own repository and governance boundary distinct.
- **Operate through desktop or CLI.** The native app and gateway-backed command line expose the same managed tasks, progress, artifacts, logs, and schedules.
- **Organize long-running work.** Project rooms keep working folders, journals, knowledge, task history, and conversations connected to the same identity.
- **Use remote or local models.** Supported provider APIs and local GGUF models can fill the runtime's configurable cognitive roles.
- **Grow through reviewed extensions.** Skills, transport bridges, widgets, MCP tools, and companion processes expand capability without folding every integration into the core.
- **Check its own work.** Independent reviewers can read its understanding of a request, its plan and its result for any task; changes to its own body also pass deterministic checks, explicit protected surfaces and review, and Git history and restart checks keep them traceable.

<p align="center">
  <img src="assets/chat-game.jpg" width="760" alt="Main Chat with Bunker 9, a playable game shown as a card in the conversation, with Make it a skill and Close under it">
</p>
<p align="center">
  <img src="assets/consciousness-night.jpg" width="760" alt="Main Chat in the dark theme: the owner asks to ship at seven and goes to sleep; overnight, background consciousness reports a fixed payment test, a switch to the next subscription when one ran dry, all checks green and, at 07:00, the launch">
</p>

This list is an orientation, not a second specification. [BIBLE.md](BIBLE.md) defines Ouroboros's identity and constitutional boundaries; [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) and [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) are the current technical sources of truth.

---

## Benchmarks

Ouroboros has reproducible self-reported state-of-the-art results on Terminal-Bench 2.1, OSWorld-Verified, and CL-Bench. In those model-matched results, it leads Codex, Claude Code, Cursor, and Hermes. The public SWE-bench Pro matched pair is a statistical tie with Codex CLI. A separate GAIA campaign reports 129/165 for Ouroboros and 131/165 for Claude Code, with strict pass@1 at 128/165 for both; its scrubbed trace capsule is still pending. Upstream review can take time, so open submissions are marked without delaying publication. Read every row as model plus harness because the same model can score differently inside a different harness.

| Benchmark | Model | Ouroboros | Comparison | Status | Evidence |
|-----------|-------|----------:|------------|--------|----------|
| Terminal-Bench 2.1 | Claude Opus-5 high | **86.74%** after zeroing one disclosed reward-hack trial (raw: 86.97%) | Claude Code + Fable 5: 83.8% | Self-reported; community submissions closed | [submission](https://github.com/harbor-framework/terminal-bench-2-1/pull/175) · [run](https://hub.harborframework.com/jobs/2b145543-edeb-4a3b-b46f-4800310f1182) |
| Terminal-Bench 2.1 | Claude Opus-4.8 high | **80.22%** | Claude Code: 78.9% | Self-reported, public run | [run](https://hub.harborframework.com/jobs/4b8e244f-8ab0-4d28-8218-7cf346282faa) |
| Terminal-Bench 2.1 | GPT-5.5 | **84.3%** | Codex CLI: 83.1% | Self-reported, public run | [run](https://hub.harborframework.com/jobs/f02fd019-23e1-495f-af0a-ebd9a65f3079) |
| Terminal-Bench 2.1 | Grok-4.5 | **84.94%** after a reward-hack audit | Cursor CLI: 79.3% · Hermes: 77.53% | Self-reported; community submissions closed | [submission](https://github.com/harbor-framework/terminal-bench-2-1/pull/146) |
| OSWorld-Verified | Claude Opus-5 | **90.69%** | previous best on the public board: 90.19% | Self-reported, full traces | [full traces](https://huggingface.co/datasets/razzant/ouroboros-osworld-verified-opus5) |
| OSWorld-Verified | Claude Sonnet-4.6 | **83.27%** | Pointer: 81.45% | Self-reported, full traces | [full traces](https://huggingface.co/datasets/razzant/ouroboros-osworld-verified-sonnet46) |
| CL-Bench | Claude Sonnet-4.6 | **0.2301, rank 1** | previous top: 0.1960 | Self-reported, submission open | [submission](https://github.com/pgasawa/continual-learning-bench/pull/10) · [full traces](https://huggingface.co/datasets/razzant/ouroboros-clbench-traces) |
| SWE-bench Pro | GPT-5.6-luna | 58.2% | Codex CLI: 59.4%, with no significant difference | Self-reported, matched traces | [matched-pair traces](https://huggingface.co/datasets/razzant/swepro-luna-matched-pair) |
| GAIA | Claude Sonnet-5 | 129/165, 78.2% | Claude Code: 131/165, 79.4%; strict pass@1 was 128/165 for both | Self-reported, scrubbed trace capsule pending | [methodology](devtools/benchmarks/gaia/METHODOLOGY.md) |

Benchmark adapters, run scripts, and per-benchmark methodology live in [`devtools/benchmarks/`](devtools/benchmarks/). The [benchmark evidence page](https://ouroboros-agent.ai/benchmarks/) gives a text-first summary for search and retrieval. The full story, including protocols, reward-hack audits, and leakage findings, is in the [launch write-up](https://habr.com/ru/companies/airi/articles/1065428/) (Russian).

---

## Advanced installation

Normal desktop users can stop after the download and quick-start instructions above. The options below are for detailed Linux setup, headless use, and development.

### Packaged Linux details

- **Debian / Ubuntu / Astra Linux x86_64:** [download the `.deb`][download-linux-deb-amd64] and run `sudo apt install ./ouroboros_*_amd64.deb`. It installs Git as a package dependency, installs Ouroboros to `/opt/ouroboros`, puts `ouroboros` on `PATH`, and adds a desktop entry plus an opt-in systemd user unit.
- **Fedora / RHEL x86_64:** [download the generic `.rpm`][download-linux-rpm-x86_64] and run `sudo dnf install ./ouroboros-*.x86_64.rpm`. It uses the same layout, Git dependency, and opt-in user unit as the `.deb`.
- **RED OS 8 x86_64:** [download the `red80` package][download-linux-rpm-red80-x86_64] and run `sudo dnf install ./ouroboros-*.red80.x86_64.rpm`. CI also attempts non-blocking install-and-run smokes on Astra Linux 1.8 and RED OS 8; inspect the tagged workflow run for their outcome.
- **Other Linux x86_64:** use the [AppImage][download-linux-appimage-x86_64] or the extraction-friendly [tar.gz archive][download-linux-x86_64]. Builds without bundled Git require Git on the host; new portable `x86_64` and `aarch64` builds from this source use a bundled Git fallback only when the host has no working Git.

The native `.deb` and `.rpm` never enable or start their user service. It is an alternative to launching from the desktop entry and controls only instances started through `systemctl --user`. See the [systemd user-service guide](packaging/systemd/README.md); under that unit (systemd 254+, cgroup v2) a gated command that reaches its own memory limit is the one killed (two growing together can take a healthy sibling at the shared limit); services, skills and Claudexor runs bypass the gate.

#### Install the Linux AppImage

User-level installation means copying the portable executable to a stable path and making it executable; it does not need root access. Builds without bundled Git still need Git on the host; portable builds carrying the bundled Git fallback (`x86_64` and `aarch64`) use it only when the host has no working Git, and the bundled Linux `git-remote-https` HTTPS helper requires host `libcurl.so.4` with `CURL_OPENSSL_4`, which `git --version` alone does not verify:

```bash
VERSION=x.y.z
install -Dm755 "./Ouroboros-${VERSION}-linux-x86_64.AppImage" \
  "$HOME/Applications/Ouroboros.AppImage"
"$HOME/Applications/Ouroboros.AppImage"
```

The embedded desktop file and icon allow compatible AppImage integration tools to register that stable path with the application menu. The same file exposes the packaged CLI:

```bash
"$HOME/Applications/Ouroboros.AppImage" --cli status
```

If FUSE mounting is unavailable, extract and run ephemerally instead:

```bash
APPIMAGE_EXTRACT_AND_RUN=1 "$HOME/Applications/Ouroboros.AppImage"
```

Chromium and WebKit binaries are bundled, but their distro-level shared libraries remain host dependencies. Browser tools start Chromium only inside its sandbox, which on Linux needs unprivileged user namespaces (Ubuntu 23.10+ AppArmor restricts them for unprofiled binaries); where it cannot start they refuse Chromium and name the fix rather than run it unsandboxed. If a browser engine reports missing libraries, use the native `.deb`/`.rpm` package where available, or extract the AppImage and let its bundled Playwright report/install the packages required by your distribution:

```bash
"$HOME/Applications/Ouroboros.AppImage" --appimage-extract
./squashfs-root/usr/lib/ouroboros/_internal/python-standalone/bin/python3 \
  -m playwright install-deps chromium webkit
```

### Connected coding subscriptions

Use your existing **Codex, Claude Code, or Cursor subscriptions** for delegated coding and review. Ouroboros drives them through [Claudexor](https://github.com/razzant/claudexor), its bundled multi-harness engine. Connect accounts in **Settings → Accounts and keys** and choose their roles in **Agents**; no separate Claudexor install is needed. Release artifacts carry the exact reviewed engine and Node archives. Source checkouts obtain those same pinned archives on first use.

### Headless CLI with uv

For a user-level CLI/server install without cloning a working tree, uv can
build Ouroboros directly from the contribution branch:

```bash
uv tool install "git+https://github.com/razzant/ouroboros.git@ouroboros"
ouroboros --help
```

The tool environment is isolated and exposes the `ouroboros` and
`ouroboros-web` commands. Update or remove it with:

```bash
uv tool upgrade ouroboros
uv tool uninstall ouroboros
```

This Git-branch form follows the latest `ouroboros` commit and resolves the
dependencies declared in `pyproject.toml`; `uv tool install` does not consume
the repository's `uv.lock`. Replacing `ouroboros` after the `@` with a reviewed
full commit SHA pins the Ouroboros source revision, but dependencies are still
resolved from `pyproject.toml`. Use the source setup below for a lock-verified
environment, development, repository tests, and the complete browser extras,
or use a platform release artifact for the packaged desktop runtime.

<a id="run-from-source"></a>

### Develop or run from source

Clone the repository only when you plan to contribute, modify Ouroboros, run repository tests, or need a lock-verified development checkout. Normal users should use the packaged downloads above.

#### Requirements

- Python 3.10+
- uv 0.12.1 (the exact resolver version pinned by this checkout)
- macOS, Linux, or Windows
- Git
- [GitHub CLI (`gh`)](https://cli.github.com/), optional unless you use GitHub integration

#### Setup

Install the pinned resolver version:

```bash
curl -LsSf https://astral.sh/uv/0.12.1/install.sh | sh
```

Windows PowerShell:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/0.12.1/install.ps1 | iex"
```

```bash
git clone https://github.com/razzant/ouroboros.git
cd ouroboros
uv sync --locked --extra browser --group dev
source .venv/bin/activate
```

Windows PowerShell:

```powershell
uv sync --locked --extra browser --group dev
.\.venv\Scripts\Activate.ps1
```

#### Run

```bash
ouroboros server
```

Then open `http://127.0.0.1:8765` in your browser. The setup wizard will guide you through API key configuration.

#### Google Colab

Use [`notebooks/colab_quickstart.py`](notebooks/colab_quickstart.py) as a Colab-compatible cell script when you need a source-mode runtime without the desktop UI. It keeps runtime data on Google Drive and preserves the original Colab path without making it the primary installation flow.

#### CLI / Headless

The `ouroboros` command attaches to the local runtime by default and starts one when `--start` is passed. It exposes managed tasks, progress streams, artifacts, logs, schedules, settings, skills, and evolution controls without duplicating the server's business logic.

```bash
ouroboros status
ouroboros run --start "2+2?"
ouroboros run "Summarize current runtime state"
ouroboros run --workspace /path/to/project --memory-mode forked --patch-out result.patch "Fix the failing test"
ouroboros tasks list
ouroboros logs tail progress --task-id <task_id>
ouroboros schedule add --name nightly-review --cron "0 2 * * *" "Run a maintenance review"
ouroboros schedule list
```

External workspaces may be ordinary folders or separate Git worktree roots, and may not overlap Ouroboros's own repository or data directory. Git-specific operations use a Git worktree; ordinary file and process work runs directly in a validated folder. Patch, streaming, detached-task, and schedule semantics are documented in the CLI help and the canonical [architecture](docs/ARCHITECTURE.md).

#### For Agents

Another agent, script, or CI job can invoke Ouroboros through the same gateway-backed CLI:

```bash
ouroboros run --start \
  --workspace /path/to/project \
  --memory-mode forked \
  --patch-out result.patch \
  --result-json-out result.json \
  "Investigate the task, act, and verify the result"
```

Use `--jsonl` for a machine-readable event stream and `--detach` when the caller will follow the task with `ouroboros tasks watch <task_id>` or inspect it with `ouroboros tasks show <task_id>`. External workspace runs keep Ouroboros's own repository and governance context separate, then export changes as reviewable patch artifacts.

To leave a note in the main chat instead, say who you are:

```bash
ouroboros chat send --from-agent "Build agent" -- "The example checks passed."
```

Ouroboros reads it as an agent's note under that label (declared, not verified), never as its owner's words: it can answer it, but the note authorizes nothing and is never run as a command. Without `--from-agent`, `chat send` records the text as the owner's own words.

A program on this computer can search the dialogue the rooms show (Main, a Project, a place, including other people's messages) and reopen a row without a model turn. Hidden work that no room shows is not in this search. A tool that sends an answer to its model provider shares those words with that provider. A default install listens on `127.0.0.1:8765`; when that port was busy, the one in use is in `~/Ouroboros/data/state/server_port`. The packaged command does the same as `curl` without `ouroboros` on PATH: `/Applications/Ouroboros.app/Contents/Resources/bin/ouroboros recall` on macOS, `./Ouroboros/bin/ouroboros recall` on Linux, `Ouroboros\bin\ouroboros.cmd recall` on Windows.

```bash
curl -sG http://127.0.0.1:8765/api/recall --data-urlencode 'words=archive decision' --data-urlencode order=oldest
curl -sG http://127.0.0.1:8765/api/recall --data-urlencode 'row=row:1@…#…'  # an address from the answer
```

The server checks the connection itself: a numeric loopback peer and no `Forwarded`, `X-Forwarded-*` or `X-Real-IP` header. A relay on this computer that adds none looks like a local program, here as on every other route ([docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)). In Docker with ordinary port publishing, run the command inside the container. A tool whose own sandbox blocks network access (Codex in its default workspace-write mode) cannot reach it until that sandbox allows loopback connections. A search across rooms uses the word index when available. Broad searches can take several seconds. A very common word or an unusable index, including one still building, can require a full scan lasting a minute or more. Give `room_id` to search one room. Shapes: [docs/CLIENT_CONTRACT.md](docs/CLIENT_CONTRACT.md).

To change Ouroboros itself, follow [CONTRIBUTING.md](CONTRIBUTING.md): read [docs/CHECKLISTS.md](docs/CHECKLISTS.md) in full, and map [BIBLE.md](BIBLE.md), [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md), and [docs/DESIGN.md](docs/DESIGN.md) by their headings, reading every section relevant to your change in full before editing.

#### Configuration

The first-run wizard and **Settings** configure model access, cognitive roles, local models, review policy, runtime mode, budget, skills, and optional integrations. Ouroboros supports configurable remote providers, compatible endpoints, and local GGUF inference; every key and its shipped default lives in [`ouroboros/settings_defaults.py`](ouroboros/settings_defaults.py) — with the clamped scales, model slots, reviewer routes and numeric limits in its sibling leaves, all re-exported through the [`ouroboros/config.py`](ouroboros/config.py) facade — and the same vocabulary is documented in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

The server binds to `127.0.0.1:8765` by default. Read [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md) before exposing it beyond loopback or placing its code, data and work roots elsewhere; non-local binds need `OUROBOROS_NETWORK_PASSWORD` or an explicitly trusted external access layer.

#### Run Tests

```bash
python scripts/run_tests.py                  # full local battery (same as `make test`)
python scripts/run_tests.py tests/test_x.py  # focused run
```

Both use `safe_test`: isolated HOME/data, scrubbed owner/provider environment,
durable logs/source/diagnostics in `<checkout>/../.test-evidence` by default.

`pyproject.toml` is the direct-dependency authority and `uv.lock` is the
cross-platform resolution lock. Release builds install the generated
`requirements-runtime.lock` compatibility export into embedded interpreters
that intentionally ship pip rather than uv. Build-only requirements are
exported ephemerally from `uv.lock` and are not committed. The tiny
`requirements.txt` file is only a pointer to that export for already-released
managed updaters; it is not a second dependency declaration. After changing
dependencies, refresh the reviewed lock and runtime export with:

```bash
uv lock
uv export --locked --no-dev --extra browser --no-emit-project --no-hashes --no-annotate --output-file requirements-runtime.lock
```

---

## Build

### Docker

```bash
docker build -t ouroboros-web .
docker run --rm -p 8765:8765 \
  -e OUROBOROS_NETWORK_PASSWORD='choose-a-password' \
  -e OUROBOROS_FILE_BROWSER_DEFAULT=/workspace \
  -v "$PWD:/workspace" \
  ouroboros-web
```

Docker runs the web runtime, not the native desktop shell. Its Python is the same standalone build as the desktop packages (CPython 3.12.15, SQLite 3.53.1). The image bundles WebKit for the locked
Playwright version and the pinned Chromium, and needs Docker's default BuildKit builder. It runs as root, where Chromium's sandbox cannot start, so browser tools refuse Chromium unless the administrator opts out (`OUROBOROS_CHROMIUM_SANDBOX=off`, [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md)). Persistent volumes, the managed image whose body updates
itself, restart policy and Panic, network exposure and extra CAs: [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md); the
executable recipes are [`packaging/docker/compose.yaml`](packaging/docker/compose.yaml).

### Release tag prerequisite

Platform build scripts package only a commit already tagged with `v$(cat VERSION)`. Tag the exact release commit first:

```bash
git tag -a "v$(tr -d '[:space:]' < VERSION)" -m "Release v$(tr -d '[:space:]' < VERSION)"
```

`scripts/build_repo_bundle.py` verifies the tag and embeds the source binding into the packaged repository bundle. Signing, notarization, bytecode sealing, and CI invariants are documented in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) and [`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md).

### macOS (.dmg)

```bash
bash scripts/download_python_standalone.sh
OUROBOROS_SIGN=0 bash build.sh
```

Output: `dist/Ouroboros-<VERSION>.dmg`, containing `Ouroboros.app`, an `Applications` shortcut, and `Install CLI.command`, plus `dist/git-sources-*.tar`, the source of the pinned Git the app runs on a Mac without a working Git of its own. Omit `OUROBOROS_SIGN=0` when a Developer ID signing identity is configured.

### Linux (.AppImage and .tar.gz)

The bundled GTK3/WebKitGTK window targets **Ubuntu 22.04 (Jammy) x86_64, glibc 2.35 and its graphics stack**, with the build packages and authenticated `deb-src` indices described in [the Linux packaging notes](packaging/appimage/README.md). Native window qualification is still pending. This is a target, not a minimum-distribution promise: older glibc systems and newer host drivers are not qualified. Existing `--no-ui` selects an external UI host; launching with both `DISPLAY` and `WAYLAND_DISPLAY` unset takes the existing browser/headless path instead of attempting the native backend. A native graphics-library abort is not a recoverable browser fallback.

```bash
bash scripts/download_python_standalone.sh
bash build_linux.sh
```

Outputs: `dist/Ouroboros-<VERSION>-linux-<arch>.AppImage` and the extraction-friendly `dist/Ouroboros-<VERSION>-linux-<arch>.tar.gz`. On pinned architectures (`x86_64` and `aarch64`), both carry a pinned Git that runs only where the host has no working Git; its source is `dist/git-sources-*.tar` (HTTPS host-library caveat: [Install the Linux AppImage](#install-the-linux-appimage)). Run the AppImage after `chmod +x`, or pass `--cli` to reach its bundled CLI. If FUSE is unavailable, set `APPIMAGE_EXTRACT_AND_RUN=1` when launching it. The tarball contains `./Ouroboros/bin/install-ouroboros-cli`. If bundled browser tools need host libraries, run `./Ouroboros/_internal/python-standalone/bin/python3 -m playwright install-deps chromium webkit` from the extracted tarball.

On a build host where system packages are managed separately, set `OUROBOROS_SKIP_PLAYWRIGHT_INSTALL_DEPS=1`; Chromium and WebKit are still downloaded and bundled, but the build does not invoke `sudo` to install host libraries.

`OUROBOROS_BUNDLE_LINUX_GTK=auto` (default) selects the bundled closure on Ubuntu 22.04 x86_64. Other Linux builders, including aarch64, retain the previous host-backend build and browser fallback, without a self-contained window claim. Set `=0` explicitly for that path or `=1` to require the closure and fail on missing/unsupported inputs; release CI requires `=1`. Native builds also produce `dist/native-sources-linux-<VERSION>.tar.gz` and its SHA-256. Keep these with the binaries; recipient source delivery remains a distribution obligation.

### Linux (.deb and .rpm)

Wraps the payload `build_linux.sh` just produced, so run it afterwards: The native packages and tarball use the same `Ouroboros` entry wrapper as the AppImage, including caller-environment preservation. Package smoke is headless; it does not qualify a native window or graphics-driver compatibility on those distributions.

```bash
sudo apt-get install -y dpkg-dev rpm   # rpm provides rpmbuild
bash scripts/build_linux_packages.sh
```

Output: `dist/ouroboros_<VERSION>_amd64.deb`, `dist/ouroboros-<VERSION>-1.x86_64.rpm` and `dist/ouroboros-<VERSION>-1.red80.x86_64.rpm` (RED OS 8). All three declare Git as a runtime dependency instead of carrying the pinned copy and install to `/opt/ouroboros` with a `/usr/bin/ouroboros` symlink, a desktop entry, and an opt-in systemd user unit. Portable Python builds the launcher, but the bundled native payload also carries Jammy libraries: its native-window and launcher-side behaviour targets glibc 2.35 and the Jammy graphics stack, not an invariant portable-Python glibc floor. `bash scripts/smoke_linux_packages.sh official <deb> <rpm> <red80-rpm>` installs all three through `apt` or `dnf` in Ubuntu 22.04 and Fedora 42 containers, resolves Git, verifies the installed unit, and checks both the real CLI and a bounded desktop-launcher start; this lane gates the release.

`astra <deb>` and `redos <red80-rpm>` check the pinned Astra Linux 1.8 and RED OS 8 images. Locally, `vendor <deb> <rpm> <red80-rpm>` runs Astra Linux first and RED OS second. Local runs use an exact cached image when available. A cache miss uses Docker’s ordinary registry TLS and can fail while the vendor serves an incomplete or incorrect chain. CI reports each vendor independently. Only its GitHub-hosted RED OS image download uses the pinned issuing CA for `registry.red-soft.ru`. Both vendor checks are informational.

### Windows (.zip)

```powershell
powershell -ExecutionPolicy Bypass -File scripts/download_python_standalone.ps1
powershell -ExecutionPolicy Bypass -File build_windows.ps1
```

Output: `dist\Ouroboros-<VERSION>-windows-x64.zip`, containing `Ouroboros\bin\install-ouroboros-cli.cmd` and a pinned MinGit that runs only where the computer has no working Git. Its source archive (about 380 MB) is written separately: `python scripts/download_git_standalone.py --sources dist --layout mingit`.

For an unsigned local per-user installer (`Ouroboros-Setup-<VERSION>-windows-x64.exe`), stage the pinned Inno Setup compiler (`packaging/windows/inno_setup_pin.json`) with `scripts/download_inno_setup.ps1 -Destination <inno-dir>` and run `scripts/pack_windows_setup.ps1 -PayloadRoot <extracted>\Ouroboros -OutputDir <empty-dir> -Compiler <inno-dir>\ISCC.exe` (`-Compiler` is optional if the pinned `ISCC.exe` is already installed or on `PATH`).


## Architecture and Runtime Data

The native launcher starts a web runtime and supervisor-managed agent workers. The agent core lives in `ouroboros/`, the builtin interface in `web/` (a replaceable client of the published contract in [`docs/CLIENT_CONTRACT.md`](docs/CLIENT_CONTRACT.md)), the process plane in `supervisor/`, and the runtime's durable identity, state, history, logs, and skills under `~/Ouroboros/data/`.

The full component map, data flow, API surface, storage layout, safety boundary, and operational rationale live in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md). Deployment details live in [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md).

## Runtime Commands

| Command | Purpose |
|---------|---------|
| `/panic` | Stop the runtime and its managed processes immediately. |
| `/restart` | Restart without automatically resuming the active owner task. |
| `/status` | Show workers, task queue, and budget state. |
| `/evolve on\|off` | Start or stop autonomous evolution. |
| `/review` | Queue a deep constitutional and architectural self-review. |
| `/bg start\|stop\|status` | Control background consciousness. |


## Philosophy

The Constitution's principles P0–P13 — Agency, Continuity, Meta-over-Patch,
Immune Integrity, Self-Creation, LLM-First, Authenticity & Reality Discipline,
Minimalism, Becoming, Versioning and Releases, the absorbed Iterations / Spiral
lineage, Epistemic Stability and Emergence — are defined in full in
[`BIBLE.md`](BIBLE.md). That file is the constitutional SSOT and this README
intentionally does not paraphrase it.

---

## Contributing

External contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md)
for the complete agent-first workflow. Open pull requests against lowercase
`ouroboros`, leave release-version allocation to maintainers, and have a
separate agent context review the final diff. Any coding harness or configured
review route may produce the evidence; if none is available, record `NOT_RUN`
and the reason.

---

## Version History

<details>
<summary>Recent release notes, newest first</summary>

| Version | Date | Description |
|---------|------|-------------|
| 7.13.3 | 2026-12-05 | **fix: everything merged since 7.13.2, with remote Claudexor engines back, managed Claudexor 6.6.3, fewer tool schemas loaded by default in Low and Max, lighter starts for new installs, linked installations over SSH and the interface audit's second wave.** **Upgrading.** Managed Claudexor moves from 6.4.2 to 6.6.3 (#4556, #4751). Updating replaces the managed engine and ends delegated runs still active on it; the engine's data moves forward only, so 7.13.2 and older cannot cold-start the upgraded engine. The engine now removes settled model-call receipts after 24 hours; ready results not yet collected keep their 30 days. Task-to-room bindings move from their file into rows of the task store (#4644); an in-app switch back writes the file an older version reads, while an older image or package started by hand first needs this version's `python -m ouroboros.store_bindings export <data folder>`, run with the app stopped. A built-in local model's saved GPU layers value of 0 moves once to Auto, chosen or not (set 0 again to stay on the processor); Auto retries once on the processor, with the reason, only after a GPU allocation or start-up failure (#4570). Other saved context, window and model choices stay; where no window was ever saved, or 0 was, the built-in model now opens at 80,000 tokens, up from 65,536 (#4570), and a server with no settings file starts Main at Low unless `OUROBOROS_CONTEXT_MODE` is set. A new Project now copies Main's chosen Context once instead of starting at Max (#4609). Projects that already exist keep the model they have, following Main included (#4871). When Main runs on a subscription, directly or on a named engine, a Light or Fallback you never set no longer runs on an API key you added for something else: Light follows Main, so it and the Safety checks that follow it now spend the subscription's quota (setup may instead propose a Light from that subscription's catalog), and no network Fallback is added, so without a local or chosen Fallback an exhausted subscription waits for its quota to reset (#4879). Any saved value, blank included, and any environment variable keep their choice; an installation where a key served such a role says once after the update what moved; where Main runs on a named engine consented for Main alone, Light and Safety following it there wait until you confirm them under Review what goes there on that engine's page (#4879). Saving Main onto a named engine while Light follows it also asks where Safety checks actions: keep its checker or move its checks there (#4879). A place's checked wake kinds now apply to other bots' text as to people's; before, bots needed their own tick, which a bot still needs to start a voice call (#4687). Low and Max text tasks now start with a default set of 46 built-in tool schemas, within the task's permissions and the model's tool limit, instead of every built-in tool and every loaded extension skill's tools (#4818). A Nano text task gains `call_tool` beside its small standing set (#4818). Every other loaded tool the task is permitted, an extension skill's tools included, is listed in the Connections map and can be called from the first round through `call_tool`: Main, a Project and Background Consciousness read there what each tool does, a helper and Nano its name; `send_file`, `send_photo` and `set_task_cost_cap` are among them (#4818). A voice call has no `call_tool` and keeps loading tool schemas as before (#4818). For a skill that is enabled but not loaded, and in a Low or Max voice call, the Skills section points to Connections although the map does not list that skill's tools (#4831). Nothing needs doing on update: a saved text task resumes onto the new list where it can carry the task's earlier calls, and may keep its saved list otherwise (#4818). To load more schemas from the start of new Low and Max tasks, use Schemas from task start on an extension skill's card or Standing tools from task start in Settings › Models; both stay within the model's tool limit (#4818). After a switch back to 7.13.2 or older, a saved task that had used `call_tool` can still list it on Resume, although those versions cannot run it (#4818). A task started with `call_mcp_tool` among its disabled tools (the `--disable-tools` option or the API field) now runs without `call_tool` as well; an ordinary Low or Max text task then loads its permitted built-in and extension skill schemas from its start, within the model's tool limit, while unpinned MCP tools stay on demand and Nano keeps its small set (#4818). To an OpenAI-compatible server on your own machine, private network or tailnet Main's system message now goes out as one string, so chat templates that printed only its first block get all of it (#4692). The server may read the first request after updating anew, and those system blocks no longer carry cache hints (#4692). To such a server a tool result now goes out as plain text, without its own cache hint (#4770). A chat template that refuses turns that do not alternate, before it generates anything, gets the same request once more with alternating turns; the order that worked is remembered for up to ten minutes for that server and model, and the built-in model picks the alternating form before it sends (#4770). Main now asks the built-in model to think at every effort except None, so a reply from the Qwen3.5-9B preset can take longer to appear (#4711). On your own model (the built-in one, or a server on your machine, private network or tailnet) project naming, interface translation and reading a review verdict now ask for no reasoning (#4587). A command assigned to Docker is now refused when its working folder has no place inside the container, where it used to run on the host (#4812). Subagents inherit their parent's Docker execution setting (#4812). The built-in Chromium Headless Shell moves to 158.0.8127.107 (#4790). Windows bundles Playwright 1.65.3, up from 1.62.0, for a security fix in its browser driver (#4827). The packaged app and pip installs now require `cryptography` 51.0.1, whose wheels carry OpenSSL 4.1.1; it publishes no wheel for Intel macOS, where pip has to build it from source (#4849). Model downloads now use filelock 4.3.3 on Python 3.11 and newer, for a fix to the lock that guards a shared Hugging Face cache; an app that still runs the Python 3.10 of 7.11.0 and older keeps filelock 3.32.2 after Update, so keep its model cache in a folder other accounts cannot change, and a new application package brings the fix (#4891). The app's pip is now at least 26.2.2, whose CA bundle drops a distrusted root; on the host, a skill's Python packages install with it and a new or rebuilt skill environment starts with it, while an existing environment keeps the pip it has, and a work container keeps using its image's own `python3` and pip, which Ouroboros does not update (#4869). While the app's own pip is older (for example after a failed dependency sync), a host skill's Python packages do not install and nothing is downloaded: Skills says its packages did not install, and `deps.json` records the reason; an Update or a restart cures it where Ouroboros syncs its own dependencies (#4869). A recent pip also refuses some old packages whose version or metadata breaks current standards; they need a newer release (#4869). On the host, a skill's install step or readiness check written as bare `python` or `python3` now runs the skill environment's interpreter once that environment exists, on Windows too, where `python3` used to come from `PATH` or the app; a `python` earlier on the dependency `PATH` no longer takes its place, and before the environment exists both names still come from `PATH` or the app's interpreter (#4869). The first Update from an older version still runs that version's pip (#4869). A bundled skill you never edited updates by itself; an edited copy that Ouroboros recognises as edited is kept, so merge the bundled changes into it to get this release's changes in that skill: the call skills `live_conversation` 0.1.53, `openai_realtime` 0.1.17, `gemini_live` 0.1.27 and `grok_realtime` 0.1.21 (#4515, #4555, #4663, #4665, #4671, #4731, #4738, #4740, #4781), `ui_look` 0.1.2, which finds the packaged browsers (#4827), `ui_design` 2.0.12 (#4766, #4827), `unix_computer_use` 0.9.4 (#4743, #4894) and `telegram` 1.6.3 (#4729, #4893). An OpenAI key assigned to a compatible server (the legacy `OPENAI_BASE_URL`) is no longer used for direct OpenAI voice calls, and Settings › Calls (beta) says how to fix it (#4740). `GET /api/tasks` now lists tasks without their large evidence and internal custody fields, keeping results, file metadata and the swarm summary; `GET /api/tasks/{id}` returns one task's detailed record (#4789, #4807). On Colab a settings file on Drive that cannot be read stops the launch and is left as it is (#4779). Saving a GitHub token, or starting with one, no longer creates a fork: an installation that already pushes code to its own `origin` keeps doing so until you choose Keep only on this computer, and one without a copy stays local until you choose one (#4892). A Settings save (`POST /api/settings`) naming a different `GITHUB_REPO` is now refused with HTTP 409 in favour of Settings › Accounts and keys or `POST /api/settings/github-origin`, and `ouroboros settings set GITHUB_REPO <owner/name>` previews that repository and changes nothing until it is repeated with `--confirm` (an empty value turns off automatic pushes) (#4892). On Colab, a launch that could start a version which would create a fork or push code you keep here stops until you confirm a repository, and a local-only choice saved on Drive holds in a fresh checkout (#4892). **New installs** start Main at the Low context level (#4572) and open the built-in local model at an 80,000-token window (#4570). **Remote engines.** A model or helper can again run on a trusted remote Claudexor engine (#4583, restoring @ndrew1337's #3404): a resumed run keeps its confirmed engine and model, an unconfirmed recipient is refused before anything is sent, and returned files keep the first local copy. Remote placements and settings that 7.13.2 left unread on disk apply again; matching trust and model grants are reused, older or incomplete ones ask for confirmation. Open rooms now share one check of remote sessions every 30 seconds instead of one each (#4799). It keeps checking a known remote run whose Emergency Stop is not confirmed, even after its computer was removed (#4799). A Project's status bar and the affected work card show when a remote session is unreachable or its stop is unconfirmed; Main has no room-wide notice for these cases yet (#4799). **Linked installations.** Circles can pair two installations over an SSH host you already use: enter the host, compare two codes, confirm; macOS and Linux (#4589). **Context and replies.** Main's reply ceiling rises to 131,072 tokens where the route proves it can serve that (#4522, #4572). On local model routes the start of each request stays the same between turns, so the server's cache holds (#4571); the shared start survives a restart, and Claudexor-routed tools go out in name order (#4674). A work that wakes within 55 minutes from a sleep that freed its process now sends its earlier start again byte for byte, on the same route, account, model and Context (a compatible server at a private address, such as Ollama, still takes its start anew), and adds one row with what the host reports otherwise now, so the provider's cache reads that start instead of charging it as new; your unread words, a change of rules, rights, tools, limits or Safety, a Resume by hand or another run of the app also start it anew (#4895). Every return to saved work now takes the tools a new start would choose plus those the work loaded or called, dropping tools that only rode along before, a called tool no longer offered is named once, and on Anthropic routes the opening that works share goes before a story narrowed for one work (#4895). Calling a tool through `call_tool` leaves the request's tool list unchanged, and a call refused as an argument error gets the tool's schema back (#4818). Connections carries no parameters, so a tool's first call in a task can take one more round, and some tools report a missing required argument as an ordinary failure, without the schema, which `enable_tools` still shows (#4818, #4830). When the model's tool limit displaces a pinned extension skill's tool, the notice carries at most 2,000 characters of its description, and `enable_tools` reads the whole entry (#4833). The first size refusal that names no usable limit keeps authored memory, and a request that cannot fit at the start of a task or on Resume says why and that it was never sent (#4731). Requests to OpenRouter's Chat API now ask it not to compress the prompt (#4731). OpenAI-compatible servers keep their reasoning content and replayed tool arguments (#4748). Removing a reply's reasoning wrappers now takes time in proportion to the reply's length, so a reply that repeats an unclosed `<think>` no longer stalls its turn (@NithinGJ2005's #4846). If a direct OpenAI connection switches between Chat Completions and Responses before a turn is sent, the request is rebuilt and the tools that already ran are not run again (#4798). A turn prepared for direct OpenAI is checked again when its model now connects through another provider (#4802). When a model call fails, the task says whether the request never started, was refused or has an unknown outcome, and a streamed 403 that is a content stop no longer tells you to sign in again (#4786). A request the provider rejected for a setting a repeat cannot correct is not sent again unchanged on the same connection (#4786). Where a fallback connection has a size check, the Fallback: trying notice appears only after the request passes it (#4789). A task resumed from saved work, other than a timely return from its own sleep (#4895), reads the current runtime facts instead of the saved ones, and recovery from an oversized request uses the refreshed ones when they are smaller (#4789). The built-in model now runs Gemma 4's tool calls when a reply holds complete calls to tools offered in that request; a reply that mixes a call with ordinary text stays text (#4711). Test tool calling in Setup and Settings checks tools at the effort set for ordinary work (#4711). The built-in Qwen3.5-9B and Qwen3.6-35B-A3B presets now see their earlier tool calls with their arguments (#4810). When a request to the built-in model forbids tools, a call written in the reply stays text (#4810). On a model you run yourself, Settings › Models now shows a dated line under the model when its server refused a request and Ouroboros rebuilt it, and when the server states, or a check of the built-in model shows, that its chat template takes no tools, which the chat is also told once (#4839). A model that native Ollama reports as taking no tools now converses without tools where no other configured route could take the round; where a Fallback can, the request goes as before and the Fallback answers, and a previous tool exchange that the server refuses in every form now ends the turn with the server's own sentence and what it means instead of a generic server error (#4839). The conversation's word index rebuilds once after the update, and search works meanwhile (#4697). **Rooms and work.** A Project is asked to bring time-sensitive news to Main at once and to keep other ideas for when Main is quiet (#4709). Interrupted project conversations show on the next wake (#4662), child reports stay in their cards after a reload (#4666), saved work resumes after Quit without repeating an accepted helper start (#4634), a review dispute stays one per work across checkouts (#4566), and the planner may ask the planning council before drafting when an important choice is open (#4539). A review card counts readable answers from voting reviewers and from advisers apart, names a model as requested unless the reply or session shows which one answered, and takes a late answer without losing your place; Ouroboros's merge receipt on a pull request now says apart whether the same files merged, what range was reviewed and what the author declared (#4896). A child's result that its parent already read whole through `get_task_result`, `wait_task` or `wait_tasks` is not attached again when the parent finishes on the same model (@NithinGJ2005's #4848). A helper's request now prints each of your messages once where the host can prove it is the same message, where a continued task could carry it in its objective, your words and a later delivery, up to five times; each delivery keeps its own address, role and files, and two messages you sent with the same text still arrive as two (#4889). A supervising task that inspects a running helper now gets a short summary of the helper's tool rows that read returned (tool names and severity, without arguments or output), on live wakes and scheduled inspections alike, and a scheduled inspection keeps the read's status, facts or refusal instead of only the timer's reason (#4884). Counts of tool calls, results and completed context compactions need a Claudexor engine newer than the bundled 6.6.3 whose operation list this process has already read; without that they are left out with the reason, never reported as zero (#4884). `write_file` without content is refused instead of writing an empty file, and a finished task with `service_teardown=keep` keeps its processes (#4741). A folder copy whose Apply stopped part-way delivers the rest on a new Apply; one an earlier version left half-applied is offered for comparison instead (#4556). Merely keeping a Project open no longer puts it on the list of things awaiting action (#4817). A new Project now starts on a model of its own, the one its start named or else the one new work in the Main chat would run on at that moment, and a later change of Main no longer moves it; the Main row of the room's Model sheet makes it follow Main again (#4871). That model runs on Auto across its source's accounts with its own context window, which can be smaller than Main's, and a server engine confirmed for Main is not confirmed for the new room: work there waits, without sending, until you confirm it on the work's card or in the room's Model sheet (#4871). When conversation history is folded, a room holding only host notices, repeats or reactions no longer counts as needing a written summary (#4765). A Background Consciousness wake on its own clock that reaches the total budget or its rolling 24-hour allowance ends as Stopped, and what it had not yet seen stays for a later wake that has budget (#4789). Other queued work proceeds while Ouroboros confirms that a task has paused or saves an ordinary schedule edit (#4820). On Windows that confirmation no longer reads the event log from its start each time (#4838). After a command's processes are killed, Ouroboros checks again for up to one second and releases the command as soon as all of them have exited, instead of leaving it for a later check (#4765). When shutting down or restarting, a command that had already exited is no longer reported as unconfirmed because its starter was retiring it at that moment, which at a restart refused a pending Restore or version switch, left a pending Reset interrupted, or left a pending body adoption unapplied (#4866). GitHub tools work with a named repository even when the Project folder is missing, unless the operation needs that folder's current branch (#4798). Work you approve in a private answer to Ouroboros's question from a Presence place can now start on a repository URL or a local folder; such a start used to be refused, your answer is still checked before and after the source is prepared, and a start refused at the second check leaves the Project and folder it prepared (#4890). Skills installed from git keep their executable permissions on macOS and Linux (#4798). Node scripts now run as `.js`, so the nearest `package.json` decides their module type unless a call asks for ESM or CommonJS (#4798). **Calls.** A Grok call serves the engine's whole length, and past its window the engine forgets earlier spoken turns (#4738); a Gemini Live call starts on installs that fit its window, raised from 92,000 to 118,000 tokens, and keeps what was said (#4515, #4665); a live call keeps serving at the edge of its window, and a tool list that did not fit the next connection is reported as not loaded (#4555, #4671, #4682). When the line from the computer that runs Ouroboros to the voice service is slow, an OpenAI or Gemini call makes a shared screen or camera smaller or pauses it so speech does not wait behind it (#4781). The call says Screen reduced · slow upload or Screen paused · slow upload (Camera for a camera), and the full picture returns as the line allows (#4781). A remote browser's own slow upload to that computer is not measured yet (#4782). A recognition language OpenAI's transcriber refuses no longer ends the call; recognition then detects the language of each utterance (#4740). When a group of actions in a call is interrupted, the call history shows which finished, which may have taken effect and which never started (#4740). A meeting caption shows the reported speaker when the call can tie that person to the utterance, and a participant's display name alone never confirms who may give instructions (#4740). **Platforms.** On macOS another worker starts by measured worker memory and current memory pressure, and matching background reads of Claudexor quota share one read (#4605, #4681, #4651). macOS computer use picks ordinary keys and reports an unknown capture permission (#4743). On a local Mac, when System Events refuses or cannot confirm a switch to the target window, computer use says why and sends no targeted clicks, drags, keys, text or clipboard, even if the window came forward, and leaves any macOS dialog to you; without the System Events Automation permission it can no longer send targeted input to a window it switched to that way (an Update cannot add a missing Automation declaration to an installed signed app), and a screenshot without exact display bounds is returned for viewing only (#4894). Windows reads ordinary directory metadata by path and tolerates a transient denial on a deadline marker (#4680, #4675). On macOS and Linux a file lock left by a process whose id was reused is recovered (#4622), and a busy Linux host no longer stalls the process-group check (#4745). Colab keeps managed updates and pins its verified boot commit (#4742). Rerunning its launch cell uses the latest settings saved on Drive, and after a reconnect Updates reads the status of a deferred check again without another Restart or Apply (#4779). The Colab launch cell keeps writing its settings to Drive when the notebook kept a local branch based on 7.12.0 or 7.12.1, and stops without writing when that checkout resolves a different data folder (#4868). **Settings and setup.** Safety levels say what new work will get and where it came from, and Undo restores launch limits (#4640); the Safety Supervisor's help no longer implies it reads the files a command runs (#4749). The setup wizard keeps your edits when it suggests models (#4702). Starter skills are offered again after a confirmed Reset (#4729). A GitHub token now serves the GitHub tools alone and no longer finds or creates a fork or changes Git (#4892). To keep a copy of code changes on GitHub, preview an existing repository or a new private one under Settings › Accounts and keys › GitHub code copy, which shows the GitHub account, the full repository name and its visibility before anything is connected; Keep only on this computer stops automatic pushes and leaves the repository and your Git setup as they are, and a code copy never holds chats or files (#4892). With an OpenAI-compatible server and no OpenRouter, an unassigned Light now follows Main (#4676). If the built-in model cannot load its file, Settings shows the reason and keeps the details (#4778). Where the app manages the runtime, Settings offers Update runtime and start model again; a missing part of the model can also mean an unfinished download (#4778). Updates shows the description of the update on offer (#4723) and App only where the launcher stamped its version; after an update an open page reloads to the interface actually served (#4579). **Interface.** Renamed: the Consciousness level Evolves is Changes itself, Settings › This computer is Host computer, Evolution's Off is Never and Vision is Vision model; the Dashboard opens on Activity (#4544, #4546, #4548, #4551). The interface audit's second wave: one search capsule, one empty state in Files and Widgets, sheets and dialogs that close from their head, card menus from the shell's ⋯, a room's status list that ends in its commands, right-to-left room sheets, and a phone room that keeps its bar and composer above the keyboard (#4564, #4580, #4610, #4611, #4617, #4630–#4632, #4654, #4667, #4684, #4708, #4712, #4714–#4718, #4720, #4721). Plain files have one icon in Files, the composer and attachments, the Reply button and the swipe gesture share one arrow, and expandable controls show open or closed with the same arrowhead (#4706). On a phone held upright, Files has two rows above its list instead of three: its commands beside the title, the folder path beside the filter (#4735). An empty search box leaves no gap for a clear button it does not show (#4735). A page notice below an open room sheet no longer covers the room's composer (#4732). In Telegram, Status & Metrics and its Refresh now count works by state in your interface language, and Tasks gives each work's state and first reason, with names, counts and times put back as they are; until the words are translated they show in English, and someone's own words about a Pause stay in the app (#4893). A schedule whose step does not divide the hour or the day, such as `*/45` minutes or every 5 hours, now shows its cron expression in Activity instead of words that promised even gaps it does not keep (@SelmanBoray's #4867). **Benchmarks.** CyberGym runs each task on its own server, in parallel when more than one worker is selected, and the FrontierHarness adapter also runs on Harbor 0.24.0 (#4568, #4572, #4694, #4695, #4698, #4745). CyberGym mounts its binary folder read-only (#4812). |
| 7.13.2 | 2026-11-29 | **fix: the first public 7.13 packages.** The v7.13.0 and v7.13.1 tags published nothing; 7.13.0's changes and upgrade notes are in the next row. From 7.12.1, managed Claudexor moves from 6.3.0 to 6.4.2. Updating ends delegated runs in flight. Its data moves forward only, so 7.12.x cannot cold-start the upgraded engine. Update a private Ollama older than 0.12.6 first. Remote Claudexor engines and a header Remote switch (#3404) are not in this release (#4493): an install that used remote computers on the development branch should finish or cancel that work before updating: remote settings, consents and `state/remote_engines/` stay on disk unread, a queued or started remote run reads as local (a queued one starts here), and a remote review seat reports a custody gap. A new or changed unidentified private OpenAI-compatible server needs your permission once. A page left open across a new install's first restart reloads and loses its unsent draft. **Packaging.** The Linux package check creates the RPM alias directory before unpacking it (#4451). The Mac disk-image check uses the product's own poll bound. Shared-style, phone Logs, Windows toast and clock checks were repaired (#4449). The Skill smoke test accepts a recorded rebuttal to warnings and still rejects unresolved blockers (#4448, @mvanhorn). **Voice.** OpenAI and Grok can apply one language hint on the serving call. With several, they let the recognizer detect the language. On OpenAI, forcing English translated spoken Russian in a probe. Gemini saves the whole list for its next fresh connection or call. A native resume keeps the old setting, and enabling a tool mid-call can still reconnect. An unsupported single language can stop OpenAI setup. Before the fix, one OpenAI call reread its input uncached and took 16–18 seconds from filler to its first substantive answer (#4464). Two language updates in one answer that the engine has not acknowledged switch the call once, at the batch's end, with the newest list; a poll, room mail or an offer between them no longer prepares the older list (#4503). Window fitting now prices what changes between memory levels. On one captured call from a private copy of a large install under load, fitting the same messages took 17.5–18.4 seconds, down from 22.4–30.3. A second fit in the same process took 3.8–4.3 seconds, down from 12.7–13.2 (#4453). The live call's setup layer moved out of its driver without a behaviour change (#4523). **Responsiveness.** Selected disk reads and writes that delayed socket heartbeats and owner intake move off those loops. Disconnect logs show the received close code, including the browser watchdog’s. With sockets open, the supervisor records how far a server heartbeat ran overdue (#4442). Helpers and review seats can start while a provably different workspace retires. A shared or unidentified registration can still hold up a start. Cleanup can revisit an unidentified folder (#4467). A hidden window or tab keeps its socket for frames it already received (#4487). On WebKit the engine's own scroll anchoring no longer ends a wheel on Accounts (#4497), and Skills Browse returns to the reader's place after Sources (#4496). In a wide chat room the bar's controls, cards, messages and input field align to one centred 960 px column; the feed still spans the room (#4531). On a phone a Project's inset is 14 px (Main's 12 px) so every bar control keeps its 44 px touch target and its focus corners keep clear of the screen's edge; under 360 px it takes Main's 12 px, where the touch target wins and a focus corner comes within 1 px of the edge; in a desktop window narrowed to phone width that draws a scrollbar, a Project's right focus corner can reach over it (#4562, #4577, #4648, #4668). **Setup and tools.** The Mac launcher opens the preserved core's wizard and explains what to check if both routes are missing (#4457). `browse_page` retains completed downloads from direct HTTP(S) navigation, including redirects, and returns path, size, type and SHA-256. Clicks and background downloads are excluded (#4450). A 2xx attachment the engine shows instead of downloading is kept only when its stated length and charset show the bytes are the ones sent; otherwise the page is returned (#4498). `pr_merge` works with GitHub CLI 2.46 and identifies earlier verified evidence if a reread fails (#4437, thanks @lazyfao). When a distribution changes the built-in OpenRouter URL, chat and search share its endpoint and key if both select it. A separate search connection keeps its own key. Named OpenRouter connections stay public. Settings retains the chosen model and account. Custom clients using `LLMClient(base_url=…)` or `resolve_target(openrouter_base_url=…)` must switch to an `openai-compatible` connection (#4456). The FrontierHarness benchmark adapter reads each trial's agent time limit from Harbor's own trial record (#4514). **Work and review.** Answering a question keeps the chat at the reader's place: confirming adds no line, and a settled copy leaves only out of view (#4492). A keyed route without its key ends before any send with a missing-credential refusal instead of three retries (#4495). Saving one choice from an owner control no longer writes shipped defaults into settings.json over values the environment supplies (#4494). A click or tool wait that times out now says the action may already have happened: check the target before clicking again; a plain read can be repeated (#4509). Paid code reviews of one work share one "Max review cycles" allowance across its checkouts, hand-made copies, repositories and Continue; a work already past it gets no new paid one (#4511). One explicit read of a retained late helper answer publishes it once, for the reader that holds the run now: a retry successor whose right cannot be confirmed gets `run_ownership_unknown` and a hint to retry the same `delegate_wait`, and nothing is published for it (#4508). A worktree helper may copy from a Git repository in its own work's task drive, writing outside runtime data and holding that drive while the copy lives (#4479). On same-task recovery, a newer owner clarification is considered before accepting a prepared answer (#4459). If smaller fallbacks are skipped before sending, the actual provider error, such as an overload, remains visible (#4458). An emergency window cut spends eligible machine rows before the owner's words (#4444). If the engine advertises earlier output, a reviewer's report and amendment from one successful attempt stay readable. A whole all-clear in the assigned format supersedes the earlier findings. The seat still has one vote. Bundled Claudexor 6.4.2 lacks that opt-in (#4460). **Context.** Every request in every mode carries one Body Map of about 15 KB: the Architecture chapters by title, path and opening, the Development chapters by title and path, and a Reference Atlas. In 7.13.0 Max loaded the Architecture book (532 KB) and, for most tasks, the Development handbook (169 KB) whole; a task whose contract asks for the handbook still gets it whole in any mode. When the Map and memory do not fit, the Map steps to 2.4 KB of chapter addresses before any memory item drops below its shortest telling (not yet on the first pass after a refusal that states no size, #4321), and a Max start that does not fit runs as a temporary Low while the owner's choice stays Max. A read of one of Ouroboros's own source files names the manual that owns it. Four approved blocks raise BIBLE.md's Philosophy version from 5.5 to 5.6: the next row's Max amendment now names the Map where it named the books, no mode preloads the manuals, and before changing its own body Ouroboros must read the chapters that own what it touches, the key invariants and the Closed roads (#4430). The next row's whole books in a running Max request and section maps in a Low start no longer apply (#4133, #4193). **Linked installations.** Same-computer links remain available. POSIX installations gain a peer-only Unix socket and `ouroboros link` commands to invite, confirm, show and revoke. Connecting computers requires a separately supplied transport. Built-in SSH, the SSH-name field in Circles and its channel status are pending. Windows has no letters socket. While the channel is down, messages queue, and assignments and clarification answers must be retried. A receipt can lag, a settled retry can read as unknown, and a lost deadline write can allow one early retry after restart. An unreadable Consciousness switch delays sending. After an unconfirmed same-computer send and renewed approval, one retry can post twice. The receiver stores one letter. A failed queue write leaves the letter queued until a reconnect, a new letter or a restart (#4447). Test repairs: #4455, #4466, #4473, #4482, #4484, #4488, #4491, #4502, #4505, #4516, #4525, #4535, #4540. |
| 7.13.0 | 2026-11-28 | **Linked Installations, Fast Rooms, and Recovery After Panic** — **feat: everything merged since 7.12.1, with two Ouroboros installations on one computer that can write to each other and assign work, rooms that open from a saved copy, a choice of which tasks to resume after Panic, skills that request their own sign-in, a Telegram setup card with a QR code, recall of the conversation by words, and one shared pool for paid code reviews.** Upgrade notes: managed Claudexor moves from 6.3.0 to 6.4.2, its data only moves forward, so a later rollback to 7.12.x cannot cold-start the engine, and applying the update restarts the engine and ends delegated runs still in flight (#4295, #4307); a private Ollama older than 0.12.6 is refused with an upgrade message, so update Ollama first; a private OpenAI-compatible server that does not name its program keeps working where it answered before the update, and a new or changed one is sent nothing until the owner allows it once in Settings (headless: OPENAI_COMPATIBLE_CONTINUE_UNCONFIRMED set to the server's address), and a turn whose send was withheld ends in the guard's own words, naming what was withheld and the one permission that lifts it (#4291, #4408). Constitution: BIBLE.md moves from philosophy version 5.4 to 5.5 for two amendments that reach Stable installs for the first time: a Max request that cannot hold the reference books, the mind's shortest tellings and the work's room runs in Low for the window and is named Low wherever its mode is shown, while the owner's choice stays Max (#4133), and fitting a start to the window prices each memory level once instead of about a thousand times, with the same result (#4436); and every part resident in the mind's view has an author who digests it, and only what a focus was shown whole or read counts as read, so reading follows delivery (#4243, in code #4242 and #4253). Memory: the conversation can be searched by word prefixes over the owner's rows, cards and answers, through a disposable word index, and memory_read lists what stands under a room or a record, with a read door for neighbour AI tools on the same computer that takes only a direct loopback connection, needs no password and returns other people's words in those rooms too, so a header-less relay in front of the server looks local to it (#4011); a running Max request keeps the reference books whole when the mind's own tellings can recover the room, and a Low start keeps their section maps when it has room (#4133, #4193); a delegated session can be handed named knowledge notes whole (#4111); a fold returns a receipt of what it did (#4234, #4121), and the work roster shown to the model drops exact duplicates (#4259); the resident review-decision rows show each repeated delivery once, size facts name the largest kinds of resident rows, and the owner's merge card says FAIL when the settled review of earlier code failed (#4413, #4410); a refused helper's notice names its alternatives by handle and points to an exact reader instead of repeating their descriptions (#4414); a fresh install gets an editable first note for background wakes (#4142), the system instructions are shorter (36,190 to 31,161 bytes) with first-meeting guidance, and no live-model behaviour comparison was run (#4263). Rooms and interface: rooms open from a copy this browser saved, the newest 80 rows of each room it has read (#4283), with one warm reader for large histories that falls back to the inline path (#4320), and when a task shown in the window finishes the window rereads only that task's rows instead of the whole room, and after a reconnect it reads the newest page once (#4399); drafts survive a full app quit, replies delivered while the window was hidden show on return, and a send that was not confirmed stays visible with Send again or Discard (#4303, #4310, #4218); picking a different model above the message field while a task runs turns Send into New task, which starts a separate task on that model, and Main keeps its own model choice that new rooms copy (#4417); a web Reply goes to the work it addresses (#3759, @josephsteuerjr), and a Project's opening answer shows the question above it (#4233); a lost Project list is restored from a verified copy or Main offers a read-only archive, and Reset sets Project notes aside and says where (#4149, #4393); Turn into project names the room with a model-written title (#4166); the sidebar's shortcuts move into an outside rail (#4264, #4300); every check box is the same round control, a scrolling edge blurs without a visible line and ends at the floating capsules, Back names the place it returns to, headers stand on the Mac traffic lights' line, in-app notices dismiss with x and open with a separate button, the Panic and saved-history notes become standard toasts, an empty field draws no scroll bar, and a cut-off preview fades at its edge without fading its controls (#4336, #4337, #4177, #4338, #4339, #4358, #4366, #4367, #4389); Costs shows subscription widgets and spending by project and day (#4181), a pinned project keeps its pin beside its timestamp (#4161), first run shows what Start will do and matches voice defaults to the chosen provider (#4154), Main's project card says Activity unconfirmed instead of a stale Sending (#4116), and Beautiful Context explains saved model requests and, as an optional built-in skill that is off by default, appears on Widgets only when enabled (#4098, @josephsteuerjr; #4228). Work and delegation: after Panic, Main lists the interrupted tasks unchecked and the owner picks which to resume (#4115); the owner's own Start turns Background Consciousness on again after Panic, and after a stop source that cannot be read, from every door (browser, phone, Telegram /bg start, chat, API, Docker and headless installs) and returns no stopped task, so tasks resume from the list, or on the desktop the choice can be handed to Ouroboros for one session in the app's confirmation dialog, which needs the 7.13.0 desktop app installed, not only the in-app Update (with the previous app only the manual list is offered), while the mind's own Start after Panic is still refused (#4350, #4408); a held own wake of consciousness gets its own block under the switch in the Shade and on the Dashboard, naming the cause in the host's words with Resume, Stop now or Close and a Costs link when the limit is the total budget (#4423); a task past its hard deadline shows Deadline expired and Close (#4217), the owner can raise the total spending limit of one running work in chat (#4311), a paused consciousness wake resumes on the current daily allowance (#4198), and the mind can declare its own work with a typed mine argument that the Consciousness switch then governs (#4213); a root that has already answered its human can finish silently (#4269); a registration that two helpers share in one folder is kept until the last of them is done (#4140); ordinary task ids are minted as 16 hexadecimal digits instead of eight, while existing ids, retries and Continue stay as they were (#4418); subagent cards show the chosen model from the queue to the history (#4090, @kazzand); a helper restarted on the same task gets the mail, owner words and reply addresses it had already received, and a Reply handed to a running helper carries the owner's trusted kind (#4141, #4229, #4322, #4393), Resume offers a saved Continue held only by an unconfirmed helper start (#4260), a Continue task gets a closed question's reason and its predecessor's retained commit review, and owner input that moves between tasks keeps who said it (#4324, #4241, #4190); a retained delegated patch no longer refuses with custody_busy (#4081, @kazzand), Git results survive receipt failures (#4163, #4184), and kept forked services survive the retirement of idle workers (#4192, @kazzand); local helpers get a short private scratch path so Unix sockets work (#4179, reported by @lazyfao), a timed-out task no longer claims its worker restarted, and the notice after a restart says when no entry confirms a commit (#4095, #4114); accounting waits are ordered before model dispatch and the work cap is read inside the open transaction so a busy store no longer refuses a dispatch that was already durable, and a batch write reports a failed file instead of hiding it (#4312, #4364, #4408); github_read can read a completed job's log while its workflow is still running, and verify_and_record refuses a missing or empty command early (#4395). Places, Telegram and Circles: two installations on ONE computer introduce themselves with a short code, exchange messages and, in a direction the owner enables, assign work, with each side keeping its own budget and rules, and Circles shows them under Your Ouroboroses; between computers is not in this release (#4261, #4280); late connector replies return to the room that asked (#4219), and where a connector declares a message door the finish of a bound root is a record, so update Ouroboros before its connectors (#3998); in Circles, Telegram groups can invite the bot the owner already talks to, without a second token, or a separate bot with its own name, through the Official Telegram Bot 0.14.0 group handler on the Hub, and each new group starts Silent (#4091, @ndrew1337); the owner pairing codes, /mode and the main and control_only mirror modes that the PR's text also describes did not land; the setup wizard's Phone via Telegram card now shows the BotFather steps and the token field, then a QR code whose Start makes that chat the owner chat (a stranger is told the bot waits for its owner, and where no link was shown, as on a server or Docker, the first private writer stays the owner) (#4397); on a fresh install the first /panic from the bot's owner chat stops Ouroboros in every command mode, before any other command has registered the chat, and the core still keeps one owner pair for all control transports, so if a second transport registers first, Telegram's /panic is refused (#4396); a skill that needs Google sign-in in the middle of a conversation can give a button that opens its sign-in sheet in Main, Telegram says to finish on the computer, and the conversation hears that it is signed in afterwards (#4403); a helper's host-written final report stays out of Telegram (#4401); the built-in Telegram skill ships as 1.6.1 (7.12.1 had 1.4.21); Telegram keeps a caption when an attachment cannot download and a question reply together with its file (#4080, #4247, #4266), and the Mini App recovers from a DNS failure (#4175). Skills and MCP: the shared Google sign-in core ships for the first time, with a shared OAuth engine taken out of MCP sign-in, so a skill can request sign-in for a chosen account, client and permissions, with Disconnect and Revoke separate and a moved sign-in kept (Calendar first, Mail and Workspace next on the Hub), and when an account's administrator blocks the client the card now names the provider's refusal and keeps the grant instead of reporting an outage (#4174, #4196, #4276, #4398); the secret form can grant one skill the key it just saved (#4246), an explicit key grant survives verified repairs of the same installation (#4148), and a required extension's pending settings hold managed work (#4212); skills are found by the names people see (#4342, #4356), HTTPS MCP honours the Extra certificate bundle (#4343), and Computer use may group an action with an observation (#4180, @kazzand). Models and Claudexor: private Ollama 0.12.6 or later uses its native chat route so a long conversation is not cut silently (#4291); Logs show both input counts of one refused request (#4077), and a fresh route's numberless size refusal shapes the first send of later conversations on that route without capping its window (#3896, @josephsteuerjr); the owner's Switch choice survives a fallback (#4152, #4188); with two or more direct providers connected and no OpenRouter or compatible endpoint an unset Light follows Main, so short calls may cost as much as Main, and Codex presets prefer Sol 6.2 (#4108); Accounts shows installable programs such as Antigravity with Install and connect (#4359); complete tool calls keep their newlines and a truncated reply starts nothing (#4272); Grok voice calls are accepted again after xAI changed the session answer the adapter checks (#4386); a voice call that cannot fit is refused early with its numbers (#4335, #4191, #4302, #4361); on a large mature install a call can start on OpenAI, whose realtime window is now declared at the measured 290,666 tokens, while Grok and Gemini still refuse it (#4415), and a Grok call no longer stalls after its greeting (#4428). Safety and review: paid code reviews count in one pool across Continue, and a reviewer may raise an evidenced defect on any round (#4275), a budget-blocked review points back to the requested review (#4316), and eight defects found while auditing the unmerged #4306 are fixed (#4323), and a file handed to a helper needs both sides' permission to read it, as project journals and reflections follow one read decision on every interface (#4138). Platforms: the system Git is used when it works and portable builds bundle a fallback, so a Windows user can update without installing Git, and the Install Git button is gone (#4220, #4299); Windows gets a per-user Setup installer built from the same files as the ZIP, which stays as the no-install download (#4402); Cyrillic output of Python skills survives piping on Windows (#4103), and unreadable interface preferences on Windows are not taken for a new install (#4194). Tests, CI and docs: post-merge windows no longer advance past incomplete checks (#4076, #4119), and a narrow non-blocking browser check ran as a pilot that ends with this release's tag (#4333), the architecture and development handbooks are condensed, the architecture book's sixth chapter is split by subject with a module directory and a module_map lookup in query_code, and the architecture inventories and domain map are built on demand (#4239, #4254, #4288, #4122, #4325, #4416), the gateway contract replaces hand-written JavaScript mirrors of server fields (#4294), and pre-commit blocks are explained (#4132). The release's own follow-ups to Windows and Linux post-merge reds and qualification runs are test fixtures, inventories and documentation, with small product repairs in #4127, #4183, #4232, #4237 and #4434 (#4079, #4089, #4092, #4096, #4099, #4100, #4104, #4106, #4109, #4110, #4112, #4117, #4120, #4125, #4127, #4128, #4134, #4135, #4136, #4160, #4162, #4164, #4165, #4183, #4189, #4209, #4226, #4230, #4232, #4237, #4245, #4250, #4251, #4258, #4262, #4265, #4268, #4289, #4290, #4298, #4304, #4305, #4328, #4329, #4344, #4345, #4353, #4360, #4363, #4421, #4422, #4434, #4439), and the 7.12.0 and 7.12.1 release merges, the patches 7.12.1 already carries and the LLM rating pages change nothing for an install (#4231, #4240, #4252, #4271, #4318, #4124, #4176, #4308, #4331). Known limits: on a brand-new install a page that stays open across its first restart reloads once and loses an unsent draft, because the first run serves a temporary data profile and the lasting one only after that restart (#4149); the first repeated code review after the update is paid once and concurrent dispatches can overshoot the shared pool (#4275); a full browser store can drop a room's saved copy until the next read (#4283); two empty fields can still show a side bar (#4367); model changes in two tabs can cancel New task by mistake, so check the button before sending (#4417); and Install and connect was not exercised against a real vendor installer or sign-in (#4359). |
| 7.12.1 | 2026-11-26 | **fix: Chromium and DOMPurify security updates on top of 7.12.0.** The browser tools now pin Chrome for Testing Headless Shell 158.0.8127.88 instead of 158.0.8127.36 (#4176); Google's advisory for Chrome 158.0.8127.88 lists a Critical fix, CVE-2026-134401, without saying whether Headless Shell is affected. The sanitizer for chat and widget Markdown moves from DOMPurify 3.4.14 to 3.5.0 (#4124); Mermaid's embedded copy of DOMPurify is unchanged. |
| 7.12.0 | 2026-11-25 | **Project Knowledge, Quoted Replies, and Extensions** — **feat: the heads of knowledge notes that claim a room travelling with its work, a round Back button after a jump, the room's bar in Telegram's own row, a reply to a selected passage of a message, skills and MCP servers together under Extensions, and the bundled Python moving from 3.10 to 3.12.** Memory: when the owner's word starts a turn it sees what happened elsewhere since their previous word, running work gets the same as one line, a wake lists one line per knowledge page others changed, and a knowledge note can name the rooms, places and threads it claims so that its head (the part above the first section heading) stands in eligible requests there and at the start of a room's helpers and coding sessions (whole while the window allows; under physical pressure it gives way to its summary or its reader), with the heads of the global notes it links beside it, one hop (#3731, #3732, #3667, #3682, #3801, #3807, #3822, #3831, #3843); notes can carry a person's exact keys so a place turn names its speaker's page (#3661, #3681), reading a note shows its links and backlinks (#3662), and an outline keeps the summaries of notes typed as a person (#3651). A new room starts its Context at Max instead of copying Main's (Effort and Subagents are still copied once), Low keeps the shortest tellings of memory instead of dropping it, and switching a room's context mode leaves a dated row there (#3657, #3686, #3701, #3709, #3660); a card press with no words is recorded as an act, not as the owner's words, and removed place words stay readable (#3764, #3684); list_projects no longer calls every old project running (#3645). Interface: a press that jumps to another place now starts the destination with a round Back that returns to the exact spot, page headers take one row, and scrolling content fades at shared edges (#3637, #3642, #3648, #3656); in the Telegram Mini App the room's bar sits in Telegram's own row, with a frosted edge under the bar and at the bottom of the room (#3654, #3688, #3728), and a popup that fills its space lands on the viewport's edge (#3753); the jump-to-latest button acts at once (#3601); Check and describe in Dashboard, Updates checks the channel and writes the package description in one click (#3707, #3617); the consciousness switch says in plain words what turning it off or on does and asks first (#3663, #3689); the cap on paid review cycles is back in sight on the Permissions and checks page under the name Max review cycles (it was Paid review rounds, under a fold), first setup offers Update for a managed vendor program when one is available (an old Codex, for example; a program installed by npm or Homebrew gets its installer's instructions), proposes Luna as Light on a subscription-only install whose catalog offers it, adds a Consciousness step that starts on and no longer opens Main with upgrade notices, and the menus that choose a model's source show subscriptions as they are found and keep the open choice, reading models only for the chosen source (#3800, #3832, #3839); the macOS window drags again on Force Touch trackpads (#3646); choosing an interface language translates new labels again on a Light route that takes no JSON mode (#3859); in Accounts and keys, More stays where it was pressed through quota updates and close (#3863); and Skills keep a background service's status current after it recovers (#3862). In the chat, selecting part of the owner's message or of an answer offers Reply to quote (also in the right-click menu of the macOS desktop app), and Ouroboros receives the quoted passage apart from the owner's new words (#3917); among owner messages in Main with the same text, a work's answer quotes and opens the exact one it started from, and new work started from a message takes that message's files or records why one was unavailable (#3971). The navigation's Skills entry is now Extensions, with the pages Skills, MCP servers (moved here from Settings, Tools, whose row A built-in tool may take is now in Settings, This computer, Advanced), Browse and Sources (#3921); the sidebar's foot groups its entries in two cards, and where an install can check for updates the version there is now a button: a click runs one check (it installs nothing) (#3972); in Dashboard, Updates, a note above the description says what the task that writes it is doing, and Ouroboros is told to leave check status, caveats and advice to wait or apply out of the description (#3910). On phones (the narrow layout, the Telegram Mini App included) the room's height is kept equal to the visible viewport while the keyboard opens and 