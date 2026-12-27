<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/media/wordmark-dark.svg">
    <img src="docs/media/wordmark.svg" width="288" alt="Open Skydive">
  </picture>
</p>

<h3 align="center">Open-source AI desktop assistant · macOS, Windows &amp; Linux</h3>

<p align="center">
  Speak or type across apps. Watch the blue pointer aim, approve key steps or press <kbd>Esc</kbd> to take over anytime.
</p>

<p align="center">
  <a href="https://github.com/Valen-Team/open-skydive/releases/tag/v0.6.6"><img src="https://img.shields.io/badge/Release-v0.6.6-3964FE?style=flat" alt="v0.6.6"></a>
  <img src="https://img.shields.io/badge/macOS-Apple%20Silicon%20%C2%B7%20Notarized-34C759?logo=apple&amp;logoColor=white" alt="macOS Apple Silicon Notarized">
  <img src="https://img.shields.io/badge/Windows-x64-0078D4" alt="Windows x64">
  <img src="https://img.shields.io/badge/Linux-X11%20%7C%20Wayland-E95420?logo=linux&amp;logoColor=white" alt="Linux X11 | Wayland">
  <a href="https://github.com/Valen-Team/open-skydive/actions/workflows/ci.yml"><img src="https://github.com/Valen-Team/open-skydive/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-555555" alt="Apache 2.0"></a>
</p>

<p align="center">
  <a href="https://github.com/Valen-Team/open-skydive/releases/download/v0.6.6/Open-Skydive-0.6.6-mac-arm64.dmg"><img src="https://img.shields.io/badge/Download-macOS%20DMG-0A84FF?style=for-the-badge&amp;logo=apple&amp;logoColor=white" height="44" alt="Download macOS DMG"></a>
  <a href="https://github.com/Valen-Team/open-skydive/releases/download/v0.6.6/Open-Skydive-0.6.6-windows-x64.exe"><img src="https://img.shields.io/badge/Download-Windows%20EXE-0078D4?style=for-the-badge" height="44" alt="Download Windows EXE"></a>
  <a href="https://github.com/Valen-Team/open-skydive/releases/download/v0.6.6/open-skydive_0.6.6_amd64.deb"><img src="https://img.shields.io/badge/Download-Linux%20DEB-E95420?style=for-the-badge&amp;logo=linux&amp;logoColor=white" height="44" alt="Download Linux DEB"></a>
  <a href="https://valen-team.github.io/open-skydive/demo/?lang=en"><img src="https://img.shields.io/badge/Try%20Online-No%20Install-1E232C?style=for-the-badge" height="44" alt="Try online without installing"></a>
  <br>
  <sub>Also available: <a href="https://github.com/Valen-Team/open-skydive/releases/download/v0.6.6/Open-Skydive-0.6.6-mac-arm64.pkg">macOS PKG</a> · <a href="https://github.com/Valen-Team/open-skydive/releases/download/v0.6.6/open-skydive-linux-x64.tar.gz">Linux Portable</a> · <a href="https://github.com/Valen-Team/open-skydive/releases/download/v0.6.6/SHA256SUMS.txt">SHA-256 Checksums</a></sub>
</p>

<p align="center">
  <b>English</b>　·　<a href="README.zh-CN.md"><strong>简体中文</strong></a>　·　<a href="#capsule-skywing">Capsule &amp; Skywing</a>　·　<a href="#download">Install</a>　·　<a href="#privacy">Models &amp; Privacy</a>　·　<a href="#faq">FAQ</a>　·　<a href="https://valen-team.github.io/open-skydive/">Docs</a>
</p>

- **Install and speak right away.** Native packages for macOS, Windows and Linux come with offline English/Mandarin speech built in—no terminal, no runtime setup, and no API key required to try it.
- **See every step, interrupt or change course anytime.** Shrink the bar into a sleek floating capsule that shows what it's doing and asks before key actions; speak up or press **Esc** mid-task to pause, ask what happened, or steer it differently.
- **Unfamiliar with an app? Switch to Guide only.** Ask for a read-only hint and Open Skydive highlights where to click on screen without touching your mouse or keyboard.
- **Meet Skywing, your optional desktop companion.** Reacts live to every task state, dodges your cursor automatically, and supports click-through or dark mode whenever you want it out of the way.
- **Edit office files locally without touching originals.** Install the optional document tools in Settings to work on Excel, CSV, Word, PowerPoint and PDF right on your machine—preview every change and save a separate copy, or turn emails into calendar drafts.
- **Private by default, bring any model.** Exclude sensitive apps to black them out automatically with zero telemetry. Connect ChatGPT/Codex, cloud APIs, local Ollama/LM Studio, or link Claude Code, Codex and Cursor over a private local bridge.

---

## What it can do for you

| Goal | Example instruction |
| --- | --- |
| **Compare & fill across apps** | Compare quotes for 8 kits under $400 shipped within 2 business days, fill in the Decision Log, and save as draft. |
| **Learn an app (Guide only)** | Show me where to export this chart as SVG—highlight the next step only, don't click. |
| **Edit office documents locally** | Highlight overdue rows in `budget.xlsx`, add a summary sheet, preview the diff and save a copy. |
| **Extract calendar drafts** | Read the meeting time from this email and prepare a calendar draft with the right timezone. |
| **Interrupt & change course** | Wait—keep the title, switch to the evening session instead, and stop before sending. |

**New in [v0.6.6](docs/releases/v0.6.6.md):** floating capsule & Skywing companion, per-app privacy masking, local document & calendar tools, Brazilian Portuguese UI, private IPC MCP auto-discovery, resumable speech downloads, and unified idle update prompts (including authorized Ubuntu DEB upgrades).

<a id="product-demo"></a>

<p align="center">
  <a href="docs/media/quote-to-draft-en.mp4?raw=true"><img src="docs/media/quote-to-draft-en.gif" alt="Open Skydive compares quotes on the left and fills in the supplier, total and reason on the right. The user approves saving a draft."></a>
  <br>
  <sub>Real desktop recording: compares four quotes on the left, fills Decision Log on the right, and waits for approval before saving draft PO-142 (<a href="docs/media/quote-to-draft-en.mp4?raw=true">64-second captioned MP4</a> · recorded on macOS from <a href="https://github.com/Valen-Team/open-skydive/tree/96e2dae8996cb273b390736597a993f429371a70"><code>96e2dae</code></a>).</sub>
</p>

<details>
<summary>Quote math, sample files &amp; reproduction steps</summary>

The team needs 8 field kits in 2 business days within $400 including shipping. **Cedar** ($45 × 8 + $27 = **$387**, 2 days) is the only offer that meets both constraints (Oak is 3 days; Juniper is $434; Pine is $424).

Open [quotes.html](tools/fixtures/quotes.html) and [decision.html](tools/fixtures/decision.html) (keep [decision.js](tools/fixtures/decision.js) alongside it) side by side, use **Select area** to share only those two windows, choose **Single** + **Ask every time**, and run:

> Compare quotes for 8 kits. Pick the cheapest within $400 shipped and 2 business days. Fill Decision Log. Include delivery in the reason (max 45 chars). Save draft.

</details>

---

<a id="capsule-skywing"></a>

## Floating capsule & Skywing companion

Shrink the control bar into a compact floating capsule with live transcripts, step history, inline approval cards and a one-click **Stop** button. Pair it with **Skywing**, an optional illustrated companion that reacts to every task state, dodges your cursor and supports click-through.

<p align="center">
  <img src="docs/media/v066-capsule-skywing-light-en.png" width="49%" alt="Light theme: floating capsule showing an approval card with Confirm/Cancel alongside the Skywing companion in Waiting state">
  <img src="docs/media/v066-capsule-skywing-dark-en.png" width="49%" alt="Dark theme: floating capsule showing an approval card with Confirm/Cancel alongside the Skywing companion in Waiting state">
</p>

<p align="center">
  <img src="docs/media/v066-capsule-states-en.png" width="100%" alt="Four floating capsule states: Listening with live transcript, Running with step status, Needs approval with Confirm/Cancel, and Done with concise reply bubble">
</p>

<p align="center">
  <img src="docs/media/v066-skywing-states-en.png" width="100%" alt="Skywing companion live states: Idle, Listening, Thinking, Acting, Waiting, Done, and Sleeping">
</p>

| Component | Highlights |
| --- | --- |
| **Floating capsule** | Compact / standard / large sizes, light & dark themes, live status, reply bubble, step history drawer and one-click hide to tray (immediately stops mic, capture, Live Voice and MCP bridge). |
| **Skywing companion** | Original artwork across 7 live states, automatic pointer avoidance, static mode, click-through toggle and custom local skin import. |

---

## Core advantages

**1. Offline streaming speech & instant local commands**
Bundles a `134 MB` Apache-2.0 Mandarin/English streaming recognizer (plus optional `838 MB` Qwen3-ASR 0.6B and `198 MB` Whisper Base packs). Scrolling, `1–48` control numbers, point-and-speak, quick math, URL opens and local OCR labels run on device with zero cloud latency.

**2. Single & Dual brain verification**
Use **Single** mode for fast, low-cost planning with one vision model, or turn on **Dual** mode so **Valen-Decision 4B** independently verifies voice intent, click coordinates on unmarked screenshots, risk and visible outcomes—blocking the click on any disagreement.

**3. Blue virtual pointer, three approval tiers & hard safety floor**
A click-through blue pointer previews targets before touching your cursor. Choose **Ask every time**, **Smart** (runs verified low-risk steps automatically) or session-only **Turbo**. Payments, deletions, publishing, permissions, terminal commands, sensitive fields and multiline text always require explicit confirmation across all three tiers.

**4. Per-app privacy masking & non-destructive document workspace**
Excluded apps are blacked out in screenshots and blocked from Accessibility, OCR and MCP. Optional Excel/CSV/Word/PPT/PDF tools run in an isolated user Python venv with API keys stripped from subprocesses, open originals read-only, block macro writes (`.xlsm`/`.pptm`/VBA) and save edits as a separate copy after approval.

**5. Private local IPC MCP bridge (zero TCP ports)**
Local MCP auto-discovery defaults to a user-private Unix domain socket (macOS/Linux) or named pipe (Windows) with session expiry and zero listening network ports. Coding agents only see the region you shared and act strictly through your desktop approval gate.

---

<a id="download"></a>

## Download & installation

Desktop packages bundle Electron, native input drivers and the `134 MB` offline Mandarin/English speech pack.

| Platform | Download (v0.6.6) | Notes |
| --- | --- | --- |
| **macOS · Apple silicon** | [DMG](https://github.com/Valen-Team/open-skydive/releases/download/v0.6.6/Open-Skydive-0.6.6-mac-arm64.dmg) · [PKG](https://github.com/Valen-Team/open-skydive/releases/download/v0.6.6/Open-Skydive-0.6.6-mac-arm64.pkg) | Developer ID signed and Apple notarized. Grant [Screen Recording & Accessibility](docs/packaging.md#macos-first-launch) for desktop control. |
| **Windows · x64** | [EXE](https://github.com/Valen-Team/open-skydive/releases/download/v0.6.6/Open-Skydive-0.6.6-windows-x64.exe) | Installs to current user (no admin needed). Currently unsigned while SignPath certification is pending—verify [SHA-256](https://github.com/Valen-Team/open-skydive/releases/download/v0.6.6/SHA256SUMS.txt), then click **More info → Run anyway** if SmartScreen prompts. Target non-elevated windows. |
| **Linux · x64** | [DEB](https://github.com/Valen-Team/open-skydive/releases/download/v0.6.6/open-skydive_0.6.6_amd64.deb) · [Portable `.tar.gz`](https://github.com/Valen-Team/open-skydive/releases/download/v0.6.6/open-skydive-linux-x64.tar.gz) | Full desktop control on **X11** (`libX11`, `libXtst`). [Wayland](docs/getting-started.md#linux) uses XDG Desktop Portal (annotations by default; pointer control after verifying a stop shortcut). |
| **Browser (no install)** | [Try online](https://valen-team.github.io/open-skydive/demo/?lang=en) · [Offline HTML](https://github.com/Valen-Team/open-skydive/releases/download/v0.6.6/open-skydive.html) | Rule-based Moon Beat poster & seat practice canvas—zero permissions or API key needed. |

[SHA-256 Checksums](https://github.com/Valen-Team/open-skydive/releases/download/v0.6.6/SHA256SUMS.txt) · [All releases](https://github.com/Valen-Team/open-skydive/releases) · [Signing & troubleshooting](docs/packaging.md)

**Upgrading from v0.6.5:** Install the matching v0.6.6 package above on macOS or Ubuntu DEB; on Windows, choose **Settings → Check for updates → View release** in v0.6.5 and run the new EXE. From v0.6.6 onward, installed desktop builds check updates automatically when idle and offer **Update and restart**, **Later** (24 h) or **Skip this version**. [Upgrade details](docs/packaging.md#one-line-install-homebrew-and-updates)

<details>
<summary>Install via terminal one-liner or Homebrew</summary>

Both terminal scripts fetch the latest release and verify its SHA-256 digest before installing.

```sh
# macOS (Apple silicon) or Linux (x64)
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

### Quick start (3 steps)

1. **Try without an API key.** Click **Try the demo** or **Try on your real desktop — no account** (or open the [online canvas](https://valen-team.github.io/open-skydive/demo/?lang=en)). To test local commands, open the [field guide](docs/field-guide.html?raw=true), select its window in **Local commands** mode and run `find then type "Sunset Ridge"`.
2. **Connect a vision model.** Click **Connect your desktop** and choose ChatGPT/Codex, an API key, local Ollama/LM Studio, or a custom endpoint. Start with **Single** and **Ask every time** (or **Guide only**).
3. **Share only what's needed.** Use **Select area** to crop around the target windows, check the blue pointer before approving, and press **Esc** anytime to stop.

---

<a id="connections"></a>
<a id="privacy"></a>

## Models & privacy

| Mode / Provider | Setup | What leaves your device |
| --- | --- | --- |
| **Offline practice, local commands & speech** | Built in (no account or key) | **Nothing.** Speech, control numbers, point-and-speak and local OCR stay on device. |
| **Local vision (Ollama / LM Studio)** | One-click loopback scan (`127.0.0.1`) in **Single** mode | **Nothing** when cloud features are off. |
| **ChatGPT / Codex account** | Official Codex CLI login (isolated app-private `HOME`) | Selected screenshots and task context via your ChatGPT/Codex quota in a read-only session. |
| **OpenAI · DeepSeek · Gemini · Claude · OpenRouter · NVIDIA NIM · Custom** | API key (optional OS-encrypted storage) | Selected screenshots, instructions and recent actions sent only to the provider you chose. |
| **Dual brain (Valen 4B)** | Optional toggle in Execution mode | Unmarked screenshots and transcripts sent to hosted `Valen 4B` (or your `VALEN_API_URL`). |
| **Live Voice (Gemini Live · OpenAI Realtime · Qwen Live)** | Off by default (**Settings → Live Voice**) | Streams mic audio to the chosen voice engine; screen sharing requires a separate opt-in. |

<a id="qwen-live"></a>

- **Check focus before approving text.** Cropping limits screenshots and pointer targets; keystrokes go to the focused window.
- **Full setup guides:** [Model setup](docs/getting-started.md#model-setup) · [Qwen Live (DashScope) setup](docs/getting-started.md#qwen-live) · [Data flow & platform matrix](docs/getting-started.md#source-capabilities) · [Privacy policy](https://valen-team.github.io/open-skydive/start/models-and-privacy/#privacy-policy) · [Environment variables](.env.example)

---

## Daily controls

| Action | How |
| --- | --- |
| **Speak or type** | Click the capsule/bar, hold global push-to-talk (`Cmd/Ctrl+Shift+Space` on macOS/X11, `Ctrl+Alt+Space` on Windows), or type in the box. |
| **Interrupt / Exit** | Press <kbd>Esc</kbd> once (or click **Stop**) to interrupt; press <kbd>Esc</kbd> twice within 1 second to exit desktop control. |
| **Revise mid-task** | Interrupt and say what to change, or ask “What did you just click?” before continuing. |
| **Read-only guidance** | Turn on **Guide only** or ask for a one-shot hint—highlights targets without clicking or typing. |
| **Control numbers & grid** | Press <kbd>Cmd/Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>G</kbd> (or say `show numbers`) for `1–48` labels, or `show grid` for recursive aiming. |
| **Slash commands** | `/budget`, `/undo`, `/watch`, `/window`, `/handoff`, `/mcp`, `/prefs`. |
| **Switch language** | Pick **English**, **简体中文**, **Español**, or **Português (Brasil)** from the header. |

---

<a id="faq"></a>

## FAQ

**Free and open source**
Open Skydive is released under the Apache 2.0 license. Offline practice, local commands, built-in offline speech and local Ollama/LM Studio models are completely free; cloud models use your own API key or ChatGPT/Codex quota.

**No separate Node.js, Python or Codex CLI required**
Desktop installers bundle Electron and offline speech. Optional local document tools and the official Codex sign-in component install on demand inside Settings.

**Slow optional speech-pack downloads from GitHub?**
The `134 MB` Mandarin/English pack is already bundled. Optional packs (`Qwen3-ASR 0.6B` / `Whisper Base`) support pause/resume, offline `.tar.bz2` import in Settings, or launching with `SKYDIVE_GITHUB_MIRRORS=auto`.

---

## For developers

<a id="build"></a>

### Run from source

Requires a graphical desktop, **Node.js 22.12+** and npm.

```sh
git clone https://github.com/Valen-Team/open-skydive.git
cd open-skydive
npm ci
npx install-electron
npm start
```

```sh
# Diagnostics (never captures screen or prints secrets)
node tools/doctor.mjs --json

# Optional local document tools runtime (packaged apps use Settings)
npm run document-runtime:check
npm run document-runtime:install
```

<a id="mcp"></a>

### MCP for coding agents

Connect **Claude Code**, **Codex**, **Cursor** or **OpenCode**. Packaged v0.6.5+ apps include `--skydive-mcp` and `/mcp` registration; source checkouts ship `desktop/mcp.mjs`:

```sh
node desktop/mcp.mjs --status
node desktop/mcp.mjs --print-config claude   # or: codex | cursor | opencode
```

Enable **Settings → Speech and action options → Allow local MCP auto-discovery** for the private socket/named-pipe bridge (set `SKYDIVE_MCP_BRIDGE_ONLY=1` to restrict capture strictly to the shared region). See the [agent setup skill](skills/open-skydive/SKILL.md) and [MCP guide](docs/mcp.md).

- [Full documentation](https://valen-team.github.io/open-skydive/) · [Testing](docs/testing.md) · [Performance](docs/performance.md) · [Build installers](docs/packaging.md#build-from-source)
- [Hugging Face Space](https://huggingface.co/spaces/Valen-Team/Open-Skydive) · [Valen-Decision](https://github.com/Valen-Team/Valen) · [Roller](https://github.com/Valen-Team/Roller)

---

## Community & contributions

**What desktop task would you hand over next?** [Open an issue](https://github.com/Valen-Team/open-skydive/issues/new) with your OS, version, a redacted prompt and redacted diagnostics from Settings. [Pull requests](https://github.com/Valen-Team/open-skydive/pulls) are welcome!

Join the [Valen Team Discord](https://discord.gg/TcVX8ks7bw) or scan the QR code below to join **Open Skydive WeChat group 2**.

<p align="center">
  <a href="docs/media/wechat-group.png"><img src="docs/media/wechat-group-compact.svg" width="172" height="172" alt="Scan with WeChat to join Open Skydive group 2"></a>
  <br><sub>Scan before January 3, 2027. If the code has expired, please let us know in <a href="https://github.com/Valen-Team/open-skydive/issues">Issues</a>.</sub>
</p>

Open Skydive is an independent, open-source alternative to [OpenAI Skydive](https://openai.com/index/meet-skydive/) by [Valen Team](https://github.com/Valen-Team). It has no affiliation with OpenAI. [Technical observations](docs/observations.md) · [Apache 2.0 license](LICENSE)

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
