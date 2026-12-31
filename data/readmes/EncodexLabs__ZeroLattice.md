![ZeroLattice — 95B on One RTX 5090 at 333 tok/s and 2M Context](hf_release/NemoChonk-Nano-95B-A7B-Preview-ZeroLattice-2.18bpw/cover.png)

# ZeroLattice — 95B Hybrid MoE on One 32 GB RTX 5090

**Bare-metal zero-PyTorch C++20 inference for 95.2B hybrid MoE models (`mistralai/NemoChonk-Nano-95B-A7B-Preview`, Mistral 5 Nano) in pure GDDR7 VRAM — `332.90 tok/s` `B=1` decode, `10,069.7 tok/s` prefill, `1,830.00 tok/s` code edits, and `2.0M` context residency at factory-stock `420.00 W` (`0%` host weight offload, `0` pickles).**

[![Release: v1.0.0](https://img.shields.io/badge/Release-v1.0.0-0F766E)](https://github.com/EncodexLabs/ZeroLattice/releases/tag/v1.0.0)
[![MITNC-1.0](https://img.shields.io/badge/Engine%20%26%20Weights-MITNC--1.0-blue)](LICENSE)
[![Apache-2.0 dual](https://img.shields.io/badge/Commercial-Apache--2.0%20dual-0369A1)](COMMERCIAL_LICENSE.md)
[![reproduce/ Apache-2.0](https://img.shields.io/badge/reproduce%2F-Apache--2.0-green)](reproduce/LICENSE)
[![Paper CC-BY-4.0](https://img.shields.io/badge/Paper%20%26%20Docs-CC--BY--4.0-lightgrey)](PAPER_LICENSE)
[![arXiv:2612.47041](https://img.shields.io/badge/arXiv-2612.47041-b31b1b.svg)](https://arxiv.org/abs/2612.47041)
[![DOI 10.5281/zenodo.25685994](https://zenodo.org/badge/DOI/10.5281/zenodo.25685994.svg)](https://doi.org/10.5281/zenodo.25685994)
[![X @EncodexLabs](https://img.shields.io/badge/X-@EncodexLabs-050608)](https://x.com/EncodexLabs)

**[Download Weights on Hugging Face](https://huggingface.co/EncodexLabs/NemoChonk-Nano-95B-A7B-Preview-ZeroLattice-2.18bpw)** · **[arXiv:2612.47041](https://arxiv.org/abs/2612.47041)** · **[Read the 13-Page Paper (PDF)](paper/ZeroLattice_Paper.pdf)** · **[HTML5 Web Edition](paper/index.html)** · **[arXiv Bundle](paper/arxiv_zerolattice.tar.gz)** · **[Test Blackwell Kernels in 0.28s](https://github.com/EncodexLabs/zerolattice_test_kernels)** · **[Audit Benchmarks Dataset](https://huggingface.co/datasets/EncodexLabs/ZeroLattice-Benchmarks)** · **[Follow @EncodexLabs on X](https://x.com/EncodexLabs)**

**Machine-Readable:** [`llms.txt`](llms.txt) · [`benchmarks.json`](benchmarks.json) · [`RELEASE_MANIFEST.json`](RELEASE_MANIFEST.json)

---

## Why Developers Switch to ZeroLattice

- **Zero offload cliff:** Compresses `mistralai/NemoChonk-Nano-95B-A7B-Preview` (95.2B total / 6.7B active: 32 GDP + 8 DSA NoPE layers, 512 shortcut-latent MoE experts) from **`58.10 GB` native `MXFP4`** (`3.28 tok/s` PCIe offload) down to **`26.79 GiB` pure SafeTensors** (`26.52 GiB` packed `.zlbin` base + `0.422 GiB` shortlist + `0.495 GiB` `mtp_1bit.safetensors` = **`27.44 GiB` total**, **`0%` host weight offload**).
- **Zero PyTorch, bare-metal C++20:** Standalone `sm_120a` binary (`LDD_TORCH=0`) uses **`422.02 MiB` host RSS**, boots in **`~3.5 s`**, and reclaims **`+1.3 GiB` VRAM** over Python/PyTorch stacks — no Conda, no Triton compile stalls, no GIL jitter.
- **Beats `llama.cpp` at factory-stock `420.00 W`:** **`332.90 tok/s`** `B=1` FP8 graph decode (**`1.64×`** vs `UD-IQ2_XXS` `202.98 ± 5.42 tok/s`), **`10,069.7 tok/s`** `2k` prefill (**`2.03×`**), and **`1,745.58 agg`** at `B=8` — with stock memory clocks (`mem=13,801 MHz`, `NO -lmc`).
- **Real SWE-bench agent speed:** Sustains **`2.47` accepted tokens/step** across `295,117` live SWE-bench steps, **`1.89×` effective completion tok/s** (`92.3%` prefix-cache hit), **`504.64 tok/s`** novel speculative decode, and **`1,830.00 tok/s`** prompt-local code edits (`eq=1`, bit-exact post-`[/THINK]`).
- **`2.0M` context residency on one 32 GB GPU:** `ZL2` rotated sparse KV packs keys, values, and DSA indexer keys into **`1,424 B/tok`** (**`3.71×` smaller** than `5,280 B/tok` FP8), holding **`2,097,152` tokens** in **`31,421 MiB`** (`30.68 GiB`) VRAM — backed by `28 GiB HugeTLB` swaps and `io_uring O_DIRECT` NVMe reloads.
- **Soak-proven & zero pickles:** Cleared a **25-minute chaotic soak** (`3,382` requests, **`10/10` hard gates**, `0` errors, `0` leaked pages, `0.0 MiB` steady VRAM drift, peak `65.42 °C`). Ships as **7 pure `.safetensors` shards (`0` pickles)** plus `mtp_1bit.safetensors`.

---

## Benchmark Comparison: ZeroLattice vs `llama.cpp` vs Native `MXFP4` Offload

*Test rig: `1× RTX 5090` (`sm_120a`, 32 GB GDDR7), factory-stock **`420.00 W`** (`mem=13,801 MHz`, `NO -lmc`), `nvidia-open 620.70.10`, `CUDA 13.5.79`.*

| Regime / Metric | **ZeroLattice (`0%` Offload)** | `llama.cpp` (`8899c49`, `UD-IQ2_XXS`) | Native `MXFP4` Offload | Notes / Efficiency |
| :--- | ---: | ---: | ---: | :--- |
| **Model Footprint** | **`26.79 GiB`** shards (`27.44 GiB` total) | 100% GPU-res (`4.9 GiB` free @ `128k`) | `58.10 GB` (PCIe offload) | `26.52 GiB` `.zlbin` + `0.422 GiB` SL + `0.495 GiB` MTP; `0` pickles |
| **Raw `B=1` Decode (`FP8`)** | **`320.43` / `332.90 tok/s`** | `202.98 ± 5.42 tok/s` | `3.28 tok/s` | Engine (`1.58×`) / graph (`1.64×`, best `335.68`); `1,152.0 GB/s` SL-adj (`73.6%` of `1,564.9 GB/s` ceil, `76.3%` of `1,510.54` D2D copy, `64.3%` of `1,792` nom; `82.6%` unshortlisted equiv.) |
| **Prefill (`2k`)** | **`10,069.7 tok/s`** | `4,952.9 tok/s` | — | **`2.03×`** faster; `det_max_abs = 0.0` |
| **Prefill (`32k` `FP8` / `ZL2`)** | **`8,669.2` / `8,441.7 tok/s`** | `4,525.0 tok/s` / — | — | **`1.92×`** (`FP8`); `det_max_abs = 0.0` |
| **Concurrent `B=4 @ 16k` / `B=8` Ident.** | **`882.01` / `1,745.58 agg`** | — | — | `+10.3%` fine `PAGE_CAP_BUCKETS`; isolated 2-stream: `+15.2%` `B=1` (`278.06 → 320.43`) / `+18.0%` `B=8` (`1,479.04 → 1,745.58`), `max_abs=0.0`, `PDL` killed (`-1.45%`, `G048`); `2.68×` bundled w/ TC+LUT |
| **Live Shared-`100k` Swarm (`B=8 / 16 / 32`)** | **`867.58` / `943.11` / `965.66 agg`** | — | — | `c=1024` (`+81.2%` `B=8` via `fast_tail_`); `c=2048`: `790.4 / 918.4 / 945.3`; GPU graph **`1,512.05 agg`** |
| **Cauchy-Schwarz `lm_head` Shortlist** | **`0.259 ms`** (`lm_stage2`: `30.8 µs`) | — | — | Down from `0.475 ms` (**`1.83×`**, `107.8 → 30.8 µs`); `KL_FP64 = 3.25e-12` |
| **Speculative `B=1` (Novel / Hard C++)** | **`504.64` / `350.74 tok/s`** | — | — | `novel0` / hard C++ opt-in `DSpark` (`+11.9%` from `313.51`); **`2.47` tok/step** across `295,117` live SWE-bench steps |
| **Speculative `B=1` (Code Edit, `eq=1`)** | **`1,830.00` `FP8` / `1,796.91` `ZL2`** | — | — | Prompt-local, bit-exact post-`[/THINK]`; separate `test_w3_w4.cpp` **`2,235.13 tok/s`** = exact-continuation verifier replay ceiling (App. C) |
| **Long-Context Residency (`32 GB` GPU)** | **`2.0M` (`2,097,152`)** (`31,421 MiB`) | `128k` tested (`F16` KV) | — | `30.68 GiB` VRAM, finite `ssm_rms = 0.0539`, `364 s` prefill; `ZL2` `1,424 B/tok` (`3.71×` smaller than `5,280 B/tok` FP8) |
| **3-Tier Memory (`HugeTLB` / NVMe)** | **`19.72 GB/s` / `114.28 ms`** | — | — | `28 GiB HugeTLB`: `19.72 GB/s` FP8 (`3.41×`), `14.67 GB/s` ZL2 (`2.79×`); `io_uring O_DIRECT` `500k` cold reload (`6.49 GB/s`) |
| **`WikiText-2` PPL (uncalibrated spans)** | `6.4512` (`16,384` cold tokens\*) | `6.1252` (`8,184` warm\*) | `5.5228` (teacher) | KLD `0.1809`, Top-1 `83.81%` on earlier `26.79 GiB` ckpt (\*see span caveat below) |
| **25-Min Chaotic Production Soak** | **`10/10` gates, `0` errors** | — | — | `3,382` reqs, `0` leaked pages, `0.0 MiB` steady VRAM drift, peak `65.42 °C` |

![ZeroLattice vs llama.cpp Regime-Separated Throughput Shootout](paper/figures/fig1_throughput_shootout.png)

*Figure 1: Regime-separated throughput comparison at factory-stock `420.00 W` — raw non-speculative `B=1` decode (A), `2k` and `32k` prefill (B), and concurrent batch / speculative `B=1` accepted throughput (C).*

---

## Six Core Systems Contributions

![ZeroLattice 32 GB Single-Slab Budget and 2-Stream CUDA Graph Timeline](paper/figures/fig0_architecture_timeline.png)

*Figure 2: Single-slab 32 GB RTX 5090 memory budget (`0%` host weight offload) and 2-stream CUDA Graph overlap schedule (`MoE || Mixer+Shared`).*

1. **Shortcut-Latent 2-Stream Overlap (`MoE || Mixer+Shared`):** Exploits pre-mixer residual independence inside CUDA Graphs on consumer `sm_120a` for isolated **`+15.2%` (`B=1`: `278.06 → 320.43`)** and **`+18.0%` (`B=8`: `1,479.04 → 1,745.58`)** speedups with bit-exact parity (`max_abs = 0.0`). Speculative `PDL` was tested and killed (`-1.45%`, [`docs/GRAVEYARD.md`](docs/GRAVEYARD.md)).
2. **CUDA-Graph Cauchy-Schwarz `lm_head` Shortlist:** `NVFP4_g16` Stage-1 paired with conservative FP16 row norms cuts full-vocab head latency from `0.475` to **`0.259 ms` (`1.83×`)** with zero host sync (`lm_stage2` `107.8 → 30.8 µs`) and **`KL_FP64 = 3.25e-12`**.
3. **Dual-Profile `FP8 ↔ ZL2` Rotated Sparse KV (`1,424 B/tok`):** Compresses K, V, and DSA indexer keys at `2.000` codes / `2.125` payload / `2.225` amortized bits/val (**`3.71×` smaller** than `5,280 B/tok` FP8) for **`2,097,152`-token single-GPU residency** (`31,421 MiB`, `ssm_rms = 0.0539`) while keeping `FP8` default at `<= 128k`.
4. **`0.495 GiB` `1.125 bpw` Native `MTP-3` + Suffix Drafting + Exact-`0.0` GDP Rollback:** **`3.54×` drafter shrink** (`mtp_1bit.safetensors`, RHT-128, zero pickles) combined with `HotSAM`/`RepoSuffixStore` and 3-Householder GDP rollback (`23–112 µs` replay, `max_abs = 0.0`) delivers **`2.47` accepted tokens/step** across `295,117` live SWE-bench steps (`504.64` novel, `350.74` hard C++ w/ opt-in `DSpark`, `1,830.00` prompt-local edit).
5. **Zero-PyTorch `sm_120a` C++20 Runtime & Scheduler Co-Design:** Removing PyTorch (`LDD_TORCH=0`) reclaims **`+1.3 GiB` VRAM** (`422.02 MiB` RSS, `~3.5 s` boot). Live-vs-GPU gap audits landed fine `PAGE_CAP_BUCKETS` (**`+10.3%`** `B=4 @ 16k`) and `fast_tail_` co-batching (**`+81.2%`** live `100k` swarm → **`867.58 agg`**).
6. **3-Tier Bare-Metal Linux Memory & `CCD0`/`CCD1` Co-Processing:** `28 GiB HugeTLB` host swaps (**`19.72 GB/s`** FP8, `3.41×`; **`14.67 GB/s`** ZL2, `2.79×`), `io_uring O_DIRECT` NVMe slabs (**`114.28 ms`** cold `500k` reload, `6.49 GB/s`), and `CCD1`-pinned CPU sidecars at zero GPU VRAM.

---

## Public Academic Quality & Head-to-Head Agentic Coding (Stock `420.00 W`)

| Benchmark | ZeroLattice Result | Baseline / Confidence Interval / Notes |
| :--- | ---: | :--- |
| **`AIME 2025`** (`avg@16`) | **`93.33%`** (`448/480`) | Rollout CI `[90.74%, 95.24%]`; `maj@16 = 29/30` `[83.33%, 99.41%]`, `pass@16 = 30/30` |
| **`LiveCodeBench v6`** (hidden `avg@3`) | **`89.33%`** (`469/525`) | **`19,611` private tests**; problem-clustered 95% CI **`[84.95%, 93.33%]`**; `pass@3 = 161/175`, `maj@3 = 158/175` (Easy `100%`, Med `96.2%`, Hard `79.2%`) |
| **`SWE-bench Verified`** (`n=50`, 12 repos) | **`39/50` (`78.0%`) → `41/50` (`82.0%`)** | vs `llama.cpp` `42/50` (`84.0%`); `1.54×` 1st-pass gen wall (`p=0.2500`) / `1.28×` post-retry (`p=1.0000`), **`1.89×` comp tok/s** (`92.3%` cache hit) |
| **`Terminal-Bench 2.0`** (`n=50`, 16 cats) | `28/50` (`56.0%`, `18` TO) | vs `llama.cpp` `32/50` (`64.0%`, `10` TO, `p=0.2891`); **`0` non-timeout wrong-answer losses** (all `6/6` `llama`-only wins were ZeroLattice timeouts; `2/2` ZL-only clean wins), **`1.53×` median speedup** across `25` clean `both_pass` pairs (`17/25` faster) |
| **`OpenAI-MRCR`** (`<=128k`, thr. `0.85`) | **`19/20` (`95.0%`)** | `284.31 tok/s` (`max=4096`); paired M08 (`max=768`): `18/20` `FP8` vs `15/20` `ZL2` |
| **`BFCL v3`** (tool calling) | **`278/300` (`92.7%`)** | `0` JSON fails, `10/10` live **Tekken v15** tool round-trips |
| **`MATH-500 L5`** | **`52/54` (`96.3%`)** | Level-5 slice, symbolic grading |
| **`NIAH`** (`ZL2`, `chunk=2048` post-hotfix) | **`128k` / `500k` / `2.0M` PASS** | `1M`/`1.5M` single-trial miss, `3×500k` `1/3` unpartitioned (vs earlier `chunk=1024`: `1.0M` PASS & `3×500k` `3/3`) |
| **25-Min Chaotic Production Soak** | **`10/10` hard gates** | `3,382` reqs, `0` errors, `0` leaked pages, `0.0 MiB` steady VRAM drift, peak `65.42 °C` |

---

## 3-Step Quickstart

```bash
# Step 1 — Preflight host deps & build standalone zero-PyTorch sm_120a C++20 runtime (CUDA 13.x + RTX 5090)
bash reproduce/bootstrap_host.sh && bash reproduce/build_zerolattice.sh

# Step 2 — Pack or verify the ZLBN v1 binary layout (CPU-runnable Python helper)
python3 scripts/pack_zlbin.py --safetensors-dir /path/to/hf_shards --mtp /path/to/mtp_1bit.safetensors --out /tmp/model.zlbin
python3 scripts/pack_zlbin.py --verify /tmp/model.zlbin

# Step 3 — Regenerate figures, verify SHA-256 manifest, sync & license gates, and run CPU tests
bash reproduce/reproduce_all.sh && pytest -q tests/test_zerolattice_cpu.py
```

> **Verify Blackwell kernels in `0.28 s` — no model weights needed:** Run the standalone suite at **[`EncodexLabs/zerolattice_test_kernels`](https://github.com/EncodexLabs/zerolattice_test_kernels)**.  
> *Note on Step 2:* The shipped RTX 5090 `zerolattice_m5.zlbin` (SHA-256 in [`RELEASE_MANIFEST.json`](RELEASE_MANIFEST.json)) additionally applies GPU-repacked `NVFP4` `dense_ffn`/`shared_w1` and the precomputed `NVFP4_g16` `lm_head` shortlist.

---

## Built for Discovery: SEO & AI-Agent Ready

ZeroLattice ships structured, verifiable metadata and drop-in agentic serving endpoints so humans, search engines, and coding agents can audit and integrate in one hop:

- **Agent-native discovery files:** [`llms.txt`](llms.txt) (concise machine-readable brief), [`benchmarks.json`](benchmarks.json) (every verified metric, CI, and baseline config), [`RELEASE_MANIFEST.json`](RELEASE_MANIFEST.json) (SHA-256 ledger across binaries, shards, and docs), and [`EncodexLabs/ZeroLattice-Benchmarks`](https://huggingface.co/datasets/EncodexLabs/ZeroLattice-Benchmarks).
- **Safe & portable distribution:** **7 pure `.safetensors` shards + `mtp_1bit.safetensors`** (`0` pickles, audited automatically by `tests/test_zerolattice_cpu.py`).
- **Drop-in serving APIs:** OpenAI-compatible **`/v1/chat/completions`** and **`/v1/responses`**, native **Tekken v15** tool calling (`10/10` live round-trips, `0` JSON fails on BFCL v3), and **MCP 2.x** support.

---

## Documentation Monograph (`docs/`, `CC-BY-4.0`)

- [`docs/END_TO_END_OPTIMIZATION.md`](docs/END_TO_END_OPTIMIZATION.md) — 9-phase Linux AI workstation playbook (14 hardware/OS landmines)
- [`docs/HOW_WE_BUILT_IT.md`](docs/HOW_WE_BUILT_IT.md) — Chronological engineering log from Python/Triton to zero-PyTorch C++20
- [`docs/ARCHITECTURE_END_TO_END.md`](docs/ARCHITECTURE_END_TO_END.md) — Packing, CUDA graphs, 3-tier memory, speculative rollback, HTTP/SSE/MCP
- [`docs/ROOFLINE_FORENSICS.md`](docs/ROOFLINE_FORENSICS.md) — `nsys` / `ncu` Blackwell methodology and live-vs-GPU gap audits
- [`docs/GRAVEYARD.md`](docs/GRAVEYARD.md) — 55 killed hypotheses (`G001–G055`) with measured numbers
- [`docs/MODEL_ADAPTATION_GUIDE.md`](docs/MODEL_ADAPTATION_GUIDE.md) — Plug-in adapter guide for new MoE, hybrid-SSM, and Transformer models

---

## Foundations, Scope & Smart License Split

- **Quantization Foundations:** Credits **QuIP**, **QuIP#**, and **QTIP** for Randomized Hadamard Transforms, Block-LDLQ, and 8D vector codebooks. Our controlled causal ablation retired exact-zero `0^8` (`0^8 → 1^8` improved `lastKL -0.02251`, Top-1 `+3.13 pp`).
- **Scope (`v1.0.0`) & Caveats:** Text/code-only in `v1.0.0` (the 30-layer Pixtral vision tower remains untouched for **`v1.1`**). *`WikiText-2` span caveat:* `llama.cpp` (`8899c49`) scores `8,184` warm second-half predictions with per-chunk BOS per `perplexity.cpp:540,622`, whereas ZeroLattice scores `16,384` cold-start tokens on the earlier `26.79 GiB` checkpoint. `FrontierCode 2.0`, `SWE-Atlas`, and `Terminal-Bench 4.1 AA` are closed leaderboards cited as upstream Mistral references only. The separate `test_w3_w4.cpp` **`2,235.13 tok/s`** measurement is an exact-continuation verifier replay ceiling (Appendix C).
- **Appendix B Daily 420 W Profile (non-headline):** `+250 / +1,600 MHz` (`15,401 MHz` memory), **`1,669.55 GB/s`**, `B=1` **`343.25`**, `B=4` **`1,001.64`**, `B=8` **`1,829.88`**, `ZL2` edit **`1,839.3`**, `10/10` live SHA-256 == stock.

| Component | License | Details |
| :--- | :--- | :--- |
| Core engine (`zerolattice_cpp/`, `engine_v3/`, `zerolattice/`), kernels & quantized weights | **[`MITNC-1.0`](LICENSE)** + **[`COMMERCIAL_LICENSE.md`](COMMERCIAL_LICENSE.md)** | `Apache-2.0` commercial dual available (`chafik.moucharaf@encodex.ai`); derived from Mistral 5 Nano under the **Mistral 5 Ecosystem Open-Weight License** (`2026 - Mistral`) |
| `reproduce/`, `tests/` & `scripts/pack_zlbin.py` | **[`Apache-2.0`](reproduce/LICENSE)** | Plain permissive license for reproduction, packing, and benchmarking |
| `paper/` & `docs/` | **[`CC-BY-4.0`](PAPER_LICENSE)** | Paper PDF, HTML5 edition, figures, and technical monograph |

## Citation

```bibtex
@article{moucharaf2026zerolattice,
  title         = {ZeroLattice: Running a 95B Language Model at 2M Context on a Single 32 GB RTX 5090},
  author        = {Moucharaf, Chafik and Gupta, Ashish and Adhikari, Prayush},
  journal       = {arXiv preprint arXiv:2612.47041},
  eprint        = {2612.47041},
  archivePrefix = {arXiv},
  year          = {2026},
  version       = {1.0.0},
  doi           = {10.5281/zenodo.25685994},
  url           = {https://arxiv.org/abs/2612.47041}
}
```
