# RLX

RLX is an inference, LoRA adapter-serving, and quantization engine written in Rust and CUDA that runs large language models with the
lowest latency and the highest reliability that a given chip allows. It targets NVIDIA GB10 (DGX Spark, one box or two boxes joined
by a cable) and NVIDIA Jetson Orin Nano (`sm_87`). It measures energy per useful output, in joules per token and watt-hours per
correct answer, and reports speed and accuracy beside it, never instead of it.

Version 0.3.0 focuses RLX purely on inference, quantization (`rlx-dense-requant`, `rlx-requant`, `rlx-weight-profile`), and live
LoRA adapter serving (`rlx run --adapter`, `rlx-serve --adapter`, `/v1/adapters`).

## Models

What the engine can run and serve today.

| Model family | Run (`rlx run`) | Serve (`rlx-serve`) | Live LoRA adapters (`--adapter`) | Hardware |
|---|---|---|---|---|
| Qwen3 dense (0.6B, 1.7B, 4B, 8B, 14B; NVFP4 via `rlx-dense-requant`) | yes | yes, single-stream and batched (`--max-lanes 1..=16`) | yes, live swap (`/v1/adapters`), stack, merge | 1 box (GB10 or Orin Nano) |
| Qwen3-MoE (`qwen3_moe`, e.g. Qwen3-30B-A3B NVFP4) | yes (1 box or TP2) | yes | no | 1 or 2 boxes |
| Qwen3.5 / 3.8 hybrid (e.g. Bonsai 27B; GDN + full attention) | yes | yes, with optional drafter | yes (`--adapter`, `/v1/adapters`) | 1 box |
| Inkling 2 Mini (`inkling2_loop`, looped MoE) | yes | yes (chat and base-raw completions) | yes (`--adapter`, live or merged) | 1 box |
| GLM-5.3-Flash (`glm5_next`) | yes (1 or 2 boxes; layer split or TP2, optional ngram/MTP drafter) | yes (layer split or TP2) | yes (live on tail box) | 2 boxes |
| DeepSeek-V4-Flash / V4.1-Flash (`deepseek_v4`, `deepseek_v41`) | yes (1 or 2 boxes, layer split) | no | yes (`--adapter`) | 1 or 2 boxes |
| Qwen4-MoE (`qwen4_moe`) | yes | yes (batched `n > 1` with `--max-batch`) | yes (`--adapter`) | 1 box |
| HobbyLM-1B (`hobbylm`, sparse MoE) | yes | no | no | 1 box |

## Hardware

- NVIDIA DGX Spark (GB10, `sm_121a`): one box, or two boxes over TCP (default) or RDMA (`--link rdma`; see [docs/BUILD.md](docs/BUILD.md)).
- NVIDIA Jetson Orin Nano (`sm_87`): dense NVFP4 decode and opt-in `gemm` prefill class (`--prefill-class gemm`).
- The GPU kernels are built for `sm_87` and `sm_121a` only. Nothing else is claimed.

## Measured

### Serving adapters against PyTorch

One DGX Spark, the same model, the same PEFT LoRA adapter, and the same held-out rows. RLX runs directly on the model's 4-bit and
8-bit weights; PyTorch expands them to 16-bit.

| | RLX | PyTorch |
|---|---|---|
| Inkling 2 Mini, seconds per answer (first 100 rows) | 0.725 | 2.57 |
| Inkling 2 Mini, energy per right answer (first 100 rows) | 0.032 Wh | 0.111 Wh |
| Bonsai 27B, right answers of 500 | 417 | 418 |
| Bonsai 27B, seconds per answer | 0.617 | 2.09 |
| Bonsai 27B, energy per right answer | 0.034 Wh | 0.105 Wh |

See [docs/inference.md](docs/inference.md) for Qwen3-30B-A3B and Qwen3.8-27B serving benchmarks against vLLM and llama.cpp.

### Per-layer CUDA kernels

Timings of the engine's per-layer CUDA kernels (`rlx-cuda`) on a DGX Spark (`sm_121a`, CUDA 13.0, measured 2026-11-11, shapes of
Qwen3-30B-A3B, 48 layers, key block 128, graph of 96 instances, best of 7):

| What was measured | Figure | Condition |
|---|---|---|
| Decode, attention plus `qk_norm_rope_kv`, context 512 | bf16 cache: 0.637 ms/token for 48 layers (attention 12.2 us + `qk_norm_rope_kv` 1.0 us per layer); fp8 cache: 0.701 ms/token (13.6 us + 1.0 us) | grid fixed |
| Decode, attention plus `qk_norm_rope_kv`, context 4096 | bf16 cache: 2.211 ms/token (45.0 us + 1.0 us per layer); fp8 cache: 1.655 ms/token (33.5 us + 1.0 us) | grid fixed |
| Decode, attention plus `qk_norm_rope_kv`, context 8192 | bf16 cache: 4.195 ms/token (86.4 us + 1.0 us per layer); fp8 cache: 2.656 ms/token (54.3 us + 1.0 us) | grid fixed |
| Prefill chunk of 16 tokens, attention plus `qk_norm_rope_kv` plus 2 rmsnorm, context 4096 | bf16 cache: 11.970 ms per 16-token chunk = 1337 tok/s; fp8 cache: 12.630 ms per 16-token chunk = 1267 tok/s | these kernels only |
| Argmax | T=1: 3.1 us; T=16: 5.1 us | per token, as printed |

## First steps

**Quick start: one command on a DGX Spark or Jetson Orin Nano.** In a clone of this repository:

```text
./quickstart.sh --model-dir <a Qwen3-0.6B folder>     # or: ./quickstart.sh --download
```

It checks the box, builds RLX, converts Qwen3-0.6B to NVFP4 (`rlx-dense-requant`), starts `rlx-serve`, and answers sample prompts
(pass `--adapter <PEFT adapter dir>` to serve a pre-trained LoRA adapter live and compare answers side by side). `./quickstart.sh --help`
lists all options.

Then:

1. Install from source, or build in a clone ([docs/BUILD.md](docs/BUILD.md)):

   ```text
   cargo install --git https://github.com/ncdrone/rlx rlx-cli
   ```

2. List the commands: `rlx help` ([docs/commands.md](docs/commands.md)).
3. Serve a model (including batched serving with `--max-lanes`, live LoRA adapters, and benchmarks against vLLM and llama.cpp): [docs/inference.md](docs/inference.md) and [docs/lora-serving.md](docs/lora-serving.md).

More: [docs/release-notes-0.3.0.md](docs/release-notes-0.3.0.md) (what is new in 0.3.0).
Working with an agent: [AGENTS.md](AGENTS.md).

## Repository layout

| Crate | What it holds |
|---|---|
| `crates/rlx-core` | The shared types: device description, tensor formats, the static memory plan, paged KV cache types, the step-program IR and the `Backend` trait |
| `crates/rlx-format` | Model file handling: safetensors index, 4-bit/8-bit/EXL3/bf16 weight views, config loading, requantization (`rlx-dense-requant`, `rlx-requant`), and weight profiling (`rlx-weight-profile`) |
| `crates/rlx-ref` | The CPU reference backend, which computes in f32 with f64 accumulation so that GPU output can be checked against it |
| `crates/rlx-cuda` | The CUDA backend: forward inference and LoRA-apply kernels compiled ahead of time to one cubin per GPU architecture (`sm_87`, `sm_121a`) with a content-addressed cubin cache |
| `crates/rlx-engine` | The model-level engine: step-program builders, plan-driven weight loader, bounded LRU prompt program store, batched decode graph engine thread, paged KV + prefix index, speculative drafters, and live LoRA adapter serving |
| `crates/rlx-tok` | The tokenizer, chat templates (with fail-closed base-raw guard), and streaming detokenizer |
| `crates/rlx-serve` | OpenAI-compatible chat-completions server (`rlx-serve`) with single-stream, batched (`--max-lanes`), Qwen4, and looped-MoE (`Ink2Engine`) backends |
| `crates/rlx-cli` | The `rlx` command (`plan`, `run`, `score`, `adapter`, `help`) |
| `crates/rlx-link` | The framed, checksummed link between two RLX processes (TCP) |
| `crates/rlx-rdma` | The RDMA transport for that link (RoCE and InfiniBand); its unsafe calls live in `src/ffi` |
| `crates/rlx-testalloc` | A counting allocator used only by tests |

The directories `crates/core`, `crates/expert-pager`, `crates/quantize`, `crates/moe-infer` and `crates/moe-kernels` are an older Metal
engine for Apple Silicon. They are frozen, build on macOS only and are not part of the default build.

`docs/` holds the architecture, serving, and release pages; `scripts/gates.sh` runs the repository pre-merge gates.

## Licence

Version 0.3.0. Apache License, Version 2.0, as declared in `Cargo.toml`. The licence text is in the [LICENSE](LICENSE) file.
