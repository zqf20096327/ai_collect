<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/media/hero-en-dark.svg">
    <img alt="LOOM · Shared data infrastructure: one stack for ten verifiable task types" src="docs/media/hero-en.svg" width="100%">
  </picture>
</p>

<p align="center"><strong>LOOM · A general data system for coding tasks in verifiable environments</strong></p>

<p align="center">
  <strong>English</strong> · <a href="README.zh-CN.md" lang="zh-CN">中文</a> &nbsp;|&nbsp; <a href="https://arxiv.org/abs/2612.48987">Paper (arXiv)</a> · <a href="https://github.com/newmoon-ai/repo2env">Repo2Env</a> · <a href="https://huggingface.co/datasets/newmoon-ai/loom">Hugging Face</a> · <a href="https://www.modelscope.cn/datasets/newmoonai/loom-data">ModelScope</a>
</p>

While building multiple Agent data pipelines, we found that most of the workflow is similar and reusable. Building shared data infrastructure and a general evaluation adaptation mechanism is the key to advancing data systems in the Agent era: every improvement to the shared infrastructure lifts synthesis quality across every pipeline at once, and a general adaptation mechanism translates benchmark requirements or target capabilities directly into the data system.

To that end, we propose **LOOM**, a general data system design for verifiable environments that scales out new categories of data pipelines quickly and at low cost on top of shared infrastructure.

Built on our open-source environment builder [Repo2Env](https://github.com/newmoon-ai/repo2env), we construct multi-language Docker images at a median model cost of **USD 0.04** per repository recipe. On the same shared infrastructure, we adapted **10 data pipelines** covering bug fixing, feature development, repository refactoring, dependency and platform migration, test engineering and terminal tasks. They synthesize tasks following benchmark paradigms such as DeepSWE and ProgramBench at a mean DeepSeek V4.1 Flash model cost of **USD 1.51** per delivered task (**USD 1.57** including solver trials, excluding compute and storage).

Part of our DeepSeek-synthesized tasks and trajectories are released on [Hugging Face](https://huggingface.co/datasets/newmoon-ai/loom) and [ModelScope](https://www.modelscope.cn/datasets/newmoonai/loom-data). **We do not filter tasks by model pass rate**, and we encourage the community to improve each pipeline's adapter prompts and checks to synthesize even higher-quality tasks.

<details id="contents">
<summary><strong>Contents</strong></summary>

- [Updates](#updates)
- [Shared infrastructure and task adapters](#shared-infrastructure-and-task-adapters)
  - [Shared infrastructure design](#shared-infrastructure-design)
  - [Ten task types and adapters](#ten-task-types-and-adapters)
- [Inside a task and Harbor replay](#inside-a-task-and-harbor-replay)
- [Quick reproduction](#quick-reproduction)
- [Citation](#citation)
- [Contact](#contact)
- [MIT license](#mit-license)

</details>

<details id="updates">
<summary><strong>Updates</strong></summary>

- **2026/12/30**　Switched code license to MIT, updated the brand hero banner, animated architecture diagram and `gorilla/handlers` workflow video, restructured both READMEs, and synced data mirrors to ModelScope.
- **2026/12/29**　[Code v0.1.0](CHANGELOG.md) adds a bilingual first-run guide describing design convergence, independent replay and [checking the public indexes](docs/STATUS.md#public-indexes).
- **2026/12/26**　Released ten coding task pipelines and the first task data, with results by [task type](docs/data/pipelines.csv) and [language](docs/data/languages.csv).

</details>

## Shared infrastructure and task adapters

This project uses [Repo2Env](https://github.com/newmoon-ai/repo2env) for all verifiable environments. Download the corresponding open-source superset Docker environments from [Hugging Face](https://huggingface.co/datasets/newmoon-ai/repo2env) or [ModelScope](https://www.modelscope.cn/datasets/newmoonai/repo2env-1k).

### Shared infrastructure design

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/system-en-dark.svg">
  <img alt="LOOM 22-second end-to-end workflow animation using gorilla/handlers: a Repo2Env superset environment enters the shared data infrastructure, Author and Reviewer agents run five stages including revision loops, export a standard Harbor package, and adapt upward to ten coding task pipelines." src="docs/media/system-en.svg" width="100%">
</picture>

[Replay animation](docs/media/system-en.svg) · [Still image](docs/media/system-en.svg#still) · [Dark version](docs/media/system-en-dark.svg)

Using the real repository `gorilla/handlers` (`01-bugfix`), the animation walks end to end from a Repo2Env superset image through the two-agent, five-stage shared infrastructure to a standard Harbor task package and upward into the ten coding task pipelines.

- **Two agents drive a five-stage closed loop**: The Author and Reviewer agents keep separate sessions and move through **Intake → Design review → Package → Verify → Sign off**. Design flaws return to design review; any change to instructions, tests or the environment bumps the version, re-freezes the archive and re-runs verification until both agents sign off (`READY`).
- **Shared data infrastructure**: Every task type reuses the same scheduler and state machine (`loomd.py`), container and role isolation, control and cheat-arm gates (reference scores 1, empty and cheat arms cannot reach full score), offline Harbor execution with fresh-container same-submission replay, repository deduplication and receiver rechecks.
- **Evaluation adaptation mechanism**: Each task type plugs in through its own adapter directory. [`ADAPTER.toml`](adapters) declares the task type, scoring mode and gate settings, and [`lanes.json`](tools/workspace/lanes.json) defines visible inputs and authoring rules, so adding a task type or matching a benchmark paradigm requires no changes to the underlying engine.

### Ten task types and adapters

The table below combines each pipeline's adapter configuration, rules, grading checks and counts from the [2026/12/26 snapshot](docs/STATUS.md) (see [results by task type](docs/data/pipelines.csv) and [results by language](docs/data/languages.csv)):

| Type | Adapter | Requirements and what grading verifies | Scoring | Tasks | Share |
| --- | --- | --- | --- | ---: | ---: |
| 01 Bug fix | [`01-bugfix`](adapters/01-bugfix/ADAPTER.toml) | [Rules](tools/workspace/lanes.json#L2-L5) · Reproduce the fault, verify the fix and check for regressions. | `binary` | 103 | 6.4% |
| 02 Feature | [`02-feature`](adapters/02-feature/ADAPTER.toml) | [Rules](tools/workspace/lanes.json#L6-L9) · Exercise the public API, error handling and compatibility with existing callers. | `binary` | 245 | 15.1% |
| 03 Terminal | [`03-terminal`](adapters/03-terminal/ADAPTER.toml) | [Rules](tools/workspace/lanes.json#L10-L13) · Restore the files in a fresh environment and inspect the artifacts and final state. | `binary` | 244 | 15.1% |
| 04 Program rebuild | [`04-program-rebuild`](adapters/04-program-rebuild/ADAPTER.toml) | [Rules](tools/workspace/lanes.json#L14-L17) · Remove the original executable, compile the submission and compare its behavior. | `ratio` | 116 | 7.2% |
| 05 Spec to repo | [`05-spec-to-repo`](adapters/05-spec-to-repo/ADAPTER.toml) | [Rules](tools/workspace/lanes.json#L18-L21) · Install, import or link the new implementation from a separate client and exercise the public contract. | `ratio` | 164 | 10.1% |
| 06 Refactoring | [`06-refactor`](adapters/06-refactor/ADAPTER.toml) | [Rules](tools/workspace/lanes.json#L22-L25) · Verify the new dependency boundary and confirm existing client behavior. | `binary` | 191 | 11.8% |
| 07 Migration | [`07-migration`](adapters/07-migration/ADAPTER.toml) | [Rules](tools/workspace/lanes.json#L26-L29) · Remove the old dependency, rebuild and compare results on the same inputs. | `binary` | 138 | 8.5% |
| 08 CI gates | [`08-ci-gates`](adapters/08-ci-gates/ADAPTER.toml) | [Rules](tools/workspace/lanes.json#L30-L33) · Run valid and faulty changes through the submitted checks and inspect decisions and reports. | `binary` | 130 | 8.0% |
| 09 Test engineering | [`09-test-eng`](adapters/09-test-eng/ADAPTER.toml) | [Rules](tools/workspace/lanes.json#L34-L37) · Run the submitted suite against fixed variants to accept equivalent behavior and detect faults. | `binary` | 174 | 10.7% |
| 10 Env and build | [`10-env-build`](adapters/10-env-build/ADAPTER.toml) | [Rules](tools/workspace/lanes.json#L38-L41) · Build in clean copies and use the resulting artifact from a downstream application. | `binary` | 115 | 7.1% |
| **Total** | **10 pipelines** | **542 source repositories** | — | **1,620** | **100.0%** |

`ratio` (04 Program rebuild, 05 Spec to repo) awards the fraction of passing checks; `binary` (the other eight) requires every check to pass for a score of 1. Both modes retain per-check outcomes (see [scoring implementation](tools/workspace/lanes.py) and [methods and limits](docs/STATUS.md)).

<details>
<summary>Browse task counts by language</summary>

Go 352, Ruby 294, Python 287, Rust 220, C 164, C++ 152, PHP 49, JavaScript 40, Java 36, C# 25, plus 1 task labeled `native`. See [`docs/data/languages.csv`](docs/data/languages.csv).

</details>

[↑ Back to contents](#contents)

## Inside a task and Harbor replay

Each task ships in the standard Harbor directory layout for one-command rollout and independent verifier grading. The tree expands both archives for illustration; both stay intact on disk:

~~~text
<task-id>/
├── README.md                      How to load, rebuild and replay
├── task.json                      Source, version, image ID and control scores
├── SHA256SUMS                     Checksums for both archives and every run
├── task.tar                       Harbor task archive
│   └── pkg/                       Single archive root
│       ├── task.toml              Runtime limits, grading settings and image tag
│       ├── instruction.md         Instructions shown to the solver
│       ├── environment/           Docker build context
│       │   ├── Dockerfile         Rebuild from the pinned base
│       │   └── workspace/         Initial contents of /workspace
│       ├── tests/                 Private checks used after submission
│       │   ├── test.sh            Verifier entry point
│       │   ├── judge.py           Run checks and report results (template)
│       │   ├── checks.py          Task-specific checks (template)
│       │   └── hidden/            Private inputs and expectations, if needed
│       ├── solution/              Reference solution
│       │   └── solve.sh           Apply the reference solution
│       └── LICENSE.md             Provenance, attribution and licenses
├── image.tar.gz                   Starting image for docker load
└── rollout/                       One directory per independent attempt
    ├── run-001/                   First run
    │   ├── session.jsonl          Native Claude Code session log
    │   ├── subagents/             Separate JSONL files when subagents ran
    │   ├── submission.tar.gz      Captured submission
    │   │   ├── manifest.json      Trial ID, task digest and path mapping
    │   │   └── files/             Numbered entries in the manifest
    │   │       └── 0/             Snapshot of /workspace at submission
    │   └── verify.json            Per-check results, score and replay
    ├── run-002/                   Additional runs when available
    ├── run-003/                   Session, submission and score for each run
    ├── run-004/
    └── run-005/
~~~

The starting point and the answer are stored separately. Use `docker load` on `image.tar.gz` to restore the starting image, or rebuild it from `pkg/environment/` in `task.tar`. For replay, restore the submitted files according to the manifest in `submission.tar.gz`. The solver sees only `instruction.md` and the isolated starting `/workspace`; `pkg/tests/`, `pkg/solution/` and previous runs stay out of reach.

**One-command Harbor rollout and verifier replay**:

~~~sh
# 1. Load the starting image and unpack the Harbor task archive
docker load -i <task-id>/image.tar.gz
tar -xf <task-id>/task.tar -C /tmp/loom-task

# 2. Run Harbor rollout and grading for your chosen agent
harbor run -p /tmp/loom-task/pkg -a <agent>

# 3. Without calling a model, re-verify the saved submission, reference (1) and empty control (0)
python3 -IB tools/p19_receive.py <task-id>/task.tar --public --roundtrip --verify-delivery --proof /tmp/loom-proof
~~~

See the [delivery and receiver specification](docs/RELEASE.md) for full validation rules.

[↑ Back to contents](#contents)

## Quick reproduction

The steps below go from a Repo2Env superset image to configuring synthesis agents and exporting a task package end to end. To test packaging and grading offline without Docker or API keys, run `python3 -IB examples/quickstart/demo.py runs/encoding`.

### 1. Get a Repo2Env superset environment

Download a repository's five-file environment bundle (including `image.tar.gz`, `Dockerfile` and `HANDBOOK.md`) from [Repo2Env · Hugging Face](https://huggingface.co/datasets/newmoon-ai/repo2env) or [Repo2Env · ModelScope](https://www.modelscope.cn/datasets/newmoonai/repo2env-1k), place it under `$LOOM_ROOT/superset/<repo_id>/`, and register the intake metadata using your station importer.

### 2. Stage the engine and configure the agent API

On a Linux amd64 host (Python 3.11+, Docker BuildKit, Compose v2, Harbor 0.23.0), clone the repo and stage the engine:

~~~sh
git clone --branch v0.1.0 --depth 1 https://github.com/newmoon-ai/loom.git
cd loom
python3 -m venv .venv && . .venv/bin/activate
python -m pip install -r requirements.txt
python3 -IB tools/p19_stage.py "$LOOM_ROOT/engine"
~~~

Copy [`core/loom.env.example`](core/loom.env.example) to `$LOOM_ROOT/loom.env`, and configure an OpenAI- or Anthropic-compatible model endpoint plus the target task adapter:

~~~sh
LOOM_ROOT=/path/to/campaign
LOOM_CORE=$LOOM_ROOT/engine/core
LOOM_ADAPTER=$LOOM_ROOT/engine/adapters/01-bugfix   # replace with any 01–10 adapter

LOOM_MODEL=${LOOM_MODEL:-<model-id>}
LOOM_MODEL_URL=${LOOM_MODEL_URL:-https://api.example.com/v1}
LOOM_MODEL_KEY=${LOOM_MODEL_KEY:-<api-key>}
LOOM_CLI=$LOOM_ROOT/bin/claude                      # agent harness (Claude Code CLI)
LOOM_DOCKER_HOST=unix:///var/run/docker-loom.sock
~~~

### 3. From superset Docker to an exported task

Load the superset image, initialize a line for the repository and start the scheduler. The engine runs two-agent design review, package freezing, control and anti-cheat gates, offline Harbor solving and same-submission replay until both agents sign `READY`, then exports the delivery package:

~~~sh
# Load the superset Docker image and open a task line
bash "$LOOM_CORE/tools/load_superset.sh" <repo_id>
bash "$LOOM_CORE/tools/new_line.sh" <repo_id>

# Run the scheduler until the line reaches READY
. "$LOOM_CORE/tools/env.sh"
python3 -IB "$LOOM_CORE/tools/loomd.py" --max-agents 4

# Export the complete package with task.tar, image.tar.gz, rollout/ and SHA256SUMS
python3 -IB tools/p19_delivery.py export "$SIGNED_DIR" \
  --receipt "$RECEIPT" --output-root "$DIST_DIR" --proof "$PROOF_DIR"
~~~

See [setup instructions](docs/SETUP.md) and [station deployment](docs/P19-WORKSPACE.md#部署) for role isolation, offline base verification and multi-line operation.

[↑ Back to contents](#contents)

## Citation

If LOOM helps your research, please cite our [technical report](https://arxiv.org/abs/2612.48987) and [software](CITATION.cff):

~~~bibtex
@misc{zeng2026loom,
  author        = {Weijun Zeng and Jiani Li},
  title         = {{LOOM}: A General-Purpose Data System Design for Pushing Verifiable Environments to the Capability Frontier},
  year          = {2026},
  eprint        = {2612.48987},
  archivePrefix = {arXiv},
  primaryClass  = {cs.SE},
  url           = {https://arxiv.org/abs/2612.48987}
}
~~~

## Contact

For collaboration, data questions or feedback, reach **NewMoon AI** at:

- Email: <hello@newmoonai.org>
- Website: <https://newmoonai.org>
- GitHub: <https://github.com/newmoon-ai>
- Hugging Face: <https://huggingface.co/newmoon-ai>
- X: [@newmoon_ai](https://x.com/newmoon_ai)

## MIT license

LOOM code uses the [MIT license](LICENSE). Upstream code, dependencies, container images, recorded model outputs and brand artwork keep their own terms.

[↑ Back to contents](#contents)
