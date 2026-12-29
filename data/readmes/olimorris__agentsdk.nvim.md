<p align="center">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="doc/images/banner-dark.png" />
<img src="doc/images/banner-light.png" alt="AgentSDK.nvim. The SDK for connecting Neovim plugins to LLMs and agents, over HTTP and ACP" />
</picture>
</p>

Every Neovim plugin that talks to an LLM writes its own HTTP client, stream parser, history, and credential handling. Its users then set up their API keys again, once per plugin. AgentSDK.nvim does that work once, so you can build a plugin that talks to LLMs and agents in under 100 lines of Lua.

<!--
TODO: the chat plugin from the walkthrough, partway through a reply with its reasoning showing, saved as doc/images/chat-plugin.png

![A chat buffer in Neovim, with a reply streaming in below the user's question](doc/images/chat-plugin.png)
-->

## :sparkles: Features

- :electric_plug: Connects to [LLMs and agents](https://agentsdk.olimorris.dev/configure/supported) through one API
- :key: Shares one set of adapters and API keys across plugins
- :ocean: Streams replies into your handlers
- :speech_balloon: Keeps the conversation history
- :wrench: Passes tool calls and permission requests to your plugin
- :test_tube: Tests your plugin with no network or API keys

## :package: Installation

AgentSDK is a library for building your own plugin, with no UI or agent loop. To use AI in Neovim today, install [CodeCompanion.nvim](https://github.com/olimorris/codecompanion.nvim).

You need Neovim 0.13 or later, and `curl` to reach LLMs. To use an agent like Claude Code, install that too.

> [!WARNING]
> AgentSDK is in beta, and its Lua functions will change before 1.0. See [Versions](https://agentsdk.olimorris.dev/reference/versions) for how to keep your plugin working when they do.

To build a plugin, paste this into Claude Code, or any coding agent:

```text
Build a Neovim plugin with AgentSDK. Follow the guide at https://agentsdk.olimorris.dev/llms.txt
```

Then tell your agent what the plugin should do. For example:

- Open a chat buffer, stream each reply into it, and let me stop a reply with `<C-c>`
- Explain the visual selection in a floating window
- Review my staged diff and list the problems in the quickfix list
- Write a commit message from my staged changes

The [quickstart](https://agentsdk.olimorris.dev/build/quickstart) shows how to pick an adapter and try your plugin. To install AgentSDK by hand, follow the [install guide](https://agentsdk.olimorris.dev/installation), then build one of the [example plugins](https://agentsdk.olimorris.dev/#what-you-can-build). If you use a plugin built on AgentSDK, [configure your adapters](https://agentsdk.olimorris.dev/configure/adapters) instead.

<!--
## :camera: Screenshots

TODO: the to-do list plugin from the walkthrough, with the Allow, Allow all, and Reject menu open, saved as doc/images/ask-permission.png

A model asks before it changes a to-do list:

![A to-do list in Neovim, with a menu asking whether to allow the model's change](doc/images/ask-permission.png)
-->

## :mag: How it works

AgentSDK is a Lua library that needs no other plugins. It sends requests to LLMs over HTTP. Agents run as separate processes, and AgentSDK talks to them over the [Agent Client Protocol](https://agentclientprotocol.com) (ACP). Your plugin starts a session with the adapter its user picked, and each reply arrives in your handlers. HTTP conversations are saved on the user's computer, and only if your plugin asks.

## :scroll: License

[MIT](LICENSE)
