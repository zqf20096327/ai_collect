# MiniMax H3 TARA Motion Transfer (ComfyUI)

A ComfyUI workflow from [Noncoder](https://www.youtube.com/@noncoderr)'s tutorial on motion transfer with MiniMax H3 and the TARA LoRA.

Give it one picture of a character and one short video of someone moving. The character from the picture performs the moves from the video, in step with it. The whole image is generated, and the clip's original sound can be kept.

Two terms, explained once:

- **LoRA:** a small add-on file that teaches the base model one extra skill. Here the skill is motion transfer.
- **TARA** (Temporally Aligned Reference Attention): the method that keeps the new video in time with your motion clip, frame by frame.

## How it works

1. **Clip** loads the video, **Part of the clip to use** trims it in seconds, and **Auto size + length** picks the working sizes and frame count.
2. **MiniMax H3 Reference to Video** takes your picture as `<Picture 1>`, the clip as `<Video 1>`, and your prompt.
3. The **TARA node** lines the clip's timing up with the new video, so each move lands on the same frame.
4. H3 renders in 8 steps with the Turbo LoRA.
5. **Optional:** **Redraw at 1.5× (sharper hands)** enlarges the finished take 1.5× and redraws its detail in 4 light steps.
6. **Keep clip sound** decides whether the saved MP4 carries the clip's audio or silence.

## What you need

- **ComfyUI**, updated. Tested on 0.45.3 and 0.45.4. The MiniMax H3 nodes are built in.
- **An NVIDIA graphics card.** Tested on an RTX 5070 Ti (16 GB VRAM) with 32 GB of RAM.
- **About 43 GB of disk space** for the models (about 42 GB without the optional redraw).
- **Internet on the first run.** The TARA node downloads a small speed-up file (a few MB) once.
- **A current NVIDIA driver.** The speed-up file needs a driver that supports CUDA 13.

### Custom nodes

- [ComfyUI-BFSNodes](https://github.com/alisson-anjos/ComfyUI-BFSNodes): the TARA node and **BFS H3 Prepare Native Video**. Use a version that includes both.

Everything else is built into ComfyUI.

### Models

| File | Size | ComfyUI folder |
|---|---|---|
| [minimax_h3_ref2va_pruned_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors) | 21 GB | `models/diffusion_models` |
| [qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors) | 15.7 GB | `models/text_encoders` |
| [minimax_h3_video_vae_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_video_vae_int8_convrot.safetensors) | 2.8 GB | `models/vae` |
| [minimax_h3_ref2v_turbo_8step_v1.0_768p_comfyui_bf16.safetensors](https://huggingface.co/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_ref2v_turbo_8step_v1.0_768p_comfyui_bf16.safetensors) | 2 GB | `models/loras` |
| [minimax_h3_ref2va_training_adapter_v2.safetensors](https://huggingface.co/ostris/minimax_h3_training_adapter/resolve/main/minimax_h3_ref2va_training_adapter_v2.safetensors) | 310 MB | `models/loras` |
| [minimax_h3_motion_transfer_tara_v1.0_ref2va.safetensors](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/loras/base_loras_ignore/minimax_h3_motion_transfer_tara_v1.0_ref2va.safetensors) (the 620 MB original) | 620 MB | `models/loras` |
| [minimax_h3_latent_upscaler_3d_conv_v1_fp16.safetensors](https://huggingface.co/LBH-123-AI/Minimax_h3_latent_Upscaler/resolve/main/minimax_h3_latent_upscaler_3d_conv_v1/minimax_h3_latent_upscaler_3d_conv_v1_fp16.safetensors) (only for the redraw) | 690 MB | `models/latent_upscale_models` |

The model must be the **ref2va** one. The H3 text encoder here is NVFP4, built for RTX 50 cards. On an RTX 30 or 40 card, try `qwen3vl_32b_minimax_h3_int8_convrot` (27 GB) from the same Comfy-Org folder. That pairing hasn't been tested with this workflow.

### Which TARA file do you have?

The TARA LoRA exists in two versions **with the same file name**. Check the file size, because it decides one switch in the workflow:

| Your TARA file | Where it comes from | "Original TARA training adapter" node |
|---|---|---|
| **620 MB** | the `loras/base_loras_ignore` folder (the link above) | Leave it **on**. This is how the workflow ships and how it was tested. |
| **126 MB** | the main `loras` folder | **Bypass it** (select the node, press Ctrl+B). The adapter is already inside this file. |

The LoRA's author says both routes give matching results, and that the adapter must never be loaded twice. The 126 MB route hasn't been tested with this workflow.

## Start here

1. Update ComfyUI and your NVIDIA driver.
2. Download this repository with **Code > Download ZIP** and extract it.
3. Drag `workflows/MiniMax_H3_TARA_Motion_Transfer.json` onto the ComfyUI canvas.
4. Install the missing custom nodes with **Manager > Install Missing Custom Nodes**, then restart ComfyUI.
5. Download the models above into the folders shown. ComfyUI also offers these download links when a model is missing.
6. If a loader has a red outline, click its file name and pick the file you downloaded. That includes **H3 latent upscaler** in **7 · Redraw**.
7. Read the **START HERE** note on the canvas.

What the workflow starts with:

- **Picture 1** starts on `example.png`, the sample picture that ships in ComfyUI's `input` folder, and **Clip** starts empty. Load your own. If your `input` folder has no `example.png`, pick your own picture there.
- The prompt box starts with a template. Replace the [bracketed] parts with the person and the setting in your picture.
- **Part of the clip to use** starts at 0 seconds, for 3.1 seconds.
- `structure_guidance` is 1.5. **Redraw at 1.5×** and **Keep clip sound** start off.

## What's in the workflow

The blue groups are the ones you change. The grey ones are the engine.

| Group | What it holds |
|---|---|
| 1 · Models | The base model, the text encoder and the video VAE |
| **2 · Picture + clip** | **Picture 1 · your character**, **Clip · the moves to copy**, and **Part of the clip to use (seconds)** |
| Auto size | **Auto size + length**, **Sizes picked**, and the math for the redraw size. Leave it as is, apart from the quality settings under "Sizes". |
| 3 · LoRAs | 8-step turbo, Original TARA training adapter, TARA motion LoRA and Model Attention Backend |
| **4 · Prompt** | The scene description. Width, height and length are wired from Auto size. |
| **5 · TARA motion transfer** | The TARA node. Leave its four timing numbers alone. `structure_guidance` 1.5 follows the clip's poses more closely. |
| 6 · Sampler + seed | The seed and the 8 steps |
| **7 · Redraw at 1.5× (optional, sharper hands)** | The switch **Redraw at 1.5× (sharper hands)**. Everything else in the group is the engine. |
| 8 · Decode + save | **Save Video** and its file name |
| **Clip sound** | **Keep clip sound**, and the silence used for clips without sound |

## Run it, step by step

1. **Load Picture 1 and Clip.** Use a clip of one clear person, with the camera fairly steady. Frame the picture like the clip: a full-body picture for a full-body clip, a waist-up picture for a waist-up clip.
2. **Choose a start time and duration** in **Part of the clip to use**. The workflow starts at 3.1 seconds, a good first test.
3. **Write the prompt.** Fill in the template in the prompt box, or start from the examples below. Describe the person and setting in your picture.
4. **Check `structure_guidance`** in **5 · TARA motion transfer**. The workflow is set to 1.5, which follows the clip's poses more closely and was the sharpest setting in our tests. Set it to 1.0 (off) for runs about 30% faster.
5. **Optional: switch on Redraw at 1.5× (sharper hands)** if hands need to be sharp. Test without it first: it adds several minutes and needs more memory.
6. **Set Keep clip sound.** On keeps the clip audio if it has any. Off saves a silent track. A silent source also saves a silent track with the switch on.
7. **Name the result** in **Save Video → filename_prefix** (it starts as `TARA/motion_transfer`), then run.

### Sizes

**Auto size + length** reads the clip's shape and picks a width, height and frame count that H3 accepts, so you never type a size. **Sizes picked** shows what it chose after a run.

| Setting | Workflow value | What it does |
|---|---|---|
| `output_scale` | 1.2 | Scales the clip's size up or down before the cap |
| `max_megapixels` | 1.3 | Caps the render size. With `output_scale` 1.2, a 720 × 1280 clip renders at 832 × 1504. |
| `reference_scale` | 0.6 | Shrinks the copy of the clip that TARA reads the moves from. Full size (1.0) took longer and didn't sharpen fast arms in our test. |

For a quick test, lower `max_megapixels` (the node's own default is 0.4). With the redraw on, the saved video is 1.5× the render size: 1248 × 2240 for a 720 × 1280 clip.

**Faces need pixels.** In a full-body shot rendered at 352 × 640, the face is only about 40 pixels wide and comes out smeared. At 704 × 1280 it is about 90 pixels wide and comes out clean. A waist-up shot already has a big face, so a smaller size is enough there.

**Hands need pixels too.** H3 works on a grid of 16-pixel cells, so a finger in a small hand is about one cell. In our tests, hands under about 150 pixels wide came out waxy, and bigger, slower hands came out sharp.

**ref_image_size** defaults to `max`, which feeds H3 a higher resolution version of the picture. In the full-body test it sharpened the face slightly and added about 8 seconds.

### Redraw at 1.5×

Switch **Redraw at 1.5× (sharper hands)** on to enlarge the finished take 1.5× with the **H3 latent upscaler**, a small model that enlarges H3's working image before it becomes video. The group then redraws the enlarged take in 4 light steps. Light steps keep the motion, pose and background, and redraw only the detail.

In our test it fixed slow and held hands, gave cleaner eyes, and halved the background flicker. Fast hand moves stayed blurred. It fits in 16 GB and added about 5½ minutes to a 3.75-second clip with `structure_guidance` at 1.0. At 1.5 it adds more. Leave the rest of the group as it is.

### Lengths

H3 only accepts frame counts of 17n + 5. At 24 frames per second:

| Duration to enter | Frames | Real length |
|---|---|---|
| 3.1 s | 73 | 3.04 s |
| 3.8 s | 90 | 3.75 s |
| 4.5 s | 107 | 4.46 s |

The workflow trims first, then resamples to 24 fps and rounds down to an H3 frame count. A shorter clip uses the available footage.

### How long a run takes

On the RTX 5070 Ti with `structure_guidance` 1.5 and the redraw off, a 3.75-second clip took about 6½ minutes and a 4.5-second clip about 8 minutes. With the redraw on, each clip took 11 to 19 minutes.

## The prompt

The TARA LoRA expects the word `motion_transfer:` followed by six labelled parts. The prompt box in the workflow starts with a template in this format. This is the prompt from a tested run (an elf picture and a clip of a TV presenter gesturing):

```
motion_transfer:
subject_definitions: <Subject 1> is the adult fantasy elf in <Picture 1>, with pale blue-gray skin, long dark swept-back hair, large pointed ears, yellow eyes, and ornate dark green and gold armor.
summary: <Subject 1> performs the exact head, arm and hand movements of the main performer in <Video 1>, synchronized frame by frame. Use the character identity, costume and dark cavern setting from <Picture 1>.
retention_analysis: Fully preserve the elf's face, pointed ears, yellow eyes, hairstyle, blue-gray skin and dark green gold-trimmed armor from <Picture 1>. Transfer only the performance and timing from <Video 1>. Do not retain the presenter's face, glasses, suit, red tie, television graphics or studio background.
detailed_description: A single continuous waist-up shot of the elf in a dimly lit cavern. Fixed frontal camera. Both hands gesture expressively exactly as in <Video 1>, lifting, moving inward, opening and lowering in the same sequence. Match the source head turns and facial performance. Preserve the reference's cinematic fantasy appearance and consistent lighting. No cuts, no camera motion, no titles or logos.
overall_soundscape: Silent.
non_diegetic_music: None.
```

For a full-body dance that stays in the picture's own setting, this prompt was tested at 704 × 1280 (a studio picture of a woman in a red puffer jacket, and a clip of a dancer on a dark stage):

```
motion_transfer:
subject_definitions: <Subject 1> is the single woman shown in <Picture 1>. <Picture 1> defines her exact facial features, black hair tied in a low ponytail with bangs, bright red puffer jacket, white hoodie, loose light-blue jeans, white chunky sneakers, and the entire pale-gray studio environment.
summary: Animate <Picture 1> into a full-body dance video. The woman performs the dance movements and timing from <Video 1> while remaining in the pale-gray photographic studio shown in <Picture 1>.
retention_analysis: Preserve the character AND the complete setting from <Picture 1> throughout every frame. Keep her facial proportions, hairstyle, clothes, soft frontal lighting, pale-gray backdrop, and pale-gray floor. <Video 1> supplies only the sequence and timing of body movements. Replace the source video's entire scene with the studio from <Picture 1>.
detailed_description: One woman dances alone against a seamless light-gray cyclorama that curves continuously into the light-gray floor. The pale-gray studio fills the whole frame, including all corners and the area under her feet, with soft diffuse illumination and a subtle contact shadow. Her face remains the same as <Picture 1> during head turns. Her white hoodie covers her waist under the red jacket throughout the dance, including when her arms are raised. Her hair stays tied back. Match the guide's steps, hip movements, arm gestures and head turns in sequence. Fixed frontal camera, uninterrupted full-body framing from head to shoes, no cuts or camera movement.
overall_soundscape: Silent.
non_diegetic_music: None.
```

What each part is for:

| Part | What to write |
|---|---|
| `subject_definitions` | Who `<Subject 1>` is. Describe the picture exactly: face, hair, clothes. |
| `summary` | What moves (whole body, or head and hands) and where the look and the background come from. |
| `retention_analysis` | What to keep from the picture, and a "Do not retain" list of the original person's face, hair and clothes. |
| `detailed_description` | The shot (full-body or waist-up, fixed camera) and the moves in order. For one continuous shot, end with "No cuts, no camera motion, no titles or logos." For a clip with cuts, write "a sequence of quick shots that follow the cuts of the guide" and list the shots. |
| `overall_soundscape` | `Silent.` The workflow uses the original clip audio separately. |
| `non_diegetic_music` | `None.` |

**The prompt decides the background, and one short line isn't always enough.** At the small render size, "Use the ... background from `<Picture 1>`" worked. At 704 × 1280, the same prompt and seed kept the clip's dark stage. The second prompt above fixed that by describing the picture's setting in every part: what it is, that it fills the whole frame, and that it replaces the clip's scene.

Use that wording in every prompt from the start, and don't name the clip's scenery to rule it out. In our 12-clip test, a prompt that listed the clip's pier and water to leave them out put the robot on the pier. The wording above fixed it with the same seed.

## Picking clips and pictures

**The motion clip**

- **One clear person**, with the camera fairly steady. A second person in the clip can stay in the result as a second person if the prompt describes them.
- **Clips with hard cuts work.** TARA follows the clip through each cut, and the result cuts on the same frames (tested on two anime clips). Describe the shot sequence in the prompt. For longer videos, the LoRA's author has a separate [Planner workflow](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/blob/main/workflows/README.md).
- **Everything you want copied must be in the frame.** H3 can't see hands or feet that the frame cuts off, so it will make those moves up.
- **Very fast hands come out soft.** Clear, readable moves work best. The redraw fixes slow and held hands but not very fast ones.

**The picture**

- **Frame it like the clip.** Full body for a full-body clip, waist-up for a waist-up clip.
- **Pick a character that suits the moves.** Give a woman's dance a woman character. For fast arm moves, choose bare or fitted arms: fluffy oversized sleeves streaked on every fast move in our tests.
- **One picture is enough.** This workflow has one picture connected.
- **Describe it exactly in the prompt:** face, hair and clothes.

## Troubleshooting

### Loading and setup

| What you see | Why | Fix |
|---|---|---|
| Red nodes or "missing node types" when the workflow opens | A custom node pack is missing or old | **Manager > Install Missing Custom Nodes**, restart ComfyUI. BFSNodes must be 1.115.33 or newer. |
| A loader has a red outline, or the run stops with "value not in list" | The node points at a file name or folder that isn't on your PC | Click the file name in that node and pick the file you downloaded. |
| `RuntimeError: USE_FLASH_ATTENTION was not enabled for build.` | The "flash partitions" setting doesn't work with this PyTorch build on Windows | In **Model Attention Backend** choose `comfy kitchen attention`. In the **TARA node**, set **attention_backend** to `comfy kitchen (experimental)`. The workflow ships this way. |
| The first run pauses at the TARA step | It's downloading the speed-up file (a few MB), once | Stay online and wait. The console then shows `Kitchen ONE-PASS dense kernel ACTIVE`. |
| The run works, but the console never shows `Kitchen ONE-PASS dense kernel ACTIVE` | The speed-up file didn't load, so a slower path is running | Update your NVIDIA driver (it must support CUDA 13) and BFSNodes. Automatic download covers RTX 30, 40 and 50 cards on Windows. For anything else, see the author's [kernel notes](https://github.com/alisson-anjos/ComfyUI-BFSNodes/blob/main/H3_NATIVE_TEMPORAL.md#kernel-downloads). |

### Clip and sizes

| What you see | Why | Fix |
|---|---|---|
| **Sizes picked** shows a smaller size than you expected | `max_megapixels` caps the render | Raise `max_megapixels` in **Auto size + length**. |
| The result is slightly shorter than the duration you entered | H3 rounds down to a supported frame count | Check **Sizes picked** for the actual length. |

### The result

| What you see | Why | Fix |
|---|---|---|
| The legs or head don't match the clip | The clip's frame cuts them off, so H3 makes them up | Use a clip that shows everything you want copied. |
| The face is smeared on a full-body clip | The face gets too few pixels at a low render size | Keep `max_megapixels` at 1.3 or higher, check **Sizes picked**, and try the redraw. |
| The background comes from the clip, or from the wrong place | A short background line can lose out, and naming the clip's scenery can pull it in | Use the second example prompt's wording in every part, and don't name the clip's scenery. To keep the clip's setting instead, say so in `summary`. |
| Bare waist shows when the arms go up | A short jacket rides up, and nothing in the prompt covers the gap | Say what covers it: "Her white hoodie covers her waist under the red jacket, including when her arms are raised." In the test this also left the jacket hanging open. |
| The original person's hair or clothes show up on your character | The prompt didn't rule them out | Add them to the "Do not retain" list, and describe your character's own hair and clothes in `subject_definitions`. |
| Hands look waxy, soft or doubled | Hands under about 150 px wide get too few pixels, and fast moves blur | Switch on **Redraw at 1.5×** for slow or held hands. Very fast moves stay blurred, the same way they blur in the clip. Avoid fluffy sleeves for fast arm moves. |
| The result doesn't cut where the clip cuts | The prompt describes one continuous shot | In `detailed_description`, write "a sequence of quick shots that follow the cuts of the guide" and list the shots. |
| You have the 126 MB TARA file and the result looks off | The adapter may be loaded twice | Bypass **Original TARA training adapter** (Ctrl+B). See "Which TARA file do you have?" |
| No sound | The source is silent or **Keep clip sound** is off | Check the source clip's audio and switch **Keep clip sound** on. |
| Out of memory, or very slow | The render, or the 1.5× redraw, is too large for your card | Switch off **Redraw at 1.5×**, lower `max_megapixels`, or use a shorter excerpt. |

## Tested on

### 12 clips with this workflow

RTX 5070 Ti (16 GB VRAM), 32 GB RAM, Windows, ComfyUI 0.45.4, BFSNodes 1.121.0. Every run: seed 20261113, 8 steps, `output_scale` 1.2, `max_megapixels` 1.3, `reference_scale` 0.6, `structure_guidance` 1.5 (1.0 on the runway walk) and the redraw on. Each clip took 11 to 19 minutes.

| Clips | Frames | Saved size | Result |
|---|---|---|---|
| Full-body dances (jazz, masked dance) | 107 | 1248 × 2240 and 1248 × 2208 | Pass. The steps land on the clip's beat. Arms blur only where the clip's arms blur. |
| Sports and stunts (freestyle ball, handstands, backflip, football with a second player, knee slide, juggling) | 73 to 107 | 1152 × 2016 to 1248 × 2240 | Pass. The ball, the second player and the full backflip all came through. |
| Close-up pose and runway walk | 107 and 90 | 1248 × 2240 | Pass. The close-up has the sharpest face of the batch. |
| Anime clips with hard cuts | 107 | 1344 × 1536 and 1248 × 1824 | Pass. The result cuts on the clip's own cut frames. |

Two clips needed a second take: the handstands (the first prompt named the clip's scenery, see "The prompt") and the close-up pose (changed to a character that suits the clip).

### First model tests

RTX 5070 Ti (16 GB VRAM), 32 GB RAM, Windows, ComfyUI 0.44.2 and 0.45.3, BFSNodes 1.121.0. Every run: 73 frames, 8 steps. These ran before **Auto size + length** was added, so the sizes were typed in by hand.

| Test | Clip size | Render size | Time | Result |
|---|---|---|---|---|
| Waist-up presenter, onto an elf picture | 640 × 352 | 640 × 352 | 55 to 60 s | The look held and the gestures followed. Fast hands were soft. |
| Full-body dance, small render | 352 × 640 | 352 × 640 | 51 s | The moves followed frame for frame. The face was smeared. |
| Full-body dance, large render | 352 × 640 | 704 × 1280 | about 2 min | Clean face, moves in step with the clip (0 frames of lag). |

The same settings and seed give the same video again, so change the seed in **6 · Sampler + seed** for a different take.

## Known limits

- Clips with cuts work when the prompt describes the shots (tested on two anime clips). Longer videos need the author's Planner workflow.
- One picture is connected.
- The face comes out close to the picture, not identical.
- A full-body shot needs the large render size for a clean face.
- Very fast hand and arm moves stay blurred, even with the redraw.
- The whole frame is new. To keep your original footage and change only certain people, use the [Multi Swap workflow](https://github.com/TheBeast-Spec/minimax-h3-multi-swap-comfyui) instead.
- The speed-up file was only confirmed here on an RTX 50 card.

## Credits

- The TARA method, the Motion Transfer TARA LoRA and ComfyUI-BFSNodes by [Alissonerdx](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI). The author's [motion transfer guide](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/blob/main/docs/motion-transfer.md) covers more setups.
- [MiniMax H3](https://huggingface.co/MiniMaxAI/MiniMax-H3) by MiniMaxAI, with ComfyUI-ready weights by [Comfy-Org](https://huggingface.co/Comfy-Org/MiniMax-H3)
- [Training adapter](https://huggingface.co/ostris/minimax_h3_training_adapter) by ostris
- [Turbo LoRA](https://huggingface.co/lightx2v/Minimax-h3-Turbo) by lightx2v
- [H3 latent upscaler](https://huggingface.co/LBH-123-AI/Minimax_h3_latent_Upscaler) by LBH-123-AI. The redraw steps follow the H3 dual preset in comfyui-easy-media.

## Licence and privacy

Third-party nodes and model weights keep their own licences. The Motion Transfer LoRA has [its own licence](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/blob/main/LICENSE_MOTION_TRANSFER.md): read it before commercial use. Only publish results made from clips and pictures you have the rights to use.

This repository contains no model weights, pictures, videos, personal file paths, credentials or metadata from the machine it was made on.
