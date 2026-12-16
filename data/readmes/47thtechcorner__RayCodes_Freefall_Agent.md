# Freefall: $0 Two-Brain OpenAI Skydive Alternative

![License: MIT](https://img.shields.io/badge/License-MIT-10B981?style=flat-square)
![Local Vision](https://img.shields.io/badge/Local_Vision-Qwen2.5--VL_3B-38BDF8?style=flat-square)
![Decider Speed](https://img.shields.io/badge/Decider_Gate-736ms-FFD400?style=flat-square)
![VRAM Footprint](https://img.shields.io/badge/VRAM_Footprint-2.4_GB-10B981?style=flat-square)

> **Freefall (`walidboulanouar/freefall`)** is an MIT-licensed, open-source voice and screen computer-use agent that splits fast safety checks from deep visual planning—giving Google Antigravity, Claude Code, and local Ollama models safe eyes on your screen without paying $100–$125/month for OpenAI Skydive.

---

## 📊 Production Test Workflows

| Workflow | Capability Tested | Input Artifact | Expected Deliverable |
| :--- | :--- | :--- | :--- |
| **Live IDE Screen Auditor** | Captures active editor window and explains every panel | Live Antigravity editor with open config and chat | Structured breakdown of visible panels and active files |
| **Explorer & Chrome Reddit Researcher** | Opens project folder then gathers community headlines in Chrome | Live Windows Explorer folder and Chrome search results | Interactive research brief summarizing top Reddit themes |
| **GitHub PR & Issue Triage** | Inspects open pull requests and issues in Chrome safely | Live Freefall GitHub pull requests and issue pages | Windows compatibility checklist and safe setup plan |

---

## Installation & Antigravity MCP Setup

```text
1. Install Ollama and download the local vision model: qwen2.5vl:3b (~2.4 GB).
2. Clone walidboulanouar/freefall and switch to the community Windows CLI branch (PR #62).
3. Create a Python 3.11+ virtual environment, install dependencies with mss and pillow, and run "freefall doctor" to verify.
4. Open your Antigravity MCP config (%USERPROFILE%\.gemini\config\mcp_config.json or .agents\mcp_config.json).
5. Add "freefall" pointing to the full path of .venv\Scripts\freefall.exe with args ["mcp"].
6. Restart Google Antigravity and enable "freefall" under Plugins -> Installed -> MCP Servers.
7. Point Ollama to http://localhost:11434/v1 with a 768x432 image cap for safe dry-run and screen-capture mode.
```

---

## Agent Review Prompt (Copy-Paste into Antigravity)

```text
Execute the following 3 tasks in 2 strict phases:

Phase 1 — Live Freefall Screen & UI Actions (complete all observations, mouse actions, and tab openings first):
1. Use freefall_observe to capture my active Antigravity IDE screen, noting every visible panel, open file, and chat state.
2. Use Freefall to open the Freefall Github folder in Windows File Explorer, inspect README.md to identify the target tool and its main alternative, then open Chrome and search that tool name plus "reddit" to capture all visible Reddit headlines.
3. Open a new Chrome tab to github.com/walidboulanouar/freefall Pull Requests and Issues, using freefall_observe and freefall_decide to inspect Windows PRs (#62, #41) and setup issues (#17, #18).

Phase 2 — Local Model Synthesis & Detailed Outputs (after Phase 1 finishes, generate all 3 deliverables):
1. Save the structured Antigravity IDE UI breakdown to outputs/1_live_screen_audit.md.
2. Save the interactive Explorer + Chrome Reddit headlines and themes brief to outputs/2_reddit_research_brief.html.
3. Save the Windows compatibility and setup readiness report to outputs/3_github_pr_triage.md.
```

---

## Practical Use Cases

- 🛡️ **Safe-by-Default UI Automation**: Preview exact click coordinates on screen before ever enabling live mouse control.
- 🩺 **Visual IDE Bug Triage**: Let coding agents like Google Antigravity, Claude Code, and Cursor see stack traces and UI layout glitches directly.
- ⚡ **Two-Brain Latency Optimization**: Filter out harmless or risky requests in 736ms with a tiny Decider before waking up a heavier Vision Planner.
- 📊 **Six-Clock Performance Profiling**: Pinpoint whether slow automation comes from screen capture, network transport, model inference, or app lag.
- 🔒 **Zero-Telemetry Local Control**: Keep private desktop screens and scrubbed replay logs 100% on your own machine with local Ollama models.

---

## Future Feature Roadmap

- 🪟 **Native Windows Mouse & Keyboard Channel**: Full merge of community PR #62 and #41 for out-of-the-box `--live` Windows input injection.
- 🎯 **Dexter-1 Pointer Handoff**: Seamless routing of tiny sub-24px icon clicks from `qwen2.5vl:3b` to the 0.8B Dexter-1 pointer specialist.
- 🎙️ **Low-Latency Voice Streaming**: Stabilizing the experimental `live_provider` audio-vision loop across local Ollama and Gemini backends.
- 📦 **Pre-Signed Windows & macOS Binaries**: One-click installer packages removing manual virtual environment setup friction.
