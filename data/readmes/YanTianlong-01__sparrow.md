<p align="center">
  <img src="docs/assets/sparrow-icon.png" alt="Sparrow" width="112" />
</p>

<h1 align="center">Sparrow</h1>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-blue.svg" alt="License" /></a>
  <a href="https://github.com/paperniuk/splash/releases/tag/1.9.3-m1"><img src="https://img.shields.io/badge/upstream-Splash%201.9.3--m1-1aa874.svg" alt="Upstream Splash 1.9.3-m1" /></a>
  <a href="#21-requirements"><img src="https://img.shields.io/badge/platform-Apple%20Silicon%20M1--M6%20(16GB%20Mac)-black.svg" alt="Platform" /></a>
</p>

<p align="center">
  <strong>English</strong> · <a href="README_CN.md">简体中文</a>
</p>

**Sparrow** is a low-memory local inference engine and Web UI specifically engineered for running **`Qwen4-35B-A3B`** smoothly on **16GB unified-memory Apple Silicon Macs** — without closing your everyday apps.

> **Upstream & Attribution**
> - **Inference Engine**: Derived from **[incoai/splash](https://github.com/incoai/splash)** and **[paperniuk/splash](https://github.com/paperniuk/splash)** (both Apache 2.0), currently synced to **`paperniuk/splash 1.9.3-m1`** (combining upstream `Splash 1.9.3` with native Apple7/8 Metal kernels for **M1/M2 Beta** alongside M3–M6). Sparrow tracks `paperniuk/splash` `1.9.x-m1` releases going forward.
> - **Web Control & Chat UI**: Lightweight zero-dependency panel (`panel/`, English default with one-click Chinese toggle) whose visual design is inspired by **Strata**.

## Table of Contents

1. [Why Sparrow](#1-why-sparrow)
2. [Installation](#2-installation)
3. [Benchmarks](#3-benchmarks)
4. [Quality Evaluation](#4-quality-evaluation)
5. [Low-Memory Optimizations](#5-low-memory-optimizations)
6. [Configuration & KV Formats](#6-configuration--kv-formats)
7. [Recommended Models](#7-recommended-models)
8. [Upstream Sync Policy](#8-upstream-sync-policy)
9. [License & Acknowledgments](#9-license--acknowledgments)

---

## 1. Why Sparrow

> **Real-world speed using only ~6 GB of RAM — run a 35B MoE model locally without closing your everyday Mac apps.**

Most local 30B+ LLM setups expect a nearly empty 16GB Mac — forcing you to quit Chrome, your IDE, and chat apps just to load a model without OOM or swap thrashing.

**Sparrow** does not need all 16GB of your memory. With a `7424M` memory budget and **96K–256K context** enabled, Sparrow's actual measured peak RAM usage stays at only **5.67–6.79 GB** (even at 128K context!):

- **~5.80 GB peak RAM** on short/medium prompts (coding & math reasoning) → **37.2–38.2 tok/s** average decode (**93.4%** expert hit rate).
- **~6.62 GB peak RAM** at 16K context (96K budget) → **28.2 tok/s** average decode (**28.6 tok/s** peak; **2.30× faster** than stock Splash 1.9.2 under the exact same budget, with **33.2%** of all MoE experts resident!).
- **~6.64 GB peak RAM** at 32K context (96K budget) → **24.4 tok/s** average decode (**26.8 tok/s** peak; **2.67× faster** than stock Splash 1.9.2).
- **256K context unlocked** at only **6.41–6.79 GB peak RAM** → **27.9 tok/s** at 16K and **18.45 tok/s** even at **128K context** (`3,158` resident decode experts, 100% needle retrieval).
- **Only ~6.2–6.6 GB SSD read per 256-token long-context reply** (**93.6%–93.8%** MoE expert cache hit rate, **−83% to −85% less SSD wear** than stock Splash 1.9.2's 38–40 GB/reply).
- **~1.0 s Cold Restart Resume**: With persistent SSD cache enabled (`--persistent-cache`), restarting Sparrow or unloading the model resumes a 16K session in **1.01 s** instead of re-prefilling for ~50 s.

Because Sparrow stays under ~6 GB peak footprint (and explicitly protects macOS headroom even under `warning` memory pressure and active swap), **it is genuinely practical for daily Mac use**: you can keep your browser tabs, editor/IDE, terminals, and messaging apps open while running a 35B MoE model locally at interactive speeds.

---

## 2. Installation

> **System requirements and four ways to install and run Sparrow — from one-click macOS Desktop App to CLI and source builds.**

### 2.1 Requirements

- **Hardware**:
  - **Apple Silicon M3 / M4 / M5+ (Apple9+)**: Fully verified and production-ready (Metal 4 / MPP kernels), engineered for **16GB unified memory** (also works on 24GB+ Macs).
  - **Apple Silicon M1 / M2 (Apple7/8) — *Beta / Experimental***: Supported in the exact same universal binary and `Sparrow.dmg` via `paperniuk/splash`'s Apple7/8 `simdgroup_matrix` Metal kernels. Because our primary test bench is an M3 Mac, M1/M2 support is currently marked **Beta** — feedback and benchmark reports from M1/M2 users are very welcome!
- **OS**: **macOS 26.4 or later**.
- **Python (CLI / Source Only)**: Python **3.12, 3.13, or 3.14**. **Not required** if using the standalone **`Sparrow.dmg`** desktop app (bundles its own Python runtime).
- **Xcode (Source Build Only)**: Required only if compiling C++/Metal kernels from source. **Not required** if using `Sparrow.dmg` or the prebuilt tarball.

### 2.2 macOS Desktop App (`Sparrow.dmg` — Easiest, No Terminal Needed)

1. Download `Sparrow-v1.0.0-macos-arm64.dmg` from [GitHub Releases](https://github.com/YanTianlong-01/sparrow/releases) (single universal build covering M1/M2 Beta and M3+, with built-in one-click auto-updates).
2. Open the `.dmg` and drag **`Sparrow.app`** into the **Applications** folder (bundles standalone Python + Metal 4 engine + menu bar monitor + 2-step onboarding).
3. Double-click **`Sparrow.app`** to launch.

> [!IMPORTANT]
> **First-Launch Gatekeeper Notice ("Sparrow is damaged and can't be opened. You should move it to the Trash.")**
> Because this is a free, community ad-hoc signed build (not Apple-notarized), macOS Gatekeeper may show a "damaged" warning on first launch. The file is **not** damaged — fix it in 5 seconds:
> 1. Make sure **`Sparrow.app`** has been dragged into **Applications** first.
> 2. Open **Terminal** and type:
>    ```bash
>    xattr -cr 
>    ```
>    ⚠️ **Important**: Remember to type a **space** after `-cr`!
> 3. **Drag the `Sparrow.app` icon** from Applications directly into the Terminal window (Terminal will automatically fill in the path).
> 4. Press **Return (Enter)**, then double-click **`Sparrow.app`** to open normally.

### 2.3 Prebuilt CLI Tarball (No Xcode Needed)

1. Download `sparrow-v1.0.0-macos-arm64.tar.gz` from [GitHub Releases](https://github.com/YanTianlong-01/sparrow/releases).
2. Extract and remove macOS quarantine attribute (unsigned community build):
   ```bash
   tar -xzf sparrow-v1.0.0-macos-arm64.tar.gz
   cd sparrow-v1.0.0
   xattr -cr .
   ```
3. Launch the Web Control & Chat Panel:
   ```bash
   ./sparrow panel
   ```
   Your browser will open `http://127.0.0.1:8787`. Open **Settings** to confirm your model (Hugging Face ID or local `.gguf` path), then click **Load**.
   *(On first run of a prebuilt tarball, `./sparrow` automatically creates a local `python/` virtualenv and installs `install/requirements.txt` once.)*

### 2.4 Build from Source

```bash
git clone https://github.com/YanTianlong-01/sparrow.git
cd sparrow
make -j4 all
./sparrow panel
```

*(If `xcrun` fails to locate the Metal toolchain inside Xcode, run: `DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer make XCRUN="xcrun --no-cache" -j4 all`. To also build `Sparrow.app` & `Sparrow.dmg`, run `python3 desktop/build_app.py`.)*

### 2.5 CLI Direct Serve (OpenAI & Anthropic Compatible API)

Using Hugging Face auto-download (automatically fetches the matching DFlash2 draft):

```bash
SPLASH_CACHE_DELTA=0.3 SPLASH_CACHE_PREDICT=1 \
./sparrow serve \
  --model unsloth/Qwen4-35B-A3B-GGUF:UD-IQ2_XS \
  --language-only \
  --max-memory 7424M \
  --max-concurrent-requests 1 \
  --max-context 96K \
  --kv-format int8 \
  --port 8000
```

Or serving local GGUF + local DFlash2 draft offline:

```bash
SPLASH_CACHE_DELTA=0.3 SPLASH_CACHE_PREDICT=1 \
./sparrow serve \
  --model-dir /path/to/Qwen4-35B-A3B-IQ2_XS-00001-of-00002.gguf \
  --model Qwen4-35B-A3B \
  --draft-model /path/to/dflash2-draft \
  --language-only \
  --max-memory 7424M \
  --max-concurrent-requests 1 \
  --max-context 96K \
  --kv-format int8 \
  --port 8000
```

*(Pass `--kv-format nvfp4` on `Qwen4-35B-A3B` for native 4-bit KV cache compression — `6,400 B/tok` vs `11,040 B/tok` in `int8`, ~1.7× more KV capacity; pass `--served-model-name <NAME> --announce-served-name` to customize the model name reported by `/v1/models` and API responses; pass `--api-key <KEY>` to require Bearer / `x-api-key` authentication (default: none). All three are also configurable directly in the Web Control Panel.)*

Connect any OpenAI- or Anthropic-compatible client (DeepSeek Harness, Claude Code, OpenCode, Codex, Cursor, etc.) to:
- OpenAI Base URL: `http://127.0.0.1:8000/v1`
- Anthropic Base URL: `http://127.0.0.1:8000`
- One-click Agent Harness setup: run `./sparrow setup dsh` (writes `~/.dsh/cordis.patch.yml` with automatic backup for DeepSeek Harness `dsh 0.2+`), `./sparrow claude`, `./sparrow codex`, `./sparrow opencode`, or use **Settings → Connect your tools → One-click Agent Harness setup** in the Web Panel.

---

## 3. Benchmarks

> **Sparrow 1.9.2 vs. Official Splash 1.9.2 — fair head-to-head comparison on the exact same model and memory budget.**

All runs below were measured back-to-back on the exact same **16GB Apple M3 MacBook Air** (macOS 27.0.1, fanless, ~10 GB active system swap with everyday apps open), running the exact same **`Qwen4-35B-A3B` (`AD-IQ2_XS` GGUF) + DFlash2 draft** under identical flags: `--max-memory 7424M --max-concurrent-requests 1 --language-only` (cold prefill with unique nonce, 256 output tokens, `temperature=0`, 100% needle-in-a-haystack pass; 3 runs for ~0.7K, 2 runs each for 16K/32K, 1 run for 128K). **TTFT** = Time To First Token (cold prefill latency without prefix cache; with H2 `--persistent-cache`, resuming a cached prefix drops TTFT to ~1–8 s).

### 3.1 Short Context (~0.7K tokens, `--max-context 96K`)

| Engine & Configuration | Resident Experts (Decode) | Cold TTFT | Prefill Mean (tok/s) | Decode Mean (tok/s) | Per-Run Decode (tok/s) | Expert Hit Rate | SSD Read / Reply | Peak RAM |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **Official Splash 1.9.2 (unmodified)** | 1,306 (12.8%) | 3.31 s | 199.0 | **13.66** | 13.42 / 13.33 / 14.27 | 53.12% | 34.06 GB | 5.27 GB |
| **Sparrow 1.9.2 (`δ=0`, bit-exact)** | **2,644 (25.8%)** | **2.84 s** *(−14%)* | **231.6** *(+16%)* | **19.40** *(+42.0%)* | 18.95 / 19.42 / 19.85 | 77.18% | 18.94 GB *(−44%)* | 5.67–5.68 GB |
| **Sparrow 1.9.2 (`δ=0.3`, default)** | **2,644 (25.8%)** | **2.98 s** *(−10%)* | **220.4** *(+11%)* | **28.44** *(2.08×)* | **26.73 / 29.57 / 29.20** | **90.68%** | **8.68 GB** *(−75%)* | **5.67–5.68 GB** |

### 3.2 16K Context (~15,906 tokens, `--max-context 96K` / `256K`)

| Engine & Configuration | Resident Experts (Decode) | Cold TTFT | Prefill Mean (tok/s) | Decode Mean (tok/s) | Per-Run Decode (tok/s) | Expert Hit Rate | SSD Read / Reply | Peak RAM |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **Official Splash 1.9.2 (`96K`, unmodified)** | 1,306 (12.8%) | 49.09 s | 324.0 | **12.26** | 12.31 / 12.22 | 51.57% | 38.41 GB | 5.35–5.49 GB |
| **Sparrow 1.9.2 (`δ=0`, B2+B3+H1, `96K`, bit-exact)** | **3,397 (33.2%)** | 54.22 s | 293.4 | **14.43** *(r1 18.52)* | 18.52 / 11.82 | **82.22%** | 16.97 GB *(−56%)* | 6.62–6.63 GB |
| **Sparrow 1.9.2 (`δ=0.3`, B2+B3+H1, `96K`, default)** | **3,397 (33.2%)** | 51.67 s | **307.8** | **28.20** *(2.30×)* | **28.57 / 27.83** | **93.62%** | **6.56 GB** *(−83%)* | **6.62 GB** |
| **Sparrow 1.9.2 (`δ=0.3`, B2+B3+H1, `256K` unlocked)** | **3,158 (30.8%)** | 53.55 s | **297.1** | **27.90** *(2.28×)* | **28.78 / 27.07** | **92.40%** | **7.11 GB** *(−81%)* | **6.41–6.42 GB** |

### 3.3 32K Context (~31,907 tokens, `--max-context 96K`)

| Engine & Configuration | Resident Experts (Decode) | Cold TTFT | Prefill Mean (tok/s) | Decode Mean (tok/s) | Per-Run Decode (tok/s) | Expert Hit Rate | SSD Read / Reply | Peak RAM |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **Official Splash 1.9.2 (`96K`, unmodified)** | 1,306 (12.8%) | 114.20 s | 279.4 | **9.15** | 7.97 / 10.73 | 53.34% | 40.28 GB | 5.53–5.62 GB |
| **Sparrow 1.9.2 (`δ=0.3`, B2+B3+H1, `96K`, default)** | **3,397 (33.2%)** | 125.34 s | 254.6 | **24.40** *(2.67×)* | **26.76 / 22.43** | **93.78%** | **6.15 GB** *(−85%)* | **6.63–6.64 GB** |

### 3.4 128K Ultra-Long Context (`128,468` tokens, `--max-context 256K` unlocked)

| Engine & Configuration | Resident Experts (Decode) | Cold TTFT | Prefill Mean (tok/s) | Decode Mean (tok/s) | Per-Run Decode (tok/s) | Expert Hit Rate | SSD Read / Reply | Peak RAM |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **Sparrow 1.9.2 (`δ=0.3`, B2+B3+H1, `256K` unlocked)** | **3,158 (30.8%)** | **474.80 s** *(7m 55s)* | **270.6** | **18.45** | **18.45** *(2.7 tok/cycle)* | **92.81%** | **7.11 GB** *(+734 MB KV)* | **6.79 GB** |

> **Summary of Fair Same-Model / Same-Budget Gains (`7424M / IQ2_XS`)**:
> - **2.60× more resident decode experts** (`1,306 → 3,397` slots, `12.8% → 33.2%` — one-third of all 10,240 experts!) within the exact same `7424M` budget, while staying well under the ~8.3 GB macOS paging cliff (**peak RAM 5.67–6.79 GB even at 128K context**).
> - **100% Bit-Exact Lossless H1 Thin-KV verified**: Comparing `SPLASH_THIN_KV=0` (resident KV) vs `SPLASH_THIN_KV=1` (spilled KV) at `δ=0, temp=0, --verify-rows all` on 8K and 16K prompts produced **100% character-identical outputs** (551/551 and 444/444 chars), with **95.6%** hot KV block hit rate (`162 MiB`).
> - **Default mode (`δ=0.3`)**: **2.08× faster at ~0.7K** (`13.66 → 28.44 tok/s`, reaching **37.2–38.2 tok/s** when warmed across continuous coding/math sessions below), **2.30× faster at 16K** (`12.26 → 28.20 tok/s`), **2.67× faster at 32K** (`9.15 → 24.40 tok/s`), and **18.45 tok/s at 128K context** (`270.6 tok/s` prefill, `6.79 GB` peak RAM, `84.2%` hot KV hit rate in `162 MiB`) — cutting decode SSD reads by **−83% to −85%** (**~5.9×–6.5× less SSD wear**).

- **Bit-exactness verified**: With `SPLASH_CACHE_DELTA=0`, `temperature=0`, and `--verify-rows all`, `SPLASH_PREFILL_SWAP=1` vs `0` produces **100% character-identical** outputs across consecutive multi-turn prompts.
- **Long-context needle retrieval**: 14/14 runs passed needle-in-a-haystack verification (`needle_ok=true`, zero memory audit anomalies).

---

## 4. Quality Evaluation

> **Quality & short-context speed: `δ=0` vs. `δ=0.3` across 100 standard benchmark problems.**

To verify that cache-aware routing (`δ=0.3`) preserves model intelligence while accelerating real workloads, we evaluated **100 standard benchmark problems** back-to-back on the exact same `Sparrow 1.9.2` (`7424M / 96K / AD-IQ2_XS`, peak RAM `5.80 GB`, `temperature=0`):
- **HumanEval-60**: 60 evenly sampled Python coding problems (`reasoning_effort="none"`, graded by isolated unit-test execution).
- **MATH-500-40**: 40 stratified math problems across Levels 1–5 (8 per level, `reasoning_effort="low"`, `max_tokens=2048`), with every mismatch manually audited for mathematical equivalence.

| Benchmark | Routing (`δ`) | Auto-Graded | Manually Audited | Avg Decode Speed | Total Time |
|---|---|---:|---:|---:|---:|
| **HumanEval-60** *(coding, short context)* | `δ=0` (exact) | 51 / 60 (85.0%) | **51 / 60 (85.0%)** | 24.4 tok/s | 525.2 s |
| **HumanEval-60** *(coding, short context)* | **`δ=0.3` (default)** | **53 / 60 (88.3%)** | **53 / 60 (88.3%)** | **37.2 tok/s (+52%)** | **340.5 s** |
| **MATH-500-40** *(L1–L5, `low` thinking)* | `δ=0` (exact) | 37 / 40 (92.5%) | **39 / 40 (97.5%)** | 27.2 tok/s | 810.3 s |
| **MATH-500-40** *(L1–L5, `low` thinking)* | **`δ=0.3` (default)** | 35 / 40 (87.5%) | **37 / 40 (92.5%)** | **38.2 tok/s (+40%)** | **615.5 s** |
| **Combined 100-Problem Total** | **`δ=0` vs `δ=0.3`** | **88 vs 88 (88.0%)** | **90 vs 90 (90.0%)** | **37–38 tok/s** | **22.3m → 15.9m** |

> **Key Takeaways**:
> - **Faster on short/medium prompts**: Without long-context KV/attention overhead, Sparrow reaches **37.2–38.2 tok/s** average decode at `δ=0.3` (**93.4%** expert hit rate, still only **5.80 GB** peak RAM).
> - **Virtually zero intelligence impact at `δ=0.3`**: Overall accuracy across all 100 problems is **tied (`90/100` vs `90/100` audited; `88/100` vs `88/100` auto-graded)** — `δ=0.3` scored slightly higher on HumanEval coding (`88.3%` vs `85.0%`) while `δ=0` kept a small edge on Level-5 long-chain math (`39/40` vs `37/40`).
> - **Massive SSD savings**: Across those 100 requests, `δ=0.3` cut total SSD reads from **1,972.5 GB → 537.9 GB (−72.7%, saving 1.43 TB)** and reduced SSD stall time (`work_ms`) by **−75%** (`649.3 s → 162.3 s`).

---

## 5. Low-Memory Optimizations

> **Low-memory optimizations built over upstream Splash for 16GB Apple Silicon Macs.**

Sparrow builds directly on Splash 1.9.2's Metal 4 kernels, DFlash2 speculative decoding, and SSD-streamed MoE architecture, adding targeted optimizations for 16GB Macs (see [docs/sparrow-optimizations.md](docs/sparrow-optimizations.md) for full details):

1. **Lossless Thin-KV NVMe Spilling (`SPLASH_THIN_KV=1`, H1 — Default ON for `>32K`)**
   Qwen4's 10 full-attention layers already select only top-512 4-token blocks (2,048 tokens) via `QSAIndexer`. Inspired by HorizonKV, Sparrow deduplicates `KvBlockCache` misses across speculative verify rows, shrinks the hot KV block floor from `487 MiB → 162 MiB`, trims resident KV allowance to `4K` + `512`-token hot window, and spills cold KV pages to NVMe — reclaiming **~750+ MiB** for resident MoE experts (**`2,644 → 3,397` slots / 33.2%**) and unlocking **256K context** on 16GB Macs while keeping **100% bit-exact per-step `QSAIndexer` attention** (93%–95.6% hot KV hit rate).
2. **Prefill↔Decode 1:1 Memory Borrowing (`SPLASH_PREFILL_SWAP=1`, Stage B3)**
   During decode, large prefill-only scratch buffers (`~463 MiB`) sit idle. Sparrow releases prefill-only buffers (keeping tiny RoPE tables in `DecodeArena`) and lends that exact budget 1:1 to `ExpertStore` as decode-only elastic expert slots — stacking cleanly with H1 to lift resident decode experts by **+490 slots** with **zero extra peak RAM** (while guarding `ReplyDraft` under macOS memory pressure).
3. **Persistent Cold Sessions (`--persistent-cache`, H2 — Default ON in Web Panel)**
   Keeps SSD prefix & KV cache across engine unloads and restarts so returning to a 16K–96K document or codebase resumes in **~1.0 s TTFT** (48× faster than re-prefilling).
4. **Spill-Reserve Reclamation to Resident Floor (Stage B2)**
   When thin-KV spill is disabled (`SPLASH_THIN_KV=0`) or `--max-context ≤ 32K`, Sparrow skips unused KV spill reservations and locks **100% of planned expert slots into the resident floor** so macOS `warning` memory pressure never starves the expert cache.
5. **Change-Tracking Copy-Drafting (`SPLASH_COPY_TRACK=2`, PM1 — Default ON, 100% Bit-Exact)**
   Inspired by `0xbyt4/permalloy` (`src/copy.zig`), Sparrow augments Splash's `LookupIndex` with a lightweight CPU cursor that bridges local edits across a 64-token window and learns repeated substitutions (`old → new`). On code-editing, global renaming, and bugfix-rewrite workloads, this lifts speculative throughput by **+12%–13% `tok/cycle`** (up to **+8.2%** faster decode, **zero extra RAM**, verified **100% character-identical** at `δ=0, temp=0, --verify-rows all`).
6. **Cache-Aware MoE Decode Routing (`SPLASH_CACHE_DELTA=0.3`, `SPLASH_CACHE_PREDICT=1`) & Optional Per-Layer Top-K (`SPLASH_LAYER_TOPK`)**
   In the Metal MoE routing kernel, experts already resident in unified memory receive a small logit tie-break bonus `δ` during top-8 selection while keeping final softmax/gating weights **100% unbiased** (prefill is untouched). At `δ=0.3`, decode expert hit rate reaches **93.6%**, slashing SSD reads without losing benchmark accuracy (`90/100` vs `90/100`). Set `δ=0` anytime for bit-exact upstream routing. For casual/drafting chat where maximum speed matters more than strict coding precision, optional `SPLASH_LAYER_TOPK=6` (off by default) trims the bottom-2 tail routed experts during decode only, reaching **46–55 tok/s** with **−42%** further SSD read savings (see 100-problem tradeoff in [docs/sparrow-optimizations.md](docs/sparrow-optimizations.md)).
7. **SSD-Streaming Tuning & 16GB-Calibrated Strata-Inspired Web UI (`panel/`)**
   - Tuned cycle rows (`16`), read-ahead threads (`8`), prefill chunk grouping (`2`), and decode read-ahead cap (`1`).
   - Auto-sizes `--max-memory` from macOS `reclaimable` headroom with live RAM/hit-rate/SSD monitors, streaming reasoning Chat UI, Dark/Light theme, and **English / 简体中文** toggle (English default).

---

## 6. Configuration & KV Formats

> **Tunable environment variables and customizable KV cache precision (`--kv-format` / Web Panel).**

### 6.1 Tunable Environment Variables

| Variable | Default | Description |
|---|---:|---|
| `SPLASH_CACHE_DELTA` | `0` (CLI) / `0.3` (Panel) | Logit bonus for resident experts during decode routing (`0` = exact upstream, `0.3` recommended, `>0.5` may increase repetition on long outputs). |
| `SPLASH_CACHE_PREDICT` | `0` (CLI) / `1` (Panel) | Set to `1` alongside `SPLASH_CACHE_DELTA > 0` so read-ahead prediction matches cache-aware routing. |
| `SPLASH_PREFILL_SWAP` | `1` | Stage B3 prefill-scratch ↔ decode expert-cache 1:1 memory borrowing (`0` to disable). |
| `SPLASH_THIN_KV` | `1` (`>32K`) | H1 lossless thin-KV NVMe spill (`0` to keep all KV resident, `1` to force on even `≤32K`). |
| `SPLASH_THIN_KV_ROWS` | `6` | Hot KV block cache floor rows when `SPLASH_THIN_KV` is active (`6` ≈ `162 MiB`). |
| `SPLASH_COPY_TRACK` | `2` | PM1 change-tracking copy-drafting (`0` = stock lookup, `1` = edit bridging, `2` = bridging + substitution learning; 100% bit-exact). |
| `SPLASH_LAYER_TOPK` | unset (`8`) | PM3 optional decode-only per-layer routed experts cap (e.g. `6` or `0-3:8,4-35:6,36-39:8`; lossy speed mode, keep unset for coding/reasoning). |
| `SPLASH_AHEAD_CAP` | `1` | Max decode read-ahead layers (`1` is fastest and lowest SSD wear on 16GB Macs). |
| `SPLASH_LAYER_STATS` | `0` | Set to `1` to log per-layer decode expert miss/hit statistics on shutdown. |

### 6.2 KV Cache Formats (`--kv-format` / Web Panel)

Sparrow supports customizable KV cache precision via `--kv-format` (CLI) or **Settings → KV cache format** in the Web Panel:

- **`int8` (default)**: Best balance of speed and precision across all models; with **H1 thin-KV** active, hot KV stays at ~`162 MiB` even at 96K–256K.
- **`nvfp4` (`Qwen4-35B-A3B` native 4-bit KV)**: Matches the 4-bit KV format Qwen4 was trained with (`6,400 B/tok` vs `11,040 B/tok` for `int8`, ~**1.7×** more context per GB, useful for ultra-long 128K–256K+ workloads).
- **`q4_gs32_zpf16`**: Native 4-bit KV format for `Muse Glimmer 1.5`.
- **`bf16`**: Full 16-bit precision KV cache (~2× memory vs `int8`).

---

## 7. Recommended Models

> **Tested & recommended Hugging Face checkpoints, DFlash2 draft model, and first-class Unsloth support.**

All Sparrow `1.9.2` benchmarks above were measured with the exact models below:

| Role | Model / Variant | Hugging Face Repo | Disk Size | Notes |
|---|---|---|---:|---|
| **Target Model (Tested & Recommended)** | `Qwen4-35B-A3B` **`AD-IQ2_XS`** GGUF (2 shards: `...-00001-of-00002.gguf` & `...-00002-of-00002.gguf`) | [`AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF`](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | ~22.6 GiB | Fastest decode on 16GB Macs (`28.2 tok/s` @ 16K, `37–38 tok/s` short context). Optional `mmproj-Qwen4-35B-A3B-BF16.gguf` (~861 MiB) for vision; use `--language-only` for text-only to maximize resident experts. |
| **Speculative Draft Model (Required for top speed)** | `Qwen4-35B-A3B-DFlash2` | [`incoai/Qwen4-35B-A3B-DFlash2`](https://huggingface.co/incoai/Qwen4-35B-A3B-DFlash2) | ~754 MiB | Auto-selected when using `--model`, or download locally and pass via `--draft-model`. |
| **Unsloth Models (First-Class Support)** | `Qwen4-35B-A3B` GGUF (`UD-IQ2_XXS`, `UD-IQ2_XS`, `UD-Q2_K_XL`, `UD-Q4_K_M`, etc.), plus `Qwen3.6-35B-A3B`, `Qwen3.8-27B`, `Inkling-2-Mini`, and `Mistral 5 Nano` | [`unsloth/Qwen4-35B-A3B-GGUF`](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | varies | Full native support for Unsloth GGUF (`UD-IQ1_S` through `UD-Q8_K_XL`), MLX, and NVFP4 checkpoints; works out-of-the-box with `--model unsloth/Qwen4-35B-A3B-GGUF:<VARIANT>` and auto-selects the matching DFlash2 draft. |

- **Tip**: Leave `--expert-file-cache` **off** on 16GB Macs — under active macOS swap, direct uncached reads (`F_NOCACHE`) outperformed OS page cache (`27.56` vs `22.99 tok/s`).

---

## 8. Upstream Sync Policy

> **How Sparrow tracks `paperniuk/splash` (`1.9.x-m1`) releases with clean diffs and regression checks.**

Sparrow tracks **[paperniuk/splash](https://github.com/paperniuk/splash)** (`1.9.x-m1` tags, which mirror official `incoai/splash` releases while adding Apple7/8 M1/M2 Metal kernels) and maintains Sparrow's 16GB optimizations as a clean, auditable patch ([patches/sparrow-1.9.3-m1.patch](patches/sparrow-1.9.3-m1.patch)). When a new `1.9.x-m1` version ships:

1. Automated weekly workflow checks `paperniuk/splash` releases and opens a tracking issue.
2. Sparrow rebases/merges its 26-file optimization patch onto the latest `1.9.x-m1` tag, compiles the universal M1–M6 binary, re-verifies `temperature=0` bit-exactness (`--verify-rows all`) and 16GB M3 benchmarks, and publishes the updated `Sparrow.dmg` & CLI tarball.

---

## 9. License & Acknowledgments

> **Apache License 2.0 and credits to the open-source projects, researchers, and benchmark communities behind Sparrow.**

Sparrow is licensed under the **[Apache License 2.0](LICENSE)** (see [NOTICE](NOTICE) and [THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES)). We deeply appreciate the open-source projects and researchers whose code, benchmarks, and architectural insights made Sparrow possible:

- **[incoai/splash](https://github.com/incoai/splash)** *(Apache 2.0)* — The core inference engine, Metal 4 / MPP kernels, ARC `SlotRecycler`, SSD-streamed `ExpertStore`, and [DFlash2](https://huggingface.co/incoai/Qwen4-35B-A3B-DFlash2) speculative decoding integration.
- **[paperniuk/splash](https://github.com/paperniuk/splash)** *(Apache 2.0)* — Native Apple7/8 (M1/M2) `simdgroup_matrix` / register-tile Metal kernels and `1.9.x-m1` upstream port enabling unified M1–M6 support in Sparrow.
- **[ashhart/HKV (HorizonKV)](https://github.com/ashhart/HKV)** *(MIT)* — Inspired **H1 (`SPLASH_THIN_KV`)** compact O(1) GPU KV working-set spilling to NVMe for `Qwen4-35B-A3B` (reclaiming ~750+ MiB for MoE experts and unlocking 256K context) and **H2** persistent cold NVMe session workflows (`--persistent-cache`).
- **[0xbyt4/permalloy](https://github.com/0xbyt4/permalloy)** *(MIT)* — Inspired **PM1 (`SPLASH_COPY_TRACK`)** change-tracking & substitution-learning copy-drafting (`src/copy.zig`) and **PM3 (`SPLASH_LAYER_TOPK`)** optional decode-only per-layer MoE Top-K pruning (`PERMALLOY_LAYER_PICKS`).
- **[IPADS-SAI/Mobiinfer-Android](https://github.com/IPADS-SAI/Mobiinfer-Android)** — Inspired **Stage B3 (`SPLASH_PREFILL_SWAP`)** prefill↔decode memory borrowing (reclaiming prefill-only buffers for decode expert slots, inspired by [PR #92](https://github.com/IPADS-SAI/Mobiinfer-Android/pull/92)), as well as our cross-layer decode prefetch capping (`SPLASH_AHEAD_CAP`) and per-layer miss diagnostics (`SPLASH_LAYER_STATS`).
- **[Layr-Labs/mlxfast-qwen4-35b-a3b-engine](https://github.com/Layr-Labs/mlxfast-qwen4-35b-a3b-engine)** *(Yukon Qwen4-35B-A3B benchmark community, e.g. [#1100](https://github.com/Layr-Labs/mlxfast-qwen4-35b-a3b-engine/pull/1100), [#1123](https://github.com/Layr-Labs/mlxfast-qwen4-35b-a3b-engine/pull/1123), [#1148](https://github.com/Layr-Labs/mlxfast-qwen4-35b-a3b-engine/pull/1148), [#1162](https://github.com/Layr-Labs/mlxfast-qwen4-35b-a3b-engine/pull/1162))* — Inspired workspace/scratch memory reuse, KV reservation auditing (leading to **Stage B2** spill-reserve reclamation), and strict `temperature=0` bit-exactness verification discipline.
- **[beamivalice/sushi](https://github.com/beamivalice/sushi) (`--expert-cache-bias`)** — Inspired our **cache-aware MoE decode routing (`SPLASH_CACHE_DELTA` / `SPLASH_CACHE_PREDICT`)**, adding a small selection-time logit bonus for experts already resident in unified memory while keeping selected weights unbiased.
- **[erfanzar/inferrax](https://github.com/erfanzar/inferrax)** — Informed our comparative auditing of hard expert-cache ceilings, SLRU vs. ARC cache eviction, DFlash2 adaptive verification width, and deferred speculative rollback.
- **[raullenchai/Rapid-MLX](https://github.com/raullenchai/Rapid-MLX)** *(Apache 2.0)* — Inspired Sparrow's one-click DeepSeek Harness (`dsh 0.2+` Cordis patch) & multi-agent setup (`panel/agents.py`), RAM-tiered onboarding presets, pre-release multi-protocol tool-calling smoke tests (`dev/smoke_agents.py`), and hybrid GDN/full-attention prefix-cache audit notes.
- **Strata** — Visual design inspiration for Sparrow's standalone bilingual Web Control & Chat Panel (`panel/`).
- **Model & Quantization Ecosystem** — **Qwen Team** ([`Qwen/Qwen4-35B-A3B`](https://huggingface.co/Qwen/Qwen4-35B-A3B)), **AtomicChat** ([`AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF`](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF)), **Inco / RadixArk / z-lab** ([`incoai/Qwen4-35B-A3B-DFlash2`](https://huggingface.co/incoai/Qwen4-35B-A3B-DFlash2)), and **Unsloth**.
