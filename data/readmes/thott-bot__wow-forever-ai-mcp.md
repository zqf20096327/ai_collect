<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/media/mark-dark.svg">
  <img src=".github/media/mark-light.svg" width="88" alt="thott.bot">
</picture>

# thott.bot

**Everything about World of Warcraft: Forever, in the AI you already use.**<br>
Live character sync, live auction house prices, cloud WoWSims theorycrafting, millions of daily builds, and every patch within minutes.

<a href="https://thott.bot/ai"><img src=".github/media/ai-questions.avif" width="100%" alt="An AI chat with thott.bot answering World of Warcraft: Forever questions with live tooltips, talent builds, and character data."></a>

**[Add to ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6ac3efb508348191a717c69b6e2f775d)** · **[Add to Claude](https://claude.ai/directory/thott-bot)** · **[Other AI Apps](#which-ai-apps-does-it-work-with)** · **[thott.bot/ai](https://thott.bot/ai)**<br>
**Free to start** (~20 questions and 50 character sims a month, no card needed).

</div>

## Can't my AI already do this?

**No, lmao.** Your AI is guessing from stale web pages, Classic Era training data, and outdated forum threads — and it has zero idea what is on your character, what items cost on your auction house right now, or what Blizzard changed in today's silent hotfix.

thott.bot plugs your AI directly into World of Warcraft: Forever, live:

- **Live Characters:** Link Battle.net once for automatic logout sync, and add the free thott.bot addon so your AI sees your bags, bank, mailbox, active auctions, gold, gear, quests, and raid lockouts while you play.
- **Everything, Connected:** Quests, items, spells, recipes, NPCs, dungeons, raids, and maps wired into one structured knowledge graph built for AI — straight from Blizzard's game files.
- **Every Game Change:** Patch notes, silent hotfixes, and blue posts live within minutes of landing, with exact before-and-after values and Classic diffs.
- **Live Auction Prices:** Live prices, 7-day medians, crafting profit filters (after the 5% AH cut), and below-vendor steals across every WoW Forever auction house.
- **Millions of Builds:** Top talent builds and talent pick rates across levels 10 to 60, counted daily from active players.
- **Full Cloud WoWSims:** Agent-powered WoWSims Forever combat sims on your own level 60 character — test gear swaps, off-meta talents, Bulk Sim, and stat weights just by asking.
- **Built for Developers:** Live WoW Forever addon API documentation, client UI code, and restricted/banned addon rules.

## What it knows

- **Your characters:** Link Battle.net for automatic logout sync (gear, talents, stats, quests, professions, reputations, achievements, collections, raids, PvP, titles), plus the free thott.bot addon for live bags, bank, mailbox, active auctions, gold, and raid lockouts.
- **Dungeons and raids:** Everything for every dungeon and raid in WoW Forever (all 28 Classic and Forever dungeons and all 3 raids): every boss with live game-file abilities, dispel types, and boss-level damage, full role-by-role strategy (setup, positioning, phases, dispels, and interrupts), dungeon quests, loot, keys, attunements, and Blizzard's latest boss hotfixes.
- **Patch notes and changes:** Every build, silent hotfix, and Blizzard blue post within minutes, with before-and-after values and Classic diffs.
- **Quests and leveling:** Every quest, its chain, route, and rewards, plus 1 to 60 leveling guides.
- **Talents and builds:** The builds players run right now, counted daily from millions of real characters at every level from 10 to 60, plus every spec's talent pick rates.
- **Sims and theorycrafting:** Real WoWSims Forever combat sims on your level 60 characters — gear swaps, Bulk Sim, stat weights, stat caps, proc rates, and combat-log measurements.
- **Spells, classes, and races:** Every spell, ability, class, race, and racial, and what Forever changed from Classic.
- **Items and gear:** Every item and item set, where it drops and how often, who sells it, and what it disenchants into.
- **Farming:** What to farm at any level and where, drop rates, gold per kill, skinning, and fishing.
- **Crafting and professions:** Every profession, recipe, and reagent, what each reagent makes, and profession leveling guides.
- **Auction house:** Live prices across every WoW Forever auction house (7-day medians, daily sales, crafting profit after the 5% AH cut, below-vendor steals, and live in-game tooltips with the free addon).
- **The world:** Zones, maps, flight paths, live holidays, and Call to Arms battlegrounds.
- **Collections:** Mounts, companion pets, toys, achievements, titles, and reputations.
- **Interface and addons:** Every Options setting, key binding, and chat command, the live Forever addon API, and banned addons.
- **Blizzard news:** Official news articles and developer blue posts, dated and linked.

In ChatGPT and Claude, ask to see it: your characters' sheets in 3D, in-game tooltips, clickable talent trees, quest chains, maps, and before-and-after cards.

## What you can actually ask

- *"Anything sitting in my bags or bank after last night's raid that I should sell on the auction house, disenchant, or vendor?"*
- *"Sim my Warrior against the top Fury build — how much DPS do I gain swapping my ring and 3 talent points, and where does hit stop paying?"*
- *"What's the most profitable Alchemy craft on my auction house right now after the 5% AH cut, and are any materials listed below vendor price?"*
- *"What changed for Paladins in today's silent hotfix, and how did the tooltip numbers actually move?"*
- *"I'm a level 38 Rogue — what's the fastest quest route from here, what upgrades drop in dungeons I can run tonight, and what talents are other level 38 Rogues taking?"*
- *"Write a WoW Forever cooldown tracker addon using only APIs that work in combat in the current build."*

## Which AI apps does it work with?

thott.bot has an [official ChatGPT plugin](https://chatgpt.com/plugins/plugin_asdk_app_6ac3efb508348191a717c69b6e2f775d) for ChatGPT, Codex, and Dots, plus an [official Claude connector](https://claude.ai/directory/thott-bot) for Claude on web, desktop, mobile, and Claude Code. It also works with Hermes, Meta Muse, Grok Bot, Gemini, and any other app that supports MCP.

The first connection opens a sign-in page (Discord, Google, or email), which creates a free account.

### ChatGPT, Codex, and Dots

Install the [official thott.bot plugin](https://chatgpt.com/plugins/plugin_asdk_app_6ac3efb508348191a717c69b6e2f775d), then sign in.

### Claude

Open [thott.bot in Claude's directory](https://claude.ai/directory/thott-bot), add it, and sign in.

### Claude Code

```sh
claude mcp add --transport http --scope user thott https://mcp.thott.bot/mcp
claude mcp login thott
```

### Codex CLI

```sh
codex mcp add thott --url https://mcp.thott.bot/mcp
```

That opens the sign-in itself; if it doesn't, run `codex mcp login thott`.

### Hermes

```sh
hermes mcp add thott --url https://mcp.thott.bot/mcp --auth oauth
```

That opens the sign-in itself; if it doesn't, run `hermes mcp login thott`.

### Any other app

Add `https://mcp.thott.bot/mcp` wherever the app adds a remote MCP server (Streamable HTTP, OAuth sign-in), including Grok Bot, Meta Muse, Gemini, and other MCP apps.

[Full setup steps](https://thott.bot/setup)

## In your game, too.

Get live auction house tooltips across every WoW Forever auction house (zero manual AH scanning), live character sync (bags, bank, mail, auctions, gold, gear, and raid lockouts), and optional in-game AI chat with **no screen reading, no memory reading, and no `/reload` spam** using [the free thott.bot addon](https://thott.bot/addon) ([open-source repo on GitHub](https://github.com/thott-bot/addon)).

## Questions

### Is this just scraped from other sites?

No. thott.bot reads WoW Forever directly from the game's own files, tracks every patch and silent hotfix within minutes, and wires items, spells, quests, dungeons, raids, maps, and more into a live knowledge graph built for AI. It also pulls live prices across every WoW Forever auction house, tracks popular builds from active players daily, and runs real WoWSims Forever combat sims, giving your AI data you can't get anywhere else. Nothing is scraped. Where community data is used, like quest routes or Classic drop info, it's used with permission and credited.

### Does thott.bot read my chats or train AI on them?

No. thott.bot only sees what your AI sends when it looks something up: the short search it writes and basic details like which app and model. It never sees your conversation, your messages, or your AI's replies, and none of it is used to train AI models. Linked character data is only used to answer your questions and is deleted immediately if you unlink.

### What does it cost?

It's free for about 20 questions a month, 50 character sims a month, and 1 synced character (your main), no card needed. [Unlimited](https://thott.bot/plans) removes the monthly limits and syncs all your alts.

## What's in this repository

- `hermes/`: the Hermes plugin.
- `mcp.json`: standard MCP server configuration.

There's no server code here: the configs point your app at `https://mcp.thott.bot/mcp`.

[![thott.bot MCP connector](https://glama.ai/mcp/connectors/bot.thott/thott-bot/badges/score.svg)](https://glama.ai/mcp/connectors/bot.thott/thott-bot)
