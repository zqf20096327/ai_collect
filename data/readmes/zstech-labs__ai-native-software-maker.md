# AI-Native-Software-Maker

**Who it's for:** product managers and business people who can't code, but have a real process they want turned into working software.

**What it solves:** turns one vague sentence — "I want to build X" — into running, tested, shippable software.

**How to install:**

```bash
git clone https://github.com/zstech-labs/ai-native-software-maker.git
cp -r ai-native-software-maker ~/.workbuddy/skills/
```

Or upload this folder (or the release zip) as a skill in Doubao's **"New Work Task" mode** (新工作任务 → Skills → Upload skill), or paste `prompts/qwen-prompt.md` into Qwen Office. See [How to import](#how-to-import-into-an-ai-tool) for every supported tool.

> **You think, I do.** — an end-to-end AI-native software delivery skill.

## What it does

Turns a vague "I want to build X" or "my current process is a pain" into working, tested, delivered software. Core discipline: **no code until the requirements are complete, no code until the process is optimized**; first dig out the real needs, then optimize the process, and only then code, test, and release.

## Key features

- Six-stage delivery workflow: requirements → current process → AI-native process → code & cases → testing → release, with a confirmation gate at every stage
- When to use and when not to: non-applicable cases called out (one-off data scripts, single-point bug fixes in an existing system, fixed PRDs, pure documents) with a counter-example table
- Lightweight mode for small requests: Stages 1–3 merge into one lightweight requirement sheet confirmed once; the control, real-verification, and version floors stay
- Failure-pattern library (FP-01–FP-12): real rework patterns — symptom, common misjudgement, root cause, early signal, handling — to match against when the same problem keeps coming back
- Interview and requirements method: four-step interview funnel, three fake-requirement tests, audience-specific interview strategies, a user persona carried through to implementation
- Requirements written in business semantics only: control and format wording from the user is an implementation claim, stripped and recorded in Stage 1; the AI decides the control form in Stage 4
- Control discipline for non-technical users: choose controls and combinations right in the first version, make values flow back to the display and save correctly, verify with behavior-level cases
- Runtime-channel check: before coding, check which control interactions and runtime constraints the user's actual channel supports; click through every control in that channel; write the check tables to disk with the code
- Real-channel smoke gate: running in the real environment is what counts as tested; every main flow keeps raw evidence; anything unverified is marked "unverified" and never claimed as passing
- Honest and gentle wording: no jargon for non-technical users — just "I can't verify this one for you; here is how you can check"
- Traceability authenticity: every Must requirement points to a real existing case / smoke / UAT record; verification coverage must be 100%
- UAT tiered by technical background: technical reviewers get root causes, non-technical reviewers only check "everything clickable, flow completes"; no technical boundary traded for a pass
- Artifact version chain and diagnostics: version agrees everywhere, one delivery package, raw failures kept in a log
- Testing and delivery: code and cases in sync, five-layer testing with a metrics report, local delivery by default with an on-disk doc pack
- Borrows from international consulting firms' delivery methodology: staged confirmation, business cases, requirements traceability matrix

## Directory structure

```
AI-Native-Software-Maker/
├── SKILL.md                     # Main workflow (skill entry point)
├── references/
│   ├── interview-design.md      # Interview design, fake-requirement identification, implementation-claim rewriting
│   ├── requirement-mining.md    # Questioning toolkit and output templates
│   ├── ai-native-principles.md  # AI-native process optimization principles
│   ├── ui-control-selection.md  # Control selection, value-flow-back, runtime-channel check (control interaction + runtime constraints), anti-patterns, coding self-check list
│   ├── test-case-template.md    # Test cases (incl. channel click-through and real-channel smoke specialties), tiered UAT checklist, defect record template
│   ├── release-checklist.md     # Release checklist and delivery doc pack template
│   └── failure-patterns.md      # Failure-pattern library (FP-01–FP-12) from real rework records
├── scripts/
│   └── check_skill.py           # Self-test baseline + prompt consistency checker (repo only; not inside install bundles)
├── prompts/
│   ├── doubao-prompt.md         # Chat-environment edition — for Doubao's "New Chat" mode (新对话) / agents without skill upload (the "New Work Task" mode can upload the skill, see Method 2)
│   ├── qwen-prompt.md           # Chat-environment edition — paste into Qwen Office (no local execution assumed)
│   └── local-agent-prompt.md    # Local-execution edition — for agents that run code/tests but have no skills directory
└── README.md
```

## Six-stage workflow

| Stage | Goal | Output |
|------|------|--------|
| 1. Requirements | Interview to clarify real needs, drop fake needs, strip implementation claims | Requirement list (business semantics only) + success criteria + drop record + stripping record |
| 2. Current process | Restore the AS-IS | Current process + pain-point list |
| 3. AI-native optimization | Design the TO-BE process | New process + human-AI division + interaction-constraint list |
| 4. Code & test cases | Implement + write tests in sync + control & value-flow-back self-check + runtime-channel check and click-through | Code + test cases + channel check table |
| 5. Software testing | Auto-run tests + real-channel smoke + coverage gate + value-flow-back verification + channel click-through + tiered UAT + defect loop | Comprehensive test report (metrics + smoke evidence + root causes) |
| 6. Publish & deliver | Local delivery (default) / deployment / online app | Release artifact + delivery doc pack (on disk) |

For a small request that meets all four conditions (one requester who is also the only user, one function, no external accounts or payments, requirements already clear), the **lightweight mode** merges Stages 1–3 into one lightweight requirement sheet confirmed once; Stage 4–6 verification floors are never lifted.

## Single source of truth for rules (since v1.2.0)

Each rule is written once. To change a rule, edit only its source, then check that the references still hold:

| Content | Location | Role |
|---|---|---|
| Rules, disciplines, gates | `SKILL.md` stages | **Single source of truth**: what must be done and what is forbidden is defined once, here |
| Templates / tables / checklists / cases | `references/*.md` | Execution material only; no rule text restated; points back to the matching stage in `SKILL.md` |
| Chat-environment condensed editions | `prompts/*.md` | Standalone paste-ables for environments without a skill directory; rules share the same source as `SKILL.md`, which prevails on conflict; the Iron rules section is only a rule index |
| Capability description | `README.md`, expert description | Describes capabilities only; defines no rules |

The repository also ships a zero-dependency maintenance script, `scripts/check_skill.py` (not included in install bundles). Run `python3 scripts/check_skill.py` after changing a rule: it verifies the version fields, the six stages and named disciplines, that every `references/` file is listed, that the three prompts' iron rules agree and cover every rule anchor, README / CHANGELOG / expert-pack versions, installed copies, and packaged artifacts. Use `--only prompts` for prompt consistency alone (S-06).

## Compatibility & triggers

Two delivery forms, chosen by what the tool can actually read. **If the tool can read a `SKILL.md` directory, install the folder — do not paste a prompt.** The folder loads progressively (`description` → `SKILL.md` → only the reference files actually referenced), so you keep all seven reference documents instead of a condensed summary.

### Skills-capable tools — install the folder

| Tool | Install location | What to say to trigger it |
|------|------------------|---------------------------|
| **WorkBuddy** | Import the `.skill` bundle, or copy the folder to `~/.workbuddy/skills/` | "Build a small tool / optimize a process / hand this process to AI" |
| **Doubao — "New Work Task" mode** (新工作任务, desktop) | Switch to 新工作任务 → Skills → **Upload skill**; drag in the folder (or a zip) containing `SKILL.md` | Describe your business scenario in plain words |
| **Claude Code** | `~/.claude/skills/` (personal) or `.claude/skills/` (project) | Describe your business scenario in plain words |
| **GitHub Copilot** (VS Code) | Project: `.github/skills/`, `.claude/skills/`, `.agents/skills/`. Personal: `~/.copilot/skills/`, `~/.claude/skills/`, `~/.agents/skills/` | Describe your business scenario in plain words |
| **Trae** | Project: `.trae/skills/`. Global: `~/.trae-cn/skills`. Or upload the zip via Settings → Skills | Describe your business scenario in plain words |
| **Cursor** | `.cursor/skills/` | Describe your business scenario in plain words |
| **Codex CLI** | `.agents/skills/` | Describe your business scenario in plain words |

### Prompt-only tools — paste the text

These environments have no skills directory, and usually no way to touch your local filesystem. The workflow is therefore condensed into one pasteable file — roughly 12% the size of the full skill. It works, but the reference depth is gone.

| Tool | Paste this | What to say to trigger it |
|------|------------|---------------------------|
| **Doubao — "New Chat" mode** (新对话) / agents without skill upload | `prompts/doubao-prompt.md` into an agent's persona | Describe your business scenario in plain words |
| **Qwen Office** | `prompts/qwen-prompt.md` into an agent's persona | Describe your business scenario in plain words |
| **ChatGPT / GPTs / web agents** | `prompts/local-agent-prompt.md`, or `prompts/doubao-prompt.md` if the instructions field rejects long text | Describe your business scenario in plain words |

> Doubao's "New Work Task" mode (新工作任务) can upload the whole skill folder — use that instead of pasting. The prompt carries only about 12% of the method.

### One install, several tools

- `~/.claude/skills/` is read by **both** Claude Code and GitHub Copilot — install once, both pick it up.
- `.agents/skills/` is the cross-tool open-standard directory ([agentskills.io](https://agentskills.io)) read by Copilot, Trae and Codex. In Trae, enable the `.agents` skills directory switch first (Settings → Skills).

## How to import into an AI tool

> **Decide the delivery form first.** If the tool can read a `SKILL.md` directory (WorkBuddy, Doubao's "New Work Task" mode, Claude Code, Copilot, Trae, Cursor, Codex), install the whole folder or upload the skill — the prompt editions are not needed there, and they carry only about 12% of the method. Only for tools without a skills directory: `doubao-prompt.md` / `qwen-prompt.md` are **chat-environment editions** (the AI gives you complete code plus run commands, you execute them and paste results back), and `local-agent-prompt.md` is the **local-execution edition** for agents that write to disk and run tests on their own but have no skills mechanism.

### Method 1: import into WorkBuddy

1. Download this repo (or copy `SKILL.md` + the `references/` directory).
2. Put the whole folder into the skills directory: `~/.workbuddy/skills/` (the directory name must match the `name` in `SKILL.md`, i.e. `ai-native-software-maker`). Optional: also copy it to `~/workbuddy/skill/` for direct browsing in Finder.
3. Mention a scenario like "build a small tool / optimize a process / hand the process to AI" and the skill auto-triggers.

You can also import the `.skill` bundle with one click.

### Method 2: import into Doubao

**Doubao's "New Work Task" mode (新工作任务) supports uploading a skill package — prefer that**, because `SKILL.md` and all seven `references/` files take effect together:

1. Open the Doubao desktop app and switch to the **新工作任务** ("New Work Task") mode (the standalone Doubao Work client opens in this mode).
2. Open the Skills entry → **+ Add** → **Upload skill**.
3. Drag in the whole `ai-native-software-maker` folder (or the release zip). The folder / archive must contain `SKILL.md`, and the top-level folder name must match `name` in `SKILL.md` (`ai-native-software-maker`).
4. In a task, type `/` or `@` to pick the skill, or just describe your business scenario.

Fall back to pasting the prompt only in Doubao's **"New Chat" mode** (新对话) — or when you don't want to upload the skill:

1. Open `prompts/doubao-prompt.md`.
2. Select all and copy its contents.
3. Create an agent in Doubao's 新对话 ("New Chat") mode and paste it into the "persona / prompt" field. This carries the main workflow only — reference depth is lost.

### Method 3: import into Qwen Office

1. Open `prompts/qwen-prompt.md`.
2. Select all and copy its contents.
3. Create an agent in Qwen Office (Tongyi Qianwen office suite) and paste it into the "persona / prompt" field.

### Method 4: import into any Skill-capable tool (Claude Code / Copilot / Cursor / Codex)

These tools read skills from a directory. Copy the whole folder into it — **the folder name must match `name` in `SKILL.md`** (i.e. `ai-native-software-maker`), otherwise the tool silently refuses to load it:

```bash
# Claude Code (personal) — this location is also read by GitHub Copilot
cp -r ai-native-software-maker ~/.claude/skills/

# GitHub Copilot (project level, shared with the team)
mkdir -p .github/skills && cp -r ai-native-software-maker .github/skills/

# Cursor (project level)
mkdir -p .cursor/skills && cp -r ai-native-software-maker .cursor/skills/

# Codex CLI / any agent reading the open .agents directory (project level)
mkdir -p .agents/skills && cp -r ai-native-software-maker .agents/skills/
```

Follows the [Agent Skills](https://agentskills.io) open standard, so any tool that reads `SKILL.md` + `references/` works the same way.

### Method 5: import into Trae

Trae offers three import paths, and **they are not equivalent**:

1. **Upload a zip (recommended).** Settings → Skills → Create → upload a zip of this folder. Trae unpacks the whole directory, so `references/` survives. Build the zip yourself:
   ```bash
   zip -r ai-native-software-maker.zip ai-native-software-maker
   ```
2. **Copy into the skills directory.** Project: `.trae/skills/`; global: `~/.trae-cn/skills` (Windows: `%userprofile%/.trae-cn/skills`).
3. **Avoid the three-field form.** Trae's Create Skill panel only accepts name / description / instructions. Pasting `SKILL.md` there silently drops all seven reference files, leaving a great workflow with none of its supporting method.

## Upload to GitHub

```bash
git init
git add .
git commit -m "feat: AI-Native-Software-Maker skill"
git branch -M main
git remote add origin <your repo URL>
git push -u origin main
```

## Changelog

Current version: **v1.3.0**. See [CHANGELOG.md](CHANGELOG.md) for what each release contains.

## License

MIT

## Privacy

This skill collects no data and makes no network requests. See [PRIVACY.md](PRIVACY.md).
