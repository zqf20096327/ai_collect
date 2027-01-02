<h1 align="center">
  <a href="https://matduet-agent.github.io/"><img src="assets/matduet.svg" width="100%" alt="MatDuet: Agentic Procedural Material Extraction from Generative Video Models. An input video guides an outer loop for shader graph design and an inner loop for parameter fitting."></a>
</h1>

<p align="center">
  <strong>ICLR 2027</strong><br>
  <a href="https://www.chong-zeng.com/">Chong Zeng</a><sup>1</sup> ·
  <a href="https://cseweb.ucsd.edu/~xuy008/">Xuanda Yang</a><sup>2</sup> ·
  <a href="https://lvminzhang.com/">Lvmin Zhang</a><sup>1</sup> ·
  <a href="https://www.miloshasan.net/">Miloš Hašan</a><sup>3</sup> ·
  <a href="https://graphics.stanford.edu/~maneesh/">Maneesh Agrawala</a><sup>1</sup><br>
  <sup>1</sup> Stanford University &nbsp; <sup>2</sup> University of California, San Diego &nbsp; <sup>3</sup> NVIDIA
</p>

<p align="center">
  <a href="https://matduet-agent.github.io/"><strong>Project page</strong></a> ·
  <a href="https://arxiv.org/abs/2612.49288">arXiv</a> ·
  <a href="https://matduet-agent.github.io/#scene">Interactive scene</a> ·
  <a href="https://matduet-agent.github.io/#gallery">Material gallery</a> ·
  <a href="https://matduet-agent.github.io/#video-comparisons">Video comparisons</a> ·
  <a href="https://github.com/iamNCJ/diff-bpy">diff-bpy</a> ·
  <a href="#citation">BibTeX</a>
</p>

**MatDuet turns an image or a text description into an editable procedural Blender material.** The output is a Python program that builds a shader node graph. You can change the scale of a weave, adjust the polish of metal, or render the same material at a new resolution.

[Run one material](#run-one-material-locally) · [Prepare inputs](#specify-the-input) · [Inspect the shader](#outputs) · [Run a batch](#batch-runs-with-harbor) · [Paper results](#results)

## 🔬 How MatDuet works

A highlight in a photograph could be a pale patch in the material or a reflection of a light source. Watching what moves when the light changes helps distinguish the two. The paper uses a video model as a *virtual gonioreflectometer* to generate plausible observations of the same surface under controlled changes in lighting and viewpoint.

1. **Generate observations.** VideoNeuMat turns an image or text prompt into an 81-frame clip. MatDuet samples six frontal relightings to fit appearance and six oblique views to inspect depth, occlusion, and relief.
2. **Write a shader.** A coding agent chooses procedural patterns, combines them into a Blender node graph, and exposes parameters such as color, roughness, and displacement strength.
3. **Fit the parameters.** [diff-bpy](https://github.com/iamNCJ/diff-bpy) traces the Blender graph into PyTorch. MatDuet uses gradients to fit the exposed values while keeping the graph fixed, then writes the values back into the shader source. It renders both versions in Blender Cycles and keeps the refinement only if it passes validation and improves mean LPIPS across the six lights.
4. **Revise the graph.** The writer receives the retained shader, renders, scores, and visual critique. If the weave still has the wrong pattern after fitting, for example, the writer can change how the strands interlock in the next round.

This repository starts at the **observation video**. If you have a photo or prompt, generate the clip with VideoNeuMat first. If you already have a compatible clip, you can run MatDuet directly.

<a id="run-one-material-locally"></a>

## 🚀 Run one material locally

The local runner uses your signed-in Codex or Claude Code CLI for both the writer and the single-turn visual critic. It runs Blender, diff-bpy, and scoring in your Python environment. For containerized experiments, see [Batch runs with Harbor](#batch-runs-with-harbor).

> [!WARNING]
> MatDuet executes Python shaders written by the agent. The local verifier runs with your user permissions and inherits your environment. The shader contract checks graph structure and is not a security sandbox. Use trusted inputs and an isolated environment without unrelated credentials or access to sensitive files. Review exported Python before running it elsewhere.
>
> The agent CLI may send material descriptions, images, video frames and renders to your model provider. Only use material you can share with that provider. Keep task folders, logs and API keys private.

### 🛠️ Install the dependencies

Use Linux with Python 3.13, FFmpeg, and the Blender runtime libraries. On Ubuntu, install `libsm6 libxext6 libxrender1 libxi6 libxkbcommon0 libgl1 libegl1 libgomp1`. Install and sign in to your chosen agent CLI. The first run downloads VGG19 and AlexNet weights.

The local and Harbor instructions install [diff-bpy at revision `c1cc663`](https://github.com/iamNCJ/diff-bpy/tree/c1cc663e788b2fe650fbb986b19ca12bc6396215) directly from GitHub. If you already have a source checkout or wheel, replace the `git+https://...` argument with its local path, such as `/path/to/diff-bpy`.

The following commands use the CUDA 13 build of PyTorch.

```bash
git clone https://github.com/iamNCJ/MatDuet.git
cd MatDuet
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install --index-url https://download.pytorch.org/whl/cu130 torch==2.12.1 torchvision==0.27.1
python -m pip install -r requirements-local.txt \
    "git+https://github.com/iamNCJ/diff-bpy.git@c1cc663e788b2fe650fbb986b19ca12bc6396215"
python -c "import bpy; from diff_bpy.trace import trace_code; from diff_bpy.engine import execute"
```

For CPU execution, use `https://download.pytorch.org/whl/cpu` as the PyTorch wheel index and run `export MA_DEVICE=CPU` before starting MatDuet. Refinement will take longer.

### ▶️ Start a run

With a compatible clip, run the following command from the MatDuet checkout. Use a **new output directory** for each run.

```bash
python run_material.py material.mp4 -o work/material
```

Codex is the default. To use Claude Code, add `--agent claude`. Choose a vision-capable model available to your account with `--model`, or let the CLI choose its default. The local runner applies `--model` and `--effort` to both roles. Add `--rounds 1` for a single writer and verifier pass.

For an image-conditioned run, supply the original photo, description, and observation video together. This example selects Astra at xhigh effort.

```bash
python run_material.py brushed-metal.mp4 -o work/brushed-metal \
    --image brushed-metal.png --prompt "Brushed aluminum with fine horizontal scratches" \
    --agent codex --model gpt-6.2-astra --effort xhigh
```

<a id="specify-the-input"></a>

## 🎥 Specify the input

The clip must be square and contain **81 frames** following the VideoNeuMat trajectory. MatDuet checks the shape and frame count and assumes the motion below. Frame indices start at zero. Each sampled frame is resized to 512 × 512.

| Frames | Capture | Sampled frames | Purpose |
| --- | --- | --- | --- |
| 0–39 | Frontal camera, orbiting light | 0, 7, 13, 20, 26, 33 | Fit appearance and select the best shader |
| 40–80 | Orbiting camera, fixed overhead light | 40, 47, 53, 60, 67, 73 | Check geometry and view-dependent appearance |

For **video plus text**, pass the clip and `--prompt`. For **video alone**, pass just the clip and output directory. For **image-conditioned input**, also pass `--image` with the description. The local writer can inspect the full clip, sampled frames, description, and original image. The critic sees the reference/render pairs together with the description and photo when supplied.

**The original image takes priority** if generated frames disagree with it. For example, if the video turns horizontal grain vertical, the writer and critic follow the horizontal grain in the photo. The numerical score still uses the six frontal video frames.

### 🖼️ Generate a clip from a photo

Run this in the VideoNeuMat checkout with its generation environment active. Set `DIFFSYNTH_MODEL_BASE_PATH` to your Wan model directory and `I2V_CKPT` to the fine-tuned image-to-video checkpoint. [VideoNeuMat setup and weights](https://github.com/bowenxueai/videoneumatcode/tree/b31e088c7d139be86bca1228588b93ecfe33bbb2/release)

```bash
IMAGE="/absolute/path/to/brushed-metal.png"
PROMPT="Brushed aluminum with fine horizontal scratches"
CLIP="$PWD/brushed-metal.mp4"
PYTHONPATH=. python release/gen_i2v.py --ckpt "$I2V_CKPT" \
    --image "$IMAGE" --prompt "$PROMPT" --out "$CLIP"
```

Back in the MatDuet checkout, activate the MatDuet environment and reuse the same inputs.

```bash
python run_material.py "$CLIP" --image "$IMAGE" --prompt "$PROMPT" -o work/metal-from-photo
```

### ✍️ Generate a clip from text

In the VideoNeuMat environment, set `T2V_CKPT` to the full text-to-video checkpoint. The generator reads one description per row from the `prompt` column of a CSV. The first row produces `0000.mp4`, the second produces `0001.mp4`, and so on. Use a fresh output directory when changing prompts because the generator skips existing clips.

```bash
PROMPT="Brushed aluminum with fine horizontal scratches"
python -c 'import csv, sys; csv.writer(sys.stdout).writerows([["prompt"], [sys.argv[1]]])' "$PROMPT" > prompts.csv
PYTHONPATH=. python release/gen_material_video.py --mode full --ckpt "$T2V_CKPT" \
    --prompts_csv prompts.csv --out_dir clips
CLIP="$PWD/clips/0000.mp4"
```

Back in the MatDuet environment, pass the clip and the same description.

```bash
python run_material.py "$CLIP" --prompt "$PROMPT" -o work/metal-from-text
```

<a id="outputs"></a>

## 🎛️ Inspect and edit the shader

Open **`best_shader.py`** in your output directory. It defines `shader_material(material)`, which builds the Blender graph. Edit the labeled `PARAM` nodes in Blender or the values in the nested `main_params()` function to adjust the material. Save edits in a separate copy if the run is still active.

Each round fits only the controls in `main_params()`. The objective combines multi-scale VGG19 Gram features with a 16 × 16 color target under six known lights. If diff-bpy cannot optimize a shader, the verifier records the reason in `refine_report.json` and scores the writer’s shader.

The local runner updates the best shader after each eligible round and stops after six rounds or when mean six-light LPIPS reaches **0.05 or lower**. The oblique-view score helps diagnose geometry. A shader above the threshold can still be the best valid result.

| Path relative to the output directory | What to inspect |
| --- | --- |
| `refset/` | The sampled reference images and capture settings |
| `output/verdict.md` | Latest feedback and the score history available to the writer |
| `steps/round_*/writer.log` | The writer's CLI output |
| `steps/round_*/verifier/graded_shader.py` | The exact source evaluated in that round |
| `steps/round_*/verifier/refine_report.json` | Scores before and after fitting, which shader was retained, and why |
| `steps/round_*/verifier/score_details.json` | Contract checks, per-light scores, and oblique-view scores |
| `steps/round_*/verifier/visual_critique.md` | Visual feedback when the critic ran successfully |

To preview the exported shader under the same six lights and six viewpoints, run the renderer from the checkout.

```bash
python runtime/tools/render_videoneu.py \
    work/material/best_shader.py -o work/material/preview \
    --lights 6 --views 6 --res 512 --samples 64 --seed 7 --device "${MA_DEVICE:-GPU}"
```

Compare `preview/light_0.png` through `preview/light_5.png` and `preview/view_0.png` through `preview/view_5.png` with the corresponding images in `refset/`.

<a id="batch-runs-with-harbor"></a>

## 🐳 Batch runs with Harbor

Harbor runs each trial in a Docker container. Use Python 3.13, Docker, the NVIDIA container runtime, and a CUDA 13 compatible GPU driver. From the MatDuet checkout, create a separate environment for Harbor. Install diff-bpy into `.deps/diff-bpy` on the host so Docker can copy it into the image without GitHub credentials.

```bash
python3.13 -m venv work/harbor-env
source work/harbor-env/bin/activate
python -m pip install -r requirements.txt
python -m pip install --no-deps --upgrade --target .deps/diff-bpy \
    "git+https://github.com/iamNCJ/diff-bpy.git@c1cc663e788b2fe650fbb986b19ca12bc6396215"
docker build -t matduet:local .
```

### 📦 Prepare a task

Set `CLIP`, `IMAGE`, and `PROMPT` to your inputs. Each task needs a new directory whose name starts with a lowercase letter or digit and contains only lowercase letters, digits, hyphens, and underscores.

```bash
TASK="work/batch/brushed-metal"
python prepare_task.py "$CLIP" "$TASK" --image "$IMAGE" --prompt "$PROMPT" --critic claude
```

For video plus text, omit `--image "$IMAGE"`. For video alone, omit both `--image "$IMAGE"` and `--prompt "$PROMPT"`. In this case Harbor stages the twelve sampled frames and leaves the full clip on the host.

Inspect `$TASK/environment/refset/` to check the sampled frames. When upgrading an existing checkout, rebuild `matduet:local` and prepare fresh tasks to pick up CLI and verifier changes.

<a id="choose-the-visual-critic"></a>

### 🔎 Choose the visual critic

Select the critic at task preparation time. Add `--critic-model MODEL_ID` to pin a vision-capable model. The default is the selected CLI's default model. Export the corresponding credential on the host before launching Harbor.

| Critic | Host environment variable |
| --- | --- |
| `--critic claude` (default) | `ANTHROPIC_API_KEY` |
| `--critic codex` | `CODEX_API_KEY` |

The verifier shares the task environment with the writer and has access to the critic credential. Use a dedicated, limited-scope key.

Each valid round that needs revision sends all available reference/render pairs in one fresh CLI session. If the critic fails, the verdict records the error and the numerical score still stands. To replay a critique locally, set `JOB` and `TRIAL` to the directory names under `jobs/` and use the matching task.

```bash
python runtime/tools/visual_critic.py "$TASK/environment/refset" \
    "jobs/$JOB/$TRIAL/steps/round_001/verifier" --agent codex --model gpt-6.2-astra
```

<a id="launch-the-writer"></a>

### 🖊️ Launch the writer

Harbor selects the writer independently of the critic. For Claude Code, export `ANTHROPIC_API_KEY` and set `WRITER_MODEL` to a model ID available on your account.

```bash
harbor run -p "$TASK" --agent claude-code -m "${WRITER_MODEL:?set WRITER_MODEL}" \
    --agent-kwarg reasoning_effort=xhigh --extra-docker-compose "$PWD/gpu.yaml" -n 1
```

For Codex in both roles, export `OPENAI_API_KEY` for the writer. This example uses the same key for the critic and prepares a new image-conditioned task.

```bash
ASTRA_MODEL="gpt-6.2-astra"
export CODEX_API_KEY="${OPENAI_API_KEY:?export OPENAI_API_KEY first}"
TASK="work/batch/brushed-metal-astra"
python prepare_task.py "$CLIP" "$TASK" --image "$IMAGE" --prompt "$PROMPT" \
    --critic codex --critic-model "$ASTRA_MODEL"
harbor run -p "$TASK" --agent codex -m "$ASTRA_MODEL" \
    --extra-docker-compose "$PWD/gpu.yaml" -n 1
```

To run two trials concurrently, pass the parent directory containing your prepared tasks. Export credentials for every critic used in the batch.

```bash
harbor run -p work/batch --agent codex -m "$ASTRA_MODEL" \
    --extra-docker-compose "$PWD/gpu.yaml" -n 2
```

After the job finishes, pass the trial directory containing `steps/` to the exporter. It selects the valid shader with the lowest mean six-light LPIPS.

```bash
python export_best.py "jobs/$JOB/$TRIAL" work/best_shader.py
```

<a id="results"></a>

## 📊 Paper results

Across four datasets, MatDuet reduced LPIPS by **9.3–26.1%** relative to the strongest baseline on each dataset. Lower LPIPS is better. For MatSynth, Blender, and Substance, the paper evaluates against source-material renders under six lights and six viewpoints. For real images, it evaluates against the input photograph. [Compare the methods in motion](https://matduet-agent.github.io/#baseline-comparisons)

| Dataset | Materials | Strongest baseline | Baseline LPIPS ↓ | MatDuet LPIPS ↓ |
| --- | ---: | --- | ---: | ---: |
| MatSynth | 89 | VIGA and BlenderAlchemy (tied to four decimals) | 0.4323 | **0.3195** |
| Blender | 44 | VLMaterial | 0.3900 | **0.3399** |
| Substance | 64 | BlenderAlchemy | 0.4086 | **0.3234** |
| Real images | 64 | BlenderAlchemy | 0.4533 | **0.4110** |

**Reproduction notes.** The paper used Claude Code with Opus 5 at `xhigh` effort under Harbor. Gemini 3.1 Pro reviewed each image pair separately and merged the critiques. This release uses a single Claude Code or Codex call per critique to simplify setup. The scores printed during a run measure agreement with the sampled video frames. The table above uses the paper's evaluation references.

## 📄 Source and license

The local runner and Harbor share the same writer instructions, verifier, and shader selection logic.

MatDuet is licensed under [AGPL-3.0](LICENSE). See the [diff-bpy license](https://github.com/iamNCJ/diff-bpy/blob/main/LICENSE) for the differentiable renderer. Obtain VideoNeuMat and model weights from their respective publishers. For a short guide to the code and the diff-bpy integration, see [HANDOFF.md](HANDOFF.md).

<a id="citation"></a>

## 📚 Citation

If you use MatDuet in your research, please cite the [MatDuet paper](https://arxiv.org/abs/2612.49288) (ICLR 2027).

```bibtex
@inproceedings{zeng2027matduet,
  title     = {{MatDuet}: Agentic Procedural Material Extraction from Generative Video Models},
  author    = {Zeng, Chong and Yang, Xuanda and Zhang, Lvmin and Ha{\v{s}}an, Milo{\v{s}} and Agrawala, Maneesh},
  booktitle = {International Conference on Learning Representations},
  year      = {2027},
  eprint    = {2612.49288},
  archivePrefix = {arXiv},
  url       = {https://arxiv.org/abs/2612.49288}
}
```
