<div align="center">

<p>
  <a href="./README.md"><b>English</b></a> &nbsp;|&nbsp;
  <a href="./README.zh-CN.md">简体中文</a> &nbsp;|&nbsp;
  <a href="./README.ja.md">日本語</a>
</p>

<img src="./docs/images/hero_banner.png" alt="HuaTeng v1.0.0 — Hy4.1-Flash on 4x RTX 2080 Ti 22GB" width="100%"/>

<br/><br/>

# HuaTeng (`v1.2.3`)

### **63.5B MoE + 118 GiB DDR4 Engram · 1M Context · Native Vision · Up to 504 tok/s — on 4× Modded RTX 2080 Ti 22GB**

*100% Clean-Room Native C++20 & CUDA SM75 Inference Engine for `Tencent-Hunyuan/Hy4.1-flash-INT4`. Zero Python. Zero PyTorch. Zero Register Spills.*

<p>
  <a href="https://github.com/ZackO2o/Hy4.1-Flash-4x2080Ti/releases/tag/v1.2.3"><img src="https://img.shields.io/badge/Release-v1.2.3-00e5ff?style=for-the-badge" alt="Release v1.2.3"/></a>
  <img src="https://img.shields.io/badge/CUDA-SM75_Turing-10d994?style=for-the-badge&logo=nvidia&logoColor=white" alt="CUDA SM75"/>
  <img src="https://img.shields.io/badge/Kernel_Audit-0_Spills_|_0_Warns-3898ff?style=for-the-badge" alt="0 Spills"/>
  <img src="https://img.shields.io/badge/Spec_Verify-TVD%3D0_Lossless-a878ff?style=for-the-badge" alt="TVD=0 Lossless"/>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MITNC--1.0-fbbc24?style=for-the-badge" alt="MITNC-1.0 License"/></a>
</p>

</div>

---

## Why This Exists

Everyone told you **2018 Turing GPUs are obsolete** for frontier MoE models with **1M context**, **multimodal vision**, and **agentic tool calling**.

**HuaTeng `v1.0.0` proves them wrong.** Built from the ground up in **100% original C++20 and hand-tuned CUDA SM75 PTX**, HuaTeng squeezes every last drop out of four 22GB-modded **RTX 2080 Ti** cards (`88 GiB VRAM` + `247 GiB ECC DDR4`) to serve the full **63.5B `Tencent-Hunyuan/Hy4.1-flash-INT4`** (including its **118.2 GiB 4-layer DDR4 Engram**, **27-layer AnyRes-ViT + 3D M-RoPE**, and **1,048,576-token context**) at datacenter-class throughput — with **zero accuracy degradation (`TVD = 0`)** and **14/14 production E2E pass**.

> **TL;DR Highlights (100% Live Measured on 4× RTX 2080 Ti 22GB):**
> - **Up to `315.6 tok/s` cold** (`504.5 tok/s` warm SpecMem) single-stream decode · **`151–180 tok/s`** cold code generation · **`91.1 tok/s`** Chinese prose / **`85.2 tok/s`** English prose
> - **Up to `4,988 tok/s`** long-context UVA prefill · **`3/3` exact 3-needle recall** at both **26K** (`98.0 tok/s` Hot-VRAM-INT8 decode) and **52K** (`475 ms` warm Tier-3 restore) · **`1,048,576` max context**
> - **`432 tok/s`** aggregate at **C=16** (`331 tok/s` at C=8) · **`401 ms` TTFT & `2,185 ms` wall** under Staggered C=4 (`7.7×` faster via dedicated `sched_thread_`)
> - **Native 27-Layer AnyRes-ViT + 3D M-RoPE**: **`0-pixel` bounding-box error** (`20.6 ms` cold / `0.15 ms` SHA-256 cache hit)
> - **Hot-Swappable Rank-2 Uncensor Toggle**: only **`3.94 MiB/GPU`**, enabled by default and toggleable per request via API
> - **Zero External Runtime Dependencies**: single native binary, **`0` warnings**, **`0` register-spill CUDA kernels**, **`220 ms`** startup CUDA Graph capture

---

## Live Performance & Quality Dashboard

<div align="center">
  <img src="./docs/images/benchmarks.png" alt="HuaTeng v1.0.0 Measured Performance & Quality Dashboard" width="100%"/>
</div>

### Single-Stream Decode Throughput (`TVD = 0` Lossless)

| Workload | Cold Speed | Warm SpecMem | Key Mechanism |
| :--- | :---: | :---: | :--- |
| **Pure `M=1` Baseline (No Spec)** | **`96.6 tok/s`** | — | `10.35 ms/tok` hand-tuned SM75 W4A16 GEMV + NVLink FP16 |
| **Chinese Prose (`T=0.0` / `T=0.7`)** | **`91.1` / `83.0 tok/s`** | — | DFly2.1 (`1.36 ms`) + Top-32 Cert-INT8 LM-Head Rescore (`12 µs`) |
| **English Prose (`T=0.0` / `T=0.7`)** | **`85.2` / `84.2 tok/s`** | — | Coupled Gumbel-Max lossless verification (`TVD = 0`) |
| **Code Generation (`Python` / `C++20`)** | **`151.5 – 180.2 tok/s`** | **`201 – 401.9 tok/s`** | DFly2.1 + LC-Head + SpecMem suffix tree |
| **Structured / Counting (`1..100`)** | **`288.1 – 315.6 tok/s`** | **`504.5 tok/s`** | Zero-overhead tree verify + lean CUDA Graphs |

### Prefill, Long-Context (1M) & Multi-User Scaling

| Benchmark | Measured Metric | Accuracy / Latency Detail |
| :--- | :---: | :--- |
| **4K Prompt Prefill** | **`4,427.5 tok/s`** | `917 ms` cold W4A8 chunked prefill |
| **12.5K UVA Prefill** | **`4,988 tok/s`** | Peak sustained W4A8 + NUMA UVA throughput |
| **26K 3-Needle Multi-Pos (`pt=26,081`)** | **`4,910 tok/s`** prefill · **`98.0 tok/s`** decode | **3 / 3 Exact** · `441 ms` warm Tier-3 DDR4 restore |
| **52K 3-Needle Cross-Ref (`pt=52,080`)** | **`~4,900 tok/s`** prefill | **3 / 3 Exact** · `475 ms` warm Tier-3 restore |
| **142.5K 3-Needle RULER (`pt=142,577`)** | **`4,983.9 tok/s`** prefill · **`87.6 tok/s`** decode | **3 / 3 Exact** · NVLink Pair-Leader DSA + Async Engram (`+23%` vs v1.0) |
| **1M 3-Needle RULER (`pt=996,158`)** | **`3,892.6 tok/s`** prefill (`297.6 s` wall) | **3 / 3 Exact** · Full 12-Probe + Exact 18-Iter Binary DSA + NVLink Twin Broadcast |
| **Staggered C=4 (1.5K prompt, 150ms)** | **`401 ms` TTFT** · **`2,185 ms` wall** | Dedicated `sched_thread_` (`7.7×` wall-time reduction) |
| **Concurrent C=8 Burst** | **`311 – 331 tok/s`** aggregate | `~39 – 41 tok/s` per active user |
| **Concurrent C=16 Burst** | **`348 – 432 tok/s`** aggregate | `~22 – 27 tok/s` per user · `M >= 16` 2× INT8 PCIe AR |

### Production End-to-End Verification (`14 / 14 PASS`)

| Suite | Scenarios Verified | Result |
| :--- | :--- | :---: |
| **Long-Context Retrieval** | 26K & 52K 3-Needle cross-reference (`SHARD_774`, `2400ms`, `INC-2026-99312`) | **PASS (3/3 Exact)** |
| **Agentic Tool Calling & No-Tools Guard** | Tool matrix **18 / 18** + No-Tools / `tools=[]` / SSE / `tool_choice=none` **6 / 6** logit-level guard | **PASS (0% Tag Leak)** |
| **Hallucination & Refusal Alignment** | Default & High **12 / 12 = 100%** across all 3 internal IDs (`default`, `+base`, `+uncensored`) | **PASS (100%)** |
| **Multimodal Vision** | 9 / 9 suite (color, shape, CN/EN OCR, count, layout, multi-image, stream, vision+tool+think, 0-px box) | **PASS (9 / 9)** |
| **Long Structured SVG** | `high pelican` 8192-token budget (`base` `12.5 KB` & `uncensored` `11.6 KB`) | **PASS (100% Valid XML)** |
| **Cluster Thermal & VRAM** | Post-stress free VRAM `322 / 426 / 426 / 426 MiB` · Temps `72/70/59/50 °C` · `watchdog_faults=0` | **PASS** |

---

## Reference Hardware Configuration

HuaTeng is explicitly co-designed for commodity dual-socket servers equipped with modded 22GB Turing GPUs:

| Component | Exact Reference Specification | Role in HuaTeng |
| :--- | :--- | :--- |
| **GPUs** | **4× NVIDIA GeForce RTX 2080 Ti 22GB** (`88 GiB VRAM`, `SM75`, `280W TDP`) | TP4 INT4/FP16 sharded weights, SWA-512 FP16 + Hot-VRAM-INT8 MLA KV, AnyRes-ViT |
| **GPU Interconnect** | **2× NVLink Bridges** (`GPU0⇄GPU1`, `GPU2⇄GPU3` @ **`51.56 GB/s`**) + **PCIe Gen3 ×16** | Exact FP16 NVLink intra-pair reduce + Group-128 INT8 2× Cross-PCIe AllReduce (`M >= 16`) |
| **CPUs** | **2× Intel Xeon Platinum 8222L @ 3.00 GHz** (`36C / 72T`, 2 NUMA Nodes) | NUMA-pinned host mailbox (`<2 µs`), Tier-2/3 KV management, AVX-512 Engram lookup |
| **System Memory** | **256 GB (`247 GiB` usable) ECC DDR4-2133** | Hosts **118.2 GiB** 4-layer Page-Cache Engram + **1M-token** Tier-2 UVA KV + Tier-3 Prefix Cache |
| **Storage** | **1 TB NVMe SSD** (Lexar) | Fast cold model load & mmap Page-Cache backing |
| **Software Stack** | **Ubuntu 26.04 LTS** (Kernel `7.0.0`) · **Driver `580.196.07`** · **CUDA `12.8.93`** · **GCC `15.2`** | Zero Python/PyTorch runtime — pure CMake + Ninja native C++20/CUDA build |

---

## System Architecture & Execution Logic

<div align="center">
  <img src="./docs/images/architecture.png" alt="HuaTeng v1.0.0 Hardware Topology and Execution Pipeline" width="100%"/>
</div>

### How Every Request Flows (6-Stage Execution Logic)

1. **Stage 1 — Multi-Protocol Ingress & AnyRes-ViT Vision Frontend**
   Accepts OpenAI (`/v1/chat/completions`, `/v1/responses`) and Anthropic (`/v1/messages`) SSE/JSON requests. Attached images are dynamically tiled and encoded through the native **27-layer AnyRes-ViT** (`20.6 ms` cold, `0.15 ms` on SHA-256 content-addressed cache hit) with **3D M-RoPE** positional encoding. Per-request adapter headers toggle the hot-swappable **Rank-2 Uncensor Delta (`3.94 MiB/GPU`)** in place with zero reload.

2. **Stage 2 — Dedicated Persistent Scheduler (`sched_thread_`)**
   Completely decoupled from HTTP worker threads so no request ever stalls waiting on another slot's tail. Features **instant per-request return** (cutting Staggered C=4 wall time from `16.9 s` to `2.18 s`), **dynamic prefill chunk slicing**, **short-request packed preemption**, and a **single-step TP4 interleave pacer (`dec_steps = 1`)** that prevents long prefills from freezing active decodes.

3. **Stage 3 — Hybrid W4A8 Prefill & 3-Tier 1M-Token KV Hierarchy**
   Prompts execute via native SM75 **W4A8 chunked prefill** (`4,428–4,988 tok/s`). KV states span three seamless tiers:
   - **Tier-1 VRAM**: Exact FP16 for all 30 SWA-512 sliding-window layers + compressed **Hot-VRAM-INT8** for the 12 DSA-MLA layers.
   - **Tier-2 NUMA Pinned UVA**: Zero-copy host memory pool scaling up to **1,048,576 tokens**, queried sparsely by the **12/12 DSA Indexer**.
   - **Tier-3 Host Prefix Cache + Eviction-Bloom**: Reuses session prefixes in `441–475 ms` while a **2-pass document-wide Salience Guard + Eviction-Bloom patch** guarantees rare needles survive KV eviction with **3/3 exact recall**.

4. **Stage 4 — Native SM75 TP4 Compute Core & Async DDR4 Engram**
   Runs all **42 layers** (`12 DSA-MLA + 30 SWA-512`, `128 routed / 16 active + 1 shared` MoE) across 4 GPUs using **zero-register-spill SM75 PTX kernels**. The **118.2 GiB 4-layer DDR4 Engram** overlaps its root precompute inside the DFly2.1 draft window (`~0 ms` stall). AllReduce exploits the asymmetric topology: **exact FP16 over NVLink (`51.56 GB/s`)** inside each pair, and **Split-2-Channel AllReduce** across PCIe (`<2 µs` FP16 Host-Mailbox for `M < 16`; **Group-128 INT8 2× compressed** for `M >= 16`).

5. **Stage 5 — DFly2.1 Lossless Speculative Tree & Lean CUDA Graphs**
   Combines **DFly2.1**, **LC-Head**, **ConfHead**, and **SpecMem** (with bypass threshold tuned so `2..5`-token hits merge as zero-cost tree siblings) into a multi-branch draft tree. Before target verification, a **single-CTA Top-32 Per-Row Cert-INT8 LM-Head Rescore kernel** (`~12 µs`, `63 regs`, `0 spills`) sharpens candidate logits. Target verification uses **Coupled Gumbel-Max (`TVD = 0`)** — mathematically guaranteeing an identical output distribution to greedy/sampled base decoding. All decode & verify shapes replay via lean CUDA Graphs pre-captured in **`220 ms`** at startup.

6. **Stage 6 — Zero-Leak DSML / Tool FSM & Deterministic Streaming**
   Streams SSE deltas through a hardened state machine that handles mixed-width DSML markers (`<｜DSML｜>`, `<dsml:`) with **0% tag leakage**, enforces **generated-only repetition penalty** and **phase-scoped 32-gram loop protection** (eliminating false positives on long structured SVG/code), and applies **proportional reasoning budget + 32-token sentence-boundary soft-close** so complex outputs always finish cleanly (`finish_reason: "stop"`).

> Deep-dive kernel and memory specifications: see [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md).

---

## Quick Start

### 1. Prerequisites & Model Downloads
- **Hardware**: 4× NVIDIA RTX 2080 Ti 22GB (or SM75+ GPUs with ≥ 88 GiB aggregate VRAM), ≥ 160 GiB RAM (256 GiB recommended for 118.2 GiB DDR4 Engram + 1M UVA KV)
- **Software**: Linux, CUDA Toolkit `>= 12.4` (verified on `12.8`), CMake `>= 3.24`, Ninja, GCC `>= 11`

| Model / Pack | Download Link | Size | Purpose |
| :--- | :--- | :---: | :--- |
| **Official Base (INT4, Required)** | [Hugging Face (`tencent/Hy4.1-flash-INT4`)](https://huggingface.co/tencent/Hy4.1-flash-INT4) · [ModelScope](https://modelscope.cn/models/Tencent-Hunyuan/Hy4.1-flash-INT4) | ~201 GB (132 shards) | Full 63.5B MoE + 63.5B Engram + AnyRes-ViT + DFly2.1 |
| **Official Base (BF16 Ref)** | [Hugging Face (`tencent/Hy4.1-flash`)](https://huggingface.co/tencent/Hy4.1-flash) · [ModelScope](https://modelscope.cn/models/Tencent-Hunyuan/Hy4.1-flash) | Full BF16 | Upstream full-precision reference |
| **Uncensored INT4 Drop-In / Source** | [Hugging Face (`0xMagnus/Hy4.1-flash-INT4-UNCENSORED`)](https://huggingface.co/0xMagnus/Hy4.1-flash-INT4-UNCENSORED) | Drop-in INT4 | Direct uncensored checkpoint or source for the `3.94 MiB` Rank-2 switch pack |
| **Abliterated BF16 Source** | [Hugging Face (`mazinb/Hy4.1-flash-Abliterated`)](https://huggingface.co/mazinb/Hy4.1-flash-Abliterated) | Full BF16 | Rank-2 orthonormal abliteration source |

```bash
# Option A: Hugging Face CLI
hf download tencent/Hy4.1-flash-INT4 --local-dir /data/models/Hy4.1-flash-INT4

# Option B: ModelScope (Fast China Mirror)
modelscope download --model Tencent-Hunyuan/Hy4.1-flash-INT4 --local_dir /data/models/Hy4.1-flash-INT4
```

### 2. Build (Zero Warnings · Zero Register Spills)
```bash
git clone https://github.com/ZackO2o/Hy4.1-Flash-4x2080Ti.git
cd Hy4.1-Flash-4x2080Ti

cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build -j$(nproc)
```

### 3. Host Hardware Tuning & Launch
```bash
# Optional: set GPU persistence, 280W PL, performance CPU governor & THP
sudo ./scripts/hw_tune.sh

# Launch OpenAI / Anthropic / Responses API server (1M context enabled)
./scripts/start_huateng.sh /data/models/Hy4.1-flash-INT4 8080 1048576

# Or with optional hot-swappable Rank-2 Uncensor delta (3.94 MiB/GPU):
HUATENG_UNCENSOR_PATH=/data/adapters/hy41_uncensor_r2_magnus.safetensors \
  ./scripts/start_huateng.sh /data/models/Hy4.1-flash-INT4 8080 1048576
```

### 4. Uncensor Pack Binary Format & Live Switching
HuaTeng loads a **`3.94 MiB/GPU`** `safetensors` Rank-2 projection pack (`--uncensor-pack`, auto-discovered from `/data/adapters/hy41_uncensor_r2_magnus.safetensors` or `hy41_uncensor_r2.safetensors` in `--serve` mode) plus an optional **`0.76 MiB`** draft-only DFly2.1 alignment adapter (`HUATENG_DFLY_UNC_PACK`):

| Pack File | Required Tensors (`safetensors`) | Dtype & Shape | Notes |
| :--- | :--- | :--- | :--- |
| **Main Rank-2 Switch (`3.94 MiB`)** | `u_attn`, `v_attn`, `u_ffn`, `v_ffn`, `scales` | `F32 [42, 2, 3072]` ×4 + `F32 [42, 3]` | `scales[l] = [attn, shared_ffn, routed_ffn]`; active `L05..L41` (`[1, 1, 0]`, 74 writers) fuses with 0 extra latency |
| **Optional DFly2.1 Draft Adapter (`0.76 MiB`)** | `dfly_unc_A`, `dfly_unc_B`, `dfly_unc_bias` (opt.) | `F16/BF16 [R, 3072]`, `[3072, R]`, `[3072]` (`1 ≤ R ≤ 64`) | Draft-only alignment (`0%` target impact, auto-linked to uncensor switch) |

- **Model ID aliases** (zero custom JSON required): `Hy4.1-flash-INT4` (server default), `Hy4.1-flash-INT4+uncensored` (force ON), `Hy4.1-flash-INT4+base` / `+stock` (force OFF).
- **Live global toggle**: `GET /v1/uncensor` · `POST /v1/uncensor` (`{"enabled": true|false}`).
- Full schema, projection math & Python builder script: see **[docs/UNCENSOR_FORMAT.md](./docs/UNCENSOR_FORMAT.md)**.

### 5. Verify Health & Query APIs
```bash
# 1. Health check (returns version "1.2.3", VRAM/cache telemetry & capabilities)
curl -s http://127.0.0.1:8080/health | jq .

# 2. OpenAI Chat Completions (streaming, thinking, tool calling, vision)
curl -s http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Hy4.1-flash-INT4",
    "messages": [{"role": "user", "content": "Write a lock-free C++20 SPSC ring buffer."}],
    "temperature": 0.7,
    "max_tokens": 2048
  }'

# 3. Per-request Uncensor toggle (uncensored=true by default; pass false for base alignment)
curl -s http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Hy4.1-flash-INT4",
    "uncensored": false,
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

Supported endpoints out of the box:
- `POST /v1/chat/completions` — OpenAI Chat Completions (SSE, Vision, Tools, JSON Schema FSM, Thinking)
- `POST /v1/responses` — OpenAI Responses API
- `POST /v1/messages` — Anthropic Messages API
- `POST /v1/adapters/lora/load` & `/v1/adapters/steering/load` — Hot-plug LoRA & Steering vectors
- `GET /health` & `GET /metrics` — Live telemetry, cache hit ratios, watchdog status

---

## License

This project is licensed under the **[MIT + NO CLAUDE License (MITNC-1.0)](./LICENSE)** (`SPDX-License-Identifier: LicenseRef-MITNC-1.0`).

Copyright (c) 2026 **ZackO2o**.

Permission is granted free of charge to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of this work — **except** for Excluded Parties (Anthropic, PBC, its Affiliates, and its crawlers/models/training pipelines) as expressly defined in Section 2 of [`LICENSE`](./LICENSE).
