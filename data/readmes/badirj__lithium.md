# Lithium

**More intelligence. Less hardware.** An open-source engine that runs language models on phones,
laptops and small computers inside a fixed memory budget.

[![CI](https://github.com/badirj/lithium/actions/workflows/ci.yml/badge.svg)](https://github.com/badirj/lithium/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

Lithium's specialty is the mixture-of-experts (MoE) model that is **larger than your memory**: it keeps the dense part in RAM and reads the
experts from storage when the model asks for them, without changing the answers.

> **Status: 0.3, experimental.** It works on desktop CPUs and is tested on every commit on Linux,
> macOS and Windows. Android and iOS builds are produced in CI. **No physical phone has been tested
> yet**, so there are no phone performance claims here. See [what works](#what-works).

## Start in two minutes

No compiler and no account needed. Take the file for your system from the [newest release](https://github.com/badirj/lithium/releases/latest):

| System | File ends with |
|---|---|
| Windows, x86-64 | `x86_64-pc-windows-msvc.zip` |
| Linux, x86-64 | `x86_64-unknown-linux-gnu.tar.gz` |
| Linux, ARM64 | `aarch64-unknown-linux-gnu.tar.gz` |
| macOS, Apple silicon | `aarch64-apple-darwin.tar.gz` |

Linux needs Ubuntu 22.04, Debian 12 or newer. Unpack the file and open a terminal in the folder with the program. On Windows, write `.\lithium.exe` instead of `./lithium`.

```sh
./lithium models download qwen3-0.6b   # once, 378 MiB, Apache-2.0
./lithium run qwen3-0.6b               # chat in the terminal
./lithium serve qwen3-0.6b             # or in the browser: http://127.0.0.1:8088
./lithium serve qwen3-0.6b --documents # or ask about your PDF, Word and text files there
```

The server speaks the OpenAI API at `http://127.0.0.1:8088/v1`. After the download, nothing leaves your computer. The programs have no
certificate from Microsoft or Apple, so the system may warn. `SHA256SUMS` checks the download, and `gh attestation verify FILE -R badirj/lithium`
proves that it was built from this repository.

### Or let your coding agent do it

Paste this into Claude Code, Codex, Cursor or another agent that can use a terminal:

```text
Install Lithium on this computer and start a local AI model with it.
Project: https://github.com/badirj/lithium (Apache-2.0)

1. Find out the operating system and processor. The newest release has these archives:
   Windows x86-64: x86_64-pc-windows-msvc.zip       Linux x86-64: x86_64-unknown-linux-gnu.tar.gz
   macOS ARM64:    aarch64-apple-darwin.tar.gz      Linux ARM64:  aarch64-unknown-linux-gnu.tar.gz
   x86-64 needs AVX2. Linux needs Ubuntu 22.04, Debian 12 or newer. If nothing fits, stop and tell me.
2. Check whether "lithium" or ".lithium" already exist in my home directory. If so, ask me before you
   change them.
3. Download the archive and SHA256SUMS from https://github.com/badirj/lithium/releases/latest and compare
   the checksum. If it differs, do not run anything and tell me.
4. The archive contains one folder with a version in its name. Put the contents of that folder into
   "lithium" in my home directory. Do not use administrator rights, do not switch off security software,
   and do not change PATH or other settings without asking me.
5. Work inside that folder. The program is not on PATH: write ./lithium, on Windows .\lithium.exe.
     ./lithium device inspect
     ./lithium models download qwen3-0.6b          (378 MiB, goes to ".lithium" in my home directory)
     ./lithium run qwen3-0.6b -p "What is the capital of France?"
   Any answer means that it works. The model is tiny and sometimes gets even this wrong; text between <think>
   and </think> is normal.
6. Start "./lithium serve qwen3-0.6b" in the background and remember its process ID. If port 8088 is taken,
   add --address 127.0.0.1:8089. Only this computer may reach it. http://127.0.0.1:8088/health must answer
   {"status":"ok"}.
7. Tell me briefly, with exact commands: where it is installed; that I can chat at http://127.0.0.1:8088 or in
   a terminal with "./lithium run qwen3-0.6b"; how to stop the server that runs now, and how to start it again
   in a terminal, where Ctrl+C stops it (it does not start by itself after a reboot); how to remove everything
   (stop the server, then delete the two folders and the archive; ".lithium" holds all models). Say that this
   model is very small and gets facts wrong.

If I ask for another model: stop the server, because it uses memory, and run
"./lithium models inspect ORG/REPO:QUANTIZATION". It reads only the header and says whether the model fits. Show me
the size and the licence before you download. If the licence is not stated, look on the model's page. If it does
not fit, do not download it: tell me how much memory is missing now. Closing programs may be enough; otherwise
suggest a smaller quantization. Then start the server again.
```

## Benchmarks

Lithium 0.2.0 against the newest releases of 2026-12-28, on hosted Linux machines with 4 processors and a hard memory limit. Tokens per second, more is better.

**Models that do not fit in memory: Lithium is the fastest we measured.**

| Model | Memory limit | Lithium, x86-64 | llama.cpp | Lithium, ARM64 | llama.cpp |
|---|---:|---:|---:|---:|---:|
| Qwen3.6 35B, 2 bits (12.6 GB) | 5000 MiB | **6.5** | 2.4 | **4.5** | 3.0 |
| OLMoE 7B (4 GB) | 1500 MiB | **1.8** | 1.2 | **1.8** | 1.2 |
| Granite 3.1 1B (0.8 GB) | 600 MiB | **10.0** | 1.9 | **21.6** | 4.0 |

Each engine with its better setting. Magnitude, which also streams experts, does so only on GPUs. We had no such files for MNN, LiteRT-LM
and ONNX Runtime.

**A small model that fits: others are faster.** Qwen3 0.6B in 4 bits, no limit, each engine with its better setting:

| | Lithium | llama.cpp | LiteRT-LM | MNN | ONNX Runtime |
|---|---:|---:|---:|---:|---:|
| x86-64 | 31.0 | 28.9 | 29.6 | 35.6 | **38.2** |
| ARM64 | 46.4 | 44.7 | 38.5 | **83.5** | 65.4 |

On newer x86-64 processors, several also read prompts twice as fast as our released program.
[All tables, methods and what we know about the reasons](docs/benchmarks/README.md#against-other-engines).

## How it fits together

```
your app, browser or terminal
        |   OpenAI API, command line, or a library (Rust, C, Kotlin, Swift, Dart)
     Lithium      measures the device, chooses the settings, keeps one memory limit, streams experts
        |
    llama.cpp     computes: its kernels, unmodified
        |
     your CPU     (GPU: experimental)

model file: Hugging Face --- lithium models download ---> ~/.lithium/models
```

**Models are not part of Lithium.** The program has about 10 MB. `models download` fetches a GGUF file from Hugging Face once and checks its checksum,
and `models import FILE` uses one that you already have.

## Commands

| Command | What it does |
|---|---|
| `lithium device inspect` / `benchmark` | Shows the hardware; measures memory bandwidth and storage |
| `lithium models search`, `catalog`, `inspect`, `download`, `import`, `list`, `verify`, `remove` | Manages GGUF models. `inspect` reads only the header of a remote file, so you know whether a model fits before you download it |
| `lithium run MODEL [--profile low-memory] [--session FILE]` | Chat, or one answer with `-p`. With a file, the chat continues where it ended |
| `lithium optimize MODEL` | Measures thread counts and remembers the best |
| `lithium bench MODEL`, `lithium bench compare A B` | Reproducible benchmarks as JSON and Markdown |
| `lithium serve MODEL` | OpenAI-compatible server on localhost, with streaming, and a demo page with chat and live memory use |
| `lithium serve MODEL --documents` | [Answers questions about your files](#ask-your-documents) on a page of their own |
| `lithium eval MODEL --questions FILE` | Quality: right answers, or bits per byte of a text |
| `lithium moe trace`, `simulate`, `chats` | Records expert routing, compares cache policies in a simulator and in real chats |

All commands take `--json`, `--memory 900M` (a limit for everything models use) and `--log debug`.

## Ask your documents

```sh
./lithium serve qwen3-0.6b --documents   # then open http://127.0.0.1:8088
```

Add PDF, Word (`.docx`), text or Markdown files on the page and ask. Every answer shows the passage it comes from, and in PDF files the page. Nothing leaves the
computer, and no GPU is needed.

Reading is slow on a CPU, so Lithium reads each section **once, ahead of time**, and keeps the model's state on disk. Answers then start at once, also after a
restart, and they are the same as after reading the section again.

Seconds to the first word, right after a restart, on an Intel i5-10400F without a GPU, median of 6 questions:

| Model | Section read when asked | Read ahead by Lithium | llama.cpp, states saved by hand |
|---|---:|---:|---:|
| Qwen3.5 0.8B | 3.4 | 0.34 | 0.31 |
| Granite 3.1 1B | 3.1 | 0.37 | 0.35 |

**With a memory limit, also for models larger than memory,** on hosted Linux machines with 4 processors, first word in seconds:

| Model | Memory limit | | Section read when asked, llama.cpp | Read ahead by Lithium | llama.cpp's own caches, the faster one |
|---|---:|---|---:|---:|---:|
| Qwen3.6 35B, 2 bits (12.6 GB) | 5000 MiB | x86-64 | 63.3 | **4.7** | 20.2 |
| Qwen3.6 35B, 2 bits (12.6 GB) | 5000 MiB | ARM64 | 65.8 | **4.5** | 15.1 |
| Qwen3.6 35B, 2 bits (12.6 GB) | 8000 MiB | x86-64 | 32.5 | **2.1** | 3.9 |
| Qwen3.6 35B, 2 bits (12.6 GB) | 8000 MiB | ARM64 | 64.0 | **3.2** | 5.6 |
| Granite 3.1 1B (0.8 GB) | 600 MiB | x86-64 | 3.0 | **0.7** | 1.4 |
| Granite 3.1 1B (0.8 GB) | 600 MiB | ARM64 | 7.4 | **0.8** | 1.6 |

The first question after a restart takes longer, 7.6 to 8.7 seconds with the large model. It answered all six questions correctly; the small one failed at three.

llama.cpp can save states, too, but you have to build the search, the sections and the bookkeeping around it yourself. [Conditions](docs/benchmarks/README.md#questions-about-documents).

The page is in English and Turkish; the same functions are available [over HTTP](docs/architecture.md#questions-about-documents).

- **Check the answers.** Small models make mistakes, also when the passage is right: asked in Turkish about a lease, Qwen3.5 0.8B wrote that the tenant returns the
  deposit, above a passage that says the landlord does. Use the largest model that your computer can take.
- An answer uses one section, about a page. It cannot compare or summarize whole documents.
- Scanned pages without text are refused: there is no text recognition.
- Text and states stay readable in `.lithium/documents` in your home directory until you delete the document. States take about 2 GB at most (`--documents-cache`).

## Run a model that does not fit

```console
$ lithium --memory 550M run granite-1b-moe -p "Name three primary colours." --stats
```

This 784 MiB model then keeps its dense part in RAM and streams experts through a cache. The output
is **bit-identical** to running it entirely in RAM: Lithium reads the experts the model asked for and
never substitutes others.

The operating system can also page a mapped file, which is what llama.cpp does by default. With the same hard limit
for the whole process (cgroup, page cache included, 4-thread Linux VM), generation ran at:

| Memory limit | Page cache (`mmap`) | Lithium | Range of five runs, x86-64 and ARM64 |
|---:|---:|---:|---:|
| 350 MiB | 1.1 tok/s | **3.6 tok/s** | 3.1 to 3.3 × |
| 450 MiB | 2.0 tok/s | **5.2 tok/s** | 2.5 to 3.5 × |
| 550 MiB | 4.3 tok/s | **8.1 tok/s** | 1.9 to 2.0 × |
| 650 MiB | 11.4 tok/s | **16.3 tok/s** | 1.3 to 1.5 × |
| 800 MiB | 54.1 tok/s | 54.7 tok/s | 0.9 to 1.0 × |

If the model almost fits, streaming can be slower. This is one model and one text; [conditions, ranges and limits](docs/benchmarks/README.md#expert-streaming-against-the-page-cache).

Streaming is a way to run a model at all, not a way to run it fast. If it fits, keep it in RAM.

## On a microcontroller

An experiment, separate from the program above: `lithium-micro` keeps a tiny expert model in flash and reads only the experts that a token needs. No operating system, no allocator, no unsafe code.

| Parameters | In flash | Memory for everything | Bits per byte, lower is better |
|---:|---:|---:|---:|
| 1.6 M | 0.9 MB | 288 KiB | 0.825 |
| 6.0 M | 3.4 MB | 288 KiB | 0.634 |
| **23.7 M** | 13.4 MB | **320 KiB** | **0.536** |

Measured on an **emulated** RISC-V chip, where every result has the same bits as on a PC. It says nothing about speed, and we have not tried a real ESP32. These models
continue simple children's stories in English and can do nothing else. [Method, more results and other projects](docs/research/microcontrollers.md).

## Repeat text faster

`--speculate 4` guesses the next tokens from what was already written, and the model checks all guesses at once. When
an answer repeats its input, as in edited code, that made Qwen3 0.6B 1.2 to 3.1 times faster, and it cost nothing on a
story. With streamed experts, leave it off unless you measured a gain: it was 1.4 times faster at best and 18 % slower at worst.
[Conditions](docs/benchmarks/README.md#drafting-from-the-text). Off by default, because greedy output may then vary in a near tie.

## Compared with llama.cpp

Same kernels, same speed, if both are compiled for the machine. The difference is memory. Intel i5-10400F, Windows 10, 6 threads, 128
prompt + 64 generated tokens, median of 10, processes interleaved:

| Granite 3.1 1B A400M, Q4_K_M | Decode tok/s | Peak RSS | Peak private memory |
|---|---:|---:|---:|
| llama.cpp b13735, default | 51.7 | 1413 MiB | 716 MiB |
| llama.cpp, best memory flags (`--repack 0`) | 51.3 | 825 MiB | 138 MiB |
| Lithium, performance profile | 51.8 | 833 MiB | 877 MiB |
| Lithium, low-memory profile | 51.2 | 827 MiB | **90 MiB** |

Private memory is what the system cannot take back; the rest is the file mapping. Most of the gain
over the default comes from choosing flags that llama.cpp also has. Lithium picks them for you.
[All results, methods and failed experiments](docs/benchmarks/README.md).

## What works

*Working*: covered by automated tests with a real model. *Experimental*: built or tried, with gaps.

| | Status | Evidence |
|---|---|---|
| Linux x86-64 and ARM64, macOS ARM64 (CPU) | Working | CI generates text with real models |
| Windows x86-64 (CPU) | Working | Developed here; CI generates text with real models |
| Android ARM64 | Experimental | Cross-compiled in CI. x86-64 build runs a model in an emulator. No phone tested |
| iOS ARM64 | Experimental | Library builds in CI. Never run |
| Metal | Experimental | CI generates text on the virtual GPU of a hosted Mac. No real GPU measured |
| Vulkan | Experimental | Build option `vulkan`. Not tested |
| NPU | Planned | |

| Models (GGUF) | Status |
|---|---|
| Qwen3 (dense) | Working: Qwen3-0.6B Q4_K_M |
| Granite MoE | Working, with expert streaming: Granite 3.1 1B A400M Q4_K_M |
| OLMoE | Experimental: OLMoE 1B 7B Q4_K_M was [benchmarked](docs/benchmarks/README.md#a-larger-model-olmoe) with streaming; not in the automated tests |
| Qwen3.5 (hybrid), 4-bit and ternary | Experimental: Qwen3.5 0.8B and Ternary Bonsai 2 2B run and were [benchmarked](docs/benchmarks/README.md#ternary-against-4-bits-at-equal-memory); not in the automated tests |
| Models in several files (`-00001-of-00005.gguf`), as most above 50 GB | Not yet: `models download` does not find them, and their experts are not streamed |
| Other architectures that llama.cpp supports | Experimental: they should load, we have not tested them |
| Questions about documents (`serve --documents`) | Experimental: automated test with Qwen3 0.6B; benchmarked with Qwen3.5 0.8B, Granite 3.1 1B and Qwen3.6 35B on Windows and Linux |
| [Microcontrollers](#on-a-microcontroller) (`lithium-micro`) | Experimental: tiny story models on an emulated RISC-V chip. No real chip tried |
| Embedding models | Experimental: API exists, no model tested |
| Speech, vision, reranking | [Planned](ROADMAP.md), with a [survey of candidates](docs/research/speech-and-vision.md) |

Ternary models trade: at equal size, better answers, slower prompts. [Measured here](docs/benchmarks/README.md#ternary-against-4-bits-at-equal-memory).

| Interface | Status |
|---|---|
| Rust, [C ABI](docs/sdk/c.md) | Working |
| [Kotlin](docs/sdk/android.md) | Experimental: JNI layer tested with a model on a desktop JVM |
| [Dart / Flutter](docs/sdk/flutter.md), [Swift](docs/sdk/swift.md) | Experimental: tested with a model on Linux and macOS |

## Build from source

You need Rust, CMake and a C++17 compiler.

```sh
git clone --recurse-submodules --shallow-submodules https://github.com/badirj/lithium
cd lithium
cargo build --release -p lithium-cli --features native
./target/release/lithium run qwen3-0.6b --stats
```

On Windows, start with `git -c core.longpaths=true clone`, because llama.cpp contains long file names.
`--features native` compiles for the CPU of this machine. Whether that is faster [depends on the processor](docs/benchmarks/README.md#where-we-lose-and-what-we-know-about-it).

## Use it from Rust

```rust,ignore
use lithium_core::{Engine, EngineConfig, GenerateOptions, Request};

let engine = Engine::new(EngineConfig::default())?;
let model = engine.load("qwen3-0.6b", &Request::default())?;
for reason in &model.plan().reasons {
    println!("{reason}");
}
let mut chat = model.session()?;
chat.chat("Why is the sky blue?", &GenerateOptions::default(), &mut |text| {
    print!("{text}");
    true // false stops
})?;
```

## Learn more

[Architecture](docs/architecture.md) · [Decisions](docs/adr) · [Benchmarks](docs/benchmarks/README.md) ·
[Research](docs/research/README.md) · [Lab](lab/README.md) · [Engineering log](docs/engineering-log.md) ·
[Roadmap](ROADMAP.md) · [Contributing](CONTRIBUTING.md)

## Licence

Apache-2.0. Third-party components: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Models have
their own licences; `lithium models inspect` shows them if the file states them, otherwise look on the page of the model.
