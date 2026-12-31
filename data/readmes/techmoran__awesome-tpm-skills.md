# awesome-tpm-skills

![awesome-tpm-skills — evidence-first AI for technical program management](assets/branding/readme-banner.png)

**Practical, evidence-first AI agent skills for technical program management.**

Turn scattered program information into decision-ready artifacts: leadership updates, risks, dependencies, capacity plans, readiness reviews and more. Built for technical program managers, engineering leaders, infrastructure teams and product operations.

> **Experimental release (v0.2.0)** — independent open-source project. Not endorsed or certified by any employer or platform. All examples are synthetic.

## Why this exists

TPMs spend time reconciling information, identifying dependencies and translating technical details into decisions. These skills encode repeatable workflows rather than generic prompts: structured outputs, input requirements, formulas where relevant, explicit uncertainty and human approval boundaries.

## Benchmark

In one paired synthetic Gemini scenario, the flagship v1.2 workflow with the skill accepted 3/3 proposals on the first attempt, versus 2/3 for the same workflow without the skill. The rejected proposal and original files are retained. See the [frozen benchmark](benchmarks/atlas-v12/BENCHMARK_RESULTS.md) and [release notes](RELEASE_NOTES.md). The risk pilot below has a different, narrower evaluation design; the other eight skills have not received equivalent multi-period evaluation.

## Skill catalog

| Skill | Output |
| --- | --- |
| <img src="assets/branding/icon-executive-program-intelligence.svg" alt="" width="28"> [Executive Program Intelligence](skills/executive-program-intelligence/SKILL.md) | Executive brief, comparative KPIs, commitment tracking, decision options, recovery scenarios, escalation triggers and portable status record |
| <img src="assets/branding/icon-program-risk-analyzer.svg" alt="" width="28"> [Program Risk Intelligence](skills/program-risk-analyzer/SKILL.md) | Prioritized RAID log, risk lifecycle, mitigation and residual exposure, dependency cascades, escalation and portable risk record |
| <img src="assets/branding/icon-capacity-planning.svg" alt="" width="28"> [Capacity planning](skills/capacity-planning/SKILL.md) | Demand/supply scenarios, headroom and shortage analysis |
| <img src="assets/branding/icon-dependency-mapper.svg" alt="" width="28"> [Dependency and critical path mapper](skills/dependency-mapper/SKILL.md) | Dependency graph, critical path and slack |
| <img src="assets/branding/icon-incident-postmortem.svg" alt="" width="28"> [Incident postmortem](skills/incident-postmortem/SKILL.md) | Blameless timeline, impact and corrective actions |
| <img src="assets/branding/icon-launch-readiness-review.svg" alt="" width="28"> [Launch readiness review](skills/launch-readiness-review/SKILL.md) | Gate evidence matrix and go/no-go recommendation |
| <img src="assets/branding/icon-meeting-to-action.svg" alt="" width="28"> [Meeting to action](skills/meeting-to-action/SKILL.md) | Decisions, commitments and unresolved questions |
| <img src="assets/branding/icon-okr-generator.svg" alt="" width="28"> [OKR generator](skills/okr-generator/SKILL.md) | Outcome-focused KRs, measurement and guardrails |
| <img src="assets/branding/icon-program-health-assessment.svg" alt="" width="28"> [Program health assessment](skills/program-health-assessment/SKILL.md) | Evidence-based RAG and recovery plan |
| <img src="assets/branding/icon-supplier-commitment-tracker.svg" alt="" width="28"> [Supplier commitment tracker](skills/supplier-commitment-tracker/SKILL.md) | Promise changes, timely coverage and escalation plan |

The flagship skill includes a [versioned portable status record](skills/executive-program-intelligence/references/status-record.md), a JSON Schema, [v1.1 governance and handoff contract](skills/executive-program-intelligence/references/status-record-v1.1.md), [v1.2 deterministic assembly workflow](skills/executive-program-intelligence/references/status-record-v1.2.md), worked example and [recovery decision walkthrough](skills/executive-program-intelligence/references/recovery-decision-example.md). The former `executive-status-report` name is replaced by `executive-program-intelligence`; if you installed the old review candidate, remove its old directory before installing the new one.

The enhanced Program Risk Intelligence skill (installation name `program-risk-analyzer`) adds a [portable risk record](skills/program-risk-analyzer/references/risk-record.md) and [NOVA synthetic walkthrough](skills/program-risk-analyzer/references/example.md). See [offline regression results](docs/risk-intelligence-validation.md). A small [VELA Gemini pilot](benchmarks/vela-risk-v1/BENCHMARK_RESULTS.md) accepted 3/3 sequential first-attempt proposals; no control arm or independent repeats.

## Quick start

Download and extract the repository archive. Review the skills before installing them. Each directory is self-contained; no API key, network connection, plugin, or Python runtime is required to use the instructions themselves.

For Codex, copy a chosen directory (including references) into the project's `.agents/skills/` directory. For Claude Code, use `.claude/skills/`. Open a session in that project and request the skill by name. For Claude with custom skill uploads, use the individual ZIP generated by the packaging script.

Example prompt (synthetic):

> Use executive-program-intelligence. As of April 5, 2027, our release baseline is April 12 and forecast is April 16. No approved recovery. Eight of ten integration tests passed. Security rehearsal is pending. Draft an executive update and identify unknowns.

See [platform compatibility](docs/compatibility.md) for exact instructions and links, [testing](docs/testing.md) for validation, and [release checklist](docs/release-checklist.md) for publication approval.

## Repository layout

```
skills/                     Ten portable skill directories
  <skill>/SKILL.md           Agent workflow and output contract
  <skill>/references/        Synthetic worked example
tests/                       Behavioral fixtures for each skill
scripts/                     Offline validator and individual ZIP packager
docs/                        Compatibility, evaluation, governance and release
.github/                     CI and issue/PR templates
```

## Validate and package

```sh
python3 scripts/validate.py
python3 scripts/validate_status_record.py
python3 -m pip install -r requirements-validation.txt
python3 scripts/test_handoff.py
python3 scripts/test_state_merge.py
python3 scripts/test_frozen_benchmark.py
python3 scripts/test_risk_state.py
python3 scripts/test_vela_replay.py
python3 scripts/package_skills.py
```

The v1.2 workflow separates agent judgment from deterministic evidence/ledger assembly; see [architecture](docs/architecture.md) and [frozen ATLAS v1.2 benchmark](benchmarks/atlas-v12/BENCHMARK_RESULTS.md). The v1.1 handoff gate checks supported policy invariants and history against a previous validated record, not source truth or action permissions. Validation checks structure and fixture integrity; it does **not** establish model accuracy. Behavioral fixtures require running the agent and reviewing responses before claiming compatibility or performance.

## Principles

- Evidence over confidence: uncertainty is visible; no manufactured status or approvals.
- Actionability: decisions, owners and deadlines are explicit, with missing fields marked TBD.
- Portability: plain Markdown, minimal metadata and no mandatory tools.
- Privacy: use only authorized inputs; no employer-confidential materials, production secrets or personal information.
- Human control: no autonomous publishing, sending, provisioning, procurement or launch approvals.

## Contribute

See [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) and [SECURITY.md](SECURITY.md). Feedback, real-world lessons with sensitive details removed, and reproducible synthetic tests are welcome.

## License and attribution

Licensed under Apache-2.0; see [LICENSE](LICENSE). This independent project is not affiliated with any employer or agent vendor. AI-assisted drafting requires maintainer review; do not claim real-world deployment or adoption without evidence.
