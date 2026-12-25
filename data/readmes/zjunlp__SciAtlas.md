# <img src="imgs/sciatlas-mark.svg" width="36" height="36" align="absmiddle" alt=""> SciAtlas CLI

English | [中文](README_zh.md)

SciAtlas is a Python client and command-line tool for searching the [SciAtlas knowledge graph](https://sciatlas.openkg.cn/). Start with a question, follow the papers and authors behind it, and open the results in an offline research board.

[Documentation](https://sciatlas.openkg.cn/api/docs/) · [Get&nbsp;a&nbsp;token](https://sciatlas.openkg.cn/register) · [Paper](https://arxiv.org/abs/2605.22878) · [Agent&nbsp;skills](#agent-skills) · [DSH&nbsp;plugin](https://github.com/zjunlp/SciAtlas-dsh)

<img src="imgs/research-flow.svg" width="840" alt="A CLI query follows links in the SciAtlas graph to produce an offline report.">

<a id="-quick-start"></a>

## Run

### Run from the repository

Use the Linux or macOS installer for the CLI, literature review, idea evaluation and idea generation.

```sh
curl -LsSf \
  https://raw.githubusercontent.com/zjunlp/SciAtlas/main/scripts/install-sciatlas-uv.sh | sh
```

The [installer](scripts/install-sciatlas-uv.sh) downloads the repository to `~/SciAtlas`, sets up a `uv` environment and installs the CLI and workflow dependencies.

<details>
<summary>Windows, manual setup and package-only installation</summary>

**Windows PowerShell**

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://raw.githubusercontent.com/zjunlp/SciAtlas/main/scripts/install-sciatlas-uv.ps1 | iex"
```

**Existing Python environment**

```sh
git clone https://github.com/zjunlp/SciAtlas.git
cd SciAtlas
python -m pip install -e ./sciatlas
python -m pip install -r requirements-workflows.txt
```

**Core CLI and Python client** (Python 3.9+)

For hosted retrieval, search plans, the terminal dialog and reports, install the package with `pip` or `pipx`. The three [long workflows](#research-workflows) also need the repository directories and their dependencies.

```sh
python -m pip install "git+https://github.com/zjunlp/SciAtlas.git#subdirectory=sciatlas"
```

```sh
pipx install "git+https://github.com/zjunlp/SciAtlas.git#subdirectory=sciatlas"
```

</details>

### Try a search plan

Inspect the keywords, titles and references before sending a search to the graph. With the default settings you can do this without a token.

```sh
sciatlas build-plan --query "open world agent" --keyword "high:embodied agent"
```

### Search for papers

[Register for a token](https://sciatlas.openkg.cn/register), verify your email and save the token when it appears. Set these variables in the shell where you run SciAtlas.

```sh
export SCIATLAS_API_BASE_URL="https://sciatlas.openkg.cn"
export SCIATLAS_API_KEY="your-personal-sciatlas-token"
sciatlas config
sciatlas search-papers --query "open world agent" --top-k 5
sciatlas board --open
```

The search prints ranked papers and saves the results under `runs/<run_id>/`. Open `report.md` for a reading list, `response.json` for the saved response or `board.html` in the parent directory to compare runs.

<details>
<summary>Windows settings, token status and usage</summary>

**Windows PowerShell**

```powershell
$env:SCIATLAS_API_BASE_URL = "https://sciatlas.openkg.cn"
$env:SCIATLAS_API_KEY = "your-personal-sciatlas-token"
```

**Windows CMD**

```bat
set SCIATLAS_API_BASE_URL=https://sciatlas.openkg.cn
set SCIATLAS_API_KEY=your-personal-sciatlas-token
```

**Token status and seven-day usage** (Linux or macOS)

```sh
curl -H "Authorization: Bearer $SCIATLAS_API_KEY" "$SCIATLAS_API_BASE_URL/v1/auth/token/status"
curl -H "Authorization: Bearer $SCIATLAS_API_KEY" "$SCIATLAS_API_BASE_URL/v1/auth/usage?days=7"
```

</details>

<details>
<summary>Contents</summary>

- [Commands](#commands) and [search controls](#search-controls)
- [Research workflows](#research-workflows)
- [Visual pages](#visual-pages) and [terminal dialog](#terminal-dialog)
- [Editable skills](#editable-skills) and [agent skills](#agent-skills)
- [Python client](#python-client)
- [Configuration](#configuration) and [troubleshooting](#troubleshooting)
- [Outputs and artifacts](#outputs-and-artifacts)
- [About SciAtlas](#about-sciatlas) and [development](#development)
- [Citation](#citation) and [license](#license)

</details>

## Commands

Use `sciatlas -h` to list commands and `sciatlas <command> -h` to see the flags for one task. Global options such as `--timeout` and `--runs-dir` go before the command.

| Command | Use it to |
|---|---|
| `search-papers` | Search the graph with keywords, titles, references and ranking preferences |
| `paper-search` | Search a single field with explicit mode and field settings |
| `related-authors` | Find researchers working on a topic |
| `author-papers` | Look up a researcher's publications |
| `support-papers` | Find papers that connect candidate authors to a topic |
| `idea-grounding` | Compare a proposal with prior work |
| `trend-report` | Trace a field through representative papers by year |
| `researcher-review` | Expand from an author's papers to related work |
| `literature-review` | Build a bibliography, outline, evidence packs or review draft |
| `idea-evaluate` | Evaluate an idea against evidence and a review rubric |
| `idea-generate` | Generate research proposals from a paper graph |
| `build-plan` / `make-report` | Inspect a query plan or rebuild a report from saved JSON |
| `board` / `chat` | Browse saved runs or work in a terminal dialog |
| `skill` | Inspect and run editable JSON presets |
| `health` / `config` | Check the service or inspect local settings |

## Search controls

For an exploratory search, describe the topic in plain language.

```sh
sciatlas search-papers --text "Find papers on open world agents since 2020" --top-k 5
```

For a repeatable search, specify anchors and a date range. A domain is a soft hint. Use `--time-range` to constrain the publication dates.

```bash
sciatlas --timeout 900 search-papers \
  --retrieval-mode hybrid \
  --query "open world agent" \
  --domain "artificial intelligence" \
  --time-range 2020-2024 \
  --keyword "high:open world agent" \
  --keyword "middle:embodied agent" \
  --title "middle:Voyager: An Open-Ended Embodied Agent with Large Language Models" \
  --reference "low:JARVIS-1: Open-World Multi-task Agents with Memory-Augmented Multimodal Language Models" \
  --top-k 5 \
  --top-keywords 0 \
  --max-titles 0 \
  --max-refs 0 \
  --bias-keyword high \
  --bias-related high \
  --bias-exploration low \
  --ranking-profile precision \
  --report-max-items 5
```

| Retrieval mode | Best starting point |
|---|---|
| `hybrid` (default) | Keywords, semantic matches, titles and graph expansion |
| `keyword` | Specific terminology |
| `semantic` | A concept with several names |
| `title` | A known paper title |

<details>
<summary>Anchor weights and graph ranking</summary>

Repeat `--keyword`, `--title` or `--reference` to add anchors. Each accepts `high`, `middle` or `low` before the colon. Set `--top-keywords 0 --max-titles 0 --max-refs 0` to turn off automatic extraction when supplying your own anchors.

| Parameter | Meaning |
|---|---|
| `--bias-keyword` | Keyword association strength |
| `--bias-non-seed-keyword` | Non-seed keyword expansion |
| `--bias-citation` | Citation edge strength |
| `--bias-related` | Paper relatedness strength |
| `--bias-authorship` | Author-paper relation strength |
| `--bias-coauthorship` | Coauthor network strength |
| `--bias-cooccurrence` | Keyword co-occurrence strength |
| `--bias-exploration` | Graph exploration level |
| `--ranking-profile` | Choose `precision`, `balanced`, `discovery` or `impact` |

</details>

## Research workflows

### Retrieval workflows

These commands use the hosted graph. For a researcher review, check the original author matches before attributing a graph-expanded paper to that person.

```sh
sciatlas idea-grounding --query "Can agents reuse skills across open worlds?"
sciatlas trend-report --query "retrieval augmented generation" --time-range 2020-2025
sciatlas researcher-review --author "Yoshua Bengio" --limit 10
```

### Literature review, evaluation and generation

Use a [full checkout](#run-from-the-repository) and configure the [model and evidence services](#configuration) for your workflow. Start with `flash`, the default. Use `--workflow full` to increase the search and writing budgets.

| Workflow | `flash` | `full` |
|---|---|---|
| Literature review | Compact search, outline and evidence packs | Multiple rounds of retrieval, section drafts and integration |
| Idea evaluation | Smaller evidence and reviewer sets | Broader rubric, evidence and reviewer coverage |
| Idea generation | Small seed graph and one idea pass | Larger graph, more sources of inspiration and novelty feedback |

#### Literature review

```bash
sciatlas literature-review \
  --query "retrieval augmented generation" \
  --domain "artificial intelligence" \
  --time-range 2020-2025 \
  --keyword "high:retrieval augmented generation" \
  --top-k 10 \
  --workflow flash
```

```bash
sciatlas literature-review \
  --query "retrieval augmented generation" \
  --domain "artificial intelligence" \
  --workflow full
```

#### Idea evaluation

```bash
sciatlas idea-evaluate \
  --idea "LLM-based multi-perspective evaluation for scientific research ideas" \
  --domain "artificial intelligence" \
  --time-range 2020-2025 \
  --keyword "high:idea evaluation" \
  --keyword "middle:LLM as a judge" \
  --top-k 10 \
  --workflow flash
```

```bash
sciatlas idea-evaluate \
  --idea "LLM-based multi-perspective evaluation for scientific research ideas" \
  --workflow full
```

The default hosted workflow uses a lexical prefilter and model reranking. You can also run `python run_rubric.py --idea "your research idea"` from the checkout. See the [implementation notes](docs/idea_evaluate_remove_local_models_summary_zh.md) for model and service requirements.

#### Idea generation

```bash
sciatlas idea-generate \
  --query "knowledge editing for large language models" \
  --domain "artificial intelligence" \
  --workflow flash
```

```bash
sciatlas idea-generate \
  --query "knowledge editing for large language models" \
  --domain "artificial intelligence" \
  --workflow full \
  --top-k 5
```

<a id="-visual-pages"></a>

## Visual pages

`sciatlas board` reads the saved runs and builds `runs/board.html`. It also writes a `report.html` for each listed run, including older runs and commands that saved only Markdown and JSON. The pages embed their data, fonts, styles and scripts so you can open them offline.

[![Research board with saved runs on the left and papers grouped by topic and year on the right](imgs/atlas-board.png)](imgs/atlas-board.png)

```sh
sciatlas board --open
sciatlas board --limit 40
```

The default board shows up to 80 runs. Set `SCIATLAS_PAGES=off` to skip automatic page generation while running commands. You can still build the board explicitly later.

<details>
<summary>See a paper search, an idea and a search plan</summary>

<table>
  <tr>
    <td width="50%"><img src="imgs/atlas-search.png" alt="Ranked records beside their paper map"></td>
    <td width="50%"><img src="imgs/atlas-idea.png" alt="A proposal and the publication years of its supporting papers"></td>
  </tr>
  <tr>
    <td align="center"><em>Ranked papers and their map</em></td>
    <td align="center"><em>A generated idea and its evidence</em></td>
  </tr>
</table>

<p align="center">
  <img src="imgs/atlas-plan.png" alt="Keyword, title and reference anchors with their weights" width="72%">
</p>

<p align="center">
  <em>Inspect keyword, title and reference weights with <code>sciatlas build-plan</code>.</em>
</p>

</details>

<a id="-terminal-dialog"></a>

## Terminal dialog

```sh
sciatlas chat
```

Type a CLI command without the `sciatlas` prefix, or type a topic to run `paper-search`. Use `/runs` to list results, `/open 2` to read a saved page, `/open board` for the board and `/exit` to leave. `/help` lists the remaining shortcuts.

<details>
<summary>Terminal preview and preferences</summary>

<img src="imgs/atlas-dialog.png" width="680" alt="A search command, its framed reply and the saved runs in the terminal dialog.">

`sciatlas dialog` is an alias. Tab completion and `NO_COLOR` are supported. Set `SCIATLAS_DIALOG_HISTORY=off` to disable history in `~/.sciatlas/dialog_history`.

</details>

## Editable skills

A CLI skill is a JSON preset. Check its expanded command with `--dry-run` before starting a workflow.

```sh
sciatlas skill list
sciatlas skill show literature-review
sciatlas skill run --dry-run literature-review --query "open world agent"
sciatlas skill init my-review --from literature-review
```

Edit `./skills/my-review.json` and run `sciatlas skill run my-review --query "your topic"`. Presets in `./skills/`, `~/.sciatlas/skills/` and directories in `SCIATLAS_SKILLS_DIR` can override the built-ins. The full presets are `literature-review-full`, `idea-evaluate-full` and `idea-generate-full`.

<a id="agent-skill"></a>

## Agent skills

The [agent skill pack](agent-skill/) supplies task instructions for Codex, Claude Code and other clients that read `SKILL.md`. Follow the [setup guide](agent-skill/README.md#use) for the skill you need, start a new session and describe the research goal.

| If you want to… | Start with | You will get… |
|---|---|---|
| Check a topic before committing more time | `sciatlas-quick-paper-search` | A small evidence-backed paper set and the best next step |
| Build a reading path, paper map, related-work section, or review | `sciatlas-literature-review` | An outline, evidence packs, or a formal review |
| Test whether an idea overlaps with prior work | `sciatlas-idea-grounding` | A prior-art matrix, differentiation risks, and next queries |
| Decide whether an idea or paper is worth pursuing | `sciatlas-idea-evaluate` | Automated review, reviewer/rubric evidence, and revision advice |
| Find research directions from a topic | `sciatlas-idea-generate` | Literature-grounded idea seeds and validation directions |
| Explain how a field has changed over time | `sciatlas-trend-report` | A timeline, representative papers, and emerging signals |
| Summarize a researcher's work from retrieved papers | `sciatlas-researcher-review` | A profile based on retrieved publications |

The agent reads the saved artifacts and cites the evidence it finds. The three long workflows start in `flash` mode. Ask for `full` when you need broader coverage. Keep credentials and run data outside the skill directory.

<details>
<summary>Watch the agent skill demo</summary>

![An agent runs SciAtlas, reads the artifacts and writes a research answer.](imgs/agent-skill-demo.gif)

</details>

## Python client

The [Python package](sciatlas/README.md) reads the same API environment variables. You can also pass `base_url`, `api_key` and `timeout` when constructing `SciAtlasClient`.

```python
from sciatlas import SciAtlasClient

client = SciAtlasClient()

print(client.health())

result = client.search_papers(
    query="open world agent",
    keywords=[{"text": "open world agent", "score": 10}],
    top_k=3,
)

print(result)
```

## Configuration

Use the [environment template](.env.example) to prepare your settings. Export the API variables in the shell that starts the CLI. `sciatlas config` shows the endpoint, run directory and whether a token is configured.

| Setting | Purpose |
|---|---|
| `SCIATLAS_API_BASE_URL` | Set this to `https://sciatlas.openkg.cn` for the hosted API |
| `SCIATLAS_API_KEY` | Your personal [API token](https://sciatlas.openkg.cn/register) |
| `SCIATLAS_TIMEOUT` | Request timeout in seconds, default `900` |
| `SCIATLAS_RUNS_DIR` | Run directory, default `./runs` |
| `SCIATLAS_PAGES` | Set to `off` to skip automatic HTML generation |
| `SCIATLAS_DIALOG_HISTORY` | Set to `off` to disable terminal history |

<details>
<summary>Model settings for keyword extraction and research workflows</summary>

Core retrieval uses built-in keyword extraction until you configure a model. The long workflows have additional requirements. Check the [workflow setup guide](agent-skill/README.md#runtime-prerequisites) before starting one.

```bash
export LLM_PROVIDER="chat_completions"
export LLM_API_KEY="your-provider-api-key"
export LLM_BASE_URL="https://your-provider-or-gateway.example/v1"
export LLM_MODEL="your-model-name"
# Optional when your provider uses a custom endpoint or auth header:
# export LLM_CHAT_COMPLETIONS_URL="https://your-provider-or-gateway.example/v1/chat/completions"
# export LLM_AUTH_HEADER="x-api-key: your-provider-api-key"
export LLM_TIMEOUT=180
export LLM_TEMPERATURE=0.7
export LLM_MAX_TOKENS=512
```

Use `LLM_CHAT_COMPLETIONS_URL` for a full endpoint, `LLM_AUTH_HEADER` for custom authentication and `LLM_HTTP_HEADERS` for additional headers encoded as JSON.

</details>

<details>
<summary>OpenAlex metadata and GROBID for PDFs</summary>

Set `OA_API_KEY` and `OPENALEX_MAILTO` when using OpenAlex metadata.

PDF parsing uses the hosted SciAtlas cloud GROBID service (`https://sciatlas.openkg.cn/v1/grobid`) by default and reuses `SCIATLAS_API_KEY`, so no local deployment is required.

If you prefer to self-host GROBID (for example, in an offline or private environment), start a local container and set `GROBID_BASE_URL` (SciAtlas credentials are never sent to self-hosted endpoints):

```sh
docker pull lfoppiano/grobid:latest
docker run -d --rm --name grobid -p 127.0.0.1:8070:8070 lfoppiano/grobid:latest
curl http://127.0.0.1:8070/api/isalive
export GROBID_BASE_URL="http://127.0.0.1:8070"
```

On Windows CMD, use `set GROBID_BASE_URL=http://127.0.0.1:8070`.

</details>

## Troubleshooting

| Symptom | What to check |
|---|---|
| `health` works but retrieval returns 401 | Health checks are public. Run `sciatlas config` and check the token in the current shell. |
| Verification email is missing | Check the email address, spam folder and resend interval. |
| A search takes too long | Try `--top-k 3 --top-keywords 0 --max-titles 0 --max-refs 0 --bias-exploration low` with an explicit keyword. |
| Windows cannot find `sciatlas` | Run `.venv\Scripts\sciatlas.exe -h` or reinstall from the repository root with `.venv\Scripts\python.exe -m pip install -e ./sciatlas`. |
| A run has no HTML page | Run `sciatlas board --open` with the same runs directory and check the board limit. |

## Outputs and artifacts

A retrieval run saves files under `runs/<run_id>/`. The exact set depends on the command.

| File | Description |
|---|---|
| `plan.json` | Structured search plan |
| `request.json` | Full request sent to SciAtlas API |
| `response.json` | Saved API response, with source-author lists compacted when needed |
| `summary.txt` | Short summary |
| `report.md` | User-facing Markdown report |
| `report.html` | Self-contained visual page of the run (see [Visual Pages](#visual-pages)) |
| `metadata.json` | Runtime metadata |

## About SciAtlas

The [SciAtlas paper](https://arxiv.org/abs/2605.22878) describes how the graph connects papers, authors, institutions, venues, keywords and citations. A four-level taxonomy organizes research into domains, fields, subfields and topics.

[Watch the project video (MP4)](https://github.com/zjunlp/SciAtlas/blob/main/imgs/SciAtlas-video.mp4) · [API health](https://sciatlas.openkg.cn/healthz) · [Report an issue](https://github.com/zjunlp/SciAtlas/issues)

<details>
<summary>Project video, graph schema and research fields</summary>

<video src="https://raw.githubusercontent.com/zjunlp/SciAtlas/main/imgs/SciAtlas-video.mp4" width="100%" controls playsinline preload="none"></video>

![The graph links papers with authors, institutions, venues, keywords and research topics.](imgs/schema.png)

![Distribution of fields across the SciAtlas knowledge graph.](imgs/field_distribution_pie.png)

</details>

<a id="news"></a>

<details>
<summary>Release notes and roadmap</summary>

- **December 2026** — Added offline reports, a research board and a terminal dialog. Released the [standalone DSH plugin](https://github.com/zjunlp/SciAtlas-dsh).
- **October 2026** — Added the original DSH prototype and removed local embedding and reranking model requirements from the hosted evaluation workflow.
- **September 2026** — Released SciAtlasEval v2 under [data/](data/).

Planned work includes new knowledge sources such as datasets and code, downstream evaluation benchmarks and more frequent graph updates.

</details>

## Development

```text
SciAtlas/
  README.md / README_zh.md       # project documentation
  .env.example                   # root runtime configuration template
  requirements.txt
  run_sciatlas.py                # lightweight local runner
  agent-skill/                   # portable Agent Skill pack
  docs/api/                      # unified static API and CLI documentation site
  imgs/                          # README figures
  sciatlas/                      # pip-installable SciAtlas client package
    pyproject.toml
    src/sciatlas/                # packaged CLI, client, config, and skills
      dialog.py                  # conversational terminal (sciatlas chat)
      web/                       # visual pages: data adapters, renderer, embedded JS/CSS/fonts
    core/ search/ tasks/         # retrieval planning and workflow logic
    evidence/ llm/ renderers/    # PDF evidence, optional LLM, report rendering
    examples/ tests/
  workflow_shared/kg_search/     # shared retrieval, candidate fusion and graph ranking
  literature_review_pipeline/    # literature reviews
  review_pipeline/               # automated evaluation
  sciatlas_idea_gen/             # idea generation
  references/search/             # reference KG search implementation
  runs/                          # generated CLI outputs
```

From the repository root, use `python run_sciatlas.py -h` to inspect the local CLI. The [package guide](sciatlas/README.md#development) covers editable installation.

## Citation

```bibtex
@misc{qiao2026sciatlascomputableatlasscience,
      title={SciAtlas: A Computable Atlas of Science for Knowledge-Grounded AI Research},
      author={Shuofei Qiao and Yunxiang Wei and Busheng Zhang and Mengru Wang and Jiazheng Fan and Huadong Jian and Bin Wu and Shumin Deng and Yida Xue and Zifan Cheng and Xiang Chen and Dan Zhang and Junfeng Fang and Ningyu Zhang and Keyan Ding and Qiang Zhang and Jeff Z. Pan and Emine Yilmaz and Huajun Chen},
      year={2026},
      eprint={2605.22878},
      archivePrefix={arXiv},
      primaryClass={cs.AI},
      url={https://arxiv.org/abs/2605.22878},
}
```

## License

[MIT](LICENSE)
