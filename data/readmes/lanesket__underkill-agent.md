<h1>
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/underkill.webp">
    <img alt="Underkill" src="docs/underkill-dark.webp" width="100%">
  </picture>
</h1>

Underkill is a minimal agent harness in Rust with a [129-line core](src/agent.rs) you can modify and benchmark.

I use it to test ideas for agents, both my own and ones I borrow from other projects. The prompt, loop and tool definitions live in one file. The full CLI compiled to [0.93 MiB on my Mac](#performance).

The model can answer, run a command with `bash`, or call `compact` to replace earlier messages with its own summary. The full session stays on disk.

[Quick start](#quick-start) · [Inside the loop](docs/loop.md) · [Results](#swe-bench-verified-mini) · [Performance](#performance)

## Quick start

Download a prebuilt binary from [GitHub Releases](https://github.com/lanesket/underkill-agent/releases). You’ll need Bash and, on Linux, the system libcurl and OpenSSL libraries.

To build from source, use Rust 1.95 or later. On Linux, also install `pkg-config` and the development packages for libcurl and OpenSSL.

```sh
cargo install underkill --locked
```

Choose a Chat Completions model with tool calling.

| Endpoint | Environment variables |
| --- | --- |
| OpenRouter | Set `OPENROUTER_API_KEY`. Use `UNDERKILL_MODEL` to override `openai/gpt-6-luna`. |
| Other compatible endpoints | Set `UNDERKILL_URL` to the API base URL, `UNDERKILL_MODEL` to the model ID and `UNDERKILL_API_KEY` if required. |

```sh
underkill --ask       # Open the interactive prompt
underkill --ask "Run the tests and explain the first failure"
underkill --ask -c    # Resume the latest session in this directory
```

> [!WARNING]
> Bash runs with your permissions, without a sandbox. Commands run automatically unless you use `--ask`. In either mode, the model provider receives your messages, the project's `AGENTS.md` if present, and tool results.

Type `/` for commands and press **Tab** to complete one. [Sessions, model switching and configuration](docs/usage.md)

## Experiments

Is a dedicated file editor overkill when the model already has Bash? Add one to the [loop](src/agent.rs), run the same tasks with and without it, then compare patches, test results and cost.

In a checkout, run [`just`](https://github.com/casey/just) for the offline tests and `just size` for line counts. The tests need Python 3.11+.

## SWE-bench Verified Mini

I ran Underkill once per model on the same [50 issues](benchmarks/mini.txt). A fix counts when the patch passes both the target and regression tests.

| Model | Reasoning effort | Solved | API cost | Cost per fix |
| --- | --- | ---: | ---: | ---: |
| GPT-6.2 Sol | Medium | **42/50** | $4.30 | $0.10 |
| Claude Opus 5.6 | Medium | **46/50** | $9.77 | $0.21 |

Effort comes from OpenRouter’s published defaults. Cost per fix includes failed attempts. One task failed for both models and the reference patch because a test relied on an external service.

[Method](docs/evaluation.md) · [Results by task](benchmarks/results.json) · [Compare harnesses](https://lanesket.xyz/playground/underkill#compare) · [Run the benchmark](benchmarks/README.md)

If you run unmodified Underkill on [Terminal-Bench](https://www.tbench.ai/) or another suite, [share your results](https://github.com/lanesket/underkill-agent/issues/new) with the commit, model, reasoning effort, score and cost.

## Performance

I ran the **0.93 MiB** release build on a MacBook Pro (Apple M5 Pro, macOS 26.5.1, Rust 1.99.1) using battery power. Each row covers 100 launches after five warmups. A local streaming stub supplies the replies.

| From launch to | Median | p95 | Median peak RSS |
| --- | ---: | ---: | ---: |
| First prompt | 6.38 ms | 6.88 ms | 8.12 MiB |
| Resume 2,000 messages | 7.65 ms | 8.23 ms | 11.04 MiB |
| Resume 200,000 messages, checkpoint every 200 | 6.67 ms | 7.24 ms | 9.56 MiB |
| First reply | 6.92 ms | 7.35 ms | 8.16 MiB |
| Reply after `bash` runs `printf hello` | 18.82 ms | 19.43 ms | 8.30 MiB |

Run `just bench` to [measure your machine](tests/bench.py). The large session resumes from a checkpoint.

## Credits and citation

[mini-SWE-agent](https://github.com/SWE-agent/mini-swe-agent) inspired the standalone loop. [FreeHand](https://github.com/microsoft/FreeHand) inspired the Bash interface and model-controlled summaries.

To cite Underkill, use [CITATION.cff](CITATION.cff). Include the commit and model ID with your results.
