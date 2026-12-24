# ComfyUI-FlashPortrait

ComfyUI nodes for FlashPortrait: long portrait animation driven by a video, built on Wan2.1.

[Paper](https://arxiv.org/abs/2512.16900) · [Project page](https://francis-rings.github.io/FlashPortrait) · [Original code](https://github.com/Francis-Rings/FlashPortrait) · [Weights](https://huggingface.co/FrancisRing/FlashPortrait) · [Comfy Registry](https://registry.comfy.org/nodes/ComfyUI-FlashPortrait)

![FlashPortrait](assets/figures/main.png)

A reference image gives the identity and a driving video gives the motion and expression. Long videos are processed in overlapping windows.

## Installation

In ComfyUI-Manager, search for `ComfyUI-FlashPortrait` and install it. Or by hand:

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/okdalto/ComfyUI-FlashPortrait.git
cd ComfyUI-FlashPortrait
pip install -r requirements.txt
```

Restart ComfyUI. The nodes are in the **FlashPortrait** category. Run `pip` in the Python environment ComfyUI uses. Loading every model in bf16 takes about 40 GB of VRAM.

## Models

With `download_missing` on, the loader downloads both repositories the first time it runs, about 140 GB in total. To place them yourself, use these folders:

| Model | Size | Folder |
|---|---|---|
| [Wan-AI/Wan2.1-I2V-14B-720P](https://huggingface.co/Wan-AI/Wan2.1-I2V-14B-720P) | 82 GB | `ComfyUI/models/flash_portrait/Wan2.1-I2V-14B-720P/` |
| [FrancisRing/FlashPortrait](https://huggingface.co/FrancisRing/FlashPortrait) | 58 GB | `ComfyUI/models/flash_portrait/FlashPortrait/` |

## Nodes

### FlashPortrait Model Loader

| Input | Type | Default | Meaning |
|---|---|---|---|
| `precision` | `bf16`, `fp16`, `fp32` | `bf16` | Number format of the models. |
| `GPU_memory_mode` | `default`, `sequential_cpu_offload`, `model_cpu_offload_and_qfloat8` | `default` | `default` keeps every model on the GPU. `sequential_cpu_offload` moves each layer to the GPU only while it runs, which is slower. `model_cpu_offload_and_qfloat8` stores the transformer in float8 (see known issues). |
| `download_missing` | BOOLEAN | on | Download the models when their folders are missing or empty. |

Outputs: `pipe` (FLASH_PORTRAIT_PIPE), `face_align_models` (FACE_ALIGN_MODELS).

### FlashPortrait Feature Extractor

| Input | Type | Default | Meaning |
|---|---|---|---|
| `face_align_models` | FACE_ALIGN_MODELS | | From the loader. |
| `images` | IMAGE | | Frames of the driving video. |
| `source_fps` | FLOAT | 25.0 | Passed through to the `fps` output. |
| `context_size` | INT | 51 | Together with `context_overlap`, decides how many frames are kept, see below. |
| `context_overlap` | INT | 30 | See `context_size`. |

Outputs: `head_emo_features` (HEAD_EMO_FEAT), `fps` (FLOAT), `total_frames` (INT).

### FlashPortrait Sampler

| Input | Type | Default | Meaning |
|---|---|---|---|
| `pipe` | FLASH_PORTRAIT_PIPE | | From the loader. |
| `head_emo_features` | HEAD_EMO_FEAT | | From the feature extractor. |
| `image` | IMAGE | | Reference image. Only the first image of a batch is used. |
| `prompt` | STRING | `The man is singing` | Text prompt. |
| `negative_prompt` | STRING | a list of flaws, in Chinese | Only used when `text_cfg_scale` is not 1.0. |
| `seed` | INT | 42 | Random seed. |
| `steps` | INT | 30 | Denoising steps. The authors recommend 30 to 50. |
| `cfg_scale` | FLOAT, 0–20 | 1.0 | Not used. Kept so that older workflows still load. |
| `guidance_scale` | FLOAT | 4.0 | Its value does not change the strength. It must stay above 1.0 when `text_cfg_scale` is not 1.0. |
| `text_cfg_scale` | FLOAT | 1.0 | Strength of the text prompt. 1.0 means no extra guidance. |
| `emo_cfg_scale` | FLOAT | 4.0 | Strength of the driving expression. At 1.0 or lower the expression is still used, but without extra guidance. |
| `max_size` | INT | 720 | Length of the longer side of the output. Both sides are rounded down to a multiple of 16. |
| `shift` | FLOAT | 5.0 | Not used. The scheduler always runs with shift 5.0. |
| `context_size` | INT | 51 | Window size in latent frames (4 video frames each). |
| `context_overlap` | INT | 30 | Overlap of the windows in latent frames. More overlap improves quality and takes longer; the authors recommend 10 to 40. |

Output: IMAGE, the generated frames.

### Length of the result

The output is shorter than the driving video, by up to 24 frames with the defaults. The extractor keeps `context_size` + n × (`context_size` − `context_overlap`) frames, which is 51, 72, 93 and so on with the defaults, and repeats the last frame when the video is shorter than `context_size`. The sampler then rounds down to 4n + 1 frames and drops the first one.

## Example workflows

Drag [flash_portraits_example.json](examples/flash_portraits_example.json) into ComfyUI, then choose your own portrait and driving video. The input files are not included.

## Known issues

- `GPU_memory_mode` takes effect after loading. Every mode first puts all models on the GPU, so the peak while loading stays the same.
- `model_cpu_offload_and_qfloat8` only converts the transformer to float8. It does not move any model to the CPU.
- Every driving frame should show a face at least 96 pixels wide and high. Frames without one are skipped, which shifts the motion, and the extractor stops with an error when there is none at all.
- The loader only checks that a model folder is not empty. If a download was interrupted, delete that folder and run the loader again.
- The speed-up described in the paper (Adaptive Latent Prediction) is not included. Its inference code is still listed as open in the original repository.
- Open report: ComfyUI closes while the transformer is loading ([issue #8](https://github.com/okdalto/ComfyUI-FlashPortrait/issues/8)).

Training and standalone inference code are in the [original repository](https://github.com/Francis-Rings/FlashPortrait).

## Credits and citation

FlashPortrait is by Shuyuan Tu, Yueming Pan, Yinming Huang, Xintong Han, Zhen Xing, Qi Dai, Kai Qiu, Chong Luo and Zuxuan Wu. Many thanks to them for sharing it. It builds on [Wan2.1](https://github.com/Wan-Video/Wan2.1), [PD-FGC](https://github.com/Dorniwang/PD-FGC-inference), [FantasyPortrait](https://github.com/Fantasy-AMAP/fantasy-portrait) and [VideoX-Fun](https://github.com/aigc-apps/VideoX-Fun).

```bibtex
@article{tu2025flashportrait,
  title={FlashPortrait: 6$\times$ Faster Infinite Portrait Animation with Adaptive Latent Prediction},
  author={Tu, Shuyuan and Pan, Yueming and Huang, Yinming and Han, Xintong and Xing, Zhen and Dai, Qi and Qiu, Kai and Luo, Chong and Wu, Zuxuan},
  journal={arXiv preprint arXiv:2512.16900},
  year={2025}
}
```

## License

| Part | License |
|---|---|
| Code in this repository | [Apache-2.0](LICENSE), as in the original FlashPortrait code. Third-party parts are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) |
| Expression encoder from PD-FGC, in `wan/models/pdf.py` | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| FlashPortrait weights | [Apache-2.0](https://huggingface.co/FrancisRing/FlashPortrait) |
| Wan2.1-I2V-14B-720P weights | [Apache-2.0](https://huggingface.co/Wan-AI/Wan2.1-I2V-14B-720P) |

The weight licenses are the ones on the model cards.

## More ComfyUI nodes

[PersonaLive](https://github.com/okdalto/ComfyUI-PersonaLive) · **FlashPortrait** · [WithAnyone](https://github.com/okdalto/ComfyUI-WithAnyone) · [VideoMaMa](https://github.com/okdalto/ComfyUI-VideoMaMa) · [Video-As-Prompt](https://github.com/okdalto/ComfyUI-Video-As-Prompt) · [Color-Matcher](https://github.com/okdalto/ComfyUI-Color-Matcher) · [NTSC](https://github.com/okdalto/ComfyUI-NTSC)
