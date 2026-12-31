English · [简体中文](README.zh-CN.md)

<p align="center">
  <img src="docs/assets/readme/proofline-mark.svg" alt="Proofline" width="84">
</p>

<h1 align="center">Proofline</h1>

<p align="center"><strong>Zero-GPU Roofline, C++23 Compiler &amp; Micro-Kernel Planner for PyTorch, LLMs &amp; Coding Agents.</strong></p>

<p align="center">
  Describe a model or kernel once on a CPU, bind it to any GPU or 10k-GPU cluster, and emit verified PyTorch patches,
  autograd Triton/CUDA kernels, and cross-vendor micro-kernel plans — before burning GPU hours.
</p>

<p align="center">
  <a href="#use-with-an-ai-agent"><b>Use with an AI Agent</b></a> ·
  <a href="#install--quickstart"><b>Install</b></a> ·
  <a href="#measured-results"><b>Benchmarks</b></a> ·
  <a href="docs/commands.md"><b>Docs</b></a> ·
  <a href="proofline/skills/proofline/SKILL.md"><b>Skill Guide</b></a>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-blue.svg" alt="License: Apache 2.0"></a>
  <a href="pyproject.toml"><img src="https://img.shields.io/badge/Python-3.10%2B-blue.svg" alt="Python 3.10+"></a>
  <a href="https://github.com/Proof-Line/proofline/actions/workflows/ci.yml"><img src="https://github.com/Proof-Line/proofline/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/version-3.0.0-0f766e.svg" alt="v3.0.0"></a>
</p>

## Use with an AI Agent

Most users never read a 500-line profiler manual — hand this prompt directly to **Claude Code, Codex, Cursor, or Antigravity**:

```text
Install Proofline, run `proofline skill`, and use it to profile my workload on CPU,
diagnose the bottleneck, and produce a verified PyTorch patch or kernel before running on GPU.
```

- **Progressive disclosure via CLI (`proofline skill`)**: 33 focused Markdown playbooks ship inside the package (`proofline skill --list`). Agents pull only the exact workflow they need (`compile`, `verify`, `fit`, `paired`, `forge`, `microkernel`, `locate-error`) without loading a giant manual into context.
- **Native MCP server (`proofline mcp`)**: exposes **22 JSON-RPC tools** sharing the exact same C++23 engine and Dual-IR contracts as the CLI and Python SDK ([MCP guide](docs/mcp.md)).
- **Machine-first output**: check each command’s `--help` for JSON support. Revision fields depend on the query. `diff` and `bench` support regression gates; `mcp` speaks JSON-RPC over stdio.

## Core Capabilities

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="docs/source-deployment.md"><img src="docs/assets/readme/card-01-compiler.svg" alt="Source-to-Patch Compiler" width="100%"></a><br>
      <b>01 · Source-to-Patch Compiler</b><br>
      Static Python AST → C++23 IR → editable <code>.py</code> + <code>git apply</code> patch. <b>6.8× faster</b> than <code>torch.compile</code> on Cora (<b>−97.8%</b> peak scratch), no model import during static compilation.
    </td>
    <td width="33%" valign="top">
      <a href="docs/dual-ir.md"><img src="docs/assets/readme/card-02-dual-ir.svg" alt="Unified Dual-IR Engine" width="100%"></a><br>
      <b>02 · Dual-IR Engine (A = Q(S, Φ))</b><br>
      Compile model (<code>Semantic IR</code>) and hardware (<code>Constraint IR</code>) once; replay <code>check</code>, <code>fit</code>, <code>solve</code>, <code>schedule</code>, <code>compile</code>, and <code>forge</code> offline across 38+ presets.
    </td>
    <td width="33%" valign="top">
      <a href="docs/serving.md"><img src="docs/assets/readme/card-03-sizing.svg" alt="Zero-Weight LLM and Cluster Sizing" width="100%"></a><br>
      <b>03 · Zero-Weight LLM &amp; Cluster Sizing</b><br>
      Parse HF <code>config.json</code>, <code>.safetensors</code>, <code>.gguf</code>, or <code>.onnx</code> with 0 weights loaded → VRAM, <code>$/1M tok</code>, 1k–10k GPU ETTR, and ready <code>vLLM</code> / <code>SGLang</code> commands.
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <a href="docs/compare-training.md"><img src="docs/assets/readme/card-04-training.svg" alt="Training Autograd and Memory Frontier" width="100%"></a><br>
      <b>04 · Training Autograd &amp; Memory Frontier</b><br>
      Emit fused <code>torch.autograd.Function</code> Triton fwd+bwd kernels (RMSNorm, LayerNorm, Softmax, RoPE, higher-order safe) &amp; checkpoint schedules (<b>−64.9%</b> training peak VRAM).
    </td>
    <td width="33%" valign="top">
      <a href="docs/forge.md"><img src="docs/assets/readme/card-05-microkernel.svg" alt="Cross-Vendor Micro-Kernel Squeeze" width="100%"></a><br>
      <b>05 · Cross-Vendor Micro-Kernel Squeeze</b><br>
      Fragment ownership contracts, async rings, static <code>.cu/.hip/.metal/.py</code> audits, and CPU grid-tested Estrin FMA candidates. Cross-vendor planning includes TPU &amp; Ascend; native emitters target CUDA/HIP/Metal/Triton.
    </td>
    <td width="33%" valign="top">
      <a href="docs/evidence.md"><img src="docs/assets/readme/card-06-verify.svg" alt="PTX Audit, Error Locator and Paired Bench" width="100%"></a><br>
      <b>06 · PTX Audit, Error Locator &amp; Bench</b><br>
      Static PTX/Triton race &amp; Z3 counterexample checks, causal FP32 layer swaps (<code>locate-error</code>), and L2-flushed A/B-B/A 95% CI benchmarking (<code>bench</code>).
    </td>
  </tr>
</table>

## Measured Results

All numbers below come from reproducible paired benchmarks in this repository or linked upstream PRs (with exact hardware, driver, and PyTorch versions recorded in each report):

| Workload / Benchmark | Hardware | Baseline | Proofline Result | Source |
| --- | --- | --- | --- | --- |
| **CleanJepa** I-JEPA Predictor (PR #258, BF16 AMP) | RTX 5090 | Eager upstream | **−4.61%** paired fwd+bwd (95% CI 2.69–6.60%), **−309.4 MiB** peak training VRAM | [CleanJepa #258](https://github.com/HappyFox001/CleanJepa/pull/258) |
| **Cora** GNN Projection (`(A@X)@W → A@(X@W)`) | RTX 3070 Ti | `torch.compile` (`2,491 µs`, 15.4 MiB scratch) | **`367 µs` (6.8× faster)**, **339 KiB scratch (−97.8%)** | [compare-forward](docs/compare-forward.md) |
| **7 Upstream Models (13 shapes)** paired geomean | RTX 3070 Ti | Default `torch.compile` | **1.177×** standalone (`P`), **1.210×** combined (`P+C`), **1.472×** CUDA Graph replay | [compare-forward](docs/compare-forward.md) |
| **MLP 8,192-row Training** checkpoint frontier | RTX 3070 Ti | Default `torch.compile` (738.3 MiB) | **259.3 MiB peak VRAM (−64.9%)** at +16.2% step time (`P+C`) | [compare-training](docs/compare-training.md) |
| **Datasheet vs. Measured Scorecard** (7 workloads) | RTX 5090 / M4 Pro / M3 | Datasheet spec | **85.1%** mean attainment; gap closed by 15s `proofline calibrate --measure` | [calibration](#hardware-presets--model-scope) |

> **What Proofline does and does not claim:** Analytical estimates hold inside an explicit idealized roofline and scheduling model (declared DAG trace, compulsory work/I/O, hardware constants). Static PTX/source audits verify rule sets and Z3 bounds, not full silicon simulation. Proofline does not claim to invent novel backward mathematical identities automatically — for non-standard scans (e.g. Stick-Breaking Attention, GLA), pair `proofline forge microkernel` + `audit-kernel` with `proofline skill microkernel` for Tool + Agent co-design, and gate every speedup with `proofline bench`.

<a id="native-engine-and-editable-workloads"></a>
## Install & Quickstart

Install a prebuilt wheel from [GitHub Releases](https://github.com/Proof-Line/proofline/releases) or build from a checkout with Python 3.10+ and a C++23 compiler (for CPU-only PyTorch, install your preferred `torch` wheel first):

```bash
python -m pip install -e .                 # core C++23 engine + CLI + 21 MCP tools + 32 skills
python -m pip install ".[formal]"          # optional: Z3 SMT counterexamples + SymPy formulas
```

**1. Size an LLM fleet & emit launch commands (0 weights loaded):**

```bash
proofline fit deepseek-v3 --gpu 8xb200 --quant fp8 --compare-gpus 8xh200,8xb200,8xmi355x
```

```text
[Fit] DeepSeek-V3-671B on 8xB200 (FP8/KV-FP8, L0=4096, gen=512, SLO: TTFT<=1000ms, TPOT<=50ms)
  VRAM weights=624.94 GiB | KV/seq=154.41 MiB | TP=8 DP=1 | fits=True | mode=colocated
  ...
```

Abridged model estimate, not a benchmark. Rerun with `--json` for the full
`launch_configs.vllm` template. Supply a real model path or ID before use.

**2. Optimize a Python project statically into an editable patch:**

Run these examples from a checkout containing `examples/`. Standard installation
requires PyTorch. Static source compilation does not import the model or need a GPU.

```bash
proofline source optimize examples/source_ir --entry Projection --input x=256,16:fp32 \
  --semantics algebraic --project-root examples --emit-source build/opt --emit-patch build/opt.patch
git apply --check --directory=examples build/opt.patch
```

**3. Squeeze a custom kernel across GPU vendors & audit existing CUDA/HIP/Metal/Triton source:**

```bash
proofline forge microkernel stick_breaking \
  --compare-gpus a100,rtx5090_measured,h100,b200,mi300x,mi355x,apple_m4_pro_measured --dtype bf16
mkdir -p build
proofline forge scaffold gemm --backend cuda --gpu rtx5090_measured --dtype bf16 \
  --m 256 --n 64 --k 1024 --out build/kernel.cu
proofline forge audit-kernel build/kernel.cu --gpu rtx5090_measured --dtype bf16 \
  --family gemm --batch 1 --heads 1 --q-len 256 --kv-len 64 --head-dim 1024
proofline skill microkernel
```

This generates and statically audits CUDA source; it does not run it.

**4. Replay Dual-IR in Python:**

Generate both files. This example uses the two-input `Projection(x, weight)`,
not the single-input model from step 2.

```bash
mkdir -p build
proofline source compile examples/physical/model.py -o build/projection.json
proofline constraints --gpu h100 -o build/target.json
```

```python
from pathlib import Path
import proofline as pl

engine = pl.Engine(Path("build/target.json"), dtype="bf16")
model = pl.SemanticInput(Path("build/projection.json"), entry="Projection",
                         inputs=["x=256,1024:bf16", "weight=1024,64:bf16"])
check = engine.check(model).payload()
tile = engine.schedule(model, family="gemm", region=0)
squeeze = engine.forge(model, action="microkernel", region=0)
assert check["semantic_revision"] == tile["semantic_revision"] == squeeze["semantic_revision"]
print(tile["region"]["dimensions"])
```

## Command, Skill & MCP Index

All 26 CLI subcommands (`proofline <verb>` or `python -m proofline <verb>`) and 21 MCP tools (`proofline mcp`) route through one shared engine ([full command reference](docs/commands.md)):

| Workflow | CLI Commands | Key Capabilities & Guides |
| --- | --- | --- |
| **Agent & Config** | `skill`, `config`, `constraints`, `solve`, `mcp` | 33 bundled task skills, TOML/JSON overlays ([config](docs/configuration.md)), custom cost programs ([program](docs/program.md)), [Constraint IR](docs/constraint-ir.md), [22 MCP tools](docs/mcp.md) |
| **Static & Live Source Compiler** | `source`, `compile`, `pareto` | Static Python AST → tensor SSA → editable project & `git apply` patch ([source-ir](docs/source-ir.md), [deployment](docs/source-deployment.md)), guarded Triton/CUDA autograd & checkpoint exports ([source-export](docs/source-export.md)), [Dual-IR replay](docs/dual-ir.md) |
| **Workload & Fleet Sizing** | `check`, `fit`, `diff`, `plan`, `cluster` | PyTorch / HF `config.json` / `.safetensors` / `.gguf` / `.onnx`, MLA/MoE/VLM, LoRA/GRPO/Diffusion, 1k–10k GPU NVL72/Clos ETTR & PD-disaggregated serving, offline `--html` reports, [CPU CI gate](.github/actions/proofline-gate/action.yml) |
| **Algorithmic & Fusion Discovery** | `discover`, `blueprint`, `optimize`, `schedule` | [Bounded joint DAG search](docs/discovery.md), [finite rollback protocols](docs/protocols.md), exact Shearer/HBL multi-level I/O bounds, semiring/Blelloch/SSD dual, joint fwd+bwd fusion & rematerialization, 32-bank SMEM CuTe XOR swizzle, [GEMM/Attention/MoE/Reduction schedules](docs/scheduling.md) |
| **Kernel Forge & AutoOpt** | `forge`, `autoopt`, `autoloop` | 6 launch regimes, AST-verified Triton/CUDA scaffolds, FX lowering, cross-vendor `microkernel` squeeze + grid-tested 0-SFU Estrin FMA offload, static `audit-kernel` ([forge guide](docs/forge.md)), LOO-calibrated optimization loops |
| **Verification & Calibration** | `verify`, `verify-ptx`, `lint-triton`, `locate-error`, `gap`, `bench`, `calibrate` | Unified model/FX/ops/`pcc-v1` equivalence oracle (values, backward grads, strides, aliasing, multi-call state), PTX/Triton HB barrier & Z3 `int32`/TMA audit, causal FP32 error localization, Chrome trace/NCU/SASS/Inductor reconciliation, L2-flushed paired 95% CI bench, 15s live hardware calibration |

## Hardware Presets & Model Scope

The [editable device catalog](proofline/config/data/devices.json) ships **38 built-in profiles** across 8 vendors (use `Nx` prefixes like `8xb200` for fleets, or pass any calibrated JSON):

| Family | Included Presets (Selected) | Notes |
| --- | --- | --- |
| **NVIDIA** (`sm70..sm120`) | `rtx5090_measured`, `rtx5090`, `rtx_pro_6000`, `rtx5080`, `b300`, `gb200`, `b200`, `h200`, `h100`, `l40s`, `a100`, `l4`, `t4`, `v100` | `rtx5090` (`sm120`, 170 SMs, 32 GiB, 1,792 GB/s GDDR7): **209.5 TF** dense BF16/FP16 with FP32 accum (`rtx5090_measured`: 195.7 TF / 1,508 GB/s) and **419.0 TF** FP16 accum or dense FP8 (`838.0 TF` NVFP4) |
| **AMD** (`cdna3/4`) | `mi355x`, `mi325x`, `mi300x` | Wavefront=64 MFMA, 64–160 KiB LDS, FNUZ (`cdna3`) vs OCP (`cdna4`) FP8/MXFP4 |
| **Apple Silicon** (`metal`) | `apple_m4_pro_measured`, `apple_m3_measured`, `m4_ultra`, `m4_max`, `m3_ultra`, `apple_m4` | Measured profiles in [`profiles/apple-m4-pro.json`](profiles/apple-m4-pro.json) (213.5 GB/s, 5.99 TF BF16) and [`profiles/apple-m3.json`](profiles/apple-m3.json) (85.8 GB/s, 2.53 TF BF16), unified memory (0 PCIe H2D) |
| **TPU / NPU / Intel / CPU** | `tpu_v6e`, `tpu_v5p`, `ascend_910c`, `ascend_910b`, `gaudi3`, `xe_hpc`, `cpu_epyc_9654`, `cpu_xeon_8592` | 128×128 MXU, DaVinci Cube+Vector UB, SIMD16 Xe-HPC, AVX-512/AMX |

Contribute a 15-second hardware calibration in two commands: `proofline calibrate --measure --out profiles/my-gpu.json && proofline calibrate --submit profiles/my-gpu.json`. Optional standalone Lean 4 algebraic model checks live in [`proofs/OperationalBounds.lean`](proofs/OperationalBounds.lean) (not required at runtime); architectural details and C++ library embedding live in [docs/architecture.md](docs/architecture.md) and [docs/release.md](docs/release.md).

## Contributing & License

Contributions, hardware calibration profiles, and reproducible benchmarks are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md), [CHANGELOG.md](CHANGELOG.md), and [benchmarks/community/README.md](benchmarks/community/README.md).
Released under the [Apache License 2.0](LICENSE) (`Apache-2.0`; see [NOTICE](NOTICE)).

### Contributors

- **[@UmocxZzZ](https://github.com/UmocxZzZ)** — Tesla V100 (`sm70`) presets, FP16 fallback fix, PCIe 3.0 / NVLink 2.0 presets, `2× V100-SXM2-16GB` calibration & `1CatRT` benchmarks ([#4](https://github.com/Proof-Line/proofline/pull/4), [#5](https://github.com/Proof-Line/proofline/issues/5), [#6](https://github.com/Proof-Line/proofline/issues/6), [#7](https://github.com/Proof-Line/proofline/issues/7)).
- **[@konradha](https://github.com/konradha)** — Apple M3 ([#1](https://github.com/Proof-Line/proofline/pull/1)), RTX PRO 6000 Blackwell Server Edition, B300, B200, and L40S calibration profiles.
