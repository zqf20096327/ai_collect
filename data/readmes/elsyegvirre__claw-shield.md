# 🛡️ AgentGuard

**Zero-trust firewall & sandbox for local AI agents.**  
Stop autonomous agents from accidentally running `rm -rf`, leaking `.env` secrets, or pushing broken code to `main`.

[![Release](https://shields.io)](https://github.com/elsyegvirre/claw-shield/releases)

### 📥 Direct Downloads (Windows)

[![Download MSI Installer](https://shields.io)](https://github.com/elsyegvirre/claw-shield/releases/download/v1.0.0/AgentGuard-Setup-x64.msi)
[![Download PS1 Script](https://shields.io)](https://github.com/elsyegvirre/claw-shield/releases/download/v1.0.0/install.ps1)

---

## 🎥 Demo

*(Insert a 5–7 second GIF here: on the left, an AI agent tries to delete a folder or read `.env`; on the right, a red AgentGuard prompt blocks the action)*

---

## ✨ Why AgentGuard?

AI agents are great until they hallucinate a destructive shell command. **AgentGuard** wraps any CLI agent in a lightweight, zero-config security layer:

- 🔒 **Secret Blocker:** Automatically redacts `.env`, SSH keys, and API tokens before they reach the LLM context.
- 🛑 **Destructive Command Interception:** Pauses risky commands (`rm -rf`, `Remove-Item -Recurse`, `DROP TABLE`, `git push --force`) for human approval.
- 📦 **Instant Rollback:** Takes lightweight filesystem snapshots before every agent session.
- ⚡ **Zero Latency:** Written in Rust with native Windows/Linux/macOS binaries — adds `<2ms` overhead.

---

## 🚀 Quick Start (30 seconds)

### Windows (PowerShell One-Liner)
Run this in PowerShell to download and execute `install.ps1` automatically:

```powershell
irm https://github.com | iex
```

Or download the **[AgentGuard-Setup-x64.msi](https://github.com)** installer above and run it with a double-click.

### macOS / Linux
```bash
curl -fsSL https://github.com | sh
```

### Usage
Wrap any AI agent command with `guard`:

```bash
guard run "open-interpreter"
# or
guard run "claude"
```

---

## ⚙️ Configuration (`guard.yaml`)

Customize security rules in your project root:

```yaml
block_paths:
  - "**/.env*"
  - "~/.ssh/**"
  - "**/secrets.*"

require_approval:
  - "rm *"
  - "Remove-Item *"
  - "git push*"
  - "curl * | bash"
  - "irm * | iex"

auto_snapshot: true
```

---

## 🗺️ Roadmap

- [x] CLI wrapper & `.env` redaction
- [x] Windows `.msi` installer & `.ps1` auto-setup
- [x] Interactive terminal approval prompt
- [ ] Web dashboard for audit logs
- [ ] Docker & MCP (Model Context Protocol) native plugin

---

## 🤝 Contributing

Contributions are welcome! Check out [CONTRIBUTING.md](CONTRIBUTING.md) to get started.  
If this project saved your codebase, give it a ⭐️!
