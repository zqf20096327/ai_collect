<a id="readme-top"></a>

<div align="center">

<img src="docs/console.png" alt="AI Reddit Profiler console" width="860">

# AI Reddit Profiler

**Give it a Reddit username. Get an evidence-based profile, written by an LLM that runs on your own machine.**

[![tests](https://github.com/RaymonDev/AI-Reddit-Profiler/actions/workflows/tests.yml/badge.svg)](https://github.com/RaymonDev/AI-Reddit-Profiler/actions/workflows/tests.yml)
![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-3776AB?logo=python&logoColor=white)
![Ollama](https://img.shields.io/badge/LLM-Ollama%20(local)-000000?logo=ollama&logoColor=white)
![Reddit API](https://img.shields.io/badge/data-Reddit%20API-FF4500?logo=reddit&logoColor=white)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

[Quick start](#quick-start) · [Usage](#usage) · [How it works](#how-it-works) · [Performance](#performance) · [Responsible use](#responsible-use)

</div>

---

- **Every claim has a receipt.** Quotes are checked against the user's real posts and comments. Invented ones are dropped, and so are real ones that prove nothing.
- **The LLM never counts.** Activity, time zone, age arithmetic, languages and top subreddits are computed in Python.
- **The AI is 100% local.** Works with any [Ollama](https://ollama.com) chat model. No cloud LLM, no API bill.
- **Reads several batches at once** and remembers what it already read, so repeating a profile takes about a minute.
- **A console that feels like a security tool**, plus a one-shot CLI. Reports in the terminal, Markdown and JSON, in any language.

<div align="center">
<img src="docs/profile.png" alt="Identity table with a verified quote behind each value" width="860">
<br><sub>Real output of the tool. The account and everything it says are fictional, written for this demo.</sub>
</div>

<details>
<summary><b>See the statistics screen</b> (top subreddits, activity heatmap, time zone estimate)</summary>
<br>
<div align="center"><img src="docs/stats.png" alt="Statistics screen" width="860"></div>
</details>

## Quick start

You need Python 3.10+, [Ollama](https://ollama.com/download) and a free Reddit API app.

**1. Get the code and a model**

```sh
git clone https://github.com/RaymonDev/AI-Reddit-Profiler.git
cd AI-Reddit-Profiler
python -m venv .venv
.venv\Scripts\activate            # Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
ollama pull gemma3:4b
```

**2. Add your Reddit credentials**

Create an app of type **script** at <https://www.reddit.com/prefs/apps>, copy `.env.example` to `.env` and fill in:

```ini
ID=your_client_id
SECRET=your_client_secret
```

**3. Run it**

```sh
python main.py
```

## Usage

### Interactive console

```
rprof (gemma3:4b) > profile some_user
rprof (gemma3:4b) > set lang es
rprof (gemma3:4b) > stats some_user
```

| Command | What it does |
|---|---|
| `profile <user> [--refresh] [--fast\|--deep]` | Full AI profile (aliases `scan`, `run`) |
| `stats <user> [--refresh]` | Statistics and self-disclosure signals only, no LLM |
| `models` / `use <model>` | List local models / switch model |
| `show options` / `set <option> <value>` | View / change settings |
| `reports` | List saved reports |
| `help`, `banner`, `clear`, `exit` | |

### One-shot CLI

```sh
python main.py -u some_user                 # full profile
python main.py -u some_user -l es --fast    # Spanish report, single quick pass
python main.py -u some_user --stats         # numbers only, no LLM
python main.py -u some_user --refresh       # ignore the cache, download again
python main.py -h                           # everything else
```

### Settings

Change them with `set` in the console, with a flag, or permanently in `.env`.

| Console | Flag | `.env` | Default | |
|---|---|---|---|---|
| `model` | `-m` | `OLLAMA_MODEL` | auto | Biggest installed chat model under ~10 GB |
| `mode` | `--mode` | `PROFILE_MODE` | `deep` | `deep` reads everything, `fast` is a single pass |
| `lang` | `-l` | `REPORT_LANGUAGE` | English | Language of the report (`es`, `fr`, `de`…) |
| `limit` | `--limit` | `FETCH_LIMIT` | 1000 | Items per Reddit listing |
| `parallel` | `--parallel` | `PARALLEL` | 4 | Batches read at once |
| `ctx` | `--ctx` | `NUM_CTX` | 24576 | LLM context window, in tokens |
| `chunk` | `--chunk` | | 6000 | Tokens of content per batch |
| `maxchunks` | `--max-chunks` | | 60 | Maximum number of batches |
| `temp` | `--temp` | | 0.2 | Sampling temperature |
| `cache` | `--no-cache` | | on | Reuse downloads and batches already read |

### Where things are saved

- `profiles/`: the reports, as `.md` (with a link to every source) and `.json`.
- `cache/`: downloads (reused for 12 hours) and the evidence of each batch already read. New activity only costs the new batches, and a run stopped with Ctrl+C continues where it was.

Both folders and `.env` are git-ignored. Delete them whenever you want.

## How it works

```mermaid
flowchart TD
    A[Reddit API<br>new · top · controversial] --> B[Exact statistics in Python<br>time zone · age clues · languages · self-references]
    A --> C[Batches of posts and comments]
    C -->|4 at once| D[LLM extracts evidence<br>quote · claim · certainty]
    D --> E{Quote verifier}
    E -->|not in the source text| X[dropped]
    E -->|proves nothing| X
    E --> F[LLM writes the profile]
    B --> F
    F --> G{Report verifier<br>quotes and confidence}
    G --> H[Terminal · Markdown · JSON<br>translated if needed]
```

Small local models invent, exaggerate and mix people up. The pipeline is built around that:

- **Structured, bounded output.** Ollama enforces a JSON schema that asks for the quote first and the conclusion after. Lists and strings have a maximum length, so repetition loops cannot run away.
- **Short batches.** Small models extract much better from 6k tokens than from a full context window.
- **Verified quotes.** Each one is looked up in the original text. For name, age, gender, location, education and relationships it must also say something about that attribute: "Let's go" does not prove a location.
- **Strict identity rules.** A name is only reported if the author gives that very name ("I'm Laura"). Facts about somebody else ("your brother") do not count.
- **Calibrated confidence.** `high` needs a first-person statement. Without a quote, age, gender, location and education are `low` at most.
- **Pattern detectors.** First-person sentences ("I grew up in…", "my step-father…") are found by code and handed to the model verbatim, so they do not depend on the model spotting them.
- **Patient downloads.** If Reddit fails on one page, that page is asked for again. If it keeps failing, the profile continues with what it has and says so.

## Performance

Almost all the time goes into the model writing down the evidence. Batches are independent, so in deep mode the app
starts a second, private Ollama server with 4 parallel slots on a random local port and stops it when it is done. Your
own Ollama and its configuration are not modified.

Measured with `gemma3:4b` on an RTX 4060 Laptop GPU (8 GB, 45 W), report translated to Spanish:

| Account | Batches | Reading | Total |
|---|---|---|---|
| ~190 posts and comments | 3 | ~45 s | ~2 min |
| the same account again | 3, reused | 0 s | ~1 min 15 s |
| ~1,750 posts and comments | 32 | 6 min 38 s | 8 min 19 s |

Reading one batch at a time takes about twice as long on the same machine. That is the fallback when the model does not
fit completely in the GPU with the 4 slots (`gemma3:4b` needs ~6 GB of VRAM), or when `OLLAMA_HOST` is a remote server.

It has been tuned and tested with `gemma3:4b`. Larger models usually reason better about who said what: `ollama pull
<model>`, then `use <model>`.

## What changed since v1

<details>
<summary>v1 was a single prompt. v2 is a rewrite.</summary>

| | v1 | v2 |
|---|---|---|
| Data | post bodies and the subreddit of each comment | posts and comments with their context, from three listings, plus karma, trophies, bio and moderated subreddits |
| Numbers | asked to the LLM | computed in Python |
| Analysis | one prompt, free text | evidence batch by batch, then a structured profile |
| Precision | none | every quote verified, calibrated confidence |
| Language | English | any (it reasons in English, then translates) |
| Output | `.txt` | terminal, Markdown and JSON |
| Interface | `input()` | interactive console and CLI |
| Model | hard-coded `llama3` | any local Ollama model, detected automatically |

</details>

## Tests

```sh
python -m unittest discover -s tests -t .
```

They run without credentials, GPU or Ollama.

## Limitations

- A profile is an inference, not a fact. Treat `low` confidence values as hypotheses, and check the quotes.
- Reddit serves at most ~1000 items per listing. Combining three listings recovers more, but not everything.
- Deleted, removed or hidden content cannot be analysed.
- The time zone estimate assumes a normal sleep schedule and has an error of 1-2 hours.
- The pattern detectors and the relevance filter understand English and Spanish. Other languages rely on the LLM alone.

## Responsible use

This tool only reads public data, but putting it together in a profile is a sensitive act. Use it for research,
education, authorized investigations, or to find out **what your own account reveals about you**. Do not use it to
harass, dox or target people, and follow [Reddit's API terms](https://redditinc.com/policies/data-api-terms).

## License

[MIT](LICENSE)

<p align="right">(<a href="#readme-top">back to top</a>)</p>
