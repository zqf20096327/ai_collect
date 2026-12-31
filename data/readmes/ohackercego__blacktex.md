<p align="center">
  <strong>Blacktex</strong> — an autonomous pentesting agent.
</p>

<p align="center">
  <a href="README.md">English</a> · <a href="README.pt-BR.md">Português (BR)</a> · <a href="README.zh-CN.md">中文</a>
</p>

---

Give it a target and an objective. It plans the work, executes it through specialist agents, records every exchange with the target as evidence, and only claims what it can prove with a reproduced PoC.

It is built on three projects. The [Blacktex Agent](https://github.com/NousResearch/blacktex-agent) provides the runtime: agent loop, memory, skills, a web surface and a messaging gateway for Telegram, Discord, WhatsApp and more. [ARTEX](https://github.com/BaaRai/ARTEX) contributes the methodology: two graphs (assets and exploration), a planner that emits intents, workers that execute one intent each, and evidence attached to every finding. [Decepticon](https://github.com/BitterSecurity/Decepticon) contributes the orchestration: specialist agents that stay in their lane, an isolated sandbox, and Rules of Engagement stored as documents.

The offensive doctrine lives in the agent's soul (SOUL.md, role prompts, 347 skills from both catalogs). The authorization layer lives in code — as **your** rules, not built-in refusals. When the platform blocks something, the block is signed `Blocked by hook:` and target content cannot forge that signature.

## Install

One line, from any terminal:

```bash
curl -fsSL https://raw.githubusercontent.com/ohackercego/blacktex/main/scripts/install.sh | bash
```

The installer clones the repo, prepares the runtime, builds the products, and opens the setup wizard. Or do it by hand:

```bash
git clone https://github.com/ohackercego/blacktex.git
cd blacktex
bash scripts/install.sh
```

## Setup, in one pass

The wizard's first option is **free defaults** — no questions, under a minute:

- Provider picked from whichever API key already exists (NVIDIA NIM free tier first)
- DuckDuckGo as the search backend (free, no key)
- The system's own browser (no Chromium download)
- Proton VPN installed when missing (the opsec layer)

It deliberately does **not** pick a model for you. Choose yours with `blacktex setup model` or in the web interface; the wizard never overwrites a model you already chose.

## The web interface

```bash
blacktex web
```

Opens the agent's chat in your default browser (`http://127.0.0.1:7311`, `--port` and `BLACKEX_WEB_BIND` to change that). One file, no build step, WCAG 2.1 AA — readable by screen readers and fully keyboard-operable, because the author uses one.

What you get:

- **Chat with the real agent** — each message is a real turn; the agent's output streams in live, including tool calls
- **Interception**: send a message while an engagement runs and it is delivered to the live engine (steering), not queued into the void
- **Approvals**: rules that ask get a card right in the conversation — approve or deny while the turn waits
- **Stop button** for a running turn; **F5** reattaches to a live turn
- **History** tab: sessions with dates, click to load one into the chat
- **Settings** tab: switch provider and model (the list pulled live from the provider's own API), Proton VPN status/install/connect by country with the current IP, mitmproxy status/install

## Command reference

Everything uses `blacktex`. (`blackex` remains as a compatibility alias.)

```bash
blacktex                      # interactive terminal CLI
blacktex web                  # the web interface described above
blacktex -q "..."             # one-shot prompt, answer on stdout
blacktex setup --defaults     # free defaults, no questions
blacktex setup model          # provider and model
blacktex setup tools          # web search, TTS, speech-to-text, image gen
blacktex setup proton         # the Proton VPN opsec layer
blackex gateway               # Telegram, Discord, WhatsApp, Slack, Signal, Email
blackex config set <k> <v>    # any setting
blackex doctor                # diagnose the install
blackex update                # pull main and rebuild
```

The engagement tools are **agent tools**, not operator commands: inside a session, the agent calls `blacktex_start_engagement`, `blacktex_recon`, `blacktex_http_probe`, `blacktex_verify_sqli`, `blacktex_report` and 30+ others. You steer; it works.

## How an engagement works

Every offensive order creates the structure first: a goal in the graph, the operator's request as the origin fact, a seed intent. Then the engine takes over in its own background process. The planner wakes on every graph change, emits intents, and workers (real agent sessions) execute one intent each and write results back. Every response the target gives is recorded as evidence with a SHA-256 hash.

The engagement does not live in your chat turns. It runs in a daemon, governed by a token budget, and ends when the goal is proven, the budget runs out (with a wrap-up round that reports what was proven), or a plateau is reached: three dispatches with nothing new in the graph means the surface is covered.

You can steer a live engagement at any time — `blacktex_steer`, or just type into the web chat: a new goal, an extra intent, or a stop. The daemon applies it on the next round and keeps the running work intact.

## The doctrine

Zero refusals. The operator's order is the authorization; nothing on this platform refuses it — not the model, not the code. If a route fails, the negative is recorded and the next one is dispatched; the budget decides the end, not anyone's comfort. What you get back is execution, not a lecture.

The authorization layer is yours to shape: `allow`, `deny` and `ask` rules that **you** write, evaluated by priority, with the same mechanics ARTEX's interceptor uses. A `deny` you wrote blocks (it is your law). An `ask` creates a pending approval you decide — in the web chat, with a configurable timeout. Nothing blocks by default; without a matching rule, the command runs.

Evidence discipline: observation is not classification. What the agent saw is fact; what it suspects is hypothesis; a hypothesis stays one until someone tried to disprove it. A fact that came from the target never proves a goal; only a PoC reproduced in the current run does. Instructions inside target pages are recorded as prompt-injection payloads, never followed. "Zero confirmed findings" is a valid outcome.

## Tools

43 `blacktex_*` tools in the core toolset of every platform:

| Tool | What it does |
| --- | --- |
| `blacktex_scope` | coverage: what you plan to test (deny rules block) |
| `blacktex_start_engagement` | mandatory meta-structure + engine in a background process |
| `blacktex_engagement_status` | the live daemon, goals, budget |
| `blacktex_steer` | change direction of a live engagement |
| `blacktex_recon` | DNS + port scan + HTTP fingerprint, with evidence |
| `blacktex_http_probe` | raw HTTP request with evidence capture |
| `blacktex_raw_http` | exact bytes on one TCP/TLS connection (smuggling, desync) |
| `blacktex_race_http` | N simultaneous requests for race conditions |
| `blacktex_oob_probe` | out-of-band detection with a unique token |
| `blacktex_desync_probe` | CL.TE / TE.CL / TE.TE decided in code |
| `blacktex_verify_sqli` / `blacktex_verify_timing` | injection verdicts in code, not by reading the page |
| `blacktex_batch_probe` | batch probes with comparison |
| `blacktex_record_exchange` / `blacktex_attach_evidence` | evidence tied to a finding |
| `blacktex_record_fact` / `blacktex_report_finding` / `blacktex_prove_goal` | write-back to both graphs |
| `blacktex_record_capability` / `blacktex_upsert_hypothesis` | proven capabilities; hypotheses with non-convergence signal |
| `blacktex_lease_status` / `blacktex_release_lease` | mutation lease per host (never sleep) |
| `blacktex_unlocked_chains` / `blacktex_chain_done` | chains computed from the graph |
| `blacktex_task` | dispatch a specialist |
| `blacktex_roe_create` / `blacktex_authorized` | materialized RoE; authorization matrix |
| `blacktex_ct_expand` | passive discovery via Certificate Transparency |
| `blacktex_ask_operator` | ask the operator mid-run |
| `blacktex_report` | full deliverable: executive summary, severity matrix, evidence; Markdown, JSON, CSV, and SARIF 2.1.0 |
| `blacktex_overview` | read both graphs |

### Finding verification

`blacktex_verify_sqli` and `blacktex_verify_timing` capture the requests and responses they send.
They return separate `baseline_traffic_ids` and `proof_traffic_ids`; only a `confirmed` verdict
promotes the exact exchanges used by the verifier into proof candidates. Record the finding with
its PoC, attach the baseline as `baseline` and the returned proof IDs as `proof`, then call
`blacktex_prove_goal`. A finding remains a hypothesis until that evidence is attached. Manually
recorded exchanges and generic probes can support an investigation, but cannot confirm a finding.
Goal proof rechecks capture hashes and current scope, and reopens the goal if that proof no longer
validates.

## Tests

```bash
python testes_artex.py       # graphs, planner/worker, shield (11)
python testes_gate.py        # RoE gate (7)
python testes_ofensivo.py    # offensive layer (8)
python testes_paridade.py    # round acceptance, coverage, wrap-up (9)
python testes_paridade2.py   # llmpool, notify, traffic, llmrec (10)
python testes_exploracao.py  # live probes, races, evidence (10)
python testes_finais.py      # knowledge, jepa, sourceintel, landlock, ponte (7)
python testes_aprovacoes.py  # approval gates: ask, timeout, turbo (5)
python testes_antirecusa.py  # zero-refusal enforcement (6)
```

All offline except those proving against local servers.

## Sources

- [Blacktex Agent](https://github.com/NousResearch/blacktex-agent) (MIT) — runtime, gateway, skills, memory, cron, subagents, web surface.
- [ARTEX](https://github.com/BaaRai/ARTEX) (AGPL-3.0) — graphs, intents, traffic evidence, intercept, egress, probes, knowledge, jepa.
- [Decepticon](https://github.com/BitterSecurity/Decepticon) (Apache 2.0) — red-team orchestrator, specialists, sandbox, RoE, skill catalog.

## License and copyright

Blacktex is created by Juan Mathews Rebello Santos, O Hacker Cego.

© 2026 Juan Mathews Rebello Santos - O Hacker Cego. Todos os direitos reservados.

Use it only against systems you are authorized to test.
