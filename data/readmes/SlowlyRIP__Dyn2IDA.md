# Dyn2IDA

**One-click Dynamic-to-Static Reverse Engineering & AI Auto-Annotation for IDA Pro.**

[English](README.md) | [简体中文](README_CN.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Windows-0078D6.svg)](#)
[![IDA Pro](https://img.shields.io/badge/IDA%20Pro-7.x%20%7C%208.x%20%7C%209.x-orange.svg)](#)
[![Debuggers](https://img.shields.io/badge/Debuggers-x64dbg%20%7C%20Cheat%20Engine-green.svg)](#)
[![Zero Deps](https://img.shields.io/badge/Dependencies-Zero%20pip%20deps-brightgreen.svg)](#)

> **Stop manually copying decrypted strings and resolved APIs from x64dbg / Cheat Engine back into IDA.**
> Click **one button** in x64dbg or Cheat Engine → Dyn2IDA automatically runs your target, captures runtime API calls & decrypted strings, maps them back to IDA Pro (ASLR-safe), and uses an LLM to **rename functions, rename local variables, write step-by-step F5 pseudocode comments, and export clean `.c` files**.

<!-- Record a 15s side-by-side GIF (left: x64dbg, right: IDA F5 + Synced List) and save it as docs/demo.gif -->
<!-- ![Dyn2IDA Demo](docs/demo.gif) -->

---

## Why Dyn2IDA?

| Feature | `x64dbgida` | `ret-sync` | **Dyn2IDA** |
| :--- | :---: | :---: | :---: |
| Real-time runtime API & decrypted string capture | Offline `.dd64` | Cursor only | **Yes (Auto-Capture & Run)** |
| Multi-debugger support | x64dbg only | Yes | **x64dbg + Cheat Engine** |
| F5 Pseudocode line comments & local variable renaming | No | No | **Yes (Hex-Rays native)** |
| AI function rename + usage summary + step comments | No | No | **Yes (OpenAI / DeepSeek / Ollama)** |
| Built-in dockable IDA summary panel (double-click to jump) | No | No | **Yes (`Ctrl-Alt-L`)** |
| Local export of annotated `.c` code & `SUMMARY.md` | No | No | **Yes (`./dyn2ida_output/`)** |
| One-click lossless Undo | No | N/A | **Yes (`Ctrl-Alt-Shift-L`)** |

---

## Architecture

```text
[x64dbg (.dp64/.dp32) / Cheat Engine (.lua)]
        │  One-click "Start Auto-Capture & Run" (hooks ~28 key Windows APIs,
        │  walks stack to caller RVA in main module, extracts ASCII/UTF-16 args)
        ▼
[Dyn2IDA AI Sync Server (:8766)]   (zero pip deps, optional — can also hit IDA :8765 directly)
        ├── 1. Instantly forwards raw runtime facts -> IDA (:8765)
        ├── 2. Pulls numbered F5 pseudocode + lvars -> LLM (DeepSeek / OpenAI / Ollama)
        └── 3. Writes function name, usage summary, lvar renames & step comments back to IDA
               + exports clean `.c` files & `SUMMARY.md` to `./dyn2ida_output/`
        │
        ▼
[IDA Pro Plugin (dyn2ida.py :8765)]
        └── ASLR-safe RVA mapping + Disasm & F5 comments + Dockable list + One-click Undo
```

---

## Quick Start (No Compilation Required)

Download the pre-built **`Dyn2IDA-Windows-Bundle.zip`** from the [Releases](../../releases) page:

### 1. Install the IDA Plugin
Copy `ida_plugin/dyn2ida.py` into your IDA `plugins/` directory and open your target `.exe`/`.dll`.
* Output window confirms: `[Dyn2IDA] Listening on http://127.0.0.1:8765`
* Press **`Ctrl-Alt-L`** to open the dockable **`Dyn2IDA: Synced Functions`** panel.
* Press **`Ctrl-Alt-Shift-L`** at any time to undo all Dyn2IDA annotations.

### 2. Install Your Debugger Collector
* **x64dbg / x32dbg**: Copy `dyn2ida_x64dbg.dp64` to `x64dbg/release/x64/plugins/` (or `.dp32` for x32).
* **Cheat Engine**: Load `collectors/cheat_engine/dyn2ida_ce.lua` via `Table -> Show Cheat Table Lua Script -> Execute` (or drop into CE's `autorun/` folder).

### 3. Start the AI Sync Server (Optional, Zero `pip` Deps)
Works with **any** OpenAI-compatible endpoint (DeepSeek, OpenAI, Qwen, local Ollama, LM Studio, etc.):

```powershell
# Example: DeepSeek
py sync_server/server.py --api-base https://api.deepseek.com/v1 --api-key sk-YOUR_KEY --model deepseek-chat

# Example: Local Ollama (free, offline, no API key needed)
py sync_server/server.py --api-base http://127.0.0.1:11434/v1 --model qwen2.5-coder:14b
```

*(Don't want AI? Skip Step 3 — x64dbg and CE automatically fall back to direct IDA sync on port `8765`!)*

### 4. One-Click Auto-Capture
* In **x64dbg**: Open the same `.exe`, click **`Plugins -> Dyn2IDA -> Start Auto-Capture & Run -> IDA`** (or run `dyn2ida_auto`).
* In **Cheat Engine**: Attach to the process, right-click in Memory View → **`Dyn2IDA: Start Auto-Capture -> IDA`**.
* Watch IDA's **`Dyn2IDA: Synced Functions`** list populate in real time — double-click any row to inspect the renamed F5 pseudocode, local variables, and step-by-step comments!
* Check `./dyn2ida_output/` for the exported `.c` source files and `SUMMARY.md`.

---

## Try the Official Obfuscated Demo Target

The repository includes a benign, symbol-stripped demo binary (`demo/dyn2ida_demo.cpp` / `dyn2ida_demo.exe` in Releases) containing XOR-encrypted strings and dynamically resolved Windows APIs (`LoadLibraryA` + `GetProcAddress` + `VirtualAlloc`, `CreateFileA`, `WinHttpConnect`). Open it in both IDA and x64dbg to experience Dyn2IDA in 15 seconds.

---

## Building from Source (Optional)

GitHub Actions automatically builds `.dp64`, `.dp32`, and `dyn2ida_demo.exe` on every push/tag.
To build the x64dbg plugin locally:

```powershell
cmake -S collectors/x64dbg -B collectors/x64dbg/build_x64 -A x64 -DX64DBG_SDK_DIR="D:/X64DBG/pluginsdk"
cmake --build collectors/x64dbg/build_x64 --config Release
```

## Responsible Use

Dyn2IDA is built for **reverse engineering education, malware analysis, software debugging, and interoperability research**. Do not use it to violate software terms of service or bypass online multiplayer anti-cheat systems.

## License

[MIT](LICENSE)
