<div align="center">

<img src="docs/banner.svg" alt="DataViz AI" width="100%">

<h3>Turn a sales export into a narrated video. Every number comes from your file.</h3>

[![Live demo](https://img.shields.io/badge/Live_demo-try_it-ff8a4c?style=for-the-badge&labelColor=1a1a1a)](https://dataviz-ai-sujit.fly.dev)
[![Stars](https://img.shields.io/github/stars/Blacksujit/DataViz-AI?style=for-the-badge&labelColor=1a1a1a&color=ffa826)](https://github.com/Blacksujit/DataViz-AI/stargazers)
[![Tests](https://img.shields.io/github/actions/workflow/status/Blacksujit/DataViz-AI/ci.yml?branch=master&style=for-the-badge&label=tests&labelColor=1a1a1a)](https://github.com/Blacksujit/DataViz-AI/actions)
[![License](https://img.shields.io/badge/license-MIT-3B82F6?style=for-the-badge&labelColor=1a1a1a)](LICENSE)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-35e0a1?style=for-the-badge&labelColor=1a1a1a)](CONTRIBUTING.md)

**[Why](#why-this-exists)** &nbsp;·&nbsp; **[First principles](#the-problem-from-first-principles)** &nbsp;·&nbsp; **[Features](#features)** &nbsp;·&nbsp; **[Quick start](#quick-start)** &nbsp;·&nbsp; **[Architecture](#architecture)** &nbsp;·&nbsp; **[Models](#models-and-benchmarks)** &nbsp;·&nbsp; **[Notebooks](#notebooks)** &nbsp;·&nbsp; **[Roadmap](#roadmap)** &nbsp;·&nbsp; **[Contributing](#contributing)**

<img src="docs/demo.gif" width="300" alt="A 25-second sales video made from the sample sales file">

</div>

## Why this exists

A small business has its year in a spreadsheet and no editor to turn it into something people watch. Dashboards need
to be read, and image and video models can draw the wrong number. In [IGenBench](https://arxiv.org/abs/2601.04498), the
best model tested passed every check on only 49% of images.

So DataViz AI splits the job. **Code owns the data. Models own the look.**

## The problem, from first principles

A sales video is four things: facts, a story, pictures and sound. For each one we ask what has to be true, then give
the job to the simplest tool that can guarantee it.

| What has to be true | What follows | How it is checked |
|---|---|---|
| A wrong number is worse than no video | Arithmetic is plain code, never a model | A figure that is not in your data blocks the export |
| Digits on screen must be exact | Code draws every chart and label | [Spec 008](docs/specs/008-data-locked-generation.md) sets the gate for letting a model restyle them |
| A model may word a story but may invent | Its lines pass a grounding filter or are dropped | Held-out businesses in [training](docs/BENCHMARKS.md) |
| Sales files are private | Everything that reads the file runs in your browser | No upload endpoint exists |
| A small business cannot pay for GPUs per video | Render on the viewer's device; train on free tiers | The app is a static site |

We test a model before trusting it. Asked to write the drawing code for our scenes without any training, an open 7B
coding model passed **0 of 16** programs. That is why code draws the video today.

## Features

- **Drop in a CSV or Excel file.** If the columns are unfamiliar, you point at the date and the amount.
- **It finds the story.** Best month, how far above the others it was, whether it happened the year before, and what sold most.
- **Six video styles**, two of them light, previewed with your own figures before you edit.
- **You control it.** Script, voice, music, colour, logo and scene length. A figure that is not in your data blocks the export.
- **Music made from your numbers**, plus an AI voice-over that runs in your browser.
- **Ready to post.** 9:16, 1:1 or 16:9 video, a PNG infographic and a caption.
- **Private and free.** Your file is never uploaded. No account.

<div align="center">
<img src="docs/images/findings.png" width="49%" alt="What it found in the file, with a style picker">
<img src="docs/studio.png" width="49%" alt="The editor: preview, scene strip and script">
</div>

<details>
<summary><b>See three of the styles</b> (top to bottom: Cinematic, Kinetic, Classic)</summary>
<br>
<img src="docs/images/styles.png" width="600" alt="Four scenes in each of the three styles">
</details>

## Quick start

Just want a video? [Open the live demo](https://dataviz-ai-sujit.fly.dev/studio) and press **Try sample sales**.

To run it yourself (Node 20.9 or newer):

```bash
git clone https://github.com/Blacksujit/DataViz-AI.git
cd DataViz-AI
npm install
npm run dev      # http://localhost:3000
```

```bash
npm test         # unit tests
npm run bench    # data-reading and story benchmarks
npm run build    # static site in out/
docker build -t dataviz-ai . && docker run -p 8080:8080 dataviz-ai
```

**What the file needs:** a date column, an amount column, at least one full calendar year, and a month at least 1.3
times the average of the others. Other inputs (shares, rankings, short series) get a simpler five-scene ad.

## Architecture

### Running today

```mermaid
flowchart LR
  subgraph Browser["Your browser"]
    IN[Sentence or CSV] --> S[story.js<br/>facts and chart choice]
    IN --> SF[season.js<br/>sales-year facts and script]
    S --> P[ad.js<br/>scene plan]
    SF --> P
    P --> R[canvas renderers<br/>four sales-year styles]
    PH[Your photo] --> R
    P --> TTS[Kokoro-82M<br/>voice in a web worker]
    SF --> M[mixer.js<br/>music composed from your numbers]
    M --> A[audio.js<br/>music, effects and voice]
    TTS --> A
    R --> X[export.js<br/>MP4 or WebM]
    A --> X
  end
  D[Scene description only] --> HF[Z-Image-Turbo<br/>Hugging Face ZeroGPU]
  HF --> R
```

The app is a static Next.js export served by nginx. Only the scene description leaves the browser, and only if you
ask for an AI backdrop. The voice model is downloaded to the browser on first play (about 90 to 330 MB).

**Sound.** The mixer sets tempo, major or minor key, drum kit and melody from your series: one note per value, higher
for more. It plays CC0 drum samples, or synthesises them if they cannot load.

### Being built: data-locked generation

```mermaid
flowchart LR
  D[CSV or sentence] --> E[Data engine]
  E --> C[Flat control chart]
  E --> M[Mark masks]
  C --> G[FLUX.2 klein 4B<br/>paints material and light]
  U[Style words] --> G
  G --> Q{Fidelity gate<br/>bars match data?}
  M --> Q
  Q -- no --> G
  Q -- yes --> K[Draw exact text, figures<br/>and your product]
  K --> V[Animate by mask<br/>and export]
```

Design and ship thresholds: [spec 008](docs/specs/008-data-locked-generation.md). This path is not in the app yet.

## Models and benchmarks

| Role | Model | State |
|---|---|---|
| Voice-over | [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) | in the app |
| AI backdrop | [Z-Image-Turbo](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo) | in the app, for the shorter non-sales-year ads |
| Ad copy | LoRA on Qwen2.5-0.5B, trained by us | trained, not in the app |
| Infographic look | [FLUX.2 klein 4B](https://huggingface.co/black-forest-labs/FLUX.2-klein-4B) | probe written, not run |
| Backing tracks | [ACE-Step 1.5 turbo](https://github.com/ACE-Step/ACE-Step-1.5) | nine tracks generated, not in the app |

| Benchmark | Result |
|---|---|
| Reading figures from text, 20 unseen inputs | 11 read correctly, **0 wrong charts** (target: 90% read) |
| Story model scripts that break no rule, 200 unseen cases | 78.5% (untrained: 5.0%) |

Method, targets, training notes and what has not been run: **[docs/BENCHMARKS.md](docs/BENCHMARKS.md)**.

![Last frame of each scene: our templates, ChatGPT and Gemini](docs/images/scene-comparison.png)

A quality reference, not a like-for-like benchmark: our row is code written with an AI assistant (Claude) and revised
many times against a checker, while ChatGPT and Gemini had one attempt each. [Method](docs/specs/014-benchmark.md).

## Notebooks

Runs from 29 December 2026, all on free GPUs. Full numbers: [docs/NOTEBOOKS.md](docs/NOTEBOOKS.md).

| Notebook | What the run showed | Open |
|---|---|---|
| [Story writer](training/train_story_writer.ipynb) | Scripts passing every rule: 5% untrained, **78.5%** after training; hooks became less varied ([run](https://www.kaggle.com/code/sujitnirmal/dataviz-story-writer-v2)) | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Blacksujit/DataViz-AI/blob/master/training/train_story_writer.ipynb) [![Kaggle](https://kaggle.com/static/images/open-in-kaggle.svg)](https://kaggle.com/kernels/welcome?src=https://github.com/Blacksujit/DataViz-AI/blob/master/training/train_story_writer.ipynb) |
| [Ad copy](training/train_ad_script.ipynb) | **97%** of 200 held-out outputs pass the checks | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Blacksujit/DataViz-AI/blob/master/training/train_ad_script.ipynb) [![Kaggle](https://kaggle.com/static/images/open-in-kaggle.svg)](https://kaggle.com/kernels/welcome?src=https://github.com/Blacksujit/DataViz-AI/blob/master/training/train_ad_script.ipynb) |
| [Scene coder baseline](training/scene_baseline.ipynb) | Untrained coder model: 0 of 16 programs pass ([run](https://www.kaggle.com/code/sujitnirmal/dataviz-scene-coder-baseline)) | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Blacksujit/DataViz-AI/blob/master/training/scene_baseline.ipynb) [![Kaggle](https://kaggle.com/static/images/open-in-kaggle.svg)](https://kaggle.com/kernels/welcome?src=https://github.com/Blacksujit/DataViz-AI/blob/master/training/scene_baseline.ipynb) |
| [Music library](training/music_library.ipynb) | Nine 30-second tracks in under five minutes ([run](https://www.kaggle.com/code/sujitnirmal/notebookf350d98489)) | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Blacksujit/DataViz-AI/blob/master/training/music_library.ipynb) [![Kaggle](https://kaggle.com/static/images/open-in-kaggle.svg)](https://kaggle.com/kernels/welcome?src=https://github.com/Blacksujit/DataViz-AI/blob/master/training/music_library.ipynb) |

## Roadmap

**Working today**

- [x] Sales-year story from CSV or Excel, with a column picker
- [x] Editor, saved brand, caption and export
- [x] Voice-over and music composed from the data
- [x] Six styles, including ledger paper and blueprint
- [x] My videos: the last eight exports, kept on your device
- [x] Opens offline after one visit, and installs from the browser
- [x] Stories for a falling three months, a new best seller and steady growth

**Next** (help welcome)

- [ ] Generated backing tracks as a music option
- [ ] Run the voice [listening test](https://dataviz-ai-sujit.fly.dev/listen) with at least 10 people
- [ ] Voices in more languages (the voice library in use speaks English only)
- [ ] Data-locked AI visuals ([spec 008](docs/specs/008-data-locked-generation.md))

## How we build

- **Spec first.** Every change starts as a [spec](docs/specs/): problem, behaviour, acceptance checks.
- **Test before GPU.** No training run starts until its data and its test exist.
- **Written procedures.** Features, wrong figures, training runs and releases each follow an [SOP](docs/SOP.md).
- **Mistakes are recorded.** [`bench/ledger.jsonl`](bench/ledger.jsonl) keeps each one, its fix and whether it is open.

## Project layout

| Path | What it is |
|---|---|
| `src/engine/` | Parsing, sales-year story, scene planning, rendering, mixer, export |
| `src/app/` | Next.js pages: landing, studio, pricing, and the previous studio at `/classic` |
| `src/components/`, `src/ui/` | Studio screens and shadcn/ui components |
| `bench/` | Benchmark inputs, runner and results |
| `training/` | Model training, evaluation and probes |
| `docs/specs/` | Spec-driven plan: what is built next and why |
| `adstudio/` | Python skeleton for the video-model pipeline ([plan](docs/PLAN.md)) |
| `Code-notebooks/` | Model experiments ([audit](docs/NOTEBOOK_AUDIT.md)) |
| `project-system-design/` | Original system design |
| `data/`, `example-prompts/`, `assets-of-app/` | Sample data, prompts and screenshots |
| `legacy/` | The original Flask app |
| `docs/HISTORY.md` | Hackathon brief, first version and notebooks |

## Limitations

- The full story needs at least one calendar year and a month that stands out.
- The AI voice downloads about 92 MB on phones and up to 330 MB on computers on first use and sounds flat on some lines.
- Trained models are not in the app yet.
- Not tested on a range of real phones or real business exports.

## Contributing

Issues and pull requests are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) explains the setup and the one rule that
matters: a figure that is not in the data never reaches the screen.

If DataViz AI is useful to you, [give it a star](https://github.com/Blacksujit/DataViz-AI/stargazers). It helps other
people find it.

## Background

Started at the 100x Engineers GenAI Buildathon. The brief, the first Flask version and the research notebooks are in
[docs/HISTORY.md](docs/HISTORY.md), with a [walkthrough video](https://youtu.be/G9khu1KDEic). Related research:
[Data Player](https://arxiv.org/abs/2308.04703), [Data Director](https://arxiv.org/abs/2408.03876) and
[DataReel](https://arxiv.org/pdf/2604.25220); more in [docs/RESEARCH.md](docs/RESEARCH.md).

## License

MIT, see [LICENSE](LICENSE).

## Credits

| Work | Licence | How it is used |
|---|---|---|
| [read-excel-file](https://gitlab.com/catamphetamine/read-excel-file) | MIT | reading .xlsx files |
| [shadcn/ui](https://github.com/shadcn-ui/ui) | MIT | interface components |
| [tweakcn](https://github.com/jnsahaj/tweakcn) Darkmatter theme | Apache-2.0 | colours and theme |
| [Lucide](https://github.com/lucide-icons/lucide) | ISC | icons |
| [design.md](https://github.com/google-labs-code/design.md) | Apache-2.0 | format of DESIGN.md |
| [Sonic Pi samples](https://github.com/sonic-pi-net/sonic-pi/tree/dev/etc/samples) (freesound.org contributors and Arovane) | CC0 1.0 | drums, melody key and effects in the mixer |
| [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) | Apache-2.0 | voice-over |
| [ACE-Step 1.5](https://github.com/ACE-Step/ACE-Step-1.5) | MIT | backing-track library (`training/music_library.ipynb`, not yet in the app) |

## Star history

[![Star history](https://api.star-history.com/svg?repos=Blacksujit/DataViz-AI&type=Date)](https://star-history.com/#Blacksujit/DataViz-AI&Date)
