<p align="right">
  <a href="https://www.nju.edu.cn/"><img src="docs/assets/nanjing-university.png" width="156" alt="南京大学 · Nanjing University"></a>&nbsp;&nbsp;&nbsp;
  <a href="https://www.antgroup.com/"><img src="docs/assets/ant-group.png" width="144" alt="蚂蚁集团 · Ant Group"></a>
</p>

![LibRSI — A unified framework for agent-level recursive self-improvement](docs/assets/librsi.svg)

<p align="center">
  <b>English</b> · <a href="README.zh-CN.md">简体中文</a>　 |　 <a href="#architecture">Architecture</a> · <a href="#supported-methods">Methods</a> · <a href="#findings">Findings</a> · <a href="#quickstart">Quickstart</a> · <a href="#whats-next">Roadmap</a> · <a href="#acknowledgments">Acknowledgments</a>
</p>

<table role="presentation">
<tr><td width="100%" align="center">
<h3>How does LibRSI track recursive self-improvement in AI agents?</h3>
<p>Compare changes to <strong>training data</strong>, <strong>hyperparameters</strong> and the <strong>execution harness</strong> under one evaluation protocol. Follow each update from proposal to adoption, then measure how long its gains last on held-out tasks.</p>
</td></tr>
</table>

## Why comparisons need a common protocol

In recursive self-improvement (RSI), the agent retained after one round generates the experience used in the next. The **driving model** shapes which failures it encounters and which fixes it can propose. The **acceptance rule** determines which fixes survive. Changing either can alter every subsequent round.

![How LibRSI holds the driving model and evaluation rule fixed within a comparison](docs/assets/comparison.png)

For each model and benchmark, LibRSI starts methods from the same base model, uses the same task splits and applies the same acceptance rule. Methods within each update type have the same per-round budget for data, training trials or task executions.

## Architecture

### What can change in one round?

An agent pairs a model with a **harness** that manages instructions, tool use, workflows and memory. A model-side method changes the weights while keeping the harness fixed. A harness-side method does the reverse.

![Trainable and frozen components, with the budget for each update type](docs/assets/pathway-interface.png)

- **Data** · Add 128 distinct, verified examples under a fixed training recipe.
- **Hyperparameters** · Try up to six recipes on the same training pool. Each trial starts from the round’s parent weights.
- **Harness** · Revise how the agent acts with up to 256 task executions on the Improvement split.

### How does an update reach the next round?

![The method interface, runtime controller and shared execution services](docs/assets/recursive-controller.png)

1. **Method interface.** Each method uses Improvement tasks and prior experience to nominate one complete agent or abstain.
2. **Runtime controller.** The candidate and parent attempt the same Validation tasks. The candidate replaces the parent only if it fixes more failures than it introduces. Otherwise the parent stays in place, including when no candidate is nominated.
3. **Shared services.** Common training tools and benchmark adapters execute the work. The run log links every decision to its checkpoint, harness and task outcomes.

The retained agent starts the next round. **Test** measures the initial agent and each retained version. Its results stay out of search and selection.

## Supported methods

Select a publication to read the paper.

### Model-side · Training data

- **Re-ReST** [(EMNLP 2024)](https://aclanthology.org/2024.emnlp-main.861/) · Reflection-Reinforced Self-Training for Language Agents
- **ToolGrad** [(Findings of ACL 2026)](https://aclanthology.org/2026.findings-acl.950/) · Efficient Tool-use Dataset Generation with Textual “Gradients”

### Model-side · Hyperparameters

- **LLAMBO** [(ICLR 2024)](https://proceedings.iclr.cc/paper_files/paper/2024/hash/84b8d9fcb4e262fcd429544697e1e720-Abstract-Conference.html) · Large Language Models to Enhance Bayesian Optimization
- **DynMeanBO** [(ICLR 2026)](https://proceedings.iclr.cc/paper_files/paper/2026/hash/020e313d40a7c060ed07a10cef287750-Abstract-Conference.html) · Incorporating Expert Priors into Bayesian Optimization via Dynamic Mean Decay

### Harness-side · Agent behavior

- **GEPA** [(ICLR 2026)](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0e9e708b6f48e14fd0ac29e167413f76-Abstract-Conference.html) · Reflective Prompt Evolution Can Outperform Reinforcement Learning
- **Meta-Harness** [(arXiv 2026)](https://arxiv.org/abs/2609.06396) · Harness-RSI from MetaRSI / RSI², adapted for LibRSI
- **ACE** [(ICLR 2026)](https://openreview.net/pdf?id=eC4ygDs02R) · Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models
- **ReasoningBank** [(ICLR 2026)](https://openreview.net/pdf?id=jL7fwchScm) · Scaling Agent Self-Evolving with Reasoning Memory

## Findings

We compared eight methods on BFCL, ALFWorld and WebShop with two models and two seeds. The **96 runs** span **576 rounds**.

### Final Test performance

![Final Test scores for eight methods on both models](docs/figures/Fig4-final-accuracy.png)

Re-ReST led on all three benchmarks with Qwen3-4B. With Qwen3.5-35B-A3B, GEPA led on ALFWorld and WebShop. When did those gains appear?

### How gains accumulate

![Mean Test gains from round zero for model-side and harness-side updates](docs/figures/Fig5-round-gains.png)

Each thin line follows one run from its initial score. The thick line averages 48 runs across both models. Model-side gains reached **+5.30 percentage points by round 3** and **+6.02 by round 6**. Harness-side gains reached +1.29 and +1.86. Qwen3-4B accounted for most of the difference.

### Which updates carried forward?

![Number of updates accepted per run and reasons for retaining the parent](docs/figures/Fig6-update-history.png)

The controller accepted at least two updates in **31 of 48 model-side runs** and **7 of 48 harness-side runs**. When the parent stayed in place, the most common reason was a failed Validation comparison on the model side and no nomination on the harness side.

> **Takeaway** · Model-side methods reached 88% of their final mean gain by round 3. They also adopted multiple updates more often. LibRSI records both events separately, so a score change alone never counts as evidence of adoption.

## Who is LibRSI for?

- **RSI researchers** can compare model and harness updates under the same evaluation rule.
- **Agent developers** can add an operator and test it alongside existing methods.
- **Evaluation teams** can trace a run to distinguish a rejected proposal from a round with no proposal.

**Help build the RSI community.** Have a new operator, a benchmark, or a case where a validation win failed to carry over? [Contribute a reproducible example](CONTRIBUTING.md) so others can test it under the same conditions.

## Quickstart

LibRSI supports **Qwen3-4B** and **Qwen3.5-35B-A3B** on **BFCL**, **ALFWorld** and **WebShop**. This example uses GEPA to improve Qwen3-4B’s prompts on BFCL over six rounds.

### 1. Set up the environment

Use Linux with a CUDA GPU that supports BF16. From the repository root, install LibRSI, GEPA and vLLM in a Python 3.12 environment.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -e . -r requirements-gepa.txt "vllm==0.17.1"
```

### 2. Configure an experiment

Choose a model, benchmark, method and seed. Supply the [model weights and task splits](docs/native.md#external-inputs) separately. Each benchmark uses three JSONL files.

| Benchmark | Improvement (`improve.jsonl`) | Validation (`selection.jsonl`) | Test (`audit.jsonl`) |
| --- | ---: | ---: | ---: |
| BFCL | 437 | 161 | 161 |
| ALFWorld | 500 | 180 | 140 |
| WebShop | 723 | 176 | 500 |

Set `MODEL` to your [Qwen3-4B](https://huggingface.co/Qwen/Qwen3-4B) directory and `SPLITS` to your BFCL files. Choose a fresh `RUN` directory for each experiment.

```bash
MODEL=/models/Qwen3-4B
SPLITS=/data/bfcl/v1
RUN="$PWD/.runtime/bfcl-gepa-4b-42"

python -m librsi.operator_v1.configure \
  --model Qwen3-4B --model-dir "$MODEL" \
  --benchmark bfcl --method gepa --seed 42 \
  --partitions "$SPLITS" --data-root "$SPLITS" \
  --env-python "$(command -v python)" --train-python "$(command -v python)" \
  --run-dir "$RUN" --gpu 0

python q4_harness_runner.py --config "$RUN/config.json" \
  --output "$RUN/check" --check
```

### 3. Run and evaluate

After `CHECK_OK`, [start the inference server and request proxy](docs/native.md#start-the-quickstart-services) in separate terminals. Return to this shell to verify live inference.

```bash
python q4_harness_runner.py --config "$RUN/config.json" \
  --output "$RUN/smoke" --smoke
```

Once you see `SMOKE_OK` and your deployment team has issued [`$RUN/readiness.json`](docs/native.md#gpu-execution), launch the six rounds.

```bash
python q4_harness_runner.py --config "$RUN/config.json" --output "$RUN/native"
python -m librsi.operator_v1.trace "$RUN/config.json" "$RUN/native"
cat "$RUN/native/STATUS.json"
```

Look for `COMPLETE`. Under `$RUN/native/`, each `round-*/decision.json` records the update decision and Test metrics. The trace command writes `usage-summary.json`.

## What’s next

- [x] **LibRSI v1**
- [ ] **Technical report** is coming soon.
- [ ] **LibRSI v2** · In progress
- …

## Acknowledgments

We thank **LingDT Team, Ant Digital Technologies, Ant Group** for their technical guidance and for providing computing resources for the LibRSI experiments.

---

[Apache 2.0](LICENSE) · [Notices](NOTICE)
