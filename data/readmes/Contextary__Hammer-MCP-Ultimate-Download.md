<p align="center">
  <img src="assets/desktop-logo.svg" width="80" alt="Hammer MCP Ultimate logo">
</p>

<h1 align="center">Hammer MCP Ultimate Download</h1>

<p align="center">
  <strong>Describe the map. Your AI agent builds it in Hammer.</strong><br>
  A Windows desktop app and Model Context Protocol (MCP) server for<br>
  Garry's Mod Hammer, Hammer++, and Source engine map creation.
</p>

<p align="center">
  <a href="https://github.com/Contextary/Hammer-MCP-Ultimate-Download/releases/latest"><img src="https://img.shields.io/github/v/release/Contextary/Hammer-MCP-Ultimate-Download?label=latest%20release" alt="Latest stable release"></a>
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-0078D6" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/protocol-MCP-6f42c1" alt="Model Context Protocol">
  <img src="https://img.shields.io/badge/license-commercial-blue" alt="Commercial software">
</p>

<p align="center">
  <a href="https://github.com/Contextary/Hammer-MCP-Ultimate-Download/releases/latest"><strong>Download the latest Windows installer</strong></a>
  · <a href="https://contextary.dev/?view=product">Product tour</a>
  · <a href="https://contextary.dev/?view=docs">Setup guide</a>
  · <a href="https://contextary.dev/?view=pricing">Pricing &amp; plans</a>
</p>

<p align="center">
  <a href="https://github.com/Contextary/Hammer-MCP-Plugins#install-with-codex"><img src="https://img.shields.io/badge/Codex-local%20plugin-10a37f" alt="Codex local plugin"></a>
  <a href="https://github.com/Contextary/Hammer-MCP-Plugins#install-with-codex"><img src="https://img.shields.io/badge/ChatGPT-local%20workspace-10a37f" alt="ChatGPT local workspace integration"></a>
  <a href="https://github.com/Contextary/Hammer-MCP-Plugins#install-with-claude-code"><img src="https://img.shields.io/badge/Claude%20Code-plugin-d97757" alt="Claude Code plugin"></a>
  <a href="https://github.com/Contextary/Hammer-MCP-Plugins/blob/main/llms-install.md#cline-specific-configuration"><img src="https://img.shields.io/badge/Cline-setup%20tested-22c55e" alt="Cline setup tested"></a>
  <a href="https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.Contextary%2Fhammer-mcp-ultimate"><img src="https://img.shields.io/badge/MCP%20Registry-active-22c55e" alt="Official MCP Registry active"></a>
  <a href="https://github.com/Contextary/Hammer-MCP-Plugins/blob/main/docs/mcpb.md"><img src="https://img.shields.io/badge/MCPB-Windows%20bundle-0078d6" alt="Windows MCPB desktop bundle"></a>
  <a href="https://claude.ai/plugins/id/c7ca1de1-552d-4e5e-b02f-18d6126be870%40anthropic-plugin-directory"><img src="https://img.shields.io/badge/Claude%20skills-published-22c55e" alt="Claude skills guide published"></a>
  <a href="https://github.com/cline/mcp-marketplace/issues/4792"><img src="https://img.shields.io/badge/Cline%20Marketplace-submitted-eab308" alt="Cline Marketplace submission pending"></a>
  <a href="https://github.com/Contextary/Hammer-MCP-Gemini"><img src="https://img.shields.io/badge/Gemini%20CLI-extension%20available-4285f4" alt="Gemini CLI extension available"></a>
  <a href="https://github.com/Contextary/Hammer-MCP-Plugins/blob/main/docs/openai-guide.md"><img src="https://img.shields.io/badge/OpenAI%20guide-package%20ready-eab308" alt="OpenAI skills guide package ready, not directory approved"></a>
</p>

## Integrations & marketplaces

**Choose your AI client.** Full MCP connections provide map inspection, brush/entity editing, route and clearance checks, content discovery, and compile diagnostics, with backups and approvals. The local plugin adds four guided workflows: full-app setup, mapping, read-only review and compile-log diagnosis.

| Integration | Features | Setup & availability |
| --- | --- | --- |
| **Codex desktop / CLI** | Local MCP tools, four skills and verified silent full-app setup. | [Install the repository plugin](https://github.com/Contextary/Hammer-MCP-Plugins#install-with-codex). |
| **ChatGPT local Work/Codex** | The same local plugin, skills and setup flow in supported Windows workspaces. | [Local workspace setup](https://github.com/Contextary/Hammer-MCP-Plugins#install-with-codex); client availability and workspace policy apply. |
| **Claude Code** | Local MCP tools, setup skill, mapping reviews and compile guidance. | [Install the repository plugin](https://github.com/Contextary/Hammer-MCP-Plugins#install-with-claude-code). The full MCP plugin is not listed in Claude's curated directory. |
| **Cline** | Native stdio connection to the full app; agent-guided setup and a real `account_status` call tested. | [Cline setup](https://github.com/Contextary/Hammer-MCP-Plugins/blob/main/llms-install.md#cline-specific-configuration) · [Marketplace submission #4792](https://github.com/cline/mcp-marketplace/issues/4792), awaiting maintainers. |
| **Claude Desktop / compatible MCPB hosts** | Packaged Node stdio bridge and setup helpers; connects to the already-installed full Windows app. | [Windows MCPB instructions](https://github.com/Contextary/Hammer-MCP-Plugins/blob/main/docs/mcpb.md) · [Download v0.3.0](https://github.com/Contextary/Hammer-MCP-Plugins/releases/tag/v0.3.0). |
| **Hammer Mapping Guide by Contextary** | Two instruction-only skills: review supplied mapping material and explain supplied compile logs. No live editor access. | [Install from the Claude Directory](https://claude.ai/plugins/id/c7ca1de1-552d-4e5e-b02f-18d6126be870%40anthropic-plugin-directory) · [Repository marketplace](https://github.com/Contextary/Hammer-MCP-Plugins#instruction-only-mapping-companion). **v0.1.4 live**. |
| **Cursor · VS Code / Copilot · Windsurf · OpenCode** | Direct MCP tool access through app-generated local HTTP configuration. Plugin skills are a separate package. | In the full app, open **Clients** and copy the matching configuration. [Setup documentation](https://contextary.dev/?view=docs). |
| **Gemini CLI extension** | Native local stdio bridge, four skills and verified full-app setup. | [Install the Contextary extension](https://github.com/Contextary/Hammer-MCP-Gemini) · [Windows release](https://github.com/Contextary/Hammer-MCP-Gemini/releases/tag/v0.1.0). Gallery discovery requested; listing not yet confirmed. |
| **Antigravity** | App-provided local HTTP configuration for direct MCP tools. | In the full app, open **Clients** and copy the matching configuration. [Setup documentation](https://contextary.dev/?view=docs). |
| **Other local MCP clients** | Standard stdio or authenticated Streamable HTTP; use the installed server and app-generated settings. | [Connection guide](https://github.com/Contextary/Hammer-MCP-Plugins/blob/main/INSTALL.md). |

**Find the packages:** [Plugin marketplace & source](https://github.com/Contextary/Hammer-MCP-Plugins) · [Plugin downloads](https://github.com/Contextary/Hammer-MCP-Plugins/releases) · [Official MCP Registry record](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.Contextary%2Fhammer-mcp-ultimate) · [Windows application](https://github.com/Contextary/Hammer-MCP-Ultimate-Download/releases/latest) · [Tool catalog](https://contextary.dev/?view=tools).

Full editor connections run locally on the editor's Windows PC and require the complete application, user sign-in and an active trial/license for mapping tools. Web/mobile/cloud chats cannot reach the local editor through these packages. The instruction-only guide works with material supplied in chat. Built-in client configuration, tested setup and curated-directory approval are separate statuses; see the [acceptance report](https://github.com/Contextary/Hammer-MCP-Plugins/blob/main/docs/acceptance.md) and [publication status](https://github.com/Contextary/Hammer-MCP-Plugins/blob/main/docs/directory-listing.md).

![Hammer MCP Ultimate dashboard showing the editor connection, MCP server and map controls](assets/dashboard.png)

## AI-assisted Garry's Mod mapping

Hammer MCP Ultimate connects your MCP-compatible AI agent to **Garry's Mod Hammer** or a **GMod build of Hammer++**. Ask it to create geometry, inspect the result, check the map, and run a compile. The desktop app gives you connection status, previews, and control over pending changes.

For example:

> Build a two-storey house with a staircase, light it and compile it.

This is the official **download and release repository** for Hammer MCP Ultimate by [Contextary](https://contextary.dev/). It contains Windows installers, release notes, and product images. Application source code is not distributed here.

## What you can do

| Workflow | Tools for your AI agent |
| --- | --- |
| **Build maps** | Create VMF files, rooms, corridors, stairs, arches, brushes, entities, terrain, prefabs, and skyboxes. |
| **See the result** | Inspect map previews, capture the editor, and control the 3D camera in Hammer++. |
| **Check geometry** | Find leaks, missing assets, clearance problems, unreachable areas, and issues with map rules. |
| **Find game content** | Search materials and models from mounted games and inspect visual asset previews. |
| **Compile and export** | Run Hammer compile sequences, read compile logs and BSP reports, and pack custom content. |
| **Stay in control** | Review pending edits, use approval or read-only modes, and keep backups before map edits. |

Explore the [MCP tool catalog](https://contextary.dev/?view=tools) and the [mapping workflow](https://contextary.dev/?view=workflow).

## Download for Windows

Open the [latest release](https://github.com/Contextary/Hammer-MCP-Ultimate-Download/releases/latest) and choose an installer under **Assets**:

| Your Windows installation | Installer filename |
| --- | --- |
| **64-bit Windows 10 or 11** — recommended | `hammer-mcp-ultimate-v<VERSION>-win-x64-setup.exe` |
| **32-bit Windows** | `hammer-mcp-ultimate-v<VERSION>-win-x86-setup.exe` |

The installer includes the **desktop app**, **command-line MCP server**, native components, and license notices. The application is self-contained; a separate .NET installation is not required. The installer supplies WebView2 when needed.

For previous versions and prereleases, see [all releases](https://github.com/Contextary/Hammer-MCP-Ultimate-Download/releases). The [website download page](https://contextary.dev/?view=download) also lists requirements and available versions.

## Get started

1. Install Hammer MCP Ultimate and open it from the Start menu.
2. On **Account**, sign in and start an available trial or activate a license. Signing in alone does not unlock the mapping workspace.
3. Open Garry's Mod Hammer or a supported GMod build of Hammer++, then open and save a map.
4. In the app, choose your Hammer process, **Attach**, and **Start** the MCP server.
5. Use **Copy client config** to connect your MCP client. The default local endpoint is `http://127.0.0.1:47800/mcp`; use the app-generated configuration so its authentication settings are included.
6. Ask your agent to build, inspect, validate, or compile your map.

See the [full setup guide](https://contextary.dev/?view=docs) for client configuration, connection modes, and troubleshooting. Camera control requires Hammer++; some live editing features depend on the editor build and optional adapter.

## Silent installation

For scripted setup, silently install the **complete application**, including the MCP CLI and native components:

```powershell
# Replace VERSION with the version of the installer you downloaded.
$setup = Start-Process .\hammer-mcp-ultimate-vVERSION-win-x64-setup.exe `
  -ArgumentList '/VERYSILENT /SUPPRESSMSGBOXES /NORESTART /CURRENTUSER' `
  -WindowStyle Hidden -PassThru
$null = $setup.Handle
$setup.WaitForExit()
if ($setup.ExitCode -ne 0) {
  throw "Hammer MCP Ultimate setup failed (exit code $($setup.ExitCode))."
}
```

A new per-user installation does not require administrator rights. Close Hammer/Hammer++ if it has this installation's adapter loaded before upgrading. Silent setup does not sign you in, activate a license, or start the desktop app. These steps remain under your control.

## Requirements and access

- Windows 10 or 11, with the installer matching your Windows architecture.
- Garry's Mod Hammer or a supported GMod build of Hammer++.
- An AI agent or client that supports MCP.
- A Contextary account with an active trial or license for the mapping tools.

Hammer MCP Ultimate is **commercial software**. See [pricing](https://contextary.dev/?view=pricing), [terms](https://contextary.dev/?view=legal&page=terms), and the license supplied with the installer.

## Help and project information

- [Documentation and troubleshooting](https://contextary.dev/?view=docs)
- [Contact Contextary](https://contextary.dev/?view=contact)
- [Release history](https://github.com/Contextary/Hammer-MCP-Ultimate-Download/releases)

Built on [Hammer-MCP by EpicMorg](https://github.com/EpicMorg/Hammer-MCP). Hammer MCP Ultimate is not affiliated with or endorsed by Valve. Hammer, Source, Garry's Mod, and related marks belong to their respective owners.
