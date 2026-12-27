# Multi-agent Hermes on Grok showcase

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![CI](https://github.com/JCarter97-work/hermes-multi-agent-showcase/actions/workflows/ci.yml/badge.svg)](https://github.com/JCarter97-work/hermes-multi-agent-showcase/actions/workflows/ci.yml)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](pyproject.toml)
[![stdlib](https://img.shields.io/badge/runtime-stdlib%20only-lightgrey.svg)](pyproject.toml)

A template of a **six-agent Hermes** desk. **Grok is the high-reasoning engine** for long tool chains. Gemini handles cheap daily work. Local Qwen 30B is the offline last line.

This is a template of a live install. Secrets, personal files, and out-of-scope agents are not in this repo. Live `SOUL.md`, skills, memory, and personal notes stay on the machine and are created locally by the operator.

**Why this matters:** most agents die on a 429. This desk keeps going. Hard jobs (planning, Blender JSON repair, multi-step job work) are routed to **Grok on purpose**, not only when Gemini fails. All updates sync through your personal communication channel to keep all agents (and their Grok sister-bot counterparts) aligned in real-time.

## Builder Note: Why Grok Anchor-Routing?

Running autonomous agents in production breaks down in two ways: cheap models hallucinate complex tool schemas, and single-provider setups stall when hitting daily rate limits (HTTP 429).

I built this six-agent desk to solve both problems without burning frontier tokens on routine tasks. *Grok acts as the deliberate reasoning anchor*—handling multi-step planning, strict JSON schema repair, and live 429 failovers with full context preservation. Gemini Flash handles routine daily tasks, and a local Qwen 30B model guarantees offline continuity.

Proof of work on this desk: Ælfwyn's **Caerleon Chronicles** Blender path. Grok repairs episode JSON against `templates/schemas/blender_scene.schema.json`. The Lindisfarne 793 still below is a real render from that kit, not a stock image.

```mermaid
flowchart TB
  User[Operator] --> Desk[Hermes Bot Mode]
  Desk --> Wren
  Desk --> Jobbsie
  Desk --> Bia
  Desk --> Aelfwyn[Aelfwyn]
  Desk --> Pip
  Desk --> Comfy
  Wren -.->|setup| Jobbsie
  Bia -.->|research files only| Jobbsie
  subgraph route [Inference]
    Grok[Grok 4.6 / 4.7]
    Gemini[Gemini Flash]
    Local[Local Qwen 30B]
    Hard[hard tool chains] --> Grok
    Cheap[cheap daily] --> Gemini
    Gemini -->|429 switch now| Grok
    Grok -->|cloud down| Local
    Pip --> Local
  end
```

Lindisfarne 793 still from the Caerleon Chronicles map kit (`docs/caerleon-blender-pipeline.md`):

![Lindisfarne 793 map still](docs/assets/sample-frame.png)

## The six agents (public desk roles)

| Agent | Profile id | Job |
| --- | --- | --- |
| Hermes Wren Calder | `wren` | Setup, PC fixes, profile and fallback wiring |
| Hermes Jobbsie | `jobbsie` | Job hunting. Pins **Grok 4.7** for multi-step work |
| Hermes Bia | `bia` | Housing and relocation **research only** (no contacting anyone) |
| Hermes Ælfwyn | `aelfwyn` | Blender workshop for Caerleon Chronicles. **Grok** for JSON/script repair |
| Pip | `pip` | Small file jobs on the **local** 30B model only |
| Hermes Comfy | `comfy` | Local image and video (MiniMax H3). Fictional, historical and mythical characters |

## Routing (not only failover)

API model IDs as of Dec 2026: `grok-4.6`, `grok-4.7`. Template default is `grok-4.6`. **Jobbsie** pins `grok-4.7` for multi-step job work. Ælfwyn uses `grok-4.6` for JSON/script repair. See `docs/per-agent-models.md` for the Gemini spread.

| Work | Model |
| --- | --- |
| Multi-step tools, planning, Blender errors | **Grok** (`grok-4.6` / Jobbsie `grok-4.7`) |
| Cheap chat, titles, compression | Gemini Flash / Flash-Lite (one id per bot) |
| Gemini 429 or quota | switch to Grok immediately |
| Cloud down, or Pip | local Qwen at `127.0.0.1:18434` |

| Agent | Gemini (main) | Grok (fallback 1) |
| --- | --- | --- |
| Wren | `gemini-3.8-flash` | `grok-4.6` |
| Jobbsie | `gemini-3-flash` | **`grok-4.7` pinned** |
| Ælfwyn | `gemini-3-pro-preview` | `grok-4.6` |
| Bia | `gemini-2.5-flash` | `grok-4.6` |
| Pip | unused | unused (local Qwen only) |
| Comfy | `gemini-2.5-flash-lite` | `grok-4.6` (graph repair) |

Each bot still has a chain: Gemini (spread ids) → Grok via xAI OAuth → local Qwen. Retries stay at 1 so a 429 **switches**. See `docs/models-and-fallbacks.md`.

### Reasoner vs router

| | Gemini Flash / Lite | Grok 4.6 / 4.7 |
| --- | --- | --- |
| Job | Volume: chat, titles, compression | Reasoning: tools, schema repair, planning |
| When | Cheap daily, until quota | On purpose for hard turns, and after 429 |
| Context | Fresh each cheap turn | Same transcript kept across the switch |
| Cost | Low until the daily cap | Spend it where it earns |

## Grok in action: JSON Repair

Schema: [`templates/schemas/blender_scene.schema.json`](templates/schemas/blender_scene.schema.json). Full pair: `docs/examples/json-repair.md`.

Broken (missing `camera`, `output` as a string):

```json
{
  "episode_id": "demo-001",
  "scene_id": "demo-map-board-wide",
  "blender_script": "public_demo_map_board.py",
  "output": "sample-frame.png"
}
```

Repaired (Grok, same turn after a 429 if Gemini had the cap):

```json
{
  "episode_id": "demo-001",
  "scene_id": "demo-map-board-wide",
  "blender_script": "public_demo_map_board.py",
  "camera": { "name": "Cam_Wide", "lens_mm": 35 },
  "output": {
    "format": "png",
    "relpath": "docs/assets/sample-frame.png"
  }
}
```

## Failover in action

Redacted from `docs/examples/failover-worked.md`. Same session transcript. Tool JSON already in the thread stays there.

```text
turn:  Ælfwyn, JSON missing camera.name
gemini: HTTP 429  (free-tier daily cap)
agent.api_max_retries: 1
switch: xai-oauth grok-4.6
grok:   same transcript, prior tool JSON kept
result: camera.name = Cam_Wide, file written, operator not asked to retry
```

## Sister-bot sync (channel handshake)

Each Hermes agent has a matching Grok sister-bot. They share a simple **state-sync pipe**: a personal channel the operator already uses (shared chat or a local file). Hermes posts a short status handover. The Grok sister-bot reads it so the next planning or JSON-repair turn is not starting cold.

Optional. Operator-controlled. Never committed to git.

```text
jobbsie  → channel: task=tracker-check status=ok stale_rows=1 send=no
grok-jobbsie: scratchpad updated. next Grok turn already has that row.
wren     → channel: wiring ok. no email.
grok-wren: aligned. wait for operator.
```

See `docs/architecture.md` (Sister-Bot Alignment) and `docs/examples/sister-bot-handshake.md`.

## Safety by design

| Agent | Can leave the machine | Cloud |
| --- | --- | --- |
| Wren | drafts until a yes | Gemini / Grok / local |
| Jobbsie | email only after a yes | Gemini / **Grok 4.7** / local |
| Bia | **research files only**, never contacts anyone | Gemini / Grok / local |
| Ælfwyn | local Blender + schema JSON only | Gemini / Grok / local |
| Pip | files only | **local Qwen only** |
| Comfy | local ComfyUI only | Gemini / Grok for graph repair |

Hop limit: one teammate unless the operator asked for a fan-out. `api_max_retries: 1` so a 429 **switches** instead of looping. `scripts/doctor.py` scans for secret-like strings. The sister-bot channel is operator-controlled and never committed. Full table: `docs/guardrails.md`.

## Observed desk notes (fill from real runs)

Placeholders until you paste numbers from an actual schema-repair turn. Context is kept on a 429 switch.

| | Gemini Flash | Grok (`grok-4.6` / `grok-4.7`) |
| --- | --- | --- |
| Schema pass (Blender JSON) | _TBD_ | _TBD_ |
| Avg latency (desk, not lab) | _TBD_ | _TBD_ |
| Tokens / cost | cheap until cap | spend on the hard turn |
| 429 | switch now | same transcript, tools kept |

## What this repo contains

- `templates/config.yaml` — routing template (no keys)
- `templates/env.example` — empty env names only
- `scripts/setup.py` — create the six profiles
- `scripts/doctor.py` — YAML, env names, llama port, secret scan
- `agents/` — public role cards (no personal data)
- `docs/` — architecture, Caerleon Blender pipeline, guardrails, search/JSON, why Hermes, local H3 video, redacted failover log
- `templates/schemas/` — Grok structured outputs (jobs, Blender scenes)
- `scripts/simulate_429.py` — mock cheap-tier 429 without burning quota
- `SECURITY.md` · `CONTRIBUTING.md` · `CHANGELOG.md`

## What this repo does **not** contain

- `.env`, `auth.json`, API keys, tokens, OAuth dumps
- Live `config.yaml` from a real profile
- Any other Hermes bots
- Live Comfy graphs, real-person stills, or model weights
- Personal notes, calendars, addresses, IDs, chat logs

> [!IMPORTANT]
> Keys stay in each profile `.env`. `scripts/doctor.py` scans the tree for secret-like strings before you push. Never commit `auth.json` or live `config.yaml`. See `SECURITY.md`.

## Requirements (to run a similar desk)

- [Hermes Agent](https://github.com/NousResearch/hermes-agent)
- Optional: Google AI Studio key for Gemini
- Optional: xAI / Grok sign-in (`xai-oauth`)
- Optional: local llama.cpp serving Qwen3-Coder-30B
- Optional: Blender, for the Ælfwyn path only
- Optional: ComfyUI + MiniMax H3 on a local GPU (see `docs/local-video-h3.md`)

## Quick start

```bash
python scripts/doctor.py --offline
python scripts/setup.py --dry-run
python scripts/setup.py
```

Then copy `templates/env.example` to each profile `.env` **locally**. Never commit `.env`. Enable Hermes Bot Mode. The first chat with each bot creates that session.

See `docs/first-30-minutes.md` for one test prompt per agent, `docs/per-agent-models.md` for routing, and `docs/examples/soul-snippet.md` for the minimal `SOUL.md` template. Handoff example: `docs/examples/handoff-transcript.md`. A Gemini to Grok turn that finished: `docs/examples/failover-worked.md`.

Runtime scripts are **Python 3.10+ stdlib only**. `pytest` / PyYAML are for CI.

Mock a Gemini-style 429 (does not call Grok by itself):

```bash
python scripts/simulate_429.py --fail 1 --port 8765
```

A short terminal GIF of that script triggering a context-preserving handover can live at `docs/assets/simulate-429.gif` when you record one. Lindisfarne still stays in the README.

## Limitations

- Local Qwen 30B is slow and weak on long tools. Practical context is about 8k–16k on this box.
- Sister-bot sync is optional. The pipe is never in git.
- This repo is a template, not a running hosted service.

## Credits

Built on [Nous Research Hermes Agent](https://github.com/NousResearch/hermes-agent). Grok via xAI. Local Qwen via llama.cpp.

## License

MIT. See `LICENSE`.
