<div align="center">

<img src="assets/appicon.png" width="96" height="96" alt="LiorUI Logo" />

<h1>✨ LiorUI</h1>

<p>
  <strong>Code builds everything.</strong><br />
  A local-first desktop workspace for turning product ideas, design references, and multi-turn conversations into runnable prototypes.
</p>

<p>
  <a href="https://github.com/blue-idea/liorui/stargazers"><img src="https://img.shields.io/github/stars/blue-idea/liorui?style=for-the-badge&logo=github&color=FF6B4A&labelColor=1E293B" alt="GitHub Stars" /></a>
  <a href="https://github.com/blue-idea/liorui/releases"><img src="https://img.shields.io/github/v/release/blue-idea/liorui?style=for-the-badge&logo=rocket&color=EE2E7C&labelColor=1E293B" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/Platform-macOS%20%7C%20Windows%20%7C%20Linux-3B82F6?style=for-the-badge&logo=apple&logoColor=white&labelColor=1E293B" alt="Platforms" />
  <img src="https://img.shields.io/badge/Local--First-Privacy%20Safe-10B981?style=for-the-badge&logo=shield&logoColor=white&labelColor=1E293B" alt="Local-First" />
</p>

<p>
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/React_Native_&_Expo-4630EB?style=flat-square&logo=expo&logoColor=white" alt="React Native & Expo" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/MCP-Ecosystem-8B5CF6?style=flat-square&logo=sparkles&logoColor=white" alt="MCP Ecosystem" />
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
> 🌟 **Open Source Plan**: LiorUI is open-source software. To protect this from-scratch project in its early stages, source code is temporarily withheld. When GitHub stars reach **2k**, we will fully open-source all code and licensing. Currently available as free cross-platform desktop software.

## 🚀 Install

### 🍎 macOS — Homebrew (Recommended)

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

### 🪟 Windows & 🐧 Linux

Download the official Windows executable or Linux packages (`.deb`, `.rpm`, or binary) directly from [GitHub Releases](https://github.com/blue-idea/liorui/releases).

<p align="center"><img src="assets/readme/divider.svg" width="100%" alt="" /></p>

## 💡 Why LiorUI

LiorUI targets the stage of software creation where fast feedback matters most: describing an idea, aligning on product direction, generating a runnable prototype, and iterating continuously with code and live preview. It sits alongside rapid prototyping workflows like Google Stitch, Bolt.new, and v0, while keeping your project workspace and workflow local-first.

> [!TIP]
> LiorUI is **not a replacement for Claude Code, Cursor, or other coding agents**. It works as a complementary prototyping workspace for individuals and teams who want local project ownership, instant live preview, and a fast path from visual intent to editable code.

### 🧩 Supported Frameworks

LiorUI natively supports generating, previewing, and iterating on projects built with:

- ⚛️ **React** — Modern Web and Desktop prototypes powered by Vite, React, TypeScript, and Tailwind CSS.
- ▲ **Next.js** — Full-featured Web applications using Next.js App Router, React, TypeScript, and Tailwind CSS.
- 📱 **React Native** — Cross-platform Mobile App prototypes powered by Expo, React Native, NativeWind, and Expo Router.

### 🎬 Demo Video

https://github.com/user-attachments/assets/4066043f-35e4-4ec4-8117-682908a25bfd

![LiorUI Home: platform picker, style presets, and model selector](assets/readme/main.png)

*Start a Web, Desktop, or Mobile App prototype in one focused workspace with natural language prompts, style presets, and your own AI model providers.*

<p align="center"><img src="assets/readme/divider.svg" width="100%" alt="" /></p>

## ✨ Features & Visual Tour

### 📐 1. Blueprint Before Code & Live Interactive Preview

Before writing application code, LiorUI clarifies your product focus, first-screen priorities, visual tone, and interaction preferences through structured questions and drafts an architectural design blueprint. Once you review and approve the blueprint, LiorUI builds the prototype in your local workspace with live preview and source inspection side by side.

![Interactive workspace and live preview](assets/readme/build.png)

*Multi-turn clarification and blueprint approval on the left; live hot-reloading preview and code inspection on the right.*

### 🎯 2. Local Edit Mode & Element Inspector

There is no need to regenerate an entire page for small tweaks. Enable **Local Edit** in the live preview and click any element to inspect it. LiorUI locates the exact component file and line range (such as `src/app/page.tsx Lines 86-121`) and provides quick style controls alongside targeted natural-language edits.

![Local Edit Mode and Element Inspector](assets/readme/edit.png)

*Pinpoint exact component source ranges to adjust spacing, colors, radius, or submit scoped AI edits.*

### 🎨 3. Design & Style Center & Reference Extractor

#### 🖌️ Curated Industrial Design Presets
Built-in design system presets (such as Midnight Slate, Linear, Stripe, Supabase, Vercel, Airbnb, and Notion) categorized for Web, Mobile App, and Desktop with one-click global application.

![Design & Style Center presets](assets/readme/style.png)

*Browse and apply curated design system presets across platforms.*

#### 🔍 Style Reference Extractor
Enter well-known brand references or upload a design screenshot to extract color palettes, typography, border radii, and reusable style prompts.

![Style Reference Extractor](assets/readme/style2.png)

*Extract design tokens and reusable style prompts from brand keywords or reference screenshots.*

### 🔌 4. Component & Tool Catalog

Connect reusable UI components, tools, and MCP ecosystem integrations covering Google Stitch, Mobbin, Awwwards, Expo, shadcn/ui, Playwright, Magic UI, Remotion, Figma, and Lucide Icons.

![LiorUI Component & Tool Catalog](assets/readme/plugin.png)

*Connect reusable tools, MCP servers, and external component ecosystems.*

### ⏳ 5. Version Time Machine & Safe Snapshots

Every AI iteration automatically creates a local Git snapshot checkpoint. Use the Version Time Machine panel to inspect historical checkpoints, review file diffs, and safely roll back anytime.

![Version Time Machine](assets/readme/version.png)

*Automatic local snapshots let you track every change and roll back safely.*

### 🤖 6. Model Providers & Preferences

#### ⚙️ Flexible Model Provider Configuration
Configure OpenAI, DeepSeek, local Ollama, or any OpenAI-compatible API endpoint. Each provider supports independent Base URL, API Key, and Model Name settings with built-in connectivity testing.

![Model Provider Settings](assets/readme/llm.png)

*Configure cloud and local LLM providers with one-click connection checks.*

#### 🌐 Multilingual Interface
Switch between English, 简体中文, Español, Français, and more directly in Preferences.

![General Preferences and Language Settings](assets/readme/language.png)

*Switch application interface languages and workspace preferences.*

### 🏆 7. Prototype Showcase

Real prototype output generated with LiorUI, featuring cohesive typography, visual assets, and interactive card flows:

![Generated prototype showcase](assets/readme/project1.png)

*High-fidelity generated prototype example: PawHeart pet care platform.*

<details>
<summary><b>🖼️ Expand full-page screenshot</b></summary>

![Full-page generated prototype screenshot](assets/readme/project.png)

</details>

<p align="center"><img src="assets/readme/divider.svg" width="100%" alt="" /></p>

## ⚡ Core Capabilities

| Capability | Description |
| --- | --- |
| 🧩 **Multi-Framework Support** | Natively builds and previews **React**, **Next.js** (App Router), and **React Native** (Expo) projects across Web, Desktop, and Mobile Apps. |
| 🔒 **Local-First Workspace** | Project files, SQLite app state, chat history, previews, and version snapshots stay on your local machine. Remote requests are sent only to your configured model providers. |
| 🌐 **Localization** | Built-in multilingual UI and response localization, plus translated README documentation across 10 languages. |
| 🤖 **Custom Models & Providers** | Supports OpenAI, DeepSeek, local Ollama, and any OpenAI-compatible endpoint with independent Base URL, API Key, and model configuration. |
| 📐 **Blueprint Before Code** | Clarifies scope, layout, and visual direction, then generates a design blueprint for approval before generating project files. |
| 🧪 **Isolated Build Verification** | Runs generated projects locally and validates production builds in isolated temporary worktrees without polluting your workspace. |
| 🛠️ **Automated Self-Healing** | Runs TypeScript diagnostics and build checks, feeding actionable errors back into the repair loop before completion. |
| 🎯 **Local Edit & Scoped Redraw** | Click any element in the live preview to locate its source component and apply targeted edits without rewriting the whole page. |
| 💬 **Multi-Turn Iteration** | Advance projects incrementally with follow-up instructions, clarifications, and reference attachments. |
| 🎨 **Style Extraction & Presets** | Extract palettes, typography, radii, and reusable prompts from brands or screenshots and save them as presets. |
| 🧱 **Component-Driven Projects** | Start from curated templates and UI primitives, inspect rendered components, and extend with tools from the catalog. |
| 📦 **Live Preview & Export** | Preview Web, Desktop, and Mobile Apps, capture project thumbnails, inspect source files, export standalone ZIPs, and browse snapshots. |

<p align="center"><img src="assets/readme/divider.svg" width="100%" alt="" /></p>

## 🔄 Typical Workflow

1. 📝 **Describe your product.** Choose Web, Desktop, or App and describe your prototype in natural language.
2. 💬 **Clarify intent.** Optionally answer targeted questions about features, layout, color, and mood.
3. 📐 **Approve the blueprint.** Review the generated design direction before implementation starts.
4. 🏗️ **Build in the local sandbox.** LiorUI writes files, installs missing dependencies, starts the live preview, and verifies the build.
5. 🔁 **Iterate through conversation.** Add pages, refine interactions, switch visual direction, or edit a single selected element.
6. 🎨 **Extract and reuse styles.** Save design languages as presets for future prototypes.
7. 📦 **Inspect and export.** Review preview and source code, capture thumbnails, restore snapshots, or export your project.

<p align="center"><img src="assets/readme/divider.svg" width="100%" alt="" /></p>

## 🌍 Documentation Languages

English is the default documentation language. Switch languages using the links at the top of any README:

- 🇺🇸 [English](README.md)
- 🇨🇳 [中文](README.zh-CN.md)
- 🇪🇸 [Español](README.es.md)
- 🇧🇷 [Português](README.pt-BR.md)
- 🇫🇷 [Français](README.fr.md)
- 🇯🇵 [日本語](README.ja.md)
- 🇩🇪 [Deutsch](README.de.md)
- 🇰🇷 [한국어](README.ko.md)
- 🇸🇦 [العربية](README.ar.md)
- 🇮🇩 [Bahasa Indonesia](README.id.md)

## 💬 Feedback & Issues

Have a bug report or feature request? Please open an issue on [GitHub Issues](https://github.com/blue-idea/liorui/issues) using the provided issue templates.

## 📄 License

> [!NOTE]
> LiorUI is open-source software. However, to protect the rights of a project built from scratch, we have chosen not to open-source the code temporarily. When GitHub stars exceed **2k**, we will open all source code. Thank you for your understanding. It is currently available as free cross-platform desktop software. For specific terms and restrictions of official pre-compiled releases, please refer to [LICENSE](https://github.com/blue-idea/liorui/blob/main/LICENSE).

<p align="center"><img src="assets/readme/divider.svg" width="100%" alt="" /></p>

<p align="center">
  Copyright © 2026 <strong>blue-idea</strong>. All rights reserved.
</p>
