<div align="center">
  <a href="https://youtu.be/e_Aj5m0U0Y4">
    <img src="https://img.youtube.com/vi/e_Aj5m0U0Y4/0.jpg" alt="OpenSky vs OpenAI Skydive: $0 Local AI Takes Over Your Windows PC in 309ms!">
  </a>
  <h3>📺 <a href="https://youtu.be/e_Aj5m0U0Y4">Watch the full tutorial on YouTube</a></h3>
</div>

# OpenSky: Multi-Model Desktop Agent

![License](https://img.shields.io/badge/License-MIT-38BDF8?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows%20x64%20%7C%20macOS%20%7C%20Linux-34D399?style=flat-square)
![Local Vision](https://img.shields.io/badge/Local%20Vision-Qwen3--VL%202B-FFD400?style=flat-square)
![Voice Bypass](https://img.shields.io/badge/Voice%20Bypass-309ms%20Whisper-38BDF8?style=flat-square)

> **OpenSky** (`saadkamal/opensky`) is an MIT-licensed desktop AI agent for Windows, macOS, and Linux that executes simple voice commands locally via Whisper without waking a vision model, while letting you swap visual reasoning freely across Ollama, ChatGPT Codex, Gemini Live, and OpenRouter.

---

## 📊 Production Test Workflows

| Workflow | Capability Tested | Input Artifact | Expected Deliverable |
| :--- | :--- | :--- | :--- |
| Visual Bug Detective | Spots broken KPI math and visual defects | Synthetic business dashboard with wrong totals | Structured QA audit report with severity fixes |
| Voice vs Vision Timer | Measures fast local voice bypass against vision | Ten everyday desktop actions to time live | Latency split chart and timing comparison table |
| Live Screen Watcher | Skips static frames and catches sudden alerts | System health screen that flips to warning | Frame diff visual and timestamped incident log |

---

## ⚡ Quick Start (Windows PowerShell)

### Option 1: Gemini 4 Live (Fast Cloud Setup via Google AI Studio)
1. Visit [Google AI Studio](https://aistudio.google.com/) and create a free API key.
2. Download and launch OpenSky Windows x64 from [OpenSky Releases](https://github.com/saadkamal/opensky/releases).
3. Open **Settings → Connection → Gemini Live**, paste your AI Studio API key, and save.

### Option 2: Local Ollama (`qwen3-vl:2b-instruct`, Air-Gapped)
Run this single PowerShell block to pull the 4GB-friendly local vision model, verify Ollama on port `11434`, and open the OpenSky Windows release page:

```powershell
ollama pull qwen3-vl:2b-instruct
Invoke-RestMethod http://localhost:11434/api/tags

Start-Process "https://github.com/saadkamal/opensky/releases"
```

### 🛠️ OpenSky Installation & Setup Prompt
After selecting either **Gemini Live** (Option 1) or **Ollama** (`qwen3-vl:2b-instruct` on `127.0.0.1:11434`, Option 2) in **Settings → Connection**, paste this verification prompt:

```text
Point to the active file tab on my current screen and show a banner
```

---

## 🧪 Agent Test Prompts (2 Phases)

### Phase 1: Open Local Fixtures & Baseline Check
Open the local test pages in your browser and verify OpenSky's zero-token command routing before running visual audits:

```text
Check the current screen, scroll down once, and confirm the page title without taking a new vision screenshot for the scroll step.
```

### Phase 2: Live OpenSky Desktop Agent Tests

#### 1. Visual Bug Detective (QA Dashboard Audit)
With `inputs/qa_dashboard.html` visible on screen, send this prompt to OpenSky:

```text
Inspect current screen dashboard as a QA engineer. Identify every inconsistent metric, wrong math total, suspicious trend, and visual defect. Assign each issue a severity level, show observed vs. expected values, and format the findings as direct banners on screen.
```

#### 2. Command-vs-Vision Latency Split Profiler
```text
Inspect the current screen and tell me whether this task—or a simple action like opening Calculator—should run on local Ollama or a cloud model based on complexity and privacy.
```

#### 3. Screen-Delta Incident Watcher
Open `inputs/live_incident_monitor.html` in your browser, then trigger the **Simulate incident** button mid-session:

```text
Read every live metric on the current screen dashboard (Node Status, Core Temperature, GPU/CPU Load, Memory Used, API Latency, Error Rate), describe the yellow vs. blue trend lines relative to the dashed 80°C threshold, quote the latest Live Event Stream entry, and display each check as a separate status banner on screen.
```

---

## 🌟 Practical Use Cases

- 🛡️ **Air-Gapped UI Auditing:** Inspect internal dashboards and sensitive support screens through local Ollama without sending screenshots to cloud servers.
- ⚡ **Zero-Token Voice Navigation:** Scroll pages, switch windows, and launch apps in ~309 ms using local Whisper without paying VLM latency.
- 📊 **Multi-Model Accuracy Benchmarking:** Compare `qwen3-vl:2b-instruct`, `gemma3:4b`, and Gemini Live against identical on-screen targets.
- 🩺 **Live Incident & Dialog Watching:** Catch sudden warning banners or unexpected modal popups using screenshot freshness checks.
- 🎙️ **Hands-Free Coding Companion:** Trigger quick editor scrolls and terminal checks by voice while working inside your IDE.

---

## 🗺️ Future Feature Roadmap

- 🔒 **Code-Level Pre-Click Firewall:** Add a deterministic risk scorer before executing destructive clicks like Delete, Format, or Send.
- 🧪 **Built-In Dry-Run Practice Mode:** Highlight predicted click coordinates on screen without triggering real OS mouse events.
- 🪟 **Windows UI Automation Hybrid:** Combine native Windows accessibility bounding boxes with local VLM fallback for higher click precision.
- 📉 **Automated Frame-Delta Dashboard:** Export real-time pixel-diff skip rates and VRAM usage directly from the desktop tray.

---

**Keywords:** `chatgpt computer use`, `chatgpt skydive`, `openai skydive`, `skydive chatgpt`, `opensky ai`, `opensky review`, `desktop ai agent`, `ai computer use`, `openai computer use`, `freefall github`, `opensky vs freefall`, `skydive alternative`, `ai mouse control`, `free skydive alternative`, `opensky tutorial`, `opensky setup`, `opensky demo`, `open source skydive`

