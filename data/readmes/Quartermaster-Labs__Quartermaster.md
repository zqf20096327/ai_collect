> [!IMPORTANT]
> **31 December 2026: GitHub has been hiding my account since 26 December for unknown reasons**, so my comments, including my answers to your issues, are invisible to everyone but me. I've asked GitHub Support to fix it. Quartermaster itself is fine: downloads and updates work as usual (only the 3D engine, TRELLIS.2, can't be installed for now). Until this is solved, please ask your questions [on GitLab](https://gitlab.com/quartermasterlabs-group/Quartermaster/-/work_items), where I can answer you. Important answers also go here.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/header-light.svg">
    <img alt="Quartermaster" src="docs/assets/header.svg" width="720">
  </picture>
</p>

<p align="center">
  <b>Run any model without tuning a single flag.</b><br>
  Chat, images, video, voice and music, all on one machine.
</p>

<p align="center">
  <a href="https://quartermasterlabs.dev/releases/"><img alt="Download" src="https://img.shields.io/badge/Download-Free%20%26%20open%20source-ff6a2b?style=for-the-badge&amp;labelColor=242425"></a>
  <a href="#quick-start"><img alt="Runs on Windows, Linux and macOS" src="https://img.shields.io/badge/Runs%20on-Windows%20%7C%20Linux%20%7C%20macOS-ff6a2b?style=for-the-badge&amp;labelColor=242425"></a>
  <a href="docs/gpu-memory.md"><img alt="GPU: NVIDIA, AMD or Intel" src="https://img.shields.io/badge/GPU-NVIDIA%20%7C%20AMD%20%7C%20Intel-ff6a2b?style=for-the-badge&amp;labelColor=242425"></a>
</p>

<p align="center">
  <a href="docs/http-api.md"><img alt="OpenAI and Anthropic API" src="https://img.shields.io/badge/API-OpenAI%20%2B%20Anthropic-ff6a2b?style=for-the-badge&amp;labelColor=242425"></a>
  <a href="docs/gpu-memory.md"><img alt="Launch flags are computed" src="https://img.shields.io/badge/Flags-Computed-ff6a2b?style=for-the-badge&amp;labelColor=242425"></a>
  <a href="#faq"><img alt="No telemetry" src="https://img.shields.io/badge/Telemetry-None-ff6a2b?style=for-the-badge&amp;labelColor=242425"></a>
  <a href="LICENSE.md"><img alt="MIT license" src="https://img.shields.io/badge/License-MIT-ff6a2b?style=for-the-badge&amp;labelColor=242425"></a>
</p>

<p align="center">
  <a href="https://quartermasterlabs.dev/">Website</a> &nbsp;·&nbsp;
  <a href="docs/">User guide</a> &nbsp;·&nbsp;
  <a href="https://quartermasterlabs.dev/releases/">Releases</a> &nbsp;·&nbsp;
  <a href="#quick-start">Quick start</a> &nbsp;·&nbsp;
  <a href="#faq">FAQ</a>
</p>

<p align="center">
  <a href="docs/assets/clips/film.mp4"><img alt="Film: a model is found, downloaded and loaded, and the chat makes a 3D driving game" src="docs/assets/clips/readme.webp"></a><br>
  <sub>From nothing to a game you can drive. Only the waiting is cut. <a href="docs/assets/clips/film.mp4">Watch the film</a></sub>
</p>

Quartermaster runs AI models on your own computer. Point it at your models folder: it works out what
fits your graphics card, starts each model with settings computed for it, and swaps models in and out
as they are asked for.

- **Settings worked out for you.** It reads each model file, measures the VRAM that is free, and computes the
  context size, the GPU layers, the KV cache and what goes to RAM. Every value can be changed.
  ([how](docs/gpu-memory.md))
- **All your models behind one API.** OpenAI and Anthropic compatible. The `model` in a request picks the
  model, it loads if needed, and a long chat's KV cache survives the swap. ([API](docs/http-api.md))
- **Your own private AI chat,** with an account for everyone at home: web search, pictures, video, voice, music and
  3D. ([chat](docs/playground-chat.md))
- **Ask for an app, get an app.** The chat writes it, runs it beside the conversation and fixes the errors it
  sees, in a sandbox that cannot reach your files. ([what it can reach](docs/chat-extras.md))
- **All your computers from one dashboard.** The laptop uses and controls the models on your desktop, at home or over
  Tailscale. ([machines](docs/machines.md))
- **No GUI? No problem!** Find, download, tune and load models in a terminal, by mouse or keyboard, over SSH too. The chat
  is there as well. ([terminal](docs/terminal.md))

It is one program and one config file. The models themselves run in the engines you already know
(llama.cpp, stable-diffusion.cpp, whisper.cpp, audio.cpp, Strata, vLLM, or any server that speaks
HTTP). Quartermaster starts them when they are needed and stops them when they are idle.

## Quick start

1. **Install.** Get the setup program for your system from the [releases page](https://quartermasterlabs.dev/releases/)
   and run it. It fetches the engines for your graphics card and asks where your models are. On Linux
   and macOS, `chmod +x` it first.
2. **Get a model.** Discover, in the side menu, searches Hugging Face and marks what fits your card.
   GGUF files you already have show up by themselves.
3. **Use it.** Open a chat, or point an app at it:

```sh
curl http://127.0.0.1:1250/v1/models       # what you have

curl http://127.0.0.1:1250/v1/chat/completions -H "Content-Type: application/json" \
  -d '{"model": "an-id-from-that-list", "messages": [{"role": "user", "content": "Hi"}]}'
```

Anything with a base URL setting connects the same way: `http://127.0.0.1:1250/v1` for OpenAI clients
(Open WebUI, Cline, Continue, the SDKs), `http://127.0.0.1:1250` for Claude Code. For pi, OpenCode,
Hermes, Codex and Claude Code, press **Connect** beside a model and copy the finished settings. An agent
can read them by itself at `/llms.txt`.

**Docker**, with the engines already inside:

```sh
docker run -d --name quartermaster -p 127.0.0.1:1250:8080 \
  -v quartermaster-data:/data -v /path/to/models:/data/models \
  registry.gitlab.com/quartermasterlabs-group/quartermaster:latest
```

Add `--gpus all` for NVIDIA. AMD and Intel are in the [Docker notes](docker/app/README.md#gpus).

No graphics card in this computer? Choose **On another computer of mine** in the setup program, and it
uses the models of one that has.

The [installation guide](docs/installing.md) has the rest: servers without a screen, the bare binary,
running as a service, and what macOS asks about unsigned downloads.

<p align="center">
  <img alt="The same 27B model sized for an 8, a 16 and a 24 GB card" src="docs/assets/clips/sizing.webp" width="49%">
  <img alt="In a terminal over SSH: a model is downloaded, its settings are changed and the VRAM it takes falls" src="docs/assets/clips/terminal.webp" width="49%">
</p>

## FAQ

**How is it different from Ollama, LM Studio or Unsloth Studio?**
Ollama and LM Studio are good at getting one model running, and Unsloth Studio at training your own.
Quartermaster is built for the machine that runs several, of different kinds, on a fixed amount of VRAM.
The website
[compares them row by row](https://quartermasterlabs.dev/#compare), including where
the others win.

**What if a model is too big for my card?**
It still runs. What does not fit goes to RAM, which is slower.

**Does it send my data anywhere?**
No telemetry, and your chats, pictures and recordings stay on your computer. It goes online to check for a
new version, to download the models and components you pick, and when a model uses a web tool or a connector
you added.

**Can the AI touch my files?**
Only if you let it. A chat has no files until you turn that on, and then it gets a folder of its own, with
its commands locked in there. You can give it one of your folders, or the whole computer, but only while
sitting at that computer, and it asks before each change unless you tell it not to.

**Can I use my own llama.cpp build, or another server?**
Yes, any server that speaks HTTP. See [hand-written models](docs/extra-models.md).

**Where is the manual?**
In [`docs/`](docs/), on the [website](https://quartermasterlabs.dev/docs/), and behind
Help in the app. It is the same text in all three.

## Building from source

You need Go 1.26+ and Node.js 24.

```sh
git clone https://gitlab.com/quartermasterlabs-group/Quartermaster.git
cd Quartermaster
make windows        # or: make mac, make linux
```

The binary lands in `build/`. [CONTRIBUTING.md](CONTRIBUTING.md) covers tests and how the code is laid out.

## Why it exists

Every model meant another hand-written block of config: how much context, how many layers on the GPU,
whether the experts go on the CPU. Then a new quant landed and it started all over.

It began as a fork of [llama-swap](https://github.com/mostlygeek/llama-swap), which had the swapping right,
and grew from there: read the file's header, measure the VRAM that is really free, and compute the numbers
instead of typing them. It is its own project now and does not track upstream. MIT licensed, like its origin.

## Star history

> [!NOTE]
> Thank you to everyone who has given this project a star.

<a href="https://www.star-history.com/#Quartermaster-Labs/Quartermaster&amp;Date">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Quartermaster-Labs/Quartermaster&amp;type=Date&amp;theme=dark">
  <img alt="Star history chart" src="https://api.star-history.com/svg?repos=Quartermaster-Labs/Quartermaster&amp;type=Date">
</picture>
</a>
