<p align="center">
  <img src="site/assets/logo.svg" width="64" height="64" alt="">
</p>

<h1 align="center">Dispatch</h1>

<p align="center">
  A macOS terminal for running several Claude Code sessions at once.<br>
  <a href="https://surajaswal29.github.io/dispatch-t/">Website</a> ·
  <a href="https://github.com/surajaswal29/dispatch-t/releases/latest">Download</a>
</p>

<p align="center">
  <img src="site/assets/dispatch.png" alt="Dispatch with two Claude sessions side by side and a permission request waiting in the sidebar">
</p>

Give Claude Code three tasks in three tabs and sooner or later one of them stops
to ask permission in a tab you are not looking at. It waits there, very politely,
for twenty minutes. Another one finishes and nobody notices.

Dispatch is the terminal we built to fix that. Every pane is a normal zsh shell
with your own config. On top of that, Dispatch listens to Claude Code's hooks and
tells you which session is **working**, which one **needs you**, and which one is
**done**.

## What you get

- **One queue for permission requests.** When any session wants to run a command,
  the command shows up in the sidebar with Approve and Reject. The Dock icon gets a
  badge and you get a notification.
- **A worktree per task.** Name a branch and Dispatch creates a git worktree, opens
  it in its own tab with its own colour and `PORT`, and starts Claude there. Two
  sessions no longer edit the same checkout or fight over port 3000. The worktree
  overview lists every worktree with its Claude state and PR, flags two that
  changed the same files, and checks with one click whether their commits merge
  cleanly.
- **Panes the way you want them.** Split any pane right (<kbd>⌘</kbd><kbd>D</kbd>)
  or down (<kbd>⌘</kbd><kbd>⇧</kbd><kbd>D</kbd>). Each tab's layout and sizes come
  back on the next launch.
- **Queued instructions.** Press <kbd>⌘</kbd><kbd>J</kbd> while a session is busy
  and Dispatch sends your next message as soon as it finishes.
- **Review in place.** Open a changed file as a diff against `HEAD`, select a few
  lines, and send Claude a note about exactly those lines. The editor shows change
  bars and the blame of the current line. Compare the branch to `main` like a pull
  request, or list everything a Claude session changed, its commits included.
  Stage files and commit from the sidebar, or ask Claude to write the message.
- **Past sessions, searchable.** Browse every Claude session of this repo and its
  worktrees, or of all projects, and search their prompts and replies. Read one in
  the side panel, then resume or fork it.
- **Files to Claude in one move.** Mark several files in quick open
  (<kbd>⌘</kbd><kbd>P</kbd>, then <kbd>Tab</kbd>) or the file tree and mention them
  all, paste a screenshot with <kbd>⌘</kbd><kbd>V</kbd>, or attach the uncommitted
  diff.
- **Previews.** The editor panel shows Markdown, images, CSV, PDF, audio, video and
  HTML, and reloads them when the file changes on disk.
- **Output you can scan.** Each command gets a green or red bar and its run time.
  Long output opens in a reader you can search.
- **Limits on screen.** The 5-hour and 7-day usage limits, plus each session's
  context, cost and cache time.

Dispatch does not edit your `~/.claude` files. It passes its hooks with
`--settings` only to the sessions it starts.

## Install

1. Download the `.dmg` from the [latest release](https://github.com/surajaswal29/dispatch-t/releases/latest).
2. Drag Dispatch to Applications.
3. The first time, right-click it and choose **Open**. The app is not signed with
   an Apple Developer ID yet, so a normal double-click is blocked.

You need macOS on Apple silicon, zsh (the macOS default), and Claude Code
installed as `claude`.

## Build from source

You need Node.js, Rust and the Xcode command line tools.

```sh
git clone https://github.com/surajaswal29/dispatch-t
cd dispatch-t
npm install
npm run tauri build
```

The app ends up in `src-tauri/target/release/bundle/`.

To run it with hot reload while you work on it:

```sh
npm run tauri dev
```

Tests:

```sh
node --test src/*.test.ts       # frontend helpers
cd src-tauri && cargo test      # Rust backend
```

## How it works

Dispatch is a [Tauri](https://tauri.app) app. The Rust side (`src-tauri/`) runs
one PTY per pane and handles git, files and notifications. The frontend (`src/`)
is plain TypeScript with xterm.js for the terminals and Monaco for the editor and
diffs. Past sessions are read straight from Claude Code's transcripts in
`~/.claude/projects`.

Session state comes from two small shell scripts in `scripts/`:

- `dispatch-hook.sh` runs on Claude Code's hooks and writes the pane's state
  (working, needs you, done).
- `dispatch-statusline.sh` runs as Claude's status line, saves the context and
  cost numbers, and then runs your own status line from `~/.claude/settings.json`,
  so it looks the same as outside Dispatch.

Inside Dispatch, the shell aliases `claude` to
`claude --settings scripts/claude-settings.json`, which is how those scripts get
wired in without touching your global settings. The shell setup lives in
`shell/zsh/` and loads your own dotfiles first.

The landing page is in `site/` and deploys to GitHub Pages from `main`.

## Status

This is early software that we use every day. It runs on macOS only and
supports Claude Code only. Other agent CLIs should be easy to add, because all
the session states come from `dispatch-hook.sh`, and supporting a new CLI means
teaching that script its events.

Bug reports and ideas are welcome in [issues](https://github.com/surajaswal29/dispatch-t/issues).
See [CONTRIBUTING.md](CONTRIBUTING.md) if you want to work on the code.

## License

[MIT](LICENSE)
