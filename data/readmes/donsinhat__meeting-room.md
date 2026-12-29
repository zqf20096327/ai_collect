<div align="center">

<img src="package/images/logo.svg" width="72" alt="">

# Meeting Room

One meeting with Claude, Codex, Gemini and Muse in it.<br>Ask once and get an answer from each. They can read each other, discuss and vote.

**[Download for Windows](../../releases/latest)** · [بالعربية](README.ar.md) · [What is new](CHANGELOG.md)

</div>

![A meeting with one question and three replies](package/images/en/meeting.png)

Meeting Room is a free Windows app that starts the official command line tools you already have, Claude Code, OpenAI Codex, Google Antigravity and Meta Muse Code, and puts their answers in one room. It uses the sign-ins of those tools on your computer. There is no account, no server and no telemetry of its own.

**Using a [Muse Code subscription](https://dev.meta.ai/docs/muse-code/subscriptions)?** Install the current [Windows CLI](https://dev.meta.ai/docs/muse-code), run `muse login` and sign in with the subscribed Meta account. Check `muse usage`, then open **Settings → Accounts → Refresh models** and **Add participant → Muse Code**. No API key is needed. Meeting Room checks the subscription before a request and turns Contributor mode off for its own calls. Muse uses text completions (up to 1,024 output tokens) with the recent meeting history, without a browser or native tools.

## What you can do

- **Get separate opinions.** Each participant answers before seeing the others. Or let them take turns, or reply and then discuss, for a few rounds or until they are done.
- **Ask one of them** with `@`.
- **Put it to a vote,** blind if you like, with a reason from each.
- **Let them search the web,** each in a separate browser that you can watch.
- **Link a project folder.** They can read it. You see and approve each edit before it is saved.
- **Keep the result.** Minutes and proposals export to Markdown or PDF.
- **Carry on from your phone** over your own [Tailscale](https://tailscale.com) network.
- Arabic and English, right to left and left to right.

| A vote with reasons | The same meeting on your phone |
| --- | --- |
| <img src="package/images/en/poll.png" alt="The result of a vote between two names" width="640"> | <img src="package/images/en/phone.png" alt="The same meeting on a phone" width="210"> |

## What you need

- Windows 10 (1809) or 11, 64-bit, with [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/). Windows 11 includes it.
- At least one of [Claude Code](https://code.claude.com/docs/en/setup), [Codex](https://github.com/openai/codex), [Antigravity](https://antigravity.google/docs) or [Muse Code](https://dev.meta.ai/docs/muse-code), signed in with your own plan.
- For web search, Node.js 20 or newer and Chrome or Edge.

Every question counts against your plans. Three participants mean three requests, and a discussion adds up to three more per round. The number is shown before you send. If you let them talk until they are done there is no set number: they stop by themselves when nobody has anything to add, and you can stop them sooner.

## Download and start

1. Open [Releases](../../releases/latest) and download the ZIP under Assets. It is named after its version, such as `Meeting-Room-1.0.0.zip`. "Source code" is for developers.
2. Unzip it and put the folder somewhere it can stay, such as your own folder under `C:\Users`. Not a temporary folder, Downloads or OneDrive, because your meetings are saved inside it.
3. Open `Start here.html` in that folder. It shows with pictures how to get a tool, sign in and ask your first question.

**Or let an assistant do it.** With Claude Code or Codex on your computer, open PowerShell in that folder, start `claude` or `codex` and paste:

```text
Read AGENT.md in this folder and set up Meeting Room on this computer for me. Explain each step simply and ask me before you install anything.
```

The app is not signed yet, so Windows may show a warning at the first start. The guide says what to do. This is the first public version and it has run on very few computers so far. If something does not work, [tell us](../../issues/new/choose).

### Updates

The app tells you when there is a new version. Under **Settings → Data** press "Update now": it downloads the version, checks it, closes and opens again. Your meetings and settings stay. Nothing is installed unless you press the button.

Coming from a version before 1.0.0? Close it and copy its `data` folder into the new folder before you open the new version. Your meetings are in there.

## Build it

You need this only if you want to change the app. It takes [Rust](https://rustup.rs) with the MSVC build tools and Windows SDK, and Node.js 22.13 or newer. Keep the project in a short folder path of at most 120 characters, such as `C:\src\meeting-room`. The build adds almost 130 more and the Microsoft linker stops at 260. In PowerShell:

```powershell
npm.cmd --prefix web ci --ignore-scripts
node package/build.cjs C:\Users\NAME\MeetingRoomBuild
```

This takes a few minutes and about 1 GB, and prints nothing until it is done. You get the same folder that is under Releases, and a ZIP of it to pass on: the app, the illustrated guide, the check for missing parts, setup notes for an AI assistant and all licences. Go on with `Start here.html` in it. The build stops if it finds your user name, e-mail address or meetings in any file.

To run it from the source while you work on it:

```powershell
npm.cmd --prefix web ci --ignore-scripts
npm.cmd --prefix web run build
npm.cmd --prefix browser ci --ignore-scripts
cargo build --release --locked
Copy-Item target\release\meeting-room.exe "Meeting Room.exe"
& ".\Meeting Room.exe"
```

The app looks for the `browser` folder beside itself and saves meetings in `data`, also beside itself.

## How it works

```text
window or phone  <->  meeting-room.exe  <->  claude, codex, agy, muse
                      meetings in SQLite     one process per participant
                      project permissions    browser/ (Playwright)
```

The page in `web/client` is plain JavaScript that `web/build.cjs` puts into one HTML file, and the program embeds it. The program in `src` serves it on `127.0.0.1`, keeps the meetings, runs the tools and decides what they may touch. Claude Code is started without its own tools, hooks and file attachments. Codex is started in its read-only sandbox, without shell access, its own web search and the MCP servers from your Codex settings. Antigravity is started in its sandbox. Project files go through the program, which checks each path and asks you before each edit.

## Privacy and safety

- Meetings and settings stay on your computer in `data`, **unencrypted**. Do not share or commit that folder.
- When it opens, and once a day after that, the app asks GitHub for the number of the latest version. It sends nothing about you or your meetings. You can switch this off under Settings → Data.
- Your questions, and the files that participants read, go to their providers through their own tools and under those providers' terms. Search terms go to [Parallel](https://parallel.ai) or [Exa](https://exa.ai).
- Do not link a folder with passwords or secrets. Text copied from a project into a search is recognised and refused, but paraphrasing is not.
- Phone access is off until you turn it on. Each phone is paired once with a code and can be removed at any time. A phone cannot link folders or raise permissions.
- Optional dictation services use your own key, kept in Windows Credential Manager.

See [SECURITY.md](SECURITY.md) for the details and for reporting a problem.

## Limits

- Windows only.
- All meetings together can take up to 7 MB, roughly 1,500 long replies in Arabic or twice that in English. Export and delete old meetings when it fills up.
- Every question saves the whole history several times. That does not matter on the computer. On a phone away from home it uses data, about 12 MB per question once the history reaches 3 MB.
- A round belongs to the device that started it. If that device disconnects for long, unfinished replies stop.
- Local dictation is for Arabic and needs [extra steps](package/AGENT.md#7-local-dictation-optional).
- The tools change often. An update of one of them can break it here until this app follows.

## For developers

An AI assistant finds its own instructions in [AGENTS.md](AGENTS.md).

```powershell
npm.cmd --prefix web test
npm.cmd --prefix web run check
node --test browser/filter.test.cjs browser/search.test.cjs
cargo fmt --all -- --check
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked
```

These need no accounts and send nothing to a model. `cargo test temporary_ -- --ignored` also starts the installed tools and a browser, still without asking a model anything. `node browser/smoke.cjs` makes one real web search.

| Variable | Meaning |
| --- | --- |
| `MEETING_DATA` | Folder for the meetings. Use a separate one for testing |
| `MEETING_PORT` | Preferred port, 18795 by default |
| `MEETING_TAILSCALE` | Path of the Tailscale tool if it is somewhere unusual |
| `MEETING_PYTHON`, `MEETING_VOICE_RUNTIME`, `MEETING_WHISPER_MODEL` | Paths for local dictation |

`"Meeting Room.exe" --server` runs without a window and prints nothing, for tests.

Bug reports are welcome. Please describe what you did, add the version from Settings → Data and leave out private content.

## Providers

Meeting Room is an independent project. It is not made, endorsed or sponsored by Anthropic, OpenAI, Google or Meta. Claude, Claude Code, OpenAI, Codex, Gemini, Antigravity, Muse and Muse Code and their logos belong to their owners and are used here only to show what the app works with. The logo drawings come from [Lobe Icons](https://github.com/lobehub/lobe-icons).

It runs their unmodified tools and never reads, stores or passes on your sign-in. Each person uses their own account for themselves. Whether your plan allows using a tool through another program is up to its provider, so check their current terms: [Anthropic](https://code.claude.com/docs/en/legal-and-compliance), [OpenAI](https://learn.chatgpt.com/docs/app-server), [Google](https://antigravity.google/terms), [Meta](https://dev.meta.ai/docs/muse-code/subscriptions).

## Licence

[MIT](LICENSE). The licences of the libraries for the page are in [web/NOTICES.txt](web/NOTICES.txt). A package made with `package/build.cjs` contains all of them.
