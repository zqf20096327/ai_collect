<p align="center">
  <img src="./docs/assets/banner.png" alt="BloodSpark — 0 heap allocs / step · AVX2 SIMD · pure Blood" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/gl00mt1t4n/bloodspark/actions/workflows/ci.yml"><img src="https://github.com/gl00mt1t4n/bloodspark/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <a href="https://github.com/anomalyco/blood"><img src="https://img.shields.io/badge/Blood-0.0.23-9e1b32" alt="Blood 0.0.23" /></a>
  <a href="https://bloodpkg.org/pkg/gl00mt1t4n/bloodspark/"><img src="https://bloodpkg.org/badge/gl00mt1t4n/bloodspark.svg" alt="BloodPkg" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
</p>

**Train neural networks in pure [Blood](https://github.com/anomalyco/blood), with zero heap allocations per training step.** BloodSpark is a tensor, autograd, and neural network library with no Python, C, or external BLAS dependencies.

> [!WARNING]
> **Work in progress (pre-`1.0`). Do not use in production.** Public APIs, internal kernels, and checkpoint formats may change between minor versions.

- **Arena memory:** tensors allocate from a flat `StoragePool`; weights persist below a mark while per-step activations and gradients reset in `O(1)` (`@budget(max_heap_allocs: 0)`).
- **Strided N-D tensors:** unified `shape` / `strides` / `offset` layout (`f32` and `f64`) with broadcasting and zero-copy views (`transpose`, `permute`, `slice`, `view`, `unsqueeze`, `squeeze`).
- **Reverse-mode autograd & SIMD:** pre-allocated Wengert tape and gradient store over `std.simd` AVX2 kernels (`6x16` FMA GEMM with L1 panel packing, 8-wide `exp` / `softmax`, and fused losses).
- **Explicit capabilities:** tensor math and autograd take no host permissions; random init requests `std.sys.Random` (replaceable with `SeededRandom`) and SHA-256 `BSPK` checkpoints request `std.sys.Fs`.

## Install

Requires [Blood `0.0.23`](https://blood-lang.org) and Clang 16+. From your Blood package:

```sh
blood pkg add github:gl00mt1t4n/bloodspark@v0.2.0 --caps Fs,Random # x-release-please-version
```

`--caps Fs,Random` is only needed for checkpoint I/O and random weight init; pure tensor compute and autograd require neither.

## The training loop

```rust
let mark = bloodspark.pool_mark(pool) // weights & optimizer state persist below this mark

for _ in 0..300 {
    bloodspark.tape_reset(mut tape)
    let l = bloodspark.linear_bind(mut tape, layer)
    let xv = bloodspark.tape_const(mut tape, x)
    let yv = bloodspark.tape_const(mut tape, y)

    let pred = bloodspark.linear_forward(mut pool, mut tape, l, xv)?
    let loss = bloodspark.mse_loss(mut pool, mut tape, pred, yv)?
    bloodspark.tape_backward_into(mut pool, tape, loss, mut grads)?
    let _ = bloodspark.adamw_step_tape(mut pool, mut opt, tape, grads)?

    bloodspark.pool_reset(mut pool, mark) // reclaim all step activations & grads in O(1)
}
```

See [Getting Started](./docs/getting-started.md) for the complete runnable program, or run the standalone regression and MNIST classifiers in [`examples/`](./examples/README.md):

```sh
blood run bloodspark_examples.regression.main --release
./examples/fetch_mnist.sh data/mnist && blood run bloodspark_examples.mnist.main --release
```

## Benchmark

Single-threaded (`1T`) 5-epoch MNIST training (`60,000` train / `10,000` test):

| Metric | [BloodSpark](./examples/mnist.blood) | [NumPy](./benchmarks/mnist/bench_pytorch_numpy.py) | [PyTorch](./benchmarks/mnist/bench_pytorch_numpy.py) | [Rust `candle`](./benchmarks/candle/src/bin/mnist.rs) |
| :--- | ---: | ---: | ---: | ---: |
| **5-epoch time** | **5.21 s** | 5.40 s | 6.89 s | 8.70 s |
| **Time / epoch** | **1,041 ms** | 1,080 ms | 1,379 ms | 1,741 ms |
| **Relative time** | **1.00x** | 1.04x | 1.32x | 1.67x |
| **Test accuracy** | 97.26% | 97.46% | 97.70% | 97.36% |

<sub>`784 -> 128 -> 10` ReLU MLP, cross-entropy, AdamW, `batch_size = 64`, strict IEEE-754 on `x86_64` Linux. NumPy uses OpenBLAS (handwritten backward); PyTorch uses MKL; `candle` uses `gemm`.</sub>

This is one workload, and BloodSpark is not fastest everywhere — see [`benchmarks/`](./benchmarks/README.md) for operator micro-benchmarks (`Blood`, `C`, `Rust`, `candle`, `NumPy`, `PyTorch`) and [`docs/roadmap.md`](./docs/roadmap.md) for remaining kernel gaps.

## Transformers (`v0.2`)

Attention and transformer building blocks, pure Blood, built on the same tape and arena as the MLP path:

| Area | Primitives |
| :--- | :--- |
| Normalization & activations | `RMSNorm`, `LayerNorm`, `GELU` |
| Embeddings & masking | `Embedding`, `causal_mask_f32` / `causal_mask_f64`, `masked_fill` |
| Attention | `sdpa`, `MultiHeadAttention` |
| Blocks & training | Pre-Norm `TransformerBlock`, `clip_grad_norm`, `cat2` / `var_cat2` |
| Decoding | `sample_logits`, `sample_greedy` |

End-to-end proofs, each run natively with `--release` on 1 CPU thread, with every training step under `@budget(max_heap_allocs: 0)`:

| Example | Task | Result | Time | Auto-warmed arena | Checkpoint |
| :--- | :--- | :--- | ---: | ---: | :--- |
| [`vit_mnist.blood`](./examples/vit_mnist.blood) | Vision Transformer on MNIST, 6 epochs, `60,000` train / `10,000` test | **`97.31%`** held-out accuracy (`9731/10000`) | `119.49 s` | `50.52 MB` | `284 KB` SHA-256 `BSPK`, bit-exact reload |
| [`tiny_gpt.blood`](./examples/tiny_gpt.blood) | Tiny character GPT on Tiny Shakespeare, `600` steps | `train_loss 4.17 -> 1.888`, `val_loss=2.022` | `27.45 s` | `97.59 MB` | `312 KB` SHA-256 `BSPK`, bit-exact reload, identical generation |

```sh
./examples/fetch_mnist.sh data/mnist && blood run bloodspark_examples.vit_mnist.main --release
./examples/fetch_shakespeare.sh data/shakespeare && blood run bloodspark_examples.tiny_gpt.main --release
```

## Status

| | |
| :--- | :--- |
| **Works today (`v0.2.0`)** | Single-threaded CPU (`f32` / `f64`) tensors & autograd, `Linear`, fused losses (`mse`, `l1`, `huber`, `smooth_l1`, `cross_entropy`), `Sgd`, `AdamW`, `BSPK` checkpoints | <!-- x-release-please-version -->
| **Landed on `main` (`v0.2` Transformers)** | `RMSNorm`, `LayerNorm`, `GELU`, `Embedding`, causal masking, `sdpa`, `MultiHeadAttention`, Pre-Norm `TransformerBlock`, ViT on MNIST, Tiny Char GPT |
| **In progress** | Multi-core CPU dispatch, `safetensors` |
| **Not supported yet** | `Conv2d` / CNN layers, GPU backends, low-precision & integer tensors (`f16`, `bf16`, `int64`, `bool`) |

See the CI-verified [PyTorch Coverage Ledger](./docs/COVERAGE.md) for every op's exact status and missing PyTorch kwargs.

## Documentation

[**Docs Hub**](./docs/README.md) · [Getting Started](./docs/getting-started.md) · [API Reference](./docs/api-reference.md) · [PyTorch Coverage](./docs/COVERAGE.md) · [Roadmap](./docs/roadmap.md) · [Engineering Handbook](./docs/handbook/README.md) · [ADRs](./docs/adr/README.md)

## Contributing

Read [CONTRIBUTING.md](./CONTRIBUTING.md) (and [AGENTS.md](./AGENTS.md) for coding agents), then run the full release gate from a clone:

```sh
./scripts/verify_release.sh
```

## License

[MIT](./LICENSE)
