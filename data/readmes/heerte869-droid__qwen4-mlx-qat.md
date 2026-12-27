<div align="center">

# Qwen4-MLX-QAT (`v2.5.0`)

**Qwen4-35B-A3B v2.5 Apple Silicon Precision Suite (`8 GB` → `48 GB+` Mac): Auto-Tuned `Splash 1.8.1` + `incoai/DFlash2` Launcher, DeepSeek Harness (DSH) Presets & Zero-Download MLX Safetensors Auditor**

[![HF Collection](https://img.shields.io/badge/%F0%9F%A4%97%20Collection-V2.5%20Apple%20Silicon%20Suite-ff9d00?style=for-the-badge)](https://huggingface.co/collections/Bill09219/qwen4-35b-a3b-apple-silicon-precision-suite-6b310aed16faac3c93c276db)
[![Flagship DPO-4.5bit](https://img.shields.io/badge/Flagship-DPO--4.5bit--MLX-2da44e?style=for-the-badge)](https://huggingface.co/Bill09219/Qwen4-35B-A3B-DPO-4.5bit-MLX)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg?style=for-the-badge)](LICENSE)
[![CI](https://github.com/heerte869-droid/qwen4-mlx-qat/actions/workflows/ci.yml/badge.svg)](https://github.com/heerte869-droid/qwen4-mlx-qat/actions/workflows/ci.yml)
[![Apple Silicon MLX](https://img.shields.io/badge/Apple%20Silicon-Splash%201.8.1%20%2B%20DFlash2-000000?style=for-the-badge&logo=apple)](https://github.com/incoai/splash)

**[English](README.md)** · **[中文说明](README_ZH.md)** · **[Official HuggingFace Collection (All 4 Repos)](https://huggingface.co/collections/Bill09219/qwen4-35b-a3b-apple-silicon-precision-suite-6b310aed16faac3c93c276db)**

</div>

![Qwen4-35B-A3B v2.5 Coding and Agentic Benchmarks](assets/v25_coding_benchmarks.png)

![Qwen4-35B-A3B v2.5 Apple Silicon 8GB to 48GB+ Memory and Speed Matrix](assets/v25_apple_silicon_memory_matrix.png)

---

## Pick Your Mac Memory Tier (`v2.5.0` Precision Suite)

All three v2.5 tiers ship with **100% Native BF16 scales & biases (`876/876` scales, `876/876` biases, `0` F16 tensors)**, shared **128-shard 4-bit `g64` `ple4` (`11.52 GB` SSD-streamed)**, BF16 Vision tower, and full compatibility with official speculative draft head **[`incoai/Qwen4-35B-A3B-DFlash2`](https://huggingface.co/incoai/Qwen4-35B-A3B-DFlash2)**:

| Target Mac RAM | HuggingFace Repository | Backbone / Total Disk\* | Main-Layer Precision | Hard30 (`T=0`) | Coding / Quality | Clean Decode (M5 Pro `307 GB/s`) |
| :---: | :--- | :---: | :--- | :---: | :--- | :--- |
| **48 GB+ Mac** | **[`DPO-4.5bit-MLX`](https://huggingface.co/Bill09219/Qwen4-35B-A3B-DPO-4.5bit-MLX)** | **`23.50 GB` / `35.02 GB`** | Pure `g64`: 18L 5b + 22L 4b MoE, 6b `lm_head`/QSA/Embed | **`30/30` (100%)** | **LCB v6: `108/175` (`61.71%`)**<br>DeepSWE: **`92.04%`** (`97.70%` Micro F2P) | **`144.1 tok/s`** avg · **`172.7`** warm tools<br>**`167.4 tok/s`** 4-way (`1M` INT8 KV) |
| **32 GB Mac** | **[`DPO-4.5bit-MLX`](https://huggingface.co/Bill09219/Qwen4-35B-A3B-DPO-4.5bit-MLX)** | **`23.50 GB` / `35.02 GB`** | Identical weights to 48 GB+ Flagship | **`30/30` (100%)** | **LCB v6: `108/175` (`61.71%`)**<br>Bare stress: **`100/100`** (`0` garble/loop) | **`144.1 tok/s`** avg (`256K` NVFP4 KV,<br>`~7–8 GB` free daily RAM) |
| **24 GB Mac** | **[`QAT-3.5bit-MLX`](https://huggingface.co/Bill09219/Qwen4-35B-A3B-QAT-3.5bit-MLX)** | **`17.24 GB` / `28.76 GB`** | **Zero 2-bit across all 40 main layers** (`3b/4b` + 6b `lm_head`) | **`29/30` (96.7%)** | LCB-35: **`27/35` (`77.14%`)**<br>Beats BF16 teacher PPL on **8/8** domains | **`170.8 tok/s`** text (100% resident!)<br>**`153.9 tok/s`** multimodal (`~7 GB` free) |
| **16 GB Mac** | **[`QAT-2.6bit-MLX`](https://huggingface.co/Bill09219/Qwen4-35B-A3B-QAT-2.6bit-MLX)** | **`13.56 GB` / `25.08 GB`** | 10.45 GB Experts (`2b` gate/up + `3b/4b` down + 5b `lm_head`) | **`30/30` (100%)** | LCB-35: **`20/35` (`57.14%`)**<br>Beats BF16 teacher PPL on **6/8** domains | **`147.2 tok/s`** text (`64K` tuned)<br>**`120.9 tok/s`** multimodal (`~4.2 GB` free) |
| **8 GB Mac** | **[`QAT-2.6bit-MLX`](https://huggingface.co/Bill09219/Qwen4-35B-A3B-QAT-2.6bit-MLX)** | **`13.56 GB` / `25.08 GB`** | Same 10.45 GB Experts + NVMe expert streaming | **`30/30` (100%)** | Zero OOM on 8 GB unified memory | **`39.0 tok/s`** text / **`33.6 tok/s`** MM<br>*(NVMe I/O bound · `~2.4 GB` free)* |
| *Legacy V1 (48 GB+)* | [`QAT-5.2bit-MLX`](https://huggingface.co/Bill09219/Qwen4-35B-A3B-QAT-5.2bit-MLX) | `25.8 GB` / `37.7 GB` | 40L 5b/g64 + 8b Dense (V1 Archive) | `30/30` (100%) | LCB v6: `96/175` (`54.86%`) | `154.3` Hard30 · `155.1` 4-way |

*\*Total disk includes the shared `11.52 GB` (`10.73 GiB`) 4-bit `g64` Per-Layer Embedding (`ple4`, 128 shards) streamed from SSD with only `32–199 MB` RAM cache.*

> If this toolkit or suite powers your Apple Silicon workflow, a **Star** on GitHub and a **Like** on our **[HuggingFace Collection](https://huggingface.co/collections/Bill09219/qwen4-35b-a3b-apple-silicon-precision-suite-6b310aed16faac3c93c276db)** help other Mac developers find it!

---

## One-Command Auto-Tuned Mac Launcher (`Splash >= 1.8.1`)

`run_splash_mac.sh` / `qwen4-mlx-launch` detects your Mac's unified memory via `sysctl -n hw.memsize` and generates (or executes) the exact verified `Splash >= 1.8.1` + `incoai/Qwen4-35B-A3B-DFlash2` command for `8 GB`, `16 GB`, `24 GB`, `32 GB`, or `48 GB+`:

```bash
# 1. Install Splash >= 1.8.1 (Apple Silicon)
brew install incoai/tap/splash

# 2. Preview auto-tuned command for THIS Mac (or pass --ram-gb 8/16/24/32/48)
./scripts/run_splash_mac.sh

# 3. Launch immediately (Splash auto-downloads & caches HF weights on first run)
./scripts/run_splash_mac.sh --execute

# Optional: 24 GB Mac high-residency text-only 96K mode (88% resident on stock 24 GB Metal cap)
./scripts/run_splash_mac.sh --ram-gb 24 --text-only

# Optional: 16 GB or 8 GB Mac with Vision enabled
./scripts/run_splash_mac.sh --ram-gb 16 --multimodal
```

### Verified `Splash 1.8.1` Parameter Matrix (All 5 Tiers)

| Target Tier | HF Model | `--max-context` | `--kv-format` | `--max-memory` | `--ple-memory` / `--ple-file-cache` | Concurrency | Key Extra Flags |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **48 GB+ Flagship** | `DPO-4.5bit-MLX` | `1M` | `int8` | `34G` | `auto` / `auto` | `4` | `--activations auto --cached-states int8 --strict-thinking auto --thinking-token-budget 14336 --max-cache-disk 16G --persistent-cache --idle-release off` |
| **32 GB Balanced** | `DPO-4.5bit-MLX` | `256K` | `nvfp4` | `24G` | `128M` / `auto` | `2` | `--activations auto --cached-states int8 --strict-thinking auto --thinking-token-budget 14336 --max-cache-disk 8G --persistent-cache` |
| **24 GB Multimodal** | `QAT-3.5bit-MLX` | `256K` | `nvfp4` | `auto` | `128M` / `auto` | `2` | `--activations auto --cached-states int8 --strict-thinking auto --thinking-token-budget 14336 --max-cache-disk 4G --persistent-cache --expert-memory auto` |
| **16 GB Zero-Swap** | `QAT-2.6bit-MLX` | `64K` | `nvfp4` | `12.5G` | `64M` / `off` | `1` | `--language-only --expert-memory auto --activations auto --cached-states int8 --strict-thinking auto --thinking-token-budget 14336 --max-cache-disk 3G --persistent-cache` |
| **8 GB Zero-OOM** | `QAT-2.6bit-MLX` | `32K` | `nvfp4` | `5.8G` | `32M` / `off` | `1` | `--language-only --expert-memory auto --activations auto --cached-states int8 --strict-thinking auto --thinking-token-budget 8192 --max-cache-disk 2G --persistent-cache` |

Universal draft model & golden sampling defaults across every tier:
```bash
--draft-model incoai/Qwen4-35B-A3B-DFlash2 \
--sampling-default temperature=0.6 \
--sampling-default top_p=0.95 \
--sampling-default top_k=20
```

> **Critical DFlash2 Redline**: **Never** set `presence_penalty > 0` or `repetition_penalty > 1.0`. Both shift token logits away from the `DFlash2` draft head and slash speculative decode throughput by `20%–40%`.
>
> **Splash >= 1.9.1 Streamed-Expert Boost (`16 GB` & `24 GB` Macs)**: `run_splash_mac.sh` automatically detects `Splash >= 1.9.1` and appends `--expert-file-cache on` for `16 GB` and `24 GB` streamed-expert tiers (safely omitted on `Splash 1.8.1–1.9.0` and kept off by default on tight `8 GB` Macs). On a real **Apple M5 24 GB** running `QAT-3.5bit` multimodal at **`1M`** context, enabling `--expert-file-cache on` raised 3-workload average decode from **`39.7 → 66.3 tok/s` (`+67%`, Chinese `16.8 → 41.2 tok/s`, `2.45×`)** using reclaimable macOS file pages outside `--max-memory`.

### Two-Tier Sampling Strategy (Coding / Agent vs Creative)

| Mode | Recommended Sampling | Best For & Verified Trade-Off |
| :--- | :--- | :--- |
| **Coding / Agent (Default)** | `temperature=0.60`, `top_p=0.95`, `top_k=20`, `presence_penalty=0.0`, `repetition_penalty=1.0` | Maximum `DFlash2` acceptance (`3.3–4.2 tok/cycle`, `144–193 tok/s`); reproduces `61.71%` LCB v6, `30/30` Hard30, and `92.04%` DeepSWE. |
| **Creative / Divergent Reasoning** | `temperature=0.80–1.00`, `top_p=0.95`, `top_k=20`, `presence_penalty=0.0`, `repetition_penalty=1.0` | Bare-model verified **`100/100`** zero-garble across `50× T=0.7` & `50× T=1.0` (`20/20` tool calls); higher entropy naturally lowers `DFlash2` speed by `~6%–15%` (e.g., `59.7` vs `63.7 tok/s`). |

### Long-Context Cold Prefill vs Warm Prefix Cache (`--persistent-cache`)

Always keep **`--persistent-cache`** enabled (included in all launcher tiers) so heavy agent tool schemas and long files only pay cold prefill once:

| Prompt Size / Workload | Cold Prefill (1st Turn) | Warm Cache TTFT (Next Turn) | Speedup | Verified Decode |
| :--- | :---: | :---: | :---: | :---: |
| **`12.8K`** *(39-tool Agent prompt, M5 Pro)* | `5.83s` | **`0.147s`** | **`40×`** | `172.7 tok/s` |
| **`77.0K`** *(64K NIAH `3/3`, M5 Pro)* | `33.36s` | **`0.110s`** | **`303×`** | `118.6 tok/s` |
| **`153.9K`** *(128K NIAH `3/3`, M5 Pro)* | `71.31s` | **`0.116s`** | **`615×`** | `130.8 tok/s` |
| **`256K`** *(reference estimate)* | `~2–4.5 min` *(chip dependent)* | **`~0.15–0.30s`** | **`>400×`** | Instant reuse |

*(Note: On a base 10-core Apple M5 24 GB running `QAT-3.5bit` in DSH with a `13.8K` 32-tool system prompt, first-turn cold prefill takes `~14.8s`, then drops to **`0.43s`** on turn 2 with `99.4%` prefix cache hit and `83.9 tok/s` decode.)*

---

## Agentic & DeepSeek Harness (DSH) Presets

The v2.5 suite is designed to shine inside multi-turn agentic harnesses (**DeepSeek Harness (DSH)**, **Cline**, **Roo Code**, **Continue**, **Open WebUI**) rather than bare single-shot prompts. Ready-to-use JSON presets for all tiers live in [`configs/dsh_splash_presets.json`](configs/dsh_splash_presets.json).

Sanitized DSH `cordis.patch.yml` snippet (upgraded for `Splash 1.8.1`: `thinkingFormat: openai`, `supportsReasoningEffort: true`, 4-level `reasoningEfforts`, `defaultMaxTokens: 65536`):

```yaml
- id: llm-pi-ai
  name: '@deepseek-ai/dsh-llm-pi-ai'
  config:
    providers:
      local-splash:
        displayName: Local Apple Silicon (Splash 1.8.1 · Qwen4-35B-A3B v2.5)
        api: openai-completions
        baseURL: http://127.0.0.1:18801/v1   # Use 18800 if running a multi-context guard proxy
        headers:
          Authorization: Bearer local-splash
        compat:
          thinkingFormat: openai
          supportsReasoningEffort: true
          maxTokensField: max_tokens
        reasoning: high
        defaultContextWindow: 262144
        defaultMaxTokens: 65536
        retryPolicy:
          mode: normal
          maxRetries: 3
        models:
          - id: Qwen4-35B-A3B-V2.5-DPO-4.5bit
            name: Qwen4-35B-A3B v2.5 DPO-4.5bit (256K Default)
            input: [text, image]
            contextWindow: 262144
            maxTokens: 65536
            reasoningEfforts:
              "off": none
              low: low
              high: high
              xhigh: xhigh
- id: agent-default-model
  name: '@deepseek-ai/dsh-agent-default-model'
  config:
    provider: local-splash
    model: Qwen4-35B-A3B-V2.5-DPO-4.5bit
```

*(If placing a guard proxy in front of Splash for zero-reload 128K/256K/512K/1M aliases, recommended reasoning-effort token budgets are: `low → 2048`, `medium → 8192`, `high → 14336`, `xhigh → 32768`.)*

---

## Benchmark Scorecard & Head-to-Head Comparisons (Full 175/175, Zero Missing Cells)

### Table 1A — Full 175/175 LiveCodeBench v6 Head-to-Head (`effort=high`)

| Metric | [`lmstudio-community/Qwen4-35B-A3B-MLX-4bit`](https://huggingface.co/lmstudio-community/Qwen4-35B-A3B-MLX-4bit) | [`unsloth/Qwen4-35B-A3B-GGUF`](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) (`UD-Q4_K_XL`) | [`Bill09219/Qwen4-35B-A3B-QAT-5.2bit-MLX`](https://huggingface.co/Bill09219/Qwen4-35B-A3B-QAT-5.2bit-MLX) (V1) | **`Bill09219/Qwen4-35B-A3B-DPO-4.5bit-MLX` (v2.5.0)** |
| :--- | :---: | :---: | :---: | :---: |
| **LCB v6 Overall (`175/175`)** | `81/175 (46.29%)` | `87/175 (49.71%)` | `96/175 (54.86%)` | **`108/175 (61.71%)`** |
| **Delta vs `DPO-4.5bit`** | **`+15.42 pp` (+27)** | **`+12.00 pp` (+21)** | **`+6.85 pp` (+12)** | **Winner** |
| **Easy (`43`)** | `41/43 (95.35%)` | `39/43 (90.70%)` | `41/43 (95.35%)` | **`41/43 (95.35%)`** |
| **Medium (`52`)** | `28/52 (53.85%)` | `30/52 (57.69%)` | `36/52 (69.23%)` | **`40/52 (76.92%)`** |
| **Hard (`80`)** | `12/80 (15.00%)` | `18/80 (22.50%)` | `19/80 (23.75%)` | **`27/80 (33.75%)`** *(2.25× MLX-4bit)* |
| **Format / Backbone (Total Disk)** | MLX `g64` `~20.7 GB` (`32.17 GB`) | GGUF `~22.4 GB` (`llama.cpp`) | MLX `g64` `25.8 GB` (`37.7 GB`) | **MLX `g64` `23.50 GB` (`35.02 GB`)** |

### Table 1B — Apple Silicon MLX Same-Host Comparison (`Splash 1.8.1 + incoai/DFlash2`, M5 Pro `307 GB/s`)

| Metric (`256K int8 KV`) | [`lmstudio-community/MLX-4bit`](https://huggingface.co/lmstudio-community/Qwen4-35B-A3B-MLX-4bit) | [`Bill09219/QAT-5.2bit`](https://huggingface.co/Bill09219/Qwen4-35B-A3B-QAT-5.2bit-MLX) (V1) | **`DPO-4.5bit-MLX (v2.5.0)`** |
| :--- | :---: | :---: | :---: |
| **Hard30 Deterministic (`T=0.0`)** | `29/30 (96.7%)` @ `190.0 tok/s` (`103.0s`) | `30/30 (100.0%)` @ `154.3 tok/s` (`100.8s`) | **`30/30 (100.0%)` @ `193.4 tok/s` (`71.9s`)** |
| **G2 Python Coding (`2500` tok)** | `151.3 tok/s` | `116.4 tok/s` | **`130.1 tok/s`** *(`+11.8%` vs V1)* |
| **G2 Warm-KV Tool Call (`12.9K`)** | `190.3 tok/s` | `135.2 tok/s` | **`172.7 tok/s`** *(`+27.7%` vs V1)* |
| **G2 4-Way Parallel Aggregate** | `171.3 tok/s` | `155.1 tok/s` | **`167.4 tok/s`** *(`+7.9%` vs V1)* |
| **256K Resident RAM / Native 1M (48 GB)** | `22 GB` / Yes | `25 GB` / No *(852K cap)* | **`24 GB` / Yes (Native 1M)** |
| **Native BF16 Scales Audit** | `894/894` BF16 (`0` FP16) | `100%` BF16 (`0` FP16) | **`876/876` BF16 (`0` FP16)** |

### Table 2 — Flagship Deep Production Verification (`DPO-4.5bit-MLX`)

- **DeepSWE v1.1 (4 Repos / 3 Languages, Official Docker Verifier)**: **`92.04%` Macro Partial** · **`97.70%` Micro F2P (`383/392`)** · **`99.95%` Macro P2P** (`httpx 100.0% Full` · `fastapi 99.88%` · `drizzle-orm 99.86%` · `go-git 68.42%`)
- **BigCodeBench-Hard (`v0.1.4`, Full-Dep Python 3.11)**: **`36/131 (27.48%)`** canonical-runnable · **`37/148 (25.00%)`** all-148 (`0` missing packages)
- **Bare-Model Stress (No Proxy / No `min_p`)**: **`100/100` zero-fault** (`T=0.7` & `T=1.0`, 50 turns each: `0` garble, `0` skip, `0` loop, `20/20` tool calls)
- **Long-Context NIAH (`77K` / `154K`)**: **`3/3` & `3/3` (`100%`)** (warm TTFT `0.110s / 0.116s`, decode `118.6 / 130.8 tok/s`)
- **8-Domain BF16 Teacher Fidelity**: **`94.40%` Top-1** · `KL64 = 0.0297` · `DFlash2 cos = 0.963–0.982`

---

## Runtime & M1/M2 Compatibility Matrix (Honest Verification Scope)

All v2.5 checkpoints use standard MLX affine Safetensors (`model_type="qwen4_moe"`, `quantization.mode="affine"`, 100% Native BF16 scales, tensor-level mixed `{2,3,4,5,6,8}-bit` & `{g64,g128}`, and 128-shard 4-bit `g64` `ple4`):

| Runtime / Fork | Status | Exact Compatibility Notes |
| :--- | :---: | :--- |
| **`Splash >= 1.8.1` (Official, M3 / M4 / M5)** | **Verified (Primary)** | All 3 tiers end-to-end verified: `ple4` SSD streaming, mixed 2/3/4/5/6/8-bit, `--expert-memory auto` LRU streaming, `int8`/`nvfp4` KV, `--activations auto` (M5 GPU Family 10), and `incoai/DFlash2`. |
| **`paperniuk/splash` (`splash-m1`, M1 / M2 fork)** | **Expected (Not Tested Locally)** | Should run on M1/M2 once synced with upstream Splash 1.8.x (`qwen4_moe` + `ple4` g64 + mixed-bit expert streaming); not locally benchmarked on physical M1/M2 hardware—community feedback welcome. |
| **`oMLX` (`jundot/omlx`)** | **Compatible (32 GB+ Rec.)** | Recent builds supporting `qwen4_moe` + `qwen4_ple_ssd_offload` load standard MLX affine mixed-bit weights; lacks Splash's NVFP4 KV + expert LRU streaming, so 24G/16G/8G Macs should strongly prefer `Splash 1.8.1`. |
| **`mlx-lm`** | **Upstream Only (32–64 GB+)** | Requires recent upstream builds supporting `qwen4_moe` + sharded `ple_embedding`; no expert LRU SSD streaming (not recommended for `<= 24 GB` Macs). |
| **`LM Studio` (MLX backend)** | **Unverified in GUI** | Not tested in GUI; requires `Try mmap()` on and `mlock` off to avoid loading the 11.52 GB `ple4` table into RAM, plus bundled `mlx-lm` support for sharded `ple4` and per-tensor mixed bitwidths. |
| **`LocalKVFlash`** | **Unverified** | Not tested on v2.5 `ple4` + mixed 2/3/5-bit checkpoints. |

---

## Zero-Download MLX Safetensors Auditor & Smoke Bench

Inspect **any** HuggingFace or local MLX checkpoint in ~2 seconds via HTTP Range requests (downloads only Safetensors JSON headers, never multi-GB weights):

```bash
pip install -e .

# Audit any official v2.5 tier in 2 seconds (zero weight download!)
qwen4-mlx-audit --tier 4.5bit
qwen4-mlx-audit --tier 3.5bit   # Verifies 0 F16 scales, 0 2-bit across all 40 main layers, 128/128 ple4 shards
qwen4-mlx-audit --tier 2.6bit

# Audit any third-party HF MLX repo or local directory
qwen4-mlx-audit --repo <org>/<model-mlx> --drift-sim
qwen4-mlx-audit --local-dir ./Qwen4-35B-A3B-DPO-4.5bit-MLX

# Run deterministic TTFT + decode tok/s smoke benchmark against your local Splash 1.8.1 endpoint
qwen4-mlx-bench --base-url http://127.0.0.1:18801/v1 --model Qwen4-35B-A3B-V2.5-DPO-4.5bit
```

What `qwen4-mlx-audit` verifies automatically:
1. **Native-BF16 Scale Check**: Counts `BF16` vs `F16` `.scales`/`.biases` (`0` F16 across all 3 v2.5 repos: `876` BF16 scales + `876` BF16 biases).
2. **Main-Layer Zero-2bit Check**: Distinguishes main Transformer layers (`language_model.model.layers.0..39`) from unused auxiliary `mtp.layers.0` (confirms `QAT-3.5bit` has **0** 2-bit modules across all 40 main layers).
3. **Sharded `ple4` Integrity Check**: Verifies all `128/128` sharded `ngram_embedding.shards.*` tensors and separates SSD-streamed PLE size from Splash resident RAM.
4. **Mixed-Bitwidth Distribution**: Reports exact per-`(bits, group_size)` counts across `{2,3,4,5,6,8}-bit` and `{g32,g64,g128}`.

---

## Repository Scope & V1 Legacy Archive

- **What is open-sourced here**: The `v2.5.0` Apple Silicon auto-tuned launcher (`qwen4_mlx_qat/launch.py`, `scripts/run_splash_mac.sh`), DSH + Splash 1.8.1 presets (`configs/dsh_splash_presets.json`), public v2.5 suite metadata (`configs/qwen4_35b_a3b_v25_suite.json`), zero-download MLX auditor (`qwen4_mlx_qat/audit.py`), smoke bench (`qwen4_mlx_qat/bench.py`), and the legacy V1 Pure-KL QAT reference implementation (`qwen4_mlx_qat/qat_recipe.py`, `configs/qwen4_35b_a3b_5p2bit_native_bf16.json`).
- **What stays private**: V2.5 post-training LoRA weights, DPO/RFT/3D synthetic corpora, and Stage-B QAT training recipes are intentionally not included in this repository.

## Development & Tests

```bash
python3 -m unittest discover -s tests -v
```

## License

Apache 2.0 (inherits from `Qwen/Qwen4-35B-A3B`).
