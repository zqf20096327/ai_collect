# bloodgate

bloodgate is an LLM gateway that reads a LiteLLM config and serves the OpenAI and Anthropic APIs in
front of your providers, as one 1.5 MB binary. It is written in
[Blood](https://github.com/anomalyco/blood) 0.0.22, whose compiler proves that bloodgate's code
cannot open a file, start a program, or call C code directly. `SECURITY.md` says exactly what that
covers and what it does not.

> **Status: 0.1.0, experimental.** `https://` upstreams use Blood's TLS 1.3 package, which its
> authors label EARLY PRE-ALPHA and UNAUDITED. bloodgate prints a warning at startup when you use
> it. For production, put an audited TLS proxy on the same machine and point `api_base` at it over
> `http://` (example in `SECURITY.md`). Nothing has been run on Linux or Windows yet.

## Quick start

You need Blood 0.0.22 and Clang 16 or later.

```sh
curl -fsSL https://github.com/anomalyco/blood/raw/v0.0.22/tools/install/install.sh -o install.sh
sh install.sh --version 0.0.22
export PATH="$HOME/.blood/bin:$PATH"

blood build bloodgate.main --release --lto full --opt s -o bloodgate
```

Write a config. It is LiteLLM's format, and the file is read from stdin, because bloodgate has no
permission to open files:

```yaml
model_list:
  - model_name: gpt-4o-mini
    litellm_params: { model: openai/gpt-4o-mini, api_key: os.environ/OPENAI_API_KEY }
  - model_name: claude
    litellm_params: { model: anthropic/claude-sonnet-4-5, api_key: os.environ/ANTHROPIC_API_KEY }
general_settings: { master_key: os.environ/BLOODGATE_MASTER_KEY }
```

```sh
export BLOODGATE_MASTER_KEY=sk-choose-a-long-random-value
./bloodgate check < config.yaml     # validate and print the routing table, keys masked
./bloodgate < config.yaml           # serve on 127.0.0.1:4000
```

```sh
curl http://127.0.0.1:4000/v1/chat/completions \
  -H "Authorization: Bearer $BLOODGATE_MASTER_KEY" -H 'content-type: application/json' \
  -d '{"model": "claude", "messages": [{"role": "user", "content": "Hello"}], "stream": true}'
```

Any OpenAI or Anthropic client library works: set its base URL to `http://127.0.0.1:4000` (add
`/v1` for OpenAI clients) and its key to a bloodgate key.

bloodgate answers `/health` as soon as it listens, and `/health/readiness` once the first DNS
lookups of your upstream hosts are done. A request sent in the few milliseconds before that gets a
502, so have scripts and load balancers wait on `/health/readiness`.

## Commands

| Command | What it does |
|---|---|
| `bloodgate` or `bloodgate serve` | Serve, config on stdin |
| `bloodgate check` | Validate the config, print every deployment, key, price, and fallback, then exit. Exit status 2 on an error |
| `bloodgate keygen` | Print a new virtual key and its SHA-256 hash. Only the hash goes in the config |
| `bloodgate version` | Print the version |

## Endpoints

| Endpoint | Auth | Notes |
|---|---|---|
| `POST /v1/chat/completions` | Key | OpenAI-format upstreams relayed; Anthropic upstreams translated, streaming included |
| `POST /v1/messages` | Key | Anthropic upstreams only, relayed |
| `POST /v1/embeddings` | Key | OpenAI-format upstreams |
| `POST /v1/responses` | Key | OpenAI-format upstreams, relayed |
| `GET /v1/models` | Key | Only the models the key may use |
| `GET /health`, `/health/liveliness` | None | The process is up. Makes no upstream calls |
| `GET /health/readiness` | None | DNS done and not draining |
| `GET /metrics` | Master key | Prometheus text |
| `GET /admin/spend` | Master key | Totals per key and per model since start |
| `GET` or `POST /admin/drain` | Master key | Stop accepting, finish open streams, exit 0 |

The same paths work without `/v1`.

## Config

bloodgate reads LiteLLM's config format. Settings it does not know are printed as warnings and
ignored, except settings that change who may call what (`guardrails`, `callbacks`, `custom_auth`,
JWT auth, `allowed_ips`, and similar), which stop startup unless you set
`bloodgate.allow_unsupported: true`.

| Section | Keys bloodgate uses |
|---|---|
| `model_list[].litellm_params` | `model`, `api_key`, `api_base`, `weight`, `order`, `rpm`, `tpm`, `timeout` |
| `model_list[].model_info` | `input_cost_per_token`, `output_cost_per_token`, `cache_read_input_token_cost`, `cache_creation_input_token_cost` |
| `router_settings` | `num_retries`, `allowed_fails`, `cooldown_time`, `fallbacks`. `routing_strategy` must be `simple-shuffle` |
| `litellm_settings` | `drop_params`, `fallbacks`, `num_retries` |
| `general_settings` | `master_key` |
| `bloodgate` | `keys`, `allow_unsupported`, `listen` |

These LiteLLM keys are accepted and have no effect: `stream_timeout`, `max_retries`,
`router_settings.timeout`, `retry_after`, `enable_pre_call_checks`, `request_timeout`, `telemetry`,
`set_verbose`, `json_logs`, `store_model_in_db`, `disable_spend_logs`, `proxy_batch_write_at`,
`alerting`, and `environment_variables`. `database_url` and `cache: true` print a warning.

Model prefixes and their default `api_base`:

| Prefix | Format | Default `api_base` |
|---|---|---|
| `openai/` (or no prefix) | OpenAI | `https://api.openai.com/v1` |
| `anthropic/` | Anthropic | `https://api.anthropic.com` |
| `gemini/` | OpenAI, through Google's compatible endpoint | `https://generativelanguage.googleapis.com/v1beta/openai` |
| `groq/`, `together_ai/`, `deepseek/`, `openrouter/`, `mistral/` | OpenAI | The provider's OpenAI-compatible URL |
| `ollama/`, `ollama_chat/` | OpenAI | `http://127.0.0.1:11434/v1` |
| `hosted_vllm/` | OpenAI | none, `api_base` is required |

Write keys as `os.environ/NAME`. A key written directly in the config also works.

### Virtual keys

```sh
./bloodgate keygen
```

```yaml
bloodgate:
  keys:
    - name: team-a
      hash: "sha256:..."          # from keygen; the key itself is stored nowhere
      models: [ gpt-4o-mini ]     # leave out for all models
      rpm: 600
      tpm: 200000
      max_budget: 25.00           # dollars; over budget is 429 budget_exceeded
      spend_offset: 3.10          # dollars already spent, carried over from earlier runs
```

### Environment

| Variable | Default | Meaning |
|---|---|---|
| `BLOODGATE_LISTEN` | `127.0.0.1:4000` | Address to listen on (IPv4). Overrides `bloodgate.listen` |
| `BLOODGATE_REACTORS` | CPUs, at most 4 | Event-loop threads |
| `BLOODGATE_EXTRA_CA_PEM` | none | Extra root certificates as PEM text, for private upstreams |
| `BLOODGATE_MAX_BODY_MB` | 32 | Largest request body |
| `BLOODGATE_MAX_INFLIGHT_MB` | 256 | Memory for all requests in flight; past it, new requests get 503 |

## Spend

Every finished request writes one JSON line to stdout:

```json
{"ts_ms":1798237479078,"key":"team-a","model":"claude","deployment":1,"upstream_model":"claude-sonnet-4-5","status":200,"stream":true,"input_tokens":16,"output_tokens":16,"cache_read_tokens":0,"cache_write_tokens":0,"cost_usd":"0.000288000","priced":true,"estimated":false,"ms":898}
```

Prices come from `model_info` in the config, then from a built-in table of 33 common models taken
from LiteLLM's price file. A request with no known price is marked `"priced": false` and counted
in a metric, never reported as free. When a stream is cut, its usage is estimated from the bytes
sent and marked `"estimated": true`.

bloodgate keeps no state on disk. Spend and rate-limit counters start at zero each time it starts,
so a budget is per run unless you carry the total over with `spend_offset`. Send stdout to your log
collector to keep the history.

## Retries, fallbacks, and the breaker

Within a model group, bloodgate tries the lowest `order` first and picks among equal deployments
at random by `weight`. A deployment that answers 429, 5xx, refuses the connection, times out
before the first byte, or sends an error event before any content is skipped, and the request goes
to the next deployment, then to each group in `fallbacks`. The client sees one clean answer. Once a
stream has sent content to the client it is committed: if the upstream breaks after that, the
client gets an error event and the connection closes without `[DONE]`.

A deployment that fails `allowed_fails` times or answers 401 or 403 is cooled down for
`cooldown_time` seconds. One that sends `Retry-After` is cooled down for that long, at most 60
seconds. When the time passes, one request goes through as a probe.

## Differences from LiteLLM

- Unknown model is 404 (LiteLLM: 400). `docs/PARITY.md` lists every compared case.
- No database, cache, UI, teams, guardrails, or callbacks.
- `/v1/messages` works only with Anthropic upstreams. Translating it to OpenAI-format upstreams
  was cut from 0.1.0 to keep the binary under 1.5 MB.
- Gemini goes through Google's OpenAI-compatible endpoint. There is no native `generateContent`
  translation, so Gemini-only fields such as thought signatures are whatever that endpoint returns.
- Only `simple-shuffle` routing.
- IPv4 only, for listening and for upstreams.

## Benchmarks

Measured on a 10-core Apple Silicon Mac (macOS 27.2.1) against a mock provider that streams 50
chunks 20 ms apart, with LiteLLM 1.115.1 given its best settings. `python3 bench/run.py` alternates
the targets inside each of 5 rounds and reports the median round. "Added" is the gateway's latency
minus the direct latency in the same round. Raw data: `docs/bench/`.

Quiet-machine run on 2026-12-26 (`docs/bench/quiet-20261226-180745.json`, 0.1.0 binary at `6de5106`,
4 reactors, load average 2.5 at start, 5 of 5 rounds kept, 0 thrown out):

| Test | bloodgate | LiteLLM 1.115.1 | Ratio |
|---|---|---|---|
| Non-streaming requests per second, 64 clients, master key | 79,316 | 197.2 (Python, 1 worker) | 402x |
| Same, virtual key with limits | 80,312 | 145.4 (Python, PostgreSQL) | 552x |
| `/v1/messages` non-streaming requests per second, 64 clients | 82,769 | 3,595 (Rust gateway) | 23.0x |
| Non-streaming requests per second to a TLS upstream, 64 clients | 76,570 | | |
| Added latency, 200 streams, p50 / p99 | 82 / 190 µs | Python failed requests in runs | |
| Added latency, 500 streams, p50 / p99 | 34 / -31 µs (331 µs total) | | |
| Added latency, 200 `/v1/messages` streams, p50 / p99 | 56 / 200 µs | 47 / 287 µs (Rust gateway) | |
| Added latency, 200 streams to a TLS upstream, p50 / p99 | 76 / 243 µs | | |
| 500 streams to a TLS upstream, total p50 / p99 | 72 / 269 µs | | |
| Peak memory, 200 streams | 15 MB | 909 MB (Python), 1,057 MB (Rust) | 61x / 70x less |
| CPU seconds per 1,000 streamed requests | 1.6 (chat), 1.2 (`/v1/messages`) | 15.1 (Python), 2.9 (Rust) | 9.4x / 2.4x less |
| Start to `/health` 200 | 2.17 ms p50 | 5.9 s (Python), 6.0 s (Rust), 10.7 s (PG) | 2,700x+ |
| Idle memory | 2.03 MB | 776 MB (Python), 1,007 MB (Rust) | 382x / 496x less |

Every bloodgate run had 0 failed requests. LiteLLM Python failed streaming requests in both this
run and earlier runs, so its streaming latency is not quoted; its streaming memory and CPU figures
come from those same runs. The Rust gateway adds slightly less at p50 on `/v1/messages` streams
(47 vs 56 µs); bloodgate adds less at p99 (200 vs 287 µs), uses 2.4x less CPU and 70x less RAM,
and serves 23x the non-streaming requests. Earlier runs (`gate0-20261226-032758.json` and the
busy-machine `final-20261226-044649.json`) remain in `docs/bench/`. Nothing has been measured on
Linux yet: `bench/linux/Dockerfile` and `bench/linux/modal_bench.py` are ready to run there, and
`bench/windows/run.ps1` on Windows.

## Tests

`tests/verify.sh` runs everything for one milestone and the ones before it:

```sh
bash tests/verify.sh refuse   # the compiler refuses 10 forbidden programs; symbol audit
bash tests/verify.sh m6       # everything: unit, split fuzzing, integration, SDKs, parity, soak, docs
```

| Suite | Command |
|---|---|
| Unit, golden translation, split and garbage fuzzing | `blood test core`, `blood test core --seeds 200` |
| Integration against a mock provider over real sockets | `python3 tests/itest.py` |
| Official OpenAI and Anthropic Python SDKs | `bench/.venv/bin/python tests/itest.py --sdk openai` (or `anthropic`) |
| Same requests through LiteLLM 1.115.1 and bloodgate | `bench/.venv/bin/python tests/parity.py` |
| 10 minutes of 200 streams with random disconnects | `python3 bench/run.py --soak` |
| Real providers: Ollama, and auth errors from OpenAI, Anthropic, Gemini | `bash tests/smoke.sh ollama`, `bash tests/smoke.sh reach` |

The SDK and parity tests need `bench/.venv` with `litellm[proxy]==1.115.1`, `openai`, and
`anthropic`. `tests/verify.sh` and `tests/refuse/` are frozen; their checksums are in
`docs/FROZEN.sha256`.

## More

- `SECURITY.md`: what the compiler proves, the gaps, TLS, and how to run it safely.
- `docs/GATE0.md`: the first full measurement, with every check's real output.
- `THIRD_PARTY.md`: the vendored TLS package and what was changed in it.
- `PLAN.md`: the engineering plan this was built from.
- `tools/release.sh`: builds a release with checksums, the build command, and the `nm -u` list.

## License

MIT. See `LICENSE`.
