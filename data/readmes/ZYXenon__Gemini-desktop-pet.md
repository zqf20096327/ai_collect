# ✦ Gemi — Gemini / Antigravity Desktop Pet

[![License: MIT](https://img.shields.io/badge/Code-MIT-indigo.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![PySide6](https://img.shields.io/badge/UI-PySide6-41CD52.svg)](https://doc.qt.io/qtforpython-6/)

A lightweight, Codex-Pets-style **transparent desktop companion** built with **Python + PySide6**, featuring **7 custom seamless-loop animated states** (powered by transparent WebP loops), **native Antigravity & Gemini CLI lifecycle hooks**, multi-session priority scheduling, and a local HTTP API — **zero `GEMINI_API_KEY` required**.

> **仿 Codex Pets 风格的桌面状态联动宠物（Gemi）**：原生透明无边框置顶 + 7 套真·逐帧无缝循环动画 + **打开 Antigravity 自动唤醒并实时联动动作** + 支持 Gemini CLI Hooks 与任意本地脚本 HTTP 调用，无需 `GEMINI_API_KEY`。

![Gemi 7 Animated States](docs/preview.png)

*(Left to right: `idle` · `thinking` · `working` · `waiting` · `completed` · `error` · `sleeping`)*

---

## Features / 核心特性

- **7 custom seamless-loop animations** (`idle`, `thinking`, `working`, `waiting`, `completed`, `error`, `sleeping` — 61 transparent frames each) + **2 physical transition clips** (`idle_to_sleeping`, `sleeping_to_idle` — 37 frames each) + **2 interactive body-zone reaction clips** (`pat_head` on head/ears click, `poke_cheek` on face/cheek click — 37 frames each) loaded directly from portable `assets/sprites/*_anim.webp`.
- **Native Antigravity Hooks + auto-launch**: Opening Antigravity automatically wakes Gemi up (detached, single-instance guarded) and syncs her animation live with `SessionStart`, `PreInvocation`, `PreToolUse`, `PostToolUse`, and `Stop`!
- **60s quick command approval & `ask_question` reminders**: When Antigravity calls `run_command`, Gemi pops a compact card with the command line, a `60s` countdown, and `允许 / 拒绝 / 交给窗口` buttons plus a one-click **`本会话免审（Turbo / 后续不再弹窗）`** button for Turbo sessions (also toggleable via the right-click menu). If 60s passes without a click, it automatically hands back to Antigravity's native confirmation box while keeping a sticky reminder in Gemi's panel until completed or cleared. When `ask_question` fires, Gemi shows **only the question body** (no options) and jumps straight to the Antigravity window on click.
- **Gemini CLI Hooks supported**: Also ships with a hook bridge for `gemini` CLI (`~/.gemini/settings.json`).
- **Multi-task priority resolver** (like Codex Pets): `waiting > error > working > thinking > completed > idle > sleeping`, with task count pill when 2+ sessions run concurrently.
- **Quota monitor & dual-account reset countdowns** (via official `agy usage --json`): Shows live 5-hour / weekly progress bars and exact reset countdowns inside the double-click panel, sends smart alerts (≤20% low, ≤5% critical, ≤15m before reset, reset completed), and remembers the **other account's** last snapshot & exact `reset_time` so you get pinged when it's ready to switch back (zero tokens, zero credential access!).
- **Zero-clutter interactions**: Drag anywhere (remembers position), click to pat or dismiss alerts, double-click for the compact status/preview panel, right-click or tray icon to resize (`75%–150%`), toggle always-on-top, lock position, or mute bubbles.
- **Bring your own character**: Includes [`scripts/build_video_sprites.py`](scripts/build_video_sprites.py) to convert any green-screen `#00FF00` `.mp4` clip into a jitter-free, despilled transparent WebP loop via `ffmpeg`.

---

## Quick Start / 快速开始

```bash
git clone https://github.com/ZYXenon/Gemini-desktop-pet.git
cd Gemini-desktop-pet
pip install -r requirements.txt
python main.py
```

On Windows, you can also double-click **`start.bat`** to launch silently without a console window, or create a desktop shortcut with a custom Gemi icon:

```bash
python scripts/create_desktop_shortcut.py
```

Preview all 7 states in sequence:

```bash
python scripts/demo_states.py cycle
```

---

## Connect Antigravity (Recommended / 推荐)

Install global lifecycle hooks into `~/.gemini/config/hooks.json` (auto-backs up existing config to `.json.bak` and preserves all other hooks):

```bash
python scripts/install_antigravity_hooks.py install
```

Once installed:
- Starting a new Antigravity session **auto-launches Gemi** in the bottom-right corner if she isn't already running (with a single-instance guard & cooldown lockfile).
- Every model call, tool run, `ask_question` prompt, error, and turn completion drives her animation live.
- If the pet is closed, hooks time out silently in `0.25s` and never block Antigravity.

Manage hooks:

```bash
python scripts/install_antigravity_hooks.py status
python scripts/install_antigravity_hooks.py uninstall
```

---

## Connect Gemini CLI (Optional / 可选)

```bash
python scripts/install_gemini_hooks.py install
```

Maps `BeforeAgent`, `BeforeTool`, `AfterTool`, `Notification`, `AfterAgent`, and `SessionEnd` in `~/.gemini/settings.json` (auto-backup included).

---

## Quota Monitor & Dual-Account Reset Alerts / 额度监控与双账号倒计时

If `agy` CLI is installed, Gemi silently polls the officially documented `agy usage --json` every 3 minutes (zero tokens consumed, zero credentials read):
- **Double-click Gemi** to see color-coded `Gemini 5h` / `Gemini Weekly` progress bars and exact reset countdowns for both the active account and the other account's saved snapshot.
- **Dual-account tracking & auto-detection**: Gemi compares the `gemini-weekly` reset anchor to **automatically detect when you switch accounts** in Antigravity and preserve the previous account's snapshot & exact UTC `reset_time` timestamps in `data/quota_accounts.json` — so even while the other account is signed out locally, Gemi notifies you the moment its reset window arrives. You can also click `账号 A/B ⇄` in the panel to launch the official `agy logout` → `agy login` browser flow (or manually toggle the local label).
- **Alert triggers** (toggleable via right-click → `额度与重置提醒`):
  - `5h ≤ 20%` low warning · `5h ≤ 5%` critical warning · `≤ 15 min` before reset · reset completed / other account ready.
- **HTTP endpoint**: `GET http://127.0.0.1:47621/quota`

<p align="center">
  <img src="docs/quota-panel.png" width="260" alt="Gemi status panel and quota monitor" />
</p>

---

## Local HTTP API & File Watcher

Default endpoint: `http://127.0.0.1:47621`

```powershell
# Update state
Invoke-RestMethod -Uri "http://127.0.0.1:47621/state" -Method Post `
  -ContentType "application/json" `
  -Body '{"state":"working","title":"MyTask","message":"Building project...","session_id":"job-1"}'

# Clear session
Invoke-RestMethod -Uri "http://127.0.0.1:47621/clear" -Method Post `
  -ContentType "application/json" -Body '{"session_id":"job-1"}'
```

Or simply write JSON to `data/status.json` (`{"state":"waiting","title":"Script","message":"Need confirmation"}`).

---

## Plugins & Local Extensions / 插件与本地扩展

Gemi separates **open-source optional plugins**, **private local extensions**, and **user data** cleanly:

| Directory | Tracked in Git? | Purpose |
| :--- | :---: | :--- |
| `plugins/` | Yes | Built-in optional plugins (users toggle each one on/off freely). |
| `extensions/` | No (`.gitignore`) | Your own private extensions (always auto-loaded locally). |
| `data/extensions/<id>/` | No (`.gitignore`) | Pure local runtime data for each plugin (zero personal data in code). |

### Built-in Optional Plugins / 内置可选插件
- **`Running & Todo`** (`plugins/daily_focus/`, enabled by default): Track multiple things you're currently doing (`Running`) alongside a daily checklist with optional `HH:MM` bubble reminders (e.g., `15:30 开组会`), a collapsible **`Done`** group (checking off either `Running` or `Todo` moves it into `Done`; uncheck to restore, or click `×` / `清空` to delete), a **daily history log** (right-click → `每日记录`, compact month grid backed by `history.json` to browse what you finished on any date) with a **gentle new-day confirmation prompt** (archives `Done` to the previous working day — or click `先算昨天` if you're still working past midnight), double-click inline editing, drag-and-drop reordering & cross-list conversion (`Running ⇄ Todo`), a low-key **`Ideas 存钱罐`** corner jar (right-click → `Ideas 存钱罐`, or drag cards onto the bottom bar) with random pick & one-click promote (`→R` / `→T`), a compact `▶ Running` strip on the Overview tab, and live AI background task status. Unchecked items carry over across days cleanly.
- **`日程日历`** (`plugins/schedule/`, enabled by default): Standalone dark-glass month calendar window (right-click → `日程日历`) with date/time/all-day pickers, a pull-out **24h Day Timeline drawer** (pinned `整天` section + parallel side-by-side columns for overlapping slots), solar & major Chinese holidays (2025–2028) + daily Gemi festival greeting bubbles, **friends' yearly birthdays** (`生日` button inside the calendar window — no extra right-click entry!), color tags (`日常 / 重要 / 会议 / DDL`), upcoming event strip, and `HH:MM` bubble reminders.

### How to Enable / Disable Plugins / 如何开关插件
1. **Right-click Gemi** → **`插件管理`** → check or uncheck any built-in plugin, then **restart Gemi** to apply.
2. *(Alternative)* Edit `"plugins"` in `data/user_config.json` (gitignored):
   ```json
   {
     "plugins": {
       "daily_focus": false
     }
   }
   ```
   *(Disabled plugins are skipped via AST metadata scan and are never imported or executed.)*

### How to Add Your Own Plugin / 如何自己添加插件
1. Copy [`examples/extension_example.py`](examples/extension_example.py) to:
   - **`extensions/<your_id>/extension.py`** (or `extensions/<your_id>.py`) for private local use — automatically ignored by Git.
   - **`plugins/<your_id>/extension.py`** if you want to share it as an optional toggleable plugin (optionally add `PLUGIN_NAME`, `PLUGIN_DESC`, and `DEFAULT_ENABLED = True/False` at the top).
2. Implement a `register(ctx)` function. Available hooks on `ctx`:
   - `ctx.data_dir`: local directory under `data/extensions/<id>/` (auto-created)
   - `ctx.notify(state, title, message, ttl=..., show_bubble=True)`
   - `ctx.get_active_tasks()`
   - `ctx.register_panel_tab(title, widget_factory, tab_id=...)`
   - `ctx.register_overview_widget(widget_factory)`
   - `ctx.register_menu_action(label, callback)`
   - `ctx.open_panel(tab_id=...)`
   - `ctx.on_state_change(callback)` / `ctx.on_shutdown(callback)`
3. Restart Gemi — errors inside any plugin are isolated and logged to stderr so Gemi never crashes.

---

## Make Your Own Animated Pet / 制作专属角色动画

1. Prepare a `#00FF00` green-screen `.mp4` clip (tip: use Image-to-Video with **first frame = last frame** for a seamless loop, fixed camera, no shadow/text).
2. Ensure `ffmpeg` is installed on your machine.
3. Run:

```bash
python scripts/build_video_sprites.py path/to/your_idle.mp4 --state idle --fps 12
```

This automatically extracts frames, chroma-keys and despills green fringes, locks a single union bounding box across all frames (zero jitter), and outputs `assets/sprites/<state>_anim.webp`. Restart `main.py` and your new character is live!

---

## Project Structure

```text
gemini-pet/
├── assets/
│   ├── sprites/*_anim.webp   # 7 portable transparent animated loops (61 frames each)
│   ├── spritesheet.png       # Static fallback atlas
│   └── manifest.json
├── docs/
│   ├── preview.png           # README showcase banner
│   └── quota-panel.png       # Status panel & quota monitor screenshot
├── gemini_pet/
│   ├── config.py             # States, priorities, theme colors & paths
│   ├── extensions.py         # Toggleable `plugins/` + local `extensions/` loader
│   ├── approvals.py          # Pending command approvals & ask_question store
│   ├── quota.py              # Official `agy usage --json` monitor & alerts
│   ├── state.py              # Multi-session priority state store
│   ├── server.py             # Localhost HTTP API + status.json watcher
│   ├── sprite_engine.py      # WebP / PNG-sequence animation & particle engine
│   ├── hooks/
│   │   ├── antigravity_hook.py   # Antigravity hooks + auto-launcher
│   │   └── gemini_cli_hook.py    # Gemini CLI hooks bridge
│   └── ui/
│       ├── approval_card.py  # Floating 60s command approval card
│       ├── bubble.py         # Frosted floating status speech bubble
│       └── pet_window.py     # Frameless transparent window, popover & tray
├── plugins/
│   ├── daily_focus/
│   │   └── extension.py    # Built-in optional Running & Todo + Ideas jar plugin
│   └── schedule/
│       ├── extension.py    # Built-in optional month calendar & schedule plugin
│       └── holidays.py     # Solar & Chinese festival labels + greetings
├── examples/
│   └── extension_example.py  # Minimal template for custom plugins
├── scripts/
│   ├── build_video_sprites.py
│   ├── build_sprites.py
│   ├── build_gemi_sprites.py
│   ├── install_antigravity_hooks.py
│   ├── install_gemini_hooks.py
│   └── demo_states.py
├── main.py
├── start.bat
├── requirements.txt
├── LICENSE
└── ASSETS_NOTICE.md
```

---

## Platform & License Notes

- **Platform**: Primarily tested on **Windows 10/11** (`PySide6` runs on macOS and Linux too via `python main.py`; `start.bat` is Windows-only).
- **License**: Source code is licensed under [MIT](LICENSE). Artwork under `assets/` is **unofficial non-commercial fan art** — please read [ASSETS_NOTICE.md](ASSETS_NOTICE.md) before redistributing.
