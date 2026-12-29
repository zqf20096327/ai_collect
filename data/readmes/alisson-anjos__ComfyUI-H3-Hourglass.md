# ComfyUI-H3-Hourglass

**Faster MiniMax-H3 video at "2K", with no training and no extra model.**

Two ComfyUI nodes that work alone or together:

- **Token Hourglass** makes the middle of MiniMax-H3 work on fewer, larger tokens, while the start and the end keep the normal ones. Small faces are detected inside the model and stay at full token resolution.
- **Grow Sampler** (new) starts the sampling on a small video, enlarges it once and finishes at the final size, all in one run.

[![Hourglass vs native H3](assets/speed_demo.webp)](assets/speed_demo.mp4)

*Same prompt, seed, turbo LoRA and 6 steps. RTX 5090, 2048x1152, 124 frames (5 s). Sampling time only; the timer runs 15x faster than real time. Click for the full-quality video.*

| Clip (2048x1152, 6 steps, RTX 5090) | Native H3 | Hourglass | Speedup |
|---|---|---|---|
| Train station, 124 frames | 151.1 s | **81.5 s** | **1.85x** |
| Skate, 39 frames | 26.6 s | **14.5 s** | **1.83x** |
| Mirror, 39 frames | 26.8 s | **15.8 s** | **1.70x** |

These rows use Hourglass alone, with the original 4 / 16 settings. **Together with Grow**, one 124-frame clip went from 148.2 s to **75.1 s** with 6 steps (1.97x) and to **61.9 s** with 5 steps (2.39x). See [all Grow timings](docs/GROW.md#timings).

These are sampling times. Text encoding, model loading and VAE decoding are not included and do not get faster. Each row is one run.

> **Why "2K" in quotes?** The video file is 2048x1152, but the picture does not have the same definition as native H3 at that size. Most of the network works on larger tokens, so fine detail comes out softer.

> **Experimental: a trade-off, not a free win.** It is weaker than native H3 on very small faces (around 30 px), fast motion and small text. If quality matters more than time, turn the node off.

## Install

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/alisson-anjos/ComfyUI-H3-Hourglass
```

Restart ComfyUI and refresh the browser with Ctrl+F5. There is nothing else to install. You need a ComfyUI version with MiniMax-H3 support; it was tested on 0.49.0.

## Quick start

1. Drag one of the example workflows into ComfyUI:

| Workflow | Use it for |
|---|---|
| [`h3_grow_hourglass_2k_turbo.json`](example_workflows/h3_grow_hourglass_2k_turbo.json) | **Grow + Hourglass**, the fastest. Starts at 1024x576 and finishes at 2048x1152. |
| [`h3_hourglass_2k_turbo.json`](example_workflows/h3_hourglass_2k_turbo.json) | Hourglass alone. Every step runs at 2048x1152. |

2. Select your model files. All of them come from [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3):

| Loader | File used in the tests |
|---|---|
| Diffusion model | `minimax_h3_ref2va_pruned_int8_convrot` |
| Text encoder | `qwen3vl_32b_minimax_h3_nvfp4_awq` |
| Video VAE | `minimax_h3_video_vae_fp16` |
| Audio VAE | `minimax_h3_audio_vae_fp32` |
| Turbo LoRA (made by Pika) | `pika_h3_flex_ref2va_v1_bf16` |

3. Write a prompt and run.

To add it to your own workflow, put the node **after every LoRA and right before the guider**:

```
Load model -> Sigma shift -> Attention -> LoRAs -> Token Hourglass -> Guider -> Sampler
```

With Grow, one node replaces the guider and the sampler:

```
Load model -> Sigma shift -> Attention -> LoRAs -> Token Hourglass -> Grow Sampler
```

### Rules

- **Width and height must be multiples of 64**, for example 2048x1152, 1152x2048 or 1536x1536. 1920x1080 does not work.
- **Using Block Sparse Attention?** Put it *before* the Hourglass. It then works in the native blocks, and the Hourglass takes over the middle ones. In the other order it replaces the Hourglass, with no warning. We have not measured the two together.
- MiniMax-H3 ControlNet nodes have not been tested with it.
- Denoise masks on the video are not supported.
- **With Grow, you set the START size.** 1024x576 with `scale` 2 is saved as 2048x1152.
- **With Grow and Add Guide,** connect the same small latent to both nodes. See [References and Add Guide](docs/GROW.md#references-and-add-guide).

## Live panel

![Grow and Hourglass panels](assets/live_panels.png)

Turn `live_metrics` on in either node to see what it does while it runs: the picture growing, the tokens in every block, which areas keep full detail and the time of each step. It does not change the result. [How to read it](docs/GROW.md#live-panel).

## Recommended settings

| Setting | Value |
|---|---|
| `first_blocks` / `last_blocks` | 6 / 14 |
| `face_percent` | 9 |
| `adaptive_percent` / `hierarchical` | 16 / on |
| `temporal_protection` / `temporal_consistency` | 0.20 / 0.30 |
| Everything else on the node | default |
| Sampler | `lcm`, CFG 1 |
| Sigmas (6 steps) | `1.0, 0.983607, 0.96, 0.923077, 0.857143, 0.705882, 0.0` |
| Sigma shift | video 12, audio 3 |

### Experimental adaptive merging

The quality preset already uses it. For a stronger setting, try `adaptive_percent` 20 with `face_percent` 10.
Keep `hierarchical` off to test local cosine selection alone, then turn it on to test pairs.
Set `adaptive_percent` back to 0 to restore the original selection logic.

The adaptive budget is shared across the video. Each selected 2×2 cell costs three extra tokens.
Face candidates get priority, followed by detail candidates. Within each tier the least similar cells
rank first, using the mean of six pairwise cosine similarities at the merge input.
Setting face protection equal to the budget can leave no room for other candidates after step one.
The first step uses the full budget even without a previous face map, so it can cost more than the original first step.

Hierarchical mode trades up to half of the native cell slots for three times as many cells
split into two pairs each. It chooses the pairing with the largest summed cosine similarity
and reserves native slots for faces first. Both modes use the same video token count at a given budget.
See [adaptive run timings and limitations](docs/HOW_IT_WORKS.md#adaptive-run-timings). Individual controls still need separate quality tests.

### Experimental audio and motion controls

The quality preset uses 0 audio transition blocks, 0.2 motion protection and 0.3 smoothing. Change one at a time with the same seed and sampler.

- `preserve_audio` counts transition blocks at the start of the middle range. Try 2 with
  `first_blocks=4` and compare against both the original run and `first_blocks=6` with
  `preserve_audio=0`. In transition blocks, audio, text and references read all keys.
  Video queries read the prefix plus one rotating key per 2×2 cell. Projections and MLPs
  still process every token. This costs memory and time. The ordinary adaptive merge starts
  afterwards. The transition replaces the usual merge and face selection in those blocks.
  It cannot guarantee the original audio, since the visual states still evolve differently.
  A value covering the entire middle range leaves no ordinary merge or light blocks.
- `temporal_protection` blends spatial dissimilarity with frame-to-frame changes in the
  previous clean latent estimate. Try 0.2. It needs adaptive merging and a previous step.
  Camera motion and lighting changes can also score highly.
- `temporal_consistency` smooths adaptive scores over up to three neighboring latent frames.
  Try 0.3. It does not track objects or force the same pairing across frames.

**Want better faces?** Raise `last_blocks` to 26. In a 20-step, 39-frame test this took 60 s against 82 s for native H3, so the gain drops to about 1.4x.

**Want more speed?** Lower `adaptive_percent` to reduce the token budget.

## How it works

MiniMax-H3 has 50 transformer blocks. Normally all of them process one token for every 32x32 pixels of each latent frame. At 2048x1152 that is a lot of tokens, and attention gets expensive quickly as the number grows.

The original 4/16 benchmark configuration works as follows. The current 6/14 preset merges before block 6 and splits after block 35, keeping about 37% of video tokens in the middle.

```
blocks 0-3      native tokens (32x32 px)     read the fine detail
   |  merge each 2x2 group of tokens into one, using their mean
blocks 4-33     merged tokens (64x64 px)     most of the work, 2.5x to 4x fewer video tokens
   |  split
blocks 34-49    native tokens (32x32 px)     redraw the fine detail
```

The name comes from this shape: wide, narrow, wide.

With `face_percent` 20 the middle blocks work on 2.5x fewer video tokens; with 0, on 4x fewer.

Three details make it work on a model that was never trained for it:

1. **Only the change is copied back.** The four native tokens keep the detail they had after block 3. The node adds what the middle blocks changed: `fine + (merged_out - merged_in)`.
2. **Positions stay correct.** H3 gives each token its own rotary position. A merged token gets the average position of the four it replaces, so both sizes can share one sequence.
3. **Faces are protected.** A face smaller than about 80 px covers little more than one merged token, and it deforms. H3 already "knows" where it is drawing faces, so a small linear probe (22 KB, included) reads that from block 28. In the next step, the 20% of the picture most likely to hold faces keeps its native tokens.

**Full explanation:** [docs/HOW_IT_WORKS.md](docs/HOW_IT_WORKS.md) covers every stage, the token counts, what fails and why, and the comparison with Token Merging.

**Grow:** [docs/GROW.md](docs/GROW.md) covers the Grow Sampler: its modes, timings, upscalers, guides and limits.

## Node reference

**MiniMax H3 Token Hourglass**: `MODEL` in, `MODEL` out. Every input also has a tooltip in ComfyUI.

| Input | Default | What it does |
|---|---|---|
| `first_blocks` | 6 | Blocks on native tokens at the start. With 1 the picture breaks. |
| `last_blocks` | 14 | Blocks on native tokens at the end. More is better for faces, but slower. |
| `start_sigma` | 1.0 | The node works at or below this noise level. Lower it to keep the first steps native. |
| `end_sigma` | 0.0 | The node works at or above this noise level. Raise it to keep the last steps native. |
| `face_percent` | 9 | Share of the picture that keeps native tokens because a face is likely there. 0 turns it off. |

Additional controls:

| Input | What it does |
|---|---|
| `keep_norm` | Rescales merged tokens to the average length of the originals. |
| `detail_percent` | Prioritizes detailed areas alongside face protection. It did not work well on crowds. |
| `native_every` | Runs every n-th step native and reuses its detail. For 15 steps or more with a deterministic sampler such as `euler`; not for LCM. |
| `size_bias` | 1 makes a merged token weigh as much as the four it replaces in the attention. |
| `light_blocks` | Makes some of the last blocks cheaper by reading fewer tokens. |
| `adaptive_percent` | Sets a shared budget for face, detail and cosine-based selection. 0 restores the original selector. |
| `hierarchical` | Allows pairs within 2×2 cells when adaptive selection is enabled. |
| `preserve_audio` | Number of transition blocks with full attention for audio and text before merging. |
| `temporal_protection` | Gives changing regions higher priority within the adaptive budget. |
| `temporal_consistency` | Smooths adaptive scores across adjacent latent frames. |
| `live_metrics` | Shows the live panel. |

More experimental, all off by default. Turn on `show_advanced` to see the hidden ones:

| Input | What it does |
|---|---|
| `dynamic` | Changes the adaptive budget inside the middle blocks, between `min_preserve` and `max_preserve`, when a few watched cells drift. Tuned by `monitor_percent`, `check_interval`, `sensitivity` and `max_transitions`. |
| `early_exit` | Goes back to native blocks when that drift reaches `exit_threshold`. Overrides `dynamic`. |
| `opening_budget` / `finishing_budget` | Replaces `adaptive_percent` in the first / last step. 0 = off. |
| `detail_gain` | Strengthens or softens the difference between the tokens of a cell when it splits. 1 = unchanged. |

**MiniMax H3 Grow Sampler**: `MODEL`, `CONDITIONING`, `LATENT`, `SIGMAS` and optionally `SAMPLER` in, `LATENT` out.

| Input | Default | What it does |
|---|---|---|
| `mode` | Percentage | How to choose the step where it grows: `Percentage`, `Auto`, `Manual` or `Preset`. |
| `scale` | 2 | Final size divided by start size. |
| `upscaler` | TAEH3 | How the clean estimate is enlarged. |
| `grow_percent` | 40 | Share of the steps at the small size. |
| `final_native` / `native_end_percent` | on / 20 | Share of the steps at the end that skip Hourglass. |
| `grow_step` / `native_steps` | 2 / 1 | The same two choices as step counts, in `Manual` mode. |
| `preset` / `grow_sigma` | Hybrid 5 / 0.9643 | Built-in Euler schedule, in `Preset` mode. |
| `noise_coupling` | 0 | Experimental. Makes the new noise follow the starting noise. |
| `live_metrics` | off | Shows the live panel. |

## Known limits

- Fine detail is softer than native H3 at the same frame size.
- Faces around 30 px, fast motion and small text come out worse than with native H3.
- The result is **not the same video** as native H3 with the same seed. The scene and camera stay similar, but people, objects and details change, as the demo shows.
- A second pass over a finished video did not work well in our test: background faces and sign text changed.
- We measured it at 2048x1152 only. Expect a smaller gain at lower resolutions, where attention costs less.
- The face probe was fitted on MiniMax-H3 and is not useful for other models.

## Troubleshooting

| Problem | Fix |
|---|---|
| "needs a width and height that are multiples of 64 px" | Change the size, for example to 2048x1152. |
| No speedup | Put Block Sparse Attention before the Hourglass, and check that `first_blocks + last_blocks` is below 50. |
| Deformed small faces | Raise `face_percent` or `last_blocks`, or move the camera closer in the prompt. |
| "needs SIGMAS" on the Grow Sampler | Connect ManualSigmas or BasicScheduler, or set `mode` to `Preset`. |
| Grow: the video is larger than expected | Width and height are the start size. Divide the size you want by `scale`. |
| Grow: wrong action or missing person | The draft decides this. Change the prompt or seed, or use a larger start size. |
| "does not support a denoise mask" | Remove the video mask, or turn the node off. |

## Tests

They use a tiny random H3 model on the CPU:

```bash
cd tests
PYTHONPATH=/path/to/ComfyUI python -m pytest --import-mode=importlib .
```

## References

- [Token Merging: Your ViT But Faster](https://arxiv.org/abs/2210.09461) (Bolya et al.): the optional `size_bias` input is their proportional attention.
- [Token Merging for Fast Stable Diffusion](https://arxiv.org/abs/2303.17604) (Bolya and Hoffman): earlier work on merging tokens in a trained diffusion model without retraining it.

- [arXiv 2605.18736](https://arxiv.org/abs/2605.18736): the idea of growing the resolution inside one diffusion run. See [Origin](docs/GROW.md#origin).

MiniMax-H3 is made by MiniMax. TAEH3 is made by madebyollin, and the optional H3 3D upscaler by LBH-123-AI; Grow downloads them on first use. The turbo LoRA used in the tests is made by Pika. None of them is included here, and each has its own license.

## License

The code is [GPL-3.0](LICENSE).
