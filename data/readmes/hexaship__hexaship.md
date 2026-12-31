# Hexaship

**Know what you're merging.**

A small delivery team for your coding agent. CLI and MCP server for Claude Code and Codex: plans, builds in a locked container, tests, reviews, and opens pull requests with a receipt of what was checked. Free and open source.

https://github.com/user-attachments/assets/17fdd8ab-5c23-4d00-a9a1-673b12d8d4ee

Ask your agent to build a feature or fix a bug. Hexaship checks it and opens a pull request showing what passed, what failed, and what wasn't checked.

It waits for your yes, unless you tell it not to ([Approve for me](docs/settings.md#approve-for-me)).

## What a job gives you

A pull request with a receipt: what you get, what was checked on which version, what was not, and the risk. Then it waits.

A real one, from a job on a test repo on 25-12-2026. The request was "Show how long ago each note was added, like '3 minutes ago', next to it on the list page". The first build failed its checks and was sent back; this is the version that passed. Screenshots, check times, the re-run commands, the request block and the footer are left out here, and one long list is shortened.

```markdown
## What you get

Each note on the list page will get a small label next to it, such as "3 minutes ago", based on when it was added. Notes are only kept in the running app's memory, so nothing stored changes and the other features keep working as before.

## Checked on version 05f8c6a

- Passed: New note shows relative age
- Passed: Age persists after reload of list page
- Passed: Empty list shows no age
- Passed: the build
- Passed: the repo's own tests

## Not checked / worth knowing

- Browser check not run: Just added note shows seconds or now-style age: The request doesn't say what a brand-new note should read. A correct build could show '0 minutes ago' or '1 minute ago'. The check forbids 'minutes ago' for a note added moments earlier.
- Browser check not run: Each note has its own age shown: It needs the word 'ago' at least twice. The request only gives '3 minutes ago' as an example. A correct build could show 'just now' for two notes added seconds ago.

## Test delta

- Changed test file: cmd/hexaship/serve_test.go
- No change found to how the tests run, from what was compared: .hexaship.json, package.json scripts test, Makefile test targets and test runner settings.

## Models

- Builder: claude (claude-sonnet-5-5)
- Reviewer: claude (claude-opus-5-5) (the same tool as the builder, on a different model)

## Risk

Low risk.
```

## Install

From Claude Code, Codex or Grok: [Install from your agent](docs/agents.md#install-from-your-agent).

Hexaship runs on Linux and on Macs with Apple silicon. One line:

```sh
curl -fsSL https://hexaship.dev/install.sh | bash
```

On Linux it asks for your `sudo` password once, and only if it needs it; on a Mac it never does ([docs/macos.md](docs/macos.md)). It signs you in to GitHub with `gh`. Another way in, through `gh`: [quickstart](docs/quickstart.md#1-install).

It hands over to `hexaship setup`. See [docs/quickstart.md](docs/quickstart.md).

The first run gets a container image: about a 1.2 GB download, about 2.8 GB on disk. On a 1 MB/s line it took about 80 minutes from nothing to a first pull request, and the longest single step was that download; a faster line is quicker. Details: [how long the first run takes](docs/quickstart.md#0-before-you-start).

## How it stays safe

Agents, builds and tests run in rootless podman containers with no GitHub or AI login and none of your home folder. A yes covers one exact commit. The limits, including what code in a box can still do, are in the [threat model](docs/threat-model.md). Report problems as in [SECURITY.md](SECURITY.md).

## More

`hexaship dashboard` opens a page of the jobs on this computer, where you can answer, approve, stop and change settings ([more](docs/agents.md#dashboard)).

Every checked version gets a receipt: what was checked, what happened to the tests and what was not checked ([docs/receipt.md](docs/receipt.md)).

To see your main branch built, tested and started in a box before the first job: `hexaship try` ([docs/quickstart.md](docs/quickstart.md#try-the-settings-once)).

What keeps changes in your repo from being proven: `hexaship doctor --repo` ([docs/repo-check.md](docs/repo-check.md)).

Agents: see [docs/agents.md](docs/agents.md) to drive Hexaship over MCP (`hexaship mcp`) or the commands with `--json`.

GitHub: `hexaship init --github own` uses your own `gh` login, with nothing to install on the repo; `hexaship init --github app` uses a Hexaship App of your own, so pull requests are not yours and your yes counts as the review. See [ARCHITECTURE.md](ARCHITECTURE.md#two-github-logins).

Settings (how many jobs run at once, box sizes, models): see [docs/settings.md](docs/settings.md).

**macOS (Apple silicon):** supported. Setup, requirements and known issues: [docs/macos.md](docs/macos.md).

Maintainers: what a release has to pass is in [docs/releasing.md](docs/releasing.md).

License: [Apache-2.0](LICENSE). See [NOTICE](NOTICE).
