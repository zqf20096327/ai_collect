<p align="center">
  <a href="./README.md">English</a> · <a href="./README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="./docs/user/install.md">
    <img src="./assets/prod/f4-black-web-icon-192x192.png" width="80" height="80" alt="F4Code" />
  </a>
</p>

<h1 align="center">F4Code</h1>

<p align="center">A GUI for coding agents that takes local models seriously.</p>

<p align="center">
  <a href="./docs/user/install.md"><strong>Install</strong></a> ·
  <a href="./docs/README.md">Docs</a> ·
  <a href="./docs/operations/00_development.md#first-checkout">Build from source</a> ·
  <a href="./docs/user/faq.md">FAQ</a>
</p>

F4Code means "Freedom 4 (for) Code": freedom to choose your tools, models, and where your code
runs.

<p align="center">
  <img src="f4code.png" width="100%" alt="The F4Code wordmark on a dark background" />
</p>

F4Code runs coding agents behind one fast interface. A Node WebSocket server wraps the agents you
already have installed — Codex, Claude Code, Cursor, Grok, OpenCode, Antigravity, Kiro, Pi, Muse
Code, fx — and serves web, desktop and mobile clients from the same threads.

Think of it as a bring-your-own-subscription alternative to apps like Claude Desktop, Codex App,
Cursor Glass and Conductor, with one difference that shapes the rest of the product: the model you
point it at can be one running on your own laptop.

## Switch agents and choose your editor

![Switch between Cursor Agent, Codex and Claude Code, and open the project in Cursor, VS Code or Zed.](./pics/features/agents-and-editors-en.webp)

In **Settings → Providers**, choose which coding agents to enable for a project. Switch between
them in the composer's model picker. On web and desktop, press **⌘/Ctrl + Shift + ↑/↓** while the
picker is open to move straight to another provider. In a thread that supports handoff, the new
agent receives context from the conversation. [How handoffs work](./docs/user/portable-handoffs.md)

To edit the files yourself, use **Open in…** to open the current workspace in an installed editor
such as Cursor, VS Code or Zed.

## What you get

- **Your subscriptions.** F4Code does not resell tokens. It drives the agents you are already signed
  in to.
- **Local models first.** Find a server on your machine, link an agent to it, and its model becomes
  the default. See [below](#local-models-come-first).
- **Desktop, web, and phone.** One server, and every client shows the same threads. There are iOS
  and Android apps.
- **Remote ready.** Run agents on any machine and connect over your local network, Tailscale, SSH,
  or a tunnel. End-to-end encryption is available.
- **Git built in.** Each thread can work in its own worktree. Review the diff, then commit, push, and
  open a pull request.
- **No product telemetry.** No analytics, crash reporting, tracing or install ID. Model catalog and
  price requests, update checks, and traffic to providers or environments you connect still use the
  network.

## What it looks like

<p align="center">
  <img src="./pics/use-local-model.png" alt="Use a local model dialog listing discovered servers, with a recommended agent choice" />
</p>

<p align="center"><em>Pick a server the app found on this machine, and the agent that should drive it.</em></p>

<p align="center">
  <img src="./pics/inference-servers.png" alt="Settings → Inference listing two local servers, one of them marked Unreachable" />
</p>

<p align="center"><em>Settings → Inference. Each server reports what it can actually do.</em></p>

<p align="center">
  <img src="./pics/local-model-image.png" alt="A thread answering a question about an attached image, using a local model" />
</p>

<p align="center"><em>A local model reading an attached image, with its name and server shown in the composer.</em></p>

## Local models come first

![Run a model on your own machine and connect your coding agent to a local server such as Ollama or LM Studio.](./pics/features/local-models-en.webp)

- **One step to a local model.** From first run, Settings, the model picker, or the command palette,
  F4Code finds the servers on your machine (Ollama, LM Studio, llama.cpp, vLLM, SGLang, TensorFold),
  links an agent to the one you pick, and makes its model the default for new threads.
- **Repair instead of "Unreachable".** When a server stops answering, **Find server** looks for where
  it moved and moves it there, keeping its name, key and linked agents.
- **Never quietly cloud.** **Local models only** holds even before any local model is set up, and a
  Codex instance linked to a server waits for it instead of falling back to a cloud login.
- **Background writing stays local.** Thread titles, commit messages, PR text, branch names and voice
  cleanup use a local model; **Settings → Threads → Text generation fallback** defaults to **Local
  models only**, so your diffs never leave the machine on their own.
- **The picker says where a model runs**, and local models show **Local** instead of a cloud price.

<p align="center">
  <img src="./pics/provider-inference-link.png" alt="Providers → Pi linked to a specific inference server, with a dropdown choosing which one" />
</p>

<p align="center"><em>Link a provider to a server once. Every thread from that agent follows it.</em></p>

Full detail is in [Local models](./docs/user/local-models.md).

## Three surfaces, one server

![Continue the same conversation on your desktop, in a browser or on your phone by connecting to the same F4Code server.](./pics/features/cross-device-en.webp)

- **Web** — served locally by the `f4` command, or pointed at any environment you run.
- **Desktop** — an Electron app that bundles the server runner and can host remote connections.
- **Mobile** — a React Native app for iOS and Android that drives any F4Code server.

## From diff to pull request

![Review a task's changes in its own Git worktree, commit, push and open a pull request.](./pics/features/git-workflow-en.webp)

Open the **Diff** pane to see what the agent changed in a turn. To commit, push or open a pull
request, expand the repository in the thread details panel. [Source control](./docs/user/source-control.md)

## Remote work, encrypted if you want

Connect over your local network, Tailscale, SSH, or a tunnel. In **Settings → Sharing & access**,
both **Private transports only** (refuse tunnels, proxies and plain LAN) and **End-to-end
encryption** are available and off by default. Limits are in
[Encrypted remote control](./docs/user/encrypted-remote-control.md).

<p align="center">
  <img src="./pics/e2ee-sharing-access.png" alt="The End-to-end encryption toggle, showing a session fingerprint to verify" />
</p>

## No product telemetry

This fork's telemetry, analytics, tracing and identity collection were deleted from the code rather
than switched off: no analytics, no crash reporting, no install IDs. The only network traffic is
traffic you create — your prompts and files to the model providers you configure, tunnel traffic
when you link environments, model-catalog and price fetches, and update checks. The complete list is
in [docs/user/network-calls.md](./docs/user/network-calls.md).

## Install

The latest macOS Apple silicon desktop build is available on the [GitHub Releases page](https://github.com/FantasyAILab/f4code/releases/latest).
Choose the `.dmg` asset marked `arm64` for an Apple silicon Mac. F4Code is not published to a
package registry or an app store yet, so other platforms should run it from source:

Requirements: Node 26 and pnpm 12 (`pnpm install -g pnpm@12`; the repo pins `pnpm@12.14.0`).

```sh
pnpm install
pnpm dev          # server + web; prints a pairing URL to open
```

Other entry points:

```sh
pnpm dev:web      # web client only
pnpm dev:desktop  # Electron shell
pnpm typecheck    # whole monorepo
```

You need at least one agent installed and signed in. [Install F4Code](./docs/user/install.md) covers
per-provider setup, and [Provider setup](./docs/user/providers-acp.md) covers ACP agents.

### Build a desktop app

Linux AppImage (needs a recent Rust, `libsecret-1-dev` and ImageMagick):

```sh
vp i
vp run dist:desktop:linux   # artifacts land in release/
```

The macOS arm64 release is currently distributed manually from GitHub Releases. The update check is
not wired to a real server, so download a newer release when you want to update.

## Documentation

- [Install and first run](./docs/user/install.md)
- [Local models](./docs/user/local-models.md)
- [Remote access from a phone or another machine](./docs/user/remote-access.md)
- [Permission modes](./docs/user/permission-modes.md)
- [Source control](./docs/user/source-control.md)
- [Connect outside agents over MCP](./docs/user/outside-agents.md)
- [FAQ](./docs/user/faq.md)

[All docs](./docs/README.md) have the full list.

## Layout

| Path                      | What lives there                                                                         |
| ------------------------- | ---------------------------------------------------------------------------------------- |
| `apps/server`             | WebSocket server, provider adapters, orchestration, checkpointing                        |
| `apps/web`                | React/Vite client                                                                        |
| `apps/desktop`            | Electron shell around the web client                                                     |
| `apps/mobile`             | React Native client                                                                      |
| `apps/marketing`          | Marketing site                                                                           |
| `packages/contracts`      | Wire contracts shared by every client and the server                                     |
| `packages/client-runtime` | Connection and domain state shared by web and mobile                                     |
| `packages/provider-*`     | One adapter per agent                                                                    |
| `docs/`                   | [User docs](./docs/user), [internals](./docs/internals), [operations](./docs/operations) |

`AGENTS.md` records the conventions this codebase is maintained with; `MIA_CHANGELOG.md` records what
changed in this fork, newest first.

## Credits and license

F4Code is an unofficial fork of [T3 Code](https://github.com/pingdotgg/t3code), built by T3 Tools
Inc. and its contributors. This fork keeps their copyright notice and is not affiliated with or
endorsed by T3 Tools; it follows their branding policy, so the name, wordmark and icons here are
F4Code's own. [TRADEMARK.md](./TRADEMARK.md) holds the upstream policy on the T3 marks.

Released under the [MIT License](./LICENSE), the same as upstream. That license covers source code
only, not either project's trademarks or branding. Third-party notices are in
[third-party-licenses](./third-party-licenses).
