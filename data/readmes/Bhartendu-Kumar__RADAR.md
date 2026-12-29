# RADAR Calibration

**RADAR** is **R**epair, **A**dopt, and **D**iagnose **A**fter
**R**ecalibration: a provider-neutral framework for confidence reliability
under distribution shift.

This repository is the public, data-first reference implementation of the
RADAR method from *Are You Sure Your LLM Is Sure? Repairing and Auditing
Confidence*. It turns the paper's three stages into one reproducible workflow:

1. **Repair** a scalar confidence score. Probe-Anchored Isotonic Calibration
   (PAIC) fits a monotone map to correctness-probe predictions on unlabeled
   target prompts.
2. **Adopt** only a repair supported by held-out target labels. The paired
   betting test controls false adoption for a fixed candidate family under its
   declared assumptions.
3. **Diagnose after recalibration** with a feature-aware, prompt-clustered
   kernel audit that respects dependence among answers to the same prompt.
4. **Certify an optional review policy** on a fresh labeled role. A fixed
   threshold family receives simultaneous finite-sample policy-loss evidence;
   RADAR returns no policy when none is certified.

The statistical core does not call an LLM provider, inspect cloud settings,
download models, or require a GPU. Users can supply ordinary CSV or Parquet
tables directly. An optional, explicit `radar collect` layer can also create those tables through native Azure
OpenAI, Anthropic, Gemini, Vertex AI, and Bedrock APIs; maintained
OpenAI-compatible hosted and GPU-server presets; or local Hugging Face
Transformers models without coupling provider code to the RADAR method.

> **Release status:** `0.6.0` adds explicit deployment classes and
> air-gapped/private-cluster support across local models, GPU servers,
> Kubernetes, managed endpoints, and public APIs. The software is suitable
> for research and evaluation, not a safety certification system.

## Install

Install the immutable release wheel directly from GitHub:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install \
  "radar-calibration @ https://github.com/Bhartendu-Kumar/RADAR/releases/download/v0.6.0/radar_calibration-0.6.0-py3-none-any.whl"
```

Parquet support is optional:

```bash
python -m pip install \
  "radar-calibration[parquet] @ https://github.com/Bhartendu-Kumar/RADAR/releases/download/v0.6.0/radar_calibration-0.6.0-py3-none-any.whl"
```

Inference integrations are separate optional dependencies:

```bash
# All hosted/native API integrations
python -m pip install \
  "radar-calibration[providers] @ https://github.com/Bhartendu-Kumar/RADAR/releases/download/v0.6.0/radar_calibration-0.6.0-py3-none-any.whl"

# Local Hugging Face causal language models
python -m pip install \
  "radar-calibration[transformers] @ https://github.com/Bhartendu-Kumar/RADAR/releases/download/v0.6.0/radar_calibration-0.6.0-py3-none-any.whl"

# Show built-in providers, credential sources, and signal capabilities
radar providers --format table
radar providers --deployment self_hosted --format table
```

For an editable development checkout, use
`python -m pip install -e '.[dev,parquet]'`.

## Five-minute offline demo

Run the complete RADAR method without credentials, network access, or a
repository checkout:

```bash
radar demo radar-demo
```

This creates deterministic synthetic prompt-disjoint role data, validates and
runs repair/adoption/diagnosis, and writes private artifacts under
`radar-demo/run/`. For a smaller smoke test, add `--quick`.

Before using a real pipeline or collection configuration, run the offline
preflight:

```bash
radar doctor path/to/radar.yaml
radar doctor path/to/collect.yaml --format json
```

The doctor checks strict configuration, input schemas, prompt separation,
optional dependencies, named credential sources, unresolved template values,
and no-overwrite destinations. It never contacts a provider. See the
[installed-wheel quickstart](docs/quickstart.md) for the complete first-run
path.

## Collect model confidence and features

`radar collect` is the only command that performs model inference. It reads
strict JSONL prompts and writes a private (`0600` on POSIX), no-overwrite CSV
containing `prompt_id`, `answer_id`, a scalar `score`, and fixed numeric
features:

```bash
export OPENAI_API_KEY='...'
radar collect examples/inference/openai-compatible.yaml
```

Every collection uses a private append-safe checkpoint. Interrupted work can
resume only when the package version, configuration hash, exact prompt-file
hash, and collection shape match:

```bash
radar collect examples/inference/openai-compatible.yaml --resume
```

Successful collection atomically publishes the CSV plus a private manifest
with input/output digests and sanitized generation provenance, then removes
the checkpoint unless `--keep-checkpoint` is explicit. Response retention is
opt-in; public examples keep it disabled.

Native adapters cover Azure OpenAI, Anthropic, Gemini, Vertex AI, Bedrock,
SageMaker, Azure ML online endpoints, and Vertex custom endpoints.
Presets cover OpenAI, OpenRouter, Together, Fireworks, Groq, DeepSeek,
Mistral, xAI, Cerebras, SambaNova, NVIDIA NIM, Hugging Face Inference
Providers and endpoints, Perplexity, Cohere, RunPod, Modal, Baseten,
CoreWeave, Databricks, Azure AI Foundry, Cloudflare Workers AI, Snowflake
Cortex, BentoML, Lambda-hosted vLLM, vLLM, SGLang, TGI, Ollama, LM Studio,
llama.cpp, LocalAI, TensorRT-LLM, Ray Serve, KServe, and LiteLLM. Arbitrary
private deployments, including self-hosted NVIDIA NIM and MLX-LM, work through
an explicit OpenAI-compatible base URL and environment-backed authentication
headers.

Deployment coverage is protocol-oriented: in-process local models; local,
containerized, VM, and multi-GPU servers; private Kubernetes services;
managed cloud endpoints; public APIs; and OpenAI-compatible gateways all feed
the same collection contract. Air-gapped use works with pre-staged local
Transformers files or an internal compatible server. Non-local cleartext HTTP
requires an explicit credential-free opt-in; internal TLS remains preferred.

Token-logprob collection is enabled only where the provider/model supports it.
Else, RADAR accepts strict-JSON verbalized confidence. Local Transformers adds
full-vocabulary token statistics and deterministic projected hidden-state
features; model downloads are disabled by default.

API keys are read only from configured environment variables at request time;
Vertex can use Google ADC and Bedrock uses the standard AWS credential chain.
Secrets are never accepted as YAML values, written to output, or retained in
manifests. Custom backends and score/feature extractors implement public Python
protocols; YAML never imports executable plugins.

See [inference integrations](docs/inference-integrations.md) and the
[collection examples](examples/inference/README.md). Python applications can
use `radar.collect(path)` or `await radar.collect_async(path)` with the same
strict configuration and typed `CollectionResult`.

## Run the complete workflow

The bundled example is synthetic and mirrors the paper's motivating setting:
a score can be calibrated on average while a feature-defined error family
remains hidden.

```bash
python examples/toy_shift/generate.py
radar validate examples/toy_shift/radar.yaml
radar run examples/toy_shift/radar.yaml
```

The run writes a private-by-default artifact directory containing:

```text
run/
├── manifest.json
├── integrity.json
├── summary.json
├── models/
│   ├── probe.json
│   ├── repair.json
│   └── selected.json
└── reports/
    ├── adoption.json
    ├── calibration.json
    ├── decisions.json
    ├── diagnosis.json
    ├── policy.json          # when policy certification is configured
    └── drift.json
```

No raw rows, prompt IDs, host paths, environment variables, hardware details,
or credentials are copied into run artifacts. Input files are represented only
by their SHA-256 digest and byte size.

Verify every file, schema, model, permission, and digest before consuming a
run, or compare two verified runs without treating deltas as tests:

```bash
radar verify run/
radar compare previous-run/ current-run/
```

## Calibrate or recalibrate without the full workflow

Fit PAIC from target-population `score`, `probe`, and `prompt_id` columns:

```bash
radar fit target_unlabeled.csv paic.json --method paic
radar apply paic.json new_answers.csv recalibrated.csv
```

Fit a supervised map by replacing `--method paic` with `isotonic`, `platt`, or
`temperature`. Supervised methods use the `label` column by default.

The Python API exposes the same components:

```python
from radar import PAICCalibrator, RadarDataset

data = RadarDataset.from_arrays(
    prompt_ids=["p1", "p1", "p2", "p2"],
    scores=[0.8, 0.6, 0.9, 0.7],
    probe_predictions=[0.7, 0.4, 0.8, 0.5],
)

model = PAICCalibrator().fit(
    data.scores,
    data.require_probe(),
    prompt_ids=data.prompt_ids,
)
recalibrated = model.predict([0.75, 0.85])
```

All model files are validated JSON. RADAR deliberately does not load pickle,
joblib, Python plugins, or executable configuration.

## Data roles

The full workflow keeps prompts disjoint across roles:

| Role | Required fields | Labels used? | Purpose |
|---|---|---:|---|
| `probe_train` | prompt ID, label, numeric features | Yes | Fit the optional built-in correctness probe |
| `repair` | prompt ID, score, probe or numeric features | No for PAIC | Fit the target-population scalar repair |
| `adoption` | prompt ID, score, label | Yes | Certify or reject deployment of the frozen repair |
| `policy` | prompt ID, score, label | Yes | Optionally certify fixed review thresholds after model selection |
| `audit` | prompt ID, score, label, numeric features | Yes | Test residual feature-aligned errors |
| `reference` | prompt ID, score; probe/features when configured | No | Descriptive drift comparison only |

Every prompt receives equal total weight, regardless of how many answers it
contains. Labels may be binary correctness or bounded grades in `[0, 1]`;
squared loss is Brier score in the binary case and mean-squared error otherwise.

See [the data contract](docs/data-contract.md) and
[example configuration](examples/toy_shift/radar.yaml).

## What the outputs mean

- **PAIC** serves only a monotone map of the original scalar score. Rich
  features may train the probe, but are not required when applying the map.
- **Adopted** means the fixed candidate crossed the paired-betting threshold
  on prompt-level held-out losses. It does not mean every downstream policy
  improves.
- **Diagnosis rejected** means the chosen feature kernel found nonzero
  residual mean structure. The audit only sees failures represented by those
  features.
- **Diagnosis not rejected** is not proof of calibration, semantic correctness,
  safety, or absence of other failure modes.
- **Policy certified** means prompt-level expected review loss for the selected
  fixed threshold is below the declared limit under the documented
  assumptions. Conditional accepted error remains descriptive.
- **Drift** metrics are descriptive. Distribution shift alone cannot establish
  that a repair helps.

The assumptions and boundaries are detailed in
[methodology](docs/methodology.md).

## Architecture

```text
src/radar/
├── calibrators/    # identity, isotonic, PAIC, Platt, temperature
├── inference/      # opt-in backends, signals, collection runner
├── demo.py         # installed, credential-free end-to-end demonstration
├── doctor.py       # offline config/data/dependency/credential diagnostics
├── adoption.py     # finite-sample paired-betting gate
├── policy.py       # optional fixed-family review-policy certification
├── audit.py        # prompt-clustered residual kernel audit
├── config.py       # strict, non-executable YAML
├── data.py         # validated prompt-clustered data model
├── drift.py        # descriptive label-free shift summaries
├── metrics.py      # prompt-weighted calibration and policy metrics
├── pipeline.py     # one end-to-end entry point
├── runs.py         # bounded bundle verification and comparison
└── probes.py       # optional provider-neutral logistic probe
```

See [architecture](docs/architecture.md) for extension boundaries.

## Security and privacy

RADAR has no telemetry. The statistical core has no network code; only the
explicit collection workflow may contact a configured endpoint or download a
model when the user enables downloads. Collection credentials are runtime-only
environment or standard cloud-chain inputs. RADAR rejects YAML aliases, unsafe
model formats, unexpected configuration keys, nonfinite probabilities,
overlapping experimental roles, and overwriting existing runs. Artifacts are
created with owner-only permissions where the platform supports POSIX modes.

Read [SECURITY.md](SECURITY.md) and
[security and privacy](docs/security-and-privacy.md) before processing
sensitive or hostile inputs.

## Development

```bash
python -m pip install -e '.[dev,parquet]'
ruff check .
mypy src/radar
pytest
python -m build
python -m twine check dist/*
python scripts/check_release.py
```

See [CONTRIBUTING.md](CONTRIBUTING.md). Changes to statistical behavior require
tests, a stated sampling contract, and a clear distinction between descriptive
diagnostics and guaranteed procedures.

## Citation

Use [CITATION.cff](CITATION.cff). The package implements:

> Arijit Dey, Bhartendu Kumar, Ramya Hebbalaguppe, and Khuushi Maheshwari.
> *Are You Sure Your LLM Is Sure? Repairing and Auditing Confidence.*
> International Conference on Learning Representations, 2027.

## License

MIT. See [LICENSE](LICENSE).
