# PRAXO-CORE for Zig

PRAXO-CORE (also written praxocore) is an embeddable, MIT-licensed agent framework. Zig 0.17 implementation of the PRAXO-CORE AI agent framework contract. The normative contract is [`spec/`](https://github.com/axisvela/praxo-core/blob/main/spec/README.md); Go remains the reference implementation.

## At a glance

| Field | Value |
| --- | --- |
| Package | `praxo-core-zig` |
| Registry | Source |
| Build | Source build (see README) |
| Current version | `0.20.0` |
| Registry publication | not published |
| Publication status | source-only; source tag zig/v0.20.0 |
| Canonical source tag | [`zig/v0.20.0`](https://github.com/axisvela/praxo-core/tree/zig/v0.20.0) |
| Tier | Core |
| Contract | `SPEC_VERSION` `0.3.0` |
| Documentation | https://axisvela.github.io/praxo-core/languages/zig/ |
| License | MIT |

## Highlights

- OpenAI-compatible model: native
- Anthropic model: native
- Gemini model: native
- MCP client: native
- Harmovela sink: native
- OpenTelemetry sink: native
- Subagent delegation: native (synchronous seam)
- Retriever: native

## Quick start

No published package is available. Follow the source build instructions in [`language/zig/README.md`](language/zig/README.md).

## What's included

| Capability | Status | Detail |
| --- | --- | --- |
| OpenAI-compatible model | native | `openaicompat.Adapter` with bounded `std.http` default transport (30-second whole-request timeout, redirect refusal, 16 MiB normal / 64 MiB stream budgets, `timeout_ms` option); SSE streaming reassembly; default loopback fixtures cover success, redirect, and timeout |
| Anthropic model | native | `anthropic.Adapter`; bounded `std.http` default transport with `timeout_ms`, injectable transport, and `generateStream` SSE reassembly |
| Gemini model | native | `gemini.Adapter`; bounded `std.http` default transport with `timeout_ms`, injectable transport, and `generateStream` Gemini SSE reassembly |
| MCP client | native | `mcp.Client`; stdio and curl-backed `HttpTransport` for Streamable HTTP 2025-03-26 |
| Harmovela sink | native | `harmovela`; bounded `std.http` default transport with 30-second whole-request timeout, redirect refusal, response budget, `timeout_ms` option, and loopback fixtures |
| OpenTelemetry sink | native | `otel.Sink` and `otel.Metrics`; bounded `std.http` default OTLP/HTTP transport with 30-second whole-request timeout, redirect refusal, response budget, `timeout_ms` option, loopback fixtures, and caller-supplied transport |
| Subagent delegation | native (synchronous seam) | `delegation.subagentRun`; no asynchronous manager |
| Retriever | native | `retriever.Document`, `retriever.Retriever`, `retriever.retrieveDocuments` |

## Examples

Runnable examples live under [`language/zig/examples`](language/zig/examples).

| Example | What it shows |
| --- | --- |
| [advanced-delegation](language/zig/examples/advanced-delegation) | Application-level parent/child delegation plus six governance negative checks. |
| [checkpoint](language/zig/examples/checkpoint) | This example uses the Zig Core checkpoint allowlist for a registered payload round trip. |
| [consumer](language/zig/examples/consumer) | This starter uses the Zig Core agent loop with a deterministic model. It does not require a network connection, credentials, or a model service. |
| [event-sink](language/zig/examples/event-sink) | This example uses Zig Core sink composition to fan out events and filter the tool-only stream. |
| [hitl](language/zig/examples/hitl) | This example demonstrates a write tool that requires human approval: |
| [identity-policy](language/zig/examples/identity-policy) | This example binds a trusted principal to policy decisions and rejects missing, role-mismatched, and tenant-mismatched actions. |
| [kelivela](language/zig/examples/kelivela) | Standalone Zig example: `main.zig` uses `kelivela_adapter.Session` and the five `fs.*` tools with an in-process transport. |
| [live-model](language/zig/examples/live-model) | This example connects the Zig Core OpenAI-compatible adapter to an OpenAI-compatible endpoint and registers one low-risk `get_time` tool. |
| [mcp](language/zig/examples/mcp) | This example uses a caller-owned in-process transport with the Zig MCP client. |
| [provider-fallback](language/zig/examples/provider-fallback) | This example calls a fallback only after the primary fails and preserves the primary failure when both fail. |
| [representative-chain](language/zig/examples/representative-chain) | Deterministic representative chain covering MCP record, final-argument authorization, governed child delegation, OTel/Harmovela events, and an edited denial with zero effects. |
| [retry](language/zig/examples/retry) | This example retries a transient failure with a bounded attempt count and keeps the exhausted failure state. |
| [service](language/zig/examples/service) | This example defines a transport-neutral request handler with health, principal, and run cases. |
| [session-checkpoint](language/zig/examples/session-checkpoint) | This example saves a session checkpoint in memory, restores it between agent turns, and continues the conversation. The deterministic model returns `turn <request message count>`. |
| [streaming](language/zig/examples/streaming) | This example accumulates streamed chunks and checks that they reconstruct the final output. |
| [structured-output](language/zig/examples/structured-output) | This example validates a final JSON answer against a schema and rejects invalid output. |

## Scenario Tutorials

Scenario-oriented tutorials live under `language/zig/Tutorial`. Planning context: [Tutorial Plan](https://axisvela.github.io/praxo-core/getting-started/tutorial-plan/), [100 candidate agent scenarios](https://axisvela.github.io/praxo-core/getting-started/agent-scenarios/), and [Tutorial Catalog](https://axisvela.github.io/praxo-core/getting-started/tutorial-catalog/).

| Path | What it shows |
| --- | --- |
| [Tutorial](language/zig/Tutorial) | Bounded Zig examples built on the native Core. Each tutorial is a small, runnable slice with explicit non-goals and an application-owned boundary; none is a complete industry product. |
| [drone-fleet-plan](language/zig/Tutorial/drone-fleet-plan) | A bounded first slice of TL-01, not an airspace or flight-control system. It reads fixed drone waypoint state, drafts a review-only waypoint plan and flags a conflict zone for application-owned review. No flight, avoidance or geofence command. |
| [gateway-health](language/zig/Tutorial/gateway-health) | A scoped edge tutorial over the native MIT Zig Core. It reads one fixed `gateway-100` health snapshot through an application-owned `GatewayAdapter` function table and drafts an operator review action. The adapter is an in-process fixture. This tutorial does not implement MQTT, OPC UA, a socket, a real device SDK, a live model or a device write. |

## Reference Applications

Reference application sources live under `language/zig/application`. See each README for implementation scope and validation status.

| Path | What it shows |
| --- | --- |
| [application](language/zig/application) | PRAXO-CORE (praxo-core, praxocore) can embed a governed agent loop in an existing Zig application without owning the host's identity, data, or business effects. |
| [gateway-health-review](language/zig/application/gateway-health-review) | A native Zig reference application that reads one fixed gateway health snapshot through an application-owned adapter and drafts a review-only operator action. It does not implement MQTT, OPC UA, sockets, or a device write. |

## Verify

Run the checks from `language/zig`:

```bash
mkdir -p build
zig build-exe src/conformance.zig -O ReleaseSafe -femit-bin=build/conformance
./build/conformance
zig test src/toolcall.zig
zig test src/jsonschema.zig
zig test src/plugin.zig
zig test src/pii_test.zig
zig test src/openaicompat_test.zig
zig test src/harmovela_test.zig
zig test src/otel_test.zig
zig test src/retriever_test.zig
zig test src/delegation_test.zig
zig test src/candidate_test.zig
python api-snapshot.py --check
python api-snapshot.py --candidate --check
```

This mirror contains the language source and the shared `spec/` vectors, so the implementation can be built and tested here. See [`language/zig/README.md`](language/zig/README.md) for the exact commands. The monorepo CI runs conformance, API snapshot, and native tests for this implementation.

## Boundaries

Reference application source is not end-to-end portfolio acceptance; follow each README's scope and evidence.
PRAXO-CORE is not a hosted model, workflow engine, identity provider, or safety controller. Do not infer exactly-once execution, complete sandbox isolation, production security certification, live-provider behavior, or physical safety from this package.

## Community

- X: <https://x.com/axisvela>
- Weibo: <https://weibo.com/u/1936025761>
- LinkedIn: <https://www.linkedin.com/company/axisvela/>
- Facebook: <https://www.facebook.com/profile.php?id=61596905732406>
- YouTube: <https://www.youtube.com/@axisvela>
- Discord: <https://discord.com/channels/1575163993767809064/1575164343148875977>
- GitHub Discussions: <https://github.com/axisvela/praxo-core/discussions>
- GitHub Issues: <https://github.com/axisvela/praxo-core/issues>
- Documentation: <https://axisvela.github.io/praxo-core/>
- Architect: <https://axisvela.architect.pub>

## Repository layout

- `language/zig/` — implementation source, tests, API snapshot, and examples
- `spec/` — shared contract, vectors, and parity inventories
- `LICENSE` — MIT license

## Canonical source

- Canonical source: https://github.com/axisvela/praxo-core/tree/main/language/zig
- Registry introduction: `language/zig/REGISTRY.md`
- Machine-readable entry: `language/zig/llms.txt` and `language/zig/llms.md`
- Mirror repository: https://github.com/axisvela/praxo-core-zig
- Release index: https://axisvela.github.io/praxo-core/languages/registry-status/

This repository is a discovery mirror of the canonical Zig source. The monorepo remains the source of truth and the release workflow source. The mirror's `main` branch tracks current source, not a release snapshot. Source tags refer to the canonical monorepo and are not necessarily present in this mirror; syncing the branch does not publish mirror tags or registry packages.


MIT licensed.
