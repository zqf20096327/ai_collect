# litellm-blood

The gateway core of [LiteLLM-Labs/litellm-rust](https://github.com/LiteLLM-Labs/litellm-rust) built
twice with the same behavior, once in [Blood](https://github.com/anomalyco/blood) (`blood/`) and once in
Rust (`rust/`), and benchmarked against each other.

It is not all of litellm-rust. See "What is and is not rebuilt" below.

## What is rebuilt

Both gateways read the same `config.yaml` (litellm-rust's format) and serve the same routes.

| litellm-rust | Here |
|---|---|
| `proxy/config.rs`: YAML `model_list`, `general_settings.master_key`, `mcp_servers`, `os.environ/NAME` values, validation | yes |
| `sdk/router.rs`: exact `model_name` routes, one `provider/*` wildcard that strips the provider prefix | yes |
| `sdk/providers/anthropic`: `POST /v1/messages`, model rewrite, `x-api-key`, `anthropic-version` (default `2023-06-01`), `anthropic-beta`, `request-id` copied back | yes |
| `sdk/providers/openai` (also `codex/`): `POST /v1/responses`, model rewrite, bearer auth, the eight forwarded Codex headers, `x-request-id` copied back | yes |
| `http/llm.rs`: pooled upstream client, response body relayed as it arrives (streaming and not) | yes |
| `proxy/auth/master_key.rs`: `Authorization: Bearer` or `x-api-key`; open when no master key is set | yes |
| `proxy/auth/api_keys.rs` and `http/management/api_keys.rs`: `GET/POST /api/keys`, `DELETE /api/keys/{id}`, in memory | yes |
| `http/models.rs`, `http/capabilities.rs`, `/health` | yes |
| `mcp/`: `/mcp` and `/mcp/{server_id}` (GET, POST, DELETE), server picked by `?server=`, `x-litellm-mcp-server` or the only one configured; auth types none, bearer_token, api_key, basic, authorization, token; static headers; allowlisted extra headers with gateway credentials never forwarded | yes |
| Error shape `{"error":{"type":"gateway_error","message":...}}` with 400, 401, 404, 502 | yes |

## What is not rebuilt

- Managed agents, runs, inbox, skills, files, memory and Slack routes.
- Postgres (SQLx) state, including stored provider credentials and their encryption.
- E2B and Daytona sandboxes.
- The Next.js UI and its static serving, and the OpenAPI/Swagger routes.
- The `lite claude` and `lite codex` CLI wizards.
- The model cost map download (litellm-rust loads it but the routes above do not read it).
- Any call to a real provider: tests and benchmarks use `bin/mock-provider` over plain HTTP on loopback.

Two known differences between the two builds here:

- When the upstream cannot be reached both return 502, but the Blood build's body is `pkg/http`'s plain
  `Bad Gateway` rather than the `gateway_error` JSON.
- On a body that is not JSON both return 400 with `invalid request json: ...`; the text after the prefix is
  each JSON parser's own.

Neither is production ready.

## Build and run

Needs Blood 0.0.23, Rust and clang 18.

```
(cd blood && blood pkg fetch)
BLOOD_CC=clang-18 build.sh      # bin/lite-blood, bin/lite-rust, bin/mock-provider, bin/loadgen
python3 bench/parity.py         # same requests to both, fails on any difference
(cd blood && blood check && blood test)
(cd rust && cargo test --release)
```

```
PORT=9100 bin/mock-provider &
export ANTHROPIC_UPSTREAM_KEY=x OPENAI_UPSTREAM_KEY=y PROVIDER_BASE_URL=http://127.0.0.1:9100 MCP_UPSTREAM_URL=http://127.0.0.1:9100/mcp
GATEWAY_CONFIG=config.yaml PORT=4000 REACTORS=4 bin/lite-blood     # or bin/lite-rust
curl localhost:4000/v1/messages -H 'x-api-key: sk-bench-master' -d '{"model":"claude-sonnet","max_tokens":16,"messages":[]}'
```

`REACTORS` is the number of Blood reactor threads (one `SO_REUSEPORT` listener each). The Rust build uses
tokio's worker count (`TOKIO_WORKER_THREADS`). The benchmark sets both to the number of pinned cores.

## Benchmark

Numbers and method are in [bench/RESULTS.md](bench/RESULTS.md).

## Layout

- `config.yaml`: the config both gateways and the benchmark use.
- `blood/`: Blood gateway (`main.blood`) and tests.
- `rust/`: Rust gateway (`src/main.rs`, axum + reqwest + mimalloc) the mock provider (`src/bin/mock_provider.rs`) and the open loop load generator (`src/bin/loadgen.rs`).
- `bench/`: `parity.py`, `stream.py` (open loop runs), `analyze.py`, `soak.py`, request bodies, raw results.

## License

[MIT](LICENSE)
