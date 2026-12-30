# labagent: launch and benchmark GPUs on any cloud

Open-source CLI to rent a GPU on any cloud, check that it is healthy, and measure how fast it is.

[![PyPI](https://img.shields.io/pypi/v/labagent)](https://pypi.org/project/labagent/)
[![Python](https://img.shields.io/pypi/pyversions/labagent)](https://pypi.org/project/labagent/)
[![CI](https://github.com/labagent-dev/labagent/actions/workflows/ci.yml/badge.svg)](https://github.com/labagent-dev/labagent/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)

**Your compute. Your clouds. One command.**

labagent launches GPUs in your own cloud accounts, with your keys, and deletes them when you're done. Move to another cloud by changing one flag. No platform to run, no lock-in.

**GPU clouds:** [plug in your API](https://labagent.dev/providers) and labagent developers can launch on you with the same command.

labagent finds the GPUs you can launch right now across clouds, rents the cheapest one that fits, and gives you JupyterLab or SSH. When you're done, one command deletes everything it created, so billing stops.

- One CLI for RunPod, Lambda, Nebius, Shadeform, JarvisLabs, AWS, Azure and Google Cloud
- Live GPU availability and prices from every cloud you have a key for, cheapest first
- One SSH key for every cloud
- Auto-delete timer (`--ttl`) on Shadeform, AWS and Google Cloud, so a forgotten GPU doesn't run all weekend. On RunPod, Lambda, Nebius and Azure it sets a planned end and you run `labagent delete`
- GPU benchmark, health check and burn-in test on any machine you can ssh to, with NVIDIA DCGM, nvbandwidth, vLLM and AIPerf
- Split one H100 into up to 7 isolated GPUs with MIG
- JSON output and an MCP server, so an AI agent can launch a GPU sandbox and delete it when the job is done

Free and open source (Apache-2.0).

## Install 
Mac
```bash
brew install pipx && pipx ensurepath
pipx install labagent
```
Windows
```powershell
# Install prerequisites & labagent
winget install Python.Python.3.14
Invoke-WebRequest -Uri https://bootstrap.pypa.io/get-pip.py -OutFile get-pip.py
python get-pip.py
python -m pip install labagent
```
Linux
```bash
pip install labagent
```
## Use
```bash
labagent offers               # GPUs you can rent now, with prices, cheapest first
labagent offers RTX4090       # one kind of GPU
labagent create gpu.yaml      # rent the machine in the file. Add --dry-run to see the steps first
labagent list                 # what you rented: ssh command, price, end time
labagent audit                # check the machine: driver, GPU errors, Docker, security. Read only
labagent audit demo --profile smoke      # a load test: smoke, burn, llm, or your own YAML file. Asks first
labagent delete demo          # stops the billing
```

`gpu.yaml`:
```yaml
name: demo
params:
  cloud: shadeform
  instance_type: RTX4090
  location: any
  hours: 2
  max_price: 1
```

You don't have to learn the settings: give [this prompt](docs/claude-prompt.md) to Claude and it writes the file.
Without a file: `labagent create demo --cloud shadeform --gpu RTX4090 --ttl 2h`.

Add `--json` for machine-readable output. The older commands (`labagent instance create`, `offer list`, `host bench` ...) keep working.

| Kind | What you get | Clouds |
|---|---|---|
| `vm` | A rented GPU VM with an ssh login, nothing installed. With `--app jupyter`, each MIG slice (or the whole VM) gets its own JupyterLab. [Guide](docs/gpu-notebooks.md) | Shadeform, Lambda, Nebius, JarvisLabs, AWS, Azure, Google Cloud |
| `container` | A rented GPU pod with the cloud's own JupyterLab and URL | RunPod, Nebius Devlab |

The cloud picks the kind; `--kind` is only needed to override it. Prices and SSH keys: [docs/compute.md](docs/compute.md).

## GPU benchmark, health check and burn-in test

Is the GPU you rent healthy, does it stay fast when it is hot, and how many tokens per second does it serve? `labagent audit` answers that on a machine you rented with labagent, or on any NVIDIA GPU machine you can ssh to. The machine needs its driver, and Docker with the NVIDIA Container Toolkit for the profiles:

```bash
labagent audit ubuntu@203.0.113.7                      # GPU health check: driver, GPU errors, Docker, open ports. Read only
labagent audit ubuntu@203.0.113.7 --profile smoke      # any profile below. Asks before it puts load on the machine
```

| Profile | What it tests | Tools | Time |
|---|---|---|---|
| `smoke` | Quick GPU server health check: security, GPU and PCIe health, CPU, RAM, disk, network, then a tiny model | NVIDIA DCGM level 2, nvbandwidth, AIPerf, sysbench, fio, vLLM | 15 to 20 minutes |
| `burn` | GPU burn-in: stress test, then every GPU at its rated power, with heat, power and clock over time | NVIDIA DCGM level 4 and its power test | about an hour |
| `llm` | LLM inference: four models from 9B to 120B, 1 to 32 users depending on the card. Tokens per second, time to first token, cost per million tokens | vLLM, NVIDIA AIPerf | depends on the GPU |
| `core` (from 0.4.8) | The machine test we publish: health, PCIe and GPU-to-GPU bandwidth, GPU memory, HPL, CPU, RAM, disk, network, then an hour at rated power. The load follows the card | ClusterMAX audit, NVIDIA DCGM, nvbandwidth, NCCL, STREAM, HPL, sysbench, fio | about 90 minutes (estimate) |
| `inference` (from 0.4.8) | LLM inference for the same report: `--profile core,inference` | vLLM, NVIDIA AIPerf | 30 to 40 minutes (estimate) |
| `b200-node` (from 0.4.8) | A full 8x B200 node: machine tests, a 15 minute burn-in, then hundreds of coding agents on a 510 GB model over all 8 GPUs | the same NVIDIA tools, SemiAnalysis AgentX (unofficial runs), vLLM, lm-evaluation-harness | about 4 hours (estimate) |

Each run writes a `report.md` and a `result.json`. Every result carries a comparison id (card, number of GPUs, power limit, ECC, test), so you only compare like with like. Your own test is a YAML file. [Guide](docs/host-bench.md).

**Published GPU cloud benchmarks**, with the raw data:

- [NVIDIA L4 on JarvisLabs](https://labagent.dev/benchmarks/nvidia-l4/jarvislabs): DCGM health check, burn-in, PCIe bandwidth and vLLM (preliminary, a short run)
- [RTX A6000 vs A100](https://labagent.dev/benchmarks/rtx-a6000-vs-a100-vllm): vLLM tokens per second and cost per token
- [All benchmarks, by card and neocloud](https://labagent.dev/benchmarks) and [cloud GPU prices](https://labagent.dev/gpus)

## What people use it for

- Fine-tune or serve an open model on whichever cloud has stock today
- Test a rented GPU node before you trust it with a long job, or compare the same card on two neoclouds
- Compare the same job across clouds without learning four consoles
- Give an AI agent a disposable GPU sandbox through MCP: read-only by default, create and delete only with `--allow` ([docs/mcp.md](docs/mcp.md))
- Use a throwaway GPU sandbox for AI development: break the environment, delete it, start clean
- Run a workshop or hackathon: one H100 becomes 7 private JupyterLabs, one per attendee

## Run a GPU cloud?

Want your cloud supported, or a template that runs on your GPUs? Open an issue or see https://labagent.dev/providers. Every provider gets the same support.

To show buyers how your nodes perform, run the same tests yourself, or [tell us about your GPUs](https://labagent.dev/list-your-gpus) to be benchmarked. Results are published as measured and cannot be bought.

## Web console

`console/` is an optional web console: instructors create and delete instances, participants open their notebooks, admins see cost and activity.
It runs on one machine next to labagent, in Docker: `cd console && cp labagent.env.example labagent.env && ./labagent-console up`.
[console/README.md](console/README.md). `pip install labagent` installs the CLI only.

## Workshops, hackathons and instructor-led training

Put the instance in one YAML file ([examples](examples/), [format](docs/launch-files.md)), create it before the session and delete it after, so you pay only for the hours used:

```bash
labagent create workshop.yaml    # app: jupyter in the file: one JupyterLab per GPU slice
labagent delete <name>              # the name: in workshop.yaml; removes everything create made
```

Apache-2.0. [SECURITY.md](SECURITY.md), [CONTRIBUTING.md](CONTRIBUTING.md). Use it from an AI client: [MCP server](docs/mcp.md). Maintained by [BeCloudReady](https://becloudready.com/).

## Need managed labs?

labagent is free and open source. If you run cohorts and would rather not run the environments yourself, BeCloudReady runs managed hands-on labs for a fixed price per cohort, and builds custom setups for your course.

* Trainers and training companies: we're taking a few design partners for early 2027 cohorts, at cloud cost. Details on /labs.
* GPU and cloud providers: want your cloud supported, or a hackathon or workshop driving developer adoption on your capacity? Open an issue or reach out through becloudready.com/labs.
