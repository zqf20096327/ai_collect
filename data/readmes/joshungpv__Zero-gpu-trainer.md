<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo/zgpu-banner-agent-dark.png">
    <img alt="zero-gpu-trainer (zgpu)" src="assets/logo/zgpu-banner-agent-light.png" width="640">
  </picture>
</p>

<p align="center">
  <b>One command set for coding agents to train on a GPU they don't have.</b><br>
  Your agent writes the code; <code>zgpu</code> runs it on Google Colab or on your own SSH machines, with code and models kept on Google Drive.
</p>

<p align="center">
  <b>English</b> · <a href="README.vi.md">Tiếng Việt</a>
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue.svg"></a>
  <img alt="Python 3.10+" src="https://img.shields.io/badge/python-3.10%2B-3776AB.svg">
  <img alt="Colab CLI: Linux, macOS, WSL" src="https://img.shields.io/badge/Colab%20CLI-Linux%20%7C%20macOS%20%7C%20WSL-555.svg">
</p>

---

## Why zgpu

Claude Code, agy and other coding agents are good at writing training code, but on a laptop without a GPU they have nowhere to run it. Wiring them to Colab by hand means notebooks, a fresh Drive authorization for every runtime, copying code around and remembering to stop the runtime. `zgpu` turns that into a few shell commands an agent can use on its own:

- **One runtime per session.** `zgpu up` starts a Colab runtime and mounts Drive once. Every later command reuses it, so Google asks for Drive access once, not at every step.
- **Code and models on Drive.** `zgpu push` copies the project to `MyDrive/zgpu/<project>/code`. Jobs run there and write to `MyDrive/zgpu/<project>/runs/<job>/`.
- **Built for agents.** Detached jobs, `zgpu logs -f`, `zgpu status --json` with clear exit codes, and an `AGENTS.md` that tells the agent how to use all of it.
- **One command set, many targets.** `-t colab` (default), `-t kaggle` for Kaggle's free GPU, `-t gpu0` for a Host in your `~/.ssh/config`, or a rented GPU machine. New platforms plug in as adapters; the commands stay the same.
- **Several at once.** `zgpu fan` splits one tuning or inference run over Colab, Kaggle and your machines, then merges the Optuna trials and the predictions in one place.
- **No forgotten runtimes.** Every runtime has a cap (`--max-hours`) and stops by itself when it is reached.

There is also an optional prompt-driven pipeline (`zgpu run --prompt ...`) that profiles a dataset, plans, tunes with Optuna and evaluates with fixed templates, for when you want a tuned classic model without writing code. See [the pipeline](#optional-the-prompt-driven-pipeline).

## Quick Start

```bash
# 1. Install zgpu and Google's Colab CLI (Linux, macOS, WSL). In a clone: pip install -e .
curl -fsSL https://raw.githubusercontent.com/joshungpv/Zero-gpu-trainer/main/install.sh | bash

# 2. Log in once: open the printed link, allow access, paste the code into the terminal
zgpu auth

# 3. In your project folder: one runtime, your code, then stop
zgpu up --gpu T4 --max-hours 3
zgpu exec --push "python train.py"
zgpu down
```

That's it. Or just tell your agent: *"Train this with zgpu on a T4, save the best model, then shut the runtime down."*

## Using zgpu with Claude Code

1. Run `zgpu init` once in your project. It adds `AGENTS.md` (and `CLAUDE.md` / `GEMINI.md`, which import it), so the agent knows the commands and the rules: outputs go to `$ZGPU_RUN_DIR`, checkpoint every epoch, run `zgpu down` when done.
2. So Claude Code stops asking before every `zgpu` call, allow it in the project's `.claude/settings.json`:

   ```json
   {
     "permissions": {
       "allow": ["Bash(zgpu:*)"]
     }
   }
   ```
3. Ask for the outcome, for example: *"Fine-tune a ResNet-50 on the images in MyDrive/zgpu/plants/data with zgpu, keep checkpoints on Drive, and report validation accuracy."*

The loop the agent follows:

```bash
zgpu up --gpu T4 --max-hours 3                       # once per session
zgpu exec --push --detach "python train.py --epochs 20"
zgpu status --json                                   # exit 0 = runtime up, 3 = no runtime
zgpu logs -f                                         # follow; exit code = the job's
zgpu kill                                            # stop a job, keep the runtime
zgpu down                                            # stop the runtime
```

Inside a job, these variables are set: `ZGPU_RUN_DIR` (write outputs here), `ZGPU_JOB_ID`, `ZGPU_CODE_DIR`, `ZGPU_PROJECT_DIR`, `ZGPU_DATA_DIR` (`<project>/data`).

## Targets: Colab, Kaggle or your own machines

Every agent command takes `-t/--target`. Leave it out and the target is `colab`, or `bridge.target` from `config/experiment.yaml`, or `$ZGPU_TARGET`.

```bash
zgpu up -t gpu0
zgpu exec -t gpu0 --push --detach "python train.py"
zgpu logs -t gpu0 -f
zgpu sync -t gpu0          # copy runs/ back to ./runs/<project>/
zgpu down -t gpu0          # stops jobs only; the machine stays on
```

`gpu0` is read from the `Host gpu0` entry in your `~/.ssh/config` (HostName, User, Port and IdentityFile all come from there). You can also use `user@host:port`, or name machines under `targets:` in config.

| | `colab` | ssh target (`gpu0`, a rented VM) |
|---|---|---|
| Code | `MyDrive/zgpu/<project>/code` | `~/zgpu/projects/<project>/code` on the machine |
| Outputs | `MyDrive/zgpu/<project>/runs/<job>/` | `~/zgpu/projects/<project>/runs/<job>/` there; `zgpu sync` copies them here. Set `rclone_remote` to also copy them to Drive |
| `zgpu up` | starts a runtime, mounts Drive once | checks the connection and prepares a venv (reusing a preinstalled torch) |
| `zgpu down` | stops the runtime and releases quota | stops zgpu's jobs; the machine stays on. **A rented machine keeps billing until you stop it at your provider.** |
| Cap | `--max-hours` (default 3, max 24): the runtime stops | `--max-hours` (default `ssh.max_runtime_hours`, max 72): jobs are killed on the machine |

### Kaggle (`-t kaggle`)

Kaggle gives a free GPU (about 30 hours a week; T4 x2, P100 or L4) and an API to run code without opening a browser. It is a good fallback when Colab refuses a GPU, and for long runs that go in one go. It works differently from Colab: **every `zgpu exec -t kaggle` is one batch run.** zgpu pushes a new version of a private Kaggle script (`<you>/zgpu-<project>`) that unpacks your code, runs the command top to bottom, and stops. Nothing stays between two execs.

```bash
uv tool install kaggle                                   # the official Kaggle CLI (2.2 or newer)
zgpu auth --kaggle-json ~/Downloads/kaggle.json          # kaggle.com > Settings > API
zgpu up -t kaggle --gpu T4 --max-hours 3                 # checks the token; nothing runs yet
zgpu exec -t kaggle --detach --data owner/my-dataset \
  "pip install -q -r requirements.txt && python train.py"
zgpu logs -t kaggle -f                                   # live log; outputs download when it ends
zgpu status -t kaggle --json                             # queued / running / done / failed, GPU quota left
zgpu sync -t kaggle                                      # download finished runs to ./runs/<project>/
```

| | `kaggle` |
|---|---|
| Code | sent inline with every exec (compressed, max `kaggle.max_code_mb`, 1 MB by default); `zgpu push` only shows what would go |
| Data | Kaggle Datasets, competitions or models from `kaggle:` in config or `exec --data`, read-only under `/kaggle/input` (`$ZGPU_DATA_DIR`) |
| Outputs | whatever the command writes to `$ZGPU_RUN_DIR` (`/kaggle/working`, up to 20 GB), downloaded to `./runs/<project>/<job>/` |
| `zgpu up` | checks the CLI and your token, sets the GPU and the time limit per run; starts nothing |
| `zgpu down` / `kill` | **cannot stop a running run**: the Kaggle API has no cancel. zgpu gives you the page where you cancel it |
| Cap | `--max-hours` (default 3, max 12) is each run's time limit; Kaggle stops the run there |

Things to know: GPU and internet access on Kaggle may need a phone-verified account (kaggle.com > Settings). Set `kaggle.internet: false` if your code needs no `pip install`. A new-style `KGAT_` API token also works: save it with `zgpu auth --kaggle-json <file>` and set `kaggle.username` in config.

## Several GPUs at once: `zgpu fan`

`zgpu fan` runs one command on several targets at the same time: Colab, Kaggle, your SSH machines, rented GPUs. Each job is told which part is its own, and `gather` brings everything back to one place on your computer.

```bash
zgpu fan up -t colab,kaggle,gpu0 --gpu T4 --max-hours 3   # every target up (each keeps its own cap)
zgpu fan push                                             # code to all of them
zgpu fan exec --detach --trials 60 "python tune.py"       # one job per target, 60 trials split 20/20/20
zgpu fan status                                           # every target and every shard in one view
zgpu fan logs -f                                          # all logs, each line prefixed with its target
zgpu fan gather                                           # outputs + ONE merged Optuna study -> ./runs/<project>/fan/<run>/
zgpu fan down
```

Every job gets `ZGPU_SHARD_INDEX` (0..N-1), `ZGPU_SHARD_COUNT` (N), `ZGPU_WORKER`, `ZGPU_FLEET_RUN`, `ZGPU_TRIALS` (its share of `--trials`) and `ZGPU_SCRATCH_DIR` (fast local disk). `--env KEY=VALUE` adds your own.

- **Hyperparameter search:** each target runs its own Optuna study in its own SQLite file (local disk, copied to `$ZGPU_RUN_DIR` after each trial). zgpu never lets two machines write the same SQLite file: SQLite locking does not work over Google Drive or between machines. `zgpu fan gather` copies every study back and merges the finished trials into one `merged/optuna.db`, tagged with the target they came from, and prints the best trial (`optuna-dashboard sqlite:///.../merged/optuna.db` shows them all).
- **Inference or batch jobs:** each job processes its block of the data (`start, end = n*i//k, n*(i+1)//k`) and writes the same file name. `zgpu fan gather --concat predictions.csv` joins csv, tsv, jsonl, ndjson, txt and parquet files in shard order. If a shard failed or a target ran out of quota, `zgpu fan retry RUN --shard 2 -t gpu0` runs that part again, on the same or another target.
- `fan status --json` and `fan gather --json` give agents the whole picture in one call. `gather` exits 1 and names the missing shard when the result is incomplete.

### Account profiles

Profiles keep accounts that serve different purposes apart, for example a work Google account whose Colab plan your company pays for, used for that work, next to your personal one. Save it once as a profile and use it as `colab@NAME` or `kaggle@NAME`:

```bash
zgpu auth --profile work --colab                 # signs in a second Google account (gcloud), kept only in that profile
zgpu auth --profile team --kaggle-json ~/Downloads/team-kaggle.json
zgpu accounts                                    # list profiles (no secrets shown)
zgpu fan up -t colab,colab@work,kaggle@team,gpu0
zgpu up -t colab@work                            # single-target commands take profiles too (or --profile work)
```

Profiles live in `~/.zgpu/profiles/<name>/` (0700; tokens 0600 or in the OS keyring). For Colab, a second account goes through the Colab CLI's `--auth adc` mode with its own login file and its own session list, so it never touches your default login; `--adc-file FILE` uses an existing Google user login instead of gcloud. When Colab asks to mount Drive, open the link while signed in to that profile's Google account.

**Profiles are not a way to get more GPU, free or paid.** Colab's FAQ forbids using multiple accounts to work around access or resource usage restrictions, on every runtime including paid plans, and Kaggle allows one account per person. Breaking this can get every account involved banned. Do not run other people's accounts from your machine either: in a team, each person runs zgpu with their own account on their own part of the work. zgpu refuses the same target twice in a fan-out and the same Kaggle account under two profiles. For more compute, buy more compute units or Pro+ on your own Colab account, or add machines you rent or own (`gpu1`, `user@host`).

## Commands

| Command | What it does |
|---|---|
| `zgpu up [-t] [--gpu T4\|L4\|A100\|cpu] [--max-hours N]` | Start (or reuse) the runtime, mount Drive once (Kaggle: check the token, set GPU and time limit) |
| `zgpu push [-t] [--delete]` | Copy the project (git files + untracked, `.gitignore` respected; files over 50 MB, `.env`, keys and tokens skipped) |
| `zgpu exec [-t] "<cmd>" [--detach] [--push] [--cwd sub] [--name label] [--data owner/slug]` | Run in the code folder; foreground returns the job's exit code (`--data`: Kaggle only) |
| `zgpu logs [-t] [JOB] [-f] [-n 100]` | Show or follow a job's log (also saved as `runs/<job>/job.log`) |
| `zgpu status [-t] [--json] [--offline]` | Runtime, minutes left, jobs, then the pipeline history |
| `zgpu kill [-t] [JOB]` | Stop a job |
| `zgpu sync [-t]` | ssh and Kaggle targets: copy `runs/` to `./runs/<project>/` |
| `zgpu down [-t]` | Stop the runtime (Colab) or the jobs (ssh); Kaggle runs can only be cancelled on kaggle.com |
| `zgpu auth` | One-time login (Colab CLI + Drive access). `--check`, `--logout`, `--kaggle-json`; `--profile NAME --colab / --kaggle-json` for another account |
| `zgpu accounts [remove NAME]` | List or delete account profiles (`colab@NAME`, `kaggle@NAME`) |
| `zgpu fan up\|push\|exec\|status\|logs\|kill\|retry\|gather\|down` | Several targets at once (see [above](#several-gpus-at-once-zgpu-fan)) |
| `zgpu data fetch --url ... --drive ...` | Download a dataset straight into Drive on Colab: http(s), Google Drive, Hugging Face, Kaggle |
| `zgpu init` / `zgpu check` | Create a workspace (config, `AGENTS.md`, `.gitignore`) / run syntax, config, login and smoke checks |
| `zgpu run`, `zgpu watch`, `zgpu profile`, `zgpu remote ...` | The prompt-driven pipeline (below) |
| `zgpu colab status \| run "<cmd>" \| stop` | Same as `zgpu status`, `zgpu exec`, `zgpu down` |
| `zgpu update [--check] [--json] [--ref TAG] [--notify on\|off]` | Update zgpu the way it was installed (see [Updating](#updating)) |

## Optional: the prompt-driven pipeline

`zgpu run` goes from a sentence and a data folder to a tuned model with no code from you: it reads metadata and a small sample, plans with agy or claude (or a heuristic), writes `spec.md` and `config/experiment.yaml`, runs `zgpu check` locally, then tunes with Optuna and evaluates once on a locked test split. If a runtime from `zgpu up` is running, `zgpu run` reuses it and leaves it up.

```mermaid
flowchart LR
  A["prompt + data folder<br/>(or --url)"] --> B["read metadata<br/>+ small sample"]
  B --> C["plan<br/>agy / claude / heuristic"]
  C --> D["spec.md<br/>config/experiment.yaml"]
  D --> E["zgpu check<br/>(CPU, your machine)"]
  subgraph REMOTE["Google Colab or an SSH machine"]
    F1["code + data"] --> F2["Optuna tuning<br/>state saved every trial"]
    F2 --> F3["test-split evaluation<br/>(once)"]
  end
  E --> F1
  F3 --> G["stop runtime / job (always)<br/>best_model report"]
```

| Template | Data | Model | Default metric |
|---|---|---|---|
| `tabular` | CSV, TSV, Parquet, JSONL | LightGBM (or random forest, logistic, ridge) | ROC AUC / F1 / RMSE |
| `text` | table with a text column + label | TF-IDF + Logistic Regression | F1 macro |
| `image` | one folder of images per class | ResNet-18 fine-tune (torch) | accuracy |
| `detection` | VisDrone, COCO, Pascal VOC, YOLO | Ultralytics YOLO | mAP50-95 |

Data layouts: [docs/DATA_CONVENTIONS.md](docs/DATA_CONVENTIONS.md).

### Example 1: tabular data on a CPU runtime (a few minutes, no GPU quota)

Churn prediction on IBM's public Telco Customer Churn CSV (about 7,000 rows):

```bash
mkdir churn && cd churn
zgpu run --gpu cpu \
  --url https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv \
  --drive MyDrive/zgpu/churn \
  --prompt "Predict the Churn column, optimise F1, 30 trials"
zgpu status
```

- `--url` downloads the file straight into Drive on a short CPU Colab runtime, not through your machine.
- zgpu drops the `customerID` column, reads `TotalCharges` as a number, picks F1 from the prompt and uses LightGBM.
- A test run with 8 trials gave F1 macro of about 0.72 and ROC AUC of about 0.84 on the test split.

### Example 2: YOLO object detection on drone images (VisDrone)

```bash
mkdir visdrone-yolo && cd visdrone-yolo && zgpu init

# VisDrone into Drive (train ~1.5 GB, val ~82 MB, test-dev ~311 MB)
zgpu data fetch --drive MyDrive/zgpu/visdrone \
  --url https://github.com/ultralytics/assets/releases/download/v0.0.0/VisDrone2019-DET-train.zip \
  --url https://github.com/ultralytics/assets/releases/download/v0.0.0/VisDrone2019-DET-val.zip \
  --url https://github.com/ultralytics/assets/releases/download/v0.0.0/VisDrone2019-DET-test-dev.zip

# See the plan first (no GPU used), then run the same command without --dry-run
zgpu run --dry-run --drive MyDrive/zgpu/visdrone \
  --prompt "Train YOLO object detection on VisDrone drone images, optimise mAP50-95, use test-dev as the test set"
zgpu run --drive MyDrive/zgpu/visdrone \
  --prompt "Train YOLO object detection on VisDrone drone images, optimise mAP50-95, use test-dev as the test set"

zgpu watch     # in another terminal: current step, runtime, log, best trial
```

zgpu recognises the VisDrone layout, sets `data.format: visdrone`, converts to YOLO format on Colab and uses `test-dev` as the test set. Defaults: `yolo11n.pt`, 30 epochs per trial, 3 trials, T4, a 6-hour cap. The prompt can change them, for example "yolo11s", "50 epochs", "5 trials", "at most 4 hours", "L4".

Results in `MyDrive/zgpu/visdrone/`:

| Path | Contents |
|---|---|
| `best/model/best.pt`, `best/best_trial.json` | best weights by validation mAP50-95, and their parameters |
| `runs/<run_id>/metrics.json` | mAP50-95, mAP50, precision, recall on test-dev (measured once) |
| `yolo_trials/`, `optuna/` | every trial (weights per epoch) and the study, used to resume |
| `spec.md`, `config/`, `logs/` | a copy of the run's state |

### Example 3: the pipeline on a rented GPU machine

```bash
mkdir churn-ssh && cd churn-ssh && zgpu init
ssh -p 22022 -i ~/.ssh/id_ed25519 root@203.0.113.10 nvidia-smi    # key login works?
zgpu run --host root@203.0.113.10:22022 --key ~/.ssh/id_ed25519 --max-hours 2 \
  --url https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv \
  --prompt "Predict Churn, optimise F1, 30 trials"
```

The Optuna study, best model and metrics stay in `~/zgpu/state/<project>/` on the machine and are copied to `runs/<project>/` here after every trial. The job is detached: if the connection drops zgpu reconnects, and `zgpu remote follow` picks it up again later. On a fresh machine, the same command sends the study back and tuning resumes. To keep the settings, put `compute.backend: ssh` and an `ssh:` section in `config/experiment.yaml`.

## Configuration

Everything lives in `config/experiment.yaml`, a flat YAML file that people and agents can read and edit:

- **Agent commands:** `bridge.target` (default target), `bridge.max_hours` (default Colab cap), `targets:` (named ssh machines).
- **Kaggle:** `kaggle.gpu`, `kaggle.max_hours` (per run, max 12), `kaggle.internet`, `kaggle.datasets`, `kaggle.competitions`, `kaggle.models`, `kaggle.username`.
- **Colab:** `colab.gpu`, `colab.gpu_fallbacks` (for example `[L4]`), `colab.alloc_retries`, `colab.session`.
- **Pipeline budget:** `tuning.n_trials`, `tuning.timeout_minutes`, `tuning.target_score` (stop early), `colab.max_runtime_hours`.
- **Pipeline backend:** `compute.backend: colab` or `ssh`, with `ssh:` (host, user, port, key_path, workdir, max_runtime_hours, sync_back, rclone_remote).
- **Planner:** `agent.default: agy`, `agent.fallback: claude`, `agent.timeout_seconds`.
- **LOCKED:** `split:` and `evaluation:`. Agents must not change them unless you ask.

## What zgpu guarantees

- **Credentials** live in `~/.zgpu/` (folder 0700, files 0600) or the OS keyring, never in the repo, and are never printed. `zgpu push` never sends `.env`, keys or token files.
- **Runtimes don't linger:** every `zgpu up` runtime has a cap, enforced by a local watchdog, a check in every zgpu command, and a timer on the VM. The pipeline always stops its own runtime in a `finally` block.
- **SSH is key-only:** no passwords in config, keys must live outside the workspace (usually `~/.ssh`), and `runs/`, `*.pem`, `id_*` are git-ignored.
- **The pipeline doesn't leak:** seeded splits, the test split is used only in `zgpu eval`, and a changed split fingerprint is refused. Planning agents only return a JSON plan; zgpu drops changes to LOCKED sections and to `compute`/`ssh`. Rules for every agent: [AGENTS.md](AGENTS.md).

## Safety notes

zgpu leaves these to you:

- **A mounted Colab runtime sees your whole Google Drive,** so code an agent writes can read or delete anything in it. The safest setup is a separate Google account that only holds training data.
- **On an ssh target, the agent has the full rights of that SSH user.** Use a dedicated user without sudo.
- **A Kaggle run cannot be stopped from zgpu.** Once started it uses your weekly GPU quota until it ends or you cancel it on kaggle.com. Keep `kaggle.max_hours` short. The Kaggle script zgpu creates is private by default (`kaggle.private`).
- **An agent's own evaluation code can leak** (for example, scoring on data it trained on). For results that matter, re-score them with the locked `zgpu eval`.

## FAQ

<details>
<summary><b>Google asks me to authorize Drive again and again</b></summary>

Each new runtime needs its own Drive mount. Start one with `zgpu up` and keep it: `push`, `exec`, `zgpu run`, `zgpu profile` and `zgpu data fetch` all reuse it, so you authorize once per session.
</details>

<details>
<summary><b>Colab says "Allocation refused (precondition failed)"</b></summary>

Colab has no runtime of that kind for you right now, usually because the free GPU quota is used up or an old runtime is still running.

1. Run `zgpu status` (or `colab sessions`) and stop leftovers with `zgpu down` or `colab stop -s <name>`.
2. Wait a few hours and run the same command again.
3. For tabular or text work, use a CPU runtime: `--gpu cpu`.
4. With Colab Pro, try `--gpu L4`, or set `colab.gpu_fallbacks: [L4]`.
5. Or run on Kaggle's free GPU: `-t kaggle` (see [Kaggle](#kaggle--t-kaggle)).
6. Or run on your own machine: `-t gpu0`.
</details>

<details>
<summary><b><code>zgpu auth</code> doesn't open a browser</b></summary>

That's expected: Google's Colab CLI prints a link instead. Open it in any browser (another device is fine), allow access, then paste the code it shows into the terminal. The first Drive mount on a runtime may print one more consent link; press Enter after it.
</details>

<details>
<summary><b>What happens if my connection drops?</b></summary>

Jobs run detached on the runtime or machine, so they keep going. Run `zgpu logs -f` to follow again. For the pipeline, run the same command again: the Optuna study and best model are already saved, the interrupted trial is retried with the same parameters, and YOLO resumes from `last.pt`.
</details>

<details>
<summary><b>Does it work on Windows?</b></summary>

Google's Colab CLI runs on Linux and macOS only, so use WSL with `install.sh`. `install.ps1` installs only `zgpu` (useful for `init`, `check`, `status` and ssh targets).
</details>

<details>
<summary><b>How do I chart the pipeline's trials?</b></summary>

Download the study from Drive (`MyDrive/zgpu/<project>/optuna/<project>.db`), then:

```bash
pip install optuna-dashboard
optuna-dashboard sqlite:///path/to/<project>.db
```
</details>

## Updating

```bash
zgpu update --check     # is there a newer version? (exit 0 = up to date, 3 = newer available)
zgpu update             # update, then shows old -> new version and commit
```

- **Installed with `install.sh`, `install.ps1`, `uv tool`, `pipx` or `pip install git+...`:** reinstalls the branch or tag you installed (usually `main`) with the same tool and the same extras. `--ref <tag>` switches to another branch or tag.
- **A git clone with `pip install -e .`:** runs `git pull --ff-only` and reinstalls only when `pyproject.toml` changed. If you changed tracked files (for example `config/experiment.yaml`), nothing is pulled: commit them, or run `git stash && zgpu update && git stash pop`.
- Your logins in `~/.zgpu/`, your config and your runs are never touched. A runtime or job that is running keeps running.
- Once a day, in the background, zgpu checks GitHub and other commands print one line when a newer version exists. It only shows in a terminal (not in agent or CI output), never slows a command and works offline. Turn it off with `zgpu update --notify off` or `ZGPU_NO_UPDATE_CHECK=1`.
- Windows: Windows can't replace a running `zgpu.exe`, so `zgpu update` prints the command to run after it exits.

## Other ways to install

```bash
pip install "git+https://github.com/joshungpv/Zero-gpu-trainer"        # or: uv tool install / pipx install
pip install google-colab-cli                                            # Colab CLI, Python >= 3.12
```

- Pick a branch or tag: `curl ... | ZGPU_REF=<tag> bash`. Skip the Colab CLI: `curl ... | bash -s -- --no-colab`. To update, run `zgpu update` (or the install command again).
- Windows: `irm https://raw.githubusercontent.com/joshungpv/Zero-gpu-trainer/main/install.ps1 | iex`.
- Uninstall: `zgpu auth --logout` to remove credentials, then `uv tool uninstall zero-gpu-trainer` or `pipx uninstall zero-gpu-trainer`.

## Development

```bash
git clone https://github.com/joshungpv/Zero-gpu-trainer && cd Zero-gpu-trainer
pip install -e ".[dev]"
pytest -q tests                    # or: zgpu check
```

The smoke tests run on CPU with fake data. They cover the agent commands against a fake Colab CLI, a fake Kaggle CLI and fake ssh, full `zgpu run` passes on the local and ssh backends, the detection format converters, and fake agents and Ultralytics.

## License

- zero-gpu-trainer: [MIT](LICENSE).
- The `detection` template uses [Ultralytics YOLO](https://github.com/ultralytics/ultralytics), licensed **AGPL-3.0**. Check its terms (or Ultralytics' commercial license) before you ship it in a product or service.
- Example datasets belong to their owners (VisDrone, IBM Telco Customer Churn); check each license before use.
- The logo in `assets/logo/` is the project's own design, released under MIT.
