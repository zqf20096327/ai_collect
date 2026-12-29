# Universal Agentic Skills

**A working library of agent skills: each one is a Markdown contract you can read in five minutes. It says what the skill does, what it refuses to do, and how to check the result.**

A modular, model-agnostic library of professional AI agent skills: task routing, multi-skill orchestration, tool workflows and evidence-based verification.

## Why this exists

Most "agent skill" collections are prompt dumps. They look like capability and behave like wishes: no workflow, no constraints, no test, no honesty about what was never run.

This library takes the opposite position:

- A skill states what it does **not** cover, as clearly as what it does.
- Every skill carries a **maturity level backed by evidence**. Nothing here claims above L3.
- Knowledge, procedures and external tools are **separate types**, so a course summary is never mistaken for an executable method.
- The master skill is a **routing policy**, not a giant prompt.

## The 60-second version

```bash
git clone <this repo>
python3 scripts/validate.py          # structure, links, identifier scan
python3 tests/run_tests.py           # contrast + registry tests
python3 scripts/router.py "build a landing page for a bakery"
```

Then hand one `SKILL.md` to your agent. That is the whole install.

## How it is organised

```
skills/
  universal-master/        one controller: mode, routing, verification, report
    controllers/           twenty functional controllers
  orchestration/ reasoning/ research/ engineering/ web-development/
  ui-ux-design/ graphic-design/ motion-design/ video-production/ 3d-cad/
  writing/ marketing/ seo/ data-analysis/ computer-use/
  accessibility/ defensive-security/ quality-assurance/
knowledge/                 fifteen knowledge modules (reference, not procedure)
tools/catalog.md           external tools as links only, nothing bundled
registry/                  machine-readable index, sources, dependencies, compatibility
workflows/                 worked multi-skill compositions
evaluations/               rubric, routing cases, adversarial gate cases
benchmarks/                what was measured, with dates and versions
docs/                      architecture, install, compatibility, maturity, security, release
```

## The master skill

`skills/universal-master/SKILL.md` runs one loop: normalize the request, choose ANSWER / RESEARCH / WORK / BLOCKED, route to at most five skills, plan with permissions and rollback, run, verify with a check the producing step did not write, and report VERIFIED / PARTIAL / BLOCKED.

Simple requests must not trigger the full loop. A one-line question gets a one-line answer.

## Skill catalogue (by domain)

| Domain | Skills |
|---|---|
| Orchestration | task-contract, skill-routing, multi-skill-composition, error-recovery-and-checkpoints, context-and-memory-hygiene |
| Reasoning | evidence-verification, grilling-interview |
| Research | deep-research-method, source-verification |
| Engineering | code-review-and-audit, test-design, release-readiness, repo-quality-checklist, finding-and-vetting-skills |
| Web development | responsive-qa, modern-web-platform, reference-informed-design, animation-toolkit, video-synced-product-state |
| UI/UX design | ux-heuristics-audit, design-critique, aesthetic-critique, fluid-interface-motion, interaction-laws, taste-skill, threeui-webgl-ui-components, frontend-design |
| Graphic design | visual-hierarchy-and-type, print-layout-as-code, brand-mark-design, ui-review-rules, style-direction-registry, figma-file-structure, isometric-explainer-figures |
| Accessibility | accessibility-contrast-check, accessibility-audit |
| Motion design | motion-spec-and-measure, storyboard-first-motion, motion-principles, directed-short-film, gsap-official-skills |
| Video production | edit-pacing-and-captions, media-rights-and-sourcing, caption-and-audio-craft, youtube-channel-skills, varg-ai-video-skills, contentskills-production-system, supercmo-campaign-skills, ugc-realism-six-rules, silent-ugc-hook-cloning, muse-ugc-walkthrough, ugc-script-and-montage, seedance-prompt-packs, ai-film-production-system, html-to-video, video-component-library |
| Writing | clear-writing, prompt-design, antialgorithm |
| SEO | seo-audit, seo-audit-suite |
| Marketing | outreach-drafting, paste-safe-html-typesetting, landing-page-build, short-form-video-marketing |
| Data analysis | csv-data-quality |
| Computer use | human-paced-computer-use, supervised-desktop-control, voice-desktop-agent |
| Defensive security | permission-and-secret-hygiene, source-first-security-audit, vibe-coded-app-audit |
| Legal and compliance | site-legal-and-privacy-checklist |
| 3D and CAD | photos-to-3d-reconstruction |
| Quality assurance | evaluation-and-maturity, app-robustness-checks |

Each skill lists its own triggers and exclusions in `registry/skills.json`.

## Usage guide

`docs/usage-guide.pdf` — every skill in the library, what is actually inside it, when to reach for it, where it applies, and where a decision belongs to the owner. Regenerate it with `python3 scripts/usage_guide.py` after any change to the skill set; the HTML source sits beside it as `docs/usage-guide.html`.

## Realistic examples

- `examples/landing-page-run.md` — a bakery page from brief to release gate, including the QA failure that was found and fixed.
- `examples/technical-comparison-run.md` — a hosting comparison where remembered prices were discarded and one limit stayed UNKNOWN.
- `examples/csv-analysis-run.md` — a sales export with mixed currencies and duplicate orders.

## Compatibility

**Nothing is verified on any host yet.** `docs/compatibility.md` lists each target as UNTESTED with the test that would change that. The package layout follows the Agent Skills format; that is a format expectation, not a test result.

## Evaluation

`evaluations/rubric.md` scores correctness, completeness, quality, constraint compliance, reproducibility and honesty from 0 to 4. A pass needs an average of 3, no zero, and every privacy, safety, licence and permission gate green. What has actually been run is in `benchmarks/results.json`.

## Security and privacy

- No personal data, no credentials, no private links, no client records.
- Examples are synthetic.
- `scripts/validate.py` scans for tokens, keys, absolute home paths, emails and phone numbers on every build.
- Report a vulnerability privately: see `SECURITY.md`.

## Contributing

See `CONTRIBUTING.md`. A new skill must include its workflow, examples, quality checklist, test cases and limits, and must state a maturity level it can evidence.

## Licence

**MIT**, for original material only: `Copyright (c) 2026 Zyberlane`. Third-party material is cited, never relicensed - see `licenses/README.md` and `CREDITS.md`. The licence and the copyright holder are settled: this repository is public under MIT.

## Credits

See `CREDITS.md` for the sources this library cites, and `tools/catalog.md` for external projects it links to. Nothing from those projects is bundled.
