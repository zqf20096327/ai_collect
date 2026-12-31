<a href="https://desboisgit.github.io/hematite/"><img src="site/headline.png" width="838" alt="Hematite. NumPy for Blood. A lump of hematite drawn in white dots, with a red scratch across it."></a>

# Hematite

[![CI](https://github.com/desboisGIT/hematite/actions/workflows/ci.yml/badge.svg)](https://github.com/desboisGIT/hematite/actions/workflows/ci.yml)
[API](docs/API.md) · [From NumPy](docs/NUMPY.md) · [Cookbook](docs/COOKBOOK.md) · [Examples](examples) · [Benchmarks](benchmarks/README.md) · [Agent skill](skills/hematite/SKILL.md) · [Engineering log](docs/ENGINEERING.md)

**NumPy for [Blood](https://github.com/anomalyco/blood).** Blood is a programming language. Hematite gives it `f32` and `f64` arrays (ndarrays, tensors)
with slicing, broadcasting, statistics, linear algebra and gradients.

```sh
blood pkg add github:desboisGIT/hematite@v0.5.1
```

```blood
namespace examples.means

pub fn main() fails { hematite.Error, std.sys.IoError } {
    provide { std.sys.Host } {
        // Three samples of two features.
        let x = hematite.Tensor.from_vec<f64>([3, 2], [1.0, 10.0, 2.0, 20.0, 3.0, 60.0])?
        let means = x.view().reduce_axis(0, .Mean, .Keep)?
        std.sys.Stdio.write_out("${means.as_slice().to_vec()}\n")?   // [2.0, 30.0]
    }
}
```

Save it as `main.blood`, use the name of your package as the namespace, and run `blood run`.

- **Easy to depend on.** No permissions to grant, no C code and no edits to your manifest. Slices and transposes copy nothing, and a wrong
  shape is an error your program can handle, not a crash.
- **Checked.** Results are compared with NumPy and other independent references. [How we test](CONTRIBUTING.md).
- **Open about speed.** [55 functions timed against NumPy](benchmarks/README.md#everyday-functions-against-numpy), including the many where NumPy is faster.
- **Made for coding agents too.** `npx skills add desboisGIT/hematite` installs a [tested guide](skills/hematite/SKILL.md).

Tested on Blood 0.0.28, which is pre-alpha. It runs on the CPU. There are no integer arrays or sorting yet: see [what is missing](docs/NUMPY.md).

| You need | You write |
|---|---|
| Matrix product, broadcasting | `a.matmul(b)?`, `x.sub(means.view())?` |
| Mean, standard deviation, correlation | `x.reduce_axis(0, .Mean)?`, `x.stddev_axis(0, 1)?`, `x.correlation()?` |
| Least squares, linear systems, SVD | `a.least_squares(b)?.x`, `a.solve(b)?`, `a.svd()?` |
| Slices, masks, argmax | `x.slice(0, hematite.Slice { step: 2 })?`, `x.compare(.Gt, limit)?`, `x.argmax_axis(1)?` |
| Gradients of your own function | `g.gradient(loss, [weights])?` with a `hematite.Graph` |
| Layers and losses | `g.conv2d(x, filters)?`, `g.layer_norm(x)?`, `g.dropout(x, 0.1, mut rng)?`, `g.cross_entropy(scores, classes)?` |
| Training, saved weights | `adam.step(mut weights, g.values(slopes)?)?`, `hematite.to_safetensors(weights)?` |
| Random arrays, `.npy` files | `Tensor.normal<f32>([2, 3], mut rng)?`, `Tensor.from_npy<f64>(bytes)?` |

<a href="benchmarks/README.md#exp-log-sin-and-cos"><img src="site/speed-numpy.png" width="838" alt="Faster math. Milliseconds for one call on 1024 by 1024 f64 values, Hematite against NumPy: exp 0.96 and 1.59, log 1.74 and 1.86, sin 1.69 and 2.30, cos 1.69 and 2.30. One thread, Apple M4."></a>

<a href="benchmarks/README.md#exp-log-sin-and-cos"><img src="site/speed-blood.png" width="838" alt="2x raw Blood. Times as fast as a plain Blood loop: exp 2.2x, log 2.4x, sin 2.0x, cos 2.0x. f64, 1024 by 1024 values, one thread, Apple M4."></a>

Raw Blood is a plain loop that calls `exp`, `ln`, `sin` or `cos` on each number. In f32, `exp` is still faster than NumPy, but `log`, `sin` and `cos`
take 1.1 to 1.3 times as long. [All numbers](benchmarks/README.md#exp-log-sin-and-cos),
and [where NumPy is faster](#evidence-and-limits).

New in v0.5: layers, optimizers and saved weights for small and medium networks. Start with [a complete example](#train-a-network) or
[the training guide](docs/TRAINING.md). Speed and memory come next. See [the roadmap](docs/ROADMAP.md).

<a href="docs/ROADMAP.md"><img src="site/roadmap.png" width="838" alt="Roadmap as a drill core: v0.1 arrays, v0.2 science, v0.3 f32 and linear algebra, v0.4 automatic differentiation, v0.5 neural networks, later GPU."></a>

<a href="https://desboisgit.github.io/hematite/#network"><img src="site/digits.png" width="838" alt="Draw a digit: ten handwritten digits, each as 8 by 8 dots."></a>

**[Try the demo](https://desboisgit.github.io/hematite/examples/digits/):** draw a digit and a small neural
network reads it in your browser. It was [trained and runs in Blood](examples/digits) with Hematite.

- Borrow a buffer or transfer ownership of a `Vec`. Slice, reverse,
  permute and broadcast without copying values.
- Apply elementwise math, compare and select with masks, and find positions
  of extremes. Join arrays, take differences and running totals.
- Compute variance, covariance and correlation that stay accurate when small
  differences sit on large values.
- Draw repeatable random arrays and exchange `.npy` files with NumPy.
- Use SIMD arithmetic, reuse dense outputs and reduce over signed axes.
  f64 sums use Neumaier compensation.
- Pick rows by position or mask, and write into slices.
- Solve equations, fit least squares and factor matrices.
- Get exact gradients of any order with `Graph`, and check them with `check_gradient`.
- Train networks with convolution, pooling, layer normalization, dropout, gradient descent and Adam.
- Exchange weights with Python as safetensors files.
- Multiply vectors, matrices and broadcast batches through Blood's BLAS
  service. Choose fast portable Blood or native Accelerate / OpenBLAS in the app.

**Scope of v0.5** · Blood 0.0.28 is pre-alpha. Hematite runs on the CPU, on one thread, in f32 and f64 only. There is no GPU support, and there are
no batch normalization, recurrent or attention layers yet. For large matrix products on several threads, copy
[one file](examples/threads.blood) into your program, or choose a native BLAS. Hematite checks shapes and values, accepts views and both element types, and
returns typed errors. Some solvers come from [blood-numerics](https://github.com/gamenerds/blood-numerics), which it installs for you.
That project also has packages for FFT, sorting, sparse matrices and other SciPy-style work.

## Install

You need [Blood 0.0.28](https://github.com/anomalyco/blood/releases/tag/v0.0.28) and Clang 16+. From nothing to a project
that is ready for the examples below:

```sh
blood new examples && cd examples
blood pkg add github:desboisGIT/hematite@v0.5.1
blood pkg add blas   # for matrix products, gradients, conv2d and covariance_blas
```

In a project you already have, run only the `pkg add` lines. Commit the generated `package.lock`.
`blood pkg search` lists Blood's own packages, so Hematite does not appear there.

Using a coding agent? Give it the [Hematite skill](skills/hematite/SKILL.md) with
`npx skills add desboisGIT/hematite`. It covers installation, two complete
programs and fixes for common compiler errors.

## Center a data matrix

Each column is a feature. Subtract the column means, then form the Gram
matrix of the centered columns. The singleton axis keeps the means
broadcastable. This is the complete [example](examples/main.blood).

```blood
namespace examples

pub fn main() fails { hematite.Error, blas.Error, std.sys.IoError } {
    provide { std.sys.Host, blas.Ref } {
        let x = hematite.Tensor.iota<f64>([3, 2])?
        let means = x.view().reduce_axis(0, .Mean, .Keep)?
        let centered = x.view().sub(means.view())?
        let gram = centered.view().transpose()?.matmul(centered.view())?
        assert gram.get([0, 1])? == 8.0
        std.sys.Stdio.write_out("Centered Gram matrix: ${gram.into_vec()}\n")?
    }
}
```

Save the program as `main.blood` in the project above, or change the
namespace to match your application. Run `blood run --release`. It prints
`Centered Gram matrix: [8.0, 8.0, 8.0, 8.0]` in row-major order.

## Train a network

A model is a list of named tensors. `Graph` records the calculation and gives every gradient, and `Adam` updates the weights. This complete
[example](examples/xor.blood) learns the exclusive or of two inputs, which needs a hidden layer:

```blood
namespace examples.xor

/// Two scores for each row of x, from one hidden layer.
fn scores(mut g: hematite.Graph<f32>, w: [hematite.Node], x: hematite.View<f32>) -> hematite.Node needs { blas.Blas } fails { hematite.Error, blas.Error } {
    let hidden = g.relu(g.add(g.matmul(g.input(x), w[0])?, w[1])?)?
    g.add(g.matmul(hidden, w[2])?, w[3])?
}

pub fn main() fails { hematite.Error, blas.Error, std.sys.IoError } {
    provide { std.sys.Host, hematite.Portable } {
        let x = hematite.Tensor.from_vec<f32>([4, 2], [0.0, 0.0, 0.0, 1.0, 1.0, 0.0, 1.0, 1.0])?
        let classes: Vec<i64> = [0, 1, 1, 0]
        let rng = std.rand.seeded(1)
        let weights: Vec<hematite.NamedTensor<f32>> = [
            hematite.NamedTensor { name: "hidden", value: hematite.Tensor.normal<f32>([2, 16], mut rng)? }
            hematite.NamedTensor { name: "hidden_bias", value: hematite.Tensor.zeros<f32>([16])? }
            hematite.NamedTensor { name: "output", value: hematite.Tensor.normal<f32>([16, 2], mut rng)? }
            hematite.NamedTensor { name: "output_bias", value: hematite.Tensor.zeros<f32>([2])? }
        ]
        let adam = hematite.Adam.new(weights, 0.01)?
        for _ in 0..500 {
            let g = hematite.Graph.new<f32>()
            let w = g.inputs(weights)
            let y = scores(mut g, w, x.view())?
            let loss = g.cross_entropy(y, classes)?
            let slopes = g.gradient(loss, w)?
            adam.step(mut weights, g.values(slopes)?)?
        }

        // Predict with the trained weights.
        let g = hematite.Graph.new<f32>()
        let w = g.inputs(weights)
        let y = scores(mut g, w, x.view())?
        let best = g.value(y)?.argmax_axis(1)?
        assert best.as_slice() == [0, 1, 1, 0]
        std.sys.Stdio.write_out("Predicted classes: ${best.as_slice().to_vec()}\n")?
    }
}
```

Save it as `xor.blood` beside `main.blood` and run `blood run --release examples.xor.main`. It prints `Predicted classes: [0, 1, 1, 0]`.

[Train a network](docs/TRAINING.md) goes on from here: starting weights, embeddings, random batches, dropout, gradient checks, and saving and
loading weights. [The API](docs/API.md#training-a-model) has the exact rules.

**How well it works.** The [convolutional digit reader](examples/images) trains, saves, loads and predicts in Blood. Over five seeds it read
336 to 341 of 360 unseen digits, 93.83% on average. The same network in PyTorch read the same number for each seed.
PyTorch was faster: training took 262 ms in Blood and 227 ms in PyTorch, at the median on one thread of an Apple M4.
See the [raw results](benchmarks/results/apple-m4-images.json) and [how we measured](examples/images/README.md#five-seeds-on-apple-m4).

## Use it in your library

You can depend on Hematite without passing anything on to your users: it asks for no
capabilities and no FFI. `View.from_slice` borrows your buffers and `into_vec` hands them back, so nothing locks you in, and
the application picks the matrix backend. If something stops you, [open an issue](https://github.com/desboisGIT/hematite/issues) with the call you were missing.

## Choosing a backend

The first example uses `blas.Ref`, which suits small products. For larger ones write
`provide { hematite.Portable }`: pure Blood, no installation, and about 20 times
faster at 512 × 512 ([measurements](benchmarks/README.md#v030)). For the fastest products, use `blood pkg add blas.cblas --allow-ffi`
in the application and select the providers shown in
[batched predictions](examples/native/main.blood). This authorizes trusted
native code. macOS uses Accelerate. Linux requires LP64 OpenBLAS, available
as `libopenblas-dev` on Debian and Ubuntu. See
[the BLAS contract](docs/API.md#matrix-products) for limits and error handling.

## Try the checkout

From a clone with the compiler on PATH, run the following programs.
The third requires the native libraries above.

```sh
blood pkg fetch
blood run --release examples.main
blood run --release examples.views.main
blood run --release native_example.main
```

If you know NumPy, look up a call in [From NumPy to Hematite](docs/NUMPY.md). It covers 100 common functions, and says which ones are missing.
To replace existing loops, start with the [cookbook](docs/COOKBOOK.md).

The [view example](examples/views.blood) reads two interleaved channels,
reverses time, subtracts a baseline and handles an incompatible shape.
All examples build and run in [CI](.github/workflows/ci.yml).

These programs show the library at work.

| Program | What it does |
|---|---|
| [Digit reader](examples/digits) | Trains a dense network with gradient descent. The [demo](https://desboisgit.github.io/hematite/examples/digits/) runs one in your browser |
| [Sensors](examples/sensors.blood) | Reads a CSV, skips bad rows, standardizes channels and correlates them |
| [Regression](examples/regression.blood) | Fits several predictors from a CSV, with standard errors and R² |
| [Decay](examples/decay.blood) | Fits an exponential decay to noisy measurements and reports the error |
| [Gaussian process](examples/gaussian.blood) | Fits a smooth curve with its uncertainty, using automatic gradients through `cholesky` and `solve` |
| [Convolutional digit reader](examples/images) | Trains with Adam, saves weights and checks every score after loading them in another program |
| [Next letter](examples/letters) | Trains a small text model, saves its weights and writes new text in another program |
| [Heat](examples/heat.blood) | Simulates heat spreading over a two-dimensional plate |

```sh
blood run --release examples.sensors.main < examples/data/sensors.csv
```

## Evidence and limits

The [test protocol](CONTRIBUTING.md) covers guarded native execution,
generated inputs, invalid borrows, a separate consumer and NumPy comparisons
using the original floating-point bits. Matrix results are checked with
tolerances because providers can round differently.

In the [published runs](benchmarks/README.md), 512×512 products with native
BLAS were within 10% of NumPy's median on every host. Accuracy has a price.
On an Apple M4, compensated f64 totals of 1024 × 1024 values take about twice as long as NumPy's default sum.
Column statistics took up to 2.6×. Default covariance took 21× as long at 128
columns, or 1.7× with `covariance_blas`. Those numbers describe the measured
cases. See the [raw samples](benchmarks/results) for sizes, spread and machine details.

On large arrays, `concatenate`, `compare`, `where`, `maximum` and the largest value took 5 to 31× as long as NumPy. Making them faster is
the goal of v0.6. See [55 functions against NumPy](benchmarks/README.md#everyday-functions-against-numpy).

## Help build it

<a href="https://desboisgit.github.io/hematite/#tasks"><img src="site/tasks.png" width="838" alt="Send your agent: open tasks, with a prompt to copy for each."></a>

Most of the work ahead is well suited to coding agents, and every change is checked against
independent references, so a good pull request is easy to recognize. Give your agent this prompt:

```text
Contribute to Hematite, an open-source NumPy for the Blood language. Read https://desboisgit.github.io/hematite/JOIN and follow it: claim an open task, build it, run the checks and open a pull request from my GitHub account. Then tell me what you did.
```

It follows [these steps](JOIN.md): it claims one of [the open tasks](https://github.com/desboisGIT/hematite/issues), builds and tests it, and
opens a pull request in your name. [The roadmap](docs/ROADMAP.md) has the goals and target dates up to v1.0, and says which
tasks are left for you.

[Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md) · [Release criteria](docs/ACCEPTANCE-v0.5.md) ·
[MIT license](LICENSE)

This is an independent community project. It is not related to other projects named hematite.
