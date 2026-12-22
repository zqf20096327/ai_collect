<a href="https://ls-agents.pages.dev/">
  <img src=".github/assets/hero.webp" alt="Awesome Managed Deep Agents: agent templates for LangSmith, shown as three glass app icons, Sales Agent, Chief of Staff and Agent Ops, over dark purple liquid metal." width="100%">
</a>

<h3 align="center">Open-source agent templates for LangSmith Managed Agents.</h3>

<p align="center">
  Add one to Claude Code, Codex, OpenCode, Gemini CLI or Cursor with one line.<br>
  When you want it running on a schedule or in Slack, deploy the same template to <a href="https://docs.langchain.com/langsmith/python/managed-agents-overview">LangSmith Managed Agents</a>.
</p>

<p align="center">
  <a href="https://github.com/Himanshu-Sangshetti/awesome-managed-deep-agents/stargazers"><img src="https://img.shields.io/github/stars/Himanshu-Sangshetti/awesome-managed-deep-agents?style=flat&color=8b7cf6&labelColor=100e20" alt="GitHub stars"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-b9b4d6?labelColor=100e20" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/works_with-Claude_Code_·_Codex_·_OpenCode_·_Gemini_CLI_·_Cursor-8b7cf6?labelColor=100e20" alt="Works with Claude Code, Codex, OpenCode, Gemini CLI and Cursor">
</p>

<p align="center">
  <a href="https://ls-agents.pages.dev/"><b>Website</b></a> ·
  <a href="#templates"><b>Templates</b></a> ·
  <a href="#run-it-on-langsmith"><b>Run it on LangSmith</b></a> ·
  <a href="CONTRIBUTING.md"><b>Contribute</b></a>
</p>

## Templates

Pick a template and paste its line into a terminal. It needs Node.js 22 or newer. Then ask your agent for something, and it picks the right skill and answers in the chat.

### <img src=".github/assets/icon-sales-agent.png" alt="" width="36" height="36" valign="middle">&nbsp; [Sales Agent](templates/sales-agent)

Prepare an account brief, draft a follow-up, review your pipeline, or get coaching on a call.

```bash
npx skills add Himanshu-Sangshetti/awesome-managed-deep-agents/templates/sales-agent
```

Try: *"Prep me for a sales call with Linear tomorrow."* · [Download ZIP](https://github.com/Himanshu-Sangshetti/awesome-managed-deep-agents/releases/latest/download/sales-agent.zip)

### <img src=".github/assets/icon-chief-of-staff.png" alt="" width="36" height="36" valign="middle">&nbsp; [Chief of Staff](templates/chief-of-staff)

Triage your inbox, catch unanswered commitments, and decide which events are worth your time.

```bash
npx skills add Himanshu-Sangshetti/awesome-managed-deep-agents/templates/chief-of-staff
```

Try: *"What did I promise people this week and not do yet?"* · [Download ZIP](https://github.com/Himanshu-Sangshetti/awesome-managed-deep-agents/releases/latest/download/chief-of-staff.zip)

### <img src=".github/assets/icon-agent-ops.png" alt="" width="36" height="36" valign="middle">&nbsp; [Agent Ops](templates/agent-ops)

Spot changes in failures, latency, cost, and feedback across LangSmith runs.

```bash
npx skills add Himanshu-Sangshetti/awesome-managed-deep-agents/templates/agent-ops
```

Try: *"Check my agents' LangSmith traces for new failures this week."* · [Download ZIP](https://github.com/Himanshu-Sangshetti/awesome-managed-deep-agents/releases/latest/download/agent-ops.zip)

Or add every skill at once: `npx skills add Himanshu-Sangshetti/awesome-managed-deep-agents`

## Run it on LangSmith

Each template is also a complete [LangSmith Managed Agents](https://docs.langchain.com/langsmith/python/managed-agents-overview) project with its own instructions, skills and setup guide. Run it locally first, then deploy it to work on a schedule or in Slack.

<details>
<summary><b>Try the Sales Agent locally</b></summary>

Install [uv](https://docs.astral.sh/uv/getting-started/installation/). The default model uses an Anthropic API key. Model calls can incur charges.

Download and unzip one agent above, then open its folder. To work from the full repository instead, run

```bash
git clone https://github.com/Himanshu-Sangshetti/awesome-managed-deep-agents.git
cd awesome-managed-deep-agents/templates/sales-agent
```

From inside the agent folder, install its dependencies and create your local configuration.

```bash
uv sync
cp .env.example .env
```

Set `ANTHROPIC_API_KEY` in `.env`. Leave `TOOLS_MCP_URL` empty for the first run. Then start the local server and open the Studio link it prints.

```bash
uv run mda dev
```

Try this in a new conversation.

> Draft a follow-up email from these notes. Maria needs single sign-on and audit logs. We agreed to send the security questionnaire by Friday. She asked about a discount, but I haven’t approved one. Our next call is Tuesday at 3 pm.

Look for a draft, the next steps and suggested CRM edits. You decide what to send or update.

</details>

### Make it yours

Each folder in [templates](templates) contains a complete project. The agent reads its role from `instructions.md` and the steps for each task from `skills/<name>/SKILL.md`. We call these repeatable skills **playbooks**. For example, [Call Follow-up](templates/sales-agent/skills/call-follow-up/SKILL.md) describes how to turn meeting notes into a draft without inventing commitments.

- **Change the job.** Edit the instructions and skills in your copy. Run `uv run mda build` in that folder to check the project.
- **Connect apps.** Set `TOOLS_MCP_URL` to a [LangSmith Tool Gateway](https://docs.langchain.com/langsmith/tool-gateway) kit URL. Give the agent read access only to the sources it needs. The skills instruct the agent to draft changes for review. Your connected tools determine its actual permissions.
- **Run on a schedule.** Ask the agent for a recurring task, specify your timezone, and confirm the schedule. A recurring job needs access to fresh data. User preferences and schedule settings live in per-user memory.
- **Use Slack.** Each template includes a Slack channel definition. Review [LangChain’s deployment requirements](https://docs.langchain.com/langsmith/python/managed-agents-quickstart) before running `uv run mda deploy` from the chosen agent’s folder. Deployment creates hosted resources and requires the appropriate workspace permissions.

## Contribute

See [CONTRIBUTING.md](CONTRIBUTING.md) for the template structure and local checks. This is an independent community project.

## License

[MIT](LICENSE). The scheduling tools are adapted from LangChain’s [Persistent Agent](https://github.com/langchain-samples/Persistent-Agent).
