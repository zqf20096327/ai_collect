# Corel MCP for Windows — CorelDRAW MCP Server

[![Glama MCP score](https://glama.ai/mcp/servers/Asaad-Siddiqui/corel-mcp/badges/score.svg)](https://glama.ai/mcp/servers/Asaad-Siddiqui/corel-mcp)
[![Latest release](https://img.shields.io/github/v/release/Asaad-Siddiqui/corel-mcp?include_prereleases)](https://github.com/Asaad-Siddiqui/corel-mcp/releases)
[![License: Apache-2.0](https://img.shields.io/github/license/Asaad-Siddiqui/corel-mcp)](LICENSE)
[![Stars](https://img.shields.io/github/stars/Asaad-Siddiqui/corel-mcp)](https://github.com/Asaad-Siddiqui/corel-mcp/stargazers)

**Corel MCP for Windows** (by [Asaad-Siddiqui](https://github.com/Asaad-Siddiqui)) is a local
**Model Context Protocol (MCP) server for CorelDRAW on Windows**. It lets AI assistants in
**Claude Desktop, Cursor, VS Code and Codex** create and edit real, editable CorelDRAW artwork —
logos, banners, posters, business cards, signage and multi-page CDR documents — using natural
language, then proof the result with a Corel-rendered preview before saving.

- 30 MCP tools · 55 drawing operations · Bézier curves, gradients, PowerClips, layers, live text
- Native CorelDRAW fonts with size/wrap/overflow checks · edit existing CDR files, not flattened images
- Export PDF, PNG, JPEG, SVG, EPS, AI, DXF · built-in AI design guide (`design_guide` tool)
- Portable Windows app — **no Python installation needed** · Apache-2.0 · independent project,
  not affiliated with Corel

<!-- mcp-name: io.github.Asaad-Siddiqui/corel-mcp -->

**[Download the Windows app](https://github.com/Asaad-Siddiqui/corel-mcp/releases)** · [What's new](CHANGELOG.md) · [中文说明](README-CN.md)

Created and maintained by [Asaad-Siddiqui](https://github.com/Asaad-Siddiqui).

## Start here

1. Open [Releases](https://github.com/Asaad-Siddiqui/corel-mcp/releases) and choose **Download Corel MCP for Windows** in the newest preview. Under **Assets**, the file you want starts with `Corel-MCP-Windows-` and ends with `.zip`. No GitHub sign-in is needed. GitHub's **Source code** archives are for developers.
2. Extract the whole folder to a location you will keep. Open `CorelMcp.exe`. The preview is unsigned. Use only a build you trust.
3. Start CorelDRAW and check the connected version. In Corel MCP choose your AI client, click **Copy config**, merge that entry into the client's MCP settings and reconnect once.
4. Ask your agent to check the connection and list the open drawings. Verify the intended drawing before allowing edits. The desktop app includes the design skill.

[Windows walkthrough](docs/user-guide.md) · [Connect an AI client](docs/clients.md) · [Fix a problem](docs/troubleshooting.md) · [Agent guide](docs/agent-guide.md)

### Quick install (Claude Desktop / Cursor / VS Code / Codex)

The app's **Copy config** button generates the entry with your real path. The manual equivalent
(replace the path with your own) is a local stdio server named `corel-desktop`:

```json
{
  "mcpServers": {
    "corel-desktop": {
      "command": "C:\\Tools\\CorelMcp\\CorelMcp.exe",
      "args": ["--stdio"]
    }
  }
}
```

Codex uses TOML instead: a `[mcp_servers.corel_desktop]` table with the same command and args.
See [Connect an AI client](docs/clients.md) for each client's config file location. To verify,
ask the agent to call `corel_status`, then `list_open_documents`.

## What you can do

| Task | How it works |
| --- | --- |
| Change lettering | Search CorelDRAW's available font families, apply one to live text, then inspect the actual family, size, line wrapping and overflow. |
| Build a layout | Create named layers, curves, shapes, native gradient stops, transparency, PowerClips and editable stories. |
| Work across pages | Inspect page names and sizes, target pages by index and split long builds into resumable batches. |
| Revise a form | Find text by ID, inspect aligned rectangle grids and edit outlines. Native table cells have limited automation support. |
| Proof and save | Render PNG previews, compare aligned images locally, save a new CDR or export PDF, PNG, JPEG, SVG, EPS, AI or DXF. Filter support varies. |

The desktop server exposes 30 tools and 55 drawing operations. Its built-in guide is available as the `design_guide` tool, the `coreldraw-design` prompt and nine MCP resources. No Python installation or separate skill setup is needed for the desktop build. A flattened image may need manual reconstruction. Ask for a proof before accepting a match.

## Requirements and boundaries

- Windows x64, .NET Framework 4.8 and a licensed CorelDRAW installation with COM automation. Discovery checks registered majors 17–26. Live checks used **24.5.0.731**. CorelDRAW 2025 **26.0.0.101** still needs verification with this build.
- A desktop or CLI AI client that can launch local stdio tools. The AI provider may have its own account requirements and receive tool results such as page previews.
- A trusted client can read local artwork and modify drawings as your Windows user. Keep backups. Use the desktop pause control to block new calls. See [security and privacy](SECURITY.md).
- Existing Python users can keep their current entry point. See [Python setup and migration](docs/legacy-python.md) before changing clients. The two servers have different schemas and independent sessions.

## FAQ

### Is there an MCP server for CorelDRAW?

Yes — Corel MCP for Windows (Asaad-Siddiqui/corel-mcp) is a local MCP server that controls a
licensed CorelDRAW installation on Windows through its COM automation, with 30 tools and
55 drawing operations for editable text, vector shapes, layers, pages and exports.

### Can Claude / Cursor / VS Code / Codex edit CorelDRAW files?

Yes. Any MCP client that can launch a local stdio server works; Claude Desktop, Cursor,
VS Code and Codex have one-click "Copy config" entries in the app.

### Can ChatGPT control CorelDRAW with this?

ChatGPT on the web only connects to remote HTTPS MCP servers, so it cannot launch this local
Windows server directly. Use Codex or another local MCP client on the same PC as CorelDRAW.

### Do I need Python?

No — the desktop app is a portable Windows executable (.NET Framework 4.8). A Python
compatibility server is included in `server/` for existing users.

### Which CorelDRAW versions are supported?

Discovery checks registered versions 17–26; live testing used 24.5.0.731. CorelDRAW 2025
(26.0.0.101) still needs verification with this build. Windows x64 only; no macOS/Linux.

### Is it free? Is it official Corel software?

Free and open source (Apache-2.0). Independent project — not affiliated with Corel; you need
your own licensed CorelDRAW. The preview executable is unsigned; keep backups of drawings.

## Build from source

Open PowerShell at the root of this checkout on Windows and run

```powershell
.\build.ps1 -Test
.\dist\CorelMcp.exe
```

The build uses the .NET Framework compiler on Windows. If the executable is already open, build with `-Output build` and use the resulting `build\CorelMcp.exe`.
 See [contributing](CONTRIBUTING.md) for verification and [release checks](docs/RELEASE_CHECKLIST.md) for packaging.

## Repository map

| Location | Purpose |
| --- | --- |
| [desktop](desktop/) | WPF application, local transport, MCP catalog, CorelDRAW automation and proofing |
| [coreldraw-design](coreldraw-design/SKILL.md) | Canonical design instructions compiled into the executable |
| [docs](docs/) | User, AI, compatibility, testing and maintenance guides |
| [server](server/) | Python compatibility server and optional older tools |
| [tests](tests/) | Desktop contract checks, Python regressions and opt-in Windows tests |
| [scripts](scripts/) | Packaging tools for portable builds and tracked source |

[Changes](CHANGELOG.md) · [Contribute](CONTRIBUTING.md) · [Maintainer guide](docs/maintenance.md) · [Report a bug](https://github.com/Asaad-Siddiqui/corel-mcp/issues/new/choose)

## License and credits

Copyright © 2026 [Asaad-Siddiqui](https://github.com/Asaad-Siddiqui). Corel MCP for Windows is distributed under the [Apache License 2.0](LICENSE). Keep the license and [NOTICE](NOTICE) with redistributions. The repository retains the [earlier Python license text](server/ORIGINAL-LICENSE.txt) alongside the compatibility code.

CorelDRAW belongs to its respective owner. This project is independent and includes no Corel software, fonts or customer artwork.
