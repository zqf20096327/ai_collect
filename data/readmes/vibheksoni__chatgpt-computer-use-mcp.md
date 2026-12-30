<div align="center">

# chatgpt-computer-use-mcp

**ChatGPT's Windows computer use, in any AI agent. No ChatGPT app, no login, no API key.**

A local MCP server and a small JavaScript SDK for the computer use engine OpenAI ships in the ChatGPT desktop app.
Claude, Cursor, Codex, VS Code or your own script can see a window, click, type, drag and scroll.

[![Test](https://img.shields.io/github/actions/workflow/status/vibheksoni/chatgpt-computer-use-mcp/test.yml?branch=main&style=flat-square&label=tests)](https://github.com/vibheksoni/chatgpt-computer-use-mcp/actions)
[![Release](https://img.shields.io/github/v/release/vibheksoni/chatgpt-computer-use-mcp?style=flat-square)](https://github.com/vibheksoni/chatgpt-computer-use-mcp/releases)
[![Node](https://img.shields.io/badge/Node-20%2B-blue?style=flat-square)](https://nodejs.org)
[![Platform](https://img.shields.io/badge/Platform-Windows%20x64-blue?style=flat-square)](#limits)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
[![computer-use MCP server on Glama](https://glama.ai/mcp/servers/vibheksoni/chatgpt-computer-use-mcp/badges/score.svg)](https://glama.ai/mcp/servers/vibheksoni/chatgpt-computer-use-mcp)

[Install](#install) | [Tools](#mcp-tools) | [SDK](#javascript-sdk) | [Settings](#settings) | [How it works](#how-it-works) | [Limits](#limits)

<img src="media/demo.gif" alt="Claude drawing a rocket in Microsoft Paint with ChatGPT's computer use, with every SDK call listed beside it" width="100%"/>

137 real calls, shown at 4x speed

</div>

## Install

You need Windows and [Node.js 20+](https://nodejs.org). There is nothing else to download by hand.

**Claude Code**

```
claude mcp add computer-use -- npx -y github:vibheksoni/chatgpt-computer-use-mcp
```

**Codex CLI**

```
codex mcp add computer-use -- npx -y github:vibheksoni/chatgpt-computer-use-mcp
```

**Cursor, Claude Desktop, Windsurf and other MCP clients**

```json
{
  "mcpServers": {
    "computer-use": {
      "command": "npx",
      "args": ["-y", "github:vibheksoni/chatgpt-computer-use-mcp"]
    }
  }
}
```

VS Code uses the same entry under `"servers"` in `.vscode/mcp.json`.

Check that your PC is ready:

```
npx -y github:vibheksoni/chatgpt-computer-use-mcp --check
```

Then ask your agent for something like "open Paint and draw a rocket".

## MCP tools

| Tool | What it does |
|------|--------------|
| `list_windows` | Open windows |
| `list_apps` | Installed apps |
| `launch_app` | Opens an app |
| `capture` | Screenshot of a window, plus its buttons, fields and text as a numbered list |
| `click` | Clicks a numbered element or a point. Left, right, middle, double |
| `type_text` | Types into the focused field |
| `press_key` | Keys and shortcuts, such as `Ctrl+s` |
| `set_value` | Sets a field, slider or dropdown directly |
| `scroll` | Scrolls at a point |
| `drag` | Drags from one point to another |
| `element_action` | Extra actions an element offers, such as Expand |
| `activate_window` | Brings a window to the front |
| `record_audio` | Records what the PC is playing |

Most actions take `look: true` to return a fresh screenshot in the same call. Menus and dropdowns that open in their own
window come back as a second screenshot.

You can also browse the tools and their settings on [Glama](https://glama.ai/mcp/servers/vibheksoni/chatgpt-computer-use-mcp).

## JavaScript SDK

```
npm install github:vibheksoni/chatgpt-computer-use-mcp
```

```js
import { ComputerUse } from "chatgpt-computer-use-mcp";

const pc = new ComputerUse();

const view = await pc.capture("Paint");       // part of a title or app name, or a window id
console.log(view.text);                       // numbered buttons, fields and text
// view.screenshots[0].data is the picture, as base64

await pc.click("Paint", { element: 31 });     // a number from view.text
await pc.click("Paint", { x: 580, y: 512 });  // or a point in the screenshot
await pc.drag("Paint", { from: [540, 230], to: [592, 332] });
await pc.pressKey("Paint", "Ctrl+z");

pc.close();
```

Capture a window before you use it. The full list is `listWindows`, `listApps`, `launchApp`, `capture`, `click`,
`typeText`, `pressKey`, `setValue`, `scroll`, `drag`, `elementAction`, `activateWindow`, `recordAudio` and `close`. See
[`src/sdk.mjs`](src/sdk.mjs).

## Settings

Set these as environment variables in your MCP client.

| Variable | Use |
|----------|-----|
| `CUA_APPS` | Comma list of apps the agent may see and use, such as `mspaint,notepad`. Everything else is blocked. Add `computer-audio` to allow sound |
| `CUA_LABEL` | Your own words in the blue "Codex is using your computer" note, up to 28 bytes. The "Esc to cancel" part stays |
| `CUA_ENGINE` | Path to your own `codex-computer-use.exe` |

> Without `CUA_APPS` the agent can use every app the engine can reach, and the engine's per-app questions are answered
> yes for you. Set it if you leave an agent alone.

## How it works

1. On the first run it reads one 1.6 MB file, `codex-computer-use.exe`, out of OpenAI's public ChatGPT download. It
   fetches only that part of the 855 MB package.
2. It checks that the file carries OpenAI's signature, tries it, and keeps it in
   `%LOCALAPPDATA%\chatgpt-computer-use-mcp`.
3. Once a day it looks for a newer version. If a new one doesn't work, it stays on the last good one.
4. The engine expects the Codex app beside it. A short script in [`src/host`](src/host) answers its startup questions
   with no account.

Your screen goes from the engine to your agent on your own PC. What your agent then sends to its model is up to the agent.
This repo contains none of OpenAI's files, and has no npm dependencies.

## Limits

- Windows x64. The ARM version is untested.
- OpenAI's engine hides terminals and password managers, and can't use windows that run as SYSTEM.
- It pauses when you use the mouse or keyboard in the same window. The agent captures again and carries on.
- Press Esc to stop it.
- The blue note and glow don't appear in normal screen recordings. The demo was recorded with that turned off.

## Tests

```
git clone https://github.com/vibheksoni/chatgpt-computer-use-mcp
cd chatgpt-computer-use-mcp
npm test
```

The tests open a small window and use it for real: typing, keys, menus, a dropdown, scrolling, and dragging a card to
another column. They also run on clean Windows machines on every push.

## License

[MIT](LICENSE). Unofficial, not made or endorsed by OpenAI. The engine is OpenAI's and stays under their terms.
