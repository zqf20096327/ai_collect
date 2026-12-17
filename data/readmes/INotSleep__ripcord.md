<div align="center">

# Ripcord

**Independent Windows client for AI-assisted desktop control.**
Say or type what you want, and the model drives your real mouse and keyboard while you watch.

<img src="docs/img/demo.gif" alt="Demo: the model opens Notepad, types, asks for confirmation" width="820">

</div>

> [!CAUTION]
> **Read the [Disclaimer](DISCLAIMER.md) before downloading or connecting.** In short:
> - **Not OpenAI.** Independent project. It communicates with an undocumented interface used by OpenAI's
>   Skydive feature. OpenAI does not sponsor or endorse it, and the maintainers have not obtained approval
>   for this integration. A successful connection does not establish permission.
> - **Connect only if the terms and permissions that apply to your account allow it. If unsure, do not
>   connect.** OpenAI may restrict access or suspend accounts it considers in breach of its terms, and the
>   client may stop working at any time. If access is denied or revoked, stop the affected use.
> - **Your screen is sent to OpenAI** during a session (and your microphone when on). Close what you do not want
>   to share.
> - **The AI controls your real mouse and keyboard** without asking before each step. Every start is in
>   **Dry run**; live control has to be switched on each time. Stay present; **Ctrl+Alt+End** stops it.
>   No payments or irreversible tasks.
> - Provided **as is**, without warranty; see the [MIT License](LICENSE).

<div align="center">

[Download](../../releases/latest) · [Disclaimer](DISCLAIMER.md) · [How it works](#how-it-works) · [Protocol notes](docs/PROTOCOL.md) · [Русский](README.ru.md)

</div>

## Why

OpenAI released Skydive (live computer use with voice) for macOS only and says a Windows version is coming.
This project is an independent experiment in interoperability until then: one `.exe`, written in Rust, no
Python, no browser. When OpenAI's own Windows version ships, use that.

## Is this Skydive for Windows?

No. Skydive is OpenAI's own computer-use feature, released for the ChatGPT desktop app on macOS; OpenAI says a
Windows version is coming, and when it ships, that is the official one. Ripcord is an independent, unofficial
Windows client that communicates with the same undocumented interface, for accounts where OpenAI has already
enabled the feature. It is not made, sponsored or endorsed by OpenAI.

## Features

- **Live computer use**: the screen is streamed to the model as low-latency H.264 video over WebRTC; the model
  answers with mouse and keyboard commands that run through `SendInput`.
- **Voice or text**: press **Ctrl+Alt+M** and talk, or **Ctrl+Alt+Space** and type. Several requests in a row
  in one session; the model answers in short text pop-ups (like the original, it does not speak).
- **Out of the way**: a status pill and short toasts instead of a window. They move to a free corner when the
  model works or draws near them, and fade if there is none. Clicks pass through everything.
- **The model's drawings**: boxes, arrows and labels the model draws are rendered on top of the screen.
- **Hidden from the model**: our own pop-ups are excluded from screen capture, so the model never sees them.
- **Works in games and editors**: relative raw mouse motion when a game locks the cursor (Minecraft
  mouse-look), real press-and-hold drags (Paint, Blender), keyboard-layout aware typing.
- **Confirmations**: when the model asks before a risky step, you get a small Allow / Deny card.
- **Safe by default**: a notice before the first connection, Dry run on every start, emergency stop.
- **Tray**: dry run, reasoning effort, session time limit, session logs, live usage limits.

<table><tr>
<td><img src="docs/img/draws.png" alt="The model draws a box; the status pill moves away to the free corner"></td>
<td><img src="docs/img/confirm.png" alt="Allow / Deny confirmation card"></td>
</tr><tr>
<td align="center">The model draws on the right, so the pill moves left</td>
<td align="center">Asking before a risky step</td>
</tr></table>

## Requirements

- Windows 10 or 11, x64.
- A ChatGPT account for which OpenAI has enabled its Skydive feature (computer use in the ChatGPT desktop
  app), and terms that allow you to use it this way. OpenAI rolls the feature out by plan and region; check
  with `ripcord check` (read-only, starts nothing). The answer depends on the country of your IP: a VPN
  can turn it off.
- A ChatGPT sign-in for Codex on this PC: `%USERPROFILE%\.codex\auth.json`. Install the Codex app or the
  Codex CLI and run `codex login` once. ripcord reads the token from there and never prints it.

## Quick start

1. Download `ripcord-windows-x64.zip` from [Releases](../../releases/latest) (or [build it](#build-from-source))
   and unpack it. It contains the program, the licence and this project's disclaimer.
2. Run it. Read the notice it shows first, then the tray icon appears and the input bar opens.
3. It always starts in **Dry run** (the model sees your screen but cannot click or type). Try
   *Describe what is on my screen* and press Enter.
4. When you are ready, click **Dry run** in the input bar to switch to **Live** (or use the tray menu; you have
   to do this after every start, and it applies at once, even mid-session). Then give it a real task:
   *Open Notepad and type hello*. While Dry run is on, the status pill shows a **DRY RUN** badge.

| Shortcut | Action |
|---|---|
| **Ctrl+Alt+Space** (or K, J if taken) | Show or hide the input bar |
| **Speak** button in the input bar, or **Ctrl+Alt+M** (or V, U) | Microphone on/off; starts a voice session if none is running |
| **Ctrl+Alt+End** | Stop the session now (emergency stop) |
| Click the tray icon | Show the input bar; right-click for settings |

While a session runs, anything you type or say is added as the next request. A session closes when you stop
it, when the model hangs up, or after 5 idle minutes.

### Command line

```text
ripcord                       the tray app (default)
ripcord check                 is Skydive enabled for this account? (read-only)
ripcord run "task" [--live] [--mic] [--then "next task"] [--reasoning low|medium|high|xhigh]
                       [--max-minutes 10] [--log session.jsonl]
ripcord selftest              capture + H.264 + SEI check, no network
ripcord demo                  the UI with a simulated session, no network
```

Session logs (JSONL, no tokens) go to `%APPDATA%\ripcord\logs`; tray → *Open session logs*.

## How it works

```text
 screen ──GDI──► 1280×720 BGRA ──OpenH264──► H.264 + SEI timestamps ─┐
 microphone ──cpal──► 48 kHz ──Opus──────────────────────────────────┤ WebRTC
                                                                     ├──────────► chatgpt.com/realtime/sd
 SendInput ◄── executor ◄── computer.* commands ◄── data channel ◄───┘            (Skydive engine)
 overlay   ◄── labels, drawings, tasks, confirmations ◄──────────────┘
```

1. `POST /realtime/sd` with your ChatGPT token, a session description (platform `windows`, keyboard
   profile, capabilities) and a WebRTC offer.
2. The screen goes up as H.264 Constrained Baseline, one slice per frame, each frame preceded by an SEI
   message with capture timestamps (the engine rejects video without it). The microphone goes up as Opus.
3. The model streams `computer.commands` (move, click, drag, press, hold, text, scroll…) over a data
   channel; each one is executed and acknowledged.
4. The conversation history lives **on the client**: the server writes into it (`memory.update`) and
   reads it back in gzip pages (`memory.history.request`).

Everything that was needed to make this work is written down in **[docs/PROTOCOL.md](docs/PROTOCOL.md)**.

## Build from source

Rust 1.85+ (edition 2024) with the MSVC toolchain, CMake (for libopus) and, optionally, NASM (faster H.264).

```powershell
git clone <this repo>
cd ripcord
cargo build --release
.\target\release\ripcord.exe selftest
```

## Privacy

- During a session your screen, and your microphone audio while the mic is on, are sent to OpenAI, together with
  your sign-in token for authentication. Nothing is sent to the maintainers; there is no telemetry.
- The token is read from `auth.json` on your computer and is never written to logs or printed.
- Session logs stay on your computer (`%APPDATA%\ripcord\logs`); see the [Disclaimer](DISCLAIMER.md#3-what-is-sent-and-what-stays-on-your-computer).
- ripcord identifies itself honestly (`User-Agent: ripcord/<version> (Windows; unofficial)`) and does
  not present itself as OpenAI software.

## Limitations

- Primary monitor only; video is scaled to 1280×720.
- The model has no voice output (same as the original).
- The service is undocumented. If OpenAI changes it, ripcord stops working until it is updated.

## Also in this repo

- [`tools/skydive_check_mac.sh`](tools/skydive_check_mac.sh): check Skydive access on a Mac with nothing
  but bash and curl.
- [`tools/skydive_access_check.py`](tools/skydive_access_check.py): the same check in Python, any OS.

## License

[MIT](LICENSE) for this project's own code; it grants no rights to OpenAI's services or marks. Third-party
components keep their own licenses (OpenH264: BSD-2-Clause, libopus: BSD-3-Clause, and the Rust crates
listed in `Cargo.lock`). "OpenAI", "ChatGPT", "Codex" and "Skydive" are names and marks of OpenAI, used here
only to state what this independent client works with. See the [Disclaimer](DISCLAIMER.md).
