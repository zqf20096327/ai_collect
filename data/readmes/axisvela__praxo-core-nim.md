# PRAXO-CORE for Nim

PRAXO-CORE is an embeddable, MIT-licensed agent framework. This package is its native Nim Core with source tag `nim/v0.8.0`. It passes all eleven shared vector groups with `Nim 2.2.12` and includes the native agent loop, context compaction, memory store, path policy, checkpoint allowlist, tool-call parsing, and opt-in agent tool selection, PII redaction, structured output, call limits, and human-in-the-loop interrupts. Vector coverage does not establish full Core parity or production readiness.

## At a glance

| Field | Value |
| --- | --- |
| Package | `praxo_core` |
| Registry | [Nimble/nim-lang packages (unverified)](https://github.com/axisvela/praxo-core-nim) |
| Build | Source checkout: language/nim (see README build instructions) |
| Source version | `0.8.0` |
| Published version | not published |
| Publication status | split repository v0.8.0 tagged; Nimble/nimpkgs re-crawl pending |
| Canonical source tag | [`nim/v0.8.0`](https://github.com/axisvela/praxo-core/tree/nim/v0.8.0) |
| Tier | Core |
| Contract | `SPEC_VERSION` `0.2.0` |
| Documentation | https://axisvela.github.io/praxo-core/languages/nim/ |
| License | MIT |

## Highlights

- OpenAI-compatible model: native
- Anthropic model: native
- Gemini model: native
- MCP client: native (transport seam)
- Harmovela sink: native
- OpenTelemetry sink: native (transport seam)
- Subagent delegation: native (synchronous seam)
- Retriever: native

## Quick start

No published package is available. Follow the source build instructions in [`language/nim/README.md`](https://github.com/axisvela/praxo-core/blob/main/language/nim/README.md).

## What's included

| Capability | Status | Detail |
| --- | --- | --- |
| OpenAI-compatible model | native | `praxo/adapters/openai_compatible`; SSE streaming reassembly |
| Anthropic model | native | `newAnthropicCompatible`; injectable transport; `generateStream` reassembles Anthropic SSE |
| Gemini model | native | `newGeminiCompatible`; injectable transport; `generateStream` reassembles Gemini SSE |
| MCP client | native (transport seam) | `praxo/adapters/mcp`; caller supplies transport |
| Harmovela sink | native | `newHarmovelaSink` |
| OpenTelemetry sink | native (transport seam) | `newOtelSink`; caller supplies OTLP/HTTP transport |
| Subagent delegation | native (synchronous seam) | `subagentRun`; no asynchronous manager |
| Retriever | native | `Document`, `Retriever`, `FuncRetriever`, `retrieveDocuments` |

## Examples

Runnable examples live under [`language/nim/examples`](https://github.com/axisvela/praxo-core/tree/main/language/nim/examples).

| Example | What it shows |
| --- | --- |
| [advanced-delegation](https://github.com/axisvela/praxo-core/tree/main/language/nim/examples/advanced-delegation) | This example shows an application-level parent/child agent pattern combined with six governance negative checks. |
| [checkpoint](https://github.com/axisvela/praxo-core/tree/main/language/nim/examples/checkpoint) | This example uses the Nim Core checkpoint allowlist for a registered payload round trip. |
| [consumer](https://github.com/axisvela/praxo-core/tree/main/language/nim/examples/consumer) | This starter uses a deterministic model and an in-memory tool. It does not use the network or a model service. Run it from the repository root: |
| [event-sink](https://github.com/axisvela/praxo-core/tree/main/language/nim/examples/event-sink) | This example uses Nim Core sink composition to fan out events and filter the tool-only stream. |
| [hitl](https://github.com/axisvela/praxo-core/tree/main/language/nim/examples/hitl) | This example demonstrates a write tool that requires human approval: |
| [identity-policy](https://github.com/axisvela/praxo-core/tree/main/language/nim/examples/identity-policy) | This example binds a trusted principal to policy decisions and rejects missing, role-mismatched, and tenant-mismatched actions. |
| [live-model](https://github.com/axisvela/praxo-core/tree/main/language/nim/examples/live-model) | This example connects the Nim Core to an OpenAI-compatible endpoint through `newOpenAICompatible`, registers a `get_time(zone)` tool with a small JSON Schema, and restricts the... |
| [mcp](https://github.com/axisvela/praxo-core/tree/main/language/nim/examples/mcp) | This example uses a caller-owned in-process transport with the Nim MCP client. |
| [provider-fallback](https://github.com/axisvela/praxo-core/tree/main/language/nim/examples/provider-fallback) | This example calls a fallback only after the primary fails and preserves the primary failure when both fail. |
| [representative-chain](https://github.com/axisvela/praxo-core/tree/main/language/nim/examples/representative-chain) | This deterministic example exercises the same application seams as the Go representative chain without a live provider: |
| [retry](https://github.com/axisvela/praxo-core/tree/main/language/nim/examples/retry) | This example retries a transient failure with a bounded attempt count and keeps the exhausted failure state. |
| [service](https://github.com/axisvela/praxo-core/tree/main/language/nim/examples/service) | This example defines a transport-neutral request handler with health, principal, and run cases. |
| [session-checkpoint](https://github.com/axisvela/praxo-core/tree/main/language/nim/examples/session-checkpoint) | This example saves and restores a conversation history across two agent turns. It uses the Nim Core `Session`, `runAgent`, and `messageWire` APIs with the checkpoint allowlist f... |
| [streaming](https://github.com/axisvela/praxo-core/tree/main/language/nim/examples/streaming) | This example accumulates streamed chunks and checks that they reconstruct the final output. |
| [structured-output](https://github.com/axisvela/praxo-core/tree/main/language/nim/examples/structured-output) | This example validates a final JSON answer against a schema and rejects invalid output. |

## Scenario Tutorials

Scenario-oriented tutorials live under `language/nim/Tutorial`. Planning context: [Tutorial Plan](https://axisvela.github.io/praxo-core/getting-started/tutorial-plan/), [100 candidate agent scenarios](https://axisvela.github.io/praxo-core/getting-started/agent-scenarios/), and [Tutorial Catalog](https://axisvela.github.io/praxo-core/getting-started/tutorial-catalog/).

| Path | What it shows |
| --- | --- |
| [Tutorial](https://github.com/axisvela/praxo-core/tree/main/language/nim/Tutorial) | - [Maintenance Triage (IN-01)](https://github.com/axisvela/praxo-core/blob/main/language/nim/Tutorial/maintenance-triage/README.md): source Nim Core, fixed sensor telemetry and a review-only work-order draft; no device control or validated failure prediction. |
| [cold-chain](https://github.com/axisvela/praxo-core/tree/main/language/nim/Tutorial/cold-chain) | Computes fixed temperature excursions and drafts a review-only transfer. No refrigeration change or clinical cargo guarantee. |
| [irrigation-plan](https://github.com/axisvela/praxo-core/tree/main/language/nim/Tutorial/irrigation-plan) | Reads fixed soil and weather observations and drafts a bounded irrigation request. No valve, drone or actuator operation. |
| [leak-localization](https://github.com/axisvela/praxo-core/tree/main/language/nim/Tutorial/leak-localization) | Ranks fixed pressure anomalies and drafts a review-only inspection. No valve isolation or field dispatch. |
| [livestock-monitor](https://github.com/axisvela/praxo-core/tree/main/language/nim/Tutorial/livestock-monitor) | Summarizes fixed animal observations and drafts a review request. No veterinary diagnosis, isolation or feeding control. |
| [maintenance-triage](https://github.com/axisvela/praxo-core/tree/main/language/nim/Tutorial/maintenance-triage) | A bounded first slice of [IN-01](https://axisvela.github.io/praxo-core/getting-started/agent-scenarios/), not a predictive-maintenance model. It reads fixed sensor telemetry for one device, marks the indicator elevated, and drafts a review-only work order. This uses the source Nim Core; no network, credentials or packages beyond Nim and a C compiler are required. |

## Reference Applications

No accepted end-to-end reference application is recorded for this language yet. Candidate goals are tracked in the [Reference Application Portfolio](https://axisvela.github.io/praxo-core/project/roadmap/#reference-application-portfolio).

## Verify

Run the checks from `language/nim`:

```bash
python language/nim/api-snapshot.py --check
nim c --path:language/nim/src --hints:off --out:build/praxo-nim-conformance.exe language/nim/conformance/run.nim
./build/praxo-nim-conformance.exe
nim c --path:language/nim/src --hints:off --out:build/praxo-nim-tests.exe language/nim/tests/run_tests.nim
./build/praxo-nim-tests.exe
```

This mirror contains the language source and the shared `spec/` vectors, so the implementation can be built and tested here. See [`language/nim/README.md`](https://github.com/axisvela/praxo-core/blob/main/language/nim/README.md) for the exact commands. The monorepo CI runs conformance, API snapshot, and native tests for this implementation.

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

- `language/nim/` — implementation source, tests, API snapshot, and examples
- `spec/` — shared contract, vectors, and parity inventories
- `LICENSE` — MIT license

## Canonical source

- Canonical source: https://github.com/axisvela/praxo-core/tree/main/language/nim
- Registry introduction: `language/nim/REGISTRY.md`
- Machine-readable entry: `language/nim/llms.txt` and `language/nim/llms.md`
- Mirror repository: https://github.com/axisvela/praxo-core-nim
- Release index: https://axisvela.github.io/praxo-core/languages/registry-status/

This repository is a discovery mirror of the canonical Nim source. The monorepo remains the source of truth and the release workflow source. The mirror's `main` branch tracks current source, not a release snapshot. Source tags refer to the canonical monorepo and are not necessarily present in this mirror; syncing the branch does not publish mirror tags or registry packages.

PRAXO-CORE is not a hosted model, workflow engine, identity provider, or safety controller. Do not infer exactly-once execution, complete sandbox isolation, production security certification, live-provider behavior, or physical safety from this package.

MIT licensed.
