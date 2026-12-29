<div align="center">

<img src="https://raw.githubusercontent.com/ananjaemin/roanything/main/docs/banner.webp" width="100%" alt="RoAnything: say it, build it, prove it">

<p><b>English</b> · <a href="https://github.com/ananjaemin/roanything/blob/main/README.ko.md">한국어</a> · <a href="https://github.com/ananjaemin/roanything/blob/main/README.zh-CN.md">简体中文</a> · <a href="https://github.com/ananjaemin/roanything/blob/main/README.ja.md">日本語</a></p>

<p>Free, open-source toolkit that lets your coding agent build a Roblox game <b>and prove that it works</b>.</p>

<p>
<a href="https://www.npmjs.com/package/roanything"><img src="https://img.shields.io/npm/v/roanything" alt="npm"></a>
<a href="https://github.com/ananjaemin/roanything/actions/workflows/test.yml"><img src="https://github.com/ananjaemin/roanything/actions/workflows/test.yml/badge.svg" alt="test"></a>
<img src="https://img.shields.io/badge/Node.js-22%2B-339933?logo=nodedotjs&logoColor=white" alt="Node.js 22+">
<img src="https://img.shields.io/badge/npm_dependencies-0-ffd65c" alt="0 npm dependencies">
<a href="https://github.com/ananjaemin/roanything/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license"></a>
</p>

<p><a href="#games-made-with-it">Games</a> · <a href="#quick-start">Quick start</a> · <a href="#how-it-works">How it works</a> · <a href="#what-it-checks">What it checks</a> · <a href="#playtests">Playtests</a> · <a href="#limits">Limits</a></p>

</div>

## Games made with it

<table>
<tr>
<td width="33%"><a href="https://www.roblox.com/games/74398016428108"><img src="https://raw.githubusercontent.com/ananjaemin/roanything/main/docs/game-hall.jpg" width="100%" alt="End of the Hall"></a></td>
<td width="33%"><a href="https://www.roblox.com/games/125812176022609"><img src="https://raw.githubusercontent.com/ananjaemin/roanything/main/docs/game-hatch.jpg" width="100%" alt="Don't Open the Hatch"></a></td>
<td width="33%"><a href="https://www.roblox.com/games/122731375758580"><img src="https://raw.githubusercontent.com/ananjaemin/roanything/main/docs/game-photo.jpg" width="100%" alt="Ruin the Photo"></a></td>
</tr>
<tr>
<td align="center" valign="top"><b><a href="https://www.roblox.com/games/74398016428108">End of the Hall</a></b><br>Run down four floors with a small white dog behind you. It is not small.</td>
<td align="center" valign="top"><b><a href="https://www.roblox.com/games/125812176022609">Don't Open the Hatch</a></b><br>Hunt for treasure from a diving bell. Something outside is knocking.</td>
<td align="center" valign="top"><b><a href="https://www.roblox.com/games/122731375758580">Ruin the Photo</a></b><br>Put a fish on the king's head before the photographer looks up.</td>
</tr>
</table>

All three are on Roblox, and these are real screens from them. They took more than one sentence: each grew over a few days of playing it and asking for changes.

## Made from one sentence

> **Make a 2-player game where one player holds the map and the other walks the maze.**

An agent got this sentence and a new RoAnything project. We added only practical notes: how to run the commands on our computers, to upload nothing, and to have the texts in English and Korean. About two and a half hours later it had finished *Left at the Owl*, with 10 bots and 8 Roblox Studio playtests, all passing. These are its own screenshots, from before anybody asked for a change. Saving and a shop came later. Two people have not played it together yet.

<table>
<tr>
<td colspan="2"><img src="https://raw.githubusercontent.com/ananjaemin/roanything/main/docs/owl-title.jpg" width="100%" alt="Left at the Owl: the title screen with the maze, the tower and the moon"></td>
</tr>
<tr>
<td width="50%"><img src="https://raw.githubusercontent.com/ananjaemin/roanything/main/docs/owl-walker.jpg" width="100%" alt="The walker's screen"></td>
<td width="50%"><img src="https://raw.githubusercontent.com/ananjaemin/roanything/main/docs/owl-map.jpg" width="100%" alt="The map holder's screen"></td>
</tr>
<tr>
<td align="center" valign="top">One player carries a lantern through the maze and lights three beacons</td>
<td align="center" valign="top">The other sees the map and the wells, and lights lamps to show the way</td>
</tr>
</table>

## Quick start

You need [Node.js](https://nodejs.org) 22 or newer, and [Roblox Studio](https://create.roblox.com) for playtests.

```sh
npm install -g roanything
roanything setup
roanything init my-game
```

Open `my-game` in Claude Code, Codex or another agent that can run commands, and say what game you want. The project starts with a small working example, catch the firefly, and instructions for the agent.

> [!TIP]
> If Windows PowerShell refuses to run `npm` or `roanything`, use the Command Prompt.

## How it works

```mermaid
flowchart TB
    you(["You<br>one sentence"]) --> agent["Coding agent<br>+ RoAnything skill"]
    agent -->|writes| game["my-game<br>rules, server, client"]
    game --> cli
    subgraph cli [roanything]
        direction LR
        check["check<br>lint, types, tests, build"] --> sim["sim<br>bots play the rules"] --> play["play<br>real Roblox Studio"] --> report["report<br>one HTML page"]
    end
    cli -->|all passed| done(["You play it"])
    cli -->|something failed| fix["The agent fixes it<br>and runs it again"]
    classDef human fill:#ffd65c,stroke:#e0b537,color:#10211d
    classDef work fill:#14332c,stroke:#3f8f7c,color:#ffffff
    class you,done human
    class agent,game,check,sim,play,report,fix work
    style cli fill:transparent,stroke:#3f8f7c,stroke-dasharray:5 5
```

The game rules are plain Luau without any Roblox services. That is why tests and bots can run the same code that players get.

<details>
<summary><b>What is in a project</b></summary>

```text
my-game/
├─ src/shared/    game rules, shared by Roblox, the tests and the bots
├─ src/server/    owns the game state and checks everything players send
├─ src/client/    draws the state and sends input
├─ tests/         rule tests, run by check
├─ sim/           bots and the win rates you want, run by sim
├─ play/          playtest scripts, run by play
└─ .roanything/   results, screenshots and report.html
```

</details>

## What it checks

Agents often say "done" when a game does not even start. Here each step has to pass, and `report` fails when something did not run, did not pass, or is older than the code.

| Command | Question it answers | How |
|---|---|---|
| **`check`** | Is the code sound? | Format, lint, types, safety rules, rule tests and build. `--fix` formats the code |
| **`sim`** | Is it too easy or too hard? | Bots play hundreds of rounds in seconds, without Studio. Fails when a bot wins more or less often than you wanted, or when it is too close to tell |
| **`play`** | Does it work for players? | Clicks and taps through the game like a player, in its own Roblox Studio window. Fails on any error in the game's log |
| **`report`** | Can I see the proof? | Results and screenshots on one HTML page |

<p align="center"><img src="https://raw.githubusercontent.com/ananjaemin/roanything/main/docs/demo.svg" width="760" alt="roanything check, sim, play, report"></p>

The toolkit is tested too. We plant 37 bugs in the example game, such as a purchase that is paid out twice, a button under the chat window or a crash when someone leaves. On every push to `main`, `check` and `sim` have to catch their 23. The 14 for `play` need Roblox Studio and are run by hand: in the last run, on December 28, 2026, it caught all 14. [See the bugs](https://github.com/ananjaemin/roanything/blob/main/test/planted-bugs.mjs)

## More commands

| Command | What it does |
|---|---|
| `setup` | Downloads the tools that the checks need and looks for Roblox Studio |
| `init <folder>` | Creates a project with the example game and instructions for the agent |
| `research "<words>"` | Lists similar Roblox games |
| `research --about <link>` | Shows what a game says about itself |
| `research --charts [word]` | Shows what is popular, and what is new and rising |
| `research --sounds "<words>"` | Finds free sound effects that any game may use |
| `model <Name>=<picture>` | Makes a 3D model from a picture with Roblox Studio |

This is how the anglerfish in *Don't Open the Hatch* was made with `model`:

<table>
<tr>
<td width="33%"><img src="https://raw.githubusercontent.com/ananjaemin/roanything/main/docs/model-picture.jpg" width="100%" alt="The picture"></td>
<td width="33%"><img src="https://raw.githubusercontent.com/ananjaemin/roanything/main/docs/model-studio.jpg" width="100%" alt="The 3D model"></td>
<td width="33%"><img src="https://raw.githubusercontent.com/ananjaemin/roanything/main/docs/model-game.jpg" width="100%" alt="In the game"></td>
</tr>
<tr>
<td align="center">The picture</td>
<td align="center">The 3D model</td>
<td align="center">In the game</td>
</tr>
</table>

## Playtests

`play` uses the MCP server built into Roblox Studio. Turn it on once: log in to Studio, open the Assistant settings, then **MCP Servers**, and turn on **Studio as MCP server**.

> [!IMPORTANT]
> Studio may turn on data sharing for prompts at the same time. Check that setting if you do not want it.

A playtest is a short script. Your agent writes them for you:

```js
export const players = 2;

export default async function ({ player, waitFor, expect }) {
	const caught = (number) =>
		player(number).client(`return game.Players.LocalPlayer.PlayerGui.Game:GetAttribute("Caught")`);

	await player(1).click("LocalPlayer.PlayerGui.Game.Play");
	await waitFor("player 1 starts at zero", async () => (await caught(1)) === 0);
	expect((await caught(2)) === 0, "player 2 has no points");
}
```

- **Several players:** `players = 2`, `leave()` and `join()` test quitting and arriving late
- **Phones:** `device = "iphone_13"` plays by touch, upright or sideways
- **Layout:** `checkLayout()` finds buttons that are too small, overlapping, off the screen or under the chat window
- **Cheaters:** `attackRemotes()` sends broken values and bursts to the server

All functions are in [SKILL.md](https://github.com/ananjaemin/roanything/blob/main/skills/roanything/SKILL.md). These scripts run on your computer with your permissions, so only run ones you trust.

## Limits

RoAnything cannot tell you about:

- **Fun.** Let people play it.
- **Real phones and full servers.** Touch is simulated, and playtests have run with up to three players at once.
- **Security.** It catches common mistakes, not every one.
- **Purchases.** A script cannot click Roblox's own purchase window.

It does not publish games or spend Robux. Only `model` adds something to your account: the 3D models it makes, visible to you alone.

> [!NOTE]
> **Early version.** Everything is tested on Windows 11. On macOS with Apple silicon, `check` and `sim` are tested automatically, but `play` has not been tried.

## Development

<details>
<summary><b>How this repository is laid out</b></summary>

```text
roanything/
├─ bin/           starts the command
├─ src/           one file per command, plus the Studio connection
├─ src/luau/      Luau that runs inside the game, the tests and the bots
├─ skills/        instructions for the agent, with recipes for saving and purchases
├─ template/      the project that init copies: catch the firefly
└─ test/          tests for the tool, and the planted bugs
```

</details>

```sh
npm test                                # the tool itself
npm run bugs                            # plants bugs: are they caught?
node test/planted-bugs.mjs play         # the same in Roblox Studio
```

There are no npm dependencies. `setup` downloads [Rojo](https://github.com/rojo-rbx/rojo), [Lune](https://github.com/lune-org/lune), [luau-lsp](https://github.com/JohnnyMorganz/luau-lsp), [selene](https://github.com/Kampfkarren/selene) and [StyLua](https://github.com/JohnnyMorganz/StyLua) from their own GitHub releases into `~/.roanything` and verifies their checksums. They keep their own licenses.

## License

[MIT](https://github.com/ananjaemin/roanything/blob/main/LICENSE). Games you make with it are yours, including the example code you build on.

Inspired by [Game-Anything](https://github.com/HKUDS/Game-Anything). No code from it is used. This is an independent project, not affiliated with or endorsed by Roblox Corporation.
