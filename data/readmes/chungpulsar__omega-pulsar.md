# OmegaPulsar

[chungpulsar.com](https://chungpulsar.com/) · [X (@chungpulsar)](https://x.com/chungpulsar) · [GitHub Sponsors](https://github.com/sponsors/chungpulsar) · **MIT Open Source** · **Ω** Built in [Omega `2.1.4`](https://omegese.com/) ([`omega-compiler`](https://github.com/drakestapleton/omega-compiler) by [Drake Stapleton](https://x.com/drakestapleton))

### **0 Python. 0 PyTorch. 0 C/C++. 0 Rust. 0 CUDA. 0 Vulkan. 0 libc. 0 ffmpeg.**

> **A local AI image & 22B video/audio studio in `1.6 MB` of static Pure-Omega binaries (`not a dynamic executable`) — talking straight to `/dev/nvidia*`, `/dev/dri/card*`, and `/dev/snd/pcm*`.**

[![▶ Watch OmegaPulsar 1.0.0 Live Demo (recorded in 100% Pure Omega H.264 + AAC-LC)](docs/ui-main.png)](https://chungpulsar.com/img/x-launch.mp4)
*▶ Click to watch the [OmegaPulsar 1.0.0 Live Demo (`x-launch.mp4`)](https://chungpulsar.com/img/x-launch.mp4) — captured end-to-end by `./omegapulsar-rec` (`630 KB` static Pure-Omega H.264 + AAC-LC recorder).*

```text
Typical AI Stack : Browser → Electron → Python → PyTorch → CUDA → cuDNN → Vulkan → FFmpeg   (~12 GB)
OmegaPulsar 1.0  : Pure-Omega Static ELFs ──▶ Linux Kernel (/dev/nvidia*, /dev/dri, /dev/snd) (~1.6 MB)
```

```bash
$ ldd ./omegapulsar-drm ./bin/omega-flux3-worker ./bin/omega-ltx25-worker
./omegapulsar-drm:        not a dynamic executable   # 521 KB · 0 socket syscalls
./bin/omega-flux3-worker: not a dynamic executable   # 560 KB · 0.94s warm 512² FLUX.3
./bin/omega-ltx25-worker: not a dynamic executable   # 533 KB · 3.41s warm 22B video+audio
```

![OmegaPulsar 1.0.0 — Lunar Bokeh Studio UI with Pro Options & 5-Metric Live GPU Monitor](docs/ui-options.png)

**Deep Dives:** [SM_89 Postmortem & Benchmarks](docs/SM89-BENCHMARKS-AND-POSTMORTEM.md) · [Direct-to-Kernel DRM/ALSA I/O](docs/DIRECT-KERNEL-IO.md) · [Project Plan](docs/PROJECT-PLAN.md) · [Compatibility Matrix](docs/COMPATIBILITY.md) · [`1.0.0` Schema Freeze (`ADR-0007`)](docs/adr/0007-v1-schema-and-cli-contract-freeze.md)

---

## Benchmarks (Stock RTX 4090, `sm_89`)

Silicon-verified on a single stock `NVIDIA GeForce RTX 4090` (`24 GB`, Linux x86-64, driver `620.85.02`, `ZERO_XID`, `0` shared libs):

| Metric | `1.0.0` Pure Omega | Reference / Ceiling |
|---|---:|---:|
| **`BF16 → FP32` Tensor-Core GEMM (`4096³`)** | **`143.24 TFLOPs`** (`0 ULP`) | **`86.7%`** of `165.2 TFLOPs` `BF16→FP32` peak |
| **VRAM Copy (`256 MiB`)** | **`908.5 GB/s`** (`295 µs`) | **`90.1%`** of `1,008 GB/s` GDDR6X peak |
| **`flux3-klein` `512²` / `1024²` (warm)** | **`0.94 s`** / **`2.99 s`** | **`24.1×`** faster vs `0.8.0` (`22.61 s`) |
| **`ltx25-22b` 22B Video + Audio (warm / cold)** | **`3.41 s`** / **`10.75 s`** | **`50.5×`** faster vs `0.8.0` (`172.19 s`) |
| **Energy per Image (`flux3-klein` `512²`)** | **`0.257 kJ`** (`66°C` max) | **`16×`** less energy vs `0.8.0` (`4.11 kJ`) |
| **UI Idle Overhead / Total Footprint** | **`0.0%` GPU · `0 MiB` VRAM · `1.6 MB`** | `~12 GB` (Python/PyTorch/CUDA/FFmpeg) |

![OmegaPulsar 0.8.0 vs 1.0.0 Inference Latency on RTX 4090](docs/bench-latency.svg)

![OmegaPulsar Energy Efficiency and CUDA vs Pure Omega Footprint](docs/bench-energy.svg)

---

## What's Inside (`8/8` Static ELFs · `not a dynamic executable`)

- **Direct `/dev/nvidia*` `SM_89` Compiler:** Compiles ~35 SPIR-V shaders in `~4 ms` to Ada Tensor-Core SASS (`HMMA`, FlashAttention-2, full-VRAM `ltx25-22b`).
- **Dual Zero-VRAM Studio UIs:** Wayland (`omegapulsar-ui`) + **zero-socket** bare-metal Linux DRM/KMS + raw ALSA (`omegapulsar-drm`).
- **Pure-Omega Media Stack:** Clean-room H.264 + AAC-LC `.mp4` recorder (`omegapulsar-rec`), PNG TTF `drawtext` & multi-SPV encoder (`bin/om-media`), and `oMGa` verifier (`bin/spv2mp4`).
- **6/6 Drake's Laws `PASS`:** 100% offline, zero `make`, `127/127` fail-closed `UB_AUDIT_TEST`, `17/17` + `16/16` mutant `RELEASE_GATE`, frozen `1.0.0` schemas ([ADR-0007](docs/adr/0007-v1-schema-and-cli-contract-freeze.md)). Single-GPU scope: Linux x86-64 RTX 4090 (`sm_89`); other GPUs/OSes `NOT_RUN` ([COMPATIBILITY.md](docs/COMPATIBILITY.md)).

| Binary | Size | Role |
|---|---:|---|
| `omegapulsar` | `110 KB` | Core CLI, warm-VRAM interactive REPL, `--agent` key-value mode & `--pipe` IPC |
| `omegapulsar-ui` | `502 KB` | Desktop Wayland Studio UI (`wl_shm` + PipeWire/Pulse UNIX-socket WAV) |
| `omegapulsar-drm` | `521 KB` | Zero-socket direct Linux DRM/KMS + `evdev` + raw ALSA PCM Studio UI |
| `omegapulsar-rec` | `630 KB` | Scripted offscreen Studio UI + terminal H.264 + AAC-LC `.mp4` recorder |
| `bin/om-media` | `268 KB` | Pure-Omega PNG TTF `drawtext` + multi-SPV/WAV H.264 + AAC-LC `.mp4` encoder |
| `bin/spv2mp4` | `86 KB` | `SPV1` (+ `.wav`) → ISO BMFF H.264 + FLAC `.mp4` muxer & `oMGa` `--verify` |
| `bin/omega-flux3-worker` | `560 KB` | Direct `sm_89` FLUX.3 Image Klein (`Q8_0` DiT + Qwen3-VL-4B + FLUX.2 VAE) worker |
| `bin/omega-ltx25-worker` | `533 KB` | Direct `sm_89` LTX-2.5 22B Distilled (`Q6_K` DiT + Gemma-4 12B + Video/Audio VAEs) worker |

## Build from Source (Linux x86-64)

Everything builds with a single pinned `omc-x86_64` (`v2.1.4`) compiler binary and the self-hosted Pure-Omega `./build` coordinator (`build.om` — zero `make`, zero `cmake`, zero `libc`):

```bash
git clone https://github.com/chungpulsar/omega-pulsar.git && cd omega-pulsar
curl -fsSLO https://github.com/drakestapleton/omega-mv/releases/download/v2.1.4/omc-x86_64
echo "8920a077fe444ae0212c4a32b6e7468daf83d53d6fd39c42ae873fd3cc63721b  omc-x86_64" | sha256sum -c
chmod +x omc-x86_64
./omc-x86_64 --target x86linux --out build < build.om
OMC=./omc-x86_64 ./build all
OMC=./omc-x86_64 ./build gpu-workers
OMC=./omc-x86_64 ./build ui-drm
OMC=./omc-x86_64 ./build ui-rec
OMC=./omc-x86_64 ./build release-gate
OMC=./omc-x86_64 ./build test
```

## Quick Start

OmegaPulsar binaries are 100% offline (zero network code). Place local model weights under `models/{diffusion,llm,vae,ltx2.5}` matching `models/*.tsv` (verified by `WEIGHT_SHA_TEST`), then run from the repo root:

```bash
./omegapulsar-ui                                                              # desktop Studio UI (Wayland)
./omegapulsar-drm                                                             # zero-socket DRM/KMS + ALSA kiosk UI (Linux VT)
./omegapulsar --model flux3-klein --size 1024x576 "a red fox in snow"         # one-shot image
./omegapulsar --model ltx25-22b --size 512x320 --frames 9 --audio "rain on neon asphalt"
./bin/spv2mp4 out/0002.spv out/0002.mp4 && ./bin/spv2mp4 --verify out/0002.mp4
./omegapulsar --model flux3-klein                                             # interactive warm-VRAM REPL
```

## Models

Layout: `models/{diffusion,llm,vae,ltx2.5,lora}` for local weights, plus `.tsv` presets in `models/`. `--model` takes a preset stem (`flux3-klein` or `ltx25-22b`), `.tsv` path, or checkpoint file.

| Preset | Local Weights | Preset Defaults | RTX 4090 Max | Status |
|---|---|---|---|---|
| `models/flux3-klein.tsv` | `flux3-image-klein-Q8_0.gguf`, `Qwen3VL-4B-Instruct-Q8_0.gguf`, `flux2-vae.safetensors` | `512x512`, `16 steps`, `cfg 1.0`, `euler` | `2048x2048` | **`VISUALLY_VERIFIED`** |
| `models/ltx25-22b.tsv` | `models/ltx2.5/` (`ltx-2.5-22b-distilled-Q6_K.gguf`, `gemma4-12b-with-proj-ltx-2.5-Q8_0.gguf`, video + audio VAEs) | `512x512`, `8 steps`, `cfg 1.0`, `24 fps` | `832x512`, `49 frames` | **`VISUALLY_VERIFIED`** |

## Samples

Generated locally with `flux3-klein` (exact prompts and parameters below):

![GT endurance race car in pouring rain (1600x896, flux3-klein)](docs/sample-0113.webp)

`flux3-klein` · `1600×896` · `24 steps` · `cfg 1.0` · `seed 720368322`
<details>
<summary>Prompt</summary>

`dramatic low-angle motorsport photography of a carbon-black and silver GT endurance race car tearing through pouring rain on a wet circuit at twilight, massive rooster-tail water spray exploding off slick tires, blazing yellow LED headlights cutting through rain mist, glowing red-hot brake discs, drenched asphalt reflecting trackside floodlights, crisp panning motion blur, 70mm telephoto lens, no text`
</details>

![Rocket booster descending at golden sunrise (1600x896, flux3-klein)](docs/sample-0119.webp)

`flux3-klein` · `1600×896` · `24 steps` · `cfg 1.0` · `seed 298426078`
<details>
<summary>Prompt</summary>

`dramatic aerospace photography of a tall scorched stainless-steel rocket booster descending vertically on a bright orange-blue hover-slam engine flame through coastal morning fog toward a towering steel catch tower at golden sunrise, warm low sunlight piercing misty air, crisp metallic soot texture and grid fins, 200mm telephoto compression, authentic documentary clarity, no text or logos`
</details>

![Christmas Eve watercolor storybook illustration (1024x576, flux3-klein)](docs/sample-0089.webp)

`flux3-klein` · `1024×576` · `16 steps` · `cfg 1.0` · `seed 566351697`
<details>
<summary>Prompt</summary>

`minimal watercolor and delicate ink storybook illustration of Christmas Eve in Bethlehem, loose velvety washes of deep midnight blue and subtle cyan-violet starlight across a vast quiet sky, a radiant Star of Bethlehem glowing brightly at top center with a gentle beam falling onto a tiny humble stone stable and glowing manger on a curved olive hillside, two simple sheep resting nearby, soft textured watercolor paper, light minimal linework, poetic and serene, no text`
</details>

![Futuristic sunlit megacity promenade with humanoid companion robot (1920x1088, flux3-klein)](docs/sample-0127.webp)

`flux3-klein` · `1920×1088` · `28 steps` · `cfg 1.0` · `seed 319845656`
<details>
<summary>Prompt</summary>

`35mm Leica candid documentary street photography on a sunlit multi-level futuristic megacity promenade in bright golden-morning light, a smiling young woman in structured sand-and-graphite futuristic street fashion walking casually beside a sleek articulated white-ceramic and brushed-titanium humanoid companion robot with warm amber optical sensors, other stylish pedestrians strolling past cantilevered glass skywalks, colossal terraced megastructures rising into a pale blue sky, and silent streamlined maglev pods gliding overhead, crisp natural sunlight reflecting off brushed metal and glass, real skin pores and fabric weave, shallow depth of field, authentic 35mm film grain, no text or floating holograms`
</details>

## Reference

UI shortcuts: `Ctrl+L` focuses the prompt, `Ctrl+Enter` manifests/runs, `Ctrl+B` toggles `Pro Options`, `Ctrl+I` toggles the local `Agent` panel, `Ctrl+K` opens the Command Palette, `Ctrl+/` opens the Keyboard Shortcuts modal, `Ctrl+M` toggles the Mask bar (`B` brush, `M` box, `[ / ]` brush size), `\` toggles Before/After split-curtain compare, `Tab` toggles Zen full-screen canvas, `Up`/`Down` browses `FRAMES`, scroll zooms (`1x–8x`), `0` resets zoom, `Esc` closes one layer per press.

<details>
<summary>CLI options and interactive commands (frozen per ADR-0007)</summary>

```
Usage: ./omegapulsar [--model <preset-or-path>] [--worker <path>] [--size WxH] [--steps N] [--cfg <float>] [--seed N] [--n N] [--neg <text>] [--lora <name[:weight]>] [--ref <png>] [--init <png>] [--mask <png|region:x,y,w,h>] [--region x,y,w,h] [--strength <float>] [--video] [--frames N] [--fps N] [--audio] [--models] [--recipe <id|last>] [--agent] [--pipe] [--debug] [--version] ["<prompt>"]
```
With a prompt, OmegaPulsar runs one generation, prints `out/NNNN.png (X.XXs)` (or `.spv`), appends `recipes.tsv`, and exits `0`. Without a prompt, it starts interactive warm-VRAM REPL mode.

| Option | Meaning |
|---|---|
| `--model <name-or-path>` | Preset (`flux3-klein`, `ltx25-22b`), `.tsv` path, or `.gguf`/`.safetensors` file. |
| `--worker <path>` | Override the worker binary path (default auto-selects `./bin/omega-{flux3,ltx25}-worker`). |
| `--size WxH` | Width and height, each `64..4096` (multiple of `64`), max `9,437,184` px (default `512x512`). |
| `--steps N` | Sampling steps, `1..100` (or preset default). |
| `--cfg <float>` | Guidance scale, `0.0..30.0` (Auto-CFG `1.0 → 2.5` when `--neg` is set on `flux3-klein`). |
| `--seed N` | Fixed seed, `0..2147483647` (random from `/dev/urandom` if omitted). |
| `--n N` | Batch count per prompt, `1..16` (default `1`). |
| `--neg <text>` | Negative prompt concepts to avoid. |
| `--lora <name[:weight]>` | Local adapter from `models/lora/` or path (optional `:weight` in `-10.0..10.0`). |
| `--ref <png>` | Style/subject reference PNG (`flux3-klein`). |
| `--init <png>` | Source PNG for img2img, `2x` upscale, masked edit, or `ltx25-22b` I2V. |
| `--mask <spec>` / `--region x,y,w,h` | Mask PNG or rectangle for feathered crop-to-mask inpainting (requires `--init`). |
| `--strength <float>` | Edit strength `0.0..1.0` (`0.95` masked default, `0.75` unmasked). |
| `--video` / `--frames N` / `--fps N` / `--audio` | Video (`1..256` frames, `1..60` fps) and stereo 24 kHz `.wav` output (`ltx25-22b`). |
| `--models` | Emit available presets from `models/*.tsv` and exit `0`. |
| `--recipe <id\|last>` | Print a saved recipe from `recipes.tsv` (`last` for latest). |
| `--agent` | Emit plain-text key-value blocks for agent tooling (see `AGENTS.md` & [ADR-0007](docs/adr/0007-v1-schema-and-cli-contract-freeze.md)). |
| `--pipe` | Line-delimited warm-VRAM `stdin`/`stdout` protocol used by `omegapulsar-ui` / `omegapulsar-drm`. |
| `--version` / `-V` | Print version (`omegapulsar 1.0.0`) and exit `0`. |

Interactive commands: `:size WxH`, `:steps N`, `:cfg F`, `:seed N|random`, `:n N`, `:model <preset>`, `:neg [text]`, `:lora [spec]`, `:ref [png]`, `:init [png]`, `:mask [spec]`, `:strength [F]`, `:replay <id>`, `:history`, `:open`, `:help`, `:quit`.

</details>

<details>
<summary>Folder layout & source map</summary>

```
omega-pulsar/
  build.om              100% Pure-Omega self-hosted build, test, and release coordinator
  AGENTS.md             Agent-first CLI workflow & pinned omc SHA-256
  release/CURRENT.tsv   Pinned 1.0.0 release version, omc 2.1.4 & LICENSE SHA-256
  src/UNITS.tsv         1:1 registry of all 68 Pure-Omega source modules & owning gates
  src/*.om              Core CLI, REPL, presets, recipes, and --agent/--pipe IPC
  src/os/00_linux.om    Raw Linux x86-64 syscall layer
  src/gpu/              Direct-to-silicon Ada SM_89 NVRM/UVM/QMDv3/DMA + SPIR-V -> SASS compiler
  src/img/              Pure-Omega PNG/QOI/SPV1/WAV/H.264/AAC-LC/FLAC/MP4 codecs & SHA-256
  src/ui/               Lunar Bokeh / Darkroom UI, Wayland, zero-socket DRM/KMS+ALSA, & recorder
  tests/                Pure-Omega governance, 127-check UB audit, UI, CLI, IPC, codec & GPU gates
  tools/                Pure-Omega status report (report.om) & release lock (release_lock.om)
  bin/omega-*-worker    Static Pure-Omega direct SM_89 GPU workers (flux3, ltx25)
  bin/spv2mp4           Pure-Omega SPV1 (+ WAV) -> MP4 (H.264 + FLAC) muxer & oMGa verifier
  models/               .tsv presets + local diffusion/, llm/, vae/, ltx2.5/, lora/
  evidence/             Append-only clean-commit hardware qualification receipts
  out/                  Generated PNG/SPV/WAV/MP4 outputs
  recipes.tsv           Append-only tab-separated generation ledger
```

</details>

## Milestones

- **`0.1.0` – `0.3.1`** — Pure-Omega CLI, warm workers over pipes, interactive REPL, `recipes.tsv`, desktop UI (`omegapulsar-ui`), feathered masked editing (`--init`, `--mask`, `--region`), `--agent` key-value blocks, tiled VAE, and zoom/pan.
- **`0.4.0` – `0.6.0`** — Native Pure-Omega Wayland `wl_shm` UI + PNG/QOI/SPV1/MP4 codecs (`bin/spv2mp4` + `oMGa` `--verify`), zero C/C++/CUDA across the entire repository (`100%` MIT Pure Omega), and 5-pillar release governance (`RELEASE_GATE`).
- **`0.7.0` – `0.8.0`** *(per [ADR-0006](docs/adr/0006-two-model-prompt-only-reset.md))* — Two-model distilled roster (`flux3-klein` `Q8_0` + `ltx25-22b` `Q6_K`), zero userspace shared libraries (`not a dynamic executable`), direct-to-silicon Ada Lovelace (`sm_89`) NVRM/UVM/GPFIFO/QMDv3.00 runtime + in-memory SPIR-V 1.3 → 128-bit `SM_89` Tensor-Core SASS compiler (`143.24 TFLOPs`).
- **`1.0.0`** *(per [ADR-0007](docs/adr/0007-v1-schema-and-cli-contract-freeze.md))* — Lunar Bokeh & Darkroom Studio UI + 5-metric local GPU monitor drawer, `2×16 MiB` async `STAGE` DMA (`flux3-klein` `512²` `0.94s` warm / `3.02s` cold, `1024²` `2.99s` warm), full-VRAM `ltx25-22b` DiT+VAE residency (`3.41s` warm / `10.75s` cold with stereo audio), 100% offline binaries (`--pull` & all URLs removed), zero-socket Linux DRM/KMS + raw ALSA backend (`omegapulsar-drm`), Pure-Omega ITU-T H.264 + ISO AAC-LC scripted recorder (`omegapulsar-rec`), Pure-Omega media CLI (`bin/om-media`), 100% Pure-Omega report/gate toolchain, 127-check fail-closed `UB_AUDIT_TEST`, and frozen `1.0.0` CLI/IPC/TSV schemas across all `8/8` static ELFs.

## License

OmegaPulsar's entire source tree (`src/`, `build.om`, `tests/`, `tools/`) is licensed under the MIT License. See [LICENSE](LICENSE).

The only build dependency is the `omc` (`2.1.4`) compiler binary. Local model weights are governed by their respective upstream licenses.

## Contact

- X: [@chungpulsar](https://x.com/chungpulsar)
- Website: [chungpulsar.com](https://chungpulsar.com/)
