https://github.com/user-attachments/assets/bbf8cc68-9c1d-461b-9959-c5de160550b8

**Potato Code trailer** · 7 seconds · 1080p · sound on · [Watch the terminal demos](#live-demo)

# Potato Code

**A native terminal coding agent written in [Blood](https://github.com/anomalyco/blood) for Windows and Linux.**

Choose **Ollama, Anthropic, OpenAI, NVIDIA NIM, Groq, OpenRouter or a custom API**. Review proposed edits, approve commands and resume your conversation later.

The Windows x64 client is **1.94 MiB**, excluding model weights and external tools. The [application source](src) is entirely Blood. GitHub’s language chart currently omits `.blood` files. PowerShell runs benchmarks and integration tests, Python handles an optional legacy session import, and the batch file launches the Windows client.

[Download v1.0.3](https://github.com/arinborgamer/potato-code/releases/tag/v1.0.3) · [Quickstart](#quickstart) · [Benchmarks](#windows-cli-benchmarks) · [Commands](#commands) · [Providers](#providers) · [Build from source](#build-from-source) · [MIT license](LICENSE)

## Live demo

[Watch the 32-second v1.0.2 terminal replay](https://github.com/arinborgamer/potato-code/releases/download/v1.0.2/potato-code-demo.mp4) · See the diff, approval, confirmed edit count and `/stop`. This silent replay preserves the timing of a real Ollama session with `granite4:3b`. A script requested a specific replacement and approved the matching edit. Node.js checked the result afterward.

![Granite proposes changing subtraction to addition in math.js. Potato Code waits for approval.](docs/approval.png)

[Watch the 39-second live demo](https://github.com/arinborgamer/potato-code/releases/download/v1.0.1/potato-code-demo.mp4) · Jump to 0:28 for the diff. This is a real-time Windows Terminal recording with `granite4:3b` running locally in Ollama. A script typed the request, approved the expected edit and entered `/stop`. Granite generated the tool calls and response. We checked the edited file with Node.js after recording.

## Features

- **[Folder picker](#work-in-another-folder)** lets you paste a path, create a folder and switch projects without restarting. Type `/` to browse commands.
- **Local Ollama controls** request an unload on normal exit or when you close Windows Terminal with **X**. Use `/stop` between prompts to request an unload and keep your chat open. The next message reloads the model if needed.
- **Session controls** let you inspect the project, resume a conversation, refresh instructions and revoke approvals without restarting.
- **Windows launcher** opens Ollama in a new Windows Terminal window, even when the executable and project paths contain spaces.
- **Provider selection** includes Ollama, Anthropic, OpenAI, NVIDIA NIM, Groq, OpenRouter and custom endpoints. Use `--no-stream` for JSON-only servers and `--no-tools` for chat-only models.
- **Interactive shell** shows the active model and provider, repository path, Git branch and loaded instructions, memory lines and skills. A live status line tracks the context budget.
- **Tool cards** show arguments, red and green unified diff hunks, and a ✓ or ✗ outcome. A small activity indicator clears when the first text arrives.
- **Repository context** picks up `POTATO.md`, `AGENTS.md` and `CLAUDE.md`, then adds the current branch, short status and an ignore-aware directory listing.
- **Native memory** saves approved preferences in a per-repository `MEMORY.md`.
- **Auto-compact** summarizes older turns at 85% of the context budget. Use `/compact` to steer the summary.
- **JSONL sessions** save conversations, tool results and recent edit paths in plain text. Use `--resume` to continue. [Import an old session database](#importing-a-legacy-session-database) if needed.
- **Agent skills** expose `SKILL.md` descriptions at startup and load the full instructions on demand.
- **Stdio MCP** adds tools from local servers with separate approval for discovery and execution.

## Quickstart

**Choose a model first.** For a small local setup, start with `granite4:3b`, tested on Windows. For hosted inference, skip the Ollama setup and choose a [provider](#providers) with a model you can access. Use a model that supports tool calls for editing. For plain chat, add `--no-tools`.

For a local chat, install [Ollama](https://ollama.com/download), start it and run `ollama list`. If you have no local models, `ollama pull granite4:3b` downloads one example. Check available RAM before downloading large models.

Download the [Windows x64 ZIP](https://github.com/arinborgamer/potato-code/releases/download/v1.0.3/potato-code-v1.0.3-windows-x86_64.zip). Check its SHA-256 against the [archive checksums](https://github.com/arinborgamer/potato-code/releases/download/v1.0.3/SHA256SUMS.txt) before extracting.

```powershell
Get-FileHash .\potato-code-v1.0.3-windows-x86_64.zip -Algorithm SHA256
```

Use a trusted working directory. Install `curl` for model requests, Git for branch and status information, and Bash for the shell tool. On Windows, [Git for Windows](https://gitforwindows.org/) supplies `git.exe` and `bash.exe`. Put the preferred Bash on `PATH`. If Windows reports a missing `VCRUNTIME140.dll`, install the [Microsoft x64 C++ runtime](https://aka.ms/vs/17/release/vc_redist.x64.exe).

On Windows, extract the ZIP and keep **Potato Code.cmd** next to **potato-code.exe**. Start Ollama, then double-click **Potato Code.cmd**. The launcher opens a new Windows Terminal window in its own folder, including when the path contains spaces. If Windows Terminal is unavailable, it runs in the current console.

To work in a different project, put the executable on `PATH` or run it by path from that project. From the extracted folder, run the following in PowerShell.

```powershell
.\potato-code.exe --version
.\potato-code.exe --provider ollama --model granite4:3b
```

At a terminal, Potato Code defaults to local Ollama when `ANTHROPIC_API_KEY` is empty and you supply no provider or URL. This also applies to `--resume` and `--session`. Otherwise the default is Anthropic. Specify `--provider ollama` to keep inference local regardless of your environment.

Try these commands at the Potato Code prompt.

```text
/status
/models
Summarize this repository using the README. Do not change files.
/stop
/sessions
/quit
```

On a fresh interactive Ollama launch the client checks the local [model list](https://docs.ollama.com/api/tags) and inspects up to 12 candidates for tool support. It checks smaller models first, using installed file size as a guide. It skips cloud tags and never downloads a model. If discovery fails, the prompt stays open with **no model selected** and blocks model requests. Start Ollama and enter `/model auto` to retry, or use `/models` followed by `/model <name>`. For a model without tools, pass `--no-tools`.

Use `--model auto` with the built-in Ollama server to request discovery explicitly, including in scripts. Otherwise piped input, an explicit URL or model, and resumed sessions skip startup discovery. Include `--model` in scripts and when using a proxy. Otherwise a new session that skips discovery uses the `llama3.2` default.

On Linux x86-64, extract the [Linux archive](https://github.com/arinborgamer/potato-code/releases/download/v1.0.3/potato-code-v1.0.3-linux-x86_64.tar.gz). For experimental macOS ARM64 support, [build from source](#build-from-source). Run `./potato-code --help` to check the installation. Once `potato-code` is on your path, replace each placeholder with a model ID from your provider and run from your project.

```sh
# With ANTHROPIC_API_KEY already set
potato-code --provider anthropic --model "<anthropic-model-id>"

# With OPENAI_API_KEY already set
potato-code --provider openai --model "<openai-model-id>"

# With NVIDIA_API_KEY already set
potato-code --provider nvidia --model "<deployed-model-id>"

# With a compatible local server
potato-code --provider custom --base-url http://127.0.0.1:8000/v1 --model local-model --auth none
```

### Interactive shell

The shell keeps the conversation in your terminal’s scrollback. The welcome panel shows whether tools are enabled and counts `AGENTS.md` files, saved memory lines and skill descriptions. The prompt shows the model, branch, context percentage and `/help`. Wider terminals also show a context meter. When you grant standing approvals, the status line shows their count. Use `/permissions` to inspect them or `/permissions reset` to revoke them.

After a reply in tool mode, the interactive shell summarizes the tools it actually ran. A **Read-only turn** means the model did not apply a change. Successful EditFile counts cover direct edits only. Check shell and MCP results separately.

A one-line change looks like this while waiting for approval.

```text
> Change the default port to 8080.

  ● EditFile(config.txt)
    --- a/config.txt
    +++ b/config.txt
    @@ -1,1 +1,1 @@
    - port=3000
    + port=8080
  [y] Allow  [n] Deny  [a] Always allow
```

- Press `y` to allow once, `n` to deny, or `a` to allow that action until you reset approvals, switch folders, resume a chat, start a fresh chat or exit. Enter and Esc deny. Edits, Bash, memory saves, MCP discovery and MCP tool calls have separate approvals.
- Use ↑ and ↓ to recall prompts, ← and → to edit, and Enter to send. Esc clears the line. Ctrl+D on an empty line exits. `/clear` also resets the 64-entry input history.
- For a plain prompt, use `--no-color` or set `NO_COLOR`. Redirected input or output uses line mode with no live redraws. Respond to each approval on its own line with `y`, `n` or `always`. `--color` can force ANSI styling in a pipe.

### Providers

**Choose any compatible model your account or local server can run.** Pass `--model <id>` at launch or enter `/model <id>` to switch within the same provider. Use the exact ID from the provider, including any organization prefix. The built-in defaults only apply when you omit the model on a fresh start.

The model must accept the selected API format. For file edits and commands, choose a model with tool calling. Use `--no-tools` for chat or `--no-stream` for a server that returns a single JSON reply. Models that only support other APIs need a compatible gateway.

For hosted APIs, set the key in the process environment before starting Potato Code. Avoid putting credentials in the URL, command line or conversation.

| `--provider` | Model selection | Default API | Key variable |
| --- | --- | --- | --- |
| `anthropic` (default) | Messages model ID | `https://api.anthropic.com/v1/messages` | `ANTHROPIC_API_KEY` |
| `openai` | Chat Completions model ID | `https://api.openai.com/v1/chat/completions` | `OPENAI_API_KEY`, optional on loopback |
| [`ollama`](https://docs.ollama.com/api/openai-compatibility) | `/models` to list local tags, or `--model auto` | `http://127.0.0.1:11434/v1/chat/completions` | None |
| [`nvidia`](https://docs.nvidia.com/nim/large-language-models/reference/api-reference) | Deployed model ID | `https://integrate.api.nvidia.com/v1/chat/completions` | `NVIDIA_API_KEY` or `NIM_API_KEY`, optional on loopback |
| [`groq`](https://console.groq.com/docs/openai) | Supply `--model` | `https://api.groq.com/openai/v1/chat/completions` | `GROQ_API_KEY` |
| [`openrouter`](https://openrouter.ai/docs/quickstart) | Supply `--model` | `https://openrouter.ai/api/v1/chat/completions` | `OPENROUTER_API_KEY` |
| `custom` | `--model` or `CUSTOM_MODEL` | `--base-url`, `CUSTOM_BASE_URL` or `--endpoint` | Optional `CUSTOM_API_KEY` |

#### NVIDIA NIM

```powershell
# With NVIDIA_API_KEY already set
.\potato-code.exe --provider nvidia
.\potato-code.exe --provider nim --model "<deployed-model-id>"
```

`nvidia`, `nim` and `nvidia-nim` select the same provider. Browse the [NVIDIA model catalog](https://build.nvidia.com/models) for model IDs and capabilities. An account may have access to a subset. For a self-hosted NIM, override the base URL and use the model ID served by that instance.

#### Custom APIs

```powershell
# OpenAI Chat Completions on localhost, with no credentials
.\potato-code.exe --provider custom --model local-model --base-url http://127.0.0.1:8000/v1 --auth none

# Exact gateway route, with the key in an api-key header and a single JSON reply
.\potato-code.exe --provider custom --model team-model --endpoint https://gateway.example.org/chat --auth api-key --no-stream

# Anthropic Messages format, with the default x-api-key header
.\potato-code.exe --provider custom --api-format anthropic --base-url https://gateway.example.org/v1 --model team-model
```

- `--api-format openai` uses Chat Completions with bearer authentication. `--api-format anthropic` uses Messages with the Anthropic version header. Only these two request and response formats are supported.
- `--base-url` accepts a host root, a versioned prefix or the complete standard route. For custom providers, `--endpoint` uses the exact path, including any trailing slash. Choose one of these flags. Use HTTPS, or HTTP on loopback. Credentials, queries and fragments in URLs are rejected.
- `--auth bearer|x-api-key|api-key|none` controls the custom header. The custom provider reads only `CUSTOM_API_KEY`. **Overriding a named provider’s base URL sends that provider’s key to the selected host**, including loopback. Use `custom --auth none` for an unauthenticated service.
- `--no-stream` requests a complete JSON document. `--no-tools` omits tool definitions, skips MCP and blocks model tool calls. The initial repository context and conversation still go to the provider. Both switches work with all providers and can be combined.
- Resume with the same provider, endpoint and API format. Reapply transport and authentication options on launch. `--resume` and `--session` reuse the saved model unless you pass `--model`.

## Commands

Type `/` to browse commands in the interactive UI. Keep typing to filter, press ↑ or ↓ to highlight a command, Tab to complete it, or Enter to run your selection. Esc clears the input. Scroll back using your terminal’s normal mouse wheel.

### Work in another folder

Enter `/repo` to open the picker. Type part of a folder name or paste a path, press Enter to browse it, then select **Work here**. Choose `..` to go up. To start a project, select **New folder**, type the name and press Enter. Esc cancels.

You can also work directly from the prompt. This example creates a folder in your home directory, checks the active path, and returns to where you started.

```text
/mkdir "~/Potato projects/first app"
/pwd
/cd -
```

Use `/cd "C:\Projects\My App"` on Windows or `/cd ~/projects/my-app` on Linux to open an existing folder. Relative paths start from the current folder. A folder can be part of a larger Git repository. `/pwd` shows where tools run and `/status` shows the project root.

Switching starts a fresh chat, clears approvals and reloads instructions, skills and MCP configuration. Use `/resume` after returning to a project to continue a saved conversation. Folder commands run locally without calling a model.

### Command reference

Enter one prompt or command per line. In agent mode, short greetings such as `hi` and `hello!` receive a local reply. They do not start inference, call tools or enter saved history. A message such as `hi, explain this project` goes to the model. Use `--no-tools` for direct chat, including greetings.

| Command | Effect |
| --- | --- |
| `/help` | List the commands and permission rules. |
| `/repo [path]` · `/cd [path]` | Browse or switch folders. Without a path, piped input prints the current folder and repository. |
| `/pwd` · `/cd -` | Print the working directory or switch back to the previous one. |
| `/mkdir [path]` | Create a new folder including missing parents, then work there. Existing paths are left alone. Omit the name for an interactive prompt. |
| `/status` | Inspect project, branch, provider, model, session ID, approvals and context use. |
| `/permissions` · `/permissions reset` | Inspect or revoke standing tool approvals without clearing the chat. |
| `/reload` | Refresh instructions, Git status, skills and memory from disk without summarizing. |
| `/resume` · `/resume <id>` | Restore the latest matching chat or a specific one, including its model. Reset approvals and prompt recall. |
| `/providers` | Show the provider names, credential variables and custom API options. |
| `/memory` · `/memory clear` | View or erase saved repository preferences. |
| `/context` | Show estimated tokens and percentage of the configured window. |
| `/autocompact 12000` · `/autocompact off` | Set the automatic threshold in tokens or disable automatic summaries. |
| `/compact` · `/compact keep the failing tests` | Summarize the conversation, optionally focusing on a specific topic. |
| `/sessions` | List the latest 30 saved IDs for this repository, provider and endpoint. |
| `/model` · `/model <name>` | Show the active model or change it for subsequent requests. |
| `/models` · `/model auto` | List up to 100 installed local tags or retry selection on the built-in Ollama endpoint. |
| `/skills` · `/qa check src` | List available skills or invoke one with an optional request. |
| `/mcp` | List approved MCP tools. |
| `/clear` · `/new` | Start a fresh conversation and revoke standing approvals. Previously saved sessions remain available. |
| `/stop` | Ask local Ollama to unload the selected model. Keep the chat, model selection and saved history. |
| `/quit` · `/exit` | Leave the REPL and request an unload for local Ollama models used by this process, including earlier selections. |

The unload request uses [Ollama’s keep_alive setting](https://docs.ollama.com/faq#how-do-i-keep-a-model-loaded-in-memory-or-make-it-unload-immediately) on the loopback Ollama provider. Ollama stays running and the model stays installed. Other applications sharing the same model may need to reload it.

On Windows, a detached `curl` process waits on a pipe while the selected model is in use. Closing the window, switching models or resuming a chat releases the pipe and requests an unload. The helper exits after the request. Linux and macOS use normal exit cleanup. Killing the entire process tree, an unavailable server or a busy shared model can prevent immediate release. Check `ollama ps` and, if necessary, run `ollama stop <model>` in your shell.

### Repository context and native memory

Potato Code reads `~/.potato-code/POTATO.md`, then `POTATO.md`, `AGENTS.md`, `CLAUDE.md` and `POTATO.local.md` at the repository root. When started in a subdirectory it also reads the instruction files there. Each instruction file contributes up to 16 KiB. A short Git summary and a top-level tree respecting `.gitignore` complete the startup snapshot.

`SaveMemory(entry)` proposes a preference or correction for approval. Up to 200 of the most recent whole lines, capped at 25 KiB, live in `~/.potato-code/memory/<repo-hash>/MEMORY.md`. The hash is derived from the resolved worktree path. Each new session includes that repository’s memory, including when you switch providers. Moving a checkout changes its identity.

### Sessions and auto-compaction

Potato Code saves each completed tool round and reply in `~/.potato-code/sessions/<id>.jsonl`. The first line records session metadata, the second records recent edit paths and each subsequent line holds one message. Saves use atomic file replacement. The lightweight `index.jsonl` contains session headers and can be rebuilt from the conversation files.

Resume from the same repository, provider and endpoint. The saved model is restored unless you supply `--model`. When another process changes the same session, Potato Code asks you to reopen it to avoid overwriting the newer conversation.

```sh
potato-code --provider ollama --resume
potato-code --provider ollama --session "$SESSION_ID"  # copy the ID from /sessions
```

The estimate uses approximately four UTF-8 bytes per token, counting the system prompt, tool schemas and serialized history. Auto-compaction starts at **85%** of the local budget. Run `/context` to inspect your current budget. The local estimates depend on provider and model. Use `--context-window <tokens>` with a value from 1,024 to 2,000,000 to match the deployment. These are estimates, and the server’s limit can differ.

The active model summarizes older messages in a separate request with tools disabled. Automatic summaries preserve the current task and keep calls paired with their results. Potato Code reloads instructions, memory, skill descriptions and up to five recently edited paths from disk. Results larger than half the window are clipped with a notice. If two summaries in a row save no space, automatic retries pause and large tool outputs shrink. A group of smaller results can also be trimmed to fit.

### Importing a legacy session database

The new executable reads JSONL. If you have an old `~/.potato-code/sessions.db`, close Potato Code and run the optional [one-time importer](tools/import_v02.py) from the source directory. Only this conversion needs Python 3.9+ with its standard library.

```sh
python -I tools/import_v02.py
```

The importer reads the database in read-only mode, preserves session IDs and skips existing JSONL files. It needs a filesystem supporting hard links. Keep the database until you’ve confirmed the imported conversations with `/sessions` and `--resume`. New installations can skip this step.

### Skills

Place `SKILL.md` one folder below any of these paths. Duplicate names use the first match, with the working directory before the repository root and personal skills last.

- `.potato/skills/`
- `.agents/skills/`
- `.claude/skills/`
- `~/.potato-code/skills/`

For example, create `.potato/skills/qa/SKILL.md`.

```markdown
---
name: qa
description: Check the affected tests and report failures.
---
Find the smallest test suite that covers the requested change.
Explain failures with file paths and a reproducible command.
```

Use a short name starting with a letter or digit, followed by letters, digits, periods, underscores or hyphens. Only the YAML name and description enter the startup prompt. `/qa check the parser` sends the full body and your request. The model can also request the body via `LoadSkill(name)`.

### Stdio MCP

Create `potato.mcp.json` in the working directory or repository root. Substitute an installed stdio server executable and its arguments.

```json
{
  "mcpServers": {
    "docs": {
      "command": "my-docs-server",
      "args": ["--stdio"]
    }
  }
}
```

Approve the displayed process launch to discover tools. Calling a discovered tool needs separate approval. `always` applies only to that server and tool until you reset approvals, switch folders, resume a chat, start a fresh chat or exit. The client uses newline-delimited [JSON-RPC over stdio](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports), negotiates [initialize](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle), sends `notifications/initialized`, and supports paginated `tools/list` and `tools/call`.

Each discovery or invocation opens a fresh process with a 60-second overall timeout. Server-side state held only in process memory does not persist across calls. HTTP transport and inline `env` blocks are unsupported. Set the server’s environment in the launching shell. For script-based servers, set `command` to the interpreter and put the script path in `args`.

## Tools and privacy

| Tool | Behavior |
| --- | --- |
| `ReadFile(path, start_line, end_line)` | Read numbered UTF-8 lines with inclusive one-based bounds. Omit the end or use zero for EOF. |
| `Glob(pattern, path)` | Find files with patterns such as `**/*.blood`, applying parent and nested `.gitignore` rules. |
| `Grep(pattern, path)` | Search lines using a regular expression. |
| `EditFile(path, old_str, new_str)` | Preview a red/green diff. Replace one unique match after approval. An empty `old_str` creates a new file. |
| `Bash(command)` | Run after approval, returning combined output and the exit status. |
| `SaveMemory(entry)` | Preview and approve a correction or preference to save for future sessions. |
| `LoadSkill(name)` | Load the body of a discovered skill. |
| MCP tools | Call a tool advertised by an approved server after reviewing its arguments. |

Read operations and skill loading can share workspace text with the active provider without another prompt. File tools reject absolute paths, parent traversal, links and common secret paths such as `.env` and `.ssh`. They cannot detect every secret or prevent every concurrent path change. Directory listings, Glob and recursive Grep honor `.gitignore`. Explicit file paths in ReadFile and Grep can access ignored files. Bash and MCP run with your account’s permissions and can reach outside the workspace. The client removes all seven recognized provider key variables from child processes. Other environment variables may still be inherited.

**Session history and memory are local plaintext.** Messages can include code, tool output and secrets supplied in a prompt. Avoid sensitive inputs. Clearing memory leaves previous conversations intact. The client excludes its configured API key and standing approvals from session files.

The agent stops after 16 tool rounds per prompt, with at most 32 calls per round. Text files are limited to 2 MiB. Grep scans up to 4,096 entries or about 32 MB of text. Glob visits at most 24,000 entries and returns up to 1,024 paths. Normal file, search, shell and MCP results are limited to roughly 32 KiB. Bash stops after 60 seconds or 1 MiB of generated output.

## Build from source

The checkout contains source and the Windows launcher. [Download a verified release](https://github.com/arinborgamer/potato-code/releases/tag/v1.0.3) or build the executable beside `Potato Code.cmd` before starting it.

The smoke and launcher scripts require **PowerShell 7.2 or later** (`pwsh`). Windows PowerShell 5.1 cannot run them. If Clang is outside the usual install directories, set `$env:BLOOD_CC = 'D:\LLVM\bin\clang.exe'` in PowerShell or `export BLOOD_CC=/path/to/clang` in a Unix shell before running Blood.

Use [Blood 0.0.25](https://github.com/anomalyco/blood/releases/tag/v0.0.25) or [0.0.26](https://github.com/anomalyco/blood/releases/tag/v0.0.26), Git, Clang 16+ and a compatible linker. The examples follow the CI compiler (0.0.25). Both compilers use the same locked library revision. Windows also needs the x64 MSVC libraries and Windows SDK. See the [Windows toolchain guide](https://github.com/anomalyco/blood/blob/v0.0.25/docs/windows-bootstrap.md).

```powershell
# Windows, from the source directory
git clone --depth 1 --branch v0.0.25 https://github.com/anomalyco/blood ../blood-ref
pwsh -File ../blood-ref/tools/install/install.ps1 -Version 0.0.25
$env:Path = "$env:LOCALAPPDATA\Programs\Blood\bin;$env:Path"
blood --version
```

```sh
# Linux or macOS
curl -fsSL https://raw.githubusercontent.com/anomalyco/blood/v0.0.25/tools/install/install.sh -o install.sh
sh install.sh --version 0.0.25
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

If the reference checkout already exists, skip the clone. Fetch the [locked packages](package.lock), then run the checks from the directory containing `package.blood`.

```sh
blood pkg fetch
blood --frozen check
blood --frozen lint
blood --frozen test --dev
blood --frozen test --release
```

```powershell
# Windows
blood --frozen build --release --opt z --lto full -o potato-code.exe
```

```sh
# Linux or macOS
blood --frozen build --release --opt z --lto full -o potato-code
```

Run `pwsh -NoProfile -File ./tests/smoke.ps1 -Binary ./potato-code.exe` on Windows or substitute `./potato-code` on Unix. The [test suite](tests) uses `std.sys.MemFs`, captured I/O and injected layers. CLI checks use loopback SSE and JSON fixtures, a disposable Git worktree and a local MCP subprocess. They need no provider account. Run `pwsh -NoProfile -File ./tests/launcher.ps1` on Windows to check argument boundaries in a directory with spaces.

Potato Code 1.0.3 passed **113/113 tests** in development and release modes on Windows, plus **63/63 CLI checks** and the Windows launcher check. A Windows terminal test exercised path entry, folder creation, cancellation, duplicate names and returning to the previous folder. Hosted provider checks use local fixtures.

The [workflow](.github/workflows/release.yml) checks Windows x64 and Linux x64 on pushes and pull requests. Tags publish those two platforms after checks pass. Manual runs also test experimental macOS ARM64 builds. See [Contributing](CONTRIBUTING.md).

### Live coding checks

We ran the Windows executable with local Ollama and `granite4:3b` in temporary JavaScript projects. The driver typed prompts, approved matching file edits and denied shell commands. Node.js checked the files afterward. These examples illustrate one model’s behavior on small tasks.

| Task | Independent check | Outcome |
| --- | --- | --- |
| Fix subtraction in an addition function | `add(3,4) === 7` and `add(-2,2) === 0` | Passed in the recorded run |
| Handle negative odd numbers | `isOdd(-3)` and `isOdd(5)` true, `isOdd(4)` false | Passed |
| Repair reversed clamp bounds | Inputs 0, 4 and 10 with bounds 2 and 8 should return 2, 4 and 8 | Failed. The first edit had invalid syntax. One retry returned no answer and another still used the wrong bounds. |

A green check on **EditFile** confirms the write. Review the diff and run the project tests before accepting a model’s claim that the bug is fixed.

## Windows CLI benchmarks

This comparison uses the **v1.0.1** release download. Each client ran `--version` 51 times on the same laptop. These measurements cover process startup and exit. They exclude interactive sessions, model memory, inference speed and coding quality.

| Windows x64 | Potato Code 1.0.1 | Qwen Code 0.24.4 | Claude Code 2.1.358 |
| --- | ---: | ---: | ---: |
| On disk | **1.90 MiB** | 213.60 MiB | 313.32 MiB |
| First launch in sample | 60.97 ms | 141.26 ms | 119.14 ms |
| Median launch | **36.37 ms** | 152.75 ms | 77.87 ms |
| 95th percentile | 83.01 ms | 389.27 ms | 199.55 ms |
| Highest peak working set | **4.91 MiB** | 33.33 MiB | 19.42 MiB |

### Measurements

[All 153 samples and executable hashes](bench-results.json) were collected on Windows 26H2 x64, build 26300.10248, with an Intel Core i5-9300H. The Potato Code executable came from the public GitHub release ZIP. Its bytes are identical in the ZIP that includes the license. [bench.ps1](bench.ps1) rotates the launch order each round and redirects standard output and error. The first sample uses the existing filesystem cache. Memory is the highest peak working set of each launched process, excluding child processes.

Disk size counts the native executable for Potato Code and Claude Code. For Qwen Code it counts the installed bundle including Node.js. The benchmark invokes the bundled Node executable with `lib/cli-entry.js` directly. User data, downloaded models and external tools are excluded. To repeat the comparison, extract the Windows ZIP into `download` or change the `-Binary` path to your extracted executable. Supply the paths to your installed comparison clients.

```powershell
.\bench.ps1 -Binary .\download\potato-code.exe -Runs 51 `
  -QwenRoot "$env:LOCALAPPDATA\qwen-code\qwen-code" -ClaudeBinary (Get-Command claude.exe).Source
```

Add `-Save` to replace the local JSON report. [Clean-room behavior notes](docs/behavior.md)
