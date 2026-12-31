<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/beebit.svg" />
  <img src="assets/beebit-light.svg" width="76" height="76" alt="BeeBit logo" />
</picture>

# BeeBit

**Run AI models on your own computer. No graphics card, nothing to install, works offline.**

One file of about 3.3 MB, written in pure Rust with no external crates.

[![CI](https://github.com/layer8labs8/beebit/actions/workflows/ci.yml/badge.svg)](https://github.com/layer8labs8/beebit/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/layer8labs8/beebit?include_prereleases&style=flat&color=d49b2a)](https://github.com/layer8labs8/beebit/releases)
[![Stars](https://img.shields.io/github/stars/layer8labs8/beebit?style=flat&color=d49b2a&label=stars)](#star-history)
[![Downloads](https://img.shields.io/github/downloads/layer8labs8/beebit/total?style=flat&color=2c2c33&label=downloads)](https://github.com/layer8labs8/beebit/releases)
[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0%20%2F%20Commercial-2c2c33?style=flat)](LICENSE)
[![Dependencies: 0](https://img.shields.io/badge/crates-0%20dependencies-1f1f23?style=flat)](Cargo.lock)
[![Binary size](https://img.shields.io/badge/binary-~3.3%20MB-1f1f23?style=flat)](#quick-start)

[Quick start](#quick-start) · [Speed](#speed) · [Models](#models) · [API](#use-it-from-other-programs) · [Sponsors](#sponsors) · [Reference](REFERENCE.md) · [Roadmap](ROADMAP.md)

<br />

<img src="assets/beebit_app_preview.png" width="880" alt="BeeBit desktop app running Qwen3-1.7B on a laptop with a small graphics card" />

</div>

<h2 align="center">Sponsors</h2>

<p align="center">
  <a href="SPONSORS.md">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/sponsor-dark.svg" />
      <img src="assets/sponsor-light.svg" width="880" alt="Your logo here. Become the first BeeBit sponsor." />
    </picture>
  </a>
</p>

<p align="center">
  BeeBit is free and made by an independent developer. Sponsors help pay for test machines (ARM, Apple, AMD, GPUs).<br />
  Write to <a href="mailto:layer8labs8@gmail.com?subject=BeeBit%20sponsorship">layer8labs8@gmail.com</a>.
</p>

## Features

- **Big models on a CPU.** Mixture-of-experts models up to 35B write about 6 to 11 tokens per second on 4 CPU threads.
- **Works when RAM is short.** If such a model does not fit, BeeBit reads the missing parts from disk while it runs.
- **Small files.** 1-bit to 8-bit GGUF models run in their original bits, without conversion.
- **Your choice of interface.** Desktop app, terminal, command line, HTTP API, MCP server and C library.
- **Use it from your phone.** Scan a QR code and chat with the model that runs on your computer.

## New in 0.9.7

- **A graphics card for almost every model.** It is used by itself when it is faster than the processor, and you can switch it off.
  Cards we could not test yet, such as AMD, have to be switched on by hand.
  A model too large for one card is shared among several, or between the card and the processor.
- **New models.** Qwen4 35B, Muse Glimmer 1.5 30B, Phi-4 14B, and models that come in several files.
- **Tools in the app.** The model can use your MCP servers. You are asked before every call.
- **Files longer than the context** can be asked about: the model gets the parts that match your question.
- **Long texts are read faster** on ARM (3 times) and on processors with AVX-512 (up to 25%).
- **Safer.** The server limits connections and slow clients, and damaged model files are refused.

[All changes](CHANGELOG.md)

## Quick start

**1. Download** the file for your system from [Releases](https://github.com/layer8labs8/beebit/releases) and unpack it.

| System | File |
| --- | --- |
| Windows x64 | `beebit-windows-x64.zip` |
| Linux x64 | `beebit-linux-x64.tar.gz` |
| Linux x64 with a graphics card (Ubuntu 22.04 or newer) | `beebit-linux-x64-gpu.tar.gz` |
| macOS (Apple Silicon) | `beebit-macos-arm64.tar.gz` |

**2. Start it.** On Windows, double-click `beebit.exe`. It offers to download a small model and opens the chat window.
On Linux and macOS:

```bash
./beebit pull qwen3-0.6b     # download a small model
./beebit app                 # open the chat window
```

The program is not signed yet. Windows may show "unknown publisher": choose *More info*, then *Run anyway*.
On macOS, run `xattr -d com.apple.quarantine beebit` once. You can
[check that your download is genuine](REFERENCE.md#verify-a-download).

**Or build it yourself.** Only Rust is needed:

```bash
git clone https://github.com/layer8labs8/beebit.git
cd beebit
cargo build --release
```

### Other ways to use it

```bash
beebit tui                                            # chat in the terminal
beebit run qwen3-0.6b -p "The capital of France is"   # one prompt
beebit serve qwen3-0.6b                               # HTTP API on port 11434
beebit pull unsloth/Qwen3-0.6B-GGUF                   # list the files of a HuggingFace repo
beebit app path/to/model.gguf                         # open any GGUF file
```

## Speed

Tokens per second on a small cloud machine: Intel Xeon 2.20 GHz, 4 vCPUs, AVX2, no GPU, model in RAM.
*Reading* is how fast a prompt is taken in, *writing* is how fast the reply appears.

**Mixture-of-experts models**

| Model | File | RAM for weights | Reading | Writing |
| --- | --- | ---: | ---: | ---: |
| Qwen3-30B-A3B | `Q4_K_M` | 17.2 GiB | 33 | **11.2** |
| Qwen3-30B-A3B | `UD-IQ2_M` | 12.7 GiB | 28 | **10.1** |
| Ornith-1.5-35B-A3B | `Q4_K_M` | 19.3 GiB | 31 | **10.3** |
| Qwen3.6-35B-A3B | `UD-Q4_K_M` | 19.6 GiB | 23 | **8.2** |
| Qwen3.5-35B-A3B | `Q4_K_M` | 19.5 GiB | 23 | **7.8** |
| Gemma 4 26B-A4B | QAT `Q4_0` | 13.2 GiB | 25 | **7.8** |

With only 16 GB of RAM, a part of Qwen3-30B-A3B `Q4_K_M` stays on disk. The first reply after the start then begins after about
45 seconds and is written at 3.3 to 4.5 tokens per second (`bench`: 6.6). A slow disk makes this slower, and this machine has one.

**Dense models**

| Model | File | Reading | Writing |
| --- | --- | ---: | ---: |
| Qwen3-8B | `Q4_K_M` | 12 | **4.9** |
| Qwen3.5-9B | `Q4_K_M` | 14 | **4.4** |
| Qwen3-14B | `Q4_K_M` | 8 | **2.5** |
| Qwen3.8-27B | `UD-Q4_K_M` | 3 | **1.2** |

**With a graphics card** (NVIDIA Tesla T4, 16 GB)

| Model | File | Reading | Writing |
| --- | --- | ---: | ---: |
| Qwen3-8B | `Q4_K_M` | 604 | **41.6** |
| Qwen3.5-9B | `Q4_K_M` | 442 | **34.9** |
| Gemma 3 12B | `Q4_K_M` | 367 | **26.7** |
| Phi-4 14B | `Q4_K_M` | 353 | **24.3** |
| Qwen3.5-35B-A3B, a part of it on the processor | `Q4_K_M` | 109 | **28.0** |
| Gemma 4 26B-A4B, two cards | `UD-Q4_K_M` | 341 | **19.4** |

A dense model reads all its weights for every token, a mixture-of-experts model only a small part.
That is why the 30B model writes faster than the 8B one. [More results](REFERENCE.md#speed).

Measure your own computer with `beebit bench path/to/model.gguf`. Add `--pauses` to see the longest wait between two words
and how fast your disk is.

## How 0.9.7 was tested

- **10 model files, 0.9.6 against 0.9.7** on the same processors: the same words, the same quality score, and none got slower beyond the usual variation.
- **17 models on NVIDIA Tesla T4 cards and 15 files on a small laptop card** (MX230): sensible answers from all. For 11 of the 17 the quality
  score was also compared with the processor: at most 0.6% apart. The score of Gemma 4 swings more, so a difference of a few percent would not show.
- **The app** was tried button by button on Windows. On Linux and macOS its window was not tried, only the automatic tests ran.
- **About 180 automatic tests** pass on Windows, Linux and macOS.
- From 0.9.6, not repeated: two runs of two hours without a pause, and a number hidden in texts of up to 8000 tokens (found 21 out of 21 times).

## Models

- **Dense:** Qwen 2.5, Qwen3, Qwen3.5, Qwen3.8, Llama 3, Gemma 3, Gemma 4, Nemotron 3.5 Bolt, Mistral, Ministral 3, Phi-4, Muse Glimmer 1.5, Ornith 1.5, DeepSeek-R1-Distill, BitNet b1.58
- **Mixture-of-experts:** Qwen3 30B, Qwen3.5 35B, Qwen3.6 35B, Gemma 4 26B, Ornith 1.5 35B, Qwen4 35B, Qwen1.5-MoE
- **Formats:** `Q2_K` to `Q8_0`, `IQ1` to `IQ4`, `I2_S`, and files that mix them

`beebit pull --list` shows models that are ready to download. The app can also search HuggingFace.
[Full list, and what is not supported yet](REFERENCE.md#models-and-formats).

## Use it from other programs

`beebit serve` offers an OpenAI-compatible API, so most tools only need a new address:

```bash
curl http://127.0.0.1:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages": [{"role": "user", "content": "Hello!"}]}'
```

It listens only on your own computer unless you allow more ([security](SECURITY.md)).

- [HTTP API](REFERENCE.md#http-api): chat, streaming, tools, JSON, embeddings
- [MCP server](REFERENCE.md#mcp-server) for Claude, Cursor, VS Code and others
- [C library](REFERENCE.md#c-library)
- Examples: [Python](examples/python/chat.py) · [Node.js](examples/node/chat.mjs) · [C#](examples/csharp/Program.cs) · [C](examples/c/main.c)

## Limitations

- Big dense models are slow on a CPU. For a big model, choose a mixture-of-experts one.
- 1-bit and 2-bit files are smaller, but answer worse than 4-bit ones, mostly in small models. Use 1-bit files only for
  models of about 30B and larger. For Gemma 4 26B take Google's QAT `Q4_0` file.
- A graphics card is optional (OpenCL). Qwen4 and Gemma 4 E2B / E4B run on the processor only. Tested on NVIDIA and Intel, not on AMD or Apple.
  If you have an AMD card, please switch it on and [tell us](https://github.com/layer8labs8/beebit/issues/new/choose) how it went.
- No pictures or audio, text only.

## Help and contributing

Something broken or slow? [Open an issue](https://github.com/layer8labs8/beebit/issues/new/choose) with your system, CPU, model file and command.
To change the code, see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Free under the [GNU AGPL-3.0](LICENSE). A [commercial license](COMMERCIAL.md) is available for closed-source products.
For licensing: **layer8labs8@gmail.com**

## Star history

<p align="center">
  <a href="https://www.star-history.com/#layer8labs8/beebit&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=layer8labs8/beebit&type=Date&theme=dark" />
      <img src="https://api.star-history.com/svg?repos=layer8labs8/beebit&type=Date" width="700" alt="BeeBit star history" />
    </picture>
  </a>
</p>
