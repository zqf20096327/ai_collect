# Parsimony

Parsimony measures how much code AI agents add when they solve programming tasks.

[Harnesses](https://parsimony.lasu.dev) · [Models](https://parsimony.lasu.dev/models) · [Data](examples/README.md) · [Method](docs/method.md)

[![DeepSWE scatterplot of solve rate against net code added relative to human fixes, averaged by harness.](site/og-harnesses.png)](https://parsimony.lasu.dev)

Each dot represents one harness averaged across ranked model settings. Harnesses near the top left solved more tasks with less added code relative to humans. [Compare two harnesses](https://parsimony.lasu.dev) on tasks both solved with matching model settings.

The **SWE-bench Multilingual** board compares 17 model and agent setups across 128 tasks in Go, JavaScript, TypeScript and PHP. Choose **All languages** for the [weighted score](docs/method.md#combined-boards) or select a language to inspect its results.

## Scoring

Parsimony counts calls, names, literals and other syntax units. Adding 30 and removing 10 gives a net change of 20. Comments, formatting, tests, docs and generated files don’t count.

At **0.9×**, the agent added 10% less net code than humans on the same tasks. Without human fixes, Parsimony compares against other models.

Parsimony uses published solve rates without rerunning tests. The chart uses [DeepSWE results](examples/hlb-deepswe/README.md) from [Joel Niklaus's Harness Leaderboard](https://huggingface.co/spaces/harness-hub/harness-leaderboard).

## Run locally

Requires Python 3.12+.

```sh
git clone --depth 1 https://github.com/La5u/Parsimony && cd Parsimony
scripts/check.sh

# Measure five patches from a SWE-bench submission
python -m parsimony dataset --output verified.jsonl
python -m parsimony analyze 20250522_sweagent_claude-4-sonnet-20250514 --dataset verified.jsonl --limit 5 --output results.jsonl
```

<details>
<summary>Other languages and site builds</summary>

For JavaScript and TypeScript, run `npm ci`. For Go, install a C compiler and run `pip install '.[languages]'`. Tests skip missing extras.

Run `scripts/rebuild-site.sh` for the full site. Add `--offline` to skip the Go data download and leave Go-dependent pages, including the homepage and model leaderboard, unchanged or absent.

</details>

### Preview the site

Serve the checked-in pages with `python -m http.server 8000 --bind 127.0.0.1 --directory site`. Open `/multilingual.html` for the combined board.

To try the alternate layout alongside it, run these commands in another terminal. The preview leaves `site/` untouched.

```sh
python scripts/redesign/build.py
python -m http.server 8001 --bind 127.0.0.1 --directory build/redesign
```

## Contributing

Issues, critiques and data are welcome. A link to public per-attempt patches and outcomes is especially useful. See [CONTRIBUTING.md](CONTRIBUTING.md), the [documentation index](docs/README.md) and [changelog](CHANGELOG.md). Contact: [lasushin@proton.me](mailto:lasushin@proton.me).

Licensed under the [MIT License](LICENSE).
