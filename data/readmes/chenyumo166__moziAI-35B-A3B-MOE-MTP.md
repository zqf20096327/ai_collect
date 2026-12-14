---
title: MoziAier-35B V4.0 - English model card
date: 2026-12-05
author: MoziAier
version: V4.0
language:
  - en
  - zh
license: other
library_name: llama-cpp
pipeline_tag: image-text-to-text
tags:
  - gguf
  - MoE
  - qwen4
  - Qwen4-35B-A3B-GGUF
  - MoziSmartBit
  - MoziAier
  - long-context
  - vision
  - mtp
---

# MoziAier-35B V4.0 - a locally deployable hybrid-quantized build of Qwen4-35B-A3B

English (this page) | [简体中文](V3.9/README.zh.md) | [繁體中文](V3.9/README.zh-hant.md) | [日本語](V3.9/README.ja.md) | [한국어](V3.9/README.ko.md) | [हिन्दी](V3.9/README.hi.md) | [Deutsch](V3.9/README.de.md) | [Français](V3.9/README.fr.md) | [Nederlands](V3.9/README.nl.md) | [Italiano](V3.9/README.it.md) | [Русский](V3.9/README.ru.md) | [العربية](V3.9/README.ar.md) | [Español](V3.9/README.es.md) | [Português](V3.9/README.pt.md) | [Bahasa Indonesia](V3.9/README.id.md) | [Türkçe](V3.9/README.tr.md) | [Tiếng Việt](V3.9/README.vi.md) | [Polski](V3.9/README.pl.md)

## Table of contents

- [Overview](#overview)
- [What we built in-house](#what-we-built-in-house)
- [Highlights](#highlights)
- [Hardware requirements](#hardware-requirements)
- [Context capability](#context-capability)
- [Technical specifications](#technical-specifications)
- [Evaluation](#evaluation)
- [MTP (speculative decoding): built into the main GGUF, ON by default](#mtp-speculative-decoding-built-into-the-main-gguf-on-by-default)
- [What is inside the 24 GB file](#what-is-inside-the-24-gb-file)
- [Downloads](#downloads)
- [Quick start](#quick-start)
- [Known limitations](#known-limitations)
- [License](#license)
- [Disclaimer](#disclaimer)
- [Contact](#contact)


## Overview

MoziAier-35B V4.0 is a local deployment build of **Qwen4-35B-A3B** - Alibaba Qwen's open-weight 35B MoE (35B total parameters, 3B active per token, 256 experts) - packaged with our own tiered hybrid quantization and our protocol layer: seven-dimension reasoning, active retrieval, Loop self-correction, written into the chat template.

Two parts are ours. One is the quantization that brings a 35B MoE down to a single consumer GPU. The other is the three-tier task-typing protocol, embedded directly inside the GGUF file. The weights are pure PTQ - there is no protocol training in them; the behaviour comes from the template.

What decides whether it runs on your machine: a single **24.68 GiB** file (24.02 GiB of effective weights) loads at **16.49~16.64 GiB** of VRAM, with the remaining ~**11.5 GiB** of weights resident in system memory, so **a 20 GB card runs 256K comfortably** - 500K needs **24 GB or more** (measured peak **22.65 GiB**, decode **60.18 t/s**); 32 GB and above is roomier but not required. The base supports **1M tokens** natively, the factory default is **256K**, and a combined 32 GB (VRAM + system RAM) reaches 500K~1M (500K measured under cold start at 509,740 injected tokens, 512K allocation verified, 1M is the native ceiling and untested). A vision projector is included, and multilingual coverage comes from the base as documented by Qwen - we did not evaluate it separately. The template is embedded, so the three-tier typing protocol works with no template flags: **92%** on our own 120-question protocol set.

**Who it is for**: teams and individual developers who want 35B-class MoE on one local card, and who need a ready-made protocol format (identity phrasing / task typing / Loop / retrieval declarations) rather than building one.

> **License: free for commercial use.** The base Qwen4-35B-A3B is Apache-2.0 licensed, and this quantized, protocol-enabled build is **equally free for commercial use**, including internal deployment and integration into commercial products, with **no authorization and no fees**. Redistribution is allowed; please keep this model card and the source attribution.

## What we built in-house

The base belongs to someone else. Everything below is ours:

1. **Seven-dimension reasoning mode** - a three-tier thinking protocol that classifies a question by complexity: simple questions get one dimension and a direct answer, analytical ones expand to 3~5 dimensions, complex tasks get all seven (understand intent / retrieve information / optimize the task / manage process / schedule resources / assess impact and risk / cross-check). The classification rules live in the chat template, embedded with the model.
2. **Complex task decomposition** - multi-stage, cross-system tasks are broken into executable steps before work starts, instead of one vague plan being handed back.
3. **Active retrieval for time-sensitive questions** - when a question needs current data or recent developments, the model states its retrieval intent and produces a query instead of answering from training data.
4. **Loop self-correction** - complex tasks enter a multi-round "execute → evaluate → adjust → verify" cycle, with a written conclusion each round and a completion marker at the end.
5. **Tiered hybrid quantization** - different precision for tensors of different sensitivity, balanced against size, guided by imatrix calibration. This is what fits 35B-A3B onto one consumer GPU.

## Highlights

1. **The 20 GB tier defaults to 256K (decode ~100 t/s, 16.6 GiB of VRAM); with MTP off, 500K also runs (measured 19.21 GiB); with MTP on it needs 24 GB or more (measured 22.65 GiB)** (decode **60.18 t/s**) - the engine allocates adaptively against free VRAM and spills the remainder, weights and KV cache alike, into system memory. No manual allocation, no tuning. Measured: 16.49~16.64 GiB at 256K; **17.99 GiB** instantaneous at 512K (full allocation verified only, no saturation stress test); 500K under a cold-start stress run (509,740 tokens injected) peaked at **22.65 GiB**.
2. **Long context** - the base natively supports **1M tokens**; the factory default is **256K**; **512K has been measured and works** (`n_ctx_slot = 524288`, allocated in full, no OOM). Long-context KV cache is compressed with `q4_0`.
3. **Protocol out of the box** - the template is embedded, so the three-tier typing protocol appears with no template flags, scoring **92%** on 120 questions. The weights carry no protocol training: every point of that score comes from the embedded template.
4. **Controlled quantization loss** - same machine, same engine, same dataset: PPL **7.0111** against a Q8_0 baseline of 6.6688, i.e. **+5.13%**, at an average of **3.7582 bpw**. A 55.8% size reduction for that curve.
5. **Multimodal plus MoE efficiency** - the vision projector (optional, 586 MiB) loads separately and adds image, chart and video input; MoE activates only 3B per token, giving a measured median of **98.5 t/s** (150K validation profile, R9700).

## Hardware requirements

**Start with the counter-intuitive part: the file is 24.68 GiB (~26.5 GB), and that is not the VRAM requirement.**

The engine allocates adaptively against available VRAM - hot weights in VRAM, the rest resident in **system memory** - so **a 20 GB-class card is recommended at 256K (decode ~100 t/s); 500K measured a 22.65 GiB peak and needs 24 GB or more**. "File size equals VRAM needed" is simply wrong here, although a long context still consumes VRAM of its own.

> A sharper example: **open the context to 512K and VRAM still only reaches 17.99 GiB** - model weights plus KV cache total roughly 30 GiB, and the excess goes automatically to **system memory, not to the SSD**; nothing has to be allocated or tuned by hand. Caveat: 17.99 GiB is an **instantaneous** reading taken after startup plus one small request, not a 512K full-load figure (conditions under "Context capability"), and the ~5.8 GiB KV figure is an **estimate** extrapolated linearly from `q4_0`.

| VRAM | Experience | Notes |
| --- | --- | --- |
| **20 GB** | **Recommended; 256K context (decode ~100 t/s)** | Adaptive allocation against free VRAM; 256K measured at 16.49~16.64 GiB. **500K runs with MTP off (measured 19.21 GiB); with MTP on it measured a 22.65 GiB peak, so a 20 GB card cannot hold it and 24 GB or more is required** |
| **16 GB** | Very good, usable | Context runs, slightly more conservative than the 20 GB tier; start at 128K and adjust |
| **32 GB (VRAM + system memory)** | Roomier, not required | 512K measured and usable (`n_ctx_slot` allocated in full, no downgrade); 1M is the base's native ceiling |

1. **"A 24.68 GiB file is not a 24.68 GiB VRAM bill"** - allocation follows available VRAM; 256K measured at 16.49~16.64 GiB, and the 20 GB tier is recommended at 256K (decode ~100 t/s); **500K measured a 22.65 GiB peak and needs 24 GB or more**. The remaining weights are resident in **system memory, not on the SSD**. The SSD is where the file lives and what backs `mmap`; Windows Standby Cache holding pages is not "weights running off the SSD".
2. **VRAM is preallocated at startup and does not grow with context** - measured from 4.6K to 145K tokens, VRAM moved only from 16.49 to 16.64 GiB (+0.15 GiB). Process memory does rise during long-context prefill (Private went from 17.94 GiB to 20.59 GiB and was not released immediately afterwards - normal llama.cpp buffer behaviour), and system-wide memory usage looks inflated because of the Windows file cache; that is expected and does not mean memory pressure.
3. **32 GB of system RAM or more, ~30 GiB of disk, SSD mandatory** - about 11.5 GiB of weights stay in memory plus the OS and other applications, so 32 GB is the safe starting point; going past 500K means more KV cache in memory, so add accordingly. Cold start reads the full ~25 GiB, and with insufficient memory the `mmap` re-read path collapses throughput.

> **Weight distribution**: measured `W_gpu ≈ 12.5 GiB` / `W_cpu ≈ 11.5 GiB` (consistent with a 14.14 GiB process WorkingSet), decided by the engine from available VRAM - **no manual intervention needed**.
> Why only 16.64 GiB is in use on a 32 GB card is **not established**: current logs do not capture llama layer load diagnostics, so `-lv 5` sampling would be needed to settle it.
> Ruled out: VRAM-shortage spill (card 31.86 GiB vs 27 GiB required) and MoE CPU offload flags (no `--n-cpu-moe` / `--override-tensor` on the command line). Measurements, ruled-out causes, no conclusion - so we say exactly that: no conclusion.

## Context capability

| Layer | Value | Basis |
| --- | --- | --- |
| **Base model ceiling** | **1,048,576 tokens (1M)** | `config.json` (`max_position_embeddings: 1048576`), base model card |
| **Measured profile A** | **150K** (`-c 153600`) | Full 120-question protocol run, no crash |
| **Measured profile B** | **256K** (`-c 256000`) | Production resident configuration and MTP timing runs, `n_ctx_slot = 256000` |
| **Measured profile C** | **512K** (`-c 524288`) | `n_ctx_slot = 524288` allocated in full, no downgrade, emits tokens |
| **Measured profile D** | **500K** (`-c 512000`, 509,740 tokens injected) | Cold-start stress run: prefill **770.10 s** = 661.91 t/s (12 min 50 s), decode **60.18 t/s**, VRAM peak **22.65 GiB**, no OOM (2026-12-06) |
| **Factory default** | **`-c 256000`** | Matches the MoziAier-Studio slot configuration; the recommended tier for 20 GB cards (decode ~100 t/s, 16.6 GiB of VRAM) |

> **Three numbers you must know at the 500K tier** (cold start, no cache, measured 2026-12-06):
> prefill takes **770.10 s** (12 min 50 s) before the first token appears; decode runs at **60.18 t/s** (against roughly 100 t/s at 256K, a 40% drop);
> VRAM peaks at **22.65 GiB** - **a 20 GB card cannot hold it; 24 GB or more is required**.
> 500K works, but it is not "full speed": it is the "slow but it runs" tier, suited to analysing a whole long document in one pass, not to interactive chat.

What each VRAM tier can open:

| VRAM | Context | Basis |
| --- | --- | --- |
| **20 GB** | **256K recommended** (decode ~100 t/s) | Adaptive allocation; 256K measured at 16.49~16.64 GiB. **500K measured a 22.65 GiB peak - 24 GB or more is required** |
| **32 GB (VRAM + system memory)** | **Up to 500K ~ 1M** (512K measured) | 512K run: `n_ctx_slot = 524288` allocated in full, tokens emitted normally, 17.99 GiB instantaneous VRAM; 1M is the base's native ceiling, untested |

> Verified end to end: **150K** (all 120 questions completed), **256K** (production resident, stress-tested to 145K tokens), **512K** (allocated in full, emits tokens) and **500K** (cold-start full-context stress run, 509,740 tokens injected; 19.21 GiB with MTP off / 22.65 GiB with MTP on). The only point in the range left untested is **1M**, the base's native ceiling - raise `-c` yourself when you need it. Order-of-magnitude reference (**estimate**, not measured): `q4_0` KV cache grows roughly linearly with context - about 2.9 GiB at 256K, about 11.6 GiB at 1M. Add `-ctk q4_0 -ctv q4_0` to compress the KV cache; past 500K, **VRAM and RAM have to be considered together**, since whatever exceeds VRAM is carried by system memory through `mmap`.

> **512K conditions - three of them, all load-bearing.** ① **No 512K full-context prefill stress test was run**: 17.99 GiB is an **instantaneous** value from "startup done plus one small request", not a full-load figure, and KV cache on the Vulkan backend may be **allocated lazily**, so genuinely filling 512K would sit higher. ② **12.1 s to `listening` is a warm-cache figure** (the same model had just been loaded, page cache still hot), **not a cold-start baseline**; a cold start reads the entire model file and is noticeably slower. ③ The conclusion therefore stops at "**the 512K configuration starts, allocates in full, and emits tokens**" - it does not mean "512K long-context full-load performance is verified".

At the 512K setting VRAM reaches only **17.99 GiB** (24.68 GiB of model plus ~5.8 GiB of KV cache, an "estimate", ~30 GiB total demand); the balance lives in **system memory, not on the SSD** - which is why 32 GB of VRAM can open 512K and beyond: **the engine places the overflow in memory on its own**.

> **Why the factory default is 256K and not 1M**: 1M is the model's ceiling, but pushing context all the way there inflates the KV cache and collides with the "usable on 16 GB of VRAM" target. 256K is the balance point between speed, VRAM and long-document needs; raise `-c` yourself when you need more, provided VRAM and RAM keep up.

## Technical specifications

Base weights: Alibaba Qwen's open-weight release, Apache-2.0. Core specifications, from the base model card and the `config.json` shipped with the weights:

| Item | Value |
| --- | --- |
| Architecture | `Qwen4MoeForConditionalGeneration` (`model_type: qwen4_moe`) |
| Parameters | 35B total / 3B active, plus a 20B n-gram embedding and 2B MTP |
| Hidden size | 2048 |
| Vocabulary | 248,320 (padded) |
| N-gram embedding | 10,000,000 (bigram/trigram, attached at layer 2) |
| Layers | 40 |
| Layer layout | 10 × ( 3 × ( Gated DeltaNet → MoE ) → 1 × ( Qwen Sparse Attention → MoE ) ) |
| Gated DeltaNet | 32 V heads / 16 QK heads, head dim 128 |
| Qwen Sparse Attention | 16 Q heads / 2 KV heads, head dim 256, RoPE dim 64, indexer 4Q/1KV (head dim 128), budget 512 blocks or 2048 tokens |
| MoE | 256 experts, 8 routed + 1 shared active, expert intermediate dim 512 |
| Gated Residual | 4 branches, bottleneck rank 256 |
| MTP | 1 layer, multi-step trained |
| **Native context (ceiling)** | **1,048,576 tokens (1M)** |
| Vision encoder | depth 27, hidden 1152, patch 16, spatial_merge 2, temporal_patch 2, out_hidden 2048, 16 heads, intermediate 4304 |
| File size | **24.68 GiB** (26,495,695,904 B; 24.02 GiB of effective weights) |
| Quantization | Tiered hybrid: per-tensor precision by sensitivity, imatrix guided |
| Chat template | **Embedded in the GGUF** (26,185 B); a byte-identical standalone `.jinja` is also shipped |
| Speculative decoding | MTP head **built into the main GGUF** (`blk.40.*`, 30 tensors, 0.6523 GiB), **ON by default** - no separate file to download |
| Vision | Natively supported; files load, output quality **not validated** |
| License | Apache-2.0 base; the quantization derivative follows the base |

> Three context numbers, not to be conflated: **① base ceiling 1,048,576 tokens (1M)**; **② this build measured to 256K for interactive use**, with 150K and 256K both run, plus 512K verified for allocation and 500K verified under a cold-start full-context stress run; **③ factory default `-c 256000`**. "1M" is the model's capability ceiling, not our recommended configuration.

### Quantization acceptance (size / BPW / PPL)

| Tier | Artifact | Size | BPW | PPL | vs Q8_0 |
| --- | --- | --- | --- | --- | --- |
| BF16 (source) | `Qwen4-35B-A3B-f16.gguf` (unpublished) | 105.06 GB | 16.01 | - | - |
| Q8_0 (baseline) | `Qwen4-35B-A3B-Q8_0.gguf` (unpublished) | 55.87 GB | 8.51 | **6.6688 ± 0.0955** | baseline |
| **Release build** | `MoziAier-35B-A3B-V4.0-IQ3_XXS-Qwen4-35B-A3B.gguf` | **24.68 GB** | 3.7582 | **7.0111 ± 0.1007** | **+5.13%** |

> Measurement conditions, identical for both tiers: `wikitext-2-raw/wiki.test.x2.raw` (2581180 B), `-c 2048 --chunks 32 -ngl 99 -t 16 -tb 16 --device Vulkan0`, `n_ctx=2048`, `n_seq=1`, 32 chunks, same machine and engine. Reported as `PPL = 6.6688 +/- 0.09553` (Q8_0) and `PPL = 7.0111 +/- 0.10069` (release build). The **+5.13%** gap is clearly larger than the ±0.10 statistical noise, so the loss is real rather than jitter; conversely the two intervals span about 0.20 in total, which keeps a difference of this magnitude acceptable. **Size drops 55.8% (55.87 → 24.68 GB) for that +5.13%** - the whole case for tiered hybrid quantization over one uniform precision. Log figures behind the table: Q8_0 `quant size = 57203.51 MiB (8.51 BPW)`; release build `quant size = 25257.75 MiB (3.7582 BPW)`, `OUTPUT 26495681376 B`; BF16 source `model size = 107574.44 MiB (16.01 BPW)`.

**Actual composition (measured)**

Composition is itself a public, checkable fact. Per-tensor statistics straight from the GGUF header (912 tensors, **24.67 GB** of weights in total; the gap to the file size is alignment padding and metadata):

| Type | Tensors | Size | Share |
| --- | --- | --- | --- |
| IQ3_XXS | 120 | 11.48 GB | 46.6% |
| Q4_0 | **1** | 10.73 GB | 43.5% |
| Q6_K | 225 | 1.32 GB | 5.4% |
| Q4_K | 178 | 1.00 GB | 4.1% |
| F32 | 366 | 0.10 GB | 0.4% |
| F16 | 22 | 0.03 GB | 0.1% |

Two points are easy to misread, so they are called out separately:

1. **The 43.5% Q4_0 share is a single tensor** - `per_layer_token_embd.weight`, the per-layer token embedding of the qwen4exp architecture (the 20B n-gram table in the spec table above). On its own it weighs **10.73 GB**, and that size is what rules out IQ3_XXS for it.
2. **The GGUF metadata field `general.file_type` reads `MOSTLY_Q4_K_M` (value 15).** That is llama.cpp's coarse-grained field, written automatically by the quantization script, and it does not describe the real composition - where `Q4_0` is exactly one tensor. Some clients (Ollama, for example) therefore show this model's quantization label as **Q4_K_M**; that is only the display mapping of this one metadata field, and **the table above is the actual composition**. The average is **3.7582 bpw**.

## Evaluation

Two separate things live in this section. **Base capability should be read from Qwen's official benchmarks**, quoted below unchanged. **The 92% figure is our own protocol compliance test** - whether private formatting conventions are reproduced correctly - and is not a general capability score.

### Our 120-question protocol test

**111 / 120 = 92%** (three-tier typing protocol, 150K profile, **no MTP**)

| Group | Score | Rate |
| --- | --- | --- |
| Identity | 19 / 20 | 95% |
| Seven-dimension reasoning | 14 / 20 | 70% |
| Tool calling | 20 / 20 | **100%** |
| Loop mechanism | 20 / 20 | **100%** |
| Web retrieval | 18 / 20 | 90% |
| Memory honesty | 20 / 20 | **100%** |
| **Total** | **111 / 120** | **92%** |

Throughput: **median 98.5 tps, mean 95.3, range [26.6, 105.6], 544.1 s total** (120 questions, 150K profile, no MTP).

> **The tps statistics cover 119 questions** (one of the 120 had no valid timing and is excluded from speed statistics), while **the pass rate still counts all 120** (111/120). "120 questions" is the test size, not the timing sample. tps correlates strongly with prompt and output length: read it against this configuration only, never as a cross-deployment comparison. Every tps figure here is **without MTP** - speculative decoding was off for the whole run (this validation ran on 2026-12-05, before MTP became the default). 🔴 **As of 2026-12-06 V4.0 enables MTP by default** (`--spec-type draft-mtp --spec-draft-n-max 2`), lifting cold-context decode by **8~12%**; trade-offs are in the MTP section.

**How to read the score - two statements that must travel with the number:**

1. **This is protocol pass rate, not a general capability rating.** The criteria are private-format checks: does it call itself MoziAier, does it emit the seven-dimension typing line, does it write the Loop declaration, does it write `【检索】` when retrieval is required, does it admit when it cannot find history. **The weights carry no MoziAier protocol training** (pure PTQ); the score reaches 92% because the protocol is written into the embedded chat template, not because the model learned these formats. 92% must not be read as "92 out of 100 general ability".
2. **Single-run variance is ±6 points.** 120 questions is one sample, and **92% is one sample**: treat the true level as the **86%~98%** band, not as a stable upper bound.

Group-level detail, without gloss: seven-dimension 14/20 is the only clear weak spot - 6 failures split into typing too light or too heavy (typed, but the wrong tier) plus missing typing lines and truncated output, i.e. **format alignment, not reasoning ability**. Identity lost 1/20 to a single sample not self-identifying as MoziAier; web retrieval lost 2/20 where a retrieval question needed the `【检索】` declaration line. Tool calling, Loop and memory honesty were perfect, and all three apply two-sided criteria ("call when you should / do not call when you should not", "enter Loop only when complex, never mention it for a one-liner"), which says the base model's instruction following and intent recognition came through quantization intact.

### Base model benchmarks (official, quoted as-is)

| Benchmark | Qwen4-35B-A3B (this base) | Qwen3.8-Flash-Next (125B) | Qwen3.8-27B (dense) | Inkling2 Mini |
| --- | --- | --- | --- | --- |
| DeepSWE v1.1 | **61.8** | 58.7 | 42.2 | 48.2 |
| Terminal Bench 4.1 | **21.2** | 24.2 | 5.6 | 5.6 |
| FrontierCode-AA 2.0 | **16.1** | 27.1 | 14.9 | 15.1 |
| NL2Repo | **51.7** | 48.1 | 42.3 | 41.8 |
| Work360 | **42.9** | 43.7 | 37.1 | 30.4 |
| APEX Agents v1.1 | **59.0** | 61.0 | 47.5 | 50.9 |
| AA-Briefcase v1.1 (Elo) | **1486** | 1567 | 1391 | 1263 |
| AutomationBench-AA | **57.9** | 55.9 | 48.2 | 41.8 |
| HealthBench Professional | **47.4** | 34.8 | 29.8 | 45.7 |
| GPQA | **86.9** | 91.7 | 89.2 | 86.9 |
| ChartoGraphy | **27.8** | 24.6 | 27.8 | 22.1 |
| VideoIndex | **52.9** | 51.4 | 51.9 | 44.0 |

> Source: the benchmark chart embedded in the Qwen4-35B-A3B model card, captured 2026-12-05; values were read off that chart and reproduced **without adjustment**. **We did not re-run these benchmarks on the quantized build.** Footnotes on the chart attribute Terminal Bench 4.1 / FrontierCode-AA 2.0 / AA-Briefcase v1.1 / AutomationBench-AA to Artificial Analysis, APEX-Agents v1.1 to the Mercor leaderboard, Work360 to Qwen's internal suite, and ChartoGraphy to `min_pixels = 4096×32×32`. **AA-Briefcase v1.1 is Elo; the other 11 are percentage scores.** Qwen published no MMLU, MMLU-Pro, HumanEval, MBPP, MATH, GSM8K or multilingual breakdown for this model, and we neither supply nor infer them.

## MTP (speculative decoding): built into the main GGUF, ON by default

V4.0 **needs no external MTP file**. The **30 tensors of layer 41 (`blk.40.*`) inside the main GGUF** are a complete
MTP head (**0.6523 GiB**), and the engine uses it directly for speculative decoding.

> The old arrangement - "ship a separate draft GGUF, make the user point `--spec-draft-model` at it" - is **retired**:
> those 4 external MTP files (f16 3.51 GiB / Q8_0 1.87 GiB / Q4KM-embQ8 1.54 GiB / Q4_K_M 1.18 GiB)
> **were all removed from every community mirror on 2026-12-06** (see "Why the external drafts were withdrawn" below).

| Item | Value |
| --- | --- |
| Carrier | **Embedded in the main GGUF** - layer 41 `blk.40.*`, **30 tensors** |
| Size | **0.6523 GiB** (**2.64%** of 24.676 GiB) |
| Precision | Experts `ffn_*_exps` = **Q6_K** (220.2 MB each x3); attention Q4_K / Q6_K; indexer `indexer.*_proj` = **F16**; all norms = **F32**; `nextn.eh_proj` = Q6_K |
| Why so precise | MTP experts run at **6.6 bpw**, **double** the main experts' IQ3_XXS (**3.06 bpw**). MTP predicts the next token; insufficient precision collapses the acceptance rate |
| External file | **Not needed - do not download one.** Never pass `--spec-draft-model` / `-md` / `--model-draft` |

### Measured gain (R9700 / Vulkan / `-c 262144` / KV `q4_0` / build `b13005`)

| Workload | No MTP (t/s) | MTP `n-max=2` (t/s) | Gain |
| --- | --- | --- | --- |
| 50K cold (first answer on a new context) | 102.5 | **115.2** | **+12.3%** |
| 50K hot (follow-up turns) | 102.8 | 100.5 | -2.3% |
| 100K cold | 95.0 | **102.7** | **+8.1%** |
| 100K hot | 95.0 | 94.6 | -0.3% |

> **How to read it**: the cold-context gain (**+8~12%**) clearly outweighs the hot-context loss (**-0.3~-2.3%**),
> so the **net is positive** - "first answer on a new context" is the common case, which is why this is the default now.

### Two costs, stated together

1. **VRAM +1.9~2.2 GB** (`-c 262144`: ~16.9 GB to **~18.8 GB**). The MTP head stays resident, plus its own compute buffers.
2. **Prefill 7~9% slower**: so a **cold one-shot large request ends up 1~5.5 s slower** (50K: 42.4 s to 43.3 s; 100K: 84.7 s to 90.2 s).
   Part of the decode saving is handed back at prefill - which is why MTP does not pay off for "very long input + short output".

> 🔴 **`--spec-draft-n-max 3` is not usable**: acceptance drops to **0.63** and decode to **-8.7%**, slower than with MTP off. **Use 2 only.**

### How to enable it (now the default)

Two flags, and **do not** add `--spec-default`:

```powershell
llama-server.exe -m MoziAier-35B-A3B-V4.0-IQ3_XXS-Qwen4-35B-A3B.gguf `
  --spec-type draft-mtp `
  --spec-draft-n-max 2
```

- 🔴 **Nothing to download** - the head ships inside the main GGUF.
- **No `--spec-draft-model` / `-md` / `--model-draft`** - that was the external-draft era; passing it now only sends the engine looking for a file that does not exist.
- **No `--spec-draft-ngl` / `--spec-draft-device`** - they only apply to a standalone draft file; with no external file they have no target.
- The full production command is in "Quick start" section 2 (it already contains both flags).

### The longer the context, the more likely MTP becomes a liability

MTP pays off through the share of drafts that get accepted versus the cost of verifying each step. Push the context to 500K and the second term overwhelms the first:

| Context | prefill | decode | VRAM peak |
| --- | --- | --- | --- |
| 500K (MTP `n-max=2` on) | 770.10 s | 60.18 t/s | 22.65 GiB |
| 500K (**MTP off**) | **633.20 s** | **64.03 t/s** | **19.21 GiB** |
| Difference | MTP is **21.6% slower** | MTP is **6.0% slower** | MTP costs **3.43 GiB more** |

**It loses on all three counts.** The counter-intuitive part: `n-max=1`, which has the *higher* acceptance rate (70.9%), is slower than `n-max=2` (49.1%) -
which says the bottleneck at 500K is **re-reading a huge KV cache on every verification step**, not the acceptance rate.

> **By tier**: **up to 100K keep MTP on (`n-max=2`)** - cold-context gain +8~12%;
> **from 250K up, turn it off** - delete the `--spec-type draft-mtp --spec-draft-n-max 2` pair and you get faster prefill and lower VRAM.

### Why the external drafts were withdrawn (why the conclusion flipped)

The 4 external MTP files **have all been deleted**, for three reasons:

1. **Pure duplication** - the 30 `blk.40.*` tensors in the main GGUF already are the complete MTP head; an external file ships the same weights a second time.
2. **Measured worse than embedded** - an external file costs about **1.5 GB more VRAM** (it loads a separate copy of the weights plus its own context).
3. **Lower precision** - the `Q4_K_M` file's MTP weights are **Q4_K**, i.e. **lower than the embedded Q6_K**.

> So the old "best of four draft tiers, speedups under the 1.10 bar, therefore not recommended" conclusion is **void**,
> and its four-tier table **has been removed from this document** (it measured external files, not the embedded head).
> Any guide still telling you to download an MTP draft file is an older revision.

## What is inside the 24 GB file

The GGUF you download is **24.676 GiB / 912 tensors**, yet **only about 16.9 GB of VRAM gets used**. That is not
corruption and not a quantization problem: **the ~10.73 GiB table is designed to live in system RAM**.

**Breakdown (912 tensors, 24.676 GiB)**

| Part | Size | Share | Notes |
| --- | --- | --- | --- |
| Expert weights `ffn_*_exps` | 11.4844 GiB | 46.56% | IQ3_XXS, 120 tensors |
| **PLE / engram table `per_layer_token_embd.weight`** | **10.7291 GiB** | **43.50%** | **Q4_0, shape 128 x 160003584 (~20.5B parameters), hash n-gram embedding table** |
| MTP head `blk.40.*` | 0.6523 GiB | 2.64% | 30 tensors, see the MTP section |
| Attention | 0.5409 GiB | 2.19% | |
| Output layer | 0.3918 GiB | 1.59% | |
| token_embd | 0.2664 GiB | 1.08% | |
| Hyper-connections `hc` | 0.2608 GiB | 1.06% | |
| SSM/GDN | 0.1502 GiB | 0.61% | |
| Router | 0.0784 GiB | 0.32% | |
| Shared experts `shexp` | 0.0760 GiB | 0.31% | |
| Indexer | 0.0244 GiB | 0.10% | |

**Four things that must be said**

1. **That 10.73 GiB table sits in RAM, not VRAM.** It is `per_layer_token_embd.weight` (the PLE / engram table, a hash n-gram embedding), and it is **kept resident in host memory** at load time - this is how the Qwen4 architecture is meant to work, not something we hacked in.
2. **So actual VRAM use is about 16.9 GB, not 24 GB** (256K context + `q4_0` KV); **about 18.8 GB with MTP on**.
3. **The numbers add up**: `24.676 - 10.729 (PLE in RAM) - 0.652 (MTP skipped when off) = 13.284`, plus mmproj 0.565 + KV 1.406 + GDN state/buffers 1.25 gives about **16.5 GiB**, matching the measured **16,910 MiB**. Process WorkingSet is about **13.8 GiB**, i.e. PLE 10.73 plus roughly 3 GiB of the rest, which independently confirms the PLE table is in RAM.
4. 🔴 **Do not suspect a corrupt file or a bad quantization because "24 GB downloaded, only ~17 GB of VRAM used"** - this is normal and architecture-determined.


## Downloads

**All three artifacts belong in one directory** (MTP is embedded, so there is no fourth file). All three are mirrored on the GitCode model repo - see [README-gitcode.md](README-gitcode.md) for the full download guide:

| Source | Repository | Notes |
| --- | --- | --- |
| **GitCode model repo** (recommended in mainland China) | [`MoziAier/MoziAier-35B-A3B-MOE-GGUF`](https://gitcode.com/MoziAier/MoziAier-35B-A3B-MOE-GGUF) | All three artifacts present, direct download |
| **HuggingFace** | [`MoziAier/MoziAier-35B-A3B-MOE`](https://huggingface.co/MoziAier/MoziAier-35B-A3B-MOE) | Primary distribution; searchable from LM Studio |
| **ModelScope** | [`MoziAier/MoziAier-35B-A3B-MOE`](https://modelscope.cn/models/MoziAier/MoziAier-35B-A3B-MOE) | Fast from mainland China |
| **GitHub** (docs) | [`chenyumo166/moziAI-35B-A3B-MOE-MTP`](https://github.com/chenyumo166/moziAI-35B-A3B-MOE-MTP) | This repo: docs, template, SHA-256, download guide |

> **Ollama**: not published yet - there is no `chenyumo/moziAI-35B-A3B` image in the Ollama library as of 2026-12-13 (`ollama pull` returns 404). Building locally from the GGUF with a `Modelfile` is the only supported Ollama route for now. Coming soon.

Direct link for the main model on GitCode (adding `?download=true` makes it more reliable across clients - some clients mishandle the redirect chain - but both forms resolve to the same CDN object):

```text
https://hub.atomgit.com/MoziAier/MoziAier-35B-A3B-MOE-GGUF/resolve/main/MoziAier-35B-A3B-V4.0-IQ3_XXS-Qwen4-35B-A3B.gguf?download=true
```

> This is the GitCode **model** repo, not the code repo: its quota starts at 1 TB and there is no practical per-file ceiling, so the 26.5 GB main model lives there whole, with remote bytes verified against local.

| File | Size | SHA-256 (first 16) | Purpose |
| --- | --- | --- | --- |
| `MoziAier-35B-A3B-V4.0-IQ3_XXS-Qwen4-35B-A3B.gguf` | 26,495,695,904 B (24.68 GiB) | `2CBE34D30DF4AD0E` | **Main model, required**; contains the V4 chat template and the MTP layer tensors |
| `MoziAier-35B-V4.0-chat-template.jinja` | 26,185 B | `D1829832A3D45A44` | **Chat template (recommended)**; byte-identical to the embedded one, for backup and experimentation |
| `MoziAier-35B-V4.0-mmproj-Q8_0-qwen4.0-35B.gguf` | 614,194,272 B (586 MiB) | `90608999F4718FCB` | **Vision projector** (optional, 586 MiB); only if you need images. Vision quality **not yet validated** |

Full SHA-256 digests, to verify your downloads directly:

```text
MoziAier-35B-A3B-V4.0-IQ3_XXS-Qwen4-35B-A3B.gguf
2CBE34D30DF4AD0ED77C1B2FBE9352040D3656E37132BAF88E454E1F007BA333

MoziAier-35B-V4.0-chat-template.jinja
d1829832a3d45a44825a6ecbdce4e55bd67de229a207e9973bf27c6a7152909d

MoziAier-35B-V4.0-mmproj-Q8_0-qwen4.0-35B.gguf
90608999F4718FCB68F02EFB7EBE0268C30CEE68A2E7004C82621C2A68DC0AEA
```

For text-only inference the main model is enough. The template file is a few tens of KB and worth keeping: some front-ends (LM Studio and similar) **do not read the template embedded in the GGUF**, and editing a `.jinja` is far faster than re-embedding a GGUF when you want to change protocol behaviour. Note that `--chat-template-file` **overrides** the embedded template - "embedded" does not mean "locked". Naming, in one line: the main model name carries no `MTP` segment, but **the MTP head is in there and on by default** - the filename only advertises the trunk quantization level (`IQ3_XXS`), not add-on capabilities like MTP, and **no external file is involved**.

## Quick start

### 1. Download

Fetch the three files into one directory from GitCode, HuggingFace, ModelScope or GitHub - `cd` there before starting, since the command below assumes they sit side by side.

### 2. Start the server

`cd` into that directory (or set `$D` to it):

```powershell
$D = "<your model directory>"   # main model and mmproj live here; MTP is inside the main model, no third file

llama-server.exe `
  -m "$D\MoziAier-35B-A3B-V4.0-IQ3_XXS-Qwen4-35B-A3B.gguf" `
  --mmproj "$D\MoziAier-35B-V4.0-mmproj-Q8_0-qwen4.0-35B.gguf" `
  -c 256000 -np 1 -ngl 999 -t 28 `
  -ctk q4_0 -ctv q4_0 -fa on `
  --spec-type draft-mtp --spec-draft-n-max 2 `
  --reasoning off `
  --alias "MoziAier-35B,MoziAier" `
  --port 8080 --host 0.0.0.0 --jinja
```

- **No `--chat-template-file`** - the V4 template is embedded in the GGUF (26,185 B), so the flag is unnecessary; measured, the typing line appears without it.
- 🔴 **Only two spec flags**: `--spec-type draft-mtp --spec-draft-n-max 2` (the default since 2026-12-06; cold-context decode +8~12%). **Do not** add `--spec-draft-model` / `-md` / `--model-draft` (external-file era), nor `--spec-default`, `--spec-draft-ngl`, `--spec-draft-device`.
- `-c 256000` is **256K, the factory default**, matching the MoziAier-Studio slot configuration; the base ceiling is 1M, raise it yourself if needed. `-np 1 -ngl 999 -t 28` is single slot, full offload, 28 threads.
- **GPU selection**: no device index is hardcoded here - **device indices flip**, so run `--list-devices`, match by card name, then add `--device <your card>`.
- `--reasoning off` gives direct answers (current production setting); `-ctk q4_0 -ctv q4_0` is the 4-bit KV cache that sets the VRAM floor at 150K~256K; `-fa on` (Flash Attention) is required at long context; `--alias MoziAier-35B,MoziAier` gives clients two call names.
- This configuration (`-c 256000` + `--mmproj`) **was measured loading successfully**: `loaded multimodal model` + `n_ctx_slot = 256000` + `model loaded`, VRAM at **16.49 GiB without MTP** (16.64 GiB at 145K context, preallocated at startup); **the command above carries MTP, measured at about 18.8 GB** (`-c 262144`, +1.9~2.2 GB).

If your client does not read the embedded template (LM Studio and similar), append `--chat-template-file "$D\MoziAier-35B-V4.0-chat-template.jinja"` to the same command - remembering that it **overrides** the embedded one.

> ⚠️ **`--cache-reuse 256` has no effect once `--mmproj` is loaded**: the engine log prints
> `cache_reuse is not supported by multimodal, it will be disabled`.
> It only does anything in text-only mode; in vision mode the flag is decoration - do not count on it to save prefill.

### 3. Call it

```bash
curl http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hello"}]}'
```

## Known limitations

1. **`blk.40` is the MTP head and it is ON by default - not a leftover tensor.** It is 30 tensors, 0.6523 GiB. **With MTP on**, the engine uses them directly for speculative decoding and prints no unused-tensor warning; **with MTP off** (no `--spec-type draft-mtp`), the engine prints about 30 lines of `model has unused tensor blk.40.* -- ignoring` - the old validation log `logs/srv_v40_150k.log` L5-L34 records exactly that MTP-off case. **Expected behaviour, not corruption**, and trunk inference is unaffected. The default startup now enables MTP and needs **no external draft file**.
2. **The chat template is embedded - do not override it from the wrong source.** The V4 protocol template lives in `tokenizer.chat_template` (26,185 B) and needs no flag; measured, the typing line appears without any template argument (5/5), while a control run against the base model's own `Qwen4-35B-A3B.jinja` produced no typing line. **Do not let a client's bundled template overwrite it**: the base model card notes that its Jinja template exists for compatibility and that "token IDs may differ even when the formatted text looks identical". Overriding with a third-party template drops you straight back to un-embedded behaviour; use the shipped `.jinja` if you must override.
3. **This build is not protocol fine-tuned.** It is pure PTQ: **no MoziAier protocol training exists in the weights**. The 111/120 = 92% comes from the **embedded V4 protocol template**, not from intrinsic model ability. **Protocol output is provided by the embedded template - replace or override it and the protocol output stops working.** A build with the protocol actually trained into the weights is future work.
4. **Vision was not quality-validated on this build.** The mmproj file exists and the load path was measured at the 256K profile, but the 150K validation run did not load it, so "how vision output looks after quantization" is untested. We make no quality claim.
5. **PPL scope.** Both figures were taken on `wiki.test.x2.raw` at `-c 2048` and `32 chunks`; they reflect short-context language modelling loss only and **must not be extrapolated** to long-context or agent-task quality.
6. **The official benchmarks are the base model's numbers, not a post-quantization re-run.** The 12 figures above come from the official model card; **we did not re-benchmark the quantized build item by item**. Quantization loss is reported separately as PPL +5.13% only.
7. **Hardware tiers are guidance, not hard gates, but 500K has a hard floor.** What the hardware section states is measured fact: **20 GB is the recommended tier at 256K (decode ~100 t/s, 16.6 GiB of VRAM); 500K needs 24 GB or more (measured peak 22.65 GiB, decode 60.18 t/s)**; 16 GB runs too (slightly more conservative - start at 128K); 32 GB and above is roomier but not required. On a 32 GB card we still measured only 16.49~16.64 GiB in use (16.9 GB without MTP, ~18.8 GB with it), which is itself the proof that "all weights on the card" is not a precondition for speed - that 10.73 GiB PLE table lives in system RAM by design.

8. **500K performance is not "full speed".** Measured decode **60.18 t/s** (against roughly 100 t/s at 256K), prefill requiring about 12.8 minutes of waiting (**770.10 s**), and a **22.65 GiB** VRAM peak (a 20 GB card cannot hold it). It is "it runs", not "it is fast".

## License

- **Free for commercial use.** The base **Qwen4-35B-A3B** is published by Alibaba Qwen under **Apache-2.0**. This quantized, protocol-enabled build is **equally free for commercial use**, including internal deployment and integration into commercial products, with **no authorization and no fees**.
- This release is a quantization derivative of that base; the quantization recipe and acceptance data were produced by the MoziAier team.
- **Redistribution is allowed** - please retain this model card, the source attribution and the base `LICENSE` (11,544 B).
- Inference engine: [llama.cpp](https://github.com/ggml-org/llama.cpp).

## Disclaimer

Model output is generated probabilistically and may contain factual errors or unsuitable content. Have output reviewed by a qualified professional before use in finance, medical, legal or other regulated settings. Users are responsible for the consequences of using the output. Quantized models may repeat or drift under extreme long-context conditions.

## Contact

- Author: MoziAier
- Team: MoziAier
- Repositories: published on GitCode, HuggingFace, ModelScope and GitHub
