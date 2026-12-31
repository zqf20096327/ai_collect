<h1 align="center">
  <img src="assets/axon.svg" width="80" height="80" alt=""><br>
  AXON
</h1>

AXON is a native IDE for Python notebooks, built with Rust and GPUI. Run code in a local Jupyter kernel, get type hints across cells with Pyrefly, and use Lens to inspect tensors and gradients from a PyTorch training step.

[![PyTorch code for a gated residual network beside its recorded architecture, activations and distribution in AXON Lens](docs/screenshots/axon-network.png)](docs/screenshots/axon-network.png)

<p align="center">
  <a href="docs/screenshots/axon-spirals.png"><img src="docs/screenshots/axon-spirals.png" width="49%" alt="Three spiral classes and the decision regions learned by a PyTorch classifier"></a>
  <a href="docs/screenshots/axon-tensor.png"><img src="docs/screenshots/axon-tensor.png" width="49%" alt="Wave interference plotted alongside a 24 × 32 tensor heatmap, histogram and autograd links"></a>
</p>

AXON is in early development. Linux is the primary platform. [Apple Silicon macOS](GUIDE.md#macos-on-apple-silicon) and [Windows x64](GUIDE.md#windows-x64) support are experimental.

Get platform packages and checksums from [GitHub Releases](https://github.com/karthik132007/AXON/releases). For source development and pull requests, use `dev` and follow the [contribution guide](CONTRIBUTING.md).

## Getting started

On Linux, install Rust, uv and the [native dependencies](GUIDE.md#arch-linux-prerequisites). Run these commands from the repository root.

```sh
./scripts/setup.sh
cargo run --locked --release -- examples/makemore.ipynb
```

Press **Ctrl+Enter** to run a cell or **Ctrl+Shift+P** to open the command palette.

Opening a notebook runs no code. When you run a cell, [run history](GUIDE.md#local-run-history) saves its source locally by default. Use **Toggle run history** before running sensitive code.

## Resources

[User guide](GUIDE.md) · [Examples](examples/) · [Roadmap](ROADMAP.md) · [Contributing](CONTRIBUTING.md) · [License](LICENSE)
