# <img src="web/public/icon.svg" height="28" alt=""> blooddesign

[![Checks](https://github.com/anything-that-has-blood/blooddesign/actions/workflows/check.yml/badge.svg?branch=main)](https://github.com/anything-that-has-blood/blooddesign/actions/workflows/check.yml)
[![Blood 0.0.26](https://img.shields.io/badge/Blood-0.0.26-b81937)](https://github.com/anomalyco/blood)
[![MIT licence](https://img.shields.io/badge/licence-MIT-blue)](LICENSE)

A design tool where you and any AI model work on the same canvas. Ask for a page, then move a layer, change a colour or edit the layout by hand. What an agent draws has the same layers that you draw.

**[Documentation](https://anything-that-has-blood.github.io/blooddesign/docs/)** · [Changelog](changelogs/README.md) · [Roadmap](ROADMAP.md)

### Use it now: [designyard.app](https://designyard.app)

**Designyard** is the official hosted blooddesign. There is nothing to install.

- **[Draw something](https://designyard.app/try)**: the real editor, without an account. What you draw stays in your browser.
- **[Connect your agent](https://designyard.app/try?connect)**: Claude Code, Codex or Cursor draws in the demo while you watch, also without an account.
- **[Log in](https://designyard.app)**: with an invitation, your team, your agents and your designs are in one place, without limits for now.

Or [run it yourself](#run-it): one program on your own computer, or one container on a server.

[![The editor with the start page of a travel website, its headline selected](docs/editor.jpg)](https://designyard.app/try)

## Run it

One program for macOS and Linux, and for Windows in WSL. There is no account, and your designs stay on your computer:

```sh
curl -fsSL https://github.com/anything-that-has-blood/blooddesign/releases/latest/download/install.sh | sh
blooddesign local
```

Open http://localhost:8080. Then connect your coding agent, which needs no key:

```sh
claude mcp add --transport http blooddesign http://localhost:8080/mcp
```

Run the first line again to update. For several people who log in, there are a container and `blooddesign serve`: see [Run it for a team](https://anything-that-has-blood.github.io/blooddesign/docs/team).

## What it does

**Design**

- **[A full editor](https://anything-that-has-blood.github.io/blooddesign/docs/canvas)**: layers, [auto layout and grids](https://anything-that-has-blood.github.io/blooddesign/docs/layout), a pen, shapes to combine, several fills and shadows, blur and blend modes.
- **[Phone, tablet and desktop](https://anything-that-has-blood.github.io/blooddesign/docs/sizes)**: versions of one frame that keep only their differences.
- **[Components](https://anything-that-has-blood.github.io/blooddesign/docs/components) and [design systems](https://anything-that-has-blood.github.io/blooddesign/docs/values)**: variants, shared values for colours and sizes, and your own [typefaces](https://anything-that-has-blood.github.io/blooddesign/docs/text).
- **[Play](https://anything-that-has-blood.github.io/blooddesign/docs/play)**: click through linked screens, with transitions between them.
- **[Checks](https://anything-that-has-blood.github.io/blooddesign/docs/checks)**: find text with too little contrast, text that does not fit and uneven spacing.

**With agents and people**

- **[Any model](https://anything-that-has-blood.github.io/blooddesign/docs/agent)**: Anthropic, OpenAI, Gemini, Mistral, OpenRouter, or a model on your own computer.
- **[Your coding agent](https://anything-that-has-blood.github.io/blooddesign/docs/connect-agent)**: Claude Code, Codex and Cursor read, draw and check designs over MCP.
- **[Together](https://anything-that-has-blood.github.io/blooddesign/docs/share)**: live cursors, comments, shared links and votes, and [versions](https://anything-that-has-blood.github.io/blooddesign/docs/versions) to compare and bring back.

**In and out**

- **From [Figma](https://anything-that-has-blood.github.io/blooddesign/docs/figma), [web pages](https://anything-that-has-blood.github.io/blooddesign/docs/web-pages) and [your code](https://anything-that-has-blood.github.io/blooddesign/docs/from-code)**: with components, values and pictures.
- **To [code](https://anything-that-has-blood.github.io/blooddesign/docs/export-code)**: responsive HTML, React with [your own components](https://anything-that-has-blood.github.io/blooddesign/docs/code), or a scene for Godot 4.
- **To [pictures and PowerPoint](https://anything-that-has-blood.github.io/blooddesign/docs/pictures)**: PNG, JPG, WebP, PDF, SVG, and slides that people can edit.
- **[In Git](https://anything-that-has-blood.github.io/blooddesign/docs/git)**: a design is a folder of text files beside your code, with branches, merges and [reviews in pull requests](https://anything-that-has-blood.github.io/blooddesign/docs/review).

## Documentation

| To do this | Read this |
|---|---|
| Begin | [Install](https://anything-that-has-blood.github.io/blooddesign/docs/install), [your first design](https://anything-that-has-blood.github.io/blooddesign/docs/first-design), [connect your agent](https://anything-that-has-blood.github.io/blooddesign/docs/connect-agent) |
| Look something up | [Commands](https://anything-that-has-blood.github.io/blooddesign/docs/commands), [keyboard shortcuts](https://anything-that-has-blood.github.io/blooddesign/docs/shortcuts), [tools for agents](https://anything-that-has-blood.github.io/blooddesign/docs/tools) |
| Run a server | [All settings](https://anything-that-has-blood.github.io/blooddesign/docs/hosting): TLS, mail, logins, backups, and your own name and logo |

The pages are made from the Markdown files in [`docs/`](docs). Corrections are welcome.

## Work on it

It is written in [Blood](https://blood-lang.org) on [Bloodline](https://github.com/anything-that-has-blood/bloodline), with a page in TypeScript and Solid.

```sh
sh tools/dev.sh      # run everything on http://localhost:5180
sh tools/check.sh    # check and test it
sh tools/build.sh    # build it into release/
```

| Folder | What |
|---|---|
| `engine/` | The design itself: nodes, changes, undo, import and export. Runs in the server and, as WebAssembly, in the page |
| `server/` | Accounts, workspaces, live changes, plans, the MCP server and the library of skills |
| `worker/` | Talks to models and takes pictures of designs |
| `painter/` | Draws the canvas with WebGL |
| `reader/`, `differ/` | Read Figma files and compare versions, as WebAssembly in the page |
| `code/` | Reads the components of a React project |
| `web/` | The app |
| `site/` | The landing page and the documentation, as plain files for GitHub Pages and for each server |
| `cli/` | The program `blooddesign` |
| `deploy/`, `tools/` | The image, and scripts that build, check, try and release |

[CLAUDE.md](CLAUDE.md) explains how the parts fit together, for people and agents.

## Status

Blood and Bloodline are early versions, and nobody audited their cryptography. Keep this in mind before you put secrets of other people on your server.
[SECURITY.md](SECURITY.md) lists what could go wrong, what stands against it, and what is still open.

## Licence

[MIT](LICENSE). The works of others keep [their own licences](THIRD_PARTY.md).
