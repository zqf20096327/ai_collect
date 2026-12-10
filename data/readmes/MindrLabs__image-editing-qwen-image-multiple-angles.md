[English](README.md) · [한국어](README.ko.md) · [中文](README.zh-cn.md)

# image-editing-qwen-image-multiple-angles

This service changes the camera angle of a photo with Qwen-Image-Edit-2511 and fal's Multiple-Angles LoRA. It takes one source photo and a text instruction in the form `<sks> direction elevation distance`; no 3D guide is needed. Both the base weights and the LoRA are Apache-2.0.

![Uploading the W-1 photo in the Gradio UI, running a right side, high-angle instruction, and getting the photo seen from above on the right](docs/images/shared/edit-2511-angles-webui-demo.gif)

The result in the GIF was made on an RTX 4090 with the same request (seed 42, 1184×1184); the wait shown on screen is not the real generation time.

## Quick start

It needs [model-compose](https://github.com/hanyeol/model-compose) at commit `399f4e32` or later. That version is not on PyPI yet, so install it from GitHub.

Install with [uv](https://docs.astral.sh/uv/):

```bash
uv pip install "git+https://github.com/hanyeol/model-compose@399f4e32" python-multipart
```

Or with pip:

```bash
pip install "git+https://github.com/hanyeol/model-compose@399f4e32" python-multipart
```

Clone this repository:

```bash
git clone https://github.com/MindrLabs/image-editing-qwen-image-multiple-angles
cd image-editing-qwen-image-multiple-angles
```

Run it (60 GB or more of GPU memory, original bf16 weights):

```bash
model-compose up
```

This config supports only the original bf16 weights. Most results in this report were measured on an RTX 4090 (24 GB) with nf4 quantization; that config is not included in this repository. The quantization is described under [Test setup](#test-setup).

The API is at http://localhost:8080/api and the Gradio UI at http://localhost:8081. It takes one source photo and an instruction; see [Writing the instruction](#writing-the-instruction).

## Writing the instruction

Write the direction, elevation, and distance after `<sks>`, in that order. According to the LoRA card the order matters, and it was trained on 96 combinations: 8 directions × 4 elevations × 3 distances.

| Axis | Values |
| :---: | --- |
| Direction | `front view`(0°), `front-right quarter view`(45°), `right side view`(90°), `back-right quarter view`(135°), `back view`(180°), `back-left quarter view`(225°), `left side view`(270°), `front-left quarter view`(315°) |
| Elevation | `low-angle shot`(−30°), `eye-level shot`(0°), `elevated shot`(30°), `high-angle shot`(60°) |
| Distance | `close-up`(×0.6), `medium shot`(×1.0), `wide shot`(×1.8) |

This report used only `medium shot` for distance. In the text, directions are written as angles or names such as right side (90°), and elevations as high angle (`high-angle shot`), low angle (`low-angle shot`), and 30° elevation (`elevated shot`). An instruction in exactly this form is called the card prompt; the sentences added to it (rotation phrase, room description, pose phrase) are in the table below. Right means the camera moving toward the right of the source frame.

Example request:

```bash
curl -o out.png localhost:8080/api/workflows/runs \
  -F workflow_id=edit -F wait_for_completion=true -F output_only=true \
  -F "input.image=@photo.png;type=application/octet-stream" \
  --form-string "input.prompt=<sks> right side view eye-level shot medium shot" \
  -F input.width=896 -F input.height=1600 -F input.seed=42
```

LoRA strength is set by the server environment variable `ANGLE_LORA_WEIGHT` (default 0.9; 0 turns the LoRA off). Without width and height, the output keeps the input's aspect ratio at about 1 MP; this report passed the input's own size.

<details>
<summary>Phrases added in this report</summary>

| Test | Phrase |
| :---: | --- |
| Rotation phrase (right 45°) | `<sks> front-right quarter view eye-level shot medium shot. 将镜头向右旋转45度 Rotate the camera 45 degrees to the right.` |
| Room description (right 45°) | `<sks> front-right quarter view eye-level shot medium shot. 将镜头向右旋转45度 The camera orbits 45 degrees to the right around her, and the room turns with the view: the curtain wall is now seen at an angle, the room's side wall and corner come into view, and the light stripes on the floor run in a new direction. She keeps the same squatting pose.` |
| Pose keeping (high angle, back) | `<sks> back view high-angle shot medium shot. She keeps the same low squatting pose with her knees bent and the midi pleated skirt draped over her knees.` |
| Low angle | `<sks> front view low-angle shot medium shot. 将镜头向下移动，仰视角度，保持姿势不变 Move the camera down to a low-angle view, keep the same pose.` |
| Depth guide (extra) | `参考图2的深度图重新拍摄图1的场景，人物保持不动，只移动镜头。 Picture 2 is a depth map of the woman in Picture 1 seen from the new camera position: near is bright, far is dark, black is empty space. It carries only her shape and position. Re-shoot the real photo of Picture 1 from that camera position: her outline and pose follow the depth map, while her face, skin, hair, clothes, the room and the lighting stay photographic, exactly as in Picture 1. She does not turn with the camera: she keeps looking where she looked in Picture 1, not into the new camera. The result is a photo, not a depth map. The new camera position is raised above her and looks down at her, as the depth map shows: more of the cream carpet is visible around her and the sheer white curtains are seen from a higher point. She keeps the same low squatting pose.` |
| Depth guide, back (extra) | `From this camera position she is seen from behind: the frame shows the back of her head and her long straight black hair falling down her back. Her face is not visible at all; she does not turn her head toward the camera.` |

</details>

## Summary

On a photo with visible background (W-1), turning the LoRA on moves the camera in the instructed direction. With it off, the background stays put and only the person turns. W-1 reaches a high angle without the LoRA, but looking down while also changing direction works only with it on. S-1, a squatting figure, mostly stayed at the source height with the LoRA off. Back (180°) and low angle did not work even with it on.

The results above are one image per direction at seed 42. Running the right side view with three seeds clearly moved the camera in one, so expect about a 1 in 3 chance per run and run several seeds. At about 165 s per image on the RTX 4090, a usable side view takes around 8 minutes. All inputs are three generated photos of one person each (W-1 on a street, S-1 indoors, M-1 in a studio); product shots and real photos were not tested.

![W-1 source and right side, back, high angle, and high angle + right side, LoRA off and on](docs/images/en/street-summary.jpg)

Figure 1 (RTX 4090, seed 42, LoRA strength 0.9): ✓ marks a cell where both the camera and the person moved as instructed, ✗ one where the camera did not move. If the wall, pole, and alley stay in place, the camera did not move. The LoRA-on back view only flips the alley from right to left and still faces the wall, so it is ✗; the high-angle column has no direction instruction and is unmarked.

| Device | Condition (40 steps) | One image (s) | Peak GPU memory |
| :---: | --- | --- | --- |
| RTX 4090 (nf4) | LoRA on, 896×1600 | 165\~171 | 22.9 GB |
| RTX 4090 (nf4) | LoRA off, 896×1600 | 140 | 22.6 GB |
| DGX Spark (bf16) | LoRA on, 1184×1184 | 414\~417 | 59.6 GB |
| DGX Spark (bf16) | LoRA off, 1184×1184 | 332 | 59.6 GB |
| Apple M2 16GB | Not measured | — | — |

- Each device ran at the precision it can hold. The RTX 4090 was quantized to nf4 to fit in 24 GB; the DGX Spark loaded the full bf16 weights without quantization. The two times are not a like-for-like comparison.
- The DGX Spark was measured only on W-1 (1184×1184). Its pixel count is close to 896×1600, and the RTX 4090 value at the same resolution is in the timing details under Test setup.

## Test setup

Measured on one RTX 4090 (24 GB) with 40 steps, `true_cfg_scale` 4.0, `negative_prompt` set to a single space, and output the same size as the input. The sampling values come from the example code on the Qwen-Image-Edit-2511 card; no Lightning LoRA was used. All figures are RTX 4090 results; on the DGX Spark (bf16) only the timing and four W-1 right side images were measured.

| ID | Description |
| :---: | --- |
| W-1 | A woman standing on a street. The wall, the pole and stool on the left, and the alley on the right make it the main input for judging camera moves |
| S-1 | A woman squatting indoors in front of curtains |
| M-1 | A man standing with arms crossed in a plain studio |

![The three inputs S-1, M-1, W-1](docs/images/en/inputs.jpg)

Figure 2: the three inputs. Fictional people: faces made with Qwen-Image-2512 and extended to full body with Qwen-Image-Edit-2511. No photos of real people were used.

A person judged each image on two axes.

| Judgment | Criterion | Mark |
| :---: | --- | :---: |
| Camera move (main metric) | Did the background (wall, pole, alley, floor) move in the instructed direction? If the background stays and only the person turns, it fails | ✗ |
| Person direction | Does the face or body face the instructed side? Whether it is a 3/4 view or a profile is not judged | – when the camera is right but the person is wrong |

Both right is ✓. The camera judgment checks only whether the camera moved toward the instructed side, not how far it turned. For example, W-1 eye-level 270° and 315° have nearly the same background, but both count as a correct camera move. With three inputs and mostly a single seed, no statistical test was run, and no failed image was swapped for a successful one from another seed.

<details>
<summary>Tests (166 images in all)</summary>

| Test | Input | Condition | Images |
| :---: | :---: | --- | :---: |
| Card prompt only, on | W-1 | 8 eye-level directions + front low angle, strength 0.9, seed 42 | 9 |
| Card prompt only, off | W-1 | Right 45°, right side, back, low angle, seed 42 | 4 |
| High-angle orbit, on and off | W-1 | 8 directions, strength 0.9 and off, seed 42 | 16 |
| Seed check | W-1 | On: eye-level right side. Off: eye-level right side, high-angle right side, high-angle back-right 45°. Seeds 7 and 123 | 8 |
| Card prompt only, on and off | M-1 | 5 directions, strength 0.9 and off, seed 42 | 10 |
| Card prompt only, on | S-1 | 7 directions, strength 0.9, seed 42 | 7 |
| Card prompt only, higher strength | S-1 | Left and right 45°, low angle, strength 1.0, seeds 7 and 123 | 6 |
| Card prompt only, off | S-1 | Right 45°, right side, high angle, seed 42 | 3 |
| Rotation phrase added, on | S-1 | Left and right 45°, low angle, strength 1.0, seeds 42 and 7 | 6 |
| Rotation phrase added, off | S-1 | Right 45°, seeds 42 and 7 | 2 |
| Room description added, on | S-1 | Left and right 45°, right side, strength 1.0, seeds 42 and 7 | 6 |
| Room description added, off | S-1 | Left and right 45°, seeds 42 and 7 | 4 |
| Back + pose phrase, on | S-1 | Strength 0.9, seeds 42 and 7 | 2 |
| High-angle orbit, on | S-1 | 7 directions 45° apart + pose phrase, strength 0.9, seed 42 | 7 |
| High angle, off | S-1 | Right side and back + pose phrase, seed 42 | 2 |
| Orbit at 30° elevation, on | S-1 | 8 directions + pose phrase, strength 0.9, seed 42 | 8 |
| Low angle, rotation phrase, on | S-1 | Strength 0.3 and 0.4 × seeds 123, 7, 11; strength 0.3 seed 42; strength 0.9 and 1.0 seed 11 | 9 |
| Low angle, rotation phrase, off | S-1 | Seeds 11 and 7 | 2 |
| Low angle, card prompt only | S-1 | Strength 0.9, seed 11 | 1 |
| Face-keeping sentence | S-1 | 3 high-angle directions, without and with the sentence, strength 0.9, seeds 42 and 7 | 12 |
| Reproduction check | S-1 | Right 45°, strength 0.9, seed 42, rerun in a new environment | 1 |
| Guide kinds and wording (extra) | S-1 | Color render and depth map guides, right 45° and 25°, including 3 attempts to restore the face from the source, LoRA off, seed 42 | 10 |
| Depth-guide orbit (extra) | S-1 | 24 directions 15° apart, elevation 35°, LoRA off, seed 42 | 24 |
| Depth guide, back-view phrase added (extra) | S-1 | 7 directions from 120° to 210°, LoRA off, seed 42 | 7 |

</details>

<details>
<summary>Weights and software details</summary>

| Item | Details |
| :---: | --- |
| Weights | [Qwen/Qwen-Image-Edit-2511](https://huggingface.co/Qwen/Qwen-Image-Edit-2511/tree/6f3ccc0b56e431dc6a0c2b2039706d7d26f22cb9) + [fal/Qwen-Image-Edit-2511-Multiple-Angles-LoRA](https://huggingface.co/fal/Qwen-Image-Edit-2511-Multiple-Angles-LoRA/tree/e3066224ab74263f4a5b6179cd1a3b0a15577e44) |
| Run | A diffusers `QwenImageEditPlusPipeline` script. Rerunning W-1 right side seed 42 with this repository's model-compose config (commit `399f4e32`, RTX 4090 overlay) gave a maximum pixel difference of 1 and a mean of 0.02 (2026-12-08) |
| Environment | torch 2.13.0 (cu126), Python 3.12. The environment reinstalled on 2026-12-01 has diffusers 0.43.0, transformers 5.24.1, peft 0.22.0, bitsandbytes 0.50.2. Measurements from 12-02 on differ only in transformers 5.25.0. Versions for earlier measurements were not recorded. Driver 575.57.08 (checked 2026-12-08) |
| Guide 3D (extra) | TripoSplat code `d8db9e0`, weights [`56a96e6`](https://huggingface.co/VAST-AI/TripoSplat/tree/56a96e603204ec410c4da60c13ea4fa09a2169a9) |
| DGX Spark environment | bf16 (no quantization), torch 2.13.0+cu130, Python 3.12.3, diffusers 0.43.0, transformers 5.25.0, peft 0.22.0, driver 580.126.09 (2026-12-08) |
| Reproduction | Rerunning the same condition (S-1 right 45°, strength 0.9, seed 42) in a new environment gave a maximum pixel difference of 1 and a mean of 0.03 on a 0\~255 scale. Rerunning earlier high-angle results in the 12-01 environment also gave a maximum of 1 and a mean of 0.02 |

</details>

<details>
<summary>Timing details</summary>

| Condition | One image (s) | Peak GPU memory | Images |
| :---: | --- | --- | :---: |
| LoRA on, 896×1600 | 165.1\~171.0 | 22.9 GB | 70 |
| LoRA off, 896×1600 | 140.0\~140.6 | 22.6 GB | 18 |
| LoRA on, 1184×1184 | 164.8\~165.4 | 22.8 GB | 19 |
| LoRA off, 1184×1184 | 139.5\~139.7 | 22.5 GB | 18 |
| LoRA off, source + guide, 896×1600 | 220.3\~223.3 | 22.6 GB | 40 |
| DGX Spark bf16, LoRA on, 1184×1184 | 414.1\~417.2 | 59.6 GB | 3 |
| DGX Spark bf16, LoRA off, 1184×1184 | 331.8 | 59.6 GB | 1 |

- The official weights were quantized to nf4 at load time. Transformer blocks 0 and 59, `norm_out`, and `proj_out` stayed in bf16, and the text encoder was also converted to nf4. Converting everything to nf4 puts grain over the whole image.
- Times are per image after the model is loaded. Loading took 41\~1,481 s per run on the RTX 4090 and 484\~1,368 s on the DGX Spark. The DGX Spark read the weights from network storage (NAS).
- Peak GPU memory is the maximum allocated by torch. By `nvidia-smi`, total GPU use peaked at 24,077 MiB (of 24,564 MiB).
- One run with source and guide together stopped on GPU out-of-memory while decoding the 10th image of one process. The restarted run finished all 11 images. The 40 images in the source + guide row are the 41 extra images minus one 1024×1024 face-only fix, and besides depth maps they include color renders and the source used as the guide.

</details>

## Results

| Claim | How we checked | Verdict |
| :---: | --- | --- |
| On a photo with visible background, turning sideways at eye level moves the camera. | W-1 LoRA on, 7 directions | True. Camera 6/7, person direction too 5/7 (seed 42). Back turns only the person |
| With the LoRA off, the camera does not turn. | W-1 LoRA off, 3 directions | True. 0/3 turned |
| Raising the camera needs the LoRA. | W-1 high angle, 8 directions, on and off | False. Off also goes up 8/8 |
| Raising the camera and changing direction together needs the LoRA. | W-1 high angle, 7 directions, on and off | True. On 7/7, off 0/7 |
| Changing the seed gives the same result. | W-1 right side, 3 seeds | False. With it on, the camera clearly turned in 1 of 3 |
| Other photos behave the same. | S-1 and M-1, on and off | Partly. S-1 also needs the LoRA for side views, but with it off S-1 mostly does not reach a high angle either. M-1 turns its body and reaches a high angle even with it off |
| Low angle works. | Three inputs, on and off | False |

### Does turning sideways need the LoRA?

Yes. On W-1, turning the LoRA on moved the camera in 6 of 7 directions; with it off, the background stayed put in all 3 directions tried.

![W-1 turned in 45° steps at eye level: 3 directions with the LoRA off and 8 with it on, each cell marked with its judgment](docs/images/en/street-eye-orbit.jpg)

Figure 3 (RTX 4090, seed 42, LoRA strength 0.9): empty cells in the top row are directions not run. ✓ marks a cell where both the camera and the person's direction are right, – where only the camera is right, and ✗ where the background stayed put.

- Back (180°) kept looking straight at the wall even with the LoRA on, and only the person turned around. If the camera had gone behind her, we would see the other side of the street instead of the wall.
- At 315° the background turned, but the face looks the opposite way from the instruction.
- 45° and 90° differ in background angle, but the person is in full profile in both. At 45° the person turns too far.
- Rerunning the right side view with seeds 7 and 123: with the LoRA on, seed 7 turned only partly and seed 123 did not turn. With it off, both seeds stayed the same.

<details>
<summary>Judgment by direction</summary>

- 45°: the wall is seen at an angle, and the line between sidewalk and road becomes diagonal. The person faces screen left.
- 90°: the same wall recedes to screen right, and a street and buildings not in the source appear on the left.
- 135°: the wall recedes far to screen right and the street is visible to its end. The person shows her back and looks into the scene toward screen left.
- 180°: the alley moves to screen left and the stool and plant pot to the right; only left and right are flipped.
- 225°: the wall and pole remain only at the left edge; the rest is a newly drawn street with buildings on both sides.
- 270° and 315°: the wall moves to screen left, and the right side is a gray concrete wall not in the source. At 270° the person looks to screen right but stays at 3/4.
- LoRA off: at 45° the person turned slightly to screen left, at 90° to the right, the opposite side, and at 180° only the person turned around. In all three, the wall, pole, stool, and alley are where they were in the source.
- Judgment rule: the camera moving toward the right of the source frame (the alley side) counts as right. The wall should then recede to screen right and the person should face screen left.

</details>

### Does raising the camera need the LoRA?

Not for height alone, but yes to change direction too. Running 8 high-angle directions with the LoRA on and off, all 16 images looked down, but the background turned in the instructed direction only with it on.

![W-1 orbited at high angle in 45° steps: 8 directions with the LoRA off and 8 with it on, each cell marked with its judgment](docs/images/en/street-high-orbit.jpg)

Figure 4 (RTX 4090, seed 42, LoRA strength 0.9): in the LoRA-off top row, the wall, pole, stool, and alley keep their source layout, and the direction instruction showed up as the person turning her body.

- With it off, the curb and the wall's stripe tilt slightly except at 0°. They tilt the same way even for opposite instructions such as 45° and 270°, so we did not count them as turning as instructed.
- At 180° with it on, the source wall is on the camera side and out of frame; the wall and sidewalk across the street, not in the source, are newly drawn.
- At 315° with it on, the face looks toward the instructed side but the body is nearly frontal.
- Of the 4 LoRA-off images rerun with seeds 7 and 123, one (right side, seed 7) also turned sideways, but in the opposite direction from the instruction.

### Do other photos behave the same?

It depends on the input. The squatting S-1 needed the LoRA for side views like W-1 and, unlike W-1, also needed it for high angle. M-1 on a plain background turned his body and reached a high angle even with the LoRA off. S-1 (curtains) and M-1 (plain) have little background to show a camera move, so left and right were judged only by the visible body direction.

![S-1 source and card-prompt-only results: right 45°, right side, and high angle with the LoRA off and on](docs/images/en/card-on-off-s1.jpg)

Figure 5 (RTX 4090, seed 42, LoRA strength 0.9): in the LoRA-off top row all three stay as the source; in the LoRA-on bottom row the side view and high angle work. Right 45° stays as the source even with it on.

| Input | Left/right (off / on) | High angle (off / on) |
| :---: | --- | --- |
| W-1 | Camera stays / 6/7 | Height only / with direction 7/7 |
| S-1 | Source unchanged / side view only | 0° and 90° unchanged, only 180° works / works |
| M-1 | Body turns / body turns | Works / works |

- On S-1, front and left/right 45° stayed as the source even with the LoRA on, and still did with strength raised to 1.0 and other seeds (6 images).
- The Qwen-Image-Edit-2511 card says the base model alone can generate new viewpoints. The LoRA-off M-1 results agree with that.

<details>
<summary>M-1 on/off figure</summary>

![M-1 source and card-prompt-only results: right 45°, right side, back, low angle, and high angle with the LoRA off and on](docs/images/en/card-on-off-m1.jpg)

RTX 4090, seed 42, LoRA strength 0.9. The LoRA-off top row also reaches right 45°, side, back, and high angle. Both on and off turned the 45° instruction close to a profile, and the LoRA-off back view uncrossed his arms.

</details>

<details>
<summary>More on S-1: high-angle orbit, room description</summary>

![S-1 orbited at high angle in 45° steps: 3 directions with the LoRA off, 8 with it on, and 8 with it on at 30° elevation](docs/images/en/high-orbit.jpg)

RTX 4090, seed 42, LoRA strength 0.9. The middle row is LoRA-on high angle (60°). The pose-keeping phrase was added to every cell of the top two rows except 0°, and to the whole 30° row.

- The high-angle orbit worked in 5 of 8 directions. At 225° she changed to sitting on the floor, at 270° the direction was ambiguous, and at 315° the camera did not rise enough.
- At 0° and 315° her gaze followed the camera.
- At 30° elevation (`elevated shot`), 0°, 45°, and 315° were nearly the same as the source.
- Without the pose phrase, the squatting figure stood up in the back view. With it, the pose held 2/2.

![S-1 with the rotation phrase added, and with the room description added too, LoRA off and on](docs/images/en/phrase-on-off.jpg)

RTX 4090; LoRA on is strength 1.0. The upper group adds only the rotation phrase to the card prompt; the lower group adds the room description too.

- With only the rotation phrase (`将镜头向右旋转45度 …`), mostly only the person turned.
- Adding "the curtain wall is seen at an angle, the side wall and corner come into view, and the light stripes on the floor change direction" changed the background in all 6 LoRA-on and 4 LoRA-off images. It works without the LoRA.
- On the other hand, the 45° instruction turned close to a profile, and the newly visible side wall and ceiling were invented by the model.

</details>

### Does low angle work?

Not with the card prompt alone: all three inputs came out nearly the same as the source. With the rotation phrase (`将镜头向下移动，仰视角度 …`) added, 5 of 11 LoRA-on images of S-1 worked. Four of them are seed 11, and seed 11 worked with the LoRA off too, so these 5 come from the rotation phrase and the seed more than from the LoRA.

<details>
<summary>Low-angle figure and success count</summary>

![S-1 low angle: the rotation phrase added, with LoRA strength and seed varied](docs/images/en/low-angle.jpg)

RTX 4090. Columns are seeds and rows are LoRA strength; empty cells were not run. A visible ceiling line counted as the camera going down. Every successful image also shows the person smaller, so some of the effect may be the camera pulling back.

| LoRA strength | seed 11 | seed 7 | seed 42 | seed 123 |
| :---: | :---: | :---: | :---: | :---: |
| Off | ✓ | ✗ | — | — |
| 0.3 | ✓ | ✗ | ✗ | ✗ |
| 0.4 | ✓ | ✗ | — | ✗ |
| 0.9 | ✓ | — | — | — |
| 1.0 | ✓ | ✓ | ✗ | — |

— marks cells not run. The figure leaves out the strength 0.9 row.

- Seed 11 worked even with the LoRA off. With the same seed 11 at strength 0.9, removing the rotation phrase left the source unchanged.
- Some images that came out the same as the source got a block pattern, LoRA-off images included.
- For S-1 low angle with the card prompt only, just 4 LoRA-on images were run (strength 0.9 and 1.0, four seeds), and none with it off.

</details>

## Recommendations

- To turn a photo with visible background sideways, or to look down while changing direction, turn the LoRA on at strength 0.9. Side views turn less on some seeds, so run a few seeds and pick. A 45° instruction tends to turn the person close to a profile, so check the result.
- If the background does not need to change and only the person's body direction or the height does, try the card prompt without the LoRA (`ANGLE_LORA_WEIGHT=0`). W-1 and M-1 went up with it off but S-1 stayed as the source, so test one or two images first. Each image takes about 26 s less.
- Do not rely on this combination for back (180°) or low angle. If you need a low angle, add the rotation phrase and run several seeds.
- If the pose changes in a back view, for example a squatting person standing up, add the pose-keeping phrase (see the added phrases under Writing the instruction).
- If only the person's direction needs to change in finer steps such as 15°, with the camera staying put, see [Extra: turning in 15° steps without the LoRA](#extra-turning-in-15-steps-without-the-lora).

## Limitations and what we did not measure

### Limitations of the model

- Back (180°) does not move the camera even with the LoRA on; only the person turns around.
- At 45° the person turns too far, all the way to a profile. The background angle does differ between 45° and 90°.
- Low angle does not work with the card prompt alone, and even with the rotation phrase it depends on the seed.
- Areas not in the source are drawn anew: it invents the other side of the street, side walls, and ceilings, and the pose changes in back views.
- It is slow: 140\~171 s per image on the RTX 4090, using nearly all 24 GB.

### What we did not measure

- The main input W-1 was orbited with seed 42 only; seeds 7 and 123 were checked on 8 images. There are three inputs, each with one person, and they are generated images, so we did not check whether real photos behave the same.
- The DGX Spark (bf16) ran only W-1 eye-level right side (on with three seeds, off with seed 42). Off, as on the RTX 4090, only the person turned. On, the seed that turned depended on precision: on the RTX 4090 (nf4) only seed 42 clearly turned, on the DGX Spark (bf16) only seed 123, and seed 7 turned partly on both. The clear-turn rate is the same, so there is no evidence that nf4 lowered it, but the per-image results in the main figures (nf4, seed 42) may differ in bf16. Other directions were not checked in bf16.
- Whether the block pattern in the low-angle tests comes from nf4 quantization was not checked by rerunning in bf16.
- Through the model-compose server we ran only the reproduction check (W-1 right side, seed 42) and the request in the GIF. All other measurements used the diffusers script.
- We did not use the model card's default resolution, the Lightning LoRA (8 steps), `close-up`, or `wide shot`.
- The face-keeping sentence was measured with face similarity (ArcFace) on 12 S-1 high-angle images, but only 4 pairs had matching angles, which fell short of the criterion set in advance.

### Model card claims we did not verify

[Multiple-Angles LoRA card](https://huggingface.co/fal/Qwen-Image-Edit-2511-Multiple-Angles-LoRA/blob/e3066224ab74263f4a5b6179cd1a3b0a15577e44/README.md):

- Trained on more than 3,000 Gaussian-splatting render pairs.
- Properly supports low angle (−30°) and is strong at low camera positions. (In this report, low angle with the card prompt alone came out nearly the same as the source on all three inputs.)
- LoRA strength 0.8\~1.0 is right, starting at 0.9. (This report mostly used 0.9 and 1.0 and did not measure the difference between them.)
- The first multi-angle camera control LoRA for Qwen-Image-Edit-2511.

## Extra: turning in 15° steps without the LoRA

The LoRA has only 8 directions, 45° apart. With the LoRA off and a depth map of the person given together with the source, the person can be turned in 24 directions, 15° apart. This is **the person turning in place, not the camera moving**. In all 24 images the curtain stays behind her, so by the camera judgment above, all of them fail. The extra runs all used the diffusers script; this repository's server config takes only one source image.

![S-1 turned in 15° steps with a depth guide: the depth guide and the result for each direction](docs/images/en/depth-orbit.jpg)

Figure 6 (RTX 4090, seed 42, LoRA off): a 3D model of the person made from one photo with [TripoSplat](https://github.com/VAST-AI-Research/TripoSplat) was turned 15° at a time at 35° camera elevation and rendered as depth maps (guide rows), and each depth map was given together with the source (result rows). 120°\~210° were remade with the back-view phrase added.

- The person's direction followed the guide in 17 of 24 directions. For the remaining 7 back directions, adding "seen from behind, and the face is not visible" turned all of them into the back of her head.
- The face is consistent across images but differs from the source, and the 3D model invented the shape of the arm on the side that was not visible.
- Each image takes about 222 s, about 80 s more than running with the LoRA off and no guide (140 s).

<details>
<summary>Before and after the back-view phrase, and guide kinds</summary>

![S-1 back 7 directions: before adding the phrase](docs/images/en/depth-back-before.jpg)

Before adding the phrase: it drew a frontal face on a back silhouette, or turned her head to look at the camera. In the depth map, the head is nearly the same shape front and back.

![S-1 back 7 directions: with the phrase added](docs/images/en/depth-back-fix.jpg)

After adding the phrase: all 7 show the back of her head. For the 4 images closest to directly behind, 150°\~195°, the face and eyes were also put in `negative_prompt`.

![S-1 with a color render guide, a depth map guide, and a depth map guide with the room description](docs/images/en/guide-kinds.jpg)

Guide kinds compared (eye level, right 45°; "Depth + room" is the depth map with the room description): a colored 3D render as the guide turns the result into a 3D doll in a gray studio. A depth map gives a photo, but the carpet becomes a wood floor and furniture appears that was not there. Adding the room description to the depth map keeps the carpet and light stripes. For the color-render guide approach, the [AnyAngle combination](https://github.com/MindrLabs/image-editing-qwen-image-anyangle) fits; its base weights are under a non-commercial license.

</details>

## License

| Item | License | Commercial use |
| :---: | --- | :---: |
| This service | [`LICENSE`](LICENSE) | ✓ |
| Qwen/Qwen-Image-Edit-2511 weights | [Apache-2.0](https://huggingface.co/Qwen/Qwen-Image-Edit-2511/blob/6f3ccc0b56e431dc6a0c2b2039706d7d26f22cb9/README.md) | ✓ |
| fal/Qwen-Image-Edit-2511-Multiple-Angles-LoRA | [Apache-2.0](https://huggingface.co/fal/Qwen-Image-Edit-2511-Multiple-Angles-LoRA/blob/e3066224ab74263f4a5b6179cd1a3b0a15577e44/README.md) | ✓ |
| Qwen/Qwen-Image-2512 (input generation) | [Apache-2.0](https://huggingface.co/Qwen/Qwen-Image-2512/blob/25468b98e3276ca6700de15c6628e51b7de54a26/README.md) | ✓ |
| lightx2v/Qwen-Image-2512-Lightning (input generation) | [Apache-2.0](https://huggingface.co/lightx2v/Qwen-Image-2512-Lightning/blob/4609161e308ce82018a42c2a0c9b107e865bb751/README.md) | ✓ |
| lightx2v/Qwen-Image-Edit-2511-Lightning (input generation) | [Apache-2.0](https://huggingface.co/lightx2v/Qwen-Image-Edit-2511-Lightning/blob/107d238d68b8387e32843d0b4a2e24ceb0d3ad86/README.md) | ✓ |
| VAST-AI/TripoSplat (extra guide) | [MIT](https://huggingface.co/VAST-AI/TripoSplat/blob/56a96e603204ec410c4da60c13ea4fa09a2169a9/README.md) | ✓ |

Both the base and the LoRA are Apache-2.0, so this combination can be used commercially. On the RTX 4090 we quantized the official weights ourselves at load time. The pre-quantized `ovedrive/Qwen-Image-Edit-2511-4bit` is CC BY-NC-SA (non-commercial), so we did not use it. The input images were made with Qwen-Image-2512, Qwen-Image-Edit-2511, and their Lightning LoRAs.
