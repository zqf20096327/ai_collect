# Cubase MCP for Windows

**English** · [简体中文](README.zh-CN.md) · [Tool index](docs/TOOLS.md) · [Connect Cubase](#connect-cubase) · [Try offline](#try-it-offline) · [Feedback](#feedback) · [Contributors](#contributors)

## Choose your Cubase build

| Windows x64 | Release | Coverage | Start here |
| --- | --- | --- | --- |
| Cubase Pro 16.0.5.174 | **0.10.1** · 83 standard tools | MIDI, lyrics, articulations & Expression Map assignment, Note Expression, native Track Presets, Arranger chain repeats, stacks, modulation, mixing & stems | [Quick start](cubase16/QUICKSTART.md) · [Coverage](cubase16/COVERAGE.md) · [Changelog](cubase16/CHANGELOG.md) |
| Cubase Pro 15.0.30.287 | 2.0.0 · 81 standard tools | Projects, MIDI, audio, patches, automation, routing and export | [Tool index](docs/TOOLS.md) · [Install](#connect-cubase) |

The [cubase16/](cubase16/) directory contains the 16 client, native bridge and rollback instructions. The root tree still serves 15. Both can coexist with separate Python environments, bridges and service names. Check the exact build before installing. Other versions are unverified.

## Cubase 15 guide

Control **Cubase Pro 15** from Claude, Codex, Cursor or another local MCP client. The default profile includes **81 tools**, [8 resources and 6 prompts](docs/TOOLS.md#mcp-resources-8). Target a selection, a named track or an individual note, automation point or plug-in instance.

**Live control** requires Windows 10 or 11 x64 and a matching `Cubase15.exe` **15.0.30.287**. Build the native bridge from source. [Check compatibility](#connect-cubase) · [Usage terms](NOTICE.md)

**[2.0.0 upgrade guide](docs/UPGRADE-2.0.md)** · [Changelog](CHANGELOG.md) · [Test results](docs/VALIDATION.md) · [Trace an edit](docs/RECEIPTS.md)

Keep editing while an assistant works. For example, pressing Play during a batch lets note and fader edits continue. An observed handoff cancels a stale Stop. If a job ends between stems, `remaining_args` identifies the channels left to print.

## Cubase controls

| Cubase feature | Available operations |
| --- | --- |
| [Projects & history](docs/TOOLS.md#project--session-11) | Launch or connect to Cubase. Create, open, switch, save, copy and close projects. Check unsaved changes and step through project and MixConsole history separately. |
| [Project window](docs/TOOLS.md#project--session-11) | Read tracks, MIDI parts, audio events and the current selection. Select tracks of different types, MIDI parts, audio events or audio parts. Zoom to bars and hide the Lower Zone. |
| [Transport](docs/TOOLS.md#transport-tempo--markers-5) | Play, stop, locate by bar or second, set left and right locators, toggle cycle and metronome, jump to markers. |
| [Tempo, signature & marker tracks](docs/TOOLS.md#transport-tempo--markers-5) | Set a fixed tempo or edit jumps and ramps. Add, change or delete time signatures, position markers and cycle markers. |
| [Tracks & folders](docs/TOOLS.md#tracks-folders-parts--audio-events-16) | Create MIDI, instrument, audio, group, FX and folder tracks in batches. Rename, reorder, color, group, fold or delete. Switch mono/stereo where supported and load multi-track presets. |
| [MIDI parts](docs/TOOLS.md#tracks-folders-parts--audio-events-16) | Create, move, trim, slip, stretch, split, glue and delete parts. Copy notes with their CC events to another track or multiple positions. |
| [Audio events](docs/TOOLS.md#tracks-folders-parts--audio-events-16) | Import WAVs. Move, trim, split, duplicate groups or delete. Set event gain, mute, fades and crossfades. Edit gain and mute on supported Audio Part children. |
| [Key Editor](docs/TOOLS.md#midi-notes-expression--controllers-18) | Read selected notes. Edit pitch, velocity, release velocity, timing, length and mute. Write chords, transpose, apply legato, ramp velocity or quantize with triplets, strength and swing. |
| [MIDI controllers](docs/TOOLS.md#midi-notes-expression--controllers-18) | Edit CC, pitch bend, channel and poly pressure, program changes and SysEx. Draw CC ramps and change note or CC channels. |
| [Note Expression](docs/TOOLS.md#midi-notes-expression--controllers-18) | Read, add, edit and delete expression points on individual notes for supported VST3 instruments. |
| [MixConsole](docs/TOOLS.md#mixer-routing--automation-14) | Set faders, pan, mute and solo, with optional temporary changes and restore. Read channel peaks, clipping, master LUFS, LRA and true peak. |
| [Audio & MIDI routing](docs/TOOLS.md#mixer-routing--automation-14) | List native choices, route inputs and outputs, set MIDI ports and channels. Set send 1–8 destinations, levels, pan and pre/post fader. Connect plug-in sidechains. |
| [Automation](docs/TOOLS.md#mixer-routing--automation-14) | Edit volume, pan, mute, send levels and plug-in curves. Edit values, times and shapes by point ID. Move or replace a range. Show or hide used lanes. |
| [Channel Strip](docs/TOOLS.md#mixer-routing--automation-14) | Inspect all six slots, load or clear built-in modules and edit their parameters in batches. |
| [VST instruments & inserts](docs/TOOLS.md#plugins-synth-patching--kontakt-8-10) | Find, load and remove plug-ins. Inspect instances, move, reorder or bypass inserts and restore a previous order when the rack still matches. Set parameters in native display units where available or use normalized values. Read back the result. |
| [Presets & Kontakt 8](docs/TOOLS.md#plugins-synth-patching--kontakt-8-10) | Load presets. Snapshot, apply and restore supported synth patches on a track. Manage Kontakt 8 multis, slots, snapshots, control mappings and per-slot MIDI and output routing. |
| [MediaBay & local media](docs/TOOLS.md#media-export--batch-execution-7) | Query the local MediaBay cache. Search libraries by name, plug-in, key or BPM and preview WAVs. |
| [Import & export](docs/TOOLS.md#media-export--batch-execution-7) | Import or export a MIDI part. Mix down a bus, export named, selected or all channels as separate WAVs without toggling mute or solo, use Render in Place and verify WAV files. |

[All tool names and profiles](docs/TOOLS.md) · [Parameter schemas](docs/tools.full.json) · [Export options](docs/INTERACTION.md) · [Kontakt 8](docs/UPGRADE-1.3.md)

**Batch edits.** [`cubase_batch`](docs/STDIO-CLIENT.md) can pass the track ID from one step to the next, for example to create a group and route several channels to it. Each step reports its own result. Cubase controls undo history, so one batch can take several undo steps.

## File tools and optional extensions

- **Standard MIDI files.** Inspect, split and merge tracks offline.
- **Expression Maps.** In Cubase 15 `.expressionmap` files, set Attack Compensation (note advance) and Separation (switch lead) per Sound Slot. File edits leave MIDI notes and live track assignments untouched.
- **[Synth presets](docs/SYNTH.md).** Inspect, edit and compare supported Serum 2, Vital and Phase Plant files offline. The optional [synth host](extensions/synth-host/README.md) adds Init patches, reload checks and loudness-matched A/B auditioning with installed VST3s, including Spire and NEXUS. Support varies by plug-in.
- **[Cubase Listen](extensions/codex-listen/README.md).** Capture a bar or time range from a live bus and compare two takes at matched loudness. Requires a separate MCP entry point, a VST3 tap and a client that accepts audio.

Both extensions are off by default. Build them locally with your own [Steinberg VST 3 SDK](https://github.com/steinbergmedia/vst3sdk). The [maintenance profile](docs/TOOLS.md#maintenance-tools-maintenance-profile-only--3) separately adds three tools for window control, screenshots and Cubase commands.

## Try it offline

Use PowerShell with Git and 64-bit Python 3.12 or later on Windows. The commands below use Python 3.14 and the [tested dependency versions](constraints-tested.txt).

```powershell
git clone https://github.com/XDSK-Phase/cubase-mcp.git
cd cubase-mcp
py -3.14 -m venv .venv
$python = ".\.venv\Scripts\python.exe"
& $python -m pip install -c constraints-tested.txt .
& $python scripts/midi_roundtrip.py
```

Look for `PASS | Type 1 | 480 PPQ | 3 tracks | tempo, notes, channels and pedal events preserved`. The script starts a local MCP server and uses temporary files. It never opens Cubase.

For Python 3.12 or 3.13, select that version in the `py` command and install with `& $python -m pip install .` instead of the constrained install.

<details>
<summary>View the notes, pedal and tempo changes in the offline test</summary>

![MIDI test showing keys, bass and sustain. CC64 is released 113 ticks after the first notes end, before the tempo drops from 120 to 104 BPM.](docs/midi-roundtrip.svg)

**The pedal comes up 113 ticks after the keys.** Run the [offline MIDI example](scripts/midi_roundtrip.py) to split this file into tracks and merge them again. The test checks every event, including the pedal release at tick 593 and the tempo change on beat 3.

</details>

<details>
<summary>Try a Vital preset, list the 81 default tools or run the tests</summary>

```powershell
& $python scripts/synth_roundtrip.py
& $python scripts/catalog.py --profile full
& $python -B -m unittest discover -s tests -v
```

The [Vital test](scripts/synth_roundtrip.py) sets ENV 1 Release to 85 ms in a temporary preset and reads it back without loading Vital. The [catalog](scripts/catalog.py) asks the installed server for its tool list over stdio. See [test coverage](docs/VALIDATION.md) and [test instructions](docs/TESTING.md).

</details>

## Connect Cubase

> [!WARNING]
> The native bridge runs inside Cubase and uses undocumented interfaces identified through reverse engineering. It can modify projects or crash the host. Read [NOTICE.md](NOTICE.md), back up your work and start in a disposable project.

### 1. Check your build

Use the Python environment from the offline setup. In a new PowerShell window, go to the repository root and set `$python` again.

```powershell
$python = ".\.venv\Scripts\python.exe"
& $python scripts/check_host.py
```

For a custom install, use `& $python scripts/check_host.py --exe "D:\Steinberg\Cubase 15\Cubase15.exe"`. The script checks the file's SHA-256. **If it does not match, do not install the bridge.** You can still use the offline tools.

### 2. Build and install the bridge

You need a licensed copy of Cubase Pro, Visual Studio with **Desktop development with C++** (MSVC x64) and the Windows SDK. The repository ships source only. See the [build guide](native/README.md) and [installation, upgrade and removal guide](native/INSTALL.md).

From the repository root in an **x64 Native Tools Command Prompt for Visual Studio**, run the build script.

```bat
python native\build.py
```

Save your work and close Cubase and Nuendo. In a **regular PowerShell** window at the repository root, create the local mailbox and check the installation target.

```powershell
New-Item -ItemType Directory -Path "$env:LOCALAPPDATA\Cubase MCP\cubase-internals" -Force | Out-Null
.\native\install.ps1 -Action Check
```

If the target is occupied or the check fails, follow the [installation guide](native/INSTALL.md) before proceeding. For a clean installation, open **64-bit PowerShell as administrator** in the same directory. Confirm the check matches, then install.

```powershell
.\native\install.ps1 -Action Check
.\native\install.ps1 -Action Install
```

Launch Cubase and stay at the Hub. In the original **regular PowerShell** window, run `& $python scripts/connection.py --host`. Check for `connected: true`, `pending_receipts: 0` and a `build_id` matching `native/build/build.json`.

### 3. Connect your assistant

Generate the entry for your local Python environment. These commands print configuration without changing your settings.

```powershell
& $python scripts/config.py --format json
& $python scripts/config.py --format toml
```

Use the JSON entry in clients that accept `mcpServers`, such as Claude Desktop or Cursor. For Codex, merge the TOML entry into `~/.codex/config.toml`. Coordinate writes when multiple clients share a project. A request ID can cross connections and does not identify the person at the keyboard.

For a **read-only first request**, open a test project and select a MIDI part.

> “Which project and part are selected? Show the first four notes and any CC64 pedal events. Don't change anything.”

<details>
<summary>Manual configuration for JSON clients, Codex and Claude Code</summary>

Replace the example paths with your own. The generated entry above includes your actual local paths.

```json
{
  "mcpServers": {
    "cubase": {
      "command": "C:\\path\\to\\cubase-mcp\\.venv\\Scripts\\python.exe",
      "args": [
        "-I",
        "-m",
        "cubase_mcp",
        "--profile",
        "full",
        "--mailbox",
        "C:\\Users\\<you>\\AppData\\Local\\Cubase MCP\\cubase-internals"
      ]
    }
  }
}
```

### OpenAI Codex (`~/.codex/config.toml`)

```toml
[mcp_servers.cubase]
command = "C:\\path\\to\\cubase-mcp\\.venv\\Scripts\\python.exe"
args = ["-I", "-m", "cubase_mcp", "--profile", "full", "--mailbox", "C:\\Users\\<you>\\AppData\\Local\\Cubase MCP\\cubase-internals"]
startup_timeout_sec = 60
tool_timeout_sec = 300
```

### Claude Code

```powershell
claude mcp add cubase -- "C:\path\to\cubase-mcp\.venv\Scripts\python.exe" -I -m cubase_mcp --profile full
```

</details>

<details>
<summary>Profiles, command-line options and environment variables</summary>

`core` exposes 49 tools, `full` exposes 81 by default and `maintenance` exposes 84 including UI diagnostics. See the [full schema](docs/tools.full.json), [8 resources and 6 workflow prompts](docs/TOOLS.md) or [Python client and batching examples](docs/STDIO-CLIENT.md).

| Option / Variable | Default | Description |
| --- | --- | --- |
| `--profile` | `full` | Tool profiles include `core` (49 tools), `full` (81 tools), or `maintenance` (84 tools) |
| `--mailbox` / `CUBASE_BRIDGE_ROOT` | `%LOCALAPPDATA%\Cubase MCP\cubase-internals` | Local bridge mailbox directory (must match the Windows account running Cubase, avoid synced or shared drives) |
| `--timeout` | `6.0` | Per-request timeout in seconds for native bridge responses |
| `--media-root` | *(none)* | Authorized local WAV sample folder (repeatable) |
| `--sound-root` / `CUBASE_MCP_SOUND_ROOTS` | Standard VST3 Presets | Additional preset/sound library roots for `media_search` and `instrument_preset_load` (repeatable) |
| `--state-dir` | Local default | Directory for the SQLite durable write recovery journal |
| `--project-id` | *(none)* | Pin host tools to a single verified project session ID from `project_overview` |
| `--project-output-root` | *(none)* | Authorized folder for `project_save` copies |
| `--cubase-exe` / `CUBASE_EXE_PATH` | Auto-discovered | Explicit path to `Cubase15.exe` for `cubase_launch` |
| `--background-only` | `false` | Disable window-opening operations (`plugin_load`, `audio_import`, legacy Save As) |
| `CUBASE_MCP_EMPTY_TEMPLATE` | `%LOCALAPPDATA%\Cubase MCP\templates\empty.cpr` | Blank `.cpr` template used by `project_create` |
| `CUBASE_MCP_SYNTH_HOST` | *(unset)* | Path to locally built `host.json` to enable offline VST3 auditioning & Init patching |

</details>

## Contributors

[**XDSK-Phase**](https://github.com/XDSK-Phase) created and maintains Cubase MCP. Three AI assistants contributed to its development.

- **Gemini 4 Neon** (Google) proposed the main approach to simplifying the MCP tool list.
- **Claude** (Anthropic) carried out most of the reverse engineering needed to work with Cubase.
- **GPT** (OpenAI, through ChatGPT and Codex) handled the later blind tests, optimized the core implementation, and took on build and maintenance work.

[Project credits and AI contributions](CONTRIBUTORS.md)

## Feedback

**What did you still have to reach for the mouse to do?** [Open an issue](https://github.com/XDSK-Phase/cubase-mcp/issues/new/choose) in English or Chinese with your Cubase build, the request you tried and what happened. A small example that works in an empty project helps us reproduce it. If you find this useful, a star is welcome.

Keep personal paths, credentials, configs, logs, projects, commercial presets and audio out of public reports.

## How it works

A local Python server speaks [MCP](https://modelcontextprotocol.io) over stdio. Live requests go through a per-user mailbox to the C++ bridge inside Cubase. Read about [the architecture](docs/ARCHITECTURE.md), [large-project reads](docs/PAGING.md) and [verified workflows](docs/VALIDATION.md).

- Only connect trusted clients. Run the server and Cubase under the same Windows account. Keep the mailbox off shared or synced drives.
- Your client may send project metadata and any explicitly enabled screenshots or audio to your model provider. Use material you have permission to share.
- Get current IDs from `project_overview` and `arrangement_read`. Refresh them after switching projects. If a write times out or returns `result_unknown`, read the affected state before retrying.

**Source available for inspection and local use.** The project has no general open-source license. Cubase and VST are trademarks of Steinberg Media Technologies GmbH. This independent project has no affiliation with or endorsement from Steinberg, Yamaha or the referenced plug-in vendors. [Full notice](NOTICE.md)
