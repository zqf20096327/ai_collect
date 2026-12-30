# YARIMASUNE

Fast inference engines for the text-to-speech model [ZONOS3-Small](https://huggingface.co/Zyphra/ZONOS3-Small). The official runtime targets H100 GPUs (40–73 GiB VRAM); YARIMASUNE runs the same 61B MoE (3.9B active) 44.1 kHz model on consumer GPUs, free cloud GPUs, CPUs, and Vulkan GPUs.

[日本語](README.ja.md)

## What it does

Two independent engines live in this repository. Pick the one that matches your hardware.

| Engine | Target hardware | Stack | Highlights |
|---|---|---|---|
| [`python/`](python/README.md) | NVIDIA GPUs (2× Tesla T4, L4, RTX 24 GB, A100) | PyTorch, Triton | Custom NVFP4 MoE kernels (`dp4a` on `sm_75`), 24+24 layer dual-T4 pipeline, non-uniform expert pruning |
| [`zig/`](zig/README.md) | x86-64 Linux CPU (AVX2 + FMA) and optional Vulkan 1.2 GPU | Zig, GLSL | No PyTorch or ONNX Runtime required; 8-bit non-expert quantization and voice row caching |

## Quick start

### NVIDIA GPU (`python/`)

Requires Python 3.10+, PyTorch 2.5+, Triton 3.2+, and a CUDA GPU (`sm_75` or newer).

```bash
git clone https://github.com/iiinno/YARIMASUNE.git
cd YARIMASUNE/python
pip install -e ".[gpu]"
yarimasune info
```

### CPU / Vulkan (`zig/`)

Requires x86-64 Linux (AVX2 + FMA), Zig 0.17.1, and 44 GB of free disk space.

```bash
git clone https://github.com/iiinno/YARIMASUNE.git
cd YARIMASUNE/zig
zig build --release=fast
scripts/download_weights.sh
zig-out/bin/yarimasune-zig quantize
```

## Usage

See each engine's README for full options and calibration details:

- NVIDIA GPU: [`python/README.md`](python/README.md)
- CPU / Vulkan: [`zig/README.md`](zig/README.md)

## Measured highlights

Measured on real hardware (see each engine README for methodology and full tables):

- **Dual Tesla T4 (`2× 14.56 GiB`, `sm_75`, avg 144 experts/layer)**: 32 takes (181.9 s audio) in **16.53 s** (RTF 0.0909 / 11× real-time), 64 takes (365.8 s audio) in **30.17 s** (RTF 0.0825 / 12× real-time), peak VRAM 12.81 + 12.50 GiB.
- **Single T4 MoE kernel (47 layers, `b=12`)**: `dp4a_grouped_experts` runs in **44.23 ms** vs 386.37 ms baseline (**8.74×** speedup, 120.5 GB/s effective bandwidth).
- **Zig / Vulkan parity vs official fp32**: token rows match on all 7 test texts; decoded waveform SNR is **68–84 dB** on CPU and **39–69 dB** on GPU (official bf16 decoder reference: 27–40 dB).

## License

[Apache License 2.0](LICENSE). The model and its official implementation are by [Zyphra](https://github.com/Zyphra/ZONOS3-Small) (Apache-2.0).
