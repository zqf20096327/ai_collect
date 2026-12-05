# RLX

RLX is an engine, written in Rust and CUDA, that runs large language models with the lowest latency and the highest reliability that a
given chip allows. It starts on NVIDIA's GB10 (the DGX Spark, one box or two boxes joined by a cable) and can also fine-tune models
there with small adapters (LoRA). It measures energy per useful output, in joules per token and watt-hours per correct answer, and
reports speed and accuracy beside it, never instead of it.

## Models

What the engine can do with each model today. "Not yet" means the engine does not do it.

| Model | Run it | Train an adapter | Boxes for training | What you can do with the trained adapter | Result on held-out rows (see the notes below the table) |
|---|---|---|---|---|---|
| Qwen3 dense (0.6B, 1.7B) | yes, one box (converted to 4 bits with `rlx-dense-requant`) | yes: `rlx train`, on the CPU reference or with `--backend cuda`; the frozen base in bf16 or left in 4 bits | 1 | Serve it live, switch between adapters, stack them or merge them into the weights ([docs/lora-training-framework.md](docs/lora-training-framework.md)) | On the real 0.6B against PyTorch + PEFT: step-0 loss within 1.5e-4, the 50-step loss curve within 5.3e-3, the same run twice byte-identical |
| Inkling 2 Mini | yes, one box | yes, on the GPU | 1 | Run it with `rlx run --adapter`, live or merged. Not in the server. | banking77, 500 held-out rows: 382 right with the stock model, 405 after training on RLX. The validated trainer run on MedMCQA (378 steps): 1,081 tok/s, peak memory 29.1 GiB. See the section below |
| GLM-5.3-Flash | yes, two boxes | yes, on the GPU | 2 | See the [release notes](docs/release-notes-0.2.0.md). | cyber set, 2,000 held-out questions: +124 right answers (95% interval +86 to +164); adapters of rank 32 on the attention projections of layers 39 to 44 (24 sites) |
| DeepSeek-V4-Flash | two boxes, through the trainer's scoring passes | yes, on the GPU | 2 | See the [release notes](docs/release-notes-0.2.0.md). | cyber set, 2,000 held-out questions: 1,148.8 right answers before and 1,224.2 after, +75 (95% interval +38 to +112); adapters of rank 32 on the attention output projection of the top four layers, 808 steps, 7.2 s a step (555 tok/s) |
| Bonsai 27B | yes, one box | In progress. Not on the GPU yet. Native training of this hybrid architecture runs on the CPU reference only, and the GPU training path refuses it by name. A 27B adapter is therefore trained with PyTorch and PEFT on an unpacked fp16 copy of the model, and run on RLX. | not applicable | Run an adapter trained that way with `rlx run --adapter`. | intent-classification set, 500 held-out rows, one adapter trained with PyTorch: 418 right with PyTorch, 417 right served on RLX. See the section below |

There is no trainer for the Qwen3 mixture-of-experts checkpoints (`qwen3_moe`) in this release: they run, they are not trained.

Notes on the last column:

- For dense Qwen3 the comparison with PyTorch + PEFT was measured on the 0.6B with an earlier build
  ([docs/training-on-a-real-checkpoint.md](docs/training-on-a-real-checkpoint.md)) and not repeated on the release build. On the
  release build, the 1.7B run's step-0 held-out loss equals the earlier build's, and the same run repeated writes byte-identical files
  (the dense section of [docs/training.md](docs/training.md)).
- For GLM-5.3-Flash and DeepSeek-V4-Flash the figure is the difference, trained minus untrained, in the count of right answers with
  the label mix removed, on the same 2,000 held-out questions; the interval is a 95 percent interval from resampling the questions.
  [docs/training.md](docs/training.md) explains this reading and the two others.
- For Inkling 2 Mini the held-out loss of the validated run on MedMCQA stayed within 0.003 nats of the PyTorch curve at every measured step
  (final 1.8802 against 1.8786), and the adapter run through the serving engine was within 0.001 nats of the trainer's own figure.
- A second DeepSeek-V4-Flash run reproduced the first bit for bit over 808 steps: every evaluation line, the files of the three
  checkpoints and the final scoring pass.
- The cyber set was built from public vulnerability descriptions, with the severity band (low, medium, high, critical) as the label. It
  is not shipped with the repository. An example on public data is planned.
- The Inkling 2 Mini trainer reads a batch file and a start adapter that a Python preparation step outside this repository makes today
  (step 2 of the Inkling 2 Mini section in [docs/training.md](docs/training.md)).

A raw count of right answers can move for a reason other than learning the task; step 4 of [docs/training.md](docs/training.md)
explains the three readings and which to trust.

## RLX against PyTorch, measured

One DGX Spark, the same model, the same adapter settings, the same batches and the same held-out rows. RLX trains directly on the model's shipped 4-bit and 8-bit weights. The PyTorch + PEFT run expands them to 16-bit.

Inkling 2 Mini, training an adapter:

| | RLX | PyTorch + PEFT |
|---|---|---|
| Training speed, steps only | 1,193 tok/s | 653.2 tok/s |
| Peak memory | 29.6 GiB | 62.6 GiB |
| Held-out loss after training | 0.0532 | 0.0544 |
| Right answers of 500 (stock model: 382) | 405 | 407 |

Using the trained adapter:

| | RLX | PyTorch |
|---|---|---|
| Inkling 2 Mini, seconds per answer (first 100 rows) | 0.725 | 2.57 |
| Inkling 2 Mini, energy per right answer (first 100 rows) | 0.032 Wh | 0.111 Wh |
| Bonsai 27B, right answers of 500 | 417 | 418 |
| Bonsai 27B, seconds per answer | 0.617 | 2.09 |
| Bonsai 27B, energy per right answer | 0.034 Wh | 0.105 Wh |

Conditions. Peak memory is the memory the RLX process holds on the GPU against the peak the PyTorch library reports. The two starting points are not bit-identical (the 16-bit expansion rounds the expert scales), so the held-out loss before training differs: 2.4596 for RLX, 2.4445 for PyTorch. The Mini seconds per answer were measured on 2026-11-25 serving the PyTorch-trained adapter, and the Mini energy per answer on 2026-11-26 with the RLX-trained adapter; both sides ran the same first 100 rows, and the RLX energy figure leaves out the model load. The Bonsai adapter was trained with PyTorch for both columns, and the same adapter and rows were used on both sides. Each PyTorch figure is one run.

What this shows: about 1.8 times the training speed in under half the memory, and about a third of the time and energy per answer, with the same result to within two answers in 500. What it does not show: RLX does not score higher than PyTorch (it is one or two answers lower here); these are two models on one machine; and there is no PyTorch comparison for GLM-5.3-Flash or DeepSeek-V4-Flash, which need two boxes.

## Hardware

- One DGX Spark (GB10) for Inkling 2 Mini.
- Two DGX Spark boxes for GLM-5.3-Flash and DeepSeek-V4-Flash. The two boxes talk over TCP by default; RDMA is optional (see
  [docs/BUILD.md](docs/BUILD.md)).
- The GPU kernels are built for the architectures `sm_87` and `sm_121a` only. Nothing else is claimed.

Memory per box in the validated runs:

| Model | Memory per box |
|---|---|
| Inkling 2 Mini | 29.1 GiB peak (one box, the validated run on MedMCQA) |
| GLM-5.3-Flash | head 96 GiB and tail 71 GiB of memory plan, plus the training state |
| DeepSeek-V4-Flash | head 81 GiB planned; tail about 93 GiB measured |

## Measured

Timings of the engine's per-layer CUDA kernels (`rlx-cuda`) on a DGX Spark. They time the attention, normalisation, rotary
position, key/value-append and argmax kernels only, with no matrix multiplies and no sampling beyond argmax, so they are kernel
times and not the token rate of a whole model. All rows were measured on 2026-11-11 on an NVIDIA GB10 (`sm_121a`, CUDA 13.0), with
the shapes of Qwen3-30B-A3B (48 layers), a key block of 128, as a graph of 96 instances cycling the 48 layers' key/value caches,
best of 7. "Grid fixed" is the grid of the captured decode graph (sized for the plan's maximum context).

| What was measured | Figure | Condition |
|---|---|---|
| Decode, attention plus qk_norm_rope_kv, context 512 | bf16 key/value cache: 0.637 ms/token for 48 layers (attention 12.2 us + qk_norm_rope_kv 1.0 us per layer); fp8 cache: 0.701 ms/token (13.6 us + 1.0 us) | grid fixed |
| Decode, attention plus qk_norm_rope_kv, context 4096 | bf16 cache: 2.211 ms/token (45.0 us + 1.0 us per layer); fp8 cache: 1.655 ms/token (33.5 us + 1.0 us) | grid fixed |
| Decode, attention plus qk_norm_rope_kv, context 8192 | bf16 cache: 4.195 ms/token (86.4 us + 1.0 us per layer); fp8 cache: 2.656 ms/token (54.3 us + 1.0 us) | grid fixed |
| Prefill chunk of 16 tokens, attention plus qk_norm_rope_kv plus 2 rmsnorm, context 4096 | bf16 cache: 11.970 ms per 16-token chunk = 1337 tok/s; fp8 cache: 12.630 ms per 16-token chunk = 1267 tok/s | these kernels only |
| Argmax | T=1: 3.1 us; T=16: 5.1 us | per token, as printed |

## First steps

**Quick start: one command on a DGX Spark.** In a clone of this repository:

```text
./quickstart.sh --model-dir <a Qwen3-0.6B folder>     # or: ./quickstart.sh --download
```

It checks the box, builds RLX, converts the public Qwen3-0.6B checkpoint to 4 bits, trains a LoRA adapter on 32 toy support messages,
and asks 8 held-out ones with and without the adapter. It needs `nvidia-smi`, the CUDA toolkit (`nvcc`), `cargo` (rustup), `jq`,
`curl` and 5 GB free; it installs nothing and never uses sudo. `--download` fetches the checkpoint at a pinned revision and verifies
its checksum (the measured run used a local folder; the download itself was not part of it). Measured on a DGX Spark from an empty folder, with the Rust crates already downloaded: the build took 365 s; the steps after it took 19 s; the held-out loss
fell from 0.604 to 0.001 and right answers of 8 went from 5 to 8; a second run (`--skip-build`) wrote byte-identical adapter files. The toy
file shows that the loop runs; it is not a result. `./quickstart.sh --help` lists the options.

Then:

1. Install from source, or build in a clone ([docs/BUILD.md](docs/BUILD.md)):

   ```text
   cargo install --git https://github.com/ncdrone/rlx rlx-cli
   ```

2. List the commands: `rlx help` ([docs/commands.md](docs/commands.md)).
3. Fine-tune a model and score it before and after, in five steps for each model: [docs/training.md](docs/training.md).
4. Serve a model, and RLX against vLLM and llama.cpp, measured: [docs/inference.md](docs/inference.md).

More: [docs/release-notes-0.2.0.md](docs/release-notes-0.2.0.md) (what is in 0.2.0, what was measured, known issues).
Working with an agent: [AGENTS.md](AGENTS.md).

## Repository layout

| Crate | What it holds |
|---|---|
| `crates/rlx-core` | The shared types: device description, tensor formats, the static memory plan, the step-program IR and the `Backend` trait |
| `crates/rlx-format` | Model file handling: the safetensors index, 4-bit and bf16 weight views, config loading, and the checks that refuse a model before it loads |
| `crates/rlx-ref` | The CPU reference backend, which computes in f32 with f64 accumulation so that GPU output can be checked against it |
| `crates/rlx-cuda` | The CUDA backend: kernels compiled ahead of time to one cubin per GPU architecture and embedded in the binary |
| `crates/rlx-engine` | The model-level engine: builds the step programs, loads weights, owns the KV position and the sampler, and runs the generate loop |
| `crates/rlx-tok` | The tokenizer, the chat templates and the streaming detokenizer |
| `crates/rlx-serve` | An OpenAI-compatible chat-completions server |
| `crates/rlx-cli` | The `rlx` command, and the cargo examples that carry the two-box trainers and the data tool |
| `crates/rlx-link` | The framed, checksummed link between two RLX processes (TCP) |
| `crates/rlx-rdma` | The RDMA transport for that link (RoCE and InfiniBand); its unsafe calls live in `src/ffi` |
| `crates/rlx-testalloc` | A counting allocator used only by tests |

The directories `crates/core`, `crates/expert-pager`, `crates/quantize`, `crates/moe-infer` and `crates/moe-kernels` are an older Metal
engine for Apple Silicon. They are frozen, build on macOS only and are not part of the default build.

`docs/` holds the design and training pages, `scripts/` holds the gate script, and `scripts/examples/` holds launch scripts for a
two-box training run.

## Licence

Version 0.2.0. Apache License, Version 2.0, as declared in `Cargo.toml`. The licence text is in the [LICENSE](LICENSE) file.
