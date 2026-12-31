<p align="center"><img src="assets/banner.png" alt="GGFAT" width="100%"></p>

<p align="center">
<a href="https://github.com/NON-OS/ggfat/actions/workflows/ci.yml"><img src="https://github.com/NON-OS/ggfat/actions/workflows/ci.yml/badge.svg" alt="ci"></a>
<a href="formal/"><img src="https://img.shields.io/badge/safety%20rules-proved%20in%20Lean%204-000?labelColor=ff4fc8" alt="proved in Lean 4"></a>
<a href="https://github.com/NON-OS/ggfat/releases/latest"><img src="https://img.shields.io/github/v/release/NON-OS/ggfat?color=000&labelColor=ff4fc8" alt="release"></a>
<img src="https://img.shields.io/badge/runs%20on-127.0.0.1-000?labelColor=ff4fc8" alt="127.0.0.1 only">
</p>

<p align="center">
<b>Fat models. Thin laptops.</b><br>
Runs AI models bigger than your memory, with a coding agent that is only done when your tests pass.<br>
For Macs with Apple Silicon, from 8 GB up, and for Linux. No cloud, no account, no bill.
</p>

<p align="center">
<a href="#pick-by-your-memory">Pick a model</a> · <a href="#how-fast">Speed</a> · <a href="docs/ENGINE.md">How it works</a> · <a href="#install">Install</a> · <a href="docs/SAFETY.md">Safety</a> · <a href="#honest-limits">Honest limits</a>
</p>

<p align="center"><img src="assets/agent.png" alt="The agent page: sessions on the left, the steps in the middle, milestones, tests and changed files on the right" width="100%"></p>
<p align="center"><sub>The agent page, on a demo project with scripted answers.</sub></p>

## Pick by your memory

Setup reads your chip, memory and disk, and offers what fits. All of these are uncensored.

| Memory | Every day | Also runs, streamed from the SSD |
|---|---|---|
| **8 GB** | DeepSeek distill 4B | |
| **16 GB** | DeepSeek distill 9B | |
| **24 GB** | Qwen4 35B at 2 bits | Qwen3.8 180B, DeepSeek V4.1-Flash |
| **32 GB** | Qwen4 35B at 4 bits | the same two |
| **48 GB and more** | Qwen4 35B at 8 bits | the same two, with a bigger cache |

The everyday picks are the same on a Mac and on Linux. On Linux, setup does not offer the two streamed models yet: it cannot size them for a graphics card. On a processor alone, the 35B at 2 bits writes [18 tok/s on a 12-core Ryzen](bench/2026-12-27/README.md#the-35b-on-a-processor-alone); no graphics card is measured yet.

## How fast

These are from a fanless MacBook Air M5 with 24 GB. More memory means a bigger cache and fewer reads. [Send us yours](https://github.com/NON-OS/ggfat/issues).

| | |
|---|---|
| **40 to 47 tok/s** | from the 35B, and 192 on code edits |
| **23.9 tok/s** | from the 180B on 300-token answers at temperature 0, started cool: [the average of code, tests, an edit and prose](bench/2026-12-31/README.md), 31 December 2026 |
| **38.2 tok/s** | from the 180B in [the fast mode](bench/2026-12-31/README.md), same prompts and day, with a helper model. It changes some of the words, so it is off until you switch it on |
| **137 tok/s** | reading a prompt of 11,898 tokens on the 180B: 87 seconds, 31 December 2026 |
| **15.2 tok/s** | from the 180B over a 1000-token answer, started cool: 68 GB of weights, nearly three times the memory. llama.cpp master of 13 December 2026: 10.2 with the same command line |
| **31 times** | what the SSD gives when it is asked right: 6.9 GB/s with big parallel reads, 0.22 through page faults |

The 35B also runs without a graphics card: on a 12-core Ryzen 9 7900 under Linux it writes **18 tok/s**, and **55** on code edits, with stock llama.cpp.

DeepSeek V4.1-Flash has no measured speed yet. Logs and scripts are in [bench/](bench/). [What it cannot do](#honest-limits).

## How 68 GB runs on 24

A mixture-of-experts model does not use all of itself for a token. In each of the 180B's 48 layers, a router picks 10 experts out of 512.

| | |
|---|---:|
| What one token uses | 660 MiB, 2% of the experts |
| What the cache holds on a 24 GB Mac | 10 GB, 30% of the experts |
| Picks already in the cache | 90 to 93% |
| **Left to read from the SSD, per token** | **46 to 66 MiB** |

Stock llama.cpp gets those through page faults, 16 KB at a time, at 0.22 GB/s. That alone takes a quarter of a second, so it cannot pass 3 to 5 tok/s, and it measured 3.6 to 5.1. The same SSD gives 6.9 GB/s to large reads in parallel. Our engine reads that way, straight into memory the GPU uses in place, and the GPU computes the experts it already has while the others arrive.

[docs/ENGINE.md](docs/ENGINE.md) has the full arithmetic, the charts, what each change gave, and what did not work.

## Start

```bash
git clone https://github.com/NON-OS/ggfat.git
cd ggfat
scripts/install.sh        # runtimes, Tor, safety tests
scripts/setup.sh          # reads your machine, shows what fits, downloads on your yes
ggfat                     # opens http://127.0.0.1:7777
```

## What you get

**An agent for real projects.** It maps your code, looks up who uses a function before changing it, and works in small steps you can watch. When it says it is done, GGFAT runs your project's own tests and sends it back if they fail. One click undoes a change.

**Big projects.** Give it a goal too big for one sitting. It splits the goal into milestones, starts each with an empty conversation, and goes on only when the tests pass. Stop it, restart the machine, carry on.

**A lock you can check.** The kernel keeps the agent's commands inside the folder you pick, with no internet unless you allow Tor. The rules for paths, approvals and network are proved in Lean 4, and 6,301 generated cases check that the Python agrees.

**Models bigger than your memory.** The NØNOS engine patches llama.cpp to stream a mixture-of-experts model from the SSD into a cache sized to your RAM. Bring any GGUF of that kind.

**Heat and battery under control.** Set a limit in watts and the model is paced by what the Mac really draws, or choose Keep cool and it follows the heat macOS reports. The agent rests when macOS reports heat. On battery the model frees its memory when idle.

**One page, no framework.** Sessions, live plan, diffs, test results, and ⌘K for everything. Four themes. Plain Python and JavaScript that you can read in an evening: no account, no telemetry, no CDN.

**Your models in any app.** Editors and scripts can use them at `http://127.0.0.1:7777/v1`, the chat format most AI apps speak.

**Also in the box.** Council mode, where one model drafts and a stronger one checks. Encrypted chat history. Tor for what goes online, with a lock that lets nothing go direct. Defences against instructions hidden in files and web pages: taint tracking, masked secrets, checked web addresses. Signed receipts of what the agent did.

> **Why the name?** GGUF is the file format local models come in. Ours are the fat ones. GGFAT is a free tool made by the NØNOS team, who build an operating system of their own. The engine inside is the NØNOS engine; the command used to be `nonos-local`, and that still works.

## Where it runs

| | Dashboard and agent | NØNOS engine | One-command setup |
|---|:---:|:---:|:---:|
| **Mac**, Apple Silicon, macOS 14 or later | yes | yes, measured | yes |
| **Linux** | yes | builds for CUDA, Vulkan or the processor alone, not tuned | yes: apt, dnf or pacman; tried on Ubuntu 24.04 only |
| **Windows** | inside WSL2, untested | inside WSL2, untested | not yet |

## The numbers

Measured on an Apple M5 with 24 GB (MacBook Air), macOS 26.6, on the charger. Speed is generated tokens per second; a token is about three quarters of a word.

| Model | Size in RAM | Speed | Uncensored | Good at |
|---|---:|---:|:---:|---|
| **Qwen4 35B-A3B Uncensored** (AtomicChat IQ2_XS + MTP) | 12.4 GB | **40 to 47 tok/s** | yes | the agent, code, reasoning |
| **DeepSeek V4 Pro → Qwen3.5 9B** (heretic, Q6_K) | ~8 GB | **17 tok/s** | yes | fast answers, council drafts |
| **Qwen3.8 Flash-Next 180B** (GSQ-RCO IQ2_XS, abliterated) on the NØNOS engine | 11 GB of 68 GB | **23.9 tok/s** on 300 tokens at temperature 0, **15** over 1000 tokens, 9 to 11 hot, prompt **68 to 73** | yes | hard questions, long answers, the agent |

The 35B keeps its 11.5 GB lookup table on the SSD and reads only the rows it needs, so it fits in 24 GB. Qwen4's own multi-token prediction heads draft two tokens ahead, which took it from 37.9 to 47.1 tok/s in our runs.

Agent code edits are faster than chat: most of an edited file repeats the file the agent just read, so n-gram drafting copies those tokens instead of generating them. The 35B writes edits at **192 tok/s** (55 without it), with the same output. `scripts/bench.py` reproduces every number here and records the energy each token costs; `bench/results.jsonl` has our runs.

For scale: you read at about 5 words a second. Cloud models stream at 40 to 80. Groq and Cerebras chips do 500 and up.

## How it fits together

```mermaid
flowchart LR
    B[Browser<br/>127.0.0.1:7777] -->|chat, council, agent| D[nonos_local.py<br/>dashboard]
    D -->|one model at a time| M{Model backend<br/>127.0.0.1:8801}
    M --> Q[llama-server + MTP<br/>Qwen4 35B Uncensored]
    M --> L[llama-server<br/>DeepSeek 9B]
    M --> F[NØNOS engine + MTP<br/>Qwen3.8 180B]
    F -.->|experts on miss| S[(SSD<br/>68 GB)]
    D -->|tools| A[Agent sandbox<br/>~/local-ai/workspace]
    A -.->|sandbox-exec or bubblewrap<br/>kernel jail| K[(macOS or Linux kernel)]
    D -->|web_fetch, Tor check| T[Tor<br/>127.0.0.1:9050] --> I((Internet))
```

24 GB holds one big model, not two. The dashboard keeps exactly one backend alive and swaps when you ask for another. A swap takes 20 to 60 seconds.

## Install

On a Mac you need an Apple Silicon Mac on macOS 14 or later and [Homebrew](https://brew.sh). Disk depends on what fits your Mac: about 3 GB on an 8 GB Mac, 32 GB on a 24 GB one.

On Linux you need Python 3.10, and user namespaces for the agent's sandbox. The installer asks for `sudo` once, for the packages of your distribution, and builds llama.cpp for your processor and graphics card.

The five lines under [Start](#start) do it on both.

On a Mac `install.sh` installs Python 3.12, llama.cpp and Tor from Homebrew, and the LookAtMyQuant runtime pinned to a commit we read line by line. On both it then runs the safety tests and stops if any fail.

`scripts/setup.sh --dry-run` shows the plan without downloading. `--tor` downloads through Tor. Speeds marked `~` are estimates scaled from memory bandwidth; only our three models are measured. If you run one, [open an issue](https://github.com/NON-OS/ggfat/issues) with your chip, model and tok/s and we will put your number in.

## Using it

**Chat** answers and folds the thinking away; history is encrypted on your disk. Add text, code or PDF files to a question, or name a link: of a long page the model reads the parts that fit the question, as much as this computer reads in about a minute and a half. **Council** lets one model draft and a stronger one judge. **Agent** takes a task and a project folder, and every step shows live: what it does, the diff, the output. **Undo** puts the folder back.

[docs/AGENT.md](docs/AGENT.md) covers big projects, two models on one task, skills, long jobs and real runs.

## Safety

The agent can run shell commands and read untrusted text, so it is fenced in layers. Details and the threat model are in [docs/SAFETY.md](docs/SAFETY.md).

1. **Kernel sandbox.** Every command runs under `sandbox-exec` on a Mac and bubblewrap on Linux. Writes outside the workspace fail in the kernel; reads of `~/.ssh`, `~/.gnupg`, keychains, browser profiles, Mail and Messages fail too. Add your own folders with `NONOS_LOCAL_PROTECT`. A command that slips past the text filter still hits this wall.
2. **Command filter.** `sudo`, disk and boot tools, `launchctl`, `curl | sh`, key files and more are refused before they run.
3. **No network unless you pick Tor.** The kernel profile denies every outbound connection from commands, and the web tool refuses to run. Pick "tor" and commands may reach only the Tor port on 127.0.0.1, and web pages come through Tor, never direct.
4. **Taint.** After a web fetch, or after reading text that looks like an instruction, every command and edit needs your click again, even in no-asking mode.
5. **Fenced content.** Tool output reaches the model marked as untrusted data, with secrets (keys, tokens, JWTs, passwords) masked first.
6. **Exfiltration guard.** Web fetches to private addresses, or carrying long encoded strings or text the agent read from your files, are refused.
7. **Proofs.** [formal/](formal/) proves the path, approval and network rules in Lean 4 and checks them against the Python on thousands of cases. The proofs cover a model of the policy; [formal/README.md](formal/README.md) says exactly what is trusted.

The dashboard refuses any request whose Host or Origin is not `127.0.0.1` or `localhost`, so a web page you visit cannot drive it. `ggfat test` runs all the tests, including an attack suite built on a poisoned repository.

Model files: only `.safetensors`, `.gguf` and raw tables that are memory-mapped, never pickles. `get-models.sh` deletes anything that could carry code.

### Proved in Lean 4

The rules that keep the agent safe are written down and proved in [formal/](formal/), in plain Lean 4 with no `sorry` and an axiom audit in the build:

| Rule | Theorems |
|---|---|
| A path the agent may touch stays inside its folder, never in `~/.ssh`, keychains or other protected places, never a `.key`, `.pem` or `.seed` file, and `..` cannot climb out | `allowed_inside_root`, `allowed_not_protected`, `allowed_not_secret`, `dotdot_cannot_escape`, `string_prefix_trick_refused` |
| Once a task has read untrusted content, every command and edit needs your approval, whatever the auto setting | `taint_monotone`, `after_taint_mutating_needs_approval`, `manual_mode_needs_approval` |
| Agent commands can reach nothing on the network, or only the local Tor port | `off_empty`, `tor_singleton`, `non_loopback_never_allowed` |

A proof about a model is only as good as the model, so `tests/test_formal_diff.py` runs 6,301 generated cases (real symlinks, `..`, unicode, case tricks, random traces) through both the Lean model and the Python, and fails on any disagreement. CI does both on every push. [formal/README.md](formal/README.md) lists what is still trusted rather than proved.

```bash
cd formal && lake build && lake exe check
```


## Tor

With Tor on, the chat link reader, the agent's web tool and the exit check go through `127.0.0.1:9050`, with DNS resolved by Tor. Every chat request and agent task gets its own circuit (stream isolation), so one task cannot be linked to another. If Tor is on but not running, the dashboard refuses to fetch rather than going direct.

The Tor panel shows the exit, and **leak test** proves in one click that the exit is Tor and that sandboxed commands cannot reach the internet, loopback or DNS directly. **new identity** asks Tor for fresh circuits. Build progress and exit country need Tor's control port (`ControlPort 9051` and `CookieAuthentication 1` in torrc).

**Tor only** (a switch in the Tor panel) locks it: the Tor switch cannot be turned off, nothing the dashboard sends goes direct, and `get-models.sh` and `engine/build.sh` download through Tor. Models never touch the network at all; each signed receipt records the sockets the model process held while it answered.

`get-models.sh --tor` downloads through Tor too. Hugging Face often rate-limits Tor exits, in which case it says so and you decide.

## Honest limits

- **It is not Opus.** These are 9 to 180 billion parameter models, the largest at 2 bits. They are good company for everyday code, writing, research and private questions. On hard systems work (kernels, unsafe Rust, concurrency) they make mistakes a frontier model would not. Check their work.
- **Speed is memory bound.** The M5's memory bandwidth sets the ceiling, not the software. More GB/s, more tokens.
- **Bigger than RAM has a cost.** On a 24 GB M5 the 180B writes 23.9 tok/s in short answers at temperature 0, about 15 in long ones, and 9 to 11 once the Mac is hot. The page chats at temperature 0.6, where fewer drafted tokens are right, so expect less than the first number there. Its speed also swings on this Mac: the same prompt gave between 11 and 19 tok/s within minutes on 28 December 2026, and some answers came at 8. On 31 December the cause turned out to be heat: a warm MacBook Air gives the chip about 10 watts instead of 17, and the same answers fall from 25 to 14 to 16 tok/s ([bench](bench/2026-12-31/README.md)). `ggfat speed --swings` shows it on your machine. That is about half the 35B, because some of the experts it needs still come from the SSD on each token. It runs hot on long tasks, and the agent rests between steps when macOS reports heat. A power limit keeps it cooler and slower; the pacing is tested on a busy process, its speed at each limit is not measured on a Mac yet. The 35B stays the default.
- **The engine is a patch, not upstream.** It is written for llama.cpp 1.1.1 and tuned on Apple Silicon. Linux works but is not tuned; Windows outside WSL2 falls back to the stock path. llama.cpp master now has an expert cache and direct reads of its own; the engine is 14% ahead of it on short answers and 48% on 1000 tokens on this Mac, and porting the patch onto master is under way.

## Docs

- [docs/ENGINE.md](docs/ENGINE.md): how a model bigger than memory runs, with the arithmetic, the charts and the failures.
- [docs/AGENT.md](docs/AGENT.md): the agent, chat and council in full.
- [docs/GUIDE.md](docs/GUIDE.md): the full tutorial, from zero to a working setup, with what to pick for 8, 16, 24, 32, 64 and 128 GB Macs.
- [docs/SAFETY.md](docs/SAFETY.md): what the agent can and cannot touch, how the files were checked, the threat model.
- [docs/API.md](docs/API.md): the dashboard's HTTP API, for scripts and other tools.

## Credits

Built on [MLX](https://github.com/ml-explore/mlx), [llama.cpp](https://github.com/ggml-org/llama.cpp), [LookAtMyQuant](https://github.com/ShinMegamiBoson/lookatmyquant) and [Tor](https://www.torproject.org). Models by Qwen and DeepSeek, quantized and modified by the people named on each model card.

MIT license. See [LICENSE](LICENSE).
