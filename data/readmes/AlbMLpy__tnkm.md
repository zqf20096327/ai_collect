<p align="center">
  <img
    src="https://raw.githubusercontent.com/AlbMLpy/tnkm/main/docs/assets/logo.png"
    width="160"
    alt="TNKM logo">
</p>

<h1 align='center'>Tensor Network Kernel Machines (TNKM)</h1>

[![Documentation](https://github.com/albmlpy/tnkm/actions/workflows/docs.yml/badge.svg)](https://albmlpy.github.io/tnkm/)
[![Test](https://github.com/albmlpy/tnkm/actions/workflows/tests.yml/badge.svg)](https://github.com/albmlpy/tnkm/actions/workflows/tests.yml)
[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21841905-blue)](https://doi.org/10.5281/zenodo.21841905)

TNKM is a [JAX](https://github.com/google/jax)-based library for machine learning with tensor-network parameterizations.

It combines kernel methods with low-rank tensor decompositions to build scalable models with explicit rank control.

TNKM is intended for research in machine learning, system identification, and time-series modeling.

## Features

- **CP and TT tensor-network kernel machines**
- **Polynomial**, **Fourier**, **B-spline** and other feature maps
- **Alternating Least Squares (ALS)** and **gradient-based optimization** ([Optax](https://github.com/google-deepmind/optax))
- **Explicit rank control** for balancing model complexity and expressiveness
- **JAX-native implementation** with JIT compilation and hardware acceleration

## Installation

### From PyPI

```bash
pip install tnkm
```

### From source

```bash
git clone https://github.com/AlbMLpy/tnkm.git
cd tnkm
pip install .
```

## Quick example

Fit a CP-based tensor-network kernel machine with polynomial features:

```python
import jax.numpy as jnp

from tnkm.models import CPKM
from tnkm.optim import train_als
from tnkm.features import ProductFeatures, PolyFeature

d_dim = 2
x = jnp.ones((32, d_dim))
y = jnp.ones((32,))

features = ProductFeatures((PolyFeature(4, k_col=i) for i in range(d_dim)))
model = CPKM(features, rank=2, seed=0)

train_als(model, x, y, n_epoch=3, gamma_w=1e-3, beta_e=1.0)
y_pred = model.predict(x)
```

## Documentation

Available at [https://albmlpy.github.io/tnkm](https://albmlpy.github.io/tnkm).

## Contributing

Contributions to `tnkm` are welcome. If you would like to report issues,
suggest improvements, or contribute code, please see
[CONTRIBUTING.md](https://github.com/AlbMLpy/tnkm/blob/main/CONTRIBUTING.md) for development guidelines,
installation instructions, and information about the contribution workflow.


## Citation

TNKM is an open-source research software project. If you use TNKM in academic work, please cite the software:

> Albert Saiapin and Kim Batselier. (2026). *tnkm: A JAX Framework for Tensor Network Kernel Machines*. Zenodo. https://doi.org/10.5281/zenodo.21841905

For the scientific background and methodology, please also cite the associated research paper:

> Albert Saiapin and Kim Batselier. (2026). *Tensor Network Kernel Machines: A JAX Framework for Machine Learning and Nonlinear System Identification*. https://arxiv.org/abs/2608.07043

If you find the project useful, consider [starring the repository on GitHub](https://github.com/AlbMLpy/tnkm).

## License

MIT License
