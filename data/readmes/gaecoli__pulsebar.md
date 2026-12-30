<div align="center">

# PulseBar

**A native, single-process macOS menu bar cockpit for system health, disk hygiene, hardware control, and AI usage.**

Pure Swift · Zero background daemons · **~16 MB RAM** · **~2.1 MB binary** · **0 leaks** · **English & 简体中文**

[Features](#features) · [Install](#install) · [CLI](#cli) · [Performance](#performance) · [中文说明](#中文说明)

</div>

---

## Features

- **System Overview** — Real-time CPU, memory, disk, network throughput chart, SoC temperature, uptime, MacBook battery health/cycle count/power draw, Top 6 processes, and Bluetooth battery badges.
- **AI Usage & Quotas** — Local incremental ledger across **Claude, Codex, Antigravity, Copilot, DeepSeek, Muse, and OpenCode** with 7d/30d bar + line trend chart, cache-hit savings, live quota bars (`5h` / `7d` / `AIC` / `Chat` / `Completions`), DeepSeek prepaid balance, and configurable **daily budget alerts**.
- **Disk Space Lens & Cleaner** — Pure POSIX (`opendir`/`readdir`/`fstatat`) streaming directory scanner with breadcrumb navigation, LRU caching, safe cache cleaning, installer cleanup, and project build artifact purging (`node_modules`, `target`, `.build`, `dist`).
- **Smart App Uninstaller** — Batch-uninstall apps together with user leftovers to Trash (reversible), with live size bars and running-app indicators.
- **System Health & Startup** — Reversible `LaunchAgents` toggles, one-click safe maintenance, and a 9-point local system doctor.
- **Hardware Control** — External display physical port detection (`HDMI`, `USB-C`, `DP`), DDC/CI input switching & brightness, dead-pixel test overlay, clean-screen keyboard lock, CoreAudio output switching, and microphone lock.
- **Menu Bar Customization & Alerts** — Toggle CPU / Memory / Disk / Network / Battery in stacked or inline mode, global hotkey (`⌘⇧M`), keep-awake timer, optional **threshold alerts** (CPU, memory, low disk, low battery, AI budget, 6h cooldown), and instant **English / 简体中文** switching.
- **100% Local & Private** — Zero telemetry, zero analytics, zero background reporting.

## Install

### One-line `curl` installer (Apple Silicon, macOS 14+)

```bash
curl -fsSL https://raw.githubusercontent.com/gaecoli/pulsebar/main/scripts/install.sh | bash
```

### Homebrew

```bash
brew install --cask gaecoli/tap/pulsebar
```

To upgrade:

```bash
brew upgrade --cask pulsebar
```

### Build from source

```bash
git clone https://github.com/gaecoli/pulsebar.git
cd pulsebar
make test
make install-menubar
```

## CLI

PulseBar ships the headless CLI inside the same single binary (`pulsebar`):

```bash
pulsebar status            # Snapshot system metrics
pulsebar doctor            # Run 9-point local health diagnostics
pulsebar doctor --clean    # Clean stale caches and leftovers
pulsebar analyze ~         # Fast POSIX disk usage breakdown
pulsebar startup           # List user LaunchAgents
pulsebar uninstall list    # List installed apps & leftovers
pulsebar purge --dry-run   # Preview rebuildable build artifacts
```

Force a UI language at launch:

```bash
PULSEBAR_LANG=en /Applications/PulseBar.app/Contents/MacOS/PulseBar
PULSEBAR_LANG=zh /Applications/PulseBar.app/Contents/MacOS/PulseBar
```

## Performance

Measured on Apple Silicon (macOS 14+, Release build):

| Metric | Result |
|---|---|
| Idle CPU | `0.0%` |
| Physical memory (`phys_footprint`) | `16 MB` |
| Memory leaks (`leaks`) | `0 leaks / 0 bytes` |
| Binary / App bundle size | `2.1 MB` / `3.5 MB` |
| `pulsebar analyze ~/Downloads` | `~5 ms` |
| `pulsebar analyze ~/Library` | `~58 ms` |
| `pulsebar startup` | `~9 ms` |

## License

MIT © [gaecoli](https://github.com/gaecoli)

---

## 中文说明

**PulseBar** 是一款原生、单进程的 macOS 菜单栏系统控制台，集 **系统监控、AI 用量与配额、磁盘空间透视、空间清理、应用卸载、系统体检、显示器/音频/蓝牙控制** 于一体。

- **极致轻量**：纯 Swift 单二进制，无后台守护进程，常态内存约 **`16 MB`**、CPU **`0.0%`**、`0` 内存泄漏、整包仅 **`3.5 MB`**。
- **100% 本地隐私**：无任何埋点、遥测或数据上报。
- **双语切换**：自动跟随系统语言，也可在菜单栏右键面板一键切换 **自动 / 中 / EN**。
- **自定义菜单栏与告警**：支持在顶部状态栏自由组合 CPU / 内存 / 磁盘 / 网速 / 电池（堆叠或分栏），并内置 CPU、内存、低磁盘、低电量及 AI 日预算告警（6 小时冷却防打扰）。
- **支持多种 AI 工具**：本地增量统计 Claude、Codex、Antigravity、Copilot、DeepSeek、Muse、OpenCode 用量与费用（支持 GPT-4o / GPT-4.1 / GPT-5 / o3 / Gemini / DeepSeek-R1 等模型定价），实时展示配额进度条（`5h` / `7d` / `AIC` / `Chat` / `Completions`）与预付余额。

### 快速安装

```bash
# 一键安装（推荐，Apple Silicon / macOS 14+）
curl -fsSL https://raw.githubusercontent.com/gaecoli/pulsebar/main/scripts/install.sh | bash

# 或使用 Homebrew
brew install --cask gaecoli/tap/pulsebar
```
