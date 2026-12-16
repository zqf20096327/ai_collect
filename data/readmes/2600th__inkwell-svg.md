# Inkwell

**Drop in an image and watch it redraw itself as clean, editable SVG on your own GPU.**

A local studio for the open model [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG). Nothing leaves your machine.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Python 3.12](https://img.shields.io/badge/python-3.12-blue.svg)
![Windows | Linux | Docker](https://img.shields.io/badge/runs%20on-Windows%20%7C%20Linux%20%7C%20Docker-lightgrey.svg)

![Inkwell tracing a flat illustration live: half the balloon is inked, the pen marker shows the newest point, and the readouts show 1,070 tokens at 310 tok/s](docs/images/hero.webp)

## What you get

- **Live ink:** the SVG draws itself stroke by stroke while the model streams.
- **Fast:** about 330 tok/s on an RTX 4080 SUPER, so a logo takes about 3 s.
- **Exact output:** the fast decoder's logits are bit-identical to HF `generate`.
- **Four modes:** Exact, Plan / CAD, Illustration and Photo, each tuned to the model card.
- **Mode suggestion:** Inkwell analyses the image and suggests the mode that fits.
- **Tiled plans:** floor plans are traced in tiles, and each tile is checked and re-traced if needed.
- **Self-healing:** a trace that loops or runs out of tokens is re-traced once, a step warmer.
- **Compare, export, batch:** before/after Lift view, SVG, optimized SVG, PNG, history and a queue.
- **Runs anywhere:** Windows, Linux, WSL2, Docker, or the CPU when there's no GPU.

## Quick start

1. **Check your machine:** an NVIDIA RTX 30-series or newer with about 10 GB of free VRAM (no GPU works too, slowly) and about 15 GB of free disk.
2. **Get the code:** `git clone` this repo, or use **Code → Download ZIP** and unzip it.
3. **Start it:**

   | Platform | Do this |
   |---|---|
   | Windows | double-click **`start-inkwell.cmd`** |
   | Linux / WSL2 | `./start-inkwell.sh` |
   | Docker (GPU server) | `docker compose up --build -d` |

   The first start sets everything up, which takes a few minutes. On Windows it offers to install
   [uv](https://docs.astral.sh/uv/) and Node.js for you (with winget). On Linux, install uv and Node.js 20+ first.
4. **Drop an image** on the table in the page that opens (<http://127.0.0.1:7860>).

> **First run:** the model (about 6.7 GB) downloads once, with a progress bar in the page.
> A dropped connection is retried on its own and the download resumes where it stopped. If it still fails,
> press **Retry** in the status chip. Later starts load in about 30 s.

## Pick a mode

| Mode | Best for | Speed (RTX 4080 SUPER) | Try it |
|---|---|---|---|
| **Exact** (t 0) | logos, icons, diagrams, charts, text | logo end to end: about 3 s | <img src="web/public/examples/mountain-badge.png" width="96" alt="Mountain badge logo"> |
| **Plan / CAD** (t 0, tiles) | floor plans, technical drawings | sample plan: 22 s; dense real plan, 2×2 tiles: about 84 s | <img src="web/public/examples/floor-plan.png" width="96" alt="Generated floor plan"> |
| **Illustration** (t 0.3) | flat art, characters, posters | sample illustration: 5–7 s | <img src="web/public/examples/balloon-hills.png" width="128" alt="Generated balloon illustration"> |
| **Photo** (t 0.6) | photos and painted scenes | painted scene: about 80 s | — |

All three samples ship in `web/public/examples/`. **Fine-tune** exposes the temperature, top-p, the token limit, the seed and loop detection.

## How it looks

**1. Lay an image down. Inkwell suggests a mode.**

<img src="docs/images/suggest.webp" width="560" alt="A floor plan on the table; the card on the right reads 'Suggested: Plan / CAD. A dense line drawing.' with a Use Plan / CAD button">

**2. Plan / CAD traces in overlapping tiles.** The grid shows the current tile. Each tile is checked against the image and re-traced with more context if something is missing.

![Tile 4 of 4 being inked; tiles 1 to 3 are already drawn as crisp vector lines](docs/images/plan-tiles.webp)

**3. You get one stitched SVG,** in the original image's pixels.

![The finished floor plan in Ink view: walls, doors, fixtures, labels and dimensions as one SVG, traced in 2×2 tiles in 21.6 s](docs/images/plan-done.webp)

**4. Compare before and after.** In **Lift** view, drag the vellum edge: the SVG is on the left and the original on the right.

![Lift view splitting the balloon illustration into the traced SVG on the left and the original on the right](docs/images/compare.webp)

**5. Queue a batch.** Drop several images at once. They trace one after another, and every finished sheet stays on the peg bar (stored in your browser).

![Five sheets on the peg bar: two finished, one inking and two queued, with '2 in the queue' in the side panel](docs/images/batch.webp)

<details>
<summary><b>Watch a full trace</b> (animated, about 0.5 MB)</summary>

![The balloon illustration drawing itself in real time, from the sky to the balloon](docs/images/live.webp)

</details>

<details>
<summary><b>Keys and views</b></summary>

| Key | Does |
|---|---|
| <kbd>Ctrl</kbd>+<kbd>Enter</kbd> | trace |
| <kbd>Esc</kbd> | stop and keep the partial drawing |
| <kbd>1</kbd> | **Trace:** the ink over the original, under adjustable vellum |
| <kbd>2</kbd> | **Ink:** the SVG alone |
| <kbd>3</kbd> | **Lift:** drag the vellum edge to compare |
| <kbd>4</kbd> | **Source:** the highlighted SVG code |
| <kbd>F</kbd> | fit; scroll to zoom, drag to pan |
| <kbd>←</kbd> / <kbd>→</kbd> | step through the sheets |
| <kbd>Ctrl</kbd>+<kbd>V</kbd> | paste an image |

</details>

<details>
<summary><b>When a trace fails</b></summary>

- **Loops and runaway detail.** At a low temperature the model can commit to fine brushwork, then loop or run out of its 30,000-token budget. Inkwell stops a looping trace early, then re-traces once a step warmer (0 → 0.3 → 0.6 → 0.8, the model card's advice) and keeps the complete drawing. You can turn this off under Fine-tune.
- **Missing or invented details in Exact.** A larger line drawing is checked against the image after tracing. If parts look wrong, Inkwell offers **Trace in tiles**.
- **Plans with small symbols off.** More tiles give finer detail. A quick pass in a vector editor is still worthwhile.

</details>

## Run as a server (Docker)

```bash
export INKWELL_TOKEN="a-long-random-token"   # optional: bearer-token auth for /api/*
docker compose up --build -d                   # GPU; needs the NVIDIA Container Toolkit
curl -s http://127.0.0.1:7860/api/status       # wait for "state": "ready"
```

CPU-only containers, volumes, auth and headless `curl` usage are in [docs/server.md](docs/server.md).

## CPU, vLLM and performance

- **CPU:** `uv run inkwell --device cpu` (or `auto`, the default, which falls back on its own). It runs at about 5 tok/s and needs about 26 GB of RAM, so it suits logos and icons. Details are below.
- **vLLM:** `uv run inkwell --backend vllm --vllm-url http://127.0.0.1:10000`, with vLLM in Linux or WSL2. See [docs/vllm.md](docs/vllm.md).
- **Fast decoder:** CUDA graphs around exact-length attention. It is about 12× faster than HF `generate` and bit-identical to it. See [docs/fast-decode.md](docs/fast-decode.md).

| Measured (RTX 4080 SUPER) | Speed |
|---|---|
| Short trace (Windows) | 318–332 tok/s |
| Near 8k positions (Windows) | 273–279 tok/s |
| Short trace (WSL2 / Linux) | 343 tok/s |
| CPU (i7-14700, fp32) | about 5 tok/s |

<details>
<summary><b>CPU details</b></summary>

- `--device auto` falls back to the CPU when there's no CUDA GPU with bfloat16, or when the GPU runs out of VRAM. The status chip then reads **CPU mode · slow**.
- `--device cuda` fails instead of falling back. `--device cpu` forces the CPU.
- On the CPU the UI sets the token limit to 4,000 by default (about 13 minutes). Change it under Fine-tune.
- The bundled logo takes about 2 min 12 s on an i7-14700.
- `INKWELL_CPU_THREADS` sets the thread count. `INKWELL_CPU_DTYPE=bf16` is for CPUs with AVX-512 BF16 or AMX.

</details>

<details>
<summary><b>Options and environment variables</b></summary>

Run `uv run inkwell --help` for the full list. Every option also has an environment variable:

| Variable | Does |
|---|---|
| `INKWELL_HOST`, `INKWELL_PORT` | where to listen (default `127.0.0.1:7860`) |
| `INKWELL_TOKEN` | require a bearer token on `/api/*` (not `/api/status`) |
| `INKWELL_BACKEND` | `transformers` (default), `vllm` or `sim` (replays a recording, no GPU) |
| `INKWELL_DEVICE` | `auto`, `cuda` or `cpu` |
| `INKWELL_VLLM_URL` | the vLLM server |
| `INKWELL_REVISION` | the model revision (pinned by default) |
| `INKWELL_DECODER=hf` | turn off the fast decoder |
| `INKWELL_NO_PATCHES=1` | turn off the runtime optimization patches |

</details>

<details>
<summary><b>How it works</b></summary>

- **Flow:** the browser uploads the image to FastAPI, and the backend streams the SVG back as NDJSON events.
- **Model input** follows the model card: the image is padded to 2048 × 2048 with the prompt `<image> SVG:`. The UI maps the drawing back onto the original frame.
- **Live preview:** the growing SVG is auto-closed and patched into a shadow root. Every element and attribute passes an allowlist, so there are no scripts, event handlers or external URLs.
- **Runtime patches** (`src/inkwell/backends/patches.py`): chunked vision attention, which is bit-identical and cuts the prefill peak from about 6.2 GB to about 0.9 GB, plus batched MoE decoding.
- **One GPU, one trace at a time:** requests queue FIFO, and the UI shows your place in line.

</details>

## Development

```bash
uv run inkwell --backend sim --no-browser   # API on :7860 without a GPU
npm --prefix web run dev                    # UI on :5173 with hot reload

uv run pytest                               # backend tests (GPU tests skip without CUDA)
uv run ruff check src tests scripts
npm --prefix web test                       # vitest
npm --prefix web run check                  # svelte-check + TypeScript
```

<details>
<summary><b>Real-model checks and the README images</b></summary>

```bash
uv run python scripts/smoke_gpu.py web/public/examples/mountain-badge.png   # end-to-end GPU trace
uv run python scripts/smoke_cpu.py web/public/examples/mountain-badge.png   # end-to-end CPU trace (~2 min)
uv run python scripts/verify_fast_decode.py   # fast decoder == HF generate, step by step
uv run python scripts/bench_decode.py         # decode speed, HF vs fast
node web/scripts/e2e-real.mjs                 # drive the UI against a running real-model server

uv run python scripts/make_examples.py        # redraw the sample floor plan and illustration
node web/scripts/readme-shots.mjs             # capture the README screenshots (real-model server)
uv run python scripts/readme_images.py        # turn them into docs/images/*.webp
```

</details>

## Credits and license

- **Model:** [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG) by the Baidu ERNIE Multimodal Team (MIT). Inkwell is an independent tool, not a Baidu product.
- **Streaming SVG:** `web/src/lib/svg-stream.ts` ports the helpers of the official [baidu/Unlimited-SVG Space](https://huggingface.co/spaces/baidu/Unlimited-SVG) (MIT).
- **Prior art:** input building follows the official and [akhaliq/Unlimited-SVG-ZeroGPU](https://huggingface.co/spaces/akhaliq/Unlimited-SVG-ZeroGPU) Spaces. SVG closure detection follows [fffiloni/unlimited-svg-studio](https://huggingface.co/spaces/fffiloni/unlimited-svg-studio) (MIT). The live-view allowlist follows [linoyts/Unlimited-SVG-WebGPU](https://huggingface.co/spaces/linoyts/Unlimited-SVG-WebGPU).
- **Samples:** `mountain-badge.png` and its SVG come from the official Space (MIT). `floor-plan.png` and `balloon-hills.png` are drawn in code by `scripts/make_examples.py`.
- **Fonts and icons:** Atkinson Hyperlegible Next and Martian Mono (SIL OFL 1.1). Lucide icons (ISC).
- **Inkwell:** [MIT](LICENSE).
