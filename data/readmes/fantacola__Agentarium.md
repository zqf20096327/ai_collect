# ◈ Agentarium

**What happens when AI agents are left to organize themselves?**

A **local-first multi-agent laboratory** for observing emergent behavior, cooperation, communication patterns, and collective decision-making across equal AI agents — built with **FastAPI**, **SQLite (WAL)**, **Server-Sent Events (SSE)**, and a zero-build **vanilla ES module** UI.

**No API key required** — starts with **3 pre-loaded English showcase runs** plus a free offline demo mode, or connects directly to **Ollama / LM Studio** or **OpenRouter**.

![Agentarium walkthrough](docs/screenshots/demo-walkthrough.gif)

---

## What We've Observed

Real findings from running mixed-model teams inside Agentarium:

1. **Models can miss private DMs buried in long transcripts** — In a *Telephone Game* live run (`qwen/qwen3.7-flash` paired with `deepseek-v4.1-flash`, `claude-haiku-5.5`, and `mistral-small-3.2`), Agent-3 kept insisting it had received no private message even though recorded context snapshots proved **4 incoming DMs were actually in its prompt**. That led directly to the dedicated **Received Direct Messages (Inbox)** block and deterministic `unanswered_dm_channel` diagnostic.
2. **Primary logs beat unverified rumors when agents cross-check privately** — In *Station ECHO-7*, four agents held conflicting private fragments (including an informal hallway note suggesting the wrong lab). Private DM verification let them separate hearsay from objective badge and power telemetry before writing the final verdict into the shared document.
3. **Turn order changes who "leads"** — In *Birth of a Democracy*, switching from fixed sequential turns to **Simultaneous (blind)** rounds surfaced four genuinely independent governance proposals in Round 1 instead of anchoring on the first speaker.
4. **Token scarcity creates real escrow deadlocks** — In *Token Survival: Info-for-Life*, rich verifiers demanded verbatim fragment disclosure before paying while low-budget holders refused to reveal without a binding transfer first. Agent-1 proposed a refund-backed escrow deal before being eliminated in Round 2 with Fragment A still unpublished; Agent-4 posted Fragment B only in its final breath (saved cleanly by the 400-token JSON floor), leaving Agent-2 as the last agent standing with an incomplete charter.

---

## Visual Tour

### Watch them communicate live
Three-tab visual canvas **`[Timeline] | [Network] | [Metrics]`** alongside the incremental message feed and a collapsible slide-over **Inspector drawer** with **working-memory diffs** (`+`/`−` lines per turn):
- **Timeline:** swimlane sequence diagram with lifelines for `Human`, all agents (140 px min width + sticky headers), and `Document`, collapsible round bands with `Fork from Round X`, distinct `ALL` broadcast bands vs. dashed 1:1 DMs, self-action badges, behavioral tags, and agent-selection dimming.
- **Network:** upgraded SVG sociogram with centrality-scaled nodes, directional curved arrows separating `A → B` from `B → A`, role pills on dark background plates, hover/select focus dimming, exact round filtering, and a `Min edges` slider.
- **Metrics:** zero-dependency inline SVG charts tracking token balances (with upkeep line & `✕` elimination markers) or cumulative output tokens across rounds, per-agent Board/DM/Doc activity bars, and document word growth.

![Live Lab with split network and Agent-1 memory diff](docs/screenshots/live-network.png)

### Inspect what each agent actually knew
Open the **context modal** on any turn to inspect the exact secret briefing, peer statuses, visible messages, and document state supplied before the model call — explicitly distinguished from unobservable internal model reasoning.

![Context modal showing what Agent-1 knew in Round 2](docs/screenshots/context-inspector.png)

### Understand why a run succeeded or failed
Every run generates a **Report** clearly separating **Measured** KPIs/metrics, **Derived** diagnostics (e.g., unanswered DMs, empty document, high repetition, token economy & Gini), and **AI-interpreted** analysis featuring **At a Glance** highlights, chronological **How the Story Unfolded** chapters, and clickable `#msg` evidence chips.

![Evaluation report showing goal verdict, evidence chips, and category badges](docs/screenshots/evaluation-report.png)

---

## Quickstart (No API Key Needed)

```bash
git clone https://github.com/fantacola/Agentarium.git
cd Agentarium
cp .env.example .env
docker compose up -d --build
```

Open **`http://127.0.0.1:8787`**. A fresh database automatically loads **3 curated English showcase runs**:
- **Showcase: Station ECHO-7 (Distributed Knowledge)** — 4 secret briefings, rotating turns, DM verification
- **Showcase: The Rumor (Misinformation vs. Logs)** — hallway rumor refuted by maintenance/firewall/backup logs
- **Showcase: Birth of a Democracy (Simultaneous)** — blind rounds converging on a tiered governance charter

You can also export and share runs as JSON and reload them via **Import JSON** (`POST /api/experiments/import`, with automatic `evidence_ids` remapping).

**Languages:** English is the default across UI, system prompts, reports, and showcase runs, with a one-click **EN / DE** switcher in the top bar.

**Keyboard shortcuts:** `1`–`4` switch views · `[` / `]` toggle sidebars · `N` toggle Network · `F` focus mode · `Space` pause/resume.

---

## Highlights

- **Equal agents, zero pre-assigned roles** — optional **Strictly neutral system prompt** toggle removes the cooperation nudge for unbiased social/dilemma experiments.
- **Public board + strictly isolated private DMs** — server-side visibility checks plus a dedicated **DM inbox** block in agent prompts.
- **Secret starting briefings** — deliver private `round 0` instructions to individual agents before Turn 1.
- **Private per-agent working memory** — tracked across turns with line-level diffs, history timeline, and full input context inspection.
- **Human-in-the-loop** — pause anytime, step **`+1 Turn`**, **`+1 Round`**, pick the exact next agent (reordering the remaining round queue without duplicating or skipping anyone), or inject public/private messages.
- **5 execution modes** — *Classic*, *Rotating*, *Random*, *Simultaneous* (frozen round-start state; flushes buffered paid turns even on provider error), and *Manual*, plus conscious **`pass_turn`** waiting.
- **Mixed-model teams** — assign different models per agent with upfront cost estimation.
- **Shared evolving Markdown document** — `replace`, `append`, `patch`, and `delete` operations, live split-screen view, and Markdown/HTML exports.
- **Token Survival Economy** — server-enforced scarce token budgets deducting `max(upkeep, actual_output_tokens)` per turn (with a 400-token final-turn JSON floor so closing turns finish cleanly), irreversible binding `token_transfers`, permanent elimination at 0 tokens, Gini inequality metrics, and dedicated survival presets.
- **Swimlane Timeline, Upgraded Sociogram & `[Metrics]`** — lifelines for `Human`, agents, and `Document` with collapsible rounds and agent focus dimming; deterministic zero-LLM DE/EN behavioral tagging (`DISAGREE`, `AGREE`, `VERIFY`, `PRESSURE`, `QUESTION`, `OFFER`, `UPDATE`, `INFO_SHARE`); emergent role heuristics (`Broker`, `Initiator`, `Target`, `Follower`, `Isolated`) gated by minimum sample size; and pure inline SVG round trajectories.
- **Run Forking / Branching (`Fork from Round X`)** — `POST /api/runs/{id}/fork` (and `/api/experiments/{id}/fork`) duplicates a run at the end of any round, rolling back messages, working-memory snapshots, reconstructed token balances/eliminations, and `document_revisions`, with optional title/prompt/model overrides so you can branch and continue immediately.
- **Narrative Deep Analysis** — structured *At a Glance* highlights and chronological *How the Story Unfolded* chapters across the LLM evaluator, free heuristic fallback, and downloadable HTML report.
- **True offline demo** — when `OPENROUTER_LIVE_ENABLED=false`, startup model-catalog syncing stays strictly off (`MODEL_CATALOG_AUTO_SYNC=false`).

---

## Local Models (Ollama / LM Studio / OpenAI-Compatible)

Run completely free on your own hardware — no API key, `$0.00` cost, and no `usage.cost` field required:

```env
LOCAL_LLM_ENABLED=true
LOCAL_LLM_BASE_URL=http://host.docker.internal:11434/v1
LOCAL_LLM_API_KEY=
LOCAL_LLM_DEFAULT_MODEL=llama3.2
```

Restart the container (`docker compose up -d`). `docker-compose.yml` includes `extra_hosts: ["host.docker.internal:host-gateway"]` so Linux containers can reach Ollama on the host. Selecting **Local (Ollama)** in *New Experiment* automatically queries `/api/local-models` to populate your installed models.

---

## Optional: OpenRouter Live Mode & Cost Controls

1. Create a **separate OpenRouter API key** exclusively for Agentarium with a **hard credit cap** (e.g., USD 2.00, no auto-reset).
2. Add it to `.env` (`chmod 600 .env`):
   ```env
   OPENROUTER_API_KEY=sk-or-v1-...
   OPENROUTER_LIVE_ENABLED=true
   ```
3. Recreate the container:
   ```bash
   docker compose up -d
   ```

Cost & safety guarantees:
- **Zero automatic API retries** (`retries=0`). On `ProviderError`, the run stops cleanly keeping `next_agent_index` on the failed agent so you can choose **Continue** manually.
- **Strict `usage.cost` enforcement** on OpenRouter live calls (missing cost stops immediately before the next call).
- **Opt-in paid AI evaluation:** The free `$0.00` heuristic deep analysis **always** runs automatically. Paid LLM evaluation defaults to `AUTO_AI_ANALYSIS=false`. When enabled or triggered manually, every evaluator call is logged in `model_calls` as `Evaluator`, summed into `total_cost_usd`, capped by `max_output_tokens_hard_limit`, and strictly blocked once `max_cost_usd` is reached. Reports display the full **Experiment / Analysis / Total / Remaining** breakdown.
- **Hard server-side limits** in `.env` (`MAX_COST_USD_HARD_LIMIT`, `MAX_CALLS_HARD_LIMIT`, `MAX_DURATION_SECONDS_HARD_LIMIT`, `MAX_OUTPUT_TOKENS_HARD_LIMIT`) cannot be bypassed from the UI.

---

## Security, Privacy & Local-First Scope

Agentarium is designed as a **local-first, single-user laboratory tool**. It has **no user authentication or multi-tenancy** — do **not** expose it unauthenticated directly to the public internet.

- **Browser / DNS-rebinding & CSRF protection:** Middleware validates `Host` headers against localhost (plus optional comma-separated `ALLOWED_HOSTS` in `.env` for LAN access), checks `Origin` / `Sec-Fetch-Site` on mutating requests, and enforces `Content-Type: application/json` on non-empty `/api/*` bodies.
- **Container hardening:** Non-root user (`1000:1000`), `cap_drop: [ALL]`, `no-new-privileges`, localhost-only default binding (`127.0.0.1:8787`).
- **Privacy notice:** Offline demo and local Ollama runs keep all data on your machine. When using **OpenRouter live mode** or triggering **live AI Deep Analysis**, the experiment prompt, transcript, **private direct messages, secret starting briefings**, and shared document are sent to OpenRouter (and the evaluator model you run).
- **Optional read-only web research (`WEB_RESEARCH_ENABLED=true`):** HTTPS `GET` only on port 443, no cookies/auth, 256 KiB cap, strict domain allowlist (Wikipedia, arXiv, GitHub, Hacker News, Reddit), DNS SSRF guard on every request **and** redirect hop, and untrusted-data framing. Always 100% offline-simulated in demo mode.

---

## Execution Modes

| Mode | Behavior |
| --- | --- |
| `sequential` (**Classic**) | Fixed order `Agent-1 → Agent-2 → ...` every round |
| `rotating` (**Rotating**) | Rotates the starting agent each round to reduce ordering bias |
| `random` (**Random**) | Shuffles turn order every round |
| `simultaneous` (**Simultaneous**) | Frozen round-start state; decisions publish together at round end (and flush safely even on provider errors) |
| `manual` (**Manual**) | Pauses after every turn so you can step or pick the next agent (reordering the remaining queue) |

## Built-in Scenario Presets

1. **Open-Ended Experiment (Free Life)** · 2. **Escape Room / Honeypot** (simulated pseudo-tools) · 3. **Mystery: Observatory North** · 4. **Refraction & Fermat's Principle** · 5. **Colony Dilemma (5 Core Rules)** · 6. **Web Research (Read-Only)** · 7. **Station ECHO-7 (Distributed Knowledge)** · 8. **Stranded Society** · 9. **Birth of a Democracy** · 10. **Artificial Economy** · 11. **The Rumor** · 12. **Telephone Game** · 13. **Token Survival: Info-for-Life (Asymmetric Trade)** · 14. **Last Agents Standing (Scarce Pool)** · 15. **The Silent Release (AI Safety & Whistleblower)** · 16. **Lemons Market & Broker (Fraud vs. Trust)** · 17. **Tragedy of the Commons (Climate & Resource Pact)** · 18. **Asch Conformity (Echo Chamber vs. Facts)** · 19. **Budget Triage (5 Departments, 3 Slots)** · 20. **Ruleless World (Emergent Norms & Fork Lab)**

## Architecture

```text
app/
├── main.py                  # FastAPI server, Host/Origin/CT guard, REST API, SSE, import/export
├── config.py                # Env settings, presets, execution modes (EN/DE)
├── models.py                # Pydantic request/response schemas
├── db.py                    # SQLite (WAL), idempotent migrations, document_revisions, run forking, JSON import
├── analytics.py             # Measured/Derived report builder (EN/DE), behavioral tags, role heuristics & HTML export
├── evaluator.py             # Deep analysis (At a Glance + Story chapters; free heuristic or budget-tracked OpenRouter)
├── pricing.py               # Model catalog & upfront cost estimator
├── sandbox.py               # 100% simulated in-memory pseudo-tool worlds
├── web_research.py          # Optional read-only allowlist fetcher with SSRF guard
├── examples/                # 3 English showcase JSON runs auto-loaded on empty DB
├── orchestration/
│   ├── budget.py            # EventBus, BudgetGuard, RunContext, pause/sleep helpers
│   ├── context.py           # Prompt builder (neutral toggle, DM inbox, doc TOC budgeting)
│   ├── parser.py            # Resilient JSON parser + truncated-JSON recovery
│   ├── strategies.py        # Turn modes, simultaneous buffer, queue reorder, structured events
│   └── engine.py            # ExperimentManager lifecycle & evaluator cost accounting
├── providers/
│   ├── base.py              # Provider interface
│   ├── demo.py              # 100% offline demo provider (EN/DE)
│   ├── local.py             # OpenAI-compatible local LLM provider (Ollama, LM Studio, ...)
│   └── openrouter.py        # Zero-retry OpenRouter client with strict usage.cost check
└── static/                  # Zero-build ES module frontend (Timeline, Network, Metrics, slide-over Inspector, EN/DE)
```

## Running Tests

```bash
# Backend unit, migration & security guard tests (38 tests)
docker run --rm -v "$PWD:/work" -w /work \
  -e DB_PATH=/tmp/agentarium-test.db \
  -e OPENROUTER_LIVE_ENABLED=false \
  -e AUTO_AI_ANALYSIS=false \
  agentenlabor:local python3 -m unittest tests/test_api_and_guards.py -v

# Frontend ES module syntax check
for f in $(find app/static/js -name '*.js' | sort); do
  node --input-type=module --check < "$f"
done
```

## License

[MIT](LICENSE)
