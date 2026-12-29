<p align="center">
  <img src="./docs/assets/banner.png" alt="BloodSpark — 0 heap allocs / step · AVX2 SIMD · pure Blood" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/gl00mt1t4n/bloodspark/actions/workflows/ci.yml"><img src="https://github.com/gl00mt1t4n/bloodspark/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <a href="https://github.com/anomalyco/blood"><img src="https://img.shields.io/badge/Blood-0.0.23-9e1b32" alt="Blood 0.0.23" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
</p>

A tensor, autograd, and neural network library written in [Blood](https://github.com/anomalyco/blood), with no Python, C, or external BLAS dependencies.

- **Arena memory.** Tensors allocate from a flat `StoragePool`. Model weights persist below a mark while per-step activations and gradients reset in `O(1)`, enabling `@budget(max_heap_allocs: 0)` training steps.
- **Strided N-D tensors.** Unified `shape` / `strides` / `offset` layout (`f32` and `f64`) with zero-copy `transpose`, `permute`, `slice`, `view`, `unsqueeze`, `squeeze`, and `broadcast_to`.
- **Reverse-mode autograd & SIMD.** Pre-allocated Wengert tape and gradient store backed by `std.simd` AVX2 kernels (`6x16` FMA matrix multiplication with L1 panel packing, 8-wide `exp` / `softmax`, and fused cross-entropy and MSE).
- **Explicit capabilities.** Tensor math and autograd take no host permissions. Weight initialization requests `std.sys.Random` (replaceable with deterministic `SeededRandom`), and SHA-256 `BSPK` checkpoints request `std.sys.Fs`.

## Get started

Install [Blood `0.0.23`](https://blood-lang.org) (requires Clang 16+), then add BloodSpark to a Blood project:

```sh
blood pkg add github:gl00mt1t4n/bloodspark@v0.1.2 --caps Fs,Random # x-release-please-version
```

`--caps Fs,Random` grants file and RNG access when calling checkpoint I/O or random weight initialization; pure tensor compute and autograd use neither.

To clone and run the full test and release verification suite from source:

```sh
git clone https://github.com/gl00mt1t4n/bloodspark.git
cd bloodspark
./scripts/verify_release.sh
```

## Example

Fit `y = 2x + 1` with `O(1)` per-step arena reclamation (paste into a Blood package and run `blood test`):

```rust
namespace demo

test "fit y = 2x + 1" {
    let pool = bloodspark.pool_with_capacity(64, 4096, 256)
    let tape = bloodspark.tape_with_capacity(32)
    let grads = bloodspark.grad_store_with_capacity(32)

    let x = bloodspark.from_slice_f32(mut pool, [4, 1], [0.0, 1.0, 2.0, 3.0])?
    let y = bloodspark.from_slice_f32(mut pool, [4, 1], [1.0, 3.0, 5.0, 7.0])?
    let layer = provide { bloodspark.rng.SeededRandom(42) } {
        bloodspark.linear_init_f32(mut pool, 1, 1)?
    }
    let opt = bloodspark.sgd_new(bloodspark.sgd_default(0.1))
    bloodspark.sgd_add_linear(mut pool, mut opt, layer)?

    let mark = bloodspark.pool_mark(pool)
    for _ in 0..200 {
        bloodspark.tape_reset(mut tape)
        let l = bloodspark.linear_bind(mut tape, layer)
        let xv = bloodspark.tape_const(mut tape, x)
        let yv = bloodspark.tape_const(mut tape, y)
        let pred = bloodspark.linear_forward(mut pool, mut tape, l, xv)?
        let loss = bloodspark.mse_loss(mut pool, mut tape, pred, yv)?
        bloodspark.tape_backward_into(mut pool, tape, loss, mut grads)?
        let _ = bloodspark.sgd_step_tape(mut pool, mut opt, tape, grads)?
        bloodspark.pool_reset(mut pool, mark)
    }

    assert bloodspark.get_f32(pool, layer.weight, [0, 0])? > 1.99
    assert bloodspark.get_f32(pool, layer.bias, [0])? > 0.99
}
```

Standalone programs covering `@budget(max_heap_allocs: 0)` training steps, multi-layer SiLU/ReLU MLPs, AdamW, tape-free inference (`linear_eval`), and `BSPK` checkpointing live in [`examples/`](./examples/README.md):

```sh
blood run bloodspark_examples.regression.main --release
./examples/fetch_mnist.sh data/mnist && blood run bloodspark_examples.mnist.main --release
```

## Benchmarks

Single-threaded (`1T`) 5-epoch MNIST training (`60,000` train / `10,000` test, `784 -> 128 -> 10` ReLU MLP, cross-entropy, AdamW, `batch_size = 64`, strict IEEE-754 on `x86_64` Linux):

| Metric | [BloodSpark](./examples/mnist.blood) | [NumPy](./benchmarks/mnist/bench_pytorch_numpy.py) | [PyTorch](./benchmarks/mnist/bench_pytorch_numpy.py) | [Rust `candle`](./benchmarks/candle/src/bin/mnist.rs) |
| :--- | ---: | ---: | ---: | ---: |
| **5-epoch time** | **5.21 s** | 5.40 s | 6.89 s | 8.70 s |
| **Time / epoch** | **1,041 ms** | 1,080 ms | 1,379 ms | 1,741 ms |
| **Relative time** | **1.00x** | 1.04x | 1.32x | 1.67x |
| **Test accuracy** | 97.26% | 97.46% | 97.70% | 97.36% |

NumPy runs a handwritten backward pass over OpenBLAS (`1T`); PyTorch uses MKL (`1T`); `candle` uses `candle-core` + `gemm` (`1T`). Operator micro-benchmarks (`Blood`, `C`, `Rust`, `candle`, `NumPy`, `PyTorch`), coordinate-MLP training workloads, and multi-thread comparisons are in [`benchmarks/`](./benchmarks/README.md).

## Layout

- [`lib.blood`](./lib.blood) — root public API (`bloodspark.*`)
- [`src/`](./src/README.md) — `core/` (layout, arena, tensor, RNG), `ops/` (SIMD kernels), `autograd/`, `nn/`, `io/` (`BSPK` checkpoints)
- [`examples/`](./examples/README.md) — regression and MNIST classifiers
- [`tests/`](./tests/) — PyTorch/NumPy numerical parity, `pkg/verify` finite-difference gradient checks, and integration suites
- [`benchmarks/`](./benchmarks/README.md) — reproducible benchmarks across Blood, C, Rust, `candle`, NumPy, and PyTorch
- [`scripts/`](./scripts/) — `verify_release.sh` release gate and `parity/` live PyTorch differential harness
- [`docs/handbook/README.md`](./docs/handbook/README.md) — Engineering Handbook (architecture, change playbook, governance, engineering log)
- [`docs/adr/README.md`](./docs/adr/README.md) — Architecture Decision Records (`0001`–`0005`)
- [`docs/roadmap.md`](./docs/roadmap.md) — current boundaries, remaining kernel gaps, and planned milestones
- [`CONTRIBUTING.md`](./CONTRIBUTING.md), [`AGENTS.md`](./AGENTS.md) & [`SOURCERY.md`](./SOURCERY.md) — contributor workflow, coding-agent rules, and automated review guide

## Status & License

`v0.1.0` covers single-threaded CPU (`f32` / `f64`) dense tensor operations and MLPs. It does not yet include `Conv2d`, normalization or attention layers, `f16` / `bf16`, multi-threaded execution, or GPU backends; see [`docs/roadmap.md`](./docs/roadmap.md).

Licensed under [MIT](./LICENSE).
