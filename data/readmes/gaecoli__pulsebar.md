<div align="center">

# PulseBar

**A native, single-binary macOS menu bar cockpit for system health, AI usage & quotas, fast POSIX disk hygiene, and hardware control.**

Pure Swift · Zero background LaunchAgent daemons · **`~9–10 MB` idle Footprint** · **`<0.5%` quiet CPU** · **`0` telemetry** · **English & 简体中文** · **Apple Silicon & Intel**

[Screenshots](#screenshots) · [Features](#features) · [Install](#install) · [CLI](#cli) · [Performance](#performance) · [中文说明](#中文说明)

<br />

<img src="docs/assets/overview-light.png" alt="PulseBar Overview (Light)" width="720" />

</div>

---

## Screenshots

<table>
  <tr>
    <td align="center"><b>Dark Mode (English)</b><br /><img src="docs/assets/overview-dark.png" width="380" alt="PulseBar Dark Mode" /></td>
    <td align="center"><b>AI Trend, Quotas &amp; Budget</b><br /><img src="docs/assets/ai-quotas.png" width="380" alt="PulseBar AI Usage & Quotas" /></td>
  </tr>
  <tr>
    <td align="center"><b>System Health &amp; Listening Ports</b><br /><img src="docs/assets/health-ports.png" width="380" alt="PulseBar Health & Ports" /></td>
    <td align="center"><b>Right-Click Quick Menu</b><br /><img src="docs/assets/quick-menu.png" width="210" alt="PulseBar Quick Menu" /></td>
  </tr>
</table>

---

## Features

- **System Overview** — Real-time CPU, memory (click ring for **Active / Wired / Compressed / Swap** breakdown), disk, network chart + on-demand **local IPv4**, SoC temperature, uptime, MacBook battery health/cycles/watts, Top 6 processes, and Bluetooth battery badges.
- **AI Usage & Quotas** — Local incremental ledger across **Claude, Codex, Antigravity, Copilot, Cursor, Gemini CLI, Windsurf, Cline / Roo Code, DeepSeek, Muse, and OpenCode** with 7d/30d bar + line trend chart (`Token / $` toggle), cache-hit savings, live quota bars with relative reset countdowns (`5h` / `7d` / `AIC` / `Chat` / `Completions`), DeepSeek balance, daily budget alerts, and **CSV / Markdown export**.
- **Disk Space Lens & Duplicate Finder** — Pure POSIX (`opendir`/`readdir`/`fstatat`, `AT_SYMLINK_NOFOLLOW`) streaming directory scanner with interactive **DaisyDisk-style segmented bar**, breadcrumb navigation, LRU cache, **Top 20 large files**, **3-stage duplicate large file detector** (size → 4KB prefix → SHA-256), safe cache cleaning with dry-run preview, and project artifact purging.
- **Smart App Uninstaller** — Multi-core parallel scanning (`DispatchQueue.concurrentPerform`), batch-uninstall apps + leftovers to Trash (reversible).
- **System Health & Ports** — Reversible `LaunchAgents` toggles, on-demand **listening TCP ports** inspector (safe `SIGTERM`), and a 9-point local system doctor running in **`~9 ms`**.
- **Hardware Control** — External display physical port detection (`HDMI`, `USB-C`, `DP`), DDC/CI input switching & brightness, dead-pixel test overlay, clean-screen keyboard lock, CoreAudio output switching, and mic lock.
- **Menu Bar Customization & Alerts** — Toggle CPU / Memory / Disk / Network / Battery / **`AI$`** with presets (`Min / Dev / Bat`), **custom global hotkey** (`⌘⇧M` / `⌥Space` / `⌃⌥M` / `Off`), **Appearance** (`Auto / Light / Dark`), **threshold alerts** (6h cooldown), remembers last tab & disk path, and instant **English / 简体中文** switching.
- **100% Local & Private** — Zero telemetry, zero analytics, zero cloud reporting, direct-argv `posix_spawn` / `Process` across all background monitoring, scanning & diagnostics (only user-triggered isolated Terminal `.command`, root-owned app uninstall admin prompt via `osascript`, and desktop notifications use OS shell/AppleScript), `CryptoKit.SHA256`-verified self-upgrade.

## Install

### One-line `curl` installer (Apple Silicon M1–M4)

```bash
curl -fsSL https://raw.githubusercontent.com/gaecoli/pulsebar/main/scripts/install.sh | bash
```

### Homebrew

```bash
brew install --cask gaecoli/tap/pulsebar
```

To upgrade an existing Homebrew installation:

```bash
brew update && brew upgrade --cask gaecoli/tap/pulsebar
```

### Releases (arm64 + Universal)

Download either the lean **`arm64`** DMG (`2.7 MB`, M1–M4) or the **`universal`** DMG (`3.8 MB`, Intel + Apple Silicon) from [GitHub Releases](https://github.com/gaecoli/pulsebar/releases).

### Build from source

```bash
git clone https://github.com/gaecoli/pulsebar.git
cd pulsebar
make test              # 13-module production regression suite
make install-menubar   # builds & installs /Applications/PulseBar.app
```

## CLI

```bash
pulsebar status            # Snapshot system metrics
pulsebar ai [--csv|--md]   # Today's AI usage, estimated cost & quotas
pulsebar doctor            # 9-point local health diagnostics (~9 ms)
pulsebar doctor --clean    # Clean stale caches and leftovers, then diagnose
pulsebar analyze ~         # Fast POSIX disk usage breakdown
pulsebar startup           # List user LaunchAgents
pulsebar uninstall list    # Multi-core parallel app & leftover scan
pulsebar purge --dry-run   # Preview rebuildable build artifacts
```

## Performance

Measured on Apple Silicon (macOS 14+, Release build; run `make test` for unit regressions and `make soak` for local host footprint/FD/leak/assertion checks):

| Metric | PulseBar |
|---|---|
| Idle CPU (quiet background) | **`~0.0–0.5%`** (10m soak idle avg `0.21%`, max `0.47%`; brief spike on panel open/worker spawn) |
| Idle physical memory (`phys_footprint`) | **`~9–10 MB`** (pure-AppKit host; on-demand SwiftUI worker exits 15s after close) |
| Local host soak harness | `make soak` (`scripts/soak.sh` — checks host footprint, RSS/FD drift, worker auto-exit, KeepAwake roundtrip when idle & `leaks`) |
| App bundle (`arm64` / `universal`) | **`4.0 MB`** / **`6.4 MB`** |
| Background / monitoring shell calls | **`0`** (core monitoring, scanning & diagnostics use direct-argv `posix_spawn` / `Process` with bounded timeout, process-group kill & output cap; OS-mediated exceptions are user-triggered isolated Terminal `.command`, root-owned app uninstall admin prompt via `osascript`, and desktop `osascript` notifications; repo `scripts/*.sh` are install/release/test helpers) |

| CLI Benchmark *(includes ~5 ms macOS process spawn)* | Time |
|---|---|
| `pulsebar analyze /tmp` | **`6.3 ms`** |
| `pulsebar ai --md` | **`6.5 ms`** |
| `pulsebar ai --csv` | **`6.6 ms`** |
| `pulsebar purge --dry-run` | **`7.5 ms`** |
| `pulsebar startup` | **`9.1 ms`** |
| `pulsebar doctor` (9 checks, zero network) | **`9.3 ms`** |
| `pulsebar analyze ~` | **`61.6 ms`** |
| `pulsebar uninstall list` (multi-core) | **`~88–128 ms`** |

## License

MIT © [gaecoli](https://github.com/gaecoli)

---

## 中文说明

**PulseBar** 是一款原生、单二进制的 macOS 菜单栏控制台，采用「纯 AppKit 微宿主机 + 按需 SwiftUI 面板（关面板 15 秒后自动退出回收内存）」架构，集 **系统监控、AI 用量与配额、POSIX 磁盘透视、重复大文件、空间清理、应用卸载、监听端口、显示器/音频/蓝牙控制** 于一体。

- **极致轻量与省电**：纯 Swift 单二进制，零 LaunchAgent 后台守护进程，静默闲置 **`~9–10 MB`** 物理内存（`phys_footprint`）、**`<0.5%`** 静默 CPU（10 分钟 soak 闲置均值 `0.21%`）、**`0`** 遥测（可用 `make test` 跑回归单测，`make soak` 跑 Host 内存/FD/泄漏与保活断言验证）。
- **双架构发布**：每次发版同时提供 **M 系轻量 `arm64` 包（`2.7 MB DMG`）** 与 **Intel + M 通用 `universal` 包（`3.8 MB DMG`）**。
- **安全第一**：全部监控/扫描/清理/诊断路径 **0 处后台 shell 调用**（纯直接 argv `posix_spawn` / `Process` + 超时强杀进程组 + 输出上限；系统介导例外仅限用户手动触发的「隔离终端 `.command`」、「root 归属应用卸载管理员提权 `osascript`」及系统桌面通知 `osascript`，仓库 `scripts/*.sh` 为安装/发版/测试脚本），`CryptoKit.SHA256` 升级校验，`AT_SYMLINK_NOFOLLOW` 不跟随软链，账本与缓存强制 `0600` 权限。
- **一键安装**：
  ```bash
  curl -fsSL https://raw.githubusercontent.com/gaecoli/pulsebar/main/scripts/install.sh | bash
  # 或
  brew install --cask gaecoli/tap/pulsebar
  ```
