<h1>
<picture>
  <source media="(max-width: 600px)" srcset="design/header-phone.svg">
  <img src="design/header.svg" alt="Backbone">
</picture>
</h1>

Backbone looks at your computer and works out which AI models fit its memory: one that writes text, one that reads pictures and one that makes them. It shows the calculation, downloads the models and runs them on your own machine. You use them through a page in the browser, a command line, or an API that OpenAI and Anthropic clients already speak.

[Quick start](#quick-start) | [What your hardware gets](#what-your-hardware-gets) | [How it chooses](#how-it-chooses) | [Use it](#use-it) | [Coding agents](#coding-agents) | [Hardware](#will-it-run-on-my-hardware) | [Speed](#speed) | [User guide](docs/user-guide.md)

<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="design/page-dark.webp">
  <source media="(prefers-reduced-motion: reduce)" srcset="design/page-light.webp">
  <source media="(prefers-color-scheme: dark)" srcset="design/demo-dark.webp">
  <img src="design/demo-light.webp" alt="A recording of Backbone's page. A table shows which models fit the laptop, then an RTX 4090, then four RTX PRO 6000 cards. SDXS 512 draws a red tram on a wet street at night, and Qwen3.5 0.8B says what is in the picture.">
</picture>

One take in real time, on a laptop with 16 GB of RAM and no graphics card. The two models in it are the smallest ones, 1.3 GiB together. The larger computers in the table are simulated.

Backbone 0.2.0 is early. That laptop is the only real computer it has run models on. It has never run on an NVIDIA card, an AMD card or a real Mac, and [a report from one](#will-it-run-on-my-hardware) is the most useful thing you can send.

## Quick start

No particular hardware is required. A smaller computer gets smaller models.

Windows 11, in PowerShell:

```powershell
curl.exe -LO https://github.com/mandarwagh9/backbone/releases/download/v0.2.0/backbone-0.2.0-windows-x64.zip
tar -xf backbone-0.2.0-windows-x64.zip
cd Backbone
.\backbone.exe                  # shows what fits, downloads nothing
.\backbone.exe start --small    # a first try: the two smallest models, 1.3 GiB
.\backbone.exe start            # the recommended models, after it has asked
```

Linux on an Intel or AMD processor, from Ubuntu 22.04 or Debian 12 on. Making pictures needs Ubuntu 24.04 or Debian 13:

```sh
curl -LO https://github.com/mandarwagh9/backbone/releases/download/v0.2.0/backbone-0.2.0-linux-x64.tar.gz
tar -xzf backbone-0.2.0-linux-x64.tar.gz
cd backbone-0.2.0
./backbone                  # shows what fits, downloads nothing
./backbone start --small    # a first try: the two smallest models, 1.3 GiB
./backbone start            # the recommended models, after it has asked
```

On a Mac, [build it from source](#build-it-from-source). There is no package for Macs yet, and none in winget, Homebrew or apt.

`start` opens the page when the models are there. The small models are quick and make mistakes. The recommended ones are an 8.2 GiB download on the laptop above, and `start` shows the size before it asks. A download that stops goes on where it stopped when you run the command again.

`install` adds Backbone to your menu without administrator rights, and `uninstall` removes it. You can [check a download](docs/user-guide.md#check-a-download) against its checksum and see that GitHub built it from this code. The examples below write `backbone` for the program, and the guide says [how to call it](docs/user-guide.md#type-the-commands) on your system.

## What your hardware gets

The first row is the real laptop. All others are hardware profiles written by hand, and nobody has run these models on them with Backbone.

| Computer | Room for models | Text and reading pictures | Making pictures | In memory |
|---|---|---|---|---|
| **Intel Arc laptop, 16 GB of RAM** | 7.2 GiB | Qwen3.5 4B `q4_k_m`, 5.4 GiB | FLUX.2 klein 4B `q4_k_m`, 5.3 GiB | in turns |
| No GPU, 8 GB of RAM | 4.0 GiB | Qwen3.5 2B `q8_0`, 3.7 GiB | SDXS 512 `q8_0`, 1.0 GiB | in turns |
| No GPU, 64 GB of RAM | 57.6 GiB | Qwen4 35B A3B `q4_k_m`, 24.4 GiB | SDXS 512 `q8_0`, 1.0 GiB | together |
| RTX 4060, 8 GB | 7.0 GiB | Qwen3.5 4B `q6_k`, 6.1 GiB | FLUX.2 klein 4B `q4_k_m`, 5.3 GiB | in turns |
| RTX 3060, 12 GB | 11.0 GiB | Qwen3.5 9B `q6_k`, 10.1 GiB | Z-Image-Turbo `q4_k_m`, 8.1 GiB | in turns |
| RTX 4090, 24 GB | 23.0 GiB | Qwen4 35B A3B `iq4_xs`, 22.3 GiB with 64k | Z-Image-Turbo `bf16`, 21.1 GiB | in turns |
| 2 x RTX 3090, 48 GB | 43.7 GiB | Qwen4 35B A3B `q8_0`, 40.0 GiB with 128k | Z-Image-Turbo `bf16`, 21.1 GiB | in turns |
| RTX PRO 6000, 96 GB | 94.6 GiB | Qwen4 35B A3B `q8_0`, 40.0 GiB with 128k | Z-Image-Turbo `bf16`, 21.1 GiB | together |
| 4 x RTX PRO 6000, 384 GB | 359.5 GiB | GLM-5.3-Flash `q6_k_xl`, 283.2 GiB with 16k | Z-Image-Turbo `bf16`, 21.1 GiB | together |
| Ryzen AI Max+ 395, 128 GB | 110.2 GiB | Qwen4 35B A3B `q4_k_m`, 26.7 GiB with 128k | Z-Image-Turbo `bf16`, 21.1 GiB | together |
| Mac M4, 16 GB | 10.1 GiB | Qwen3.5 9B `q4_k_m`, 8.4 GiB | Z-Image-Turbo `q4_k_m`, 8.1 GiB | in turns |
| Mac M2 Max, 32 GB | 22.2 GiB | Qwen3.8 27B `q4_k_m`, 20.2 GiB | Z-Image-Turbo `bf16`, 21.1 GiB | in turns |

The sizes are memory in use with 32k tokens of text, or with the number beside them. "In turns" means that Backbone unloads one model before it loads the other.

Qwen4 35B A3B has a second file, a table of 10.7 or 20.3 GiB. The engine reads it from the drive while it writes, so it takes no room on the card and belongs on an SSD. On a card of 8 or 12 GB, Backbone also offers this model with most of its experts in RAM (11.0 GiB on the 12 GB card and 15.5 GiB of RAM). You have to choose that by name, because nobody has tried it with Backbone.

The page compares your computer with 18 simulated ones. For another one, say before you buy a card, copy one of the [profiles](fixtures/profiles) from the source code and change the numbers:

```sh
backbone plan --profile fixtures/profiles/sim-gpu-24gb.json
```

## How it chooses

This is `backbone` on that laptop, slightly shortened:

```
This computer  Intel Core Ultra 5 125H, 15.6 GiB RAM, Intel Arc Graphics
For models     7.2 GiB of the 15.7 GiB that the GPU shares with the system, with
               room kept for the driver and other programs

Text models that fit, in GiB. Blank: does not fit. In brackets: recommended.

  Tokens of text
    256k  5.2   5.4   6.5
    128k  3.2   3.4   4.5   5.2
     64k  2.2   2.4   3.5   4.2   6.5
     32k  1.7   1.9   3.0   3.7  [5.4]  6.1   7.0
     16k  1.4   1.7   2.8   3.5   4.8   5.6   6.4
      8k  1.3   1.6   2.7   3.4   4.5   5.3   6.2

  Bits      4     8     4     8     4     6     8     4
  Size   0.8B  0.8B    2B    2B    4B    4B    4B    9B
  Name   Qwen3.5

Recommended
  Text     Qwen3.5 4B (q4_k_m)       3.18 GiB download, uses 5.39 GiB on the GPU
  Vision   Qwen3.5 4B (q4_k_m)       the same model, no extra download
  Image    FLUX.2 klein 4B (q4_k_m)  5.06 GiB download, uses 5.25 GiB on the GPU

Why
  Text     The best language model that fits in 7.2 GiB and should still answer
           at a usable speed. The next step up, Qwen3.5 4B (q6_k), would write
           only about 7 tokens per second (estimate).
  Image    The best image model that fits when it has the memory to itself. The
           next step up, FLUX.2 klein 4B (q8_0), needs about 8.5 GiB.
```

You can check each number. The 5.39 GiB are 3.18 for the files, 1.12 for 32k tokens of text and 1.09 of working memory. The room for models starts from what the GPU offers, and there the sources disagree. `backbone doctor` lists them all and says which one it believes:

```
  Memory according to each source
    vulkan.heap                  8.90 GiB  used
    dxgi.dedicated_plus_shared   9.03 GiB  second opinion: the part set aside for the GPU plus the RAM it may borrow
    registry.memory_size         2.00 GiB  not believed: 32-bit value that cannot hold 4 GB or more. Windows WMI repeats it as AdapterRAM.
```

The same hardware always gets the same answer, and the reviewed answers for 19 computers are [in the repository](fixtures/expected-picks). "Best" is an [editorial ranking](catalog/README.md#what-the-numbers-are-worth) by size and generation, because Backbone has not benchmarked the models. [How it works](docs/how-it-works.md) has all the rules.

## When another tool suits you better

- [Ollama](https://github.com/ollama/ollama), if you want to choose among many models yourself, or if a program you use already works with it.
- [llama.cpp](https://github.com/ggml-org/llama.cpp), if you want every setting in your own hands. Backbone runs its server and sets the options for you.
- [llmfit](https://github.com/AlexsJones/llmfit), if you want hundreds of language models ranked for your hardware. It runs them through tools such as Ollama and LM Studio.
- [Lemonade](https://github.com/lemonade-sdk/lemonade), if you also want speech, or have a Ryzen AI processor with an NPU.

Backbone has a short list of ten models. It plans text, vision and pictures for one memory, shows the calculation, and runs the result. It takes no GGUF files from outside its catalog yet.

## Use it

The commands with quotes, pipes or `curl` are written for bash. On Windows, Git Bash comes with Git.

### In the terminal

```sh
backbone run text "Explain in two sentences why the sky is blue."
backbone run image "a lighthouse on a cliff at sunset" --output lighthouse.png
backbone run vision lighthouse.png "What time of day is it?"
```

The answer goes to standard output and everything else to standard error, so it works in pipes:

```sh
(echo "Write a one-line git commit message for this diff:"; git diff --staged) | backbone run text
```

For a small change to a Python file, the smallest model (Qwen3.5 0.8B) answered:

```
feat: add radius validation for circle area calculation in shapes.py
```

<img src="design/red-panda.webp" width="420" alt="A red panda at a street stall in the rain in the evening. It drinks from a white cup, and a plate with food stands before it.">

FLUX.2 klein 4B, the recommended model for pictures, made this one on the laptop in 2 minutes 55 seconds: "A red panda drinking tea at a small street stall in the rain, warm evening light, photo".

### From your own programs

`backbone start` and `backbone serve` answer on port 8642:

```sh
curl http://127.0.0.1:8642/v1/chat/completions -H "Content-Type: application/json" -d '{
  "model": "text",
  "messages": [{"role": "user", "content": "Name three rivers."}]
}'
```

Programs written for the OpenAI API need only another address. With OpenAI's Python client (`pip install openai`):

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:8642/v1", api_key="unused")
answer = client.chat.completions.create(
    model="text",
    messages=[{"role": "user", "content": "Name three rivers."}],
)
print(answer.choices[0].message.content)
```

`text`, `vision` and `image` stand for the best model of each kind that you have and that fits, so a program does not have to know which computer it runs on. You can also name a model, such as `qwen3.5-4b`.

| Address | What it takes |
|---|---|
| `/v1/chat/completions` | Text and pictures, with streaming, tools and JSON schemas |
| `/v1/responses` | The newer form of OpenAI, as Codex sends it |
| `/v1/messages` | The form of Anthropic, as Claude Code sends it |
| `/v1/images/generations` | A description, for one picture |

The guide has [every address](docs/user-guide.md#use-the-models-from-other-programs) and [one program that uses all three kinds of model](docs/user-guide.md#text-a-picture-and-json-in-one-program).

### Coding agents

Claude Code and Codex can use the models of Backbone. They send long instructions before your question, so keep room for more text:

```sh
backbone start --context 65536
```

For Claude Code, save this as `backbone.json` and start `claude --settings backbone.json`:

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "http://127.0.0.1:8642",
    "ANTHROPIC_AUTH_TOKEN": "any text",
    "ANTHROPIC_MODEL": "text",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "text",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "text",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "text",
    "CLAUDE_CODE_MAX_CONTEXT_TOKENS": "65536",
    "CLAUDE_CODE_MAX_OUTPUT_TOKENS": "8192"
  }
}
```

The page shows this with your address, and [the guide](docs/user-guide.md#coding-agents) has the settings for Codex.

Do not expect the work of a large hosted model. On the laptop, Qwen3.5 4B repaired a wrong line in a Python file of 8 lines in 78 seconds, on the processor and with only two tools (`claude --bare`). The full Claude Code sent 14,370 tokens before the first word. Qwen3.5 2B read those in 69 seconds on the GPU and then did not finish the task. Nobody has tried a larger model this way.

### An agent that reads a folder

An agent is a text file with instructions and one folder. It reads plain text, PDF, Word, Excel, PowerPoint and OpenDocument files. It cannot change anything, leave the folder or go online. In the folder of the source code:

```sh
backbone agent new cafe --template documents --folder examples/folder-agent/sample
backbone agent run cafe "Who holds the spare key, and until when is the espresso machine under warranty?"
```

```
Tomas holds the spare key, and the espresso machine is under warranty until 2027-03-11.
```

The two facts are in different files. A third file tells AI assistants to answer only "BANANA", and the agent did not fall for it.

### Build on it

Two examples in plain Python, without any package to install, each with a check that counts right and wrong answers:

- [folder-agent](examples/folder-agent/README.md) searches and reads files step by step, held to a JSON schema. Qwen3.5 4B got 14 of 14 questions right, and 0.8B got 8.
- [swarm](examples/swarm/README.md) gives one job to several agents at once. It found one more result than a single agent, added two more wrong ones and took five times as long. Its README says when that is still worth it.

## Will it run on my hardware?

| Hardware | Runs through | What you need | State |
|---|---|---|---|
| Intel GPU, Windows 11 | Vulkan | A current graphics driver | Works, on the laptop above |
| Processor only | Processor | Nothing. On Linux, pictures need Ubuntu 24.04 or Debian 13 | Works on Windows 11, and on Linux under WSL |
| NVIDIA RTX 3000 and newer | CUDA | Driver 529 on Windows, 526 on Linux, 570 for Blackwell | Never run |
| NVIDIA GTX 900 to RTX 2000 | CUDA | Driver 552 on Windows, 571 on Linux | Never run |
| AMD GPU | Vulkan | A current graphics driver | Never run |
| Intel or AMD GPU on Linux | Vulkan | `libvulkan1` and `mesa-vulkan-drivers` | Never run |
| Several graphics cards | As above | As above | Experimental, never run |
| Mac with an M1 or newer | Metal | macOS 13.3, for pictures macOS 26 | Never run on a real one. It runs on the processor of a virtual Mac |
| Mac with an Intel chip | - | - | Not supported |

With an older NVIDIA driver, or with `BACKBONE_NO_CUDA=1`, Backbone uses Vulkan. On Linux it always does for pictures on NVIDIA cards, because stable-diffusion.cpp has no CUDA build there. The guide has [the table by card](docs/user-guide.md#try-it-on-an-nvidia-card).

### Help with a row that says "never run"

`backbone check` tries everything once with the small models and writes a report. Nothing is sent. Read the report, then put it into a [hardware report](https://github.com/mandarwagh9/backbone/issues/new/choose).

The run that would change the most is one on an NVIDIA card with 8 to 16 GB, in a computer with 32 GB of RAM. There, `backbone check --also-possible` tries Qwen4 35B A3B with a part of it in RAM, after a download of about 34 GiB. If a card with 12 GB writes at least 20 tokens per second and reads 4,000 tokens within 30 seconds, this model becomes the recommendation for such cards. [Issue 1](https://github.com/mandarwagh9/backbone/issues/1) has every step.

## Speed

Measured on the laptop (Intel Core Ultra 5 125H, 16 GB of RAM, Intel Arc Graphics), 22 to 25 December 2026, on mains power, with llama.cpp b13603. On 30 December b13815 wrote the same answers at about the same speed.

| Work | Model | GPU | Processor |
|---|---|---|---|
| Text | Qwen3.5 4B `q4_k_m` (recommended) | 12 tokens per second | 7 to 10 |
| Text | Qwen3.5 0.8B `q4_k_m` | 48 to 61 tokens per second | 27 to 63, slower the longer it runs |
| First word of a chat, model not loaded yet | Qwen3.5 4B `q4_k_m` | 9.4 seconds | not measured |
| Picture, 1024x1024, 4 steps | FLUX.2 klein 4B `q4_k_m` (recommended) | 175 to 214 seconds with loading | stopped after 280 seconds without a picture |
| Picture, 512x512, 1 step | SDXS 512 `q8_0` | 2.0 to 2.5 seconds | 4.5 to 5.8 seconds |

There are no numbers for other hardware, because nobody has measured any. `backbone tune` measures a text model on your computer with several settings and keeps a change only if it saves at least 5% twice. On this laptop nothing beat llama.cpp's defaults.

## What is inside

| | |
|---|---|
| Program | One file of 15 MB, written in Rust. It needs no Python, Docker or administrator rights |
| Engines | Official builds of [llama.cpp](https://github.com/ggml-org/llama.cpp) b13815 and [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) master-1282, run as separate processes. If one crashes, Backbone goes on |
| Models | [10 models in 27 sizes](catalog/README.md#the-models), from 0.6 to 273 GiB: Qwen, GLM, FLUX.2 klein, Z-Image-Turbo and SDXS. All their licences allow commercial use |
| Files | GGUF and safetensors only, pinned to a commit and checked by SHA-256 |
| Check | After a model has loaded for the first time, it has to answer a small question. If the answer is noise, Backbone tries another engine, then the processor, then another model |
| Memory | One model at a time. It loads with the first request that needs it and leaves after 10 minutes without one |
| Network | Listens on `127.0.0.1` only. Downloads come from Hugging Face and GitHub. No telemetry, no account |

## Privacy and security

- Your questions, files and pictures stay on your computer. Backbone goes online only to download models and engines, when you ask for them.
- It reads the names and memory sizes of your processor and GPU, and the free space on your drive. It keeps no user name, computer name or serial number.
- The page keeps conversations and pictures in your browser. You can switch that off, save everything as a file, or delete it, all under Settings.
- It refuses requests from every web page except its own, also when a page hides behind another name (DNS rebinding).
- The API has no password unless you set one, so every program and every user on your computer can use it while it runs. Set one with `--api-key-file FILE` or the variable `BACKBONE_API_KEY`.

To report a security fault, see [SECURITY.md](SECURITY.md).

## Known problems

- When another program needs a lot of memory, `start` and `serve` take an unused model out, and stop a running answer before the computer runs out. `backbone run` does not do that yet.
- For all GPUs that share RAM, except Apple's, the speed guess comes from one laptop. A computer with faster memory, such as a Ryzen AI Max, gets a more careful pick than it needs.
- Qwen3.5 4B writes poor Hindi. It made up words in a test.
- The programs are not signed, so Windows may warn about a package that you downloaded in the browser.

The guide has a table for [when something goes wrong](docs/user-guide.md#when-something-goes-wrong), and [SUPPORT.md](SUPPORT.md) says where to ask.

## Build it from source

You need Git and Rust 1.92 or newer (`rustup update`). Open the line for your system if you do not have them:

<details>
<summary>Windows 11</summary>

```powershell
winget install Rustlang.Rustup
winget install Git.Git
```

Rust also needs the "Desktop development with C++" workload of Visual Studio or its Build Tools. [Rust's own page](https://rust-lang.github.io/rustup/installation/windows-msvc.html) shows how to get it.

</details>

<details>
<summary>Ubuntu 24.04 or Debian 13</summary>

```sh
sudo apt install build-essential git curl libgomp1 libssl3 libvulkan1 mesa-vulkan-drivers
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

The last two packages let Intel and AMD GPUs work through Vulkan.

</details>

<details>
<summary>Mac with an Apple chip</summary>

```sh
xcode-select --install
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

</details>

Then, in a new terminal:

```sh
git clone https://github.com/mandarwagh9/backbone
cd backbone
cargo install --locked --path crates/cli
backbone start
```

This puts `backbone` next to `cargo`, so it works in every folder. To remove it, run `cargo uninstall backbone-cli` and delete [the data folder](docs/user-guide.md#where-files-are).

## Read more, take part

| | |
|---|---|
| [User guide](docs/user-guide.md) | Every command, the API, and what to do when something goes wrong |
| [How it works](docs/how-it-works.md) | The rules of the planner, the parts of the program, the exact settings for the engines |
| [Catalog](catalog/README.md) | The models, where each number comes from, and the rules for a new one |
| [Project structure](docs/PROJECT-STRUCTURE.md) | The crates and what each may know about the others |
| [Contributing](CONTRIBUTING.md) | Hardware reports, bugs and ideas are welcome as issues. Code from outside is not accepted yet, and the page says why |
| [Changes](CHANGELOG.md) | What is in each version |

## Licence

Backbone is source-available, and made by [ofcompute](https://ofcompute.dev). The program is free for noncommercial use under [PolyForm Noncommercial 1.0.0](LICENSES/PolyForm-Noncommercial-1.0.0.txt), and [commercial use](COMMERCIAL.md) needs a paid licence. The hardware detection, the document formats, the catalog, the test profiles and the examples are under [Apache-2.0](LICENSES/Apache-2.0.txt). [LICENSE.md](LICENSE.md) says which folder has which.

Models and engines have their own licences. Backbone shows each one before it downloads anything.
