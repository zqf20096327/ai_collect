# ComfyUI-MAGI2-Mamad

[![A woman whispers to the camera while a moose walks past behind her](samples/moose_720p.webp)](samples/moose_720p.mp4)

[MAGI-2](https://huggingface.co/sand-ai/MAGI-2) turns a text into a video with sound. These ComfyUI nodes run the whole model on your PC, optimized for small and large setups: from 8 GB cards to workstations.

**Needs an NVIDIA card. Non-commercial use only.** [Does it run on my PC?](docs/faq.md#does-it-run-on-my-card) [What do I take for 8, 12, 16, 24 or 32 GB?](docs/your-pc.md#what-to-take)

*Click the picture for the sound. The clip was made with MAGI-2 (AI) on an RTX 4090. [Gallery: more clips, each with its workflow](samples/README.md). These pages are also a [website with a search](https://mamad8c.github.io/ComfyUI-MAGI2-Mamad/).*

## What you need

- An RTX 30, 40 or 50, or a workstation card of these generations, [with 8 GB or more](docs/your-pc.md). Or [a rented one](docs/without-a-card.md)
- 32 GB of RAM, [or less](docs/your-pc.md#less-than-32-gb-of-ram)
- An NVMe SSD with 340 GB free, or 135 GB with [Alissonerdx's smallest file](docs/weights.md)
- NVIDIA driver 580 or newer
- [ComfyUI](https://github.com/comfyanonymous/ComfyUI) 0.50 or newer, with PyTorch for CUDA 12.8 or newer

**The files, in ComfyUI's folder `models`:** MAGI-2 (113 to 318 GB) in `diffusion_models`, the text encoder (18.3 GB) in `text_encoders`, the picture decoder (1.4 GB) in `vae`, the sound decoder (0.6 GB) in `magi2`.\
*Download* in *Load Model* fetches them all and puts them in place. [Which weights?](docs/weights.md)

## Your first clip

**1. Install the nodes.** The installer finds ComfyUI, installs these nodes and offers the weights that fit. It asks before it changes anything.

- **Windows:** right-click [install_windows.bat](https://raw.githubusercontent.com/mamad8c/ComfyUI-MAGI2-Mamad/main/install_windows.bat), choose *Save link as*, and double-click the file.
- **Linux:**

```bash
curl -fsSLO https://raw.githubusercontent.com/mamad8c/ComfyUI-MAGI2-Mamad/main/installer.py
python3 installer.py
```

Or by hand, in the ComfyUI folder:

```bash
git clone https://github.com/mamad8c/ComfyUI-MAGI2-Mamad custom_nodes/ComfyUI-MAGI2-Mamad
```

**2. Open the main workflow.** Restart ComfyUI. *MAGI-2 is ready* appears: press *Open it*. At any time: in ComfyUI's menu, *MAGI-2*, *main workflow*. It already holds a prompt.

**3. Press *Download*** in *Load Model*. It fetches all files of the workflow and proposes the best weights that fit your SSD: 133 to 338 GB with everything else. You can stop it or close the page: *Continue* goes on from there.

**4. Press *Only shot 1*** in *Empty Latent* for a short first try: 8 of the 30 seconds. Then press Run.

**What you should see.** The sampler [plays the unfinished clip](docs/workflows/text-to-video.md#the-preview) after every step. The finished video appears in *Save Video* and in ComfyUI's folder `output/video`.

Then write [your own prompt](docs/prompts.md) and choose the seconds: [the main workflow](docs/workflows/main.md) makes up to 30 in one go, also with pictures of your people. If a message stops you, look it up in [Troubleshooting](docs/troubleshooting.md).

## Time

| My card | My RAM | 5 seconds at | Steps | Take |
|---|---|---|---|---|
| 8 GB ¹ | 32 GB | 640×368 | 8 | **1 min 54 s** |
| 12 GB ¹ | 32 GB | 640×368 | 8 | **1 min 46 s** |
| 16 GB ¹ | 32 GB | 640×368 | 8 | **1 min 43 s** |
| RTX 4000 Ada | 71 GB | 896×512 | 16 | **9 min 26 s** |
| RTX PRO 4000 | 24 GB | 896×512 | 16 | **5 min 54 s** |
| RTX 4090 | 61 GB | 896×512 | 16 | **3 min 45 s** |
| RTX 5090 | 60 GB | 896×512 | 16 | **2 min 4 s** |
| RTX 5090 | 60 GB | 896×512 | 8 | **1 min 24 s** |

At 12.5 frames per second: 5 seconds are 65 frames. SSD at 6.4 to 10.3 GB/s; a slower one takes longer. 16 steps give the best quality, 8 need [Alissonerdx's LoRA](docs/workflows/lora-8-steps.md). [Your PC](docs/your-pc.md), [all times](docs/results.md)

¹ RTX 5090 limited to this memory. A slower card takes longer.

## More

Not sure? [Just tell me what to use](docs/workflows.md#just-tell-me-what-to-use). [All workflows](docs/workflows.md) shows every example with a picture.

| Make a clip | |
|---|---|
| up to 30 seconds long, with my people | [The main workflow](docs/workflows/main.md) |
| in 16 steps, the best quality | [Text to video](docs/workflows/text-to-video.md) |
| from one sentence | [The prompt is written for you](docs/workflows/idea.md) |
| that starts or ends with my picture | [Start or end with your picture](docs/workflows/first-picture.md) |
| of several scenes, one after the other | [Several scenes](docs/workflows/scenes.md) |
| in which my picture speaks or sings my sound | [With your picture](docs/workflows/your-sound.md#with-your-picture) |
| with a person, object, place, movement or voice that I show | [References](docs/workflows/references.md) |
| from a rough 3D scene | [A rough 3D scene becomes a film](docs/workflows/rough-scene.md) |
| for my own sound | [A video for your sound](docs/workflows/your-sound.md) |
| in several versions, or from several prompts | [Several clips in one run](docs/workflows/several-clips.md) |
| of another size, length or number of steps, in the same run | [Clips with different settings](docs/workflows/different-clips.md) |

| Edit a finished clip | |
|---|---|
| let it go on | [Continue a clip](docs/workflows/continue.md) |
| make some seconds again | [Change some seconds](docs/workflows/change-seconds.md) |
| cleaner detail, or one area changed | [Improve a clip](docs/workflows/improve.md) |
| join two clips, or make a loop | [Bridge](docs/workflows/bridge.md) |
| 1920×1088 at 25 fps | [The refiner](docs/workflows/refiner.md) |
| give it new sound | [New Sound](docs/workflows/new-sound.md) |
| save it for Discord or for editing | [Save Clip](docs/workflows/save.md) |
| see several side by side | [Compare clips](docs/workflows/compare.md) |

| Faster or larger | |
|---|---|
| half the steps | [8 steps with Alissonerdx's LoRA](docs/workflows/lora-8-steps.md) |
| more detail | [1280×720](docs/workflows/720p.md) |
| 30 seconds at 1280×720 | [The main workflow, larger](docs/workflows/30-seconds.md), [the longest clip for your card](docs/your-pc.md#the-longest-clip) |
| less computing for large clips | [Cheaper attention](docs/workflows/attention.md) |
| the time before I start | [Time estimate](docs/workflows/time-estimate.md) |

| With other nodes | |
|---|---|
| *KSampler*, *SamplerCustomAdvanced* | [ComfyUI's own samplers](docs/workflows/comfyui-samplers.md) |
| no nodes, a list of prompts overnight | [From the command line](docs/workflows/make-clip.md) |
| the nodes of Alissonerdx or mesmerlord | [With other MAGI-2 nodes](docs/workflows/other-packs.md) |

## Look it up

- [Every setting](docs/reference/settings.md): default, range and effect. In ComfyUI, select a node and press *i*
- [The report](docs/reference/report.md): what the nodes chose for your clip, and how to choose yourself
- [Which weights?](docs/weights.md)
- [FAQ](docs/faq.md)
- [How it works](docs/reference/how-it-works.md) and [development](docs/reference/development.md)
- [Changelog](docs/changelog.md) and [roadmap](docs/roadmap.md)

## Why it runs on a home PC

- **[Reading while computing](docs/reference/how-it-works.md#one-step).** The model stays on the SSD. Every step reads what it needs, 64 reads at once, and RAM and card keep as much as fits.
- **[1, 2 or 4 bits per expert](docs/reference/how-it-works.md#one-step),** chosen in every step. The experts that matter most for your clip get more.
- **[Memory planned for you](docs/your-pc.md#how-the-nodes-use-your-memory).** The nodes choose the fastest way for your card, RAM, size and length. A clip too large for the card is computed in pieces.
- **[Shared reading](docs/workflows/several-clips.md).** With a slow SSD, four clips in one run took 2 min 11 s each instead of 6 min 56 s.
- **[Kernels for RTX 30, 40 and 50](docs/reference/how-it-works.md#the-kernels),** ready compiled.

## Limits

- Fast turns of a body often come out wrong.
- Small faces break at 640×368. For people far from the camera, use 896×512. In a crowd, they can smear at 1280×720 too.
- Writing in the picture can be misspelled.
- [A last picture](docs/workflows/first-picture.md#the-last-picture) and [references](docs/workflows/references.md) are experimental: make several seeds and keep the best.
- The same seed gives the same clip only with the same version on the same kind of card.

[What worked and what failed](docs/results.md#what-was-judged)

## Whose work is inside

- **MAGI-2:** Sand.ai
- **Text encoder file, 4-bit and QTIP weights, LoRA for fewer steps, converted refiner:** Alissonerdx. Their [nodes](https://github.com/alisson-anjos/MAGI-2-ComfyUI) work together with ours
- **Sizes and rules for references:** Sand.ai's code, through mesmerlord's [ComfyUI-MAGI2Wrapper](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper)
- **Decoders:** Wan 2.2 for pictures, earlab's EAR_VAE for sound
- **[1, 2 and 4-bit weights](https://huggingface.co/Mamad8/MAGI-2-experts-1-2-4-bit) and these nodes:** mamad8

## Licence

Non-commercial use only. Neither MAGI-2 nor its output may be used to train other AI models. The Acceptable Use Policy (Annex 1) applies. Full terms: [LICENSE](LICENSE), [NOTICE](NOTICE). The nodes are under the same licence, except [these parts](THIRD_PARTY_LICENSES.md).

Unofficial modification based on the MAGI model by Sand.ai, not made or endorsed by Sand.ai. Copyright © 2026 SANDAI PTE. LIMITED. All rights reserved.
