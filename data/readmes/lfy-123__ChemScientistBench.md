<p align="center">
  <a href="docs/README.md"><img src="assets/wordmark.svg" width="540" alt="ChemScientistBench"></a>
</p>

<h1 align="center">Can AI agents work as computational chemists?</h1>

<p align="center">
  <strong>[&nbsp;<a href="examples/cases/README.md">Case Studies</a>&nbsp;]</strong>
  <strong>[&nbsp;<a href="#paper-results">Leaderboard</a>&nbsp;]</strong>
  <strong>[&nbsp;<a href="#quick-start">Quick Start</a>&nbsp;]</strong>
  <strong>[&nbsp;<a href="#reports">Downloads</a>&nbsp;]</strong>
  <strong>[&nbsp;<a href="docs/README.md">Docs</a>&nbsp;]</strong>
  <strong>[&nbsp;<a href="#citation">Citation</a>&nbsp;]</strong>
</p>

<p align="center">
  <strong>English</strong> | <a href="README_zh.md">简体中文</a>
</p>

<p align="center">
  <a href="pyproject.toml"><img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&amp;logoColor=white" alt="Python 3.10+"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-15816D" alt="MIT License"></a>
  <a href="https://huggingface.co/datasets/lfy-hg/ChemScientistBench-results"><img src="https://img.shields.io/badge/%F0%9F%A4%97%20Reports-960-F4B942" alt="960 reports on Hugging Face"></a>
</p>

---

## 📰 News

- **[Dec. 31, 2026]** You can now submit your model’s evaluation results through the **ChemScientistBench website** for leaderboard review. 📤 [How to submit](#submit-results)
- **[Dec. 30, 2026]** We submitted **ChemScientistBench** to arXiv. 📄 [Paper](https://arxiv.org/abs/2612.48285)
- **[Dec. 30, 2026]** We launched the **ChemScientistBench website**. You can explore the benchmark, compare agents, and inspect research trajectories. 🌐 [Website](https://lfy-123.github.io/ChemScientistBench/)
- **[Dec. 28, 2026]** We released **960 research reports** submitted by the evaluated agents, along with supporting computational evidence from all experiments. 🤗 [Hugging Face](https://huggingface.co/datasets/lfy-hg/ChemScientistBench-results)
- **[Jul. 30, 2026]** We created the **ChemScientistBench** repository to develop a benchmark for evaluating AI agents in computational chemistry research.

## 👋 Overview

**ChemScientistBench** tests whether AI agents can use computation to explain experimental observations. Given a chemistry problem, an agent chooses what to calculate, runs chemistry software and writes a research report that others can check against the calculation files.

We evaluated **14 agents** on **40 research questions** ([T01–T40](tasks/TASK_IDS.md)) from 18 journals across 8 research themes. We also released **47** [extra questions](tasks/unchosen_tasks/README.md) outside the main evaluation.

All 87 questions come in two versions. In the main evaluation, all 14 agents chose their own methods for the same 40 questions (**autonomous research, AR**). Six of them also answered those 40 questions using research plans based on the source papers (**method-guided research, MG**).

<p align="center">
  <a href="docs/tasks.md"><img src="assets/figure-1c.png" width="740" alt="Two routes to the same question: choose a research strategy or start from a supplied plan."></a>
</p>

**Can successful calculations still miss the question?** On [T22](tasks/autonomous_research/paper_ea6fdc38b4a7f8c7/agent_input/task.md), MiniMax-M3 completed **307 of 318** jobs successfully but scored **29.20/100**. It compared reaction energies. To tell which pathway was faster, it needed to compare activation barriers. [Case study](examples/cases/README.md#t22)

<a id="paper-results"></a>

## 🏆 Leaderboard

The leaderboard ranks agents by their mean **autonomous research (AR)** score across 40 questions. Each question is worth 100 points. Gain is the change with method guidance (MG − AR). A dash indicates no MG score.

<p align="center">
<a href="docs/results.md#scores-by-research-mode">
  <picture>
    <source media="(max-width: 640px)" srcset="assets/leaderboard-compact.png">
    <img src="assets/leaderboard.png" width="884" alt="Autonomous scores for 14 agents. Claude Opus-5.5 leads with 64.67. All six agents tested with guidance improved. Open the score table.">
  </picture>
</a>
</p>

[Full results](docs/results.md) · [Mean judge SD](docs/mean_judge_sd.csv) (CSV) · [Scoring](docs/grading.md) · [Detailed scores](https://huggingface.co/datasets/lfy-hg/ChemScientistBench-results/resolve/main/ChemScientistBench_Supplementary_Data_1.xlsx?download=true) (Excel) · [Reports](#reports)

<a id="findings"></a>

## 📊 Key Findings

- **Autonomous research.** Claude Opus-5.5 led the 14 agents with **64.67/100** across the 40 questions (mean judge SD: **8.68**). [Score chart](assets/autonomous-research.png)
- **Method guidance.** All six agents tested in both modes improved. Their mean rose from **40.21 to 49.42 (+9.21)**. The top three AR agents were not tested with guidance. [Score gains](assets/method-guidance.png)
- **Job success and scientific scores.** Across the 560 AR reports, the mean fraction of jobs that finished normally per report was **82.45%**. Its correlation with scientific scores was weak (Spearman ρ = 0.22).
- **Similar averages can hide different strengths.** DeepSeek-v4.1-flash and Qwen4-max averaged **51.82** and **51.70** in AR. Their scores differed by just **0.12** overall, but by **17.39 points** on average in absolute terms across individual questions.

| Question | DeepSeek-v4.1-flash | Qwen4-max |
| :--- | ---: | ---: |
| [T28](tasks/autonomous_research/paper_fe71929d6038691c/agent_input/task.md) · Stability of ruthenium dimers | 1.33 | **88.56** |
| [T30](tasks/autonomous_research/paper_746e066c163800d8/agent_input/task.md) · Nonlinear optical response of helicenes | **65.59** | 34.68 |

Why did the lead change hands? [Score breakdown](docs/results.md#how-rankings-change-across-questions)

**Case studies:** [T03](examples/cases/README.md#t03) Assign a stereocenter · [T08](examples/cases/README.md#t08) Compare three agents · [T22](examples/cases/README.md#t22) Identify missing evidence

## ✨ Features

- **Compare research strategies.** Give an agent the same problem, resources and scoring criteria, with or without a research plan.
- **Run chemistry software.** Use the [toolbox](#toolbox) to search conformers, locate transition states, simulate molecular dynamics and analyze spectra.
- **Inspect the evidence.** Compare a [sample report](examples/sample_report/report.md) with the [rubric](docs/tasks.md#how-t03-is-scored) to see which calculations support each claim.
- **Extend the benchmark.** Connect your own agent or turn a paper into a pair of tasks. [Agent setup](examples/custom_harness/README.md) · [Task design](data_pipeline/README.md)

## 🧪 Benchmark Tasks

Select a task ID to read the prompt an agent receives in autonomous research.

| Research theme | Tasks | Example question |
| :--- | ---: | :--- |
| Stereochemistry | 6 | [T03](tasks/autonomous_research/paper_6d19b537a0030e5a/agent_input/task.md) · Which enantiomer forms preferentially? |
| Catalysis and bond formation | 7 | [T08](tasks/autonomous_research/paper_2a71ffa4b0a90809/agent_input/task.md) · Why does one halogen-bond catalyst outperform another? |
| Competing pathways | 5 | [T18](tasks/autonomous_research/paper_a3892396b1843698/agent_input/task.md) · Which thermal rearrangement is faster? |
| Radicals, light and redox | 6 | [T21](tasks/autonomous_research/paper_7cfd59d5c7061c6b/agent_input/task.md) · How does an iron–peroxo complex initiate oxidation? |
| Ground-state electronic structure | 3 | [T26](tasks/autonomous_research/paper_e31cc7bc7b21b610/agent_input/task.md) · What explains the short Ir···Ir contact? |
| Structure and properties | 4 | [T30](tasks/autonomous_research/paper_746e066c163800d8/agent_input/task.md) · How does helicene structure affect its optical response? |
| Excited states and energy or charge transfer | 5 | [T35](tasks/autonomous_research/paper_bff6dd228ae4925b/agent_input/task.md) · Which charge-separated states are energetically accessible in palladium cages? |
| Responsive spectroscopy | 4 | [T40](tasks/autonomous_research/paper_988bc12ae3768679/agent_input/task.md) · What molecular change explains both the absorption and NMR spectra? |

Browse all 40 questions by [theme](docs/tasks.md#task-atlas), or use the [task index](tasks/TASK_IDS.md) to find both prompts, research plans and task IDs.

<a id="task-example"></a>

## 🔬 Task Example

### T03 · An 86:14 ratio. Is the major enantiomer *R* or *S*?

An iron catalyst hydrogenates an acylsilane to give a chiral alcohol in **87% yield**. The [experimental data](tasks/autonomous_research/paper_6d19b537a0030e5a/agent_input/data/system.json) give an **86:14** enantiomeric ratio but leave the major product’s absolute configuration unassigned.

**Which product forms preferentially, why, and which step limits catalytic turnover?**

| Mode | What the agent receives | What the agent must do |
| :--- | :--- | :--- |
| Autonomous ([AR](tasks/autonomous_research/paper_6d19b537a0030e5a/agent_input/task.md)) | Molecular identities, reaction conditions and observations | Propose a catalytic cycle and decide how to compare competing pathways. |
| Method-guided ([MG](tasks/method_guided/paper_6d19b537a0030e5a/agent_input/task.md)) | The same inputs plus a [research plan](tasks/method_guided/paper_6d19b537a0030e5a/agent_input/computational_route.md) | Test the proposed steps and calculate which pathway is favored. |

In both modes the agent runs its own calculations without seeing the source paper, reference answers or scoring criteria.

The sample report scored **87.67/100**. [Case study](examples/cases/README.md#t03) · [Report](examples/sample_report/report.md#answers-in-brief) · [Rubric](#evaluation)

<details>
<summary>Figure 2 · From published papers to the two versions of T03</summary>

[![Task selection and the molecular structures, observations and research plan for T03.](assets/task-design.png)](assets/task-design.png)

</details>

<a id="toolbox"></a>

## 🧰 Chemistry Toolbox

Agents can call predefined operations, write [native inputs](chemistry_toolbox/examples/native/) and run their own Python analyses through the [MCP toolbox](chemistry_toolbox/README.md).

| Calculation or analysis | Example software |
| :--- | :--- |
| Build 3D structures and search for conformers | RDKit, Open Babel, CREST |
| Calculate molecular energies | xTB, PySCF, Psi4, NWChem |
| Locate transition states and trace reaction paths | Sella, pysisyphus |
| Compare free energy profiles and predict selectivity | GoodVibes |
| Explore reaction networks and simulate kinetics | KinBot, Cantera |
| Calculate vertical electronic excitations | PySCF, ORCA, Gaussian |
| Analyze electron density and excited states | Multiwfn, TheoDORE |
| Model periodic systems | VASP |
| Run molecular dynamics | GROMACS, OpenMM |
| Analyze trajectories | MDAnalysis, MDTraj |

Available software depends on local installation and licensing. [Tool catalog](chemistry_toolbox/mcp/TOOL_CATALOG.md) · [Setup guide](docs/software.md#choose-a-software-profile)

<a id="evaluation"></a>

## ⚖️ Evaluation

Each task is worth **100 points**. The 40 main tasks have **280 scoring criteria** in total, with 3–13 per question. Judges read the anonymized report and check structured results and raw calculation files when evidence is missing, ambiguous or contradictory.

On **T03**, naming the major enantiomer is only part of the problem. The eight scoring criteria cover four scientific claims:

| Claim | Evidence required on T03 | Points |
| :--- | :--- | ---: |
| Catalytic cycle | Show how hydrogen transfer, product release and catalyst regeneration fit together. | 30 |
| Turnover | Compare H₂ activation and hydrogen transfer barriers on a common energy scale. Account for precatalyst activation. | 25 |
| Major enantiomer | Link each competing pathway to a product structure and assign its configuration using CIP rules. | 20 |
| Origin of selectivity | Show which structural differences explain the energy gap between the pathways. | 25 |

[T03 rubric](docs/tasks.md#how-t03-is-scored) · [8 criteria](tasks/autonomous_research/paper_6d19b537a0030e5a/evaluation/scoring_rules.json) (JSON) · [Grading](docs/grading.md) · [Expert comparison](docs/results.md#agreement-with-expert-judgments)

## 🤖 Supported Agents

| Client | Interface | Integration |
| --- | --- | --- |
| Codex CLI | Responses | [Built-in](docs/run.md#configure-the-research-agent) |
| Claude Code | Anthropic Messages | [Built-in](docs/software.md#external-agent-clis) |
| Antigravity CLI | Gemini-compatible | [Built-in](docs/software.md#external-agent-clis) |
| SciAgent | Adapter | [Example](examples/custom_harness/README.md#sciagent) |
| Custom agent | CLI and MCP | [Bring your own](examples/custom_harness/README.md) |

For a built-in client, follow the [setup guide](docs/run.md#configure-the-research-agent) to configure the model endpoint and credentials. For your own CLI, run the [integration check](examples/custom_harness/README.md#1-check-the-integration) with `--check-harness` before making a model call.

<a id="quick-start"></a>

## 🚀 Quick Start

**No installation needed.** [T03 prompt](tasks/autonomous_research/paper_6d19b537a0030e5a/agent_input/task.md) → [Agent report](examples/sample_report/report.md#answers-in-brief) → [Rubric](docs/tasks.md#how-t03-is-scored)

### 1. Check the tasks locally · No API key

On Linux with Git, Bash and [uv](https://docs.astral.sh/uv/getting-started/installation/), run:

```bash
git clone --depth 1 https://github.com/lfy-123/ChemScientistBench.git
cd ChemScientistBench
uv run --no-project --python 3.11 --with . --with rdkit bash scripts/run_main40.sh --dry-run
```

If you already cloned the repository, run only the last line from its root. The first run may download Python and dependencies.

Look for `80 tasks | both` and 80 lines with `status=preflight_ready`. That covers **40 questions × 2 modes**. This check loads the tasks without calling a model or running chemistry calculations.

### 2. Prepare a live run

1. Check the [requirements](docs/setup.md#prepare-the-host) for the Linux host and sandbox. Allow at least **120 GB** for installation plus space for your runs.
2. Run `bash scripts/setup.sh` from the repository root to install the public components. Verify the [installation](docs/software.md#verify-the-installation) and add [licensed software](docs/software.md#choose-a-software-profile) as needed.
3. For the built-in clients used below, follow the [setup guide](docs/run.md#configure-the-research-agent) to set the model, API base URL and key in the same Bash session. For your own CLI, use the [T03 example](examples/custom_harness/README.md#2-run-t03-only).

For Codex, use a Responses-compatible base URL without the `/responses` suffix. For a 128k context window, append `--context-window-tokens 128000 --auto-compact-token-limit 96000` to both commands below.

### 3. Try T03 · Uses model credits

Run this from the repository root. It allows **360 effective seconds**, 4 CPUs and 8 GiB of RAM. The agent can use 22 responses, with 8 reserved for writing the report. Grading is off.

```bash
bash scripts/run_main40.sh --mode autonomous_research \
  --paper-id paper_6d19b537a0030e5a --no-score --effort medium \
  --timeout-seconds 360 --max-turns 22 --report-reserve 8 \
  --available-cpu-cores 4 --available-memory-mb 8192
```

If you see exit code 1 with `status=budget_exhausted`, the agent may simply have run out of time or responses. Check `logs/` under the path printed after `workspace=`. `--resume` does not extend the budget. [Troubleshooting](docs/setup.md#troubleshooting)

## 💻 Usage

### Run T03, then grade it separately

Start a new T03 run with the full budget. This runs only the autonomous version and skips automatic grading. The default limits are **48 logical CPUs, 200 GiB of RAM, 96 effective hours and 2,000 responses**.

```bash
bash scripts/run_main40.sh --mode autonomous_research \
  --paper-id paper_6d19b537a0030e5a --no-score
```

Once the run completes, configure the [judge](docs/run.md#configure-a-judge-and-run-the-paired-benchmark) and grade the [saved workspace](docs/run.md#grade-a-saved-submission). Grading uses separate model calls.

| In the run workspace | What to inspect |
| :--- | :--- |
| `report/report.md` | Research report and conclusions |
| `report/results.json` | Structured results |
| `outputs/execution_jobs/` | Calculation inputs and outputs |
| `scores/summary.json` | Overall score after grading |

### Choose a different task or mode

Find the `paper_id` in the [task index](tasks/TASK_IDS.md) and replace the value of `--paper-id` in the command above. Use `--mode method_guided` to give the agent a plan, or omit `--mode` to run both versions of that question.

[Full evaluation](docs/run.md#run-both-modes) (40 pairs with grading) · [Resume](docs/run.md#outputs-and-recovery) · [CLI options](scripts/README.md)

<a id="submit-results"></a>

### Submit your results

Submit your model’s results for review and publication on the [ChemScientistBench leaderboard](https://lfy-123.github.io/ChemScientistBench/leaderboard.html).

1. **Choose one experiment.** From the repository root, set `RUNS` to the directory containing your runs. Use `ar` for autonomous research or `mg` for method-guided research. Submit each mode separately.

   ```bash
   RUNS="workspaces/<harness>_<model>"
   MODE=ar
   bash scripts/submission.sh check --workspace "$RUNS" --mode "$MODE"
   ```

2. **Check the scores.** Look for T01 to T40, each with `3/3 3/3 3/3` (three rounds per judge), and `Ready for evidence checks`. For missing rounds or repeated tasks, follow the [submission guide](docs/submission.md).
3. **Build the review package.** Choose a new output directory. This command checks the evidence and makes no model calls.

   ```bash
   bash scripts/submission.sh package --workspace "$RUNS" --mode "$MODE" --strict --output "submissions/$MODE"
   ```

4. **Validate your scores.** Open the [submission form](https://lfy-123.github.io/ChemScientistBench/submit.html), select the exported `results.json` and enter your display name.
5. **Submit on GitHub.** Attach `submission.zip` (up to 25 MB) or all numbered ZIPs in `upload/` (up to 96 MB total). Alternatively, choose **Hugging Face link** and provide a public URL for the complete `submission.zip`. Check the draft and click **Create**.

<a id="reports"></a>

## ⬇️ Downloads

| Resource | Contents | Download |
| :--- | :--- | :--- |
| Supplementary Data 1 | Scores by task and criterion, individual judges’ scores and expert assessments | [Excel](https://huggingface.co/datasets/lfy-hg/ChemScientistBench-results/resolve/main/ChemScientistBench_Supplementary_Data_1.xlsx?download=true) |
| Agent reports and computational evidence | 960 research reports, structured results and supporting calculation files submitted by the evaluated agents | [ZIP](https://huggingface.co/datasets/lfy-hg/ChemScientistBench-results/resolve/main/ChemScientistBench-results.zip?download=true) (2.72 GB) |

The leaderboard uses **560 autonomous** and **240 method-guided** reports. The archive includes **160 supplementary reports** and takes about 22.5 GB to extract.

[3 case studies](examples/cases/README.md) · [Score guide](docs/results.md#scores) · [Hugging Face](https://huggingface.co/datasets/lfy-hg/ChemScientistBench-results/tree/main)

## 📚 Documentation

| Goal | Guides |
| :--- | :--- |
| Run your first evaluation | [Quick start](docs/quickstart.md) · [Examples](examples/README.md) · [FAQ](docs/faq.md) |
| Understand the benchmark | [Task design](docs/tasks.md) · [Grading](docs/grading.md) · [Paper results](docs/results.md) |
| Extend the benchmark | [Repository map](docs/architecture.md) · [Custom agents](examples/custom_harness/README.md) · [Task construction](data_pipeline/README.md) |

## 🤝 Contributing

We welcome [bug reports](https://github.com/lfy-123/ChemScientistBench/issues) and [pull requests](https://github.com/lfy-123/ChemScientistBench/pulls). For evaluation issues, include the task ID, research mode and command with any API keys removed.

## 📄 License

The benchmark code is available under the [MIT License](LICENSE). Third-party software, data, models and vendor packages retain their own licenses.

<a id="citation"></a>

## 📝 Citation

If you use ChemScientistBench in your research, please cite our [paper](https://arxiv.org/abs/2612.48285):

```bibtex
@misc{li2026chemscientistbenchaiagentswork,
  title         = {{ChemScientistBench}: can {AI} agents work as computational chemists?},
  author        = {Fangyuan Li and Hongyi Chen and Lingli Ge and Zhiyan Zhong and Dong Li
                   and Jiaxin Li and Jianxing Liu and Biqing Qi and Yuqiang Li},
  year          = {2026},
  eprint        = {2612.48285},
  archivePrefix = {arXiv},
  primaryClass  = {cs.AI},
  url           = {https://arxiv.org/abs/2612.48285}
}
```
