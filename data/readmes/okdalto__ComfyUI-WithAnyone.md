# ComfyUI-WithAnyone

ComfyUI nodes for WithAnyone: FLUX.1-dev image generation that keeps the identity of one to four reference faces (non-commercial weights).

[Paper](https://arxiv.org/abs/2510.14975) · [Original code](https://github.com/Doby-Xu/WithAnyone) · [Weights](https://huggingface.co/WithAnyone/WithAnyone) · [Comfy Registry](https://registry.comfy.org/nodes/ComfyUI-WithAnyone)

![WithAnyone](assets/preview.jpg)

## Installation

In ComfyUI-Manager, search for `ComfyUI-WithAnyone` and install it. Or by hand:

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/okdalto/ComfyUI-WithAnyone.git
cd ComfyUI-WithAnyone
pip install -r requirements.txt
```

Restart ComfyUI. The nodes are in the **WithAnyone** category. Run `pip` in the Python environment ComfyUI uses. A CUDA GPU is required.

## Models

Download these files by hand:

| File | From | Put it in |
|---|---|---|
| `flux1-dev.safetensors` | [black-forest-labs/FLUX.1-dev](https://huggingface.co/black-forest-labs/FLUX.1-dev) (gated) | `ComfyUI/models/diffusion_models` |
| `vae/diffusion_pytorch_model.safetensors` | [black-forest-labs/FLUX.1-dev](https://huggingface.co/black-forest-labs/FLUX.1-dev) (gated) | `ComfyUI/models/vae` |
| `withanyone.safetensors` | [WithAnyone/WithAnyone](https://huggingface.co/WithAnyone/WithAnyone) | `ComfyUI/models/diffusion_models` |
| `clip_l.safetensors`, `t5xxl_fp16.safetensors` | [comfyanonymous/flux_text_encoders](https://huggingface.co/comfyanonymous/flux_text_encoders) | `ComfyUI/models/clip` |
| the whole repository | [google/siglip-base-patch16-256-multilingual](https://huggingface.co/google/siglip-base-patch16-256-multilingual) | `ComfyUI/models/diffusers/siglip-base-patch16-256-multilingual` |

FLUX.1-dev is gated: log in to Hugging Face and accept its license on the model page first. With the Hugging Face CLI, run this in the folder that contains `ComfyUI`:

```bash
hf auth login
hf download black-forest-labs/FLUX.1-dev flux1-dev.safetensors --local-dir ComfyUI/models/diffusion_models
hf download black-forest-labs/FLUX.1-dev vae/diffusion_pytorch_model.safetensors --local-dir ComfyUI/models
hf download WithAnyone/WithAnyone withanyone.safetensors --local-dir ComfyUI/models/diffusion_models
hf download comfyanonymous/flux_text_encoders clip_l.safetensors t5xxl_fp16.safetensors --local-dir ComfyUI/models/clip
hf download google/siglip-base-patch16-256-multilingual --local-dir ComfyUI/models/diffusers/siglip-base-patch16-256-multilingual
```

The InsightFace `antelopev2` face model downloads by itself into `models/` inside this node's folder the first time the loader runs.

## Nodes

### WithAnyone Model Loader

| Input | Type | Default | Meaning |
|---|---|---|---|
| `ipa_name` | file in `diffusion_models` | | `withanyone.safetensors` |
| `flux_name` | file in `diffusion_models` | | `flux1-dev.safetensors` |
| `siglip_name` | folder in `diffusers` | | `siglip-base-patch16-256-multilingual` |
| `lora_name` | file in `loras` | `None` | Optional. LoRA to merge into FLUX. It has to use the `lora_unet_` key names; other formats are ignored. |
| `lora_weight` | FLOAT, 0–1 | 0.8 | Optional. Strength of the LoRA. |

Output: `withAnyone_pipeline` (WITHANYONE_PIPELINE).

### WithAnyone BBox Calculator

| Input | Type | Default | Meaning |
|---|---|---|---|
| `box_pos_x`, `box_pos_y` | FLOAT, 0–1 | 0.5 | Center of the face box, as a fraction of the image width and height. |
| `box_width`, `box_height` | FLOAT, 0–1 | 0.5 | Size of the box, as a fraction of the image width and height. |

Outputs: `bbox_string` (STRING), `debug_img` (IMAGE), a drawing of the box.

### WithAnyone Single Person Conditioning

| Input | Type | Default | Meaning |
|---|---|---|---|
| `withAnyone_pipeline` | WITHANYONE_PIPELINE | | From the loader. |
| `ref_img` | IMAGE | | Reference image with a single face. Only the first image of a batch is used. |
| `bbox` | STRING | empty | Optional. Where the face goes, from the BBox Calculator. |

Outputs: `person_conditioning` (PERSON_CONDITIONING), `debug_bbox_image` (IMAGE).

### WithAnyone Sampler

| Input | Type | Default | Meaning |
|---|---|---|---|
| `conditioning` | CONDITIONING | | Text prompt, from CLIP Text Encode. |
| `withAnyone_pipeline` | WITHANYONE_PIPELINE | | From the loader. |
| `person1` to `person4` | PERSON_CONDITIONING | | One Single Person Conditioning per person. Only the first is required. |
| `seed` | INT | 42 | Random seed. |
| `num_steps` | INT | 25 | Denoising steps. |
| `width`, `height` | INT, 256–2048 | 1024 | Size of the result. |
| `siglip_weight` | FLOAT, 0–1 | 0.8 | Weight of the SigLIP image features. The ArcFace face embedding gets the rest. |

Outputs: `image` (LATENT), `debug_bbox_image` (IMAGE), a drawing of all boxes.

### Extractor nodes

WithAnyone ArcFace Embedding Extractor (`withAnyone_pipeline`, `ref_img` → `arcface_infos`) and WithAnyone SigLIP Embedding Extractor (`withAnyone_pipeline`, `arcface_infos` → `siglip_embeddings`) are from an earlier version. The current sampler takes its faces from Single Person Conditioning and does not use them.

### Usage

1. Load one of the example workflows below and select your own files in the loaders.
2. Use one reference image per person, each with a single face, and one Single Person Conditioning node for each of them.
3. Use a BBox Calculator per person to say where the face goes. Give a box to every person or to none. Without boxes, a layout is picked at random from a fixed list.
4. Adjust `siglip_weight` in the sampler. Higher values keep more of the reference but may follow the text prompt less.
5. Connect the sampler's `image` output to VAE Decode.

## Example workflows

Drag a file into ComfyUI. All of them place three people with bounding boxes.

- [workflow.png](examples/workflow.png)
- [workflow_lora.png](examples/workflow_lora.png), with a LoRA
- [workflow_multiple.json](examples/workflow_multiple.json)
- [workflow_multiple_lora.json](examples/workflow_multiple_lora.json), with a LoRA

The reference images and LoRA files selected in them are not included.

## Known issues

- `assert 'detection' in self.models` in the loader: the `antelopev2` archive unpacks into a second folder of the same name. The loader fixes this by itself. If the error remains, move the files from `models/antelopev2/antelopev2/` up to `models/antelopev2/` in this node's folder.
- The FLUX transformer is loaded whole onto the GPU in bfloat16. There is no offloading option.

## Credits and citation

WithAnyone is by Hengyuan Xu, Wei Cheng, Peng Xing, Yixiao Fang, Shuhan Wu, Rui Wang, Xianfang Zeng, Daxin Jiang, Gang Yu, Xingjun Ma and Yu-Gang Jiang. The code in `WithAnyone/` comes from [Doby-Xu/WithAnyone](https://github.com/Doby-Xu/WithAnyone). [Doby-Xu](https://github.com/Doby-Xu) also contributed the multi-person and LoRA support of these nodes.

```bibtex
@article{xu2025withanyone,
  title={WithAnyone: Towards Controllable and ID-Consistent Image Generation}, 
  author={Hengyuan Xu and Wei Cheng and Peng Xing and Yixiao Fang and Shuhan Wu and Rui Wang and Xianfang Zeng and Gang Yu and Xingjun Ma and Yu-Gang Jiang},
  journal={arXiv preprint arxiv:2510.14975},
  year={2025}
}
```

## License

| Part | License |
|---|---|
| Code in this repository | [Apache-2.0](LICENSE), as in the original WithAnyone code |
| WithAnyone weights | [FLUX.1 [dev] Non-Commercial License](https://huggingface.co/WithAnyone/WithAnyone/blob/main/LICENSE.md) |
| FLUX.1-dev | [FLUX.1 [dev] Non-Commercial License](https://huggingface.co/black-forest-labs/FLUX.1-dev/blob/main/LICENSE.md) |
| InsightFace `antelopev2` | [Non-commercial research only](https://github.com/deepinsight/insightface#license) |
| SigLIP, CLIP-L and T5 files linked above | Apache-2.0, as stated on their model pages |

WithAnyone, FLUX.1-dev and `antelopev2` are for non-commercial use only. The WithAnyone authors allow academic research and non-commercial experiments, and commercial use of FLUX.1-dev needs a separate license from Black Forest Labs.

## More ComfyUI nodes

[PersonaLive](https://github.com/okdalto/ComfyUI-PersonaLive) · [FlashPortrait](https://github.com/okdalto/ComfyUI-FlashPortrait) · **WithAnyone** · [VideoMaMa](https://github.com/okdalto/ComfyUI-VideoMaMa) · [Video-As-Prompt](https://github.com/okdalto/ComfyUI-Video-As-Prompt) · [Color-Matcher](https://github.com/okdalto/ComfyUI-Color-Matcher) · [NTSC](https://github.com/okdalto/ComfyUI-NTSC)
