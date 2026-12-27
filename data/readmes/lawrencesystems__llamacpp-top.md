# llamacpp-top

A `top`-style terminal dashboard for **llama.cpp** servers — single-model and
**router mode** — and for **[Gufo](https://gufo.blog/)** on the same API. One file,
standard library only, **no web server and no extra port**: it reads the server's own
HTTP API plus the host's `sysfs`/`hwmon` and draws in your terminal.

[![ci](https://github.com/lawrencesystems/llamacpp-top/actions/workflows/ci.yml/badge.svg)](https://github.com/lawrencesystems/llamacpp-top/actions/workflows/ci.yml)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![python 3.8+](https://img.shields.io/badge/python-3.8%2B-blue.svg)](pyproject.toml)

![llamacpp-top showing two resident models with their own slot sets, per-model throughput, speculative-decoding acceptance by draft position, hardware telemetry and the server log](docs/dashboard.png)

*Real output from a box holding two models at once, captured under load — not a mock-up.*


## Features

- **Several resident models** — when the router holds more than one model at once
  (`--models-max N`), a `Models` overview plus **one Slots panel per model**, each with
  its own context fill, throughput and spec-decoding state; `--model <id>` (or `m`) focuses one
- **Slots** — per-slot context fill, and the **phase** (idle / prefill / generating), plus the
  sampling parameters actually in force and whether speculation is on for that request
- **Throughput** — prompt and generation averages, prompt-cache reuse, longest sequence,
  and a **live rate with a sparkline** derived from per-slot decode counters
- **Speculative decoding** — overall acceptance, **accepted tokens per draft round**, the
  **KV cache quantisation in force**, and **acceptance broken down by draft position**
- **Gufo as well as llama.cpp** — the engine is detected from the server itself, so the
  metrics, slots, throughput, hardware and log panels all work either way. On
  [Gufo](https://gufo.blog/) the speculative settings are read from its load log
  (`--unit gufo`), and where an engine publishes nothing the panel says so
- **Hardware** — GPU load, GTT/VRAM, clocks, power, temperature, CPU temperature, RAM, and
  a **memory split** (weights vs KV + buffers vs free). On a **multi-GPU** box every card
  gets its own block, so a second GPU is not invisible
- **Log** — the server's journal tail, severity-coloured, with **the age of every line**
  and anything older than two minutes dimmed, so a stale error cannot masquerade as a
  live one
- **Events** — model load/unload transitions as the router swaps models
- **Hints** — short, actionable nudges (acceptance near the break-even point, memory close
  to the ceiling, a slot near its context limit, requests queued)
- **Keyboard** — `p` pause, `r` reset history, `q` quit, and scrolling (below)
- **Fits a small terminal, htop-style** — the title bar and the `Models` summary are
  **pinned** at the top and the key hints at the bottom; only the body scrolls, so the
  frame never leaves you stranded. Scroll with `↑`/`↓`, the **mouse wheel**, `space`/`b`
  or `g`/`G`, and a `lines N-M of T` indicator shows where you are
- **Scriptable** — `--once`, `--json`, `--raw`, `--frames`

## Why another one

**Router mode is the point.** When `llama-server` runs with `--models-preset`, it
serves several models and proxies `/metrics` and `/slots` per model — those endpoints
then require a `?model=<id>` parameter and return
`400 model name is missing from the request` without it. Most monitors assume a
single-model server and therefore show errors or nothing on a router. This tool always
supplies the model, and falls back to the no-parameter form for single-model servers.

**More than one model at once.** A router started with `--models-max 2` (or more) keeps
several models resident simultaneously, and **each has its own slot set** — so a monitor
that reports only the first loaded model hides the rest, including all of their context
slots. This tool collects `/metrics?model=` and `/slots?model=` for *every* resident
model and draws a slot panel per model. It still never names an unloaded model, because
in router mode naming one orders a load that would evict a resident model.

**Speculative-decoding acceptance per draft position.** llama.cpp exposes
`spec_decode_num_accepted_tokens_per_pos_total{position="N"}`, and almost nothing
displays it. It is the number you tune `--spec-draft-n-max` with: if the last position
is accepted far less often than the first, a deeper draft is not earning its keep. On
one box, under long-form generation, position 0 was accepted **82.8%** of the time and
position 1 only **60.2%** — which is why draft depth 2 is marginal for prose.

**It does not invent readings.** If a sensor is missing it says so. If GPU telemetry is
absent (non-AMD, no driver counters) it degrades rather than printing zeros.

## Requirements

- **Python 3.8+** — no dependencies at all, nothing to build, no virtualenv
- A `llama-server` started with **`--metrics`** (see [Troubleshooting](#troubleshooting)) —
  or a **[Gufo](https://gufo.blog/) server**, which always serves metrics
- Linux or macOS for the hardware panels; the server panels work anywhere

## Install

The whole tool is one file. Download it and run it:

```sh
curl -fsSL https://raw.githubusercontent.com/lawrencesystems/llamacpp-top/main/llamacpp_top.py -o llamacpp-top
chmod +x llamacpp-top
./llamacpp-top
```

Or install it properly, so it is on your `PATH` and easy to update:

```sh
pipx install git+https://github.com/lawrencesystems/llamacpp-top
```

Or clone it and install by hand:

```sh
git clone https://github.com/lawrencesystems/llamacpp-top.git
sudo install -m 755 llamacpp-top/llamacpp_top.py /usr/local/bin/llamacpp-top
```

Then just run it — on a server with an API key in a conventional place, it finds the key
by itself (no flag, and usually no `sudo`):

```sh
llamacpp-top
```

### The API key

Looked for in this order, first hit wins:

1. `--key` (literal value)
2. `--key-file` (any path)
3. `$LLAMACPP_TOP_KEY`, then `$LLAMACPP_TOP_KEY_FILE`
4. `/etc/llama/api-key`
5. `~/.config/llamacpp-top/key`
6. `~/.config/llama/api-key`
7. `~/.llama/api-key`

The path it used is shown in the footer, so a discovered key is never a mystery. A
server with no auth needs no key at all. A `401` is reported as an authentication
problem with the fix, not as an unreachable server.

## Usage

```
llamacpp-top                              live dashboard on 127.0.0.1:8080
llamacpp-top --host 10.0.0.5 -i 1         another host, 1 s refresh
llamacpp-top --once                       one snapshot, for scripts or cron
llamacpp-top --once --json                machine-readable snapshot
llamacpp-top --raw                        raw Prometheus metrics, unparsed
llamacpp-top --key-file /etc/llama/api-key
llamacpp-top --port 8081 --unit gufo     a Gufo server, one model per process
```

| flag | meaning |
|---|---|
| `--host`, `--port` | where the server is (env `LLAMACPP_TOP_HOST`, `LLAMACPP_TOP_PORT`) |
| `--key`, `--key-file` | bearer token (env `LLAMACPP_TOP_KEY`, `LLAMACPP_TOP_KEY_FILE`) |
| `--model` | watch one model id; it must already be resident, or on Gufo any of its served names (env `LLAMACPP_TOP_MODEL`) |
| `--engine` | `auto` (default), `llamacpp` or `gufo`; detected from the server, so this only forces it (env `LLAMACPP_TOP_ENGINE`) |
| `-i`, `--interval` | refresh seconds (default 2) |
| `-n`, `--history` | sparkline history points (default 60) |
| `-W`, `--width` | force output width |
| `--once`, `--json` | snapshot mode, optionally as JSON |
| `--raw` | dump raw metrics and exit |
| `--frames N` | render N frames then exit (tests, screenshots) |
| `--unit NAME` | systemd unit to tail for the log panel (default `llama-server`; pass `gufo` on a Gufo box, which is also what lets its draft depth be read) |
| `--log-lines N` | log lines to show (default 6) |
| `--no-log` | hide the log panel |
| `--no-mouse` | disable mouse-wheel scrolling (keeps click-drag for text selection) |
| `--no-color` | plain output (also honours `NO_COLOR`) |

While running: **`p`** pause/resume, **`r`** reset history, **`m`** focus the next resident
model (when more than one is loaded), **`q`** quit (Ctrl+C also works). The **mouse wheel**
scrolls; pass `--no-mouse` to disable that and keep click-drag for text selection.

Scrolling — the dashboard is taller than most terminal windows. The **header** (title bar
+ `Models` summary) and the **footer** (key hints) stay pinned, and only the body scrolls,
the way htop keeps its meters in place:

| key | |
|---|---|
| `↓` / `j`, `↑` / `k` | scroll one row |
| wheel down / up | scroll three rows |
| `space` / `PgDn`, `b` / `PgUp` | scroll a page |
| `g`, `G` | top, bottom |

A `lines N-M of T` row appears while there is more of the body to see. The frame is also
never drawn wider than the terminal: an over-wide frame wraps, and every wrapped line
costs an extra row, which would make a short terminal worse.

When stdout is not a terminal the live view refuses to run — use `--once` (or
`--force`). This keeps it safe in cron and pipes.

## What it reads

| source | used for |
|---|---|
| `/v1/models` | loaded/unloaded state, per-model `context_length`, tags, **input modalities**, and each model's **effective launch arguments**. On Gufo: its build, weights path and modalities, with the repeated served names folded into one model. A **single-model** server publishes no `status` at all, so a status-less model is taken to be the running one |
| `/props` | the server's own **build** (`build_info`), which is right even for a remote `--host`. A local `/opt/llama.cpp/VERSION` or `llama-server --version` is used only when the server is this machine |
| `/metrics?model=` | throughput counters, prompt-cache reuse, speculative-decode totals and per-position acceptance. `?model=` is router-mode only and is never sent to Gufo |
| `/slots?model=` | per-slot context occupancy, live decode counters, and the **sampling parameters actually in force** |
| `hwmon`/`sysfs` | GPU load, GTT/VRAM, clocks, power, temperature; CPU temperature; RAM; load average |
| `nvidia-smi` | the same figures for NVIDIA, **every card** on a multi-GPU box, with `[N/A]` fields skipped rather than fatal |
| `systemctl` | the server unit's uptime (optional; skipped if unavailable) |

## Notes and limitations

- **`--metrics` is required** on llama.cpp. Without it the endpoint 404s and the panels will
  be empty. Gufo always serves it.
- **A single-model server reports no `status`** on `/v1/models` — the router is what adds
  that field — so a model without one is read as the model this process serves, i.e. running.
  That is what gives `llama-server -m model.gguf` its Slots and Throughput panels. On a
  router every model carries a `status`, and those still decide.
- **On Gufo the acceptance-by-draft-position row cannot be drawn**, and says so. llama.cpp
  publishes `spec_decode_num_accepted_tokens_per_pos_total`; Gufo publishes draft totals and
  nothing per position. The rest of that panel works — `--unit gufo` reads `speculative=` and
  `draft_limit=` from its load log, which is where Gufo puts the settings it exposes on no
  HTTP route at all.
- **Gufo reports no KV-cache quantisation**, so that line says so rather than assuming `f16`.
- **Gufo serves one model per process**, so there is no resident/unloaded distinction and no
  `--models-max`. Everything `/v1/models` lists is live, its repeats are
  `--served-model-name` aliases of the same model, and no request carries `?model=` (which on
  llama.cpp is the one request that can order a LOAD).
- **GPU power is an averaged sensor.** On AMD it lags ~10-30 s behind a change in load,
  so a reading taken immediately after work stops is high. The dashboard polls
  continuously so it settles, but a `--once` snapshot right after a burst will overstate
  idle power. Measured on one box: 11-12.7 W read 5 s after load versus **6.4 W** once
  settled.
- **The metric counters advance on request completion**, so cumulative averages update
  in steps. The "right now" rate is therefore derived from per-slot decode counters
  instead, which do advance mid-generation.
- **GPU load on AMD** (`gpu_busy_percent`) reports 0% when idle and tracks fine under
  inference, but it is a graphics-pipe metric and can under-report some compute. Power
  and temperature are the more trustworthy load signals.
- **Hardware support is best-effort**: AMD via `amdgpu` sysfs, NVIDIA via `nvidia-smi`.
  Everything server-side is vendor-independent.
- **NVIDIA multi-GPU is read card by card**, and each field is parsed on its own. Mining
  and compute cards return `[N/A]` for values the driver does not expose — `power.draw`
  and `clocks.sm` especially — so an unreadable field is omitted rather than blanking the
  panel, and the other cards are still drawn.
- Context accounting differs by architecture. On a hybrid model (linear-attention /
  SSM layers mixed with full attention) most layers have a *fixed-size* state that does
  not grow with context, so a large context costs far less memory than the layer count
  suggests.

## Troubleshooting

| what you see | what it means |
|---|---|
| `authentication failed (HTTP 401)` | The server needs an API key and none was found. Pass `--key-file`, or see [The API key](#the-api-key). |
| `HTTP 404` on `/metrics` | The server was started without `--metrics`. Add it and restart. |
| `400 model name is missing from the request` | A router-mode server that this tool failed to supply `?model=` to — please open an issue. |
| `cannot reach the server` | Wrong host/port, or the server is not running. The hint names the `--unit` being watched. |
| Spec column reads `not reported` | The engine publishes no spec type. On Gufo that is expected unless `--unit` names its unit, which is where the setting is logged. |
| `by draft position: not published by this engine` | Not a fault — Gufo reports draft totals only. See [Notes](#notes-and-limitations). |
| Panels are empty but the header works | `--metrics` again; the counters come from that endpoint. |
| Power looks high right after a burst | The GPU power sensor is averaged and lags ~10-30 s. Let it settle. |

## Tests

No server and no network needed — the pure helpers carry the logic that fails silently
when it is wrong:

```sh
python -m unittest discover -s tests -v      # 150 tests
```

CI runs them on Linux (3.11, 3.13) and macOS (3.12) — and on **3.8**, the declared
floor, inside the upstream container, because GitHub's hosted runners no longer carry
a Python that old. Without that job the `requires-python` floor would be an untested
claim.

## Contributing

Issues and pull requests are welcome. Please run the tests before opening a PR, and
describe the llama.cpp build (`llama-server --version`) you tested against — the server
API has moved a lot, and a bug is often a version difference.

## Prior art and credits

Built after looking at what already exists, and deliberately borrowing the good ideas.
If you want a different take on the same problem, these are worth your time:

| idea | borrowed from |
|---|---|
| per-slot phase (idle / prefill / generating) | [pjl3dm/llama-top](https://github.com/pjl3dm/llama-top) |
| accepted tokens per draft round | [pjl3dm/llama-top](https://github.com/pjl3dm/llama-top) |
| showing the KV cache quantisation in force | [pjl3dm/llama-top](https://github.com/pjl3dm/llama-top) |
| server log tail inside the dashboard | [pjl3dm/llama-top](https://github.com/pjl3dm/llama-top), [TobiaszJ/llama-top](https://github.com/TobiaszJ/llama-top) |
| keyboard controls (pause, reset) | [TobiaszJ/llama-top](https://github.com/TobiaszJ/llama-top) |
| memory composition (weights vs KV vs free) | [gradash/llama-server-dashboard](https://github.com/gradash/llama-server-dashboard) |
| live per-slot sampling parameters | [zerollama-dashboard](https://github.com/jungrok5/zerollama-dashboard) |
| showing each model's effective launch arguments | [zerollama-dashboard](https://github.com/jungrok5/zerollama-dashboard) |
| prescriptive tuning hints | [zerollama-dashboard](https://github.com/jungrok5/zerollama-dashboard) |
| per-model throughput lanes | [lsmtop](https://github.com/chrismarentette/lsmtop), [llm-tps](https://github.com/sjanzon/llm-tps) |

What this adds beyond them: **router mode as the primary case** (`?model=` on `/metrics`
and `/slots`), **per-draft-position acceptance**, vendor-agnostic hardware with a
unified-memory (`GTT`) focus, and `--once` / `--json` / `--raw` / `--frames` so it can be
scripted and tested.

## Licence

MIT — see [LICENSE](LICENSE).

`llamacpp-top` is an unofficial community tool. It is not affiliated with, endorsed by,
or part of either the [llama.cpp](https://github.com/ggml-org/llama.cpp) or the
[Gufo](https://github.com/gufo-org/gufo) project.
