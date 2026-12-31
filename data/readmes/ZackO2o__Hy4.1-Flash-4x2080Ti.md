<div align="center">

<p>
  <a href="./README.md"><b>English</b></a> &nbsp;|&nbsp;
  <a href="./README.zh-CN.md">简体中文</a> &nbsp;|&nbsp;
  <a href="./README.ja.md">日本語</a>
</p>

<img src="./docs/images/hero_banner.png" alt="HuaTeng v1.5.2 — Hy4.1-Flash on 4x RTX 2080 Ti 22GB" width="100%"/>

<br/><br/>

# HuaTeng (`v1.5.2`)

### **63.5B MoE + 118 GiB DDR4 Engram · 1M Context · 112.2 / 129.4 EN/ZH Prose · 169.3 Codegen · 305.0 Refactor · 469.8 C=16 Burst · 5,614 tok/s 81K Prefill · 103 ms Warm TTFT · 70.7 tok/s 32K Multimodal · 4K Pin-Sys Loop-Safe Agents — on 4× RTX 2080 Ti 22GB**

*100% Clean-Room Native C++20 & CUDA SM75 Inference Engine for `Tencent-Hunyuan/Hy4.1-flash-INT4`. Zero Python. Zero PyTorch. Zero Register Spills.*

<p>
  <a href="https://github.com/ZackO2o/Hy4.1-Flash-4x2080Ti/releases/tag/v1.5.2"><img src="https://img.shields.io/badge/Release-v1.5.2-00e5ff?style=for-the-badge" alt="Release v1.5.2"/></a>
  <img src="https://img.shields.io/badge/NVIDIA_CUDA-4x_RTX_2080_Ti_SM75-10d994?style=for-the-badge&logo=nvidia&logoColor=white" alt="CUDA SM75"/>
  <a href="#amd-radeon-rx-7900-xtx-rdna-3-gfx1100-edition"><img src="https://img.shields.io/badge/AMD_ROCm_7.1-2%2F3%2F4x_RX_7900_XTX_gfx1100-ff3b5c?style=for-the-badge&logo=amd&logoColor=white" alt="AMD ROCm RDNA 3"/></a>
  <img src="https://img.shields.io/badge/Kernel_Audit-0_Spills_|_0_Warns-3898ff?style=for-the-badge" alt="0 Spills"/>
  <img src="https://img.shields.io/badge/Spec_Verify-TVD%3D0_Lossless-a878ff?style=for-the-badge" alt="TVD=0 Lossless"/>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MITNC--1.0-fbbc24?style=for-the-badge" alt="MITNC-1.0 License"/></a>
</p>

</div>

---

## Why This Exists

Everyone told you **2018 Turing GPUs are obsolete** for frontier MoE models with **1M context**, **multimodal vision**, **long-horizon coding agents**, and **real-time multi-user serving**.

**HuaTeng `v1.5.2` proves them wrong.** Built from the ground up in **100% original C++20 and hand-tuned CUDA SM75 PTX**, HuaTeng squeezes every drop out of four 22GB-modded **RTX 2080 Ti** cards (`88 GiB VRAM` + `247 GiB ECC DDR4`) to serve the full **63.5B `Tencent-Hunyuan/Hy4.1-flash-INT4`** (including its **118.2 GiB 4-layer DDR4 Engram**, **27-layer AnyRes-ViT + 3D M-RoPE**, and **1,048,576-token context**) at datacenter-class speed — with **zero accuracy degradation (`TVD = 0`)**, **112.2 / 129.4 tok/s EN/ZH cold prose**, **169.3 tok/s codegen**, **305.0 tok/s code refactoring**, **469.8 tok/s C=16 burst**, **4K-pinned long-horizon coding agent resilience**, **cross-turn `A→B→A→B` loop breaking**, and **25s graceful `SIGTERM` connection draining**.

> **TL;DR Highlights (100% Live Measured on 4× RTX 2080 Ti 22GB — `v1.5.2`, Production Soak Verified):**
> - **110–129 tok/s Single-Stream Prose & Record Code/Burst (`TVD = 0` + Full 120K DFly2.1 + `M<=8` Fused MLA Step-3 + Async SpecMem Overlap)**: **`103.4–112.2 tok/s`** EN cold prose · **`110.2–129.4 tok/s`** ZH cold prose · **`90.9 tok/s`** EN creative (`T=0.7`) · **`169.3 tok/s`** C++20 codegen · **`305.0 tok/s`** cold code refactoring · **`304.6` cold / `430.2 tok/s` warm** JSON `1..100` · **`462.5–469.8 tok/s`** C=16 short burst (`258 ms` avg TTFT) · **`4,587 tok/s`** 16-user packed prefill (`5,792` tok, `16/16` exact zero-bleed via single-launch varlen KV-store & MLA attention)
> - **Long-Horizon 109K Coding Agent Resilience (`v1.5.2` Root-Fixed)**:
>   - **4K System + `# Tools` Pinning & Full 10,560-Slot Warm Hot-VRAM**: Scans up to `16,384` tokens for `<｜hy_end:opensource｜>` so 4K–12K agent prompts pin **`4,096` tokens** (fixing the `64`-token fallback that evicted `# Tools`), keeps full **`10,476` Hot-VRAM slots** on warm turns (`114–122 ms` TTFT, **`123.0 tok/s`** decode at **109K context**), and expands the contiguous local window to **`6,144` tokens** to eliminate multi-turn amnesia
>   - **Full-Vocab `prev8` Drift Suppression + Cross-Turn `A→B→A→B` Loop Breaker + 25s Graceful Drain**: Masks `DSM`/`' DSM'`, `' │'`, and all `27` punctuation-merged `<`-ending BPE tokens across an 8-token lookback; scrubs interrupted empty/dirty `< | 调用 | >`/`< | DSML |` assistant history; breaks repeating 1-cycle (`A,A,A`) and 2-cycle (`A,B,A,B`) tool loops cleanly with zero KV-prefix disruption; drains in-flight requests up to 25s on `SIGTERM`
> - **100K–1M Text & Multimodal Long-Context Breakthroughs**:
>   - **Text 32K / 82K / 131K**: **`4,788–5,614 tok/s`** cold prefill (`3/3` exact needles across all tiers), **`84.4 tok/s`** steady-state cold 81K decode, **`102.6–117.5 ms`** warm Turn-2 TTFT & **`159.0–170.4 tok/s`** warm decode (`2/2` exact), live `128K→256K→1M` UVA growth + automatic SSD-TRIM reclaim
>   - **Multimodal 32K–1M (`generate_multimodal`)**: 1-Pass TC DSA sparse prefill (`O(M)` vs `O(M^2)`) + **NVLink Pair-Leader DSA Twin Broadcast** + **double-buffered async CPU Engram** + **`10,560`-slot Hot-VRAM-INT8 + CUDA Graph** (exact 3D M-RoPE `rope_delta`, visual+system sink pinning up to 4K & salience gate) + queue/chunk disconnect cancellation & 5s SSE keepalive → **`2,951–2,984 tok/s`** 30K multimodal prefill, **`66.0–70.7 tok/s`** decode (**`7.1×` faster** than PCIe UVA), **`3/3` needles + exact RGB color**
> - **W83 Overthinking, SVG False-Kill & Hygiene**: Varying-payload structured template exemption (**`D_suffix` `2/2` valid closed XML**, `0` false kills), thinking multi-word phrase guard, OpenAI-standard **`finish_reason="length"`** + **`huateng_metrics.loop_broken=true`**, **`BUILD_RC=0`**, **`0` warnings**, **`0` register spills**, **`0` watchdog faults**

---

## Live Performance & Quality Dashboard

<div align="center">
  <img src="./docs/images/benchmarks.png" alt="HuaTeng v1.5.2 Measured Performance & Quality Dashboard" width="100%"/>
</div>

### `v1.3.2 → v1.5.2` Verified Progression (Same 4× RTX 2080 Ti 22GB Hardware, Live `huateng.service`)

| Benchmark (Live API Suite) | `v1.3.2` Baseline | `v1.5.2` Live Measured | Delta | Key `v1.5.2` Mechanism |
| :--- | :---: | :---: | :---: | :--- |
| **EN Prose (`T=0.0`, 256–512 tok)** | `90.5 tok/s` | **`104.4 – 112.2 tok/s`** | **`+24.0%`** | Full 120K DFly2.1 + `M<=8` Fused MLA Step-3 + Async SpecMem |
| **CN Prose (`T=0.0`, 256–512 tok)** | `85.8 tok/s` | **`110.2 – 129.4 tok/s`** | **`+50.8%`** | Full 120K CJK Vocab + `M<=8` Fused MLA + 2-Seg Async Engram |
| **EN Creative Prose (`T=0.7`)** | `83.4 tok/s` | **`90.9 tok/s`** (`89.0` wall) | **`+9.0%`** | Causal `M_stage1=1` Flat-Prose Bypass + Coupled Gumbel-Max (`TVD=0`) |
| **Code Generation (`T=0.0`, 512 tok)** | `110.8 tok/s` | **`169.3 tok/s`** (`166.0` wall) | **`+52.8%`** | Full 120K Vocab + `M<=8` Fused MLA + SpecMem v2 |
| **Code Refactoring (`T=0.0`, cold)** | `136.7 tok/s` | **`305.0 tok/s`** (`248.5` wall) | **`+123.1%`** | Full 120K DFly2.1 + `M<=8` Fused MLA Gate + SpecMem Tail-Chain |
| **Structured JSON `1..100` (`T=0.0`)** | `268.2 tok/s` | **`304.6` cold / `430.2` warm** | **`+60.4%`** | SpecMem v2 + Pre-Captured Lean & `top64` CUDA Graphs |
| **109K Coding Agent (5K Sys+Tools)** | `pin=64` / drift | **`pin=4,096` · `114ms` / `123 tok/s`** | **`64×` sys pin** | 16K EOS Scan + Full `10,476` Warm Slots + `6K` Local + `A→B` Breaker |
| **82K–100K Cold UVA Prefill** | `3,726.3 tok/s` | **`4,815 – 5,614 tok/s`** (`3/3`) | **`+50.7%`** | Posted-Write Cross-NUMA AR + 128K Startup UVA + Eviction-Bloom |
| **82K–100K Warm Turn-2 TTFT / Dec** | `173.8 ms / 78` | **`102.6 ms / 159.0–170.4 tok/s`** | **`-41% TTFT / 2.2×`** | L1-UVA (`2.9ms`) + Async SpecMem + Hot-VRAM-INT8 |
| **Multimodal 32K (Image + 29K tok)** | `9.9 tok/s` dec | **`2,984 pf / 68.4–70.7 dec`** (`3/3`) | **`7.1×` decode** | 1-Pass TC DSA + NVLink Twin + Async Engram + 10K Hot-VRAM-INT8 |
| **Packed C=16 Prefill (5.8K tok)** | Serial `4*B` | **`4,587 tok/s` (`16/16` exact)** | **`32×` fewer launches** | Single-Launch Varlen Packed KV-Store + MLA + `dual_gemm` |
| **Concurrent C=16 Short Burst** | `304.1 tok/s` | **`462.5 – 469.8 tok/s`** (`258ms`) | **`+54.5%`** | Burst-Settle All-in-VRAM + Single-Launch Varlen + 4-Head L1 MLA |
| **`D_suffix` SVG & `A→B` Tool Loop** | `0/2` / stuck | **`2/2` XML / Clean Summary Exit** | **Root-Fixed** | Varying-Payload Template Exemption + Cross-Turn Loop Breaker |

### Long-Context Latency Breakthroughs, Prefill & Multi-User Scaling

| Benchmark | Measured Metric | Speedup / Accuracy Detail |
| :--- | :---: | :--- |
| **130K Prompt BPE Tokenization** | **`62.1 ms`** (was `114.5 s`) | **`1,846×` faster** · `O(N)` Trie + Zero-Alloc BPE + 100% canonical punctuation |
| **100K–121K Prefix KV Restore** | **`2.86 – 2.97 ms`** (was `308.2 ms`) | **`107×` faster** · L1 Resident Lossless FP16 UVA (`18.2 MiB` 30-layer SWA ring) |
| **96K–121K Warm Agent Turn TTFT** | **`172 – 201 ms`** (was `70–250 s`) | **`350×+` faster** · L1-UVA + Incremental Salience + Hot-VRAM System/Tools Pin |
| **4K / 12.5K / 142.5K UVA Prefill** | **`4,428` / `4,988` / `4,984 tok/s`** | Native SM75 W4A8 chunked prefill + NVLink Pair-Leader DSA |
| **26K / 52K / 142K / 211K RULER** | **`3 / 3 Exact`** across all tiers | Incremental Salience Guard + Eviction-Bloom needle protection |
| **1M 3-Needle RULER (`pt=996,158`)** | **`3,892.6 tok/s`** prefill (`297.6 s`) | **`3 / 3 Exact`** · Full 12-Probe + 18-Iter Binary DSA + NVLink Twin Broadcast |
| **Staggered C=4 (1.5K prompt, 150ms)** | **`401 ms` TTFT** · **`2,185 ms` wall** | Dedicated `sched_thread_` (`7.7×` wall-time reduction) |
| **Concurrent C=8 Burst** | **`355.8 tok/s`** aggregate | `~44.5 tok/s` per active user |
| **Concurrent C=16 Burst** | **`432.0 tok/s`** aggregate | `~27.0 tok/s` per user · `M >= 16` Group-128 INT8 2× Cross-PCIe AR |

### Production & User-Perspective Verification (`v1.5.2` Live Audited)

| Suite | Scenarios Verified | Result |
| :--- | :--- | :---: |
| **Long-Context Retrieval (26K–1M)** | 26K, 52K, 121K, 142K, 211K, 256K (`245K`), and 1M (`996K`) 3-Needle RULER cross-reference | **PASS (3/3 Exact on All Tiers)** |
| **Anti-Overthinking & 16/16 Thinking Matrix** | 16/16 param aliases (`thinking_mode`, `ctk.thinking`, `/v1/responses` `reasoning.effort`); `pelican high` `8K/16K/32K` (`35.9–42.2s`, `rz<=2080`) & `cat+bike` (`40.4s`); `Collatz 996` exact `'49'`; per-request `reasoning_tokens` & `thinking_forced_closed` | **PASS (`14/14` Valid XML, `0` Loops)** |
| **Autonomous Coding & Tool Agents** | 5-turn bug-fix agent (`3.50 s`), parallel tools (`0.84 s`), adversarial `<\|调用\|>`/`<\|DSML\|` token-level block, schema-strict arg typing, `/v1/responses` tools | **PASS (`0%` Tag Leak)** |
| **Multimodal Vision & Computer-Use** | 9/9 visual QA + GUI click grounding `(751, 500)` (`0-px` error, `20.6 ms` cold / `0.15 ms` SHA-256 hit) + chart OCR | **PASS (`0-px` Error)** |
| **Codegen & Long Structured SVG** | `TTLLRUCache` passes `python3` directly; `Pelican SVG` `8K/16K/32K` & `off/low/medium/high/xhigh` `100%` closed `</svg>` (`0` content loop false positives) | **PASS (`100%` Valid)** |
| **Engineering & Runtime Hygiene** | `BUILD_RC=0`, `WARNINGS=0`, `SPILL_KERNELS=0`, `watchdog_faults=0`, single locked uncensored model (`POST /v1/uncensor -> 403`) | **PASS** |

---

## Reference Hardware Configuration (NVIDIA Flagship CUDA Track)

HuaTeng's flagship CUDA track is co-designed for commodity dual-socket servers equipped with modded 22GB Turing GPUs (for the dedicated **AMD ROCm 7.1 · 2/3/4× RX 7900 XTX** hardware & recipes, see the section directly below):

| Component | Exact Reference Specification | Role in HuaTeng |
| :--- | :--- | :--- |
| **GPUs** | **4× NVIDIA GeForce RTX 2080 Ti 22GB** (`88 GiB VRAM`, `SM75`, `280W TDP`) | TP4 INT4/FP16 sharded weights, SWA-512 FP16 + H2 Split-K Hot-VRAM-INT8 MLA KV, AnyRes-ViT |
| **GPU Interconnect** | **2× NVLink Bridges** (`GPU0⇄GPU1`, `GPU2⇄GPU3` @ **`51.56 GB/s`**) + **PCIe Gen3 ×16** | Exact FP16 NVLink intra-pair reduce + Group-128 INT8 2× Cross-PCIe AllReduce (`M >= 16`) |
| **CPUs** | **2× Intel Xeon Platinum 8222L @ 3.00 GHz** (`36C / 72T`, 2 NUMA Nodes) | NUMA-pinned host mailbox (`<2 µs`), L1/Tier-2/Tier-3 KV & Trie BPE, AVX-512 Engram |
| **System Memory** | **256 GB (`247 GiB` usable) ECC DDR4-2133** | Hosts **118.2 GiB** 4-layer Page-Cache Engram + **L1 FP16 UVA** + **1M** Tier-2 UVA KV + Tier-3 Prefix Cache |
| **Storage** | **1 TB NVMe SSD** (Lexar) | Fast cold model load & mmap Page-Cache backing |
| **Software Stack** | **Ubuntu 26.04 LTS** (Kernel `7.0.0`) · **Driver `580.196.07`** · **CUDA `12.8.93`** · **GCC `15.2`** | Zero Python/PyTorch runtime — pure CMake + Ninja native C++20/CUDA build |

---

## System Architecture & Execution Logic

<div align="center">
  <img src="./docs/images/architecture.png" alt="HuaTeng v1.5.2 Hardware Topology and Execution Pipeline" width="100%"/>
</div>

### How Every Request Flows (6-Stage `v1.5.2` Execution Logic)

1. **Stage 1 — Zero-Copy Ingress, `O(N)` Trie BPE & AnyRes-ViT Frontend**
   Parses OpenAI (`/v1/chat/completions`, `/v1/responses`) and Anthropic (`/v1/messages`) requests in a **single pass** via zero-allocation `TopLevelJsonIndex` (replacing ~25 full-body JSON scans). Text encodes through a flat **`O(N)` Trie + zero-alloc integer-pair BPE tokenizer** (`62.1 ms` on 130K tokens, **`1,846×` faster**, 100% bit-exact with canonical greedy punctuation such as `://`, `::`, `->`, `":"`, `="`). Images run through the native **27-layer AnyRes-ViT + 3D M-RoPE** (`20.6 ms` cold, `0.15 ms` SHA-256 hit, **`0-px`** GUI click error). The public API serves a single default uncensored model (`Hy4.1-flash-INT4`) with its **Rank-2 Uncensor Delta (`3.94 MiB/GPU`)** locked ON.

2. **Stage 2 — Dedicated Persistent Scheduler (`sched_thread_`)**
   Completely decoupled from HTTP worker threads so no request ever stalls behind another slot's tail. Delivers **instant per-request return** (cutting Staggered C=4 wall time from `16.9 s` to `2.18 s`), **dynamic prefill chunk slicing**, **short-request packed preemption**, a **single-step TP4 interleave pacer (`dec_steps = 1`)**, and an independent **GPU stall watchdog** (`0` faults).

3. **Stage 3 — Hybrid W4A8 Prefill & 4-Tier 1M-Token KV Hierarchy**
   Prompts execute via native SM75 **W4A8 chunked prefill** (`4,428–4,988 tok/s`). KV states span four seamless tiers:
   - **L1 Resident Lossless FP16 UVA (`18.2 MiB`)**: Pinned 30-layer SWA ring snapshot delivering **`2.86 ms` (`107×` faster)** warm-turn restore with zero multi-turn INT8 requantization drift — bringing **96K–121K Warm Agent TTFT** to **`172–201 ms`**.
   - **Tier-1 VRAM**: Exact FP16 for all 30 SWA-512 layers + compressed **Hot-VRAM-INT8** (`10,560` slots) for the 12 DSA-MLA layers, with **Hot-VRAM System + `# Tools` Prefix Pinning (up to `4,096` tokens)** and up to **`6,144` contiguous recent tokens** so 100K+ coding agents keep both tool schemas and recent turns resident.
   - **Tier-2 NUMA Pinned UVA**: Zero-copy host pool scaling to **1,048,576 tokens**, queried sparsely by the **12/12 DSA Indexer** (exact 12-probe + 18-iter binary threshold + NVLink twin broadcast).
   - **Tier-3 Incremental Host Prefix Cache + Salience Bloom**: Incremental CPU salience and incremental UVA save eliminate redundant full-prefix re-scans while protecting rare needles (**`3/3` exact** from 26K to 1M).

4. **Stage 4 — Native SM75 TP4 Compute Core & H2 Split-K FlashMLA**
   Runs all **42 layers** (`12 DSA-MLA + 30 SWA-512`, `128 routed / 16 active + 1 shared` MoE) across 4 GPUs using **zero-register-spill SM75 PTX kernels**. Long-context attention uses a **1-Warp-Per-Row H2-Shared Split-K (`S=4`) Hot-VRAM FlashMLA kernel** (`105` regs, `0` spills, automatic zero-overhead short-context bypass) that slashes 121K Hot-VRAM `draft` by **`-49.5%`** (`5.48 ms → 2.77 ms`) and `verify` by **`-21%`** (`29.19 ms → 23.05 ms`). The **118.2 GiB 4-layer DDR4 Engram** overlaps root precompute inside the draft window (`~0 ms` stall). AllReduce uses **exact FP16 over NVLink (`51.56 GB/s`)** intra-pair and **Split-2-Channel AllReduce** across PCIe (`<2 µs` FP16 Host-Mailbox for `M < 16`; **Group-128 INT8 2× compressed** for `M >= 16`).

5. **Stage 5 — DFly2.1 Lossless Speculative Tree & Pre-Captured CUDA Graphs**
   Combines **DFly2.1**, **LC-Head**, **ConfHead**, and **SpecMem** into a multi-branch draft tree, with a **Flat High-Entropy `M=1` Marginal Bypass** that skips wasted speculative steps on flat-entropy prose. A **single-CTA Top-32 Per-Row Cert-INT8 LM-Head Rescore kernel** (`~12 µs`, `63` regs, `0` spills) sharpens candidates prior to **Coupled Gumbel-Max (`TVD = 0`)** verification. Decode, verify, and `top64` shapes replay via lean CUDA Graphs pre-captured at startup.

6. **Stage 6 — Anti-Overthinking Guard, 4-Path Tool Drift Rescue & Zero-Leak FSM**
   Protects UX end-to-end:
   - **L1 Stack-Hashed 3/4-Gram Template-Stem CoT Guard** (`5 KB` L1 table, `~0.8 µs`, immune to multi-token spec jumps) catches repetitive thinking loops (`4-gram >= 10×` / `3-gram >= 16×`) and smoothly closes `</think>` to emit the complete final answer (`Collatz 996`: `23.31 s → 5.04 s`).
   - **4-Tier `reasoning_effort` Budgets**: `none/off` (`0`), `low` (`512`), `medium` (`1280`), `high` (auto `<= 2048`), `xhigh` (`8192`) with `32`-token sentence-boundary soft-close.
   - **Schema-Aware Strict Tool Arg Typing & 4-Path Drift Rescue**: Recovers drifted `<|调用|>`, mixed-width `<｜DSML｜>`, and `<tool_call>` emissions while preserving Windows backslashes, enforcing exact JSON schema types (`int`/`float`/`bool`/`object`/`array`), and cleaning `</think>` boundaries with **`0%` tag leakage**.

> Deep-dive kernel and memory specifications: see [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md).

---

## AMD Radeon RX 7900 XTX (RDNA 3 `gfx1100`) Edition

> **Unified Dual-Platform Engine · Zero CUDA Regression**: HuaTeng compiles natively on **AMD ROCm 7.1 (`-DHUATENG_USE_HIP=ON -DAMDGPU_TARGETS=gfx1100`)** with **RDNA 3 Hardware WMMA + 0-LDS DPP**, **Universal 2 / 3 / 4-GPU Tensor Parallelism**, a **100% Lossless 41-Layer Global Expert-Level LRU Hot VRAM Cache**, **Strict-Ordered Sequential `uint4` Posted-Write P2P Prefill AllReduce (`20.2 GB/s/GPU`, 0 DDR4)**, and **350W + `COMPUTE` Profile Tuning** — sharing one clean C++20 codebase with zero regression on NVIDIA `4× RTX 2080 Ti`.

<div align="center">
  <img src="./docs/images/amd_vs_nvidia_benchmarks.png" alt="HuaTeng Dual-Platform: AMD RX 7900 XTX vs NVIDIA RTX 2080 Ti Measured Benchmarks" width="100%"/>
</div>

### Side-by-Side Live Comparison: NVIDIA `4× RTX 2080 Ti` vs AMD `2× / 3× / 4× RX 7900 XTX`

| Benchmark Workload | NVIDIA `4× RTX 2080 Ti 22GB` (CUDA SM75 · 41/41 VRAM · NVLink2) | AMD `3× RX 7900 XTX 24GB` (ROCm 7.1 · **410/512 Expert-LRU** · PCIe 4.0) | AMD `2× RX 7900 XTX 24GB` (ROCm 7.1 · **249/512 Expert-LRU** · PCIe 4.0) | AMD `4× RX 7900 XTX 24GB` (ROCm 7.1 · **512/512 VRAM** · *Projected*) |
| :--- | :---: | :---: | :---: | :---: |
| **Total VRAM / MoE Split** | `88 GiB` · `41/41` VRAM (`0` spill) | `72 GiB` · **`410/512/L` VRAM (80.1%) + LRU** | `48 GiB` · **`249/512/L` VRAM (48.6%) + LRU** | `96 GiB` · **`512/512/L` VRAM (`0` spill)** |
| **Baseline Decode (`M=1`, EN / ZH)** | `~65–72 tok/s` (no-spec) | **`49.3 / 52.1 tok/s`** | **`25.9 / 27.0 tok/s`** | *~80–95 tok/s* |
| **Speculative Prose (`ZH / EN`, `TVD=0`)** | **`129.4 / 112.2 tok/s`** | **`59.7 tok/s`** (ZH) / **`49.1 tok/s`** (EN) | **`33.9 tok/s`** (ZH) / **`28.5 tok/s`** (EN) | *~115 – 150+ tok/s* |
| **Speculative Code Generation** | **`169.3 tok/s`** | **`68.4 tok/s`** | **`31.9 tok/s`** | *~150 – 190+ tok/s* |
| **Speculative Code Refactor / Edit** | **`305.0 tok/s`** | **`163.8 tok/s`** (`6.07 tok/step`) | **`73.2 tok/s`** (`4.94 tok/step`) | *~280 – 340+ tok/s* |
| **Continuous Batching `C=4` / `C=8`** | `~220+` / **`355.8 agg tok/s`** | **`121.9`** / **`191.1 agg tok/s`** | **`47.3`** / **`59.6 agg tok/s`** | *~240+ / ~350–420+ tok/s* |
| **Vision AnyRes-ViT `256×256`** | `20.6 ms` ViT · `70.7` (32K MM) | **`40.99 ms`** ViT · **`55.0 tok/s`** | **`40.40 ms`** ViT · **`28.5 tok/s`** | *~38 ms ViT · ~85+ tok/s* |
| **Cold Prefill `N=2048` / `N=4096`** | **`4,428 tok/s`** (`5,614` @ 81K) | **`2,204.7`** / **`2,468.9 tok/s`** (`3.1×`!) | **`761.1`** / **`902.4 tok/s`** | *~4,000 – 4,800+ tok/s* |
| **Warm SWA-Bridge `N=2048` / `N=4096`** | `103 ms` @ 82K L1-UVA | **`12,490.6`** / **`22,786.1 tok/s`** | **`4,066.8`** / **`8,023.8 tok/s`** | *~28,000+ tok/s* |
| **Live HTTP Production Audit** | **100% PASS** (`v1.5.2`) | **12 / 12 PASS** (`18.6K` Needle **`2,052 tok/s`**) | **100% Bit-Exact `45813`/`54403`** | Plug & Play (`--tp 4`) |

### AMD RDNA 3 Reference Hardware BOM & PCIe 4.0 Topology

<div align="center">
  <img src="./docs/images/amd_rdna3_architecture.png" alt="HuaTeng AMD RDNA 3 Hardware Topology and 2/3/4-GPU Recipes" width="100%"/>
</div>

| Component | AMD RDNA 3 Testbed Specification (Distinct from 2080 Ti Server) | Engineering Role |
| :--- | :--- | :--- |
| **GPUs** | **3× AMD Radeon RX 7900 XTX 24GB** (`72 GiB VRAM`, `gfx1100`, `960 GB/s` GDDR6; Slot 4 ready for `4×` / `96 GiB`) | Native Wave32 + Hardware WMMA + 0-LDS DPP, 41-Layer Global Expert-LRU VRAM Cache (`0` spills, `0` Wave64) |
| **PCIe Interconnect** | **3× Independent EPYC PCIe 4.0 x16 Root Complexes** (`16 GT/s`, **32 GiB Resizable BAR**, **All 3× `350.0W`** + `COMPUTE` + RunPM=`on`) | Prefill: Strict-Ordered Sequential `uint4` Posted-Write P2P G128-INT8 AR (`20.2 GB/s/GPU`, `0` DDR4!) · Decode: 1-Barrier Host Spin-AR (`1.92 ms/step`) |
| **CPU & RAM** | **1× AMD EPYC 7K62** (`48C / 96T`, Single NUMA 0, `AVX2+FMA`) · **256 GB (`247 GiB`) 8-Ch ECC DDR4-2133** | `118.2 GiB` DDR4 Engram (**100.0% resident**) + Mapped Pinned DDR4 Expert-LRU overflow (`4.74 GiB/GPU` on TP=3) + 1M UVA KV |
| **Uncensor Overlay** | **[`philbert440/Hy4.1-flash-Unchained-v5`](https://huggingface.co/philbert440/Hy4.1-flash-Unchained-v5)** (`792 MiB`, 16 exact BF16 writers `L10..L41`) | Folded into dense FP16 weights at load time (`0` extra VRAM, `0 ms` runtime overhead) |
| **Software Stack** | **Ubuntu 24.04 LTS** · **ROCm `7.1.0`** (`hipcc`) · **CMake + Ninja** | Turnkey [`scripts/hw_tune_amd.sh`](./scripts/hw_tune_amd.sh) + [`scripts/start_huateng_amd.sh`](./scripts/start_huateng_amd.sh) |

```bash
# Build native ROCm 7.1 binary for AMD RDNA 3 (gfx1100)
cmake -S . -B build_hip -G Ninja -DCMAKE_BUILD_TYPE=Release -DHUATENG_USE_HIP=ON -DAMDGPU_TARGETS=gfx1100
cmake --build build_hip -j$(nproc)

# Unlock 350W + COMPUTE profile + DPM=high & launch Recipe A (2-GPU), B (3-GPU), C (4-GPU), or auto:
sudo ./scripts/hw_tune_amd.sh
./scripts/start_huateng_amd.sh 3 /models/Hy4.1-flash-INT4 8080   # Recipe B: 3x RX 7900 XTX (410/512 Expert-LRU)
./scripts/start_huateng_amd.sh 2 /models/Hy4.1-flash-INT4 8080   # Recipe A: 2x RX 7900 XTX (249/512 Expert-LRU)
./scripts/start_huateng_amd.sh 4 /models/Hy4.1-flash-INT4 8080   # Recipe C: 4x RX 7900 XTX (512/512 100% VRAM)
```

> Full AMD engineering report, Zen 2 PCIe microbenchmarks, and recipe deep-dive: see **[docs/AMD_RDNA3_GUIDE.md](./docs/AMD_RDNA3_GUIDE.md)**.

---

## Quick Start

### 1. Prerequisites & Model Downloads
- **Hardware**: 4× NVIDIA RTX 2080 Ti 22GB (or SM75+ GPUs with ≥ 88 GiB aggregate VRAM), ≥ 160 GiB RAM (256 GiB recommended for 118.2 GiB DDR4 Engram + 1M UVA KV)
- **Software**: Linux, CUDA Toolkit `>= 12.4` (verified on `12.8`), CMake `>= 3.24`, Ninja, GCC `>= 11`

| Model / Pack | Download Link | Size | Purpose |
| :--- | :--- | :---: | :--- |
| **Official Base (INT4, Required)** | [Hugging Face (`tencent/Hy4.1-flash-INT4`)](https://huggingface.co/tencent/Hy4.1-flash-INT4) · [ModelScope](https://modelscope.cn/models/Tencent-Hunyuan/Hy4.1-flash-INT4) | ~201 GB (132 shards) | Full 63.5B MoE + 63.5B Engram + AnyRes-ViT + DFly2.1 |
| **Official Base (BF16 Ref)** | [Hugging Face (`tencent/Hy4.1-flash`)](https://huggingface.co/tencent/Hy4.1-flash) · [ModelScope](https://modelscope.cn/models/Tencent-Hunyuan/Hy4.1-flash) | Full BF16 | Upstream full-precision reference |
| **Uncensored INT4 Drop-In / Source** | [Hugging Face (`0xMagnus/Hy4.1-flash-INT4-UNCENSORED`)](https://huggingface.co/0xMagnus/Hy4.1-flash-INT4-UNCENSORED) | Drop-in INT4 | Direct uncensored checkpoint or source for the `3.94 MiB` Rank-2 pack |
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

# Launch OpenAI / Anthropic / Responses API server (1M context, default uncensored ON)
HUATENG_UNCENSOR_PATH=/data/adapters/hy41_uncensor_r2_magnus.safetensors \
  ./scripts/start_huateng.sh /data/models/Hy4.1-flash-INT4 8080 1048576
```

### 4. Default Uncensored Single-Model Policy & Rank-2 Pack Format
In production (`--serve`), HuaTeng exposes **one single default uncensored model (`Hy4.1-flash-INT4`)**:
- Loads the compact **`3.94 MiB/GPU`** `safetensors` Rank-2 projection pack (`--uncensor-pack`, auto-discovered from `/data/adapters/hy41_uncensor_r2_magnus.safetensors` or `hy41_uncensor_r2.safetensors`) plus an optional **`0.76 MiB`** draft-only DFly2.1 alignment adapter (`HUATENG_DFLY_UNC_PACK`), fused into NVLink AllReduce + FFN epilogue kernels with **0 extra latency**.
- `GET /v1/models` advertises ONLY `Hy4.1-flash-INT4`; `GET /v1/uncensor` reports `{"loaded":true,"enabled":true,"locked":true,...}`; `POST /v1/uncensor` is locked (`403 Forbidden`), and per-request `+base` / `uncensored=false` switching is disabled. Operators who need stock base alignment can launch explicitly with `--uncensor-off`.

| Pack File | Required Tensors (`safetensors`) | Dtype & Shape | Notes |
| :--- | :--- | :--- | :--- |
| **Main Rank-2 Pack (`3.94 MiB`)** | `u_attn`, `v_attn`, `u_ffn`, `v_ffn`, `scales` | `F32 [42, 2, 3072]` ×4 + `F32 [42, 3]` | `scales[l] = [attn, shared_ffn, routed_ffn]`; active `L05..L41` (`[1, 1, 0]`, 74 writers), pre-folded with 0 extra latency |
| **Optional DFly2.1 Draft Adapter (`0.76 MiB`)** | `dfly_unc_A`, `dfly_unc_B`, `dfly_unc_bias` (opt.) | `F16/BF16 [R, 3072]`, `[3072, R]`, `[3072]` (`1 ≤ R ≤ 64`) | Draft-only alignment (`0%` target impact, `TVD = 0`) |

- Full schema, projection math & Python builder script: see **[docs/UNCENSOR_FORMAT.md](./docs/UNCENSOR_FORMAT.md)**.

### 5. Verify Health & Query APIs
```bash
# 1. Health check (returns version "1.5.2", cache/watchdog telemetry & capabilities)
curl -s http://127.0.0.1:8080/health | jq .

# 2. List exposed model (single default uncensored model: Hy4.1-flash-INT4)
curl -s http://127.0.0.1:8080/v1/models | jq .

# 3. OpenAI Chat Completions (streaming, thinking tiers, tool calling, vision)
curl -s http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Hy4.1-flash-INT4",
    "reasoning_effort": "medium",
    "messages": [{"role": "user", "content": "Write a lock-free C++20 SPSC ring buffer."}],
    "temperature": 0.7,
    "max_tokens": 2048
  }'
```

Supported endpoints out of the box:
- `POST /v1/chat/completions` — OpenAI Chat Completions (SSE, Vision, Tools, JSON Schema FSM, 4-Tier Thinking)
- `POST /v1/responses` — OpenAI Responses API
- `POST /v1/messages` — Anthropic Messages API
- `GET /v1/models` & `GET /v1/uncensor` — Single default uncensored model & locked pack telemetry (`POST /v1/uncensor` returns `403`)
- `POST /v1/adapters/lora/load` & `/v1/adapters/steering/load` — Hot-plug LoRA & Steering vectors
- `GET /health` & `GET /metrics` — Live telemetry, cache hit ratios, loop-guard & watchdog counters

---

## License

This project is licensed under the **[MIT + NO CLAUDE License (MITNC-1.0)](./LICENSE)** (`SPDX-License-Identifier: LicenseRef-MITNC-1.0`).

Copyright (c) 2026 **ZackO2o**.

Permission is granted free of charge to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of this work — **except** for Excluded Parties (Anthropic, PBC, its Affiliates, and its crawlers/models/training pipelines) as expressly defined in Section 2 of [`LICENSE`](./LICENSE).
