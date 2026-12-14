# Community Templates for LangSmith Managed Agents

An open-source directory of agent templates for [LangSmith Managed Agents](https://docs.langchain.com/langsmith/python/managed-agents-overview). Pick a template, try it locally with your own data, or contribute one for a task your team does often.

[Browse the directory](https://ls-agents.pages.dev/) · [Contribute a template](CONTRIBUTING.md)

## Available templates

Each template is a complete project with its own instructions, skills, and setup guide. You can run it independently before connecting any apps.

| Agent | Built-in skills | Download |
| --- | --- | --- |
| [Sales Agent](templates/sales-agent) | Prepare an account brief, draft a follow-up, review your pipeline, or get coaching on a call. | [Sales Agent ZIP](https://github.com/Himanshu-Sangshetti/managed-deep-agents-templates/releases/latest/download/sales-agent.zip) |
| [Chief of Staff](templates/chief-of-staff) | Triage your inbox, catch unanswered commitments, and decide which events are worth your time. | [Chief of Staff ZIP](https://github.com/Himanshu-Sangshetti/managed-deep-agents-templates/releases/latest/download/chief-of-staff.zip) |
| [Agent Ops](templates/agent-ops) | Spot changes in failures, latency, cost, and feedback across LangSmith runs. | [Agent Ops ZIP](https://github.com/Himanshu-Sangshetti/managed-deep-agents-templates/releases/latest/download/agent-ops.zip) |

## Try Sales Agent

Install [uv](https://docs.astral.sh/uv/getting-started/installation/). The default model uses an Anthropic API key. Model calls can incur charges.

Download and unzip one agent above, then open its folder. To work from the full repository instead, run

```bash
git clone https://github.com/Himanshu-Sangshetti/managed-deep-agents-templates.git
cd managed-deep-agents-templates/templates/sales-agent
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

## Make it yours

Each folder in [templates](templates) contains a complete project. The agent reads its role from `instructions.md` and the steps for each task from `skills/<name>/SKILL.md`. We call these repeatable skills **playbooks**. For example, [Call Follow-up](templates/sales-agent/skills/call-follow-up/SKILL.md) describes how to turn meeting notes into a draft without inventing commitments.

- **Change the job.** Edit the instructions and skills in your copy. Run `uv run mda build` in that folder to check the project.
- **Connect apps.** Set `TOOLS_MCP_URL` to a [LangSmith Tool Gateway](https://docs.langchain.com/langsmith/tool-gateway) kit URL. Give the agent read access only to the sources it needs. The skills instruct the agent to draft changes for review. Your connected tools determine its actual permissions.
- **Run on a schedule.** Ask the agent for a recurring task, specify your timezone, and confirm the schedule. A recurring job needs access to fresh data. User preferences and schedule settings live in per-user memory.
- **Use Slack.** Each template includes a Slack channel definition. Review [LangChain’s deployment requirements](https://docs.langchain.com/langsmith/python/managed-agents-quickstart) before running `uv run mda deploy` from the chosen agent’s folder. Deployment creates hosted resources and requires the appropriate workspace permissions.

## Contribute

See [CONTRIBUTING.md](CONTRIBUTING.md) for the template structure and local checks. This is an independent community project.

## License

[MIT](LICENSE). The scheduling tools are adapted from LangChain’s [Persistent Agent](https://github.com/langchain-samples/Persistent-Agent).
