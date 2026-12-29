# SIMPLIS Agent Bridge (`simplis-agent-bridge`)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue.svg)](pyproject.toml)
[![MCP: FastMCP stdio](https://img.shields.io/badge/MCP-30%20tools%20(stdio)-teal.svg)](#local-mcp-server-30-tools)

English | [简体中文](README_zh.md)

**Local AI Agent automation, closed-loop compensator auto-tuning, Monte Carlo / corner sweeping, and deterministic schematic generation toolchain + FastMCP Server for commercial SIMetrix / SIMPLIS (<= 9.1) on Windows.**

> **Disclaimer & License Notice**  
> This is an **unofficial, independent open-source community project**. It is **not affiliated with, endorsed by, or sponsored by SIMetrix Technologies Ltd. or SIMPLIS Technologies Inc.** `SIMetrix` and `SIMPLIS` are registered trademarks of their respective owners.  
> This repository contains **no commercial binaries, models, symbols, or license circumvention**. It interacts exclusively with documented CLI/script interfaces of a **legally licensed, locally opened commercial SIMetrix/SIMPLIS GUI** for single-user local desktop automation. Users are solely responsible for complying with their SIMetrix/SIMPLIS EULA.

---

## Why This Exists

SIMetrix/SIMPLIS <= 9.1 does not provide an embedded Python API (`import simetrix`), and raw LLM-generated schematic coordinates routinely break net connectivity. `simplis-agent-bridge` bridges that gap cleanly:

1. **Zero Source Contamination**: Never modifies user schematics, sub-blocks, or libraries (safe on read-only UNC/NAS vaults). Every simulation stages isolated copies into `workdir/<job_id>/` — including multi-level `.sxcmp`/`.sxsch` trees and `.INCLUDE`/`.LIB` files.
2. **Closed-Loop Verification & Auto-Tuning**: Drive POP / AC Bode / TRAN simulations, automatically recover non-convergent POP via native `.TRAN` warm-up + `.OPTIONS POP_USE_TRAN_SNAPSHOT`, extract power-electronics metrics ($f_c$, PM, GM, ripple, soft-start, load-step, ZVS, efficiency), and auto-tune compensators in log-space with E24 snapping.
3. **Deterministic Schematic Generation & Patching**: Decouple the LLM from fragile canvas coordinates via `YAML topology spec -> deterministic layout compiler -> .sxscr -> .sxsch + Netlist /diag audit`, using empirically calibrated local symbol pin coordinates (`pin_calibrator.py`), plus safe incremental patching (`schematic_patcher.py`) on existing schematics.
4. **30-Tool Local MCP Server (`stdio`) + Design-First Sizing, S/Z/FRA Stability & Hierarchical `.sxcmp` Lifecycle**: Zero listening ports by default, ~0% CPU when idle, never spawns duplicate GUI instances (`gui_reuse_only`), supports first-principles converter sizing & compensator synthesis (`simplis_design_calc`), time-domain Lock-In FRA (`simplis_analyze_fra`), three-track S/Z/POP-AC/FRA physical attribution (`simplis_compare_stability`), bilingual CN/EN symbol search, NetGraph diff, active-window awareness (`schematic="active"`), GUI window governance, dual SIMPLIS / SPICE engines, async background jobs, and the full `.sxcmp` hierarchical component builder / WYSIWYG HTML editor suite.

---

## Showcase

Closed-loop synchronous Buck (12 V → 1.05 V / 1.2 MHz, voltage-mode Type-III compensator) generated deterministically from YAML and verified via a 5-case L/C parameter sweep (10 isolated SIMPLIS runs in 22 s):

| Generated Closed-Loop Sync Buck Schematic | 5-Case L/C Sweep — Loop Gain (Bode Overlay) |
| :---: | :---: |
| ![Generated Closed-Loop Sync Buck Schematic](docs/assets/buck_closed_loop_schematic.png) | ![5-Case L/C Sweep Bode Overlay](docs/assets/buck_lc_sweep_bode.png) |

**5-Case L/C Sweep — 0.3 A ↔ 2.7 A Load Transient Overlay (Overview + Zoomed Step-Up/Down + Inductor Current)**

![5-Case L/C Sweep Load Transient Overlay](docs/assets/buck_lc_sweep_transient.png)

<details>
<summary>View Full Project Overview Poster (Chinese)</summary>

![SIMPLIS Agent Bridge Overview Poster](docs/assets/poster_overview_zh.png)

</details>

---

## Prerequisites

1. **Windows** with a legally licensed commercial **SIMetrix / SIMPLIS (<= 9.1)** installation *(Free Elements edition is unsupported because scripting is disabled by the vendor)*.
2. **Python 3.11+** (`pip install -r requirements.txt` or `pip install -e .`).
3. **One open `SIMetrix/SIMPLIS` GUI window** before running GUI-backed tools *(zero-GUI read-only tools work even when SIMetrix is closed)*.

---

## Quick Start

```powershell
# 1. Install dependencies
pip install -r requirements.txt

# 2. Probe local SIMetrix/SIMPLIS install & generate local config.yaml
#    (Ensure one SIMetrix/SIMPLIS GUI window is open first)
python -X utf8 src/env_probe.py

# 3. [Required once before building schematics from scratch]
#    Empirically calibrate symbol pin offsets from your local SIMetrix installation -> data/symbol_pins.json
python -X utf8 src/pin_calibrator.py
```

### Everyday CLI Examples

```powershell
# Zero-GUI static schematic lint & cross-layer .VAR/.GLOBALVAR override resolution
python -X utf8 src/runner.py --schematic "<path/to/circuit.sxsch>" --lint-only

# Zero-GUI search over local .sxslb symbols and .lb/.lib subcircuit models
python -X utf8 src/library_index.py "vco" --simplis-only

# Isolated POP + AC + TRAN run with component & .VAR overrides (+ native POP auto-recovery)
python -X utf8 src/runner.py `
  --schematic "<path/to/circuit.sxsch>" `
  --analyses pop,ac,tran `
  --param C1.C=330u --var FXOVER=80k

# Extract AC Bode / TRAN metrics + custom .meas expressions + power-stage ZVS/efficiency
python -X utf8 src/metrics.py `
  --ac-csv workdir/<job_id>/ac_bode.csv `
  --tran-csv workdir/<job_id>/tran.csv `
  --meas il_rms="rms(IL)" --power-stage `
  --bode-png output/bode.png --tran-png output/tran.png

# Grid / Corner / Monte Carlo + Worst-Case parameter sweep -> Markdown report + plots
python -X utf8 src/sweep.py --sweep-config examples/sweep_config.yaml
python -X utf8 src/sweep.py --sweep-config examples/monte_carlo_config.yaml

# Automated closed-loop compensator optimizer (+ E24 standard value snapping)
python -X utf8 src/auto_tune.py --tune-config examples/auto_tune_config.yaml

# Build deterministic .sxsch from YAML + Netlist /diag + PNG preview + SIMPLIS verification
python -X utf8 src/schematic_gen.py `
  --spec examples/buck_spec.yaml `
  --out output/sync_buck_generated.sxsch `
  --preview-png output/sync_buck_generated_preview.png `
  --verify-sim --tran-png output/sync_buck_generated_tran.png

# Build descendable hierarchical .sxcmp component (symbol + internal modports + TabValueDialog)
python -X utf8 src/component_gen.py `
  --spec examples/component_vr_ctrl_36pin_side.yaml `
  --out output/VR_CTRL_36PIN_SIDE.sxcmp `
  --parent-demo output/VR_CTRL_36PIN_SIDE_demo.sxsch

# Launch local token-protected WYSIWYG HTML component editor (127.0.0.1 only)
python -X utf8 src/component_editor.py --root "<path/to/workspace>" --port 8765

# Sync updated .sxcmp symbol template/visibility to already-placed parent .sxsch instances
python -X utf8 src/component_instance_sync.py "<component.sxcmp>" "<parent.sxsch>"
```

---

## Local MCP Server (30 Tools)

`src/mcp_server.py` runs over `stdio` (starts/stops with your Agent client, zero background daemon ports).

| MCP Tool | GUI Needed | Description |
| :--- | :---: | :--- |
| `simplis_check_env` | Optional | Verify SIMetrix installation, running GUI PIDs, 4 s liveness ping, and `config.yaml` |
| `simplis_gui_control` | Yes | List SIMetrix windows, dismiss modal/error/status popups, or capture live window PNG snapshot (`return_image=True`) |
| `simplis_get_active_context` | Yes | Query currently open schematics, active schematic path, selected REFs, and loaded memory data groups |
| `simplis_inspect_hierarchy` | No | Read-only inspection of multi-level `.sxsch`/`.sxcmp` trees, `.VAR`/`.GLOBALVAR`, instances & probes (supports `schematic="active"`) |
| `simplis_lint_schematic` | No | Static schematic linter + cross-layer `.VAR`/`.GLOBALVAR` effective-value & shadowing resolver |
| `simplis_summarize_topology` | No | Zero-GUI reverse semantic topology & net-to-pin extractor (or NetGraph diff when `compare_with` is set) |
| `simplis_search_library` | No | Bilingual (CN/EN) search over local `.sxslb` symbols and `.lb`/`.lib` subcircuits (returns pins, templates & aliases) |
| `simplis_patch_schematic` | ASCII: No / Mount: Yes | Safe incremental patcher (`set_prop`, `set_var`, `strip_print_all`, `disable_probe`, `add_vprobe`, `add_shunt_rc`, `add_ac_injection`) |
| `simplis_design_calc` | No | First-principles converter sizing (`buck`/`boost`/`buck_boost`/`flyback`/`llc`), Type-II/III/OTA/digital PID synthesis, PCM/ACOT checks |
| `simplis_run_sim` | Yes | Isolated **SIMPLIS** (POP/AC/TRAN + POP snapshot recovery) or **SIMetrix SPICE** (`.OP`/`.DC`/`.AC`/`.TRAN`) run; supports `schematic="active"` |
| `simplis_query_results` | Yes | Zero-rerun inspection/export/operating-point summary from loaded memory groups or disk `.sxdat` files |
| `simplis_extract_metrics` | No | AC Bode (`fc`/PM/global-min GM across all phase crossings) & TRAN metrics + PNG (supports `.csv.gz` & `return_image=True`) |
| `simplis_analyze_fra` | No | Time-domain Lock-In quadrature DFT FRA on transient CSVs for nonlinear/digital/ACOT/Verilog loops (`return_image=True`) |
| `simplis_compare_stability` | No | S/Z-domain pole radius & LCO check + 3-track Bode comparison (Theory vs POP+AC vs FRA) with physical delay/gain attribution |
| `simplis_measure` | No | Safe AST `.meas` expression engine (`rms`/`avg`/`integ`/`freq`/`duty`/`pp`/`pk`) + stress / efficiency / ZVS check |
| `simplis_sweep_params` | Yes | Grid / Corner / Monte Carlo + Worst-Case sweep (3σ yield & histograms; supports `async_mode=True`) |
| `simplis_auto_tune` | Yes | Log-space Nelder-Mead compensator tuning + E24 snapping + before/after Bode PNG (`async_mode=True`, `return_image=True`) |
| `simplis_jobs` | No | Manage async background jobs (`action="list"|"status"|"cancel"`) with persistent `status.json` |
| `simplis_build_schematic` | Yes | Compile YAML spec -> Dual-Rail / isolated-LLC / template `.sxsch` + `Netlist /diag` (`return_image=True`) |
| `simplis_build_component` | Yes | Build descendable `.sxcmp` hierarchical component (`coordinate`/`sides` pin layout + `modport` + `TabValueDialog`) |
| `simplis_component_read` | No | Parse ANY existing `.sxcmp` into a component-agnostic editable YAML manifest (`simplis-component-edit/v1`) |
| `simplis_component_read_yaml` | No | Read an edit-manifest YAML or component-builder YAML directly (zero-GUI) |
| `simplis_component_bind_yaml` | No | Non-destructively bind a builder YAML's `parameter_dialog` to an existing `.sxcmp` as a derived edit manifest |
| `simplis_component_preview` | No | Validate an edited component manifest and preview line-level symbol/`.GLOBALVAR` changes + unified diff |
| `simplis_component_apply` | No | Patch only affected outer-symbol & `.GLOBALVAR` lines with byte-exact backup, `.lck`/stale/reference guards |
| `simplis_component_sync_instances` | No | Sync updated `.sxcmp` `SIMPLIS_TEMPLATE` & display flags to placed parent `.sxsch` instances (preserving values) |
| `simplis_component_editor_start` | No | Start local `127.0.0.1` token-protected WYSIWYG HTML component dialog/layout editor and return clickable URL |
| `simplis_component_editor_stop` | No | Stop local HTML component editor services started in this MCP process |
| `simplis_exec_script` | Yes | Guarded native `.sxscr` script escape hatch with timeout, `AbortSIMPLIS`, and variable capture |
| `simplis_diagnose_log` | No | Categorize SIMPLIS `.err` / `.dbg` logs into structured root causes and actionable fix hints |

### MCP Client Configuration (Claude Code / Antigravity / Cursor)

Add the following entry to your `.mcp.json` (or IDE MCP config):

```json
{
  "mcpServers": {
    "simplis": {
      "type": "stdio",
      "command": "python",
      "args": [
        "-X",
        "utf8",
        "<path/to/simplis-agent-bridge>/src/mcp_server.py"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

> Also includes [`skill/SKILL.md`](skill/SKILL.md) — drop it into your Agent's skills directory for full SIMetrix/SIMPLIS 9.1 conventions and pitfall guardrails.

---

## Project Layout

```text
simplis-agent-bridge/
├── README.md / README_zh.md
├── LICENSE                       # MIT License
├── pyproject.toml
├── requirements.txt
├── config.example.yaml           # Sanitized config template (auto-generated into gitignored config.yaml)
├── data/
│   └── symbol_pins.example.json  # Schema template (generate local data/symbol_pins.json via pin_calibrator.py)
├── docs/assets/                  # Showcase preview & waveform PNGs
├── examples/
│   ├── buck_spec.yaml                      # 12V -> 3V 500kHz synchronous Buck topology YAML
│   ├── sweep_config.yaml                   # 2x2 compensator/cap grid sweep example
│   ├── auto_tune_config.yaml               # Compensator auto-tune config example
│   ├── monte_carlo_config.yaml             # Monte Carlo + worst-case tolerance study example
│   ├── component_param_dialog_example.yaml # Tabbed parameter dialog (.sxcmp) example
│   ├── component_vr_ctrl_36pin.yaml        # 36-pin coordinate-layout .sxcmp spec example
│   └── component_vr_ctrl_36pin_side.yaml   # 36-pin side-layout + TabValueDialog .sxcmp spec example
├── scripts/
│   └── verify.py                 # 5-stage deterministic offline verification gate (py_compile, ruff, domain, tests, audit)
├── skill/
│   └── SKILL.md                  # Reusable Agent Skill & SIMPLIS 9.1 troubleshooting playbook
├── src/
│   ├── env_probe.py              # Environment, license & delivery-method probe
│   ├── gui_bridge.py             # GUI window governance, snapshots, active context, zero-rerun queries & guarded script exec
│   ├── runner.py                 # Isolated staging, dual SIMPLIS/SPICE execution, POP snapshot recovery & static linter
│   ├── topology_summary.py       # Zero-GUI reverse semantic topology & net-to-pin connectivity extractor
│   ├── library_index.py          # Zero-GUI local .sxslb / .lb indexer & search
│   ├── schematic_patcher.py      # Safe incremental ASCII / GUI schematic patcher
│   ├── component_gen.py          # YAML -> descendable .sxcmp builder (outer symbol + modports + TabValueDialog)
│   ├── component_edit.py         # Existing .sxcmp -> YAML manifest -> validated line-level patch & .GLOBALVAR sync
│   ├── component_instance_sync.py# Sync updated .sxcmp template/visibility to placed parent .sxsch instances
│   ├── component_editor.py       # Local token-protected 127.0.0.1 WYSIWYG HTML editor service
│   ├── component_editor*.html    # Visual drag-and-drop dialog layout + form + raw YAML editor UI
│   ├── design_calc.py            # First-principles converter sizing, Type-II/III/PID synthesis, PCM/ACOT checks
│   ├── stability.py              # S/Z-domain poles, Tustin/ZOH, LCO criterion & 3-track physical Bode attribution
│   ├── metrics.py                # Bode (global-min GM), TRAN, Lock-In FRA, safe AST .meas, stress / efficiency / ZVS
│   ├── auto_tune.py              # Log-space compensator optimizer + E24 snapping
│   ├── sweep.py                  # Grid / Corner / Monte Carlo + Worst-Case runner & 3-sigma histograms
│   ├── jobs.py                   # Thread-backed async background job queue
│   ├── pin_calibrator.py         # Empirical local symbol pin calibrator -> data/symbol_pins.json
│   ├── schematic_gen.py          # Deterministic YAML -> .sxscr -> .sxsch compiler + Netlist /diag
│   ├── mcp_server.py             # 30-tool FastMCP stdio server
│   └── templates/                # Verified .sxscr script templates (SIMPLIS & SIMetrix SPICE)
└── tests/
    ├── test_offline.py           # Zero-GUI offline simulation/metrics/MCP regression suite (CI-ready)
    └── test_component_edit.py    # Zero-GUI offline .sxcmp edit, bind, instance-sync & HTTP editor suite
```

---

## Running Offline Verification Gate & Tests (No SIMPLIS Required)

```bash
# Run full 5-stage verification gate (py_compile, ruff, domain/contract checks, unit tests, leak audit)
python -X utf8 scripts/verify.py

# Or run all offline tests directly:
pytest tests/ -v
python -X utf8 -m unittest discover -s tests -p "test_*.py" -v
```

---

## Acknowledgments

- The hierarchical `.sxcmp` component builder, YAML manifest line-level patcher, parent-instance sync, and local WYSIWYG HTML dialog editor were integrated from [williamszy/simplis-agent-bridge](https://github.com/williamszy/simplis-agent-bridge) and adapted to this repository's `CloseSheet /noerr /force` governance, isolated workdir layout, self-contained CI test suite, and `verify.py` quality gate.
- The first-principles power-stage sizing engine (`design_calc.py`), S/Z-domain & three-track stability attribution engine (`stability.py`), Lock-In FRA concept, global-minimum GM rule, bilingual CN/EN device aliases, and expanded SIMPLIS/Verilog error diagnostic rules were adapted from [Liuxd-1230/simplis-automation](https://github.com/Liuxd-1230/simplis-automation) (MIT License).

---

## License

Released under the [MIT License](LICENSE).
