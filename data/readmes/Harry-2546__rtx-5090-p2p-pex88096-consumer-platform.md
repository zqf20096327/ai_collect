# 4×RTX 5090 on a Consumer Intel Board


A complete, dated engineering record of building a **4×RTX 5090 (128 GB VRAM) LLM inference rig** on an ASUS ROG STRIX **Z690-A** (Intel consumer platform) with a Broadcom **PEX88096** PCIe switch — a combination the public record said was uncharted (every documented 88096 success I could find was AM5 / EPYC / Threadripper).

This repo is written as a **journey, not a highlight reel**: every revision of the plan is kept, and the 16 measurements we got wrong along the way are listed with their corrections.

## Why this exists

- 3 of 4 GPUs would not POST. Root cause: the BIOS reserves a **256 GB 64-bit MMIO window**; each 5090 consumes ~64 GB of it (32 GiB BAR1 × 32 GB alignment + BAR3). Solution: BIOS Re-Size BAR off + `pci=nocrs` + a boot service that reprograms each card's BAR1 to 32 GiB via `setpci` and re-enumerates the switch tree before the driver loads.
- P2P over the switch measured **28.6 GB/s per pair unidirectional / 56.5 bidirectional** (copy engine), 4/4 links Gen4 ×16, Xid/AER/DMAR zero.
- Serving [Qwen3.8-Flash-Next NVFP4 (QWEN-PEDIA r10)](https://github.com/abtraore/QWEN-PEDIA) on vLLM TP4+EP: **116 steps/s vs the author's 106 baseline**, ~1,200 tok/s at 8-way concurrency. Full benchmark methodology lives in the companion repo [`llm-inference-bench`](https://github.com/Harry-2546/llm-inference-bench).
- 2026-11-06: the first launch on an upstream vLLM nightly (b12x kernels, pure TP4, FlashInfer PCIe IPC all-reduce, CPU KV tier) replaced the r10 image. On a replay trace built from the statistics of 5,130 real agent requests (prompt lengths, per-turn growth, tool gaps and concurrency), request latency weighted by real traffic went from 6.00 to 4.39 s (−27%), and three overlapping 330K–410K-token sessions from 526 to 159 s. The baseline is the r10 community image, not stock vLLM. Method: [`llm-inference-bench`](https://github.com/Harry-2546/llm-inference-bench#headline-results-all-reproducible-with-these-scripts).
- Later (2026-11-21), the FP4-Local checkpoint on upstream vLLM plus four unmerged PRs: **379 tok/s single-stream, 1,375 tok/s 8-way, 4.65 s TTFT on a cold 60K prompt**, with a 56 GB CPU KV tier in host RAM. Per-change A/B table and patches: [`llm-inference-bench/pc2/fast-2026-11`](https://github.com/Harry-2546/llm-inference-bench/tree/master/pc2/fast-2026-11).
- In service since then: about 15,400 requests over six days, two GPU incidents and what we changed. Recipe and production record: [`llm-inference-bench/pc2/recipe-2026-11-27`](https://github.com/Harry-2546/llm-inference-bench/tree/master/pc2/recipe-2026-11-27).
- 2026-12-04: moved to the 12-02 nightly with the patches ported, an SM120 dispatch change for the hyper-connection small-M kernel, and MTP K=3. Decode step at 2K context went from 6.83 to 5.91 ms, and single-stream agent-workload decode is about +6% over K=4 on the same image. About 30 configs and PRs were tested, most of them flat or negative, and the reasons are written down. Recipe: [`llm-inference-bench/pc2/recipe-2026-12-04`](https://github.com/Harry-2546/llm-inference-bench/tree/master/pc2/recipe-2026-12-04), tests and process: [`pc2/bench-2026-12-04`](https://github.com/Harry-2546/llm-inference-bench/tree/master/pc2/bench-2026-12-04).
- 2026-12-08 to 12-23: our own CUDA in FlashInfer's PCIe IPC all-reduce (the MoE shared-expert add fused into it, and an int8 all-reduce for 16–32 rows), Triton decode kernels, sparse logits for speculative decoding and four nightly upgrades. The 12-23 build is published as diffs against the image in [`llm-inference-bench/pc2/recipe-2026-12-23`](https://github.com/Harry-2546/llm-inference-bench/tree/master/pc2/recipe-2026-12-23). With the same unmodified probe script as on 11-21 it does 590.2 tok/s single stream and 2,254 at 8-way (11-21: 379.3 and 1,375). Reproduced from the published files on 12-24: 591.1 and 2,267. Decode step on the same 24 agent-shaped calls: 6.05 ms for the 12-04 config, 4.47 ms on 12-23. Results and method: [`llm-inference-bench/pc2/prod-2026-12-24`](https://github.com/Harry-2546/llm-inference-bench/tree/master/pc2/prod-2026-12-24). On 12-24 small kernels moved onto parallel streams took production to 610.9 and 2,278 tok/s and 4.39 ms. Those changes are not in the published set yet.
- Bugs found on this rig went upstream: 8 vLLM PRs (6 open, plus the first version of one of them and one closed after the cause turned out to be a hardware fault on one card), two open FlashInfer PRs and one co-authored vLLM PR merged on 12-18, listed in [`llm-inference-bench`](https://github.com/Harry-2546/llm-inference-bench#upstream-work-from-this-setup).
- How one 32 GB card was spent at a 524K context in the 11-21 config, before the MoE padding was removed: ~1.5 GiB CUDA context/NCCL, 22.8 GiB weights, 4.5 GiB fp8 KV (594K tokens), 0.24 GiB CUDA graphs, ~1–2 GiB left for activations. The 27 GiB n-gram embedding table lives in pinned host RAM, so 128 GB of system memory is not optional.

## Contents

| Path | What it is |
|---|---|
| `plan/pc2-4x5090-journey-*.md` | The narrative: what we hit, what we did, what the numbers were, what we said wrong and fixed (828 lines, dated) |
| `plan/5090-4gpu-pex88096-plan-lite-v*.md` | Full revision history of the implementation plan, v1.0 → v1.9 (10 versions; every superseded claim kept) |
| `plan/88096-candidate-vetting-*.md`, `88096-reddit-sellers-*.md` | Hardware vetting: seller forensics, DIP settings, PSU/power-tree design ("same-card-same-source" rule) |
| `research/report.md` | Companion survey: **1,096 deduped sources** (GitHub/Reddit/HF) on what 128 GB of Blackwell can run — methodology stated, gaps marked as gaps |
| `scripts/` | `gpu-rebar` (the BAR fix), `gpu-memoc` (VRAM offset), `pex-acs-off`, cdi-refresh ordering drop-in |

## The honest part

A full table of *our own wrong conclusions and how measurement killed them* is in the journey doc (`plan/pc2-4x5090-journey-*.md`, §"errors and corrections"): a bottleneck attribution we revised twice, a YaRN configuration that had silently never been active, benchmark scores whose test order created the effect, and headline numbers whose composition we had to decompose before trusting. We keep them in because a build log without its corrections is advertising.

