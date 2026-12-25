# Agent E2E

[简体中文](README.zh-CN.md) · [Architecture](docs/architecture.md) · [Engineering](docs/engineering.md) · [Exploration](docs/exploration.md) · [Retrieval](docs/retrieval.md) · [Operations](docs/operations.md)

Skills: [author-e2e](.agents/skills/author-e2e/SKILL.md) · [repair-e2e](.agents/skills/repair-e2e/SKILL.md) · [maintain-e2e](.agents/skills/maintain-e2e/SKILL.md) · [Contributing](CONTRIBUTING.md)

**Agent-driven E2E testing framework for authoring, repairing and unattended maintenance.**

Agent E2E turns an acceptance criterion and a browser exploration into a paired
Python and YAML case. The case runs deterministically in pytest and records
operation evidence. A bounded repair flow can change a locator while preserving
business assertions. Maintenance triages unstable cases, isolates candidate
patches and requires a clean streak before reporting success.

The repository uses a synthetic print shop and loopback services so the complete
workflow is reproducible without an account, a remote test system or a model
key. The public implementation is an intentional abstraction of a larger
enterprise system. The [architecture guide](docs/architecture.md) describes
what is retained, simplified, or private.

## Three workflows and two guarantees

| Workflow | What happens |
| --- | --- |
| Author | Requirement and exploration become a Python/YAML pair checked by AST and YAML contracts; `--verify` feeds bounded failure evidence back. |
| Repair | Failure evidence becomes a diagnosis and a guarded locator candidate checked against a negative control. |
| Maintain | Sharded waves, isolated candidates, suspension of non-script issues and a clean streak before a verified verdict. |

Two guarantees: business assertions are never weakened, and skipped, missing,
mixed, suspended or cleanup-unknown results never become green.

## Contents

- [Three workflows and two guarantees](#three-workflows-and-two-guarantees)
- [Concepts and terms](#concepts-and-terms)
- [The complete flow](#the-complete-flow)
- [Quick start](#quick-start)
- [Repository layout](#repository-layout)
- [Explore and author](#explore-and-author)
- [Run, triage, repair and maintain](#run-triage-repair-and-maintain)
- [What you will see](#what-you-will-see)
- [Observed results](#observed-results)
- [Evidence and boundaries](#evidence-and-boundaries)
- [Design notes and further reading](#design-notes-and-further-reading)
- [Development checks](#development-checks)

## Concepts and terms

- **Case pair**: a same-stem Python test and YAML plan describing one scenario.
  YAML step IDs and `with ui.step(...)` blocks must match in order.
- **Snapshot**: a bounded Playwright CLI observation of the page during
  exploration. Temporary refs and browser state are not copied into tests.
- **AST and YAML contract**: the author validator checks one test function,
  allowed operations, no imports, classes or sleeps, and aligned step IDs.
- **Guard**: an AST diff check that permits only literal locator edits in known
  UI calls. Expected values, control flow and helpers stay outside the whitelist.
- **Negative control**: a candidate repair is also run against a deliberately
  faulty app version and must still fail the expected business check.
- **Knowledge index (RAG)**: cited notes retrieved with BM25, TF-IDF/SVD and RRF,
  optionally fused with an embedding index.
- **Triage**: turning run evidence into a review queue. A fail-then-pass history
  is `unstable`, never green.
- **Wave and clean streak**: one full-suite run is a wave. Maintenance requires
  consecutive clean waves; suspended issues prevent a verified verdict.
- **Variant, drift, bug, intermittent, slow, dropped, pagination and error500**:
  synthetic shop modes used to reproduce UI drift, a faulty total, retry-then-pass,
  a loading overlay race, a dropped search request, pagination row drift and an
  outage. `bench` runs the original and candidate cases against these controls.
- **Exploration agent and hybrid retrieval**: optional offline ports in
  `explore_agent/` and `hybrid.py` that reproduce the bounded state machine and
  the two-route retrieval design without a model key or remote service.

## The complete flow

```text
requirement provider
        ↓
Playwright CLI explore → snapshot and exploration evidence
        ↓
author orchestrator → Python/YAML pair → AST and YAML contracts
        ↓
pytest runner → screenshots, DOM outlines, events and offline report
        ↓
triage and RAG → diagnosis → guarded locator candidate
        ↓
repair verification → negative control → clean maintenance streak
        ↓
Jenkins scheduling and count-only summary
```

The browser runner does not call a model during normal execution. A generation
provider is optional and must be configured through environment variables. URLs
and keys are never stored in source, test data, reports or command examples.

## Quick start

Use Python 3.11 or newer and Chromium.

```sh
python -m venv .venv
python -m pip install -e ".[dev]"
python -m playwright install chromium
agent-e2e run
```

On Linux, add `--with-deps` to the Playwright install command when the image
needs browser packages. The run starts the local shop on a loopback port and
writes an offline `index.html` report.

## Repository layout

```text
.agents/skills/      author-e2e, repair-e2e and maintain-e2e rules
src/agent_e2e/       CLI, author/explore, explore_agent, runner/plugin/evidence,
                     guard/bench, maintenance/shards, aggregate, portal, hybrid,
                     retrieval, report, demo, scenarios, flaky, web
docs/                architecture, engineering, exploration, retrieval, operations
                     (English and zh-CN)
examples/            fake requirement, exploration manifest and curated results/
tests/               unit, browser and integration tests
tools/               local and OpenAI-compatible adapters, CI driver, release check
Jenkinsfile          single-job scheduled maintenance pipeline
Jenkinsfile.parallel sanitized parent fan-out and aggregation example
pyproject.toml       package metadata and tool configuration
```

## Explore and author

Install the separate [Playwright CLI](https://github.com/microsoft/playwright-cli)
for interactive exploration. Use a synthetic or explicitly authorized origin.

```sh
agent-e2e serve --port 4173
agent-e2e explore http://127.0.0.1:4173 --session offer --out artifacts/explore
```

The exploration command creates an isolated session, opens the origin, takes a
snapshot, closes its session and saves `exploration.json`. It does not copy
browser state into a test. The [exploration design](docs/exploration.md)
describes the private state machine (constant context budget, digest compression,
action circuit breaker and completion gate) that sits beyond this bounded session.

With an OpenAI-compatible generation endpoint configured through `AE_GENERATION_URL`,
`AE_GENERATION_MODEL` and an environment-only key, generate and verify a case.

```sh
agent-e2e author "Reapplying PAPER10 keeps the discount at $4.00 and total at $36.00" \
  --snapshot artifacts/explore/exploration.json \
  --db .agent-e2e/knowledge.npz --out cases --verify
```

The author flow retrieves cited passages, asks for one JSON envelope, checks its
AST and YAML contract, writes the pair, and optionally runs Chromium. `author-fake`
uses the same generation endpoint and swaps only the requirement source: it reads
a local Markdown or JSON file (key, title, component, priority and optional test
steps). A requirement with multiple test steps becomes one independent Python/YAML
pair per step (`KEY-01`, `KEY-02`, ...) while keeping one scenario per file and
function and preserving the original requirement key, wording and step index in the
plan. `--writeback` records local `authored`/`automated`/`partial`/`failed` status
with `automated_steps` and `manual_steps`. `--cli-source DIR` appends raw
exploration artifacts under `DIR/cli_source/<KEY>/`; tests never import that folder.
Real tracker write-back stays private.

```sh
agent-e2e author-fake examples/fake-requirement.md --out cases --verify \
  --writeback .agent-e2e/requirement-status.json \
  --snapshot artifacts/explore/exploration.json --cli-source .agent-e2e
```

With `--verify`, a failing run is summarized into bounded failure evidence and
fed back for a rewrite; `--verify-retries` defaults to 1 and is capped at 2.
Requirement-tracker read/write stays private; see
[generation boundaries](docs/architecture.md#generation-boundaries).

The optional exploration agent is an offline port of the bounded state machine:
manifest-driven context, constant-budget message rebuilding, compact page digests,
deterministic bilingual login and terms handling, passive-round circuit breakers,
an anti-hallucination completion gate and handoff files. It uses a deterministic
offline model and an in-process Playwright adapter by default, so no model key or
separate CLI is needed for the loopback demo.

```sh
agent-e2e explore-agent examples/explore-agent/manifest.json --portal \
  --out artifacts/explore-agent
```

The command starts the synthetic loopback portal, signs in with per-process
credentials that never enter prompts or reports, explores the studio workspace and
writes `report.md`, `trace.jsonl` and `cli_source/<KEY>/cli_generated.md`. See
[exploration design](docs/exploration.md) for the state machine and handoff contract.

## Run, triage, repair and maintain

```sh
agent-e2e run cases/test_offer.py --repeat 3
agent-e2e triage artifacts/run-YYYYMMDD-HHMMSS-xxxxxx
agent-e2e seed .agent-e2e/round-1
agent-e2e run .agent-e2e/round-1/test_offer.py --variant drift
agent-e2e guard src/agent_e2e/demo/test_offer.py .agent-e2e/round-1/test_offer.py
agent-e2e bench --candidate .agent-e2e/round-1/test_offer.py
agent-e2e maintain --variant intermittent --db .agent-e2e/knowledge.npz
agent-e2e maintain --suite src/agent_e2e/flaky --variant slow --workers 1 --shards 1 --probe 1
agent-e2e aggregate --collect-root artifacts/demo-103 --out artifacts/aggregate
```

The seed command is for a disposable copy. The original demo case remains
unchanged. Guard permits locator-only edits. The bench includes a changed-button
control and a faulty-price control. A candidate that hides the expected price
failure is rejected. `maintain` keeps every attempt, treats missing or skipped
cases as blocked, checks custom cleanup evidence, and requires three clean waves
by default. Product, interaction, environment and blocked cases are recorded as `suspended`;
verified locator patches still advance while suspended items prevent a verified
verdict. The [failure taxonomy](docs/engineering.md#failure-taxonomy) lists what
is classified and what is intentionally left for review.

`run`, `bench` and `maintain` keep the newest five report folders by default
(`--keep N`), update `<out>/latest/` with a small redirect and `pointer.json`, and
rotate older timestamped folders of the same kind. Run and maintenance reports are
offline HTML with an EN/中文 toggle, an owner filter from the optional YAML
`owner` field, an attempts/retries table and paginated case rows, plus
`execution.md` with plan steps, operations and evidence paths.

The bundled `flaky` suite
shows `locator-review` on the renamed button, `interaction-review` behind the loading
overlay (`slow`), `product-review` on dropped search and pagination drift, and
`execution` on the outage variant. Only `locator-review` is auto-repaired; the
others are suspended and reported.

The hybrid retrieval demo mirrors the local vector plus live full-text design with
a synthetic corpus, reciprocal rank fusion, a page-level fallback for lagging pages
and an optional reranker switch:

```sh
agent-e2e hybrid-search "returns policy within 30 days receipt"
agent-e2e hybrid-eval --out artifacts/hybrid-eval
```

For an authorized Jenkins connection, follow an existing build or explicitly
start one with the [operations guide](docs/operations.md). The client validates
the returned count-only summary and never turns contradictory test evidence
into green. `agent-e2e aggregate` merges run or maintenance folders into one
offline count report; [Jenkinsfile.parallel](Jenkinsfile.parallel) is a sanitized
parent fan-out example that pins a commit, copies child artifacts and calls it.

## What you will see

A successful run prints the report path and writes `summary.md`:

```text
# Passed

Attempts: 1

- PRINT-01 · passed · passed

pytest exits: [0]
```

A failing attempt keeps every operation and the expected/actual values:

```text
# Review required

Attempts: 1

- PRINT-01 · failed · failed
  - receipt / op-008 · check_text at test_offer.py:16 · assertion · evidence: attempt-01/case-001/op-008-after.json

pytest exits: [1]
```

The offline report opens without a server. The first image is the review report
for the deliberate faulty-price control; the second is a converged maintenance
report.

![Offline run report showing a failed total check](docs/report.png)

![Maintenance report with a clean streak and review queue](docs/maintenance.png)

A small sanitized set of real local outputs (report HTML/JSON/summary/execution
log, a failure screenshot and DOM outline, maintenance review, hybrid ablation and
exploration handoff) is in [examples/results](examples/results/README.md).

## Observed results

Local synthetic runs on 2026-12-25 with the bundled demo, Chromium and the active
virtual environment. These are reproducible demo measurements, not private
deployment results.

| Exercise | Observation |
| --- | --- |
| `python -m pytest -q` | 119 tests passed |
| `agent-e2e bench` | 5/5 controls matched: baseline pass, drift failure, candidate pass, 3× repeat pass, faulty-price regression detected |
| 103-case base maintenance (`--baskets 100 --workers 4 --shards 8 --streak 1 --probe 1 --rounds 0`) | 103/103 passed in one wave, 50.64 s; 100 baskets created and 100 cleaned, 103 verified cleanup rows |
| Intermittent maintenance (`--variant intermittent --baskets 1 --streak 2`) | 4 cases, 3 waves, 1 unstable repaired, 60.55 s, verified |
| `agent-e2e hybrid-eval` | vector top-1 0.75 / hit@3 0.875 / MRR 0.812 / fresh page 0; hybrid 0.875 / 0.875 / 0.896 / fresh page 1; hybrid+rerank 0.75 / 0.875 / 0.833 / fresh page 1 |
| `agent-e2e explore-agent ... --portal` | status done, login ok, 5 steps, handoff files written |

The rerank switch is off by default: in this small set it lowered top-1 on an
ambiguous query, matching the design lesson in [retrieval design](docs/retrieval.md).
The curated outputs are under [examples/results](examples/results/README.md).

## Evidence and boundaries

Each operation can include before and after screenshots, a DOM outline, source
location, timing and an append-only event record. Capture is disabled by default
for custom origins. Synthetic input and local artifacts should be used for
experiments. Per-attempt `console.jsonl` and `network.jsonl` keep only levels,
status codes, methods and resource types, never URLs, headers, bodies or console
text. The public report is offline HTML plus JSON/Markdown with EN/中文 switching,
owner filtering, attempts/retries and pagination, `execution.md`, and a local
`latest/` redirect with `--keep` rotation. It does not include video, a remote report
service or a private publisher; `aggregate` merges counts only. See
[reporting boundaries](docs/engineering.md#reporting-boundaries).

The public project keeps these rules executable.

- Page Objects are not part of generated cases; a UI operation reaches a raw
  Playwright locator within at most two file hops (the two-open rule).
- YAML steps and Python steps must stay aligned.
- Business expected values are outside the repair edit whitelist.
- API fixtures own setup and verified cleanup. UI assertions remain browser assertions.
- Every case gets an independent browser context.
- Sleeps cannot be used to mask readiness problems.
- Product, interaction, environment, missing, skipped and cleanup-unknown states block release.
- Locator proposals require a negative control where the built-in exercise provides one.

See [architecture](docs/architecture.md) for the layer model and the mapping from
private capabilities to public abstractions, [engineering notes](docs/engineering.md)
for evidence and privacy details, [retrieval design](docs/retrieval.md) for the
hybrid-retrieval background, and [operations](docs/operations.md) for parallel runs
and Jenkins. The repository is MIT licensed and includes
[security guidance](SECURITY.md) and [contributing guidance](CONTRIBUTING.md).

## Design notes and further reading

| Topic | Document |
| --- | --- |
| Architecture, capability mapping, environment, conventions and CI design | [architecture](docs/architecture.md) |
| Evidence, failure taxonomy and privacy | [engineering](docs/engineering.md) |
| Exploration state machine design | [exploration](docs/exploration.md) |
| Hybrid retrieval and ranking study | [retrieval](docs/retrieval.md) |
| Shards, repair loop and Jenkins | [operations](docs/operations.md) · [中文](docs/operations.zh-CN.md) |

The exploration and retrieval notes describe private designs without private
URLs, data or measurements. Public measurements from a private deployment are
intentionally not published. Chinese documentation covers the README and
operations guide; design notes are English-only.

## Development checks

```sh
ruff check .
ruff format --check .
python -m pytest -q
agent-e2e bench
agent-e2e hybrid-eval --out artifacts/hybrid-eval
python tools/release.py
```

Do not publish run artifacts or modify an external issue from a local workflow.
