<p align="center">
  <img src="assets/branding/github-banner.png" alt="TokWisp. Fewer tokens. Same intelligence." width="100%">
</p>

TokWisp shortens noisy tool output before your coding agent's model reads it.
Errors, file paths, line numbers and exit codes stay; the full text is stored and one command away.
It runs on your machine, needs no account, and is free and open source.

[Website](https://tokwisp.web.app) · [Quick start](docs/guide/quick-start.md) · [Compatibility](docs/guide/compatibility.md) · [Privacy](PRIVACY.md) · [O'zbekcha](docs/uz/tez-boshlash.md)

## Install

macOS and Linux:

```sh
curl -fsSL https://tokwisp.web.app/install.sh | sh
```

Windows (PowerShell):

```powershell
irm https://tokwisp.web.app/install.ps1 | iex
```

Then connect your agents. This shows every change and asks before it writes:

```sh
tokwisp init
```

<details>
<summary>Other ways: npx, Claude Code plugin, skill, source</summary>

With Node.js 18 or later:

```sh
npx -y github:ozodbekyusupoff/tokwisp init
```

TokWisp is not on the npm registry; this command reads the GitHub repository. It puts the program in `~/.tokwisp/bin`. Add that folder to your `PATH` to use the commands below.

As a Claude Code plugin (it needs the program from one of the ways above):

```sh
claude plugin marketplace add ozodbekyusupoff/tokwisp
claude plugin install tokwisp@tokwisp
```

More in [Installation](docs/guide/installation.md).

</details>

## Before and after

A failed Go test run from [`benchmarks/fixtures`](benchmarks/fixtures/go-test-fail.txt). Before, 96 lines:

```text
?   	example.com/queue	[no test files]
=== RUN   TestPutGet0
--- PASS: TestPutGet0 (0.00s)
=== RUN   TestPutGet1
--- PASS: TestPutGet1 (0.00s)
=== RUN   TestPutGet2
--- PASS: TestPutGet2 (0.00s)
    (54 more lines like these)
=== RUN   TestMissingKey
    store_test.go:188: Get(nope) = 0, want -1
--- FAIL: TestMissingKey (0.00s)
=== RUN   TestTable
=== RUN   TestTable/a
=== RUN   TestTable/b
    store_test.go:195: key b
=== RUN   TestTable/c
--- FAIL: TestTable (0.00s)
    --- PASS: TestTable/a (0.00s)
    --- FAIL: TestTable/b (0.00s)
    --- PASS: TestTable/c (0.00s)
FAIL
FAIL	example.com/queue/internal/store	0.276s
=== RUN   TestRun
--- FAIL: TestRun (0.00s)
panic: runtime error: index out of range [2] with length 2 [recovered, repanicked]

goroutine 34 [running]:
testing.tRunner.func1.2({0x100c97be0, 0x6ea99f626018})
	/usr/local/go/src/testing/testing.go:1974 +0x1a0
testing.tRunner.func1()
	/usr/local/go/src/testing/testing.go:1977 +0x318
panic({0x100c97be0?, 0x6ea99f626018?})
	/usr/local/go/src/runtime/panic.go:860 +0x12c
example.com/queue/internal/worker.Run(...)
	/home/dev/app/queue/internal/worker/worker.go:3
example.com/queue/internal/worker.TestRun(0x6ea99f662248?)
	/home/dev/app/queue/internal/worker/worker_test.go:5 +0x20
testing.tRunner(0x6ea99f662248, 0x100ca7ef8)
	/usr/local/go/src/testing/testing.go:2036 +0xc4
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:2101 +0x3a8
FAIL	example.com/queue/internal/worker	0.278s
FAIL
```

After, as printed by `tokwisp`:

```text
… 37 test runner lines, 32 passed tests
    store_test.go:188: Get(nope) = 0, want -1
--- FAIL: TestMissingKey (0.00s)
    store_test.go:195: key b
--- FAIL: TestTable (0.00s)
    --- FAIL: TestTable/b (0.00s)
FAIL
FAIL	example.com/queue/internal/store	0.276s
--- FAIL: TestRun (0.00s)
panic: runtime error: index out of range [2] with length 2 [recovered, repanicked]

goroutine 34 [running]:
testing.tRunner.func1.2({0x100c97be0, 0x6ea99f626018})
	/usr/local/go/src/testing/testing.go:1974 +0x1a0
… 4 library frame lines
example.com/queue/internal/worker.Run(...)
	/home/dev/app/queue/internal/worker/worker.go:3
example.com/queue/internal/worker.TestRun(0x6ea99f662248?)
	/home/dev/app/queue/internal/worker/worker_test.go:5 +0x20
… 4 library frame lines
FAIL	example.com/queue/internal/worker	0.278s
FAIL
[TokWisp: 77 of 96 lines left out · full text: tw expand tw_w4rrtawjh5]
```

1,085 tokens became 303, marker line included (exact `o200k_base` count, balanced mode). Repeat it in a clone of this repository (the reference at the end depends on the folder, so yours will differ):

```sh
tokwisp compress --command "go test -v ./..." --exit-code 1 < benchmarks/fixtures/go-test-fail.txt
```

This is one favourable example. Many outputs shrink less, and some not at all. It is also a failed command: in Claude Code TokWisp does not shorten those with its default settings, see [Limits](#limits).

## How it works

```mermaid
flowchart LR
  A[Agent runs a command] --> B[TokWisp hook or wrapper]
  B --> C{Shorter after<br>the marker line?}
  C -- no --> D[Original text]
  C -- yes --> E[Short text + reference]
  E -. stores .-> F[(Original on your disk)]
  D --> G[Model]
  E --> G
```

- **Rules, not a model.** The same input always gives the same output.
- **Reversible.** Nothing is left out unless the original was stored first. `tw expand <ref>` prints it.
- **Net savings.** The marker line and all other text that TokWisp adds are subtracted.
- **Cache safe.** Only new results are changed, before they are sent for the first time.
- **Fails open.** If something goes wrong, the agent gets the original text.

It also has [code tools](docs/guide/cli.md#read-code) (outline, symbol, search) on the command line and as an [MCP server](docs/guide/mcp.md), a [skill](docs/guide/skill.md), a status line for Claude Code, and a local dashboard:

```sh
tokwisp stats
tokwisp dashboard
```

## Results

- **Single outputs:** run `tokwisp benchmark`. It measures the built-in samples with an exact tokenizer and checks that the important lines survived.
- **Complete tasks:** pending. A benchmark with 30 tasks, hidden tests and Claude Code is in this repository, but no result has been published. Until then TokWisp makes no claim about your bill.

Fewer tokens in one result are not the same percentage off a session. An extra step can cost more than a short result saves. See [Benchmarks](docs/guide/benchmarks.md).

## Agents

| Agent | Shorten finished output | Start noisy commands through TokWisp (off by default) | Status |
|---|---|---|---|
| [Claude Code](docs/guide/claude-code.md) | Yes, if the command succeeded | Yes | Stable |
| [Codex CLI](docs/guide/codex.md) | No | Yes | Beta |
| [Copilot in VS Code and CLI](docs/guide/vscode.md) | Yes, if the command succeeded | Yes | Experimental |
| [OpenCode](docs/guide/opencode.md) | Yes | Yes | Experimental |
| [Gemini CLI](docs/guide/gemini-cli.md) | No | Yes | Experimental |
| [Cursor](docs/guide/cursor.md) | MCP results only | Yes | Experimental |

By default TokWisp starts no command for the agent, so it shortens no command output in Codex, Gemini CLI and Cursor. You can turn it on with [`wrap`](docs/guide/configuration.md#wrap-rewriting-commands). Read the warning there first: a rewritten command can slip past a deny rule that was given on the command line or by a server.

"Experimental" means that it was built from the vendor's documentation or source and tested with sample messages, not inside the live agent.

## Limits

- **Failed commands in Claude Code** are not shortened by default. Claude Code lets no hook replace their output; they would have to be started through `tokwisp run`, which is what [`wrap`](docs/guide/configuration.md#wrap-rewriting-commands) turns on.
- **Subscription limits** are not raised or bypassed.
- **Claude token counts are estimates.** Anthropic has no public tokenizer for current models. Money is shown as an API-equivalent estimate.
- Rules can miss an error in an unusual format. When lines were left out, the last line says so and names the command that prints them.
- **Claude Code asks before it runs that command**, unless you [allow it](docs/guide/claude-code.md#let-claude-read-the-full-text).

## Privacy

No telemetry, no account, no server. TokWisp connects to the internet only when you run `tokwisp update`. Data stays in `~/.tokwisp`; known credential formats are replaced before anything is stored. [Details](docs/guide/privacy.md).

## Remove

```sh
tokwisp uninstall
```

This takes out exactly what `init` added and restores your status line. Add `--purge` to delete the data too.

## Documentation

[All guides](docs/guide) · [Configuration](docs/guide/configuration.md) · [Command line](docs/guide/cli.md) · [Architecture](docs/guide/architecture.md) · [Security model](docs/guide/security-model.md) · [Troubleshooting](docs/guide/troubleshooting.md) · [FAQ](docs/guide/faq.md) · [Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md)

## Licence

[MIT](LICENSE). Free for everyone, also at work. There is no paid tier.

Built by [Ozodbek Sobirjonovich](https://ozodbeksobirjonovich.uz)
