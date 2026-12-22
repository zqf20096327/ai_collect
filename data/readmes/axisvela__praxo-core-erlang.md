# PRAXO-CORE for Erlang

PRAXO-CORE (also written praxocore) is an embeddable, MIT-licensed agent framework. PRAXO-CORE is an embeddable, MIT-licensed agent framework. This package is its native Erlang Core with source tag `erlang/v0.21.0`. It passes all eleven shared vector groups on Erlang/OTP 29 and includes the native agent loop, memory store, checkpoint allowlist, lexical path policy, context compaction, event sinks, middleware helpers, tool selection, and human-in-the-loop interrupt decisions. It does not call Go or another Core.

## At a glance

| Field | Value |
| --- | --- |
| Package | `praxo_core_erlang` |
| Registry | [Hex](https://hex.pm/packages/praxo_core_erlang) |
| Install | `{praxo_core, "0.21.0", {pkg, praxo_core_erlang}}` |
| Current version | `0.21.0` |
| Registry publication | published |
| Publication status | published 0.16.0 on Hex; source tag erlang/v0.21.0 |
| Canonical source tag | [`erlang/v0.21.0`](https://github.com/axisvela/praxo-core/tree/erlang/v0.21.0) |
| Tier | Core |
| Contract | `SPEC_VERSION` `0.3.0` |
| Documentation | https://axisvela.github.io/praxo-core/languages/erlang/ |
| License | MIT |

## Highlights

- Hex package name: `praxo_core_erlang`; OTP application name: `praxo_core`.

## Quick start

Install the package:

```erlang
{praxo_core, "0.21.0", {pkg, praxo_core_erlang}}
```

```erlang
Model = praxo_agent:static_model(<<"hello">>),
Options = praxo_agent:new_agent_options(Model),
{ok, Result, _Options} =
    praxo_agent:run_agent(Options, praxo_models:session(<<"demo">>), <<"hello">>),
io:format("~s~n", [maps:get(output, Result)]).
```

See the [full Erlang README](language/erlang/README.md) for complete installation, build, and verification commands.

## What's included

| Capability | Status | Detail |
| --- | --- | --- |
| OpenAI-compatible model | native | `praxo_openai_compatible`; `streaming_model/1` and `generate_stream/3` deliver SSE deltas incrementally from the default `httpc` stream path and reassemble content, tool calls, usage, and finish reason |
| Anthropic model | native | `praxo_anthropic`; `streaming_model/1` reassembles Anthropic SSE |
| Gemini model | native | `praxo_gemini`; `streaming_model/1` reassembles Gemini SSE |
| MCP client | native | `praxo_mcp`; stdio, plus `praxo_mcp_http:transport/2` for Streamable HTTP 2025-03-26 |
| Harmovela sink | native | `praxo_harmovela` |
| OpenTelemetry sink | native (transport seam) | `praxo_otel` and `praxo_otel_metrics`; caller supplies transport |
| Subagent delegation | native (synchronous seam) | `praxo_delegation:subagent_run/2`; no asynchronous manager |
| Retriever | native | `praxo_retriever:document`, `func_retriever`, `retrieve/3` |

## Examples

Runnable examples live under [`language/erlang/examples`](language/erlang/examples).

| Example | What it shows |
| --- | --- |
| [advanced-delegation](language/erlang/examples/advanced-delegation) | This is an application-level parent/child delegation example. It uses the existing `praxo_agent` tool scope, policy, middleware, and cancellation seams. It does not add or change Core API. |
| [checkpoint](language/erlang/examples/checkpoint) | This example uses the Erlang Core checkpoint allowlist to encode and decode only registered payload types. |
| [consumer](language/erlang/examples/consumer) | This example runs a deterministic model against the Erlang Core, registers one `record(target)` tool, applies an explicit tool scope plus policy, and checks that an allowed call produces one effect while a denied call produces none. |
| [event-sink](language/erlang/examples/event-sink) | This example uses the Erlang Core sink composition to fan out lifecycle and tool events and filter the tool-only stream. |
| [hitl](language/erlang/examples/hitl) | This example demonstrates a write tool that requires human approval: |
| [identity-policy](language/erlang/examples/identity-policy) | This example binds a trusted principal to policy decisions and rejects missing, inactive, role-mismatched, and tenant-mismatched actions. |
| [kelivela](language/erlang/examples/kelivela) | This example uses the Erlang Core `kelivela` adapter to write and read a UTF-8 file, execute a command, and expose the five `fs.*` tools. |
| [live-model](language/erlang/examples/live-model) | This example connects the Erlang Core to an OpenAI-compatible endpoint through `praxo_openai_compatible` and registers one low-risk `get_time(zone)` tool. The model may only call `get_time`; every other tool call is denied by policy. |
| [mcp](language/erlang/examples/mcp) | This example uses a caller-owned in-process transport with the Erlang MCP client. It covers initialize, `tools/list`, and `tools/call` without a server process. |
| [provider-fallback](language/erlang/examples/provider-fallback) | This example calls a fallback only after the primary fails and preserves the primary failure when both fail. |
| [representative-chain](language/erlang/examples/representative-chain) | This deterministic example exercises the same application seams as the Go, Python, and TypeScript representative chains without a live provider: |
| [retry](language/erlang/examples/retry) | This example retries a transient failure with a bounded attempt count and keeps the exhausted failure state. |
| [service](language/erlang/examples/service) | This example defines a transport-neutral request handler boundary with health, principal, and run cases. Wire it into any Erlang HTTP server. |
| [session-checkpoint](language/erlang/examples/session-checkpoint) | This example saves and restores a conversation history across two agent turns using the Core checkpoint allowlist. |
| [streaming](language/erlang/examples/streaming) | This example collects agent stream parts from the Erlang Core and checks the `values` and `messages` lifecycle. |
| [structured-output](language/erlang/examples/structured-output) | This example validates a final JSON answer against a schema and rejects invalid output. |

## Scenario Tutorials

Scenario-oriented tutorials live under `language/erlang/Tutorial`. Planning context: [Tutorial Plan](https://axisvela.github.io/praxo-core/getting-started/tutorial-plan/), [100 candidate agent scenarios](https://axisvela.github.io/praxo-core/getting-started/agent-scenarios/), and [Tutorial Catalog](https://axisvela.github.io/praxo-core/getting-started/tutorial-catalog/).

| Path | What it shows |
| --- | --- |
| [Tutorial](language/erlang/Tutorial) | - [OTP Recovery (SE-06)](https://github.com/axisvela/praxo-core/blob/main/language/erlang/Tutorial/otp-recovery/README.md): real supervisor, injected child crash, observed restart and a review-only action; no production cluster. - [AIOps RCA (SE-06)](https://github.com/axisvela/praxo-core/blob/main/language/erlang/Tutorial/aiops-rca/README.md): source Erlang Core, fixed correlated signals and a review-only rollback draft; no remediation or live telemetry. |
| [aiops-rca](language/erlang/Tutorial/aiops-rca) | A bounded first slice of [SE-06](https://axisvela.github.io/praxo-core/getting-started/agent-scenarios/), not a production incident platform. It correlates fixed trace/metric/log signals and drafts a review-only rollback. This uses the source Erlang Core through `escript`; no network, credentials or packages beyond Erlang/OTP are required. |
| [otp-recovery](language/erlang/Tutorial/otp-recovery) | A bounded OTP supervision tutorial. It starts a real `one_for_one` supervisor and worker, injects one child crash, observes the restarted PID and start count, then lets Core choose a review action from that evidence. No production cluster is touched. |
| [policy-simulation](language/erlang/Tutorial/policy-simulation) | A bounded concurrent simulation: twelve Erlang processes compute household subsidies for base and alternate policies, yielding 1200 and 1800. Core drafts a review-only sensitivity report with no policy prediction. |
| [soc-correlation](language/erlang/Tutorial/soc-correlation) | Fixed EDR and firewall events are correlated; one critical event selects an isolation-review branch, while clean input selects monitoring review. No host is blocked and no live SIEM is queried. |

## Reference Applications

Reference application sources live under `language/erlang/application`. See each README for implementation scope and validation status.

| Path | What it shows |
| --- | --- |
| [application](language/erlang/application) | An OTP application where the agent drives the primary incident workflow: an operator submits an incident intent, the agent searches supervised telemetry, diagnoses the suspect, and drafts a review-only remediation. The agent never executes remediation. |

## Verify

Run the checks from `language/erlang`:

```bash
python language/erlang/run-tests.py
python language/erlang/api-snapshot.py --check
```

This mirror contains the language source and the shared `spec/` vectors, so the implementation can be built and tested here. See [`language/erlang/README.md`](language/erlang/README.md) for the exact commands. The monorepo CI runs conformance, API snapshot, and native tests for this implementation.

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

- `language/erlang/` — implementation source, tests, API snapshot, and examples
- `spec/` — shared contract, vectors, and parity inventories
- `LICENSE` — MIT license

## Canonical source

- Canonical source: https://github.com/axisvela/praxo-core/tree/main/language/erlang
- Registry introduction: `language/erlang/REGISTRY.md`
- Machine-readable entry: `language/erlang/llms.txt` and `language/erlang/llms.md`
- Mirror repository: https://github.com/axisvela/praxo-core-erlang
- Release index: https://axisvela.github.io/praxo-core/languages/registry-status/

This repository is a discovery mirror of the canonical Erlang source. The monorepo remains the source of truth and the release workflow source. The mirror's `main` branch tracks current source, not a release snapshot. Source tags refer to the canonical monorepo and are not necessarily present in this mirror; syncing the branch does not publish mirror tags or registry packages.


MIT licensed.
