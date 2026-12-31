<p align="center"><img src="icons/logo.svg" alt="Tokenburner" width="860"></p>

<h3 align="center">Burn tokens on your own graphics cards, not in the cloud.</h3>

<p align="center"><b>Run your local LLM engines from one window, and stay current with new commits for your favorite open source engines.</b><br>
Start, stop and switch llama.cpp, vLLM, or anything else you start with a Bash script.<br>
See what is new on GitHub, let your own model compare it with your local changes, then update.<br>
For Linux, with AMD and NVIDIA cards.</p>

<p align="center"><img src="docs/main.png" alt="The main window: the running engine on top, favorites of several engines with their graphics cards, and memory at the bottom" width="760"></p>

<p align="center"><sub>The pictures show example engines and models.</sub></p>

## ✨ New in 1.6

| | |
|---|---|
| 👋 **Getting started** | A welcome page takes you to your first engine: connect to one that is running already, or add one yourself. |
| 🔎 **Set up from a running engine** | Enter its address, like `127.0.0.1:8080`. If the app can tell which folder and launcher it came from, one click adds both. |
| 🤝 **AI help before your first launcher** | A connected engine can read build guides and new commits for you, also when the app did not start it. |
| 🛡️ **Idle Protection** | The new name of the default model, with an icon of its own. Your setting stays. |

### 👋 From a running engine to your first launcher

<p align="center"><img src="docs/getting-started.png" alt="The welcome page: connected to a running llama.cpp, with its folder, launcher and model found, and a button to set it up" width="640"></p>

### New in 1.5

| | |
|---|---|
| 📝 **Create launcher** *(coming soon)* | Switched off for now, while we work on a guided setup. Import a launcher instead. |
| 🔨 **Build commands found for you** | The app recognizes how you built an engine. If it can't, your running model looks in the guide, and the app fits in your own build folder. |
| 🎛️ **Every graphics card** | Memory bars for 4, 6, 8 or more cards, in a window of the same size. |
| 📁 **Folder icons** | Open an engine's folder from its page, for example to be sure before you delete it yourself. |

### New in 1.4

| | |
|---|---|
| 🐙 **Engines from GitHub** | Paste a link. The app checks your tools, builds the engine where you want it, and adds it with its icon. |
| 🧰 **Fetch missing tools** | One click installs what a build still needs. It turns green when it is there. |
| 🏠 **Default model** | Try another model; when nobody uses it any more, your everyday model comes back. |
| 🤖 **Your own model helps** | It reads build guides and new commits for you. None running? Start a favorite right there. |
| 🎴 **A richer running card** | Graphics cards, slots, port and context length at a glance. |
| 🪶 **Lighter** | About 40 MB of memory, where 1.3 took 93 to 119 MB. |

### 🐙 From a GitHub link to a built engine

<p align="center"><img src="docs/add-engine.gif" alt="Animation: paste a GitHub address, fetch a missing tool, read the model's advice, build, and the new engine appears in the list with its icon" width="640"></p>

### 🔁 Switch models with two clicks

Tokenburner stops the running engine, waits until the graphics memory is free, and starts the next one.

<p align="center"><img src="docs/switch.gif" alt="Animation: switching from a model on two cards to one on a single card, while the memory bars follow" width="560"></p>

### 🏠 Your everyday model comes back by itself

Turn on **Idle Protection** and pick a model and a time. When another model has had no chat for that long, the app returns to yours. **Stay** keeps the other one on.

<p align="center"><img src="docs/return.png" alt="The running engine's card counts down: returns to Qwen4 35B in 18 min, with a Stay button" width="620"></p>

## Why we made it

Running models at home soon means several engines, a folder full of launch scripts, and one set of graphics cards
they all have to share. It gets hard to remember which script starts what, which engine is running, which port it uses,
and what is still holding the graphics memory.

Tokenburner puts all of that in one window. You keep your own engines and scripts; the app keeps track of them.

## All features

### 👋 Get started

- **A welcome page.** It is there until you have your first engine or launcher, and offers the two ways to begin.
- **Connect to a running engine.** Enter its IP address and port. It can then help with builds and updates; the app does not start or stop it.
- **One-click setup.** For an engine on this computer the app looks which folder and launcher it was started from. It shows you what it found,
  and adds both only after you agree. The number of slots it runs with is taken over too. The launcher is not changed and the engine keeps running.

### 🚀 Run

- **One list for all your models.** The app reads the model, quant, drafter, GPU layout and port from each
  launcher script, without running it.
- **Favorites.** Click the star next to a model. Your favorites of all engines get a page of their own, which opens first,
  so the model you use most is one click away.
- **Idle Protection.** Choose the model you use every day. When another one is running and nobody uses it for 30 minutes, or the time you set,
  the app stops it and starts yours again. **Stay** keeps the other one on. The card in the
  sidebar shows what it does right now. It is off until you turn it on.
- **Start, stop and switch.** Switch stops the running engine, waits until it is gone, and starts the next one.
- **Any port.** The app follows the engines it started on whatever port they use, and finds them again
  after you close and reopen it.
- **Slots.** Set 1 to 16 chats at once with a slider next to a model, for every launcher that uses `TOKENBURNER_SLOTS`.
  For the others, the app shows the number it finds in the script.
- **Create launcher** *(coming soon)*. The button is switched off while we work on a guided setup. Launchers that the app wrote before keep working.
- **Sorted for you.** Import a launcher on an engine's page. If the script starts another engine in your list, the app
  tells you and puts it there instead.

### 👀 See

- **The running engine at a glance.** Its card shows the graphics cards, slots, port and the context length it was started with.
- **GPU layout at a glance.** Red cards for AMD, green for NVIDIA; `||` means tensor parallel and `+` means layer split.
- **Live memory.** System RAM, and the memory of every graphics card, also with 4, 6, 8 or more.
- **Folder icon.** A click on an engine's page opens the folder it is in.
- **Labels.** A broken chain marks models labelled as uncensored, a magnifying glass with a cut chain those labelled as abliterated.
- **Web pages when there are any.** Open appears once the engine's port serves a web page. Name a monitor page for an engine,
  such as `/metrics` or a Grafana address, and a Monitor button appears next to the running engine when that page answers.
  Engines with a dashboard of their own get Monitor without a setting, in place of Open; this works with Pyroclast for now.
- **Light.** About 40 MB of memory, no graphics memory, and under 2% of one processor core while an engine runs.

### 🔧 Build and update

- **Get an engine from GitHub.** Paste its address. The app reads how it is built, checks for the tools you need, and **Fetch**
  installs the missing ones in a terminal. You choose the folder and the graphics card; it downloads and builds the engine in a
  terminal and adds it to the list, with the icon from its repository. The model you are running reads the engine's guide and
  checks the build command. It knows CMake projects like llama.cpp and Rust projects; for others, enter the command from
  their guide.
- **Build commands found for you.** The app recognizes how you built an engine and fills in the command. If it can't, it links to the
  engine's GitHub page, and your running model looks for the command in the guide. You decide whether to use it.
- **Update notices.** Give an engine its GitHub address and the app lists new commits.
- **Updates with advice from your own model.** The model you are running compares the new commits with your local changes
  and launchers. If none is running, start a favorite right there. Then you choose: pull only, pull and rebuild, or leave it. Nothing is sent to an online AI.
- **Undo an engine update.** Before a rebuild the app keeps a copy of the program you have. One click puts the program, the code and
  your local changes back. If the rebuild fails, the terminal offers it right away.
- **A test question after a rebuild.** The first time the rebuilt engine runs, the app asks it an easy sum. If the answer is wrong, it offers
  to undo the update.
- **Tells you about its own updates.** Once a day it asks GitHub for a newer Tokenburner. See what is new, then let the app
  update and restart itself.

## 🛡️ Safeguards

- **Your models are never deleted.** Removing a launcher or engine only takes it off the list. The app first
  shows what goes, which settings are forgotten, and what stays. Scripts, engines and
  model files stay on disk.
- **Shared models are pointed out.** The import window names the other launchers that load the same model file. Later,
  hover over a model's size to see them.
- **No duplicates.** A launcher that is already in the list is not added again, even through a link. A copy with
  the same content is pointed out, and a folder can belong to only one engine.
- **A running launcher cannot be removed** from the list.
- **Port check.** Start is refused when the script's port is taken, and the app names the program that has it.
- **A warning before you cut off a chat.** Stop and Switch tell you when the engine is answering someone right now. The running
  engine's card also says when an answer has not moved on for 5 minutes. Both work with Pyroclast, llama.cpp and vLLM.
- **Stop only ends its own.** Only processes that belong to the chosen launcher are ended.
- **Updates keep what is yours.** Launchers are copied first, and local changes and commits are kept. If they conflict
  with the update, everything is put back as it was. The model only gives advice; it cannot run anything.
- **You see it before you import it.** The app shows the engine, model and port it found and never runs a script to find out.

## Requirements

- Linux with a desktop
- An AMD or NVIDIA graphics card. Intel cards are not supported.
- Python 3.10 or newer, GTK 4.10 or newer, and PyGObject
- `git` for update notices, and `ss` (iproute2) or `lsof` to see ports
- A terminal program: Ptyxis, GNOME Terminal, Konsole, Xfce Terminal, kitty, Alacritty, foot or xterm

| System | Packages |
|---|---|
| Ubuntu 24.04+, Debian 13+ | `sudo apt install python3-gi gir1.2-gtk-4.0 git iproute2` |
| Fedora | `sudo dnf install python3-gobject gtk4 git iproute` |
| Arch | `sudo pacman -S python-gobject gtk4 git iproute2` |

### For Pull and rebuild

**Pull only** needs nothing more. **Pull and rebuild** compiles the engine on your computer, so it also needs:

- An engine folder that is a git clone and that you have built there once before
- The tools that engine is built with:

| Engine built with | You need |
|---|---|
| CMake, like llama.cpp | `cmake` and a C++ compiler. Ubuntu, Debian: `sudo apt install build-essential cmake` |
| Cargo (Rust) | Rust and Cargo, from [rustup.rs](https://rustup.rs) |
| Anything else | What the engine's own build guide asks for |

- For a build that uses the graphics card, its developer kit: ROCm or the Vulkan SDK for AMD, the CUDA Toolkit or the Vulkan SDK
  for NVIDIA. The graphics driver alone is not enough.

If you built the engine on this computer yourself, you most likely have all of this already.

**New to building from source?** [Learn how, step by step](BUILDING.md), or hand that page to your AI assistant.

## Run

```bash
git clone https://github.com/yzguy128/tokenburner ~/Tokenburner
cd ~/Tokenburner
python3 tokenburner.py   # try it
./install.sh             # add it to the app menu
./install.sh --desktop   # the same, and an icon on the desktop
./install.sh --remove    # undo both
```

Or let your AI assistant do it: point it at this folder and ask it to follow [AGENTS.md](AGENTS.md).

### Update Tokenburner

The app shows a button when a new release is out. It opens the list of what is new; choose **Update…** there, and the app
fetches the release, installs it and restarts. Nothing is installed before you choose it. Engines that run keep running, and your settings and
your own changes to the app stay. If your changes conflict with the release, or the new version cannot start, the one you have is put back.

The app needs `git` for this. A copy from the zip becomes a git clone with the first update.

**From 1.2 or older** you update by hand once: close the app, then unzip the new release and copy its files over your Tokenburner folder,
or run `git pull` if you cloned it.

Set `TOKENBURNER_NO_RELEASE_CHECK=1` to turn the check off.

## First steps

**Is an engine running already?** Enter its address on the welcome page, like `127.0.0.1:8080`, and choose **Connect**. If the app finds its folder and
launcher, choose **Set up engine**, and you are done. If not, the engine can still help you, and you add it by hand:

1. Choose **Add engine…**, then **On this computer**. Give the engine a name and its folder, and if you like its GitHub address
   and a logo. No engine yet? Choose **From GitHub**, and the app downloads and builds one for you.
   No logo at hand? Pick one of the eight icons that come with the app.
2. On the engine's page, choose **Import launcher…** and pick your launcher. It is a Bash script that starts one engine with one model:

```bash
#!/usr/bin/env bash
exec ~/llama.cpp/build/bin/llama-server \
  -m ~/models/Qwen4-35B-A3B-UD-Q4_K_XL.gguf --port 8080
```

**Only import scripts and build engines you trust.** Both run with your user's rights.

### Several launchers for one model

Launchers that would look the same get a few words that tell them apart, like **Qwen4 35B · long context**. They come from
the engine's folder, the script's name or the script's folder, in that order. So `qwen4-long-context.sh` is a better name than `run2.sh`.

Not the name you want? Choose the pencil next to it and write your own. Leave it empty to get the app's name back.

A launcher may hand over to another script, also with settings or an engine profile. The app follows it to find the model, GPUs and engine.

### Let the app set the slots

Use `TOKENBURNER_SLOTS` in a launcher, and a slider for 1 to 16 slots appears next to the model. The choice counts from the
next start on. Until you choose, and without the app, the number after `:-` is used.

```bash
llama-server -m model.gguf --port 8080 --parallel "${TOKENBURNER_SLOTS:-1}"      # llama.cpp
vllm serve org/model --port 8000 --max-num-seqs "${TOKENBURNER_SLOTS:-1}"        # vLLM
```

More slots need more graphics memory or leave less context for each chat, depending on the engine.

## Good to know

- **Set up engine** appears only when the app is sure. The engine must run on this computer, from a Bash script that is still open and lies in the engine's own folder.
  A script that starts the engine with `exec` is replaced by it, so it cannot be found. In these cases choose **Add engine…** and import the launcher.
- A connected engine is forgotten when you close the app, and is not used any more once you have a launcher.
- The app can update engines that are git clones. For any other install it only lists the commits, counting from the day
  you add the address.
- **Pull and rebuild** runs the build command shown in the window. The app suggests one for engines that you built there with CMake
  or Cargo before. For others it links to the engine's GitHub page, and the running model looks for the command in its guide.
  The app then puts in the build folder that your launchers use. The code from before
  is also kept in git under `refs/tokenburner/backup/`.
- **Undo update** goes back one update, as long as you have not pulled or committed in the engine's folder since. It keeps the programs of CMake and
  Cargo builds; anything else has to be built again after the undo.
- For the advice, the running engine needs an OpenAI-compatible chat (`/v1/chat/completions`) without an API key.
  Use **Copy instructions** to hand the job to a coding assistant instead.
- Copies of launchers and programs from before an update are in `~/.local/share/tokenburner/backups`.
- Docker: use `docker run` without `-d`. A detached container belongs to the Docker service, so the app cannot follow or stop it.
- Idle Protection works while the app is open. It needs an engine that tells how many chats it answers: Pyroclast (`/stats`),
  llama.cpp (`/slots`, on unless you use `--no-slots`) or vLLM (`/metrics`). Other engines are left alone. If your model fails to start,
  the app does not try again.
- The processor draws the window, which saves memory. Set `GSK_RENDERER=ngl` to use the graphics card instead.
- Engines started with `sudo` belong to another user and are not followed.
- Settings are in `~/.config/tokenburner`. Set `TOKENBURNER_MODELS` if your models are not in `~/models`.
- [Pyroclast](https://github.com/AlienTekOrigin/Pyroclast) gets an extra: a button for its own dashboard.

## What has been tested

Developed and tried on Ubuntu 24.04 with two AMD RX 7900 XTX cards, where the app also built llama.cpp for ROCm. **Fetch** was only tried
with a stand-in for the real install, and CUDA and Vulkan builds have not been tried. NVIDIA memory reading is only tested with sample `nvidia-smi` output,
and other systems and terminals have not been tried yet. Reports are welcome in the issues.

## Tests

```bash
python3 -m unittest discover -s tests
```

## License

[MIT](LICENSE). This project is not affiliated with or endorsed by AMD, NVIDIA or the engines it starts. Their names and marks
belong to their owners and are only used to say what runs on what.
