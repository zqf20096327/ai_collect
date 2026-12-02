# Mojoflow

An agent-native application framework for [Mojo](https://mojolang.org).

Write a tool once as a typed Mojo function. Mojoflow serves it to agents over the Model Context Protocol (MCP), lets your own agents call it, and exposes it as a plain HTTP endpoint. Around that it gives you LLM clients, an agent loop, and flows that record every run.

Mojoflow is built on [flare](https://github.com/ehsanmok/flare), which provides the HTTP server, router, middleware, TLS and HTTP client. Mojoflow adds the agent layer on top and does not re-implement any of that.

**Status:** 0.4.0, early. Runs on Mojo 1.2. Developed and tested on Linux x86-64.

## What it looks like

```mojo
from flare.prelude import *
from flare.http import ok_json_value
from json import Value

from mojoflow.ai import Agent, LLMClient, Toolbox
from mojoflow.mcp import McpServer
from mojoflow.web import health, json_error


@fieldwise_init
struct WordCountArgs(Copyable, Movable):
    var text: String


def word_count(args: WordCountArgs) raises -> Value:
    var out = Value.object()
    out.set("words", Value(len(args.text.split())))
    return out^


def build_tools() raises -> Toolbox:
    var tools = Toolbox()
    # The JSON Schema comes from the struct; arguments are validated
    # and decoded before word_count runs.
    tools.add_typed[WordCountArgs, word_count](
        "word_count", "Count the words in a piece of text."
    )
    return tools^


def chat(req: Request) raises -> Response:
    var body = req.json()
    if not body.is_object() or "message" not in body:
        return json_error("send a JSON object with a 'message' field", 400)
    var agent = Agent(LLMClient.from_env(), build_tools())
    var result = agent.run(body["message"].string_or(""))
    var out = Value.object()
    out.set("output", Value(result.output))
    out.set("stop_reason", Value(result.stop_reason))
    return ok_json_value(out)


def main() raises:
    var router = Router()
    router.get("/health", health)
    router.post("/chat", chat)                                        # your agent
    router.post("/mcp", McpServer("demo", "0.1.0", build_tools()))    # the same tools, for any MCP client
    HttpServer.bind(SocketAddr.localhost(8080)).serve(router^)
```

This is the `agent` project template. `mojoflow new` generates it with tests.

## Quick start

You need [pixi](https://pixi.sh). It installs Mojo and everything else.

```bash
git clone https://github.com/Lyvena/Mojoflow.git
cd Mojoflow
pixi run test             # 47 checks, including end-to-end runs over real sockets
pixi run example-flow     # a flow with a retry, a failure and a skipped step
pixi run example-tools    # a BM25 reranker served over REST and MCP on :8080
```

Try the agent loop without an API key, against the built-in scripted model:

```bash
MOJOFLOW_MOCK=1 pixi run example-agent 'CALL word_count {"text": "to be or not to be"}'
```

With a real model:

```bash
export ANTHROPIC_API_KEY=...
pixi run example-agent "How many words are in 'to be or not to be'?"
```

Start your own project:

```bash
pixi run mojoflow new ../my-agent --template agent    # or: --template api
cd ../my-agent
pixi run test
pixi run dev        # serves on http://127.0.0.1:8080
pixi run build      # compiles a native binary
```

The first `pixi run` in a new project builds flare from source, which takes a few minutes.

## What is in the box

| Module | What it gives you |
|---|---|
| `mojoflow.ai` | `Toolbox` with typed tools and schema validation; `LLMClient` for Anthropic, OpenAI, a local `max serve`, or any OpenAI-compatible endpoint; text streaming; embeddings; `Agent` with a tool loop, full message history and a turn limit; `PromptTemplate`. |
| `mojoflow.mcp` | `McpServer`, a flare handler that serves a toolbox over MCP (Streamable HTTP). `McpClient` to call other MCP servers. An agent can use local and remote tools together. |
| `mojoflow.flow` | `Flow`: steps with dependencies and retries. Every run returns a record of what each step did. `RunStore` appends runs to a JSON-lines file and `RunLog` serves them over HTTP. |
| `mojoflow.web` | JSON responses with any status, a health route, HTML that is escaped by construction, and `stream_llm_response` to relay a model's reply to a browser as server-sent events. |
| `mojoflow.testing` | `MockLLM`, a scripted OpenAI-compatible model for tests and offline work. |
| `mojoflow.cli` | `mojoflow new`, the project scaffolder. |

Routing, middleware (CORS, logging, request IDs, auth), sessions, static files, WebSocket and TLS are flare's. Use them directly: `from flare.prelude import *`.

## Models

```mojo
var claude = LLMClient.anthropic()                        # ANTHROPIC_API_KEY, claude-opus-5-5
var gpt    = LLMClient.openai("<model>")                  # OPENAI_API_KEY
var local  = LLMClient.max("<model served by max serve>") # http://localhost:8000/v1
var other  = LLMClient.compatible("http://host:11434/v1", "<model>")
var picked = LLMClient.from_env()                         # MOJOFLOW_LLM_PROVIDER / _MODEL / _BASE_URL
```

All of them go through the same `chat`, `complete`, `stream` and (except Anthropic) `embed` calls. Requests are made from Mojo over flare's client; there is no Python in the path.

## Flows

```mojo
var flow = Flow("process-order")
flow.step("validate", validate)
flow.step("charge", charge, depends_on=["validate"], max_attempts=3)
flow.step("send_receipt", send_receipt, depends_on=["charge"])

var run = flow.run(loads('{"quantity": 3, "unit_cents": 1250}'), "api")
RunStore("runs.jsonl").append(run)
```

A step that keeps failing does not stop the flow. Steps that depend on it are skipped, unrelated steps still run, and the run is marked `partial` with the error recorded. Nothing fails silently.

## Where it fits

Mojo earns its place when heavy computation sits right behind a request. Mojoflow is for putting that computation in front of agents and applications:

- **Search and retrieval:** reranking, scoring and filtering as tools (see `examples/tool_server`).
- **Scientific and genomic pipelines** exposed as APIs or agent tools.
- **Pricing, risk and simulation** endpoints that an agent calls for numbers it must not guess.
- **Imaging, geospatial and signal processing** behind a tool interface.
- **Single-binary services** for edge and on-premise deployments.

It is a poor fit for an ordinary database-backed web application. We know of no maintained Postgres driver for Mojo, and Mojoflow has no ORM, migrations or user accounts.

More detail: [docs/use-cases.md](docs/use-cases.md).

## Limits you should know about

- **Mojo has no stable async.** flare serves requests on a thread-per-core reactor. A handler that calls a model blocks its worker until the model answers, so run several workers (`serve(router^, num_workers=4)`) for agent endpoints.
- **Tool and step functions cannot capture state.** Mojo has no trait objects yet, so they are plain functions. Read configuration from the environment or a file inside the function.
- **MCP support is tools only,** stateless, one JSON response per request. No resources, prompts, sampling or server-initiated messages.
- **Streaming is text only.** Use `chat` when you need tool calls.
- **The run log is a file.** There is no scheduler, no resume of a half-finished run after a crash, and no locking across processes.
- **flare is pinned to v0.13.1** and is maintained by one person. Mojoflow works around one flare bug (streaming POSTs drop the request body) in `mojoflow/ai/stream_http.mojo`.
- **Only Linux x86-64 is tested.**

## Documentation

- [docs/guide.md](docs/guide.md): tools, models, agents, MCP, flows, web helpers, testing.
- [docs/use-cases.md](docs/use-cases.md): where Mojoflow is and is not a good choice.
- [docs/design.md](docs/design.md): why it is built this way.
- [CONTRIBUTING.md](CONTRIBUTING.md)

## Repository layout

```
mojoflow/     the framework
examples/     tool_server, agent, flow
tests/        pixi run test
docs/         guides
audos-workspace-823188/   the Audos workspace for the Mojoflow site (not part of the framework)
```

`AUDOS.md` and the `audos-workspace-823188/` folder belong to the Audos workspace that is synced with this repository. Audos regenerates `AUDOS.md` on each push from its side and may also rewrite this README; if that happens, the same content is in [docs/guide.md](docs/guide.md).

## License

Apache-2.0. See [LICENSE](LICENSE).
