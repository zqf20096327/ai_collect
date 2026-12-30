# splitnet

[![CI](https://github.com/RaccedAI/splitnet-core/actions/workflows/ci.yml/badge.svg)](https://github.com/RaccedAI/splitnet-core/actions/workflows/ci.yml)

This is an alpha. Commands, protocols and on-disk layout may change.

## Table of contents

- [Summary](#summary)
- [Quick start](#quick-start)
- [Supported models and platforms](#supported-models-and-platforms)
- [Network overview](#network-overview)
- [Network setup guide](#network-setup-guide)
- [Public hosting](#public-hosting)
- [Protocol docs](#protocol-docs)
- [Contributing](#contributing)
- [License](#license)

## Summary

[splitnet](https://splitnet.org/) runs one language model across public community network or computers  
you own and trust. Your laptop and desktop can each run a slice of a model  
too large for either machine alone. You chat with the whole model in a  
browser or through an OpenAI-compatible API.

## Quick start

On a Mac, install [Homebrew](https://brew.sh/).

For the optional web UI, install [Node.js](https://nodejs.org/en/download) 26+ and choose yarn.

Try the system on one machine first. This downloads about 600 MB from
Hugging Face and runs three slices of Qwen3.5-0.8B on one GPU.

Clone the repository, then work from its root:

```bash
git clone https://github.com/RaccedAI/splitnet-core.git
cd splitnet-core
```

You need Go 1.27 or later, a C compiler, `curl`, `pkg-config` and `ggml`
with GPU support. For the optional web UI, use Node.js 26+ with yarn.

- **Apple silicon (Metal):** `brew install go pkg-config ggml`
- **Linux (NVIDIA):** install `cmake` and `pkg-config`, then build and install
[ggml](https://github.com/ggml-org/ggml) with `-DGGML_CUDA=ON`.

Check that `pkg-config --modversion ggml` prints a version (tested with
1.2.0). Without `ggml`, you can share model files but can't run the model.

From the repository root, download the weights and tokenizer into the same
directory. By default, `run.sh` binds the server, bridge and consumer links
to `127.0.0.1`.

```bash
./build.sh
model=models/Qwen3.5-0.8B-Q4_K_M
bin/pull -out "$model" bartowski/Qwen_Qwen3.5-0.8B-GGUF \
  Qwen_Qwen3.5-0.8B-Q4_K_M.gguf
bin/pull -out "$model" Qwen/Qwen3.5-0.8B \
  config.json tokenizer.json tokenizer_config.json chat_template.jinja
./run.sh "$model" 3
```

When you see `up:`, open [Chat](http://127.0.0.1:8080/) if you built the
web UI, or send a prompt from another terminal:

```bash
curl http://127.0.0.1:8080/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"messages":[{"role":"user","content":"Why is the sky blue?"}]}'
```

Press `Ctrl+C` in the first terminal to stop the network.

## Supported models and platforms

The engine runs these GGUF models:

- Qwen3.5-0.8B (`qwen35`)
- Qwen4-35B-A3B (`qwen4exp`)
- Qwen3.8-Flash-Next (`qwen4exp`)

Supported hosts:

- Apple silicon with Metal
- Linux with an NVIDIA GPU and CUDA
- Any of those machines without ggml, as a file seeder only

## Network overview

The **server** turns your prompt into tokens and asks the **bridge** to
find a path through all the model's layers. Each **consumer** on that path
runs its slice on a GPU. In this example, the model spans three machines:

```mermaid
flowchart TB
    subgraph A["Machine A"]
        client["Browser or<br/>API client"] <-->|HTTP| server["Server :8080"]
        bridge["Bridge :7100"] <-->|RPC| server
        bridge -->|Prompt tokens| first["Consumer 1<br/>First layers"]
    end
    middle["Machine B: Consumer 2<br/>Middle layers"]
    last["Machine C: Consumer 3<br/>Last layers"]

    first -.->|P2P: hidden states| middle
    middle -.->|P2P: hidden states| last
    last -.->|P2P: next token| first
    last -->|Next token| bridge
```

The dotted arrows show direct peer-to-peer (P2P) links over UDP. B can
send its intermediate results (hidden states) to C without going through
A. The bridge relays data when a direct link can't carry it.

C picks the next token and sends it through the bridge to the server for
display. If generation continues, C also sends that token back to the
first consumer on A for the next round.

## Network setup guide

### 1. Pull a slice of Qwen4-35B-A3B on each machine

On **A**, the machine from the [quick start](#quick-start), pull the first
20 layers and the server's configuration, tokenizer and chat template.
Pass the same `-rev` on every machine, for both the GGUF repo and the
tokenizer repo, so a Hub update cannot mix commits in one deployment.
After the first pull, copy the commit it prints.

```bash
bin/pull -rev main -layers 1/2 -out chunks/chunk1 ggml-org/Qwen4-35B-A3B-GGUF \
  'Qwen4-35B-A3B-Q2_K-*.gguf'
bin/pull -rev main -out chunks/chunk1 Qwen/Qwen4-35B-A3B \
  config.json generation_config.json \
  tokenizer-compat/tokenizer.json tokenizer-compat/chat_template.jinja
```

On **B**, build the tools with `./build.sh` using the same prerequisites
as above, then pull the last 20 layers with that same `-rev`:

```bash
bin/pull -rev main -layers 2/2 -out chunks/chunk2 ggml-org/Qwen4-35B-A3B-GGUF \
  'Qwen4-35B-A3B-Q2_K-*.gguf'
```

### 2. Start the bridge, server and first consumer on A

Run each command in a separate
terminal as the same user. The bridge automatically admits processes
that share its local key.

- `bin/bridge`
- `bin/server -model chunks/chunk1 -listen 127.0.0.1:8080 -ui web/dist`
- `bin/consumer -model chunks/chunk1`

The API stays local to A. Allow B to reach A on TCP port 7100. UDP on the
same port helps consumers connect directly. If they can't, the bridge
relays their data.

### 3. Connect the second consumer from B

Replace `192.168.1.10` with A's address on your local network:

```bash
bin/consumer -model chunks/chunk2 -bridge 192.168.1.10:7100
```

On A, open [Connect](http://127.0.0.1:8080/#/connect) and enter the token
from `~/.splitmesh/admin_token`. Check that the pending `consumer` key
matches the public key printed on B, then click **Approve**.

Without the web UI, append the `roles=consumer ...` line printed on B to
`~/.splitmesh/authorized_keys` on A instead. B retries automatically.

### 4. Check the network

On A, run `curl http://127.0.0.1:8080/health`. If the status is
`pipeline_incomplete`, `split.missing` lists the layers no consumer hosts.

When the status is `ok`, send the [quick start](#quick-start) prompt again.
If you send it in **Chat**, switch to **Network** to see which machine ran
each slice and how long it took.

## Public hosting

Keep `bin/server` on its default `127.0.0.1:8080` and expose only a reverse
proxy. Terminate TLS there (HTTPS and WSS), authenticate clients and apply
per-client rate limits to both HTTP and [WebSocket generation](docs/PROTOCOL-SERVER.md#public-hosting).
The admin token does not protect generation. `-max-concurrent` limits work
across the whole server, not requests per client.

## Protocol docs

- [Server](docs/PROTOCOL-SERVER.md): chat, streaming and network management.
- [Bridge](docs/PROTOCOL-BRIDGE.md): access, routing and peer bridges.
- [Consumer](docs/PROTOCOL-CONSUMER.md): model slices, direct links and sessions.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) to build, test and open a pull request,
and [SECURITY.md](SECURITY.md) to report a vulnerability. File other bugs at
[GitHub Issues](https://github.com/RaccedAI/splitnet-core/issues) with the
output of `bin/server -version`, the model, the platform and the logs.

## License

Copyright © 2026 RaccedAI

Splitnet Core is licensed under the
[GNU Affero General Public License, version 3 only](LICENSE) (`AGPL-3.0-only`).
Model weights are subject to their own licenses.
