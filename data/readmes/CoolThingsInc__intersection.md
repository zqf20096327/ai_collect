<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/cover-dark.webp">
    <img src=".github/cover.webp" alt="Intersection, a self-hosted LLM gateway: keys, limits, usage, SSO" width="838">
  </picture>
</h1>

<p align="center">
  <a href="https://coolthingsinc.github.io/intersection">Documentation</a> ·
  <a href="https://coolthingsinc.github.io/intersection/quick-start">Quick start</a> ·
  <a href="https://coolthingsinc.github.io/intersection/compare">Comparison with Bifrost, LiteLLM, and OpenRouter</a> ·
  <a href="https://coolthingsinc.github.io/intersection/ru">Русский</a>
</p>

<p align="center">
  <a href="https://github.com/CoolThingsInc/intersection/releases/latest"><img src="https://img.shields.io/github/v/release/CoolThingsInc/intersection?style=flat&labelColor=222222&color=0e6a80" alt="Latest release"></a>
  <a href="https://github.com/orgs/CoolThingsInc/packages/container/package/intersection"><img src="https://img.shields.io/badge/image-ghcr.io-0e6a80?style=flat&labelColor=222222" alt="Docker image"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/CoolThingsInc/intersection?style=flat&labelColor=222222&color=0e6a80" alt="License"></a>
</p>

Intersection is an HTTP gateway for LLM APIs. For each request, it checks the access key and the spending and token limits, forwards the request to a provider, and records token usage and cost. It is managed through a web console or an HTTP API. It runs on a single server and stores its data in SQLite.

> [!WARNING]
> - Intersection has not had an external security audit.
> - The server is written in [Blood](https://github.com/anomalyco/blood). Its authors describe the language as early pre-alpha and [advise against using its cryptography in production](https://github.com/anomalyco/blood#readme). The server uses it to hash passwords and to encrypt provider keys. Outbound TLS uses OpenSSL.
> - The gateway does not serve HTTPS. Before allowing remote access, configure a [reverse proxy with HTTPS](https://coolthingsinc.github.io/intersection/proxy).
>
> See [Security](docs/en/security.md).

## Install

Requirements: Docker on amd64 or arm64, and an API key from an LLM provider.

1. Start the container. The port is available only on the local computer.

```sh
docker run -d --name intersection -p 127.0.0.1:8080:8080 -v intersection:/data ghcr.io/coolthingsinc/intersection
```

2. Print the setup link. It creates the owner account, so do not share it.

```sh
docker logs intersection
```

3. Open the link, create the owner account, and add a provider.

For Docker Compose, Kubernetes, and Linux without Docker, see [Install](https://coolthingsinc.github.io/intersection/install).

## Usage

Create an access key in the console and replace `sk-ix-…` with it. The example requires a provider that serves `claude-haiku-5-5`. The provider charges for the request.

```sh
curl http://127.0.0.1:8080/v1/messages \
  -H "Authorization: Bearer sk-ix-…" \
  -H "Content-Type: application/json" \
  -H "anthropic-version: 2023-06-01" \
  -d '{"model": "claude-haiku-5-5", "max_tokens": 100, "messages": [{"role": "user", "content": "ping"}]}'
```

| SDK | Base URL |
|---|---|
| Anthropic, Google Gen AI | `http://127.0.0.1:8080` |
| OpenAI (Responses and Chat Completions) | `http://127.0.0.1:8080/v1` |

For other libraries, see [Connect a backend](https://coolthingsinc.github.io/intersection/backend). Claude Code, Codex, [omp](https://omp.sh), and OpenCode are configured by a script that [changes their settings](https://coolthingsinc.github.io/intersection/connect#changes) and can undo the changes.

## Features

| Feature | Description |
|---|---|
| Providers | Anthropic, OpenAI, Google Gemini, Azure OpenAI, Amazon Bedrock, Vertex AI, OpenRouter, Mistral, DeepSeek, xAI, Groq, Together, Fireworks, Cerebras, NVIDIA NIM, OpenCode Go, CLIProxyAPI, Ollama, vLLM, LM Studio, and servers with an [OpenAI, Anthropic, or Gemini compatible API](https://coolthingsinc.github.io/intersection/providers) |
| Limits | [Cost or tokens](https://coolthingsinc.github.io/intersection/limits) per hour, day, week, or month, for all or selected models. Tokens or requests per minute. Set on a key, a person, or a project. Requests in progress are completed and can exceed a limit |
| Usage | Tokens and calculated cost by person, project, key, and model |
| Data retention | [Request metadata](https://coolthingsinc.github.io/intersection/security#stored): 30 days by default. Request and response texts: not stored, except provider error messages and keys with recording enabled |
| Format translation | [Messages to Responses or Chat Completions; Responses to Messages or Chat Completions](https://coolthingsinc.github.io/intersection/providers#translation) |
| Failover | [Another account, provider, or model](https://coolthingsinc.github.io/intersection/recipes/accounts#move), if the provider cannot have started processing the request |
| Access control | [OpenID Connect](https://coolthingsinc.github.io/intersection/sso), SCIM, roles (owner, admin, member, viewer), audit log |
| Monitoring | [Slack and webhook alerts, Prometheus metrics, OpenTelemetry traces](https://coolthingsinc.github.io/intersection/telemetry) |
| Backup | [Hourly, to the same volume](https://coolthingsinc.github.io/intersection/upgrade#backup). The encryption key `/data/secret.key` is not included and must be copied separately |

Not supported: clustering, WebSocket, batch jobs, background requests, content filtering, response caching, MCP, SAML.

## Console

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/screens/overview-dark.webp"><img src="docs/screens/overview.webp" alt="Overview: alerts, cost by day and by model, requests in progress"></picture>

<table>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/screens/keys-dark.webp"><img src="docs/screens/keys.webp" alt="Keys: owner, cost this month, limit, and status"></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/screens/usage-dark.webp"><img src="docs/screens/usage.webp" alt="Usage: cost by day; cost, requests, and tokens by person"></picture></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/screens/refusal-dark.webp"><img src="docs/screens/refusal.webp" alt="Request details: an hourly token limit was reached and resets at 16:00"></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/screens/providers-dark.webp"><img src="docs/screens/providers.webp" alt="Providers: state, last 24 hours, and cost this month"></picture></td>
</tr>
</table>

## Benchmark

Measured by the Intersection project with a simulated provider on the same server: 4 CPU cores, 16 GB of memory. Each gateway had 20 keys with spending and token limits. LiteLLM memory includes PostgreSQL; its image size does not. Versions: Intersection 0.6.4, Bifrost 2.10.0, LiteLLM 1.116.0.

| | Intersection | Bifrost | LiteLLM |
|---|---:|---:|---:|
| Memory, idle | 60 MB | 487 MB | 4.7 GB |
| Peak memory, 1,000 concurrent responses | 96 MB | 1.9 GB | 7.4 GB |
| Short requests per second | 16,078 | 4,977 | 149 |
| Added delay before the first byte, 100 concurrent requests | 0.1 ms | 27 ms | 430 ms |
| First start | 0.2 s | 6.5 s | 30 s |
| Docker image, compressed | 14 MB | 130 MB | 534 MB |

[Method and full results](https://coolthingsinc.github.io/intersection/compare#measured) · [Benchmark program](bench)

## Build

Requirements: macOS 15 or later on Apple silicon, or Linux on arm64 or x86-64; [mise and system packages](CONTRIBUTING.md#set-up).

```sh
git clone https://github.com/CoolThingsInc/intersection && cd intersection
mise trust && mise run build
(cd console && mise x -- bun install && mise x -- bun run build)
out/ix dev   # starts a gateway with a simulated provider and a test key
```

## Contributing

[Contribution guide](CONTRIBUTING.md) · [Architecture](ARCHITECTURE.md) · [Internals](internals/README.md) · [Report a vulnerability](SECURITY.md)

## License

[Apache-2.0](LICENSE). Parts by others: [`vendor/http`](vendor/http/LICENSE) from Blood (MIT), prices from [models.dev](ops/licenses/models.dev.txt) (MIT), icons from [Lucide](ops/licenses/Lucide.txt) (ISC), test vectors from [Wycheproof](https://github.com/C2SP/wycheproof), copyright Google LLC and contributors (Apache-2.0). The full list is in `THIRD-PARTY-NOTICES.txt` in each release. Names and logos of other products belong to their owners.
