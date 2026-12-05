![ForMesh3D: AI-powered 3D asset studio](assets/banner.png)

<h1 align="center">ForMesh3D</h1>

<p align="center">
  <strong>ForMesh3D</strong> brings production-grade AI 3D pipelines and practical mesh tools together in one self-hosted studio. Turn a reference image into a clean, game-ready 3D asset with <strong>quad/triangle retopology, UV unwrapping, PBR texturing, semantic segmentation, auto-rigging, and motion synthesis</strong>, backed by a FastAPI scheduler, isolated model adapters, SQLite persistence, and a Three.js viewport. Run it on your own Linux workstation or GPU server and install only the checkpoints you need.
</p>

<p align="center">
  <img alt="Version 1.0.0" src="https://img.shields.io/badge/Version-1.0.0-503BE3?style=for-the-badge&labelColor=181818" />
</p>

<p align="center">
  <img alt="Next.js 16" src="https://img.shields.io/badge/Next.js-16-181818?logo=next.js&logoColor=F5C542" />
  <img alt="React 19" src="https://img.shields.io/badge/React-19-181818?logo=react&logoColor=F5C542" />
  <img alt="TypeScript 6" src="https://img.shields.io/badge/TypeScript-6-181818?logo=typescript&logoColor=F5C542" />
  <img alt="FastAPI" src="https://img.shields.io/badge/API-FastAPI-181818?logo=fastapi&logoColor=F5C542" />
  <img alt="Python 3.10" src="https://img.shields.io/badge/Python-3.10-181818?logo=python&logoColor=F5C542" />
</p>

## Enabled model lineup

The canonical model list lives in `backend/config/models.yaml`. Enabled by default:

| Workflow | Enabled models |
|---|---|
| Image to raw mesh | Hunyuan3D 2.1 Shape, Hunyuan3D 2.0 Mini Turbo, TripoSR, TripoSG, TRELLIS |
| Image to textured mesh | Stable Fast 3D |
| Image-guided texture painting | Hunyuan3D Paint 2.1, Hunyuan3D Paint 2.0, TripoSR Paint, TRELLIS Paint |
| Retopology | TriFlow |
| UV unwrapping | PartUV |
| Segmentation | PartField |
| Auto-rigging | SkinTokens, UniRig |
| Text to motion | ARDY |

- **Temporarily unstable:** Direct3D-S2 stays in the repo but is disabled in `models.yaml` while its full inference, refiner, and VAE-to-mesh path is unreliable.
- **Disabled and retained:** Pixal3D, TRELLIS.2, TaoFlowForge, TRELLIS.2 Paint, and TRELLIS Text Paint are hidden from selection. Having a model configured does not mean its weights are downloaded or validated on your GPU.

## Features

<p align="center">
  <img alt="Generate" src="https://img.shields.io/badge/GENERATE-F5C542?style=flat-square&labelColor=181818" />
  <img alt="3D viewport" src="https://img.shields.io/badge/3D%20VIEWPORT-9A9A9A?style=flat-square&labelColor=181818" />
  <img alt="PBR tools" src="https://img.shields.io/badge/PBR%20TOOLS-F5C542?style=flat-square&labelColor=181818" />
  <img alt="Workspace" src="https://img.shields.io/badge/WORKSPACE-6B6D75?style=flat-square&labelColor=181818" />
</p>

<p align="center">
  <img src="assets/workspace-screenshot-1.png" alt="ForMesh3D workspace with 3D viewport and tool panels" width="100%" />
</p>

| Feature | What it provides |
|---|---|
| **Generate Panel** | Upload a reference image or mesh, pick an enabled model, tune parameters, and queue jobs. |
| **Model-aware controls** | Advanced settings load dynamically from `models.yaml` (resolutions, sampler steps, toggles) with no hardcoded UI. |
| **Interactive 3D viewport** | Inspect OBJ, GLB/GLTF, FBX, STL, and PLY meshes in Three.js with quad wireframes, 7 shading modes, camera triad, and mesh stats. |
| **Texture & PBR tools** | Generate or paint image-guided textures and PBR maps directly onto workspace meshes. |
| **Mesh processing** | Run TriFlow retopology, PartUV unwrapping, and PartField segmentation from dedicated panels. |
| **Character workflow** | Auto-rig characters with SkinTokens or UniRig, generate motion with ARDY, preview clips live, and export animated GLBs. |
| **Workspace assets** | Organize base and derived meshes per workspace, switch active assets, and share direct workspace URLs. |
| **Tool Results** | Browse source-scoped Retopology, Rigging, Segment, and Texture outputs in a lazy-loaded rail with one-click load and download. |
| **Export** | Export single meshes (`GLB`, `OBJ`, `STL`, `PLY`, `FBX`) with custom names, or download selected categories as a `.tar.gz` archive. |
| **Jobs, logs & resources** | Watch queued/running jobs, live server logs, and GPU/VRAM usage right in the studio. |
| **Persistent storage** | Save workspace metadata, asset lineage, operations, and job history in backend SQLite instead of browser storage. |

The layout takes inspiration from focused 3D tools like Tripo AI (clean tool rail, contextual panels, central viewport), with no affiliation.

## How it works

~~~mermaid
flowchart TD
    USER["User"] --> STUDIO["Next.js Studio"]
    STUDIO --> CLIENT["Typed API client"]
    CLIENT --> API["FastAPI /api/v1"]
    API --> REGISTRY["Model manifest<br/>models.yaml"]
    API --> SCHEDULER["Scheduler and job queue"]
    SCHEDULER --> FACTORY["Model factory"]
    FACTORY --> ADAPTER["Model adapter<br/>isolated execution"]
    ADAPTER --> UPSTREAM["Upstream pipeline<br/>+ local checkpoints"]
    UPSTREAM --> OUTPUT["Generated mesh or tool output"]
    OUTPUT --> STORAGE["Workspace storage"]
    STORAGE --> DB[("SQLite state")]
    DB --> API
    STORAGE --> API
    API --> CLIENT
    CLIENT --> STUDIO
~~~

### Runtime modes

- **Single-worker:** `backend/api/main_singleworker.py` runs the API and scheduler together.
- **Multi-worker:** `backend/api/main_multiworker.py` coordinates jobs over Redis with a separate scheduler worker.
- **Viewport:** Meshes render locally in the browser with Three.js (no server-side WebSocket/WebRTC streaming).

## Quick start

### Requirements

- Linux workstation or server with Python 3.10
- Node.js, npm, or Bun (frontend package manager)
- Git with submodule support
- NVIDIA GPU + compatible CUDA/PyTorch setup for GPU inference, plus disk space for checkpoints and assets

### Install & start

~~~bash
git clone --recurse-submodules https://github.com/Silentzx2/ForMesh3D.git
cd ForMesh3D
bun install --frozen-lockfile
bash scripts/setup.sh       # or: bash scripts/setup.sh --cpu (CPU-only dev setup)
bash scripts/start.sh
~~~

CPU mode does not enable GPU-only models. Download checkpoints only for the models you plan to run; `models.yaml` does not fetch weights automatically.

### Docker build & setup

Portable all-in-one image (Redis, Scheduler, FastAPI `7842`, Next.js `3000`). The container stays idle; you start/stop services manually from a terminal inside it.

**Fresh Ubuntu GPU host setup (one-time):** Make sure `nvidia-smi` and Docker (`docker compose version`) work on your host, install the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html), then configure Docker for GPU access:

~~~bash
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
~~~

Build, verify GPU, and run ForMesh3D:

~~~bash
git clone --recurse-submodules https://github.com/Silentzx2/ForMesh3D.git   # plain `git clone` also works (submodule is fetched during build)
cd ForMesh3D
docker compose up -d --build            # or: docker build -t formash3d:latest .
docker exec formash3d nvidia-smi        # verify GPU inside the container
docker exec -it formash3d bash          # open a terminal inside the container
nano .env                               # paste your API keys (e.g. HF_TOKEN, OPENAI_API_KEY, P3D_API_KEY); .env is pre-created as a demo file from .env.example
bash backend/scripts/download_models.sh # one-time: weights go to the persistent formesh3d_pretrained volume
bash scripts/start.sh                   # start Redis + backend + frontend
bash scripts/stop.sh                    # stop everything
~~~

Plain `docker run` equivalent:

~~~bash
docker run -d --init --gpus all --shm-size=8g --name formash3d -p 3000:3000 -p 7842:7842 \
  -v formesh3d_storage:/app/backend/storage -v formesh3d_pretrained:/app/backend/pretrained \
  -v formesh3d_cache:/root/.cache formash3d:latest
~~~

The image is built in GPU mode by default (`--build-arg SETUP_COMPUTE_FLAG=cpu` for a CPU-only image). Requires the NVIDIA Container Toolkit for GPU inference. Do not set `CUDA_VISIBLE_DEVICES=all` (invalid); `scripts/start.sh` detects GPUs itself. For RunPod deployments, use `Dockerfile.runpod`.

| Service | Local URL |
|---|---|
| Studio | http://localhost:3000 |
| FastAPI | http://localhost:7842 |
| Swagger UI | http://localhost:7842/docs |
| OpenAPI schema | http://localhost:7842/openapi.json |

## Project structure

~~~text
ForMesh3D/
├── app/                       # Next.js routes and application shell
├── components/                # Shared UI primitives and providers
├── features/workspace/        # Workspace panels, viewer, state and tools
├── services/                  # Typed frontend API clients and persistence
├── backend/
│   ├── adapters/              # Model-specific inference adapters
│   ├── api/                   # FastAPI entrypoints and routers
│   ├── config/models.yaml     # Canonical model manifest
│   ├── core/scheduler/        # Queue, workers, model factory and DB
│   ├── services/              # Backend domain services
│   ├── storage/               # Runtime workspace data and SQLite DB
│   └── thirdparty/            # Pinned upstream source submodule
├── patcher/                   # GPU Doctor and worker-scoped model patches
├── scripts/                   # Setup, start, stop and validation scripts
├── Docs/                      # Maintained project documentation
└── assets/                    # README banner and screenshots
~~~

## Development and verification

Frontend checks (mirrored by `.github/workflows/frontend-ci.yml`):

~~~bash
bun install --frozen-lockfile
bun run test
bun run lint
bun test
bun run build
~~~

Backend checks live in `.github/workflows/backend-runtime-ci.yml` (Python compilation, adapter/workspace/motion contract tests, shell syntax checks, and resolver tests). Note that CI checks do not test full GPU inference, output quality, or speed, which require local weights and a compatible GPU.

## Documentation

- [Architecture](Docs/ARCHITECTURE.md): system boundaries and execution flow.
- [API route guide](Docs/api-documentation.md): route groups and compatibility notes.
- [UI design system](Docs/DESIGN.md): workspace layout and interaction rules.
- [Product requirements](Docs/PRD.md): product scope and supported workflows.
- [Decisions](Docs/DECISIONS.md): current architecture decisions.
- [Changelog](Docs/CHANGELOG.md): recent implementation changes.
- [Project memory](Docs/MEMORY.md): concise current implementation facts.
- [Task tracker](Docs/TASKS.md): active limitations and follow-up work.
- [Contributing](CONTRIBUTING.md) and [agent rules](AGENTS.md).

ForMesh3D is a personal self-hosted project. When docs and runtime disagree, trust the current code, `backend/config/models.yaml`, and the live OpenAPI schema.
