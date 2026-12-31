<p align="center"><img src=".github/brand/banner.svg" alt="Arcane MCP Server: the crate mark, a container cube split into three faces around one node, beside the tagline Every Arcane capability for your AI assistant, one action catalog, three MCP tool surfaces" width="100%"></p>

# Arcane MCP Server

<!-- The badges at the top answer what a reader checks first: the release,
     whether main builds, how much of it the tests reach, SonarCloud's quality
     gate and the OpenSSF Scorecard. The packages and the directory listings are
     under Packages and listings, near the end. A <div>, not a <p>: GitHub closes
     a <p> before the Markdown badges, which then are not centered. No comment
     goes between the badges: one that opens a line ends the paragraph, and the
     row would break in two. -->
<div align="center">

[![GitHub Release](https://img.shields.io/github/v/release/getarcaneapp/mcp?style=flat&logo=github&label=Release)](https://github.com/getarcaneapp/mcp/releases/latest)
[![CI](https://img.shields.io/github/actions/workflow/status/getarcaneapp/mcp/ci.yml?branch=main&style=flat&logo=githubactions&logoColor=white&label=CI)](https://github.com/getarcaneapp/mcp/actions/workflows/ci.yml)
[![Coverage](https://img.shields.io/sonar/coverage/jmrplens_arcane-mcp?server=https%3A%2F%2Fsonarcloud.io&style=flat&logo=sonarcloud&logoColor=white&label=coverage)](https://sonarcloud.io/component_measures?id=jmrplens_arcane-mcp&metric=coverage)
[![Quality Gate](https://sonarcloud.io/api/project_badges/measure?project=jmrplens_arcane-mcp&metric=alert_status)](https://sonarcloud.io/summary/overall?id=jmrplens_arcane-mcp)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/getarcaneapp/mcp/badge)](https://scorecard.dev/viewer/?uri=github.com/getarcaneapp/mcp)

</div>

**All of [Arcane](https://github.com/getarcaneapp/arcane) for your AI assistant.** Every capability of the Docker management platform's API, as 551 actions in 55 domains: containers, images, Compose projects, volumes, networks, Swarm, Podman pods and quadlets, environments and agents, registries, GitOps, templates, backups, vulnerability scanning, users, roles, settings and diagnostics. One self-contained binary that works with Claude, Cursor, VS Code, Codex and any other [MCP](https://modelcontextprotocol.io) client. You ask in plain language; it does the Arcane work.

The project is in the Arcane organization on GitHub. José M. Requena Plens maintains it, and it has its own releases, apart from Arcane's.

> "Which containers are unhealthy on my NAS environment?" · "Pull nginx:1.27 and redeploy the web project" · "Show the last 50 log lines of the database container"

**[Install it](#install)**, with one click in several clients, or [read the documentation](https://getarcaneapp.github.io/mcp/).

## Why this server

- **1:1 parity.** Every Arcane API operation (557 in Arcane v3.5.1) and every other route it serves maps to [one action](docs/capabilities.md) or is [left out with a reason](api/coverage-allowlist.yaml). CI enforces it.
- **Validated live.** The [latest recorded e2e run](https://getarcaneapp.github.io/mcp/testing/e2e-coverage/) covers all 551 actions against Arcane v3.5.1, on every tool surface, with a Swarm node and a Podman host among its machines.
- **Three tool surfaces.** `dynamic`, the default: 2 tools, ~900 tokens of context. `meta`: 55 tools, ~41 k tokens. `individual`: 551 tools, ~662 k tokens. [How to choose](https://getarcaneapp.github.io/mcp/tool-surfaces/).
- **Two transports.** Stdio for a desktop client, or HTTP for a shared server that keeps each user's key apart.
- **Guard rails.** Deletes, prunes, redeploys and other destructive actions need `confirm: true`. Without it the server asks you, if the client supports MCP elicitation, or refuses. With it the server does not ask: it relies on the model having asked you.
- **Limits you set.** Read-only mode, safe mode (previews, no changes) and [exclusions by name](https://getarcaneapp.github.io/mcp/safety/).
- **Private by design.** No telemetry and nothing stored: data goes only between your client, the server and your Arcane ([PRIVACY.md](PRIVACY.md)).
- **Releases you can verify.** Signed checksums, an SBOM per binary and build provenance ([how to check](https://getarcaneapp.github.io/mcp/operations/security/#verifying-a-release)).

## Install

In Arcane, create an API key (a personal one on your **Account** page, or a
scoped one under **System → API Keys**). The buttons register the container
image, so they need [Docker](https://www.docker.com/), and `ARCANE_URL` must be
reachable from inside the container (`localhost` there is the container
itself). Where the table says to edit both values, they are the example address
in `ARCANE_URL` and the placeholder `YOUR_ARCANE_API_KEY`. The Claude Desktop
row downloads a native extension instead.

<table>
  <tr>
    <th align="left">Client</th>
    <th align="left">One-click button</th>
    <th align="left">URL and key</th>
  </tr>
  <tr>
    <td><b>VS Code</b></td>
    <td><a href="https://insiders.vscode.dev/redirect/mcp/install?name=arcane&amp;inputs=%5B%7B%22id%22%3A%22arcane_url%22%2C%22type%22%3A%22promptString%22%2C%22description%22%3A%22Arcane%20server%20URL%2C%20reachable%20from%20inside%20the%20container%22%7D%2C%7B%22id%22%3A%22arcane_api_key%22%2C%22type%22%3A%22promptString%22%2C%22description%22%3A%22Arcane%20API%20key%20%28Arcane%3A%20Account%2C%20or%20System%20%3E%20API%20Keys%29%22%2C%22password%22%3Atrue%7D%5D&amp;config=%7B%22command%22%3A%22docker%22%2C%22args%22%3A%5B%22run%22%2C%22-i%22%2C%22--rm%22%2C%22-e%22%2C%22ARCANE_URL%22%2C%22-e%22%2C%22ARCANE_API_KEY%22%2C%22ghcr.io%2Fjmrplens%2Farcane-mcp%3Alatest%22%5D%2C%22env%22%3A%7B%22ARCANE_URL%22%3A%22%24%7Binput%3Aarcane_url%7D%22%2C%22ARCANE_API_KEY%22%3A%22%24%7Binput%3Aarcane_api_key%7D%22%7D%7D"><img alt="Install in VS Code" src="https://img.shields.io/badge/Install_in-VS_Code-0098FF?style=flat-square&amp;logo=visualstudiocode&amp;logoColor=white" /></a> <a href="https://insiders.vscode.dev/redirect/mcp/install?name=arcane&amp;inputs=%5B%7B%22id%22%3A%22arcane_url%22%2C%22type%22%3A%22promptString%22%2C%22description%22%3A%22Arcane%20server%20URL%2C%20reachable%20from%20inside%20the%20container%22%7D%2C%7B%22id%22%3A%22arcane_api_key%22%2C%22type%22%3A%22promptString%22%2C%22description%22%3A%22Arcane%20API%20key%20%28Arcane%3A%20Account%2C%20or%20System%20%3E%20API%20Keys%29%22%2C%22password%22%3Atrue%7D%5D&amp;config=%7B%22command%22%3A%22docker%22%2C%22args%22%3A%5B%22run%22%2C%22-i%22%2C%22--rm%22%2C%22-e%22%2C%22ARCANE_URL%22%2C%22-e%22%2C%22ARCANE_API_KEY%22%2C%22ghcr.io%2Fjmrplens%2Farcane-mcp%3Alatest%22%5D%2C%22env%22%3A%7B%22ARCANE_URL%22%3A%22%24%7Binput%3Aarcane_url%7D%22%2C%22ARCANE_API_KEY%22%3A%22%24%7Binput%3Aarcane_api_key%7D%22%7D%7D&amp;quality=insiders"><img alt="Install in VS Code Insiders" src="https://img.shields.io/badge/Install_in-VS_Code_Insiders-24bfa5?style=flat-square&amp;logo=visualstudiocode&amp;logoColor=white" /></a></td>
    <td>prompts you</td>
  </tr>
  <tr>
    <td><b>Cursor</b></td>
    <td><a href="https://cursor.com/install-mcp?name=arcane&amp;config=eyJjb21tYW5kIjoiZG9ja2VyIiwiYXJncyI6WyJydW4iLCItaSIsIi0tcm0iLCItZSIsIkFSQ0FORV9VUkwiLCItZSIsIkFSQ0FORV9BUElfS0VZIiwiZ2hjci5pby9qbXJwbGVucy9hcmNhbmUtbWNwOmxhdGVzdCJdLCJlbnYiOnsiQVJDQU5FX1VSTCI6Imh0dHBzOi8vYXJjYW5lLmV4YW1wbGUuY29tIiwiQVJDQU5FX0FQSV9LRVkiOiJZT1VSX0FSQ0FORV9BUElfS0VZIn19"><img alt="Install in Cursor" src="https://cursor.com/deeplink/mcp-install-dark.svg" height="28" /></a></td>
    <td>edit both values</td>
  </tr>
  <tr>
    <td><b>LM Studio</b></td>
    <td><a href="https://lmstudio.ai/install-mcp?name=arcane&amp;config=eyJjb21tYW5kIjoiZG9ja2VyIiwiYXJncyI6WyJydW4iLCItaSIsIi0tcm0iLCItZSIsIkFSQ0FORV9VUkwiLCItZSIsIkFSQ0FORV9BUElfS0VZIiwiZ2hjci5pby9qbXJwbGVucy9hcmNhbmUtbWNwOmxhdGVzdCJdLCJlbnYiOnsiQVJDQU5FX1VSTCI6Imh0dHBzOi8vYXJjYW5lLmV4YW1wbGUuY29tIiwiQVJDQU5FX0FQSV9LRVkiOiJZT1VSX0FSQ0FORV9BUElfS0VZIn19"><img alt="Add to LM Studio" src="https://files.lmstudio.ai/deeplink/mcp-install-dark.svg" height="28" /></a></td>
    <td>edit both values</td>
  </tr>
  <tr>
    <td><b>Kiro</b></td>
    <td><a href="https://kiro.dev/launch/mcp/add?name=arcane&amp;config=%7B%22command%22%3A%22docker%22%2C%22args%22%3A%5B%22run%22%2C%22-i%22%2C%22--rm%22%2C%22-e%22%2C%22ARCANE_URL%22%2C%22-e%22%2C%22ARCANE_API_KEY%22%2C%22ghcr.io%2Fjmrplens%2Farcane-mcp%3Alatest%22%5D%2C%22env%22%3A%7B%22ARCANE_URL%22%3A%22https%3A%2F%2Farcane.example.com%22%2C%22ARCANE_API_KEY%22%3A%22YOUR_ARCANE_API_KEY%22%7D%7D"><img alt="Add to Kiro" src="https://kiro.dev/images/add-to-kiro.svg" height="28" /></a></td>
    <td>edit both values</td>
  </tr>
  <tr>
    <td><b>Claude Desktop</b></td>
    <td><a href="https://github.com/getarcaneapp/mcp/releases/latest/download/arcane-mcp-darwin.mcpb"><img alt="Download the .mcpb extension for macOS" src="https://img.shields.io/badge/.mcpb-macOS-d97757?style=flat-square&amp;logo=claude&amp;logoColor=white" /></a> <a href="https://github.com/getarcaneapp/mcp/releases/latest/download/arcane-mcp-windows.mcpb"><img alt="Download the .mcpb extension for Windows" src="https://img.shields.io/badge/.mcpb-Windows-d97757?style=flat-square&amp;logo=claude&amp;logoColor=white" /></a> <a href="https://github.com/getarcaneapp/mcp/releases/latest/download/arcane-mcp-linux.mcpb"><img alt="Download the .mcpb extension for Linux" src="https://img.shields.io/badge/.mcpb-Linux-d97757?style=flat-square&amp;logo=claude&amp;logoColor=white" /></a></td>
    <td>settings UI</td>
  </tr>
</table>

**Claude Code.** The command carries neither value: `-e` forwards both from
the environment Claude Code hands `docker`.

```bash
export ARCANE_URL=https://arcane.example.com ARCANE_API_KEY=arc_...
claude mcp add arcane --transport stdio \
  -- docker run -i --rm -e ARCANE_URL -e ARCANE_API_KEY ghcr.io/jmrplens/arcane-mcp:latest
```

**Any other client** runs one of these as the server's command, with
`ARCANE_URL` and `ARCANE_API_KEY` in the environment it passes. Each fetches
the server itself:

```bash
docker run -i --rm -e ARCANE_URL -e ARCANE_API_KEY ghcr.io/jmrplens/arcane-mcp:latest
npx -y @jmrp.io/arcane-mcp                   # npm
uvx --from jmrplens-arcane-mcp arcane-mcp    # PyPI
dnx jmrplens-arcane-mcp --yes                # NuGet (.NET 10+ SDK)
```

On macOS and Linux, Homebrew installs it, and the server's command is then
`arcane-mcp`:

```bash
brew install jmrplens/tap/arcane-mcp
```

**winget is not available yet:** `winget install --id jmrplens.arcane-mcp -e`
finds the package only once Microsoft's reviewers have merged its first
version. Until then, use another channel on Windows.

On PyPI and NuGet the package is `jmrplens-arcane-mcp`: the PyPI project
named `arcane-mcp` belongs to an unrelated project, so never install that
one. The command every channel installs is `arcane-mcp`.

Every release also ships the raw binaries for Linux, macOS and Windows on
amd64 and arm64, and the newest one is listed in the
[MCP Registry](https://registry.modelcontextprotocol.io/) as
`io.github.jmrplens/arcane-mcp`. Every channel is in the
[installation guide](https://getarcaneapp.github.io/mcp/install/overview/), every
client's configuration in
[Client setup](https://getarcaneapp.github.io/mcp/install/clients/), and building
from source, which needs Go 1.27.5, in
[Getting started](https://getarcaneapp.github.io/mcp/getting-started/#build-from-source).
An assistant installing it for you will find the steps in
[`llms-install.md`](llms-install.md) and an index in [`llms.txt`](llms.txt).

**To serve it over HTTP**, `arcane-mcp --http :8080` answers at `/mcp`. Read
[HTTP deployment](https://getarcaneapp.github.io/mcp/operations/http-deployment/)
first.

> **By default HTTP is for trusted networks only:** without
> `ARCANE_MCP_HTTP_TOKEN`, anyone who reaches the address can use the server,
> with its own Arcane credential if it has one. Bind to `127.0.0.1` or a private
> network, set a token (behind TLS), or use `--http-auth apikey`, where every
> request needs a key Arcane accepts. A server started without `ARCANE_URL` is
> an open endpoint to which each client names its own Arcane: see
> [its risks and controls](https://getarcaneapp.github.io/mcp/operations/security/#endpoint-mode).

## Documentation

Everything else is at **[getarcaneapp.github.io/mcp](https://getarcaneapp.github.io/mcp/)**, in English and Spanish: [getting started](https://getarcaneapp.github.io/mcp/getting-started/), [every variable and flag](https://getarcaneapp.github.io/mcp/configuration/), [tool surfaces](https://getarcaneapp.github.io/mcp/tool-surfaces/), [tool reference](https://getarcaneapp.github.io/mcp/reference/tools/), [HTTP deployment](https://getarcaneapp.github.io/mcp/operations/http-deployment/), [security](https://getarcaneapp.github.io/mcp/operations/security/), [privacy](https://getarcaneapp.github.io/mcp/privacy/), [troubleshooting](https://getarcaneapp.github.io/mcp/operations/troubleshooting/) and [how it works](https://getarcaneapp.github.io/mcp/architecture/).

## Packages and listings

<!-- One paragraph per group, inside a div as at the top. Each group's title
     ends in a <br>: without it the title is the first word of its paragraph,
     and on a narrow screen it wraps in among the badges instead of standing
     above them. -->
<div align="center">

**Packages**<br>
[![npm](https://img.shields.io/npm/v/@jmrp.io/arcane-mcp?style=flat&logo=npm&label=npm)](https://www.npmjs.com/package/@jmrp.io/arcane-mcp)
[![npm downloads](https://img.shields.io/npm/dm/@jmrp.io/arcane-mcp?style=flat&logo=npm&label=npm%20downloads)](https://www.npmjs.com/package/@jmrp.io/arcane-mcp)
[![PyPI](https://img.shields.io/pypi/v/jmrplens-arcane-mcp?style=flat&logo=pypi&label=PyPI)](https://pypi.org/project/jmrplens-arcane-mcp/)
[![PyPI downloads](https://img.shields.io/pypi/dm/jmrplens-arcane-mcp?style=flat&logo=pypi&label=PyPI%20downloads)](https://pypistats.org/packages/jmrplens-arcane-mcp)
[![NuGet](https://img.shields.io/nuget/v/jmrplens-arcane-mcp?style=flat&logo=nuget&label=NuGet)](https://www.nuget.org/packages/jmrplens-arcane-mcp)
[![GitHub Container Registry](https://img.shields.io/badge/ghcr.io-jmrplens%2Farcane--mcp-2496ED?style=flat&logo=github&logoColor=white)](https://github.com/users/jmrplens/packages/container/package/arcane-mcp)
[![Docker Hub](https://img.shields.io/docker/v/jmrplens/arcane-mcp?sort=semver&style=flat&logo=docker&logoColor=white&label=Docker%20Hub)](https://hub.docker.com/r/jmrplens/arcane-mcp)
[![Docker pulls](https://img.shields.io/docker/pulls/jmrplens/arcane-mcp?style=flat&logo=docker&logoColor=white&label=Docker%20pulls)](https://hub.docker.com/r/jmrplens/arcane-mcp)
[![Go Reference](https://pkg.go.dev/badge/github.com/jmrplens/arcane-mcp/v3.svg)](https://pkg.go.dev/github.com/jmrplens/arcane-mcp/v3)
[![License: BSD-3-Clause](https://img.shields.io/badge/License-BSD--3--Clause-blue.svg)](LICENSE)

**Directories**<br>
[![Glama MCP Score](https://glama.ai/mcp/servers/getarcaneapp/mcp/badges/score.svg)](https://glama.ai/mcp/servers/getarcaneapp/mcp)
[![LobeHub](https://lobehub.com/badge/mcp/jmrplens-arcane-mcp)](https://lobehub.com/mcp/jmrplens-arcane-mcp)
[![Grok Build Directory](https://img.shields.io/badge/Grok_Build-Directory-000000?style=flat)](https://grok-build.directory/plugins/arcane-mcp)
[![MCP Toplist](https://mcptoplist.com/badge/io.github.jmrplens%2Farcane-mcp.svg)](https://mcptoplist.com/server/io.github.jmrplens%2Farcane-mcp)

</div>

## Contributing, security and licence

Contributions are welcome; [CONTRIBUTING.md](CONTRIBUTING.md) describes the
workflow and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) applies;
[docs/architecture.md](docs/architecture.md) explains the design. Report a
vulnerability privately, as [SECURITY.md](SECURITY.md) describes.
[GOVERNANCE.md](GOVERNANCE.md) says who decides and how the project is run. The
server is BSD-3-Clause licensed ([LICENSE](LICENSE)); the licences of the
modules it links are in [THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES). The OpenAPI
document in `api/arcane.openapi.json` is Arcane's, under Arcane's own
BSD-3-Clause licence ([api/LICENSE.arcane](api/LICENSE.arcane)), not this
repository's. The binaries embed it, so `THIRD_PARTY_NOTICES` carries its
licence too.

---

Maintained by [José M. Requena Plens](https://jmrp.io/), also the author of [gitlab-mcp-server](https://github.com/jmrplens/gitlab-mcp-server), whose design this server follows.
