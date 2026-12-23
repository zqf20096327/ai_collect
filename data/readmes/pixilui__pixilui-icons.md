<p align="center">
  <a href="https://icons.pixilui.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/wall-dark.svg">
      <img src="./assets/wall-light.svg" alt="PixilUI Icons. 1,490 animated icons for AI products. Free and open source." width="100%">
    </picture>
  </a>
</p>

<h1 align="center">Open-source animated icons for AI products</h1>

<p align="center">1,490 icons that move, free for any project under the MIT license.</p>

<p align="center">
  <a href="https://icons.pixilui.com/icons"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/browse-dark.svg"><img src="./assets/browse-light.svg" alt="Browse the icons" height="44"></picture></a>
</p>

<p align="center">
  <a href="#use-one">Use one</a> · <a href="#states">States</a> · <a href="#for-coding-agents">For coding agents</a> · <a href="#whats-in-the-set">What's in the set</a> · <a href="https://github.com/pixilui/pixilui-icons/issues/new?template=icon_request.yml">Ask for an icon</a>
</p>

<p align="center">
  <a href="https://pixilui.com/?utm_source=pixilui-icons&utm_medium=github">
    <picture>
      <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/pixilui-phone-dark.svg">
      <source media="(max-width: 600px)" srcset="./assets/pixilui-phone-light.svg">
      <source media="(prefers-color-scheme: dark)" srcset="./assets/pixilui-dark.svg">
      <img src="./assets/pixilui-light.svg" alt="Made by PixilUI, the component library with taste. React components for AI products, and everything around them. Join waitlist." width="100%">
    </picture>
  </a>
</p>

https://github.com/user-attachments/assets/b9ccf632-464f-4912-b256-ae33c491bfdb

- **They move.** Hover the button around an icon and it plays, once.
- **They follow your app.** 84 of them have states, and 24 follow an agent through a whole run.
- **They work anywhere.** The motion is CSS inside each icon. No animation library to add.

## Use one

```bash
npm install @pixilui/icons
```

**React**

```tsx
import { IconCopyCheck } from "@pixilui/icons/react/copy-check";

<button className="inline-flex items-center gap-2">
  <IconCopyCheck size={20} /> Copy
</button>
```

**Vue**

```vue
<script setup>
import { IconCopyCheck } from "@pixilui/icons/vue/copy-check";
</script>

<template>
  <button class="inline-flex items-center gap-2"><IconCopyCheck :size="20" /> Copy</button>
</template>
```

**Svelte**

```svelte
<script>
  import IconCopyCheck from "@pixilui/icons/svelte/copy-check";
</script>

<button class="inline-flex items-center gap-2"><IconCopyCheck size={20} /> Copy</button>
```

Every icon has its own import path, so your dev server and your build read only the icons you use. There is no single file to import them all from.

**shadcn.** To own the source instead of adding a package:

```bash
npx shadcn@latest add https://icons.pixilui.com/r/copy-check.json
```

**Plain HTML.** Open [`svg/copy-check.svg`](./svg/copy-check.svg), copy what's in it and paste it inside your button. The motion is in the file, so there is nothing else to add. In Vue or JSX use the component instead: they drop the styles of a pasted SVG.

**All of them.** [Download the ZIP](https://icons.pixilui.com/pixilui-icons.zip), moving and still.

## How an icon moves

The element around it is in charge. Put an icon in a `<button>`, a link or anything with `role="button"`, and it plays when that element is hovered or reached with the keyboard. For any other element, add `data-pxi`:

```html
<div class="card" data-pxi>…</div>
```

| On the element around the icon | What happens |
| --- | --- |
| Hover, or keyboard focus | Plays its move once |
| `data-state="done"` | Plays into that state and holds it |
| `data-working`, or `aria-busy="true"` | Loops until you remove it |
| `aria-expanded="true"` | Turns a menu or an arrow to its open shape, and back when it closes |
| `aria-pressed="true"` | Plays once when a toggle such as like or save is switched on |
| `data-pxi-play` | Plays the hover move without a pointer |
| `data-pxi-paused` | Pauses a loop, for when it is off screen. Remove it and the loop goes on. |

If someone has asked their system for less motion, nothing moves and every state still shows its own drawing.

## States

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/states-dark.svg">
    <img src="./assets/states-light.svg" alt="The terminal icon in four states: waiting, working, failed and done" width="100%">
  </picture>
</p>

Set the state on the element around the icon. The icon does the rest.

```tsx
<button data-state={copied ? "copied" : undefined}>
  <IconCopyCheck /> {copied ? "Copied" : "Copy"}
</button>

<p data-working={running ? "" : undefined}>
  <IconReasoning /> {running ? "Reading 14 files" : "Read 14 files"}
</p>
```

These icons follow a whole run, with `waiting`, `working`, `done` and `failed`: `tool`, `permission`, `reasoning`, `plan`, `mcp`, `connector`, `approved`, `generate-image`, `agent`, `subagent`, `browse`, `query`, `terminal`, `code`, `schedule`, `chat`, `file`, `voice-mode`, `memory`, `mail`, `deep-research`, `web-search`, `computer-use`, `run-code`.

<details>
<summary>Every icon with a state</summary>

| Icon | What it is | `data-state` |
| --- | --- | --- |
| `send-stop` | Send to stop | `running` |
| `copy-check` | Copy to check | `copied` |
| `tool` | Tool call | `waiting`, `working`, `done`, `failed` |
| `done` | Done | `done` |
| `warning` | Warning | `warning` |
| `notify` | Notification | `new` |
| `permission` | Permission | `unlocked`, `waiting`, `working`, `done`, `failed` |
| `guardrail` | Guardrail passed | `passed` |
| `reasoning` | Reasoning | `waiting`, `working`, `done`, `failed` |
| `plan` | Plan | `waiting`, `working`, `done`, `failed` |
| `mcp` | MCP server | `connected`, `waiting`, `working`, `done`, `failed` |
| `connector` | Connector | `connected`, `waiting`, `working`, `done`, `failed` |
| `webhook` | Webhook | `sent` |
| `approved` | Approved | `approved`, `waiting`, `working`, `done`, `failed` |
| `blocked` | Blocked | `blocked` |
| `question` | Agent question | `new` |
| `generate-image` | Generate image | `waiting`, `working`, `done`, `failed` |
| `agent` | AI agent | `waiting`, `working`, `done`, `failed` |
| `subagent` | Subagent | `waiting`, `working`, `done`, `failed` |
| `browse` | Browse | `waiting`, `working`, `done`, `failed` |
| `query` | Query | `waiting`, `working`, `done`, `failed` |
| `terminal` | Terminal | `waiting`, `working`, `done`, `failed` |
| `code` | Code | `waiting`, `working`, `done`, `failed` |
| `person-approved` | Approved by a person | `approved` |
| `schedule` | Schedule | `waiting`, `working`, `done`, `failed` |
| `inbox` | Agent inbox | `new` |
| `dictate` | Dictate | `listening` |
| `send-to` | Send to | `sent` |
| `chat` | Chat | `new`, `waiting`, `working`, `done`, `failed` |
| `report` | Report | `sent` |
| `file` | File | `done`, `waiting`, `working`, `failed` |
| `play-pause` | Play to pause | `running` |
| `step-done` | Step done | `done` |
| `failed` | Failed | `failed` |
| `info` | Info | `shown` |
| `muted` | Muted | `muted` |
| `offline` | Offline | `offline` |
| `flagged` | Flagged | `flagged` |
| `reveal` | Reveal secret | `revealed` |
| `denied` | Denied | `denied` |
| `reset-time` | Reset time | `shown` |
| `disconnect` | Disconnect | `disconnected` |
| `attached` | Attached | `shown` |
| `quote-mark` | Quote | `shown` |
| `copy-link` | Copy link | `copied` |
| `mute` | Mute mic | `muted` |
| `voice-mode` | Voice mode | `waiting`, `working`, `done`, `failed` |
| `filter` | Filter | `active` |
| `sort` | Sort | `asc` |
| `reorder` | Reorder | `dragging` |
| `new-file` | New file | `added` |
| `memory` | Memory | `waiting`, `working`, `done`, `failed` |
| `mail` | Mail | `waiting`, `working`, `done`, `failed` |
| `deep-research` | Deep research | `waiting`, `working`, `done`, `failed` |
| `web-search` | Search the web | `waiting`, `working`, `done`, `failed` |
| `computer-use` | Computer use | `waiting`, `working`, `done`, `failed` |
| `run-code` | Run code | `waiting`, `working`, `done`, `failed` |

These change shape with `aria-expanded`: `disclosure`, `add`, `forward`, `more`, `menu`. These play once with `aria-pressed`: `like`, `dislike`, `save`.

These loop with `data-working`: `regenerate`, `tool`, `queued`, `listening`, `reasoning`, `stream`, `trace`, `ai`, `ai-search`, `agent`, `ai-voice`, `ai-brain`, `search-tool`, `browse`, `query`, `terminal`, `passkey`, `timeout`, `eval-data`, `read-aloud`, `search`, `loading`, `elapsed`, `syncing`, `voice-mode`, `upload`.

</details>

## PixilUI, the component library with taste

<p align="center">
  <a href="https://pixilui.com/?utm_source=pixilui-icons&utm_medium=github">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="./assets/pixilui-end.webp">
      <img src="./assets/pixilui.webp" alt="A short film of PixilUI's components: a deploy button, a message box, a code change, a notification" width="100%">
    </picture>
  </a>
</p>

These icons come from [PixilUI](https://pixilui.com/?utm_source=pixilui-icons&utm_medium=github): React components for AI products, and everything around them. Copy them into your app, or let your AI install them.

<p>
  <a href="https://pixilui.com/?utm_source=pixilui-icons&utm_medium=github"><img src="./assets/join-waitlist.svg" alt="Join waitlist" height="44"></a>
</p>

## Still icons

Every icon also comes without motion.

- **In code:** add `still`. The icon never moves, and its state still sets its shape.

  ```tsx
  <IconCopyCheck still />
  ```

- **As a file:** [`still/`](./still) has a plain SVG of each one, for an `<img>`, a slide or a design tool.

## Size, color and line

| Set this | To change |
| --- | --- |
| `size` | Width and height. The default is 24. |
| Color | Icons take the text color. Set `color` in CSS on anything around them. |
| `--pxi-stroke` | Line width in CSS. The default is 1.5. |
| `aria-label` | Names the icon for screen readers. Without it the icon is hidden from them, which is right beside a text label. |

Any other SVG attribute, a class and events go to the `<svg>`.

## For coding agents

The skill teaches your agent to find the right icon by what it means, install it and wire up its states. When nothing fits, it draws a new one in the same style, checks it and looks at it beside ours.

```bash
npx skills add pixilui/pixilui-icons
```

Then ask for what you need: "Add icons to this toolbar", "Show that the agent is waiting for approval", "We need an icon for watering a plant".

## What's in the set

1,490 icons, from AI and developer work to food, sport and the weather.

<details>
<summary>Every subject, with its count</summary>

| Subject | Icons | What it covers |
| --- | ---: | --- |
| Everyday | 81 | The everyday UI set: send, copy, attach, menus, media, files, navigation and status. |
| AI jobs | 19 | What an AI product shows about its work: reasoning, model, plan, MCP, tokens, cost, latency, approvals, evals. |
| AI actions | 12 | Things a person asks the AI to do, built on the sparkle: ask, improve, summarize, generate, scan. |
| AI tools and ops | 20 | The tools an agent runs and the ops around them: subagents, search, browse, query, terminal, keys, queues. |
| Editing | 85 | Text styles, lists, alignment, tables and drawing tools. |
| Commerce | 63 | Carts, invoices, wallets, money and discounts. |
| Layout and navigation | 123 | Arrows, chevrons, zoom, panels, columns and views. |
| Time and status | 65 | Calendars, timers, weather, battery, signal and form states. |
| Data | 45 | Chart types, trends, boards and timelines. |
| Media | 76 | Play controls, sound, video, camera and sharing a screen. |
| AI | 285 | AI versions of everyday things: files, folders, mail, code, tables, translation. |
| Developer | 184 | Branches, pull requests, servers, databases, deploys and tests. |
| Files | 75 | Every file and folder action, and the common file types. |
| Messages | 50 | Mail, calls, comments, contacts and news. |
| People | 52 | People, teams, roles and moods. |
| Places and devices | 57 | Maps, travel, phones, laptops and buildings. |
| Security | 25 | Locks, passwords, face ID, firewalls and certificates. |
| Objects | 32 | Hearts, stars, trophies and other small things. |
| Home | 17 | Rooms, lamps, furniture, appliances and a smart home. |
| Food | 21 | Drinks, meals, fruit and the kitchen. |
| Health | 13 | Medicine, care, fitness and first aid. |
| Sport | 14 | Balls, games, medals and parties. |
| Animals | 8 | Pets and other friendly faces. |
| Tools | 8 | A toolbox: hammer, saw, tape measure and more. |
| UI | 60 | Fields, pickers, menus, page sections, empty states and touch gestures. |

</details>

The names, meanings and states are in [`icons.json`](./icons.json).

## Brand logos

[`logos/`](./logos) holds 163 logos of the tools AI apps connect to, moving and still. They work the same way:

```tsx
import { IconBrandGithub } from "@pixilui/icons/react/brand-github";
```

A logo takes the text color. Most have their brand's own colors too: put `data-pxi-color` on the element around it.

Each logo belongs to its company. Our license doesn't cover them: read [the note](./logos/README.md) before you use one.

## Folders

| Folder | What's in it |
| --- | --- |
| [`svg/`](./svg) | Every icon with its motion, one file each. Copy one and paste it into your page. |
| [`still/`](./still) | The same icons without motion |
| [`logos/`](./logos) | The brand logos, moving and still, and the note about using them |
| [`package/`](./package) | The `@pixilui/icons` package: React, Vue and Svelte components |
| [`skills/`](./skills/pixilui-icons) | The skill for coding agents, with the drawing rules |
| [`assets/`](./assets) | The pictures on this page |
| [`icons.json`](./icons.json) | Every icon's name, meaning and states |

GitHub lists only the first 1,000 files of a folder. To find an icon, search [the site](https://icons.pixilui.com/icons) or press <kbd>t</kbd> here and type its name.

## Contributing

Ask for an icon with [the request form](https://github.com/pixilui/pixilui-icons/issues/new?template=icon_request.yml). To draw one yourself, read [CONTRIBUTING.md](./CONTRIBUTING.md). Found a security problem? [SECURITY.md](./SECURITY.md) says where to write.

## License

The icons and the code are [MIT](./LICENSE), free for personal and commercial work. The [logos](./logos) belong to their companies and are not covered by it. Drawn and animated by [PixilUI](https://pixilui.com/?utm_source=pixilui-icons&utm_medium=github).
