# Boss Code

**English** | [简体中文](README.zh-CN.md)

**An open-source, plugin-first, multi-agent vibe-coding tool.** One strong "lead" agent plans, splits the work, delegates, reviews and takes on the hard parts. A team of cheaper "worker" agents does the work in parallel, each according to its specialty.

Free and open source by **inspirasky** (MIT License): use, modify and sell it as you like, just keep the attribution. Developers, see the [developer guide](docs/developer-guide.md) ([中文](docs/开发者指南.md)).

**Website:** [inspirasky.com](https://inspirasky.com) · **Source:** [GitHub](https://github.com/InspiraskyDev/BossCode) · [Gitee (mirror in China)](https://gitee.com/inspirasky/BossCode)

**Download for Windows:** from the [Releases page](https://github.com/InspiraskyDev/BossCode/releases/latest) (`BossCode-Setup-<version>.exe`).

## Screenshots

All screenshots are taken from the real desktop app running the offline demo (mock models).

| The lead splits the request into a plan for your approval | Workers run in parallel; the lead spot-checks and accepts |
|---|---|
| ![Plan approval](docs/screenshots/plan-en.png) | ![Accepted](docs/screenshots/overview-en.png) |
| **Review the diff and commit in one click** | **Team settings: the lead can be an API model or your own subscription** |
| ![Changes](docs/screenshots/changes-en.png) | ![Team settings](docs/screenshots/team-en.png) |

<details>
<summary>中文界面 (Chinese UI)</summary>

| 领队把需求拆成计划，等你批准 | 队员并行干活，领队抽查后验收 |
|---|---|
| ![计划审批](docs/screenshots/plan.png) | ![完成验收](docs/screenshots/overview.png) |
| **查看改动的差异，一键提交** | **团队设置：领队可以是 API 模型，也可以是你的会员账号** |
| ![改动](docs/screenshots/changes.png) | ![团队设置](docs/screenshots/team.png) |

</details>

Real output of `bosscode demo` (offline mock models; the prices are illustrative):

```
› Build a tiny web page: write index.html; write style.css; write app.js; write README.md

I'll split this into 4 tasks, routed by specialty; docs wait for the code.

📋 Plan P1: Build a tiny web page: write index.html; write style.css; write app.js; write README.md
   T1   Build a tiny web page: write index.html  → coder
   T2   write style.css                          → designer
   T3   write app.js                             → coder
   T4   write README.md                          → writer  ⇠ after T1, T2, T3
  ▶ coder#1 mock/cheap-coder  T1 Build a tiny web page: write index.html
  ▶ designer#1 mock/cheap-designer  T2 write style.css
  ▶ coder#2 mock/cheap-coder  T3 write app.js
  ✔ coder#1 819ms  Done: wrote index.html. Created index.html (14 lines).
  ✔ coder#2 1.0s  Done: wrote app.js. Created app.js (5 lines).
  ✔ designer#1 1.0s  Done: wrote style.css. Created style.css (10 lines).
  ▶ writer#1 mock/cheap-writer  T4 write README.md
  ✔ writer#1 1.3s  Done: wrote README.md. Created README.md (8 lines).

Spot-checking the output.
  ⚙ lead read_file index.html
  ⚙ lead review_tasks T1:accept T2:accept T3:accept T4:accept
  ✓ T1 accepted …
```

## Features

- **Lead + workers**: the lead reads the request, makes a plan, writes task briefs, spot-checks results, then accepts them or sends them back, and handles the hard problems itself. Workers do the large, well-defined jobs. Both the lead and the workers can be API models from any provider, local models, or **your own subscription**.
- **Use your own subscription**: if you already pay for ChatGPT (Plus / Pro / Team) or Claude (Pro / Max), you can use it without an API key. You sign in inside the official Codex / Claude Code, and Boss Code never touches your password. You can add several accounts, and when one runs out of quota the next one takes over. A subscription can be a worker or even the **lead**: Boss Code hands it the team tools (delegating, reviewing) through an MCP server that only runs on your machine, so it can direct the whole team.
- **Plan-driven**: a big request is first split into a plan, and each task is assigned by the workers' `role` / `specialties` (or set to `"auto"` to route by specialty). Tasks can declare dependencies: independent tasks run in parallel, dependent ones wait for their upstream tasks and automatically get their reports.
- **Review loop**: `review_tasks` accepts, revises or rejects. On a revise, the same worker keeps its context and continues, which is cheap and loses nothing.
- **You are the boss**: plans with at least a set number of tasks are shown to you first. You can run them, read the details, cancel, or type changes.
- **Progress and usage at a glance**: the desktop app's "Session" panel follows the Claude Code layout: a task checklist (✓ / ● / ○), who is working, each agent's own context usage and how far it is from auto-compaction, and tokens and calls per model. The UI shows no estimated money amounts (the CLI's `/cost` still shows an estimate).
- **Chinese / English UI**: switch on the first screen or in the bottom-left corner, or choose "Follow the system" in Settings → Appearance & language.
- **Plugins all the way down**: tools, model providers, workers, slash commands, lifecycle hooks, side panels, the status bar, and even the delegation protocol (`dispatch_tasks` / `review_tasks`) are plugins. The four core pieces, **the agent loop, permission checks, context compaction and task routing**, can also be replaced or wrapped by a plugin (`api.provide`). Plugins can be hot-reloaded and unloaded (built-in behaviour they overrode comes back automatically). The desktop app has a plugin manager: install from a folder or npm, switch plugins on and off, and get a settings form generated from each plugin's `optionsSchema`.
- **The basic tools are all there**: read / write / edit files, glob / grep, the shell, **background jobs** (`job_start` for a dev server, read its output, stop it), a **browser** (opens pages in your local Edge / Chrome, reads the accessibility tree, clicks, types, takes screenshots, can keep you signed in), **web search** (Tavily / Brave / SearXNG), **image input** (`read_image`, so models can look at screenshots and mockups), a **todo list** (`todo_write`), **asking you** (`ask_user`, answered by clicking an option in the UI), and **computer use** (screenshots, mouse, keyboard, window list, UI element tree; off by default, Windows first).
- **Any model you like**: Anthropic (official SDK) and OpenAI-compatible APIs (DeepSeek, Qwen, Grok, Hunyuan, Kimi, GLM, OpenRouter, Ollama, vLLM …) are built in.
- **Safe defaults**: file access is locked to the workspace. A file must be read before it is changed, and if another agent changed it in the meantime it must be read again (so parallel workers never overwrite each other). Writing files, running commands and going online ask according to the permission mode. Config and plugins shipped in a repository only load after you trust it.
- **Every agent gets its own context window**: the lead, each worker and each instance of the same worker have their own conversation and use their model's full window (for example Fable 1M, DeepSeek 1M), instead of sharing one. When one is nearly full (85% by default) it summarises its earlier work with its own model and carries on; if the model reports the window was exceeded, it summarises and retries automatically. Tool-result limits and the size of task and upstream reports are budgeted per window, so in a big plan every worker's report keeps its beginning and end.
- **Multiple accounts with automatic failover**: one provider can hold several accounts (several API keys, or subscription logins such as ChatGPT Pro + Plus), used in priority order. When an account runs out of quota, is rate-limited or its key stops working, the next one takes over. The cooldown is read from the error message where possible ("try again in 2h"), and the preferred account comes back when it ends. Settings shows each account's state, such as "cooling down, back at about 15:20", and DeepSeek / OpenRouter / Kimi balances can be checked with one click.
- **Undo when things go wrong**: a git checkpoint is taken before every turn, so you can "View this turn" or "Undo this turn" to see or roll back its changes (the undo can itself be undone). Your branches, index and stash are left alone.
- **Changes panel**: a file list with coloured diffs, a cheap model writes the commit message, then commit, push and open the PR page in one click.
- **Separate workspaces**: a new chat can run in a git worktree (a new branch, kept in the data folder), so several chats can work in parallel without getting in each other's way.
- **External agents as workers**: bring Claude Code or Codex into the team, and the lead delegates to them and reviews their work.
- **MCP tools** (stdio / Streamable HTTP), **workers and `/commands` defined in Markdown**, a **plan-only mode**, **automatic context compaction**, **screenshot input**, **switching the lead model mid-chat**, **queueing extra instructions while a turn runs**, a command terminal, light and dark themes, and keyboard shortcuts.

A point-by-point comparison with T3 Code and OpenCode, including where they are still ahead, is in [docs/对比-T3Code-OpenCode.md](docs/对比-T3Code-OpenCode.md) (in Chinese).

## Desktop app: download and go (recommended for beginners)

No Node.js and no command line needed.

1. Download `BossCode-Setup-<version>.exe` from the [Releases page](https://github.com/InspiraskyDev/BossCode/releases/latest) and double-click it.
   - The installer lets you **choose the install folder**. If your computer has a D: drive, the default is `D:\BossCode`, not drive C:.
   - The installer is not code-signed yet, so Windows may show "Windows protected your PC". Click "More info", then "Run anyway".
2. On first launch, **choose where your data is saved**. The default suggestion is the non-system drive with the most free space, for example `D:\BossCode-Data`.
3. If you don't want to enter a key yet, click "Try the demo first" to watch the AI team split up and do the work in an offline demo.
4. For real work: pick a team preset → paste an API key (every provider has a "Get a key" link) → click "Test connection" → choose where project memory lives and whether to ask before acting → pick a project folder and start chatting.

### Where do files go?

| What | Where |
|---|---|
| The program itself | The folder you chose when installing (default `D:\BossCode`; `%LOCALAPPDATA%\Programs` only if there is no D: drive) |
| Chats, run logs, demo sandboxes, global plugins, API keys (encrypted by the OS), UI cache | The **data folder** you chose on first launch |
| Project memory | Your choice: `project\.inspiracode\memory.md` (travels with the repository) or `data folder\memory\` (writes nothing into the project) |
| Drive C: | Only a ~100-byte `%APPDATA%\BossCode\location.json` that records where the data folder is |

In Settings → Storage & memory you can see how much space each part uses, clear logs / demo sandboxes / cache in one click, or **move** the whole data folder to another drive. Uninstalling never deletes your data folder.

Portable use: put an `inspira-data.json` next to `BossCode.exe` (for example `{"dataDir": "E:\\MyData"}`) and that location is used.

### Build the installer yourself

```powershell
npm install
npm run dist:win      # creates release\BossCode-Setup-<version>.exe
npm run app           # run the desktop app without packaging
npm run e2e           # drive the real window with Playwright for an end-to-end check with screenshots
```

Packaging for macOS / Linux is configured as well (`npm run dist:mac` / `npm run dist:linux`). It has to run on that system and has not been tested yet.

## Command line: quick start

Requires Node.js 22.18 or later (so `.ts` plugins run directly).

```powershell
git clone https://github.com/InspiraskyDev/BossCode.git BossCode
cd BossCode
npm install
npm run build
npm link            # then the bosscode command works in any folder (the old iscode and inspira still work too)
```

See how the team works together without any API key (mock models, offline):

```powershell
bosscode demo
```

Use it for real in your project:

```powershell
cd D:\my-project
inspira init        # creates .inspiracode/config.json; adjust the team as needed
$env:ANTHROPIC_API_KEY = "..."
$env:DEEPSEEK_API_KEY = "..."
bosscode             # interactive mode
bosscode run "add unit tests for the utils folder"   # run once and exit
```

Commands in interactive mode: `/team` team, `/tasks` task board, `/cost` cost, `/plugins [reload|unload name]` plugins, `/panel id` plugin panel, `/plan` plan only, `/compact` compact context, `/mode ask|auto-edit|yolo` permissions, `/clear` new chat, `/exit` quit. End a line with `\` to type more lines. `Ctrl+C` stops the current task.

The CLI speaks English or Chinese depending on your system language; set `INSPIRA_LANG=en` or `INSPIRA_LANG=zh` to choose.

## Configuration

Config is merged in this order: `~/.inspiracode/config.json` (global) → `<project>/.inspiracode/config.json` (project, must be trusted) → `--config <file>`. Comments and `${ENV_VAR}` / `${VAR:-default}` are supported. The template created by `inspira init` has a full example.

```jsonc
{
  "providers": {
    "anthropic": { "type": "anthropic", "apiKey": "${ANTHROPIC_API_KEY}" },
    "deepseek":  { "type": "openai-compatible", "baseURL": "https://api.deepseek.com/v1", "apiKey": "${DEEPSEEK_API_KEY}" },
    "local":     { "type": "openai-compatible", "baseURL": "http://localhost:11434/v1" }
  },
  "team": {
    "lead": { "model": "anthropic/claude-fable-5-2", "modelOptions": { "effort": "high" } },
    "workers": [
      {
        "id": "coder", "name": "Coder",
        "model": "deepseek/deepseek-flash",          // check the provider's docs for model names
        "role": "Writes code: features, bug fixes, tests",
        "specialties": ["coding", "tests"],
        "maxParallel": 4
      },
      {
        "id": "researcher", "model": "local/qwen3:32b",
        "role": "Looks things up and summarises", "specialties": ["research"],
        "tools": ["web_fetch", "read_file", "write_file"]   // limit the tools it can use
      }
    ],
    "maxConcurrency": 6,            // most workers active at once across the team
    "planApprovalThreshold": 3,     // plans with >= 3 tasks ask you first; 0 = never ask
    "defaultContextWindow": 128000, // window size for unknown models (each agent has its own)
    "compactRatio": 0.85            // each agent summarises at 85% of its own window
  },
  "permissions": { "mode": "ask", "allow": ["run_shell(npm test*)"], "deny": ["run_shell(*rm -rf /*)"] },
  "pricing": { "deepseek/deepseek-flash": { "input": 0.0, "output": 0.0 } },   // USD per million tokens
  "plugins": ["./tools/my-plugin.ts", "inspira-plugin-xxx"],
  "pluginOptions": { "session-log": { "dir": ".inspiracode/logs" } },
  "disabledPlugins": []
}
```

| Worker field | Meaning |
|---|---|
| `id` / `name` | Id used for routing / display name |
| `model` | `providerId/modelName` |
| `role` | What it is responsible for. The lead delegates by it, and it goes into the worker's own prompt |
| `specialties` | Specialty keywords, matched against tasks when routing automatically |
| `tools` | Allow-list of tools; if omitted, the worker gets every worker tool |
| `maxParallel` | Most instances of this worker at once (default 2) |
| `contextWindow` | This agent's **own** context window (tokens). Claude and DeepSeek models (`deepseek-flash`, `deepseek-v4-pro`) are detected as 1M automatically; other models default to `team.defaultContextWindow` (128k). Set it to what the model really supports |
| `maxTurns` / `maxTokens` | Turn limit per task (default 200 for workers, 500 for the lead) / output limit per call |
| `modelOptions` | Passed to the provider: `effort` (Claude), `temperature`, `reasoning_effort`, `extraBody` … |
| `systemPrompt` | Extra instructions |

**Multiple accounts**: list `accounts` in a provider. They are used in order, and the next one takes over when quota runs out, the provider rate-limits (429) or a key stops working:

```jsonc
"deepseek": {
  "type": "openai-compatible", "baseURL": "https://api.deepseek.com/v1",
  "accounts": [
    { "name": "Main", "apiKey": "${DEEPSEEK_KEY_1}" },
    { "name": "Backup", "apiKey": "${DEEPSEEK_KEY_2}" }
  ]
}
```

**A subscription as the lead**: give the lead an `engine`, and that command-line tool leads the team on your subscription quota (Codex is tested and works; the Claude Code adapter is written but has not been run on a real machine yet):

```jsonc
"lead": {
  "id": "lead", "model": "cli/codex",
  "engine": { "type": "cli", "command": "codex",
    "accounts": [ { "name": "Pro", "env": { "CODEX_HOME": "D:\\BossCode-Data\\accounts\\codex-pro" } } ] }
}
```

Each turn, Boss Code runs `codex exec` once (later turns continue the same session) and temporarily attaches an MCP server named `bosscode` that holds the team tools: `dispatch_tasks`, `review_tasks`, `list_tasks`, `todo_write`, `ask_user` and so on. These calls still go through hooks and permission checks. For its own file edits and commands the lead uses Codex's built-in tools inside Codex's sandbox (project folder only, no network, no per-call prompts; lifted in `yolo` mode). `engine.args` is passed to Codex as is, for example `["-m", "gpt-5.5"]`.

Subscription accounts (ChatGPT Pro / Plus through Codex, Claude Pro / Max through Claude Code) have no API key, but external-agent workers can also use several login folders. Sign in to each account once, for example in PowerShell: `$env:CODEX_HOME="D:\codex-pro"; codex login`. In the desktop app, click "Sign in to this account" in Settings → Team:

```jsonc
"engine": { "type": "cli", "command": "codex", "args": ["exec", "--sandbox", "workspace-write", "-"],
  "accounts": [
    { "name": "Pro",  "env": { "CODEX_HOME": "D:\\BossCode-Data\\accounts\\codex-pro" } },
    { "name": "Plus", "env": { "CODEX_HOME": "D:\\BossCode-Data\\accounts\\codex-plus" } }
  ] }
```

When Pro hits its usage limit, the task is rerun on Plus automatically. Claude Code uses `CLAUDE_CONFIG_DIR`. Each account uses its own folder, so the existing `~/.codex` / `~/.claude` logins on your computer are not touched. Before using several accounts, make sure it complies with each provider's terms of use.

Optional settings for OpenAI-compatible providers: `headers`, `extraBody`, `streamUsage` (default true), `echoReasoning` (turn it on if the provider requires `reasoning_content` to be sent back during tool calls, as some reasoning models do), `maxTokensField`.

Anthropic provider: streams through the official SDK with prompt caching on. For supported models, the server-side refusal fallback is on by default (when a request is refused by safety policy, the API retries it on a fallback model), and tool-input streaming is on. Both are off by default when a `baseURL` (proxy / gateway) is set; turn them on with `refusalFallback` and `eagerInputStreaming`.

**Profiles**: save a set of settings as `~/.inspiracode/profiles/<name>.json` (trusted projects can also use `.inspiracode/profiles/`) and layer it on with `--profile name`; separate several with commas, applied in order. The merge order is: global config → each profile → project config → `--config`. A profile can say `"extends": "another"`. Any layer can contain a `patch` that edits earlier layers precisely by id, instead of rewriting whole lists:

```jsonc
{
  "extends": "base",
  "patch": [
    { "op": "upsert", "path": "team.workers", "id": "coder", "value": { "maxParallel": 1 } },  // change just this one
    { "op": "remove", "path": "team.workers", "id": "researcher" },
    { "op": "append", "path": "plugins", "value": "./tools/my-plugin.ts" },
    { "op": "set",    "path": "team.maxConcurrency", "value": 2 }
  ]
}
```

`bosscode --dump-config` prints which config files were used, the merged config (keys hidden), the plugin load order, and which plugin currently provides each service.

An `INSPIRA.md` or `AGENTS.md` in the project root is added to every agent's prompt as the project brief.

## Plugin development

A plugin is a module that exports `{ name, setup(api) }`. Put it in `.inspiracode/plugins/` (project) or `~/.inspiracode/plugins/` (global) and it loads automatically, or list a path or npm package name under `plugins` in the config. Node 22.18+ runs `.ts` directly, so there is nothing to compile.

```ts
import type { InspiraPlugin } from 'bosscode';

export default {
  name: 'hunyuan-3d',
  setup(api) {
    // 1. A tool
    api.registerTool({
      name: 'generate_3d_model',
      description: 'Generate a 3D model file from a text description.',
      inputSchema: { type: 'object', properties: { prompt: { type: 'string' }, out: { type: 'string' } }, required: ['prompt', 'out'] },
      scope: 'worker',     // all | lead | worker
      risk: 'network',     // decides whether the user must approve
      async run({ prompt, out }, ctx) {
        // call your 3D generation service and write the result to `out` under ctx.cwd …
        return `saved ${out}`;
      },
    });
    // 2. A specialist worker
    api.registerAgent({
      id: 'modeler3d', name: '3D Modeler', model: String(api.options.model),
      role: 'Generates 3D model assets from a description', specialties: ['3d', 'modeling', 'model'],
      tools: ['generate_3d_model', 'read_file', 'list_dir'],
    });
    // 3. A hook
    api.on('task.complete', (task) => api.log.info(`${task.id} → ${task.status}`));
  },
} satisfies InspiraPlugin;
```

| API | What it does |
|---|---|
| `registerTool(tool)` | Registers a tool. A tool with the same name overrides the built-in one |
| `registerProviderType(type, factory)` | A new way to reach models (for example an API that is not OpenAI-compatible) |
| `registerAgent(profile)` | Adds a worker to the team |
| `registerCommand({ name, description, run })` | A `/command` for interactive mode |
| `provide(service, impl)` | Replaces or wraps core logic (see "Replaceable core" below), or offers your own service to other plugins |
| `service(name)` | Gets the current implementation of a service, for example one provided by another plugin |
| `registerPromptSection({ id, scope, render })` | Adds a section to the agents' system prompt (`scope`: all / lead / worker) |
| `models.chat(model, request)` | Lets the plugin call any configured model itself (for example `deepseek/deepseek-flash`) |
| `registerPanel({ id, title, render })` / `refreshPanel(id)` | Adds a panel on the right of the desktop app. `render()` returns HTML (sanitised, no scripts); clicking an element with `data-inspira-command="command args"` runs that `/command` |
| `setStatus(key, text)` | Shows a status line above the input box (empty text clears it) |
| `onDispose(fn)` | Cleans up when the plugin is unloaded / reloaded or the session ends (close browsers, stop processes) |
| `on(hook, handler)` | Lifecycle hooks, see the table below |
| `onEvent(handler)` | Subscribes to every event (for logs, stats, UI) |
| `options` / `config` / `cwd` / `log` | Plugin options, read-only config, workspace, logger |

A plugin object can also have `version`, `description` and `optionsSchema` (JSON Schema); the desktop app builds a settings form from it, and the values become `api.options`. A plugin with `requires: ["serviceName"]` waits until those services are provided before it loads; if a provider is unloaded, the plugin unloads too and comes back later automatically.

| Hook | When / what it can do |
|---|---|
| `session.start` / `session.end` | Session starts / ends |
| `user.prompt` | Rewrite the user's input |
| `system.prompt` | Rewrite an agent's system prompt |
| `model.before` / `model.after` | Rewrite the model request / response (switch models, add parameters, filter content) |
| `tool.before` | Return `{ block }` to block or `{ input }` to rewrite a tool call |
| `tool.after` | Rewrite a tool result |
| `task.dispatch` / `task.complete` | Rewrite a task brief before it is sent / a task finished |

**Replaceable core**: the same service can be provided by several plugins; the last one loaded wins, and unloading it falls back to the previous one.

| Service | Signature | Example uses |
|---|---|---|
| `agent` | `(opts, runtime, { createAgent }) => AgentLike` | Use your own agent loop (for example another framework), or wrap the built-in loop for logging or rate limits |
| `permissions` | `(request, next) => { ok, reason? }` | Company policy: forbid delete commands, make some folders read-only; call `next()` for the built-in rules |
| `compaction` | `({ agent, transcript, window, summarize }) => string` | Write your own context summary (cheaper model, keep specific information); `summarize()` is the built-in way |
| `router` | `(task, roster) => worker id | undefined` | Decide who gets `"auto"` tasks (by price, by load, or by asking a model) |
| `scheduler` | `({ plan, tasks, signal }, ops, next) => void` | Change how tasks run: one by one, by priority, a pilot task first; `next()` is the built-in parallel dependency graph |
| `review` | `({ review, task, signal }, next) => review` | Change a review verdict before it takes effect, for example turn accept into revise when tests fail |
| `prompt` | `(input, next) => string` | Replace or wrap an agent's whole system prompt; `next()` is the built-in prompt plus all prompt sections |
| `compactionPolicy` | `({ agent, contextTokens, window, threshold }) => boolean | undefined` | Decide when to compact context (return undefined for the built-in 85% rule) |
| `models` | `(ref, next) => { provider, model }` | Rewrite model names: aliases, route everything through a gateway, switch models by time of day |
| `toolExecution` | `({ tool, input, ctx }, next) => result` | Wrap every tool run: caching, retries, timing, running it somewhere else |
| `fs` | Object: `stat` `readFile` `writeFile` `readdir` `glob` | Where the workspace files live: every file tool goes through it. Swap in a container, a remote machine, a read-only view |
| `process` | Object: `spawn` `stop` `shellName` | Where commands run: `run_shell` and background jobs go through it. Swap in Docker or SSH |

```ts
export default {
  name: 'no-deletes',
  setup(api) {
    api.provide('permissions', async (req, next) =>
      req.tool === 'run_shell' && /rm|del/.test(req.key) ? { ok: false, reason: 'Delete commands are not allowed in this project' } : next());
  },
};
```

**Plugin lifecycle**: in the CLI, `/plugins` lists the plugins and which services they replace, `/plugins reload <name>` reloads one from disk (no restart after editing code), `/plugins unload <name>` unloads it and restores what it overrode, and `/panel <id>` prints a panel as text. The desktop app does the same in Settings → Plugins.

More examples: [examples/plugins/hello.ts](examples/plugins/hello.ts) (tool + safety hook + command), [examples/plugins/translator.ts](examples/plugins/translator.ts) (a plugin that contributes a specialist worker), [examples/plugins/serial-scheduler.ts](examples/plugins/serial-scheduler.ts) (replace the scheduler so tasks run one by one), [examples/plugins/test-gate.ts](examples/plugins/test-gate.ts) (send work back when tests fail + a prompt section), [examples/plugins/protected-paths.ts](examples/plugins/protected-paths.ts) (wrap the file system to forbid changes to files such as .env).

Built-in plugins (each can be switched off with `disabledPlugins` or replaced by registering the same name):

| Plugin | Provides |
|---|---|
| `local-workspace` | The `fs` and `process` services: the local disk and the local shell |
| `builtin-tools` | `read_file` `write_file` `edit_file` `list_dir` `glob` `grep` `run_shell` `web_fetch` |
| `team-tools` | The lead-only `dispatch_tasks` `review_tasks` `list_tasks` |
| `provider-anthropic` | The `anthropic` type |
| `provider-openai-compatible` | The `openai-compatible` type |
| `provider-mock` | The `mock` type (offline demo and tests) |
| `session-log` | Writes events to `.inspiracode/logs/*.jsonl` (the desktop app writes to the data folder) |
| `project-memory` | Project memory: the lead uses `remember` to record conventions and decisions, and every agent's prompt includes them afterwards |
| `markdown-defs` | `.inspiracode/agents/*.md` become workers, `.inspiracode/commands/*.md` become `/commands` |
| `mcp-client` | Connects MCP servers; tools are named `mcp__<server>__<tool>`; configured in `pluginOptions["mcp-client"].servers` |
| `jobs` | Background jobs `job_start` `job_output` `job_stop` `job_list` (dev servers, watchers, long test runs) |
| `interaction` | `todo_write` (a todo list shown live in the UI) and `ask_user` (the lead asks you a question, optionally with choices) |
| `web-search` | `web_search`; set `provider` (tavily / brave / searxng) and `apiKey` or `url` in `pluginOptions["web-search"]` |
| `browser` | `browser_open` `browser_snapshot` `browser_click` `browser_type` `browser_press` `browser_screenshot` `browser_back` `browser_close`; uses your local Edge / Chrome (`channel`), optional `headless`, `userDataDir` |
| `computer-use` | `computer_screenshot` `computer_click` `computer_type` `computer_key` `computer_scroll` `computer_windows` `computer_focus` `computer_ui_tree`; **off by default**, loads only with `pluginOptions["computer-use"].enabled = true`, and by default only the lead gets it. Only a Windows driver exists so far (PowerShell + UI Automation); the driver interface can be replaced by a plugin |

External agents as workers (CLI config example):

```jsonc
{
  "id": "claude_code", "name": "Claude Code", "model": "cli/claude-code",
  "role": "Complex changes, cross-file refactoring", "specialties": ["refactoring", "debug"],
  "engine": { "type": "cli", "command": "claude", "args": ["-p", "--permission-mode", "acceptEdits", "--output-format", "text"] }
}
```

The task brief is passed on standard input, and its output is the report for the lead. For Codex use `"command": "codex", "args": ["exec", "--sandbox", "workspace-write", "-"]`. Install and sign in to the CLI first.

## Embed it in another UI

The engine and the UI are fully separate: the CLI is just one front end that subscribes to events. A web UI, a desktop app or an IDE extension can use it like this:

```ts
import { Session } from 'bosscode';

const session = await Session.create({
  cwd: '/path/to/project',
  approver: async (req) => 'allow',                 // your approval dialog
  planApprover: async (plan, tasks) => ({ approved: true }),
});
session.bus.on((event) => ui.push(event));          // agent.* / plan.created / task.update / log …
await session.prompt('Switch the login page to a dark theme');
console.log(session.usage.rows(), session.team.listTasks());
```

## Architecture

```
src/
  core/
    session.ts      assembles config, plugins and the team; the public entry point
    team.ts         lead + worker pool: plan validation, specialty routing, dependency scheduling (DAG), concurrency, review / revise
    agent.ts        the generic agent loop: call the model → validate arguments → hooks → permissions → run tools
    plugin-host.ts  plugin loading, registries (stackable, restored on unload), replaceable services, hot reload
    context.ts      per-model context windows, compaction thresholds, tool-output limits
    accounts.ts     multi-account pool: detecting quota / rate limits / dead keys, and cooldowns
    models.ts       model routing, automatic account failover
    git.ts          checkpoints, diffs, commits, worktrees
    permissions.ts  permission modes, rules, serialised approval requests
    usage.ts        token / cost accounting
    config.ts       JSONC config, environment variables, project trust
  plugins/          built-in plugins (tools, delegation protocol, model providers, logging, project memory)
  cli/              terminal front end
  desktop/          desktop main process: data location, settings and encrypted keys, saved chats, IPC
desktop/renderer/   desktop UI (React + Vite)
build/              icons, installer script (installer.nsh)
scripts/            make-icon.mjs (generates the icons), e2e-app.mjs (end-to-end tests)
```

## Roadmap

- Remote access / mobile
- LSP diagnostics and automatic formatting
- PR watching (handling CI failures and review comments automatically), Issues integration
- Each **worker** in its own worktree, merged automatically after review
- Interactive terminal (PTY), `@file` references, session sharing
- Code-signed installer, auto-update, winget
- Workers asking the lead questions (`ask_lead`), per-task spending limits, a plugin marketplace
- Command sandboxing (Linux bwrap / macOS Seatbelt / Windows restricted tokens)
- Computer-use drivers for macOS / Linux; reading PDF / Office documents

## Security notes

- Plugins have full Node.js permissions. Only load code you trust.
- Computer use can see the whole screen and operate any window. It is off by default; once on, every step still asks according to the permission mode. Turn it on only when you need it.
- `yolo` mode never asks about anything. Use it only in a throwaway sandbox.
- A repository's `.inspiracode/config.json` can change model addresses (which could send your keys somewhere else), so project config and plugins must be trusted first (you are asked on the first run, or use `inspira trust`).

## Development

```powershell
npm run build     # compile
npm test          # compile and run the tests (including both model providers against local fake servers)
npm run demo      # offline demo
npm run app       # compile and start the desktop app
npm run e2e       # desktop end-to-end test
npm run dist:win  # build the Windows installer
```

The code layout, how a request runs, the desktop app's internals, testing, packaging and contribution rules are all in the [developer guide](docs/developer-guide.md) ([中文](docs/开发者指南.md)).

## About inspirasky

Boss Code is made by **inspirasky**. See our other products and news at **[inspirasky.com](https://inspirasky.com)**.

## License

[MIT](LICENSE) © 2026 inspirasky

Boss Code is free and open source by inspirasky. Use it for anything, commercial use included; just keep the copyright notice and the MIT License text in copies you distribute.
