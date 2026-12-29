<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/octact-wordmark-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/brand/octact-wordmark-light.svg">
    <img src="assets/brand/octact-wordmark-light.svg" width="324" alt="Octact">
  </picture>
</h1>

<p align="center"><strong>Every machine, within your AI agent's reach.</strong></p>

<p align="center">
  English · <a href="README.zh-CN.md">简体中文</a> &nbsp;|&nbsp;
  <a href="https://github.com/Rowe1104/Octact/releases/latest">Downloads</a> · <a href="docs/README.md">Docs</a> · <a href="#mcp-tools">MCP Tools</a> · <a href="#roadmap">Roadmap</a> · <a href="https://github.com/Rowe1104/Octact/discussions">Discussions</a>
</p>

<p align="center">
  <a href="https://github.com/Rowe1104/Octact/releases/latest"><img src="https://img.shields.io/github/v/release/Rowe1104/Octact?label=release" alt="Latest release"></a>
  <a href="https://github.com/Rowe1104/Octact/releases"><img src="https://img.shields.io/github/downloads/Rowe1104/Octact/total" alt="Downloads"></a>
  <a href="https://github.com/Rowe1104/Octact/actions/workflows/ci.yml"><img src="https://github.com/Rowe1104/Octact/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-blue" alt="License Apache-2.0"></a>
  <br>
  <a href="docs/install.md"><img src="https://img.shields.io/badge/platforms-Windows%20%7C%20Linux-4263eb" alt="Platforms Windows | Linux"></a>
  <a href="go.mod"><img src="https://img.shields.io/github/go-mod/go-version/Rowe1104/Octact" alt="Go version"></a>
  <a href="docs/architecture/protocol-and-mcp.md"><img src="https://img.shields.io/badge/MCP-compatible-087f5b" alt="MCP Compatible"></a>
  <a href="https://deepwiki.com/Rowe1104/Octact"><img src="https://deepwiki.com/badge.svg" alt="Ask DeepWiki"></a>
</p>

Ask your agent to run a build on Linux, check the logs and inspect the result in a Windows app. **Octact** gives your agent, desktop and terminal the same list of trusted machines. Each node can connect in either direction, with no Octact cloud account.

## Desktop preview

| Dark | Light |
| :---: | :---: |
| ![Octact desktop in dark mode](assets/screenshots/desktop-dark.png) | ![Octact desktop in light mode](assets/screenshots/desktop-light.png) |

## Why Octact?

| Approach | Typical workflow | How you interact |
| --- | --- | --- |
| SSH / SFTP | Run a command or copy a file | Shell and file clients |
| RustDesk / ToDesk | Help someone at a remote desktop | Interactive screen, keyboard and mouse |
| Tailscale + SSH | Reach a shell across networks | Mesh network and SSH client |
| Local-only MCP | Give an assistant tools on one machine | Local tool calls |
| **Octact** | **Work across Windows and Linux by host alias** | **Desktop, headless CLI, 23 MCP tools and 5 optional Skills** |

**MCP** lets an assistant query hosts, transfer files and operate available windows. The **CLI** lets you check the same machines yourself or script repeatable tasks. **Skills** guide the assistant through workflows such as checking a destination before a transfer and verifying it afterwards.

```mermaid
flowchart LR
  A["AI clients"] <--> B["Local Octact<br/>MCP · CLI"]
  B <--> C["TLS 1.3<br/>LAN · EasyTier mesh"]
  C <--> D["Windows peers"]
  C <--> E["Linux peers"]
```

Octact tries the LAN first and adapts to measured performance over the available paths, including [embedded EasyTier](docs/easytier.md). The static Linux CLI runs without graphical libraries. Window control requires an interactive session and sufficient permissions. On Linux, run the desktop edition on the target in an unlocked session. It includes the [Computer Use helper](docs/architecture/gui-helper.md). The standalone Linux CLI cannot launch it.

## Quick start in three minutes

### Choose a package

Choose **one** package per machine from [Releases](https://github.com/Rowe1104/Octact/releases/latest). Desktop includes the CLI. Keep the `v` in `<tag>` and use `amd64` (x64) or `arm64` for `<arch>`. Check the file against the same release's `SHA256SUMS`.

| Edition | Windows | Linux |
| --- | --- | --- |
| Desktop | `Octact-desktop-<tag>-windows-<arch>-Setup.exe` | `Octact-desktop-<tag>-linux-<arch>.deb` |
| CLI / Server | `Octact-cli-<tag>-windows-<arch>-Setup.exe` | `Octact-cli-<tag>-linux-<arch>.deb`<br>`Octact-cli-<tag>-linux-<arch>.tar.gz` (static) |

**v0.3.0 predates the static archive.** Use its [installers](docs/install.md) or choose a later release that lists the `.tar.gz` for your architecture. Review the [Linux CLI script](scripts/install.sh) first. It selects the latest stable release and uses a `.deb` on Debian-based systems with dpkg, or the static archive elsewhere.

```sh
curl -fsSL https://raw.githubusercontent.com/Rowe1104/Octact/main/scripts/install.sh | sh
```

### 1. Start a node on each machine

Open Octact from the application menu or run `octact serve` on a headless machine. Keep the node running. Restrict the default listener (`0.0.0.0:7680`) to trusted networks.

Examples assume `octact` is on your PATH. For a per-user static install, use `~/.local/bin/octact` if needed. Linux Desktop uses `/usr/lib/octact-desktop/octact`. On Windows run `.\octact-cli.exe` from the installation directory, including for `.\octact-cli.exe serve`.

### 2. Add your hosts

On the target, copy the connection code from **Hosts** or run `octact hosts code` in another terminal. Share it privately with the controller. In **Add Host**, check the identity and save an alias such as `build-linux`. Repeat for each target. Reverse access requires separate pairing.

On a CLI controller, run `octact hosts add - --alias build-linux`, paste the code on standard input, then press Ctrl+D on Linux or Ctrl+Z and Enter on Windows. Verify with `octact status build-linux`. A shared mesh name and secret let nodes join the same network. You still need to authorize each host.

### 3. Connect an AI client

**Standard stdio MCP works on its own.** The five Skills are optional guides for the controller. For MCP alone, open **MCP & Skills → Quick Setup** and merge the [JSON or TOML snippet](docs/cli/SKILL.md) into your client's configuration. The target needs no Skills.

**Guided setup** installs MCP and Skills together by default. Choose your client in **MCP & Skills** or run `octact setup --agent <client>`. The built-in targets are Orca (`orca`), Claude Code (`claude-code`), Codex (`codex`), Cursor (`cursor`) and Antigravity (`antigravity`).

```sh
octact setup --list
octact setup --agent codex
```

**Manual stdio.** For [Claude Desktop](https://modelcontextprotocol.io/docs/develop/connect-local-servers), Windsurf or [Cline](https://docs.cline.bot/mcp/mcp-overview) versions that use `mcpServers`, merge this entry with your existing servers. Replace `command` with the absolute CLI path. On Windows use a JSON path such as `"D:\\Apps\\Octact\\octact-cli.exe"`.

```json
{
  "mcpServers": {
    "octact": {
      "command": "/usr/bin/octact",
      "args": ["mcp"]
    }
  }
}
```

In [VS Code's editor-managed `mcp.json`](https://code.visualstudio.com/docs/agents/reference/mcp-configuration), use `servers` in place of `mcpServers` and add `"type": "stdio"` inside `octact`. For authenticated loopback HTTP, see [POST /v2/mcp](docs/architecture/protocol-and-mcp.md). Keep runtime tokens out of shared configuration.

Reload the client and try this read-only request with your own alias.

> List the online hosts. Check the OS and free disk space on build-linux without changing anything.

## MCP Tools

<details>
<summary>Current main branch · 23 tools, 3 resources, 1 resource template, 4 prompts and 5 optional Skills</summary>

| Task | Tool names |
| --- | --- |
| Hosts | `hosts_list`, `host_status` |
| Commands and logs | `exec`, `log_tail` |
| Files | `fs_list`, `fs_read`, `fs_write`, `fs_transfer` |
| Processes | `process_list`, `process_start`, `process_kill` |
| Terminals | `pty_open`, `pty_io`, `pty_close` |
| TCP forwarding | `tunnel_open`, `tunnel_list`, `tunnel_close` |
| Desktop | `gui_windows`, `gui_snapshot`, `gui_capture`, `gui_act`, `gui_wait` |
| Audit | `audit_query` |

**Computer Use** can inspect controls, capture a window or display, and interact with an authorized desktop. Use `gui_wait` to check readiness without sending input. On Windows, verify the window and process before requesting activation, then recheck focus. [Desktop requirements](docs/architecture/gui-helper.md)

**Resources** include `octact://hosts`, `octact://audit/recent`, the read-only guide `octact://computer-use` and the template `octact://host/{alias}/info`.

**Prompts** return instructions for `multi_host_health_check`, `remote_debug_service`, `cross_host_deploy` and `computer_use`. Fetching a prompt does not run it.

| Built-in Skill | Use it to |
| --- | --- |
| [octact-setup](skills/octact-setup/SKILL.md) | Configure and verify a client |
| [octact-multi-host-dev](skills/octact-multi-host-dev/SKILL.md) | Distribute builds and tests |
| [octact-remote-ops](skills/octact-remote-ops/SKILL.md) | Diagnose services and inspect logs |
| [octact-file-transfer](skills/octact-file-transfer/SKILL.md) | Check paths and verify transfers |
| [octact-computer-use](skills/octact-computer-use/SKILL.md) | Locate windows, operate controls and verify results |

[Protocol and parameters](docs/architecture/protocol-and-mcp.md) · [CLI examples and removal](docs/cli/SKILL.md)

</details>

## Trust and access

> [!CAUTION]
> Use Octact only on devices you own or have explicit permission to operate. Unauthorized access or control is prohibited.

- **Treat the connection code like a password.** Peers use TLS 1.3, pin the certificate's SHA-256 fingerprint and authenticate with a random 256-bit access key. Never paste the code into an AI chat or issue. Deleting a host only removes the local record. To revoke a code, run `octact reset-token` on the issuer, redistribute new codes privately and rotate any exposed mesh secret on all members.
- **Choose the node account carefully.** Its OS permissions apply to commands and files. Octact provides no per-action approval or directory restrictions. Human-readable audit entries record source, direction, target, operation, duration and result. Redact hostnames and paths before sharing.
- **Know when the node is running.** On current `main`, closing the window normally keeps the node running if a system tray is available. Choose **Exit Octact** to shut down gracefully. Without a tray, closing exits. See the [desktop guide](docs/desktop.md).

## Roadmap

- **Shipped in [v0.3.0](CHANGELOG.md)** · Protocol v2, multi-host MCP and Skills, desktop and CLI installers for all four targets, and resumable incremental transfers between compatible peers.
- **On `main` since v0.3.0** · Expanded Computer Use, optional controller Skills, English and Simplified Chinese desktop UI, and static Linux CLI packaging.
- **Planned** · Improve cross-network diagnostics and test connectivity and client configuration across more real environments. [Roadmap and acceptance criteria](docs/product/roadmap.md)

## Contributing

[Share a workflow](https://github.com/Rowe1104/Octact/discussions), [report a bug or request a feature](https://github.com/Rowe1104/Octact/issues/new/choose), or [contribute a translation, Skill example or fix](CONTRIBUTING.md). [Report security issues privately](SECURITY.md).

<details>
<summary>Star History</summary>

<a href="https://www.star-history.com/#Rowe1104/Octact&amp;Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rowe1104/Octact&amp;type=Date&amp;theme=dark">
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=Rowe1104/Octact&amp;type=Date">
    <img alt="Octact star history" src="https://api.star-history.com/svg?repos=Rowe1104/Octact&amp;type=Date">
  </picture>
</a>

</details>

## Acknowledgements

Thanks to [EasyTier](https://github.com/EasyTier/EasyTier) for embedded networking and [quic-go](https://github.com/quic-go/quic-go) for QUIC. Octact is licensed under [Apache-2.0](LICENSE). Third-party components retain their own [licenses and rebuild instructions](docs/easytier.md).
