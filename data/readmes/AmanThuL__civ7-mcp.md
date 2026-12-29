# civ7-mcp

[![Node.js](https://img.shields.io/badge/node-%3E%3D22-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![MCP](https://img.shields.io/badge/MCP-stdio%20server-111827)](https://modelcontextprotocol.io/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

An **MCP server for Sid Meier's Civilization VII** (`1.5.x`) that bridges AI assistants (Claude Code, Codex, Cursor, Gemini CLI) directly to a running match over **CDP (`9444`)** or **FireTuner TCP (`4318`)** — built for both **read-only coaching** and **autonomous turn-by-turn play**.

```mermaid
flowchart LR
    AI["AI Client<br/>(Claude / Codex / Cursor)"] <-->|"stdio JSON-RPC"| MCP["civ7-mcp Server<br/>23 Read + 20 Action Tools"]
    MCP -->|"Narrate & Diary"| D["Markdown + Alerts<br/>~/.civ7-mcp/diary/*.jsonl"]
    MCP -->|"Primary · Async · Achievements OK"| CDP["CDP UI Debugger<br/>127.0.0.1:9444"]
    MCP -->|"Fallback · Sync TCP"| FT["FireTuner Protocol<br/>127.0.0.1:4318"]
    CDP --> GAME["Civ 7 Cohtml UI<br/>(Fog-Filtered Runtime)"]
    FT --> GAME
```

## Capabilities

| Category | Count | Tools |
|---|---:|---|
| **Overview & Alerts** | 5 | `get_connection_status`, `get_game_overview`, `get_notifications`, `get_victory_progress`, `get_diary` |
| **Units & Cities** | 4 | `get_units`, `get_cities`, `get_city_production`, `get_city_growth_options` |
| **Map & Advisors** | 8 | `get_map_area`, `get_strategic_map`, `get_plot`, `get_settle_advisor`, `get_pathing`, `simulate_combat`, `get_advisor_recommendations`, `query_rules_db` |
| **Empire & Choices** | 5 | `get_tech_civics`, `get_policies`, `get_resources_and_trade`, `get_diplomacy`, `get_pending_choices` |
| **Local Utilities** | 1 | `list_saves` *(opt-in: `capture_screen` on macOS)* |
| **Unit Actions** | 5 | `move_unit`, `attack_target`, `unit_action`, `promote_unit`, `skip_remaining_units` |
| **City Actions** | 6 | `set_city_production`, `purchase_item`, `manage_build_queue`, `place_city_population`, `set_town_focus`, `upgrade_town_to_city` |
| **Empire & Turn Loop** | 9 | `set_research`, `set_policies`, `manage_resources`, `diplomatic_action`, `resolve_choice`, `dismiss_popups`, `end_turn`, `save_game`, `load_game` |

> **Modes:** Default exposes **43 tools** (23 read-only + 20 action). Set `CIV7_MCP_READ_ONLY=1` to omit every mutating tool (**23 read-only tools**). Two tools are opt-in: `capture_screen` (`CIV7_MCP_ENABLE_SCREENSHOT=1`, works in read-only mode too) and `run_js` (`CIV7_MCP_ENABLE_RAW_JS=1`, ignored when read-only).

**Built-in highlights**
- **Proactive narration** — `get_game_overview` surfaces turn blockers, idle queues, missing research, unassigned resources, nearby threats, and active volcanoes.
- **Turn diff & diary** — `end_turn` waits for the next turn, diffs before/after state, and appends structured reflections to JSONL (`get_diary`).
- **Fog-of-war enforced** — reads filter strictly through `GameplayMap.getRevealedState`, `Visibility.isVisible`, `Diplomacy.hasMet`, and `MapConstructibles.getHiddenFilteredConstructibles`.
- **Guardrails on risky actions** — `confirm=true` is required for unit deletion, war declaration (including formal war, surprise war, and actions using the declare-war operation), cancelling alliances, razing/liberating cities, overwriting a named save (`save_game` with `overwrite=true`; quicksave does not need it), and `load_game`. See [Security](#security).

## Security

- **Network access:** The game, not this server, opens the debug port (`9444` with `UIDebugger`, `4318` with FireTuner). It has no password, and `UIDebugger` listens on all network interfaces and may be active on `1.5.1` even when commented out. While the game runs, other devices on the same network may be able to run code in the game's UI. The server itself opens no network port; it talks to the AI client over stdio and to the game on `127.0.0.1` by default.
- **What to do:** Enable your OS firewall or block inbound connections to Civilization VII, especially on public or shared networks; turn the debug options off when unused.
- **Data sharing:** Game data goes to your AI client and its model provider. `capture_screen` is off by default; enabling it (`CIV7_MCP_ENABLE_SCREENSHOT=1`) shares the entire screen, other visible apps included.
- **Approvals:** `confirm=true` is set by the AI client, so it is not human approval. Keep your client's approval prompts on for action tools, or use `CIV7_MCP_READ_ONLY=1` for advice only.
- **Untrusted game text:** Text from the game (player names, city names, mods) can reach the model, so be careful with auto-approval in multiplayer or with untrusted mods.

## Quick start

### 1. Configure Civ 7

Open `AppOptions.txt` (keep CRLF line endings):

- **macOS:** `~/Library/Application Support/Civilization VII/AppOptions.txt`
- **Windows:** `%LOCALAPPDATA%\Firaxis Games\Sid Meier's Civilization VII\AppOptions.txt`

Enable the recommended debugger endpoint (often already active on `1.5.1` even when commented out):

```ini
UIDebugger 1
```

> **Firewall note:** Enable your OS firewall and block inbound connections to Civilization VII before using either debug port. See [Security](#security) for details.
>
> **Fallback:** Set `EnableTuner 1` to use FireTuner TCP port `4318`. Note that FireTuner restricts Steam achievements and cannot await async promises (`simulate_combat`).

### 2. Install & probe

```sh
git clone https://github.com/AmanThuL/civ7-mcp.git
cd civ7-mcp
npm ci
npm run probe   # verifies CDP 9444 / FireTuner 4318 while Civ 7 is running
```

### 3. Connect an MCP client

**Claude Code / Cursor (`.mcp.json`)**

```json
{
  "mcpServers": {
    "civ7": {
      "command": "npx",
      "args": ["--no-install", "tsx", "src/mcp/index.ts"]
    }
  }
}
```

Add `"env": { "CIV7_MCP_READ_ONLY": "1" }` for strict coaching mode.

**Codex (`~/.codex/config.toml`)**

```toml
[mcp_servers.civ7]
command = "npx"
args = ["--no-install", "tsx", "src/mcp/index.ts"]
```

**Gemini CLI (`.gemini/settings.json`)**

```json
{
  "mcpServers": {
    "civ7": {
      "command": "npx",
      "args": ["--no-install", "tsx", "src/mcp/index.ts"]
    }
  }
}
```

### 4. Configuration

| Variable | Default | Purpose |
|---|---|---|
| `CIV7_MCP_TRANSPORT` | `auto` | `auto` (CDP then FireTuner), `cdp`, or `tuner` |
| `CIV7_MCP_HOST` | `127.0.0.1` | Civ 7 debug endpoint host |
| `CIV7_MCP_CDP_PORT` | `9444` | Cohtml UI Debugger port |
| `CIV7_MCP_TUNER_PORT` | `4318` | FireTuner TCP port |
| `CIV7_MCP_READ_ONLY` | `0` | `1` registers only the 23 read-only tools |
| `CIV7_MCP_ENABLE_SCREENSHOT` | `0` | `1` enables `capture_screen` (macOS; works in read-only mode; see [Security](#security)) |
| `CIV7_MCP_ENABLE_RAW_JS` | `0` | `1` adds debug `run_js` (ignored when read-only) |
| `CIV7_MCP_DIARY_DIR` | `~/.civ7-mcp/diary` | Directory for per-match JSONL turn diaries |
| `CIV7_MCP_END_TURN_TIMEOUT_MS` | `60000` | Max wait for turn rollover in `end_turn` |
| `CIV7_MCP_END_TURN_POLL_MS` | `500` | Poll interval while waiting for next turn |

## How it works

1. **`src/transport/`** — Serialized CDP WebSocket client (`9444`) and binary FireTuner TCP client (`4318`) with automatic fallback.
2. **`src/runtime/`** — Pure ES JS modules (`globals.js`, `read-state.js`, `queries.js`, `actions-*.js`) injected directly into the Civ 7 UI runtime. Read modules are statically audited and trap-tested against accidental mutations.
3. **`src/spatial/` & `src/narrate/`** — Converts hex coordinates into screen-relative directions (`E`, `NE`, `NW`, `W`, `SW`, `SE`) and renders compact Markdown summaries.
4. **`src/mcp/`** — `McpServer` tool registration, Zod schemas, atomic JSONL turn diary, and stdio transport (all logs go strictly to `stderr`).

See [docs/civ7-api-notes.md](docs/civ7-api-notes.md) for verified `1.5.1` API quirks, FireTuner framing details, and Cohtml C++ binding arity crashes.

## Development

```sh
npm run typecheck    # TypeScript check (tsc --noEmit)
npm test             # Mock-game, transport, spatial, and stdio E2E tests
npm run mcp          # Run server directly over stdio
npm run mcp:readonly # Run read-only server (23 tools)
```

- On Windows, read-only mode is set with the `CIV7_MCP_READ_ONLY=1` environment variable (client config `env`, or `$env:CIV7_MCP_READ_ONLY=1` in PowerShell before `npm run mcp`), because `mcp:readonly` uses POSIX shell syntax.
- Tests run offline against mock Civ 7 runtimes (`tests/fake-game.ts`, `tests/fake-mutable-game.ts`), mock CDP WebSocket, and mock FireTuner TCP servers.
- Live-verified on **Civ 7 1.5.1 (macOS, CDP 9444)** across read-only queries and turn actions (`save_game`, `set_city_production`, `manage_build_queue`, `end_turn`, `dismiss_popups`, `resolve_choice`, `set_research`, `set_policies`, `place_city_population`, `simulate_combat`, `attack_target`, `move_unit`). Not yet live-exercised: `purchase_item`, `upgrade_town_to_city`, `diplomatic_action`, `load_game`, and FireTuner TCP fallback.

## Requirements

- **Node.js** `>= 22`
- **Sid Meier's Civilization VII** `1.5.x` (tested on `1.5.1`, macOS)
- `capture_screen` is opt-in (`CIV7_MCP_ENABLE_SCREENSHOT=1`) and currently uses macOS `/usr/sbin/screencapture`

## Credits & License

Architecture inspired by [lmwilki/civ6-mcp](https://github.com/lmwilki/civ6-mcp) and FireTuner binary protocol references from [ghost-ng/FiretunerTerminal](https://github.com/ghost-ng/FiretunerTerminal).

Released under the [MIT License](LICENSE).
