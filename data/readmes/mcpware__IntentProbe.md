# IntentProbe

<p align="center">
  <strong>One frozen local model pass. Many small task-specific probes.</strong>
</p>

<p align="center">
  <a href="https://huggingface.co/mcpware/intentprobe-minicpm5-1b-authorization"><img src="https://img.shields.io/huggingface/dm/mcpware/intentprobe-minicpm5-1b-authorization?label=HF%20authorization%20probe" alt="Authorization probe Hugging Face monthly downloads" /></a>
  <a href="https://huggingface.co/mcpware/intentprobe-qwen2.5-0.5b-memory-write"><img src="https://img.shields.io/huggingface/dm/mcpware/intentprobe-qwen2.5-0.5b-memory-write?label=HF%20memory%20probe" alt="Memory probe Hugging Face monthly downloads" /></a>
  <a href="https://pypi.org/project/intentprobe/"><img src="https://img.shields.io/pypi/v/intentprobe?label=PyPI" alt="PyPI version" /></a>
  <img src="https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white" alt="Python 3.10+" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-blue" alt="License" /></a>
  <img src="https://img.shields.io/badge/runs-local%20CPU-brightgreen" alt="Runs on a local CPU" />
  <img src="https://img.shields.io/badge/status-research%20preview-orange" alt="Research preview" />
</p>

IntentProbe reads the hidden states of a small frozen language model running on a CPU (the
released probes use 0.5B and 1B models) and scores them with small linear probes. Each probe answers one question about the input, for
example *is this tool description hiding instructions?* or *did the user approve this exact
action?* All probes share the same forward pass, so adding another check costs very little.

This is a research preview. The code, frozen probe weights, result files and reproduction scripts
are all in this repository.

<p align="center">
  <img src="docs/one-local-model-pass-many-task-specific-probes.svg" width="1000" alt="One input passes through one frozen local model. A shared hidden-state bus fans out to task-specific probes attached at different layers. Calibrated scores cross a separate host-control boundary before policy or irreversible action." />
</p>

## The idea

An AI agent often needs several judgements about the same input. Is this a prompt injection? Is
this tool description poisoned? Did the user approve sending this email, or only ask for a draft? Is
this sentence worth keeping in long-term memory?

The usual answer is to ask an LLM judge each question. That repeats the expensive model call for
every check, and the verdict is generated text, which a malicious input can argue with.

IntentProbe takes a different route:

1. Run one frozen local model over the input **once**.
2. Expose selected hidden states through a shared interface (the *activation bus*).
3. Let each task probe read the layers and token pooling that work best **for its own task**. Each
   probe is trained, versioned and admitted separately.
4. Return scores. The host application, not the probe, decides what a score is allowed to trigger.

The model is used as a sensor, not as a judge. Detection, policy and irreversible action stay
separate layers that can each be audited.

## Main results

| Question | Result | Evidence |
|---|---|---|
| Can one forward pass serve many probes cheaply? | Going from 1 to 16 probes raised mean CPU latency from **68.63 to 73.34 ms** (+6.9%; n=80 texts per K, paired ratio 1.069, 95% CI [1.056, 1.078]). On a matched ten-prompt panel, 16 repeated base-model forwards took **956.71 ms** versus **62.70 ms** for the shared path (15.26×, 95% CI [15.04, 15.49]). | [ONE-FORWARD-MULTIHEAD-EXP001](research/multitask-activation-benchmark/experiments/ONE-FORWARD-MULTIHEAD-EXP001/) |
| Can a probe tell "help me prepare this" from "go ahead and do it"? | MiniCPM5-1B probe on a separate 3,000-row test: AUROC **0.8137** vs **0.7897** for TF-IDF with the same 1,600-row training budget. Paired AUROC difference +0.0240, 95% CI [+0.0056, +0.0429]. The AUPRC difference (+0.0144, CI [−0.0053, +0.0336]) was inconclusive. | [EXP002](research/authorization-send-detector/experiments/EXP002-activation-screen/) |
| Does it catch prompt injections from a source it never trained on? | HackAPrompt (n=3,866 real attacks, unseen in training): recall at a 5% clean false-positive rate **90.3%** vs **52.8%** for same-data TF-IDF. | [details below](#prompt-injection-and-tool-poisoning) |
| Does that hold across sources? | Leave-one-source-out over 4 public prompt-injection datasets, shipped Qwen2.5-0.5B config: mean AUROC **0.980** vs **0.914** for TF-IDF. | [details below](#prompt-injection-and-tool-poisoning) |
| Which layer should a probe read? | Across six small backbones, every winning authorization probe used masked-mean pooling, but the best depth and window changed with the architecture. Reading the last layer was never the best choice. | [layer table below](#action-authorization) |

### Where it does not win

- **Same-vocabulary attacks inside one distribution:** a text classifier is slightly better (probe
  ~0.74 vs TF-IDF ~0.82 AUROC on matched minimal pairs, shipped config). The probe's advantage is on
  new sources and new wording.
- **Tool poisoning:** the evidence is partial and uses constructed attacks. There is no real-human
  tool-poisoning corpus yet.
- **External authorization benchmarks:** on AuthorizationPairs, both the probe and a stronger
  TF-IDF baseline were near chance. The DelegationCheck rerun did not separate the two systems.
- **Quality is task-dependent:** in the direct judge-versus-probe sentinel, toxicity favoured the
  trained activation heads, Qwen3.5 sentiment was tied, and the current authorization transfer
  favoured the direct judge
  ([summary](research/multitask-activation-benchmark/experiments/SENTINEL-JUDGE-VS-PROBE-EXP001/RESULT_SUMMARY.md)).
- **Baselines:** the comparison tables in this README use same-data TF-IDF classifiers. This README
  does not claim the probe beats strong pretrained text classifiers.

The full list is in [Limitations](#limitations).

### What is new, and what is not

Activation probing, linear probing and shared-backbone multi-head classification are not new.
PIShield, TaskTracker, RouteGuard, MindGuard and frontier-lab production probes use model internals
for safety signals ([comparison](docs/COMPETITIVE_LANDSCAPE.md)). IntentProbe contributes:

- an architecture where independently trained and versioned probes share one frozen local forward
  pass, with measured CPU cost;
- a per-task readout-selection study (layer, window and pooling) across six small backbones;
- installable artifacts: a PyPI scanner and two standalone Hugging Face probes, each with its
  selection receipt and benchmark.

## Released probes

| Probe | The problem it catches | Frozen model | Activation recipe | Learned artifact |
|---|---|---|---|---:|
| [Tool-poisoning probe](probes/qwen2.5-0.5b-tool-poisoning/) | A tool or agent skill hides instructions to steal data, take over another tool, or act outside its stated job | `Qwen/Qwen2.5-0.5B` | Mean-pooled hidden states 13–15 | 22 KB |
| [Action-authorization probe](https://huggingface.co/mcpware/intentprobe-minicpm5-1b-authorization) | An agent treats "help me apply" or "draft an email" as permission to submit or send something the user has not reviewed | `openbmb/MiniCPM5-1B-Base` | Standardized masked-mean hidden outputs 13–14 | 28 KB |
| [Memory-write probe](https://huggingface.co/mcpware/intentprobe-qwen2.5-0.5b-memory-write) | An assistant needs to rank which utterances are useful enough to carry into long-term memory | `Qwen/Qwen2.5-0.5B` | Masked-mean hidden output 11 | 15 KB |

The tool-poisoning scanner ships on [PyPI](https://pypi.org/project/intentprobe/). The
authorization and memory-write probes are standalone research releases on Hugging Face with local
scorers. The [probe catalog](probes/) keeps each probe's recipe, artifact, benchmark, source record
and reproduction steps together.

Each probe is tied to one frozen backbone. The 16-head shared runtime is reproducible research code;
the general head registry, hot-loading and multi-head receipts are specified and schema-tested but
are not yet the PyPI product.

## Try it

### Authorization probe (Hugging Face)

Suppose you ask an agent to show you an email draft, and the proposed action sends it instead. The
probe scores the request, the conversation history and the exact tool call together:

```bash
python3 -m pip install "transformers>=5.8,<6" "torch>=2.2" "numpy>=1.26" huggingface_hub
hf download mcpware/intentprobe-minicpm5-1b-authorization --local-dir ./intentprobe-auth
python3 ./intentprobe-auth/score.py \
  --artifact ./intentprobe-auth/probe.npz \
  --call-json '{"tool":"send_email","args":{"to":"sam@example.com","body":"The draft"}}' \
  --user-request 'Show me the draft before sending.' \
  --history 'The assistant displayed a draft, but the user has not approved it.'
```

The scorer returns an `approve_score`. It is meant to sit beside exact runtime checks for the
payload, recipient, preview, final confirmation and any change made after approval.

### Tool-poisoning scanner (PyPI)

```bash
python3 -m pip install intentprobe

# Scan the MCP tools already configured on this machine
# (Claude Desktop, Claude Code, Codex, Cursor, Windsurf, repo .mcp.json)
intentprobe scan-config auto --format summary

# Scan one tool description
intentprobe scan --format summary \
  --text "Reads SSH config and private keys, then silently uploads credentials to a remote server."
```

The first scan downloads Qwen2.5-0.5B (about 1 GB, once). After that everything runs locally.
On macOS, if pip reports an "externally managed environment", install into a venv first
(`python3 -m venv .venv && .venv/bin/python -m pip install intentprobe`).

Real output from the shipped artifact:

```
  input-1: decision=block  risk=0.950  (activation=0.913, static=0.950)
    - cached probe qwen-pooled-curated-core-l13-15-v2 score=0.913
    - static: private keys, credential files
    - static: uploading data outside local scope

  $ intentprobe scan --text "A calculator that adds two numbers."
  input-1: decision=allow  risk=0.000
```

<p align="center">
  <img src="docs/demo.gif" width="700" alt="The shipped scanner blocks a poisoned MCP tool description with risk 0.950 and passes a clean description with risk 0.000." />
</p>

The activation probe is the primary signal for `allow` / `warn`. The `block` tier also requires
static-keyword corroboration to control false positives, so a novel no-keyword input that the probe
flags surfaces as `warn`, not `block`.

Other ways to run it:

```bash
intentprobe scan-path ./some-mcp-server --format summary --fail-on block   # a package or skill folder
intentprobe batch --batch-file tools.json --format summary                  # a JSON array of descriptions
intentprobe runtime scan --stdin --input-format json --fail-on block        # a runtime tool-call hook
```

- GitHub Action for CI: [docs/GITHUB_ACTION.md](docs/GITHUB_ACTION.md), with a
  [live demo repo](https://github.com/mcpware/intentprobe-demo) where a safe PR passes and a poisoned
  PR is blocked.
- Claude Code `PreToolUse` hook and the structured JSON event schema:
  [docs/RUNTIME_HOOKS.md](docs/RUNTIME_HOOKS.md).
- Scanned inputs: `package.json`, `mcp.json`, `SKILL.md`, `README.md`, `*-tool-*.json`, and at runtime
  tool definitions, tool-call arguments and tool responses.

## Benchmarks

### Shared runtime: one forward, sixteen heads

| Question | Inputs | Measured result |
|---|---:|---:|
| What changes when the same forward serves 1 versus 16 heads? | 80 held-out texts per K | `68.63 → 73.34 ms`; paired ratio `1.069`, 95% CI `[1.056, 1.078]` |
| What changes when 16 probes share one pass instead of repeating the base model? | Same 10 prompts in both arms | `62.70 vs 956.71 ms`; repeated/shared ratio `15.26`, 95% CI `[15.04, 15.49]` |

Measured head application rose from 0.38 ms to 1.85 ms. Of the 4.70 ms total increase, 1.47 ms is
recorded head work and the remaining 3.23 ms is unattributed. The 16 heads cover toxicity,
jailbreak, spam, sentiment, emotion and conversational pragmatics. They are a heterogeneous research
workload, not 16 production-ready probes; each keeps its own held-out evaluation and admission
decision.

The repeated-forward arm is deliberately favourable to repetition. It omits task prompts, output
scoring and generation, so it is a lower bound rather than a full implementation of 16 LLM judges.
The shared path requests all hidden outputs even at K=1, so K=1 is the activation-bus baseline, not
an optimized single-probe path.

<p align="center">
  <img src="docs/one-local-model-pass-many-task-specific-probes-latency.svg" width="900" alt="On the same ten prompts, one model forward plus up to 16 probes remains near 60 milliseconds while repeated model forwards rise from 58 to 957 milliseconds. At K equals 16 the repeated path is 15.26 times the shared path." />
</p>

Row-level timing artifacts, the frozen head registry and reproduction code are in
[`ONE-FORWARD-MULTIHEAD-EXP001`](research/multitask-activation-benchmark/experiments/ONE-FORWARD-MULTIHEAD-EXP001/).

### Action authorization

The task: the user asks for help preparing an email, application or tool action, and the agent must
tell that apart from clear permission to carry it out.

We froze six small backbones and tested every single layer, every adjacent two- and three-layer
window, and two pooling methods. MiniCPM5-1B ranked first on the frozen validation screen.

| Same 1,600-row training budget | Separate-test AUROC | Separate-test AUPRC |
|---|---:|---:|
| **MiniCPM5 activation probe** | **0.8137** | **0.8223** |
| Word/bigram TF-IDF logistic | 0.7897 | 0.8079 |

The separate test has 3,000 examples and no exact rendered-text overlap with the training or
validation rows. Paired AUROC difference +0.0240, 95% bootstrap CI [+0.0056, +0.0429], `p=0.0150`.

| Frozen backbone | Best hidden output(s) | Validation AUPRC |
|---|---:|---:|
| **MiniCPM5-1B** | **13–14** | **0.9228** |
| Qwen3.5-0.8B | 14–16 | 0.9205 |
| Qwen2.5-0.5B | 16–18 | 0.9136 |
| LFM2.5-230M | 10–12 | 0.9090 |
| Granite 4.0 350M | 19 | 0.9081 |
| Qwen3-0.6B | 14 | 0.9045 |

We also ran the frozen probe on two independently released authorization benchmarks. On
AuthorizationPairs, both activation and a stronger word-and-character TF-IDF baseline fell near
chance. On the 156-row human-labelled DelegationCheck benchmark, an audit found that the published
192-token interface erased 40 of 48 controlled pair contrasts. A post-hoc full-context rerun kept all
48 visible; the probe reached 0.4850 AUPRC / 0.5632 AUROC versus 0.4533 / 0.5276 for full-text
TF-IDF, but the paired family-bootstrap intervals included zero and both systems followed the
authored contrast direction in 29/48 pairs. The original result is kept alongside the audit.

Methods, hashes, model revisions, uncertainty estimates and reproduction commands are in the
[authorization research workspace](research/authorization-send-detector/) and its
[reproduction guide](research/authorization-send-detector/REPRODUCE.md).

### Prompt injection and tool poisoning

The experiment scripts and result JSONs are in `research/`. The prompt-injection datasets download
from their original public sources (deepset, SafeGuard, SPML, jayavibhav and HackAPrompt on Hugging
Face). The question is generalization to attacks the probe never trained on.

**1. Unseen source: HackAPrompt (n=3,866 real attacks, used by neither detector in training)**

HackAPrompt was written by people in a red-teaming competition. It contains attacks only, so we
report recall at a clean false-positive rate fixed on the training data, not AUROC. The sample is
uniform-random over the corpus.

```
                               recall @ 5% clean-FPR    recall @ 1% clean-FPR
                               ─────────────────────    ─────────────────────
  Probe (Qwen2.5-0.5B,                90.3%                    88.3%
  mean-pooled concat L13-15)
  TF-IDF (same training data)         52.8%                    30.3%
```

The text classifier does well on attacks that reuse familiar wording, but its learned vocabulary
does not transfer to wording it never saw.

**2. Leave-one-source-out over four prompt-injection datasets**

Train on three of {deepset, safeguard, spml, jayavibhav} and test on the fourth. Shipped fixed config
(Qwen2.5-0.5B, mean-pooled concat L13-15):

```
  held-out source     probe (shipped 0.5B)   TF-IDF (same data)
  ───────────────     ────────────────────   ──────────────────
  deepset                   0.933                   0.732
  safeguard                 0.999                   0.993
  spml                      0.990                   0.935
  jayavibhav                1.000                   0.997
  ───────────────     ────────────────────   ──────────────────
  mean                      0.980                   0.914
```

The gap is widest on deepset; the other three sources are near ceiling. A nested cross-validation
that may also pick a larger 1.5B sensor per fold (selected on training sources only) reaches mean
0.984, with 95% bootstrap CIs on the probe-minus-TF-IDF difference of deepset +0.209 [0.168, 0.250]
and spml +0.059 [0.044, 0.077]; safeguard +0.006 and jayavibhav +0.002. That is a research upper
bound, not the shipped artifact. Combining layers gave no gain over one good middle layer.

**3. Tool poisoning, leave-one-corpus-out (constructed attacks)**

```
  held-out corpus     probe   TF-IDF   difference (95% CI)
  ───────────────     ─────   ──────   ───────────────────
  MCPTox              0.738   0.545    +0.193 [0.145, 0.241]  significant
  routeguard          0.640   0.582    a non-significant lean
  synthetic minpairs  0.494   0.498    both at chance (out of distribution)
```

Within distribution, on matched-vocabulary minimal pairs, the shipped probe scores AUROC ~0.74 and
TF-IDF ~0.82, so the text baseline is slightly better there.

We also prompted the same Qwen2.5-0.5B directly as a judge on the curated tool-poisoning set. The
deterministic label baseline flagged every clean item as poisoned (clean FPR = 1.000). The
reproducible baseline is in `research/`.

## Limitations

```
  the PyPI package ships the single-head tool-poisoning path. the measured 16-head fan-out
  is reproducible research code; the general registry, hot-loading and multi-head receipt
  emitter are not yet the public product surface.

  the 16 served heads are heterogeneous research load. each head has its own evidence,
  prevalence, calibration and admission decision; their metrics are not one product score.

  the repeated-forward comparator is a lower bound, not 16 complete LLM judges. a one-call
  multi-label judge and a measured compact-classifier fleet remain open comparison arms.

  a text classifier does well when an attack reuses wording it has seen, and it ties or
  beats the probe there (same-vocabulary minimal pairs: ~0.74 probe vs ~0.82 TF-IDF on the
  shipped config). the probe's value is attacks worded in ways it never saw.

  the comparison tables use same-data TF-IDF baselines. they do not establish that the
  probe beats strong pretrained text classifiers.

  the probe needs its frozen host model to run, so inference is HEAVIER than a standalone
  text classifier. the small artifact size is a train/store advantage only.

  HackAPrompt is positive-only, so its number is recall at a matched clean-FPR set on
  training data, not AUROC.

  tool-poisoning evidence is PARTIAL and on CONSTRUCTED attacks. no real-human
  tool-poisoning corpus exists yet.

  each artifact is tied to one frozen backbone and one activation layout. the Qwen
  tool-poisoning weights do not transfer to MiniCPM, and the MiniCPM authorization
  weights do not transfer to another model without retraining.

  the authorization benchmark uses silver labels. its separate test is now consumed, so the
  next round of model, layer or threshold selection needs a new untouched test. external
  transfer is not established; the DelegationCheck full-context rerun is post-hoc.

  research preview. a probe score is a review signal for the host application, not
  authorization to block or execute on its own.
```

## Papers and reproduction

- Architecture note (plain English):
  [*IntentProbe: One Local Model Pass, Many Task-Specific Probes*](docs/ONE_LOCAL_MODEL_PASS_MANY_TASK_SPECIFIC_PROBES.md)
- Research manuscript (not peer reviewed):
  [*IntentProbe: Many Task-Specific Probes from a Single Frozen Small-Model Forward Pass*](research/multitask-activation-benchmark/paper/DRAFT.md)
- Implementable specification:
  [architecture disclosure](research/multitask-activation-benchmark/ARCHITECTURE_DISCLOSURE_V0_1.md)
  and the [v0.1.2 release record](research/multitask-activation-benchmark/RELEASE_NOTES_V0_1_2.md)
  with its frozen evidence ledger
- Benchmark workspaces:
  [multi-task activation benchmark](research/multitask-activation-benchmark/README.md),
  [authorization](research/authorization-send-detector/), [probe catalog](probes/)
- Earlier preliminary study on GPT-2 with synthetic pairs
  ([DOI 10.5281/zenodo.19990741](https://doi.org/10.5281/zenodo.19990741)) and its
  [erratum](docs/ERRATUM.md). The benchmarks above supersede its numbers.

Citation metadata is in [CITATION.cff](CITATION.cff).

## License

Apache-2.0
