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
  <a href="#it-does-the-vram-math-for-you"><img alt="GPU: NVIDIA, AMD or Intel" src="https://img.shields.io/badge/GPU-NVIDIA%20%7C%20AMD%20%7C%20Intel-ff6a2b?style=for-the-badge&amp;labelColor=242425"></a>
</p>

<p align="center">
  <a href="#api"><img alt="OpenAI and Anthropic API" src="https://img.shields.io/badge/API-OpenAI%20%2B%20Anthropic-ff6a2b?style=for-the-badge&amp;labelColor=242425"></a>
  <a href="#it-does-the-vram-math-for-you"><img alt="Launch flags are computed" src="https://img.shields.io/badge/Flags-Computed-ff6a2b?style=for-the-badge&amp;labelColor=242425"></a>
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

<p>
<picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/dashboard-light.webp">
  <img alt="The Quartermaster dashboard: Qwen4 35B generating, its share of the graphics card, and the last requests" src="docs/assets/dashboard.webp">
</picture>
</p>

Quartermaster runs AI models on your own computer. Point it at your models folder: it works out what
fits your graphics card, starts each model with settings computed for it, and swaps models in and out
as they are asked for.

- **For your tools:** one OpenAI- and Anthropic-compatible API in front of every model you have.
- **For everyone at home:** a chat app with web search, pictures and voice that also builds you small
  apps, with an account per person, on any phone or laptop in your network.
- **For all your computers:** the laptop uses the models on your desktop, at home or over Tailscale. A
  machine without a screen is run from the terminal.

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

## It does the VRAM math for you

<p>
<picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/model-config-light.webp">
  <img alt="The Configuration tab of a model: its variants, what it takes of VRAM and RAM, and every launch setting" src="docs/assets/model-config.webp">
</picture>
</p>

Every GGUF file describes its own architecture. Quartermaster reads that, measures the VRAM that is
free, and computes the context size, the GPU layers, the KV cache and what goes to RAM instead.

- **Sized the way each architecture allocates.** Sliding-window, hybrid and grouped-query models each
  get their own KV cache math. For MoE models it picks how many expert layers move to RAM.
- **You see it before you load it.** Two bars show what a load takes of your VRAM and RAM: weights, KV
  cache, compute buffer, and what other programs already hold.
- **Nothing is locked.** Every computed value is a field you can change, and reset. The full command
  line is there too, and flags Quartermaster does not know are passed on as you typed them.
- **Variants.** Keep several tuned sets of one model: a long context for documents, a lean one that
  leaves room for something else on the card. Duplicate one and change a single field.
- **More than one GPU** counts as one budget, and a model is split across the cards.

## All your models, behind one API

- **Swaps on demand.** The `model` in a request picks the model. If it is not loaded it gets loaded, and
  only what no longer fits is evicted.
- **Long chats survive the swap.** A conversation's KV cache is saved to disk before its model goes, so
  a 20k-token chat was back in 0.35 s instead of 34 s of reading it again.
- **Side by side, on purpose.** A few lines of config say which models may run together, so a small one
  can stay loaded next to a big one.
- **Several ports, one scheduler.** Each port can offer its own list of models while all of them share
  one VRAM budget. That is why you run one Quartermaster with several ports, never two of them.
- **Other servers.** Models from any OpenAI-compatible server can join your list as
  [peers](docs/peers.md).
- **Safe on your network.** API keys can be limited to certain models, and the dashboard answers only on
  the machine itself until you open it up.

## Your own private AI chat

<p>
<picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/pg-chat-light.webp">
  <img alt="A conversation in the chat app" src="docs/assets/pg-chat.webp">
</picture>
</p>

A chat app for everyone at home. It has its own port, and each person gets their own account and history. There is a room for each kind of
model:

| | |
|---|---|
| **Chats** | Web search with its sources, shopping with prices compared, files written for you (PDF, HTML, Markdown, CSV). It has read the manual, so you can ask it why your model was evicted. |
| **Image** | Make one, then keep editing it in the same thread. Takes LoRAs and reference images. |
| **Video** | Short clips from a prompt or a first frame. They keep rendering when you close the page. |
| **Voice** | Text read aloud by local voices, or by one you clone. Setup brings a small one that speaks 9 languages. |
| **Music** | Songs from a description and lyrics. Redo one stretch, or split a take into its stems. |
| **3D** | A textured model from a single picture, saved as GLB. |
| **Transcription** | Speech to text, live from the microphone or from recordings. Transcripts are kept like chats. |
| **Dictation** | Speak your message instead of typing it, in any of 75 languages. The words appear as you say them. |
| **Decisions** | Models that answer with probabilities instead of prose. |

| | |
|---|---|
| <picture><source media="(prefers-color-scheme: light)" srcset="docs/assets/pg-tools-light.webp"><img alt="A shopping answer with product cards and its sources" src="docs/assets/pg-tools.webp"></picture> | <picture><source media="(prefers-color-scheme: light)" srcset="docs/assets/pg-image-light.webp"><img alt="An edited picture in the image room" src="docs/assets/pg-image.webp"></picture> |
| Web search, with the sources it read | A picture, then an edit of it |
| <picture><source media="(prefers-color-scheme: light)" srcset="docs/assets/pg-music-light.webp"><img alt="A song with its four stems" src="docs/assets/pg-music.webp"></picture> | <picture><source media="(prefers-color-scheme: light)" srcset="docs/assets/pg-decision-light.webp"><img alt="The answer of a decision model" src="docs/assets/pg-decision.webp"></picture> |
| A song, a repainted chorus and its four stems | A decision model's answer, as probabilities |

## Ask for an app, get an app

<p>
<picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/pg-build-light.webp">
  <img alt="A 3D driving game the chat made, running beside the conversation" src="docs/assets/pg-build.webp">
</picture>
</p>

Ask the chat for a game, a calculator or a 3D scene. It writes the page, opens it beside the conversation
and fixes the errors it sees. All of it runs on your own computer.

- **A folder of its own.** What a chat makes stays in that chat's folder, and so do its commands: they run
  in a sandbox that cannot reach the rest of your files. Internet for them is a separate switch, off until
  you turn it on.
- **Or a folder of yours.** Point a chat at your code or your notes. You see every command and every changed
  line before it happens, and say yes or no.
- **Connectors.** Your Notion pages, your GitHub issues, the lights at home: ten services are ready to pick,
  and any other MCP server can be added. A call that could change something waits for your OK.
- **Light on the context.** Tools join a chat when it needs them, at the end of the conversation. What the
  model has already read stays cached.

| | |
|---|---|
| <picture><source media="(prefers-color-scheme: light)" srcset="docs/assets/pg-projects-light.webp"><img alt="The Projects page: a picture of each app the chats have made" src="docs/assets/pg-projects.webp"></picture> | <picture><source media="(prefers-color-scheme: light)" srcset="docs/assets/pg-connectors-light.webp"><img alt="The connectors in the settings: Notion, GitHub, Home Assistant and others" src="docs/assets/pg-connectors.webp"></picture> |
| Projects: everything your chats have made | Connectors for other apps and services |

Commands run on Windows, and on Linux with kernel 6.12 or newer. On a Mac the chat can write files and show
pages. What a chat can reach is spelled out in the [user guide](docs/chat-extras.md).

## Use your desktop from your laptop

<p>
<picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/machines-light.webp">
  <img alt="The Machines page on a laptop: a desktop with its graphics card and running model, and the address apps use for it" src="docs/assets/machines.webp">
</picture>
</p>

Connect your computers with a code. The laptop's chats and apps then run on the desktop's graphics card, as
if the models were on the laptop: at home, or from anywhere over Tailscale.

- **Every machine keeps its own address,** so you always know which computer does the work. Turn on Auto for
  one more address that picks whichever is free.
- **You decide what is shared.** Everything between the machines is encrypted, and each one sets what the
  others may do on it.
- **One dashboard for all.** Switch to another machine from the name at the top left, and see its models,
  activity and settings.

### No screen? Use the terminal

<p>
<picture>
  <img alt="Quartermaster in a terminal: the chat shows a change to a file and asks whether to allow it" src="docs/assets/terminal.webp">
</picture>
</p>

Type `quartermaster` in any terminal, also over SSH: chat, models, downloads, settings and logs, with
`/commands` and the mouse. In a project folder it can work on your files, and asks before each change. The
[terminal guide](docs/terminal.md) lists the commands.

If you only want the server, close the window: that gives its memory back and the server keeps running. It
can start without a window too.

## Any model, any engine

<p>
<picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/browse-light.webp">
  <img alt="Discover: a model with each of its files marked as fitting this graphics card or not" src="docs/assets/browse.webp">
</picture>
</p>

Every file on Hugging Face is listed with whether it fits your card, and a download that breaks off
continues where it stopped.

Engines install from their own GitHub releases, versions side by side, so you can go back. You
can also point to one you compiled yourself, or follow any repository's releases. If an engine will not
start on Windows because a DLL is missing, Quartermaster says which one.

**MoE models bigger than your card** run on [Strata](https://github.com/Niko1221/Strata), which keeps the
experts in RAM and the busiest ones on the GPU. Qwen4-35B-A3B runs with a 256K context on a 24 GB card at
about 100-130 tokens/s. Setup is in the [Strata guide](docs/strata.md).

## API

| Family | Endpoints |
|---|---|
| **OpenAI** | `chat/completions`, `responses`, `embeddings`, `models`, audio (`speech`, `transcriptions`, `voices`), images (`generations`, `edits`) |
| **Anthropic** | `messages`, `messages/count_tokens` |
| **llama-server** | `rerank`, `infill`, `completion`, `systemone` |
| **Stable Diffusion** | `/sdapi/v1/txt2img`, `/sdapi/v1/img2img`, LoRAs |
| **Video, music, 3D** | `/sdcpp/v1/vid_gen`, `/v1/music/generations`, `/v1/music/edits`, `/v1/audio/separations`, `/v1/3d/generations` |
| **Tools** | `/v1/segment`, `/v1/images/upscale`, `/v1/tools/*` (web search, YouTube) |
| **Operations** | `/running`, load and unload, `/logs/stream`, `/health`, `/metrics` (Prometheus) |

Each one, with a request you can paste, is in the [API reference](docs/http-api.md).

## Configuration

Most setups never need a file: the config is generated, and the dashboard edits it. Written by hand, the
smallest one that works is

```yaml
models:
  model1:
    cmd: llama-server --port ${PORT} --model /path/to/model.gguf
```

[`config.example.yaml`](config.example.yaml) explains every option: idle timeouts, aliases, request
filters, macros, which models may run together, extra ports. Saved changes apply without a restart, and
loaded models stay loaded.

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
