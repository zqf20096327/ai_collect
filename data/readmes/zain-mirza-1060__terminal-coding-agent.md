# YetAnotherCode

> A single-file, stdlib-only AI coding agent for your terminal.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Dependencies](https://img.shields.io/badge/Dependencies-stdlib_only-success)
![OpenRouter](https://img.shields.io/badge/OpenRouter-API-6467F2)
![Gemini](https://img.shields.io/badge/Gemini-2.5_Flash_Lite-4285F4?logo=googlegemini&logoColor=white)
![Function Calling](https://img.shields.io/badge/OpenAI--style-function_calling-412991)

## Overview

YetAnotherCode is a Cursor/Claude Code-style coding assistant that runs in your terminal. It is written as one Python file with zero third-party dependencies. It talks to an OpenRouter chat-completions endpoint using OpenAI-style function calling. The model can read, write and edit files, find files, and run shell commands across several autonomous steps.

Safety is part of the design. Sensitive paths are blocked by regex. File changes are shown as colored diffs and need a y/n confirmation. Shell commands also need confirmation. Retry limits, an iteration cap and conversation trimming keep the agent bounded.

## Features

- **Conversational REPL:** Keeps a running conversation with the model and prints its replies. Slash commands are `/help`, `/clear`, `/quit` and `/exit`.
- **Filesystem tools:** `read_file`, `write_file`, `edit_file` (exact text replacement) and `find_files` (glob/rglob, capped at 50 results).
- **Shell execution:** `run_command` runs only after you confirm. It has a 30-second timeout and captures stdout, stderr and the exit code.
- **Diff preview and confirmation:** Edits and overwrites show colored unified diffs. Nothing is applied until you approve.
- **Sensitive file blocking:** Regex patterns stop `.env` files, SSH keys, cloud credentials, tokens and secrets from being read, written or listed.
- **Multi-step autonomy:** The agent can make up to 5 tool-calling iterations per user message. Each failing tool gets up to 3 retries.
- **Context management:** A rough token estimate trims history to the system prompt plus the most recent messages.
- **Tests:** Sanity tests, live API tests and a stress-test script. Results are written up in `TEST_REPORT.md`.

## Architecture

The code is organized as a single-file CLI agent with a tool-calling loop. A thin REPL hands each message to an `Agent`. The `Agent` coordinates the conversation history, the LLM client and a tool executor. The executor enforces security and confirmation rules before it touches the filesystem or shell.

```mermaid
flowchart LR
    n_user(["Developer in terminal"])
    subgraph sg1["Client"]
        n_repl["REPL (main)"]
    end
    subgraph sg2["Backend"]
        n_agent["Agent loop"]
        n_conv["ConversationManager"]
        n_tools["ToolExecutor"]
        n_sec["SecurityChecker and ConfirmationHandler"]
        n_client["OpenRouterClient"]
    end
    subgraph sg4["Infrastructure"]
        n_fs["Local filesystem and shell"]
    end
    subgraph sg5["External services"]
        n_llm{{"OpenRouter / Gemini 2.5 Flash Lite"}}
    end
    n_user -->|prompts and slash commands| n_repl
    n_repl -->|user message| n_agent
    n_agent -->|append and trim history| n_conv
    n_agent -->|messages plus tool schemas| n_client
    n_client -->|HTTPS chat completion| n_llm
    n_agent -->|execute tool calls| n_tools
    n_tools -->|path check and y/n confirm| n_sec
    n_tools -->|read, write, edit, find, run| n_fs
```

### How it works

1. The REPL reads your prompt and passes it to the `Agent`.
2. The `Agent` appends the message to the `ConversationManager`, which trims history when needed.
3. `OpenRouterClient` posts the history and the OpenAI-format tool definitions to the model over HTTPS.
4. If the model returns tool calls, `ToolExecutor` dispatches them. `SecurityChecker` validates paths, and `ConfirmationHandler` shows diffs and asks for approval before anything runs.
5. Results are appended as tool messages and the loop continues. It stops when the model replies without tool calls or reaches the iteration cap.

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.10+ |
| Runtime libraries | Standard library (`urllib`, `subprocess`, `difflib`, `pathlib`, `ssl`) |
| LLM gateway | OpenRouter API |
| Default model | Gemini 2.5 Flash Lite |
| Protocol | OpenAI-style function calling |

## Project Structure

```
.
├── yetanothercode.py   # Entire agent: security, tools, conversation, client, REPL
├── test_basic.py       # Sanity tests
├── test_live_api.py    # Live API tests (needs key and network)
├── stress_test.py      # Stress test script
├── TEST_REPORT.md      # Test results
├── DEMO_CHEATSHEET.md  # Demo walkthrough
├── problem.md          # Original exercise brief
├── .env.example        # Environment template
└── LICENSE
```

## Getting Started

### Prerequisites

- Python 3.10+
- An [OpenRouter](https://openrouter.ai) API key

### Installation

```bash
git clone https://github.com/zain-mirza-1060/terminal-coding-agent.git
cd terminal-coding-agent
cp .env.example .env
```

Edit `.env` with real values. It is loaded by a built-in parser, not `python-dotenv`.

### Environment Variables

| Variable | Description | Required |
|---|---|---|
| `OPENROUTER_KEY` | OpenRouter API key | Yes |
| `API_URL` | Chat completions endpoint, e.g. `https://openrouter.ai/api/v1/chat/completions` | Yes |
| `MODEL` | Model id, e.g. `google/gemini-2.5-flash-lite` | Yes |

### Running locally

```bash
python3 yetanothercode.py
```

### Running tests

```bash
python3 test_basic.py
python3 test_live_api.py   # requires a valid API key and network access
python3 stress_test.py
```

> **Note:** The HTTP client currently disables TLS certificate verification, which is convenient for development. Enable verification before any real-world use.

## Usage

Start the agent, then type requests at the prompt:

```
> Find all Python files in this directory
> Create a hello.py that prints "Hello, World!"
> Add a comment at the top of hello.py explaining what it does
> Create a fibonacci function in fib.py and test it
```

File writes and edits show a diff preview, and shell commands show the command. Both wait for a y/n answer. Asking the agent to read `.env` is refused by the security checker.

| Command | Action |
|---|---|
| `/help` | Show commands and tools |
| `/clear` | Clear conversation history |
| `/quit`, `/exit` | Exit |

## Roadmap

- [ ] Undo for applied changes
- [ ] Streaming responses
- [ ] Session persistence between runs

## License

Released under the MIT License, see [LICENSE](LICENSE).
