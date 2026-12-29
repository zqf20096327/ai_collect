<div align="center">

  <img
    src="docs/assets/brand/kiosy-ai-network.svg"
    alt="Kiosy AI Network"
    width="100%"
  />

  <br>

  <h1>Kiosy</h1>

  <h3>Your AI Team. One Workspace. Infinite Possibilities.</h3>

  <p>
    <strong>Asisten AI untuk Semua.</strong>
  </p>

  <p>
    Bring your AI assistants together, build your own team of specialist agents,
    and coordinate everything from one powerful desktop workspace.
  </p>

  <br>

  <p>
    <a href="https://github.com/lutfipelangi/kiosy-releases/releases/latest">
      <img src="https://img.shields.io/github/v/release/lutfipelangi/kiosy-releases?style=for-the-badge&label=LATEST%20RELEASE&color=0EA5E9" alt="Latest Release">
    </a>
    <a href="https://github.com/lutfipelangi/kiosy-releases/releases">
      <img src="https://img.shields.io/github/downloads/lutfipelangi/kiosy-releases/total?style=for-the-badge&label=DOWNLOADS&color=F59E0B" alt="Downloads">
    </a>
    <a href="https://github.com/lutfipelangi/kiosy-releases/stargazers">
      <img src="https://img.shields.io/github/stars/lutfipelangi/kiosy-releases?style=for-the-badge&label=STARS&color=8B5CF6" alt="Stars">
    </a>
    <a href="https://github.com/lutfipelangi/kiosy-releases/issues">
      <img src="https://img.shields.io/github/issues/lutfipelangi/kiosy-releases?style=for-the-badge&label=ISSUES&color=06B6D4" alt="Issues">
    </a>
  </p>

  <br>

  <p>
    <a href="https://github.com/lutfipelangi/kiosy-releases/releases/latest"><strong>DOWNLOAD KIOSY</strong></a>
    &nbsp; · &nbsp;
    <a href="https://kiosy.my.id"><strong>WEBSITE</strong></a>
    &nbsp; · &nbsp;
    <a href="https://github.com/lutfipelangi/kiosy-releases/releases"><strong>RELEASE NOTES</strong></a>
    &nbsp; · &nbsp;
    <a href="https://github.com/lutfipelangi/kiosy-releases/issues"><strong>GET SUPPORT</strong></a>
  </p>

  <br>

  <sub>Built for creators, developers, and people who want more from AI.</sub>

</div>

---

## Overview

Kiosy is a multi-agent AI desktop application designed to bring multiple AI assistants and specialist agents into one coordinated workspace.

Instead of switching between different AI applications, Kiosy lets you organize your assistants, assign responsibilities, coordinate tasks, and monitor their work from one interface.

**One workspace. Multiple agents. You stay in control.**

## Why Kiosy?

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>01 · Your Own AI Agents</h3>
      Connect the AI assistants and coding agents you already use, including Claude Code, Codex, Gemini, Cursor, GitHub Copilot, OpenCode, and others.
    </td>
    <td width="50%" valign="top">
      <h3>02 · A Team, Not Just a Chat</h3>
      Give each agent its own identity, instructions, model, and working directory. Organize multiple agents in one workspace.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>03 · Agents That Get Things Done</h3>
      Work with local files, terminal commands, browser tools, and supported productivity integrations with your permission.
    </td>
    <td width="50%" valign="top">
      <h3>04 · Human Control</h3>
      Review important actions through approval cards. Decide which operations an agent can execute.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>05 · Local First</h3>
      The local server harness runs on your computer. Your chat history and API credentials are stored locally.
    </td>
    <td width="50%" valign="top">
      <h3>06 · Connected Workflow</h3>
      Coordinate agents, share context, hand off tasks, and monitor progress without losing the bigger picture.
    </td>
  </tr>
</table>

## Features

| Feature | Description |
|---|---|
| Multi-Agent Workspace | Organize multiple AI agents in one application. |
| Bring Your Own AI | Connect supported AI engines and coding agents. |
| Individual Agent Identity | Configure names, instructions, models, and working directories. |
| Group Chats | Bring multiple agents into shared conversations. |
| Task Handoffs | Transfer work and context between agents. |
| Approval Cards | Review important actions before execution. |
| Board & Inbox | Monitor tasks across To do, Working, Needs you, and Done. |
| Memory & Skills | Support persistent context and custom `SKILL.md` instructions. |
| Browser & Terminal | Allow agents to interact with supported tools and local resources. |
| Backup & Restore | Export and import supported application data. |

## Quick Start

1. **Download Kiosy**  
   Choose the installer for your operating system from the Releases page.

2. **Install and launch**  
   Follow the installation instructions for your platform.

3. **Connect your AI agents**  
   Configure the AI assistants, accounts, or API credentials you want to use.

4. **Create your team**  
   Give each agent a role, identity, and set of instructions.

5. **Assign tasks**  
   Send work to individual agents or coordinate them through group conversations.

6. **Monitor and approve**  
   Follow progress and review actions that require your confirmation.

## Installation

Get the latest version from:

**[GitHub Releases](https://github.com/lutfipelangi/kiosy-releases/releases/latest)**

| Platform | Architecture | Package | Availability |
|---|---|---|---|
| Ubuntu / Debian / Linux Mint | x64 | `.deb` | Available |
| Other Linux distributions | x64 | `.AppImage` | Available |
| Windows 10 / 11 | x64 | `.exe` | Planned |

### Ubuntu / Debian / Linux Mint

Download the latest `.deb` package from the Releases page.

Install:

```bash
sudo apt install ./Kiosy-0.1.243-amd64.deb
```

### Other Linux distributions

Download the AppImage package.

Make it executable:

```bash
chmod +x Kiosy-0.1.243-x86_64.AppImage
```

Run:

```bash
./Kiosy-0.1.243-x86_64.AppImage
```

### Linux installation notes

- On Ubuntu 24.04, the `.deb` package is recommended.
- If AppImage reports `No suitable fusermount binary found`, install `fuse3`.
- Kiosy supports automatic update checks using release metadata such as `latest-linux.yml`.

> **Note:** The version numbers shown in the installation commands are examples for release v0.1.243. Check the Releases page for the latest package filenames.

## Privacy & Security

Kiosy is designed with local-first principles and user-controlled execution.

- **Local storage:** Chat history, working files, and API credentials are stored locally.
- **Your chosen AI providers:** Requests are sent to the AI services you configure.
- **Human approval:** Important system operations can require your confirmation.
- **User control:** You decide which agents, tools, and integrations to enable.

Always review permissions and connected services before allowing agents to perform sensitive operations.

## Roadmap

Kiosy is actively evolving.

Our development direction includes:

- Improving multi-agent coordination.
- Expanding supported AI providers and integrations.
- Improving desktop stability and performance.
- Expanding platform support.
- Enhancing the user experience and accessibility.
- Improving agent memory and workflow management.

Follow the [Releases](https://github.com/lutfipelangi/kiosy-releases/releases) page for updates.

## FAQ

<details>
<summary><strong>Is Kiosy free?</strong></summary>

Kiosy can be downloaded and used for free. AI provider costs depend on the accounts, subscriptions, or API keys you connect.

</details>

<details>
<summary><strong>Which AI agents can I use?</strong></summary>

Kiosy supports compatible AI assistants and coding agents such as Claude Code, Codex, Gemini, Cursor, GitHub Copilot, OpenCode, and other supported engines.

</details>

<details>
<summary><strong>Does Kiosy require an API key?</strong></summary>

Authentication depends on the AI provider and integration you choose. Some integrations may use an existing account or local authentication.

</details>

<details>
<summary><strong>Is Kiosy available on Windows?</strong></summary>

Windows support is planned. Follow the Releases page for availability announcements.

</details>

<details>
<summary><strong>Where can I report bugs or request features?</strong></summary>

Visit the [GitHub Issues](https://github.com/lutfipelangi/kiosy-releases/issues) page.

Never include passwords, private tokens, or API keys in public issue reports.

</details>

## Feedback & Community

We welcome feedback, bug reports, feature requests, and contributions.

- **Website:** https://kiosy.my.id
- **Downloads:** https://github.com/lutfipelangi/kiosy-releases/releases
- **Issues:** https://github.com/lutfipelangi/kiosy-releases/issues
- **Repository:** https://github.com/lutfipelangi/kiosy-releases

If Kiosy is useful to you, consider giving the repository a ⭐ Star. It helps more people discover the project.

---

<div align="center">

  <img src="docs/assets/brand/kiosy-mascot-float.svg" alt="Kiosy Mascot" width="150" />

  <h3>Kiosy</h3>

  <strong>Your AI Team. One Workspace.</strong>

  <br><br>

  <sub>Designed to make AI collaboration simpler, smarter, and more accessible.</sub>

  <br><br>

  <a href="https://kiosy.my.id">kiosy.my.id</a>

</div>
