<div align="center">

<img src="assets/appicon.png" width="96" height="96" alt="LiorUI Logo" />

<h1>✨ LiorUI</h1>

<p>
  <strong>A free, local-first AI Code Design tool for Web, Desktop and App.</strong><br />
  LiorUI builds Web, Desktop and Mobile UI prototypes with AI and outputs deliverable React / Next.js / React Native projects — on your own machine, with your own model key.
</p>

<p>
  <a href="https://github.com/blue-idea/liorui/stargazers"><img src="https://img.shields.io/github/stars/blue-idea/liorui?style=for-the-badge&logo=github&color=FF6B4A&labelColor=1E293B" alt="GitHub Stars" /></a>
  <a href="https://github.com/blue-idea/liorui/releases"><img src="https://img.shields.io/github/v/release/blue-idea/liorui?style=for-the-badge&logo=rocket&color=EE2E7C&labelColor=1E293B" alt="Latest Release" /></a>
  <a href="https://github.com/blue-idea/liorui/releases"><img src="https://img.shields.io/github/downloads/blue-idea/liorui/total?style=for-the-badge&logo=github&color=6C5CE7&labelColor=1E293B" alt="Downloads" /></a>
  <img src="https://img.shields.io/badge/Platform-macOS%20%7C%20Windows%20%7C%20Linux-3B82F6?style=for-the-badge&logo=apple&logoColor=white&labelColor=1E293B" alt="Platforms" />
  <img src="https://img.shields.io/badge/Price-Free%20forever-10B981?style=for-the-badge&logo=heart&logoColor=white&labelColor=1E293B" alt="Free" />
</p>

<p>
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/React_Native_&_Expo-4630EB?style=flat-square&logo=expo&logoColor=white" alt="React Native & Expo" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/BYOK-OpenAI%20%C2%B7%20DeepSeek%20%C2%B7%20Ollama-8B5CF6?style=flat-square&logo=openai&logoColor=white" alt="BYOK" />
</p>

<p>
  🌐 <strong>English</strong> ·
  <a href="README.zh-CN.md">中文</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.ar.md">العربية</a> ·
  <a href="README.id.md">Bahasa Indonesia</a>
</p>

</div>

<p align="center"><img src="assets/readme/divider.svg" width="100%" alt="" /></p>

> [!IMPORTANT]
> 🌟 **Completely free, no account, no subscription.** LiorUI is a free desktop app. You only pay your own model provider — or nothing at all if you run Ollama locally.

## 🚀 Install in about 90 seconds

| Platform | Command / file | Notes |
| --- | --- | --- |
| 🍎 **macOS** (Apple Silicon) | `brew update && brew install --cask blue-idea/tap/liorui` | Recommended — the tap clears the quarantine flag for you |
| 🪟 **Windows** (x64) | `LiorUI-*-win-x64.exe` from [Releases](https://github.com/blue-idea/liorui/releases/latest) | SmartScreen → *More info* → *Run anyway* |
| 🐧 **Linux** (x64) | `.deb` / `.rpm` / standalone binary from [Releases](https://github.com/blue-idea/liorui/releases/latest) | Binary needs `chmod +x` |

**macOS update:** `brew update && brew upgrade --cask liorui`

> **Local build prerequisites:** Building React, Next.js, and React Native projects requires `pnpm` to be correctly installed and available in your local environment.
> If you plan to build an app, LiorUI currently uses Expo; make sure your local Expo environment is configured correctly. Expo SDK 58 is recommended.

<details>
<summary><b>🍎 macOS without Homebrew (DMG + one-line fix)</b></summary>

Builds are not yet Apple-notarized, so Gatekeeper may report *"LiorUI is damaged and can't be opened"*. Drag `LiorUI.app` into `/Applications`, then run:

```bash
xattr -cr /Applications/LiorUI.app
```

Prefer automation? Use the installer script:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/blue-idea/liorui/main/scripts/install-mac.sh)"
```

</details>

<details>
<summary><b>✅ Verify your download</b></summary>

Every release publishes `SHA256SUMS.txt` next to the installers. Compare before opening:

```bash
shasum -a 256 -c SHA256SUMS.txt --ignore-missing
```

</details>

**First run:** pick your platform (Web / Desktop / Mobile) → choose a model provider → describe the product you want. No sign-up screen, no workspace to create.

<p align="center"><img src="assets/readme/divider.svg" width="100%" alt="" /></p>

## 🆚 Why not v0 / Stitch / Figma Make / Lovable / Bolt?

Those are excellent cloud products, and LiorUI does not try to beat them at hosted collaboration. It wins where a subscription and a cloud workspace get in the way: **your key, your machine, your files, no monthly fee.**

| | **LiorUI** | v0 (Vercel) | Google Stitch | Figma Make | Lovable | Bolt.new |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| Price of the tool | ✅ Free | 💳 Subscription / credits | ⚠️ Free tier, limited | 💳 Figma plan | 💳 Subscription / credits | 💳 Subscription / credits |
| Bring your own model key | ✅ OpenAI, DeepSeek, Ollama, any OpenAI-compatible | ❌ | ❌ | ❌ | ⚠️ Limited | ⚠️ Limited |
| Runs as a desktop app | ✅ macOS / Windows / Linux | ❌ Web | ❌ Web | ❌ Web | ❌ Web | ❌ Web |
| Project files on your disk | ✅ Real workspace, open in your editor | ⚠️ Cloud project | ⚠️ Cloud project | ⚠️ Cloud project | ⚠️ Cloud project | ⚠️ Cloud project |
| Works with local models | ✅ Ollama | ❌ | ❌ | ❌ | ❌ | ❌ |
| Output you can keep editing | ✅ React / Next.js / Expo + ZIP export | ✅ Next.js | ⚠️ HTML / Figma | ⚠️ Figma-bound | ✅ React | ✅ |
| Edit one element without regenerating | ✅ Element inspector + scoped redraw | ⚠️ Limited | ⚠️ Limited | ✅ (design-level) | ⚠️ Limited | ⚠️ Limited |
| Local version snapshots | ✅ Git-based time machine | ⚠️ Cloud history | ❌ | ⚠️ Figma history | ⚠️ Cloud history | ⚠️ Cloud history |

<sub>Qualitative comparison of public product docs as of December 2026; hosted products change fast. Spotted an error? <a href="https://github.com/blue-idea/liorui/issues/new/choose">Open an issue</a> — we would rather fix the table than win an argument.</sub>

<p align="center"><img src="assets/readme/divider.svg" width="100%" alt="" /></p>

## 💡 What LiorUI is (and isn't)

**Why we built it:** most tools in this category are cloud services with subscriptions that keep your project files on their servers. We wanted something that runs locally, has no monthly fee, is fully customizable, ships code you can deliver, and looks genuinely good. Everything is built on code — no drag-and-drop design, and not a replacement for Codex or Claude. LiorUI uses a Local-First architecture: data lives in a local SQLite database, responses are immediate, and your privacy stays intact. What you get is a deliverable project, not HTML, images or a proprietary format.

LiorUI targets the stage of software creation where fast feedback matters most: describing an idea, aligning on product direction, generating a runnable prototype, and iterating continuously with code and live preview.

> [!TIP]
> LiorUI is **not a replacement for Claude Code, Cursor, or other coding agents**. It is a complementary Code Design workspace: get to a runnable, editable prototype fast, then keep building in your normal editor.

### ✨ Core features

1. **Free & local-first** — completely free, with the whole workflow on your machine; covers Code Design for Web, Desktop and App.
2. **Local Edit** — click any element to pinpoint its component file and line number, then make scoped style or AI edits without regenerating the page; manual pinpoint editing is supported too.
3. **Local sandbox + self-healing** — project creation, dependency install and live preview all happen in a local sandbox; build verification plus automatic repair keep the prototype running.
4. **Component ecosystem** — connect shadcn/ui, Expo, Figma, Playwright, Magic UI, Remotion, Lucide and other component/MCP ecosystems.
5. **Design styles** — built-in Linear, Stripe, Supabase, Vercel and Notion presets; extract a style from a URL or an image in one click and save it to the Style Center.
6. **Version Time Machine** — every AI iteration creates a local Git snapshot; review the diff and roll back safely at any time.
7. **Any model** — OpenAI, DeepSeek and local Ollama, each configured independently with a built-in connectivity test. LiorUI does not include free model credits; bring your own.
8. **Skill system** — supports built-in skills and importing external skills.
9. **Built-in localization and themes** — every generated Web, Desktop and App project ships with multi-language support and light/dark switching.
10. **Every platform** — macOS (Homebrew Tap), Windows and Linux.

### 🧩 Supported frameworks

- ⚛️ **React** — web and desktop prototypes powered by Vite, React, TypeScript, Tailwind CSS
- ▲ **Next.js** — full web apps using the App Router
- 📱 **React Native** — mobile prototypes powered by Expo, NativeWind, Expo Router

### 🎬 Demo

![LiorUI Home: platform picker, style presets, and model selector](assets/readme/LiorUI1.gif)

*Start a Web, Desktop or Mobile prototype in one focused workspace — natural language prompts, style presets, and your own model providers.*

<p align="center"><img src="assets/readme/divider.svg" width="100%" alt="" /></p>

## ✨ Features & visual tour

### 📐 1. Blueprint before code & live interactive preview

Before writing application code, LiorUI clarifies your product focus, first-screen priorities, visual tone, and interaction preferences through structured questions, then drafts an architectural blueprint. Once you approve it, LiorUI builds the prototype in your local workspace with live preview and source inspection side by side.

![Interactive workspace and live preview](assets/readme/build.png)

*Multi-turn clarification and blueprint approval on the left; live hot-reloading preview and code inspection on the right.*

### 🎯 2. Local edit mode & element inspector

No need to regenerate a whole page for a small tweak. Enable **Local Edit** in the live preview and click any element to inspect it. LiorUI locates the exact component file and line range (such as `src/app/page.tsx Lines 86-121`) and offers quick style controls next to targeted natural-language edits.

![Local Edit Mode and Element Inspector](assets/readme/edit.png)

*Pinpoint exact component source ranges to adjust spacing, colors, radius, or submit scoped AI edits.*

### 🎨 3. Design & style center, reference extractor

#### 🖌️ Curated industrial design presets
Built-in design-system presets (Midnight Slate, Linear, Stripe, Supabase, Vercel, Airbnb, Notion and more), categorized for Web, Mobile and Desktop, applied globally in one click.

![Design & Style Center presets](assets/readme/style.png)

*Browse and apply curated design-system presets across platforms.*

#### 🔍 Style reference extractor
Enter a well-known brand reference or upload a design screenshot to extract color palettes, typography, border radii and reusable style prompts.

![Style Reference Extractor](assets/readme/style2.png)

*Extract design tokens and reusable style prompts from brand keywords or reference screenshots.*

### 🔌 4. Component & tool catalog

Connect reusable UI components, tools and MCP integrations covering Google Stitch, Mobbin, Awwwards, Expo, shadcn/ui, Playwright, Magic UI, Remotion, Figma and Lucide Icons.

![LiorUI Component & Tool Catalog](assets/readme/plugin.png)

*Connect reusable tools, MCP servers and external component ecosystems.*

### ⏳ 5. Version time machine & safe snapshots

Every AI iteration automatically creates a local Git snapshot checkpoint. Use the Version Time Machine panel to inspect historical checkpoints, review file diffs and roll back safely.

![Version Time Machine](assets/readme/version.png)

*Automatic local snapshots let you track every change and roll back safely.*

### 🤖 6. Model providers & preferences

#### ⚙️ Flexible provider configuration
Configure OpenAI, DeepSeek, local Ollama, or any OpenAI-compatible endpoint. Each provider supports independent Base URL, API key and model name with built-in connectivity testing.

![Model Provider Settings](assets/readme/llm.png)

*Configure cloud and local LLM providers with one-click connection checks.*

#### 🌐 Multilingual interface
Switch between English, 简体中文, Español, Français and more directly in Preferences.

![General Preferences and Language Settings](assets/readme/language.png)

*Switch application interface languages and workspace preferences.*

### 🏆 7. Prototype showcase

Real prototype output generated with LiorUI — cohesive typography, real assets, interactive card flows:

![Generated prototype showcase](assets/readme/project1.png)

*High-fidelity generated prototype example: PawHeart pet care platform.*

<details>
<summary><b>🖼️ Expand full-page screenshot</b></summary>

![Full-page generated prototype screenshot](assets/readme/project.png)

</details>

<p align="center"><img src="assets/readme/divider.svg" width="100%" alt="" /></p>

## ⚡ Core capabilities

| Capability | Description |
| --- | --- |
| 🧩 **Multi-framework support** | Natively builds and previews **React**, **Next.js** (App Router) and **React Native** (Expo) across Web, Desktop and Mobile. |
| 🔒 **Local-first workspace** | Project files, SQLite app state, chat history, previews and snapshots stay on your machine. Requests only go to the model provider you configured. |
| 🌐 **Localization** | Multilingual UI and localized responses, plus README documentation in 10 languages. |
| 🤖 **Custom models & providers** | OpenAI, DeepSeek, local Ollama, or any OpenAI-compatible endpoint — independent Base URL, key and model per provider. |
| 📐 **Blueprint before code** | Clarifies scope, layout and visual direction, then gets blueprint approval before generating files. |
| 🧪 **Isolated build verification** | Runs generated projects locally and validates production builds in isolated temp worktrees without polluting your workspace. |
| 🛠️ **Automated self-healing** | Runs TypeScript diagnostics and build checks, feeding actionable errors back into the repair loop before completion. |
| 🎯 **Local edit & scoped redraw** | Click any element in the preview to locate its source component and apply targeted edits. |
| 💬 **Multi-turn iteration** | Advance projects incrementally with follow-ups, clarifications and reference attachments. |
| 🎨 **Style extraction & presets** | Extract palettes, typography and radii from brands or screenshots, then save them as presets. |
| 🧱 **Component-driven projects** | Start from curated templates and UI primitives, inspect rendered components, extend with catalog tools. |
| 📦 **Live preview & export** | Preview Web/Desktop/Mobile, capture thumbnails, inspect source, export standalone ZIPs, browse snapshots. |

<p align="center"><img src="assets/readme/divider.svg" width="100%" alt="" /></p>

## 🔄 Typical workflow

1. 📝 **Describe your product** — choose Web, Desktop or App, then describe the prototype in natural language.
2. 💬 **Clarify intent** — optionally answer targeted questions about features, layout, color and mood.
3. 📐 **Approve the blueprint** — review the design direction before implementation starts.
4. 🏗️ **Build in the local sandbox** — LiorUI writes files, installs dependencies, starts the live preview and verifies the build.
5. 🔁 **Iterate through conversation** — add pages, refine interactions, switch visual direction, or edit one selected element.
6. 🎨 **Extract and reuse styles** — save design languages as presets for future prototypes.
7. 📦 **Inspect and export** — review source, capture thumbnails, restore snapshots, export the project.

<p align="center"><img src="assets/readme/divider.svg" width="100%" alt="" /></p>

## 🔐 Privacy: what leaves your machine

- Project files, chat history, previews and snapshots are stored **locally**.
- The app does not require an account.
- Network requests go only to the **model provider you configure** (and to catalog/skill sources only when you open them).
- With **Ollama**, generation can run fully offline on your own hardware.

## 💰 What it costs

The app is free. You pay your model provider directly, at their rates:

| Setup | Cost |
| --- | --- |
| LiorUI (all platforms, all features) | **$0** |
| DeepSeek / OpenAI / compatible API | usage-based, billed by your provider |
| Ollama on your own machine | **$0** |

## ❓ FAQ

<details>
<summary><b>Is LiorUI open source?</b></summary>

No. LiorUI is **free closed-source software** distributed as prebuilt binaries under its [EULA](LICENSE). Issues, bug reports and feature requests are welcome here; source code is not published.
</details>

<details>
<summary><b>Do I need an API key?</b></summary>

Yes for cloud models — bring an OpenAI, DeepSeek or any OpenAI-compatible key. Or install [Ollama](https://ollama.com) and use a local model with no key at all.
</details>

<details>
<summary><b>macOS says "LiorUI is damaged and can't be opened"</b></summary>

The build is not notarized yet. Install through Homebrew (recommended), or run `xattr -cr /Applications/LiorUI.app` after copying the app into `/Applications`. Apple notarization is on the roadmap — see [RELEASING.md](docs/RELEASING.md).
</details>

<details>
<summary><b>Windows shows a SmartScreen warning</b></summary>

Click **More info → Run anyway**. The binaries are not Authenticode-signed yet; verify the SHA-256 against `SHA256SUMS.txt` on the release page if you want certainty.
</details>

<details>
<summary><b>Can I use the generated code commercially?</b></summary>

Yes. The prototype and its source belong to you — it is a normal React / Next.js / Expo project in your own folder.
</details>

<details>
<summary><b>Does it work offline?</b></summary>

With a local Ollama model, generation runs without internet access. Exporting, previews and build verification are local too.
</details>

<details>
<summary><b>Something is broken / I have a feature request</b></summary>

Open an issue with the [bug report](https://github.com/blue-idea/liorui/issues/new?template=bug_report.yml) or [feature request](https://github.com/blue-idea/liorui/issues/new?template=feature_request.yml) template. Include your OS, LiorUI version and, if possible, the project log.
</details>

<p align="center"><img src="assets/readme/divider.svg" width="100%" alt="" /></p>

## 🗺 Roadmap

- ✅ **v0.2** — local edit mode, style center, time machine, MCP tool catalog
- 🔜 **v0.3** — Apple notarization + Windows code signing, in-app update check
- 🔜 **v0.3** — broader model presets (Kimi, GLM, Qwen, OpenRouter) and one-click provider presets
- 🔜 **v0.4** — project templates gallery, screenshot-to-multi-page flows
- 💭 **Later** — team sharing without a cloud workspace, Figma import, plugin API

Priorities are driven by issues and 👍 reactions — [open one](https://github.com/blue-idea/liorui/issues/new/choose) if something matters to you.

## 💬 Community

- **[GitHub Discussions](https://github.com/blue-idea/liorui/discussions)** — show your prototypes, ask questions, vote on ideas
- **[Issues](https://github.com/blue-idea/liorui/issues)** — reproducible bugs and feature requests
- **[Linux.do](https://linux.do/)**

## ⭐ If LiorUI saves you a subscription

Star the repo — it is the only distribution channel a free app has. Every star puts it in front of the next person searching for a v0 / Stitch / Figma Make alternative.

<p align="center">

<a href="https://github.com/blue-idea/liorui/stargazers"><img src="https://img.shields.io/github/stars/blue-idea/liorui?style=social" alt="Star LiorUI" /></a>

</p>

## 📄 License

LiorUI is free of charge. Official prebuilt binaries are licensed under the [LiorUI End User License Agreement](LICENSE) — free for personal and internal business use; no redistribution, reverse engineering or resale.

<p align="center"><img src="assets/readme/divider.svg" width="100%" alt="" /></p>

<p align="center">
  Copyright © 2026 <strong>blue-idea</strong>. All rights reserved.
</p>
