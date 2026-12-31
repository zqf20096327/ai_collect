<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/logo-light.png">
  <img alt="ccm — Claude Code Manager for tmux" src="assets/logo-light.png" width="380" align="left">
</picture>
<br clear="left">
<br>

[![tested](https://img.shields.io/badge/tested-Claude%20Code%20v2.1.358-brightgreen)](https://docs.anthropic.com/en/docs/claude-code)
[![license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![tmux](https://img.shields.io/badge/tmux-3.2%2B-blue)](https://github.com/tmux/tmux)

When you run [Claude Code](https://docs.anthropic.com/en/docs/claude-code) in several tmux windows, tmux's own window list does not tell you which one is working and which one has stopped to ask for permission. ccm is an **attention manager** for tmux: it shows you where to look next. While you work in one window, a ⚠ in the status bar and a desktop notification tell you that Claude is waiting in another.

Press `prefix + Tab` to open the dashboard, with the projects waiting for permission at the top. Select one and press `Enter` to go to its window. You can also register windows where Claude Code is already running.

![ccm dashboard: four projects with their Claude Code state (api-server waits for permission, recipe-blog and todo-react are busy, weather-cli is idle), and a preview of api-server's permission dialog](assets/dashboard.svg)

The right side is the preview panel, which shows the selected project's screen. It is off by default. To turn it on, press `m` and choose **Preview panel**.

## Features

- **Dashboard**: every project with its state, git branch and permission mode, in a popup or a docked pane
- **Status bar**: project states in tmux's status bar, in one of three layouts
- **Notifications**: a desktop notification when Claude needs permission or finishes
- **Messages between projects**: `ccm send` types a prompt into another project's Claude, or queues it until that Claude is free. It never types into a permission dialog
- **Snapshots**: save your windows, splits and folders, and restore them after a restart
- **Idle auto-exit**: Claude exits after 10 idle minutes to free memory, and resumes the conversation when you open the project again
- **Sidekicks**: run a second agent CLI, such as Codex, beside Claude, and see when it is waiting for you
- **Agent Teams**: works with Claude Code's [Agent Teams](https://code.claude.com/docs/en/agent-teams) in split panes

## Requirements

- tmux 3.2+
- Python 3.9+
- [TPM](https://github.com/tmux-plugins/tpm), or a manual install
- jq
- fzf
- A monospace font that draws symbols such as `●`, `⚠` and `◐` in one column. Menlo (included with macOS) and DejaVu Sans Mono are recommended; a Nerd Font is not needed. With another font, see [Symbols that look squeezed or missing](docs/diagnostics.md#symbols-that-look-squeezed-or-missing).
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) **v2.1.107+**
  (tested with v2.1.358)

## Installation

### With TPM (recommended)

Add this line to `~/.tmux.conf`, then reload tmux and press `prefix + I`:

```tmux
set -g @plugin 'yohasebe/tmux-ccm'
```

Compatible plugin managers such as [tpack](https://github.com/tmuxpack/tpack) work too.

### Manual

```bash
git clone https://github.com/yohasebe/tmux-ccm.git ~/.tmux/plugins/tmux-ccm
```

Add this line to `~/.tmux.conf`:

```tmux
source-file ~/.tmux/plugins/tmux-ccm/ccm.tmux.conf
```

### Add to PATH

The `ccm` command is in the plugin directory. Add it to your PATH in `.zshrc` or `.bashrc`:

```bash
export PATH="$HOME/.tmux/plugins/tmux-ccm:$PATH"
```

For Zsh completion, add this before `compinit`:

```bash
fpath=($HOME/.tmux/plugins/tmux-ccm/completions $fpath)
```

## What ccm Changes in tmux

Loading ccm changes how tmux behaves. With TPM, the line that loads ccm is the `run` line.

| Change | To avoid it |
|---|---|
| Adds lines to the status bar and shows your projects in place of tmux's window list | Use `set -g @ccm-status-line 0` to keep the list and add a single icon |
| Binds `prefix + Tab` to the dashboard | Choose another key with `@ccm-key-dashboard` before the line that loads ccm |
| Binds `prefix + w` to tmux's session tree | Bind it again after the line that loads ccm |
| Replaces the binding for a left click on the status bar. In mode 0, clicking the icon opens the dashboard if tmux's mouse support is on | Bind it again with `bind-key -n MouseDown1Status …` after the line that loads ccm |
| Lowers `status-interval` to 5 seconds if it is longer | Before the line that loads ccm, give your current interval: for 15 seconds, `set-environment -g CCM_STATUS_INTERVAL 15` |
| Sets the environment variable `CLAUDE_CODE_NO_FLICKER=1`, which reduces flicker in Claude Code | Put `set-environment -gu CLAUDE_CODE_NO_FLICKER` after the line that loads ccm |

ccm also adds [hooks](#claude-code-hooks-recommended) to `~/.claude/settings.json`, which tell it Claude's state. [Uninstall](#uninstall) describes how to remove ccm.

## First-Time Setup

1. If you have not used Claude Code before, run `claude` once and sign in.
2. Run the setup wizard. It installs the hooks and sets up auto-restore and the status bar.

   ```bash
   ccm init
   ```

3. Inside tmux, press `prefix + Tab` to open the dashboard.
4. Press `a` and enter the project's directory and a name. ccm opens a window for it and starts Claude Code.

To register a window where Claude Code is already running, press `g`. The window is then renamed to its state icon and project name. To add a project from a shell, use `ccm add ~/code/my-project`.

The [user guide](docs/guide.md#getting-started) walks through these steps in more detail.

## Usage

This is how you get to the permission dialog when Claude asks for permission in the `api-server` window:

![From a waiting project to its dialog: the status bar marks api-server, a notification names it, the dashboard lists it first, and selecting it and pressing Enter opens its window with the permission dialog](assets/attention.svg)

### Keybindings

| Key | Action | Default |
|-----|--------|---------|
| `prefix + Tab` | Open or close the dashboard | On |
| `prefix + T` | Open the tree view | Off |
| `prefix + C` | Open the menu | Off |

The tree view and the menu also open from the dashboard with `t` and `m`.

```tmux
set -g @ccm-key-dashboard "Tab"            # another key for the dashboard
set -g @ccm-key-tree "T"                   # turn on the tree view key
set -g @ccm-key-menu "C"                   # turn on the menu key
set -g @ccm-key-search "/"                 # open the dashboard ready to search
set -g @ccm-key-dashboard-noprefix "F1"    # open the dashboard without the prefix
```

> [!IMPORTANT]
> Put `@ccm-key-*`, `@ccm-pane-labels` and `@ccm-auto-restore` in `~/.tmux.conf` **before** the line that loads ccm (the `source-file` line, or TPM's `run` line). After it, they have no effect. The other options can go anywhere.

### Dashboard Controls

| Key | Action |
|-----|--------|
| `↑↓` / `jk` | Select a project |
| `Enter` | Open the project |
| `/` | Search |
| `p` | Preview the project's screen (`c` copies it) |
| `a` / `g` | Add a project / register an existing window |
| `n` / `r` | Rename / remove |
| `s` | Save a snapshot |
| `x` | Exit Claude in every project, keeping the windows |
| `u` | Review undelivered messages |
| `t` | Tree view |
| `m` / `?` | Menu of all actions and settings |
| `q` / `Esc` | Close |

The [guide](docs/guide.md#the-dashboard) covers the remaining keys and how to dock the dashboard.

### Status Icons

![How a project moves between states: SHELL, IDLE, BUSY and PERMIT, with what moves it from one to the next](assets/states.svg)

| Icon | State | Meaning |
|------|-------|---------|
| ⚠ | PERMIT | Claude is waiting for your permission or answer |
| ◉ | BUSY | Claude is working |
| ● | IDLE | Claude is waiting for your next prompt |
| ■ | SHELL | Claude is not running |
| ○ | DOWN | The window is not available |
| ⊘ | IGNORED | Every Claude in the window is hidden from ccm |

These marks can appear next to a state:

| Mark | Meaning |
|------|---------|
| `* 5s` | Claude finished 5 seconds ago (shown for 30 seconds) |
| `(bg)` | Claude is idle, but background work it started is still running |
| `[2]` | The window has 2 panes |
| `⊘` | The window has a pane hidden from ccm |
| `▸ codex` | A sidekick is in the window. A yellow `⚠` after the name means it is waiting for you |

### CLI Commands

```
ccm add <dir> [name]              Add a project: open a window and start Claude
ccm register <window> [name]      Register an existing window
ccm attach <name|number>          Open a project
ccm status                        Show every project's state, mode, branch and ports
ccm capture <name>                Print a project's screen
ccm send <name> <message>         Send a prompt to another project's Claude
ccm exit <name>                   Exit Claude and keep the window
ccm stop <name>|--all             Close a project's window, or all of them
ccm snapshot save|list|delete     Manage snapshots
ccm start <snapshot>              Restore a snapshot
ccm prepare-logout                Save and protect your windows before logging out
ccm doctor                        Check for problems
```

See the [command reference](docs/guide.md#command-reference) for every command and its short form.

### Status Bar

```tmux
set -g @ccm-status-line 2     # default
```

| Value | What it shows |
|-------|---------------|
| `0` | One icon for the most urgent state, added to your own status bar |
| `1` | Projects in place of tmux's window list |
| `2` | Projects on their own lines below the main bar, with branches and ports |

![The status bar in modes 0, 1 and 2 with the same four projects](assets/statusbar.svg)

Modes 1 and 2 hide tmux's window list, so windows that ccm does not manage are not shown. Use mode 0 if you also do ordinary tmux work in the same session. See [Status Bar Modes](docs/guide.md#status-bar-modes) for colors and layout options.

### Desktop Notifications

By default, ccm notifies you when Claude needs permission and when it finishes. Set `@ccm-notify` to `permit`, `completed`, `all` or `off` to change this.

On macOS, install `terminal-notifier`. A new notification then replaces the previous one from the same project instead of piling up in Notification Center:

```bash
brew install terminal-notifier
```

See [Desktop notifications](docs/guide.md#desktop-notifications) for sounds, permissions and Linux.

### Snapshots

ccm saves your windows to `_autosave` every 2 minutes. To log out or restart safely:

```bash
ccm prepare-logout      # before logging out: save and protect _autosave
ccm start _autosave     # afterwards: bring the windows back
```

Claude resumes its conversation when you open each window. To restore automatically when tmux starts, set `@ccm-auto-restore` to `on`. See [Snapshots](docs/guide.md#snapshots) for named snapshots and what is restored.

### Main Settings

| Option | Default | Effect |
|--------|---------|--------|
| `@ccm-status-line` | `2` | Status bar mode |
| `@ccm-notify` | `permit,completed` | When to send notifications |
| `@ccm-idle-timeout` | `10` | Minutes before an idle Claude exits (`0` = never) |
| `@ccm-auto-start` | `on` | Start Claude when you open a project where it is not running |
| `@ccm-auto-restore` | `off` | Restore `_autosave` when tmux starts |
| `@ccm-preview` | `off` | Show the selected project's screen in the dashboard |
| `@ccm-dashboard-dock` | `off` | Dock the dashboard at the `top` or `bottom` of the window |
| `@ccm-bg-section` | `off` | List Claude Code's background sessions (`always`) |

Set them in `~/.tmux.conf` with `set -g`, or change them from the dashboard menu (`m`).

### Claude Code Hooks (Recommended)

ccm reads Claude's state from Claude Code hooks. They are installed when the plugin loads. To install or remove them yourself:

```bash
ccm setup-hooks
ccm remove-hooks
```

ccm edits only its own entries in `~/.claude/settings.json`. Without hooks it still works, but it reads the state from the screen and the session log, which is less accurate. The dashboard shows `Hooks: ON` or `Hooks: OFF` at the bottom. See [State Detection](docs/guide.md#state-detection).

### Make Claude Code Aware of Other Projects

```bash
ccm setup-claude-md     # add a ccm section to ~/.claude/CLAUDE.md
ccm remove-claude-md    # remove it
```

The section tells every Claude Code session how to look at your other projects (`ccm list`, `ccm status`, `ccm capture`) and how to send them prompts with `ccm send`. **With `ccm send`, a session can type into another project's Claude**, so read the text before you agree: the command shows it and asks before writing.

## Uninstall

> [!IMPORTANT]
> Do step 1 first, while ccm is still installed. The commands that undo ccm's changes to Claude Code are removed together with the plugin.

1. Detach ccm from Claude Code:
   ```bash
   ccm remove-hooks
   ccm remove-claude-md
   # Only if you installed hooks for a sidekick:
   ccm remove-sidekick-hooks kimi
   ccm remove-sidekick-hooks grok
   ccm remove-sidekick-hooks codex
   ```

2. Delete the ccm line from `~/.tmux.conf`:
   ```tmux
   set -g @plugin 'yohasebe/tmux-ccm'
   # or: source-file ~/.tmux/plugins/tmux-ccm/ccm.tmux.conf
   ```

3. Restart the tmux server when convenient. Until then, ccm's status lines and keys stay in the running server.

4. Delete ccm's files:
   ```bash
   rm -rf "${TMPDIR:-/tmp}/ccm-$(id -u)"   # temporary files
   rm -rf ~/.local/share/ccm               # data, including your snapshots
   ```

## Documentation

- [User guide](docs/guide.md): setup, everyday use and troubleshooting
- [Diagnostics reference](docs/diagnostics.md): how detection works, environment variables and logs
- [日本語版 README](README.ja.md) / [ユーザーガイド](docs/guide.ja.md)

## License

MIT
