# LiorUI — AI UI generator for local-first prototyping

> **Code builds everything.** LiorUI is a local-first **AI UI generator** that turns a prompt, a screenshot or a design reference into a **runnable, editable React / Next.js / Expo project** — on your own machine, with your own model key. It is a free desktop **v0 alternative**, **Google Stitch alternative** and **Figma Make alternative**, and a local-first option if you are looking for a **Lovable, Bolt or Replit alternative** that keeps the project in your own folder.

[English](README.md) · [中文](README.zh-CN.md) · [Español](README.es.md) · [Português](README.pt-BR.md) · [Français](README.fr.md) · [日本語](README.ja.md) · [Deutsch](README.de.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [Bahasa Indonesia](README.id.md)

> 🌟 **Open-source roadmap**: LiorUI is free, cross-platform desktop software today, and the source is not public yet. The plan is to release the full source and licence once the project reaches **2k GitHub stars**.

## Install

### macOS — Homebrew (Recommended)

LiorUI is distributed via Homebrew Cask. Open Terminal and run:

```bash
brew update
brew install --cask blue-idea/tap/liorui
```

To upgrade an existing installation:

```bash
brew update
brew upgrade --cask liorui
```

To uninstall:

```bash
brew uninstall --cask liorui
```

If Homebrew is not installed yet, follow the [official Homebrew installation guide](https://brew.sh/) first, then run the commands above. Homebrew installs `LiorUI.app` into `/Applications` so you can launch it directly.

### macOS — Direct Release Download

Download the latest [`LiorUI.dmg`](https://github.com/blue-idea/liorui/releases) from [GitHub Releases](https://github.com/blue-idea/liorui/releases) and drag `LiorUI.app` into `/Applications`. If macOS Gatekeeper blocks the first launch due to the quarantine attribute, run:

```bash
xattr -dr com.apple.quarantine /Applications/LiorUI.app
```

You can also use the one-line installer script, which downloads the latest official release and installs it into `/Applications`:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/blue-idea/liorui/main/scripts/install-mac.sh)"
```

### Windows & Linux

Download the official Windows executable or Linux packages (`.deb`, `.rpm`, or binary) directly from [GitHub Releases](https://github.com/blue-idea/liorui/releases).

## Why LiorUI

LiorUI targets the stage of software creation where fast feedback matters most: describing an idea, aligning on product direction, generating a runnable prototype, and iterating continuously with code and live preview. It sits alongside rapid prototyping workflows like Google Stitch, Bolt.new, and v0, while keeping your project workspace and workflow local-first.

LiorUI is **not a replacement for Claude Code, Cursor, or other coding agents**. It works as a complementary prototyping workspace for individuals and teams who want local project ownership, instant live preview, and a fast path from visual intent to editable code.

### How LiorUI compares

| | v0 | Google Stitch | Figma Make | Lovable / Bolt | LiorUI |
|---|---|---|---|---|---|
| **Runs in** | Browser | Browser | Browser (inside Figma) | Browser (cloud sandbox) | Desktop app |
| **Who pays for the model** | Your v0 plan | Google account | Your Figma plan | Platform subscription | Your own API key (or local Ollama) |
| **What you get out** | Cloud project + code export | UI designs + code export | Code / design inside Figma | Hosted project, GitHub sync | A normal React / Next.js / Expo folder on disk |
| **Project ownership** | Platform account | Platform account | Figma file | Their servers (sync optional) | Your filesystem, from the first line |
| **Editing after generation** | Prompt again, or edit the code | Prompt again | Prompt again, edit in Figma | Prompt again, or edit the repo | Click an element in the preview → jump to its component file and line, edit only that scope |

The last row is the design difference: LiorUI treats a follow-up change as a **scoped edit**, not a full regeneration, so the third iteration does not quietly undo the first two.

*Qualitative comparison as of 2026-12; check each vendor's own documentation for current plans and limits.*

### Supported Frameworks

LiorUI natively supports generating, previewing, and iterating on projects built with:

- **React** — Modern Web and Desktop prototypes powered by Vite, React, TypeScript, and Tailwind CSS.
- **Next.js** — Full-featured Web applications using Next.js App Router, React, TypeScript, and Tailwind CSS.
- **React Native** — Cross-platform Mobile App prototypes powered by Expo, React Native, NativeWind, and Expo Router.

### Demo Video

https://github.com/user-attachments/assets/4066043f-35e4-4ec4-8117-682908a25bfd

![LiorUI Home: platform picker, style presets, and model selector](assets/readme/main.png)

*Start a Web, Desktop, or Mobile App prototype in one focused workspace with natural language prompts, style presets, and your own AI model providers.*

## Features & Visual Tour

### 1. Blueprint Before Code & Live Interactive Preview

Before writing application code, LiorUI clarifies your product focus, first-screen priorities, visual tone, and interaction preferences through structured questions and drafts an architectural design blueprint. Once you review and approve the blueprint, LiorUI builds the prototype in your local workspace with live preview and source inspection side by side.

![Interactive workspace and live preview](assets/readme/build.png)

*Multi-turn clarification and blueprint approval on the left; live hot-reloading preview and code inspection on the right.*

### 2. Local Edit Mode & Element Inspector

There is no need to regenerate an entire page for small tweaks. Enable **Local Edit** in the live preview and click any element to inspect it. LiorUI locates the exact component file and line range (such as `src/app/page.tsx Lines 86-121`) and provides quick style controls alongside targeted natural-language edits.

![Local Edit Mode and Element Inspector](assets/readme/edit.png)

*Pinpoint exact component source ranges to adjust spacing, colors, radius, or submit scoped AI edits.*

### 3. Design & Style Center & Reference Extractor

#### Curated Industrial Design Presets
Built-in design system presets (such as Midnight Slate, Linear, Stripe, Supabase, Vercel, Airbnb, and Notion) categorized for Web, Mobile App, and Desktop with one-click global application.

![Design & Style Center presets](assets/readme/style.png)

*Browse and apply curated design system presets across platforms.*

#### Style Reference Extractor
Enter well-known brand references or upload a design screenshot to extract color palettes, typography, border radii, and reusable style prompts.

![Style Reference Extractor](assets/readme/style2.png)

*Extract design tokens and reusable style prompts from brand keywords or reference screenshots.*

### 4. Component & Tool Catalog

Connect reusable UI components, tools, and MCP ecosystem integrations covering Google Stitch, Mobbin, Awwwards, Expo, shadcn/ui, Playwright, Magic UI, Remotion, Figma, and Lucide Icons.

![LiorUI Component & Tool Catalog](assets/readme/plugin.png)

*Connect reusable tools, MCP servers, and external component ecosystems.*

### 5. Version Time Machine & Safe Snapshots

Every AI iteration automatically creates a local Git snapshot checkpoint. Use the Version Time Machine panel to inspect historical checkpoints, review file diffs, and safely roll back anytime.

![Version Time Machine](assets/readme/version.png)

*Automatic local snapshots let you track every change and roll back safely.*

### 6. Model Providers & Preferences

#### Flexible Model Provider Configuration
Configure OpenAI, DeepSeek, local Ollama, or any OpenAI-compatible API endpoint. Each provider supports independent Base URL, API Key, and Model Name settings with built-in connectivity testing.

![Model Provider Settings](assets/readme/llm.png)

*Configure cloud and local LLM providers with one-click connection checks.*

#### Multilingual Interface
Switch between English, 简体中文, Español, Français, and more directly in Preferences.

![General Preferences and Language Settings](assets/readme/language.png)

*Switch application interface languages and workspace preferences.*

### 7. Prototype Showcase

Real prototype output generated with LiorUI, featuring cohesive typography, visual assets, and interactive card flows:

![Generated prototype showcase](assets/readme/project1.png)

*High-fidelity generated prototype example: PawHeart pet care platform.*

<details>
<summary><b>Expand full-page screenshot</b></summary>

![Full-page generated prototype screenshot](assets/readme/project.png)

</details>

## Core Capabilities

| Capability | Description |
| --- | --- |
| **Multi-Framework Support** | Natively builds and previews **React**, **Next.js** (App Router), and **React Native** (Expo) projects across Web, Desktop, and Mobile Apps. |
| **Local-First Workspace** | Project files, SQLite app state, chat history, previews, and version snapshots stay on your local machine. Remote requests are sent only to your configured model providers. |
| **Localization** | Built-in multilingual UI and response localization, plus translated README documentation across 10 languages. |
| **Custom Models & Providers** | Supports OpenAI, DeepSeek, local Ollama, and any OpenAI-compatible endpoint with independent Base URL, API Key, and model configuration. |
| **Blueprint Before Code** | Clarifies scope, layout, and visual direction, then generates a design blueprint for approval before generating project files. |
| **Isolated Build Verification** | Runs generated projects locally and validates production builds in isolated temporary worktrees without polluting your workspace. |
| **Automated Self-Healing** | Runs TypeScript diagnostics and build checks, feeding actionable errors back into the repair loop before completion. |
| **Local Edit & Scoped Redraw** | Click any element in the live preview to locate its source component and apply targeted edits without rewriting the whole page. |
| **Multi-Turn Iteration** | Advance projects incrementally with follow-up instructions, clarifications, and reference attachments. |
| **Style Extraction & Presets** | Extract palettes, typography, radii, and reusable prompts from brands or screenshots and save them as presets. |
| **Component-Driven Projects** | Start from curated templates and UI primitives, inspect rendered components, and extend with tools from the catalog. |
| **Live Preview & Export** | Preview Web, Desktop, and Mobile Apps, capture project thumbnails, inspect source files, export standalone ZIPs, and browse snapshots. |

## Typical Workflow

1. **Describe your product.** Choose Web, Desktop, or App and describe your prototype in natural language.
2. **Clarify intent.** Optionally answer targeted questions about features, layout, color, and mood.
3. **Approve the blueprint.** Review the generated design direction before implementation starts.
4. **Build in the local sandbox.** LiorUI writes files, installs missing dependencies, starts the live preview, and verifies the build.
5. **Iterate through conversation.** Add pages, refine interactions, switch visual direction, or edit a single selected element.
6. **Extract and reuse styles.** Save design languages as presets for future prototypes.
7. **Inspect and export.** Review preview and source code, capture thumbnails, restore snapshots, or export your project.

## Documentation Languages

English is the default documentation language. Switch languages using the links at the top of any README:

- [English](README.md)
- [中文](README.zh-CN.md)
- [Español](README.es.md)
- [Português](README.pt-BR.md)
- [Français](README.fr.md)
- [日本語](README.ja.md)
- [Deutsch](README.de.md)
- [한국어](README.ko.md)
- [العربية](README.ar.md)
- [Bahasa Indonesia](README.id.md)

## Feedback & Issues

Have a bug report or feature request? Please open an issue on [GitHub Issues](https://github.com/blue-idea/liorui/issues) using the provided issue templates.

## License

LiorUI is open-source software. However, to protect the rights of a project built from scratch, we have chosen not to open-source the code temporarily. When GitHub stars exceed 2k, we will open all source code. Thank you for your understanding. It is currently available as free cross-platform desktop software. For specific terms and restrictions of official pre-compiled releases, please refer to [LICENSE](https://github.com/blue-idea/liorui/blob/main/LICENSE). Copyright (c) 2026 blue-idea. All rights reserved.
