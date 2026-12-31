# ComfyUI-MAGI2-Mamad

[![Four neighbours blow soap bubbles, race on office chairs and catch a rubber duck as big as an armchair](samples/summer_games.webp)](samples/summer_games.mp4)

Write what happens, and get a video with sound: up to 30 seconds in one go, with your own people and voices. These ComfyUI nodes run [MAGI-2](https://huggingface.co/sand-ai/MAGI-2) on your PC, optimized for small and large setups: from 8 GB cards to workstations.

1. [Install the nodes](#your-first-clip)
2. Open the main workflow and press *Download*
3. Press *Run*

**Needs an NVIDIA card. Non-commercial use only.** [Does it run on my PC?](docs/faq.md#does-it-run-on-my-card) [What do I take for 8, 12, 16, 24 or 32 GB?](docs/your-pc.md#what-to-take)

*Click the picture for the sound. The clip was made with MAGI-2 (AI), 30 seconds in one go: 5 minutes on an RTX 5090 with 32 GB of RAM. [Gallery: more clips, each with its workflow](samples/README.md). These pages are also a [website with a search](https://mamad8c.github.io/ComfyUI-MAGI2-Mamad/).*

## What you need

- An RTX 30, 40 or 50, or a workstation card of these generations, [with 8 GB or more](docs/your-pc.md), and [NVIDIA driver](https://www.nvidia.com/drivers) 580 or newer. Or [a rented card](docs/without-a-card.md), also [on Google Colab](docs/google-colab.md)
- 32 GB of RAM, [or less](docs/your-pc.md#less-than-32-gb-of-ram)
- An NVMe SSD with 140 GB free. For [our larger weights](docs/weights.md): 340 GB
- [ComfyUI](https://www.comfy.org/download) 0.50 or newer: install it and start it once. On Linux, our installer can do that. An old one may lack PyTorch for CUDA 12.8 or newer

## Your first clip

**1. Install the nodes.**

- **Windows:** right-click [install_windows.bat](https://raw.githubusercontent.com/mamad8c/ComfyUI-MAGI2-Mamad/main/install_windows.bat), choose *Save link as*, and double-click the file. If Windows warns, press *More info*, then *Run anyway*.
- **Linux:**

```bash
curl -fsSLO https://raw.githubusercontent.com/mamad8c/ComfyUI-MAGI2-Mamad/main/installer.py
python3 installer.py
```

The installer finds ComfyUI, installs the nodes and offers the download: 134 GB, about 3 hours at 100 Mbit/s. It asks before it changes anything. Stopped? Start it again, and it goes on.

Or by hand, in the ComfyUI folder:

```bash
git clone https://github.com/mamad8c/ComfyUI-MAGI2-Mamad custom_nodes/ComfyUI-MAGI2-Mamad
```

**2. Open the main workflow.** Restart ComfyUI. *MAGI-2 is ready* appears: press *Open it*. ComfyUI's *issues found* belong to its own example, not to MAGI-2. At any time: in ComfyUI's menu, *MAGI-2*, *main workflow*. It already holds a prompt.

With 8 GB on the card: in *Templates*, open *MAGI-2 Faster, 8 steps* instead, and set `size` to *small* in *Empty Latent*.

**3. Press *Download*** in *Load Model*. It fetches what is still missing and puts it in place. You can stop it or close the page: *Continue* goes on from there.

**4. Press *Only shot 1 (8 s)*** in *Empty Latent* for a short first try. Then press Run.

**What you should see.** The sampler [plays the unfinished clip](docs/workflows/text-to-video.md#the-preview) after every step. The finished video appears in *Save Video* and in ComfyUI's folder `output/video`.

**Your own clip:** [write a prompt](docs/prompts.md), choose the seconds, [show your people](docs/workflows/main.md#your-own-people). If a message stops you, look it up in [Troubleshooting](docs/troubleshooting.md).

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

| I want | |
|---|---|
| up to 30 seconds, with my people | [The main workflow](docs/workflows/main.md) |
| the best quality, in 16 steps | [Text to video](docs/workflows/text-to-video.md) |
| more detail | [1280×720](docs/workflows/720p.md), [1920×1088 at 25 fps](docs/workflows/refiner.md) |
| to write only one sentence | [The prompt is written for you](docs/workflows/idea.md) |
| my photo to move | [Start or end with your picture](docs/workflows/first-picture.md) |
| my picture to speak or sing my sound | [With your picture](docs/workflows/your-sound.md#with-your-picture) |
| to show a person, object, place, movement or voice | [References](docs/workflows/references.md) |
| a film of several scenes | [Several scenes](docs/workflows/scenes.md), [join clips](docs/workflows/join.md) |
| a finished clip to go on | [Continue a clip](docs/workflows/continue.md) |
| to repair a finished clip | [Change some seconds](docs/workflows/change-seconds.md), [improve it or one area](docs/workflows/improve.md), [new sound](docs/workflows/new-sound.md) |
| several clips to choose from | [Several clips in one run](docs/workflows/several-clips.md) |
| to know the time before I start | [Time estimate](docs/workflows/time-estimate.md) |
| to use *KSampler* or other MAGI-2 nodes | [ComfyUI's own samplers](docs/workflows/comfyui-samplers.md), [other nodes](docs/workflows/other-packs.md) |

## Look it up

- [Every setting](docs/reference/settings.md): default, range and effect. In ComfyUI, select a node and press *i*
- [The report](docs/reference/report.md): what the nodes chose for your clip, and how to choose yourself
- [Which weights?](docs/weights.md)
- [Which settings for my PC?](docs/your-pc.md)
- [FAQ](docs/faq.md)
- [How it works](docs/reference/how-it-works.md) and [development](docs/reference/development.md)
- [Changelog](docs/changelog.md) and [roadmap](docs/roadmap.md)

## Why it runs on a home PC

- **[Reading while computing](docs/reference/how-it-works.md#one-step).** The model stays on the SSD. Every step reads what it needs, 64 reads at once, and RAM and card keep as much as fits.
- **[1, 2 or 4 bits per expert](docs/reference/how-it-works.md#one-step),** chosen in every step. The experts that matter most for your clip get more.
- **[Memory planned for you](docs/your-pc.md#how-the-nodes-use-your-memory).** The nodes choose the fastest way for your card, RAM, size and length. A clip too large for the card is computed in pieces.
- **[Shared reading](docs/workflows/several-clips.md).** With a slow SSD, four clips in one run took 2 min 11 s each instead of 6 min 56 s.
- **[Kernels for RTX 30, 40 and 50, A100, H100 and H200](docs/reference/how-it-works.md#the-kernels),** ready compiled.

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
