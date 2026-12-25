# MiniMax H3 in ComfyUI: 493 s to 62 s with a 4-step LoRA and sparse attention

Picture to video with sound. A ComfyUI workflow for MiniMax H3 that adds two things to the 20-step base model: LightX2V's 4-step LoRA, and ComfyUI's own **Model Sparse Attention** node.

| MiniMax H3, same scene, first frame, prompt and seed | seconds per clip |
|---|---|
| base model, 20 steps | **493** |
| with the 4-step LoRA and the sparse node | **62** |

Conditions: medians of four scenes (one run each, one seed each) on one RTX 4090 (24 GB, 350 W limit), ComfyUI 0.49.3, 1344x768, 141 frames at 24 fps (5.9 s), warm runs. Smaller clips gain less, and the clip with the node is not identical to the one without it (what we saw is under Limits).

The sparse attention node belongs to ComfyUI and the 4-step LoRA to LightX2V. Neither is ours; we only measured them. Not affiliated with MiniMax, LightX2V, ComfyUI or the pi-H3 authors.

Brand: Grawwww. Video: https://youtu.be/q3T_vu2tmlY

No model weights are in this repository.

## What is here

| path | what it is |
|---|---|
| `workflows/h3-sparse_4step_first-frame.json` | **The main workflow.** 4-step LoRA and sparse node, ComfyUI core nodes only. |
| `workflows/pi-h3_4step_first-frame.json` | A second option: pi-H3 1.5 (4 or 2 steps), which needs the ComfyUI-piFlow custom node. |
| `example_first_frame.png` | The first frame both workflows load. The person in it is synthetic (AI-generated) and does not exist. |
| `results/` | The measurements: tables, one line per run (`runs.csv`), and the four prompts. |
| `LICENSE`, `NOTICE.md` | MIT for our files; model licences. |

## Run it

1. **ComfyUI 0.48 or newer.** The `spark-attn` method arrived in 0.48. Everything here was run on 0.49.3 only. If the node is missing, or `spark-attn` is not in its list, update.
2. **The card.** We measured it on an NVIDIA RTX 4090. The node only does its work on a `cuda` device with a compiled kernel for that card; otherwise it keeps normal (dense) attention. On a Mac it stays dense. This was read in ComfyUI's code (v0.49.3, `comfy_extras/nodes_sparse_attention.py`), not run. We have no data for AMD cards.
3. **Download the five files** (about 42 GB) into `ComfyUI/models/`:

| put it in | file | size | download from |
|---|---|---|---|
| `diffusion_models/` | `minimax_h3_fl2va_pruned_int8_convrot.safetensors` | 21.0 GB | [Comfy-Org/MiniMax-H3, diffusion_models](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/diffusion_models) |
| `loras/` | `minimax_h3_fl2v_turbo_4step_v1.0_768p_comfyui_bf16.safetensors` (LightX2V) | 2.0 GB | [Comfy-Org/MiniMax-H3, loras](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/loras) |
| `text_encoders/` | `qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` | 15.7 GB | [Comfy-Org/MiniMax-H3, text_encoders](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/text_encoders) |
| `vae/` | `minimax_h3_video_vae_int8_convrot.safetensors` (see the note below) | 2.8 GB | [Comfy-Org/MiniMax-H3, vae](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/vae) |
| `vae/` | `minimax_h3_audio_vae_fp32.safetensors` | 0.6 GB | [Comfy-Org/MiniMax-H3, vae](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/vae) |

4. Copy `example_first_frame.png` into `ComfyUI/input/`, or load your own picture (16:9, it is resized to 1344x768).
5. Drag `workflows/h3-sparse_4step_first-frame.json` into ComfyUI and press Run.

**Note on the video VAE.** The figures in the tables on this page are the first measurement. Our first measurements used a different int8 build of the video VAE than the one linked here, so we re-checked with Comfy-Org's file: the four scenes ran at a median of 63 s, the 20-step base took 495 s on one scene, and the 16 GB and 8 GB limit runs took 73.1 s and 90.5 s and stayed under their limits. The other timings were not re-run.

**Note on the LoRA version.** We also tried LightX2V's v1.3 ComfyUI file of this 4-step LoRA in ComfyUI 0.49.3 (shift 6, one seed per scene). At strength 1.0 a calm talking shot looked the same as with v1.0, but fast hands broke badly, with and without sparse attention; at 16 (two scenes) and at 8 (one scene) the output was noise. At 2.0, tried on two scenes with sparse attention, one was about on par with v1.0 and the other had stray blobs and see-through sleeves. So the workflow stays on v1.0.

## The settings that matter

- **Model wire:** LoRA, then **ModelSamplingMiniMaxH3** (`MiniMaxH3SigmaShift`), then **Model Sparse Attention** (`BlockSparseAttention`), then both the scheduler and the guider.
- **Shift 6 (video) / 3 (audio):** the values LightX2V lists for this LoRA. The node's own default for video is 12.
- **Sparse node:** `spark-attn`, keep_percent 20, start 0, end 1, min_tokens 12288, extra_tokens 0, `exact_kv_and_rows`, verbose on.
- **Sampling:** 4 steps, `res_multistep`, `simple`, BasicGuider (no CFG).
- A node you add by hand shows `extra_tokens` 256. `spark-attn` ignores it, as the node's tooltip says (one run with 256 gave the same frames and audio).
- ComfyUI marks this node as experimental. Keep a copy of your workflow without it.

## Compare with and without the node

1. Run the workflow once to warm up, then note the time of a run with the node (change the seed for the warm-up, then set it back to 5207).
2. Select **Model Sparse Attention (bypass to compare)** and press **Ctrl+B**. Change nothing else.
3. Run again, then compare the two times and the two clips.

The console says what really happened: with `verbose` on, a sparse run logs `sparse producer path: N tokens` (about 45,000 for this clip), and a dense one logs `dense (...)` with the reason.

We checked that the bypass removes the node from the prompt ComfyUI builds. The "without" timings were measured by sending that graph through the API, not with Ctrl+B.

### Using ComfyUI's own template instead

The template **MiniMax H3: Image to Video** (in ComfyUI: Templates, search for that name; file `video_minimax_h3_i2v.json`) is not copied here. Open its subgraph, put the sparse node after the model switch, and wire it to the scheduler and the guider. Outside the subgraph turn on `turbo_mode`, choose the 4-step LoRA and set `turbo_steps` to 4 (its turbo mode loads the 8-step LoRA by default). The template has no shift node: add one (6 / 3) to match the settings here. The timings on this page come from our graphs, not from the template.

## Measurements

Median seconds per clip, four scenes, 1344x768, 141 frames, full card, warm:

| set-up | dense | with sparse attention |
|---|---|---|
| MiniMax H3 base, 20 steps | **493** | 179 |
| FL2VA + LightX2V LoRA, 4 steps, shift 6 / 3 | 124 | **62** |
| Ref2VA + LightX2V LoRA, 4 steps (1) | 132 | 58 |
| pi-H3, 4 steps | not measured | 54 |
| pi-H3, 2 steps | not measured | 39 |
| Ref2VA-VSA + LightX2V LoRA, 4 steps (2) | | 85 |

(1) The dense run used the fp16 video VAE and the sparse one the int8 VAE, so this pair changes two things.
(2) A separately installed custom node with its own kind of sparse attention, at its own sparsity setting (0.75), so it is not a like-for-like comparison with keep 20 %.

At 832x480 (one scene) the 4-step LoRA took 43 s without the node and 36 s with it. At 832x480 and 39 frames the clip is under `min_tokens` and the node leaves it dense.

### With part of the card held back

One scene ("talking"), one RTX 4090 with memory held back through `--reserve-vram`. **These are not real 16 GB or 8 GB cards**, and a real smaller card can be slower.

| limit on ComfyUI's peak | `--reserve-vram` | set-up | seconds | ComfyUI's peak |
|---|---|---|---|---|
| 16 GB case (at most 15 GiB) | 10 | LoRA + sparse node | 72 | 14.9 GiB |
| 16 GB case | 10 | base, 20 steps, dense | 510 | 14.7 GiB |
| 8 GB case (at most 7 GiB) | 18 | LoRA + sparse node | 88 | 6.8 GiB |

The LoRA runs gave the same picture, pixel for pixel, as on the full card. The 16 GB case passed by about 100 MiB only. In the 8 GB case ComfyUI also used about 5.4 GiB of system RAM (14.4 GiB counting file cache), on a machine with 30 GB.

More rows, per scene and per run: [results/](results/README.md).

## What to load

| your case | load | what to expect |
|---|---|---|
| You have a first frame and want speed | FL2VA + the LoRA with shift 6 / 3 + the sparse node (the main workflow) | about 62 s; fast hands can melt |
| Fast hands | try Ref2VA + LightX2V LoRA + the sparse node first | about 58 s; hands were the most solid, some fingers still fused, and it pushed in on the walking man |
| One character that has to look the same | Ref2VA with your reference images + the sparse node | check small details; the room can change |
| A shot that matters and you can wait | base model, 20 steps + the sparse node | about 3 minutes |
| A quick draft with quiet hands | pi-H3, 2 steps | about 39 s; fast hands go see-through |

This repository has ready workflows for the first row and for pi-H3 (set `steps` to 2 for the last row), not for the Ref2VA rows.

## The pi-H3 workflow

`workflows/pi-h3_4step_first-frame.json` uses the same files as the main workflow except the LoRA, plus:

- [ComfyUI-piFlow](https://github.com/Lakonik/ComfyUI-piFlow) in `custom_nodes/` (tested at commit `d36494a309254a44c175b558abc7cd0719e78082`).
- `pi_h3_1_5_4step_dwd_adapter_int8_convrot.safetensors` and `pi_h3_1_5_2step_dwd_adapter_int8_convrot.safetensors` (2.2 GB each) from [Lakonik/pi-H3](https://huggingface.co/Lakonik/pi-H3/tree/main), into `models/loras/`. Install both.

Total about 44 GB. The sparse node is already wired in. For 2 steps, set `steps` to 2 on the node **pi-H3 Adapter (2 or 4 steps)**; it switches the adapter file too (read from the wiring, not run from the interface). It takes no reference images here.

## Limits

- One machine, one card, one ComfyUI version. No smaller card, no Mac and no AMD card was run.
- The timings are one seed per scene. For quality we compared LoRA v1.0 with and without sparse attention on three seeds in each of four scenes. On the two added seeds, judged blind by an AI agent from sampled frames, the sparse clip had at most one more broken-hand frame out of 36 than its dense pair, and no face or framing fault of its own. Fingers melt in fast clapping either way. The other arms were judged on one seed, not blind.
- **Not identical:** with the node the movement, at times clearly, and small details differ from the dense clip.
- **Fast hands** can melt or turn see-through, with and without the node. With the base model they came out slightly softer with the node.
- Short or small clips gain much less.
- One shape and length for the headline figures (1344x768, 141 frames).
- Sound was not judged by ear.
- LightX2V has published newer versions of its 4-step LoRA than the v1.0 used here. Only v1.3 was tried (see the note under "Run it").

## Credits and licences

The files we wrote here are MIT (`LICENSE`). The pi-H3 workflow is adapted from a ComfyUI-piFlow example (Apache-2.0, `workflows/LICENSE-ComfyUI-piFlow.txt`).

Models and files are not included: the H3 models and VAEs, the LightX2V LoRAs, the pi-H3 adapters, and Pika H3 Flex (measured only). Each of these files is distributed by its author under the MiniMax H3 Community License Agreement (link in [NOTICE.md](NOTICE.md)). That agreement has territorial and use restrictions, including for the EU, UK, South Korea and the US, so read it and obtain any authorization it requires from MiniMax before you run these files. This repository is not a licence and says nothing about what is permitted for you.

Powered by MiniMax H3. MiniMax H3 is licensed under the MiniMax H3 Community License Agreement.
