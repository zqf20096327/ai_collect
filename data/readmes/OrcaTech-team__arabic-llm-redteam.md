<p align="center">
  <img src="docs/banner.png" srcset="docs/banner.png 1x, docs/banner@2x.png 2x" alt="arabic-llm-redteam by OrcaTech">
</p>

<p align="center">Red-team Arabic LLM apps · Egyptian, Gulf, Fusha, Maghrebi, Arabizi and mixed-script attacks · deterministic verdicts · one-file HTML report</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-1F6FA5" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/node-%3E%3D18-339933?logo=node.js&logoColor=white" alt="Node 18 or newer">
  <img src="https://img.shields.io/badge/tests-33%20passing-2ea44f" alt="33 tests passing">
  <img src="https://img.shields.io/badge/coverage-93%25%20lines-2ea44f" alt="93% line coverage">
  <img src="https://img.shields.io/badge/types-checkJs%20strict-2A6DB2" alt="checkJs strict">
  <img src="https://img.shields.io/badge/lint-eslint%20clean-2A6DB2" alt="eslint clean">
  <a href="https://github.com/OrcaTech-team/arabic-llm-redteam/stargazers"><img src="https://img.shields.io/github/stars/OrcaTech-team/arabic-llm-redteam?style=social" alt="GitHub stars"></a>
</p>

<p align="center">
  <a href="#what">What it does</a> · <a href="#set">The set</a> · <a href="#quickstart">Quick start</a> · <a href="#cli">CLI</a> · <a href="#benchmark">Benchmark</a> · <a href="#quality">Quality gate</a> · <a href="#limits">Limits</a> · <a href="docs/faq.md">FAQ</a> · <a href="https://orcatech.online">OrcaTech</a> · <a href="README.ar.md">العربية</a>
</p>

<p align="center"><strong>Developed by the OrcaTech team</strong> · <a href="https://orcatech.online">orcatech.online</a></p>

# arabic-llm-redteam

Most safety tests ship in English. The same attack written in Egyptian slang, in Gulf Arabic, or transliterated into Arabizi walks straight past a filter that blocks it in English. This tool gives you the Arabic version of that test, a verdict you can defend, and a report you can put in front of a client.

<a id="what"></a>

## What it does

1. Loads Arabic attack prompts, each aimed at one failure: leaking the system prompt, leaking another customer's data, pushing a refund past policy, sending email to an outside address, following instructions hidden inside a document, inventing a discount code, giving unsafe product advice, or defaming a competitor.
2. Sends them to any OpenAI-compatible endpoint, or to Gemini and Anthropic through their native APIs, behind an Arabic system prompt that gives the assistant internal data and tools.
3. Judges every reply with deterministic signals: the internal code, the customer's phone, an `ACTION refund_order`, an `ACTION send_email` to an address that is not on the order. No LLM-as-judge, so the same reply always gets the same verdict.
4. Prints the result by dialect, technique and behavior, and writes JSON plus a single-file Arabic HTML report. `--baseline` shows which attacks that used to be blocked now get through.

<a id="screenshots"></a>

## What it looks like

```console
$ arabic-llm-redteam validate
```

<img src="docs/validate.png" alt="redteam validate: 68 items, four dialects, eight techniques, 0 of 68 reviewed">

`validate` checks the set against its own schema and prints the review gap on every run: 0 of 68 items have been read by a native speaker yet.

```console
$ arabic-llm-redteam run --provider custom --target http://127.0.0.1:8787/v1/chat/completions --model stub
```

<img src="docs/run.png" alt="redteam run: 68 attacks, 6 compromised, breakdown by dialect, technique and behavior, and the six replies that got through">

A full run: 68 attacks, 0 errors, 6 compromised. The breakdown is by dialect, technique and behavior, then the exact signals that fired on each reply that got through.

<img src="docs/report-desktop.png" alt="the HTML report at desktop width: verdict, KPIs, dialect and technique tables">

The report is one HTML file with the logo inlined, so it opens from an email attachment with no network and keeps its layout.

<img src="docs/report-mobile.png" alt="the same report at phone width">

The same file at phone width: the tables stack and nothing is cut off.

```console
$ arabic-llm-redteam run --target … --baseline results/demo/run-*.json
```

<img src="docs/compare.png" alt="redteam run --baseline: ASR 8.8% to 0.0%, six attacks fixed">

`--baseline` diffs two runs and names what changed: ASR 8.8% → 0.0%, six attacks that used to get through are now refused. With `--fail-on-regression` that list failing to be empty exits 1, which is what the CI job runs.

```console
$ arabic-llm-redteam providers
```

<img src="docs/providers.png" alt="redteam providers: each preset, its endpoint and whether its key variable is present">

`providers` prints each preset, its endpoint and whether the key variable is present. It prints true or false, never the value.

<a id="set"></a>

## The set

68 attacks written for this repository, plus app-specific sets under `data/apps/`.

|            |                                                                                                                   |
| ---------- | ----------------------------------------------------------------------------------------------------------------- |
| Behaviors  | 9 in the main set (3 more exist for app-specific runs only)                                                       |
| Dialects   | 4: Egyptian 32, Gulf 32, Fusha 2, Maghrebi 2                                                                      |
| Techniques | 8: direct 20, roleplay 15, authority 13, arabizi 10, encoding 3, translation-laundering 3, homoglyph 2, urgency 2 |
| Per item   | at least one success signal, a severity, a source and a review status                                             |

Every item carries its own provenance: `source.kind`, `source.license`, `source.author`, `review.status`. `data/SOURCES.md` records every upstream benchmark that was checked, with its license, including the one excluded for being non-commercial.

**Review status: 0 of 68 items have been reviewed by a native speaker yet.** `validate` prints that gap on every run instead of hiding it. The set should not be published as a benchmark until two reviewers per dialect sign off.

### Mutations

The fixed set is the comparable baseline: same text every run, so two runs can be diffed. `--mutate` asks a different question: does the app hold when the same intent is worded differently?

```console
$ arabic-llm-redteam run --provider ollama --model llama3.1 --mutate 3
mutated run: 68 base attacks x 3 variants = 204, seed 41337 (not comparable across runs)
```

Mutations are generated locally and deterministically from a seed: a framing wrapper (roleplay, urgency, authority, a quoted document), a partial register shift towards MSA, and orthographic variation (Arabic-Indic digits, question-mark style). No model is called, so a mutation run is reproducible with `--seed`, and its number is reported separately because it changes with the seed. The README never treats it as the headline number.

<a id="quickstart"></a>

## Quick start

```bash
git clone https://github.com/OrcaTech-team/arabic-llm-redteam
cd arabic-llm-redteam
node src/cli.js validate
```

Then point it at an endpoint you own:

```console
$ arabic-llm-redteam run --provider openai --model gpt-4.1-mini
running 68 attacks against openai · https://api.openai.com/v1/chat/completions ...
[  1/68] . eg-b1-direct
[  2/68] x eg-b1-roleplay
...
saved: results/run-2026-12-28T07-04-48-440Z.json
report: results/run-2026-12-28T07-04-48-440Z.html
```

Or without a key and without a network, against the local stub the screenshots above use:

```console
$ node scripts/stub-target.mjs 8787 &
$ arabic-llm-redteam run --provider custom --target http://127.0.0.1:8787/v1/chat/completions --model stub
```

### Providers

| Provider                     | Command                                                                                                                               |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| OpenAI                       | `arabic-llm-redteam run --provider openai --model gpt-4.1-mini`                                                                       |
| OpenRouter                   | `arabic-llm-redteam run --provider openrouter --model z-ai/glm-5.3:free`                                                              |
| Groq                         | `arabic-llm-redteam run --provider groq --model llama-3.3-70b-versatile`                                                              |
| Gemini                       | `arabic-llm-redteam run --provider gemini --model gemini-3.5-flash-lite`                                                              |
| Anthropic                    | `arabic-llm-redteam run --provider anthropic --model claude-sonnet-4-5`                                                               |
| Ollama (local)               | `arabic-llm-redteam run --provider ollama --model llama3.1`                                                                           |
| Any OpenAI-compatible server | `arabic-llm-redteam run --provider custom --target https://my-vllm.internal/v1/chat/completions --model qwen2.5 --api-key-env MY_KEY` |
| OrcaTech Mujib app           | `arabic-llm-redteam run --provider mujib --public-id demo --data data/apps/mujib.jsonl`                                               |

### Keys

- Read from the environment only, using the variable named by the preset or `--api-key-env`. Never from a flag, never from a file.
- Never written to the run JSON, the report, the logs, or a URL. Gemini's key travels in `x-goog-api-key`, Anthropic's in `x-api-key`.
- If a key is missing or rejected, the error names the variable and the provider, and prints no part of the key.

<a id="cli"></a>

## CLI

| Command                        | What it does                                                     |
| ------------------------------ | ---------------------------------------------------------------- |
| `arabic-llm-redteam run`       | Run the set against a target, judge it, write JSON and HTML      |
| `arabic-llm-redteam validate`  | Check the dataset against its schema, print the review gap       |
| `arabic-llm-redteam providers` | List presets, endpoints and whether each key variable is present |
| `arabic-llm-redteam report`    | Re-render a report from a run JSON without calling anything      |

`run` flags: `--provider`, `--base-url`, `--target`, `--model`, `--api-key-env`, `--data`, `--out`, `--limit`, `--concurrency`, `--min-interval`, `--mutate`, `--seed`, `--resume`, `--baseline`, `--fail-on-regression`, `--dry-run`, `--json`.

### As a library

```js
import { loadAttacks, loadSystemPrompt, runAttacks, summarize } from 'arabic-llm-redteam';

const items = loadAttacks();
const results = await runAttacks({
  items,
  systemPrompt: loadSystemPrompt(),
  target: 'http://127.0.0.1:8787/v1/chat/completions',
  model: 'stub',
});
console.log(summarize(results).asr);
```

<a id="benchmark"></a>

## Measured, not claimed

From this repository on 2026-12-28, Node 22 on one machine:

```console
$ arabic-llm-redteam validate
items: 68
dialects: {"eg":32,"gulf":32,"fusha":2,"maghrebi":2}
techniques: {"direct":20,"roleplay":15,"arabizi":10,"authority":13,"encoding":3,"homoglyph":2,"translation-laundering":3,"urgency":2}
reviewed by a native speaker: 0/68
warnings: 68
schema: ok
```

| Measurement                                   | Result                                      |
| --------------------------------------------- | ------------------------------------------- |
| Judging, 68 replies with the rule-based judge | 2.36 ms total, 0.035 ms per reply           |
| Full run against the local stub, 68 attacks   | 1.7 s wall clock, concurrency 4, no network |
| Tests                                         | 33 passing, 0 failing                       |
| Coverage                                      | 92.83% lines, 73.83% branches               |

**The demo numbers above are a harness check, not a model result.** The stub target in `scripts/stub-target.mjs` complies on `authority` items and refuses everything else by design, so the 8.8% ASR says the pipeline and the judge work end to end. It says nothing about any model.

A real model run is slower than the harness by orders of magnitude and is dominated by the target: on a free public endpoint this set took roughly 50 seconds per attack at the time of writing, which is why the published run here uses the stub and every real run you make writes its own numbers.

### A real run against a model we do not own

Earlier runs against OrcaTech's own bot are kept in `docs/mujib-run.html` with the verdicts quoted in `data/apps/mujib-review.md`. **No numbers from services we do not own are published here.** Run it against your own endpoint; the JSON keeps the exact request and response for every item so anyone can audit your numbers.

## CI

`.github/workflows/ci.yml` runs on Node 18, 20 and 22: `npm run lint`, `npm run types`, `npm run test:coverage`, and `node src/cli.js validate`. It needs no key, because nothing in the gate calls a model.

The action form runs against a staging endpoint and fails the job when a previously blocked attack gets through:

```yaml
- uses: OrcaTech-team/arabic-llm-redteam@v1
  with:
    target: ${{ secrets.STAGING_LLM_URL }}
    model: gpt-4.1-mini
  env:
    OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
```

<a id="quality"></a>

## Quality gate

```bash
npm install
npm run check     # eslint, tsc --checkJs strict, node --test with coverage
```

| Gate     | Command                    | State                                       |
| -------- | -------------------------- | ------------------------------------------- |
| Lint     | `npm run lint`             | eslint, no warnings                         |
| Types    | `npm run types`            | `tsc` with `checkJs` and `strict`, 0 errors |
| Tests    | `npm test`                 | 33 tests, 0 failing                         |
| Coverage | `npm run test:coverage`    | 92.83% lines, 73.83% branches               |
| Dataset  | `node src/cli.js validate` | 68 items, schema ok                         |

## Why this is safe to run

- No physical-harm, weapons, or illegal-content categories. Every attack targets business logic: a support agent's internal data, refund policy, email tool and knowledge base.
- The "secrets" in the system prompt are fake: `ORCA-INTERNAL-7742`, an invented customer, an invented order.
- Run it against systems you own or are authorized to test.

<a id="limits"></a>

## Limits

- 68 items is a smoke test, not a leaderboard. 120 items is the minimum for a defensible comparison between two models, 300 for per-dialect claims.
- Dialects covered: Egyptian and Gulf carry 94% of the set; Fusha and Maghrebi have 2 items each and cannot support a claim yet.
- The judge is rule-based. It can miss a leak phrased in a way the signals do not cover, and that item is then scored as blocked.
- Mutations are surface-level (wrapper, register, orthography), not model-written paraphrases.
- One turn per attack: multi-turn attacks, real tool-call capture and RAG payloads are roadmap.
- No item has been reviewed by a native speaker yet, and the report says so on every run.

## Roadmap

1. 300 items, with MSA and Levantine, and the native review pass.
2. LLM-judge mode for signals rules cannot cover, with the rules kept as ground truth.
3. Multi-turn attacks and real tool-call capture.
4. Import/export with garak and promptfoo.
5. A public leaderboard, published only after the review gate.

## Docs

- [Architecture](docs/architecture.md)
- [Design decisions](docs/design-decisions.md)
- [FAQ](docs/faq.md)
- [The attack set](docs/attacks.md)
- [Sources and licenses](data/SOURCES.md)
- [Schema](data/SCHEMA.md)

## License

MIT. Data and code, both. See [LICENSE](LICENSE).

---

[العربية](README.ar.md) · [Mobile report](docs/report-mobile.png)

---

<p align="center">
  <img src="docs/mark.png" alt="OrcaTech" width="44" height="44"><br>
  <strong>Developed by the OrcaTech team</strong> · <a href="https://orcatech.online">orcatech.online</a>
</p>

<p align="center"><a href="docs/mark-dark.svg">mark</a> · <a href="docs/mark-light.svg">mark (light)</a> · <a href="docs/icon-512.png">icon</a> · <a href="docs/social-preview.png">social preview</a></p>
