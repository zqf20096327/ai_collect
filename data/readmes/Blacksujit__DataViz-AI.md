<div align="center">

<img src="docs/banner.svg" alt="DataViz AI: your sales file, turned into a Reel your customers stop for" width="100%">

<h3>Drop in a sales file. Get a 20-second Reel with your best story, a voice-over and music.<br>Every figure in it comes from your rows, and the file never leaves your browser.</h3>

[![Try it](https://img.shields.io/badge/Try_it-dataviz.sujit.top-ffb000?style=for-the-badge&labelColor=111111)](https://dataviz.sujit.top)
[![Stars](https://img.shields.io/github/stars/Blacksujit/DataViz-AI?style=for-the-badge&labelColor=111111&color=ffb000)](https://github.com/Blacksujit/DataViz-AI/stargazers)
[![Tests](https://img.shields.io/github/actions/workflow/status/Blacksujit/DataViz-AI/ci.yml?branch=master&style=for-the-badge&label=tests&labelColor=111111)](https://github.com/Blacksujit/DataViz-AI/actions)
[![Good first issues](https://img.shields.io/github/issues/Blacksujit/DataViz-AI/good%20first%20issue?style=for-the-badge&label=good%20first%20issues&labelColor=111111&color=15803d)](https://github.com/Blacksujit/DataViz-AI/issues?q=is%3Aopen+label%3A%22good+first+issue%22)

**[Try it](#try-it-in-30-seconds)** &nbsp;·&nbsp; **[What you get](#what-you-get)** &nbsp;·&nbsp; **[Why it's different](#why-its-different)** &nbsp;·&nbsp; **[Run it yourself](#run-it-yourself)** &nbsp;·&nbsp; **[How it works](#how-it-works)** &nbsp;·&nbsp; **[Contribute](#contribute)** &nbsp;·&nbsp; **[Roadmap](#roadmap)**

<a href="https://dataviz.sujit.top"><img src="docs/images/landing.png" width="860" alt="The DataViz AI home page: a sales file drop zone next to a phone playing a sales video"></a>

</div>

## Who it's for

The owner of a shop, café, sweet shop, boutique or online store who has a year of sales in a spreadsheet and no
time or editor to turn it into something people watch. Dashboards have to be read. Reels get watched.

DataViz AI reads the file, finds the stories worth telling (your best month, your festival week, what sold most, what is
rising) and turns the strongest three into a short video for Instagram Reels, WhatsApp Status, the feed or YouTube.

## Try it in 30 seconds

1. Open **[dataviz.sujit.top](https://dataviz.sujit.top)**.
2. Drop a CSV or Excel export with a date and an amount for each sale, or pick a sample shop:
   [toy shop](https://dataviz.sujit.top/studio?sample=toys) ·
   [sweet shop](https://dataviz.sujit.top/studio?sample=sweets) ·
   [café](https://dataviz.sujit.top/studio?sample=cafe) ·
   [boutique](https://dataviz.sujit.top/studio?sample=boutique).
3. Pick a style, change any line of the script, and download.

No account. Three free videos a month. The sweet shop, café and boutique use made-up figures; the toy shop uses a
public sample sales file.

## What you get

<div align="center">
<img src="docs/images/examples.png" width="860" alt="Four sample videos: a toy shop, a sweet shop, a café and a boutique, each showing its best month">
</div>

- **The story, found for you.** Best month, how many times an average month it was, whether it repeats from last
  year, and the product that led. Shorter files get a falling-quarter, new-best-seller or steady-growth story.
- **A finished video.** Voice-over, music composed from your own numbers, captions, your colour and logo.
- **Every shape.** 9:16 for Reels and Status, 1:1 for the feed, 16:9 for YouTube, plus a PNG infographic and a caption.
- **Seven styles**, previewed with your figures before you edit: Cinematic, Kinetic, Classic, Daylight, Ledger, Blueprint, Festive.

<div align="center">
<img src="docs/images/findings.png" width="49%" alt="What it found: sales by month with the peak in marigold, best month and top product share">
<img src="docs/studio.png" width="49%" alt="The editor: video preview, scene strip and an editable script">
</div>

## Why it's different

<div align="center">
<img src="docs/images/figure-check.png" width="760" alt="A voice-over line with 4.5x flagged in red because it is not in the file, and the Download button disabled">
</div>

- **It won't post a number that isn't in your file.** Code adds up every figure. No model writes a number. If you type
  one that doesn't match your rows, the studio flags it and won't download until it's fixed.
- **Your file stays on your device.** Reading, rendering, the voice and the export all run in your browser. There is
  no upload endpoint.
- **It's free and open source.** Run it yourself, change it, or have the team make the videos for you
  ([pricing](https://dataviz.sujit.top/pricing)).

Image and video models still draw wrong numbers: in [IGenBench](https://arxiv.org/abs/2601.04498) the best model
tested passed every check on only 49% of images. So the split here is simple: **code owns the data, models own the look.**

## Run it yourself

Node 20.9 or newer:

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

**What the file needs:** a date column and an amount column. The full year story needs one calendar year with a month
at least 1.3 times the average of the others. Other inputs (shares, rankings, short series) get a simpler five-scene ad.

## How it works

```mermaid
flowchart LR
  subgraph Browser["Your browser"]
    IN[CSV, Excel or a sentence] --> S[story.js and season.js<br/>facts, story and script]
    S --> P[ad.js<br/>scene plan]
    P --> R[canvas renderers<br/>seven styles]
    P --> TTS[Kokoro-82M<br/>voice in a web worker]
    S --> M[mixer.js<br/>music from your numbers]
    M --> A[audio.js]
    TTS --> A
    R --> X[export.js<br/>MP4 or WebM]
    A --> X
    S --> CK[checks.js<br/>every figure in the script<br/>must be in the data]
    CK --> X
  end
```

The site is a static Next.js export. The voice model is downloaded to the browser on first play (about 90 to 330 MB).

**Designed for people and coding agents.** [`DESIGN.md`](DESIGN.md) holds the colours, type, spacing, components and
purpose-named motion tokens in the [DESIGN.md format](https://github.com/google-labs-code/design.md), with a W3C token
export in [`tokens/motion.tokens.json`](tokens/motion.tokens.json). Every change starts as a [spec](docs/specs/).

<details>
<summary><b>Models, benchmarks and notebooks</b></summary>
<br>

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

Asked to write the drawing code for our scenes without training, an open 7B coding model passed **0 of 16** programs.
That is why code draws the video today. Method and targets: [docs/BENCHMARKS.md](docs/BENCHMARKS.md).

| Notebook | What the run showed | Open |
|---|---|---|
| [Story writer](training/train_story_writer.ipynb) | Scripts passing every rule: 5% untrained, **78.5%** after training | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Blacksujit/DataViz-AI/blob/master/training/train_story_writer.ipynb) |
| [Ad copy](training/train_ad_script.ipynb) | **97%** of 200 held-out outputs pass the checks | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Blacksujit/DataViz-AI/blob/master/training/train_ad_script.ipynb) |
| [Scene coder baseline](training/scene_baseline.ipynb) | Untrained coder model: 0 of 16 programs pass | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Blacksujit/DataViz-AI/blob/master/training/scene_baseline.ipynb) |
| [Music library](training/music_library.ipynb) | Nine 30-second tracks in under five minutes | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Blacksujit/DataViz-AI/blob/master/training/music_library.ipynb) |

Full numbers: [docs/NOTEBOOKS.md](docs/NOTEBOOKS.md). The data-locked AI visuals plan is in
[spec 008](docs/specs/008-data-locked-generation.md).

</details>

<details>
<summary><b>Project layout</b></summary>
<br>

| Path | What it is |
|---|---|
| `src/engine/` | Parsing, stories, scene planning, rendering, mixer, checks, export |
| `src/components/site/` | Landing page, live sample videos, sample shops |
| `src/components/app/`, `src/ui/` | Studio screens and shadcn/ui components |
| `src/app/` | Next.js pages: landing, studio, pricing, and the previous studio at `/classic` |
| `bench/` | Benchmark inputs, runner and results |
| `training/` | Model training, evaluation and probes |
| `docs/specs/` | Spec-driven plan: what is built next and why |
| `legacy/`, `adstudio/`, `Code-notebooks/` | The original Flask app, video-model pipeline skeleton and experiments |

</details>

## Contribute

DataViz AI is built in the open, and there's plenty a first contribution can do:

- **Add a sample shop** for a kind of business we don't cover yet (`src/components/site/shops.js`).
- **Add a story type** the engine doesn't find yet, like a slow season (`src/engine/season.js` and `fact-render.js`).
- **Add a style** to the seven video styles (a palette in `src/engine/season-kinetic.js`, like Festive).
- **Send a file it reads wrongly**, with names and figures replaced, using the
  [wrong file form](https://github.com/Blacksujit/DataViz-AI/issues/new?template=wrong-file.yml).

Start with a [good first issue](https://github.com/Blacksujit/DataViz-AI/issues?q=is%3Aopen+label%3A%22good+first+issue%22)
and read [CONTRIBUTING.md](CONTRIBUTING.md). There's one rule that never bends: a figure that isn't in the data never
reaches the screen.

If DataViz AI is useful to you, [give it a star](https://github.com/Blacksujit/DataViz-AI/stargazers). It helps other
shop owners and developers find it.

## Roadmap

**Working today**

- [x] Sales-year story from CSV or Excel, with a column picker: 12 monthly rows, April-to-March years, lakh and crore
- [x] Fourteen kinds of fact, each with its own scene: peak month, two seasons, steady year, year on year, best day,
      best week, busiest weekday, festival week, top seller, rising star, streak, milestone, daily rate, biggest order
- [x] Fact cards in the studio, three kinds of opener, and an end card that says where every number came from
- [x] Falling-quarter, new-best-seller and steady-growth stories
- [x] Editor, saved brand, caption and export in three shapes, plus five 4:5 cards for carousels
- [x] Voice-over and music composed from the data
- [x] Seven styles (Festive is the newest), live sample shops, figure check that blocks a wrong number
- [x] Hindi script and captions, with every figure exactly as in the file
- [x] My videos, offline use after one visit, install from the browser

**Next** (help welcome)

- [ ] A Hindi voice-over ([issue 19](https://github.com/Blacksujit/DataViz-AI/issues/19))
- [ ] A pharmacy sample shop ([issue 16](https://github.com/Blacksujit/DataViz-AI/issues/16)) and Tally and Vyapar exports ([issue 17](https://github.com/Blacksujit/DataViz-AI/issues/17)), both being built by a contributor
- [ ] Generated backing tracks as a music option
- [ ] Data-locked AI visuals ([spec 008](docs/specs/008-data-locked-generation.md))

## Limitations

- The full story needs twelve months in a row. With a month missing, the studio says which one and tells a simpler story.
- The AI voice downloads about 92 MB on phones and up to 330 MB on computers on first use, and sounds flat on some lines.
- Trained models are not in the app yet.
- Not yet tested on a wide range of real phones or real business exports.

## Background

Started at the 100x Engineers GenAI Buildathon. The brief, the first Flask version and the research notebooks are in
[docs/HISTORY.md](docs/HISTORY.md), with a [walkthrough video](https://youtu.be/G9khu1KDEic). Related research:
[Data Player](https://arxiv.org/abs/2308.04703), [Data Director](https://arxiv.org/abs/2408.03876) and
[DataReel](https://arxiv.org/pdf/2604.25220); more in [docs/RESEARCH.md](docs/RESEARCH.md).

## Licence

An MIT-based licence with added conditions on credit and use. Read [LICENSE](LICENSE) before you reuse the code.

## Credits

| Work | Licence | How it is used |
|---|---|---|
| [read-excel-file](https://gitlab.com/catamphetamine/read-excel-file) | MIT | reading .xlsx files |
| [shadcn/ui](https://github.com/shadcn-ui/ui) | MIT | interface components |
| [Lucide](https://github.com/lucide-icons/lucide) | ISC | icons |
| [Hanken Grotesk](https://fonts.google.com/specimen/Hanken+Grotesk) and [JetBrains Mono](https://www.jetbrains.com/lp/mono/), via [Fontsource](https://fontsource.org) | OFL 1.1 | interface text and figures |
| [design.md](https://github.com/google-labs-code/design.md) | Apache-2.0 | format of DESIGN.md |
| [IBM Carbon motion](https://carbondesignsystem.com/elements/motion/overview/) | Apache-2.0 | basis for the motion durations and curves |
| [Sonic Pi samples](https://github.com/sonic-pi-net/sonic-pi/tree/dev/etc/samples) (freesound.org contributors and Arovane) | CC0 1.0 | drums, melody key and effects in the mixer |
| [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) | Apache-2.0 | voice-over |
| [ACE-Step 1.5](https://github.com/ACE-Step/ACE-Step-1.5) | MIT | backing-track library (`training/music_library.ipynb`, not yet in the app) |

## Star history

[![Star history](https://api.star-history.com/svg?repos=Blacksujit/DataViz-AI&type=Date)](https://star-history.com/#Blacksujit/DataViz-AI&Date)
