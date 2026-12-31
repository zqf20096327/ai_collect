<p align="center">
  <img src="docs/assets/rigslate-hero.svg" alt="RigSlate - Self-hosted local-first AI cinema camera and synchronized audio studio" width="100%" />
</p>

<p align="center">
  <a href="#installation-and-single-port-launch"><img src="docs/assets/btn-quick-start.svg" alt="Quick Start" height="36" /></a>&nbsp;
  <a href="https://demondevx.github.io/RigSlate/"><img src="docs/assets/btn-live-showcase.svg" alt="Live Web Showcase" height="36" /></a>&nbsp;
  <a href="#showcase-demos"><img src="docs/assets/btn-showcase-demos.svg" alt="Showcase Demos" height="36" /></a>&nbsp;
  <a href="docs/HARDWARE_TUNING.md"><img src="docs/assets/btn-hardware-tiers.svg" alt="Hardware Tiers" height="36" /></a>&nbsp;
  <a href="#24-built-in-camera-presets"><img src="docs/assets/btn-camera-presets.svg" alt="24 Camera Presets" height="36" /></a>&nbsp;
  <a href="CONTRIBUTING.md"><img src="docs/assets/btn-contributing.svg" alt="Contributing" height="36" /></a>&nbsp;
  <a href="LICENSE"><img src="docs/assets/btn-license.svg" alt="MIT License" height="36" /></a>
</p>

<p align="center">
  <a href="https://praxloop.pro"><img src="docs/assets/btn-built-with-praxloop.svg" alt="Built with Praxloop" height="34" /></a>
  <br />
  <sub>Built with <a href="https://praxloop.pro">Praxloop</a> (<a href="https://github.com/demondevx/praxloop">GitHub</a>)</sub>
</p>

---

**RigSlate** is an open-source, self-hosted, local-first AI video synthesis and cinematography studio (`MIT` license). It pairs a dark-room web workstation (`React 19`, `TypeScript`, `Vite`, `Tailwind CSS v4`, `Zustand`, `Three.js`) with a local `FastAPI` and `SQLite (WAL)` control plane that orchestrates an isolated `ComfyUI` inference runtime over loopback HTTP and WebSockets.

Once open-weight models and camera adapters are cached locally, RigSlate runs entirely on `127.0.0.1` with zero API keys, zero cloud subscriptions, and zero telemetry.

## Showcase Demos

All four videos below were rendered end-to-end through RigSlate's compiled workflows and ungated open-weight catalog. Click the button beneath any preview to open the full MP4 with synchronized sound (or watch all four with inline HTML5 audio controls on the [Live Web Showcase](https://demondevx.github.io/RigSlate/#showcase)).

<table>
  <tr>
    <td width="50%" valign="top">
      <p align="center"><strong>Live-Action 720p: Wan 2.2 Dual-Expert MoE + Dolly Push-In + MMAudio</strong></p>
      <p align="center">
        <a href="docs/media/live_action_wan22_dual_moe_720p.mp4">
          <img src="docs/media/live_action_wan22_preview.gif" alt="Live-Action 720p Wan 2.2 Dual-Expert MoE Dolly Push-In preview" width="100%" />
        </a>
      </p>
      <p align="center">
        <a href="docs/media/live_action_wan22_dual_moe_720p.mp4">
          <img src="docs/assets/btn-watch-sound-live-action.svg" alt="Watch 720p Live-Action MP4 with Sound" height="34" />
        </a>
      </p>
      <p>RealVisXL V5.0 natural-light 35mm start frame animated with Wan 2.2 Dual-Expert MoE (HighNoise + LowNoise), <code>dolly_push_in</code> (<code>Push-in camera</code> trigger), and 24 fps frame-synced MMAudio coastal ambience (<code>0.5 ms</code> A/V sync).</p>
    </td>
    <td width="50%" valign="top">
      <p align="center"><strong>2D Anime 720p: Visual Style Selector + MMAudio Synced Sound</strong></p>
      <p align="center">
        <a href="docs/media/stylized_anime_720p_mmaudio.mp4">
          <img src="docs/media/stylized_anime_preview.gif" alt="2D Anime 720p Seaside Train with MMAudio preview" width="100%" />
        </a>
      </p>
      <p align="center">
        <a href="docs/media/stylized_anime_720p_mmaudio.mp4">
          <img src="docs/assets/btn-watch-sound-anime.svg" alt="Watch 720p 2D Anime MP4 with Sound" height="34" />
        </a>
      </p>
      <p>Generated with the opt-in <code>Anime / 2D</code> visual style (zero anti-anime negative prompt bleed), Wan 2.2 Dual-Expert MoE 720p, and 24 fps MMAudio rail and sea breeze foley (<code>0.5 ms</code> A/V sync).</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p align="center"><strong>LTX-2.3 2-Stage HD (1280x704): Official Native Joint Audio+Video</strong></p>
      <p align="center">
        <a href="docs/media/live_action_ltx23_2stage_hd_av.mp4">
          <img src="docs/media/live_action_ltx23_preview.gif" alt="LTX-2.3 2-Stage HD 1280x704 Native Joint Audio+Video preview" width="100%" />
        </a>
      </p>
      <p align="center">
        <a href="docs/media/live_action_ltx23_2stage_hd_av.mp4">
          <img src="docs/assets/btn-watch-sound-ltx23.svg" alt="Watch LTX-2.3 1280x704 Native AV MP4" height="34" />
        </a>
      </p>
      <p>Compiled through LTX-2.3's official 2-stage pipeline (<code>640x352 -&gt; 1280x704</code> via <code>ManualSigmas</code>, <code>SamplerCustomAdvanced</code>, and 2x <code>LTXVLatentUpsampler</code>) with clean buzz-free native audio (<code>9.67 ms</code> A/V sync).</p>
    </td>
    <td width="50%" valign="top">
      <p align="center"><strong>Rough-Cut Storyboard Reel: -18 LUFS Loudness + 150 ms Crossfade</strong></p>
      <p align="center">
        <a href="docs/media/c4_loudness_crossfade_reel.mp4">
          <img src="docs/media/loudness_crossfade_reel_preview.gif" alt="Loudness-normalized multi-shot crossfaded reel preview" width="100%" />
        </a>
      </p>
      <p align="center">
        <a href="docs/media/c4_loudness_crossfade_reel.mp4">
          <img src="docs/assets/btn-watch-sound-reel.svg" alt="Watch Crossfaded -18 LUFS Reel with Sound" height="34" />
        </a>
      </p>
      <p>Stitched by RigSlate's FFmpeg Rough-Cut Timeline exporter with silence-guarded per-clip EBU R128 <code>-18 LUFS</code> normalization, <code>150 ms</code> audio crossfades, and bounded <code>apad/atrim</code> alignment (<code>20.67 ms</code> A/V sync).</p>
    </td>
  </tr>
</table>

## Dark-Room Studio Interface

RigSlate replaces raw node graphs with a three-pane dark-room workstation featuring framing guides (`Clean`, `3rds`, `2.39:1`, `Safe`), interactive A/B take comparison, keyboard shortcuts, and mobile-responsive layouts.

<p align="center">
  <img src="docs/media/studio-desktop.png" alt="RigSlate 3-pane dark-room Studio desktop workspace with live-action take, Take Bin, and Visual Style Inspector" width="100%" />
</p>

<table>
  <tr>
    <td width="42%" valign="top">
      <img src="docs/media/start-frame-studio.png" alt="Local Start-Frame Studio modal with 5-mode Visual Style selector, RealVisXL V5.0, and Character Reference Bank" width="100%" />
      <p align="center"><sub><strong>Local Start-Frame Studio:</strong> 5 visual styles, RealVisXL V5.0 / FLUX.1-schnell / SDXL Turbo, and 1 to 3 PuLID character refs.</sub></p>
    </td>
    <td width="42%" valign="top">
      <img src="docs/media/timeline-audio-sync.png" alt="Rough-Cut Storyboard Timeline with -18 LUFS loudness normalization, audio crossfade, and master reel preview" width="100%" />
      <p align="center"><sub><strong>Rough-Cut Storyboard Timeline:</strong> Per-clip trim sliders, batch render queue, -18 LUFS loudness normalization, and audio crossfades.</sub></p>
    </td>
    <td width="16%" valign="top">
      <img src="docs/media/studio-mobile.png" alt="RigSlate mobile 390x844 responsive view showing 2D Anime take and transport controls" width="100%" />
      <p align="center"><sub><strong>Mobile Ready:</strong> 0 px overflow at 390 px.</sub></p>
    </td>
  </tr>
</table>

## What Ships in v0.1.0

- **Multi-Engine Video Synthesis:**
  - **Wan 2.2 Dual-Expert MoE (HighNoise + LowNoise):** Native `1280x720` FP8 on 16-24 GB+ GPUs and `832x480` GGUF Q5_K_M on 12 GB GPUs via `ModelSamplingSD3(shift=5.0)` and chained `KSamplerAdvanced`, plus single-backbone Wan 2.2 TI2V 5B Q4_K_M on 8 GB GPUs.
  - **Official LTX-2.3 2-Stage HD Native Joint Audio+Video:** `LTXVPreprocess` + distilled `ManualSigmas` + `SamplerCustomAdvanced` + 2x `LTXVLatentUpsampler` (`640x352 -> 1280x704` on 16-24 GB+, `416x224 -> 832x448` on 8-12 GB).
  - **Wan 2.1 I2V 14B**, **Uni3C 3D Camera Paths** (`Three.js` 6-DoF spline editor), and **ReCamMaster V2V** (re-film existing clips along a new trajectory).
- **5 Visual Style Modes (No Global Style Lock-In):**
  - `Live-Action Realism` (ungated `RealVisXL V5.0` at 26 steps + optional `Subtle 35mm Film Grain` toggle), `Anime / 2D`, `3D Animation / CGI`, `Cartoon / Stylized`, and `Custom / Raw` (zero hidden prompt or negative filters).
- **Universal 24 fps Synchronized Audio (MMAudio + LTX-2.3 Native AV):**
  - Post-render `MMAudio 44k v2` Foley/SFX across every video engine after flushing video VRAM (`POST /free`), pre-conditioned with smooth 24 fps `minterpolate` blending, exact probed video duration matching, and grounded ambient auto-fallback prompts.
- **Long-Video Shot Chaining & Rough-Cut Timeline:**
  - 1-click **Extend Shot ("Continue from Last Frame")**, unattended multi-segment **Auto-Extend Sequence** and batch storyboard rendering, plus FFmpeg Rough-Cut Timeline export with silence-guarded `-18 LUFS` loudness normalization, `0 / 150 / 300 ms` crossfades, and `<= 40 ms` A/V alignment.
- **57 Verified Ungated Open Weights & Strict Security:**
  - Every model in [registry/models.json](registry/models.json) is publicly downloadable from Hugging Face (`requires_auth: false`) in safe `.safetensors` or `.gguf` format with pinned 64-char SHA-256 checksums. Pickle formats (`.ckpt`, `.pt`, `.pth`, `.bin`) are blocked.
- **4-Tier Hardware Profiling (`8 GB` to `24 GB+` VRAM):**
  - Auto-probes GPU VRAM (with Windows WDDM `0.85` headroom protection), system RAM, and free disk space, selecting matching quantization, CPU text-encoder offload, decode-only tiled VAE (`VAEDecodeTiled`), and block swapping.
- **Strict MIT vs. GPL-3.0 Process Isolation:**
  - All RigSlate code is MIT-licensed and interacts with external GPL-3.0 ComfyUI (pinned in [engine/nodes_manifest.json](engine/nodes_manifest.json)) and FFmpeg strictly across out-of-process HTTP/WebSocket and CLI boundaries.

## 4-Tier GPU VRAM Support

| Tier Profile | Effective VRAM | Video Backbone | Resolution Ceiling | Starter Pack |
| :--- | :--- | :--- | :--- | :--- |
| `tier_low_8g` | 8-10 GB | Wan 2.2 TI2V 5B (GGUF Q4_K_M, 20-block swap) | `832x480` (480p) | ~10.14 GB |
| `tier_mid_12g` | 11-15 GB | Wan 2.2 I2V 14B Dual-Expert MoE (GGUF Q5_K_M) | `832x480` (480p) | ~29.21 GB |
| `tier_std_16g` | 16-20 GB | Wan 2.2 I2V 14B Dual-Expert MoE (FP8) + LTX-2.3 HD | `1280x720` / `1280x704` | ~39.30 GB |
| `tier_pro_24g` | 24 GB+ | Wan 2.2 I2V 14B Dual-Expert MoE (FP8) + LTX-2.3 HD + Uni3C | `1280x720`+ (optional 2x upscale) | ~41.37 GB |

See [docs/HARDWARE_TUNING.md](docs/HARDWARE_TUNING.md) for WDDM headroom rules, step-distillation regimes, and Uni3C/ReCamMaster sizing.

## 24 Built-In Camera Presets

Every built-in preset in [registry/presets.json](registry/presets.json) pairs a verified Wan Camera LoRA with tuned strength bounds, prompt directives, and its exact trained LoRA trigger phrase:

| Category | Built-In Presets |
| :--- | :--- |
| **Push / Pull** | `dolly_push_in` (Dolly Push-In), `dolly_pull_out` (Dolly Pull-Out), `crash_zoom_in` (Crash Zoom In), `vertigo_dolly_zoom` (Dolly Zoom / Vertigo) |
| **Dolly & Track** | `truck_left` (Lateral Track Left), `truck_right` (Lateral Track Right), `pan_left` (Tripod Pan Left), `pan_right` (Tripod Pan Right) |
| **Orbit & Arc** | `orbit_cw_180` (Half Orbit CW), `orbit_ccw_180` (Half Orbit CCW), `orbit_360_hero` (360 Hero Orbit), `low_arc_reveal` (Low-Angle Arc) |
| **Crane & Aerial** | `crane_up_reveal` (Crane Up Reveal), `crane_down_land` (Crane Down Descent), `fpv_dive` (FPV Drone Dive), `overhead_godseye` (Top-Down Pullback) |
| **Handheld & Rig** | `locked_tripod` (Locked Tripod), `handheld_doc` (Documentary Handheld), `snorricam_chest` (Snorricam Body Rig), `follow_behind` (Over-Shoulder Follow) |
| **Stylized & Lens** | `whip_pan_right` (Whip Pan Right), `dutch_tilt_roll` (Dutch Roll Tilt), `bullet_time_freeze` (Bullet-Time Orbit), `rack_focus_push` (Slow Push + Rack Focus) |

Import community `.rigpreset.json` packs or local `.safetensors` LoRAs directly from the Studio UI; see [docs/CUSTOM_LORAS.md](docs/CUSTOM_LORAS.md).

## Installation and Single-Port Launch

End users do not need Node.js installed locally when running RigSlate with the built static frontend (`apps/web/dist`). FastAPI serves the Studio UI, REST API, media streams, and WebSocket events from a single loopback port at `http://127.0.0.1:8420`.

### Linux / macOS

```bash
bash scripts/install.sh
python scripts/rigslate.py start
```

### Windows

```cmd
scripts\install.bat
python scripts\rigslate.py start
```

Open `http://127.0.0.1:8420` in your browser. Pass `--engine comfyui --managed-engine` to `start` when launching with the local ComfyUI engine. If you run from the backend `uv` environment without a global `python`, use `uv run --directory apps/server python ../../scripts/rigslate.py start`.

## Docker Compose (NVIDIA GPU and Zero-GPU Mock)

### NVIDIA GPU Stack

Requires Docker Engine with the NVIDIA Container Toolkit. Runs the isolated GPL-3.0 ComfyUI `engine` container alongside the MIT RigSlate `server` control plane defined in [docker/docker-compose.yml](docker/docker-compose.yml) on `http://127.0.0.1:8420`:

```bash
docker compose -f docker/docker-compose.yml up
```

### Zero-GPU Mock Profile

Explore the full Studio UI, SQLite project management, workflow compiler, and FFmpeg timeline exporter without a GPU:

```bash
docker compose -f docker/docker-compose.yml --profile mock up server-mock
```

## CLI Diagnostics

Generate a redacted local diagnostic report via [scripts/rigslate.py](scripts/rigslate.py) covering OS, NVIDIA GPU/VRAM detection, active tier, FFmpeg/FFprobe availability, disk space, and ComfyUI `/object_info` custom node status:

```bash
python scripts/rigslate.py doctor
```

Pass `--json` for machine-readable output or `--mock` to validate the local environment without a GPU.

## Quick Start (Frontend + Backend Dev Loop)

Terminal 1 (FastAPI control plane in zero-GPU mock mode):

```bash
RIGSLATE_ENGINE=mock uv run --directory apps/server uvicorn rigslate_server.main:app --host 127.0.0.1 --port 8420
```

Terminal 2 (Vite dev server proxying `/api`, `/media`, and `/ws` to `:8420`):

```bash
pnpm --dir apps/web dev
```

Open `http://127.0.0.1:3000`.

## Repository Layout

```text
RigSlate/
  apps/
    web/          React 19 + TypeScript + Vite + Tailwind CSS v4 Studio frontend
    server/       Python 3.11+ FastAPI control plane, SQLite WAL, workflow compiler
  engine/         Parameterized ComfyUI API workflow templates and pinned node manifest
  registry/       57-model ungated Hugging Face lockfile and 24 camera preset manifests
  scripts/        Platform installers, rigslate CLI, and Pinokio recipe
  docker/         NVIDIA GPU and zero-GPU mock Docker Compose stack
  tests/          Unit, mock-engine integration, and CUDA GPU verification suites
  docs/           Operator guides, showcase media, SVG UI assets, and static showcase page
```

## Documentation

<p>
  <a href="docs/LOCAL_DEVELOPMENT.md"><img src="docs/assets/btn-local-dev.svg" alt="Local Dev Guide" height="34" /></a>&nbsp;
  <a href="docs/HARDWARE_TUNING.md"><img src="docs/assets/btn-hardware-tiers.svg" alt="Hardware Tiers" height="34" /></a>&nbsp;
  <a href="docs/CUSTOM_LORAS.md"><img src="docs/assets/btn-custom-loras.svg" alt="Custom LoRAs" height="34" /></a>&nbsp;
  <a href="docs/TROUBLESHOOTING.md"><img src="docs/assets/btn-troubleshooting.svg" alt="Troubleshooting" height="34" /></a>&nbsp;
  <a href="CONTRIBUTING.md"><img src="docs/assets/btn-contributing.svg" alt="Contributing" height="34" /></a>
</p>

| Guide | Scope |
| :--- | :--- |
| [docs/LOCAL_DEVELOPMENT.md](docs/LOCAL_DEVELOPMENT.md) | Prerequisites, zero-GPU mock harness, backend/frontend checks, and Alembic migrations |
| [docs/HARDWARE_TUNING.md](docs/HARDWARE_TUNING.md) | 8 GB / 12 GB / 16 GB / 24 GB+ VRAM profiles, Dual-Expert MoE, LTX-2.3 2-Stage HD, MMAudio, and WDDM tuning |
| [docs/CUSTOM_LORAS.md](docs/CUSTOM_LORAS.md) | Authoring, trigger phrases, SHA-256 verification, and importing `.rigpreset.json` packs |
| [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | `rigslate doctor`, error code recovery, external/LAN ComfyUI, offline checks, and Docker GPU |
| [docs/THIRD_PARTY_LICENSES.md](docs/THIRD_PARTY_LICENSES.md) | MIT process boundary, all 57 open-weight model licenses, and external ComfyUI/FFmpeg notices |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Contribution workflow, quality gates, Conventional Commits, and security rules |

## License

RigSlate application code, server control plane, workflow templates, registry manifests, and scripts are released under the [MIT License](LICENSE). See [docs/THIRD_PARTY_LICENSES.md](docs/THIRD_PARTY_LICENSES.md) for upstream open-weight model licenses and out-of-process runtime dependency notices (ComfyUI and FFmpeg).
