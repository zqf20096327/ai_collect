# KroQ — Kronecker-Fisher Trellis Quantization (`KRQ1` / `KRZ1`)

**Clean-room Apache-2.0 · Fractional `1/8` & `1/16` bpw Trellis Format · C11 + Intel Xe2 + NVIDIA CUDA · 334 Lean 4 Formal Proofs**

KroQ is a standalone, open-specification weight quantization format and reference implementation for Large Language Models built on **2-sided Kronecker-Fisher calibration**, **Hadamard incoherence rotation (`H_128`/`H_16`)**, **fractional-rate circular trellis coding (`1.5..6.0 bpw`)**, **zero-SLM `0x3600` INT8 weight transcoding**, **`KRZ1` Zipf-MCKP vocabulary compression**, and **`+0 B` Forward-KL scale healing**.

Every core arithmetic, bit-packing, rotation, and alignment invariant is verified by **both** a portable C11 reference codec (`10/10` SHA-256 golden vectors, `0-ULP`) and **334 machine-checked Lean 4 theorems** (`0 sorry`, `0 admit`, `0 native_decide`, zero external Lean dependencies).

---

## Why KroQ? Honest Comparison Across Formats

| Capability | **KroQ v1.0 (`KRQ1`/`KRZ1`)** | **EXL3 (`mul1`)** | **GGUF (`K-quants` / `IQ`)** | **AWQ / GPTQ (`W4A16`)** | **MXFP4 / NVFP4** |
|---|---|---|---|---|---|
| **Bit-rate granularity** | `1/8 bpw` default (`1/16 bpw` spec, `1.5..6.0`) | Fine fractional per-layer | Discrete preset tiers | Fixed `4 bpw` (mostly) | Fixed `4.25` / `4.5 bpw` |
| **Container** | Standard `.safetensors` + 48 B fail-closed headers | `.safetensors` | Single `.gguf` binary | `.safetensors` | `.safetensors` |
| **Zero-SLM INT8 matrix-engine path** | Yes (`0x3600` folded bias, `0` clamp, `0 B` SLM) | FP16 / custom MMA | Quantized dot kernels | Dequant to FP16 | Native HW FP4 (Blackwell) |
| **Zipf-tiered vocab / `lm_head`** | Built-in (`KRZ1`, O(1) 64-row prefix) | Separate head bpw | Separate `output.weight` quant | Usually FP16/BF16 | Usually BF16 |
| **2-sided Fisher + `+0 B` Forward-KL heal** | Yes (folds into existing FP16 scales) | H-weighted LDLQ (no post-heal) | Imatrix importance | Input activation scaling | Microscaling block exp |
| **Formal verification** | **334 Lean 4 theorems** (`0 sorry`) + C11 golden vectors | Test suite | Test suite | Test suite | Hardware spec |
| **License** | **Apache-2.0** (clean-room) | MIT | MIT | MIT / Apache-2.0 | Open spec |
| **Current limitations (honest)** | New ecosystem (`xe-serve` reference runtime + standalone C11/Xe2/CUDA kernels here); Qwen4 MoE runtime speed currently trails EXL3; 30B/35B healed runs still pending | Mature NVIDIA/Xe2 runtime; fastest measured MoE decode in our Qwen4 matrix | Broadest CPU/GPU/mobile runtime ecosystem | Mature vLLM/TRT-LLM support; lower quality below 4 bpw | Needs native FP4 silicon for peak speed; higher KL at ~4.25 bpw |

---

## 5-Minute Quick Start (CPU-Only, Zero GPU Required)

```bash
# 1. Install the standalone Python package (kroq-quant, kroq-inspect, kroq-verify)
python3 -m pip install -e ".[dev]"

# 2. Run the full 8-gate offline verification suite
#    (C11 ASan/UBSan, C++20 0-ULP round-trip, CUDA C++17 host emu, pytest,
#     eval self-test, Xe2 ocloc 0-spill [if installed], Lean 4 proofs, hygiene)
make verify

# 3. Quantize, inspect, and 0-ULP verify a synthetic checkpoint end-to-end
kroq-quant --synthetic-smoke --tier iso-zipf --output /tmp/kroq_smoke
kroq-inspect /tmp/kroq_smoke/model.safetensors --strict
kroq-verify --golden-file csrc/golden_vectors.json \
            --checkpoint /tmp/kroq_smoke/model.safetensors --strict

# 4. Run the minimal Python API quickstart (KRQ1 encode, 0-ULP check, 1x256 & 16x16 matvec)
python3 examples/quickstart.py
```

For full checkpoint conversion, CUDA/Xe2 compilation, and Hugging Face publishing checklists, see [`docs/CONVERSION_GUIDE.md`](docs/CONVERSION_GUIDE.md).

---

## Repository Layout

| Path | Contents |
|---|---|
| [`docs/FORMAT_SPEC.md`](docs/FORMAT_SPEC.md) | Normative `KRQ1`/`KRZ1` binary & `.safetensors` specification, `cubic_warp`, `0x3600`, `0x4B400000`, `16×16` `_tensor_core_perm`, SHA-256 golden vectors |
| [`docs/CALIBRATION_GUIDE.md`](docs/CALIBRATION_GUIDE.md) | 2-sided Kronecker-Fisher (`H_x` & fail-closed `D_y`), Lever F, `1/8 bpw` MCKP, Zipf-MCKP, `+0 B` Forward-KL healing |
| [`docs/CONVERSION_GUIDE.md`](docs/CONVERSION_GUIDE.md) | Installation, `kroq-quant`/`inspect`/`verify` usage, C11/C++20/CUDA/Xe2 build commands, disk verification |
| [`docs/EVALUATION_METHODOLOGY.md`](docs/EVALUATION_METHODOLOGY.md) | Anti-KLD-only protocol: `sealed6` FP64 KL, paired downstream testing, cross-mode prefill parity gate, honest accounting |
| [`csrc/`](csrc/) | Portable C11 reference codec (`kroq_ref.{h,c}`), conformance suite (`test_kroq_ref.c`), golden vectors, C++20 verifier (`kroq_verify_cpp20.cpp`), CUDA Viterbi encoder (`kroq_trellis_cuda.cu`) |
| [`python/kroq/`](python/kroq/) | Pip-installable pure-Python/NumPy codec, quantizer, MCKP allocator, Forward-KL healer, and CLIs (`kroq-quant`, `kroq-inspect`, `kroq-verify`) |
| [`kernels/xe2/`](kernels/xe2/) | Intel Arc Battlemage Xe2 OpenCL 3.0 kernels (`kroq_decode.cl` 14 kernels, `kroq_prefill.cl` 11 kernels) — `0 B` spill, `0` FP64 on `bmg_g31` & `bmg_g21` |
| [`kernels/cuda/`](kernels/cuda/) | NVIDIA CUDA SM75–SM120 decode/prefill kernels (`kroq_cuda.cu`: warp-shuffle, `prmt`+`dp4a`, `0x3600` `hfma2`, `IMMA.16832.S8.S8`) + C++17 host emulator (`test_cuda_emu.cpp`) |
| [`proofs/`](proofs/) | **334 machine-checked Lean 4.37.1 theorems** across 5 core-only modules (`0 sorry`, `0 admit`, `0 native_decide`, `0` external libs) |
| [`eval/`](eval/) | Zero-dependency Python downstream evaluation harness (MMLU, ARC-C, GSM8K, `bubblewrap`-sandboxed HumanEval, Wilson 95% CI, exact paired McNemar `p`) |
| [`benchmarks/`](benchmarks/) | All measured quality, downstream, speed, and parity receipts (`benchmarks/BENCHMARKS.md` + `benchmarks/receipts/*.json`) |
| [`examples/`](examples/) | Runnable quickstart (`quickstart.py`) and Python → C++20 `linear`/`zipf` round-trip verifier (`verify_cpp20_roundtrip.py`) |

---

## Core Technical Design (Code ↔ Proof Map)

| Innovation | What It Does | Implementation | Formal Proof (`Lean 4`) |
|---|---|---|---|
| **Fractional `1/8` & `1/16` bpw Bresenham Grid** | Periodicity-8 `mask16` allocates exact per-layer rates across `57` standard rungs (`1.5..5.0 bpw`, extended to `6.0`) with `+0 B` 1-byte wire descriptor | [`csrc/kroq_ref.c`](csrc/kroq_ref.c), [`python/kroq/format.py`](python/kroq/format.py) | [`FracRateAndNVMe.lean`](proofs/FracRateAndNVMe.lean) (`21` theorems) |
| **Zero-SLM `0x3600` FP16 → INT8** | Folded binary16 bias (`0x3600 = 0.375h`) maps all `1,021` `mul1` `bsum` outputs strictly into `[0x3581, 0x367F]` (`[-127, +127]`): `0 B` SLM, `0` barriers, `0` clamps | [`csrc/kroq_ref.c`](csrc/kroq_ref.c), [`kernels/xe2/kroq_decode.cl`](kernels/xe2/kroq_decode.cl), [`kernels/cuda/kroq_cuda.cu`](kernels/cuda/kroq_cuda.cu) | [`XeTrellisV4ZeroClamp.lean`](proofs/XeTrellisV4ZeroClamp.lean) (`37` theorems, exhaustive `decide`) |
| **FP32 `0x4B400000` Magic-Bias `A8` / `k8v4`** | Even-binade bias (`1.5 × 2²³`) gives branchless IEEE RNE INT8/INT4 packing (and formally refutes `0x4B000000` at `q = -1`) | [`csrc/kroq_ref.c`](csrc/kroq_ref.c), [`kernels/xe2/kroq_prefill.cl`](kernels/xe2/kroq_prefill.cl) | [`FP32MagicBias.lean`](proofs/FP32MagicBias.lean) (`25` theorems) |
| **2-Sided `H_128`/`H_16` + Rotated LoRA Fusion** | Orthonormal Sylvester Hadamard transforms flatten outliers and fuse pre-rotated LoRA adapters with zero extra activation rotations | [`python/kroq/codec.py`](python/kroq/codec.py) | [`LoRAFusion.lean`](proofs/LoRAFusion.lean) (`42` theorems) |
| **2-Sided Kronecker-Fisher + `+0 B` Scale Fold** | Pairs `H_x` with fail-closed backward Fisher `D_y`; folds healed row scales into existing FP16 `svh`/`g_scale` (`heal_bytes_added == 0`) | [`python/kroq/quant.py`](python/kroq/quant.py), [`python/kroq/healer.py`](python/kroq/healer.py) | [`XeFITQ_Unified_Proof.lean`](proofs/XeFITQ_Unified_Proof.lean) (`209` theorems) |
| **`4 KiB` NVMe `io_uring` MoE Slabs** | Separates RAM-pinned metadata from raw expert payloads so `raw_payload % 4096 == 0` across all `57` rates (`0 B` `O_DIRECT` pad waste) | [`python/kroq/format.py`](python/kroq/format.py) | [`FracRateAndNVMe.lean`](proofs/FracRateAndNVMe.lean) |

---

## Measured Results Snapshot (Receipt-Backed)

All figures below come verbatim from JSON receipts in [`benchmarks/receipts/`](benchmarks/receipts/). Full tables, Wilson 95% CIs, paired McNemar `b/c/p` statistics, and caveats are in [`benchmarks/BENCHMARKS.md`](benchmarks/BENCHMARKS.md).

### 1. `LFM3-1.7B` — 6-Domain `sealed6` Pareto, Speed & Complete 4/4 Downstream Parity

- **Matched linear-body Pareto (`24/24` domain wins vs `EXL3-mul1 (KF-calib)`):** Across all four matched linear rates (`4.0`, `3.0`, `2.5`, `2.0 bpw` × 6 domains, `49,104` scored tokens, exact FP64 forward KL), KroQ-v1 beats `EXL3-mul1 (KF-calib)` in every domain (`-21.3%` at `4.0`, `-17.8%` at `3.0`, `-25.2%` at `2.5`, `-24.6%` at `2.0`).
- **Dual Forward-KL heal (`+0 B`):** Cuts `sealed6` macro KL from `171.44 → 155.90 mnat` (`-9.1%`) at `2.5 bpw` and `353.33 → 295.19 mnat` (`-16.5%`) at `2.0 bpw` with zero bytes added.
- **Iso-total-bytes `KRZ1` Zipf-MCKP win:** Compressing the `524.3 MB` tied BF16 embedding and reinvesting those bytes into the linear body lets **`KroQ-v1 2.0 bpw + Zipf-MCKP`** (`0.8308 GiB` total, `4.145` linear `eff_bpw`) achieve **`20.68 mnat`** — **`-94.7%`** lower KL than `EXL3-mul1 (KF-calib) 2.0` (`391.30 mnat` at `0.8322* GiB`), and **`-22.7%`** lower KL than `EXL3-mul1 (KF-calib) 4.0` (`26.75 mnat` at `1.1742* GiB`, `29.2%` larger).

| `LFM3-1.7B` Checkpoint | Total Size | Linear `eff_bpw` | `sealed6` KL (`mnat`) | `1× B70` `tg512` (tok/s) | MMLU (`1,000`) | ARC-C (`500`) | GSM8K (`300`) | HumanEval (`164`) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **BF16 baseline** | `3.220 GiB` | `16.000` | `0.00` | `137.97` | `51.70%` | `68.20%` | `91.33%` | `42.68%` |
| **KroQ-v1 `4.0 bpw`** | `1.175 GiB` | `4.020` | **`21.04`** | `222.51` (`+61.3%`) | `51.50%` (NS) | `66.80%` (NS) | `90.00%` (NS) | `41.46%` (NS) |
| **KroQ-v1 `2.0 + Zipf`** | **`0.831 GiB`** | `4.145` | **`20.68`** | **`233.38`** (`+69.2%`) | **`51.80%`** (NS) | **`67.80%`** (NS) | **`90.67%`** (NS) | **`42.68%`** (NS) |
| **KroQ-v1 `3.0 bpw`** | `1.004 GiB` | `3.018` | **`82.03`** | `242.66` (`+75.9%`) | `52.90%` (NS) | `65.00%` (NS) | `88.33%` (NS) | `70.73%*` |
| **KroQ-v1 `2.5 bpw`** | `0.919 GiB` | `2.517` | **`155.90`** | `245.98` (`+78.3%`) | `49.70%` (NS) | `61.40%` (`p=4.4e-4`) | `89.33%` (NS) | `60.98%*` |
| **KroQ-v1 `2.0 bpw`** | `0.833 GiB` | `2.016` | **`295.19`** | `250.49` (`+81.6%`) | `TBD` | `TBD` | `TBD` | `TBD` |

- `NS` = statistically indistinguishable from BF16 by exact paired two-sided McNemar test (`p >= 0.05`); `KroQ-v1 2.0 + Zipf` achieves `p >= 0.81` across all 4 tasks at `3.88×` smaller total size than BF16.
- `*` Under the shared `max_tokens = 1024` cap, BF16 truncates `126/164` HumanEval completions while `3.0` / `2.5 bpw` emit shorter completions (`35` / `38` truncations); this is a truncation-regime artifact rather than a coding-ability gain (see [`benchmarks/BENCHMARKS.md` §3.2](benchmarks/BENCHMARKS.md#32-full-tier-sweep-40-30-25-20--zipf)).
- **Determinism (`WHOLE` parity):** `5/5` LFM3 tiers pass `20/20` prompts (`max_tokens = 512`) with **`0` token differences across `51,200` tokens** (`graph == graph == eager`).

### 2. `Qwen4-35B-A3B` (MoE) — Unhealed Uniform Baseline vs `EXL3 4.17`

| Checkpoint (`1×` / `2×` Pro B70) | Disk (`GiB`) | 1× VRAM (`GiB`) | 6-Domain PPL (ΔNLL vs EXL3) | 1× `pp2048` | 1× `tg128` | 2× tp2 `tg128` | 2× tp2 `C16` |
|---|---:|---:|---|---:|---:|---:|---:|
| **`EXL3 4.17` (`mul1`)** | `19.404` | `18.48` | `2.5168` (ref) | `11,105.9` | `134.37` | `158.20` | `767.68` |
| **KroQ-v1 `4.0`** (unhealed) | `20.897` | `18.12` | `2.5267` (`+0.0039 ± 0.0079`, NS) | `6,933.2` | `113.94` | `119.80` | `408.50` |
| **KroQ-v1 `3.0`** (unhealed) | `16.984` | `14.22` | `2.5856` (`+0.0270 ± 0.0115`, worse) | `7,253.2` | `106.77` | `112.86` | `378.86` |

- **Honest status:** Even *unhealed*, KroQ `4.0` matches `EXL3 4.17` on 6-domain PPL (NS) and on ARC-C / GSM8K / HumanEval (paired NS), while using `-0.36 GiB` less active VRAM; however, `EXL3` is currently faster on MoE decode (`134.4` vs `113.9 tok/s`) and `C=16` batching (`767.7` vs `408.5 tok/s`).
- **Cross-mode prefill bug audit:** A `-5.12 pp` MMLU drop on unhealed KroQ 4.0 under default INT8 prefill was diagnosed by our 40-item same-weights probe (`6/40` flips, `max |Δlp| = 6.72` between INT8 and FP16 prefill on identical weights) as a runtime INT8 prefill kernel bug, not a format defect (see [`benchmarks/BENCHMARKS.md` §4.4](benchmarks/BENCHMARKS.md#44-cross-mode-prefill-parity-audit-identical-weights)).

### 3. Ongoing Evaluations (`TBD`, Never Extrapolated)

Tracked transparently in [`benchmarks/receipts/pending_cells.json`](benchmarks/receipts/pending_cells.json):
- `Qwen4-35B-A3B` paired 1,000-item fixed-prefill MMLU & downstream re-run + healed (`Fisher-MCKP + Dual Forward-KL + Zipf`) checkpoints.
- `Muse-Glimmer-1.5-30B` KroQ-v1 `4.0 / 3.0 bpw` quality, speed, and downstream matrix (measured `EXL3 4.0` and `FITQ 2.0 3.0` baselines are already committed in [`benchmarks/receipts/muse_exl3_baseline.json`](benchmarks/receipts/muse_exl3_baseline.json)).
- `LFM3-1.7B` plain `2.0 bpw` downstream suite and secondary `sealed6` summary stats (`med_kl`, `fidelity`, `top1`, `ΔPPL`).

---

## Prior Art & Acknowledgements

KroQ is a clean-room Apache-2.0 implementation that builds on foundational open research and OSS work — see [`PROVENANCE.md`](PROVENANCE.md) for the complete lineage table:
- **QuIP#** (Tseng et al., ICML 2024) — randomized Hadamard incoherence preprocessing.
- **QTIP** (Tseng et al., NeurIPS 2024) — compute-generated trellis-coded LLM quantization.
- **ExLlamaV3** (turboderp, MIT) — interoperable `mul1` LCG hash (`0x83DCD12D`) and `16×16` MMA tile layout (`perm_a`/`perm_i`).
- **GPTQ / LDLQ** (Frantar et al., ICLR 2023; Chee et al., NeurIPS 2023) & **FITQ** — Hessian/Fisher-weighted quantization and rate allocation.

---

## License

Licensed under the **Apache License, Version 2.0** ([`LICENSE`](LICENSE), [`NOTICE`](NOTICE)). Every source file carries an explicit `SPDX-License-Identifier: Apache-2.0` header.
