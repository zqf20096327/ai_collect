# Meridian — AI-Powered Academic Assignment & Planning Platform

Meridian is a full-stack academic operating system built for Amirkabir University of Technology (`https://courses.aut.ac.ir`) students. It combines a modular read-only Moodle LMS integration, a deterministic **Google OR-Tools CP-SAT** scheduling optimizer, an interactive drag-and-drop academic calendar, deadline risk analytics, and a context-aware AI assistant with explicit confirmation gates.

## Downloads & Installation (v2.2.0)

Grab the latest release binaries from **[GitHub Releases](https://github.com/ARTESHMAN/meridian-academic-os/releases/latest)**:

- **Windows (x64 Installer)**: Download `Meridian-Setup-2.2.0-x64.exe` and run it. No Python or Node.js required.
- **Debian / Ubuntu (amd64)**:
  ```bash
  sudo apt install ./meridian_2.2.0_amd64.deb
  meridian
  ```
- **Arch Linux (x86_64)**:
  ```bash
  sudo pacman -U ./meridian-academic-os-2.2.0-1-x86_64.pkg.tar.zst
  meridian
  ```
  (Or inspect/build using [packaging/arch/PKGBUILD](packaging/arch/PKGBUILD).)
- **Android (Standalone APK)**: Download `Meridian-debug.apk` and install directly on your phone (uses the built-in native `AutLms` SSO plugin — no backend server needed).

## Quick Start (Web / From Source)

```powershell
.\start.ps1
```

Open **http://127.0.0.1:8000** in your browser. Click **Launch AUT CE Semester Sandbox** to explore immediately with preloaded Operating Systems, Algorithms, Computer Networks, Database Systems, and AI courses — or connect your live `courses.aut.ac.ir` account in **AUT LMS Sync**.

- **Interactive API Docs**: `http://127.0.0.1:8000/docs`
- **Architecture Documentation**: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
- **Engineering Roadmap**: [docs/ROADMAP.md](docs/ROADMAP.md)

## Key Capabilities

1. **Modular AUT LMS Vault (`courses.aut.ac.ir`)**
   - Verified live against AUT's Moodle 4.5+/5.x instance (`login/token.php`, `login/index.php`, `accounts.aut.ac.ir/cas/login`).
   - Prefers official Moodle Mobile Web Services REST API; falls back cleanly to Moodle form login + HTML parsing and CAS/SSO detection.
   - Strictly read-only: never submits assignments, never bypasses CAPTCHA/MFA, and encrypts stored secrets with **Fernet (AES-128-CBC + HMAC-SHA256)**.
   - SHA-256 content diffing detects new assignments and modified deadlines while preserving manual user overrides.

2. **Deterministic Google OR-Tools CP-SAT Scheduling Engine**
   - Discretizes planning horizons (7–30 days) into 30-minute slots.
   - Enforces hard constraints: daily capacity budgets, fixed classes/personal events, locked manual blocks, and recovery breaks after max continuous study duration.
   - Multi-objective optimization: minimizes deadline tardiness weighted by composite importance (urgency × academic weight × difficulty × priority), front-loads critical tasks, rewards contiguous blocks to avoid context switching, and detects overloaded days.
   - Includes **What-If Scenario Simulator** and **Exam Preparation Mode**.

3. **Interactive Academic Calendar**
   - Month / Week / Day views with drag-and-drop rescheduling across days, inline +/-30m resize controls, lock/unlock persistence, completion logging, daily capacity bars, and Persian/English bidirectional (`dir="auto"`) rendering.

4. **Hybrid AI Academic Assistant**
   - Works out-of-the-box with zero external API keys; optionally connects to Gemini, OpenAI-compatible APIs, or local Ollama.
   - Parses natural-language availability ("I have 5 hours available today, 3 hours tomorrow, and 6 hours on Thursday"), priority updates, workload estimates, exam planning, and risk questions.
   - Consequential actions present interactive **Approve / Cancel** confirmation cards before modifying your schedule.

## Running Automated Tests

```powershell
.\backend\.venv\Scripts\python.exe -m pytest backend\tests\test_meridian.py -v
```
