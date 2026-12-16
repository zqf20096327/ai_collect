# GitHub Copilot Evals (Preview)

Test your GitHub Copilot skills, custom agents, and local MCP tools across
Copilot CLI, GitHub Copilot App, VS Code, and Visual Studio. Create repeatable
checks from real tasks, run them locally, and compare saved results after every
edit.

**[Website & Docs (aka.ms/evals)](https://aka.ms/evals)** ·
**[Getting started](https://github.github.com/evals/getting-started/)** ·
**[VS Code extension](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-evals)** ·
**[Visual Studio extension](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-evals-visualstudio)** ·
**[Marketplace starter](https://github.com/github/plugin-marketplace-starter)**

An **eval** is a repeatable test of AI work: give Copilot a task, define what a
good result looks like, and check what happened.

![Evals Canvas showing a saved no-AI example run with passing and failing checks and expected versus observed output](https://github.github.com/evals/images/workbench-results.png)

*Inspect pass/fail checks, expected versus observed output, and run traces in Evals Canvas.*

- **Test your customizations:** verify **skills** (`SKILL.md`), **custom agents**
  (`*.agent.md`), and **local MCP tools** with deterministic checks and scored
  graders.
- **Author fast:** draft evals with Copilot via `/eval create`, natural-language
  skills, or **Evals Canvas**.
- **Inspect evidence:** review pass/fail checks, outputs, usage measurements,
  and conversation traces in **Results**.
- **Compare changes:** diff two saved runs side by side in **Compare** with no
  AI calls, or test a task with and without a skill.

![Create an eval form in Evals Canvas bound to a sample release-notes skill](https://github.github.com/evals/images/workbench-create.png)

*Guided eval authoring in Evals Canvas for a sample `release-notes` skill.*

![Side-by-side comparison of two saved example runs in Evals Canvas showing improved pass counts](https://github.github.com/evals/images/product-canvas.png)

*Compare two saved runs side by side to spot improvements and regressions.*

---

## Install

### GitHub Copilot CLI and Copilot App

- **Copilot CLI:**
  ```text
  copilot plugin marketplace add github/evals
  copilot plugin install eval@github-copilot-evals
  ```
  In a trusted folder, run `/settings experimental on` for `/eval` commands and
  **Evals Canvas**, then `/eval help`. Without experimental mode, ask for the
  six skills in plain language. Update with
  `copilot plugin marketplace update github-copilot-evals` and
  `copilot plugin update eval@github-copilot-evals`. Release archives include a
  local marketplace descriptor for offline use.
- **GitHub Copilot App:** open **Customize > Browse > Plugins > Add > Manage
  marketplaces...**, add `github/evals`, and install **eval** from
  **github-copilot-evals**.

### VS Code and VS Code Agents

- **VS Code editor:** install
  [GitHub Copilot Evals](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-evals)
  (`GitHub.copilot-evals`, publisher **GitHub**) for the sidebar, Canvas, native
  tools, and bundled skills.
- **Standalone Plugin:**
  - **Stable (`github/evals`):** [Add marketplace](vscode://chat-plugin/add-marketplace?ref=github%2Fevals) (`vscode://chat-plugin/add-marketplace?ref=github%2Fevals`) · [Install eval Plugin](vscode://chat-plugin/install?source=github%2Fevals&plugin=eval) (`vscode://chat-plugin/install?source=github%2Fevals&plugin=eval`)
  - **Prerelease (`github/evals#plugin-preview`):** [Add preview marketplace](vscode://chat-plugin/add-marketplace?ref=github%2Fevals%23plugin-preview) (`vscode://chat-plugin/add-marketplace?ref=github%2Fevals%23plugin-preview`) · [Install preview eval Plugin](vscode://chat-plugin/install?source=github%2Fevals%23plugin-preview&plugin=eval) (`vscode://chat-plugin/install?source=github%2Fevals%23plugin-preview&plugin=eval`)
- **VS Code Agents or older builds:** open **Chat: Open Customizations > Browse >
  Configure Marketplaces > Add Marketplace**, add `github/evals` (or
  `github/evals#plugin-preview`), and install **eval** from
  **github-copilot-evals**.

### Visual Studio

Install
[GitHub Copilot Evals for Visual Studio](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-evals-visualstudio)
(`GitHub.copilot-evals-visualstudio`, publisher **GitHub**) for Visual Studio
2022 (17.14+) and 2026 (18.x).

Start a team plugin marketplace with sample evals from
[`github/plugin-marketplace-starter`](https://github.com/github/plugin-marketplace-starter).

<a id="runner-setup"></a>

## Prerequisites

Open **Evals Canvas > Settings > Advanced > Install eval runner** (or **GitHub
Copilot Evals: Set up test runner** in VS Code). Run `/eval setup` to configure
eval folders and suites.

| Dependency | Minimum | Used for |
| --- | --- | --- |
| Node.js | 24.0.0 (CLI Plugin) / 22.15.0 (VS Code) | Local plugin and runner execution |
| `@microsoft/vally-cli` | 0.22.0 | Eval validation and execution |
| GitHub Copilot CLI | 1.0.85 | Native custom-agent and MCP execution |
| Git | 2.28.0 | Native run isolation |

## Quick start

1. Open a trusted project, sign in to Copilot, and run `/eval create` (or open
   **Evals Canvas**).
2. Pick a skill, custom agent, or local MCP tool, describe a passing result, and
   save.
3. Run `/eval run` (or **Run eval** in Canvas) and approve the run.
4. Review outputs and traces with `/eval review` or **Results**, then compare
   edits with `/eval compare`.

See [Getting started](https://github.github.com/evals/getting-started/).

## Skills and commands

Ask in plain language on any Plugin host, or use `/eval` commands in Copilot CLI
and Copilot App (`user-invocable: false` keeps skills model-invocable without
duplicating `/eval` in slash menus):

| Skill | Command | Purpose |
| --- | --- | --- |
| `create` | `/eval create` | Draft, validate, and save a new eval. |
| `review` | `/eval review` | Review an eval and saved results (read-only). |
| `improve` | `/eval improve` | Save a revised eval copy. |
| `run` | `/eval run` | Prepare and run a saved eval. |
| `compare` | `/eval compare` | Compare saved runs or test with/without a skill. |
| `setup` | `/eval setup` | Configure eval paths and test suites. |

Also included: **Evals Canvas**, three `.automation.md` blueprints
(`eval-health-review`, `eval-smoke-run`, `eval-skill-compare`), and an optional
`copilot-evals` MCP server (`dist/mcp/server.mjs`, protocol `2026-07-28`, off by
default; pass `--no-skills` if your client loads plugin skills). Verify an
extracted release ZIP with `node scripts/verify.mjs`.

## Runs, costs, and safety

- **Separate save and run:** Saving, validating, and comparing saved runs make
  no model calls.
- **Run approvals:** Runs and grader tests disclose execution effects and
  token/credit costs before starting, with **Allow once**, **Allow for this
  session**, or **Always allow**.
- **Permissions and evidence:** Setup scripts, tools, custom graders, and AI
  judges can run code and incur charges under local permissions.
  A passing check doesn't guarantee the AI will get it right every time.
- **Saved results:** Saved in your project by the eval runner; run details stay
  private outside it. Review before sharing.

## Telemetry and privacy

Standalone Plugin telemetry is enabled by default in released versions. It
records component activation, Evals workflow requests, approval dispositions,
operation outcomes, and error categories, with durations and observed trial
counts. Events also include basic environment and version information and may
include an optional pseudonymous device identifier and hashed session
identifier. These identifiers are pseudonymous, not anonymous.

Telemetry events do not include source code, prompts, model outputs, project
paths, repository names, or raw error messages. Saved evaluation results remain
local and are not exported as product analytics.

To turn off standalone Plugin telemetry, set any one of these environment
variables before starting the host application:

- `COPILOT_EVALS_TELEMETRY=off`
- `DO_NOT_TRACK=1`
- `OTEL_SDK_DISABLED=true`

When the Plugin identifies an editor host, it does not send its own telemetry
without an explicit host-consent bridge; no such bridge is currently
implemented. The VS Code extension's separate telemetry follows VS Code's
`telemetry.telemetryLevel` setting. Turning off telemetry does not turn off
evals or delete saved results.

See `packages/plugin/TELEMETRY.md` in the release archive, the
[GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-privacy-statement),
and the
[Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement).

## License

This project is source available under the GitHub Limited Use Source License. It
is not open-source software. You may inspect and contribute to the code and use
it internally with Authorized Tooling, but you may not monetize it, offer it as a
product or service, or use it with unauthorized tooling. By submitting a
contribution, you agree to the contribution terms in Section 6 of the License.
See [LICENSE](./LICENSE) for the full terms.

## Maintainers

The GitHub Copilot Evals team (@github/code-ai-evals) maintains this project. See
[CODEOWNERS](.github/CODEOWNERS).

## Support

See [SUPPORT.md](SUPPORT.md) or [open an issue](https://github.com/github/evals/issues).
To report a security issue, follow [SECURITY.md](SECURITY.md) instead of opening
a public issue.

## Acknowledgement

GitHub Copilot Evals runs evals with Microsoft's Vally eval engine and builds on
the open source projects listed in
`packages/plugin/THIRD-PARTY-NOTICES.txt` in the release archive.
Thank you to everyone who maintains them.
