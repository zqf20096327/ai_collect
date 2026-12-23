# Ellivien Live Context

**Give your AI companion a short, editable note about what matters right now.**

“I’m nervous about the talk tomorrow. Can we just work on the first line?”

Twenty messages later, you ask “Could we try again?” Your chat app sends the latest eight messages. The first request has already slipped out of view. With Live Context, the companion can still see that you want help with just the opening line. And when the talk is over, you can change that note yourself.

[Try the interactive guide](docs/Live-Context-Guide.html) · [Install with a coding assistant](INSTALL-WITH-AI.md) · [Developer guide](docs/INTEGRATION.md) · [Privacy](SECURITY.md)

## Try it in a minute

Open `docs/Live-Context-Guide.html` from an extracted copy in your browser. Edit the example and see exactly which three fields travel with a reply. Nothing leaves the page.

For the working JavaScript example, use Node.js 20 or newer in the project folder.

```sh
npm run demo
npm test
```

Both run offline with synthetic text and a simulated helper. No dependencies, API key or account required.

## How it works

Each conversation owns its own note. A small helper model (the **Apprentice**) reads recent messages and updates three short fields. A separate summary is available to the editor and helper. The main companion receives only the short fields.

| Field | Example before the talk | Example afterwards |
| --- | --- | --- |
| Mood | Nervous | Delighted |
| Events | Giving a talk tomorrow | Talk finished |
| Needs | Help with the opening line | Draft a thank-you |

You can edit a note without any model. For automatic updates, connect your preferred local or hosted helper. You choose the companion model independently. The default schedule checks after the first exchange, every 30 more messages and when reopening a stale thread. The helper reads up to 24 recent messages. The note expires after eight hours. Change these settings to suit your conversations.

## Add the browser panel

The [browser example](docs/PANEL.md) includes a sidebar switch, a scrollable editor with a fixed close button, unsaved-change protection and a manual refresh control. Start with manual editing. You can add an authenticated helper later. The example uses local browser storage and includes no API credentials.

## Where it fits

Use this module on its own or alongside [Three-Tier Context](https://github.com/ellivien/ellivien-three-tier-context) for longer conversations and [MemFrags](https://github.com/ellivien/ellivien-memfrags) for stable facts. Live Context leaves your transcript intact. It has no cross-thread search. Short notes can miss details or get things wrong. Keep corrections easy to make.

This is a reference implementation for an existing chat app. You provide storage, authentication and the connection to your models. Hosted calls can cost money. Read [the integration guide](docs/INTEGRATION.md) before using real conversations.

## Ellivien companion toolkit

[More guides](https://ellivien.blogspot.com) · [Contribute](CONTRIBUTING.md) · [Apache 2.0 licence](LICENSE) · [Attribution](NOTICE)

Copyright 2026 Ellivien. Please use a distinct name for modified distributions and make clear who maintains them.

☕ [Buy me a coffee](https://buymeacoffee.com/ellivien)
