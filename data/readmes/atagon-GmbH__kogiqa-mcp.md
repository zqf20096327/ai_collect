## kogiQA MCP Web Browser

[![npm version](https://img.shields.io/npm/v/kogiqa-mcp.svg)](https://www.npmjs.com/package/kogiqa-mcp)
[![Total Downloads](https://img.shields.io/npm/dt/kogiqa-mcp.svg)](https://www.npmjs.com/package/kogiqa-mcp)
[![License](https://img.shields.io/npm/l/kogiqa-mcp.svg)](https://www.npmjs.com/package/kogiqa-mcp)

An [MCP](https://modelcontextprotocol.io/) server that gives your coding agent a browser through kogiQA.
Agents can work with web pages in plain language, without screenshots or a vision model.

Published on [npm](https://www.npmjs.com/package/kogiqa-mcp). Source and issues:
[atagon-GmbH/kogiqa-mcp](https://github.com/atagon-GmbH/kogiqa-mcp).

### What you can use it for

- Debug style issues on your page.
- Fix console errors automatically.
- Map and document how your web app works.
- Write end-to-end tests automatically.
- Run exploratory testing on your application.

See [Usage examples](#usage-examples) for prompt ideas.

### How element selection works

The kogiQA MCP server includes the kogiQA browser control algorithm. Agents describe an element in a word or
a short sentence, such as `"Search"` or `"the search button"`, and kogiQA finds it on the page by meaning.
There are no selectors to maintain, and `"Find"` works just as well.

### Installation

Quick install:

```bash
npx kogiqa-mcp@latest
```

#### Claude Code

```bash
claude mcp add kogiqa-browser npx kogiqa-mcp@latest
```

#### VS Code

Click one of the buttons below to install directly in VS Code:

[<img src="https://img.shields.io/badge/VS_Code-VS_Code?style=flat-square&label=Install%20Server&color=0098FF" alt="Install in VS Code" />](https://insiders.vscode.dev/redirect?url=vscode-insiders%3Amcp%2Finstall%3F%7B%22name%22%3A%22kogiqa-browser%22%2C%22command%22%3A%22npx%22%2C%22args%22%3A%5B%22kogiqa-mcp%40latest%22%5D%7D) [<img alt="Install in VS Code Insiders" src="https://img.shields.io/badge/VS_Code_Insiders-VS_Code_Insiders?style=flat-square&label=Install%20Server&color=24bfa5" />](https://insiders.vscode.dev/redirect?url=vscode-insiders%3Amcp%2Finstall%3F%7B%22name%22%3A%22kogiqa-browser%22%2C%22command%22%3A%22npx%22%2C%22args%22%3A%5B%22kogiqa-mcp%40latest%22%5D%7D)

Or install through the VS Code CLI:

```bash
code --add-mcp '{"name":"kogiqa-browser","command":"npx","args":["kogiqa-mcp@latest"]}'
```

#### Cursor

[<img src="https://cursor.com/deeplink/mcp-install-dark.svg" alt="Install in Cursor" />](https://cursor.com/en/install-mcp?name=kogiqa-browser&config=eyJjb21tYW5kIjoibnB4IGtvZ2lxYS1tY3BAbGF0ZXN0In0=)

Or go to `Cursor Settings` → `MCP` → `Add new MCP Server` and enter `npx kogiqa-mcp@latest`.

### Standard configuration

For any other MCP client, add this to your MCP configuration:

```json
{
  "mcpServers": {
    "kogiqa-browser": {
      "command": "npx",
      "args": [
        "kogiqa-mcp@latest"
      ]
    }
  }
}
```

### Usage examples

Once the server is configured, talk to your agent in plain language. kogiQA does not need selectors, so you
describe what you want done, not how to find the elements.

#### Smoke-test a user flow

```text
Open http://localhost:3000, log in with the demo credentials, add the first product to the cart, and verify that the cart badge shows "1".
```

#### Debug a style issue

```text
Go to https://myapp.example.com/pricing and check why the "Pro" plan card overflows its container on a 1280px-wide viewport. Suggest a CSS fix.
```

#### Fix console errors

```text
Navigate to http://localhost:5173, open every page linked from the main menu, collect all console errors, and fix them in the source code.
```

#### Map and document your app

```text
Explore https://staging.example.com, follow all internal links up to two levels deep, and produce a Markdown document describing each page and its main features.
```

#### Generate end-to-end tests

```text
Walk through the sign-up flow at http://localhost:3000/signup and write Cypress end-to-end tests covering the happy path and validation errors.
```

#### Profile a slow interaction

```text
Start tracing, reload the page so first-load metrics like FCP and LCP are captured, then stop tracing and save the returned traceEvents JSON so I can open it in the Chrome DevTools Performance panel.
```

#### Exploratory testing

```text
Do 10 minutes of exploratory testing on http://localhost:8080: try edge-case inputs in every form you find and report anything that looks broken or inconsistent.
```

### Requirements

- Node.js 20 or newer
- VS Code, Cursor, Windsurf, Claude Desktop, Goose, Junie, or another MCP client
