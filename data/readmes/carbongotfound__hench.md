<picture><source media="(prefers-color-scheme: light)" srcset="docs/hench-light.png"><img src="docs/hench-dark.png" alt="hench. A crew of little bots that gets on with it. Guv, Snoop, Kludge, Blurb, Smudge, Budge, Noggin and Whim stand on a pixel hill." width="100%"></picture>

Hench is a small desktop app with a crew of AI bots in it. You tell one what you need, it does the work on your own computer, and it tells you when it's finished. They think with the Claude or ChatGPT plan you already pay for, with an API key, or with a model that runs at home.

![The Hench window: the crew on a snowy hill, and Guv sorting out a messy Downloads folder](docs/app.png)

## The crew

| | |
|---|---|
| **Guv** | Runs your day and bosses the others around |
| **Snoop** | Looks things up and shows where it read them |
| **Kludge** | Reads, writes and runs code |
| **Blurb** | Writes drafts that sound like you |
| **Smudge** | Finds junk, big files and slow startup apps |
| **Budge** | Spreadsheets and sums it actually checks |
| **Noggin** | Explains things until they stick |
| **Whim** | Weird ideas, plus the reason they might fail |

Hire who you like, fire who you don't, or make your own.

## Get it

<picture><source media="(prefers-color-scheme: light)" srcset="docs/get-light.png"><img src="docs/get-dark.png" alt="Smudge says: I checked. It's tiny." width="100%"></picture>

**Windows:** [Hench-Setup.exe](https://github.com/carbongotfound/hench/releases/latest/download/Hench-Setup.exe). If Windows says it protected your PC: More info, Run anyway.

**Mac (M1 or newer):** paste this into Terminal.

    curl -fsSL https://raw.githubusercontent.com/carbongotfound/hench/main/install.sh | sh

Or take [Hench.dmg](https://github.com/carbongotfound/hench/releases/latest/download/Hench.dmg). macOS stops that one the first time, because Apple hasn't checked it. **Press Done, not Move to Trash**, then:

<img src="docs/open-mac.png" alt="Three steps: drag Hench into Applications, press Done and not Move to Trash, then press Open Anyway in System Settings, Privacy & Security" width="100%">

Open it, say your name, and Guv does the rest. If Claude Code or Codex is already on the computer, that's all the setup there is.

When there's a new version, it asks if you want it. It waits until your bots are done, then starts again by itself.

## One computer or all of them

<picture><source media="(prefers-color-scheme: light)" srcset="docs/computers-light.png"><img src="docs/computers-dark.png" alt="Guv says: One computer is plenty. More is also fine." width="100%"></picture>

- **Just a MacBook, a Windows PC or a Mac mini?** Everything lives there: the bots, the chats and the window. You're done.
- **More than one?** Pick one to be the brain, best the one that's always on. The others open the same chats and lend the bots their files and commands. "Put that file on my PC" just works.

To link them:

1. Put both on the same Tailscale or NordVPN Meshnet. One of the two, not both.
2. On the brain: Settings, Devices, Get a code.
3. On the other one: "My bots already live on another computer", or Settings, Devices, Connect.

<details><summary>How that's kept safe</summary>

The brain only listens on Tailscale and Meshnet addresses (port 4647). A code works once, for ten minutes and five guesses. Everything is encrypted with a certificate the other computer pins when it links. Each one has its own key, can be cut off in Settings, and can switch off bot access to itself.

</details>

## What they do all day

<picture><source media="(prefers-color-scheme: light)" srcset="docs/work-light.png"><img src="docs/work-dark.png" alt="Snoop, Budge and Blurb say: You say it once. We argue about who does it." width="100%"></picture>

- **Real work on your computer.** Files, commands, documents, spreadsheets, web research.
- **Use your apps.** When there's no command or connection for it, they open the app, press the buttons and type, like you would. You see the bot itself following the mouse, and it waits while you're using the mouse. Password boxes stay yours. macOS asks you to allow it first, and again after an update.
- **Hand jobs to each other.** Guv asks Snoop for prices, Budge does the sums, you get one answer.
- **Stay on slow jobs.** An upload or a render? They wait, and say so when it's finished. Ask "how far is it?" meanwhile and you get an answer.
- **Routines.** "Every weekday at 8, tell me what's due." Or watch a page or a file and only speak up when it changes.
- **Apps.** GitHub, Gmail, Calendar, Drive, Sheets, Notion, Linear and more, plus anything with an MCP server. An app only says it works after Hench has tried it.
- **Help with themselves.** Ask a bot how to set something up in Hench and it links the exact setting. Ask how much of your Claude plan is left and it knows, or look under Settings, Usage limits. From 80% on you get a warning above the message box.

<details><summary>About the Google apps</summary>

Google makes everybody bring their own key. Hench walks you through it once, for all four. Gmail can read, sort and draft, but not send.

</details>

## When they ask first

<picture><source media="(prefers-color-scheme: light)" srcset="docs/ask-light.png"><img src="docs/ask-dark.png" alt="Whim says: I won't buy the boat without asking." width="100%"></picture>

They get on with things. They stop before sending, buying, deleting for good, opening places with passwords, and a few risky tricks. If you already said "send it", there's no card. Buying always needs a clear yes.

What a bot changes outside its own folder keeps its old version for two weeks. The check reads commands, not the insides of a script a bot writes and then runs, so keep an eye on those.

## What they keep

<picture><source media="(prefers-color-scheme: light)" srcset="docs/keep-light.png"><img src="docs/keep-dark.png" alt="Noggin says: What you teach us stays with you." width="100%"></picture>

Each bot has its own memory. Correct it once and it sticks. You can read, change and delete all of it under Bot settings, Knows.

Chats, memory, routines and files sit in a folder on your computer, and keys are locked with your Windows account or the Mac's keychain. There's no Hench server and no Hench account. What you write does go to the AI you picked, and so do pictures of your screen when a bot uses it, like with any other AI app, unless that one runs at home.

Windows: `%APPDATA%\Hench`. Mac: `~/Library/Application Support/Hench`.

## Build it yourself

<picture><source media="(prefers-color-scheme: light)" srcset="docs/build-light.png"><img src="docs/build-dark.png" alt="Kludge says: Read it before you touch it. I'll know." width="100%"></picture>

Go and plain JavaScript, no Electron, everything it needs is in `vendor`. You need Go 1.27 or newer and `makensis`. The Mac window needs `swiftc`, so build that one on a Mac.

    ./build.sh
    go test .
    python3 test/window/run.py   # clicks through the real window

<details><summary>What is where</summary>

- `brain.go`: how a bot thinks, what gets sent, summaries, hand-offs, groups
- `tools.go`: what bots can do. `consent.go`: when they have to ask
- `screen.go`: using the apps on a screen, with `screen_windows.go` and `mac/screen.swift` doing the clicking
- `job.go`: the work itself, on whichever computer it happens
- `link.go`: the brain's side of linking. `away.go`: the other computer's side
- `providers.go`: Claude Code, Codex, Anthropic, and every OpenAI-style API
- `routines.go`: schedules, watching pages and files, webhooks
- `mcp.go`: connected apps
- `learn.go`: learning from chats, and a bot's own files. `vault.go`: names for what's in the vault. `help.go`: what bots know about Hench. `plan.go`: how full the Claude plan is
- `update.go`: gets updates from GitHub and installs them when you say yes. `win/setup.nsi`: the Windows installer. `mac/window.swift`: the Mac window
- `plat_windows.go`, `plat_unix.go`: what differs per system
- `ui/`: the whole interface. `avatar.js` draws the crew, `scene.js` the hill, `sound.js` the beeps, `news.js` what's new

To put out a version, change `version` in `main.go` and push to `main`. GitHub tests it on a real Mac and a real Windows machine, and only then releases it.

</details>

Working on this with an AI? Everything it needs is in [AGENTS.md](AGENTS.md).

## Found a bug?

In Hench: Settings, Report a bug. It fills in the form for you, or lets a bot write it. Or tell any bot "report this bug". Or [open an issue](https://github.com/carbongotfound/hench/issues/new) yourself.

## License

MIT, see [LICENSE](LICENSE). Use it, change it, sell it, just keep the notice. The fonts have their own license in [ui/font-license.txt](ui/font-license.txt), the libraries in `vendor` keep theirs, and the sounds are public domain recordings (CC0).
