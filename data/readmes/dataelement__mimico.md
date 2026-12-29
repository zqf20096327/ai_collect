<p align="center">
  <img src="web/art/avatar.svg" width="70" alt="">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="web/art/wordmark.svg" />
    <img src="docs/assets/wordmark-light.svg" width="210" alt="Mimico">
  </picture>
</p>

<h1 align="center">An Agent That Builds Itself.</h1>

<p align="center"><em>How far can an agent go if it can continuously rewrite itself?</em></p>

<p align="center"><strong>English</strong>&thinsp;·&thinsp;<a href="README.zh-CN.md">简体中文</a>&thinsp;·&thinsp;<a href="README.ja.md">日本語</a>&thinsp;·&thinsp;<a href="README.es.md">Español</a>&thinsp;·&thinsp;<a href="README.fr.md">Français</a></p>

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="docs/assets/flight.png" />
    <img src="docs/assets/two-ways.gif" width="100%" alt="Mimico can reach the flower on the other island by building wings to fly or a bridge to walk across." />
  </picture>
</p>

You pick the destination. Mimico finds a way across. Give this AI agent a goal and a few tools, and it can build new tools, rewrite its plugins, or create other agents to help. We use Mimico to explore recursive self-improvement (RSI). It can even build a dashboard so you can judge for yourself whether its changes helped.

[How we design Mimico](docs/design.md)

## Quick start

Use **Docker Compose** on a trusted host with Docker Engine 26+ and a recent Compose V2. The console needs access to the Docker socket. For continuous operation, use an always-on server. For local trials on macOS or Windows, use Docker Desktop with Linux containers. Only Linux x86-64 has been tested.

**DSH programs can send data to public HTTPS sites by default**, including after an upgrade. To disable [this access](docs/docker.md#network-access), set `MIMICO_NETWORK=offline` in `.env` before starting Compose. The model and host-configured tools remain available. Agent-created HTTPS tools require public mode.

Run this from the repository root.

```sh
docker compose up -d --build
```

Open [http://127.0.0.1:3000/](http://127.0.0.1:3000/) to connect a model and [give Mimico a goal](#give-mimico-a-goal). Compose loads onboarding, connections, and the search extension. The `web_search` tool starts disabled and no examples are preinstalled.

Use `docker compose stop` to stop Mimico and `docker compose up -d` to start it again. When Docker restarts, Mimico starts automatically unless you stopped it manually.

After updating the code, rebuild with `docker compose up -d --build`. For a manual install, run `python -m pip install -r requirements.txt` in the virtual environment and restart Mimico.

Compose stores encrypted connection settings in `data` and the master key in `keys`. Preserve both volumes and back them up separately. **Avoid `docker compose down -v`**, which deletes both. See [Docker setup and verification](docs/docker.md).

New instances run the lead agent and internal agents on the `sdk-minimal` profile of [DeepSeek Harness (DSH)](docs/dsh.md). Existing data directories keep their original runtime.

### Alternative setup on Linux with examples

Use a dedicated, non-root account on a Linux host with local Docker and unprivileged user namespaces enabled. Mimico has been tested with Python 3.12, Bubblewrap 0.12, `libseccomp.so.2`, `util-linux`, and the system Python 3. Some distributions ship older versions of Bubblewrap. Run the [sandbox check](docs/sandbox.md) below before starting the service. Native agents cannot start without isolation.

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python -c 'from mimico.sandbox import available; assert available()'
docker build -t mimico-harness:0.3.0rc2 harness
python -m mimico --examples
```

The Docker image pins SDK version 0.3.0rc2. The service needs access to the local Docker socket at `/var/run/docker.sock`. To try only the offline examples, skip the image build and use `MIMICO_HOME=.var/examples python -m mimico --profile native --examples` instead of the last command.

### Try an example without a model

Open the [local console](http://127.0.0.1:3000/). The interface defaults to English. Use the globe in the upper right to switch between English, 简体中文, 日本語, Español, and Français. Your browser remembers your choice.

The home screen shows a floating island. Hover over, click, or tap the grid in the upper right to open **More**. You can also press **Ctrl+K** or **⌘K**.

1. Choose **More → Examples**. Under **Home solar & storage**, click **Run example** to compare batteries with capacities of 0, 4, and 8 kWh.
2. Click the dashboard to open it in a new tab (`#board/<version>`). Adjust the battery capacity. See how much power the household buys from the grid in the evening and what it costs. Trying different values leaves the saved settings intact.
3. Choose **More → Recent activity → Replay**. Drag the timeline or step through the recorded actions and results. Replay never runs the commands again.

You can also try **Tech newsroom** to simulate publishing an article or **Portfolio replay** to compare allocations of stocks and bonds. Each has its own directory and keeps its data local. **Run example** runs an offline program without waking the lead agent or using an agent slot.

To let Mimico decide how to approach an example, [connect a model](#connect-a-model), choose **Set as goal**, and submit the goal. The lead agent sees the simulated tool description only while that goal is active. Omit `--examples` to start a new instance without examples. This leaves previously installed versions in place.

### Give Mimico a goal

Once a model is connected, click **Chat with Mimico** at the bottom of the home screen or click the character on the island. Select **New goal**, type your goal, and press **Enter** to submit. Use **Shift+Enter** for a new line.

**Images in chat.** Click the paperclip, paste a screenshot, or drag an image into the message box. You can send images alone in chat. A new goal also needs a text description. Only still PNG, JPEG, and WebP images are supported. Each message can include up to four images (8 MiB each, 12 MiB total).

Use a vision model with the lead agent or an internal agent. Mimico strips metadata, resizes large images, saves a copy in the instance database, and sends it to the configured model. Hide sensitive information before sending.

Chat shows a summary of current work and the next scheduled wake-up. Open **More → Schedule** (`#schedule`) to see which agents are working, when each will wake up in your local time, and why. The list marks automatic retries and groups paused schedules separately. Click the status in the upper left of the home screen to see details, pause work, or resume it.

To guide the work, switch to **Chat** or leave feedback on a specific step in a replay. On a dashboard, select text or a number and click **Quote in feedback**. You can edit the message before sending it. Mimico includes the dashboard name and version, shows delivery status, and displays the lead agent’s progress. When a new dashboard version is ready, you choose when to switch.

Click the wooden sign to see the island’s agents, tools, and dashboards. Click an agent to inspect its task and status. A workshop appears when a tool is published or an external API is connected. The observatory opens dashboards that Mimico builds. Examples and stopped agents stay off the island.

Mimico can initiate a conversation. The chat button lights up when you have an unread message. Mimico can also display a short note or a pixel animation it draws above its head. Open **More** to inspect the timeline, manage agents, and review memory and tools.

## Onboarding, web search, and connections

Compose loads these extensions automatically. For a manual Linux install, add the extensions you need to the launch command. Running `python -m mimico` alone loads none of them.

```sh
python -m mimico --extension integrations.welcome \
  --extension integrations.search --extension integrations.connections
```

[First steps](docs/first-steps.md) lets you choose a language before connecting a model. You can skip the walkthrough. The name-guessing game runs in an isolated instance. Afterwards, pick a goal card and edit the draft before submitting it. The cards cover e-commerce advertising, model optimization, industry monitoring, open source project maintenance, paper trading in US stocks, and growing an X account. Selecting a card only fills in the goal editor.

- Open **Settings → Connections** or click the key in chat to enter the model URL, model ID, API key, or credentials for search and tools. The dialog shows how keys are stored and lets you remove them. Mimico tests the connection on first use. Keep secrets out of goals and chat.
- When the lead agent creates an HTTPS tool, review the method and URL on its chat card. Enter new credentials in the separate form or choose an existing source. Approval allows repeated calls to that endpoint. Manage access in **Tools**.
- To reuse an API key or Bearer token, choose the original connection and select **Allow reuse** for each tool. The hostname and authentication headers must match. Service credentials are available only for `GET` requests explicitly allowed by the host. If you replace or revoke the original credentials, approve each dependent tool again.
- For [OAuth 2.0](docs/docker.md#oauth-20), copy the callback URL from the card to the provider’s app settings and sign in on their site. Mimico renews tokens on use when the provider issues a refresh token. Approve each additional operation separately.
- `web_search` supports keyless Mwmbl, self-hosted SearXNG and Brave Search or Tavily with your own key. Mwmbl is off by default. In **Connections**, turn on **Use Mwmbl** and select **Apply**. Selecting another provider leaves the current one active until you apply the change. Review the [usage, licensing, and privacy limits](docs/first-steps.md#联网搜索与凭据) before enabling search.

## Connect a model

### OpenAI-compatible Chat Completions

For coding and tasks that use several tools, choose a model that supports function calling and `parallel_tool_calls=false`. With `integrations.connections` enabled, open `/#connect/model` and enter the provider’s HTTPS base URL (for example, `https://your-provider.example/v1`), model ID, and API key. Mimico appends `/chat/completions`. Re-enter the key when changing the URL or model ID. Under **Advanced model settings**, set the context window and maximum output to match your provider. Defaults are 128,000 and 4,096 tokens. Changes apply on the next wake.

To manage the connection on the host, inject `OPENAI_API_KEY` through your secret manager and set the following environment variables. The console cannot override a host-managed connection.

```sh
export OPENAI_BASE_URL=https://your-provider.example/v1
export MIMICO_MODEL=your-model-id
python -m mimico
```

### Local Qwen3

For a local test without an API key, install Node.js 22 or later, npm, and a compatible prebuilt `node-llama-cpp` package. Download [Qwen3-1.7B GGUF](https://huggingface.co/Qwen/Qwen3-1.7B-GGUF) separately. The repository does not include model weights. The tested setup used Q8_0 and Node.js 24.

```sh
npm ci --prefix local
MIMICO_HOME=.var/qwen python -m mimico --gguf /path/to/qwen.gguf --label 'Qwen3 · 1.7B' --examples
```

In chat, ask “Use the bash tool to run pwd.” Open the tool result in the timeline and check that it reports `/work`. The local process handles one request at a time, uses Qwen3’s native tool format, and limits output to 256 tokens. Cold starts and long inputs can be slow, and small models may choose the wrong tool. For complex plugin changes and delegation, use a stronger coding model. Model calls and external actions may incur charges.

## Call tools from Python

With `from mimico import tools`, a Python program can discover authorized tools, call them, use each result to decide what to do next, and return a summary to the model. The lead agent and internal agents can publish these programs as reusable tools. See [Combining tools in Python](docs/program-tools.md).

## One lead agent per instance

- **Goals and feedback.** One lead agent can work across multiple domains. Send feedback from a dashboard, the timeline, or chat. A message wakes a sleeping agent. During a run, Mimico checks for feedback before and after model requests. New feedback takes precedence over a pending decision. Messages remain queued during a manual pause. Feedback cannot undo actions already taken.
- **Editable plugins.** Agents can write Cordis plugins in their own workspaces. DSH loads them on the next wake-up and can roll back if initialization fails. Find the plugin and configuration controls in advanced settings. See [Runtime and recovery](docs/dsh.md).
- **Context.** [Live Context](plugins/live-context/README.md) lets an agent edit the history DSH sends to the model on its next request. Mimico preserves the original events, human goals, and action results separately.
- **Other agents.** Each internal agent has its own DSH session and workspace. [Codex and Claude Code](docs/connectors.md) connect from external devices. If a device stops sending heartbeats, Mimico marks the outcome as unknown so you can check it before repeating work elsewhere.
- **Compatibility.** Existing Native instances and local GGUF models use the [Python runtime and templates](docs/extend.md). The isolated name-guessing game also uses this runtime. Bundled examples follow [independent offline workflows](docs/extend.md#示例库). The optional legacy [DSH worker](docs/harness.md) has its own configuration.
- **Tools and access.** The lead agent decides when to build or share tools. You approve each authenticated HTTPS operation. Limit permissions, set usage caps and use idempotency keys for external actions.

## Deployment

Compose publishes the console port on the host’s loopback interface by default. The console gives one trusted administrator access to code execution, history, and connected services. Before allowing remote access, put authentication and TLS in front of the console and protect worker routes separately as described in the [device guide](docs/connectors.md). Never expose the service port directly. Use a dedicated Linux account or virtual machine and limit disk, CPU, and memory usage for workspaces.

| Variable | Default | Purpose |
| --- | --- | --- |
| `MIMICO_HOME` | `.var/`, `/data` in Compose | Stores SQLite, workspaces, app data, and optional `environment.json`. Run one process per directory. |
| `MIMICO_VAULT_KEY_FILE` | Unset, `/keys/master` in Compose | For manual installs, point to a private 32-byte key file outside `MIMICO_HOME` to enable encrypted storage. Otherwise keys entered in the console stay in memory until restart. |
| `MIMICO_TEMPLATE` | `default` | Used only when initializing a Native instance. |
| `MIMICO_MAX_AGENTS` | 16 | Maximum number of agents that have not stopped, including the lead agent. |
| `MIMICO_TURNS` | 12 | Maximum successful model calls per DSH wake-up. The legacy runtime uses this as its loop budget. |
| `MIMICO_IDLE_SECONDS` | 0 | Set to at least 60 for periodic checks when the lead agent has active goals and no scheduled wake-up. |
| `MIMICO_GGUF` | Unset | Path to local Qwen3 weights. Takes precedence over the remote model. |

App source code, messages, and logs may contain sensitive business data. Stop the service, back up the entire data directory, and keep a separate backup of the master key if encryption is enabled. Rolling back code keeps current app data. After an unexpected restart, DSH can automatically resume a run that was waiting for a model response. If the outcome of an external action is uncertain, verify it before resuming.

[Verification and limitations](docs/verification.md) · [Sandboxing](docs/sandbox.md) · [External devices](docs/connectors.md) · [DeepSeek Harness](docs/dsh.md)

Mimico’s Live Context, context budgeting, media handling, and model transport code are adapted from the internal project [dataelement/CSI-brain](https://github.com/dataelement/CSI-brain/tree/b7ddd4e0b64e4208c7bc4208f6bbf16b3fa7a794).
