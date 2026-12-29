# HmAI MAGI-2 for ComfyUI

**Alpha, very experimental.** Expect bugs and changes.

Runs [MAGI-2](https://huggingface.co/sand-ai/MAGI-2), Sand AI's 482B audio-video model, on one GPU, 1.8 to 2.3 times as fast as the best code we found (December 2026).

> **Non-commercial use only.** This pack is modified from MAGI-2 and is released under the [MAGI Model Community License v1.0](LICENSE), including its Acceptable Use Policy. The model files have the same license.

![Leopard clip, 848 x 480, 16 steps, made with this pack](https://raw.githubusercontent.com/Hearmeman24/Magi2-ComfyUI-HmAI/main/assets/leopard.webp)

## Speed

INT4-ConvRot weights, 5 s clips with sound, measured in ComfyUI. Seconds per step (a clip has 16):

| | 848 x 480, 12.5 fps | 896 x 512, 25 fps |
| --- | ---: | ---: |
| RTX PRO 6000 (96 GB), ComfyUI-MAGI2Wrapper + PRO 6000 patch + SageAttention | 13.7 | 28.7 * |
| **RTX PRO 6000 (96 GB), this pack** | **6.0** | **15.8** |

\* Same code, measured outside ComfyUI.

A 16-step 480p clip takes 105 s, or 145 s in a fresh ComfyUI. On an RTX 5090 with 64 GB of RAM it takes 8 minutes.

Quality is the same: on identical inputs, one step differs from full 16-bit math by 3.3% (video) and 2.5% (sound). For the older code it is 3.4% and 2.5%.

What makes it faster:

- INT8 kernels that gather, multiply, activate and route the 4-bit experts in two passes
- Expert weights are copied to the GPU ahead of time, while other layers compute
- Fused INT8 kernels for attention inputs and outputs, dense layers, routing and residuals

## Memory

The experts are 219 GiB. They fill free VRAM first, then RAM. What is left is read from disk in every step, so RAM decides the speed. Seconds per step:

| Card | RAM | VRAM used | 848 x 480, 12.5 fps | 896 x 512, 25 fps | 1280 x 720, 25 fps |
| --- | ---: | ---: | ---: | ---: | ---: |
| RTX PRO 6000 | 192 GB or more | 92 GB | 6.0 | 15.8 | 43 |
| RTX 5090 on PCIe 5.0 x8 | 256 GB \* | 29 GB | 8.7 | 17 | 47 |
| RTX 5090 | 64 GB, 7 GB/s SSD | 29 GB | 27 | 28 | 53 |

\* Simulated on a machine with less RAM: several layers shared the same weights.

## Install

Tested on Linux with Python 3.12, PyTorch 2.11 (CUDA 13.0) and Triton 3.6. Windows is not tested. From the `ComfyUI` folder:

```bash
git clone https://github.com/Hearmeman24/Magi2-ComfyUI-HmAI custom_nodes/Magi2-ComfyUI-HmAI
python -m pip install -r custom_nodes/Magi2-ComfyUI-HmAI/requirements.txt
python custom_nodes/Magi2-ComfyUI-HmAI/download.py
```

`download.py` fetches about 305 GB into `models/magi2` (`--dry-run` shows the sizes).

SageAttention is optional but faster. It needs the CUDA toolkit (`nvcc`); `12.0` is for RTX PRO 6000 and RTX 50 cards:

```bash
git clone https://github.com/thu-ml/SageAttention && cd SageAttention
TORCH_CUDA_ARCH_LIST="12.0" python -m pip install --no-build-isolation --no-deps .
```

Restart ComfyUI and open a workflow from [`example_workflows`](example_workflows): text to video or image to video, both 480p. The first step of a session is slow because the weights are read from disk.

## Tested model files

| File | In `models/magi2/` |
| --- | --- |
| [MAGI-2 INT4-ConvRot](https://huggingface.co/mesmertech/MAGI-2-INT4-ConvRot) | `MAGI-2-INT4-ConvRot/` |
| [Qwen3.5-27B](https://huggingface.co/Qwen/Qwen3.5-27B) (BF16 text encoder) | `text_encoder/` |
| [MAGI-2 TurboVAED](https://huggingface.co/sand-ai/MAGI-2-TurboVAED) (video decoder) | `turbo_vae/` |
| [EAR VAE](https://huggingface.co/earlab/EAR_VAE) (audio decoder) | `ear_vae.pyt` |
| [Wan 2.2 VAE](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B) (first frame, references) | `Wan2.2_VAE.pth` |

## Limits

- Only the INT4-ConvRot weights are supported.
- 5 s is the longest clip tested. At 1280 x 720, 25 fps, it needs 28 GB of free VRAM.
- The weights stay in RAM between clips. ComfyUI's **Unload Models** button releases them, and so does turning off `keep_in_ram` in **Load Model**, after each clip.
- Memory settings are automatic. `vram_gb` and `ram_gb` in **Load Model** override them.

## Credits

[Sand AI](https://github.com/SandAI-org/MAGI-2) (MAGI-2), [mesmerlord](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper) (the wrapper this backend comes from, and the INT4 weights), [hibalos](https://github.com/hibalos/magi2-single-gpu-bench) (PRO 6000 patch), [SageAttention](https://github.com/thu-ml/SageAttention). Third-party code is listed in [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
