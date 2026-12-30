# ShotCache

![ShotCache: local-first incremental builds for creative media](docs/assets/banner.png)

**Build only the media that changed.**

Use ShotCache for video-as-code, procedural animation, local AI workflows and hybrid media projects. It is not tied to ComfyUI or a particular renderer.

ShotCache is a local-first build tool for creative media and AI
pipelines. Keep your existing generation tools. Define the artifacts they
produce and how they depend on one another; ShotCache reuses verified outputs
and rebuilds only what needs to change.

**Stable release:** [0.3.0](https://github.com/42potatohead/shotcache/releases/tag/v0.3.0) · [PyPI](https://pypi.org/project/shotcache/0.3.0/) · [npm](https://www.npmjs.com/package/shotcache/v/0.3.0).

```sh
python -m pip install shotcache==0.3.0
# Or install the same CLI via npm (requires Python 3.11+ and Node 18+):
npm install -g shotcache@0.3.0
```

Use either installation method, not both globally. The npm package embeds the
verified pure-Python wheel, has no npm dependencies or install scripts, and
runs it directly in isolated Python. [npm launcher details](packages/npm/README.md).

## See it work

![Actual ShotCache 0.3.0 code-animation build results](docs/assets/code-animation-results.png)

Change one scene, not the entire film. A real three-shot CPU animation
built all four stages initially, reused all four unchanged stages on the
next run, and rebuilt only the edited shot and final film after a scene edit.
No AI models or paid API were required.

[Watch the 16-second render proof](docs/assets/quickstart/cache-proof.mp4) ·
[Download the interactive HTML preview](docs/assets/quickstart/preview.html) (open locally) ·
[Try it in Colab](https://colab.research.google.com/github/42potatohead/shotcache/blob/main/examples/notebooks/shotcache-quickstart.ipynb) ·
[View notebook](examples/notebooks/shotcache-quickstart.ipynb).

The [recorded cold](docs/assets/quickstart/cold.json),
[warm](docs/assets/quickstart/warm.json) and [edited](docs/assets/quickstart/edited.json)
reports are from one small CPU run, not a GPU or production speed benchmark.
Colab requires a CPU notebook session; the walkthrough needs no local setup.

<details>
<summary>See the original ten-shot demo (11 stages)</summary>

![Three actual ShotCache demo builds: cold, warm, and edited shot](docs/assets/demo.gif)

This nine-second visualization uses reports from a real run of the installed
0.2.0 wheel. The first build creates 11 artifacts; the warm build reuses all
11; editing shot 04 rebuilds only that shot and the film, with nine cache hits.
The timings are from one local synthetic FFmpeg run, not a GPU benchmark.

[Watch the MP4](docs/assets/demo.mp4) · [Static results](docs/assets/demo-still.png) · [Recorded stage results](docs/assets/demo-data.json) · [Run the demo](#try-it-locally)

</details>

## What's new in 0.3

- **ComfyUI workflow import:** scaffold independent shots from a trusted API export,
  with editable prompt files and seed bindings.
- **External adapters:** integrate trusted executables using a versioned JSON
  staging protocol, with explicit opt-in.
- **Resource-aware parallel builds:** declare per-node CPU and GPU memory
  estimates and set per-build concurrency budgets.
- **Read-only live dashboard:** inspect dependencies, build and cache status,
  timings and resources in a local browser.
- **Verified cache portability and storage budgets:** pack and unpack complete
  objects, preview historical-object eviction and apply it explicitly.

The exact 0.3.0 wheel passed 113 installed-wheel tests, six Linux/Windows CI
jobs, an actual dashboard browser smoke, and a model-free ComfyUI CUDA smoke
on an NVIDIA RTX 3060 Laptop GPU. Hosted speech providers remain experimental
(mock-tested transport only). [Changelog](CHANGELOG.md) · [Agent quickstart and
installable skill](docs/agent-quickstart.md) · [Machine-readable docs index](llms.txt).

## Use it with your production tools

- Keep your own code-driven animation renderer, with one independently cached output per scene. Start with the [video-as-code starter](examples/code-animation/README.md) (no AI models or GPU required). Already have a pipeline? Follow the [one-shot adoption guide](docs/adopting-existing-pipeline.md) to preview and rebuild only the scene you changed.
- Reuse an existing ComfyUI API export with different prompts and seeds per shot.
- Render independent frames from trusted packed Blender scenes.
- Generate and cache local Piper voiceovers or use your own Gemini/ElevenLabs
  API key with explicit paid-network opt-in and no automatic retries.
- Assemble WAV narration and mux it with verified video without regenerating the picture.

See [production integrations](docs/production-integrations.md) for manifest examples,
trust boundaries and tested limitations. The GPU smoke uses model-free nodes, not diffusion inference.

## Hand off a render to another collaborator

Send the project sources and a verified cache bundle rather than asking
someone else to render everything again. The receiver can preview the same
film, edit a scene, and rebuild only the affected results.

In a real test of the installed 0.3.0 wheel, a fresh checkout using the same
Python/FFmpeg toolchain imported a three-shot animation cache:

| Build | Rendered or assembled | Reused |
|---|---:|---:|
| Original project | 4 | 0 |
| Receiver after cache import | 0 | 4 |
| Receiver edits one shot | 2 | 2 |

The two unedited MP4 exports were byte-identical; a deliberately corrupted
bundle was rejected. Transfer source files separately and use matching
inputs and runtime identities. This is explicit cache transfer, not
automatic synchronization or a distributed render farm.

[Try the cache handoff walkthrough](docs/handing-off-a-render-cache.md).

## Import a ComfyUI workflow

Use `shotcache comfy-import workflow.json new-project --runtime local-v1` to generate a manifest from an existing API workflow. [Import guide](docs/production-integrations.md#import-an-api-workflow).

## Parallel builds

```sh
shotcache run --jobs 4 --allow-comfyui --allow-commands
```

The default is sequential. `--jobs N` bounds concurrent ready nodes, and
`--expensive-slots` defaults to one. A node can declare resources alongside
its action and outputs:

```json
"resources": {"cpu": 2, "gpu_mib": 3000}
```

For a measured 6 GiB GPU workload, for example:

```sh
shotcache run --jobs 4 --cpu-slots 4 --gpu-mib 6000 --expensive-slots 2 --allow-comfyui
```

Choose budgets based on actual demand. Unknown GPU-capable actions reserve
the whole declared GPU budget; impossible claims are rejected before work.
Dependencies and same-key deduplication remain in force. The resource limits
are scheduling estimates, not OS/driver enforcement or cross-project quotas.
On failure or Ctrl-C, no further work is scheduled and in-flight work drains
before the project lock is released. See [resource budgets](docs/architecture.md#declared-resource-budgets).

## Try it locally

### One-command demo

Install Python 3.11+ and make sure both `ffmpeg` and `ffprobe` are on PATH
with FFmpeg's H.264 encoder available. In an activated virtual environment, run:

```sh
python -m pip install shotcache==0.3.0
shotcache demo demo-run
```

No repository example scripts, GPU, model downloads, remote services, API
credentials or `--allow-commands` flag are needed. The packaged demo creates
ten original synthetic half-second color clips and a silent five-second
MP4, then compares three actual builds:

| Build | Artifacts built | Cache hits |
|---|---:|---:|
| Cold | 11 | 0 |
| Warm | 0 | 11 |
| Edit one shot | 2 | 9 |

Watch `demo-run/film.mp4`, open `demo-run/report.html` for the final
edited-run report, or inspect `demo-run/demo-summary.json` for all three
runs. The original `initial.json` and final `shotcache.json` manifests
remain available. You can then try editing another color and running
`shotcache run -f demo-run/shotcache.json` yourself. The exported film is an
independent copy; export to a different filename to get subsequent versions.

The directory must not exist and its parent must already exist. Existing
files, directories and destination links are refused; choose a new destination
each time. The demo preserves diagnostic files on failure rather than deleting
the project. Export requires a filesystem supporting hard links for atomic
no-overwrite publication. These timings and cache counts come from actual
synthetic CPU FFmpeg work, not a GPU benchmark. Use
`shotcache demo another-demo --json` for the machine-readable summary.

### Original example from a repository checkout

Python 3.11+; install FFmpeg and ffprobe for the real media demo.
Use a clean virtual environment for the stable release. The core has
no third-party Python runtime dependencies.

```sh
python -m venv .venv
# Activate .venv (Windows: .venv\Scripts\activate; macOS/Linux: source .venv/bin/activate)
# Install the stable release:
python -m pip install shotcache==0.3.0
shotcache --version
# From a checkout of this repository:
python examples/ten-shots/demo.py demo-run
```

The demo creates ten original synthetic color clips, assembles them into a
silent five-second MP4, changes one shot, intentionally fails a later step,
and resumes. A new directory is required, so your existing files won't be
overwritten. Review `demo-run/film.mp4` and the five JSON reports. The synthetic
demo is an engineering proof, not a benchmark of model generation speed.

```sh
shotcache plan -f demo-run/shotcache.json
shotcache run -f demo-run/shotcache.json --allow-commands
shotcache report -f demo-run/shotcache.json
```

The demo uses a small, explicitly trusted Python command to exercise failure
and recovery. Ordinary built-in FFmpeg actions do not require this flag.

## A small pipeline

Create `shotcache.json`:

```json
{
  "version": 1,
  "nodes": {
    "establish": {
      "action": {
        "type": "ffmpeg.color",
        "color": "#164d65",
        "width": 320,
        "height": 180,
        "fps": 24,
        "seconds": 1
      },
      "outputs": {"clip": "establish.mp4"}
    },
    "closing": {
      "action": {
        "type": "ffmpeg.color",
        "color": "#df7546",
        "width": 320,
        "height": 180,
        "fps": 24,
        "seconds": 1
      },
      "outputs": {"clip": "closing.mp4"}
    },
    "film": {
      "needs": ["establish", "closing"],
      "action": {
        "type": "ffmpeg.concat",
        "clips": ["establish:clip", "closing:clip"]
      },
      "outputs": {"video": "film.mp4"}
    }
  }
}
```

```sh
shotcache plan                 # BUILD/HIT/WAIT; reads data, never queues work
shotcache run                  # executes and creates a project-local cache
shotcache run film             # exactly this target plus its prerequisites
shotcache report --json        # actual last-run status, timings, artifact paths
shotcache report --html > run-report.html  # self-contained, shareable snapshot
```

Export the final artifact to a normal file for editing or sharing:

```sh
shotcache export film:video final.mp4
```

Export verifies the current recipe and cached bytes without running commands or
submitting jobs. It requires a cache hit, a new filename in an existing
directory outside the cache, and a filesystem supporting hard links for atomic
no-overwrite publication. The exported copy is independent of the cache.
Modifying a cached artifact directly invalidates that cache object. Changing only the
closing color rebuilds that shot and (when its output changes) the film. The
unchanged establishing shot remains a cache hit.

### Inspect and maintain your cache

```sh
shotcache cache-info             # entries and logical bytes by storage group
shotcache cache-info --json      # includes per-entry counts
shotcache prune-quarantine       # dry run; no deletion
shotcache prune-quarantine --apply
shotcache retention-plan --older-than-days 30
shotcache retention-plan --older-than-days 30 --json
```

Only recognized quarantined corrupt objects are eligible for removal.
Live cache objects (including older recipes), pending remote jobs and
abandoned staging directories are never pruned by this command. Links,
special files and multi-linked files are excluded. Maintenance takes
the same project lock as builds. Export important media before deleting
anything manually.

The `retention-plan` command is **advisory only**. It lists old, complete,
hash-verified historical objects and old staging directories for human review;
it never deletes them and has no `--apply` option. Age means time since the
newest modification in an entry, not its last use. Current manifest keys and
last-run references are kept, including outputs from partial runs. If any
pending receipt exists (including orphaned work), current keys cannot be
resolved, or recovery metadata is missing or unsafe, no candidates are
recommended. Unrecognized or linked files are skipped without following links.
The command locks the project and may hash large artifacts, but runs no actions
and contacts no remote service. Other manifests, future input reversions and
detached child processes are not tracked by this snapshot; a candidate is
**not** a guarantee that deletion is safe.

To see an advisory review using a tiny real FFmpeg pipeline from the local
repository checkout, run `python examples/retention-review/demo.py retention-demo`.
It creates a new synthetic project, simulates old modification times and writes a
JSON plan, preserving every cache object.

### Evict and transfer verified cache objects

```sh
shotcache cache-evict --max-bytes 10000000000 --older-than-days 30
shotcache cache-pack new-cache-bundle
shotcache cache-unpack new-cache-bundle
```

Eviction is a preview unless you explicitly pass `--apply`. Protect every
alternate manifest with `--protect-manifest` and retain important exported
media. Cache packs contain verified complete objects, not pending jobs or
credentials. The destination must be new for packing; unpacking does not
overwrite existing objects. See [cache budgets and portability](docs/architecture.md#explicit-cache-budget-and-portability).
See the tested [cache handoff walkthrough](docs/handing-off-a-render-cache.md)
for transferring and selectively rebuilding a code-driven animation.

### Turn keyframes and footage into compatible film clips

Use `ffmpeg.still` to turn a local PNG/JPEG or a prior generated image into a
silent H.264 clip; use `ffmpeg.normalize` for existing MP4 footage. Both fit
the source into the requested resolution without cropping, pad with black
as needed, convert to square pixels, and set the requested frame rate.

```json
{
  "inputs": {"keyframe": "images/shot04.png"},
  "outputs": {"clip": "shot04.mp4"},
  "action": {
    "type": "ffmpeg.still",
    "source": {"input": "keyframe"},
    "width": 1280,
    "height": 720,
    "fps": 24,
    "seconds": 3
  }
}
```

For an image produced by another node, declare that node in `needs` and use
`"source": {"dependency": "keyframe:image"}`. For MP4 normalization, use
`"type": "ffmpeg.normalize"` with a declared .mp4 source and the same
width/height/fps fields (no seconds field; it keeps the clip's duration to
the requested frame granularity). The picture built-ins deliberately omit audio; use the separate narration
actions or a trusted command for specialized processing.

Concatenation now probes every MP4 via ffprobe and rejects mismatched
dimensions, sample aspect ratios or reported frame rates before writing the
assembly. Normalize inconsistent sources first. These checks are a
conservative metadata preflight, not a complete frame-by-frame VFR analysis.

Run [the mixed-media example](examples/mixed-media/) to see selective rebuilds
with actual still and video sources:

```sh
python examples/mixed-media/demo.py mixed-run
```

### Existing tools as actions

A command can consume declared local files and prior artifacts:

```json
{
  "needs": ["establish"],
  "inputs": {"script": "scripts/process.py", "settings": "settings.json"},
  "outputs": {"result": "processed.mp4"},
  "action": {
    "type": "command",
    "argv": ["python", "{input:script}", "{input:settings}", "{dep:establish:clip}", "{output:result}"],
    "timeout": 300
  }
}
```

Input paths are relative to the manifest directory; output values are simple
filenames. Node and input/output labels are case-insensitive-unique portable
identifiers. References occupy whole argument tokens; no shell, glob expansion,
or string interpolation. Declare all material inputs (including scripts) and
make retries safe. An arbitrary command is powerful and **not sandboxed**: run
only manifests you trust, with `--allow-commands`. Subprocess logs are not
stored by default to reduce accidental credential capture.

### Optional local ComfyUI adapter

Point at a running numeric loopback server using an API-format workflow export.
Use the /api prefix on modern ComfyUI, or omit it for older servers.
This example requires that the workflow already uses saved output node ID
`"9"` and that its models are present on the server:

```json
{
  "version": 1,
  "nodes": {
    "keyframe": {
      "inputs": {"workflow": "keyframe-api.json"},
      "outputs": {"image": "keyframe.png"},
      "action": {
        "type": "comfyui",
        "endpoint": "http://127.0.0.1:8188/api",
        "workflow": "workflow",
        "output_node": "9",
        "runtime": "REPLACE_WITH_YOUR_COMFYUI_NODE_MODEL_VERSION_FINGERPRINT",
        "timeout": 600
      }
    }
  }
}
```

Use `shotcache run --allow-comfyui` to opt in to submitting a trusted local
workflow. The adapter retrieves exactly one saved media file from that output
node; its extension must match the declared output. The workflow's referenced
assets must already exist on the server. Change the runtime identifier when
model files, custom nodes, or server settings change, and keep credentials out
of the manifest. The model-free smoke test checks acknowledged-job recovery; it does not establish diffusion-model or bit-identical cross-device guarantees.

If a submission fails or the process dies, ShotCache **will not automatically
submit again**. When the server previously acknowledged a prompt ID, the
same recipe and runtime pin can be recovered explicitly:

```sh
shotcache run keyframe --allow-comfyui --resume-pending keyframe
```

This polls and downloads the acknowledged job's output without posting a
replacement prompt for that node. The pending marker is retained if collection
fails again. If there is no acknowledged ID, the recipe changed, or the job
was lost from server history, inspect the actual queue/history; only if safe,
use `--retry-ambiguous keyframe --allow-comfyui`. These options are mutually
exclusive per node. Other explicitly selected stages, including prerequisites,
may execute normally. A local workflow can call external providers through
custom nodes; ShotCache cannot prevent that.

Inspect pending receipts without posting another prompt:

```sh
shotcache pending
shotcache pending --check-server   # explicitly query trusted loopback history/queue
shotcache pending --json
```

The default is local-only. When requested, the server check reads history and
queue only for an acknowledged receipt matching the current recipe; it never
submits or cancels a job. A job not found in the snapshot may have completed
between reads, so this is not proof that resubmission is safe.

[Real-server recovery smoke test](examples/comfyui-recovery/) (model-free; GPU test requires an available device).

## Why another build tool?

General tools like Make and DVC already handle dependency scheduling and
caching. ShotCache's intended niche is creative workflows: explicit media
artifacts, lightweight adapters, readable plans, verified results, and safe
handling of expensive or interrupted generation jobs. This prototype is the
starting point, not a reinvention of a mature general-purpose scheduler.

Read [architecture and safety boundaries](docs/architecture.md) for cache
semantics, limitations and security considerations. Review
[contributing](CONTRIBUTING.md) for the workflow.

## Local live dashboard

![Actual ShotCache 0.3 dashboard showing nine cache hits and two rebuilt nodes](docs/assets/dashboard-v0.3.png)

Run `shotcache dashboard -f my-project/shotcache.json` in a separate terminal,
then open the printed loopback URL while a build is running. Inspect the
dependency graph, cache status, latest rebuild reasons, failures and individual
node resources. Filter by action, node or status. The dashboard continuously
refreshes the atomic last-run report. It does not run or cancel jobs, expose
action config or connect to providers. The local session URL contains a random
access token; don't share it or expose the port remotely. Ctrl-C stops serving.

## Roadmap

See [ROADMAP.md](ROADMAP.md) for release milestones, acceptance criteria and
contribution opportunities.

## Tests

```sh
python -m unittest discover -s tests -v
```

The test suite exercises cache invalidation, integrity, failure and process-kill
recovery, path safety, opt-in network behavior, loopback API handling, and real
FFmpeg media. FFmpeg tests skip if ffmpeg or ffprobe are missing; ComfyUI needs
no GPU or external network for its mocked tests.

MIT licensed. See [LICENSE](LICENSE).
