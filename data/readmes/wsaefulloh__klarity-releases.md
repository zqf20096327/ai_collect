<div align="center">
  <img src="assets/logo.png" alt="Klarity Logo" width="120" height="120" />
  <h1>Klarity</h1>
  <p><em>Don't overthink. That's my job.</em></p>

  <p>
    <a href="https://github.com/wsaefulloh/klarity-releases/releases">
      <img src="https://img.shields.io/github/v/release/wsaefulloh/klarity-releases?label=Release&color=c6ec3c&style=flat-square" alt="Latest Release" />
    </a>
    <img src="https://img.shields.io/badge/Platform-macOS%20%7C%20Windows-1e1f23?style=flat-square" alt="Platform: macOS & Windows" />
  </p>
</div>

**Klarity** is a local-first, pre-code desktop workspace for **macOS** and **Windows**. It turns raw requirements (text, PDF, Markdown, or Excel) and your local Git repository context into a structured **`requirement.md`** (with visual process flowcharts) and an actionable **`blueprint.md`** (with impact analysis, risk levels, effort estimation, and a step-by-step implementation plan) — before you touch a single line of code.

---

## Download & Installation

Download the latest installer for your OS from the [**Releases**](https://github.com/wsaefulloh/klarity-releases/releases) page:

- **macOS:** `.dmg` installer (drag `klarity.app` into **Applications**)
- **Windows:** `.exe` installer

### macOS First Launch Note
Because builds are currently unsigned, macOS Gatekeeper may warn that the app cannot be opened. After moving `klarity.app` to **Applications**, run this once in Terminal:

```bash
xattr -cr /Applications/klarity.app
```

> **Local-First Storage:** All projects, discussions, and revision history are stored locally in SQLite (`~/.klarity/klarity.db`). Your codebase never leaves your configured local AI provider.

---

## Prerequisites: Configure an AI Provider

Before creating your first specification, open **Settings** (gear icon in the top-right bar) and configure at least one AI provider:

| Provider | How to Connect |
| :--- | :--- |
| **Antigravity CLI (`agy`)** | Signed in locally; binary path is auto-detected (or set custom path & optional model). |
| **Claude Code CLI (`claude`)** | Signed in locally; binary path is auto-detected (or set custom path & optional model). |
| **Ollama** | Point to your local Ollama server (default `http://localhost:11434`) and choose a model (e.g. `qwen2.5-coder:7b`). |
| **OpenAI-Compatible Server** | Connect any local LLM server (LM Studio, vLLM, etc.) with Server URL, Model name, and optional API Key. |

Use the built-in **Test Connection** button in Settings to verify your setup. You can also adjust the **Request Timeout** (default `300s`, up to `1800s`) for large repositories.

---

## How to Use

Klarity follows a structured **4-step pre-code workflow**:

### 1. Create or Open a Project

Launch Klarity and click **New Project +** (or open an existing project from the sidebar).

- Enter a **Change Request / Feature title** (e.g. `Backend Features`).
- Select your **local project folder** (Git repository).
- Pick the target **Git branch** — Klarity automatically validates the branch status before starting.

> **Tip:** From the top bar, you can toggle **Light / Dark theme**, switch interface language between **English (`EN`)** and **Bahasa Indonesia (`ID`)**, enter fullscreen (`F11`), or open **Settings**.

![Klarity Home Screen](assets/1.png)

---

### 2. Add Your Requirement Description

Inside a discussion, provide context for what you want to build:

- **Write or paste** your requirement description directly into the text area.
- Optionally click **Upload File (PDF / .md / Excel)** to attach PRDs, specs, or spreadsheets (`.pdf`, `.md`, `.xlsx`, `.xls`, `.csv`).
- Click **Process Specification** to let Klarity scan your repository and draft `requirement.md` (you can click **Cancel** at any time while processing).

![Requirement Description Input](assets/2.png)

---

### 3. Review, Refine & Confirm `requirement.md`

Klarity generates a structured **Requirement Specification (`requirement.md`)** complete with a summary, objectives, and an auto-rendered **Mermaid Process Flowchart**.

- Switch between **Preview** and **Raw MD** tabs at any time.
- Use the **Chat with AI Agent** bar at the bottom to refine details, add edge cases, or update sections — each revision increments the document version (`v1`, `v2`, …).
- When everything looks right, click **Confirm Requirement →** to lock the requirements and trigger the technical impact analysis.

![Requirement Confirmation](assets/3.png)

---

### 4. Inspect Impact Analysis & Export `blueprint.md`

Klarity locks the confirmed requirements on the left and generates **`blueprint.md`** on the right, including:

- **Executive Summary & Effort Estimation** — Complexity & hours breakdown (`S`, `M`, `L`, `XL`) with total estimated effort.
- **Impact Analysis** — Auto-rendered Mermaid architecture/impact diagram plus affected files and risk badges (`HIGH`, `MEDIUM`, `LOW`).
- **Need to Confirmation & Implementation Plan** — Open questions and ordered, file-specific execution steps.

From here you can:
- **Refine `blueprint.md`** using the bottom AI Agent chat bar.
- Click **Rollback to Requirement** if you need to unlock and revise the original requirements.
- Click **Copy MD** or **Export .MD** to save the blueprint for pull requests, issue trackers, or handing off to your coding agent.

![Pre-Code Blueprint & Export](assets/4.png)

---

## Key Features

- **Visual Flowcharts (Mermaid):** Automatic theme-aware SVG flowcharts in both `requirement.md` and `blueprint.md`.
- **Rich Markdown Preview:** Responsive tables, automatic Risk badges (`HIGH` / `MEDIUM` / `LOW`), Complexity + Hour effort badges, and callout blocks.
- **Multi-Format Requirement Input:** Combine free-form text with `.pdf`, `.md`, `.xlsx`, `.xls`, and `.csv` attachments.
- **Git-Aware Workspace:** Local folder picker, branch detection, and pre-flight branch validation per discussion.
- **Versioned Revisions & Rollback:** Track `v1`, `v2`, … revisions via AI chat and safely roll back from Blueprint to Requirement when scope changes.
- **Bilingual & Theme-Ready:** Full **English (`EN`)** & **Bahasa Indonesia (`ID`)** UI with **Light** and **Dark** themes.

---

## Feedback & Bug Reports

Found a bug or have a feature suggestion? Please open an issue in the [**Issues**](https://github.com/wsaefulloh/klarity-releases/issues) tab.
