# `flash-ltx-vae` (`v0.2.0`) — Pure Triton `SageNA3D V2` for LTX-2.5 DiffVAE

![flash-ltx-vae demo](assets/flash_ltx_vae_demo_480p.gif)

**`3.22×–3.42×` faster exact `k=11` (BF16 parity) LTX-2.5 DiffVAE on NVIDIA H100 (`2.61×–2.76×` on L4) — beating `natten 0.21.7` by `3.66×–4.08×` and `DiffVAEMode.COMBINED_COMPILE` by `1.55×–1.67×` at `<50%` VRAM, with `0s` compile warmup and ZERO `natten` wheel dependency.**

> **Commercial Licensing & GPU Optimization Sprints:** `SageNA3D V2` (`sage_na3d.py`) is free for personal, research, evaluation, and local ComfyUI use under PolyForm Noncommercial 1.0.0. For **commercial production licensing**, a **5-day fixed-fee GPU inference optimization sprint** (LTX-2.5, Wan 2.2, video VAEs, Triton/CUDA), or **remote ML Systems / GPU Kernel contracts**, reach out at **`premantchaudhari@gmail.com`** (or open a GitHub issue / DM).

---

## Verified Benchmarks (PyTorch `2.13.0+cu132`, Triton `3.7.1`, `natten 0.21.7`)

### 1. Isolated 3D Neighborhood Attention Slab `(1, 49, 120, 62, 4, 64)`, `k=(11, 11, 11)`
| GPU | `natten 0.21.7` BF16 (`W=62`) | Lightricks `triton_na` (`W=62`) | **`SageNA3D V2` (`W_core=52` Halo-Skipped)** | Speedup vs `natten` | Normalized (Full `W=62` equiv.) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **NVIDIA L4 (24 GB, Ada)** | `86.40 ms` | `108.00 ms` | **`21.16 ms`** (`max_diff=0.00391`) | **`4.08×`** | **`3.42×`** |
| **NVIDIA H100 (80 GB HBM3, Hopper)** | `14.83 ms` | `28.61 ms` | **`4.05 ms`** (`max_diff=0.00195`) | **`3.66×`** | **`3.07×`** |

*(Note: LTX-2.5 W-chunked attention pads 5 halo columns per side (`W=62`) and discards halo outputs. `SageNA3D V2` computes only the `52` core W columns while reading full K/V slabs — an architectural speedup `natten` cannot express. Tested on Ada L4 and Hopper H100; Blackwell B200 not yet tested.)*

### 2. Real End-to-End LTX-2.5 DiffVAE Decode (`k=11` Exact BF16 Parity, `0s` Compile Warmup)
| GPU & Workload | Stock `CHUNKED_EAGER` (`natten`) | Stock `COMBINED_COMPILE` (`torch.compile + natten`) | **`flash-ltx-vae v0.2` (`k=11` BF16 Parity)** | vs Stock | vs `COMBINED_COMPILE` |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **H100 — 480p 49f (`talking_head`)** | `1,427.8 ms` (`34.3 FPS`, `3.61 GB`) | `686.4 ms` (`71.4 FPS`, `6.42 GB`, `39.0s` warmup, `59.4 dB`) | **`442.8 ms` (`110.7 FPS`, `3.41 GB`, `65.7 dB`)** | **`3.22×`** | **`1.55×` faster, `-3.0 GB` VRAM** |
| **H100 — 720p 121f (`736×1280`)** | `7,419.8 ms` (`16.3 FPS`, `15.53 GB`) | `3,637.8 ms` (`33.3 FPS`, `31.33 GB`, `33.4s` warmup, `50.6 dB`) | **`2,172.0 ms` (`55.7 FPS`, `14.38 GB`, `63.6 dB`)** | **`3.42×`** | **`1.67×` faster, `-16.95 GB` VRAM (<half!)** |
| **L4 — 480p 49f (`talking_head`)** | `6,573.7 ms` (`7.5 FPS`, `3.59 GB`) | `4,142.2 ms` (`11.8 FPS`, `6.11 GB`) | **`2,378.4 ms` (`20.6 FPS`, `3.39 GB`, `65.7 dB`)** | **`2.76×`** | **`1.74×` faster, `-2.7 GB` VRAM** |
| **L4 — 720p 121f (`736×1280`)** | `37,512.9 ms` (`3.2 FPS`, `15.50 GB`) | **CUDA OOM (>22 GB)** | **`14,397.7 ms` (`8.4 FPS`, `14.36 GB`, `63.6 dB`)** | **`2.61×`** | **Runs where stock OOMs (`-23.1s`)** |

*Exact `k=11` attention parity against Stock BF16 `CHUNKED_EAGER` (63.6–65.7 dB PSNR; differences are BF16 accumulation rounding only, not bit-exact).*

*(Fixed-seed PSNR measured against Stock `CHUNKED_EAGER` reference. `COMBINED_COMPILE` uses `w_chunks=1`, which accounts for its `50.6 dB` delta vs chunked seam replication. Approximate presets on H100 720p 121f: `k=7` Balanced = `1,769.5 ms` / `68.4 FPS` [`4.19×`]; `k=5` Fast = `1,556.3 ms` / `77.8 FPS` [`4.77×`].)*

## Why `SageNA3D V2` Is 3.66×–4.08× Faster Than `natten`
1. **Isoperimetric 3D-Cube Query Tiling (`4×4×4 = 64` queries/CTA)**: Minimizes the 3D key-union bounding box (`14×14×14 = 2,744` keys vs `3,146` for 1D tiling) and saturates Tensor Cores (`M=64`).
2. **Zero-Divmod Inner Loop (`kh=2, kw=16`, `BLOCK_N=32`)**: Exploits `QW + K - 1 <= 14 <= 16` (power-of-2 bitmask/shift, zero runtime `%`/`//` instructions), hoists `mask_w`, `m_valid`, and `kw` strides out of all loops, hoists `mask_t` out of the `kh` loop, and divides `len_h=14` evenly (`7` tiles, zero wasted H-padding) for high SM occupancy.
3. **Halo-Skipped Query Grid + Fused Pre/Post Ops**: Eliminates ~25 unfused eager PyTorch ops per W-slab (from `v0.1.0` / `Lightricks/LTX-2#350`) and skips computing & projecting discarded halo columns.
4. **Zero `natten` Dependency**: Pure Triton (`torch>=2.3.0`, `triton>=3.0.0`), supporting BF16 & FP16, `B >= 1`, `int64`-safe pointer arithmetic (`1080p` / `w_chunks=1`), and CPU offloading.

## Installation & Quickstart

```bash
pip install --no-build-isolation .
```

```python
import flash_ltx_vae as flv

# Presets: "lossless" (k=11, 60-65 dB), "balanced" (k=7), "fast" (k=5)
flv.patch_ltx_diffvae(decoder, preset="lossless")

video = decoder(latents)

# Restore stock behavior at any time
flv.unpatch_ltx_diffvae(decoder)
```

Standalone zero-`natten` 3D Neighborhood Attention:
```python
from flash_ltx_vae import sage_na3d

out = sage_na3d(q, k, v, kernel_size=(11, 11, 11))
```

## Verification
```bash
pytest -v tests/test_parity.py
```

## License
**PolyForm Noncommercial 1.0.0** (see [LICENSE](LICENSE)). Free for personal, research, evaluation, and noncommercial use; commercial production use requires a commercial license (`premantchaudhari@gmail.com`).

*(Note: `v0.1.0` and upstream PR [Lightricks/LTX-2#350](https://github.com/Lightricks/LTX-2/pull/350) remain licensed under **Apache-2.0**.)*
