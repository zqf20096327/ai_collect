# Lithium

**More intelligence. Less hardware.** An open-source engine that runs language models on phones,
laptops and small computers inside a fixed memory budget.

[![CI](https://github.com/badirj/lithium/actions/workflows/ci.yml/badge.svg)](https://github.com/badirj/lithium/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

Lithium does not reimplement matrix multiplication. The kernels come from
[llama.cpp](https://github.com/ggml-org/llama.cpp), unmodified. Lithium is the runtime around them:
it measures the device, plans a configuration and explains it, keeps every model inside one memory
ledger, and streams the experts of mixture-of-experts (MoE) models from storage when they do not
fit in RAM.

> **Status: 0.2, experimental.** It works on desktop CPUs and is tested on every commit on Linux,
> macOS and Windows. Android and iOS builds are produced in CI. **No physical phone has been tested
> yet**, so there are no phone performance claims here. See [what works](#what-works).

## Try it

You need Rust, CMake and a C++17 compiler.

```sh
git clone --recurse-submodules --shallow-submodules https://github.com/badirj/lithium
cd lithium
cargo build --release -p lithium-cli --features native

./target/release/lithium models download qwen3-0.6b      # 378 MiB, Apache-2.0
./target/release/lithium run qwen3-0.6b --stats
```

On Windows, start with `git -c core.longpaths=true clone`, because llama.cpp contains long file names.
`--features native` compiles for the CPU of this machine. Prebuilt binaries are on the
[releases page](https://github.com/badirj/lithium/releases).

| Command | What it does |
|---|---|
| `lithium device inspect` / `benchmark` | Shows the hardware; measures memory bandwidth and storage |
| `lithium models search`, `catalog`, `inspect`, `download`, `import`, `list`, `verify`, `remove` | Manages GGUF models. `inspect` reads only the header of a remote file, so you know whether a model fits before you download it |
| `lithium run MODEL [--profile low-memory] [--session FILE]` | Chat, or one answer with `-p`. With a file, the chat continues where it ended |
| `lithium optimize MODEL` | Measures thread counts and remembers the best |
| `lithium bench MODEL`, `lithium bench compare A B` | Reproducible benchmarks as JSON and Markdown |
| `lithium serve MODEL` | OpenAI-compatible server on localhost, with streaming, and a demo page with chat and live memory use |
| `lithium eval MODEL --questions FILE` | Quality: right answers, or bits per byte of a text |
| `lithium moe trace`, `simulate`, `chats` | Records expert routing, compares cache policies in a simulator and in real chats |

All commands take `--json`, `--memory 900M` (a limit for everything models use) and `--log debug`.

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

## Compared with other engines

We ran Lithium 0.2.0, llama.cpp, MNN, LiteRT-LM, ONNX Runtime and Magnitude on the same hosted Linux machines with the same hard memory limits.

- **A mixture-of-experts model that does not fit in memory:** Lithium was the fastest that ran. Qwen3.6 35B (12.6 GB) in 5 GB: 4.5 to 6.5 tokens per
  second, llama.cpp 2.4 to 3.0. Granite 1B in 600 MiB: 4 to 5 times as fast as llama.cpp. We had no such files for MNN, LiteRT-LM and ONNX Runtime.
- **A small model that fits:** others are faster. On ARM64, MNN generates 1.8 times as fast with Qwen3 0.6B. On newer x86-64 processors,
  several read prompts twice as fast as our released program.

[Tables, and what we know about the reasons](docs/benchmarks/README.md#against-other-engines).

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
| Other architectures that llama.cpp supports | Experimental: they should load, we have not tested them |
| Embedding models | Experimental: API exists, no model tested |
| Speech, vision, reranking | [Planned](ROADMAP.md), with a [survey of candidates](docs/research/speech-and-vision.md) |

Ternary models trade: at equal size, better answers, slower prompts. [Measured here](docs/benchmarks/README.md#ternary-against-4-bits-at-equal-memory).

| Interface | Status |
|---|---|
| Rust, [C ABI](docs/sdk/c.md) | Working |
| [Kotlin](docs/sdk/android.md) | Experimental: JNI layer tested with a model on a desktop JVM |
| [Dart / Flutter](docs/sdk/flutter.md), [Swift](docs/sdk/swift.md) | Experimental: tested with a model on Linux and macOS |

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
their own licences; `lithium models inspect` shows them.
