<p align="center"><a href="https://github.com/poisonxa16/pxa/releases/latest"><img src="docs/img/pxa-601.webp" width="100%" alt="PXA Engine 6.0.1. Big models. Old cards. Full speed. Free for your own NVIDIA card, on Linux, Windows and Docker. Qwen4 35B writes 178 tokens a second on one Tesla V100, 106 on one Tesla P100, 76 on one GTX 1080 Ti and 200 on one RTX 3080 Ti."></a></p>

# PXA

**Run a 35B model on one used graphics card, at 76 to 200 tokens a second.** You read about 5 a second. PXA is a free engine with its own app, for the NVIDIA card you already have or can still get cheaply: Tesla P100 and V100, GTX 10-series, RTX 20, 30 and 40. It runs on your own PC, and your chats stay there.

<p>
<a href="https://github.com/poisonxa16/pxa/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/poisonxa16/pxa?label=release&color=ffb52e&style=for-the-badge"></a>
<a href="docs/INSTALL.md"><img alt="Linux, Windows, Docker" src="https://img.shields.io/badge/Linux%20%C2%B7%20Windows%20%C2%B7%20Docker-0b1430?style=for-the-badge"></a>
<a href="https://huggingface.co/poisonxa"><img alt="Models on Hugging Face" src="https://img.shields.io/badge/models-Hugging%20Face-ff9d00?style=for-the-badge"></a>
<a href="https://discord.pxanetwork.com"><img alt="Discord" src="https://img.shields.io/badge/Discord-join%20us-5865F2?style=for-the-badge"></a>
</p>

**[Download](https://github.com/poisonxa16/pxa/releases/latest)** · **[Start in 5 minutes](#start-in-5-minutes)** · [Films: getting started](https://pxa.pxanetwork.com/getting-started/) · [Every feature](docs/FEATURES.md) · [Troubleshooting](https://pxa.pxanetwork.com/troubleshooting/) · [How we measure](docs/HOW-WE-MEASURE.md)

## What your card can do

Qwen4 35B on **one** card, PXA's plain start, tokens a second:

| Your card | Writes, our normal file | Writes, PXA Zoom Mini (for code) | Reads a text of 3,000 tokens |
|:--|--:|--:|--:|
| Tesla V100 16 GB | **178** | **162** | 4,300 |
| Tesla P100 16 GB | **106** | **98** | 1,240 |
| GTX 1080 Ti 11 GB | **76** | **77** | 980 |
| RTX 3080 Ti 12 GB, Windows | **170** | **150** | 900 |
| the same RTX 3080 Ti with the [RTX engine](docs/RTX.md) and Unsloth's file | **200** | | 1,340 |

Two Tesla P100s work on one model together: **183** tokens a second, against 106 on one.

<sub>Everyday texts with drafting on, always the mean, never the best run. The reading numbers are from PXA Zoom Mini. Tables and method: [6.0.1](measurements/6.0.1.md), [6.0.0](measurements/6.0.0.md), [RTX](docs/RTX.md). Your numbers will differ with your PC.</sub>

### Same card, same size of file: PXA and llama.cpp

| Qwen4 35B on one 16 GB card | PXA 6.0 with our file, 12.95 GB | llama.cpp with Unsloth UD-IQ2_XS, 12.66 GB |
|:--|--:|--:|
| Tesla P100, writing | **99** | 49 |
| Tesla P100, reading 2,000 tokens | **1,325** | 616 |
| Tesla V100, writing | **163** | 87 |
| Tesla V100, reading 2,000 tokens | **4,317** | 1,847 |
| Error against the 8 bit model (lower is better) | **0.112** | 0.167 |
| Picks the same next token as the 8 bit model | **87.0 %** | 83.2 % |

<sub>Measured on December 26, 2026 on our machine. Ten everyday and coding prompts, answers of 540 tokens, temperature 0.7, drafting on in both, the same word table in PC memory, the engines took turns. llama.cpp was build b13721 with the start options that came out best when we tried several, PXA ran with its defaults. [The whole test](https://www.reddit.com/comments/1yth6tk/).</sub>

## See it work

| Pick a model and press Start | Chat, on your own card |
|:--|:--|
| <img src="docs/img/first-model.webp" width="100%" alt="PXA Control: download a model, press Start"> | <img src="docs/img/first-chat.webp" width="100%" alt="PXA Control: a chat with a model on your own card"> |
| **Open a whole book or a whole codebase again in seconds**, without reading it twice | **Ask your whole codebase**, and it shows you the line |
| <img src="docs/img/save-states.webp" width="100%" alt="PXA Control: a saved book is opened and answers questions at once"> | <img src="docs/img/codebase.webp" width="100%" alt="PXA Control: a question about a project folder, the answer names the file and the line"> |
| **Your tools connect:** coding tools, editors, chat apps | **Watch it think:** every dot is one expert of the model |
| <img src="docs/img/connect.webp" width="100%" alt="PXA Control next to a coding tool that uses the model"> | <img src="docs/img/watch.webp" width="100%" alt="PXA Control: the experts of the model light up while it writes"> |

## Start in 5 minutes

**1. Install**

Linux, one line:
```bash
curl -fsSL https://raw.githubusercontent.com/poisonxa16/pxa/main/install.sh | bash
```
Windows: download `install-pxa.ps1` from the [release page](https://github.com/poisonxa16/pxa/releases/latest) and run this in the download folder:
```powershell
powershell -ExecutionPolicy Bypass -File install-pxa.ps1
```
Docker:
```bash
docker run -d --name pxa-6 --cap-add SYS_NICE --gpus '"device=0"' --shm-size=1g -p 127.0.0.1:7777:7777 -p 8080:8080 \
    -v /path/to/models:/models -v pxa-data:/pxa-data -v pxa-encode:/work/.local/share/pxa \
    ghcr.io/poisonxa16/pxa:v6.0.1 gui
```

**2. Get a model.** PXA Control opens in your browser (Docker: `http://localhost:7777`). On **Home**, press **Get a model**, pick one, then **Start**. PXA picks the settings for your card by itself.

**3. Use it.** Chat right there, or point your tools at `http://127.0.0.1:8080/v1`. It speaks the OpenAI API, so coding tools, editors and chat apps just connect.

You need an NVIDIA card from the GTX 10-series up to the RTX 40 series, with driver 570 or newer. RTX 50 is not supported yet. More: [docs/INSTALL.md](docs/INSTALL.md).

## Which model for me

| You have | Take | Good for | Download |
|:--|:--|:--|--:|
| one card, 11 GB or more | [**PXA Zoom Mini**](https://huggingface.co/poisonxa/PXA-Zoom-Mini-PXQS) | code, tool calls, agents, in English | 22.2 GB |
| one card, 11 GB or more | [Qwen4 35B, 10.0 GB on the card](https://huggingface.co/poisonxa/PXA-Qwen4-35B-A3B-PXQS-small-download) | everyday chat, other languages | 22.2 GB |
| one card, 16 GB | [Qwen4 35B, 13.0 GB on the card](https://huggingface.co/poisonxa/PXA-Qwen4-35B-A3B-PXQS-small-download) | the best answers on one card | 25.1 GB |
| two cards, 16 GB each | [Qwen4 35B in 4 or 5 bit](https://huggingface.co/poisonxa/PXA-Qwen4-35B-A3B-PXQS-small-download) | close to the full model | 30.8 / 34.9 GB |
| one card, 16 GB | [Muse Glimmer 1.5 30B](https://huggingface.co/poisonxa/PXA-Muse-Glimmer-1.5-30B-GGUF) | writing and pictures | about 12 or 14 GB |

About half of each Qwen4 download is a word table that stays in PC memory or on the SSD. PXA opens usual GGUF files too, so your own models work. Hugging Face counts about 32,000 downloads of our files in the last 30 days.

<p align="center"><a href="https://huggingface.co/poisonxa/PXA-Zoom-Mini-PXQS"><img src="docs/img/zoom-mini.webp" width="82%" alt="PXA Zoom Mini by PXA Labs. Writes code, uses tools, finishes the whole job. 162 tokens a second on one Tesla V100, 98 on one Tesla P100. 0 % drift in tool calls and 1.6 % in coding against Qwen4 35B in 8 bit. 62 % smaller."></a></p>

**PXA Zoom Mini** is new and free for everybody. It solves **50 of 52** programming jobs with several steps, our normal file of the same size 42. In tool calls it is level with the full 8 bit model (87 of 100, both), in coding it is 1.6 % behind (429 against 436 of 539), and it is 62 % smaller to download.

## Why people stay

- **The best settings for your card, picked for you.** You press Start, PXA does the rest. New speed settings arrive over the air, without a new version.
- **Very long chats on one 16 GB card.** On Linux and in Docker a chat with Qwen4 35B simply goes on when the card is full, up to a million tokens. By hand you can go to 10 million: we read 9.76 million tokens on one V100 in 90 minutes, and it found 39 of 40 hidden codes.
- **Save a book or a whole codebase, open it any time.** What the model has read once stays on your PC and opens again in one click, in seconds, without being read a second time. It works in every program you have connected, not only in our chat.
- **Two old cards as one.** Two Tesla P100s work on one model at the same time.
- **Works with your tools.** An OpenAI-compatible port, a [free plugin for OpenCode](opencode/README.md), and a Connect page with the lines to paste for other apps.
- **Watch it think, talk hands free, ask your own files, look at pictures.** All in Labs, each with its own switch.
- **Repair and Mem Boost.** Repair finds and helps fix an unstable card. Mem Boost (supporter reward) makes memory-heavy runs faster on P100 and V100 and watches the card for errors the whole time.
- **Make your own files.** The encoder is built in. Making PXQ and PXQN files is free.
- **Free, for everybody.** Nobody has to donate. Donations fund the testing, and come back as coins for supporter rewards.

## New in 6.0.1

- **PXA Zoom Mini**, our small model for code.
- **The RTX engine.** One RTX card with 8 GB or more runs a usual GGUF of Qwen4 35B at about 200 tokens a second (RTX 3080 Ti, Windows). PXA fetches the add-on by itself, once. In Docker the usual engine runs. What we did not try: other RTX cards, a Linux PC of its own with an RTX card, a PC with 16 or 24 GB of memory. [More](docs/RTX.md)
- **Unsloth's small file on one card:** from about 8 to 90 tokens a second on a V100, to 50 on a P100.
- **Muse Glimmer 1.5** with Meta's drafting file beside it: 47 to 68 tokens a second on one V100, code 47 to 99.
- **A long chat started from Control** goes on in long memory instead of ending at 65,536 tokens.
- **Downloads that break off** go on where they stopped. Saved chats with Muse and Gemma 4 go on where they were.
- Answers start a little sooner, a picture on a full card no longer ends the server, and Windows starts from a script or a service. All repairs: [release page](https://github.com/poisonxa16/pxa/releases/latest).

## Questions new people ask

<details><summary><b>Does anything leave my PC?</b></summary><br>Your chats, files and answers never do. PXA shares anonymous speed numbers (card type, model, settings, speed) so that it can pick better settings for everybody. The switches for that are at the bottom of every page in Control. <a href="docs/FAQ.md">More in the FAQ</a></details>
<details><summary><b>Does it cost anything?</b></summary><br>No. The engine, PXA Control and our models on Hugging Face are free. Some extras in the Store are rewards for people who donate.</details>
<details><summary><b>Which card should I look for?</b></summary><br>For one card, a Tesla V100 or P100 with 16 GB. Both are server cards without a fan of their own, so plan for cooling. A GTX 1080 Ti with 11 GB is the easy start in a normal PC.</details>
<details><summary><b>How much PC memory do I need?</b></summary><br>Qwen4 35B wants about 12 GB of free memory for its word table. With less it is read from the SSD, and an NVMe SSD makes that work even in a PC with 16 GB. Very long chats want about 38 GB.</details>
<details><summary><b>Can I use my own GGUF files?</b></summary><br>Yes. PXA opens the usual GGUF files. Our own formats (PXQ, PXQN, PXQS) are made for these cards and are faster and closer to the original at the same size.</details>
<details><summary><b>AMD, Intel, Mac?</b></summary><br>No, NVIDIA only.</details>
<details><summary><b>Is it open source?</b></summary><br>The docs and the plugin API are MIT. The PXA programs are compiled binaries, free to use under <a href="LICENSE-PXA-BINARY.md">LICENSE-PXA-BINARY.md</a>. The work of others that is inside is listed in <a href="NOTICE.md">NOTICE.md</a>.</details>

## The details

<details>
<summary><b>Every way to install: tarball, Docker, Compose</b></summary>

**Linux, one line:** `curl -fsSL https://raw.githubusercontent.com/poisonxa16/pxa/main/install.sh | bash`

**Windows:** download `install-pxa.ps1` from the release page and, in the download folder, run `powershell -ExecutionPolicy Bypass -File install-pxa.ps1`.

**Linux x86_64 tarball:** from [Releases](https://github.com/poisonxa16/pxa/releases), pick `pxa-v6.0.1-linux-x86_64-cuda12.8-sm60_61_70_75_80_86_89.tar.gz` (needs glibc 2.35 or newer, Ubuntu 22.04 and newer). Check it against its `.sha256`, unpack (one folder, `pxa-v6.0.1/`), run. See [docs/INSTALL.md](docs/INSTALL.md#linux-by-hand-tarball).

**Docker:** with no model under `/models`, end the start line with the word `gui` (PXA Control only). To start a model with the container, leave `gui` out and add `-e PXA_CONTROL=1`.
```
docker run -d --name pxa-6 --cap-add SYS_NICE --gpus '"device=0"' --shm-size=1g -p 127.0.0.1:7777:7777 -p 8080:8080 \
    -v /path/to/models:/models -v pxa-data:/pxa-data -v pxa-encode:/work/.local/share/pxa \
    ghcr.io/poisonxa16/pxa:v6.0.1 gui
```
Then open `http://localhost:7777` and set a password within 15 minutes (after that the page asks for the token that `docker logs pxa-6` shows). To open Control from another PC, write `-p 7777:7777` instead and add `-e PXA_CONTROL_PASSWORD=<8 or more characters>`. `-v pxa-data:/pxa-data` keeps your models, settings and chats across image updates. If `--gpus` fails with an `ldcache` error (some hosts, Unraid among them), use `--runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=GPU-<uuid>` instead. Updating a container you already have: first copy your settings over, then pull the new image. See [docs/INSTALL.md](docs/INSTALL.md#docker-linux-nvidia-runtime). Two cards: the container must see both, so write `--gpus '"device=0,1"'` (with Compose `GPUS=0,1` in `.env`).

**Docker Compose:** `docker/docker-compose.yml` starts the container through the PXA launcher: set `MODELS_DIR` and `MODEL_FILE` in `.env` (the file becomes `PXA_MODEL=/models/<file>.gguf` inside the container) and keep any draft-head `*mtp*.gguf` in the same folder. Context and extra launcher options go in `CTX` and `PXA_EXTRA_FLAGS`; raw engine arguments via `command:` skip the launcher. The `pxa-config` volume keeps PXA Control's settings (model picked, access token) across recreates.

**PXA Control in Docker:** the `gui` command starts Control only; with a model and `-e PXA_CONTROL=1` it starts next to the server. It opens on this PC only (`-p 127.0.0.1:7777:7777`). The API answers on port 8080, and other computers in your network can reach it; write `-p 127.0.0.1:8080:8080` to keep it on this PC.

**PXA Control:** part of the Linux build on the release page. Control ships as a compiled app.

Releases contain: the Linux tarball, the Docker image reference and digest, the Control package, the .sha256 files and release notes. GitHub's automatic "Source code" downloads contain the docs only.

</details>

<details>
<summary><b>Updating, and how to go back</b></summary>

**Updating from 6.0.0**
- **Linux:** press Update in PXA Control, or run `~/.local/share/pxa/current/bin/pxa-update apply` in a terminal.
- **Windows:** close PXA Control, download `install-pxa.ps1` from the release page and run `powershell -ExecutionPolicy Bypass -File install-pxa.ps1` in the download folder.
- **Docker:** `docker pull ghcr.io/poisonxa16/pxa:v6.0.1`, then `docker stop pxa-6` and `docker rename pxa-6 pxa-6-old` (use the name of your container). Now start the new one with the start line from this page (`docker run ... --name pxa-6 ...`) and the same `-p` and `-v` lines as before. Your settings and chats are in `pxa-data`. Never run both at the same time. With Compose, set `PXA_VERSION=v6.0.1` in your `.env` and run `docker compose pull && docker compose up -d`.
- **Mem Boost (Linux and Windows):** it has to be linked once after an update. Home shows a line with the **Re-link** button for it. Press it, confirm, and start your model again. Nothing you unlocked is lost. On a Linux PC without a desktop, run this once on the PC with the cards: `sudo ~/.local/share/pxa/current/bin/pxa-memboostd install --uid $(id -u)`

**Updating from 5.1.0 or older.** In Control, click the version text at the bottom of any page, or the Update button on Home, and install 6.0.1. Or run `~/.local/share/pxa/current/bin/pxa-update apply`. If the update in Control 5.1.0 stops after 40 minutes, use the terminal command; it has no time limit. **Windows:** PXA Control 5.1.0 says "Up to date" even when it is not. Close Control, download `install-pxa.ps1` fresh from the release page and, in the download folder, run `powershell -ExecutionPolicy Bypass -File install-pxa.ps1`.

**How to go back.** On Linux: in Control, open the Update window and press **Go back to 6.0.0**. Your settings, chats and models stay. `~/.local/share/pxa/current/bin/pxa-update rollback` does the same in a terminal and needs no internet. On Windows, close Control and run `powershell -ExecutionPolicy Bypass -File install-pxa.ps1 -Version v6.0.0`. In Docker: `docker stop pxa-6`, then `docker start pxa-6-old` (never both at the same time). Compose users: set `PXA_VERSION=v6.0.0` in `.env` and run `docker compose up -d` (the container is named `pxa`, not `pxa-6`). PXA Zoom Mini stays on your disk; it waits until you have 6.0.1 again.

**Going back to 5.1.0** if you came from it (your settings, chats and models stay). **Linux**, if you updated from 5.1.0: Control, Update, **Go back to 5.1.0**, or `~/.local/share/pxa/current/bin/pxa-update rollback`. **Windows:** close Control and run `powershell -ExecutionPolicy Bypass -File install-pxa.ps1 -Version v5.1.0`. **Docker:** stop the new container and start your old one again.

**Updating Docker.** In Docker, ignore the slider and the `sudo` line in the Update window of 5.1.0. Pull the new image instead. Coming from 5.1.0 with only `/pxa-data` mounted? Your settings and chats are still inside the old container. Copy them once, while the old container is still running (`pxa` is the name of your container):
```
docker exec -u 0 pxa sh -c 'mkdir -p /pxa-data/config && cp -a /work/.config/pxa/. /pxa-data/config/'
```
Then stop it, but keep it until 6.0.1 works for you: it is your way back. Start v6.0.1 with the same `-v ...:/pxa-data`, as `pxa-6` as in the start line above (it also has `-v pxa-encode:/work/.local/share/pxa`, which holds the encoder and its jobs). If you already mount `-v pxa-config:/work/.config`, there is nothing to copy: keep that line. Forgot it? The old container still has them: `docker stop pxa-6`, then `docker cp -a pxa:/work/.config/pxa/. - | docker cp -a - pxa-6:/pxa-data/config/`, then `docker start pxa-6`. From 6.0.0 on, your settings stay in `/pxa-data` by themselves. If you update an existing container, keep the `-p` line you have. 

**Compose:** look into your `docker-compose.yml` first. Is there a line `pxa-config:/work/.config`? Then your settings and chats are safe in that volume and there is nothing to copy: set `PXA_VERSION=v6.0.1` in your `.env`, then `docker compose pull && docker compose up -d`. No such line? Copy your settings first with the `docker exec` line above, while 5.1.0 still runs, because `up -d` removes the old container. That copy needs the line `pxa-data:/pxa-data` in your file. Neither of the two lines there? Ask us on Discord before you update. To go back, set `PXA_VERSION` back to the version you had before and run the same two commands; if your compose file has `pxa-data:/pxa-data` instead of the `pxa-config` line, two more lines fetch your settings: see [docs/INSTALL.md](docs/INSTALL.md).

**Joined an earlier beta with coins?** 6.0.1 is for everybody and needs no coins. Choose the public channel once in the Update window.

</details>

<details>
<summary><b>Your card: P100, V100, GTX 10-series, RTX</b></summary>

### Tesla P100
16 GB Pascal, built and tested here. Runs current model families through an OpenAI-style API. Add-ons that apply: PXA Control, PXA Enhance, Repair, PXQN quants, memory boost (supporter reward).

### Tesla V100
16 GB and 32 GB cards. Same engine and Control.

### GTX 10-series and RTX 30-series
These cards run PXA and Control. On GeForce cards a level the card already has keeps working. Looking for a new level is switched off in 6.0 and comes back with an update. An RTX 20, 30 or 40 card can use the RTX engine for a usual GGUF of Qwen4 35B. See [docs/RTX.md](docs/RTX.md).

</details>

<details>
<summary><b>What is in the box</b></summary>

- **Engine.** Serves models through an OpenAI-style API on your own machine.
- **PXA Control.** One app for chat, launching models, benchmarks, Repair, memory boost and plugins. No command line needed. Engine updates arrive in Control: accept the offer and restart.
- **Server web UI.** Chat with a running engine from a browser.
- **Encoder.** Make your own files in Control. Making PXQ and PXQN files is free.
- **Repair.** Finds and helps fix an unstable card. Free.
- **Slipstream drafting.** PXA guesses ahead and checks every word, which makes writing faster. On by default. Turn it off in Launch, Advanced settings, or with `--spec-type none`. [How to](docs/FEATURES.md#slipstream-drafting-mtp).
- **Horizon, long memory.** Keeps the useful parts of a very long chat when the context would not fit on the card. On by itself with Qwen4 35B on one 16 GB P100 or V100, in a start without the picture part; in other starts you switch it on in PXA Control, where the model supports it (Qwen4 35B: on a 16 GB card). [How to](docs/FEATURES.md#horizon-long-memory).
- **Automatic settings updates.** Newer speed settings arrive as a signed table over the network, with no new version needed. `PXA_TUNE_CALLHOME=0` stops the check. [How to](docs/FEATURES.md#automatic-settings-updates).

</details>

<details>
<summary><b>Add-ons</b></summary>

**Memory boost** (supporter reward). Faster memory-heavy runs on P100, V100 and GV100. It watches for errors the whole time, goes back to safe settings on one, and returns the card to stock on exit. On GeForce cards a level the card already has keeps working. Looking for a new level is switched off in 6.0 and comes back with an update.

**PXA Enhance.** Picks tested settings for your card and model at server start.

**PXQN quants.** Smaller files at the same quality class, made with the encoder in Control.

**PXA Zoom Mini.** A small model by PXA Labs for code, tool calls and jobs with several steps, made for code in English. One card with 11 GB or more, 22.2 GB to download, needs PXA 6.0.1. Get it on the Models page in PXA Control, or at [PXA-Zoom-Mini-PXQS](https://huggingface.co/poisonxa/PXA-Zoom-Mini-PXQS). It is a PXQS file of Swift-Qwen4-35B-A3B by UkisAI (Apache-2.0). Thank you, UkisAI.

**PXA for OpenCode** (free). A plugin for the coding tool OpenCode: your PXA models show up there, and it remembers your project folder on your own PXA (with Save States switched on). It sees models started in PXA Control or with `/pxa-model`, not one started with the `pxa` command in a terminal. [How to install](opencode/README.md).

**Plugins.** New capability arrives as plugins. The spec and manifest schema are in [plugin-api/](plugin-api/).

</details>

<details>
<summary><b>Good to know in 6.0.1</b></summary>

- Windows: Save States and Long memory start switched off. The fast engine for two cards is for Linux and Docker. Windows was tried on Windows 11. The RTX engine measurement on one RTX 3080 Ti is in [docs/RTX.md](docs/RTX.md).
- Anibal in the Store for Linux, Docker and Windows, PXA Hive Lite for Linux and Windows.
- If something is worse than in 6.0.0, go back. Linux: Control, Update, **Go back to 6.0.0**. Windows: close Control and run `powershell -ExecutionPolicy Bypass -File install-pxa.ps1 -Version v6.0.0`. Docker: `docker stop pxa-6`, then `docker start pxa-6-old`. Compose users: set `PXA_VERSION=v6.0.0` in `.env` and run `docker compose up -d`.
- Pictures and very long chats: with the picture part loaded, a chat with Qwen4 35B holds up to 65,536 tokens on a 16 GB card. For longer chats start without the picture part.
- More: [docs/FEATURES.md](docs/FEATURES.md). Known issues are listed in `docs/KNOWN-ISSUES.md` in the package and on the support desk.

</details>

## How we differ

1. **Old datacenter cards are built and tested here.** P100 and V100 are the cards we build and test on, not an afterthought.
2. **Numbers with their method.** Card, model, quant, version and prompts are in [measurements/6.0.0.md](measurements/6.0.0.md), which compares PXA 5.1.0 with PXA 6.0.0 on the same machine. A row comes off if a newer build no longer reproduces it.
3. **A free core with supporter rewards.** Nobody has to donate and the engine is for everyone. Donations fund the testing and the releases, and come back as coins you use for supporter rewards.

## Repository

| Path | What |
|---|---|
| `docs/` | install, Mem Boost, FAQ, troubleshooting, how we measure, release notes, the RTX engine |
| [`docs/RTX.md`](docs/RTX.md) | The RTX engine: the card we measured, the file, the PC memory, the switch and what we did not try |
| [`docs/FEATURES.md`](docs/FEATURES.md) | How to use every feature: what it does, the clicks in PXA Control, the command line, and how to turn it off. Also at https://pxa.pxanetwork.com/features/. |
| [`opencode/`](opencode/README.md) | PXA for OpenCode, our free plugin, with its own licence in `opencode/LICENSE.md` |
| `docker/` | the Compose file and its `.env` example |
| `plugin-api/` | plugin spec and manifest schema |
| `measurements/` | `5.0.0.md`, `5.0.1.md`, `6.0.0.md`, `6.0.1.md` (PXA Zoom Mini): the published numbers, with their method |
| `LICENSE` | MIT, for the docs and plugin API |
| `LICENSE-PXA-BINARY.md` | terms for the PXA binaries |
| `NOTICE.md` | third-party licence notices |

The PXA programs in the release packages, PXA Control included, are compiled binaries under LICENSE-PXA-BINARY.md; third-party licence notices are in NOTICE.md.

## Community

[Discord](https://discord.pxanetwork.com) · [Leaderboard](https://benchmarks.pxanetwork.com) · [Reddit](https://www.reddit.com/r/PXANetwork/). Bug reports: Discord support desk or an issue here (card, driver, version, log).

Run the benchmark in PXA Control (Benchmarks > Run benchmark), open Share your rig's speed, and post the image or the copied text in our benchmarks channel on [Discord](https://discord.pxanetwork.com), from the Discord account you linked in Control (Store > Link Discord). You get the Benchmarker role and our supporter models, once per Discord account and once per computer.
