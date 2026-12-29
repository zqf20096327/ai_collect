# cssneuralnets

I compiled a neural network into CSS.

The resulting stylesheet correctly classified 9,752 of 10,000 handwritten digits from the official MNIST test set. Every weighted sum, ReLU activation, output score and class selection happens inside the browser's CSS engine.

No JavaScript inference, WebAssembly or WebGPU.

![Recording of a digit being drawn, hidden activations changing, and CSS updating the prediction and ten class scores](assets/demonstration.gif)

[Run the demo](#try-it-yourself) · [Compiler](cascading/__init__.py) · [Benchmarks](limits/results/engines.csv) · [Technical report](limits/REPORT.md) · [Reproduction](docs/reproduction.md)

## Results

| Model | Minified CSS | Brotli | Official MNIST accuracy | Median evaluation in Chrome |
|---|---:|---:|---:|---:|
| Original | 322,587 B | 39,938 B | 97.52% | 7.9 ms |
| Sparse distilled | 88,062 B | 9,387 B | 97.30% | 2.8 ms |
| Affine augmented | 79,716 B | 8,620 B | 97.06% | 2.0 ms |

The original got the most digits right. Among these three, the affine-augmented model had the smallest stylesheet. The sparse distilled model gained 24 correct answers for 767 extra compressed bytes.

The timings are from an Apple M4. After 20 warmups the harness writes 196 pixels per image, then times a forced computed-style read of the winner. Input writes are measured separately. All **90,000 classifications** across three models and three browser engines matched the corresponding numerical references. [Measurements](limits/results/engines.csv) · [Benchmark harness](limits/browser.py)

## Try it yourself

From a clone, serve the repository root with any static HTTP server:

```sh
git clone https://github.com/0xyjad/cssneuralnets.git
cd cssneuralnets
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [the drawing instrument](http://127.0.0.1:8000/demo/) or [the JavaScript-free MNIST worksheet](http://127.0.0.1:8000/limits/strict.html). Both use the original model. The models are already compiled. You can also open either HTML file directly from disk.

## How does this work?

```text
y = max(0, w1*x1 + w2*x2 + b)
```

For two inputs, a neuron can be written as one CSS declaration:

```css
--h0: max(0, calc(
    var(--x0) * 0.721 +
    var(--x1) * -0.342 +
    0.113
));
```

The trained model takes a 14×14 grayscale image, evaluates 64 hidden neurons, then produces ten class scores, or logits. Every coefficient is a number literal in the stylesheet. Here is the first hidden activation from the actual export:

```css
--h0_0: max(0, 0.1661 + var(--t0_0_0) + var(--t0_0_32) + var(--t0_0_64) + var(--t0_0_96) + var(--t0_0_128) + var(--t0_0_160));
```

Each partial sum contains up to 32 nonzero weighted inputs. Registered numeric properties materialize the partial sums and activations as computed numbers. Without registration, substituting a variable into multiple later expressions can repeatedly expand the same token stream. The two-input feasibility probe reproduces the difference. [Generated stylesheet](demo/model.css) · [Expansion probe](experiments/probe.py)

For a digit with index `i` and score `s`, the stylesheet computes `i + 10 * sign(maxScore - s)`. A maximum-scoring digit keeps its index. Every lower score receives a penalty of ten. Taking the minimum selects the winner, including the lowest index in a tie. A CSS counter displays that integer.

```mermaid
flowchart LR
  A[MNIST training images] --> B[Train dense network offline]
  B --> C[Compile learned weights to CSS]
  C --> D[Standalone stylesheet]
  P[Canvas or native HTML controls] --> X[CSS pixel properties]
  X --> H[Weighted sums and ReLU]
  D --> H
  H --> L[Ten logits]
  L --> W[CSS argmax and digit counter]
```

## What does JavaScript do?

The drawing instrument captures pointer strokes, rasterizes and centers them, pools pixels, and writes the intensities into CSS custom properties. It reads the computed winner to measure evaluation time. The activation matrix and score bars bind directly to CSS values. [Complete JavaScript](demo/input.js)

To check the boundary yourself, disable JavaScript in browser settings and reload the MNIST worksheet. Select a grayscale image or click pixels in the binary grid. Inspect `--x0`, `--h0_0`, `--s0` and `--winner` on the form as the displayed digit changes. Radio selectors supply stored pixel intensities. Checkbox selectors use `:has(:checked)`. A separate 8×8 strict demo uses a linear model trained on binarized scikit-learn Digits. [MNIST worksheet source](limits/strict.html) · [8×8 worksheet source](demo/strict.html)

## Compile your own model

Install from the repository root with `python -m pip install .` in a Python environment. This example writes a standalone stylesheet for a randomly initialized classifier. Substitute trained weights for useful predictions.

```python
from torch import nn
from cascading import compile_css

model = nn.Sequential(nn.Linear(4, 8), nn.ReLU(), nn.Linear(8, 3)).eval()
compile_css(model, output="model.css")
```

Link the stylesheet, set `--x0` through `--x3` on an element with class `network`, and put an `<output class="prediction"></output>` inside it. The exporter supports real-valued Linear layers, optional bias, ReLU and nested Sequential containers. Use one exported model per document because property registrations are document-wide. [API and HTML example](limits/README.md#python-api) · [Trained PyTorch example](limits/example.py)

## Making the stylesheet smaller

A zero weight can disappear from CSS entirely. Inputs that share an integer coefficient can be summed before multiplying. The students learned with fixed sparsity masks, quantized weights, and soft targets from the original network. Additional training with affine-transformed digits produced the 8,620-byte model. Low-rank factorization, binary weights and ternary weights were also tested.

![Development accuracy against Brotli size for all 21 configurations, with a detail panel highlighting the three models evaluated in browsers](assets/compression.png)

The plot uses 3,000 development images for model selection. The table above uses the full official test set. Brotli measures the transfer size of the model CSS alone. The smallest student in the search occupied 858 Brotli bytes and reached 56.97% development accuracy. [All 21 configurations](limits/results/frontier.csv) · [Experiment ledger](limits/LEDGER.md)

## Cross-browser verification

For each stylesheet, Playwright supplied all 10,000 official images to Google Chrome 159.0.8154.113, Firefox 162.0.1 and Playwright WebKit 27.2 on macOS. Each engine produced exactly the correct-answer counts shown above. Across 900,000 computed logits, the largest absolute difference from the numerical reference was 0.000194. The archive includes per-image logits, winners and timings for each engine. WebKit here refers to the Playwright build. [Raw observations](limits/results/) · [Pairwise numerical differences](limits/results/pairwise.csv)

## Limitations

- The official test set had already been evaluated during baseline research. On a reserved 3,000-image audit split, the sparse and augmented students scored 96.77% and 96.50%. That split also had historical exposure through baseline model selection.
- Thresholding the original model's grayscale test inputs to binary gave 90.88% in Python. Accuracy on independently drawn freehand digits remains unmeasured.
- Evaluation latency depends on the browser, hardware, DOM shape and property inheritance. The timings exclude frame scheduling and painting. [Timing controls](limits/results/paired.json)
- The browser needs registered numeric custom properties, CSS math including `sign()`, and relational selectors for the strict controls. Each coefficient is unrolled into CSS. The experiments establish performance for small fixed-size dense networks. Larger networks, convolutions and dynamic graphs are outside the compiler's tested scope.

## Reproducing the results

The CPU workflow includes checksum-verified MNIST loading, seeded training, export, tests with document JavaScript disabled, and per-engine benchmarks. The original and optimized models are both checked in. [Commands and environment](docs/reproduction.md) · [Baseline results](RESULTS.md) · [Optimized experiments](limits/REPORT.md)

## Prior art

Graham's CSS quadrant classifier used a trained network and CSS counters. Evan King's ONNX.css compiles graphs to stylesheets and demonstrates handwritten digit classification. TensorFlow.js provides an established browser ML runtime. This repository contributes a scriptless MNIST worksheet, a dense PyTorch exporter, a measured compression frontier and full-test comparisons of CSS evaluation in three engines. [Quadrant classifier](https://dev.to/grahamthedev/pure-css-neural-network-aiits-easier-that-you-think-f02) · [ONNX.css](https://onnx.css.evanking.io/) · [TensorFlow.js](https://www.tensorflow.org/js) · [Research references](limits/PRIOR_ART.md)

## License

Original project code is available under the [MIT license](LICENSE). MNIST sample pixels and their adaptations carry separate attribution and license terms. [Data notices](docs/data.md)
