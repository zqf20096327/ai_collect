# Anything ACP

**Any model. Any provider. One protocol.**

A zero-dependency, provider-agnostic **Agent Client Protocol (ACP)** bridge that connects ACP-compatible applications (**Unreal Engine 5.9 Unreal Assistant**, Zed, JetBrains, etc.) to:

- **Local LLMs** — Ollama, Magnitude, LM Studio, llama.cpp, vLLM
- **Cloud AI Providers** — Hanzo AI (`https://api.hanzo.ai/v1`), OpenRouter (`https://openrouter.ai/api/v1`), and any OpenAI-compatible `/v1/chat/completions` endpoint
- **MCP Tool Calling** — built-in Streamable-HTTP Model Context Protocol (MCP) client so your LLM can call editor tools (such as Unreal MCP)

## Features

- **Zero external dependencies** — pure Python 3.10+ standard library
- **Multi-profile switching** — define multiple providers in `config.json` and switch mid-chat with `/model <profile_id>` or via ACP `configOptions` / `session/set_model`
- **Streaming + Reasoning** — streams both `agent_message_chunk` and `agent_thought_chunk`
- **Resilient retries & pacing** — automatic exponential backoff (honoring `Retry-After`) on transient `429`/`5xx`/network errors, plus optional request pacing (`min_request_interval`)
- **BYOK & Local-first** — reads API keys from environment variables (`api_key_env`) so secrets never touch Git

## Installation

```bash
pip install anything-acp
```

Or run directly with `uvx`:

```bash
uvx anything-acp --help
```

## Quick Start

1. Copy `config.example.json` to `~/.anything-acp/config.json` (or pass `--config /path/to/config.json`):

```json
{
  "default_profile": "hanzo-zen7-flash",
  "enable_mcp": true,
  "max_tool_rounds": 15,
  "profiles": [
    {
      "id": "hanzo-zen7-flash",
      "name": "Hanzo AI: Zen7 Flash",
      "base_url": "https://api.hanzo.ai/v1",
      "api_key_env": "HANZO_API_KEY",
      "model": "zen7-flash"
    },
    {
      "id": "openrouter-auto",
      "name": "OpenRouter: Auto",
      "base_url": "https://openrouter.ai/api/v1",
      "api_key_env": "OPENROUTER_API_KEY",
      "model": "openrouter/auto"
    },
    {
      "id": "local-ollama",
      "name": "Local Ollama: Qwen3.8 27B",
      "ollama_url": "http://127.0.0.1:11434",
      "model": "qwen3.8:27b"
    }
  ]
}
```

2. Set your API keys as environment variables (for cloud providers):

```bash
export HANZO_API_KEY="sk-..."
export OPENROUTER_API_KEY="sk-or-..."
```

> **Not included: Hanzo `zen7-coder`.** When tested on 2026-12-20, long requests came back empty: Hanzo closed the stream after about 2 minutes, while the model was still thinking. Use `zen7-flash` instead.

## Using with Unreal Engine 5.9 (Unreal Assistant)

In **Editor Preferences → General - Unreal Assistant → External Agent**:

1. Check **Use External Agent**
2. Set **External Agent** to **Custom**
3. Set **Custom Agent Command** to `anything-acp` (or the full path to `anything-acp.exe` / `uvx`)
4. *(Optional)* Add **Custom Agent Arguments** such as `--config`, `C:\path\to\config.json`
5. In the **Assistant** panel dropdown, switch to **Custom**

Inside the chat (in **Unreal Assistant** or any ACP client), type `/help` to see all local commands — including `/status`, `/model`, `/compact`, `/clear`, `/cache`, `/recall`, `/record`, `/export`, and `/replay`.

## Using with Zed

Add anything-acp to `agent_servers` in Zed's `settings.json`, with the full path to your config:

```json
{
  "agent_servers": {
    "anything-acp": {
      "type": "custom",
      "command": "uvx",
      "args": ["anything-acp", "--config", "/path/to/config.json"]
    }
  }
}
```

Start Zed from a terminal that has your API keys set, so that anything-acp gets them too. Then click **+** at the top of the Agent Panel and choose **anything-acp**. The **Zed Agent** thread that opens first is Zed's own agent.

Pick a model at the bottom of the panel, or type `/model <profile_id>`. Zed doesn't need an AI account, because anything-acp calls the model.

To give the model tools, add an HTTP MCP server to `.mcp.json` in the project folder, as shown under [Connecting MCP servers](#connecting-mcp-servers-mcpjson).

## In-Chat Slash Commands

All slash commands are intercepted locally by `anything-acp` and execute immediately with **zero LLM tokens**:

| Command | Description |
| --- | --- |
| `/status` (or `/stats`) | Show active model, session stats (LLM calls, retries, tokens, MCP ok/failed/cached counts), context %, and output directories |
| `/preview [filename \| list]` | Emit an inline ACP image preview + clickable file link for the latest (or named) screenshot in `image_dir` |
| `/model` | Show current model profile and list all available profiles from `config.json` |
| `/model <profile_id>` | Switch LLM provider/model mid-chat while keeping session history and MCP tools |
| `/compact [--force]` | Compact older `tool` outputs when needed to free context space (reports if not needed yet unless `--force` is given) |
| `/clear` | Clear chat history (keeps system prompt, active model profile, MCP tools, and active recorder) |
| `/cache [status \| clear \| on \| off]` | Inspect, clear, or toggle the local read-only schema/doc MCP cache |
| `/recall [query]` | Search recent working tool calls (`ok: true`) from past `.jsonl` recordings |
| `/record [on [dir] \| off]` | Check recording status, start recording to `<dir>/<timestamp>_<session>.jsonl`, or stop recording |
| `/export [out.json] [preset] [--append]` | Filter failed and read-only calls from the active/latest recording and export (or append with `--append`) to a replay recipe |
| `/prune <recipe.json> --from-step N [--to-step M]` | Remove a 1-based step range from a saved recipe JSON and re-index remaining steps |
| `/replay <recipe.json> [--dry-run]` | Replay a saved recipe directly against the session's MCP server (no LLM involved) |
| `/help` | Print the built-in slash command reference in chat |

- **Smart `/compact` feedback**: At `>= 75%` of `max_context_chars`, `anything-acp` appends a one-line notice at the end of the reply suggesting `/compact`. Running `/compact` when context is below `40%` and has fewer than `4` tool outputs reports `Compaction not needed yet` (preserving LLM prefix caching) unless `--force` is passed.
- **Default folders**: Run `/status` at any time to verify exact paths (`<project_dir>/screenshots` for MCP-returned images by default, `<project_dir>/recordings` when `/record on` is used without a directory, and `~/.anything-acp/cache` + `~/.anything-acp/sessions`).

### Connecting MCP servers (`.mcp.json`)

`anything-acp` automatically connects to any HTTP MCP servers passed by the ACP client in `session/new`. If the client passes no `mcpServers`, `anything-acp` falls back to `.mcp.json` in your project folder. For Unreal MCP:

```json
{
  "mcpServers": {
    "unreal-mcp": {
      "type": "http",
      "url": "http://127.0.0.1:8000/mcp"
    }
  }
}
```

## Retry & Rate-Limit Configuration

All retry and pacing options can be set at the top level of `config.json` and optionally overridden per profile:

| Option | Default | Description |
| --- | --- | --- |
| `max_retries` | `3` | Retry attempts on transient errors (`429`, `500`, `502`, `503`, `504`, or connection/timeout blips) |
| `retry_base_delay` | `1.0` | Initial exponential backoff delay in seconds (with jitter) |
| `retry_max_delay` | `15.0` | Maximum backoff delay in seconds (also caps `Retry-After` waits) |
| `min_request_interval` | `0.0` | Minimum seconds between consecutive LLM requests (useful for pacing rapid MCP tool loops against strict cloud rate limits, e.g. `0.5`) |
| `max_tool_output_chars` | `100000` | Maximum characters kept from a single MCP tool response before truncating |
| `max_context_chars` | `240000` | Auto-compact older tool outputs (keeping recent turns & assistant/tool pairing valid) when total session messages exceed this size; also triggers automatic compaction + retry once on HTTP 400 |
| `enable_images` | `false` | Pass MCP image blobs directly to vision-capable models instead of replacing them with a placeholder |
| `image_dir` | `""` | Optional directory to save MCP-returned images (e.g. Unreal's `CaptureEditorViewport`); defaults to `<project_dir>/screenshots` when empty |
| `record_dir` | `""` | Directory to record session prompts and MCP tool calls as `.jsonl` (empty disables auto-recording) |
| `record_preset` | `"generic"` | Default host filter preset (`"generic"`, `"unreal"`, `"blender"`) used when exporting recipes |
| `persist_sessions` | `true` | Save ACP chat sessions locally as JSON and advertise `loadSession` (`session/load`) so Unreal Assistant can reopen past chats after restart |
| `session_dir` | `""` | Optional folder for persisted sessions (defaults to `~/.anything-acp/sessions`) |
| `enable_tool_cache` | `true` | Cache deterministic read-only MCP schema/doc tool responses (`list_toolsets`, `describe_tools`, `docs`, `schema`, `read_me`, etc.) locally across sessions |
| `cache_ttl_seconds` | `86400` | TTL in seconds for cached MCP schema/doc responses (`0` disables expiration) |
| `cache_dir` | `""` | Optional folder for `tool_cache.json` (defaults alongside `session_dir` / `~/.anything-acp/cache`) |
| `cacheable_tools` | `[...]` | Optional custom list of static read-only tool names eligible for caching |
| `enable_error_recall` | `true` | When an MCP tool call fails, append up to 2 recent matching working examples (`ok: true`) from `.jsonl` recordings to help the LLM self-correct |

## Local Schema Cache & Error Recall

`anything-acp` reduces wasted tokens and repeated trial-and-error across sessions for any MCP server (Unreal, Blender, filesystem, etc.):

- **Static Schema & Docs Cache (`ToolResultCache`)**: Deterministic read-only schema/documentation calls (`list_toolsets`, `describe_toolsets`, `describe_tools`, `list_tools`, `get_schema`, `schema`, `docs`, `read_me`, `help`, `get_help`, matched on both top-level tool names and wrapper `arguments.tool_name`) are cached locally in `tool_cache.json` with a configurable TTL (`86400s` default). Live scene queries and mutating tools are never cached. Manage mid-chat with `/cache [status | clear | on | off]`.
- **Error-Triggered Recall (`RecordingRecall`)**: When an MCP tool call fails (`ok: false`), `anything-acp` scans past `.jsonl` recordings for recent `ok: true` calls matching the same tool and appends up to 2 working argument examples to the tool error message sent back to the model. You can also search past working calls manually at any time with `/recall <query>`.

## Token Usage

When the server reports it, each `session/prompt` result carries what the turn used, summed over its tool rounds: `"usage": {"inputTokens", "outputTokens", "totalTokens", "cost"}`. `cost` is in USD and is only there if the server charged for it (OpenRouter reports this).

## Record, Inspect & Replay (Zero-LLM Idempotent Playback)

LLM-driven MCP sessions cost tokens and time, while also producing exploratory read calls and failed retries. `anything-acp` lets you record any session at the MCP boundary, filter out failures and read-only lookups into a clean JSON recipe, inspect or tweak arguments in a standalone HTML UI, and replay the exact build directly against your MCP host with **zero LLM calls**.

### 1. Recording a Session
- **Automatic**: set `"record_dir": "recordings"` (and optionally `"record_preset": "unreal"` or `"blender"`) in `config.json`, or pass `--record-dir recordings`.
- **On demand in chat**:
  - `/record` — check recording status and active `.jsonl` path
  - `/record on [dir]` — start recording the current session
  - `/record off` — stop recording
  - `/export [recipe.json] [preset]` — export only successful mutating calls from the current/latest recording
  - `/replay <recipe.json> [--dry-run]` — replay a saved recipe inside the live session

### 2. Exporting, Inspecting & Editing Recipes
- **Export clean recipe via CLI**:
  ```bash
  anything-acp export recordings/20261217_session.jsonl -o recipe.json --preset unreal
  ```
- **Interactive Local UI (`inspect`)**:
  ```bash
  anything-acp inspect recipe.json
  ```
  Opens a local inspector (`http://127.0.0.1:8765`) where you can toggle steps, reorder/delete calls, edit JSON arguments, define `{{variable}}` swaps, save back to disk, or run **Dry Run** / **Run Replay**.
- **Standalone Static HTML (`export-html`)**:
  ```bash
  anything-acp export-html -o inspector.html --source recordings/20261217_session.jsonl
  ```
  Writes a self-contained single-file HTML editor that works offline via `file://`, lets you drag-and-drop any `.jsonl` recording or `.json` recipe, edit steps and variables, and download a clean `.recipe.json`.
- **Live Interactive Demo (GitHub Pages)**:
  Try the Recipe Inspector directly in your browser (preloaded with [`community/snowballXmas/prompt1.recipe.json`](community/snowballXmas/prompt1.recipe.json) — 88 clean Unreal Engine 5.9 steps for building the Snowy Singapore Marina Bay map; see [`community/snowballXmas/README.md`](community/snowballXmas/README.md) for the full 3-recipe playable game):
  **https://seehiong.github.io/anything-acp/**

### 3. Replaying Recipes (Two Ways)

You can run a saved recipe with **zero LLM calls** either inside the chat panel or directly from a terminal (as long as your host editor / MCP server such as Unreal Editor on `http://127.0.0.1:8000/mcp` is running):

**Option A — Directly inside Unreal Assistant / ACP Chat**
```text
/export recipe.json unreal
/replay recipe.json --dry-run
/replay recipe.json
```

**Option B — From the Command Line (with `{{variable}}` swaps)**
Use `{{var_name}}` placeholders anywhere inside step arguments (for example `"{{project_scale}}"` or `"{{asset_path}}"`):

```bash
anything-acp export recordings/20261217_session.jsonl -o recipe.json --preset unreal
anything-acp replay recipe.json --dry-run
anything-acp replay recipe.json --var snowball_scale=13.5 --from-step 1 --skip-tags import
```

- Exact placeholder strings (`"{{count}}"`) preserve JSON types (`int`, `float`, `bool`, `list`, `dict`); inline placeholders perform string substitution.
- With `"idempotent": true`, responses matching `soft_error_patterns` (such as `"already exists"`) are treated as `soft_ok` instead of aborting playback.

### Host Notes (Unreal / Blender)
- **Unreal Engine**:
  - **Disable Editor Auto-Save** (`Edit -> Editor Preferences -> General -> Loading & Saving -> Auto Save`) during long replays so Unreal's auto-save popup does not stall the game thread mid-import.
  - End Play-in-Editor (**PIE**) before replaying level or Blueprint edits.
  - Steps containing World Partition `_UAID_...` actor paths are flagged with a portability warning on export because those generated GUIDs differ across fresh levels; prefer `execute_python` queries by folder/class or `BlueprintDslToolset.Write` for repeatable cross-project recipes.
- **Blender**:
  - Start from a clean `.blend` startup file before replaying full scene recipes (`--preset blender`).

## MCP Pass-Thru Proxy (`anything-acp proxy`)

Want to record and cache MCP calls made by **any external MCP client** (Antigravity, Claude Code, Cursor, Zed) without going through ACP? Run `anything-acp proxy` in front of your upstream HTTP MCP server:

```bash
anything-acp proxy --upstream http://127.0.0.1:8000/mcp --port 8800 --record-dir recordings --preset unreal
```

Point your MCP client to `http://127.0.0.1:8800/mcp` instead of `:8000/mcp`:
- Every `tools/call` is transparently forwarded and recorded in the exact same `.jsonl` format (ready for `export`, `prune`, `inspect`, and zero-token `replay`).
- Static read-only schema/doc calls are served from the local `ToolResultCache` (disable with `--no-cache`).
- Check live counters and the active recording path at `http://127.0.0.1:8800/health`.

## Disclosure

Hanzo AI provided gifted AI credits to test `anything-acp` against Hanzo's API. `anything-acp` is an independent, provider-agnostic open-source project; all opinions, benchmarks, and results are my own.

## License

MIT © 2026 seehiong
