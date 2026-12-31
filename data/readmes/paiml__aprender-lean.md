# aprender-lean

![aprender-lean architecture](docs/hero.svg)

[![CI](https://github.com/paiml/aprender-lean/actions/workflows/ci.yml/badge.svg)](https://github.com/paiml/aprender-lean/actions/workflows/ci.yml)
[![Docs](https://img.shields.io/badge/docs-GitHub%20Pages-blue)](https://paiml.github.io/aprender-lean/)
[![Lean](https://img.shields.io/badge/Lean-v4.38.0--rc2-blue)](lean-toolchain)
[![Theorems](https://img.shields.io/badge/theorems-416%20kernel--checked-brightgreen)](scripts/verify.sh)
[![Coverage](https://img.shields.io/badge/axiom%20%26%20macro%20coverage-100%25-brightgreen)](scripts/verify.sh)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

Reusable, kernel-checked Lean 4 (`v4.38.0-rc2`) proof library for machine learning, numerical kernels, and systems verification across the Sovereign AI Stack.

Every numeric claim, module name, theorem count, toolchain pin, and local link in this README and in [docs/hero.svg](docs/hero.svg) is mechanically verified against the live repository by [scripts/verify_readme.sh](scripts/verify_readme.sh).

## Architecture

Two independent Lake sub-packages in one repository with distinct top-level module prefixes (`AprenderLeanCore` and `AprenderLeanMath`) so downstream projects can depend on `core/` alone without Mathlib or import both without `LEAN_PATH` shadowing:

| Package | Path | Prefix | External Dependencies | Modules | Theorems | Tactic Macros |
|---|---|---|---|---:|---:|---:|
| `«aprender-lean»` | [lakefile.toml](lakefile.toml) (`srcDir = "core"`) | `AprenderLeanCore` | None (pure Lean 4) | 43 | 355 | 3 |
| `«aprender-lean-math»` | [math/lakefile.toml](math/lakefile.toml) | `AprenderLeanMath` | `aprender-lean`, Mathlib 4.38, selective `cslib` | 10 | 61 | 4 |
| **Total** | | | **Pinned Lean `v4.38.0-rc2`** | **53** | **416** | **7** |

## Verified Module Inventory

### `core/` (`AprenderLean.Core` — zero Mathlib, builds in <2s)

| Module | Theorems | Scope |
|---|---:|---|
| [AprenderLeanCore/Shape.lean](core/AprenderLeanCore/Shape.lean) | 12 | Tensor shapes, `numElements`, `ceilDiv` tiling, head-dim & GQA divisibility, broadcast compatibility |
| [AprenderLeanCore/Quantize.lean](core/AprenderLeanCore/Quantize.lean) | 7 | `Q4_0`, `Q4_K`, `Q6_K`, `FP8` block/super-block layouts, padded capacity, byte sizes, `clampInt` |
| [AprenderLeanCore/Indexing.lean](core/AprenderLeanCore/Indexing.lean) | 6 | 2D/3D flat-index bounds, 2D `div`/`mod` recovery and injectivity, slice bounds |
| [AprenderLeanCore/Tile.lean](core/AprenderLeanCore/Tile.lean) | 10 | Full-block + tail loop partitioning, bounds elision, disjoint tile injectivity, 2D tiled flat-index safety |
| [AprenderLeanCore/Stride.lean](core/AprenderLeanCore/Stride.lean) | 10 | 1D/2D strided indexing, transpose layouts, packed tile scratch-buffer bounds and disjoint-write injectivity |
| [AprenderLeanCore/Tactics.lean](core/AprenderLeanCore/Tactics.lean) | 0 | Zero-Mathlib tactic macros (`apl_ceil_div`, `apl_index_omega`, `apl_bounds`) + kernel-checked `example` smoke tests |
| [AprenderLeanCore/Pretrain/DataDeterminism.lean](core/AprenderLeanCore/Pretrain/DataDeterminism.lean) | 4 | PV-PRETRAIN-001: deterministic cursor bijection (`toLinear`/`ofLinear`) and resume equivalence |
| [AprenderLeanCore/Pretrain/CausalMaskSoundness.lean](core/AprenderLeanCore/Pretrain/CausalMaskSoundness.lean) | 5 | PV-PRETRAIN-002: causal and document-boundary attention mask soundness (`canAttend`, `maskedWeight`) |
| [AprenderLeanCore/Pretrain/OverfitGate.lean](core/AprenderLeanCore/Pretrain/OverfitGate.lean) | 2 | PV-PRETRAIN-005: overfit falsification gate bounds and unconditional NaN halt |
| [AprenderLeanCore/Pretrain/AtomicCheckpoint.lean](core/AprenderLeanCore/Pretrain/AtomicCheckpoint.lean) | 4 | PV-PRETRAIN-007: atomic checkpoint staging, fsync, crash recovery, and rename invariant preservation |
| [AprenderLeanCore/AprCode/AirGapPolicy.lean](core/AprenderLeanCore/AprCode/AirGapPolicy.lean) | 2 | PV-CODE-001: local air-gap blocks external sockets, telemetry unconditionally blocked |
| [AprenderLeanCore/AprCode/PromptReceipt.lean](core/AprenderLeanCore/AprCode/PromptReceipt.lean) | 2 | PV-CODE-002: prompt byte-drop detection (`errInputNotConsumed`) and `ok` integrity guarantees |
| [AprenderLeanCore/AprCode/SandboxBoundary.lean](core/AprenderLeanCore/AprCode/SandboxBoundary.lean) | 5 | PV-CODE-004 & PV-CODE-005: read-only eval/contract immutability, workspace confinement, measured-green pass gate |
| [AprenderLeanCore/Speech/ChunkCursor.lean](core/AprenderLeanCore/Speech/ChunkCursor.lean) | 3 | Streaming chunk-cursor soundness: encoder frame limit, strict forward progress, no overshoot |
| [AprenderLeanCore/Speech/LoraAdapter.lean](core/AprenderLeanCore/Speech/LoraAdapter.lean) | 14 | Transducer LoRA zero-init identity, speaker isolation, and quantized byte-budget monotonicity (`Q4_K`/`Q4_0`) |
| [AprenderLeanCore/Speech/MonotonicDtw.lean](core/AprenderLeanCore/Speech/MonotonicDtw.lean) | 17 | Exact integer-cost monotonic DTW alignment, earliest-frame tie-breaking, global optimality, and non-overlapping clamped spans |
| [AprenderLeanCore/Speech/ReleaseGate.lean](core/AprenderLeanCore/Speech/ReleaseGate.lean) | 6 | Public speech release gate composing `AirGapPolicy`: private-speaker, GPL, oversized-INT4, missing-cert, and telemetry blocks |
| [AprenderLeanCore/Speech/SilenceHallucinationReward.lean](core/AprenderLeanCore/Speech/SilenceHallucinationReward.lean) | 3 | Deterministic ASR RLVR reward bounds (`[0, 1000]`), silence-hallucination zeroing, and unverified-fixture anti-skip |
| [AprenderLeanCore/Speech/TdtDecode.lean](core/AprenderLeanCore/Speech/TdtDecode.lean) | 5 | Token-and-Duration Transducer (TDT) greedy decoding bounds, blank progress, and strict termination measure |
| [AprenderLeanCore/Speech/ZeroAllocBudget.lean](core/AprenderLeanCore/Speech/ZeroAllocBudget.lean) | 2 | Steady-state WASM edge budget gate (`0` post-warmup allocs, linear memory bound, `TTFT ≤ 250 ms`) |
| [AprenderLeanCore/Data/LinearCursor.lean](core/AprenderLeanCore/Data/LinearCursor.lean) | 5 | Generalized `(epoch, shard, offset) ↔ Nat` shard cursor bijection and continuous resume equivalence (`PV-PRETRAIN-001`) |
| [AprenderLeanCore/Config/Budget.lean](core/AprenderLeanCore/Config/Budget.lean) | 7 | Basis-point (`10000`) mixture conservation, `alignUp` divisibility & overshoot bounds, WSD LR cap, and diet monotonicity (`PV-RUCHY-ML-001/002`) |
| [AprenderLeanCore/State/AtomicCommit.lean](core/AprenderLeanCore/State/AtomicCommit.lean) | 6 | Crash-safe `idle → tempWritten → fsynced → verified → committed` checkpoint commit FSM (`PV-PRETRAIN-007`) |
| [AprenderLeanCore/Mask/CausalDoc.lean](core/AprenderLeanCore/Mask/CausalDoc.lean) | 6 | Causal + document-boundary zero-leakage attention mask algebra (`PV-PRETRAIN-002`) |
| [AprenderLeanCore/Kernel/ChunkWindow.lean](core/AprenderLeanCore/Kernel/ChunkWindow.lean) | 6 | Exact-cover GPU `ExactTileLaunch` bounds and monotonic streaming `ChunkWindow` (`PV-RUCHY-ML-004`, `PV-WAPR-003`) |
| [AprenderLeanCore/Optim/MuonMup.lean](core/AprenderLeanCore/Optim/MuonMup.lean) | 6 | Fixed-point μP width-scaling invariance and integer Newton-Schulz contraction bounds (`PV-PRETRAIN-003/004`) |
| [AprenderLeanCore/RLVR/BoundedReward.lean](core/AprenderLeanCore/RLVR/BoundedReward.lean) | 6 | Universal `[0, 1000]` milli-reward verifier algebra with fail-closed zeroing (`PV-RLVR-001`, `PV-WAPR-005`, `PV-RUCHY-ML-005`) |
| [AprenderLeanCore/Security/ReceiptGate.lean](core/AprenderLeanCore/Security/ReceiptGate.lean) | 6 | Air-gap, prompt byte conservation, hash pinning, and zero-skip publish receipt gate combinators (`PV-CODE-001/002/004/005`, `PV-PUB-001/004`) |
| [AprenderLeanCore/Discrete/DiscreteCore.lean](core/AprenderLeanCore/Discrete/DiscreteCore.lean) | 8 | Modular congruence, divisibility, GCD, and triangular-number combinatorics seed lemmas (`PV-MATH-001/002`) |
| [AprenderLeanCore/KV/PagedCache.lean](core/AprenderLeanCore/KV/PagedCache.lean) | 12 | Paged KV-cache slot bounds, injective physical slot indexing, prefix-sharing refcount eviction safety, and monotonic KV byte budgets (`PV-KV-001`) |
| [AprenderLeanCore/Format/GgufLayout.lean](core/AprenderLeanCore/Format/GgufLayout.lean) | 12 | GGUF v3 alignment padding, disjoint sequential tensor placement, and zero-copy `mmap` slice bounds (`PV-GGUF-001`) |
| [AprenderLeanCore/Batch/ContinuousBatch.lean](core/AprenderLeanCore/Batch/ContinuousBatch.lean) | 12 | Continuous batching admission control, token conservation, decode length bounds, and finished-sequence eviction (`PV-BATCH-001`) |
| [AprenderLeanCore/Token/BpeVocab.lean](core/AprenderLeanCore/Token/BpeVocab.lean) | 12 | Byte-level BPE 3-way token-ID partition, single-step merge length termination, fixed-point soundness, and valid-ID preservation (`PV-TOK-001`) |
| [AprenderLeanCore/Decode/SpeculativeDecode.lean](core/AprenderLeanCore/Decode/SpeculativeDecode.lean) | 12 | Greedy speculative decoding prefix bounds, strict forward progress, KV-cache rollback conservation, and greedy equivalence (`PV-SPEC-001`) |
| [AprenderLeanCore/Parallel/TensorShard.lean](core/AprenderLeanCore/Parallel/TensorShard.lean) | 12 | Tensor-parallel sharding `(rank, localIdx) ↔ globalIdx` bijection, disjoint rank-shard write safety, and ring AllReduce byte-volume bounds (`PV-TP-001`) |
| [AprenderLeanCore/MoE/TopKRouter.lean](core/AprenderLeanCore/MoE/TopKRouter.lean) | 12 | MoE Top-K router validity, per-expert and global dispatch capacity conservation, zero-drop characterization, and routing monotonicity (`PV-MOE-001`) |
| [AprenderLeanCore/Quant/MixedPrecision.lean](core/AprenderLeanCore/Quant/MixedPrecision.lean) | 12 | Mixed-precision super-block alignment (`Q4K`/`Q6K`/`FP8`/`NF4`), quantization range clipping, dynamic loss-scale bounds, roundtrip error bound, and byte conservation (`PV-QUANT-001`) |
| [AprenderLeanCore/Grad/GradAccum.lean](core/AprenderLeanCore/Grad/GradAccum.lean) | 12 | Distributed micro-batch gradient accumulation, optimizer cadence, integer L1/Linf clipping bounds, and ZeRO-1/2/3 shard memory conservation (`PV-TRAIN-001`) |
| [AprenderLeanCore/Attn/FlashTile.lean](core/AprenderLeanCore/Attn/FlashTile.lean) | 12 | FlashAttention `Br × Bc` tile exact-cover, causal block-skipping soundness, online running-max monotonicity/associativity, and SRAM workspace bounds (`PV-ATTN-001`) |
| [AprenderLeanCore/Lora/AdapterRank.lean](core/AprenderLeanCore/Lora/AdapterRank.lean) | 12 | Low-rank adapter (`B · A`) parameter compression, rank monotonicity, frozen-base invariance, and multi-adapter slot isolation (`PV-LORA-001`) |
| [AprenderLeanCore/Kernel/Program.lean](core/AprenderLeanCore/Kernel/Program.lean) | 13 | Zero-Mathlib GPU/CPU kernel verification IR: `AccessSpan`, `ReqExpr`/`ReqPred`, `KernelFunc`/`KernelStmt` span extraction, and `KernelStep`/`Reachable` (`PV-KERNEL-IR-001`) |
| [AprenderLeanCore/Kernel/ControlFlow.lean](core/AprenderLeanCore/Kernel/ControlFlow.lean) | 14 | Structured kernel control flow: recursive `noBarriers`/`uniformBarrier` soundness and `TmemOp` (`alloc`/`load`/`store`/`dealloc`) lifecycle transitions (`PV-KERNEL-IR-001`) |
| [AprenderLeanCore/Kernel/Contracts.lean](core/AprenderLeanCore/Kernel/Contracts.lean) | 21 | All 13 declarative `Prop` kernel safety contracts with `KernelFunc.spansIn` OOB linkage, general tiled coverage, TMEM UAF prevention, and `AprenderLeanCore.Quantize` bridge (`PV-KERNEL-IR-001`) |

### `math/` (`AprenderLean.Math` — Mathlib 4.38 + selective `cslib`)

| Module | Theorems | Scope |
|---|---:|---|
| [AprenderLeanMath/RVec.lean](math/AprenderLeanMath/RVec.lean) | 7 | Finite real vectors (`RVec n`), `sum`, `dot`, `normSq` non-negativity and identities |
| [AprenderLeanMath/Tactics.lean](math/AprenderLeanMath/Tactics.lean) | 0 | Math tactic macros (`apl_clamp`, `apl_ratio`, `apl_weighted_bounds`, `apl_rvec_sum`) + kernel-checked `example` smoke tests |
| [AprenderLeanMath/Softmax.lean](math/AprenderLeanMath/Softmax.lean) | 8 | `softmax`, `logSoftmax`, partition of unity, positivity, `(0, 1]` bounds, shift & max-subtraction invariance, monotonicity |
| [AprenderLeanMath/Attention.lean](math/AprenderLeanMath/Attention.lean) | 8 | Scaled dot-product scores, `√d` positivity, attention weights, ALiBi bias bounds/symmetry/decay |
| [AprenderLeanMath/Norm.lean](math/AprenderLeanMath/Norm.lean) | 6 | `RMSNorm` & `LayerNorm` denominator positivity (`ε > 0`), centering, zero-mean, zero-epsilon `rmsDenom` scale homogeneity |
| [AprenderLeanMath/Rounding.lean](math/AprenderLeanMath/Rounding.lean) | 6 | `clampReal` bounds & idempotence, nearest-integer rounding error `≤ 1/2`, uniform affine quantization error `≤ s/2` |
| [AprenderLeanMath/CslibBridge.lean](math/AprenderLeanMath/CslibBridge.lean) | 1 | Selective `Cslib.Automata.DA` loop-state bridge (`DeterministicLoop`, `run_zero`) — never umbrella `import Cslib` |
| [AprenderLeanMath/Gauge.lean](math/AprenderLeanMath/Gauge.lean) | 9 | 2×2 RoPE centralizer & orthogonality, bilinear gauge invariance, unclipped & clipped FP16 AM-GM scale optimality |
| [AprenderLeanMath/Hadamard.lean](math/AprenderLeanMath/Hadamard.lean) | 7 | Inductive `±1` Walsh-Hadamard `H_k`, normalized orthonormal `U_k`, Euclidean norm preservation, `ℓ₁ / √2^k` incoherence |
| [AprenderLeanMath/Descent.lean](math/AprenderLeanMath/Descent.lean) | 9 | 1D quadratic optimal step, 2-block alternating Lyapunov descent, linearized RLVR `E_π[R] - R̄ = η Var_p(R)` |

## Install

### Depend on `aprender-lean` (Core only, zero Mathlib, Reservoir-ready)

```toml
[[require]]
name = "aprender-lean"
git = "https://github.com/paiml/aprender-lean"
rev = "main"
```

```lean
import AprenderLeanCore
```

### Depend on `math/` (includes `core/`, Mathlib 4.38, and selective `cslib`)

```toml
[[require]]
name = "aprender-lean-math"
git = "https://github.com/paiml/aprender-lean"
rev = "main"
subDir = "math"
```

```lean
import AprenderLeanMath
```

## 4-Layer Sovereign Verification & 100% Coverage

[scripts/verify.sh](scripts/verify.sh) enforces every invariant fail-closed with zero silent fallbacks:

| Gate | Requirement | Enforced By |
|---|---|---|
| 1. Build & Escape Scan | Zero warnings in `AprenderLean*`, zero `sorry` / `admit` / `sorryAx`, anti-vacuity | `lake build` + `check_lean_sources` |
| 2. 100% Coverage & Axiom Pin | 100% of theorems (416/416) audited in [core/Axioms.lean](core/Axioms.lean) & [math/Axioms.lean](math/Axioms.lean) against `[propext, Classical.choice, Quot.sound]`; 100% of tactic macros (7/7) elaborated via `example`; 100% of public `def`s covered by theorems | `check_coverage` + `lake env lean Axioms.lean` |
| 3. Independent Kernel Replay | Full export and independent typechecker replay | `leanexport` + `leanchecker --silent --from-export` |
| 4. Provable Docs | Mechanical README & hero SVG falsification (counts, toolchain, links) | [scripts/verify_readme.sh](scripts/verify_readme.sh) |

## Usage

```bash
make self-test      # Run planted-mutant self-tests for verify.sh and verify_readme.sh
make verify-core    # Verify AprenderLeanCore (zero-Mathlib, <2s)
make verify-math    # Verify AprenderLeanMath (Mathlib + selective cslib)
make verify         # Full 4-layer verification + 100% coverage + provable README
make verify-readme  # Mechanically falsify every claim in README.md and docs/hero.svg
make lint           # bash -n, shellcheck -S error, bashrs lint
make comply         # Run project compliance checks (TDG grade A+, supply chain, gate effect)
```

See [docs/specifications/APR-LEAN-001.md](docs/specifications/APR-LEAN-001.md) for the reconciled proof library roadmap, [examples/quickstart/Quickstart.lean](examples/quickstart/Quickstart.lean) for a CI-verified downstream Lake project, [CONTRIBUTING.md](CONTRIBUTING.md) for proof contribution guidelines, and [CITATION.cff](CITATION.cff) for citation metadata.

## License

[MIT](LICENSE)
