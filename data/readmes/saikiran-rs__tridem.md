<picture><source media="(prefers-color-scheme: dark)" srcset="docs/media/tridem-dark.png"><img src="docs/media/tridem.png" width="360" alt="Tridem"></picture>

**Large language models on a few affordable graphics cards: a 95B model at 130 tokens/s on RTX 3060s.**

[Get started](#start) | [What you need](#what-you-need) | [Connect an agent](#6-connect-an-agent-or-an-app) | [API](#the-api) | [Benchmarks](docs/benchmarks.md) | [How it works](docs/how-it-works.md)

Tridem runs [Mistral 5 Nano](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) (NemoChonk-Nano-95B-A7B, a mixture-of-experts
model) on one or more 12 GB gaming cards plus normal system RAM, from [Unsloth's GGUF files](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF). All cards and the CPU
work on every layer together, instead of taking turns. It speaks the OpenAI API, with a 262,144-token context, thinking, tool calls and pictures.

**Made for NVIDIA RTX 30, 40 and 50 series cards.** Tested on the RTX 3060 and the RTX 3080 (10 GB, with a shorter context). The 40 and 50 series should work too, but nobody has tried them yet: if you have one, please tell us how it went.
See [What you need](#what-you-need) for the memory.

**Coming soon: Qwen models**, starting with Qwen4-35B-A3B and Qwen3.8-Flash-Next. For now Tridem runs Mistral 5 Nano only.

| Measured on 3x RTX 3060 12 GB, with [gpu-unlock](https://github.com/Zagitta/gpu-unlock) | |
|---|---|
| Writing, one chat (long coding answers) | **~130 tokens/s average, ~160 at its best** (best 5 seconds) |
| Writing, 4 chats at once | ~213 tokens/s together |
| Writing, 8 chats at once | ~249 tokens/s together |
| Editing: a file sent back with small changes | ~185 tokens/s |
| Reading a prompt | **~3,000 tokens/s** (3,355 at 8K, 2,805 at 93K) |
| Context | 262,144 tokens per chat |
| With **two** RTX 3060s | **109 tokens/s average, ~138 at its best**; reading ~2,700 |
| With **one** RTX 3060, 8-bit file (48 GiB of RAM) | **71 tokens/s average, ~90 at its best**; reading ~2,100 |
| With **one** RTX 3060, 4-bit file (48 GiB of RAM) | **73 tokens/s average, ~98 at its best**; reading ~2,100 |
| With **one** RTX 3060, 3-bit file (38 GiB of RAM) | **72 tokens/s average, ~94 at its best**; reading ~1,500 |
| With **one** RTX 3060, 2-bit file (**25 GiB of RAM**) | **86 tokens/s average, ~107 at its best**; reading ~1,680 |

> **These numbers were measured with [gpu-unlock](https://github.com/Zagitta/gpu-unlock) installed.** It is a kernel module that gives GeForce
> cards back the full speed of one kind of matrix multiplication (FP16 in, FP32 sums), which Tridem uses to read prompts. On our cards it raised
> that operation from 27 to 44-47 TFLOPS. Tridem works without it, but expect slower prompt reading; we have not measured by how much.
> It is stable for the RTX 30 series and experimental for the RTX 40 series; the RTX 50 series is not supported.
> It is a separate project that changes how your driver runs: read its instructions and risks first.

Test machine: Core i9-7920X (12 cores), 96 GB quad-channel DDR4-3200, PCIe 3.0 x16/x16/x8, driver 595, `UD-Q8_K_XL` model file unless noted.
How each number was measured is in [docs/benchmarks.md](docs/benchmarks.md).

## Side by side with Strata

[Strata](https://github.com/Niko1221/Strata) is the other engine made for this kind of model on small cards. We ran its release 0.2.44, unchanged, on the same machine with **one RTX 3060**, gpu-unlock included.
Both engines got the same requests with the same seeds, each with the model files recommended for it.

| One RTX 3060 | | Strata 0.2.44 | Tridem | |
|---|---|---:|---:|---:|
| 4-bit | Writing, average / at its best (tokens/s) | 61.5 / 83 | **73.0 / 98** | +19 / +17 % |
| | Reading a 16K / 93K prompt (tokens/s) | 1,601 / 1,475 | **2,157 / 1,953** | +35 / +32 % |
| | RAM used after the tests | **46.8 GiB** | 48.2 GiB | |
| 3-bit | Writing, average / at its best (tokens/s) | 50.4 / 65 | **72.3 / 94** | +43 / +44 % |
| | Reading a 16K / 93K prompt (tokens/s) | 1,065 / 1,015 | **1,539 / 1,426** | +45 / +40 % |
| | RAM used after the tests | 43.3 GiB | **38.5 GiB** | |
| 2-bit | Writing, average / at its best (tokens/s) | 58.8 / 69 | **86.0 / 107** | +46 / +55 % |
| | Reading a 16K / 93K prompt (tokens/s) | 1,141 / 1,079 | **1,709 / 1,570** | +50 / +46 % |
| | RAM used after the tests | 30.3 GiB | **24.5 GiB** | |

**Bold** is the better result. "At its best" is the fastest 5 seconds of each answer, averaged over the answers. Strata ran with and without its drafter; the table shows the better of the two for every speed. We measured speed, not which files answer better. Strata can do things that Tridem
cannot: it runs other models and AMD cards too. The files, settings and single runs are in [docs/benchmarks.md](docs/benchmarks.md#side-by-side-with-strata).

## Which computers it is for

Tridem is for computers whose cards are each too small for the model. It adds up what is there: the memory of every card, the CPU and the normal RAM.

| Your computer | What it does | State |
|---|---|---|
| One RTX 3060 and 64 GB of RAM | 71 tokens/s average, ~90 at its best, with the largest file | measured |
| One RTX 3060 and 32 GB of RAM | 86 tokens/s average, ~107 at its best, with the 2-bit file, whose answers are weaker | measured on a larger machine, where it used 25 GiB |
| Two or three RTX 3060s, added one at a time | 109 and 132 tokens/s average, ~138 and ~162 at their best | measured |
| An older workstation or desktop without AVX-512 | 70 tokens/s average, ~91 at its best, with one RTX 3060 | measured with the AVX2 build on the test machine |
| A Windows gaming PC: RTX 3080 10 GB, Ryzen 5 5600X, 64 GB of RAM | 40 to 43 tokens/s average, 55 to 59 at its best, with the 4-bit file; 21 and 28 with the 3-bit file | measured through the app and Docker Desktop; see [Windows](#windows) |
| Different NVIDIA cards together, such as an RTX 3060 and a 4070 | should run; the slowest card sets the pace, the smallest one the memory | never tried |

[Speeds on different computers](docs/results/README.md) has measured results, and one command to add yours.

## What you need

- **Cards:** NVIDIA RTX 30, 40 or 50 series. One card, or two to four equal ones. 12 GB each or more is best; 10 GB and 8 GB cards work with [limits](#limits). See [docs/hardware.md](docs/hardware.md).
- **RAM:** 64 GB runs everything. 32 GB is enough with a smaller file, see [Which file for your RAM](#which-file-for-your-ram).
- **CPU:** AVX2 (Intel Haswell 2013 or newer, any AMD Ryzen). AVX-512 is used when present. With one card that makes no clear difference for the 4-bit and 8-bit files; the 2-bit file writes 86 instead of 71 tokens/s, the 3-bit file 72 instead of 55.
- **Disk:** 35 to 65 GB on an SSD for the model, depending on the file, and 5 GB for the image (18 GB if you build it yourself).
- **Software:** Linux with the NVIDIA driver 580 or newer, Git, Python 3.10 or newer and Docker, set up as below. Or Windows 11 with Docker Desktop, see [Windows](#windows).

On Linux, once:

1. Install [Docker](https://docs.docker.com/engine/install/), unless you have it, and allow your user to use it: `sudo usermod -aG docker $USER`, then log out and in again.
2. Install the [NVIDIA container toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html), so that containers can use the cards. Do its section "Configuring Docker" too; it ends with a restart of Docker.
3. On Ubuntu and Debian: `sudo apt install git python3-venv`.

## Start

```bash
git clone https://github.com/saikiran-rs/tridem.git
cd tridem
./tridem.sh
```

On Windows the last line is `tridem.bat`. On Linux, do the three steps [above](#what-you-need) first.

This opens Tridem's terminal app. It shows your cards and memory and suggests settings that fit. When you press Start, it downloads the Tridem image (0.9 GB) and the model file you chose and starts Tridem. If you changed the code, it builds the image instead (10 to 15 minutes). Then it shows
the speed, the cards, the memory and the running requests. You can close it; Tridem keeps running, and `./tridem.sh` shows it again.

Tab and the arrow keys move, Space or Enter chooses; the mouse works too. While Tridem runs, the bottom line shows the keys for the log, the settings and stopping it. Stopping in the app removes the container, so start it again from the app.

![Setting up](docs/media/setup.png)

![Watching](docs/media/monitor.png)

`./tridem.sh --connect http://192.168.1.20:8080` only watches a Tridem on another computer (its key in `TRIDEM_API_KEY`).

### The chat page

Open `http://127.0.0.1:8080` in a browser.

- **Pictures:** add them with the button, paste them or drop them on the page.
- **Context ring:** the small ring beside the send button shows how full the chat's context is. Click it to see what uses the space: your messages, answers, thinking, pictures.
- **Details:** a panel with the writing and reading speed of this chat, how full its context is, how busy, warm and full each card, the CPU and the RAM are, how much of the model is on the cards, the speed of the whole server (all chats together, also those of
  other programs), and the tokens it has handled over its lifetime: input, cached input and output.
- **Light and dark:** it follows your system; the button at the top changes it.

Your chats are kept in that browser only; the server stores no text, only the lifetime token counts. The page loads nothing from the internet, not even its fonts.

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/media/chat-dark.png"><img alt="The chat page with the Details panel, on three RTX 3060 cards" src="docs/media/chat.png"></picture>

### Windows

The app runs on Windows itself; the engine runs in [Docker Desktop](https://www.docker.com/products/docker-desktop/) (WSL 2 mode), which brings its own support for NVIDIA cards.
**Tested on one Windows 11 PC** (RTX 3080 10 GB, 64 GB of RAM), from a fresh folder to a running chat. You need 64 GB of RAM, because Windows takes a good part of it.

1. Install Docker Desktop, Python and Git: `winget install Docker.DockerDesktop`, `winget install Python.Python.3.13` and `winget install Git.Git`. Start Docker Desktop once.
2. Get the code with the two `git` and `cd` lines [above](#start) and start `tridem.bat`. Docker may use only half of the RAM at first; the app says which two lines to write into `.wslconfig` to change that.
3. Choose a file and press Start. The first start downloads the image (0.9 GB) and then the model; put the model on an SSD.

Loading takes about four minutes. What was measured and what is left to do: [docs/windows.md](docs/windows.md). If you try it, please tell us how it went.

## Start by hand

On Linux, do the three steps under [What you need](#what-you-need) first. All commands run from the `tridem` folder.

### 1. Get the code

```bash
git clone https://github.com/saikiran-rs/tridem.git
cd tridem
```

### 2. Get the model

It takes three files: the model, the drafter (`mtp-...`, makes answers about 1.8x faster) and the picture file (`mmproj-...`). This command gets all three ([Unsloth's files](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF); the model has
[its own license](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)):

```bash
python3 -m venv ~/hf && ~/hf/bin/pip install -q huggingface_hub       # Hugging Face's download tool, in a folder of its own
~/hf/bin/hf download unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF --local-dir models \
  --include "UD-Q8_K_XL/*" --include "mtp-NemoChonk-Nano-95B-A7B-Preview-Q8_0.gguf" --include "mmproj-BF16.gguf"
```

The drafter and the picture file are 7 GB together. The smaller model files work the same way; take one of these patterns instead of `UD-Q8_K_XL/*`:

| File | Download pattern | Size | RAM used | Writing, average / at its best | Reading 16K |
|---|---|---:|---:|---:|---:|
| `UD-Q8_K_XL` | `UD-Q8_K_XL/*` | 58 GB | 48 GiB | 118.8 / 145 tokens/s | 3,011 tokens/s |
| `UD-Q4_K_XL` | `UD-Q4_K_XL/*` | 53 GB | 48 GiB | 118.6 / 151 | 3,036 |
| `UD-Q3_K_XL` | `*UD-Q3_K_XL.gguf` | 50 GB | 46 GiB | 120.4 / 153 | 2,898 |
| `UD-IQ3_XXS` | `*UD-IQ3_XXS.gguf` | 41 GB | 39 GiB | 117.7 / 154 | 2,815 |

Measured on the machine above with default options (three cards) and the engine of 2026-12-22; the current one writes 10 to 20 % faster. A smaller file saves RAM and disk, not time: all four write within 3 % of each other, and the 3-bit files read
prompts 3 to 8 % slower. There is a 2-bit file too (`*UD-IQ2_XXS.gguf`, 27 GB) for computers with little RAM; its answers are weaker. `UD-Q8_K_XL` and `UD-Q4_K_XL` hold the experts in the model's own 4-bit format, so start with one of these when you have the RAM. We checked that all four files answer, call tools, read pictures and find a fact in a 70,000-token
prompt. How well they answer is in the next section.

#### Which file for your RAM

The fewer cards you have, the more of the model sits in RAM. Tridem's own use, measured with two chats, no parked chats and no pictures (those add about 0.5 GiB), and the writing speed, average / at its best:

| | `UD-IQ2_XXS` (27 GB, `*UD-IQ2_XXS.gguf`) | `UD-IQ3_XXS` (41 GB) | `UD-Q8_K_XL` (58 GB) |
|---|---:|---:|---:|
| **One** RTX 3060 | **25 GiB**, 86.0 / 107 tokens/s | 38 GiB, 72.3 / 94 tokens/s | 48 GiB, 71.0 / 90 tokens/s |
| **Two** | 15 GiB, 120.7 / 147 | 29 GiB, 107.4 / 131 | 39 GiB, 107.2 / 135 |
| **Three** | 8.4 GiB, 150.0 / 175 | 22 GiB, 132.6 / 180 | 31 GiB, 135.1 / 171 |
| Right answers to 800 test questions | 620 (77.5 %) | 649 (81.1 %) | 651 (81.4 %) |

- `UD-IQ3_XXS` answered as well as the largest file; two questions are within chance.
- `UD-IQ2_XXS` is clearly weaker. Take it when nothing else fits, for example with one card and 32 GB.
- With one card, `UD-IQ3_XXS` writes as fast as the largest file and leaves 10 GiB more RAM free; the largest file reads prompts 40 % faster. Without AVX-512 the largest file writes faster too (70 against 55 tokens/s).
- One card depends on the CPU much more than three: with 6 worker threads instead of 11 it wrote a third slower.

All with gpu-unlock on the test machine above. The options for this: `--parallel 2 --park-gib 0` with one card, plus `--share-context` with two or three. The questions come from HellaSwag and WinoGrande; details in
[docs/benchmarks.md](docs/benchmarks.md).

### 3. Get the image

```bash
docker pull ghcr.io/saikiran-rs/tridem
docker tag ghcr.io/saikiran-rs/tridem tridem
```

That is a 0.9 GB download. Or build it yourself, for example after changing the code:

```bash
docker build -f docker/Dockerfile -t tridem .
```

Building takes 10 to 15 minutes, downloads 5 GB first and needs 18 GB on the disk. Docker may warn that its own "legacy builder" is old; that does not matter. Six numbered steps, `[1/6]` to `[6/6]`, run once for each CPU type (AVX2 and AVX-512); the long ones report every 30 seconds.

### 4. Run

```bash
docker/run.sh -m models --port 8080
```

| Option | Default | |
|---|---|---|
| `-m`, `--model` | | the folder with the files, or one `.gguf` when the folder has several models |
| `--host` | `127.0.0.1` | address to listen on; `0.0.0.0` lets [other computers](#from-other-computers) in |
| `--port` | `8080` | port to listen on |
| `--api-key` | none | key that clients must send |

Everything else goes to the server, see [Options that matter](#options-that-matter). With one card, for example with the 2-bit file in 25 GiB of RAM:

```bash
docker/run.sh -m models --gpus 0 --parallel 2 --park-gib 0
```

It prints the addresses for the browser and for other programs.

### 5. Test

Loading takes about 1.5 minutes on the test machine. Then open `http://127.0.0.1:8080` in a browser, or:

```bash
curl http://127.0.0.1:8080/v1/chat/completions -H 'Content-Type: application/json' \
  -d '{"model": "mistral-5-nano", "messages": [{"role": "user", "content": "Build a snake game in one HTML file."}]}'
```

The answer comes in one piece (JSON) when it is complete, which can take two minutes; with `"stream": true` in the request it comes while it is written.

### 6. Connect an agent or an app

Tridem speaks the OpenAI API, and it is on as soon as the model has loaded. Any program that lets you enter your own OpenAI address can use it:

| Setting | Value |
|---|---|
| Base URL | `http://127.0.0.1:8080/v1` |
| API key | none needed; if the program insists on one, type anything |
| Model | `mistral-5-nano` |

Many programs read the first two from the environment:

```bash
export OPENAI_BASE_URL=http://127.0.0.1:8080/v1
export OPENAI_API_KEY=anything
```

Example: [opencode](https://opencode.ai), in the file `~/.config/opencode/opencode.json` (create the folder if it is not there):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "tridem/mistral-5-nano",
  "provider": {
    "tridem": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Tridem",
      "options": { "baseURL": "http://127.0.0.1:8080/v1", "apiKey": "anything" },
      "models": {
        "mistral-5-nano": {
          "name": "Mistral 5 Nano",
          "limit": { "context": 262144, "output": 32768 },
          "modalities": { "input": ["text", "image"], "output": ["text"] },
          "tool_call": true
        }
      }
    }
  }
}
```

### From other computers

| Start `docker/run.sh -m models` with | Who can use it |
|---|---|
| nothing else | this computer, without a key |
| `--api-key KEY` | this computer, with the key |
| `--host 0.0.0.0 --api-key KEY` | every computer in your network, with the key |
| `--host 0.0.0.0` | every computer in your network, without a key. Tridem warns about it; `--no-api-key` hides the warning |

On the other computer use the address that Tridem prints at the start, for example `http://192.168.1.20:8080/v1`, and the same key. (`0.0.0.0` only means "listen everywhere"; it is not an address to type in.)

Programs have a field for the key; with `curl` it is a header, and the chat page asks for it when you open it:

```bash
curl http://192.168.1.20:8080/v1/models -H 'Authorization: Bearer KEY'
```

A key typed in a command stays in the shell's history. To avoid that, type `read -rs TRIDEM_API_KEY; export TRIDEM_API_KEY`, then the key, and leave `--api-key` out; or put the key alone into a file and use `--api-key-file FILE`.
In the terminal app this is the setting "Reachable from"; the app makes a key itself, keeps it for the next starts and shows it with the letter `k`. Keep it [on your home network](#security-and-downloads).

### Logs, stopping and errors

```bash
docker logs -f tridem      # loading progress and errors
docker stop tridem         # stop
docker start tridem        # start again with the same options
docker rm tridem           # after stopping: remove it, to start with other options
```

After a restart of the computer Tridem is stopped: `docker start tridem`.

| What you see | What to do |
|---|---|
| `Tridem is running already` | open its page; for other options first `docker stop tridem`, then `docker rm tridem` |
| `there is a stopped container "tridem"` | `docker start tridem`, or remove it as above to use other options |
| `containers cannot see the cards` | install the NVIDIA container toolkit and restart Docker, see [What you need](#what-you-need) |
| `you may not use Docker yet` | run the command it names, then log out and in again |
| `no such file or folder` | check the path after `-m` |
| `there is no Tridem image yet` | do step 3 first |
| `several models in ...` | copy one of the `-m` lines it prints |
| `warning: no drafter` | download the `mtp-...` file too, see step 2 |
| `warning: no API key` | everyone in your network can use the model: add `--api-key`, or `--no-api-key` if that is what you want |
| HTTP 401, `a valid API key is required` | the program has to send the key that Tridem was started with |
| `another program uses port 8080` | choose another `--port`, or stop the other program |
| HTTP 503, `the engine is starting` | it is still loading: about 1.5 minutes on the test machine, longer from a slow disk |
| The browser gets no answer | Tridem stopped: `docker logs tridem` says why |

### Security and downloads

The chat page is part of the server and opens at its address; the terminal app is a separate program that you can leave out. The running server connects to nothing.

- **Keep it on your home network.** The connection is plain HTTP: on a network you do not trust, or from the internet, put a VPN or an HTTPS proxy in front. A port that Docker opens is not blocked by `ufw`.
- **The key opens everything:** the API, the chat page and `/status`. The browser keeps it, and your chats, unencrypted in its local storage.
- **Without a key** only this computer can reach it, unless you start it with `--host 0.0.0.0`: then everyone in your network can use the model and see `/status`. Other web sites open in your browser are refused in both cases.

| What is downloaded | When | From |
|---|---|---|
| Model, drafter and picture files | by you, or by the app when files are missing | Hugging Face, fixed versions; the app checks their SHA-256 |
| The Tridem image of the newest release | first start of the terminal app, or step 3 | GitHub (`ghcr.io`), built there from the code of the release |
| Base images `nvidia/cuda` and `python` | only if you build the image | Docker Hub |
| `libgomp1` | only if you build the image | Debian |
| `tiktoken`, `pillow` and the packages they need | only if you build the image | PyPI |
| `textual` and the packages it needs | first start of the terminal app | PyPI |

### Without Docker

You need the code and the model (steps 1 and 2 above), `make`, `g++`, Python 3.11 or newer with `python3-venv`, and the [CUDA toolkit](https://developer.nvidia.com/cuda-downloads) 12.8 or newer: on that page the package `cuda-toolkit` is enough (9 GB on the
disk); your NVIDIA driver stays as it is. In the `tridem` folder:

```bash
make -C engine NVCC=/usr/local/cuda/bin/nvcc -j4                      # once, 2 to 3 minutes
python3 -m venv server/.venv && server/.venv/bin/pip install -r server/requirements.txt      # once

sudo prlimit --pid $$ --memlock=unlimited && PYTHONPATH=server \
  server/.venv/bin/python -m tridem_server -m models/UD-Q8_K_XL/NemoChonk-Nano-95B-A7B-Preview-UD-Q8_K_XL-00001-of-00002.gguf \
  --mtp models/mtp-NemoChonk-Nano-95B-A7B-Preview-Q8_0.gguf --mmproj models/mmproj-BF16.gguf --expert-profile server/expert-profile.txt
```

`prlimit` lets this terminal lock memory: the engine keeps its part of the model in RAM. With another model file, put its name after `-m`; of a file in two parts the first one. Tridem runs in this terminal and writes its log there; Ctrl+C stops it. Steps 5 and 6 work the same way, in a second terminal. `PYTHONPATH=server server/.venv/bin/python -m tridem_server --help` lists the options.

## Options that matter

| Option | Default | |
|---|---|---|
| `--parallel` | 4 | chats at once; further requests wait |
| `--park-gib` | 4 | RAM for chats that lost their place, so they continue without reading everything again |
| `--share-context` | off | all chats share one context, which saves about 1.5 GiB of RAM per card for each further chat. It lies in VRAM, so a few experts fewer fit there; with one card it costs 2 to 10 % of the writing speed |
| `--gpus` | all, up to four | which cards, numbered as in `nvidia-smi` |
| `--totals-file` | off; on in Docker | keeps the lifetime token counts in this file. In Docker they live in the volume `tridem-data` |
| `--cache-type` | q8_0 | format of the K/V cache: 8 bits (`q8_0`) or 16 bits (`f16`). `f16` takes twice the VRAM for it, works only with `--share-context`, and with one card read a 95,000-token prompt about a third slower |
| `--effort` | high | thinking level when a request names none: low, high, max (the model has no "off") |

`docker run --rm tridem --help` lists all of them.

## The API

`/v1/chat/completions`, `/v1/completions`, `/v1/models`, `/health`, and `/status` with the live numbers the app shows (no prompt or answer text). Streaming, tools (`tool_choice` auto, required, none or a named tool), `response_format` with a JSON schema,
`reasoning_effort`, pictures as `data:` URLs, `seed`, `stop`, prompt progress for long prompts (`return_progress`) and what fills the context (`return_context`: tokens of instructions, messages, answers, thinking and pictures). `/v1/models` describes the model (context, inputs, thinking levels),
so clients can configure themselves; it answers with status 503 until the model has loaded.

Not there: presence, frequency and repetition penalties, `logprobs`, `n` above 1, pictures from web links (the server never fetches anything), Anthropic's API.
A JSON schema is given to the model as an instruction, not enforced while it writes.

## Limits

- One model for now: NemoChonk-Nano-95B-A7B, in the five files named above. Unsloth has more sizes; the others are untested. [Qwen models are next](#plan).
- The 2-bit and 3-bit files cost the CPU more time per expert, with AVX2 about twice as much for 3 bits. On a six-core PC the 4-bit file wrote twice as fast as the 3-bit file, so take the 4-bit file if it fits.
- One, two and three cards are tested. Four cards should work (the engine accepts up to four) but were never tried; five or more do not.
- A 10 GB card works with 131,072 tokens of context (`--ctx 131072 --share-context`); 262,144 did not fit.
- 8 GB cards: two or three together keep the full context. A single one has no room for the drafter, so Tridem leaves it out and writes slower; use `--parallel 2 --park-gib 0 --share-context --ctx 131072` (the app chooses this by itself). Speeds are in [docs/hardware.md](docs/hardware.md#cards-with-8-gb). Tested by leaving 4 GB of each 12 GB card unused, not with real 8 GB cards.
- Windows was tested on one PC only, with Windows 11 and one 10 GB card.
- The same seed can give a different answer: sums are added in a varying order.

## Plan

Updates roughly weekly. Next: easier and lighter on [Windows](docs/windows.md), a stock number without gpu-unlock, tests on RTX 40 and 50 cards (reports welcome), desktop CPUs with two memory channels.

Coming soon: **Qwen models**. Qwen4-35B-A3B comes first, then Qwen3.8-Flash-Next, which is built the same way.

## Changing Tridem

Reports, speeds, ideas and code are welcome: [CONTRIBUTING.md](CONTRIBUTING.md), and [AGENTS.md](AGENTS.md) for coding agents. Security problems: [SECURITY.md](SECURITY.md).

[docs/testing.md](docs/testing.md) says which tests a change needs. `python tests/ways.py` lists the ways to run Tridem and which of them have to be tested again.

## Credits

- [Unsloth](https://huggingface.co/unsloth) made the model files, [Mistral AI](https://mistral.ai) the model.
- [llama.cpp](https://github.com/ggml-org/llama.cpp) defined the GGUF file format and its quantizations (MIT, see [NOTICE](NOTICE)).
- [gpu-unlock](https://github.com/Zagitta/gpu-unlock) by Zagitta.

Tridem is a [MapleHat](https://www.maplehat.com/) project, created by [saikiran-rs](https://github.com/saikiran-rs). Its code is under the [MIT license](LICENSE); the image also holds parts of NVIDIA's CUDA toolkit under NVIDIA's license, see [NOTICE](NOTICE). It is not affiliated with Mistral AI or NVIDIA.
