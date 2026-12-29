<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/media/wordmark-dark.svg">
    <img src="docs/media/wordmark.svg" width="288" alt="Open Skydive">
  </picture>
</p>

<h3 align="center">The interruptible open-source AI desktop assistant · macOS, Windows &amp; Linux</h3>

<p align="center">
  Speak or type across any app. Watch the blue pointer aim, approve sensitive steps, or press <kbd>Esc</kbd> to take back control instantly.
</p>

<p align="center">
  <a href="https://github.com/Valen-Team/open-skydive/releases/tag/v0.6.7"><img src="https://img.shields.io/badge/Release-v0.6.7-3964FE?style=flat" alt="v0.6.7"></a>
  <img src="https://img.shields.io/badge/macOS-Apple%20Silicon%20%C2%B7%20Notarized-34C759?logo=apple&amp;logoColor=white" alt="macOS Apple Silicon Notarized">
  <img src="https://img.shields.io/badge/Windows-x64-0078D4" alt="Windows x64">
  <img src="https://img.shields.io/badge/Linux-X11%20%7C%20Wayland-E95420?logo=linux&amp;logoColor=white" alt="Linux X11 | Wayland">
  <a href="https://github.com/Valen-Team/open-skydive/actions/workflows/ci.yml"><img src="https://github.com/Valen-Team/open-skydive/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-555555" alt="Apache 2.0"></a>
</p>

<p align="center">
  <a href="https://github.com/Valen-Team/open-skydive/releases/download/v0.6.7/Open-Skydive-0.6.7-mac-arm64.dmg"><img src="https://img.shields.io/badge/Download-macOS%20DMG-0A84FF?style=for-the-badge&amp;logo=apple&amp;logoColor=white" height="44" alt="Download macOS DMG"></a>
  <a href="https://github.com/Valen-Team/open-skydive/releases/download/v0.6.7/Open-Skydive-0.6.7-windows-x64.exe"><img src="https://img.shields.io/badge/Download-Windows%20EXE-0078D4?style=for-the-badge" height="44" alt="Download Windows EXE"></a>
  <a href="https://github.com/Valen-Team/open-skydive/releases/download/v0.6.7/open-skydive_0.6.7_amd64.deb"><img src="https://img.shields.io/badge/Download-Linux%20DEB-E95420?style=for-the-badge&amp;logo=linux&amp;logoColor=white" height="44" alt="Download Linux DEB"></a>
  <a href="https://valen-team.github.io/open-skydive/demo/?lang=en"><img src="https://img.shields.io/badge/Try%20Online-No%20Install-1E232C?style=for-the-badge" height="44" alt="Try online without installing"></a>
  <br>
  <sub>Also available: <a href="https://github.com/Valen-Team/open-skydive/releases/download/v0.6.7/Open-Skydive-0.6.7-mac-arm64.pkg">macOS PKG</a> · <a href="https://github.com/Valen-Team/open-skydive/releases/download/v0.6.7/open-skydive-linux-x64.tar.gz">Linux Portable</a> · <a href="https://github.com/Valen-Team/open-skydive/releases/download/v0.6.7/SHA256SUMS.txt">SHA-256 Checksums</a></sub>
</p>

<p align="center">
  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a> ·
  <a href="#capsule-skywing">Capsule &amp; Skywing</a> ·
  <a href="#download">Install</a> ·
  <a href="#privacy">Models &amp; Privacy</a> ·
  <a href="#mcp">MCP Bridge</a> ·
  <a href="https://valen-team.github.io/open-skydive/">Docs</a> ·
  <a href="https://github.com/Valen-Team">by Valen Team ↗</a>
</p>

<a id="product-demo"></a>

<p align="center">
  <img src="docs/media/hero-en.gif" alt="Open Skydive: voice dictation in the floating capsule, blue virtual pointer aiming at Save Draft, inline human approval, and Skywing companion." width="100%">
  <br>
  <sub>Speak or type, watch the blue pointer aim, approve key steps with Skywing by your side · <a href="docs/media/quote-to-draft-en.mp4?raw=true">Watch 64-second real desktop recording (MP4) →</a></sub>
</p>

<details>
<summary>Watch inline recording, quote math &amp; reproduction steps</summary>

<p align="center">
  <a href="docs/media/quote-to-draft-en.mp4?raw=true"><img src="docs/media/quote-to-draft-en.gif" alt="Open Skydive compares quotes on the left and fills in the supplier, total and reason on the right. The user approves saving a draft."></a>
  <br>
  <sub>Recorded on macOS from <a href="https://github.com/Valen-Team/open-skydive/tree/96e2dae8996cb273b390736597a993f429371a70"><code>96e2dae</code></a>.</sub>
</p>

The team needs 8 field kits in 2 business days within $400 including shipping. **Cedar** ($45 × 8 + $27 = **$387**, 2 days) is the only offer that meets both constraints (Oak is 3 days; Juniper is $434; Pine is $424).

Open [quotes.html](tools/fixtures/quotes.html) and [decision.html](tools/fixtures/decision.html) (keep [decision.js](tools/fixtures/decision.js) alongside it) side by side, use **Select area** to share only those two windows, choose **Single** + **Ask every time**, and run:

> Compare quotes for 8 kits. Pick the cheapest within $400 shipped and 2 business days. Fill Decision Log. Include delivery in the reason (max 45 chars). Save draft.

</details>

> **[v0.6.7](docs/releases/v0.6.7.md)** adds opt-in recovery for paused tasks and local workflow rehearsals with sample values, alongside improved action verification, offline dictation, spreadsheets, and calendar parsing.

---

## Why Open Skydive?

- **Install and speak right away.** Native packages bundle a `134 MB` Apache-2.0 Mandarin/English streaming recognizer (plus optional Qwen3-ASR 0.6B and Whisper Base packs). Scrolling, `1–48` control numbers, point-and-speak, quick math, URL opens, and local OCR run on device—no terminal, no runtime setup, and no API key required to try.
- **See every click, keep a hard safety floor.** A click-through blue virtual pointer previews targets before touching your cursor. Switch to **Guide only** to highlight steps without clicking, or choose **Ask every time**, **Smart**, or session-only **Turbo**. Payments, deletions, publishing, permissions, terminal commands, sensitive fields, and multiline text always require explicit approval—and <kbd>Esc</kbd> interrupts instantly.
- **Optional Dual-Brain verification with Valen-Decision 4B.** Use **Single** mode for fast planning with one vision model, or turn on **Dual** mode so **Valen-Decision 4B** independently checks voice intent, click coordinates on unmarked screenshots, risk, and visible outcomes—blocking the click on any disagreement.
- **Private by default, non-destructive local docs.** Zero telemetry; excluded apps are blacked out from screenshots, Accessibility, OCR, and MCP. Optional local Excel, CSV, Word, PowerPoint, and PDF tools run in an isolated Python venv with API keys stripped, open originals read-only, block macro writes (`.xlsm`/`.pptm`/VBA), and save edits as a separate copy after approval.

### What it can do for you

| Goal | Example instruction |
| --- | --- |
| **Compare & fill across apps** | Compare quotes for 8 kits under $400 shipped within 2 business days, fill in the Decision Log, and save as draft. |
| **Learn an app (Guide only)** | Show me where to export this chart as SVG—highlight the next step only, don't click. |
| **Edit office files locally** | Highlight overdue rows in `budget.xlsx`, add a summary sheet, preview the diff, and save a copy. |
| **Extract calendar drafts** | Read the meeting time from this email and prepare a calendar draft with the right timezone. |
| **Interrupt & change course** | Wait—keep the title, switch to the evening session instead, and stop before sending. |

---

<a id="capsule-skywing"></a>

## Floating Capsule & Skywing Companion

Shrink the control bar into a compact floating capsule with live transcripts, step history, inline approval cards, and one-click **Stop**. Pair it with **Skywing**, an optional illustrated companion that reacts live to every task state, dodges your cursor automatically, and supports click-through or dark mode whenever you want it out of the way.

<p align="center">
  <img src="docs/media/capsule-skywing-en.gif" width="100%" alt="Animated overview of the floating capsule states, light and dark themes, and seven Skywing companion states">
</p>

| Component | Highlights |
| --- | --- |
| **Floating capsule** | Compact / standard / large sizes, light & dark themes, live reply bubble, step history drawer, and one-click hide to tray (immediately stops mic, capture, Live Voice, and MCP bridge). |
| **Skywing companion** | Original artwork across 7 live states, automatic cursor avoidance, static mode, click-through toggle, and custom local skin import. |

---

<a id="download"></a>

## Download & Quick Start

Desktop packages bundle Electron, native input drivers, and the `134 MB` offline Mandarin/English speech pack.

| Platform | Download (v0.6.7) | Notes |
| --- | --- | --- |
| **macOS · Apple silicon** | [DMG](https://github.com/Valen-Team/open-skydive/releases/download/v0.6.7/Open-Skydive-0.6.7-mac-arm64.dmg) · [PKG](https://github.com/Valen-Team/open-skydive/releases/download/v0.6.7/Open-Skydive-0.6.7-mac-arm64.pkg) | Developer ID signed and Apple notarized. Grant [Screen Recording & Accessibility](docs/packaging.md#macos-first-launch) for control. |
| **Windows · x64** | [EXE](https://github.com/Valen-Team/open-skydive/releases/download/v0.6.7/Open-Skydive-0.6.7-windows-x64.exe) | Per-user installer (no admin needed). Unsigned while SignPath review is pending; verify [SHA-256](https://github.com/Valen-Team/open-skydive/releases/download/v0.6.7/SHA256SUMS.txt). Target non-elevated windows. |
| **Linux · x64** | [DEB](https://github.com/Valen-Team/open-skydive/releases/download/v0.6.7/open-skydive_0.6.7_amd64.deb) · [Portable `.tar.gz`](https://github.com/Valen-Team/open-skydive/releases/download/v0.6.7/open-skydive-linux-x64.tar.gz) | Full control on **X11** (`libX11`, `libXtst`). [Wayland](docs/getting-started.md#linux) uses XDG Desktop Portal (annotations by default). |
| **Browser (no install)** | [Try online](https://valen-team.github.io/open-skydive/demo/?lang=en) · [Offline HTML](https://github.com/Valen-Team/open-skydive/releases/download/v0.6.7/open-skydive.html) | Practice canvas with zero desktop permissions or API key needed. |

**Upgrading from v0.6.6** · Use **Settings → Check for updates**, or install the matching package above over your existing app while keeping your user data directory ([all releases](https://github.com/Valen-Team/open-skydive/releases) · [signing & troubleshooting](docs/packaging.md)).

<details>
<summary>Install via terminal one-liner or Homebrew</summary>

```sh
# macOS (Apple silicon) or Linux (x64) — verifies SHA-256 before installing
curl -fsSL https://raw.githubusercontent.com/Valen-Team/open-skydive/main/scripts/install.sh | sh

# macOS with Homebrew
brew tap valen-team/skydive https://github.com/Valen-Team/open-skydive
brew install --cask valen-team/skydive/open-skydive
```

```powershell
# Windows (64-bit PowerShell)
irm https://raw.githubusercontent.com/Valen-Team/open-skydive/main/scripts/install.ps1 | iex
```

</details>

<a id="workflow"></a>
<a id="first-run"></a>
<a id="local"></a>

1. **Try without an API key.** Click **Try the demo** or **Try on your real desktop — no account** (or open the [online canvas](https://valen-team.github.io/open-skydive/demo/?lang=en)). To test local commands, open the [field guide](docs/field-guide.html?raw=true), select its window in **Local commands** mode, and run `find then type "Sunset Ridge"`.
2. **Connect any model.** Click **Connect your desktop** and choose ChatGPT/Codex, an API key, local Ollama/LM Studio, or a custom endpoint. Start with **Single** + **Ask every time** (or **Guide only**).
3. **Share only what's needed.** Use **Select area** to crop target windows, check the blue pointer before approving, and press <kbd>Esc</kbd> anytime to interrupt (or twice within 1 second to exit desktop control).

---

<a id="connections"></a>
<a id="privacy"></a>
<a id="qwen-live"></a>

## Models, Privacy & Controls

| Mode / Provider | Setup | What leaves your device |
| --- | --- | --- |
| **Offline practice, local commands & speech** | Built in (no account or key) | **Nothing.** Speech, control numbers, point-and-speak, and local OCR stay on device. |
| **Local vision (Ollama / LM Studio)** | One-click `127.0.0.1` scan in **Single** mode | **Nothing** when cloud features are off. |
| **ChatGPT / Codex account** | Official Codex CLI login (isolated `HOME`) | Selected screenshots and task context via your ChatGPT/Codex quota in a read-only session. |
| **OpenAI · DeepSeek · Gemini · Claude · OpenRouter · NVIDIA NIM · Custom** | API key (optional OS-encrypted storage) | Selected screenshots, instructions, and recent actions sent only to the provider you chose. |
| **Dual brain (Valen 4B)** | Optional toggle in Execution mode | Unmarked screenshots and transcripts sent to hosted `Valen 4B` (or your `VALEN_API_URL`). |
| **Live Voice (Gemini Live · OpenAI Realtime · Qwen Live)** | Off by default (**Settings → Live Voice**) | Streams mic audio to the chosen voice engine; screen sharing requires a separate opt-in. |

Cropping limits screenshots and pointer targets; check keyboard focus before approving text. Guides: [Model setup](docs/getting-started.md#model-setup) · [Qwen Live setup](docs/getting-started.md#qwen-live) · [Data flow matrix](docs/getting-started.md#source-capabilities) · [Privacy policy](https://valen-team.github.io/open-skydive/start/models-and-privacy/#privacy-policy) · [`.env.example`](.env.example)

<details>
<summary>Daily shortcuts, slash commands &amp; FAQ</summary>

| Action | How |
| --- | --- |
| **Speak or type** | Click the capsule/bar, hold global push-to-talk (`Cmd/Ctrl+Shift+Space` on macOS/X11, `Ctrl+Alt+Space` on Windows), or type. |
| **Interrupt / Exit** | <kbd>Esc</kbd> once (or **Stop**) interrupts; <kbd>Esc</kbd> twice within 1 second exits desktop control. |
| **Revise or inspect** | Pause and say what to change, or ask "What did you just click?" before continuing. |
| **Control numbers & grid** | <kbd>Cmd/Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>G</kbd> (or `show numbers`) for `1–48` labels, or `show grid` for recursive aiming. |
| **Slash commands** | `/budget`, `/undo`, `/watch`, `/window`, `/handoff`, `/mcp`, `/prefs`. |
| **Interface languages** | Switch between **English**, **简体中文**, **Español**, and **Português (Brasil)** in the header. |

<a id="faq"></a>

- **Free and open source?** Yes—Apache 2.0. Offline practice, local commands, built-in speech, and Ollama/LM Studio are completely free; cloud models use your own key or ChatGPT/Codex quota.
- **Need Node.js, Python, or Codex CLI first?** No. Desktop installers bundle Electron and offline speech; optional document tools and Codex sign-in install on demand in Settings.
- **Slow optional speech-pack downloads?** The `134 MB` Mandarin/English pack is already bundled. Optional packs support pause/resume, offline `.tar.bz2` import in Settings, or `SKYDIVE_GITHUB_MIRRORS=auto`.

</details>

---

## For Developers

<a id="mcp"></a>

### Private Local MCP Bridge for Coding Agents

Connect **Claude Code**, **Codex**, **Cursor**, or **OpenCode** over a user-private Unix domain socket (macOS/Linux) or named pipe (Windows) with **zero listening TCP ports**. Coding agents only see your shared region and act through your desktop approval gate.

```sh
node desktop/mcp.mjs --status
node desktop/mcp.mjs --print-config claude   # or: codex | cursor | opencode
```

Enable **Settings → Speech and action options → Allow local MCP auto-discovery** (or set `SKYDIVE_MCP_BRIDGE_ONLY=1` to lock capture strictly to the shared region). Packaged v0.6.5+ apps also ship `--skydive-mcp` and `/mcp` registration. See [agent setup skill](skills/open-skydive/SKILL.md) and [MCP guide](docs/mcp.md).

<a id="build"></a>

<details>
<summary>Run from source (Node.js 22.12+ &amp; npm)</summary>

```sh
git clone https://github.com/Valen-Team/open-skydive.git
cd open-skydive
npm ci
npx install-electron
npm start

# Diagnostics (never captures screen or prints secrets)
node tools/doctor.mjs --json
```

[Full documentation](https://valen-team.github.io/open-skydive/) · [Testing](docs/testing.md) · [Performance](docs/performance.md) · [Build installers](docs/packaging.md#build-from-source) · [Hugging Face Space](https://huggingface.co/spaces/Valen-Team/Open-Skydive)

</details>

---

<a id="more-from-valen-team"></a>

## More from Valen Team

[Valen Team](https://github.com/Valen-Team) (万澜) builds an open-source stack for fast decisions and self-evolving agents—spanning **decision models**, **trajectory infrastructure**, and **everyday desktop agents**.

<div align="center">
<table>
  <tr>
    <td width="50%" valign="top" align="center">
      <a href="https://github.com/Valen-Team/Valen"><img src="https://raw.githubusercontent.com/Valen-Team/.github/main/profile/assets/project-valen.svg" width="280" alt="Valen-Decision"></a><br>
      <strong><a href="https://github.com/Valen-Team/Valen">Valen-Decision →</a></strong><br>
      Explore the open-weight System One decision model behind Open Skydive's Dual-Brain click verification.
    </td>
    <td width="50%" valign="top" align="center">
      <a href="https://github.com/Valen-Team/Roller"><img src="https://raw.githubusercontent.com/Valen-Team/.github/main/profile/assets/project-roller.svg" width="280" alt="Roller"></a><br>
      <strong><a href="https://github.com/Valen-Team/Roller">Roller →</a></strong><br>
      Using Claude Code or Codex? Import your local sessions in one command to replay tool calls and export SFT data.
    </td>
  </tr>
</table>
</div>

<p align="center">
  <a href="https://github.com/Valen-Team"><img src="https://img.shields.io/badge/Follow-%40Valen--Team-0A84FF?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Follow @Valen-Team on GitHub"></a>
  <br>
  <sub>Follow <strong>Valen Team</strong> on GitHub for new open-weight decision models, agent benchmarks, and desktop AI releases.</sub>
</p>

---

## Community & Contributions

**What desktop task would you hand over next?** [Report a bug or suggest a feature](https://github.com/Valen-Team/open-skydive/issues/new/choose) (please use sample data and redact private details from screenshots).

[Contributing guide](CONTRIBUTING.md) · [Pull requests](https://github.com/Valen-Team/open-skydive/pulls) · [Code of conduct](CODE_OF_CONDUCT.md) · [Report a vulnerability](SECURITY.md) · [Discord](https://discord.gg/TcVX8ks7bw) · [WeChat Group](https://valen-team.github.io/community/)

We maintain always-current WeChat group QR codes on our [Community page](https://valen-team.github.io/community/) so links here never expire.

Open Skydive is an independent, open-source alternative to [OpenAI Skydive](https://openai.com/index/meet-skydive/) by [Valen Team](https://github.com/Valen-Team), with no affiliation with OpenAI. [Technical observations](docs/observations.md) · [Apache 2.0 license](LICENSE)

<a id="contributors"></a>
<a href="https://github.com/Valen-Team/open-skydive/graphs/contributors">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Valen-Team/open-skydive/contributor-cards/contributors-en-dark.svg">
    <img src="https://raw.githubusercontent.com/Valen-Team/open-skydive/contributor-cards/contributors-en-light.svg" width="1080" alt="Open Skydive contributors">
  </picture>
</a>

<details>
<summary>Contributor profiles</summary>

[View the latest list of contributor profiles](https://github.com/Valen-Team/open-skydive/tree/contributor-cards)

<!-- profiles:start -->

[@Liuziyu77](https://github.com/Liuziyu77) · [@SYuan03](https://github.com/SYuan03) · [@yuhangzang](https://github.com/yuhangzang) · [@qiaowoo](https://github.com/qiaowoo) · [@caseclose](https://github.com/caseclose) · [@FreeCodeBaby](https://github.com/FreeCodeBaby) · [@nickhuuu](https://github.com/nickhuuu) · [@wenkangwei](https://github.com/wenkangwei) · [@yumestk](https://github.com/yumestk) · [@brixtonpham](https://github.com/brixtonpham) · [@Yihao-Xu-777](https://github.com/Yihao-Xu-777) · [@o0stinger0o](https://github.com/o0stinger0o) · [@cbbtoagi](https://github.com/cbbtoagi) · [@Aaryanxvi](https://github.com/Aaryanxvi) · [@hailong-oki](https://github.com/hailong-oki) · [@jigs1188](https://github.com/jigs1188) · [@ARG-NILLS](https://github.com/ARG-NILLS) · [@bartoopl](https://github.com/bartoopl) · [@xjackzenvey](https://github.com/xjackzenvey) · [@AmeyaP25](https://github.com/AmeyaP25) · [@lliooly](https://github.com/lliooly) · [@CHiSwsz](https://github.com/CHiSwsz) · [@raysun0501](https://github.com/raysun0501) · [@jusbenny0](https://github.com/jusbenny0) · [@abddba1313-art](https://github.com/abddba1313-art) · [@fazal-bhinder](https://github.com/fazal-bhinder) · [@jay23606](https://github.com/jay23606) · [@AbhijitK20](https://github.com/AbhijitK20) · [@Abdullah-5603](https://github.com/Abdullah-5603) · [@Torch4084](https://github.com/Torch4084) · [@layneyu](https://github.com/layneyu) · [@Gamedirection](https://github.com/Gamedirection) · [@SVolsa](https://github.com/SVolsa) · [@nabeelbaghoor](https://github.com/nabeelbaghoor) · [@JayChauhan2](https://github.com/JayChauhan2) · [@pabbl](https://github.com/pabbl)

<!-- profiles:end -->

</details>
