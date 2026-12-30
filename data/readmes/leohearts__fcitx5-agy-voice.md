> Note: This talks to the local Antigravity `language_server` running on your machine. If you don't run Antigravity, you can switch the provider to the public Gemini API with your own key.

<p align="center">
<h1 align="center">fcitx5-agy-voice</h1>
<small><p align="center">
<a href='https://github.com/leohearts/fcitx5-agy-voice/releases'><img src='https://img.shields.io/github/v/release/leohearts/fcitx5-agy-voice?logo=github' /></a>
</p></small>
<b><i><p align="center">Use Antigravity's voice input system-wide on Linux (Fcitx5), Windows, and macOS (experimental).</p></i></b>
</p>

<p align="center">
<img width="68%" alt="Caret-following overlay in Konsole" src="https://github.com/user-attachments/assets/2f6d1694-54ba-4fdc-ad79-45bcef718057" />
</p>

Antigravity's built-in voice input is by far the most accurate speech-to-text I've used—mostly because it feeds surrounding text and window context into the model, so mixed Chinese/English sentences and technical terms (like `Fcitx5`, `KWin`, `Zrythm`) actually come out right instead of guessing purely by sound.

This project brings that same voice input system-wide via a native Fcitx5 addon on Linux and a lightweight tray + caret-following desktop client on Windows (and an experimental macOS client), without burning your agent quota.

## Features

- Works in any app (`Ctrl+Alt+M` to start, `Space`/`Enter` or click `Done` to commit, `Esc` or click `Cancel` to discard)
- Auto-discovers the running local Antigravity daemon from `~/.gemini/antigravity/daemon/*.json` on Linux, Windows, and macOS (no manual port or token setup)
- Optional Gemini Cloud API fallback if Antigravity isn't running
- Native light-themed Antigravity-style overlay with clickable `Done` / `Cancel` buttons, optical baseline alignment, wheel/touch scrolling, and instant `Processing…` shrink
- Reads context from surrounding input text, active window accessibility (AT-SPI2 on Linux — auto-enabled without launching Orca — Win32 UI context on Windows, AXUIElement on macOS), and your own `phrases.txt`
- Automatically matches your system language (`en` / `zh` / `es` / `ja` / `ru`), with a config override in `settings.json`

<details><summary>Platform & desktop compatibility matrix:</summary>

| Platform / Desktop | Status | Overlay & Text Commit |
| --- | --- | --- |
| **Linux — KDE Plasma 6 (KWin Wayland)** | Tested | Native caret-following overlay (`zwp_input_panel_surface_v1`) + Fcitx5 `commitString` |
| **Linux — Hyprland / Sway (wlroots)** | Tested | Native bottom-center overlay (`zwlr_layer_shell_v1`, no focus stealing, no `layer-shell-qt` needed) + Fcitx5 `commitString` |
| **Linux — GNOME (Mutter Wayland)** | Tested | Non-focus-stealing bottom-center pill via XWayland `override-redirect` (with Fcitx5 native `InputPanel` fallback if XWayland is unavailable) + Fcitx5 `commitString` |
| **Linux — X11** | Supported | Non-focus-stealing PyQt6 floating pill + Fcitx5 `commitString` |
| **Windows 10 / 11** | Tested (Win11) | Caret-following PyQt6 pill (`GetGUIThreadInfo`), zero-dep `winmm.dll` capture, `RegisterHotKey` + `WH_KEYBOARD_LL`, `SendInput` Unicode commit |
| **macOS** | **Untested** | `AXUIElement` caret/context, `CGEventTap` hotkeys, `CGEventKeyboardSetUnicodeString` commit (syntax/import-checked only; needs live macOS testing) |

</details>

## Screenshots

<p align="center">
<img width="88%" alt="Full desktop with caret overlay and tray icon" src="docs/screenshots/desktop.webp" />
</p>

## Download & Install

Grab the latest packages from [Releases](https://github.com/leohearts/fcitx5-agy-voice/releases), or install directly for your platform below.

### Linux (Fcitx5)

The x86_64 release tarball ships with a prebuilt `libagyvoice.so` (tested on `glibc >= 2.35`), so on most distros you don't need a compiler or `-devel` headers. If your distro or architecture doesn't match, `install.sh` automatically compiles from source instead.

```bash
curl -fsSL https://github.com/leohearts/fcitx5-agy-voice/releases/latest/download/fcitx5-agy-voice-linux-x86_64.tar.gz \
  | tar -xz -C /tmp && /tmp/fcitx5-agy-voice/install.sh
```

Or build from source:

```bash
git clone https://github.com/leohearts/fcitx5-agy-voice.git
cd fcitx5-agy-voice
./install.sh --build
```

<details><summary>Linux runtime dependencies (if anything is missing):</summary>

- `fcitx5` (5.1+), `python3`, `PyQt6`, `parecord` (from `pipewire-pulse` or `pulseaudio-utils`)
- Optional: `pygobject` / `at-spi2-core` (for active window context), `wl-copy` & `notify-send` (clipboard fallback when no text box is focused)

Fedora:
```bash
sudo dnf install fcitx5 python3-pyqt6 python3-gobject pipewire-utils wl-clipboard libnotify
```

Arch Linux:
```bash
sudo pacman -S fcitx5 python-pyqt6 python-gobject libpulse wl-clipboard libnotify
```

Ubuntu / Debian:
```bash
sudo apt install fcitx5 python3-pyqt6 python3-gi gir1.2-atspi-2.0 pulseaudio-utils wl-clipboard libnotify-bin
```

If compiling from source (`--build`), you also need `g++`, `pkg-config`, `wayland-scanner`, `wayland-protocols`, and dev headers for `fcitx5`, `cairo`, `pangocairo`, and `wayland-client`.

</details>

Everything installs into `~/.local/` and `~/.config/` (no root needed). To remove it:

```bash
./uninstall.sh
```

### Windows 10 / 11

Requires Python 3.10+. Download `fcitx5-agy-voice-windows.zip` from [Releases](https://github.com/leohearts/fcitx5-agy-voice/releases), extract it, and run:

```powershell
.\install.ps1
```

`install.ps1` installs `PyQt6`, copies the client scripts into `%LOCALAPPDATA%\fcitx5-agy-voice\scripts`, creates a Startup entry, and launches the tray app immediately. Audio capture uses Windows' built-in `winmm.dll` (no extra audio libraries needed).

### macOS (Untested)

> [!TIP]
> On macOS, you can use the official **Gemini Desktop App** (https://gemini.google/desktop/), which already has built-in system-wide voice input for any application.

> The macOS client in this repo is experimental and has **not** been tested on live macOS hardware or a VM yet (only syntax and import checks have been run). Feedback and PRs are welcome!

Requires Python 3.10+ and an audio backend (`sounddevice`, `pyaudio`, `sox`/`rec`, or `ffmpeg`). Grant **Accessibility** and **Microphone** permissions to your Python/terminal host in System Settings.

```bash
curl -fsSL https://github.com/leohearts/fcitx5-agy-voice/releases/latest/download/fcitx5-agy-voice-macos-untested.tar.gz \
  | tar -xz -C /tmp && /tmp/fcitx5-agy-voice-macos/install_macos.sh
```

## How to Use

1. On Linux, restart Fcitx5 after installing (on KDE Plasma Wayland, toggle Virtual Keyboard off and back to Fcitx5, or re-login). On Windows/macOS, the tray app starts automatically.
2. Make sure Antigravity is running (or set up a Gemini API key below).
3. Focus any text box and press `Ctrl+Alt+M` (or click the microphone tray icon; on Linux you can also bind `agy-voice-ctl toggle`).
4. Speak, then press `Space` / `Enter` or click **Done** to insert the text. Press `Esc` or click **Cancel** to drop it.

> [!TIP]
> On Linux, `agy_voice_ui.py` automatically enables toolkit-level AT-SPI2 (`org.a11y.Status.IsEnabled` + `org.gnome.desktop.interface toolkit-accessibility`, without starting Orca) whenever **Window Context (AT-SPI2)** is enabled in the tray. You can also add terms you say often to `~/.config/fcitx5-agy-voice/phrases.txt` (Linux/macOS) or `%APPDATA%\fcitx5-agy-voice\phrases.txt` (Windows).
> Context debug logging is off by default; enable **Debug: Log Context to Journal / File** in the tray menu when troubleshooting (`journalctl --user -t agy-voice-context -f` on Linux).

<details><summary>Configuration (settings.json):</summary>

Linux/macOS: `~/.config/fcitx5-agy-voice/settings.json` · Windows: `%APPDATA%\fcitx5-agy-voice\settings.json`

```json
{
  "hotkey": "Control+Alt+M",
  "language": "auto",
  "provider": "auto",
  "gemini_model": "gemini-2.5-flash",
  "auto_stop_silence": false,
  "silence_duration_ms": 1500,
  "finalize_timeout_sec": 4.5,
  "context_atspi": true,
  "context_surrounding": true,
  "context_max_chars": 800,
  "debug_context": false,
  "show_floating_ui": true,
  "overlay_opacity": 0.92,
  "overlay_blur": false,
  "mouse_control_mode": "off",
  "copy_on_unfocused": true
}
```

- `provider`: `"auto"` (local Antigravity first, falls back to Gemini API if a key is set), `"antigravity"`, or `"gemini_api"`.
- `language`: `"auto"` (follows system locale), `"en"`, `"zh"`, `"es"`, `"ja"`, or `"ru"`.
- `debug_context`: `false` by default; toggle it on from the tray menu when troubleshooting context capture.
- `mouse_control_mode` (Linux): `"off"` by default so it doesn't fight with browser back/forward buttons; can be switched to `"side_buttons"` or `"middle_button"` from the tray menu if you want mouse-only control.
- To use the Gemini Cloud API fallback, export `GEMINI_API_KEY` or put your key in `gemini_api_key` inside the config directory.

</details>

## How does it work ?

- **Shared streaming engine (`voice_engine.py`, `daemon_discovery.py`, `audio_capture.py`)**: When you hit the hotkey, audio capture starts immediately (`parecord` on Linux, native `winmm.dll` on Windows, `sounddevice`/`rec`/`ffmpeg` on macOS), pre-buffering 16 kHz mono PCM so the first syllable isn't clipped. It discovers the active Antigravity `language_server` from `~/.gemini/antigravity/daemon/*.json` and opens a Connect streaming `StreamAudioTranscription` RPC with your surrounding text, window context, and `phrases.txt`.
- **Native Wayland overlays on Linux**:
  - On **KDE Plasma Wayland**, the Fcitx5 C++ addon attaches directly to Fcitx5's privileged `wl_display` and renders a Cairo/Pango surface via `zwp_input_panel_surface_v1` so the pill tracks the text cursor cleanly without compositor hacks. (We assign a static 256-byte zeroed guard buffer as `wl_surface` `user_data` so Fcitx5's `classicui` reads `nullptr` cleanly on pointer/touch events.)
  - On **Hyprland / Sway / wlroots**, the same C++ overlay automatically binds `zwlr_layer_shell_v1` (`LAYER_OVERLAY`, `keyboard_interactivity = NONE`) for a non-focus-stealing, non-tiled bottom-center pill with zero `layer-shell-qt` dependency.
  - On **GNOME (Mutter)**, which exposes neither Wayland overlay protocol, `agy_voice_ui.py` automatically uses an XWayland `override-redirect` floating pill (stays on top without stealing focus from Wayland editors, while keeping D-Bus `StatusNotifierItem` tray support), falling back to Fcitx5's native `InputPanel` if XWayland is disabled.
- **Window context**: On Linux, uses `Atspi.Collection` to query `SHOWING + FOCUSED`, `SHOWING + EDITABLE`, and active `DOCUMENT_WEB` nodes directly via `Atspi.Text.get_text`. On Windows, reads foreground window title + focused control text via Win32 (`GetGUIThreadInfo` / `WM_GETTEXT`). On macOS, queries `AXUIElement` focused control & window title.

## Roadmap

- [x] Linux Fcitx5 addon + caret-following Wayland overlay (KDE) + `zwlr_layer_shell_v1` overlay (Hyprland/Sway) + GNOME native panel fallback
- [x] Auto-discovery for local Antigravity daemon & Gemini Cloud API fallback
- [x] System-locale localization (`en` / `zh` / `es` / `ja` / `ru`) & automatic AT-SPI2 toolkit enablement
- [x] Windows 10 / 11 desktop client
- [x] macOS desktop client (experimental / untested — community testing welcome)
- [ ] Native `input-method-v2` caret-following overlay for Hyprland / Sway

## License

MIT
