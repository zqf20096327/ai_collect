# telltop

A system monitor for Linux that says what your programs are, in plain language.

Other monitors list hundreds of processes called `node`, `python3` or `chrome`. telltop groups them into the programs you
know, says what each one does, how much it weighs and what you lose by closing it.

![telltop: on top, a card each for the CPU, the graphics card, the memory, and the disk with the network. They have graphs, temperatures, what is left in the battery, and the names of the programs that keep the CPU and the network busy. Below them, a list of programs with a plain explanation, memory, CPU and weight in words, and beside it the detail of the selected one: what you lose by closing it, how much of it is in swap, its share of the graphics card, what is inside and its processes](docs/list.png)

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/victornoleto/telltop/main/install.sh | sh
```

It downloads the latest release, checks it and puts one file in `~/.local/bin`, without root. From then on telltop
[updates itself](#updates), if you want. It works on any Linux with cgroup v2, which is every current distribution with
systemd, on x86_64 and ARM64. What each version brought is in the [changelog](CHANGELOG.md).

There is a package for some distributions too. On ARM64, write `aarch64` where these say `x86_64`:

```sh
# Debian, Ubuntu and what is based on them
curl -fLO https://github.com/victornoleto/telltop/releases/latest/download/telltop-linux-x86_64.deb
sudo apt install ./telltop-linux-x86_64.deb

# Fedora
sudo dnf install https://github.com/victornoleto/telltop/releases/latest/download/telltop-linux-x86_64.rpm

# Arch Linux and what is based on it
curl -fLO https://github.com/victornoleto/telltop/releases/latest/download/telltop-linux-x86_64.pkg.tar.zst
sudo pacman -U telltop-linux-x86_64.pkg.tar.zst
```

With Rust 1.94 or newer you can build it instead:

```sh
cargo install --locked telltop
```

Then start it:

```sh
telltop
```

The first start asks for your language and which AI to use, if any.

## What it does

- **Says how the machine is doing.** How busy, how full and how hot it is, and what is left in the battery. When something
  holds it back, the card about it says so in words: `Low on memory`, `Slow disk`, `CPU is full` or `CPU slowed by heat`.
- **Says who keeps it busy.** A download, a copy, a game: while the CPU, the graphics card, a disk or the network is busy,
  its card names the program behind it. Without root.
- **Programs, not processes.** Thirty Chrome processes are one line. Open it to see what is inside: tabs, extensions,
  helpers, the folder of each session of a terminal program, and every process with its PID. What weighs almost nothing
  shares one row.
- **Honest memory.** Shared memory is counted once, and what sits in swap is counted too, so a number is what closing the
  program would give back.
- **Since when, and opened where.** How long a program has been running, the terminal or editor you opened it in, and what
  has been waiting for you in a terminal for hours.
- **Finds who is on a port.** Press `/` and type `:3000` to see what holds that port, or only `:` for everything that
  listens. Services and containers too, without root.
- **Explained without AI.** It knows more than 450 common programs: what each one is, and what you lose by closing it.
- **Explained by AI, if you want.** For all the others, such as extensions and your own services. Works with Claude Code,
  Codex CLI, the Claude API, OpenRouter, OpenAI or a local Ollama. It is off until you choose one, and
  `telltop --show-prompt` prints [exactly what would be sent](#what-is-sent).
- **Closes programs safely.** It says what you lose, asks first, and refuses what would take your session down.
- **Three languages.** English, português and español, for the screen and for the explanations.
- **Light.** 8 MB of memory and 0.9% of one CPU thread, with 550 processes and a refresh every 2 seconds. It takes 1.5%
  while it looks for who uses the network.

From 150 columns on, the detail of the selected program stays beside the list, as above. On a smaller terminal, or to pick
one of its processes, press `Enter`:

![The detail of Claude Code: what it is, what is lost by closing it, that it has been running for 6 hours and was opened in VS Code and in a terminal, its ports, how fast it uses the disk and the network, its sessions by folder, one of them unused for 5 hours, and its processes](docs/detail.png)

With an AI, press `a` to ask what would make a difference:

![A diagnosis: the machine is fine, VS Code weighs the most, and restarting it would free memory](docs/diagnosis.png)

## Keys

| Key | |
| --- | --- |
| `↑` `↓` | move, also with the mouse wheel |
| `Enter` | open the program, or show the light ones |
| `a` | ask the AI how the machine is doing |
| `k` | close the program, or the process picked inside it |
| `/` | filter by name, explanation or port, as in `:3000` |
| `m` `c` | sort by memory or CPU, and again to reverse it. A click on the name of any column does the same |
| `Esc` | go back, or open the menu |
| `?` | help |
| `q` | quit |

There are three more ways to use it:

```sh
telltop --once          # print the list and exit
telltop --show-prompt   # print exactly what would be sent to the AI, without sending it
telltop --update        # install the newest version, if this is not it
```

## Options

`Esc` opens the menu, and the options are its first item. `←` `→` change a value and show it at once, `Enter` saves and
closes, `Esc` brings back what you had.

![The menu, with the telltop logo over the faded screen, and the items options, help and quit](docs/menu.png)

![The options over the list: theme, language, refresh, provider, model and what to do about a new version](docs/options.png)

There are eight themes. Row by row, these are `dracula` and `nord`, `gruvbox` and `tokyo-night`, `mono` and `paper`. The
other two are `telltop`, the one in most pictures here, and `terminal`, which uses the colours of your terminal.

![Six screens, one for each theme](docs/themes.png)

No theme says anything by colour alone, and every step of a graph is also lighter or darker than the one before.

If the options say that your terminal does not announce exact colours, and you know that it has them, start telltop with
`COLORTERM=truecolor`. That happens over SSH, which does not pass it on.

## Updates

Once a day, when you open it, telltop asks GitHub which version is the newest. It asks you about each new version once:
`Enter` installs it, `Esc` leaves things as they are. It downloads the release, checks it and puts it in the place of the
old one, in one step. Then it can start again as the new version.

To look at any other time, press `u` in the options or run `telltop --update`. The options can also make it install new
versions by itself, or never look.

A telltop that came from `cargo` or from a package does not touch its own file. It tells you about the new version, and
the commands that [installed it](#install) also update it.

## Configuration

The options are saved in `~/.config/telltop/config.toml`. You can edit it too, and your comments stay:

```toml
language = "en"      # en, pt-BR or es
theme = "telltop"
refresh_ms = 2000
update = "tell"      # about a new version: tell, install or off

[ai]
provider = "openrouter"
model = "anthropic/claude-haiku-5.5"

# Your own list of models for the options, instead of the one that comes with telltop.
[providers.openrouter]
models = ["anthropic/claude-haiku-5.5", "qwen/qwen4-35b-a3b"]
```

With any other `language`, such as `fr`, the AI explains every program in that language, and the screen is in English.

| `provider` | Uses | Needs | Models it comes with |
| --- | --- | --- | --- |
| `off` | the programs that telltop knows and the names on your machine | nothing | |
| `claude-cli` | the `claude` command | being signed in to it | Claude Haiku 5.5, Sonnet 5.6, Opus 5.6, Fable 5.2 |
| `codex-cli` | the `codex` command | being signed in to it | GPT-6 Luna, GPT-6.1 Terra, GPT-6.2 Sol, GPT-6.3 Astra |
| `anthropic` | Claude API | `ANTHROPIC_API_KEY`, or a login with the [`ant` CLI](https://platform.claude.com/docs/en/cli-sdks-libraries/cli/quickstart) | the same as `claude-cli` |
| `openrouter` | OpenRouter | `OPENROUTER_API_KEY` | six, from Anthropic, OpenAI, Google and Qwen |
| `openai` | OpenAI API | `OPENAI_API_KEY` | the same as `codex-cli` |
| `ollama` | models on your machine | Ollama, with the model pulled | Qwen 3.5 and Gemma 4, small sizes |
| `custom` | any server with the chat completions format | `base_url` and `models` | |

The first model of each list is a small one, which is enough for this: explaining a program is an easy task. Which models
you can use depends on your account.

Every provider takes `models`, `base_url` and `api_key_env`, the name of the variable that holds the key and never the key
itself. A server of your own looks like this:

```toml
[ai]
provider = "custom"

[providers.custom]
base_url = "https://ai.example.org/v1"
models = ["some-model"]
api_key_env = "EXAMPLE_API_KEY"
```

The two command line providers run a tool that you installed, under your own account, limits and terms of use: check that
those terms allow it. An API key is the safe choice.

Explanations are kept in `~/.cache/telltop/apps.json`, so each program is asked about once. Those that telltop already
knows are not asked about at all.

### What is sent

To the AI, when you chose one: names of programs, services, container images, extensions and scripts, the path of programs installed by the system, and,
for a diagnosis, how much the machine and each program use of memory, CPU, network, disk and graphics card, how long the
machine waits for them or is slowed by heat, and for how long each program has been running and has been unused. **Never**
command line arguments, environment variables, the folders that programs work in, their ports, the addresses they connect
to, where you opened them, container names, window titles or your user, home folder and machine names.
`telltop --show-prompt` prints all of it.

A script is known by the name of its package, file or folder, so the name of a project can be sent when it is running on
its own.

To GitHub, once a day: the question which version is the newest, without a word about you, your computer or the version
that you have. As with any page you open, GitHub sees the address you come from. `update = "off"` stops it.

## Safety

- The AI only writes text. It cannot close anything: `k` always asks you first.
- The desktop session, system processes and whatever telltop runs inside of cannot be closed from it.
- Services, containers and other users' processes are not touched: telltop shows the command for you to run.
- Closing asks politely first. Forcing is offered only when a program is still running after 5 seconds.

## Limits

- Linux only.
- Browser tabs have no title outside the browser, so they are counted and not named.
- Ports, and who uses the network, are known for TCP only, and take the `ss` command, which current distributions come
  with. Calls and much of the video in a browser go another way. Then the speed shows and nobody is named, as for the
  traffic of containers.
- An Intel or AMD graphics card only tells about your own programs. AMD is read in the way that the kernel documents, but
  nobody has checked it on a real card yet: [say what you see](https://github.com/victornoleto/telltop/issues).
- An NVIDIA card is asked through `nvidia-smi`, every 10 seconds and only while it is awake, so that it can sleep. When
  that takes more than a second, telltop leaves the card alone until the next start.
- Temperatures and the battery are what the kernel shows, and what it does not show is left out. A hard disk is not asked
  how hot it is, because the question can keep some of them from ever stopping. Only Intel processors say when heat slows
  them down.
- Memory of other users' processes is an estimate, because the kernel hides the exact figure.
- The list adds up to less than the memory in use, because some of it belongs to no program, such as files in `/dev/shm`.
- Where swap is compressed memory (zram, as in Fedora), closing a program gives back less than its number.
- `--help` and the errors of the command line are in English only.

## Uninstall

```sh
rm ~/.local/bin/telltop
rm -r ~/.config/telltop ~/.cache/telltop
```

If it came from a package, the first line is `sudo apt remove telltop`, `sudo dnf remove telltop` or
`sudo pacman -R telltop` instead, and `cargo uninstall telltop` if it came from `cargo`.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). The menu was inspired by [btop](https://github.com/aristocratos/btop) and
[devtator](https://github.com/mateusgomst/devtator).

## License

[MIT](LICENSE). The pictures show an invented machine.
