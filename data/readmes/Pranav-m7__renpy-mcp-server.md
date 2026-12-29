# renpy-mcp-server

**Ren'Py MCP Server** is a free, open-source, plug-and-play **Model Context Protocol (MCP)** server built with **FastMCP** that connects AI coding assistants (**Claude Desktop**, **Cursor**, **Antigravity**, **VS Code**) directly to your **Ren'Py SDK**.

Instead of manually hunting down syntax errors or wiring up branching scenes, let your AI agent run native Ren'Py `lint`, `compile`, web builds, translation checks, asset auditing, and **Mermaid story flowcharts** in one click — with zero boilerplate code, built-in SDK auto-discovery, and `uvx` instant setup.

---

## Think of It Like This (ELI5)

Imagine you're building a visual novel in **Ren'Py**. Normally, you have to:
- Write `.rpy` files by hand
- Hope you didn't put a tab instead of 4 spaces
- Open the Ren'Py Launcher every time to lint, compile, or test
- Manually check if a background image is missing or the wrong size

**Ren'Py MCP Server gives your AI assistant hands and eyes inside your Ren'Py project.**
Once you plug it in, you can just talk in plain English:
> *"Check my game for broken jumps, make a placeholder background for the tavern, fix any lint errors, and launch the game so I can play it."*

And your AI does it safely — with automatic backups before every edit!

---

## What It Can Do

| Category | Features |
|---|---|
| **Setup & Health Check** | Auto-finds your Ren'Py SDK on Windows, macOS, and Linux (`doctor`). Works gracefully even if the SDK isn't installed yet. |
| **Safe Script Editing** | Create new games (`create_project`), read/write/patch `.rpy` files with **automatic backups** (`.renpy_mcp_backups/`), **syntax & indentation checks** (blocks tabs, unclosed quotes, broken blocks), and **one-click undo** (`rollback_script`). |
| **Story Flowcharts & Pacing** | Turn all your `.rpy` files into a **Mermaid.js flowchart** or JSON graph (`get_story_graph`), flagging unreachable labels, dead ends, and broken jumps. Also measures word count, reading time, choice density, and "wall-of-text" scenes (`analyze_pacing`). |
| **Asset Audit & Placeholder Art** | Finds missing images/audio, unused files, naming issues, and background resolution mismatches (`audit_assets`). Generates clean, labeled PNG **placeholder backgrounds** (`1920x1080`) and **transparent character sprites** (`600x1000`) with Pillow (`generate_placeholder_asset`). |
| **Native Ren'Py SDK Tools** | Run official `lint_project`, `compile_project`, non-blocking `launch_game`, `generate_translations` (with untranslated counts), and HTML5 `build_web`. |
| **Smart Context & Prompts** | Built-in resource `renpy://project/{project}/overview` and ready-made prompts: `write_scene`, `fix_lint_errors`, and `create_branching_choice`. |

---

## How to Install & Run (Super Easy)

### Step 1: Install `uv` (one-time)

`uv` is a tiny tool that installs and runs Python apps cleanly without breaking anything on your PC.

- **Windows (PowerShell):**
  ```powershell
  powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
  ```
- **macOS / Linux:**
  ```bash
  curl -LsSf https://astral.sh/uv/install.sh | sh
  ```

### Step 2: Connect It to Your AI App

Pick your AI assistant below and paste the config snippet. Replace the folder paths with your own:
- `RENPY_PROJECTS_DIR` — the folder where you keep your Ren'Py games *(optional; defaults to current folder)*
- `RENPY_SDK_PATH` — the folder where you extracted Ren'Py *(optional; auto-discovered if unset)*

#### Antigravity (`mcp_config.json`)
```json
{
  "mcpServers": {
    "renpy-mcp": {
      "command": "uvx",
      "args": ["renpy-mcp"],
      "env": {
        "RENPY_PROJECTS_DIR": "C:/path/to/your/renpy-projects",
        "RENPY_SDK_PATH": "C:/path/to/renpy-8.x.x-sdk"
      }
    }
  }
}
```

#### Cursor (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "renpy-mcp": {
      "command": "uvx",
      "args": ["renpy-mcp"],
      "env": {
        "RENPY_PROJECTS_DIR": "C:/path/to/your/renpy-projects",
        "RENPY_SDK_PATH": "C:/path/to/your/renpy-8.x.x-sdk"
      }
    }
  }
}
```

#### Claude Desktop (`claude_desktop_config.json`)
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`
- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`

```json
{
  "mcpServers": {
    "renpy-mcp": {
      "command": "uvx",
      "args": ["renpy-mcp"],
      "env": {
        "RENPY_PROJECTS_DIR": "C:/path/to/your/renpy-projects",
        "RENPY_SDK_PATH": "C:/path/to/your/renpy-8.x.x-sdk"
      }
    }
  }
}
```

#### Running from a Local Clone (No PyPI Needed)
```bash
git clone https://github.com/Pranav-m7/renpy-mcp-server.git
cd renpy-mcp-server
uv sync --dev
```
Then use this in your MCP config:
```json
{
  "mcpServers": {
    "renpy-mcp": {
      "command": "uv",
      "args": ["--directory", "/full/path/to/renpy-mcp-server", "run", "renpy-mcp"],
      "env": {
        "RENPY_PROJECTS_DIR": "/path/to/your/renpy-projects"
      }
    }
  }
}
```

### Step 3: Run Standalone (Optional HTTP Mode)
Want to run the server over HTTP instead of `stdio`?
```bash
uv run renpy-mcp --transport streamable-http
```
It starts at `http://127.0.0.1:8000/mcp`.

---

## First Prompts to Try

Copy-paste any of these into your AI assistant:

1. `"Run doctor and list all my Ren'Py projects."`
2. `"Create a new 1920x1080 Ren'Py project called MidnightTrain with a placeholder background 'bg cabin' and sprite 'detective neutral'."`
3. `"Show me the story graph for MidnightTrain as a Mermaid flowchart and flag any dead ends or unreachable labels."`
4. `"Audit all assets in MidnightTrain and check for walls of text longer than 25 lines."`
5. `"Lint MidnightTrain, fix any errors, and launch the game."`

---

## Development & Testing

```bash
uv sync --dev
uv run ruff check .
uv run pytest
uv run renpy-mcp --help
```

## Built-In Safety Guardrails

- **Strict Path Sandboxing:** All file reads/writes stay strictly inside your target project folder (`../` traversal is blocked).
- **Automatic Backups:** Every script edit saves a timestamped snapshot to `.renpy_mcp_backups/` so you can undo anytime.
- **No Stdout Pollution:** Logs go strictly to `stderr` so MCP JSON-RPC communication never breaks.
- **Cross-Platform Subprocess Safety:** Never uses `shell=True`, enforces UTF-8 decoding (preventing Windows `cp1252` crashes), and cleans up timed-out processes.

## License

MIT
