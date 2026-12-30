# Qwen3.8-27B on two RTX 5090 cards

![Recipe card: served configuration, decode, prefill, KV pool and power, 2026-10-20](docs/img/recipe-card-fbe928ca.png)

Serving configuration, vLLM patch chain, launch scripts, and benchmarks for Qwen3.8-27B on two NVIDIA RTX 5090 cards.

**Goal.** Run concurrent long-context coding agents on two RTX 5090 cards and 64 GB of host RAM, balancing fidelity, decode speed, and KV capacity.

- **Model** ([Sources and licences](THIRD_PARTY.md) · [BF16 fidelity](docs/FIDELITY.md))
  - [nvidia/Qwen3.8-27B-NVFP4](https://huggingface.co/nvidia/Qwen3.8-27B-NVFP4) (ModelOpt W4A4 NVFP4 across all 64 MLP layers and `lm_head`, 401 quantized layers; BF16 reference: [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B))
  - Paired with the checkpoint's own MTP draft head (3 draft tokens)
- **Engine** ([Patch series](patches-v0310/README.md) · [Port status](patches-v0310/PORT-STATUS.md))
  - [vLLM v0.31.0](https://github.com/vllm-project/vllm/releases) (`TP=2`, V2 runner) + [FlashInfer](https://github.com/flashinfer-ai/flashinfer) `0.7.0.post1` with [patches-v0310](patches-v0310/) (`0101–0162`):
    - SM120 NVFP4 KV store overlay, FlashInfer split-KV verify override, L1a CPU upper-bound draft planning, and per-card admitted Triton BA4 `M=4` `in_proj_ba` GEMM
    - Vendored FlashInfer `pcie_ipc` TP=2 decode all-reduce (including MTP head), batch-sharded sampling, UVA embedding offload, and LRU disk-tier eviction
  - [Serving launcher](scripts/serve-v031-served-daily.sh) and [portable launcher](scripts/serve.sh) inside a 52 GB container cap
- **Window and KV pool** ([KV pin][kv-pin] · [Served curves][served-curves])
  - **262,144** tokens per request (`256K`, input plus output)
  - **16** concurrent slots (**5** full-window agents or **~75,568** tokens each at 16 after per-request GDN state cost)
  - **1,490,437** GPU NVFP4 KV tokens (`15.90 GB`/card pinned, BF16 GDN state) plus **16 GiB** host-RAM and **300 GB** persistent disk KV tiers
- **Enabled features** ([All switches](docs/CONFIG.md))
  - MTP speculative decoding (3 draft tokens, `"disable_eagle_block_drop":true` keeps the last full-attention block on prefix hits)
  - Prefix caching with host-RAM and LRU disk tiers (`40 GB` free-space floor), Triton Mamba backend, and FlashInfer GDN prefill
  - Vision (up to 32 images/request), reasoning (default effort `medium`), XML tool calling, and JSON-schema structured output

## Numbers

Measured on 2026-10-20 UTC on [scripts/serve-v031-served-daily.sh](scripts/serve-v031-served-daily.sh) (`vllm-qwen38:v0310-r27c-A_S-BA4-L1a-ubplan`) at stock `600 / 575 W` limits (serving host caps both cards at `400 W`). [Served curves][served-curves] · [Standard benchmark][served-std] · [Quality checks][served-qual] · [Tool-eval BA4][tooleval-ba4]

Benchmarks pair **decode-only curves** (`decode_ss.py`, synchronized code/prose streams, `T=0.6`, 1,024 forced tokens, 3 runs) with closed-loop **`vllm bench serve`** (ShareGPT V3 `0%` cached; Spec-Bench `2.19%` disk-tier cached in 13 of 14 cells, `DECISION: NOT-PUBLISHABLE`; [Methodology](docs/METHODOLOGY.md)).

![Served 2026-10-20 decode scaling: r27-served-curves solid and r27-served-std-bench dashed; Spec-Bench has 2.19% tier-cached prompt tokens in 13 cells, A c1 0% and B c1 2.19%](docs/img/decode-scaling-16.svg?v=11dbe540)

Solid lines are decode alone (blue code, red prose: aggregate left, per stream right). Dashed lines are `vllm bench serve` on ShareGPT V3 (green, `0%` cached) and Spec-Bench (brown, `2.19%` tier-cached in 13 cells): wall-clock output left, `1000 / TPOT p50` per stream right.

- **1-stream decode:** **263.9 tok/s** code and **215.9 tok/s** prose (MTP acceptance `0.61–0.68` code, `0.46–0.49` prose)
- **16-stream decode:** **2,648.6 tok/s** code (**165.5**/stream) and **2,239.7 tok/s** prose (**140.0**/stream)
- **`vllm bench serve` (c16):** **1,649.9 tok/s** wall-clock (**115.7**/stream, TTFT `124.0 / 500.3 ms`) on ShareGPT V3; **1,925.1 tok/s** (**130.3**/stream, TTFT `127.2 / 285.6 ms`) on Spec-Bench (`2.19%` tier-cached)
- **Pool accounting:** **5** full `262K` agents or **~75,568** tokens each at 16 agents (`1,490,437` KV pool, R200 GDN state cost; [KV pin][kv-pin])

![Served 2026-10-20 cold prefill and decode at depth from results 2026-10-20-r27-served-curves](docs/img/prefill.svg?v=7f7ae78b)

Cold prefill runs from **9,557 tok/s** (`0.70 s` TTFT) at `6.7K` prompt tokens to **3,994 tok/s** (`50.10 s` TTFT) at `200K`; single-stream code decode reads **271.5 tok/s** at `60K` filler and **224.1 tok/s** at `200K`.

<details>
<summary>Served decode and vllm bench serve full tables (2026-10-20 UTC)</summary>

Decode alone ([r27-served-curves][served-curves], `2026-10-20-141816-r27-served-curves`, `1,490,437` KV pool, `2,757 / 2,757 MiB` free after pre-warm):

| Streams | Code agg | Code / stream | Code acc | Prose agg | Prose / stream | Prose acc |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 263.9 | 263.9 | 0.630 | 215.9 | 215.9 | 0.460 |
| 2 | 443.1 | 221.6 | 0.615 | 377.0 | 188.5 | 0.468 |
| 4 | 949.0 | 237.2 | 0.682 | 766.9 | 191.7 | 0.488 |
| 6 | 1,251.9 | 208.7 | 0.608 | 1,071.8 | 178.6 | 0.473 |
| 8 | 1,669.3 | 208.7 | 0.665 | 1,350.0 | 168.8 | 0.475 |
| 12 | 2,287.7 | 190.6 | 0.672 | 1,860.0 | 155.0 | 0.482 |
| 16 | 2,648.6 | 165.5 | 0.623 | 2,239.7 | 140.0 | 0.476 |

Closed-loop `vllm bench serve` v0.30.0 ([r27-served-std-bench][served-std], `2026-10-20-r27-served-std-bench-1418`; ShareGPT `0%` cached; Spec-Bench `2.19%` tier-cached in 13 cells, A c1 `0%` / B c1 `2.19%`):

| Streams | ShareGPT out | / stream | TTFT p50/p99 (ms) | Spec-Bench out | / stream | TTFT p50/p99 (ms) |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 249.7 | 273.2 | 40.7 / 111.7 | 278.9 | 302.2 | 35.3 / 154.5 |
| 2 | 406.3 | 226.3 | 90.8 / 143.6 | 456.7 | 250.0 | 55.7 / 174.2 |
| 4 | 732.2 | 208.2 | 109.3 / 198.8 | 842.3 | 231.7 | 57.9 / 187.2 |
| 6 | 970.1 | 183.4 | 111.6 / 261.0 | 1,126.0 | 205.1 | 64.3 / 202.4 |
| 8 | 1,163.1 | 164.2 | 113.5 / 302.9 | 1,359.4 | 184.9 | 76.9 / 215.3 |
| 12 | 1,440.8 | 135.7 | 117.6 / 358.8 | 1,712.4 | 154.9 | 116.0 / 243.4 |
| 16 | 1,649.9 | 115.7 | 124.0 / 500.3 | 1,925.1 | 130.3 | 127.2 / 285.6 |

</details>

<details>
<summary>Cold prefill and single-stream decode at depth full tables (2026-10-20 UTC)</summary>

Cold prefill (`kv_capacity_probe.py --conc 1 --tokens 1`, 3 fresh prompts/length, [r27-served-curves][served-curves]):

| Filler | Prompt tokens | TTFT (s) | Prefill (tok/s) |
| ---: | ---: | ---: | ---: |
| 8K | 6,690 | 0.70 | 9,557 |
| 30K | 25,024 | 2.93 | 8,533 |
| 60K | 50,067 | 6.77 | 7,399 |
| 120K | 99,966 | 17.27 | 5,790 |
| 200K | 166,549 | 37.17 | 4,481 |
| 240K | 200,078 | 50.10 | 3,994 |

Single-stream decode at depth (`decode_ss.py --conc 1 --ctx N`, 2 runs/point):

| Filler | Code (tok/s) | Prose (tok/s) | Code acc | Prose acc |
| ---: | ---: | ---: | ---: | ---: |
| 30K | 293.6 | 217.6 | 0.788 | 0.501 |
| 60K | 271.5 | 212.7 | 0.754 | 0.517 |
| 120K | 243.8 | 192.6 | 0.730 | 0.507 |
| 200K | 224.1 | 177.8 | 0.752 | 0.528 |

</details>

### Quality against BF16

Teacher-forced dense fidelity vs [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) BF16 (693 docs, 555,549 positions; [BF16 rulers](docs/FIDELITY.md)), paired with live task checks:

| Configuration | KV dtype | Top-1 | PPL delta | Truncated KL | Source |
| --- | --- | ---: | ---: | ---: | --- |
| **Served (`nvidia/Qwen3.8-27B-NVFP4`, v0.31 BA4 / A_S)** | NVFP4 | **90.71%** | **+1.901%** | **0.0226** (A_S) | [r27 BA4][r27-ba4] · [A_S][r27-as] |
| NVIDIA NVFP4 (v0.29 baseline) | NVFP4 | 90.67% | +1.83% | 0.0226 | [R231][r231] |
| RedHatAI NVFP4 (rollback weights) | NVFP4 | 92.79% | +0.83% | 0.0143 | [BF16 rulers](docs/FIDELITY.md) |
| RedHatAI NVFP4 (FP8 KV reference) | FP8 | 93.08% | +0.36% | 0.0126 | [BF16 rulers](docs/FIDELITY.md) |

- **Tool calling (`tool-eval-bench`, 69 × 4):** **95.2 ± 1.5** on `3.0.0` (resends tool-turn reasoning; 2026-11-26, BA4 active, [Tool-eval BA4][tooleval-ba4]); same-boot `2.1.0` scored **90.8 ± 0.5** (drops reasoning) and **91.0 ± 1.4** (all turns echoed); earlier 8-trial `2.1.0` scored **89.6 ± 1.8** ([Quality checks][served-qual]).
- **Math, coding, and decode ruler:** GSM8K 5-shot `T=0` scored **0.895** (200 problems, [Quality checks][served-qual]); on v0.29 NVIDIA, SWE-Bench Verified scored **387/500** (`77.4%`) and greedy decode median log-prob delta vs BF16 read `0.00046` (`0K`) and `0.00516` (`30K`) ([R231][r231] · [Other configs](docs/OTHER-CONFIGURATIONS.md)).

### Serving checks and probes

- **VRAM headroom and vision stress** ([KV pin][kv-pin] · [Served curves][served-curves]): `2,757 / 2,757 MiB` free after pre-warm; **1,227 MiB** minimum free under concurrent 16-stream decode, `120K` cold prefill, 16 screenshots, and four `4096×4096` images (`16.02 GB` hit `925 MiB` and failed `>= 1,000 MiB`).
- **Prefix cache and disk KV tier** ([No block drop][r27-nbd] · [R231][r231]): **0.071 s** warm TTFT on `32K` revisits (`0.275 s` with block drop) and `12/12` cold-equal greedy outputs; `131K`/`220K` needles retrieved `4/4` from the disk tier after a `16 × 90K` flood (`1.4–2.9 s` warm vs `25–57 s` cold, [History](docs/HISTORY.md)).
- **Boot guard rails** ([Served curves][served-curves] · [KV pin][kv-pin]): `5/5` tool smoke, `96/96` BA4 active, `0` preemptions, `0` engine errors, and `0` Xids across the curve sweep and 28 benchmark boots; the launcher refuses to serve if any version, overlay, graph, pool, or tier check fails.

## Quick start

Requires x86-64 Linux, Docker with `--runtime nvidia`, two RTX 5090 cards with GPU P2P enabled (or `PCIE_IPC=0`), `64 GB` host RAM (`52 GB` container cap), Bash, Python, `curl`, and `tar`. The published GHCR image is the **L1a** build; BA4 admission reports are bound to the serving host's cards ([paired deltas](docs/REPRODUCING.md#published-l1a-image-vs-served-ba4-image)).

```bash
huggingface-cli download nvidia/Qwen3.8-27B-NVFP4 --local-dir "$HOME/models/qwen3.8-27b-nvidia-nvfp4"
docker pull ghcr.io/adrienbrault/qwen3.8-27b-rtx5090:v0310-r27c-A_S-L1a-ubplan@sha256:40b61ed95254de5201cb69a8a02de9da0569fc4ed759cd843d25b9b7b3d73f2c
docker tag ghcr.io/adrienbrault/qwen3.8-27b-rtx5090:v0310-r27c-A_S-L1a-ubplan@sha256:40b61ed95254de5201cb69a8a02de9da0569fc4ed759cd843d25b9b7b3d73f2c vllm-qwen38:v0310-r27c-A_S-L1a-ubplan
cp serve.env.example serve.env && sed -i "s|^MODEL_DIR=|MODEL_DIR=$HOME/models/qwen3.8-27b-nvidia-nvfp4|" serve.env
echo IMAGE=vllm-qwen38:v0310-r27c-A_S-L1a-ubplan >> serve.env && bash scripts/serve.sh
```

For P2P modules ([gpu-p2p-610.sh](scripts/gpu-p2p-610.sh)), `PCIE_IPC=0`, source rebuilds (`scripts/build-v031-image.sh`, `BA4=1`), the optional `16 GiB` RAM + `300 GB` disk KV tier (`KV_TIER_DIR`), or serving-host launchers, see [docs/REPRODUCING.md](docs/REPRODUCING.md) and [docs/CONFIG.md](docs/CONFIG.md).

**Agent clients should send each earlier assistant turn's reasoning back as `reasoning_content` or `reasoning`.** Endpoint `http://127.0.0.1:8020/v1`, model `qwen3.8-27b` (alias `qwen3.6-27b`), default effort `medium`; omitted reasoning renders an empty `<think>` block ([think_echo_probe.py](scripts/think_echo_probe.py) · [echo check](bench/results/r27-tooleval-think.md)).

## Changes, configs, and patches applied

Recent milestones, newest first ([Patch series](patches-v0310/README.md) · [Switches](docs/CONFIG.md) · [Full history](docs/HISTORY.md)):

- **15.90 GB KV pin + no block drop + BA4 (`2026-10-20`)** ([Curves][served-curves] · [KV pin][kv-pin] · [NBD][r27-nbd] · [BA4][r27-ba4])
  - Raises KV pin `14.86 → 15.90 GB`/card (**1,490,437** tokens, `+7.1%`, `1,227 MiB` min free under image stress), enables `"disable_eagle_block_drop":true` (`0.071 s` `32K` warm TTFT, `12/12` cold-equal), and adds per-card admitted Triton BA4 `M=4` `in_proj_ba` GEMM (`+10.0%` c1 paired vs off)
  - **263.9 / 215.9** c1 and **2,648.6 / 2,239.7** c16 aggregate code/prose; `95.2 ± 1.5` on `tool-eval-bench 3.0.0` (2026-11-26), `0.895` GSM8K, `5/5` tool smoke
- **L1a draft-plan layer (`2026-10-17`)** ([L1a][r27-l1a] · [64-seq sweep](docs/OTHER-CONFIGURATIONS.md#l1a-at-64-sequences)): plans pure MTP draft decode from CPU upper bound (`VLLM_SM12X_DRAFT_UB_PLAN=1`), raising prose c1 `+6.8%` and c4/c8 `+4.6–5.3%`; published GHCR image (`4,727.2 / 3,914.3` at c64, [64-seq chart](docs/img/decode-scaling-64.svg))
- **vLLM v0.31.0 + FlashInfer 0.7 split-KV rebase (`2026-10-16`)** ([A_S][r27-as] · [Port status](patches-v0310/PORT-STATUS.md)): rebases SM120 NVFP4 KV onto v0.31.0 (`patches-v0310/`), restores FlashInfer 0.7 split-KV verify via patch `0136` (`1,377 → 380 µs`/step), and avoids FlashInfer 0.6.16 cuDNN plan-eviction Xid 13
- **NVIDIA NVFP4 + MTP + `pcie_ipc` (`2026-09-04 – 09-09`)** ([R231][r231] · [R207][r207] · [R185][r185]): `nvidia/Qwen3.8-27B-NVFP4` (`387/500` SWE-Bench Verified), MTP head replacing DFlash2 (`+24%` KV pool), BF16 GDN state, batch-sharded sampling (`0147`), and vendored `pcie_ipc` TP=2 AR (`0138`/`0148`)
- **Earlier generations (`2026-06 – 09-03`) and `v0.32.0` candidate (`2026-10-21`):** archived in [docs/HISTORY.md](docs/HISTORY.md), [docs/OTHER-CONFIGURATIONS.md](docs/OTHER-CONFIGURATIONS.md), and [bench/RESULTS.md](bench/RESULTS.md)

## Progression across served configurations

Decode columns show `code / prose` tok/s (`decode_ss.py`, aggregate at c16); prefill shows cold rate at `6.7K / 200K` prompt tokens ([History](docs/HISTORY.md) · [All results](bench/RESULTS.md)):

| Release | c1 (tok/s) | c16 agg (tok/s) | Prefill 6.7K / 200K | KV pool | Report | Description |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| **v0.31 pin 15.90 + NBD + BA4**<br>`26-10-20` | 263.9 / 215.9 | 2,648.6 / 2,239.7 | 9.56k / 3.99k | 1.49M | [r27-served][served-curves] | 15.90 GB/card KV pin, no trailing-block drop, BA4 Triton M=4 GEMM |
| **v0.31 BA4 14.86 GB**<br>`26-10-19` | 273.3 / 225.3 | 2,646.7 / 2,232.2 | 9.58k / 4.00k | 1.39M | [r27-ba4][ba4-curves] | Admitted Triton M=4 `in_proj_ba` GEMM on L1a; 96/96 active |
| **v0.31 L1a draft-plan**<br>`26-10-17` | 241.7 / 190.4 | 2,677.5 / 2,228.5 | 9.57k / 3.99k | 1.39M | [r27-l1a][l1a-curves] | CPU upper-bound pure draft-decode plans (`VLLM_SM12X_DRAFT_UB_PLAN=1`) |
| **v0.31 A_S split-KV**<br>`26-10-16` | 229.5 / 189.6 | 2,633.4 / 2,205.8 | 9.54k / 3.99k | 1.39M | [r27-as][as-curves] | vLLM v0.31.0 + FlashInfer 0.7.0.post1 + patch 0136 split-KV override |
| **v0.29 NVIDIA + 14.86 GB**<br>`26-09-09` | 212.5 / 169.1 | 2,443 / 2,086 | — | 1.39M | [R675][r675] · [R231][r231] | `nvidia/Qwen3.8-27B-NVFP4` + MTP ns3 + `pcie_ipc` + BSS on v0.29.0rc2 |

<details>
<summary>Earlier served milestones (2026-08 – 2026-09-06)</summary>

| Release | c1 code | c16 agg code | KV pool | Report | Description |
| --- | ---: | ---: | ---: | --- | --- |
| **v0.29 RedHatAI + MTP ns3**<br>`26-09-06` | 209.1 | — | 1.31M | [R207][r207] | Checkpoint MTP head replaces DFlash2 (`+24%` KV pool, `+11.5%` c16 code) |
| **v0.29 RedHatAI + DFlash2 + `pcie_ipc`**<br>`26-09-05` | 333 | 1,870 | 1.02M | [R185][r185] | BF16 GDN state + FlashInfer `pcie_ipc` TP=2 AR + batch-sharded sampling |
| **v0.28 RedHatAI + FP8 KV**<br>`26-09-02` | — | — | 654K | [R156](docs/R156-DECISION.md) | RedHatAI checkpoint chosen by BF16 ladder (`386/500` SWE-Bench Verified) |
| **v0.28 gittensor + TP=2 DFlash2**<br>`26-08-31` | 298.9 | 1,522 | 747K | [Other configs](docs/OTHER-CONFIGURATIONS.md) | Second RTX 5090 added with QuixiAI P2P kernel modules (`TP=2`) |
| **v0.28 1-card NVFP4 KV + MTP**<br>`26-08-28` | 175.0 | — | 381K | [History](docs/HISTORY.md) | Single RTX 5090: XQA NVFP4 decode, native disk tier, async scheduling |

</details>

## Hardware

| Part | Details |
| --- | --- |
| GPUs | <ul><li>Two NVIDIA RTX 5090 32 GB (<code>sm_120</code>), PCIe Gen5 x8/x8, driver 610.57.04 with <a href="https://github.com/QuixiAI/open-gpu-kernel-modules">QuixiAI open kernel modules</a>, <strong>PCIe P2P enabled</strong> (<a href="scripts/gpu-p2p-610.sh">installer</a>)</li><li>ASUS 600 W / HP OEM 575 W stock (measured), <code>400 W</code> serving cap (<a href="bench/results/r27-power-cap.md">400 W delta</a>); memory <code>+4500 MHz</code>, core stock (<a href="scripts/gpu-tune.sh">tune</a>)</li></ul> |
| Host and memory | <ul><li>ASRock X870 Taichi Creator, AMD Ryzen 7 9800X3D, <code>64 GB</code> DDR5-6000 (<code>52 GB</code> container cap), Ubuntu 24.04 HWE</li><li>Gen5 x4 NVMe for weights plus <code>393 GB</code> direct-I/O loopback KV disk tier (<a href="docs/CONFIG.md#host">host tuning and power details</a>)</li></ul> |

## Method, caveats and repository map

- **Method:** `## Numbers` comes from the 2026-10-20 UTC served runs ([Served curves][served-curves] · [Standard benchmark][served-std] · [Quality checks][served-qual]) plus the 2026-11-26 BA4 tool-eval run ([Tool-eval BA4][tooleval-ba4]). Protocols, capacity math, and probes live in [docs/METHODOLOGY.md](docs/METHODOLOGY.md) and [bench/RESULTS.md](bench/RESULTS.md).
- **Power cap and Spec-Bench hits:** measurements ran at stock `600 / 575 W`; the serving `400 W` cap binds in deep decode (`-3.5%` to `+4.7%` decode, `6.2–12.6%` slower cold prefill; [400 W report][r27-power]). Thirteen Spec-Bench cells served `2.19%` prompt tokens from the persistent disk tier (`DECISION: NOT-PUBLISHABLE`); ShareGPT V3 had `0%` cached.
- **Boot variance and deep concurrency:** speculative decode varies across boots (`decode_ss.py` reports rate and acceptance; determinism protocol in [docs/FIDELITY.md](docs/FIDELITY.md)). Concurrent short prompts and deep single streams are measured separately; passive live-agent observations at `400 W` are in [r27-live-agents][r27-live].
- **Repository map**
  - **Config and setup:** [Flags and host tuning](docs/CONFIG.md) · [Reproducing and launchers](docs/REPRODUCING.md) · [Design notes](docs/DESIGN.md) · [Gotchas](docs/GOTCHAS.md) · [Rejected](docs/REJECTED.md)
  - **Patches and benchmarks:** [v0.31 patches](patches-v0310/README.md) · [BF16 fidelity](docs/FIDELITY.md) · [Other configs](docs/OTHER-CONFIGURATIONS.md) · [History](docs/HISTORY.md) · [Methodology](docs/METHODOLOGY.md) · [Results](bench/RESULTS.md) · [Third-party](THIRD_PARTY.md)

Original recipe work uses the [MIT licence](LICENSE). Everything derived from vLLM, LMCache, or FlashInfer remains Apache-2.0-derived; per-file provenance and credits are in [THIRD_PARTY.md](THIRD_PARTY.md).

[served-curves]: bench/results/r27-served-curves.md
[served-std]: bench/results/r27-served-std-bench.md
[served-qual]: bench/results/r27-served-quality.md
[tooleval-ba4]: bench/results/r27-tooleval-ba4.md
[kv-pin]: bench/results/r27-kv-pin.md
[r27-nbd]: bench/results/r27-no-block-drop.md
[r27-ba4]: bench/results/r27-ba4.md
[ba4-curves]: bench/results/r27-ba4-curves.md
[r27-l1a]: bench/results/r27-l1a.md
[l1a-curves]: bench/results/r27-l1a-curves.md
[r27-as]: bench/results/r27-v031-splitkv.md
[as-curves]: bench/results/r27-as-curves.md
[r231]: bench/results/r231-promote-nvidia.md
[r207]: bench/results/r207-promote-mtp.md
[r185]: bench/results/r185-pcie-ipc-all-reduce.md
[r675]: bench/results/r675-27b-curves.md
[r27-power]: bench/results/r27-power-cap.md
[r27-live]: bench/results/r27-live-agents.md
