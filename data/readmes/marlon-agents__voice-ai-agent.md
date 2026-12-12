<div align="center">

# 🎙️ Vox — Voice AI Agent

**Autonomous Floating Voice AI Desktop Assistant for Windows**  
*Zero-latency pre-mapped app launching • Multi-step desktop automation • Natural neural voice • Gemini, Claude & Codex subscription support*

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://www.microsoft.com/windows)
[![License: MIT](https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge)](LICENSE)
[![AI Backends](https://img.shields.io/badge/AI-Gemini%20%7C%20Claude%20%7C%20Codex%20%7C%20Ollama-8B5CF6?style=for-the-badge)](#supported-ai-subscriptions--backends)

[Features](#-key-features) • [Architecture](#-architecture) • [Quick Start](#-quick-start) • [Voice Commands](#-example-voice-commands) • [AI Subscriptions](#-supported-ai-subscriptions--backends) • [Português](#-resumo-em-português)

</div>

---

## ✨ Key Features

- **🟣 Draggable Floating Voice Orb (`orb_ui.py`)**  
  Frameless, transparent, always-on-top desktop orb with real-time 60 FPS voice equalizer bars reacting to your microphone and speech. Drag freely anywhere on your screen (or across monitors) with your mouse.
- **⚡ Instant Pre-Mapped App Indexer (`app_indexer.py`)**  
  Automatically scans and indexes **all installed Windows applications** (Start Menu shortcuts, Desktop shortcuts, Microsoft Store/UWP apps via `Get-StartApps`, Registry `App Paths`, and native utilities) at setup time. Direct launch commands resolve in **< 3 ms** without waiting for an LLM.
- **🤖 Autonomous Multi-Step Desktop Agent (`agent_brain.py` + `desktop_actions.py`)**  
  Handles chained real-world workflows such as opening Microsoft Word, preparing a blank document, and typing accented UTF-8 text — or searching and immediately playing music/videos on YouTube, managing folders, closing apps, and controlling media/volume.
- **🗣️ Natural Neural Voice + Real-Time VAD (`voice_engine.py`)**  
  Powered by Microsoft Neural TTS (`edge-tts`) with local short-phrase caching and automatic microphone silence detection (`sounddevice` + `numpy`) for smooth conversational turn-taking.
- **🔑 Official AI Subscription Integration (`llm_providers.py`)**  
  Use your existing AI subscriptions directly via their official CLIs — **no API billing required** — or plug in local **Ollama** or API keys whenever you prefer.

---

## 🧠 Architecture

```mermaid
flowchart LR
    MIC["🎙️ Microphone + VAD"] --> STT["Speech Recognition"]
    STT --> BRAIN["Hybrid Agent Brain"]

    BRAIN -->|Direct command < 3ms| INDEX["Pre-Mapped App Index\n(data/apps_index.json)"]
    BRAIN -->|Multi-step / Reasoning| LLM["AI Planner\nGemini CLI • Claude CLI\nCodex CLI • Ollama • API"]

    INDEX --> EXEC["Windows Desktop Executor\nApps • Word Typing • YouTube • Media"]
    LLM --> EXEC
    EXEC --> TTS["🔊 Neural TTS + Floating Orb"]
```

---

## 🚀 Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/marlon-agents/voice-ai-agent.git
cd voice-ai-agent
```

### 2. One-click setup & app pre-mapping (Windows)

Run the installer script to install Python dependencies, pre-map all installed applications on your PC, create a Desktop shortcut, and launch the floating orb:

```bat
scripts\Instalar_e_Mapear.bat
```

Or run manually from a terminal:

```bash
pip install -r requirements.txt
python main.py --setup
python main.py
```

### 3. Using the Floating Orb

| Action | Gesture |
| :--- | :--- |
| **Move anywhere on screen** | Left-click & drag |
| **Speak a command / interrupt speech** | Short left-click |
| **Open control panel & settings** | Right-click or double-click |
| **Launch without console window** | Double-click `Iniciar_Assistente.vbs` or Desktop shortcut |

---

## 💬 Example Voice Commands

| Category | Voice Command Example | Execution Path |
| :--- | :--- | :--- |
| **Instant App Launch** | *"Abre o Chrome"* / *"Calculadora"* / *"VS Code"* | ⚡ `< 3 ms` pre-mapped index |
| **YouTube Music & Video** | *"Entra no navegador, vai no YouTube e toca Coldplay"* | ⚡ Direct auto-play lookup |
| **Autonomous Writing** | *"Abre o Word e escreve um texto sobre inteligência artificial"* | 🤖 Multi-step AI plan (`open_app` → `prepare_editor` → `type_text`) |
| **Quick Dictation** | *"Escreve reunião amanhã às 10 horas"* | ⚡ Instant UTF-8 paste |
| **Web Search & Folders** | *"Pesquisa previsão do tempo no Google"* / *"Abre a pasta Downloads"* | ⚡ Instant OS/browser action |
| **Media & App Control** | *"Pausa a música"* / *"Aumenta o volume"* / *"Fecha o Bloco de Notas"* | ⚡ Instant OS control |
| **Re-index Apps** | *"Mapeia os aplicativos"* | 🔄 Refreshes local app cache |

---

## 🔌 Supported AI Subscriptions & Backends

Right-click the floating orb to switch providers or connect your official subscription CLI in one click:

| Provider | Authentication | Notes |
| :--- | :--- | :--- |
| **Gemini CLI** (`@google/gemini-cli`) | Official Google Account OAuth | Uses your Google / Gemini subscription |
| **Claude CLI** (`claude`) | Official Anthropic OAuth | Uses your Claude Pro / Max subscription |
| **Codex CLI** (`codex`) | Official OpenAI OAuth | Uses your ChatGPT Plus / Pro subscription |
| **Ollama** (`ollama`) | 100% Local | Free offline local models |
| **Gemini API / OpenAI API** | Optional API Key | Supported via `GEMINI_API_KEY` / `OPENAI_API_KEY` |

---

## 📁 Project Structure

```text
voice-ai-agent/
├── vox/
│   ├── __init__.py          # Package metadata
│   ├── config.py            # Persistent configuration & voice/provider presets
│   ├── app_indexer.py       # Pre-mapped Windows app scanner & <3ms fuzzy search
│   ├── desktop_actions.py   # Autonomous Windows executor (apps, Word, YouTube, media)
│   ├── llm_providers.py     # Unified connector for Gemini/Claude/Codex CLIs, Ollama & APIs
│   ├── agent_brain.py       # Hybrid router (instant fast-path + multi-step AI planner)
│   ├── voice_engine.py      # Real-time mic VAD, STT, and cached Neural TTS playback
│   └── orb_ui.py            # Frameless transparent draggable floating orb & control panel
├── scripts/
│   ├── Instalar_e_Mapear.bat
│   └── Criar_Atalho_Desktop.ps1
├── tests/
│   └── test_core.py         # Unit tests for indexing, routing, and JSON planning
├── data/
│   └── .gitkeep             # Local runtime index, config, and TTS cache (gitignored)
├── main.py                  # Application entrypoint
├── Iniciar_Assistente.vbs   # Console-free Windows launcher
├── requirements.txt
└── LICENSE
```

---

## 🧪 Running Tests

```bash
python -m unittest discover -s tests -v
```

---

## 🇧🇷 Resumo em Português

O **Vox (`voice-ai-agent`)** é um agente de IA assistente pessoal por voz para Windows com:
- **Orbe de voz flutuante e móvel** por toda a tela (arraste com o mouse para onde quiser).
- **Mapeamento antecipado de aplicativos** na instalação para abrir programas instantaneamente sem atraso.
- **Automação autônoma** (ex.: abrir o Word e escrever um texto, abrir o navegador e tocar uma música no YouTube, abrir pastas, fechar apps e controlar volume/mídia).
- **Integração com assinaturas oficiais** via CLIs de **Gemini**, **Claude** e **Codex**, além de **Ollama local**.

Execute `scripts\Instalar_e_Mapear.bat` para instalar, mapear todos os aplicativos do PC e criar o atalho na Área de Trabalho.

---

<div align="center">
Made with ❤️ by <a href="https://github.com/marlon-agents">Marlon Ferreira</a> • Licensed under the <a href="LICENSE">MIT License</a>
</div>
