# spule control

spule control is a web page for running AI models on your own computer. You
choose a model, install it, load it and chat with it, all in your browser.

The models run in [spule](https://github.com/spule-dev/spule), a separate
program that you install first. The steps are below.

![The model list, with the catalog below it](docs/models.jpg)

## Is it for my computer?

You need:

- A computer with an AMD Strix Halo chip (sold as "Ryzen AI Max") and 128 GB
  of memory. One computer is enough.
- Ubuntu or Kubuntu 26.04 (recommended) or 24.04. The spule installer stops on
  other systems. A computer with Windows needs Ubuntu first.
- About 80 GB of free disk space for spule and the first model.
- An internet connection and some patience: spule downloads several GB, the
  first model 53 GB.

## Install

### 1. Install spule

```bash
sudo apt install git
cd ~
git clone https://github.com/spule-dev/spule.git
cd spule
./install.sh --skip model,service
```

When it asks about the setup, type the number of "One machine" and press Enter.
The installer explains every step and asks before it uses `sudo`.
`--skip model,service` leaves out the model, because you will download and start
it from the web page.

At the end the installer may show a list "Still to do by hand". On a new
computer this is normal:

1. Do what the list says, for example restart the computer. It can also ask you
   to change a BIOS setting, the memory reserved for graphics, to its smallest
   value.
2. Open a terminal and run the installer again, always with the same words at
   the end:

   ```bash
   cd ~/spule
   ./install.sh --skip model,service
   ```

You are done when the list no longer appears. You can ignore the lines under
"Try it": they are for people who start the model by hand.

### 2. Install spule control

```bash
cd ~
git clone https://github.com/spule-dev/spule-control.git
cd spule-control
cargo build --release
install -Dm755 target/release/spule-control ~/.local/bin/spule-control
~/.local/bin/spule-control unit --write
systemctl --user daemon-reload
systemctl --user enable --now spule-control.service
~/.local/bin/spule-control desktop --write
```

`cargo` builds the program; the spule installer has set it up already. If you
see "cargo: command not found", open a new terminal. If that does not help, step
1 is not finished.

Now open <http://127.0.0.1:8789/>, or start "spule control" from your
application menu. The page works only on this computer and only for your user.
It starts by itself when you log in.

## Your first model

On the first start the model list is empty, and the catalog below it is open.

1. Find **NemoChonk-Nano-95B-A7B** in the catalog and click **Install**.
2. A window, the "dry run", shows what will happen. Click **Install now**. The
   download is 53 GB (the catalog writes this as 49 GiB) and can take an hour or
   more. You can close the page meanwhile. If the download stops, start it again
   and it continues.
3. When it is done, the model is in the list. Click **Load**, then **Load now**,
   and wait until its status is "running".
4. Open **Chat**, type a message and click **Send**.

**Stop** frees the memory; the model stays on your disk. After a restart of the
computer, click **Load** again. You can ignore TP, tok/s and TTFT; these are
numbers for people who measure speed.

If "Web" is ticked in the chat, the model can look things up online, such as
the weather or Wikipedia. Untick it to keep the chat on your computer; it is
ticked again when you reload the page. Searching the whole web needs a key, see
[below](#what-else-it-can-do).

![A chat in which the model looks up the time and the weather](docs/chat.jpg)

**Does spule already run on your computer with its own model?** Then open
**Chat** and write a message. You do not need to install the model again.

## If something goes wrong

- **The page does not open:** run `~/.local/bin/spule-control open`. It says
  what is wrong. For more, run `journalctl --user -u spule-control -n 50`.
- **"No such file or directory" for `spule-control`:** repeat step 2.
- **"No spule program found":** step 1 is not finished. The file
  `~/.local/bin/spule` is missing.
- **A model does not load:** click **Details** next to it to see its log, or
  open **System** and look at the job log.

### Let a model on the internet help you

This works even while no model runs on your computer.

1. Create an account at [OpenRouter](https://openrouter.ai) and make a key at
   <https://openrouter.ai/keys>. Give it a small credit limit. The key is shown
   only once, so copy it.
2. In spule control, open **Chat**, then **API keys** in the box on the right.
   Paste the key under "OpenRouter (chat)" and click **Save & test**.
3. In the list above the chat, choose a model from the group "OpenRouter
   (remote)". Names with "(free)" cost nothing, but allow only a few questions a
   day.
4. Install the sandbox once with `sudo apt install bubblewrap`. Then tick
   **Agent** and describe your problem.

The model can now look around on its own in a sandbox. It can read system files,
the logs of your models and the list of running programs. It cannot see the
documents in your home folder and cannot change anything there. Your messages
and everything it reads go to OpenRouter.

If it wants to run a command outside the sandbox, a card shows the command. Click
**Run** only if you understand it, otherwise **Decline**.

When you are done, choose **Auto** in the list again. "Auto" uses only models on
your own computer.

## Update

```bash
cd ~/spule-control
git pull
cargo build --release
install -Dm755 target/release/spule-control ~/.local/bin/spule-control
systemctl --user restart spule-control.service
```

Loaded models keep running during the update. spule itself is updated on its own:
run `git pull` in `~/spule`, then `./install.sh --skip model,service`.

## Remove

Stop your models in the page first. Uninstall the ones you no longer want with
the bin symbol next to them. Then:

```bash
~/.local/bin/spule-control desktop --remove
systemctl --user disable --now spule-control.service
rm ~/.config/systemd/user/spule-control.service ~/.local/bin/spule-control
systemctl --user daemon-reload
```

Your settings and keys stay in `~/.config/spule-control/`, the logs in
`~/.local/state/spule-control/`, the files of agent chats in
`~/.local/share/spule-control/`, and models you did not uninstall in
`~/.cache/huggingface/hub/`. spule itself stays installed, too.

## What else it can do

- **More models.** The catalog also has NemoChonk-Flash, a larger model, in one
  version for one computer and one for two.
- **Use a model in other programs.** Under **Details**, "Copy API URL" gives you
  the address for any program that works with an OpenAI-compatible server.
- **Remote models.** With an [OpenRouter](https://openrouter.ai) key, the chat
  can also use models on the internet, as described
  [above](#let-a-model-on-the-internet-help-you). Your messages then go to
  OpenRouter, which may charge for them.
- **Web search.** Enter a key for [Serper](https://serper.dev) or
  [Brave Search](https://brave.com/search/api/) under "API keys", or run your
  own [SearXNG](https://docs.searxng.org/) server.
- **Other engines.** It also starts models of
  [gufo](https://github.com/gufo-org/gufo) and Loom, and your own start scripts.
  If one of them is installed, the page offers to add it.
- **System.** Temperatures, memory, running services and the log of every job.
- **Three looks:** Lab, Manual and Classic, switched at the top of the page.

Before it loads, stops, installs or deletes anything, the page shows what will
run. Nothing happens until you confirm.

![What the page shows before it loads a model](docs/dry-run.jpg)

![The System page in the Manual look](docs/system.jpg)

## Two machines

Two Strix Halo computers can run one model together. spule calls this TP=2, and
one computer alone TP=1. This is an advanced setup:

1. Connect the computers and set up spule on both, as the
   [spule README](https://github.com/spule-dev/spule#readme) describes.
2. Make sure that `ssh` from the first computer to the second works without a
   password.
3. Write the first TP=2 model into the config by hand. Copy the first entry of
   [`config.example.json`](config.example.json), with its `worker` part, and
   the two `nodes`. The `path` of the worker must be in a Hugging Face folder on
   the second computer. Then restart spule control.

After that, the catalog also installs models for two computers, and copies the
`worker` settings from your first entry.

![The header with two computers](docs/two-nodes.jpg)

## Configuration

You need this only for special setups. The config is
`~/.config/spule-control/config.json`;
[`config.example.json`](config.example.json) shows every kind of entry. After a
change by hand, check it and restart:

```bash
~/.local/bin/spule-control check
systemctl --user restart spule-control.service
```

| Key | What it sets |
| --- | --- |
| `nodes` | This computer and, if you have one, the second one reached by `ssh` |
| `engines` | Where the programs `spule`, `gufo` and `loom-serve` are |
| `models` | One entry per model or service: engine, port, path, arguments. A gufo or own service needs `"category": "llm"` to be offered in the chat |
| `resources` | Memory reserve and limits for builds |
| `uninstall_roots` | The folders below which models may be deleted |
| `search` | Web search for the chat |
| `chat` | The server the chat uses by default, the OpenRouter key (`openrouter.api_key`, or `openrouter.api_key_file` for a file that holds it), and agent mode |

**Agent mode** lets a model run commands in a sandbox. It is off until you tick
**Agent** in the chat, and it needs bubblewrap (`sudo apt install bubblewrap`).
Ubuntu 24.04 may block the sandbox; then the chat says so and nothing runs.
[SECURITY.md](SECURITY.md) says what the model can then do. To remove the box
from the page, set `chat.agent.enabled` to `false`.

Other options:

- Without a login: `loginctl enable-linger` keeps the page and the models
  running after you log out.
- Another port: `~/.local/bin/spule-control unit --write --port 8800`, then
  `systemctl --user daemon-reload` and
  `systemctl --user restart spule-control.service`.
- From gufo-control: `~/.local/bin/spule-control import-gufo <path to its
  config.yaml> --write` takes over its services.

## Security

The page can start programs and delete models, so it is careful about who may
use it. It listens on `127.0.0.1` only, answers only your own user, and refuses
requests from other web sites. Other programs that run as your user can still
reach it. [SECURITY.md](SECURITY.md) explains this in detail and shows how to
add a login.

## Development

Rust 1.85 or newer is enough. No GPU and no models are needed:

```bash
cargo fmt --check
cargo build --release
cargo test
cargo clippy --all-targets -- -D warnings
```

The page is one file, [`ui/index.html`](ui/index.html), built into the program.

## License

Apache-2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE).
