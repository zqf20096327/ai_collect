<div align="center">

# ImagineArt CLI: AI image, video and music generation from your terminal

<img src="./assets/demo.gif" width="100%" alt="The ImagineArt CLI turning a prompt into an image: imagine image queues the render, shows progress, saves the PNG and prints its path">

</div>

<p align="center"><b>Generate images in Claude Code:</b> run <code>npx imagineart install claude-code</code>, type <code>/mcp</code> in Claude Code and sign in to ImagineArt, then ask Claude for an image.</p>

```bash
npx imagineart install
npm install -g @imagineartofficial/mcp
```

<p align="center">
  <a href="https://github.com/imagine-art/cli/releases"><img src="https://img.shields.io/github/v/release/imagine-art/cli?style=flat-square" alt="release"></a>
  <a href="https://www.npmjs.com/package/@imagineartofficial/mcp"><img src="https://img.shields.io/npm/v/@imagineartofficial/mcp?style=flat-square" alt="npm version"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/github/license/imagine-art/cli?style=flat-square" alt="License: MIT"></a>
</p>

## Contents

- [What is ImagineArt CLI?](#what-is-imagineart-cli)
- [Install](#install)
- [Quickstart (60 seconds)](#quickstart-60-seconds)
- [Examples](#examples)
- [Models](#models)
- [Connect your AI apps](#connect-your-ai-apps)
- [Commands](#commands)
- [Use it from an agent](#use-it-from-an-agent)
- [Environment variables](#environment-variables)
- [Updating](#updating)
- [Uninstall](#uninstall)
- [Troubleshooting](#troubleshooting)
- [Same prompt, 4 models](#same-prompt-4-models)
- [Use it in your app](#use-it-in-your-app)
- [Related projects](#related-projects)
- [License](#license)

## What is ImagineArt CLI?

ImagineArt CLI is the command-line tool for [ImagineArt](https://www.imagine.art/?ref=github-cli). It does two jobs. It renders images, videos and music straight from your terminal, and it adds the ImagineArt MCP server (`https://mcp.imagine.art`) to the AI apps on your machine so Claude, Cursor, Codex and others can generate for you. Sign in once with your ImagineArt account; there are no keys to copy.

## Install

The CLI is published on npm as [`@imagineartofficial/mcp`](https://www.npmjs.com/package/@imagineartofficial/mcp). It requires Node 20 or newer (`node -v`).

### npm (macOS, Linux, Windows)

```bash
npm install -g @imagineartofficial/mcp
```

This installs three names for the same command: `imagine`, `imagineart` and `imagine-mcp`.

### macOS / Linux: Homebrew

```bash
brew install imagine-art/tap/imagineart
```

Installs the same three commands from the [ImagineArt Homebrew tap](https://github.com/imagine-art/homebrew-tap) and pulls in Node if you don't have it. The formula follows each npm release within a few hours.

### No install: npx

```bash
npx @imagineartofficial/mcp install
```

Adds the MCP server to every AI app it finds, without installing the CLI globally. `npx imagineart install` is a shorter name for the same command.

### macOS / Linux: install script

```bash
curl -fsSL https://raw.githubusercontent.com/imagine-art/cli/main/install.sh | sh
```

Checks your Node version, runs the npm install above and prints the next steps.

## Quickstart (60 seconds)

```bash
npm install -g @imagineartofficial/mcp
imagine login
imagine image "a red bicycle on a beach at dawn"
```

`imagine login` opens your browser to sign in to ImagineArt (no account yet? [sign up free](https://www.imagine.art/?ref=github-cli)). The image downloads to the current folder and its path is printed.

**Cost:** renders use the credits on your ImagineArt account; see [plans and credits](https://www.imagine.art/pricing?ref=github-cli). `imagine status` shows your balance, and `--dry-run` on `ad` and `fashion` shows the call without spending anything.

To use ImagineArt inside your AI apps as well:

```bash
imagine install
```

## Examples

### Images

```bash
imagine image "a red bicycle on a beach at dawn" --ratio 16:9
imagine image "product shot of a ceramic mug, soft light" -n 4 --out mug.png
```

### Video

```bash
imagine video "a slow drone shot over a rocky coastline at sunset" --duration 5
imagine video "make this photo move" --image ./holiday.jpg
```

### Music

```bash
imagine music "warm lo-fi hip hop with a dusty piano loop" --duration 30
```

Each command queues the work, shows live progress, downloads the results and prints their paths on stdout, one per line, so `for f in $(imagine image "..." -n 4)` works. A single result goes to `./imagine-<id>.png` (video: `.mp4`, music: `.mp3`); with `-n 4 --out mug.png` you get `mug-1.png`, `mug-2.png` and so on. `--no-download` prints URLs instead.

### Reference images

Anywhere an image is accepted (`--image`, `--avatar-photos`, `--model-photos`), a local file works as well as a URL. You can drag a file onto the terminal.

```bash
imagine image "turn this into a neon-lit cyberpunk poster" --image ~/Desktop/mug.png
imagine video "make this move" --image ./a.jpg ./b.jpg
```

Files are capped at 6 MB each.

### Ad studio

```bash
imagine ad "energetic spot about the headphones" --format UGC
imagine ad "..." --format UGC --product headphones --avatar Theo --resolution 720p --duration 5
```

Pickers open for anything you leave out, and can create a product or avatar on the spot. `--dry-run` shows the call without spending credits.

### Fashion studio

```bash
imagine fashion "editorial, hard flash, concrete backdrop" --shoot editorial --model Alina
imagine fashion "..." --model Alina --outfit "Beige Shirt" --pose none --dry-run
```

One shoot returns several shots, so `-n` multiplies shoots, not images.

### Workspaces

```bash
imagine org                  # picker
imagine org "ImagineArt"     # by name or id
imagine org --clear          # back to your primary workspace
```

### Everything else the server can do

```bash
imagine tools video
imagine call get_balance
```

## Models

`imagine image` and `imagine video` take `--model <id>` to choose a specific model; leave it out and the server uses its default. [MODELS.md](./MODELS.md) lists every image and video model with the aspect ratios, durations and resolutions each one accepts, plus the music, speech, sound effect and upscaling options.

```bash
imagine image "a paper boat on a puddle, macro" --model flux-3
imagine video "a paper boat drifting down a gutter in the rain" --model veo-3.1 --duration 8
```

## Connect your AI apps

`imagine install` detects the AI apps on your machine and adds the ImagineArt MCP server to each. Name apps to pick them (`imagine install cursor codex`), or pass `--all`.

| App | Mode | Config written |
| --- | --- | --- |
| Claude Code | remote (sign-in in the app) | `claude mcp add`, or `~/.claude.json` |
| Cursor | remote | `~/.cursor/mcp.json` |
| Windsurf / Devin Desktop | remote | `~/.codeium/windsurf/mcp_config.json` |
| OpenAI Codex CLI | bridge | `codex mcp add`, or `~/.codex/config.toml` |
| VS Code | remote | user `mcp.json` |
| Gemini CLI | remote | `gemini mcp add`, or `~/.gemini/settings.json` |
| Hermes Agent | bridge | `~/.hermes/config.yaml` |
| OpenClaw | bridge | `openclaw mcp add`, or `~/.openclaw/openclaw.json` |
| Grok Build | remote | `grok mcp add`, or `~/.grok/config.toml` |
| Claude Desktop | manual (Settings → Connectors), `--bridge` optional | `claude_desktop_config.json` only with `--bridge` |
| Cline | bridge | `cline_mcp_settings.json` |

- **Remote:** the app gets the server URL and handles sign-in itself.
- **Bridge:** the app runs `npx -y @imagineartofficial/mcp@latest serve`, a local process that holds your sign-in and forwards to the server. It fetches the newest npm release each time the app starts, not your installed copy. Force it for any app with `--bridge`.
- **Manual:** the app only accepts remote servers through its own settings, so `install` prints the steps.

By hand, for Claude Code:

```bash
claude mcp add --transport http --scope user ImagineArt https://mcp.imagine.art
```

For Cursor, add `"ImagineArt": { "url": "https://mcp.imagine.art" }` under `mcpServers` in `~/.cursor/mcp.json`.

Where an app has its own `mcp add` command, `install` uses it. Pass `--file` to edit the config file directly. `imagine uninstall` removes the server again.

## Commands

| Command | What it does |
| --- | --- |
| `image "<prompt>"` | Text-to-image: queue, wait, download. `-n`, `--ratio`, `--model`, `--resolution`, `--quality`, `--image`, `--out`, `--json`. Also `generate`. |
| `video "<prompt>"` | Text-to-video, same flow. `-n`, `--duration`, `--ratio`, `--model`, `--resolution`, `--image`, `--out`, `--json`. |
| `music "<prompt>"` | Text-to-music. `-n`, `--duration`, `--variation`. |
| `ad "<direction>"` | Ad studio: product, avatar, format, hook, setting, then render. `--dry-run`. |
| `fashion "<direction>"` | Fashion studio: project, model, wardrobe, scene, pose, then shoot. `--dry-run`. |
| `org [name]` | Choose the workspace to bill. Also `workspace`. |
| `tools [filter]` / `call <tool> [json]` | List the server's tools; call one directly. |
| `install [apps...]` | Add the MCP server to your AI apps. `--all`, `--bridge`, `--file`, `--dry-run`, `--json`. |
| `uninstall [apps...]` | Remove it again. |
| `doctor` | Server reachability, sign-in state, detected and installed apps. |
| `login` / `logout` | Sign in or out. |
| `status` | Sign-in state, workspace, credit balance. `--json`. |
| `agent` | Print the contract for an AI agent or CI job. |
| `serve` | Run the local bridge (apps start this themselves). |

## Use it from an agent

`imagine agent` prints a short contract for an AI agent or CI job: what goes to stdout and stderr, exit codes, and which flags each command needs when no picker can open.

`imagine agent --setup` prints a prompt to paste into Claude Code, Codex, Hermes, OpenClaw or any agent with a shell. It walks through the whole setup and stops wherever a person is needed, such as signing in. Without the CLI installed:

```bash
npx -y @imagineartofficial/mcp agent --setup
```

Tailor it to one app:

```bash
imagine agent --setup claude-code
imagine agent --setup openclaw
imagine agent --setup hermes
```

## Environment variables

| Variable | What it does |
| --- | --- |
| `IMAGINE_MCP_TOKEN` | Use a pre-issued token, never written to disk (CI, headless machines). |
| `IMAGINE_MCP_ORG` | Workspace id to bill; overrides `imagine org`. |
| `IMAGINE_MCP_HOME` | Where sign-in tokens are stored (default `~/.imagine-mcp`). |
| `IMAGINE_MCP_PORT` | Local port for the sign-in callback (default `45817`). |

Tokens live in `~/.imagine-mcp/credentials.json` and refresh automatically. On macOS and Linux the file is owner-only (`0600`); on Windows it keeps your user folder's default permissions.

## Updating

```bash
npm install -g @imagineartofficial/mcp@latest   # npm
brew upgrade imagineart                         # Homebrew
```

What changed in each release: [CHANGELOG.md](./CHANGELOG.md). Pin a version:

```bash
npm install -g @imagineartofficial/mcp@0.10.0
```

## Uninstall

```bash
imagine uninstall --all        # remove the MCP server from your AI apps
npm uninstall -g @imagineartofficial/mcp     # or: brew uninstall imagineart
```

## Troubleshooting

- **Something is not working:** run `imagine doctor` first. It checks the server, your sign-in and every app.
- **Codex CLI** uses bridge mode for now; `install` sets this up automatically.
- **Claude Code** first sign-in needs a terminal: `claude mcp login ImagineArt`, or type `/mcp` inside a session.
- **Claude Desktop** adds remote servers only through Settings → Connectors, so `install` prints those steps. `--bridge` writes a config entry instead.
- **Hermes Agent** needs its MCP extra: `uv tool install 'hermes-agent[mcp]'`. `install` uses bridge mode for Hermes, so sign in with `imagine login`. Only with a remote setup does first sign-in run in a terminal: `hermes mcp login ImagineArt`.
- **File too large:** reference images are capped at 6 MB each; resize and try again.

Bugs and feature requests: [github.com/imagine-art/cli/issues](https://github.com/imagine-art/cli/issues). Include `imagine --version` and the exact command that failed. Security problems go through [SECURITY.md](./SECURITY.md), not a public issue. To help with the docs, see [CONTRIBUTING.md](./CONTRIBUTING.md).

## Same prompt, 4 models

<p align="center"><img src="https://raw.githubusercontent.com/imagine-art/magi-2-api/main/assets/compare.gif" width="800" alt="One paper boat prompt and start frame run on Magi 2, Kling 4, Seedance 2.5 and MiniMax H3"></p>

One start frame and one prompt, 5 seconds on each of four video models, all with sound. Pick one with `--model`: `magi-2`, `kling-4.0`, `seedance-2.5` or `minimax-h3`.

| Model | Repo: example clips, exact prompts, price table, code |
|---|---|
| Magi 2 | [imagine-art/magi-2-api](https://github.com/imagine-art/magi-2-api) |
| Kling 4 | [imagine-art/kling-4-api](https://github.com/imagine-art/kling-4-api) |
| Seedance 2.5 | [imagine-art/seedance-2.5-api](https://github.com/imagine-art/seedance-2.5-api) |
| MiniMax H3 | [imagine-art/minimax-h3-api](https://github.com/imagine-art/minimax-h3-api) |

## Use it in your app

To call ImagineArt from your own app or server, use the [JavaScript SDK](https://github.com/imagine-art/imagine-js) with an API key from the [ImagineArt platform](https://platform.imagine.art/?ref=github-cli):

```bash
npm i @imagineartofficial/sdk
```

```ts
import { Imagine } from "@imagineartofficial/sdk";
const imagine = new Imagine(); // reads IMAGINE_API_KEY
const { images } = await imagine.image.generate({ model: "z-image-turbo", input: { prompt: "a red bicycle on a beach at dawn" } });
```

## Related projects

- [ImagineArt Skills](https://github.com/imagine-art/skills): skills that teach Claude Code, Cursor and Codex to plan and make images, video, ads and sound with ImagineArt.
- [ImagineArt JavaScript SDK](https://github.com/imagine-art/imagine-js): `npm i @imagineartofficial/sdk` calls the ImagineArt API from your own app or server.
- [ImagineArt MCP](https://www.imagine.art/mcp?ref=github-cli): connect ImagineArt to any AI app.

If this is useful, a star helps us a lot ⭐

## License

[MIT](./LICENSE). This repo holds the docs and installer; the CLI's source is not public, and the MIT license covers the published npm package. Open-source packages the CLI depends on, and their licenses, are listed in [THIRD-PARTY-NOTICES.txt](./THIRD-PARTY-NOTICES.txt).
