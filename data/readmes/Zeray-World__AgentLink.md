# AgentLink · LAN AI Remote Control

> **Let your AI operate a second computer on the same LAN — visible, encrypted, and always under human control.**
> Pick roles on two windows → verify fingerprints → your AI runs approved commands, reads device info, and answers your questions in the window.

![Python](https://img.shields.io/badge/Python-3.8%2B-3776ab?logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-2563eb)
![UI](https://img.shields.io/badge/UI-Tkinter-4b8bbe)
![Encryption](https://img.shields.io/badge/crypto-PyNaCl%20Box-green)
![Permission](https://img.shields.io/badge/permissions-3%20modes%20%2B%20AI%20approval-orange)
![License](https://img.shields.io/badge/License-MIT-green)

**English** · [中文使用说明](使用说明.md) · [AI Skill 说明](SKILL.md)

AgentLink is a small, dependency-light LAN bridge between an AI agent on computer **A** and another computer **B**. It opens a real visible desktop window (Tkinter) — no API key, no cloud relay, no account login. A's AI talks to a local loopback CLI (`agentlink.py`), A's window relays messages over an encrypted LAN connection, and **every permission level and command review stays in human hands**.

---

## Screenshots

### 1. Pick a role: A (controller) or B (controlled)

![Role selection](screenshots/01-home-role-select.png)

On each computer double-click `一键启动.bat` (Windows) or run `sh Start-Unix.command` (macOS / Linux), pick a role, and both sides check the connection fingerprint before confirming.

### 2. Connected session & three permission modes

![Connected session and permissions](screenshots/02-connected-permissions.png)

Left sidebar shows the three permission modes (**只读 Read-only / 确认 Confirm / 完全 Full**, default **Full**) for both A and B, plus the peer's current mode. Every tool call, working directory, command, exit code, and output is visible in tabs.

### 3. AI permission request: approve, deny, or custom reply

![AI permission approval dialog](screenshots/03-permission-request.png)

When the AI wants a different permission mode, it cannot switch it by itself — it must send a request **with a reason**. A dialog pops up on the target side: *"AI 向你发起了一条权限审批申请"*, showing the requested mode and the reason, with **确认 (Approve)**, **拒绝 (Deny)**, and **自定义文本 (Custom text reply)**.

### 4. Command review (Confirm mode)

![Command review dialog](screenshots/04-exec-review.png)

In **Confirm (确认)** mode, each `exec` command is shown in full with its working directory, shell and timeout. The reviewer must tick the confirmation box before allowing it once.

### 5. Messages & answers between B and the local AI

![Messages and replies](screenshots/05-messages-and-replies.png)

B can interrupt with live notes or attach notes to a task result. On A, you can ask the AI *"Why are you running this?"* linked to a specific job ID — the AI reads `local_questions` from the CLI and replies into this tab (never visible to B unless you tell it).

---

## Features

- **LAN-only & encrypted**: UDP multicast discovery on your private subnet + direct TCP 45740, PyNaCl `Box` encryption, challenge-response handshake, and manual fingerprint verification. No internet server needed.
- **Visible authorization**: Windows lock file prevents duplicate hidden windows; `-a open` returns `already_open` (exit code 0) if a window is already running.
- **Three permission modes on both A and B** (both default to `full` for trusted LAN setups):

| Mode | A (controller / AI machine) | B (controlled machine) |
|---|---|---|
| **只读 (readonly)** | AI's `exec` is blocked locally; `info` and `list` run without prompts | `exec` rejected; `info` and `list` run without prompts |
| **确认 (confirm)** | Each `exec` first asks a human on A's window | Each `exec` asks a human on B's window (if both A and B are in Confirm, only A prompts once) |
| **完全 (full)** | AI can send commands immediately | Commands run immediately without review dialog |

- **AI permission-change requests**: AI uses `request_mode` with `--permission` and a mandatory `--reason`. Human approves, denies, or replies with custom text. Pending requests support `wait` and `cancel` and time out after 300s.
- **Robust transport**: stale/duplicate/unknown protocol frames are ignored or rejected per-request without dropping the whole session.
- **Clean process control**: `cancel` and command timeouts kill the whole process tree; timed-out commands still return output produced *before* they hung.
- **Real exit codes & Windows line endings**: PowerShell passes through real external exit codes (`$LASTEXITCODE`), and Windows `\r\n` multi-line commands work in both CMD and PowerShell.

---

## Quick Start

### Requirements

- Windows / macOS / Linux with **Python 3.8–3.14** (3.12 x64 recommended), including **Tkinter** and a Chinese font.
- Both machines on the **same IPv4 private subnet** (`10/8`, `172.16/12`, `192.168/16`, or `169.254/16`). Allow UDP 45739 and TCP 45740 in the firewall.
- Dependencies (`requirements.txt`): PyNaCl, ifaddr, cffi, pycparser (+ async-timeout on Python < 3.11).

### Steps

1. Copy the folder to both computers (fresh folder).
2. Windows: double-click **`一键启动.bat`** (or `Start-Windows.cmd`). It creates `.venv` and installs dependencies automatically.
   macOS / Linux: run `sh Start-Unix.command`.
3. Choose **A 控制端** on the AI computer and **B 被控端** on the other computer.
4. Verify the fingerprint verbally/in person, confirm on both sides, and optionally let B share its inventory.
5. Tell your AI: **"连接好了，可以开始"** — or load `SKILL.md` into your agent's skills directory (`skills/agentlink/SKILL.md`).

### For the AI (CLI)

Run from this directory using `.venv\Scripts\python.exe` (Windows) or `.venv/bin/python` (macOS/Linux):

```bash
# Open the window once, then hand control back to the human
python agentlink.py -a open

# After human confirms "已连接"
python agentlink.py -a status
python agentlink.py -a info
python agentlink.py -a list -d "~"
python agentlink.py -a exec -s auto -d "~" -c "echo Hello from A" -t 60 -w 30

# AI cannot change permission modes directly; it must request approval with a reason
python agentlink.py -a request_mode -p confirm -r "需要逐条确认运行构建测试脚本" -w 45
python agentlink.py -a request_mode -p full -r "需要自动部署测试环境" --target B -w 45

# Continue waiting for a pending / interrupted job (never re-send the original command)
python agentlink.py -a wait -j JOB_ID -w 45

# Answer questions from the local user shown in the A window
python agentlink.py -a reply -j JOB_ID -m "我在检查依赖版本，以便选择兼容的构建参数。"
```

Full parameter reference, exit codes (`0` success, `1` runtime failure / non-zero exit, `2` invalid arguments), and skill rules are in [`SKILL.md`](SKILL.md).

---

## Directory Structure

```
agentlink.py          CLI entry for the local AI (open / status / info / list / exec / wait / messages / reply / cancel / request_mode)
desktop.py            Visible Tkinter GUI, window lock, 3-mode selector, command & permission review dialogs
link.py               UDP multicast discovery, subnet validation, PyNaCl Box encrypted Wire protocol
session.py            Per-session state machine, permission modes, permission requests, loopback IPC with token auth
runner.py             B-side tools: inventory, directory listing, shell command execution & process-tree termination
inventory.py          Read-only host inventory (OS, arch, CPU, home, common tool paths)
details.py            Human-readable formatting for tool call details
compat.py             Cross-version asyncio timeout & executor helper
SKILL.md              Skill instructions and parameter table for AI agents
requirements.txt      Python dependencies (binary wheels only)
一键启动.bat           Windows one-click launcher
Start-Windows.cmd     Windows environment bootstrap + launcher
Start-Unix.command    macOS / Linux environment bootstrap + launcher
screenshots/          Application screenshots used in this README
```

---

## Security Notes

- Use **only on devices you own or manage**, on a trusted private LAN. Never port-forward TCP 45740 to the Internet.
- In the default **Full (完全)** mode commands execute immediately without per-command popups. Switch either side to **Confirm (确认)** or **Read-only (只读)** whenever you want human review.
- The A-side loopback IPC (`127.0.0.1`) is protected by a random per-session token stored with mode `0600` in `~/.agentlink-lan/session.json`.
- Stopping or disconnecting kills running child processes, but cannot undo file changes already made.

---

## License

MIT License — Copyright (c) 2026 Zeray-World.
