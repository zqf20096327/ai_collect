<div align="center">

![Maya Strix Halo + Dual RX 7900 XT](docs/hero-banner.svg)

# Maya Strix Halo + Dual RX 7900 XT

**Configuration recipe, dual-corpus benchmarks, and RDNA3 engine fork for running DeepSeek-V4.1-Flash-1214 (512K · EXL3 2.5 bpw) on a 128 GB mini-PC + dual OCuLink RX 7900 XT**

[English](README.md) | [简体中文](README_ZH.md) · [Changelog](CHANGELOG.md) · [Full Benchmarks](docs/BENCHMARKS.md) · [Hardware & OCuLink Guide](docs/HARDWARE-SETUP.md) · [Scope & Dead-Ends](docs/DEAD-ENDS.md) · [Engine Fork](https://github.com/zyYuc/project-maya/tree/strix-halo-xt)

![ROCm](https://img.shields.io/badge/ROCm-10.2.0-ED1C24?style=flat-square&logo=amd&logoColor=white)
![Prefill](https://img.shields.io/badge/120K%20Prefill-1%2C724%20tok%2Fs-256D67?style=flat-square)
![Decode](https://img.shields.io/badge/60K%20Decode-107.3%20tok%2Fs-2F5485?style=flat-square)
![Needles](https://img.shields.io/badge/5--Needle%20Recall-50%2F50%20(100%25)-256D67?style=flat-square)
![Context](https://img.shields.io/badge/Context-512K%20EXL3--2.5bpw-645E56?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-B87D2B?style=flat-square)

</div>

Reproducible [**Project Maya**](https://github.com/mw00/project-maya) (`ROCm 10.2.0`) configuration, benchmarks, and host power/thermal policy for **FEVM FAEX1 (AMD Ryzen AI Max+ 395, 128 GB LPDDR5x) + 2× RX 7900 XT 20 GB (OCuLink PCIe 4.0 ×4) + Radeon 8060S (110 GB resident helper pool)** running **DeepSeek-V4.1-Flash-1214 EXL3-2.5 bpw**.

- **Standard long-context (repeating blocks, 8-gram uniq `0.038–0.179`)**: **`1,724 tok/s`** warm prefill / **`104.5 tok/s`** decode at 120K (`no_turbo`, `reused=0`); **`107.3 tok/s`** cold decode at 60K
- **High-uniqueness real codebase (8-gram uniq `0.940–0.979`)**: **`1,504–1,522 tok/s`** prefill / **`84–86 tok/s`** decode at 120K while streaming **32,795 experts (107–112 GB)** from NVMe
- **Recall & quality**: **50/50 (100%)** multi-needle recall across all 5K–120K runs; **Turbo 2.0 Balanced (`b6_p4`)** gains **`+12.9%`** decode (`ΔPPL +0.030%`, `Mean KL 0.0040`); **Turbo 2.0 Max (`b3_p2`)** reaches **`+25.4%`** (`+37.8%` on `zh_reason`)
- **Latest release (`e2242689`)**: Adds lossless **`DS4_CHUNK_ALIAS=1`** (`632 MiB/GPU` VRAM saved, borrow slots `17→14`, `-2.80%` cold 8K/20K/60K prefill, 100% exact token match) + upstream PR `#2414` + 6 stability ports — see [**CHANGELOG.md**](CHANGELOG.md) for the complete version-by-version history

---

## 1. Standard Long-Context Scaling (5K–120K)

Repeating numbered engineering blocks (token 8-gram uniqueness `0.038–0.179`), forced `reused=0`, with 5 random checkpoints inserted at `5% / 25% / 50% / 75% / 95%`. Measured on `maya-ds4 @ 5c7e2934`, ROCm `10.2.0`, `thinking off`, `temperature=0`. Raw data: [`bench/showcase-20261229.json`](bench/showcase-20261229.json).

![DeepSeek-V4.1-Flash-1214 Standard Long-Context Benchmark](docs/benchmark-standard-long.svg)

| Context (tokens) | Cold Prefill (tok/s) | Warm Prefill (tok/s) | Disk Read C/W (GB) | Cold Decode (tok/s) | Warm Decode (tok/s) | 5-Needle (C/W) |
|---|---:|---:|---:|---:|---:|---:|
| **5K** (5,120) | 579.52 | **690.36** | 26.01 / 18.87 | 68.74 | **95.38** | **5/5** · **5/5** |
| **8K** (8,192) | 888.55 | **950.89** | 21.53 / 18.45 | 96.97 | **105.78** | **5/5** · **5/5** |
| **20K** (20,480) | 1,334.75 | **1,342.60** | 25.12 / 24.65 | **106.71** | 104.21 | **5/5** · **5/5** |
| **60K** (61,440) | 1,711.86 | **1,713.20** | 40.03 / 35.85 | **107.32** | 98.06 | **5/5** · **5/5** |
| **120K** (122,880) | 1,713.26 | **1,723.58** | 33.20 / 34.99 | 103.20 | **104.47** | **5/5** · **5/5** |

> **Methodology**: Cold = first prefill after `drop_caches`; Warm = full re-read (`cold=1, reused=0`, zero KV cache reuse) after a 20s idle settle pass (`DS4_SETTLE_POOL`) promotes hot experts into VRAM and the 8060S pool.

---

## 2. High-Uniqueness Real Codebase Stress Test

Deduplicated source code and technical documentation (`8-gram uniqueness 0.940–0.979`). At 120K, each pass streams **32,795 experts (~112 GB from NVMe)** with `reused=0`.

![DeepSeek-V4.1-Flash-1214 Real Codebase Stress Test](docs/benchmark-real-code.svg)

| Context (tokens) | 8-gram Uniq | Cold Prefill (tok/s) | Warm Prefill (tok/s) | Disk Read C/W (GB) | Experts (Cold) | Cold Decode (tok/s) | Warm Decode (tok/s) | 5-Needle (C/W) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **5K** (5,120) | 0.979 | 556.06 | **651.13** | 27.84 / 20.84 | 3,120 | 60.68 | **88.08** | **5/5** · **5/5** |
| **8K** (8,192) | 0.940 | 788.02 | **867.18** | 26.01 / 23.10 | 3,752 | 78.01 | **87.60** | **5/5** · **5/5** |
| **20K** (20,480) | 0.977 | 1,039.70 | **1,056.09** | 40.19 / 36.15 | 7,363 | 87.43 | **98.87** | **5/5** · **5/5** |
| **60K** (61,440) | 0.972 | **1,488.35** | 1,409.50 | 71.67 / 70.81 | 16,967 | 77.03 | **77.74** | **5/5** · **5/5** |
| **120K** (122,880) | 0.950 | 1,503.70 | **1,522.44** | 111.85 / 107.13 | 32,795 | 84.26 | **85.88** | **5/5** · **5/5** |

---

## 3. Turbo Mode Pareto Frontier: Speed vs Quality

Same `ROCm 10.2.0` binary. Speed: 3 domains (`all6` / `code_gen` / `zh_reason`) × 512 tokens (`T=0`). Quality: 4-domain **4,347-token** corpus (`DS4_PPL_STEP=1`, `--dspark off`) measured against the lossless `no_turbo` baseline.

![Turbo Mode Pareto Frontier](docs/benchmark-turbo-pareto.svg)

| Mode | Weighted | Gain | ms/round | `all6` | `code_gen` | `zh_reason` | PPL (`ΔPPL`) | Top-1 | Mean KL | Note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| **No Turbo** | 59.00 tok/s | 0.0% | 49.03 | 59.44 | 64.67 | 53.86 | 3.2455 (`+0.000%`) | **100.00%** | **0.0000** | Lossless baseline |
| **Turbo 1.0** (`0.12 / rank≥3`) | 67.91 tok/s | +15.1% | 41.12 | 66.05 | 71.72 | 66.27 | 3.2813 (`+1.105%`) | 95.40% | 0.0125 | Weight threshold |
| **★ Turbo 2.0 `b6_p4`** | **66.63 tok/s** | **+12.9%** | 42.14 | 66.29 | 71.07 | 63.01 | **3.2465 (`+0.030%`)** | **97.40%** | **0.0040** | Recommended default |
| **Turbo 2.0 `b3_p2`** | **74.00 tok/s** | **+25.4%** | **35.85** | **69.90** | **78.37** | **74.22** | 3.2868 (`+1.274%`) | 95.12% | 0.0147 | Max throughput |

- **Prefill (`FAST7` vs `DS4_PROMPT_FAST=1`)**: `FAST7` measures `Mean KL = 0.0063` (`ΔPPL +0.053%`, `Top-1 96.0%`, 1,024 tok) vs `Mean KL = 0.1992` (`ΔPPL +1.766%`, 5,426 tok) for full `DS4_PROMPT_FAST=1` (**`31.7×`** lower shift).
- Full Phase-B raw long-context numbers and methodology are documented in [`docs/BENCHMARKS.md`](docs/BENCHMARKS.md).

---

## 4. Optimization Journey (`70725c61 → e2242689`)

From stock `v1.2.21` (`70725c61`, ROCm `7.2.4`) to the active build (`e2242689`, ROCm `10.2.0`), every optimization was validated on-device and rejected if it failed to improve real throughput or quality. Full release notes and every ported upstream PR are tracked in [**`CHANGELOG.md`**](CHANGELOG.md).

![Optimization Journey and Verified Gains](docs/benchmark-evolution.svg)

### Key Active Optimizations
- **Heterogeneous dispatch & idle settle**: `DS4_HELPER=2` (110 GB Radeon 8060S pool), `DS4_AR2=2` (`#1936`), `DS4_SETTLE_POOL=1`, and DSpark speculative decoding (`--dspark-conf 0.35`).
- **V2 RDNA3 EXL3 kernels (`PR #2211`)**: `DS4_PREROT_DOWN=1` + `DS4_FUSED_MOE_ACC=1` + `DS4_EXL3_WIN_PREROT=1` + `DS4_LIGHT_BATCH=1` (60K prefill `-5.94%`, 20K `-4.60%`).
- **Off-pool CPU offload (`PR #2204`)**: `DS4_PROMPT_CPU_LIGHT=4` routes small cold experts to Zen 5 AVX-512 `VBMI2` (`#1901`), cutting `56–304` tok follow-up latency by **`-23.47%`** and expert transfers by **`-55.78%`**.
- **Sliced NVMe IO (`PR #2364`)**: `DS4_READ_SLICE=1` splits contiguous EXL3 expert reads into 1 MiB parallel tasks (8K prefill **`-10.1% / -10.6%`**, `KL=0`).
- **Lossless chunk scratch aliasing (`e2242689`)**: `DS4_CHUNK_ALIAS=1` reuses 4 disjoint stage scratch pools while keeping Engram `eg_rows` dedicated (`632 MiB/GPU` saved, borrow slots `17→14`, `-2.80%` cold 8K/20K/60K prefill, `3/3` exact token match) + upstream `PR #2414` + 6 stability ports.
- **Short follow-ups & split sampling**: `DS4_SHORT_MARK=1` (`PR #2365`, 2–7 tok restore **`-21.85%`**, `KL=0`) + `DS4_MK_SPLIT_SAMPLE=1`.
- **Host power & thermal policy**: `CPU 3.6 GHz + balance_power`, `8060S auto`, `90 W / 88 °C`, dual 7900 XT `-60 mV` (saves `~20 W`, cools CPU by **`8.1 °C`**, boosts 8060S clock by **`+81 MHz`**).

Directions that showed no net gain or hit hardware limits on this rig are documented in [`docs/DEAD-ENDS.md`](docs/DEAD-ENDS.md).

---

## Hardware & Software Stack

Full hardware models, PCI SubIDs, OCuLink stability fixes, GRUB flags, EC fan control, and thermal paste/pad notes are in [`docs/HARDWARE-SETUP.md`](docs/HARDWARE-SETUP.md).

| Component | Exact Model & Topology |
|---|---|
| Host / CPU | **FEVM FAEX1** (BIOS `V1.06`) · AMD Ryzen AI Max+ 395 (`16C/32T`, `3.6 GHz + balance_power`) |
| Unified Memory | 128 GB LPDDR5x (`124 GiB` visible, `~229 GB/s` measured, zero Swap / zram) |
| Discrete GPU 0 (`card0`) | **Vastarmor RX 7900 XT 20 GB** (`1efe:001d`, `257 W`) ← side native OCuLink (`00:02.5`) + **Minisforum DEG1** |
| Discrete GPU 1 (`card1`) | **Sapphire RX 7900 XT 20 GB** (`1da2:471e`, `265 W`) ← bottom M.2-to-OCuLink (`00:03.1`) + **ADT-K43SG** |
| iGPU Helper Pool | Radeon 8060S (`gfx1151`, DPM `auto`), 110 GB resident expert pool (~9,853 experts) |
| PSU / Storage | 1200W external ATX PSU (separate 8-pin cables) · WD/SanDisk **PC SN740 1 TB NVMe** (`00:03.2`) |
| Model Pack | `DeepSeek-V4.1-Flash-1214 EXL3-2.5-derisked` (`--mmap-experts on`, `--max-context 524288`) |
| OS / Stack | Ubuntu 26.04.1 LTS · Linux **`7.0.0-38-generic`** (in-tree `amdgpu`) · `libdrm 2.4.134` · `Mesa 26.2.4` · **ROCm `10.2.0`** (HIP `7.17` / LLVM `24`) |

---

## Repository Layout

```text
CHANGELOG.md                            # Release history, ported PRs & speedups (ZH: CHANGELOG_ZH.md)
config/server.template.json             # Sanitized launch flags & full DS4_* env template
host-policy/strix-host-policy.sh        # FEVM FAEX1 + dual RX 7900 XT power/fan policy
host-policy/faex1-oculink-lock.sh       # OCuLink PCIe 4.0/3.0 link lock & ASPM/audio keepalive
host-policy/faex1-oculink-lock.service  # Boot-time systemd unit template for OCuLink lock
host-policy/99-strix-halo.grub.example  # GRUB kernel parameters & modprobe example
scripts/render_charts.py                # Re-render all 4 English SVG charts + hero banner
scripts/push-maya-fork.sh               # Privacy scan & push helper for the engine fork
docs/HARDWARE-SETUP.md                  # Hardware, OCuLink fixes & thermal guide (ZH: HARDWARE-SETUP_ZH.md)
docs/BENCHMARKS.md                      # Methodology & Phase-B raw long-context table (ZH: BENCHMARKS_ZH.md)
docs/DEAD-ENDS.md                       # Hardware scope & rejected directions (ZH: DEAD-ENDS_ZH.md)
docs/hero-banner.svg                    # Vector hero banner (2x Retina PNG: docs/social-preview.png)
docs/benchmark-*.svg                    # 4 vector benchmark & optimization journey charts
bench/                                  # 9 sanitized raw benchmark JSON files
```

Re-render all charts and hero banner from JSON:

```bash
python3 scripts/render_charts.py
```

---

## Upstream PRs ([`mw00/project-maya`](https://github.com/mw00/project-maya))

| PR | Summary | Status |
|---|---|---|
| [#2078](https://github.com/mw00/project-maya/pull/2078) | RDNA3 WMMA dense prefill (`gemm_rows`) + `K2=6/8` zero-LDS | **Merged (`v1.2.37`)** |
| [#2364](https://github.com/mw00/project-maya/pull/2364) | `MAYA_DS4_READ_SLICE` (1 MiB parallel NVMe read slicing) | `OPEN / MERGEABLE` |
| [#2365](https://github.com/mw00/project-maya/pull/2365) | `MAYA_DS4_SHORT_MARK` (2–7 tok single-window checkpoint) | `OPEN / MERGEABLE` |
| [#2211](https://github.com/mw00/project-maya/pull/2211) | HIP RDNA3 `PREROT_DOWN` / `FUSED_MOE_ACC` / `WIN_PREROT` / `SetArgs::eptr` | `OPEN / CONFLICTING` |
| [#2204](https://github.com/mw00/project-maya/pull/2204) | `MAYA_DS4_PROMPT_CPU_LIGHT` (off-pool light prompt experts on CPU) | `OPEN / CONFLICTING` |
| [#2081](https://github.com/mw00/project-maya/pull/2081) | `DS4_ATTN_WIN_MMA` (HIP split-K decode window attention) | `OPEN / CONFLICTING` |

---

## License & Credits

- Configs, scripts, benchmark data, charts, and documentation in this repository are released under the **MIT License**.
- The engine fork is based on [`mw00/project-maya`](https://github.com/mw00/project-maya) (root and `src/ds4/` under MIT; see upstream terms for `src/qwen4moe/`).
- Thanks to the `mw00/project-maya` maintainers, community contributors (including [`pepuscz/strix-halo-llm`](https://github.com/pepuscz/strix-halo-llm)), and the DeepSeek and ROCm communities.
