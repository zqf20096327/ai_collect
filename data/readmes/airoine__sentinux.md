# Sentinux

[![Release](https://img.shields.io/github/v/release/airoine/sentinux?style=flat-square&color=3584e4)](https://github.com/airoine/sentinux/releases)
[![CI & Packaging](https://img.shields.io/github/actions/workflow/status/airoine/sentinux/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/airoine/sentinux/actions/workflows/ci.yml)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-3776ab?style=flat-square)](https://www.python.org/)
[![Linux](https://img.shields.io/badge/Linux-Ubuntu%20%7C%20Debian%20%7C%20Fedora-26a269?style=flat-square)](https://github.com/airoine/sentinux)
[![License: GPL v3](https://img.shields.io/badge/license-GPLv3-blue?style=flat-square)](LICENSE)

> **Have you ever wondered if your Linux PC quietly has a security hole?**
> In today's world, you have to watch everything — an outdated package with a known CVE, an SSH key missing a passphrase, a Docker port silently bypassing your firewall, a loose permission on a `.env` file, or an app leaking data in cleartext over the network. Even on Linux, assuming everything is fine is no longer enough.
>
> **Sentinux** gives you a fast, transparent security health check for your **Ubuntu, Debian, or Fedora** workstation — and also serves as an instant **quick-audit tool for any Linux server** (directly in the terminal or agentlessly over SSH).
> **Works with or without AI:** run completely offline with deterministic checks only (`None`), pair it with a **100% local AI** (Ollama, `llama.cpp`, LM Studio, vLLM), or optionally connect a Cloud AI API behind a strict fail-closed privacy shield.

Sentinux installs as a native **`.deb` or `.rpm` package** and runs **locally on your machine with zero web server and zero open HTTP ports**:
- **On headless servers**: run the full-featured `sentinux` CLI (100% feature parity with the GUI, no graphical libraries required) for rapid local or remote server audits.
- **On Linux desktops**: open **Sentinux** directly from your GNOME / KDE / XFCE application menu (`sentinux-gui` or `sentinux gui`) to inspect your PC or remote Linux servers over SSH.

<p align="center">
  <img src="https://raw.githubusercontent.com/airoine/sentinux/main/docs/screenshots/01-dashboard-dark.png" alt="Sentinux GTK 4 Dashboard (Dark Mode)" width="100%" />
</p>

> [!IMPORTANT]
> ### Privacy, 100% Local Execution & Zero-Risk Guarantee
> - **100% Local & Zero Telemetry:** Sentinux runs completely locally on your Linux machine with **zero background daemon, zero analytics/telemetry, zero tracking, zero web server, and zero open HTTP ports**.
> - **No Sensitive Data Ever Leaves Your PC:** Passwords, SSH private keys, `/etc/shadow` hashes, `.env` files, shell history secrets, and API keys are **never uploaded, shared, or logged**. Every audit check — including workstation/dev hygiene & shell history scanning — executes 100% locally on your machine.
> - **Zero Risk of Breaking Your System (Strictly Read-Only):** Installing and running Sentinux **never modifies** any file, service, firewall rule, or package on your computer. Every single read-only command executed during an audit is transparently recorded in the built-in **Command Log** (`sentinux log`) so you can verify everything Sentinux ran. Remediation scripts are only generated as `.sh` files for you to inspect and optionally run yourself.
> - **You Control Every Optional Network Call (100% Offline Air-Gapped Mode Supported):**
>   - **AI is completely optional:** Run completely offline (`None`), use a **100% local AI** (Ollama / `llama.cpp`), or optionally connect your own cloud API key (stored encrypted in your OS keyring / AES-256-GCM vault, never readable outside Sentinux). Before any cloud AI request, Sentinux's **Fail-Closed Privacy Shield & Strict Cloud Mode** strip all sensitive data and abort the request if any secret pattern remains — verifiable anytime via `sentinux privacy-check`.
>   - **CVE lookup is optional & anonymous:** Querying the public **OSV.dev** database sends only generic distro package names & versions (zero host/user data) and can be disabled anytime (`--no-cve` or uncheck in the GUI) for a **100% offline, zero-Internet audit**.
> - **100% Open Source (GPLv3):** Every single line of code is public, auditable, and verifiable.

> [!CAUTION]
> **Manual remediation scripts notice:** While Sentinux itself is **strictly read-only** and cannot break your machine, **manually executing generated Bash remediation scripts** (SSH, firewall, `sysctl`, package upgrades) can disrupt services, lock out remote SSH access, or destabilize a host. Generated scripts simulate in dry-run mode **by default** (`bash <script>.sh`, no root required). Always create a backup/snapshot first (e.g., Timeshift or VM snapshot), review every line, preview the simulation, and only run `sudo bash <script>.sh --apply` (alias `--exec`) once verified.

---

## Documentation & Wiki

Full guides and visual walkthroughs are available in the **[Sentinux GitHub Wiki](https://github.com/airoine/sentinux/wiki)**:
- [Home & Architecture Overview](https://github.com/airoine/sentinux/wiki)
- [Installation Guide (Ubuntu, Debian, Fedora)](https://github.com/airoine/sentinux/wiki/Installation)
- [Desktop GUI Walkthrough (GTK 4)](https://github.com/airoine/sentinux/wiki/Desktop-GUI-Guide)
- [Complete CLI Reference](https://github.com/airoine/sentinux/wiki/CLI-Reference)
- [AI Providers, Encrypted Vault & Fail-Closed Privacy Shield](https://github.com/airoine/sentinux/wiki/AI-Providers-and-Privacy-Shield)
- [Read-Only Bash Remediation Scripts](https://github.com/airoine/sentinux/wiki/Read-Only-Remediation-Scripts)
- [Network Leak & Hardware Audits](https://github.com/airoine/sentinux/wiki/Network-and-Hardware-Audit)
- [Containers, Dev Hygiene & Continuous Monitoring](https://github.com/airoine/sentinux/wiki/Containers-Hygiene-and-Monitoring)
- [Deep Scan & Transparent Command Log](https://github.com/airoine/sentinux/wiki/Deep-Scan-and-Command-Log)
- [Known Findings Triage & History](https://github.com/airoine/sentinux/wiki/Known-Findings-Triage)

---

## Key Features

- **Strictly Read-Only — Safe-by-Default Auditable Bash Fix Scripts**: Sentinux never modifies your OS. Select one or multiple findings and let the configured AI (or built-in offline templates) generate a commented, safety-checked `.sh` script with built-in config backups (`/var/backups/sentinux-*`). Generated scripts simulate in dry-run mode **by default** and require explicit `--apply` (or `--exec`) to perform changes so the administrator stays in full control.
- **Full Transparency — Built-In Command Execution Log (`sentinux log` + GTK 4 *Command Log* View)**:
  - Records every read-only shell command, file read, existence check, and optional OSV.dev API batch run during an audit — with phase, execution time (ms), line count, `sudo` flag, and status (`OK`, `EMPTY`, `DENIED`, `ERROR`, `TIMEOUT`).
  - Clearly highlights any probes skipped for lack of `sudo` (including localized EN/FR/ES/DE error messages), never stores passwords or raw `stdout`, and is never transmitted to AI providers.
- **Optional Deep Scan Mode (`--deep` / GTK 4 Toggle)**:
  - **100% installed package CVE check** via paginated **OSV.dev** batches (instead of the fast 60 priority-package cap in Standard mode).
  - **System file integrity verification** (`dpkg --verify` on Ubuntu/Debian, `rpm -Va` on Fedora) to detect tampered system binaries and libraries while ignoring normal config file edits.
  - **Deep hardening & hardware probes**: CPU hardware vulnerability mitigations (`/sys/devices/system/cpu/vulnerabilities/*`), pending BIOS/UEFI/device firmware updates (`fwupdmgr`), world-writable system paths (`/etc`, `/usr/local`, `/opt`, `/var/www`), `fs.suid_dumpable`, `auditd` status, and extended SUID/SGID, `.env`/`.pem`/`.key`, and system persistence scans.
- **Multi-Distro Hardening & CVE Auditing (Local & Agentless SSH)**:
  - **Ubuntu / Debian**: `apt`, `dpkg`, `ufw`, `nftables`, `iptables`/`ip6tables`, `AppArmor`, `unattended-upgrades`.
  - **Fedora**: `dnf`, `rpm`, `firewalld`, `nftables`, `iptables`/`ip6tables`, `SELinux`, `dnf-automatic`.
  - Checks SSH configuration, real inbound host firewall filtering (including Docker-only chain detection and IPv4-vs-IPv6 `ip6tables` gaps), MAC status, kernel `sysctl`, sensitive file permissions (`/etc/shadow`, `~/.ssh`), UID 0 accounts, `sudoers`, risky `systemd` services, and known package CVEs via **OSV.dev**.
- **Docker / Podman & Desktop Sandbox Auditing (Flatpak / Snap)**:
  - Detects the classic **Docker UFW/firewall bypass** (`0.0.0.0` host port bindings bypassing UFW rules), `--privileged` containers, mounted `docker.sock`/`podman.sock`, dangerous capabilities, shared host namespaces, root containers, `docker` group members, overly broad **Flatpak** permissions (`--filesystem=host`), and **Snap** `classic` confinement.
- **Workstation & Dev Hygiene + Persistence Auditing (100% Local, Zero Secret Storage)**:
  - Flags SSH private keys without a passphrase, bad key permissions, weak algorithms, overly permissive credential/dotenv files (`.aws/credentials`, `.kube/config`, `.netrc`, `.git-credentials`, `.env`), shell history secret leaks (counts & categories only — never stores secret text), `/etc/ld.so.preload`, suspicious `cron`/`autostart`/`systemd --user` persistence, processes running from deleted binaries, and dangerous SUID binaries.
- **Automatic Baseline Diff, Lightweight Scheduled Monitoring & Top-Bar System Tray Icon (`systemd --user` + StatusNotifierItem)**:
  - Automatically compares every audit with the previous report for the same target (score delta, new/resolved findings, escalations, newly exposed ports, new CVEs).
  - Optional lightweight **`systemd --user` timer** (`hourly`, `daily`, `weekly`) with native Linux desktop notifications (`notify-send` / D-Bus fallback) alerting only on security regressions across **Ubuntu, Debian, and Fedora**.
  - **Native Top-Bar Tray Indicator (`sentinux-tray` / `sentinux tray`)**: automatically appears in the desktop top bar when scheduling is enabled (zero GTK 3 / AppIndicator3 dependency — built directly on Gio D-Bus `StatusNotifierItem`). Shows the latest security score/grade, last report summary, next scheduled audit time, and 1-click shortcuts (*Open latest report*, *Run quick audit*, *Run Deep Scan*, *Open Monitoring*, *Open Command Log*). Works out-of-the-box on **Ubuntu (GNOME), KDE Plasma, XFCE, Cinnamon, MATE, LXQt, and Waybar**, and on vanilla **Fedora / Debian GNOME** with the standard `gnome-shell-extension-appindicator` extension.
- **Inbound & Outbound Network Analysis + Cleartext Leak Detection**:
  - Lists exposed vs. localhost-only listening ports, active connections mapped to process/PID and `/proc/<pid>/exe`, active DNS servers and observed DNS queries, and timed `tcpdump` capture (with automatic socket-polling fallback) scanning unencrypted traffic for leaked credentials, API keys, private keys, and Luhn credit card numbers (samples automatically redacted).
- **Complete PC & Server Hardware Inventory**:
  - BIOS/UEFI vendor, version & release date, Secure Boot, TPM, CPU model/cores/threads/frequencies/caches/virtualization/temperature, RAM + `dmidecode` DIMM modules, storage drives (NVMe SSD / SATA SSD / HDD / LUKS encryption), mounted partitions, GPUs, network interfaces, and battery health (`sentinux sysinfo` + dedicated desktop screen).
- **Pluggable Local or Cloud AI + Dynamic Model Discovery**:
  - **100% Local AI**: Ollama, `llama.cpp`, LM Studio, vLLM (OpenAI-compatible endpoints).
  - **Cloud APIs**: OpenAI, Anthropic (Claude), Google Gemini, Mistral AI, OpenRouter, or custom HTTP auth headers/schemes.
  - Dynamically queries available models for the selected provider, sorts them **newest released first**, automatically picks the latest released model by default, and remembers any model you explicitly choose across launches (with 1-click reset to auto-latest).
- **Encrypted API Key Storage & Fail-Closed AI Privacy Shield**:
  - API keys are stored encrypted in your OS keyring (`libsecret`: GNOME Keyring / KWallet) with an automatic **AES-256-GCM** local vault fallback (`~/.sentinux/vault.enc`, `chmod 600`), never displayed back or exportable.
  - Multi-layer scrubber automatically redacts private keys, `/etc/shadow` hashes, SSH keys, passwords, DB URLs, API keys (including your own vaulted keys), JWTs, HTTP auth headers/cookies, emails, `/home/<user>` paths, IPv4/IPv6, MAC, IBAN, credit cards, and high-entropy secrets before anything leaves your host.
  - **Strict Cloud Mode** (enabled by default) omits raw evidence excerpts and local DNS domains, and an independent **fail-closed check** blocks the request if any residual secret pattern remains.
- **Known Findings Triage (`KNOWN`) & Permanent Audit Trail**:
  - Acknowledge accepted observations with a justification (per-machine or global `*`): they remain visible on future audits with a `KNOWN` badge (zero score penalty), can be reset anytime, and maintain a full chronological history.
- **Multilingual & Native GNOME Aesthetics**:
  - Built-in **English, French, Spanish, and German** (auto-detected from system locale, live-switchable in the desktop header bar, configurable via `sentinux lang`), plus 1-click **Dark / Light** GNOME Adwaita theme and `F11` fullscreen support.

---

## Screenshots

| Configure Audit, Deep Scan & AI Engine | Findings & Read-Only Fix Scripts |
| :---: | :---: |
| ![Configure & Scan](https://raw.githubusercontent.com/airoine/sentinux/main/docs/screenshots/03-scan-config.png) | ![Findings & Fix Scripts](https://raw.githubusercontent.com/airoine/sentinux/main/docs/screenshots/04-findings-script.png) |

| Transparent Audit Command Log | Continuous Monitoring (`systemd --user`) & Baseline Diff |
| :---: | :---: |
| ![Audit Command Log](https://raw.githubusercontent.com/airoine/sentinux/main/docs/screenshots/11-command-log.png) | ![Continuous Monitoring & Diff](https://raw.githubusercontent.com/airoine/sentinux/main/docs/screenshots/10-monitoring-diff.png) |

| Hardware & BIOS Specifications | Inbound / Outbound Network & Leaks |
| :---: | :---: |
| ![Hardware Specs](https://raw.githubusercontent.com/airoine/sentinux/main/docs/screenshots/05-hardware-specs.png) | ![Network & Leaks](https://raw.githubusercontent.com/airoine/sentinux/main/docs/screenshots/06-network-leaks.png) |

| AI Privacy Inspector & History | Known Findings Triage & Audit Trail |
| :---: | :---: |
| ![AI Privacy Inspector](https://raw.githubusercontent.com/airoine/sentinux/main/docs/screenshots/08-privacy-inspector.png) | ![Known Findings](https://raw.githubusercontent.com/airoine/sentinux/main/docs/screenshots/07-known-findings.png) |

| Light Theme (GNOME Adwaita Light) | Server CLI Output |
| :---: | :---: |
| ![Dashboard Light Mode](https://raw.githubusercontent.com/airoine/sentinux/main/docs/screenshots/02-dashboard-light.png) | ![Sentinux Server CLI Output](https://raw.githubusercontent.com/airoine/sentinux/main/docs/screenshots/09-cli-terminal.png) |

---

## Installation

### Option 1 — Download Native Packages from GitHub Releases (Recommended)

Grab the latest `.deb` or `.rpm` from **[GitHub Releases](https://github.com/airoine/sentinux/releases)** (both packages and `SHA256SUMS.txt` are built automatically by GitHub Actions):

```bash
# Ubuntu / Debian Desktop (CLI + GTK 4 desktop app + menu icon)
sudo apt install ./sentinux_1.5.0_all.deb

# Ubuntu / Debian Headless Server (CLI only, no GTK dependencies)
sudo apt install --no-install-recommends ./sentinux_1.5.0_all.deb

# Fedora Workstation (CLI + GTK 4 desktop app + menu icon)
sudo dnf install ./sentinux-1.5.0-1.*.noarch.rpm

# Fedora Server (CLI only)
sudo dnf install --setopt=install_weak_deps=False ./sentinux-1.5.0-1.*.noarch.rpm
```

### Option 2 — Build Locally from Source

```bash
git clone https://github.com/airoine/sentinux.git
cd sentinux

# Debian / Ubuntu .deb
./packaging/build-deb.sh
sudo apt install ./dist/sentinux_1.5.0_all.deb

# Fedora .rpm
sudo dnf install rpm-build desktop-file-utils python3-devel
./packaging/build-rpm.sh
sudo dnf install ./dist/sentinux-1.5.0-1.*.noarch.rpm
```

### Option 3 — Universal Installer Script

```bash
sudo ./packaging/install.sh              # Desktop (CLI + GTK 4 + app launcher)
sudo ./packaging/install.sh --cli-only   # Server (CLI only)
sudo ./packaging/install.sh --uninstall  # Clean uninstall
```

---

## Quick Start

### Desktop GUI (GTK 4)

Launch **Sentinux** from your application menu or run:
```bash
sentinux-gui
# or:
sentinux gui
```

### Server & Terminal CLI

```bash
# 100% offline, zero-Internet local security audit (no AI, no OSV.dev network calls)
sentinux audit --ai-provider none --no-cve --accept-risk

# Deep Scan (100% packages on OSV.dev, dpkg/rpm integrity, CPU vulns, firmware, world-writable & SUID/SGID)
sentinux audit --deep --sudo --ask-sudo-pass --show-commands --ai-provider ollama

# Inspect the full transparent Command Log of any saved audit (filter by phase/status or export JSON)
sentinux log latest
sentinux log latest --status denied
sentinux log latest --phase packages --json

# Local security audit with local Ollama AI + generate a reviewable Bash fix script
sentinux audit --ai-provider ollama --network-capture 10 --output-script ~/sentinux-fix.sh

# Store a cloud API key securely (masked input, encrypted in OS keyring / AES-256-GCM vault)
sentinux key-set gemini

# Agentless remote SSH audit on an Ubuntu/Debian/Fedora server (Strict Cloud Mode active)
sentinux audit --ssh ubuntu@192.168.1.50 --ssh-key ~/.ssh/id_ed25519 --sudo --ask-sudo-pass --ai-provider gemini

# Inspect saved reports with filters, CVEs, network, hardware, command log, and Markdown export
sentinux reports
sentinux show latest --severity high --search ssh --details --commands
sentinux show latest --all --export-md ~/security-report.md

# Generate or review read-only Bash remediation scripts (dry-run by default)
sentinux script latest --all --ai-provider ollama --output ~/fix-server.sh
bash ~/fix-server.sh                     # Dry-run simulation by default (no changes, no sudo needed)
sudo bash ~/fix-server.sh --apply        # Explicitly apply changes after review (alias: --exec)
sentinux scripts                         # List previously generated scripts
sentinux script-show latest              # Display the latest generated script

# Inspect the exact anonymized JSON payload allowed to leave for AI
sentinux privacy-check latest --ai-provider openai

# Hardware & BIOS inventory (local or over SSH, with optional JSON output)
sentinux sysinfo --sudo
sentinux sysinfo --json

# Dedicated inbound/outbound network & cleartext leak analysis
sentinux network --duration 15 --sudo

# Compare latest audit against previous baseline (Diff)
sentinux diff

# Activate lightweight scheduled monitoring (systemd --user), desktop alerts & top-bar tray icon
sentinux schedule enable --cadence daily --notify --only-regressions --tray
sentinux schedule status
sentinux schedule test-notify
sentinux tray --status
sentinux watch-run

# Known findings triage & audit trail
sentinux ack latest service-avahi-daemon-service --reason "mDNS needed on office LAN"
sentinux known --history
sentinux reset-known service-avahi-daemon-service --target local --report latest

# Discover available AI models (newest first), set/reset default model, configure language, and check vault status
sentinux providers --provider gemini --test gemini
sentinux model gemini gemini-2.5-pro     # Pin default model for next launches (CLI & GUI)
sentinux model gemini --reset            # Revert to automatic latest released model
sentinux lang en
sentinux key-status
```

---

## Development & Tests

```bash
uv sync --extra dev
uv run ruff check src tests
uv run pytest -v
```

## Security, Changelog & License

- See [SECURITY.md](SECURITY.md) for details on the fail-closed AI privacy scrubber, encrypted API key storage, and read-only safety architecture.
- See [CHANGELOG.md](CHANGELOG.md) for release notes and [CONTRIBUTING.md](CONTRIBUTING.md) to contribute.
- Licensed under the **GNU General Public License v3.0 (GPLv3)** ([LICENSE](LICENSE)).
