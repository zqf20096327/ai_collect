<p align="center"><img src="site/logo.svg" width="112" alt="SkillAsk logo: an orange S on a white coin"></p>

<h1 align="center">SkillAsk</h1>

<p align="center"><b>It asks before your agent builds.</b><br>
You leave out one detail, and the program breaks on a busy day.<br>
SkillAsk asks for that detail first, then finds a skill that fits or writes one.</p>

<p align="center">
<a href="https://github.com/Ayush1222222/skillask/releases/latest/download/SkillAsk-Setup.exe"><b>Get the app for Windows</b></a> ·
<a href="#install">Add it to your agent</a> ·
<a href="https://ayush1222222.github.io/skillask/">Website</a> ·
<a href="https://ayush1222222.github.io/skillask/gains/">Skill gains</a> ·
<a href="paper/skillask.pdf">Paper</a> ·
<a href="docs/USAGE.md">Docs</a>
</p>

<p align="center">
<a href="https://github.com/Ayush1222222/skillask/actions/workflows/tests.yml"><img src="https://github.com/Ayush1222222/skillask/actions/workflows/tests.yml/badge.svg" alt="Status of the tests"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-ff6a13" alt="MIT license"></a>
<a href="https://www.python.org/downloads/"><img src="https://img.shields.io/badge/python-3.11+-ff6a13" alt="Python 3.11 or newer"></a>
</p>

<p align="center"><img src="docs/images/shop.gif" width="880" alt="Two shops make the same 12 sales. Nobody asked: 3 counted, 4 sold but never counted, 5 crashed. SkillAsk asked first: all 12 counted."></p>

Two programs, the same 12 sales. On the left nobody asked whether several people sell at once. On the right SkillAsk did. The left one is the worst of four, so it's one example and not proof. [How we tested](docs/RESULTS.md)

## How it works

1. You ask your coding agent for something: *"Keep track of the stock in my shop."*
2. SkillAsk asks what you left out: who uses it, how often, what happens when it breaks.
3. It finds a skill that fits, from its own library or from GitHub if you say yes.
4. Your agent starts with your request, your answers and that skill.

A **skill** is a page of instructions that an agent reads before it starts. SkillAsk needs no key, but you can use your own.

## The app

<p align="center"><img src="site/app/question.webp" width="760" alt="The app asks: Will you write the story for each pot, or will someone else do it? Three answers to click, and a coin that shows 58% sure"></p>

[**Download it for Windows**](https://github.com/Ayush1222222/skillask/releases/latest/download/SkillAsk-Setup.exe). Qwen 3.5, an open model, runs inside it on your own computer. Or pick a model of OpenAI, Anthropic, Google Gemini, OpenRouter, Groq, Mistral or DeepSeek with your own key. It works for any kind of request:

- **It lists what only you can decide**, then asks one question at a time. An answer can open a deeper question.
- **It works out how sure it is.** At 80% it stops asking.
- **It takes a skill from its library (440 skills), or writes one from your answers** when none was made for your job.

Windows warns you about it, because it isn't signed: press *More info*, then *Run anyway*. The first start downloads Qwen (2.7 GB). It is best with a graphics card with 4 GB; we tried an RTX 4050 laptop, where the next question takes about 2 seconds. We haven't measured yet whether its skills lead to better programs. [More about the app](docs/USAGE.md#the-app) · [How it decides](docs/ARCHITECTURE.md#how-the-model-decides)

<a name="start-in-3-minutes"></a>

## Add it to your coding agent

This works without the app, also on Mac and Linux. Your agent asks the questions itself.

**1.** Install [uv](https://docs.astral.sh/uv/getting-started/installation/), then run this once to download SkillAsk:

```bash
uvx --from "skillask[mcp] @ https://github.com/Ayush1222222/skillask/archive/refs/heads/main.zip" skillask --help
```

**2.** Add it to your tool.

**Claude Code:**

```bash
claude mcp add --scope user skillask -- uvx --from "skillask[mcp] @ https://github.com/Ayush1222222/skillask/archive/refs/heads/main.zip" skillask mcp
```

**Cursor:** [Add SkillAsk to Cursor](https://cursor.com/en-US/install-mcp?name=skillask&config=eyJjb21tYW5kIjoidXZ4IiwiYXJncyI6WyItLWZyb20iLCJza2lsbGFza1ttY3BdIEAgaHR0cHM6Ly9naXRodWIuY29tL0F5dXNoMTIyMjIyMi9za2lsbGFzay9hcmNoaXZlL3JlZnMvaGVhZHMvbWFpbi56aXAiLCJza2lsbGFzayIsIm1jcCJdfQ%3D%3D)

<details>
<summary><b>Other tools</b></summary>

For Codex, start the line above with `codex mcp add skillask --`. For the Antigravity CLI, use `agy mcp add skillask --`.

For the rest, paste this into the tool's MCP file:

```json
{
  "mcpServers": {
    "skillask": {
      "command": "uvx",
      "args": [
        "--from",
        "skillask[mcp] @ https://github.com/Ayush1222222/skillask/archive/refs/heads/main.zip",
        "skillask",
        "mcp"
      ]
    }
  }
}
```

| Tool | Where to paste it |
|---|---|
| **Claude Code** | `.mcp.json` in the project folder |
| **Cursor** | `~/.cursor/mcp.json`, or `.cursor/mcp.json` for one project |
| **Windsurf** | `~/.codeium/windsurf/mcp_config.json` |
| **Claude Desktop** | `claude_desktop_config.json` in `%APPDATA%\Claude\` (Windows) or `~/Library/Application Support/Claude/` (macOS) |
| **VS Code with Copilot** | `.mcp.json` in the workspace, or `~/.copilot/mcp-config.json` |


</details>

**3.** Start a new session and ask for something you want built.

We tried Claude Code. The other setups come from each tool's documentation, so [tell us what breaks](https://github.com/Ayush1222222/skillask/issues).

## See what was used

Your agent says in one line which skill it got. To see more, ask it:

> Which skill did SkillAsk use?

It tells you the skill, where it came from and what else was found. It also gives you a page with your earlier jobs:

<p align="center"><img src="docs/images/used.png" width="760" alt="The page: You asked, Build me a website for my bakery with an order form. Below it in large letters the skill, bold-full-build, and where it comes from"></p>

In a clone, `skillask used` prints the same and `skillask used --page` opens the page. The list stays on your computer. [What it holds, and how to turn it off](docs/USAGE.md#what-was-used)

## Does it help?

- **Asking helped.** 7 of 8 programs held up with the questions, 1 of 8 without. That is two jobs with a simulated person, and it clearly helped on one of them.
- **Skills didn't help with everyday coding.** 207 of 208 tests passed with a skill, 208 of 208 without.
- **Most of our own skills are not tested yet.** A skill from GitHub is a stranger's text, so read it first.

[All results and their limits](docs/RESULTS.md) · [Skill gains by job and model](https://ayush1222222.github.io/skillask/gains/), from public SkillsBench runs

## More

[App, terminal, hooks and API](docs/USAGE.md) · [MCP server, keys and GitHub skills](docs/MCP.md) · [How it's built](docs/ARCHITECTURE.md) · [Security](SECURITY.md) · [Contributing](CONTRIBUTING.md)

[MIT license](LICENSE). Fonts, scripts and data from others keep their own licenses, in `app/licenses.txt`, in the `licenses` folders of `site/`, `skill-gains/` and `src/skillask/app/`, and in `src/skillask/_used/`.
