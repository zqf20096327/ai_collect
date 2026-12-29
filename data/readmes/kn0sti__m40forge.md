<p align="center">
  <img src="docs/m40forge/img/hero.jpg" alt="m40forge: fast local MoE LLMs on a 2015 Tesla M40. Qwen3.6-35B-A3B class, chat 73 to 106 tok/s, Qwen4-35B-A3B 42 to 63.5 tok/s: llamaxwell-35 on the M40 against m40forge on the M40 plus a GTX 1080 Ti. On the M40 alone: +33 % and +36 %" width="100%">
</p>

# m40forge

**Fast local MoE LLMs on cards from 2015 and 2017.** m40forge runs Qwen3.6-35B-A3B-class models at **106 tok/s with chat
sampling** (110 greedy) and Qwen4-35B-A3B at **63-76 tok/s** (greedy) on a Tesla M40 24 GB plus a GTX 1080 Ti 11 GB, and
somewhat slower on the M40 alone.

It is a fork of [**llamaxwell-35**](https://github.com/average-user-887/llamaxwell-35) by average-user-887, whose
hand-written Maxwell kernels are the reason a Tesla M40 can do this at all. m40forge keeps those kernels unchanged on the
M40 and builds on them.

**Is this for you?**

- You have a Tesla M40 with **24 GB** (the 12 GB version is too small), alone or with a GTX 1080 Ti, and run Linux.
- You want Qwen3.6-35B-A3B or Qwen4-35B-A3B. The fast kernels fit these two model shapes in Q4_0, for one request at a
  time. Other models run at normal llama.cpp speed.
- You build from source and quantize the model yourself. There are no binaries and no weights here.

Short answers to common questions: [FAQ](docs/m40forge/FAQ.md).

## What m40forge adds on top of llamaxwell-35

Same machine, Q4_0 weights, tokens per second, single request:

| | llamaxwell-35, M40 | m40forge | What changed |
|---|---:|---:|---|
| **Qwen3.6-35B-A3B class, chat sampling**, M40 | 73 | **97** (+33 %) | [exact candidate sampling](docs/m40forge/HOW-IT-WORKS.md#exact-sampling): a presence penalty no longer sends 248k logits per row through the CPU sampler; same tokens for a fixed seed |
| same, + GTX 1080 Ti | | **106** (+45 %) | the kernels also run on Pascal; layer split over a PCIe 1.0 x1 riser |
| Qwen3.6-35B-A3B class, greedy, + GTX 1080 Ti | 106 | **110** (+4 %) | second card |
| Qwen3.6-35B-A3B class, prefill, + GTX 1080 Ti | 540 | **655** (+21 %) | second card |
| **Qwen4-35B-A3B**, greedy, German prose, M40 | 42 | **57.3** (+36 %) | fused kernels for Qwen4's MTP step |
| same, + GTX 1080 Ti | | **63.5** (+51 %) | both cards |

Also new: one build for both models, model and GPU profiles, scripts to quantize, check, serve and measure, and an Ollama
wrapper.

> **Credit where it is due: greedy decoding on the M40 alone, about 105 tok/s, is the performance of the upstream kernels.**
> m40forge runs the identical sm_52 code on the M40 (verified bit for bit) and adds nothing to that number. Everything
> m40forge gains comes from sampling, from the second card and from the Qwen4 kernels.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/m40forge/img/speed-dark.png">
  <img alt="Decode speed in tokens per second: Qwen3.6-35B-A3B class with chat sampling and greedy, Qwen4-35B-A3B German prose; unmodified llama.cpp, llamaxwell-35 and m40forge on one and two cards" src="docs/m40forge/img/speed-light.png">
</picture>

## Results

Tesla M40 24 GB + GTX 1080 Ti 11 GB (on a PCIe 1.0 x1 riser), i5-4590, 16 GB RAM, driver 580, CUDA 12.4. Single
request, MTP with one draft token. **Decode was measured with one-line prompts, so with an almost empty context**, not at
16k or 32k. Method, single runs and numerics checks: [RESULTS.md](docs/m40forge/RESULTS.md).

**Qwen3.6-35B-A3B class** (`qwen35moe`), Q4_0, measured with a private fine-tune of a community model based on Qwen3.6-35B-A3B:

| Setup | Greedy | Chat sampling | Prefill 7.6k |
|---|---:|---:|---:|
| unmodified llama.cpp, M40 (1) | 62 | 51 | 325 |
| unmodified llama.cpp, both cards (1) | 65 | 53 | 445 |
| llamaxwell-35, M40 | 106 | 73 | 540 |
| m40forge, M40 | 103 | 97 | 540 |
| **m40forge, GTX 1080 Ti + M40** | **110** | **106** | **655** |

**Qwen4-35B-A3B** (`qwen4exp`), Q4_0 made from Q8_0, engram table on an SSD, all greedy:

| Setup | German prose | Code | JSON | Prefill 7.6k |
|---|---:|---:|---:|---:|
| unmodified llama.cpp, both cards (1) | 46.6 | 53.6 | 55.3 | 336 |
| llamaxwell-35 Qwen4 branch, M40 (2) | 42 | | | 345 |
| m40forge, M40 | 57.3 | 66.0 | 66.7 | 353 |
| **m40forge, GTX 1080 Ti + M40** | **63.5** | **75.4** | **76.4** | up to **390** |

(1) The llama.cpp server that ships with Ollama 0.40.22 (commit aa16847d7), without any m40forge code: same Q4_0 file, same
split, one draft token. Measured on 27 December 2026 with `bench.py`, m40forge right after it on both cards. **m40forge was
1.7x as fast greedy, 2.0x with chat sampling and 1.5x at prefill for the Qwen3.6 class, and 1.4x, 1.6x and 1.15x for Qwen4.**
[Single runs](docs/m40forge/RESULTS.md#against-unmodified-llamacpp-with-the-same-files). Ollama with IQ4_XS files was slower than that, see there.

(2) With the model's built-in MTP layer. The upstream author reports more with an external draft model, see RESULTS.

Quality: no measurable loss on our own small test sets ([details](docs/m40forge/RESULTS.md#quality)); there is no
perplexity or KLD run yet. Qwen3.6 uses an approximate attention above 8k context, see [Limits](#limits).

## Before you start

- **Card**: Tesla M40 24 GB. It is passively cooled and draws up to 250 W, so it needs a blower or strong airflow. It has
  a CPU-type (EPS) 8-pin power socket, not a PCIe one: use the right cable or adapter.
- **BIOS**: turn "Above 4G Decoding" on, otherwise the card may not show up. `nvidia-smi` must list it before you go on.
- **Software**: Linux x86_64, NVIDIA driver 580 (the last branch for Maxwell and Pascal), git, cmake >= 3.18, Python 3,
  CUDA 12.x and a gcc that this CUDA version accepts. Tested: **CUDA 12.4 with gcc 13**
  ([download](https://developer.nvidia.com/cuda-12-4-1-download-archive)). On Debian 13 the packages `nvidia-cuda-toolkit`
  and `g++-13` have these versions; Ubuntu 24.04 ships CUDA 12.0, which needs gcc 12 and is untested.
- **Disk**: 1.6 GB for the build. For the model, download plus result: 58 GB for Qwen3.6, 92 GB for Qwen4.

## Quickstart

**1. Build** (one binary for both cards; 25 minutes with 3 jobs on the i5-4590):

```bash
git clone https://github.com/kn0sti/m40forge && cd m40forge
forge/scripts/build.sh                 # -> build-fat/bin/llama-server
# only an M40: add --m40-only (builds less)     little RAM: add --jobs 2
```

**2. Get a model and quantize it.** The GGUF **must contain the MTP layer**; without it the server stops at start. Many
Qwen3.6 files leave it out (ggml-org has it as a separate file); these include it:

| Model | Source | Download | Q4_0 result |
|---|---|---:|---:|
| Qwen3.6-35B-A3B | [unsloth/Qwen3.6-35B-A3B-MTP-GGUF](https://huggingface.co/unsloth/Qwen3.6-35B-A3B-MTP-GGUF), `Qwen3.6-35B-A3B-Q8_0.gguf` | 37.8 GB | 20 GB |
| Qwen4-35B-A3B | [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF), folder `Q8_0`, two files | 60 GB | 32 GB |

We checked the headers of these files, not their speed.

```bash
# Qwen3.6-35B-A3B  (hf is the command line tool of the Python package huggingface_hub)
hf download unsloth/Qwen3.6-35B-A3B-MTP-GGUF Qwen3.6-35B-A3B-Q8_0.gguf --local-dir .
python3 -I forge/scripts/check-model.py --source auto Qwen3.6-35B-A3B-Q8_0.gguf        # shapes and MTP layer
forge/scripts/quantize.sh qwen35moe Qwen3.6-35B-A3B-Q8_0.gguf ~/models/qwen36-Q4_0.gguf
python3 -I forge/scripts/check-model.py auto ~/models/qwen36-Q4_0.gguf                 # now also the tensor types

# Qwen4-35B-A3B: two files, keep them together; draft_vocab.py makes the short token list for the MTP draft
hf download unsloth/Qwen4-35B-A3B-GGUF --include "Q8_0/*" --local-dir .
forge/scripts/quantize.sh qwen4exp Q8_0/Qwen4-35B-A3B-Q8_0-00001-of-00002.gguf ~/models/qwen4/Qwen4-Q4_0.gguf
python3 -I scripts/qwen4/draft_vocab.py ~/models/qwen4/Qwen4-Q4_0-00001-of-00002.gguf -o ~/models/qwen4/draft_vocab_latin.txt
```

**3. Serve** (OpenAI-compatible API on 127.0.0.1:8080, no web page, 32k context):

```bash
forge/scripts/serve.sh qwen35moe --model ~/models/qwen36-Q4_0.gguf                     # both cards if the 1080 Ti has room
forge/scripts/serve.sh qwen4exp  --model ~/models/qwen4/Qwen4-Q4_0-00001-of-00002.gguf
# options: --gpus m40, --ctx N, --port N, --dry-run (only show the command), --help
```

Test it from a second terminal, once loading is done:

```bash
curl http://127.0.0.1:8080/health
curl http://127.0.0.1:8080/v1/chat/completions -H 'Content-Type: application/json' \
     -d '{"messages": [{"role": "user", "content": "Say hello."}]}'
```

Any chat program that takes an OpenAI-compatible URL works. Lines like `occamy-profile: device 0: ... engaged` in the
server output show that the fast kernels run. To open the server to your network, read [SECURITY.md](SECURITY.md) first.

| Message | What to do |
|---|---|
| `failed to create MTP context` | the GGUF has no MTP layer: take one from the table above, or start with `--mtp 0` (slower) |
| `no Tesla M40 / Quadro M6000 found` | `nvidia-smi` does not list the card: BIOS setting, power, driver 580 |
| out of memory while loading | close other programs on the card, try `--gpus m40` or a smaller `--ctx` |
| `slim MTP draft graph off` | harmless, about 1 % ([LIMITS.md](docs/m40forge/LIMITS.md#other-limits)) |

**4. Measure:**

```bash
python3 -I forge/bench/bench.py --url http://127.0.0.1:8080          # greedy, chat sampling, prefill; 3 runs each
```

For an A/B run, set any `GGML_*` / `LLAMA_*` switch before `serve.sh`; it overrides the profile, e.g.
`GGML_CUDA_OCCAMY_MOE_Q4=0`. `FORGE_GPU_M40` and `FORGE_GPU_GTX1080TI` (index or UUID) choose the cards by hand.

**5. Use it from Ollama** (optional): `forge/integration/ollama/llama-server.wrapper` takes the place of Ollama's
`llama-server` binary and starts registered models through `serve.sh`; every other model runs on Ollama's own binary.
Install steps, file permissions and how to see that it works are in the file header. Tested with Ollama 0.40.22.

## Supported models and cards

| Model profile | Architecture | Weights | MTP | Two-card split | Status |
|---|---|---|---|---|---|
| `qwen35moe` | Qwen3.6-35B-A3B class (`qwen35moe`): hidden 2048, 256 experts / top-8, 30 GDN + 10 attention layers | Q4_0 everywhere | 1 draft | 35 / 65 | measured |
| `qwen4exp` | Qwen4-35B-A3B (`qwen4exp`): same MoE/GDN shapes + 4-stream hyper-connections + engram table | Q4_0 head-q40 (`hc_*` Q8_0, MTP layer Q5_K) | 1 draft, reduced draft vocabulary | 40 / 60 | measured |

| GPU profile | Card | Arch | Role | Status |
|---|---|---|---|---|
| `m40` | Tesla M40 24 GB, not 12 GB (also Quadro M6000 24 GB) | sm_52, Maxwell | alone, or last card (back layers, MTP layer, head) | measured; the M6000 is the upstream reference card |
| `gtx1080ti` | GeForce GTX 1080 Ti 11 GB | sm_61, Pascal | first card (front layers) | measured |
| - | TITAN X/Xp (Pascal), Tesla P40 | sm_61 | should work like the 1080 Ti | untested |

## How it works

A matcher recognises a whole MoE block or Gated DeltaNet layer in the ggml graph and replaces dozens of small operations
with one kernel; if anything does not fit, the stock kernels run (upstream's design). m40forge made this work on a second,
different card, moved the layer split so that only 8 KB (32 KB for Qwen4) per token cross the slow link, and added the
Qwen4 kernels and the exact sampling. Details: [HOW-IT-WORKS.md](docs/m40forge/HOW-IT-WORKS.md). Every kernel and switch,
and who wrote it: [KERNELS.md](docs/m40forge/KERNELS.md).

## Limits

- **If you run v0.1.0 with Qwen3.6 above 8k context, set `GGML_CUDA_OCCAMY_FA_SPARSE=0`.** Up to v0.1.0 the profile took over an
  approximate attention from llamaxwell-35 that skips part of the older context. In our test it found 23 of 30 facts in a
  16k text and 11 of 30 at 32k; with full attention it was 30 of 30, for about 6 % less speed at 32k. The profile now uses
  full attention ([RESULTS.md](docs/m40forge/RESULTS.md#long-context)). Qwen4 is not affected.
- **It gets slower with context**: greedy German prose 109 tok/s at the start, 95 at 16k, 84 at 32k (unmodified llama.cpp: 65, 57, 53).
- **We do not expect Qwen4-35B-A3B to reach 100 tok/s on these two cards.** More than one MTP draft did not pay off with the
  built-in draft layer. Measurements and estimates: [LIMITS.md](docs/m40forge/LIMITS.md).
- The fused kernels are written for the shapes above; other models fall back to stock kernels until the shapes become
  template parameters ([ROADMAP.md](docs/m40forge/ROADMAP.md), [ADDING-A-MODEL.md](docs/m40forge/ADDING-A-MODEL.md)).
- One slot (CUDA graphs), F16 KV cache, Q4_0 weights for the fused paths, CUDA 12.x only.

## Repository layout

```
forge/models/          model profiles: recipe, expected shapes, launch flags, split, kernel switches
forge/gpus/            GPU profiles: Tesla M40, GTX 1080 Ti
forge/scripts/         build.sh, serve.sh, quantize.sh, check-model.py
forge/bench/           bench.py, longctx.py (speed and recall at 4k-32k context)
forge/integration/     Ollama wrapper template
forge/tests/           tests of the scripts, no GPU needed
scripts/m40/           fat build, SASS diff, greedy/log-prob compare, shortened test model
scripts/qwen4/         upstream Qwen4 scripts, draft_vocab.py
docs/m40forge/         FAQ, RESULTS, HOW-IT-WORKS, KERNELS, LIMITS, VALIDATION, ADDING-A-MODEL, ROADMAP
docs/upstream/         the llamaxwell-35 README at the fork point
ggml/src/ggml-cuda/    the kernels (occamy-*.cu, fattn-occamy*.cu, ...)
```

## Contributing

Results from other cards are especially welcome: see [CONTRIBUTING.md](CONTRIBUTING.md). Changes per version are in
[CHANGELOG.md](CHANGELOG.md), security notes in [SECURITY.md](SECURITY.md).

## Credits

- **[llamaxwell-35](https://github.com/average-user-887/llamaxwell-35) by average-user-887**: the Maxwell kernels
  (fused MoE, fused Gated DeltaNet, decode and prefill attention, XMAD matrix code, compact readback), the MTP runtime,
  the R3 release and the Qwen4 port with its quantization recipe. m40forge would not exist without it. Upstream README:
  [docs/upstream/README-llamaxwell.md](docs/upstream/README-llamaxwell.md).
- **[llama.cpp](https://github.com/ggml-org/llama.cpp) / ggml** by the ggml authors: everything underneath.
- **[Scream-P100](https://github.com/Megla123/Scream-P100)** by Megla123: the idea of a reduced draft vocabulary for
  the MTP head (it traces back to Strata and sFNX, see NOTICE). No code or data copied.

Most of the m40forge code was written with an AI coding agent (see the commit trailers); the numbers were measured on real
hardware. Full attribution: [NOTICE.md](NOTICE.md).

## License

MIT, like llama.cpp and llamaxwell-35: [LICENSE](LICENSE). Model weights are not part of this repository and come with
their own licenses.
