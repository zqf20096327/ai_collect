# MiniAutograd

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![CI](https://github.com/sihem-gherissi/mini-autograd/actions/workflows/ci.yml/badge.svg)

Scalar and NumPy Tensor reverse-mode automatic differentiation engine, neural network primitives, central finite-difference gradient checking, benchmarks, and an interactive computational graph visualizer.

## Architecture

```mermaid
flowchart LR
  A["Inputs & Weights"] --> B["Forward Pass (Value / Tensor)"]
  B --> C["Computational Graph DAG"]
  C --> D["Loss Function (MSE / BCE)"]
  D --> E["Topological Sort"]
  E --> F["Backward Pass (Gradients)"]
  F --> G["Optimizer (SGD Momentum / Adam)"]
  G --> A
```

## Features
- Scalar engine (`Value` in `engine.py`): `+`, `-`, `*`, `/`, `**`, `relu`, `tanh`, `sigmoid`, `exp`, `log`, topological `backward()`, and JSON/DOT export.
- NumPy Tensor engine (`Tensor` in `tensor.py`): `matmul` (`@`), broadcasting-aware `_unbroadcast`, `sum`, `mean`, `T`, and vectorized activations.
- Neural networks (`nn.py`): `Module`, `Neuron`, `Layer`, `MLP`, `TensorLinear`, `TensorMLP`, `mse_loss`, `tensor_mse_loss`, and `binary_cross_entropy_loss`.
- Optimizers (`optim.py`): `SGD` (with `momentum`) and `Adam` (with bias correction) supporting both `Value` and `Tensor`.
- Gradient checking (`tests/test_grad_check.py`): central finite-difference verification with `eps=1e-6` and `tol=1e-6`.
- Interactive visualizer (`web/index.html`, `style.css`, `app.js`): live SVG DAG coloring edges by gradient sign (positive/negative) and scaling stroke width by `|grad|`.

## Benchmarks (Scalar vs Tensor)

Measured with `python benchmarks/bench.py` (Python 3.11 + NumPy 2.1.3):

| Workload | Scalar (ms) | Tensor NumPy (ms) | Speedup |
| --- | ---: | ---: | ---: |
| `MLP [2, 16, 16, 1]` x10 steps | 92.33 | 2.06 | 44.9x |
| `XOR [2, 8, 1]` x100 epochs | 68.31 (loss 0.00002) | 11.63 (loss 0.00010) | 5.9x |

## Quick Start

```python
import numpy as np
from mini_autograd import Adam, Tensor, TensorMLP, tensor_mse_loss

x = Tensor(np.array([[0, 0], [0, 1], [1, 0], [1, 1]], dtype=np.float64), requires_grad=False)
y = Tensor(np.array([[0], [1], [1], [0]], dtype=np.float64), requires_grad=False)
model = TensorMLP(2, [8, 1], activation="tanh", output_activation="sigmoid", seed=7)
opt = Adam(model.parameters(), lr=0.08)

for _ in range(100):
    loss = tensor_mse_loss(model(x), y)
    opt.zero_grad()
    loss.backward()
    opt.step()
```

## Verification

```bash
python -m unittest discover -s tests -p "test_*.py" -v
python benchmarks/bench.py
```

## License
MIT License. See [LICENSE](LICENSE).
