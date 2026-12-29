# KiCad agent

Turns a board description into a KiCad 9 schematic and PCB, using a local LLM (Qwen through llama.cpp). It splits the
brief into modules, designs each one, applies the board rules, places and routes the PCB, and saves the project to the
NAS and Forgejo. Version: agent-rules v5.0 + plan-fix v1.15.

## What is where

| Folder | Runs on | What it does |
|---|---|---|
| `agent/` | LLM-Machine | The agent: planning, module design, board rules, layout step, saving |
| `parts-server/app/` | cnat | Parts server (MCP + OpenAPI, port 8765): library search, datasheets, symbols, footprints |
| `parts-server/part_maker/` | cnat | Makes missing symbols and footprints from datasheets, with checks |
| `parts-server/bom_pn/` | cnat | Manufacturer part numbers for every BOM line, from DigiKey |
| `freerouting/` | cnat | Installs the autorouter |
| `windows-worker/` | Windows PC | Optional: places and routes boards when LLM-Machine can't |
| `ci/` | cnat | KiCad container for Forgejo Actions: ERC, DRC, Gerbers, renders, BOM and PNP files |
| `brief-builder/` | cnat | Web page that turns a prompt into the .md brief for the agent |
| `docs/` | | Notes for each update, with all settings |

`pcb_build.py`, `pcb_placer.py`, `pcb_check.py`, `pcb_fix.py`, `copper.py`, `power_tree.py`, `fab_rules.py` and `teardrops.py` are in the agent and run in a KiCad container:
on LLM-Machine, else on a Windows PC, else on cnat (see [plan-fix v1.13](docs/plan-fix-v1.13.md)).

The 8080 web page that starts the agent is a separate repo, `llm-dashboard`. The files in `parts-server/app/` are the
part of ClusterHub that the parts server needs, not all of ClusterHub.

## Install or update the agent

From the Mac, in the folder that holds this repo:

```
scp -r kicad-agent/agent <user>@<LLM-Machine address>:~/kicad-agent-new
```

On LLM-Machine:

```
bash ~/kicad-agent-new/install.sh
```

The installer checks that the new code imports, backs up the old code and keeps your settings. To undo the last install, run
`bash ~/kicad-agent/rollback_repo_install.sh`.
On a machine that never had the agent, also:

1. Copy the four files in `agent/config/` to `~/.config/kicad-agent/` without `.example`, fill them in, `chmod 600` them.
2. Set up SSH without a password from LLM-Machine to cnat, for a user in cnat's docker group.
3. Install `smbclient`, `git`, `ngspice` and the KiCad libraries.

On LLM-Machine, once: `bash ~/kicad-agent/setup_kicad_host.sh`. It gets the KiCad container and Freerouting, so boards are built there.

On cnat, once: `bash freerouting/install-freerouting.sh`, and build the CI image with `docker build -t kicad-ci:latest ci`.
`part_maker` and `bom_pn` have their own `install_cnat.sh`. They need an existing ClusterHub in `/opt/clusterhub`.

## Use

On LLM-Machine, in `~/kicad-agent`, with `LLAMA_API_KEY` set:

```
.venv/bin/python3 run.py "a 5 V to 3.3 V board with one LED, 40 x 30 mm, 2 layers"
.venv/bin/python3 rebuild_pcb.py <design> "put J901 on the right edge"
.venv/bin/python3 rebuild_pcb.py <design> --save-only
.venv/bin/python3 add_teardrops.py <design or file.kicad_pcb>
.venv/bin/python3 review_design.py <design> [brief.md]
.venv/bin/python3 complete_bom.py <design> [brief.md]
```

`LLAMA_URL` (default `http://127.0.0.1:8090`) changes the model server.

## Addresses

No network addresses are in this repo. The agent and the brief builder read them from
`~/.config/kicad-agent/machines.env` (`KICAD_PI`, `NAS_SHARE`, `LLM_HOST`). When you update an agent that has the
addresses in its code, `install.sh` copies them into that file first. On cnat, set `PM_REVIEW_URL` and `LAN_CIDR` in
`/etc/clusterhub.env` if the defaults don't fit.

## Tests

`cd parts-server/part_maker && python3 tests/run_tests.py && python3 tests/run_tests_v19.py` (needs `pdfplumber`).

## Secrets

No keys belong in this repo. They live in `~/.config/kicad-agent/` on LLM-Machine and `/etc/clusterhub.env` on cnat.
`.gitignore` blocks `*.env` and `*.cred`.
