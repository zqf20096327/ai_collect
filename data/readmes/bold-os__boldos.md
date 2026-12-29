<p align="center"><img src="assets/icon/appicon.svg" alt="BoldOS" width="96"></p>

# BoldOS

**macOS was not built for your agents.** It was built for a person who sits in front of it. Leave it alone and it goes to
sleep. Change a setting from a script, and you never really know if it worked.

BoldOS gets a spare Mac ready for agents: a Mac mini, or the old MacBook in your drawer. It is not an operating system. It
installs on top of macOS, and nothing gets erased. Keep the MacBook's lid open: BoldOS does not support a closed lid, and
a closed MacBook normally goes to sleep.

> **This is alpha software, and things will break.** Do not put it on your only Mac, or on the Mac you need tomorrow.

<p align="center"><img src="assets/demo.gif" alt="A terminal: Ollama is killed and answers again after 1.57 seconds. An agent asks to change the SSH login and a person says no. boldos verify reads the power settings back." width="760"></p>

- **It keeps the Mac awake and reachable**, and starts its services again after a restart.
- **It keeps your things running.** Local models with Ollama, and any command of yours, such as an agent
  (`boldos keep`).
- **It checks.** Scripts like to say "done". `boldos verify` reads each setting back and shows what is really there. If a
  change fails its check, the old setting comes back. If an update fails its checks, the old version comes back.
- **You decide the risky things.** An agent can run BoldOS, but it cannot approve its own risky change unless you let it.
  You see the action before you say yes.
- **It acts before the Mac hangs.** When memory and swap are full, the lifeboat stops a large process, and writes down which
  one and why. It can be one of yours.

## Install

You need Apple silicon, macOS 26 or later, and 15 GB of free disk.

**Yourself:** download the signed package from [boldos.co](https://boldos.co) and open it. Then run
`sudo boldos approval passphrase set` in Terminal, open BoldOS from Applications and follow the setup page.

**With your agent:** open Claude Code, Codex or another coding agent on the spare Mac and paste this:

```text
Set up BoldOS on this Mac. Read https://boldos.co/install.md and follow it. Ask me each question first.
```

You type the one `sudo` line yourself. The agent does not need your password.

**What it changes:** you pick a preset at setup: `server` (a Mac for your agents only), `shared` (you use it too) or
`personal`. With `server` or `shared`, sleep goes off (a MacBook: on mains power, with the lid open) and Remote Login (SSH) goes on. BoldOS adds
background services and hidden system accounts. You see the plan before any setting changes. FileVault is your choice: BoldOS records it, and never
turns it on or off. With FileVault on, the Mac waits for you to unlock it after a restart.

**To remove it:** `sudo boldos uninstall`. It puts back the settings that it changed, and keeps app data and logs.

BoldOS has no analytics. Once a day it asks boldos.co for updates, so that server sees your IP address.

## Status

Each line names what stands behind it: a command, a test, or a run with its date.

| Part | State | What stands behind it |
|---|---|---|
| Install | A signed, notarized `.pkg` for Apple silicon. It refuses an Intel Mac. | `pkgutil --check-signature <pkg>`; `tests/pkg-scripts.sh` |
| macOS | macOS 26 is the floor. It was tested in VMs. Nearly every other run was on macOS 27. | `scripts/release/check-min-macos.sh` checks each program |
| Presets | **Shared** and **personal** each run on a real Mac. **Server** was set up on one real Mac for a test, and runs in macOS VMs. | `boldos status` names the preset; read on two Macs, 2026-12-24. Server: `boldos verify` passed on a real Mac, also after a restart, 2026-12-26 |
| Supervisor, resource guard, lifeboat | Built, and run on the test Mac with stress runs. | `docs/parts/guard.md`, `docs/parts/lifeboat.md`; `boldos/tests/integration.sh` |
| Updates | From a signed feed, with a soak and an automatic rollback. | `scripts/release/prove.mts` on release 0.1.95, 2026-12-24: the update, the rollback and the kills passed; its step for a new install did not run. On the code after it, 2026-12-24: a VM killed during an apply (once) and during an app upgrade (three times) |
| Apps | Ollama installs. The catalogue also names Mes (not open source, needs its own licence) and the models built into macOS (`preowned`): they do not install from the public package yet. No containers. | `boldos app` |
| Your own command | `boldos keep add <name> -- <command>` keeps an agent or a script running in your login session. | `docs/parts/keep.md`; tests in `keep.rs`; a run in a macOS 27.3 VM, 2026-12-24 |
| Plugins | Commands from other sources that run as you. No store. | `boldos plugin`; `docs/parts/plugins.md` |
| Dashboard | On loopback only. Setup ran in Safari in a VM. Not tested in a real browser on a real Mac. | `crates/bold-web/tests/e2e.rs`; runs in a macOS 27.3 and a macOS 26.6 VM, 2026-12-26 |
| Agent tools | Needs and preferences, the key vault, the disk report, `room`, `slot`, simulators. | `boldos --help`; each part page says what is not verified |
| Why it restarted | `boldos status` names the last restart, its cause and the services that are down. | tests in `restart.rs`; VM runs, 2026-12-24: a restart by a person, a macOS update from 27.2 to 27.3.1, a killed VM, a planted panic file |
| FileVault | The Mac stops before the login. BoldOS's services work after the unlock. | a VM unlocked over SSH, 2026-12-24. Not run: the unlock at the screen, a fully encrypted disk |
| Install by an agent | An agent can install BoldOS with the text of `boldos skill door-b`, and a person who runs one line. | one run in a macOS 27.3 VM with 0.4.2, 2026-12-26: it installed. The person needed a second line, because a key pressed during the install answered the question. That is corrected, and has not run again |
| A browser for one job | `boldos browser run -- <command>` gives the command a headless browser with an empty profile and removes it after. | `docs/parts/browser.md`; one run with Chrome for Testing 159 in a macOS 27.3 VM, 2026-12-26 |
| Not run | A real power cut. A killed VM is not the same. | |
| Not built | BoldOS Cloud's side on the Mac. Containers. Intel support. | |

Each part page in `docs/parts/` ends with its own "Limits and not verified" list.

## The commands an owner uses

```sh
boldos status                 # the state of this Mac
boldos verify                 # check every claim now; a red line is a real fault
boldos plan                   # what BoldOS would change
boldos apply --plan <id>      # make the change; a failed check puts the old state back
boldos dashboard link         # a sign-in link for the dashboard
boldos events --summary       # what happened
boldos app                    # the app catalogue; then: boldos app install <id>
boldos needs                  # what this Mac is for, and who provides each thing
boldos update                 # is there a new release; then: boldos update apply
sudo boldos approval ok <id>  # read a change that waits for you, then approve it
boldos keep add <name> -- <command>   # keep a command of yours running
```

`boldos --help` lists every local command. `boldos schema verbs` lists every verb.

## Build from source

```sh
cargo build --release --offline --locked      # the workspace
sh scripts/ci.sh                              # all checks; must end with "ci: all steps passed"
scripts/sup/install-boldos.sh                 # optional: s6 and the supervisor, installed in ~/.local/share/boldos
```

You need [rustup](https://rustup.rs) (it fetches the pinned Rust version once), Xcode and Node 24. The Command Line Tools are
enough to build, but the Swift tests need the full Xcode. Without Node or `shellcheck`, the checks leave some steps out and say
so. The build itself needs no network: s6 (`vendor/s6/`) and the Rust crates (`vendor/boldos-crates/`) are vendored.

## Read next

| You are | Read |
|---|---|
| An owner | [docs/use.md](docs/use.md), then [docs/hardware.md](docs/hardware.md) |
| Asking who can reach the Mac, or reporting a security fault | [SECURITY.md](SECURITY.md) |
| An AI agent on a BoldOS Mac | `boldos skill` ([share/skill/boldos/SKILL.md](share/skill/boldos/SKILL.md)) |
| Writing a script or a client | [docs/contract.md](docs/contract.md), [docs/schemas/](docs/schemas) |
| Working on the code | [docs/architecture.md](docs/architecture.md) (the map), then the part page in [docs/parts/](docs/parts), and [docs/rust-quality.md](docs/rust-quality.md) |

Some comments and pages name `docs/decisions.md`, `docs/roadmap.md`, `docs/plans/`, `docs/history/` or
`docs/app-move-vm-test.md`. Those are design notes that are not published. You do not need them to use or change BoldOS.

## Help and faults

[Open an issue](https://github.com/bold-os/boldos/issues/new/choose): the version (`boldos status`), your Mac and macOS, what you
ran and what you saw. A security fault goes another way: [SECURITY.md](SECURITY.md). Outside code is not accepted yet:
[CONTRIBUTING.md](CONTRIBUTING.md).

## License

BoldOS is licensed under the **GNU Affero General Public License v3.0 only** ([LICENSE](LICENSE)).
Third-party components keep their own licenses ([NOTICE](NOTICE)).

The owner may also offer BoldOS under other licenses. So a contribution needs a signed agreement
([CLA.md](CLA.md)); you keep your copyright.
