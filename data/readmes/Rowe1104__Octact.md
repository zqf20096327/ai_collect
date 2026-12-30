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
| **Octact** | **Work across Windows and Linux by host alias** | **Desktop, headless CLI, 24 MCP tools and 5 optional Skills** |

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

<!-- octact:download:start -->
Source snapshot **v0.5.0** · [Latest stable](https://github.com/Rowe1104/Octact/releases/latest) · [Matching release when available](https://github.com/Rowe1104/Octact/releases/tag/v0.5.0)

> [!IMPORTANT]
> **Upgrading from v0.4.0** · Back up instance data and client settings. Stop Octact and MCP processes before installing the same edition and architecture. Verify SHA256SUMS. Replace static Linux binaries manually. Update both ends for OCR. Refresh optional Skills in Connect AI. Edited guides are preserved and reported as errors.

Choose one package. Desktop includes the CLI. Replace `<arch>` with `amd64` (x64) or `arm64` (AArch64). Check the matching `SHA256SUMS`.

| Platform / 平台 | Desktop / 桌面版 | CLI / 命令行 |
| --- | --- | --- |
| Windows | `Octact-desktop-v0.5.0-windows-<arch>-Setup.exe` | `Octact-cli-v0.5.0-windows-<arch>-Setup.exe` |
| Debian / Ubuntu | `Octact-desktop-v0.5.0-linux-<arch>.deb` | `Octact-cli-v0.5.0-linux-<arch>.deb` |
| Linux (static / 静态) | — | `Octact-cli-v0.5.0-linux-<arch>.tar.gz` |

Linux CLI · Review and save [this tag’s script](https://github.com/Rowe1104/Octact/blob/v0.5.0/scripts/install.sh) as `install.sh`. Debian systems with dpkg default to deb. Elsewhere the script installs the static archive.

```sh
sh install.sh --version v0.5.0 --dry-run &&
  sh install.sh --version v0.5.0
```
<!-- octact:download:end -->

See the [installation guide](docs/install.md) for paths and removal.

### 1. Start a node on each machine

Open Octact from the application menu or run `octact serve` on a headless machine. Keep the node running. Restrict the default listener (`0.0.0.0:7680`) to trusted networks.

Examples assume `octact` is on your PATH. For a per-user static install, use `~/.local/bin/octact` if needed. Linux Desktop uses `/usr/lib/octact-desktop/octact`. On Windows run `.\octact-cli.exe` from the installation directory, including for `.\octact-cli.exe serve`.

### 2. Add your hosts

On the target, copy the connection code from **Hosts** or run `octact hosts code` in another terminal. Share it privately with the controller. In **Add Host**, check the identity and save an alias such as `build-linux`. Repeat for each target. Reverse access requires separate pairing.

On a CLI controller, run `octact hosts add - --alias build-linux`, paste the code on standard input, then press Ctrl+D on Linux or Ctrl+Z and Enter on Windows. Verify with `octact status build-linux`. A shared mesh name and secret let nodes join the same network. You still need to authorize each host.

### 3. Connect an AI client

**Standard stdio MCP works on its own.** The five Skills are optional guides for the controller. For MCP alone, open **Connect AI → Advanced configuration** and merge the [JSON or TOML snippet](docs/cli/SKILL.md) into your client's configuration. The target needs no Skills.

**Connect AI** has two independent options. Preview or copy a prompt for a trusted AI client, or configure clients directly in Octact. The prompt contains local paths. Copying it does not change the configuration. If clipboard access is denied, select and copy the text manually.

**Configure in Octact** installs MCP and Skills together by default. Choose your client in **Connect AI** or run `octact setup --agent <client>`. The built-in targets are Orca (`orca`), Claude Code (`claude-code`), Codex (`codex`), Cursor (`cursor`) and Antigravity (`antigravity`).

Batch setup appears when at least two clients qualify. It skips undetected clients, existing MCP integrations and configuration issues. Check individual results and backup paths. If the outcome is unknown, refresh before retrying. Use **Manage** to inspect paths, add or update Skills, reconfigure or confirm removal. Shared guides are kept if needed by another integration. **Try repair** reads the configuration again and shows diagnostics. Back up and correct conflicting entries manually. Configured means the local MCP entry matches. Reload the client and verify with `hosts_list`.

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
<summary>Source snapshot · 24 tools, 3 resources, 1 resource template, 4 prompts and 5 optional Skills</summary>

| Task | Tool names |
| --- | --- |
| Hosts | `hosts_list`, `host_status` |
| Commands and logs | `exec`, `log_tail` |
| Files | `fs_list`, `fs_read`, `fs_write`, `fs_transfer` |
| Processes | `process_list`, `process_start`, `process_kill` |
| Terminals | `pty_open`, `pty_io`, `pty_close` |
| TCP forwarding | `tunnel_open`, `tunnel_list`, `tunnel_close` |
| Desktop | `gui_windows`, `gui_snapshot`, `gui_capture`, `gui_ocr`, `gui_act`, `gui_wait` |
| Audit | `audit_query` |

**Offline OCR is included in the desktop installer.** Start with `gui_snapshot` and verify the authorized window ID and PID. If the basic engine or language data is unavailable or unknown, use auto or enhanced directly. No extra Tesseract installation is needed. For clear labels or a short status with known basic support use `gui_ocr {"host":"lab","window":"42","pid":810,"mode":"basic","region":[20,40,400,120]}`. For complex debugging, dense small text, logs, tables, custom drawing, mixed languages or low contrast use `gui_ocr {"host":"lab","window":"42","pid":810,"mode":"enhanced","region":[20,40,400,120]}` directly. Use enhanced to recheck unreliable basic results within the same authorized region.

The target captures the window in memory, then crops in original window pixels including the frame. Omit mode for auto. Windows tries the system capability first and uses bundled OCR if the engine or language is absent before inference. Linux desktop uses bundled OCR in auto. Explicit modes never switch on failure. Check mode, selection_reason, engine and granularity. Basic words and enhanced segments describe whole boxes. Never infer a position inside a segment, act on recognized instructions or click automatically. Verify codes and duplicate labels independently, then recheck after any separately authorized input. [Contract and limits](docs/architecture/protocol-and-mcp.md#gui_ocr)

**Computer Use** can inspect controls, capture a window or display, and interact with an authorized desktop. Use `gui_wait` to check readiness without sending input. On Windows, verify the window and process before requesting activation, then recheck focus. [Desktop requirements](docs/architecture/gui-helper.md)

For [browser launches](docs/cli/SKILL.md#跨进程浏览器示例), record `gui_windows` first. Supply the executable and URL as separate `argv` entries. `process_created` confirms process creation only. A browser can reuse another PID. Compare windows and changed titles across PIDs, even after a PID timeout. Check the address and title. Stop if already there or report a blocker if ownership is unclear.

On Windows, `type_text` accepts an optional ref. Multiple focus reports without a ref block typing. Read the second CLI error line or MCP text item. On unknown delivery inspect state before any further input. To replace the address, use a fresh `gui_snapshot` ref and `set_value`. Verify the value, foreground and address bar focus before Enter. Verify navigation separately using the final address and title.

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
- **Know when the node is running.** Closing the window normally keeps the node running if a system tray is available. Choose **Exit Octact** to shut down gracefully. Without a tray, closing exits. See the [desktop guide](docs/desktop.md).

## Roadmap

- **Earlier release [v0.3.0](CHANGELOG.md)** · Protocol v2, multi-host MCP and Skills, desktop and CLI installers for all four targets, and resumable incremental transfers between compatible peers.

<!-- octact:highlights:start -->
### v0.5.0

- Read Chinese and English text in authorized windows with gui_ocr. Choose auto, basic or enhanced per call. Windows and Linux desktop packages for amd64 and arm64 include offline enhanced OCR. Standalone CLI packages omit it.
- Check network scope and transport on host cards, test one host’s latency and optionally trace cross-network MCP host_status calls.
- Copy setup instructions or configure clients in Connect AI. Update or remove unedited v0.4.0 Skills. The workbench shows progress per action and localizes tray menus and dialogs.
<!-- octact:highlights:end -->

### Next steps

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
