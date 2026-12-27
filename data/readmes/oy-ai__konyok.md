<img src="assets/logo.svg" width="112" alt="konyok logo">

# konyok

English · [Русский](README.ru.md) · [简体中文](README.zh.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Čeština](README.cs.md)

A local LLM engine in Rust. Built for Macs.

**[Download for Mac](https://github.com/oy-ai/konyok/releases/latest)** (or [the file itself](https://github.com/oy-ai/konyok/releases/latest/download/konyok-macos-arm64.tar.gz))

<!-- bench:top -->
**More than 2x llama.cpp 1.2.0 at 64 requests at once. 1,036 tokens per second against 492, on one Mac Studio.**

Generation only, prompt time left out: 1,535 against 624. That is all 64 requests together. One request alone gets 172, or 180 for generation only.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/bench/many-requests-dark.svg">
  <img src="assets/bench/many-requests-light.svg" width="640" alt="Answer tokens per second with prompt time included, at 1, 8, 16, 32 and 64 requests at the same time. konyok, MTP (default): 172, 422, 583, 840, 1,036. konyok, no MTP: 131, 433, 497, 694, 953. llama.cpp, MTP: 118, 359, 260, 386, 478. llama.cpp, no MTP (default): 93, 369, 482, 313, 455.">
</picture>

| requests at once | konyok | llama.cpp 1.2.0 |
|---|---:|---:|
| 1 | 172 | 118 |
| 8 | 422 | 369 |
| 16 | 583 | 482 |
| 32¹ | 840 | 386 |
| 64¹ | 1,036 | 492 |

Qwen4-35B-A3B (UD-Q4_K_XL) on an M5 Ultra, in tokens per second with prompt time included. Both servers were started with enough slots, everything else is konyok's default. For konyok we count the run after a warm-up. For llama.cpp we count its best run, with MTP on or off. With 64 requests, its own drafts (1 per step) and its prompt cache off (`--cache-ram 0`), llama.cpp reached 492 in total and 624 for generation only. The chart does not show that run.

¹ From 20 requests on we miss our own accuracy target in one of four checks. [Why, and how to avoid it](docs/benchmarks.md#accuracy). You only get there if you raise the default of at most 8 slots.
<!-- /bench:top -->

We are not faster everywhere. Small dense models and Vulkan are slower than llama.cpp today, CUDA barely works, and we use more memory. Our figures come from an M5 Ultra. On Macs with M1 to M4 llama.cpp can currently be faster, above all with long contexts. [All numbers](docs/benchmarks.md)

## Try it

You need a Mac with Apple silicon and macOS 15 or newer.

```sh
curl -fsSL https://oy-ai.dev/install.sh | sh
~/.local/bin/konyok serve hf:Qwen/Qwen3-0.6B-GGUF:Q8_0
```

The script checks the signature, installs into your home folder and never asks for `sudo`. The second command downloads the model, picks the GPU and listens on `127.0.0.1:8080`. Ask it something from a second terminal:

```sh
curl -s http://127.0.0.1:8080/v1/chat/completions -H 'content-type: application/json' -d '{
  "messages": [{"role": "user", "content": "Write a haiku about Rust."}],
  "stream": false
}'
```

This 0.6 GB model only proves that it runs. For real work take `hf:unsloth/Qwen3.6-35B-A3B-GGUF:UD-Q4_K_XL` (21 GB). If you want your own settings, start from [`examples/serve.toml`](examples/serve.toml).

To build it yourself, get the Xcode command-line tools and Rust, clone this repository and run this in its folder:

```sh
cargo build --release -p konyok --features metal-native
./target/release/konyok serve hf:Qwen/Qwen3-0.6B-GGUF:Q8_0
```

[Recipes](docs/cookbook.md): connect your coding tool, set a password, use it from other devices, set limits.

## What it does

- OpenAI-compatible server with chat, completions, embeddings, streaming and JSON schema.
- Many requests at once, with a prompt cache.
- MTP drafts, on by default on Metal when the model has them.
- Pulls models from Hugging Face, Ollama or a URL. Reads GGUF and safetensors.
- LoRA fine-tuning.
- Models, formats and samplers are plugins. A new architecture starts as a YAML file.

Runs Qwen4, Qwen3.x, Gemma 4, Bonsai and Dory. DeepSeek-V4.1 and Hy4 are still experimental. [What is tested and what is not](docs/models.md)

## Good to know

- It is early. Flags and config keys will change.
- macOS on Apple silicon is the only supported platform. Vulkan, CUDA and Windows are work in progress. [The builds for Windows and Linux](https://github.com/oy-ai/konyok/releases/latest) are experimental.
- Tool calls work with some models only, and the small one above is not among them.
- Pictures are experimental.
- GitHub's CI cannot run our GPU tests. We run them on our own Macs.

[The full list of limits](docs/limits.md)

## Why

We started konyok in October 2026 as a side project. Non-profit, just for fun.

Bug reports and benchmark results from other machines are very welcome, bad ones too. [How to contribute](CONTRIBUTING.md)

## License

Copyright 2026 Andrei Iashchak and oy-ai contributors.

konyok is under the [Apache License 2.0](LICENSE). Parts of it are ported from llama.cpp, and it stands on [CubeCL](https://github.com/tracel-ai/cubecl) and [burn](https://github.com/tracel-ai/burn). Details are in [NOTICE](NOTICE). If you ship something built on konyok, please keep that file. The name and the logo have [their own rules](TRADEMARKS.md).
