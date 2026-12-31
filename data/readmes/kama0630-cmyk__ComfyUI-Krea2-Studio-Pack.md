# Krea 2 Pro Studio v3.0

![Krea 2 Pro Studio v3.0](assets/banner_krea2_v3.png)

**One face. Any outfit. Up to four people.**

A ComfyUI workflow for Krea 2, for characters, group shots, architecture, landscapes, and products.

## New in v3.0

- **Five modes in one file:** single image, character factory, multi-character, structure control, and inpaint / outpaint.
- **Outfit photos as they are:** load a photo of someone wearing the outfit. The background and the wearer's face are removed for you.
- **1 to 4 people:** give each person a face photo and an outfit photo, and add a background photo if you like.
- **3D camera and light stage:** set the angle and lighting with your mouse.
- **Refine Faces Once More:** one button that brings faces closer to your reference photos.
- **Restore strength:** choose 30, 50, or 100% to keep skin and hair natural, at the original size or 2K.

Detailers and LoRA slots are still here. The v2.0 workflows are also in the `workflows` folder.

## Install

1. Search for `Krea 2 Studio Pack` in ComfyUI-Manager, or install from [Comfy Registry](https://registry.comfy.org/nodes/krea2-studio-pack) (`comfy node install krea2-studio-pack`).
2. Drop [`Krea2_Pro_Studio_v3.0.json`](workflows/Krea2_Pro_Studio_v3.0.json) onto ComfyUI and click **Install Missing Custom Nodes**.
3. Download the models below, then restart ComfyUI.

**Node packs**

| Used for | Pack |
| :--- | :--- |
| The workflow itself | [rgthree-comfy](https://github.com/rgthree/rgthree-comfy), [ComfyUI-Impact-Pack](https://github.com/ltdrdata/ComfyUI-Impact-Pack) |
| Modes 2 and 3 (face and outfit) | [ComfyUI-RedNodeStudio](https://github.com/RedNodeAI/ComfyUI-RedNodeStudio), [ComfyUI-RMBG](https://github.com/1038lab/ComfyUI-RMBG) |
| Refine Faces Once More | [comfyui-krea2edit](https://github.com/lbouaraba/comfyui-krea2edit) |
| Mode 4 and detailers | [comfyui_controlnet_aux](https://github.com/Fannovel16/comfyui_controlnet_aux), [ComfyUI-Krea2-Ostris-Edit](https://github.com/ostris/ComfyUI-Krea2-Ostris-Edit) |
| Mode 5 (AnyPaint) | [krea2-anypaint](https://github.com/alexw5702-afk/krea2-anypaint) |
| Custom slot `6-5` (bring your own detector) | [ComfyUI-Impact-Subpack](https://github.com/ltdrdata/ComfyUI-Impact-Subpack) |

## Models

| Used for | File | Folder in `ComfyUI/models/` |
| :--- | :--- | :--- |
| Required | [`krea2_raw_int8_convrot.safetensors`](https://huggingface.co/Comfy-Org/Krea-2/resolve/main/diffusion_models/krea2_raw_int8_convrot.safetensors) | `diffusion_models/` |
| Required | [`krea2_turbo_lora_rank_64_bf16.safetensors`](https://huggingface.co/Comfy-Org/Krea-2/resolve/main/loras/krea2_turbo_lora_rank_64_bf16.safetensors) | `loras/krea2/` |
| Required | [`qwen3vl_4b_int8_convrot.safetensors`](https://huggingface.co/Comfy-Org/Krea-2/resolve/main/text_encoders/qwen3vl_4b_int8_convrot.safetensors) | `text_encoders/` |
| Required | [`qwen_image_vae.safetensors`](https://huggingface.co/Comfy-Org/Krea-2/resolve/main/vae/qwen_image_vae.safetensors) | `vae/` |
| Modes 2 and 3 | [`krea2_turbo_int8_convrot.safetensors`](https://huggingface.co/Comfy-Org/Krea-2/resolve/main/diffusion_models/krea2_turbo_int8_convrot.safetensors) | `diffusion_models/` |
| Modes 2 and 3 | [`krea2_identity_edit_v2_r128.safetensors`](https://huggingface.co/conradlocke/krea2-identity-edit/resolve/main/krea2_identity_edit_v2_r128.safetensors) | `loras/krea2/` |

<details>
<summary><strong>Optional files</strong></summary>

| Used for | File | Folder in `ComfyUI/models/` |
| :--- | :--- | :--- |
| Fast 3-step gear | [`krea2_turbo_3step_rank_64_lora_comfyui.safetensors`](https://huggingface.co/lvladikov/Krea2-Turbo-Distill-3step-LoRA/resolve/main/krea2_turbo_3step_rank_64_lora_comfyui.safetensors) | `loras/krea2/` |
| Layout variety | [`krea2_turbo_sda_v1.0_comfy.safetensors`](https://huggingface.co/F16/krea2-turbo-sda/resolve/main/krea2_turbo_sda_v1.0_comfy.safetensors) | `loras/krea2/` |
| Mode 4 Depth | [`depth-control-lora.safetensors`](https://huggingface.co/Patil/Krea-2-depth-controlnet/resolve/main/depth-control-lora.safetensors) **(rename it to `krea2_patil_depth_control_lora.safetensors`)** | `loras/krea2/` |
| Mode 4 Pose | [`krea2_turbo_openpose_controlnet.safetensors`](https://huggingface.co/thedeoxen/Krea-2-pose-controlnet/resolve/main/krea2_turbo_openpose_controlnet.safetensors) | `loras/krea2/` |
| Mode 4 Style | [`krea2_style_reference.safetensors`](https://huggingface.co/Comfy-Org/Krea-2/resolve/main/loras/krea2_style_reference.safetensors) | `loras/krea2/` |
| Mode 5 | [`krea2_anypaint_rank32.safetensors`](https://huggingface.co/yijunwang2/krea2-anypaint/resolve/main/krea2_anypaint_rank32.safetensors) | `loras/krea2/` |
| Detailers | [`sam_vit_b_01ec64.pth`](https://dl.fbaipublicfiles.com/segment_anything/sam_vit_b_01ec64.pth) | `sams/` |
| 2K output | [`seedvr2_3b_int8_convrot.safetensors`](https://huggingface.co/Comfy-Org/SeedVR2/resolve/main/diffusion_models/seedvr2_3b_int8_convrot.safetensors) | `diffusion_models/` |
| 2K output | [`seedvr2_ema_vae_fp16.safetensors`](https://huggingface.co/Comfy-Org/SeedVR2/resolve/main/vae/seedvr2_ema_vae_fp16.safetensors) | `vae/` |
| Hair cleanup for outfit photos | [`segformer_clothes`](https://huggingface.co/1038lab/segformer_clothes) (all files) | `RMBG/segformer_clothes/` |

</details>

You can also run `python download_optional_models.py` from the GitHub copy of this pack to download most of these files.

## Quick Start

1. Write a prompt in `[1-1]` and run. The first image appears in `[1-9]`.
2. Pick a mode in `[1-5]`, then press the number key with the same number (`2` to `5`) to jump to its photo slots. Press `1` to come back. For your own character, choose `2. Char Factory` and load a face in `[2-1]` and an outfit in `[2-3]`.
3. In `3. Multi-Char`, load two faces in `[3-1]` and `[3-2]`. Outfits, a third and fourth face, and the background start off, so select the slots you need and press `Ctrl+B` to turn them on.
4. When you like the image, switch `[1-6]` to `2. Instant Save`, or `3. Polish & Save` to refine it first.

Every area has its own note that says what it does, what to load, and how to use it. Keys `6`, `7`, and `8` open detailers, finishing, and models.

For a walkthrough with before/after images, read the **[Step-by-Step Guide (Civitai)](https://civitai.com/articles/42839)**.

Clothing type, color, and shape follow your photo closely. Printed text and graphics on clothes can come out different.

## License

The workflows and custom nodes are [MIT](LICENSE). No model weights are included, and each download follows its own license. Sources and licenses are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

- **Krea 2** models and files based on them use the [Krea 2 Community License](https://krea.ai/krea-2-licensing).
- **Modes 2 and 3 are for non-commercial use** with the default files. Identity Edit V2, ComfyUI-RedNodeStudio, and BRIA RMBG 1.4 have non-commercial terms. Read them before any commercial use.

This is an independent project and is not endorsed by Krea.ai, Inc.

## Credits

Krea, Comfy-Org, Qwen Team, conradlocke, RedNodeAI, lbouaraba, ostris, yijunwang2, alexw5702-afk, Patil, thedeoxen, lvladikov, F16, cyberdeliaAI, januspluto, ByteDance Seed, 1038lab, ZhengPeng7, rgthree, ltdrdata, Fannovel16, and Meta.

**Kama Pro Studio:** [Step-by-Step Guide](https://civitai.com/articles/42839) · [Civitai Model](https://civitai.com/models/3072179) · [Comfy Registry](https://registry.comfy.org/nodes/krea2-studio-pack) · [Gallery](https://kama0630-cmyk.github.io/) · [X](https://x.com/kamaprostudio) · [Instagram](https://www.instagram.com/kamaprostudio) · [Pinterest](https://www.pinterest.com/kamaprostudio)
