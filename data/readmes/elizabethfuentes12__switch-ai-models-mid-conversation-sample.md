# Switch Models Mid-Conversation Without Losing Context: Strands Agents

Switching an AI agent from one model provider to another usually means a new session and a lost conversation. This sample runs one [Strands Agents](https://strandsagents.com/?trk=87c4c426-cddf-4799-a299-273337552ad8&sc_channel=el) harness agent whose `ModelRouter` takes the model you pick on every turn, so every model answers the same conversation. It tests OpenAI, Anthropic, Amazon Bedrock and Ollama, and takes any other [provider Strands supports](https://strandsagents.com/docs/user-guide/sdk/model-providers/?trk=87c4c426-cddf-4799-a299-273337552ad8&sc_channel=el), such as Gemini or Mistral through LiteLLM, as one line in the model allowlist ([how](01-agent/README.md#can-i-add-another-model-provider)).

The agent is open source. It runs on a laptop, or as one container image (FastAPI, the agent and Ollama) on the container infrastructure you choose; this repository deploys that image to AWS Lambda MicroVMs with OpenTofu, and other platforms are untested. AWS CDK deploys it to AWS Lambda or to Amazon Bedrock AgentCore Runtime, two separate options.

> This is a demo, not a production product.

The default `coding` pack makes it a coding assistant. To build another agent, add `@tool` files, `SKILL.md` skills or MCP servers to a pack: [How do I add a tool, a skill or an MCP server?](#how-do-i-add-a-tool-a-skill-or-an-mcp-server)

## Projects

| Project | What it is | Stack |
|---|---|---|
| [01-agent](./01-agent/) | The agent: model registry and router, three modes, the pack (tools, skills, MCP servers), sessions per user, the request contract, tests | ![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white) ![Strands Agents](https://img.shields.io/badge/Strands_Agents-harness-006E34) |
| [02-web](./02-web/) | Static web UI with no build step: chat, model picker, switch divider, response time, tokens and cost per model, a page that compares models on the same prompts, sign-in with Amazon Cognito | ![JavaScript](https://img.shields.io/badge/JavaScript-no_build-F7DF1E?logo=javascript&logoColor=black) ![Amazon Cognito](https://img.shields.io/badge/Amazon_Cognito-OIDC-DD344C) |
| [03-open-source](./03-open-source/) | Open-source stack: FastAPI, the agent and Ollama in one container image for a laptop or your own container platform; deployed here with OpenTofu to AWS Lambda MicroVMs (one per user) | ![OpenTofu](https://img.shields.io/badge/OpenTofu-IaC-FFDA18?logo=opentofu&logoColor=black) ![Ollama](https://img.shields.io/badge/Ollama-open_weights-000000?logo=ollama) ![AWS Lambda MicroVMs](https://img.shields.io/badge/AWS_Lambda-MicroVMs-ED7100) |
| [04-aws/02-lambda](./04-aws/02-lambda/) | AWS option 1 with AWS CDK (Cloud Development Kit): the agent in AWS Lambda behind Amazon API Gateway | ![AWS CDK](https://img.shields.io/badge/AWS_CDK-Python-FF9900) ![AWS Lambda](https://img.shields.io/badge/AWS_Lambda-ED7100) |
| [04-aws/03-agentcore](./04-aws/03-agentcore/) | AWS option 2 with AWS CDK: the agent in Amazon Bedrock AgentCore Runtime, each turn inside Strands Box. Both options share the sign-in and UI stack [04-aws/01-base](./04-aws/01-base/) and the tool gateway [04-aws/04-gateway](./04-aws/04-gateway/) | ![AWS CDK](https://img.shields.io/badge/AWS_CDK-Python-FF9900) ![AgentCore](https://img.shields.io/badge/Amazon_Bedrock-AgentCore-01A88D) |
| [05-evals](./05-evals/) | Experiments with the Strands Evals SDK: context after a model switch, tools per mode, tokens per mode | ![Strands Evals](https://img.shields.io/badge/Strands-Evals_SDK-545B64) |

![One Strands agent reached from a browser through a laptop FastAPI server, AWS Lambda MicroVMs, AWS Lambda or AgentCore Runtime. It calls OpenAI, Anthropic, Amazon Bedrock, Ollama and LiteLLM providers, stores each user's conversation, and reaches its tools through agentgateway or AgentCore Gateway, which connect to the MCP servers and the pack's tool functions](images/architecture.png)

## What are the three modes?

Each mode is a different agent, built from the same pack (instructions, tools, skills and Model Context Protocol (MCP) servers). You pick the mode when a conversation starts; the model can change on every turn inside it.

- **Toolbox agent.** A Strands Agents harness agent with a fixed set of tools: the pack's `@tool` functions (in the coding pack, `check_python_syntax`) and the pack's MCP servers. It has no skills and no way to write or run code, so the model can only call the tools it was given. It cannot add a tool. Use it when you know ahead of time what the agent may do.

  ![Toolbox agent: create_harness with the harness system prompt and 10 fixed tools: check_python_syntax, 7 MCP tools, retrieve_context and manage_background_task. It cannot create tools or run code.](./images/modes/toolbox.png)
- **Builder agent.** A harness agent without the pack's tools. It gets the pack's skills (`SKILL.md` files it loads when a task needs one) and makes what it needs as code. It writes Python that runs in an isolated interpreter with no files, network or environment (`programmatic_tool_caller`), to compute or to chain the MCP tools in one step. Inside Strands Box, a sandbox with a policy for files, shell and network, it also writes files and runs them with `shell`, for example a test it wrote. Use it when the agent should solve the task by writing and running its own code.

  ![Builder agent: create_harness with the harness system prompt, 7 skills loaded with the skills tool, 7 MCP tools, programmatic_tool_caller, retrieve_context and manage_background_task (11 tools), plus read, write, edit and shell inside Strands Box.](./images/modes/builder.png)
- **SDK agent.** A bare `strands.Agent`, without the harness, with the same fixed tools as the toolbox agent. It has no harness system prompt and none of the harness's own tools. Use it to see what the harness adds to the same tools and models.

  ![SDK agent: a bare strands.Agent with no harness system prompt and no harness tools, only check_python_syntax and 7 MCP tools (8 tools).](./images/modes/sdk.png)

| | Toolbox | Builder | SDK |
|---|---|---|---|
| Built with | `create_harness`, `tools=` the pack's tools | `create_harness`, `skills=` the pack's skills | `strands.Agent` |
| Tools | fixed: pack tools + MCP servers | MCP servers + code it writes; `read`, `write`, `edit`, `shell` only inside Strands Box | fixed: pack tools + MCP servers |
| Skills | no | yes, loaded on demand | no |
| Writes and runs code | no | yes | no |
| Harness system prompt and built-in tools | yes | yes | no |
| Tools the model sees with the coding pack | 10: `check_python_syntax`, the 7 MCP tools (next table), and the harness's `retrieve_context` and `manage_background_task` | 11: the 7 MCP tools, `skills`, `programmatic_tool_caller`, `retrieve_context`, `manage_background_task` (plus `read`, `write`, `edit`, `shell` inside Strands Box) | 8: `check_python_syntax` and the 7 MCP tools |

### How much code does each agent take?

One call each. The three agents share the model router, the pack's instructions and its MCP servers, and differ only in what they are given. A simplified version; `01-agent/model_swap/agent.py` adds sessions, memory and a few options:

```python
from strands import Agent
from strands.tools.loader import load_tools_from_file_path
from strands.tools.mcp import MCPClient
from strands_harness import create_harness

from model_swap.registry import build_router

pack = "01-agent/packs/coding"
router = build_router()  # one ModelRouter over the allowlisted models that have a credential
instructions = open(f"{pack}/instructions.md").read()
tools = load_tools_from_file_path(f"{pack}/tools/code.py")  # check_python_syntax
mcp = f"{pack}/mcp.json"

toolbox = create_harness(
    model=router, instructions=instructions, tools=tools, mcp_servers=mcp, builtin_tools=[], skills=False
)
builder = create_harness(
    model=router,
    instructions=instructions,
    mcp_servers=mcp,
    builtin_tools=["programmatic_tool_caller"],
    skills=f"{pack}/skills",
)
sdk = Agent(model=router, system_prompt=instructions, tools=[*tools, *MCPClient.load_servers(mcp)])

# One conversation, two models: the second model answers from the first one's turn.
toolbox(
    "Is this valid Python? def avg(xs): return sum(xs) / len(xs",
    invocation_state={"model_spec": "openai/gpt-6-luna"},
)
toolbox("Fix it in one line.", invocation_state={"model_spec": "anthropic/claude-haiku-5-5"})
```

`build_router()` returns a Strands `ModelRouter` whose strategy serves the model named in `invocation_state["model_spec"]` ([01-agent](01-agent/README.md#how-does-the-model-switch-work)). Everything else is the documented Strands API: [`create_harness`](https://strandsagents.com/docs/user-guide/harness/reference/configuration/?trk=87c4c426-cddf-4799-a299-273337552ad8&sc_channel=el), [`Agent`](https://strandsagents.com/docs/user-guide/sdk/quickstart/python/?trk=87c4c426-cddf-4799-a299-273337552ad8&sc_channel=el) and [`MCPClient.load_servers`](https://strandsagents.com/docs/user-guide/sdk/tools/mcp-tools/?trk=87c4c426-cddf-4799-a299-273337552ad8&sc_channel=el).

### What tools, skills and MCP servers does the coding agent have?

The default `coding` pack gives the agent:

| Kind | What | Modes |
|---|---|---|
| Pack tool (`@tool`) | `check_python_syntax`: parses Python without running it and reports the first syntax error | toolbox, SDK |
| Skills (`SKILL.md`) | `code-review`, `commit-message`, `debug-error`, `python`, `rust`, `typescript`, `write-tests`, loaded when a task needs one | builder |
| MCP server: AWS Knowledge (`https://knowledge-mcp.global.api.aws`) | search and read the AWS documentation (2 of its tools) | all three |
| MCP server: DeepWiki (`https://mcp.deepwiki.com/mcp`) | ask about and read the wiki of a public GitHub repository (3 tools) | all three |
| MCP server: Context7 (`https://mcp.context7.com/mcp`) | find a library and query its current documentation (2 tools) | all three |

The three MCP servers are remote, public and need no credential; they receive the questions the agent sends them. `AGENT_MCP=off` turns all of them off.

### Where do the tools come from in each deployment?

On a laptop the agent loads the pack's tools and MCP servers itself. In every deployment the agent loads none of them (`AGENT_PACK_TOOLS=off`) and gets all its tools from one gateway, so a tool or an MCP server is added in one place and the agent image does not change.

| Deployment | Gateway | The pack tool runs as | Tool names the model sees |
|---|---|---|---|
| Laptop (default) | none | a function in the agent process | `check_python_syntax`, `aws_knowledge_aws___search_documentation`, ... |
| Laptop with agentgateway | [agentgateway](https://agentgateway.dev/docs/standalone/latest/) on `127.0.0.1` | an MCP server agentgateway starts (`pack_server.py`) | `tools_pack_check_python_syntax`, `tools_awsdocs_aws___search_documentation`, ... |
| AWS Lambda MicroVMs | agentgateway in one shared tools MicroVM | the same MCP server, in the tools MicroVM | as above |
| AWS Lambda, AgentCore Runtime | [Amazon Bedrock AgentCore Gateway](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html?trk=87c4c426-cddf-4799-a299-273337552ad8&sc_channel=el) | a Lambda function (a gateway Lambda target) | `gateway_codecheck___check_python_syntax`, `gateway_awsdocs___aws___search_documentation`, ... |

The names differ, so a skill must not hardcode a tool name. Details: [03-open-source](03-open-source/README.md#how-do-the-tools-reach-the-agent) and [04-aws/04-gateway](04-aws/04-gateway/README.md#how-does-the-gateway-work).

### How do I add a tool, a skill or an MCP server?

With files only, no change to the agent code. The next new conversation gets the change.

| To add | Do this |
|---|---|
| A tool | A `.py` file in the pack's `tools/` with a `@tool` function: type hints and a docstring are what the model reads |
| A skill | A folder in the pack's `skills/` with a `SKILL.md` (`name` and `description` in the frontmatter) |
| An MCP server, connected by the agent | An entry in the pack's `mcp.json` (standard `mcpServers` format: `url`, optional `headers` or OAuth `auth`) |
| A tool or an MCP server, through agentgateway (laptop, MicroVMs) | A `@tool` file in the pack's `tools/`, or a target in `03-open-source/gateway/config.yaml`; on MicroVMs, then `deploy-microvm.sh` ([how](03-open-source/README.md#how-do-i-add-a-tool-or-an-mcp-server)) |
| A tool or an MCP server, through AgentCore Gateway (Lambda, AgentCore) | A Lambda target or an MCP-server target in `04-aws/04-gateway`, then `cdk deploy` ([tool](04-aws/04-gateway/README.md#how-do-i-add-a-tool-a-lambda-target), [MCP server](04-aws/04-gateway/README.md#how-do-i-add-an-mcp-server-a-target)) |

Pack layout and rules: [01-agent](01-agent/README.md#how-do-i-add-a-tool-a-skill-or-an-mcp-server-without-changing-code). A new pack is a copy of a pack folder named by `AGENT_PACK_DIR`; `01-agent/packs/travel` is a second example.

### How many tokens does each mode use?

Every model call carries the system prompt and the definition of every tool the agent has, so the mode sets a fixed part of the input. These numbers are approximate: one new conversation per run, one question ("In one sentence: what does Python's enumerate() return?"), the coding pack with its three MCP servers on, median of three runs.

| Mode | System prompt (characters) | Tools (see the table above) | Input tokens, GPT-6 Luna | Input tokens, Claude Haiku 5.5 |
|---|---|---|---|---|
| SDK | 1,136 | 8 | about 5,300 | about 5,100 |
| Toolbox | 2,803 | 10 | about 7,100 | about 6,800 |
| Builder | 2,803 | 11 | about 9,300 | about 8,500 |

Most of the input is tool definitions: the seven tools of the three MCP servers add about 4,900 input tokens in every mode (with `AGENT_MCP=off`, SDK mode sends about 350). The harness adds about 1,700 input tokens (its system prompt and two built-in tools), and builder about 2,000 more (the skill list and `programmatic_tool_caller`). Output tokens depend on the model and the question, not the mode. A builder task that writes and runs code makes more model calls, so its total grows with the task. Run `05-evals/mode_tokens.py` to measure with your own models.

## What does a model switch look like?

Each GIF is one real conversation in the web UI. The divider shows how many messages the new model receives; the side panel shows time, tokens and cost per model.

![The side panel of the web UI lists the tools and skills the model sees as the mode changes from toolbox to builder to SDK](./images/demo/demo-tour.gif)

**A hosted model starts, an open-weights model finishes.** On the Lambda MicroVMs deployment, GPT-6 Luna reviews a Python helper, then Qwen3 4B in Ollama, inside the same MicroVM, says what was wrong with it. The switch keeps the 6 earlier messages.

![MicroVM deployment: GPT-6 Luna reviews a Python helper, the page switches to Qwen3 4B in Ollama with 6 messages kept, and Qwen3 answers that the closing parenthesis was missing in the len() call](./images/demo/demo-ollama.gif)

**Toolbox.** GPT-6 Luna checks a Python helper with the `check_python_syntax` tool. Claude Haiku fixes it so an empty list returns 0.0 and adds a pytest test. gpt-oss-120b on Amazon Bedrock recalls what was wrong with the first version.

![Toolbox mode: GPT-6 Luna, then Claude Haiku, then gpt-oss-120b answer turns of one conversation about a Python helper, with a switch divider before each new model](./images/demo/demo-toolbox.gif)

**Builder.** Claude Haiku reviews the helper. GPT-6.2 Sol writes the AWS Lambda handler around it. When asked whether a 20-minute batch fits in one invocation, Amazon Nova 2 Lite checks the Lambda limits in the AWS documentation through the AWS Knowledge MCP server.

![Builder mode: Claude Haiku, then GPT-6.2 Sol, then Amazon Nova 2 Lite checking the AWS documentation, in one conversation](./images/demo/demo-builder.gif)

**SDK.** Amazon Nova 2 Lite starts a Rust CLI that reads invoices from a CSV file, GPT-6.2 Sol adds a test for an empty file, and Claude Haiku picks the CSV crate and adapts the function.

![SDK mode: Amazon Nova 2 Lite, then GPT-6.2 Sol, then Claude Haiku work on one Rust project in one conversation](./images/demo/demo-sdk.gif)

## How do I compare models on the same prompts?

Open **Compare models in depth** in the page header (`/compare.html`). Pick a mode, the models, one prompt per line and 1 to 5 runs. Each call runs in its own new session, so no model sees another model's answer, and every call is a real model turn that costs money.

![Compare page: GPT-6 Luna, Claude Haiku 5.5 and Amazon Nova 2 Lite answer the same Python question in toolbox mode; the page shows a summary table, a bar chart of median time, a bar chart of cost and each answer with its tool call](./images/demo/demo-compare.gif)

For each model the page shows:

| Measure | How it is measured |
|---|---|
| Success | calls that ended with a `metrics` event, out of all calls |
| Time and first text (median, min, max) | in the browser, from Send to the end of the answer and to the first words; includes building the agent of the new session and its tool calls |
| Tokens/s (approximate) | output tokens over the whole turn time, so tool calls lower it |
| Tokens in and out, cost | the provider's usage, cached input included, priced by the Strands [cost estimator](https://strandsagents.com/docs/user-guide/sdk/plugins/genai-prices-estimator/?trk=87c4c426-cddf-4799-a299-273337552ad8&sc_channel=el) |
| Tools called | each tool call with its input and status, next to the answer |

The results download as JSON or CSV. Details: [02-web](02-web/README.md#what-does-the-compare-page-do).

## How do I run it on my laptop?

Prerequisites: Python 3.13, [uv](https://docs.astral.sh/uv/), an OpenAI and an Anthropic API key. Amazon Bedrock models need AWS credentials and `BEDROCK_ENABLED=true`; a local [Ollama](https://ollama.com) is optional. Models without a credential or host show as unavailable.

```bash
uv sync --project 01-agent --extra dev --extra aws --extra server     # 01-agent/uv.lock pins every package
(cd 01-agent && .venv/bin/pytest)                                   # offline tests with a fake model, no network
printf 'OPENAI_API_KEY=<your-key>\nANTHROPIC_API_KEY=<your-key>\nBEDROCK_ENABLED=true\n' > .env
uv run --project 01-agent uvicorn --app-dir 03-open-source/server app:app --host 127.0.0.1 --port 8080 --env-file .env
```

Open http://127.0.0.1:8080, pick a model, send a message, pick another model and ask about the first answer.

## How does the model switch work?

The agent's model is a `ModelRouter` whose candidates are the allowlisted models that have a credential. Each turn names the model in `invocation_state`, and the conversation stays on the agent, so the next model receives the whole history ([model routing guide](https://strandsagents.com/docs/user-guide/sdk/model-providers/model-routing/?trk=87c4c426-cddf-4799-a299-273337552ad8&sc_channel=el)). The code and the reason for the `model_spec` key are in [01-agent](./01-agent/README.md#how-does-the-model-switch-work).

## Which deployment should I pick?

Each row is a separate deployment of the same agent. The two AWS options in [04-aws](./04-aws/) use AWS CDK and share its base stack and its tool gateway. This sample works with Amazon Bedrock, Amazon Bedrock AgentCore and AWS Lambda.

| Deployment | Folder | Sign-in | Streams | Open-weights model | Good for |
|---|---|---|---|---|---|
| Laptop or your own container platform (FastAPI) | [03-open-source](./03-open-source/) | none: add your own in front | yes (server-sent events, SSE) | Ollama next to the agent | trying the sample, your own infrastructure |
| Amazon API Gateway + AWS Lambda | [04-aws/02-lambda](./04-aws/02-lambda/) | Amazon Cognito, emailed code | no: one JSON answer, 29 s limit | none | short turns, pay per request |
| Amazon Bedrock AgentCore Runtime | [04-aws/03-agentcore](./04-aws/03-agentcore/) | Amazon Cognito, emailed code | yes (SSE) | none | long turns, file and shell tools inside Strands Box |
| The same container image on AWS Lambda MicroVMs | [03-open-source](./03-open-source/) | Amazon Cognito, emailed code | yes (SSE) | Ollama inside each MicroVM | one isolated machine per user |

## How is access secured?

Each hosted deployment has its own page URL, signs people in with a one-time code that Amazon Cognito emails through Amazon SES (no password, no self sign-up: an admin adds each person), and stores conversations per user. The laptop server has no sign-in. Details: [04-aws](./04-aws/README.md#how-is-access-secured) and [03-open-source](./03-open-source/README.md#how-is-access-to-the-microvms-secured).

## Troubleshooting

| Symptom | Resolution |
|---|---|
| A model shows as unavailable | Its credential or host is missing: set `OPENAI_API_KEY` / `ANTHROPIC_API_KEY`, `BEDROCK_ENABLED=true` with AWS credentials, or start Ollama on `127.0.0.1:11434` with `qwen3:4b` |
| `<model> failed (<ExceptionType>)` in the chat | The provider returned an error; the details are in the server log, never in the browser |
| A turn ends with `cancelled` | The turn passed `TURN_DEADLINE_SECONDS` (25 s on Lambda); use AgentCore or the MicroVMs for long turns |
| Ollama forgets the start of the conversation | Its default window is 4k tokens; the sample sets `num_ctx` to 16384 (`OLLAMA_NUM_CTX`) |

## FAQ

### Does the second model see the first model's messages?

Yes. The history lives on the agent, and the offline tests check that the next model receives the earlier turns (`01-agent/tests/test_runner.py`).

### Why is Amazon Bedrock gpt-oss-120b labeled "managed"?

It has open weights, but Amazon Bedrock runs it. "Open source model" in this sample means open weights on infrastructure you control, such as Ollama.

## References

- [Strands Agents harness](https://strandsagents.com/docs/user-guide/harness/?trk=87c4c426-cddf-4799-a299-273337552ad8&sc_channel=el)
- [Deploy Strands Agents to AWS Lambda](https://strandsagents.com/docs/user-guide/sdk/deploy/deploy_to_aws_lambda/?trk=87c4c426-cddf-4799-a299-273337552ad8&sc_channel=el) and [to Amazon Bedrock AgentCore](https://strandsagents.com/docs/user-guide/sdk/deploy/deploy_to_bedrock_agentcore/?trk=87c4c426-cddf-4799-a299-273337552ad8&sc_channel=el)
- [Amazon Bedrock AgentCore Developer Guide](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html?trk=87c4c426-cddf-4799-a299-273337552ad8&sc_channel=el)
- [AWS Lambda quotas](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html?trk=87c4c426-cddf-4799-a299-273337552ad8&sc_channel=el)

---

## Contributing

Contributions are welcome! See [CONTRIBUTING](CONTRIBUTING.md) for more information.

---

## Security

If you discover a potential security issue in this project, notify AWS/Amazon Security via the [vulnerability reporting page](http://aws.amazon.com/security/vulnerability-reporting/?trk=87c4c426-cddf-4799-a299-273337552ad8&sc_channel=el). Please do **not** create a public GitHub issue.

---

## License

This library is licensed under the MIT-0 License. See the [LICENSE](LICENSE) file for details.
