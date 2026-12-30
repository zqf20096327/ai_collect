# ComfyUI-MOSS-Lite

English | [简体中文](README.zh-CN.md)

Run [MOSS-Image](https://huggingface.co/OpenMOSS-Team/MOSS-Image-SFT) with a 2B or 4B text encoder instead of the original 9B. On general prompts, the images match the prompt about as often as with the 9B.

Only the text encoder changes; you still need the MOSS-Image model. Unofficial project, not affiliated with OpenMOSS.

**[Download the encoders](https://huggingface.co/k3scat/MOSS-Image-Lite-Encoder-2B-4B)** ([Civitai](https://civitai.com/models/3095803)) · [Install](#install) · [Results](#results) · [Limits](#limits)

![The same prompts and seeds with the original 9B, Lite 4B and Lite 2B encoders](docs/comparison.webp)

*Same prompt and seed in each row, chosen by hand; the 4B misspells one character on the sign. Harder prompts are under [Limits](#limits).*

**New in v2.0:** all encoders are retrained on 192,000 prompts (before: 75,000 for the 2B, 25,000 for the 4B), and there is a smaller 4-bit 2B.

## Which one?

| Encoder | File | Peak GPU memory | Choose it for |
|---|---:|---:|---|
| **2B, 8-bit** | 2.6 GB | 7.8 GB | Most uses. Start here |
| **2B, 4-bit** | 2.0 GB | 7.3 GB | The least memory |
| **4B, 4-bit** | 3.5 GB | 8.4 GB | Rare things and Chinese lettering |
| 0.8B, 8-bit (experimental) | 1.1 GB | 0.3 GB less than the 4-bit 2B | Experiments, or when nothing else fits |
| Original 9B, 4-bit | 7.3 GB | 9.9 GB (at the limit) | Bigger cards; it needs no extra node |

Peaks are for all of ComfyUI at 1024×1024 and 4 steps, on an RTX 5090 limited to 10 GB. The 0.8B was compared on a real RTX 3080 10 GB: 6.5 GB, against 6.8 GB for the 4-bit 2B. There, each image takes about 2.5 seconds with either.

## Install

1. Clone this repository into `ComfyUI/custom_nodes/` and restart ComfyUI. No extra packages are needed.

   ```sh
   git clone https://github.com/k3scat/ComfyUI-MOSS-Lite
   ```

2. Download the files:

   | File | Folder in `ComfyUI/models/` |
   |---|---|
   | [One MOSS Lite encoder](https://huggingface.co/k3scat/MOSS-Image-Lite-Encoder-2B-4B/tree/main), such as `moss_lite_encoder_2b_int8.safetensors` | `text_encoders` |
   | [`moss_image_sft_int8_convrot.safetensors`](https://huggingface.co/Comfy-Org/MOSS-Image) | `diffusion_models` |
   | [`flux2-vae_small.safetensors`](https://huggingface.co/Comfy-Org/MOSS-Image) | `vae` |
   | [`moss_sft_4step_rank_64_lora_comfyui.safetensors`](https://huggingface.co/lvladikov/MOSS-SFT-Distill-4step-LoRA) | `loras` |

3. Open `workflow.json`. In your own workflow, replace **Load CLIP** with **Load MOSS Lite Encoder**.

The 4-step LoRA needs CFG 1, the euler sampler and these values in a **ManualSigmas** node: `1.0, 0.91, 0.717, 0.024, 0.0`. The included workflow has them.

**Tip:** write character names in English or romaji, with the series, such as `Maomao from Kusuriya no Hitorigoto`. Chinese names mostly fail, with the 9B too.

Tested with ComfyUI 0.50.0.

## Results

Share of images that match their prompt:

| Test | Original 9B | Lite 4B | Lite 2B | Lite 0.8B |
|---|---:|---:|---:|---:|
| General prompts (284) | 94.8% | 93.8% | 94.7% | 93.7% |
| Popular characters (231) | 98.7% | 97.0% | 97.8% | 94.4% |
| Posters, comics, charts, long text (136) | 74.5% | 71.3% | 70.8% | not tested |
| Rare things, in the training prompts (200) | 87.0% | 86.0% | 80.2% | 65.5% |
| Rare things, never in training (100) | 81.7% | 73.0% | 62.0% | 47.0% |

- In the first three rows, the 4B and 2B show no clear difference from the 9B. In the last two, the 2B is clearly behind; the 4B only in the last. The 0.8B keeps up only on general prompts.
- On 33 short Chinese signs and labels, the 4B got 86% right, the 9B 78%, the 2B 71% and the 0.8B 69%.
- Test prompts were kept out of training, but most of the popular characters were taught by name. On 84 characters that were not, the 9B gets 56 right, the 4B 50, the 2B 46 and the 0.8B 38.
- Claude Haiku scored 3 or 4 images per prompt, seeing one encoder at a time. An [anime tagger](https://huggingface.co/SmilingWolf/wd-eva02-large-tagger-v3) checked the characters, one image each.
- The 9B ran in full precision, the 2B and 0.8B in 8-bit. The 4-bit 2B was only compared by eye on 20 prompts, where it looked as good as the 8-bit one.
- All images use lvladikov's [4-step LoRA](https://huggingface.co/lvladikov/MOSS-SFT-Distill-4step-LoRA).

![Named characters with the 9B, Lite 4B and Lite 2B encoders](docs/characters.webp)

## Limits

![Prompts the Lite encoders get wrong](docs/misses.webp)

- Rare things may come out as something else, as above. Describe how they look, or use the 4B.
- The 0.8B does this far more often: asked for a gymnast on a pommel horse, it drew a real horse.
- Long text in images is often misspelled, with the 9B too. The 2B is also weaker at logos and charts (53% right, the 9B 66%).
- Characters MOSS-Image doesn't know, such as very recent ones, won't work with any encoder.
- Image editing needs the [Moss-Image-Edit LoRA](https://huggingface.co/Comfy-Org/MOSS-Image/tree/main/loras), its `Moss-Image-Edit` format and a connected VAE. It was only tried on two edits, with an earlier 2B. The `ai-toolkit` format does not work.
- LoRAs that change the text encoder are untested.

## How it works

A small Qwen3.5 is trained to reproduce the 9B's output. A connector reads six of its layers and converts them to the format MOSS-Image expects. The connector and the word table stay in RAM to save GPU memory.

## Licence and credits

Apache-2.0, like [Qwen3.5](https://huggingface.co/Qwen/Qwen3.5-2B) and [MOSS-Image](https://huggingface.co/OpenMOSS-Team/MOSS-Image-SFT). Training data sources are on the [model page](https://huggingface.co/k3scat/MOSS-Image-Lite-Encoder-2B-4B#training-data).

Earlier small encoders for MOSS-Image: [moss-image-mini-encoder](https://github.com/1cyberlangke1/moss-image-mini-encoder) and [moss-image-smaller-encoder](https://github.com/bakapotatolord/moss-image-smaller-encoder).
