# PRAXO-CORE for V

V is a native Core implementation with source tag `v/v0.8.0`. It passes all eleven shared vector groups with `V 0.5.2` and includes the native agent loop, context compaction, memory store, path policy, checkpoint allowlist, and tool-call parsing. Tool selection, PII redaction, structured output, and call limits are opt-in in the agent. Vector coverage does not establish full Core parity or production readiness.

## At a glance

| Field | Value |
| --- | --- |
| Package | `praxo-core` |
| Registry | [VPM (pending)](https://github.com/axisvela/praxo-core-v) |
| Build | Source checkout: language/v (see README build instructions) |
| Source version | `0.8.0` |
| Published version | not published |
| Publication status | split repository 0.8.0 tagged; VPM submission pending |
| Canonical source tag | [`v/v0.8.0`](https://github.com/axisvela/praxo-core/tree/v/v0.8.0) |
| Tier | Core |
| Contract | `SPEC_VERSION` `0.2.0` |
| Documentation | https://axisvela.github.io/praxo-core/languages/v/ |
| License | MIT |

## Highlights

- OpenAI-compatible model: native
- Anthropic model: native (transport seam)
- Gemini model: native (transport seam)
- MCP client: native (transport seam)
- Harmovela sink: native
- OpenTelemetry sink: native (transport seam)
- Subagent delegation: native (synchronous seam)
- Retriever: native

## Quick start

No published package is available. Follow the source build instructions in [`language/v/README.md`](https://github.com/axisvela/praxo-core/blob/main/language/v/README.md).

## What's included

| Capability | Status | Detail |
| --- | --- | --- |
| OpenAI-compatible model | native | `praxo.openaicompat`; verified with V 0.5.2 and `x.json2`; SSE streaming reassembly |
| Anthropic model | native (transport seam) | `anthropic_compatible`; caller supplies `ProviderTransport`; `generate_stream` reassembles Anthropic SSE |
| Gemini model | native (transport seam) | `gemini_compatible`; caller supplies `ProviderTransport`; `generate_stream` reassembles Gemini SSE |
| MCP client | native (transport seam) | `praxo.mcp`; caller supplies `McpTransport` |
| Harmovela sink | native | `harmovela_sink`; verified with V 0.5.2 and `x.json2` |
| OpenTelemetry sink | native (transport seam) | `new_otel_sink`; caller supplies `OtelTransport` |
| Subagent delegation | native (synchronous seam) | `SubagentManager.run`; no asynchronous manager |
| Retriever | native | `Document`, `Retriever`, `FuncRetriever`, `retrieve_documents` |

## Examples

Runnable examples live under [`language/v/examples`](https://github.com/axisvela/praxo-core/tree/main/language/v/examples).

| Example | What it shows |
| --- | --- |
| [advanced-delegation](https://github.com/axisvela/praxo-core/tree/main/language/v/examples/advanced-delegation) | This example shows an application-level parent/child agent pattern. The parent may call `delegate` but not the child's `record` tool. |
| [checkpoint](https://github.com/axisvela/praxo-core/tree/main/language/v/examples/checkpoint) | This example uses the V Core checkpoint allowlist for a registered payload round trip. |
| [consumer](https://github.com/axisvela/praxo-core/tree/main/language/v/examples/consumer) | This starter uses the V Core with a deterministic model. It does not require a network connection, credentials, or a model service. |
| [event-sink](https://github.com/axisvela/praxo-core/tree/main/language/v/examples/event-sink) | This example uses V Core sink composition to fan out events and filter the tool-only stream. |
| [hitl](https://github.com/axisvela/praxo-core/tree/main/language/v/examples/hitl) | This example demonstrates a write tool that requires human approval: |
| [identity-policy](https://github.com/axisvela/praxo-core/tree/main/language/v/examples/identity-policy) | This example binds a trusted principal to policy decisions and rejects missing, role-mismatched, and tenant-mismatched actions. |
| [live-model](https://github.com/axisvela/praxo-core/tree/main/language/v/examples/live-model) | This example connects the V Core OpenAI-compatible adapter to an OpenAI-compatible endpoint and registers one low-risk `get_time` tool. |
| [mcp](https://github.com/axisvela/praxo-core/tree/main/language/v/examples/mcp) | This example uses a caller-owned in-process transport with the V MCP client. |
| [provider-fallback](https://github.com/axisvela/praxo-core/tree/main/language/v/examples/provider-fallback) | This example calls a fallback only after the primary fails and preserves the primary failure when both fail. |
| [representative-chain](https://github.com/axisvela/praxo-core/tree/main/language/v/examples/representative-chain) | This deterministic example exercises the same application seams as the Go representative chain without a live provider: |
| [retry](https://github.com/axisvela/praxo-core/tree/main/language/v/examples/retry) | This example retries a transient failure with a bounded attempt count and keeps the exhausted failure state. |
| [service](https://github.com/axisvela/praxo-core/tree/main/language/v/examples/service) | This example defines a transport-neutral request handler with health, principal, and run cases. |
| [session-checkpoint](https://github.com/axisvela/praxo-core/tree/main/language/v/examples/session-checkpoint) | This example saves a session checkpoint in memory, restores it between agent turns, and continues the conversation. The deterministic model returns `turn <request message count>`. |
| [streaming](https://github.com/axisvela/praxo-core/tree/main/language/v/examples/streaming) | This example accumulates streamed chunks and checks that they reconstruct the final output. |
| [structured-output](https://github.com/axisvela/praxo-core/tree/main/language/v/examples/structured-output) | This example validates a final JSON answer against a schema and rejects invalid output. |

## Scenario Tutorials

Scenario-oriented tutorials live under `language/v/Tutorial`. Planning context: [Tutorial Plan](https://axisvela.github.io/praxo-core/getting-started/tutorial-plan/), [100 candidate agent scenarios](https://axisvela.github.io/praxo-core/getting-started/agent-scenarios/), and [Tutorial Catalog](https://axisvela.github.io/praxo-core/getting-started/tutorial-catalog/).

| Path | What it shows |
| --- | --- |
| [Tutorial](https://github.com/axisvela/praxo-core/tree/main/language/v/Tutorial) | - [Release Preflight](https://github.com/axisvela/praxo-core/blob/main/language/v/Tutorial/release-preflight/README.md): native V reads a temporary configuration, validates fields/version/entry and drafts review corrections; no deployment. - [Production Scheduling (IN-02)](https://github.com/axisvela/praxo-core/blob/main/language/v/Tutorial/production-scheduling/README.md): source V Core, fixed job queue, deterministic priority order and a review-only instruction draft; no dispatch or MES integration. |
| [production-scheduling](https://github.com/axisvela/praxo-core/tree/main/language/v/Tutorial/production-scheduling) | A bounded first slice of [IN-02](https://axisvela.github.io/praxo-core/getting-started/agent-scenarios/), not an APS/MES integration. It reads a fixed job queue, computes a deterministic priority order, and drafts review-only MES/AGV instructions. This uses the source V Core; no network, credentials or packages beyond V are required. |
| [release-preflight](https://github.com/axisvela/praxo-core/tree/main/language/v/Tutorial/release-preflight) | A local release-planning tutorial in native V. It reads `app.json` from a bounded temporary directory, validates required fields, semantic-version shape and the entry allowlist,... |

## Reference Applications

No accepted end-to-end reference application is recorded for this language yet. Candidate goals are tracked in the [Reference Application Portfolio](https://axisvela.github.io/praxo-core/project/roadmap/#reference-application-portfolio).

## Verify

Run the checks from `language/v`:

```bash
python language/v/api-snapshot.py --check
v -cc tcc -gc none -o build/praxo-v-conformance language/v/conformance/run.v
./build/praxo-v-conformance
v -cc tcc -gc none -o build/praxo-v-tests language/v/tests/run.v
./build/praxo-v-tests
```

This mirror contains the language source and the shared `spec/` vectors, so the implementation can be built and tested here. See [`language/v/README.md`](https://github.com/axisvela/praxo-core/blob/main/language/v/README.md) for the exact commands. The monorepo CI runs conformance, API snapshot, and native tests for this implementation.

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

- `language/v/` — implementation source, tests, API snapshot, and examples
- `spec/` — shared contract, vectors, and parity inventories
- `LICENSE` — MIT license

## Canonical source

- Canonical source: https://github.com/axisvela/praxo-core/tree/main/language/v
- Registry introduction: `language/v/REGISTRY.md`
- Machine-readable entry: `language/v/llms.txt` and `language/v/llms.md`
- Mirror repository: https://github.com/axisvela/praxo-core-v
- Release index: https://axisvela.github.io/praxo-core/languages/registry-status/

This repository is a discovery mirror of the canonical V source. The monorepo remains the source of truth and the release workflow source. The mirror's `main` branch tracks current source, not a release snapshot. Source tags refer to the canonical monorepo and are not necessarily present in this mirror; syncing the branch does not publish mirror tags or registry packages.

PRAXO-CORE is not a hosted model, workflow engine, identity provider, or safety controller. Do not infer exactly-once execution, complete sandbox isolation, production security certification, live-provider behavior, or physical safety from this package.

MIT licensed.
