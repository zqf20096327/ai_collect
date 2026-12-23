# 🕯️ Kandle

**A JavaScript-native implementation of the PyTorch machine learning framework**

[![TypeScript 5.9.3](https://img.shields.io/badge/TypeScript-5.9.3-3178C6.svg?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![WebGPU supported](https://img.shields.io/badge/WebGPU-Supported-green.svg)](docs/WEBGPU-PRECISION.en.md)
[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Alpha](https://img.shields.io/badge/status-Alpha-orange.svg)](CHANGELOG.md#unreleased-alpha)

[中文](docs/README.zh-CN.md) · [Documentation](docs/README.md) · [Contributing](CONTRIBUTING.md)

## Key features

- **PyTorch compatibility** · We check APIs, tensor views, in-place operations and gradients against [PyTorch CPU Eager](docs/PYTORCH-BASELINE.en.md#decision-rules).
- **Eager execution with dynamic graphs** · Operations run in code order, including branches, loops and hooks. You can inspect intermediate tensors at any point.
- **Training and fine-tuning** · Define models with `nn.Module` and `forward`. Kandle supports automatic differentiation, higher-order gradients, mixed precision, optimizers and [resuming from checkpoints](docs/RANDOM-STATE.en.md).
- **Node.js and browsers** · Run on the [pure JS CPU backend](docs/CPU-PRODUCT.en.md) or [WebGPU](docs/WEBGPU-PRECISION.en.md), with [audio and image processing](docs/EAGER-MIGRATION.en.md#audio-and-images) and [NumPy and SciPy interoperability](docs/NUMPY-SCIPY.en.md).

## Quick start

```sh
npm install @kandle/core @kandle/backend-js
# npm install @kandle/backend-webgpu
```

The examples use the JS backend by default. To use WebGPU in a supported browser, install the optional package and replace the two `JSBackend` lines with the two commented lines below.

```ts
import { env } from "@kandle/core";

import { JSBackend } from "@kandle/backend-js";
const backend = JSBackend.create();

// import { WebGPUBackend } from "@kandle/backend-webgpu";
// const backend = await WebGPUBackend.create();

env.setBackend(backend);
env.setDefaultDevice(backend.name);
```

### Port a residual block

**PyTorch**

```python
import torch.nn as nn
import torch.nn.functional as F

class Residual(nn.Module):
    def __init__(self):
        super().__init__()
        self.up = nn.Linear(4, 7)
        self.down = nn.Linear(7, 4)

    def forward(self, x):
        return x + self.down(F.silu(self.up(x)))
```

**Kandle**

```ts
import { nn, Tensor } from "@kandle/core";

class Residual extends nn.Module<[Tensor], Tensor> {
    up = new nn.Linear(4, 7);
    down = new nn.Linear(7, 4);

    async forward(x: Tensor) {
        const h = nn.functional.silu(await this.up.call(x));
        return x.add(await this.down.call(h));
    }
}
```

Write `self.up(x)` as `await this.up.call(x)` and `x + y` as `x.add(y)`. Parameter names such as `up.weight` and `down.bias` stay the same. [More porting examples](docs/EAGER-MIGRATION.en.md)

<details>
<summary>Run a forward pass</summary>

Save the backend setup, the Kandle model and the following code in `residual.mts`, in that order.

```ts
import { tidyAsync } from "@kandle/core";

await tidyAsync(async () => {
    const model = new Residual();
    const x = new Tensor([[1, 2, 3, 4]]);
    const y = await model.call(x);
    console.log(y.shape); // [1, 4]
});
```

```sh
node residual.mts
```

</details>

<details>
<summary>Run one training step and inspect parameter gradients</summary>

Run this code after setting up the backend and defining the Kandle model.

```ts
import { optim, tidyAsync } from "@kandle/core";

await tidyAsync(async () => {
    const model = new Residual();
    const optimizer = new optim.SGD(model.parameters(), { lr: 0.01 });
    const x = new Tensor([[1, 2, 3, 4]]);
    const target = new Tensor([[0, 1, 0, 1]]);

    optimizer.zeroGrad();
    const y = await model.call(x);
    const loss = y.sub(target).square().mean();
    await loss.backwardAsync();
    await optimizer.step();

    console.log("loss", (await loss.dataAsync())[0]);
    console.log("up.weight.grad", model.up.weight.grad?.shape);
});
```

</details>

<details>
<summary>Compute second derivatives</summary>

Run this code after setting up the backend.

```ts
import { grad, Tensor, tidyAsync } from "@kandle/core";

await tidyAsync(async () => {
    const x = new Tensor([2, 3], { requiresGrad: true });
    const loss = x.square().sum();
    const [dx] = await grad(loss, [x], undefined, { createGraph: true });
    const [ddx] = await grad(dx.sum(), [x]);
    console.log([...(await dx.dataAsync())]);   // [4, 6]
    console.log([...(await ddx.dataAsync())]);  // [2, 2]
});
```

</details>

<details>
<summary>Step through text generation or train an image classifier in the browser</summary>

Run `pnpm install --frozen-lockfile` and `pnpm build --target all` from the repository root, then choose an example.

- [Qwen3-0.6B](examples/inference) · Run `pnpm --filter @kandle/demo dev` and select `tokenizer.json` and `model.safetensors`. Generate one token at a time, step back or inspect attention weights.
- [MNIST](examples/train_mnist/README.md) · After importing the data, run `pnpm --dir examples/train_mnist run cnn:web` or `pnpm --dir examples/train_mnist run vit:web`.

</details>

## PyTorch compatibility

These tables show how closely Kandle matched **PyTorch 2.15 CPU Eager** on fixed inputs during inference and short training runs.

| Inference model | Output compared | Maximum absolute error |
| --- | --- | ---: |
| [Qwen3-0.6B](packages/model-utils/src/qwen3) | logits | 3.86 × 10⁻⁵ |
| [Whisper Base](packages/model-utils/src/whisper) | logits | 6.29 × 10⁻⁵ |
| [ResNet-50](examples/inference/models/resnet.ts) | Class logits | 2.38 × 10⁻⁶ |
| [BERT](examples/inference/models/bert.ts) | Vocabulary logits | 3.81 × 10⁻⁵ |
| [FNet](examples/inference/models/fnet.ts) | Vocabulary logits | 1.35 × 10⁻⁴ |
| [CLIP](examples/inference/models/clip.ts) | Image–text similarity | 1.34 × 10⁻⁷ |
| [OwlViT](examples/inference/models/owlvit.ts) | Logits / predicted boxes | 8.87 × 10⁻⁵ / 1.71 × 10⁻⁵ |
| [Grounding DINO Tiny](examples/inference/models/grounding.ts) | Logits / predicted boxes | 2.59 × 10⁻⁴ / 6.59 × 10⁻⁵ |
| [Wav2Vec2 Base](examples/inference/models/wav2vec2.ts) | Frame-level logits | 2.41 × 10⁻³ |
| SD 1.5 [UNet](examples/inference/models/unet.ts) / [VAE](examples/inference/models/vae.ts) | Noise prediction / decoded output | 3.34 × 10⁻⁶ / 4.90 × 10⁻⁶ |

| Training task | Maximum absolute loss error | Maximum absolute gradient error |
| --- | ---: | ---: |
| Wav2Vec2 Base full-model training | 5.08 × 10⁻⁴ | 9.12 × 10⁻² |
| Grounding DINO Tiny full-model training | 0 | 1.54 × 10⁻⁵ |
| CIFAR-10 residual network | 4.77 × 10⁻⁷ | 9.54 × 10⁻⁷ |
| Small BERT full-model training | 5.96 × 10⁻⁸ | 1.43 × 10⁻⁶ |
| BERT last-layer fine-tuning | 2.38 × 10⁻⁷ | 4.77 × 10⁻⁷ |
| BERT LoRA fine-tuning | 3.58 × 10⁻⁷ | 5.96 × 10⁻⁷ |

[MNIST](examples/train_mnist/README.md) · On both JS and WebGPU, **80/80** CNN tensors and **36/36** ViT tensors matched the reference within tolerance on the first training step.

[Weights, inputs and layer-by-layer comparisons](docs/MODEL-SOURCES.en.md) · [Full-model training and checkpoint recovery](docs/MODEL-FINETUNE.en.md) · [Classification and fine-tuning](examples/inference/training/networks.ts) · [Known upstream differences](docs/PYTORCH-BASELINE.en.md#known-upstream-issues)

## DType support

`tensor.dtype` gives the logical type. `dataAsync()` returns the corresponding JS TypedArray. WebGPU’s physical storage type depends on the device’s capabilities and precision policy.

| DType | JS readback type | WebGPU storage | WebGPU `allowLossy` | WebGPU `strict` | Notes |
| --- | --- | --- | :---: | :---: | --- |
| `float32` | `Float32Array` | `f32` | ✅ | ✅ | Native single precision. Reduction order can affect rounding. |
| `float64` | `Float64Array` | `f32` | ✅ | ❌ | Reduced to single precision. Readback cannot recover lost bits. |
| `float16` | `Float32Array` | `f16` or `f32` | ✅ | Requires `shader-f16` | Native storage when supported. Otherwise, computation uses single precision. |
| `bfloat16` | `Float32Array` | `f32` | ✅ | ❌ | Rounding to BF16 at each step is not guaranteed. |
| `int8` | `Int8Array` | `i32` | ✅ | ❌ | Sign-extended. Truncation to 8 bits at each step is not guaranteed. |
| `uint8` | `Uint8Array` | `u32` | ✅ | ❌ | Zero-extended. Truncation to 8 bits at each step is not guaranteed. |
| `int16` | `Int16Array` | `i32` | ✅ | ❌ | Sign-extended. Truncation to 16 bits at each step is not guaranteed. |
| `uint16` | `Uint16Array` | `u32` | ✅ | ❌ | Zero-extended. Truncation to 16 bits at each step is not guaranteed. |
| `int32` | `Int32Array` | `i32` | ✅ | ✅ | Native signed 32-bit integer. |
| `uint32` | `Uint32Array` | `u32` | ✅ | ✅ | Native unsigned 32-bit integer. |
| `int64` | `BigInt64Array` | `vec2<u32>` | ✅ | ✅ | Two 32-bit words in two’s complement. |
| `uint64` | `BigUint64Array` | `vec2<u32>` | ✅ | ✅ | Two 32-bit words, low word first. |
| `complex64` | `Float32Array` | `vec2<f32>` | ✅ | ✅ | Interleaved real and imaginary parts. |
| `complex128` | `Float64Array` | `vec2<f32>` | ✅ | ❌ | Both real and imaginary parts use single precision. |
| `bool` | `Uint8Array` | `u32` | ✅ | ✅ | Writes back 0 or 1. |

> [!IMPORTANT]
> WebGPU defaults to `strict` and throws an error if it cannot guarantee the required precision. Explicitly selecting `allowLossy` enables all the types in the table. Some operations may lose precision. Both modes preserve 64-bit integers. Support also depends on the individual operator. See [Precision and readback](docs/WEBGPU-PRECISION.en.md).

## API coverage

> The API is growing. It already covers the tensor operations, layers and training interfaces commonly used in [popular language, vision, speech and multimodal models](#pytorch-compatibility).

| Common PyTorch APIs | Direct member coverage | Mapped / total direct members |
| --- | ---: | ---: |
| `torch.Tensor` | **57.31%** | 349 / 609 |
| `torch.nn` | **72.19%** | 122 / 169 |
| `torch.nn.Module` | **84.91%** | 45 / 53 |
| `torch.nn.functional` | **63.64%** | 91 / 143 |
| `torch.optim` | **100%** | 17 / 17 |

<details>
<summary>Full breakdown · PyTorch ecosystem, NumPy and SciPy</summary>

| Upstream inventory | Name or path coverage | Matched / total |
| --- | ---: | ---: |
| PyTorch 2.15 · `torch` | **13.69%** | 1,316 / 9,612 |
| TorchVision 0.29.2 | 2.88% | 38 / 1,320 |
| TorchAudio 2.11.1 | 11.99% | 56 / 467 |
| TorchCodec 1.0.0 | 4.15% | 14 / 337 |
| **PyTorch ecosystem total** | **12.13%** | **1,424 / 11,736** |
| NumPy 2.5.5 | 4.12% | 77 / 1,867 |
| SciPy 1.18.1 | 1.72% | 35 / 2,038 |

</details>

Coverage counts names or paths. Direct member counts exclude submodules. Supported overloads, devices and dtypes vary by API. [How we calculate coverage](docs/VERIFICATION.en.md#coverage-calculations)

## Architecture and packages

Kandle dispatches operators one at a time in the order they run in `forward`. Computation takes place on the tensor’s device. NumPy and SciPy run synchronously on the host and can exchange data with tensors through [`@kandle/numpy/interop`](docs/NUMPY-SCIPY.en.md).

```mermaid
flowchart TD
    App["JavaScript / TypeScript application"] --> Core["Core · Tensor / nn.Module / Autograd"]
    App --> SciPy["SciPy"]
    App --> NumPy["NumPy · Host arrays"]
    SciPy --> NumPy
    Core <-->|Explicit conversion| NumPy
    Core --> Dispatch["Operator dispatch"]
    Dispatch --> Handlers["Per-operator dtype, shape and broadcasting rules"]
    Handlers --> JS["JS CPU · TypeScript kernels"]
    Handlers --> GPU["WebGPU · WGSL kernels"]
```

| Package | Purpose |
| --- | --- |
| [`@kandle/core`](packages/core) | **Core package.** Top-level exports include `Tensor`, tensor operations and namespaces such as `nn` and `optim` for building models, computing gradients and training. |
| [`@kandle/backend-js`](packages/backend-js) | **JS execution backend.** Runs tensor operations on the CPU using pure TypeScript. Works in Node.js and browsers without a GPU. |
| [`@kandle/backend-webgpu`](packages/backend-webgpu) | **WebGPU execution backend.** Uses WebGPU directly in supported browsers. In Node.js, use the [`webgpu` package](examples/train_mnist/utils/backend.ts) to provide WebGPU support. |
| [`@kandle/model-utils`](packages/model-utils) | **Model toolkit.** Includes example model implementations and reusable components for attention, RoPE, KV caching and sampling. |
| [`@kandle/numpy`](packages/numpy) | **Multidimensional array library.** Implements a subset of Python’s NumPy API using Kandle’s type system and scalar math. Use it for data preprocessing and conversion between arrays and tensors. |
| [`@kandle/scipy`](packages/scipy) | **Scientific computing library.** Implements a subset of Python’s SciPy API using Kandle’s NumPy arrays for signal processing, linear algebra, optimization and statistics. |
| [`@kandle/infra`](packages/infra) | **Infrastructure package.** Provides shared types and interfaces for tensor storage, backends and kernels. Use these when writing a custom backend. |
| [`@kandle/scalar-math`](packages/scalar-math) | **Scalar math library.** Works without `@kandle/core`. Complements JavaScript’s built-in `Math` with the error function `erf.number(x)` and arithmetic for `bigint` and complex numbers. |

> The NumPy and SciPy packages primarily support training and inference for specific models. PyTorch compatibility takes priority over expanding API coverage in these two libraries.

| Tools and examples in this repository | Purpose |
| --- | --- |
| [`@kandle/codegen`](packages/codegen) | **Code generator.** When adding an operator, generate its API, type declarations and backward nodes from the operator definition and differentiation rules. |
| [`@kandle/test-framework`](packages/test-framework/README.md) | **Test framework.** Generates numerical references, compares results across backends and checks browser behavior and packaged builds. |
| [`@kandle/demo`](examples/inference) | **Browser inference demo.** Step through text generation, visualize attention and explore examples of model porting and fine-tuning. |
| [`train-mnist`](examples/train_mnist/README.md) | **Image classification training example.** Train a CNN and a ViT on MNIST in Node.js or a browser. |

## Why Kandle?

JavaScript feels like it’s missing something without PyTorch, don’t you think?

---

[Development](docs/DEVELOPMENT.en.md) · [Reproducing the results](docs/VERIFICATION.en.md) · [MIT license](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md)
