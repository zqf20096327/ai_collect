# Adam Does Roblox Vault: free AI Roblox game dev vault for Claude Code

**A free Obsidian vault that teaches Claude Code (and other AI coding tools like Codex and Cursor) how to make Roblox games.** Point your AI at it and it already knows Luau, Roblox Studio, the engine services, the Studio MCP and how real game systems are built, before you even ask.

Made by [Adam Does Roblox](https://adamroblox.com). 1,480+ Markdown notes, a beginner FAQ for making Roblox games with AI, free CC0 game assets, rigs and Blender scripts, plus a checked list of AI skills, MCP servers, Studio plugins and open source Luau libraries (every one with its license). Free to download on Whop.

**Official links:** [adamroblox.com/vault](https://adamroblox.com/vault) (what's inside), [Whop](https://whop.com/adam-does-roblox-llc/adam-does-roblox-vault/) (free download), and this repo, `github.com/adamdoesroblox/adam-does-roblox-vault` (read the notes).

## download

**Get the full vault (notes + all assets) free on Whop: https://whop.com/adam-does-roblox-llc/adam-does-roblox-vault/** Download the `.zip`, unzip it somewhere permanent (like `Documents`), then open the folder in [Obsidian](https://obsidian.md) with "open folder as vault".

This repo has the notes only, so you can read them right here on GitHub. The 3D models, textures, skies, sounds and icons (about 460 MB) are only in the full download on Whop.

## quick start: make Roblox games with Claude Code

1. Download the vault free from [Whop](https://whop.com/adam-does-roblox-llc/adam-does-roblox-vault/) and unzip it.
2. Open the folder in Obsidian (free) to browse it.
3. Open Claude Code in your game's folder, add the vault path to your `CLAUDE.md`, and tell Claude to read `00 Start Here/How to Use This Vault.md` first. Step by step: [How Do I Set Up the Vault with Claude](20%20FAQ/FAQ%20-%20How%20Do%20I%20Set%20Up%20the%20Vault%20with%20Claude.md).
4. Connect Claude to Roblox Studio with Roblox's official plugin / built-in Studio MCP so it can build, test and screenshot inside your place: [Connect AI to Roblox Studio](18%20Free%20Guides/Free%20Guide%20-%20Connect%20AI%20to%20Roblox%20Studio.md).

The vault is built so Claude doesn't burn your usage: short main notes up top, deep dives only when it needs them.

## whats inside

| folder | notes | what it covers |
|---|---:|---|
| [00 Start Here](00%20Start%20Here/) | 5 | readme, how to use the vault, vault map, glossary, credits |
| [01 AI Workflow](01%20AI%20Workflow/) | 89 | building a Roblox game with Claude phase by phase, testing and fixing |
| [02 Luau Basics](02%20Luau%20Basics/) | 88 | client vs server, where scripts go, ModuleScripts, tables, types, events |
| [03 Engine Reference](03%20Engine%20Reference/) | 410 | the Roblox services and APIs you actually use, explained short, including player segments from AnalyticsService |
| [04 Systems](04%20Systems/) | 145 | codes, shop, daily rewards, spin wheel, eggs, leaderboards, saving data, rounds |
| [05 Security](05%20Security/) | 17 | never trust the client, validating remotes, rate limiting, safe purchases, common exploits |
| [06 UI](06%20UI/) | 50 | phone and console UI, layouts, menus |
| [07 Maps and Building](07%20Maps%20and%20Building/) | 118 | building maps with AI, map layout, terrain, lighting, importing models, streaming |
| [08 Animation and VFX](08%20Animation%20and%20VFX/) | 185 | animations with Claude, the Animation Editor, rigs, particles, beams, sound |
| [09 Game Design](09%20Game%20Design/) | 146 | core loop, the first 30 seconds, retention, economy and pricing curves, genre cheat sheet |
| [10 Monetization](10%20Monetization/) | 24 | passes vs products, pricing, where to put the shop |
| [11 Launch and Live Ops](11%20Launch%20and%20Live%20Ops/) | 34 | pre-publish checklist, game page, thumbnails, ads, analytics, updates and events |
| [12 Prompts](12%20Prompts/) | 18 | copy paste prompts for each build step |
| [13 Assets](13%20Assets/) | 2 | index of the free CC0 assets (files are in the full download on Whop) |
| [14 Debugging and Performance](14%20Debugging%20and%20Performance/) | 40 | reading errors, DataStore and desync bugs, live servers, automated tests, performance |
| [15 Business and Community](15%20Business%20and%20Community/) | 22 | portfolio, commissions and contracts, DevEx, hiring, licenses, moderation, Discord |
| [16 Library](16%20Library/) | 40 | field notes: specific bugs and fixes from real projects |
| [17 VIP Playbooks](17%20VIP%20Playbooks/) | 16 | previews of the VIP playbooks |
| [18 Free Guides](18%20Free%20Guides/) | 6 | the 6 free guides (prompts, connect AI to Studio, monetize, thumbnails, trending ideas, free tools) |
| [19 Resources](19%20Resources/) | 15 | whats new in Roblox AI tools, AI skills and MCP servers, Studio plugins, Luau libraries, free asset packs, YouTube tutorials, community tips |
| [20 FAQ](20%20FAQ/) | 13 | straight answers to the questions people ask most about making Roblox games with AI |

91 notes are short previews of VIP notes (marked VIP).

**Free assets in the full download (CC0, use them in anything, even paid games):** 7 low-poly Kenney kits, 80 textures, 30 skies and 32 models from Poly Haven, UI packs, 400+ game icons, 230 sound effects, rank and keyboard key icons. Plus R6/R15/animal/weapon rigs and Blender scripts that build models (CC BY 4.0).

## faq: making Roblox games with AI

- [How do I set up the vault with Claude?](20%20FAQ/FAQ%20-%20How%20Do%20I%20Set%20Up%20the%20Vault%20with%20Claude.md)
- [Why do my AI-made Roblox maps look bad?](20%20FAQ/FAQ%20-%20Why%20Do%20My%20AI%20Maps%20Look%20Bad.md)
- [How do I make Roblox UI that doesn't look AI-made?](20%20FAQ/FAQ%20-%20How%20Do%20I%20Make%20UI%20That%20Does%20Not%20Look%20AI-Made.md)
- [How do I let Claude see what it built in Roblox Studio?](20%20FAQ/FAQ%20-%20How%20Do%20I%20Let%20Claude%20See%20What%20It%20Built.md)
- [The Studio MCP stopped working. What now?](20%20FAQ/FAQ%20-%20The%20Studio%20MCP%20Stopped%20Working.md)
- [Can Claude make 3D models for Roblox?](20%20FAQ/FAQ%20-%20Can%20Claude%20Make%203D%20Models%20for%20Roblox.md)
- [Do I need Rojo or Script Sync?](20%20FAQ/FAQ%20-%20Do%20I%20Need%20Rojo.md)
- [Which AI plan should I use for Roblox?](20%20FAQ/FAQ%20-%20Which%20AI%20Plan%20Should%20I%20Use.md)
- [Should I still learn Luau?](20%20FAQ/FAQ%20-%20Should%20I%20Still%20Learn%20Luau.md)
- [I ran ads but nobody plays my game](20%20FAQ/FAQ%20-%20I%20Ran%20Ads%20but%20Nobody%20Plays.md)
- [Can using AI get my Roblox game banned?](20%20FAQ/FAQ%20-%20Can%20Using%20AI%20Get%20My%20Game%20Banned.md)
- [All questions](20%20FAQ/FAQ%20Start%20Here.md)

## start here

- [README](00%20Start%20Here/README.md): whats inside
- [How to Use This Vault](00%20Start%20Here/How%20to%20Use%20This%20Vault.md): set it up and point Claude at it
- [Vault Map](00%20Start%20Here/Vault%20Map.md): every folder and where to start
- [Connect AI to Roblox Studio](18%20Free%20Guides/Free%20Guide%20-%20Connect%20AI%20to%20Roblox%20Studio.md): hook Claude Code into Studio
- [What's New in Roblox AI Tools](19%20Resources/What's%20New%20in%20Roblox%20AI%20Tools.md): every Studio MCP and Roblox AI update in 2026, with links
- [Community GitHub Skills and Repos](19%20Resources/Community%20GitHub%20Skills%20and%20Repos.md): Claude skills, MCP servers, Blender and Blockbench pipelines for Roblox, with licenses
- [Free Tools and Resources Starter Pack](18%20Free%20Guides/Free%20Guide%20-%20Free%20Tools%20and%20Resources%20Starter%20Pack.md)
- [Community Resources](19%20Resources/Community%20Resources.md): free skills, plugins, modules and asset sites, with licenses

Links between notes use Obsidian `[[wikilinks]]`, so they work in Obsidian but not on GitHub. Use Obsidian for the full experience.

## is it safe

Its only notes (`.md`), images, 3D files, sounds and a few Blender Python scripts that only run if you open them in Blender and press run. No `.exe`, no plugins, nothing runs on its own. The download zip is scanned with Windows Defender before upload.

## free vs vip

This is the free version. VIP ($10/month on Whop) has the full versions of the 91 preview notes: my AI workflow, every system with full code, all the prompts, 14 playbooks (monetization, AI build system, thumbnails, game ideas, launch and ads, porting games to Roblox, AI playtesting, my AI setup, retention fixes, updates and events, TikTok and Shorts, simulator and tycoon blueprint, AI art pipeline for maps, UI and models), a new trends drop every month, private Discord channels and personal feedback on your game: https://whop.com/adam-does-roblox-llc/adam-does-roblox-vip/

## updates

New versions come out on Whop: https://whop.com/adam-does-roblox-llc/adam-does-roblox-vault/

## links

- website: https://adamroblox.com
- discord (help, share your games): https://discord.gg/Y9DvQZGekg
- youtube: https://www.youtube.com/@adamdoesroblox
- tiktok: https://www.tiktok.com/@adamdoesroblox
- instagram: https://www.instagram.com/adamdoesrobloxx
- x: https://x.com/adamdoesrblx
- free vault on whop: https://whop.com/adam-does-roblox-llc/adam-does-roblox-vault/
- free guides: https://whop.com/adam-does-roblox-llc/free-roblox-ai-guides/
- vip: https://whop.com/adam-does-roblox-llc/adam-does-roblox-vip/
- free Roblox templates: https://bloxbase.net
- portfolio: https://roport.lol/adamdoesroblx

Not affiliated with or endorsed by Roblox Corporation or Anthropic.

---

<sub>**license and credits:** Adam's notes: CC BY-NC 4.0, share and remix with credit, don't sell them. Any code in them is free to use in any game, even paid ones. About 1,320 deep dive notes, plus the rigs and Blender scripts: [LihFolk Vault V2](https://github.com/lihfolk-cy/v2-vault), edited, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Kenney, Poly Haven and rhosgfx assets: CC0. Everything in 19 Resources is linked, not copied. Full details: [LICENSE.md](LICENSE.md) and [Credits and Licenses](00%20Start%20Here/Credits%20and%20Licenses.md).</sub>
