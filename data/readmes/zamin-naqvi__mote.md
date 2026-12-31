<div align="center">

<img src="docs/logo.png" width="80" alt="Mote logo">

# Mote

**A private AI app for Windows and Linux that runs entirely on your PC.**
Chat, study and code with local models, ask about images, talk with your voice, and create pictures and speech, all offline.

[![Download](https://img.shields.io/github/v/release/zamin-naqvi/mote?label=Download&style=for-the-badge&color=7c3aed)](https://github.com/zamin-naqvi/mote/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/zamin-naqvi/mote/total?style=for-the-badge&color=2563eb)](https://github.com/zamin-naqvi/mote/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-16a34a?style=for-the-badge)](LICENSE.md)
[![Windows 10/11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4?style=for-the-badge&logo=windows)](#install)
[![Linux x64](https://img.shields.io/badge/Linux-x64-f59e0b?style=for-the-badge&logo=linux&logoColor=white)](#linux)

**[Privacy policy](PRIVACY.md)** · **[Terms of use](TERMS.md)** · **[Security](SECURITY.md)** · **[Third-party notices](THIRD_PARTY_NOTICES.md)** · **[Contributing](CONTRIBUTING.md)**

<img src="docs/demo.gif" width="760" alt="Mote streaming a Markdown answer with math, a code block and a table">

</div>

## Why Mote

- **Your data never leaves your PC.** No account, no cloud, no telemetry from Mote. Offline mode is on by default.
- **Fast on ordinary laptops.** Vulkan GPU acceleration works on Intel, AMD and NVIDIA graphics, with automatic fallback to the CPU.
- **Runs big models.** Mote fits models across GPU, RAM and disk and retries with safer settings instead of refusing. A 14 GB, 26B-parameter model runs on a laptop with integrated graphics.
- **More than chat.** Image understanding, voice input, Image studio and Voice studio are built in. No extra installs or Python.
- **One installer.** About 100 MB with every runtime included, no admin rights needed.

## Screenshots

| Chat with Markdown, math and code | Ask about an image |
| --- | --- |
| <img src="docs/screenshots/chat.png" alt="Chat reply with LaTeX math and a code block"> | <img src="docs/screenshots/vision.png" alt="Mote describing an attached image"> |
| **Image studio: styles, reference images, editing** | **Voice studio: natural speech** |
| <img src="docs/screenshots/image-studio.png" alt="Image studio with style chips and a generated picture"> | <img src="docs/screenshots/voice-studio.png" alt="Voice studio with a waveform player"> |
| **Model library with curated picks** | **Light theme** |
| <img src="docs/screenshots/library.png" alt="Model library showing vision models and how well they run on this PC"> | <img src="docs/screenshots/home-light.png" alt="Home screen in the light theme"> |

## Features

**Chat**
- Rich Markdown: tables, nested and task lists, callouts, math rendered with KaTeX, and code blocks with syntax colors, line numbers, wrap, copy and save.
- Smooth 60 fps streaming, and the model preloads while you type so replies start instantly.
- General, Code, Study (a patient tutor) and Write modes.
- Attach text and code files, edit and resend your last message, export chats to Markdown, temporary chats that are never saved.
- Collapsible thinking for reasoning models.

**Vision**
- Attach, paste or drop images and ask about them. Mote pairs a model with its vision projector (mmproj) automatically.

**Voice**
- Tap the mic or press Ctrl+M and speak. The built-in Whisper model transcribes on your PC, with voice commands such as "new chat", "send" and "stop".

**Image studio**
- Text to image with SD-Turbo, Z-Image Turbo, FLUX.1 schnell or Stable Diffusion 1.5.
- Style presets (photo, cinematic, anime, watercolor, 3D, pixel art and more), seeds, sizes and steps.
- Start from a reference image to edit or restyle it, with a slider for how much to change.

**Voice studio**
- Natural text to speech with Kokoro: 24 voices in US and UK English and Chinese, adjustable speed, save as WAV.

**Training**
- Text datasets: write, import (CSV, JSONL, JSON) or build them from your chats, label examples, and let a local model auto-label them or write missing answers.
- Instant teaching: switch on **Use in chats** and the model sees your closest examples with every message.
- Fine-tune small chat models on your PC with llama.cpp. The result is saved as a new model; the original is not changed.
- Images and video: add photos or videos (split into frames), draw boxes, auto-label with YOLOv8n or your own model, train YOLO on the CPU, and export it as PyTorch, ONNX or TorchScript. YOLO tools are a one-time 1 GB download.
- Speech: record clips or add audio and video files (split into 30-second clips), draft transcripts with Whisper, correct them, and fine-tune Whisper Tiny or Base on your voice. Mote measures the word error rate before and after, and the new model is used for voice input.

**Models**
- Curated, checksum-verified packs for chat, vision, image and voice, each labelled with how well it will run on your PC.
- Search all of Hugging Face for GGUF models, or drop in any `.gguf` file.
- Context windows up to 256K tokens with 8-bit or 4-bit KV cache.

## How Mote compares

<img src="docs/compare.svg" width="760" alt="Feature comparison between Mote, Ollama, LM Studio, Jan and GPT4All">

Comparison is based on each project's public documentation at the time of writing and may be out of date. Open an issue if something changed.

## Speed

<img src="docs/speed.svg" width="760" alt="Measured reply speed in tokens per second on an Intel laptop">

## Install

1. Download **`Mote-Setup-<version>-x64.exe`** from [Releases](https://github.com/zamin-naqvi/mote/releases/latest) and run it. A portable zip is there too.
2. Accept the terms on first launch.
3. Get a model: open **Model library**, allow downloads for a moment, and pick one. Or drag a `.gguf` file onto the window.

Mote needs Windows 10 or 11 (64-bit) and the Microsoft Edge WebView2 runtime, which Windows already includes.

### Linux

1. Download **`Mote-<version>-linux-x64.tar.gz`** from [Releases](https://github.com/zamin-naqvi/mote/releases/latest).
2. Unpack it and run `./install.sh` inside the `Mote` folder to add Mote to your app menu, or start `./mote` directly.

\\\ash
tar -xzf Mote-*-linux-x64.tar.gz && cd Mote && ./install.sh
\\\

It needs WebKitGTK 4.1 and GTK 3, which most desktops already have (Ubuntu 24.04+, Debian 13, Fedora 40+). If Mote does not start, install them, for example `sudo apt install libwebkit2gtk-4.1-0`. GPU acceleration uses Vulkan and falls back to the CPU. Chats and settings live in `~/.local/share/mote`.

### Which model should I use?

| Your PC | Good picks |
| --- | --- |
| 8 GB RAM | Qwen3 4B Instruct, Llama 3.2 3B (Q4_K_M) |
| 16 GB RAM | Qwen3 8B, Qwen3-VL 4B for images, Dolphin 3 8B |
| 32 GB RAM | Qwen3 30B A3B (a fast mixture-of-experts model), Gemma 3 12B |
| 64 GB+ or a big GPU | 70B models, or larger MoE models at Q4 |

Models with "A3B", "A22B" and similar in the name are mixture-of-experts models. They run much faster than their size suggests.

## Privacy and responsibility

Mote runs models on your computer and the developers never receive your data. Models are made and published by third parties; you choose what to download and you are responsible for how you use Mote and its output. Read the [Privacy policy](PRIVACY.md), [Terms of use](TERMS.md) and [Third-party notices](THIRD_PARTY_NOTICES.md). Report security problems privately as described in [SECURITY.md](SECURITY.md).

## Build from source

Requires Rust (stable, MSVC) on Windows 10 or 11.

``powershell
.\scripts\setup.ps1    # verified runtimes, Whisper model, a small starter model, release build
.\Mote\Mote.exe
cargo test --release   # unit tests; add -- --ignored for end-to-end tests that need models
.\scripts\release.ps1  # Windows installer and portable zip in .\dist (needs Inno Setup 6)
bash scripts/build-linux.sh   # Linux tarball, on Ubuntu 24.04 or WSL
``

## Star history

[![Star history chart](https://api.star-history.com/svg?repos=zamin-naqvi/mote&type=Date)](https://star-history.com/#zamin-naqvi/mote&Date)

## Credits

Built on [llama.cpp](https://github.com/ggml-org/llama.cpp), [whisper.cpp](https://github.com/ggml-org/whisper.cpp), [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp), [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) and [KaTeX](https://katex.org). Full list in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Mote is MIT licensed.
