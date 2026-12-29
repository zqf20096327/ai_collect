# ComfyUI-MOSS-Lite

English | [简体中文](README.zh-CN.md)

Run [MOSS-Image](https://huggingface.co/OpenMOSS-Team/MOSS-Image-SFT) with a 2B or 4B text encoder instead of the original 9B, at nearly the same image quality.

This replaces only the text encoder. You still need the MOSS-Image model, which is unchanged. Unofficial project, not affiliated with OpenMOSS.

**[Download the encoders](https://huggingface.co/k3scat/MOSS-Image-Lite-Encoder-2B-4B)** ([Civitai](https://civitai.com/models/3095803)) · [Install](#install) · [Results](#results) · [Limits](#limits)

![The same prompts and seeds with the original 9B, Lite 4B and Lite 2B encoders](docs/comparison.webp)

*Same prompt and seed in each row; captions are shortened. Rows chosen by hand to cover different styles; typical misses are [below](#limits).*

## Results

| Text encoder | File size | Peak GPU memory | Details right | English text right | Chinese text right | Characters right |
|---|---:|---:|---:|---:|---:|---:|
| Original 9B, full precision | 19.3 GB | – | 87.7% | 89.5% | 49.6% | 98% |
| Original 9B, 4-bit | 7.3 GB | 9.9 GB (at the limit) | – | – | – | – |
| **Lite 4B**, 4-bit | 3.5 GB | 8.4 GB | 87.4% | 84.1% | 53.8% | 86% |
| **Lite 2B**, 8-bit (default) | 2.6 GB | 7.8 GB | 87.5% | 83.3% | 50.8% | 94% |

- **Quality:** 1,007 prompts from [OneIG-Bench](https://github.com/OneIG-Bench/OneIG-Benchmark) and [DPG-Bench](https://github.com/TencentQQGYLab/ELLA), 44% of them Chinese, one image each with the same seeds. Qwen3-VL-4B answered 4,903 questions about the images and read back 503 phrases.
- **Margin of error:** on details, both Lite encoders are within about 1 point of the 9B overall. On prompts about people, the 2B scores 85.6%, the 4B 85.7% and the 9B 86.7%, which is within chance. On English text, both Lite encoders are clearly behind the 9B.
- **Chinese text:** all three often write other languages where Chinese was asked for. The gaps between them are within chance.
- **Characters:** 177 popular anime and game characters that the 9B draws correctly from the name alone, in new scenes, checked by an [anime tagger](https://huggingface.co/SmilingWolf/wd-eva02-large-tagger-v3). The 2B was trained on the names of 5,000 popular characters, including nearly all of these; the 4B was not. On 89 characters left out of its training, the 2B got 55% right and the 9B 67%.
- **Settings:** all images and scores here use lvladikov's [4-step LoRA](https://huggingface.co/lvladikov/MOSS-SFT-Distill-4step-LoRA) at CFG 1. It gets about 3 points more details right than the 8-step LoRA used for v1.0, but the 2B lost about 4 points on English text. At MOSS-Image's official settings (50 steps, CFG 3, no LoRA), a smaller test on 40 of the prompts found no clear difference between the 2B (87.0%) and the 9B (85.4%).
- **On a real 10 GB card:** with the 2B on an RTX 3080 10 GB, each image took about 2.5 seconds after the first one, and ComfyUI peaked at 7,660 MiB (about 7.5 of the card's 10 GB).
- **Memory in the table:** measured on an RTX 5090 limited to 10 GB, where each image after the first took about 0.9 seconds with the Lite encoders. The 4-bit 9B runs there too, but it fills the card and ComfyUI has to move parts out of GPU memory; with no limit, a text-only version of it peaked at 11.2 GB. Both cards ran 1024×1024 at 4 steps, and peaks are for the whole ComfyUI process.

![Named characters with the 9B, Lite 4B and Lite 2B encoders](docs/characters.webp)

## Install

1. Clone this repository into `ComfyUI/custom_nodes/` and restart ComfyUI. No extra packages are needed.

   ```sh
   git clone https://github.com/k3scat/ComfyUI-MOSS-Lite
   ```

2. Download the files:

   | File | Folder in `ComfyUI/models/` |
   |---|---|
   | [`moss_lite_encoder_2b_int8.safetensors`](https://huggingface.co/k3scat/MOSS-Image-Lite-Encoder-2B-4B) or `moss_lite_encoder_4b_w4a8.safetensors` | `text_encoders` |
   | [`moss_image_sft_int8_convrot.safetensors`](https://huggingface.co/Comfy-Org/MOSS-Image) | `diffusion_models` |
   | [`flux2-vae_small.safetensors`](https://huggingface.co/Comfy-Org/MOSS-Image) | `vae` |
   | [`moss_sft_4step_rank_64_lora_comfyui.safetensors`](https://huggingface.co/lvladikov/MOSS-SFT-Distill-4step-LoRA) | `loras` |

3. Open `workflow.json`. In your own workflow, replace **Load CLIP** with **Load MOSS Lite Encoder**.

The 4-step LoRA needs CFG 1, the euler sampler and its own noise levels, entered in a **ManualSigmas** node: `1.0, 0.91, 0.717, 0.024, 0.0`. The included workflow already has them. The `simple` scheduler does not match this LoRA.

**Tip:** write character names in English or romaji, with the series, such as `Maomao from Kusuriya no Hitorigoto`. In a small test judged by eye (24 popular characters, name only, two seeds), English prompts got every character right with both the 2B and the original 9B, while Chinese prompts got most of them wrong with both.

Tested with ComfyUI 0.50.0.

## Which one?

Use the **2B**. It is smaller, knows more characters, and otherwise scores about the same as the **4B**, which had no clear advantage in these tests.

## Limits

![Prompts the Lite 2B gets wrong](docs/misses.webp)

- The Lite encoders sometimes add or misplace a detail, or give someone in a photo a cartoon look, as above.
- Some characters come out wrong, such as Ichigo above. Characters that MOSS-Image itself doesn't know, such as very recent ones, won't work with any encoder.
- Words in images are misspelled more often than with the 9B, especially small text.
- Image editing works only with the [Moss-Image-Edit LoRA](https://huggingface.co/Comfy-Org/MOSS-Image/tree/main/loras), its `Moss-Image-Edit` format and a connected VAE. In two test edits with the earlier 8-step LoRA, the 2B's results were close to the 9B's. The `ai-toolkit` format does not work, because it sends pictures through the encoder.
- One text-to-image LoRA was tested and worked. LoRAs that change the text encoder were not tested.

## How it works

A small Qwen3.5 was trained to reproduce the 9B's output, on 25,000 prompts for the 4B and 75,000 for the 2B. A connector reads six of its layers and converts them to the format MOSS-Image expects. The connector and the word table stay in system RAM to save GPU memory.

## Licence and credits

Apache-2.0, like [Qwen3.5](https://huggingface.co/Qwen/Qwen3.5-2B) and [MOSS-Image](https://huggingface.co/OpenMOSS-Team/MOSS-Image-SFT). Training data sources are listed on the [model card](https://huggingface.co/k3scat/MOSS-Image-Lite-Encoder-2B-4B#training-data).

Earlier small encoders for MOSS-Image: [moss-image-mini-encoder](https://github.com/1cyberlangke1/moss-image-mini-encoder) and [moss-image-smaller-encoder](https://github.com/bakapotatolord/moss-image-smaller-encoder).
