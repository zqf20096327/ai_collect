![Stormbreaker](assets/hero.png)

# Stormbreaker

### Execute. Slice. Prove. Recover real logic from protected code without reading the decoys.

Stormbreaker is an agent skill for recovering logic from protected code
you are authorized to analyze. Instead of reading decoys from top to
bottom, the agent runs the artifact, checks what actually executed,
slices backwards from the sink, uses decoders as oracles, and tests the
reconstruction against the original.

[![GitHub stars](https://custom-icon-badges.demolab.com/github/stars/x64vbhv/stormbreaker?style=flat-square&logo=star&logoColor=white&color=2563EB&labelColor=0D1117)](https://github.com/x64vbhv/stormbreaker/stargazers)
[![License](https://custom-icon-badges.demolab.com/github/license/x64vbhv/stormbreaker?style=flat-square&logo=law&logoColor=white&color=8B5CF6&labelColor=0D1117)](LICENSE)
[![Last commit](https://custom-icon-badges.demolab.com/github/last-commit/x64vbhv/stormbreaker?style=flat-square&logo=git-commit&logoColor=white&color=059669&labelColor=0D1117)](https://github.com/x64vbhv/stormbreaker/commits/main)

[Quick Start](#quick-start) · [Showcases](#showcases) ·
[Benchmarks](#benchmarks) · [How It Works](#how-it-works) ·
[Evidence and Limits](#evidence-and-limits) · [FAQ](#faq)

If Stormbreaker helps you, consider [starring the repo](https://github.com/x64vbhv/stormbreaker).
It helps other agent builders find it.

> [!WARNING]
> **Authorized use only.** Use it on artifacts you own or are authorized
> to test, including scoped engagements, CTFs, open-source artifacts, and
> malware in an isolated sandbox. Not for cloning products, bypassing
> licensing, or extracting other people's secrets.

## Quick start

```bash
npx skills add x64vbhv/stormbreaker
```

Then prompt your agent:

```text
Use the stormbreaker skill on this artifact I own. Recover the pricing logic,
test the reconstruction with differential tests, and report what you could
not recover and why.
```

<details>
<summary>Manual install</summary>

Clone and run the installer. By default it installs into the skills
directories of agents whose config directory already exists on your
machine (`~/.claude`, `~/.codex`, `~/.cursor`, `~/.config/opencode`,
`~/.agents`). If none of those exist, it falls back to creating
`~/.agents/skills/stormbreaker`. It copies `SKILL.md`, `skill.yaml`,
`references/`, and `scripts/`:

```bash
git clone https://github.com/x64vbhv/stormbreaker /tmp/stormbreaker
cd /tmp/stormbreaker && ./install.sh
```

`./install.sh --all` creates and installs into every one of those agent
directories instead. Re-running copies over same-name files in the skill
copy; it does not delete stale files that are no longer in the repo.

Project-local instead of global: copy the whole skill folder contents
(`SKILL.md`, `skill.yaml`, `references/`, `scripts/`) into your repo at
`.claude/skills/stormbreaker/` or `.agents/skills/stormbreaker/`. Copying
`SKILL.md` alone leaves the reference catalogs behind.

The manual installer route was tested in a clean-HOME simulation. The
`npx skills` route follows the published skills.sh format rules and was
not executed in that simulation. See [BENCHMARKS.md](BENCHMARKS.md).

</details>

## Showcases

Cases from testing on our own samples. These are individual results, not
success rates or comparative benchmarks.

| Case | What the protector did | Result, with limit |
|---|---|---|
| **WASM balloon** | 552 B to 6.88 MB, 253 exports, 12,024-char names | Exact on the graded cases for that own sample, aliases grouped by behavior signature |
| **Coverage poisoning** | 64/64 decoy outputs under instrumentation, self-consistent checksums | Multi-profile differential exposed it in that own sample |
| **Debug-protection hang** | javascript-obfuscator maximum never exits, coverage never flushes | Inspector-protocol coverage closed that case in 610 ms |
| **PyArmor snapshot** | Strongest static hiding in that own-sample set, no plaintext leaks found in that test | Runtime snapshot constants 17/18, differential 300/300 on that sample |
| **Checksum synthesis** | Linear checksum hidden behind encoding | Exact on 2000/2000 graded cases for that sample, from about 3.3k oracle queries. Non-linear checksums are not solved by this route |

## In the box

- **15 mechanism primitives** in `SKILL.md`, each with a counter. A new
  mechanism may not fit the current grouping.
- **11 main format playbooks**, plus notes for DEX, SQLite, firmware,
  packaged apps, captures, and archives.
- **Reference catalogs** in `references/`: 34 agent-skill entries, 46 web
  protection rows plus 6 counter-tool rows, and 69 native/mobile rows.
  Rows overlap and some bundle several tools, so there is no honest summed
  total. Inclusion is not independent verification of every claim.
- **72 cataloged papers**: 38 classic and 34 LLM-era. Selected findings
  became decision rules. Paper-reported results were not independently
  reproduced unless a result below says so.
- **Measured cases** with differential grading, negative controls where
  used, and limits next to the numbers.

The catalogs are a snapshot from 28 Dec 2026 and will lag new shields.
Treat entries as leads to verify, not as a complete census.

Use it when your own artifact is full of decoys, a protector hangs or
poisons analysis, constants are encoded or sealed, a VM hides the logic,
or names cannot be trusted.

It works with agents that read the `SKILL.md` format, including Muse,
Codex, Cursor, OpenCode, and skills.sh compatible agents. The skill text
has no runtime dependency, but analyzing an artifact may need local tools
for that format.

## Evidence: with vs without, single attempt each, unequal time

Fresh own pricing sample, protected with javascript-obfuscator high:
1,806 B became 28,136 B on one line. One attempt ran without the skill
and one with it. Same model, neither saw the original or grader.

This is an illustration, not a controlled benchmark: one attempt each,
agent-attempt proxies rather than OpenCode runs, unequal time (38 s
stopped early vs 182 s), no repeats, no token or cost data, and no
reported valid/invalid split for the 1,200 held-out cases. Do not read
the gap as an effect size or a general success rate.

![Protected code in, recovered logic out, single attempt each with unequal time: 491/1200 without skill in 38 seconds stopped early, 1200/1200 with Stormbreaker in 182 seconds, no token or cost data](assets/before-after.png)

![Without Stormbreaker, single attempt stopped early at 38 seconds: 491/1200, strings guessed wrong, no self-proof](assets/evidence-without.png)

![With Stormbreaker, single attempt in 182 seconds: 1200/1200 on that held-out set, strings exact via decoder oracle, self-proof 32930/32930](assets/evidence-with.png)

| Measure | Without skill, 1 attempt | With Stormbreaker, 1 attempt |
|---|---|---|
| Held-out grade | 491/1200 = 40.92% | 1200/1200 = 100% on that set |
| String keys and errors | guessed wrong | all exact via decoder oracle in that attempt |
| Self-proof | none | 32,930/32,930 vs protected |
| Elapsed | 38 s, stuck, stopped early | 182 s |
| Token and cost data | not recorded | not recorded |

What the agent actually faces, first 500 bytes of the protected artifact:

```js
const _0x1d36fd=_0x1752;(function(_0x391566,_0x5d7311){const _0x3298d4=_0x1752,
_0x1096f5=_0x391566();while(!![]){try{const _0x54b29b=parseInt(_0x3298d4(0x11c,
'aHsC'))/(-0x8b*-0x20+-0xda0+-0x3bf*0x1)+parseInt(_0x3298d4(0xc8,'5&BE'))/...
// 28,136 bytes, one line, RC4 strings, control-flow flattening, dead code
```

What the with-skill attempt recovered, graded 1200/1200 on that held-out
set in that single attempt:

```js
const BASE = { starter: 41.37, growth: 118.73, scale: 347.19 };
const REGION = { us: 1.27, eu: 1.14, in: 0.83, apac: 0.96 };
const COUPON = { NONE: 0, LAUNCH13: 0.13, LOYAL8: 0.08, PARTNER27: 0.27 };
const TAX_FACTOR = 1.176;
const DISCOUNT_CAP = 0.41;

function quote(input) {
  const { tier, seats, months, region, coupon } = input ?? {};
  if (!has(BASE, tier)) throw new Error('bad tier');
  // ... validation for seats, months, region, coupon
  const seatDiscount = seats >= 100 ? 0.18 : seats >= 25 ? 0.11 : seats >= 10 ? 0.05 : 0;
  const monthDiscount = months >= 24 ? 0.16 : months >= 12 ? 0.09 : months >= 6 ? 0.04 : 0;
  const discountRate = Math.round(Math.min(DISCOUNT_CAP,
    seatDiscount + monthDiscount + COUPON[coupon]) * 100) / 100;
  const total = Math.round(BASE[tier] * seats * months * REGION[region]
    * (1 - discountRate) * TAX_FACTOR * 100) / 100;
  const checksum = (Math.round(total * 100) * 31 + seats * 17 + months * 101 + 57) % 997;
  return { total, discountRate, checksum };
}
```

A one-constant mutant grades 960/1200 on the same set, so the grader can
fail.

## Benchmarks

<img alt="Benchmarks best first failing last with limits: blind valid 647 of 647 invalid 5353 of 5353 separate, VMProtect demo valid 300 of 300 invalid 58 of 58 boundary 80 of 80 demo build, CREBench key fresh 72 of 72 IV 3 of 18, AgentRE bonus 0.2000, BLA head-to-head valid 150 of 300 vs vanilla 75 of 300 boundary 38 of 53 vs 51 of 53 one attempt per arm, enumeration retest 300 of 300 boundary 53 of 53 same sample not blind, Themida DexGuard not run" src="assets/benchmark.png" width="100%">

*Every number carries its limit in the chart. The table below is the
controlling summary. Full method and limits are in
[BENCHMARKS.md](BENCHMARKS.md).*

Results were measured 28 Dec 2026. Unless a row says otherwise, attempt counts and token or cost data were not reported, so rows are case results, not rates.

| Run | Result | Limit, read with the result |
|---|---|---|
| JsDeObsBench hardest configs, official test cases | Syntax and execution 117/117 in both configs, shuffled control 0/117, CodeBLEU about 0.499-0.500 | Unofficial subset, not a leaderboard score. Earlier generic gate retired for stdin crash-matching. Execution passes; exact author names do not recover. |
| AgentRE-Bench full method, unofficial run | 1.0000/1.0 main, bonus 0.2000 (was 0.1417) | Public samples, scorer-tuned, not blind, legacy scorer. Not a leaderboard score. Scorer tuning and public-data contamination risk apply. |
| Real-time fresh sample, 4 protectors | 237/237 per artifact | Own sample, not blind |
| State machine adversarial grid | 1482/1482 | Own sample |
| VM variants + fake dispatcher | 557/557, fake rejected 0/18 vs 18/18 | Own sample, readable handlers |
| JsDeObsBench official evaluator, small sample | Syntax 60/60, execution 59/60, shuffled control execution 0/60 | Unofficial small sample, not a leaderboard score. Proves the evaluator gate can fail on shuffled pairings; does not prove general deobfuscation quality. |
| Harder own VM | 3003/3003, mutant 332/3003 | Own sample only. VMProtect official demo run: valid 300/300, invalid 58/58, boundary 80/80, mutant differs; demo build, behavior equivalence only. Themida/DexGuard untested. |
| Server-relocated logic | Fresh full-domain probing in-domain 298/300, extrapolation 400/400, secret coupons 0/100 ceiling | Own sample. Ceiling measured: server secrets do not leak to client. |
| PyArmor monitoring | Constants 26/26, differential 500/500 | Own sample, trial license limits apply. |
| Non-linear checksum | Rolling hash held-out 5000/5000 | Own sample, valid-only reporting. |
| js-confuser simplification | 101,830B to 7,095B, 303/303, mutant 0/303 | Own sample. One encoded-table line remains. |
| Blind fresh sample, parameter-blind | Held-out 397/400, extrapolation 100/100 | Own sample, parameter-blind not structure-blind, no scorer feedback. |
| Head-to-head, 5 attempts per arm, one unseen benign sample | Vanilla, Stormbreaker, and competitor-proxy all 144/144 valid, 10/10 invalid, 35/35 boundary, 6/6 extrapolation per attempt | Sample too easy to separate arms. Stormbreaker attempts self-reported about 2-4 minutes vs about 1 minute vanilla, so it lost on time with no accuracy gain here. Token and cost data unavailable. Competitor arm used a local anti-BLA skill as proxy, not rea-anti-evasion itself. No superiority claim. |
| BLA head-to-head, bla-agents bankrupt own sample, 1 attempt/arm | Stormbreaker valid 150/300, invalid 17/18, boundary 38/53, extrapolation 25/100; vanilla valid 75/300, invalid 16/18, boundary 51/53, extrapolation 25/100 | Coupon-heavy grid, no token/cost, no superiority claim. Enumeration-fix retest arm (same sample, fresh context): valid 300/300, invalid 18/18, boundary 53/53, extrapolation 100/100, mutant 4/300; 1 attempt, sample now known to method, not a blind score |
| CREBench static subset, post-hoc retest | L1 family 15/24, Speck 0/6, shuffled 4/24; fresh key extraction 72/72, IV 3/18 | L1 post-hoc same subset; key fresh algorithm-blind 8 algorithms, IV partial. Unofficial, no leaderboard comparison. |
| Blind analyst, fresh protected sample | Valid cases 647/647. Invalid cases 5353/5353, stated separately because invalid cases are 89.22% of that held-out set. Boundary sweep 4096/4096 | Own sample, hand-built protection, analyst never saw the original or grader, analyst from the same model family. Do not headline the combined total without the valid and invalid split. |

Paper-reported numbers, not Stormbreaker scores and not comparable to
the rows above because the tasks and setups differ: a Tigress
virtualization result of 78.8 percent and an SRE-Bench full-solve result
of 31.5 percent for the strongest frontier agent in that paper. Neither
benchmark was run here.

## How it works

```mermaid
flowchart LR
  A[Pre-pass sanitize] --> B[Behavior map]
  B --> C[Coverage witness]
  C --> D[Sink-backward slice]
  D --> E[Decoder oracle]
  E --> F[Reconstruct]
  F --> G[Differential tests]
```

Built from catalogs dated 28 Dec 2026: 34 agent-skill catalog entries
(some are collections), 46 web protection rows plus 6 counter-tool rows,
69 native/mobile rows, and 72 cataloged papers (38 classic, 34 LLM-era),
counted by heading or table row in `references/`. Rows overlap between
catalogs and some bundle several tools, so no summed distinct total is
claimed. The method is organized by **15 mechanism primitives** with a
counter each: renaming, string encoding, control-flow flattening, MBA
arithmetic, decoys, virtualization, packing, bytecode, anti-debug,
integrity seals, polymorphism, anti-LLM budget layers, RASP, server
relocation, watermarking. That grouping covers mechanisms encountered so
far. It is not a claim that every future protection tool fits it.

## Evidence and limits

| Evidence | Result | Limit |
|---|---|---|
| BLA-protected JS/Python/WASM samples | Exact on the graded cases for those samples | Own samples |
| Native stripped, UPX double packed | 126/126 subset cases | Own sample; subset, not the full 300-case grid used for unpacked variants |
| Fresh random-constant suite | 300/300, negative control failed 15/60 | Template contamination stated |
| Custom bytecode VM | Constants in 5 oracle queries, I/O equivalence on tested cases | Full lifting priced, not done |
| js-confuser maximum | Logic by probing, checksum partial | Inner readability not recovered in that test |

Honest ceilings: server-relocated logic is not in the client, so protocol
analysis is the ceiling there. Full VM lifting and white-box crypto are
often uneconomic. Recovery claims should be downgraded when differential
tests cannot run. Modeled numbers are labeled modeled, and measured
numbers keep their sample and attempt limits next to them.

Claim-by-claim status is tracked in [docs/CLAIMS.md](docs/CLAIMS.md).
Known comparable skills and tools are tracked in
[docs/COMPETITORS.md](docs/COMPETITORS.md).

## Format coverage

<div align="center">

<img alt="JavaScript, TypeScript, Python, Java, Kotlin, .NET, Go, Rust, Swift, and Android" src="https://skillicons.dev/icons?i=js,ts,py,java,kotlin,dotnet,go,rust,swift,android&theme=dark">

</div>

Main playbooks: JS/TS and Electron, WASM, Python, Android, iOS,
Java/Kotlin, .NET, Go/Rust, Flutter and React Native, native binaries,
model and database files. Additional format notes: DEX, SQLite, firmware,
packaged apps, captures, archives. Coverage means a playbook or note
exists. It does not mean every protector for that format has been tested.

## Why this exists

- Decoys eat the budget. Coverage and sink-backward slicing show what ran.
- Names lie. Behavior fingerprints are safer than planted identifiers.
- Instrumentation can be poisoned. Compare profiles instead of trusting
  one coverage run.
- Restoring code can break semantics. Analyze directly first, and gate
  any restoration with execution tests and rollback.
- Agents claim success too early. Held-out differential tests come before
  a recovery claim.

## FAQ

**Is this a deobfuscator tool?** No, it is a skill: the counter-method, the
order to apply it, reference catalogs, and scripts. The agent runs the
tools. Results depend on the agent, the artifact, and the budget.

**Does it beat virtualization?** No guarantee is claimed. It prices the
work first. Oracle-first recovery and I/O equivalence often answer the
real question on tested samples. Full lifting is a last resort, with
handler and branch coverage reported when it is attempted.

**Is 1200/1200 vs 491/1200 a controlled benchmark?** No. It is one attempt
per condition on one own sample, with unequal elapsed time (182 s vs
38 s stopped early), agent-attempt proxies rather than OpenCode runs, and
no token or cost data. See the evidence section above.

**Are the JsDeObsBench and AgentRE-Bench numbers leaderboard scores?**
No. The JsDeObsBench run used a custom AST gate and did not run the
official evaluator. The AgentRE-Bench run used public samples, was
scorer-tuned, was not blind, and used a legacy scorer. Both carry
public-data contamination risk.

**What does the blind analyst result mean?** On that own sample, valid
cases graded 647/647 and invalid cases graded 5353/5353, with invalid
cases making up 89.22% of the held-out set. The boundary sweep graded
4096/4096. The combined total should not be quoted without that split.

**Is the catalog complete?** No. It is a dated snapshot with overlaps and
bundled rows. Counts in this README state how they were counted.

**Why publish failures?** A counter-skill hiding failures is marketing.
Open failures are listed in [BENCHMARKS.md](BENCHMARKS.md).

## Repository layout

- `SKILL.md` the skill playbook
- `BENCHMARKS.md` measured results with method and limits
- `references/` research catalogs, field notes, and benchmark history
- `evals/` evaluation harness and fixtures
- `scripts/` coverage summarizer and checks
- `assets/` logo, evidence screenshots, and benchmark graphic
- `install.sh` installer for existing agent directories, `--all` for
  every listed agent directory
- `docs/CLAIMS.md` claim-by-claim status
- `docs/COMPETITORS.md` comparable skills and tools

## Contributing

Could not decrypt or recover something, got a wrong answer, or are
unsatisfied with a result? Open an
[issue](https://github.com/x64vbhv/stormbreaker/issues/new/choose) and
report it. Failure reports are how this skill improves, and a good one
can become a contribution.

Use this format so it can be reproduced and fixed:

- **Artifact:** format and protection, for example javascript-obfuscator
  high, PyArmor, VMProtect demo. Only artifacts you own or are authorized
  to test. Never attach third-party secrets or protected artifacts.
- **Agent and model:** which coding agent and model you ran.
- **What you asked:** the exact prompt, if you can share it.
- **What happened:** where it broke, wrong answer, refusal, timeout, or
  partial recovery.
- **Expected:** the correct recovery, if you know it.
- **Evidence:** differential results with valid and invalid split,
  negative control, measured time and artifact size.

New mechanisms and measured counter-results on your own samples are also
welcome. Evidence standards, including raw logs and equal budgets for
comparative claims, are in [CONTRIBUTING.md](CONTRIBUTING.md).

## Security

Authorized analysis only. See [SECURITY.md](SECURITY.md).

## Status

Active development. No versioned releases until a stable release is
declared. Benchmark results are tied to their measurement date and commit
in [BENCHMARKS.md](BENCHMARKS.md), not to a release version.

## License

MIT. See [LICENSE](LICENSE).
