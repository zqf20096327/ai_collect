<h1 align="center">Zenshi</h1>

<p align="center">A desktop coding agent for Windows, macOS and Linux.<br/>Open a project, choose a model, and review the changes before you keep them.</p>

<p align="center">
  <a href="https://github.com/Zenshi-dev/zenshi/releases/latest">Download</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="https://github.com/Zenshi-dev/zenshi-plugins">Plugins</a> ·
  <a href="./README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="./docs/assets/shot-hero-workbench.png"><img src="./docs/assets/shot-hero-workbench.png" alt="Zenshi with a project open, the conversation sidebar, and the model picker below an empty draft" width="960"/></a>
</p>

<p align="center">
  <a href="https://github.com/Zenshi-dev/zenshi/releases/latest"><img src="https://img.shields.io/github/v/release/Zenshi-dev/zenshi?style=flat-square&color=2563C9" alt="Latest release"/></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-Apache_2.0-2563C9?style=flat-square" alt="Apache License 2.0"/></a>
</p>

## Quick start

[Download the latest release](https://github.com/Zenshi-dev/zenshi/releases/latest). Choose the Windows x64 installer or portable build, the Apple Silicon disk image, or the Linux x64 AppImage or Debian package.

1. Open **Settings → Models** and add a provider or connect to a local model server such as Ollama.
2. Open a project folder. Pick a model and decide which actions should ask for approval.
3. Start with a question you can check against the code. For example, *Where does this app save a draft? Show me the call sites and the test that covers reopening it.*

When the agent edits files, you can inspect the diff and revert to an earlier turn. The preview lets you choose whether to restore files along with the conversation.

## Working across projects

Suppose you have the API and the client open in separate conversations. From the client conversation, right-click the API conversation and choose **Send message**. Ask which field holds the next page token. The API conversation can check its own project and reply in the same thread. You can also type `@` and use the send button beside a conversation without replacing your draft.

- **Read-only messages** let the recipient inspect its project and reply. The sender receives the reply and delivery status. The other conversation’s transcript stays where it is.
- **Tasks** require the recipient’s approval. Changes and commands require separate approval in that conversation. A delivery receipt only confirms delivery.
- Right-click the current conversation and open **Session collaboration** to review the inbox, pause delivery, or change who can contact it. Incoming messages ask first by default. Cross-project messages always ask.

For a short parallel job inside one conversation, use **subagents**. For a team with a shared board and separate Git worktrees, use **Swarm**. The subagent panel follows the conversation you select unless you turn on the shared view in Appearance.

## Choosing a model

Pin a single endpoint to a conversation, or choose a routing group if you want a fallback when a provider times out or rate-limits a request. Refreshing provider settings preserves an explicit selection. The model details show which endpoint answered.

Zenshi supports OpenAI Chat and Responses, Anthropic Messages, Gemini, and compatible endpoints. You can keep several keys per provider. If an endpoint rejects persistent reasoning, automatic mode can continue with standard reasoning on the same endpoint before any output has been committed. The preference stays on for future requests.

## Computer Use

Enable **Computer Use** in Settings and review the applications you allow. The desktop indicator shows when Zenshi is observing, waiting for permission, or operating an app. The screen edge moves during input. Reduced motion keeps the border still.

**Stop now** interrupts managed input and prevents further managed actions in that turn. Esc is shown when the shortcut is available. External scripts can keep running independently.

Text entry uses the focused control or the platform’s Unicode input APIs. It leaves the clipboard alone. Support depends on the target app and accessibility permissions. On Linux, text entry requires X11, `wmctrl`, `xdotool`, and Python 3 with the GI bindings for AT-SPI.

## Screenshots

| Choose a model and reasoning effort | Follow a Swarm run |
| --- | --- |
| [![Model picker in the Sakura theme](./docs/assets/shot-model-picker-sakura.png)](./docs/assets/shot-model-picker-sakura.png) | [![Swarm board showing the coordinator and workers](./docs/assets/shot-swarm-board.png)](./docs/assets/shot-swarm-board.png) |
| Inspect routing and failover | Browse plugins |
| [![Routing graph and the order of backup endpoints](./docs/assets/shot-route-graph.png)](./docs/assets/shot-route-graph.png) | [![Plugin marketplace and filters](./docs/assets/shot-plugins-market.png)](./docs/assets/shot-plugins-market.png) |

## Extensions

Browse **Plugins** in the app or [submit a plugin to the registry](https://github.com/Zenshi-dev/zenshi-plugins). You can pin an action next to the composer and right-click it to open its settings or hide its duplicate in the `+` menu. Review the source and permissions before installing third-party code.

For project-specific tools, put a TypeScript extension in `.zenshi/extensions/` and run `/reload`. The [plugin guide](./docs/PLUGIN-DEVELOPMENT.md) covers draft actions, settings, session metadata, and request hooks. Zenshi also supports skills and MCP servers.

## Build from source

Use Node.js 22.12 or newer and pnpm 9 or newer. Rebuilding the native helper requires Rust 1.85 or newer.

```sh
pnpm install --frozen-lockfile
pnpm build
pnpm --filter @zenshi/desktop dev
```

On Windows PowerShell, use `pnpm.cmd`. Run `pnpm build:native` to rebuild the native helper, `pnpm check:all` to run the workspace checks, and `pnpm --filter @zenshi/desktop build:electron` for a production desktop build.

The CLI uses the same engine. Run `node packages/cli/dist/bin.js` for an interactive session, or pass `-p` for one request. The CLI also supports `--mode json`, `--mode rpc`, and `--mode acp`. TypeScript applications can import `createAgentSession` from `@zenshi/cli`.

## Documentation

[Architecture](./docs/ARCHITECTURE.md) · [Routing and failover](./docs/SMART-ROUTING.md) · [Skills and hooks](./docs/SKILLS-GUIDE.md) · [Release checks](./docs/RELEASE-AND-QA-WORKFLOW.md) · [Contributing](./CONTRIBUTING.md) · [Third-party notices](./THIRD-PARTY-NOTICES.md)

[Apache License 2.0](./LICENSE). Copyright 2026 `koko <kokozenshii0308@gmail.com>`.
