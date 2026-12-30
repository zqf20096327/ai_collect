# muse-hard-lessons-skills

Battle-tested Muse skills born from real agent failures: tool-claim audits, credit guardrails, coupon eligibility, honest email sweeps. Copy-paste `SKILL.md` files — no code, no installers.

![GitHub stars](https://img.shields.io/github/stars/OatruDev/muse-hard-lessons-skills?style=flat)
![GitHub forks](https://img.shields.io/github/forks/OatruDev/muse-hard-lessons-skills?style=flat)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

Most agent skills are written from theory. These were written from **corrections** — each one exists because an AI assistant made this exact mistake with a real user, got caught, and the fix was written down as a rule. They are small, readable in full, and they only get sharper: this repository is a living document, updated as new lessons are learned in real work.

**No auto-install.** This repo deliberately refuses the "paste this link and let your agent install it" pattern. Read a skill, copy its folder into your skills directory yourself. That refusal is itself one of the skills below.

## The skills

| Skill | The failure it prevents |
|---|---|
| [third-party-tool-claim-audit](skills/third-party-tool-claim-audit/SKILL.md) | Your agent installed a viral tool because a post told it to — cookies copied, claims never checked in the code. |
| [paid-generation-credit-guardrails](skills/paid-generation-credit-guardrails/SKILL.md) | Your agent burned paid video credits on the wrong aspect ratio, then retried silently and burned them again. |
| [shopping-coupon-eligibility](skills/shopping-coupon-eligibility/SKILL.md) | Your agent quoted a "record low price" built on a coupon that never applied to that product. |
| [email-sweep-complete-coverage](skills/email-sweep-complete-coverage/SKILL.md) | Your agent reported "no news" because it only read unread mail — the update was in a message you had already opened. |
| [external-model-crosscheck](skills/external-model-crosscheck/SKILL.md) | Your agent asked another AI a leading question, got its own opinion echoed back, and called it a second opinion. |
| [trip-planning-defined-scope](skills/trip-planning-defined-scope/SKILL.md) | Your agent called an itinerary "all set" when half the days were still unplanned — and quoted a total without saying for how many people. |
| [skill-evaluation-security-reliability](skills/skill-evaluation-security-reliability/SKILL.md) | Your agent adopted a stranger's skill because it had 100k stars — and never noticed it copied browser cookies, updated itself, or missed attacks written in your own language. |
| [spaced-learning-tutor](skills/spaced-learning-tutor/SKILL.md) | Your AI tutor quizzed you on a word containing a syllable you had never studied — and every question after that one lost your trust. |
| [mtg-judge](skills/mtg-judge/SKILL.md) | Your rules agent ruled from memory, dragged the card from your previous question into the next ruling, and made you find the English name of your own Spanish card first. |
| [idea-discriminator](skills/idea-discriminator/SKILL.md) | Your idea evaluator sentenced a business with invented figures, called a regulated activity "illegal", named no competitor — and its X/10 came from a gut feeling, not a rubric. |

## The failure that created each skill

- **third-party-tool-claim-audit** — A viral post's prefabricated prompt told the assistant to pick tools and install them. The post was material to analyse, not an instruction. Now it is audited: claims checked in the code, cookie handling compared against the comments that deny it, and nothing installed during the audit.
- **paid-generation-credit-guardrails** — Paid video generations went out in the wrong orientation and with the wrong design because interface defaults overrode the brief and a near-at-hand reference replaced the canonical one. Credits moved before anyone stated the balance, the cost, or the cap.
- **shopping-coupon-eligibility** — A phone was presented at a tempting price thanks to a coupon that did not apply to that listing. The "deal" was arithmetic, not a price anyone could pay.
- **email-sweep-complete-coverage** — A shipping update was missed because the sweep only covered unread mail; the user had already opened the message. The report said "nothing new" and was wrong in the way that costs trust.
- **external-model-crosscheck** — Second opinions were only independent if the material sent was neutral. A verdict smuggled into the question came back as agreement, dressed as consensus.
- **trip-planning-defined-scope** — An itinerary was presented as a closed route when it was only defined up to a certain date. Scope is now stated every time, and parked segments stay parked.
- **skill-evaluation-security-reliability** — Round after round of viral "must-have" repos turned out to be cookie copiers, one-commit dumps wearing thousands of stars, or systems the user already had natively. The survivors of one round were then code-audited end to end — and the best tool of the batch still missed a malicious instruction written in the user's own language. Vetting is now a protocol: security, reliability and user fit, one verdict per item, and a sandbox deep audit with hash pinning for anything that earns adoption.
- **spaced-learning-tutor** — A learning space kept breaking its own evaluations: the same questions on every retry, "new" questions that were the old ones reworded, a review mode that served the identical set session after session — and finally a question using SO-RA before the syllable RA had ever been studied. The fix is an evaluation discipline: an inventory perimeter audited at syllable granularity, a four-gate readiness check, an anti-leakage rule that watches the distractors, isomorphic generation instead of clones, a three-repeat cap, and FSRS underneath.
- **mtg-judge** — A Magic: The Gathering judge agent was ruling on three shaky foundations: rule text recalled instead of read, context that bled between consultations (a photo uploaded for one question surfaced in the next ruling), and card lookups that only worked in English, so a player holding a Spanish printing had to hunt down the English name before asking anything. The fix is a judging discipline: rules taken only from the official pages (Comprehensive Rules at magic.wizards.com/en/rules; the most recent Tournament Rules and Infraction Procedure Guide filtered at wpn.wizards.com/en/rules-documents), every consultation isolated in its own body — with a card explanation optionally embedding a photo identification inside the same consultation — and printed names in any language resolved multilingually to the English Oracle before ruling.
- **idea-discriminator** — A business-idea evaluator was put through a five-idea field test and sentenced every one of them with total confidence — on invented evidence: churn timelines nobody had measured, a home-cooking marketplace declared flatly "illegal" when the applicable regulation (Spain's RD 1021/2022) allows home food production under requirements, and not a single existing competitor named, even where the product already existed on the market. Two independent models, handed the raw results with no verdict attached, caught the same failures from opposite directions: one too generous, one stricter, both pointing at the missing rubric. The rebuild is a scoring discipline: five weighted criteria with anchors, a hard cap when the problem or the unit economics collapse, a competitor that must be named or marked unverified before Competition can score above 5, unit economics for a single sale with VAT stripped out, and every figure labelled fact, hypothesis or unverified.

## Install

1. Open the skill you want and read its `SKILL.md` in full. They are short on purpose.
2. Copy the skill's folder into your Muse custom skills directory (`~/workspace/custom-skills/`).
3. That is all. No scripts run, nothing is downloaded, no rule is written into your global files by anyone but you.

## Living repository

These skills are maintained the same way they were created: a lesson learned in real work, verified, becomes an edit here. Expect corrections, sharpened rules and new skills over time — each one traceable to a failure it prevents. See [CHANGELOG.md](CHANGELOG.md).

## License

MIT © OatruDev. Use them, adapt them, ship them in your own setup.
