<div align="center">

# 🪟 local-llm-chat-ui

**A portable Windows app that turns any `.gguf` model into an autonomous local browser agent — completely offline, with zero installs and no API keys.**

[![Version](https://img.shields.io/badge/version-v1.1.0-2ea44f?style=for-the-badge)](#)
[![Platform](https://img.shields.io/badge/Windows%2010%2F11-x64-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://www.microsoft.com/windows)
[![Agent](https://img.shields.io/badge/Browser-Agent-blue?style=for-the-badge)](#-agent-capabilities)
[![Offline](https://img.shields.io/badge/Offline-100%25-green?style=for-the-badge)](#-privacy)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE.txt)

[Quick Start](#-quick-start) · [v1.1.0 Update](#-whats-new-in-v110) · [Capabilities](#-agent-capabilities) · [Benchmarks](#-real-world-benchmark-rtx-3060-12gb)

</div>

---

## What this is

A **single portable Windows executable** that launches an autonomous AI agent right in your web browser. 

**Version 1.1.0 is a major update:** we completely redesigned the interface and shifted the core concept from a simple chat window to a fully-fledged **AI Agent**. It can process multi-step instructions, maintain complex contexts, and execute tasks dynamically. 

You launch the `.exe`, pick a `.gguf` model file, and a powerful browser-based workspace opens. There is **no installer and no default model**. You bring your own weights, and the agent brings the capabilities.

> [!NOTE]
> Windows 10 22H2+ / Windows 11, **x64 only**. ARM64 is not supported.

---

## 🚀 What's new in v1.1.0

- **🧠 Complete Agent Architecture:** The system is no longer just a chat. It now operates as an agent capable of executing complex, multi-turn tasks.
- **🎨 Fully Redesigned UI:** A brand-new interface built from the ground up for agentic workflows, tool usage, and better readability.
- **⚙️ Advanced Control Panel:** Easily manage agent behavior with new sliders, presets (*Creative*, *Precise*, *Code*), and improved parameter handling.
- **📊 Live Agent Telemetry:** Watch the agent think and act with real-time token generation stats (tok/s) and latency tracking.

---

## 📦 The files (v1.1.0)

| File | Required | What it does |
|---|---:|---|
| `llm-win1.1.exe` | ✅ | Main program — runs the agent server and opens the browser workspace |
| `gup.xml` | ✅ | Configuration file — stores agent behaviors, generation settings, and UI preferences |
| `libcurl.dll` | ✅ | HTTP transport. Must sit next to the `.exe`; the program will not start without it |

---

## 🚀 Quick Start

1. Drop these three files into any folder:
   - `llm-win1.1.exe`
   - `gup.xml`
   - `libcurl.dll`
2. Double-click `llm-win1.1.exe`.
3. Select your `.gguf` model file.
4. Your browser opens automatically to the new Agent Workspace.
5. Give the agent a task or start chatting.

There is no installation step. No command line, no config files to write by hand, no accounts. 

> [!IMPORTANT]
> All three files must stay **in the same folder**. The `.exe` will not start without `libcurl.dll` next to it, and it needs `gup.xml` to load your settings.

---

## 🤖 Agent Capabilities

The new interface is built for active AI agents, not just passive chatting:

- **Autonomous Task Execution:** The agent can process multi-step instructions and run tools directly in the browser.
- **Advanced Parameter Control:** Fine-tune the agent's behavior with live sliders (Temperature, Top-P, Top-K, Context, Seed).
- **System Prompting & Personas:** Define the agent's role, rules, and boundaries before it starts working.
- **Live Telemetry:** See exactly how the agent is performing with real-time tok/s and latency stats.
- **Local-First Architecture:** Everything happens on your machine. The browser UI communicates securely with the local server via `127.0.0.1`.

---

## 🔧 How it works

The program runs as two cooperating pieces on your own machine:

```text
┌─────────────────────────┐         ┌──────────────────────────┐
│  llm-win1.1.exe         │  HTTP   │  Your browser            │
│  (local HTTP server     │◄───────►│  (renders the agent UI,  │
│   on 127.0.0.1, runs    │localhost│  executes actions,       │
│   the model, serves UI) │         │  sends prompts)          │
└─────────────────────────┘         └──────────────────────────┘
              │
              ▼
       .gguf model file
       (loaded from disk)
```

- The `.exe` loads the model into RAM/VRAM, exposes a local HTTP API on `127.0.0.1`, and serves the agent interface to your browser.
- The browser runs the UI and sends/receives data via standard `fetch()` calls.
- **Nothing leaves the machine.** The server binds to loopback only.

---

## 🧠 Picking a model

You bring the model — the program doesn't download anything and ships with no default. Any **GGUF** file works, but size matters more than name. A rough guide to what your hardware can handle:

| Your GPU VRAM (or system RAM if CPU-only) | Comfortable model size (Q4_K_M) |
|---|---|
| 4 GB | 8B-9B |
| 8 GB | 14B-16B |
| 12 GB | 22B |
| 16 GB | 35B |
| 24 GB+ | up to 70B |

`Q4_K_M` is the usual sweet spot between quality and size for GGUF models.

> [!WARNING]
> The numbers above are **weights only**. Context and runtime overhead add roughly **15–20%**. If your model "almost fits" — it probably doesn't. Pick the next tier down.

### ⚡ Real-world benchmark: RTX 3060 12GB

Based on local testing on Windows 11 (llama.cpp backend), here is how the 12GB tier performs for agentic tasks:

| Model | Quantization | Gen Speed (tok/s) | Notes |
|---|---|---:|---|
| **Qwen-4B-35B-A3B** | Q4_K_M | **40** | MoE architecture. Incredible speed for a 35B parameter model. |
| **Qwen-FlashNext** | IQ3_XS | **25** | Ultra-compressed. Extremely small VRAM footprint. |

> 💡 *Why is a 35B model faster than a typical 14B dense model? It uses a Mixture of Experts (MoE) architecture. While it has 35B total parameters, it only activates ~3B per token, drastically reducing compute and memory bandwidth requirements.*

---

## 🔒 Privacy

- The HTTP server binds to **`127.0.0.1`** — nothing is exposed to your local network.
- No telemetry, no analytics, no "phone home".
- No accounts, no API keys, no cloud inference.

---

## 🧯 Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `libcurl.dll was not found` | DLL missing or blocked | Keep all files together; unblock the zip before extracting (Properties → Unblock) |
| `0xc000007b` on launch | 32-bit DLL next to 64-bit exe | Re-download the release; ensure the bundled `libcurl.dll` is the x64 one |
| Browser shows "site can't be reached" | Local server didn't start or port busy | Check the console window for the exact URL; close other programs on that port and retry |
| Agent gets stuck / loops | Model context too small | Increase context size in settings or switch to a larger model |
| Settings are not saving | `gup.xml` is missing or read-only | Ensure `gup.xml` is in the same folder and not marked as read-only |

---

## 📝 Changelog

### v1.1.0 — 2026-12-15
- **Major Update:** Completely changed the concept from a simple chat to an **AI Agent**.
- **New Interface:** Fully redesigned UI tailored for agentic workflows.
- Added better live telemetry (tok/s, latency) for agent actions.
- Improved settings panel with new presets and sliders.

### v1.0.0 — 2026-12-01
- Initial release
- Portable `.exe` + `gup.xml` + `libcurl.dll`
- Local browser-based Chat UI

---

## 📄 License

This project is released under the **MIT License** — see [LICENSE.txt](LICENSE.txt).

Bundled third-party component:
- `libcurl.dll` — [curl license](https://curl.se/docs/copyright.html), see [LICENSE-libcurl.txt](LICENSE-libcurl.txt)

<div align="center">

**If this agent saved you an evening of setup — ⭐ the repo.**

</div>

<!-- ================= SEO KEYWORDS ================= -->
**Tags:** ai-agent, browser-agent, autonomous-agent, local-llm, offline-llm, private-ai, secure-ai, on-device-ai, edge-ai, ai, artificial-intelligence, machine-learning, deep-learning, neural-network, generative-ai, genai, llm, large-language-models, chatgpt-alternative, ollama-alternative, lm-studio-alternative, localai, ai-assistant, ai-chat, chatbot, conversational-ai, text-generation, nlp, prompt-engineering, rag, embeddings, vector-database, quantization, gguf, ggml, llama-cpp, huggingface, mistral, llama, qwen, gemma, phi, transformers, inference, local-inference, cpu-inference, gpu-inference, cuda, vulkan, windows, windows-10, windows-11, portable, single-exe, offline, air-gapped, no-cloud, no-telemetry, privacy, privacy-first, self-hosted, local-first, web-ui, browser-based, libcurl.
<!-- ================================================= -->
