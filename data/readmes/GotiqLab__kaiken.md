<a href="https://gotiq.co/"><img src="docs/assets/banner.png" alt="Kaiken. Small blade. Real proof. The open security harness for any AI agent, by Gotiq Labs." width="100%"></a>

# Kaiken

[![CI](https://github.com/GotiqLab/kaiken/actions/workflows/ci.yml/badge.svg)](https://github.com/GotiqLab/kaiken/actions/workflows/ci.yml)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-e9b93c.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-e9b93c.svg)](pyproject.toml)

**Kaiken is an open-source, autonomous security-testing agent for authorized pentesting and bug bounty.** Give it to any AI coding agent and it works like a careful security engineer. Your agent finds the bugs. Kaiken makes it prove them, and prove the fix. Safety gates written in plain code hold the line, so unproven findings cannot pass.

For pentesters, bug bounty hunters and AppSec engineers who drive an AI agent and want findings they can trust. It covers web apps, APIs, and LLM, AI agent and MCP-server targets.

**It runs inside the coding agent you already use.** Add it to Claude Code, Cursor, Codex, OpenCode or Gemini CLI, and it works on your existing subscription. No separate API key, no extra bill. Your agent does the thinking. Kaiken gives it the tools and holds the proof gates. This is the setup to start with. Kaiken can also run its own agent loop with a provider API key, for CI and headless scans, but the coding-agent setup comes first.

[Website](https://gotiq.co/) · [Docs](https://gotiq.co/kaiken/docs/) · [Reference](docs/REFERENCE.md) · [Benchmark](docs/BENCHMARK.md) · [Discussions](https://github.com/GotiqLab/kaiken/discussions)

<img src="docs/assets/demo.gif" alt="A recorded case. Without proof the gate refuses the bug. Patch 1 blocks the reported attack but two variations still work, so the case cannot close as fixed. Patch 2 stops all of them and the case closes." width="100%">

*A real case on the practice API that ships with Kaiken. The output is shortened.*

## Give Kaiken to your agent

Copy this into Claude Code, Codex, Cursor, OpenCode, Gemini CLI or any other agent that can run commands:

```text
Set up Kaiken in this project and use it for security work.

1. Check for Python 3.11 or newer, uv and git. Then run:
   uv tool install "kaiken[mcp]"
2. From this project, run: kaiken install <host>
   Use your own host name: claude, opencode, codex, cursor, gemini, copilot, windsurf or agents.
3. Add .kaiken/ to .gitignore. Cases hold private findings.
4. Read the skill file it wrote. Then ask me to restart you and approve the kaiken MCP server.
5. Before any test, ask me who gave permission, what is in scope, what is out of scope,
   the budget and the rules. Do not guess them.
```

Kaiken is an alpha, on PyPI as [`kaiken`](https://pypi.org/project/kaiken/) (v0.8.0, [changes](CHANGELOG.md)). To pin a release or take the newest code without PyPI, use `uv tool install "kaiken[mcp] @ git+https://github.com/GotiqLab/kaiken@v0.8.0"` and swap `@v0.8.0` for `@main`.

## How it works

Every test is one **case** in your project. It moves through eight stages, and each stage has a gate made of plain code. The agent cannot talk its way past a gate.

| Stage | What must be true to move on |
|---|---|
| **Scope** | Permission, targets, budget and rules are written down before any test |
| **Map** | The app's parts, entry points and trust boundaries are listed |
| **Pick** | At least one lead, each with a reason, an impact and a test plan |
| **Prove** | The bug has linked evidence. High and critical findings also need a recorded attack, a control request and a second check. Code-decided findings skip the second check |
| **Report** | Steps, impact and fix are written, secrets are hidden, and no found endpoint is silently left out |
| **Fix** | There is a proposal and an owner |
| **Retest** | The old attack, at least two variations and a normal request run again. Only a retest Kaiken ran itself can be reported as fixed |
| **Retro** | One lesson is written, then the case closes |

- **61 MCP tools** for your agent: scoped requests, crawling, API maps, code-decided checks, retests and reports.
- **63 skill packs** the agent loads when it needs them, from access control and injection to LLM and AI apps, MCP servers, cloud, Active Directory, mobile apps and firmware reversing. `kaiken skills list` shows them.
- **33 gate checks** you can read in [`gates.py`](src/kaiken/gates.py).
- **Reports** in Markdown, HTML, JSON, CSV, SARIF and PDF (PDF needs the `pdf` extra), each with an executive summary.

It works in Claude Code, OpenCode, Codex, Cursor, Gemini CLI, GitHub Copilot, Windsurf and any agent that reads SKILL.md files or speaks MCP. [All hosts and config files](docs/REFERENCE.md#use-it-from-any-agent).

## Everything in the box

Kaiken 0.8.0, grouped by what it does.

**Two ways to run**
- Inside your coding agent as an MCP server with **61 tools**, on your existing subscription. Claude Code, Codex, Cursor, OpenCode, Gemini CLI, GitHub Copilot, Windsurf, or any SKILL.md or MCP agent.
- Its own headless loop (`kaiken run` and `kaiken scan`, **52 tools**, 57 with subagents) using a provider key, for demos, CI and batch scans.

**The proof workflow**
- Eight stages, each with a gate made of plain code. **33 gate checks** you can read in [`gates.py`](src/kaiken/gates.py).
- Engineer track (end with a verified fix) and bounty track (fix and retest optional). Guided or pro mode.
- High and critical findings need a recorded attack, a distinct control request, and an independent second check by a fresh subagent (`kaiken verify`), no extra key.
- A fix is marked "fixed" only when Kaiken ran the retest itself: the old attack, at least two variations and a normal request.

**Find and prove with code, not vibes**
- Code-decided checks (`run_checker`): SQL injection, template injection, path traversal, timing, open redirect, path-shape bypass and blind callbacks. Attack, control and repeat, decided in code, never "unclear means safe".
- AI and MCP checks (`ai_check`): planted-canary leaks, out-of-band callbacks from chat or tools, and MCP `tools/list`. Proof outside the model's text.
- Planted secret canaries (hashes only) scanned across HTTP, WebSocket and browser answers.
- An out-of-band listener for blind SSRF, XSS, XXE and command injection.

**See the whole attack surface**
- One endpoint ledger built from OpenAPI/Swagger, `robots.txt`, sitemaps, JavaScript routes and source maps, HAR import, API-spec import, recon-scan import (nmap, nuclei, ffuf), a same-origin crawler and local source routes.
- The report is blocked until every discovered endpoint is tested or skipped with a written reason.

**HTTP and browser toolkit**
- Scope-checked HTTP: request, replay, body paging, history, diff, 1 to 8 concurrent batch, raw bytes, WebSocket and encrypted cookie jars.
- Named test users: log in, save sessions, and run an access matrix across identities (operator, anonymous, custom and named users).
- Headless Chromium through Playwright, every request checked against scope.

**Sandbox and tooling**
- Optional Docker sandbox: read-only project mount, no host environment, memory, CPU and PID limits, `no-new-privileges`, removed after the run. No network until a person grants it, then only in-scope hosts.
- The image ships nmap, sqlmap, ffuf, nuclei with offline templates, naabu, whatweb, wafw00f and more, plus BloodHound, Impacket, NetExec, Certipy, Rubeus, Metasploit, Hashcat, John, apktool, jadx, Ghidra, Binwalk, radare2, rizin, MobSF, Frida and objection.

**Knowledge**
- **63 skill packs** the agent loads on demand, from access control, injection and SSRF to LLM and AI apps, MCP servers, cloud, Kubernetes, Active Directory, mobile apps and firmware reversing. `kaiken skills list`.

**Reports and CI**
- Markdown, HTML, JSON, CSV, SARIF (with CWE, CVSS, and file and line when known) and PDF, each with an executive summary and secrets masked.
- CI exit codes and a GitHub Actions or GitLab CI setup. Fail a build on a proven finding at or above a severity.

**Safety and control**
- Read-only by default. Active and write tests need a human approval typed at a terminal. The agent has no approve tool and cannot widen scope.
- Scope checked in plain code on every HTTP request, every browser request and every sandbox connection.
- Rules of engagement: test hours, rate limits and forbidden techniques. Request pacing with 429 backoff and a login-failure lockout.
- No telemetry. Cases stay in your project. Secrets masked in every file and export.

**Models and cost**
- Anthropic, OpenAI, OpenAI-compatible, OpenRouter and Ollama. Cost cap, helper and fallback models, reasoning-effort control, resume, and a private log of every run.

## How it compares

Kaiken is not trying to be the most powerful autonomous hacker. It is the trust layer: your agent finds the bugs, Kaiken makes it prove them and prove the fix, and it runs inside the agent you already use.

| | Kaiken | Open-source AI agents (Strix, RedAmon, ARTEX) | Hosted AI pentesters (XBOW, Aikido) | Raw scanners (nuclei, Burp, ZAP) |
|---|---|---|---|---|
| Works on your coding agent's existing subscription, no separate key or bill | yes | no | no | no |
| Runs fully local, nothing leaves your machine | yes | yes | no, SaaS | yes |
| Open source | yes, Apache-2.0 | yes | no | mixed |
| Price | free | free | paid | free or paid |
| Refuses findings with no proof | yes, code gates | varies | yes | no, prints alerts |
| Independent second check on high and critical | yes | varies | yes | no |
| Report blocked until every endpoint is tested or skipped with a reason | yes | rare | varies | no |
| Calls a fix "fixed" only after re-running the attack itself | yes | varies | yes | no |
| Scope, approvals and read-only default enforced in plain code | yes | varies | yes | n/a |
| No telemetry | yes | varies | n/a | varies |

- **Versus raw scanners** (nuclei, ZAP, Burp, sqlmap): they print alerts you still confirm by hand. Kaiken makes the agent reproduce the bug with recorded evidence and refuses findings that have no proof. It is the workflow layer, not another scanner engine, and the sandbox can still run those tools.
- **Versus a bare AI agent:** a plain agent can invent a finding or call a patch "fixed" with no check. Kaiken's gates are plain code the agent cannot argue past.
- **Versus other AI pentest agents and hosted services:** many ship more built-in method or run at more scale, and Kaiken is still alpha. Kaiken's edge is trust and fit: provable findings, a second check on high and critical, a coverage gate that blocks the report, fixes marked fixed only after a real retest, and all of it inside the coding agent you already drive, local and without telemetry.

Honest note: on raw bug-finding power Kaiken is mid-pack. See the [benchmark](docs/BENCHMARK.md) for numbers, including the bugs it misses.

## Quick start (standalone, with an API key)

This is the optional own-loop mode: Kaiken runs its own agent with a provider API key, good for a fast demo, CI and headless scans. To use Kaiken inside your coding agent on your subscription, see [Give Kaiken to your agent](#give-kaiken-to-your-agent) above.

Try it on the practice API. You need Python 3.11 or newer, [uv](https://docs.astral.sh/uv/) and a copy of this repo.

```bash
# terminal 1: start the bundled practice range
uv run python -m kaiken.range --port 8765

# terminal 2: install the MCP extra, set a model provider key, and run a complete scan
uv sync --extra mcp                   # adds the MCP server dependency
export ANTHROPIC_API_KEY=...          # or OPENAI_API_KEY
uv run --extra mcp kaiken setup       # create a case and connect your coding agent
uv run --extra mcp kaiken doctor      # optional: check environment, provider, MCP extra and Docker
uv run --extra mcp kaiken scan --target http://127.0.0.1:8765 --authorized-by "Your Name" \
  --model YOUR-MODEL --no-sandbox
```

Replace `YOUR-MODEL` with a model id your provider offers, or set `KAIKEN_MODEL`. On PowerShell set the key with `$env:ANTHROPIC_API_KEY = "..."`. `--no-sandbox` skips Docker and the shell tools. Drop it after `kaiken sandbox build`.

The proof gates hold with any model, but Kaiken hands the judgment to the one you pick: what to report, how severe it is, and how far to look. A capable, current model finds more and rates it better. A weaker one misses leads and under-rates severity even when the gates pass. Use the strongest model you can, and raise `KAIKEN_REASONING_EFFORT` (low, medium, high) when recall matters.

To run the steps by hand instead:

```bash
uv run kaiken init --track engineer --mode guided
uv run kaiken next                    # what to do now, with example commands
```

## Scan without a coding agent

Kaiken also has its own agent loop. Scan only what you own or have written permission to test:

```bash
kaiken scan --target https://staging.example.test --authorized-by "Your Name" --model YOUR-MODEL
```

Scans are read-only unless you add `--allow-active` or `--allow-write`. Exit codes for CI: `0` no proven finding at or above `--fail-on`, `1` error, `2` a proven finding, `3` unfinished scan, `64` usage or argument error, `130` stopped. [Every flag](docs/REFERENCE.md#autonomous-scan).

## Benchmark

Known bugs found in practice apps on 26 December 2026, with the same model (`gpt-6-luna`) on both sides. Kaiken 0.8.0 ran six times per app and the model alone three times:

| Practice app | With Kaiken | Model alone |
|---|---|---|
| VAmPI, a public practice API | **92%** | 67% |
| `range` | **67%** | 25% |
| `spa_lab` | 67% | 67% |
| `stack_lab` | **33%** | 22% |
| `clean_app`, which has no bugs | 0 junk findings | 0 junk findings |

Every known bug it reported came with recorded proof. It also costs more: about 1 million tokens and 2 to 3 minutes per run, where the model alone needs about 40,000 tokens at most and under a minute. Kaiken still misses bugs, and four of these five apps are our own. Kaiken found none of the scored bugs on Juice Shop with `gpt-6-luna`, on either 0.4.0 or 0.8.0: it flags a public-by-design config endpoint and misses the file-exposure bugs, so a stronger model is likely needed there. Every run, the raw files and the other tools we tested are in [docs/BENCHMARK.md](docs/BENCHMARK.md).

## Safety

- **Read-only by default.** Active and write tests need a person's approval, typed in a terminal or given as a scan flag such as `--allow-active`.
- **Scope is checked on every request** Kaiken sends. It cannot check your agent's other tools.
- **Cases stay in your project.** No telemetry. `kaiken run`, `kaiken scan` and `kaiken verify` send case data and results to the model you choose.
- **No promise of "secure".** Reports say what was checked and what was not.

Kaiken is a workflow harness. The host package does not ship scanner engines. The optional Docker sandbox installs common open-source tools. Never test a system without permission. [All safety rules](docs/REFERENCE.md#safety).

## Docs

- [docs/REFERENCE.md](docs/REFERENCE.md): setup, hosts, scan flags, tools and safety rules.
- [docs/STAGES.md](docs/STAGES.md): every field, the retest table and a worked example.
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md): how the harness, MCP server, loop and sandbox fit together.
- [docs/LIVE_SCAN_RUNBOOK.md](docs/LIVE_SCAN_RUNBOOK.md): checklist before you scan a live target.
- [docs/CI.md](docs/CI.md): run Kaiken in a CI pipeline (GitHub Actions, GitLab CI).
- [docs/EVALUATION.md](docs/EVALUATION.md) and [docs/BENCHMARK.md](docs/BENCHMARK.md): how we measure, and the results.
- [docs/RELEASING.md](docs/RELEASING.md): how to verify a downloaded release.
- [docs/VISION.md](docs/VISION.md) and [docs/PLAN.md](docs/PLAN.md): where Kaiken is going.

## Contribute

[CONTRIBUTING.md](CONTRIBUTING.md) has the dev setup and how to add a gate. Report a security problem in Kaiken itself through [SECURITY.md](SECURITY.md). Be kind: [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md). What is left before a stable release is in [issue #8](https://github.com/GotiqLab/kaiken/issues/8).

## License

Apache-2.0. Kaiken (KYE-ken, 懐剣) is a small dagger carried for protection. It was called Gotiq before 0.8.0. Gotiq Labs is the lab that makes it.
