# opencode-hop

An unofficial [opencode](https://github.com/anomalyco/opencode) build that runs on a local key service
called [Gretong](https://github.com/TkgJamuKeliling/gretong). The first run installs and starts it for
you, so you do not bring your own account and you do not set anything up by hand. It also adds reply
and code styles, and a token saver for shell output, on top of the usual opencode TUI.

All credit for the editor, the TUI and the whole foundation goes to the opencode project —
<https://github.com/anomalyco/opencode>. This is a build on top of it, not a fork of its authors.
See [NOTICE](NOTICE).

<img src="media/demo-hop.gif" width="360" alt="opencode-hop: the startup screen, then a turn running on a Gretong model">

## What it does

### [Gretong](https://github.com/TkgJamuKeliling/gretong), the local key service

- You run `opencode-hop` and get the usual opencode TUI, with your own settings and folders.
- Before the chat opens it looks for the
  [Gretong](https://github.com/TkgJamuKeliling/gretong) binary — `GRETONG_BIN_DIR`, then
  `~/.local/bin`, then your `PATH`. When it is missing it downloads the latest release, checks
  `SHA256SUMS`, installs it, and runs `gretong start --port`. The screen says
  "Installing Gretong…" while that happens, and offers `r` to retry or `q` to quit if it fails.
- It talks to the service over loopback, so there is no key to paste. The service's `/v1/models`
  list only offers `@grt/*` names, and those appear in the model picker at zero cost. A service that
  is not answering gives an empty list instead of a stale one.
- The service URL defaults to `http://127.0.0.1:20218/v1`. `/connect` lists Gretong at the top while
  the service is up and takes one field, the URL; it is saved to
  `~/.config/opencode/gretong.json` for every project. `GRETONG_URL` overrides it.
- If the service is already listening on a different port, the gate stops it and starts it on the
  right one. `opencode-hop doctor` checks the binary, the port, the service and the model list.

### Extra tools

- **Reply and code styles.** `/settings` turns on [Caveman](https://github.com/JuliusBrussee/caveman)
  (terse replies, filler stripped) and [Ponytail](https://github.com/DietrichGebert/ponytail) (the
  smallest change that fully solves the task), each with a level. Both are off by default and change
  the style only.
- **Token saver ([RTK](https://github.com/rtk-ai/rtk)).** `/settings` can shrink shell output with the
  RTK filters before the model reads it, and can tell the agent to run commands through rtk. Both are off
  by default and cut tokens on long command output.
- **Vibe mode.** `/vibe` turns the current session into a director (in the spirit of omp's `/vibe`):
  it stops editing or running commands itself, hands each workstream to a persistent worker session
  (`vibe_spawn` with a `fast` or `good` flavor), steers workers with `vibe_send`, waits only when
  blocked (`vibe_wait`), and verifies every result by reading files. Finished turns are delivered
  back to the director automatically. `/vibe` again leaves the mode and terminates the workers. It
  ships as a plugin the installer puts in `~/.config/opencode/plugins/vibe/` — see
  [`plugin/vibe`](plugin/vibe/README.md).
- While a [Gretong](https://github.com/TkgJamuKeliling/gretong) model is selected these four switches are forced off and their
  `/settings` rows are disabled.

### Setup

- Nothing is asked of you: no sign-up page, no key to paste. The one thing it fetches is the
  [Gretong](https://github.com/TkgJamuKeliling/gretong) binary, downloaded on the first run if it is
  not already installed. If it cannot be installed or started, the startup screen says so instead of
  opening a chat that cannot answer.

## Install

### Automatic (recommended)

macOS and Linux:

```bash
curl -fsSL https://github.com/TkgJamuKeliling/opencode-hop/releases/latest/download/install.sh | sh
```

If `curl` is not installed, use `wget`:

```bash
wget -qO- https://github.com/TkgJamuKeliling/opencode-hop/releases/latest/download/install.sh | sh
```

Windows (PowerShell), one line — paste all of it at once:

```powershell
$p="$env:TEMP\opencode-hop-install.cmd"; Invoke-WebRequest -UseBasicParsing -Uri "https://github.com/TkgJamuKeliling/opencode-hop/releases/latest/download/install.cmd" -OutFile $p; Unblock-File $p; & $p
```

Keep it on one line: a PowerShell console can drop the first line of a multi-line paste, and then
`$p` is empty and everything after it fails. The installer ends with `Press any key to continue` —
press a key, it is not stuck.

The installer picks the file for your machine, checks it, installs it to `~/.local/bin` (Windows:
`%USERPROFILE%\bin`), puts that folder on your `PATH`, and prints the version. Run the same command
again later to upgrade.

Want to look first? Add `--check` to see what it would do, or `--dry-run` to see the plan. On
Windows that means appending it to the end of the line, `& $p --check`. To pin a release:
`... | sh -s -- --tag v2.6.7` (Windows: `& $p --tag v2.6.7`).

### By hand

1. **Download** the file for your machine from the
   [latest release](https://github.com/TkgJamuKeliling/opencode-hop/releases/latest), plus
   `SHA256SUMS`:

   | File | Machine |
   |---|---|
   | `opencode-hop-darwin-arm64` | macOS, Apple Silicon |
   | `opencode-hop-darwin-x64` | macOS, Intel |
   | `opencode-hop-linux-x64` | Linux, x86_64 |
   | `opencode-hop-linux-arm64` | Linux, ARM64 |
   | `opencode-hop-windows-x64.exe` | Windows, x86_64 |
   | `opencode-hop-windows-arm64.exe` | Windows, ARM64 |

2. **Verify it** (optional, but it tells you the download finished):

   ```bash
   cd ~/Downloads
   shasum -a 256 -c SHA256SUMS --ignore-missing     # Linux: sha256sum -c SHA256SUMS
   ```

3. **Install it**:

   ```bash
   mkdir -p ~/.local/bin
   mv ~/Downloads/opencode-hop-darwin-arm64 ~/.local/bin/opencode-hop
   chmod +x ~/.local/bin/opencode-hop
   ```

   macOS may block the first start, because the file is not signed with a paid Apple certificate.
   Clear the flag once:

   ```bash
   xattr -dr com.apple.quarantine ~/.local/bin/opencode-hop
   ```

   Or try to open it, then use **System Settings → Privacy & Security → Open Anyway**. Windows:

   ```powershell
   New-Item -ItemType Directory -Force "$env:USERPROFILE\bin" | Out-Null
   Move-Item "$env:USERPROFILE\Downloads\opencode-hop-windows-x64.exe" "$env:USERPROFILE\bin\opencode-hop.exe"
   Unblock-File "$env:USERPROFILE\bin\opencode-hop.exe"
   ```

4. **Make it callable** (once):

   ```bash
   echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc   # macOS
   echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc  # Linux
   source ~/.zshrc      # or ~/.bashrc
   ```

   Windows: `setx PATH "$env:USERPROFILE\bin;$env:Path"`, then open a new terminal.

5. **Run it**:

   ```bash
   opencode-hop
   ```

## Using it

```bash
opencode-hop                                   # the TUI
opencode-hop run "explain what this repository does"   # one-shot, no TUI
opencode-hop service restart                   # after replacing the binary with a newer build
opencode-hop doctor                            # check the Gretong binary, port, service and models
```

Inside the TUI, `/connect` changes the [Gretong](https://github.com/TkgJamuKeliling/gretong) URL,
`/settings` holds the prompt modes and the RTK switches, and `/vibe` toggles director mode.

Later starts skip the startup screen and open the TUI straight away, as long as
[Gretong](https://github.com/TkgJamuKeliling/gretong) is installed and starts.

## Upgrading from an older build

The first start after the upgrade hands the keys from the old pool to
[Gretong](https://github.com/TkgJamuKeliling/gretong) through `~/.gretong/handoff/`, waits for the
service to take them, then cleans up once: it removes `tjk-pool.txt` with its state files,
`~/.config/opencode/harvest/`, `~/.opencode-registrar`, `tjk-warp/`, `tjk-hop-warp/` and
`logical-models.json`, and edits `opencode.json` and `cli.json` to drop models that are not
`@grt/*`, combos, and `model`/agent entries left on the old providers. A marker file in
`~/.config/opencode` keeps this one-shot. If [Gretong](https://github.com/TkgJamuKeliling/gretong) does not take the keys in time,
nothing is deleted and the next start tries again.

## Where things live

```
~/.config/opencode/gretong.json     the Gretong URL that /connect saves (all projects)
~/.local/bin/gretong                the Gretong binary, when hop installed it
~/.gretong/                         Gretong's own home (GRETONG_HOME overrides it)
~/.gretong/gretong.pid              the running service's pid
~/.gretong/store/                   the service's store and config
~/.gretong/handoff/                 keys handed over from older builds, then removed
~/.config/opencode/plugins/vibe/    the vibe director plugin (installed by the installer)
```

After upgrading the binary, run `opencode-hop service restart` once: a running process keeps the
code it already loaded.

To remove everything: stop the service with `gretong stop`, then delete `~/.local/bin/opencode-hop`,
`~/.local/bin/gretong`, `~/.gretong` and `~/.config/opencode/gretong.json`.

## Credits

Some of what is above comes from other projects rather than being original work:

- **Caveman** — reply style, from [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman),
  carried here through [decolua/9router](https://github.com/decolua/9router).
- **Ponytail** — code style, from [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail),
  carried here through [decolua/9router](https://github.com/decolua/9router).
- **RTK** — output compression, from [rtk-ai/rtk](https://github.com/rtk-ai/rtk), carried here through
  [decolua/9router](https://github.com/decolua/9router).

## License

MIT, inherited from the [upstream project](https://github.com/anomalyco/opencode). `LICENSE` must
travel with any binary taken from here. `NOTICE` lists third-party components and the
non-affiliation statement.
