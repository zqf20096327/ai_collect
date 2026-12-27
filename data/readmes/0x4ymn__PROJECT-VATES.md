<p align="center">
  <img src="assets/banner.png" alt="VATES — qui videt quod latet — who sees what lies hidden" width="100%">
</p>

<h1 align="center">Project::VATES</h1>

<p align="center">
<b>A complete, reproducible bug-bounty rig: knowledge base, tooling, skills and
method — set up on a fresh machine in one command.</b>
</p>

<p align="center"><i>vates</i> (Latin) — a seer; one who perceives what is hidden from others.
The Romans used the same word for the prophet and for the poet.</p>

VATES is what is left after a year of hunting, once you throw away everything
that only worked once. It is opinionated on purpose: most of its rules exist
because breaking them cost a night, an IP block, or a valid finding.

```bash
git clone https://github.com/0x4ymn/PROJECT-VATES.git
cd PROJECT-VATES && ./install.sh
vates doctor
```

---

## What is in it

| | |
|---|---|
| **Knowledge base** | 1,447 searchable chunks. 46 distilled techniques (each with signals, pitfalls and the gap between a lab and a real program) and 6 researched exploit chains (trigger, preconditions, gadget, escalation target, negative control) plus a vendored reference corpus — PayloadsAllTheThings, bypass write-ups, 445 indexed research write-ups across 91 topics. Semantic search, CPU-only, no API key. |
| **Tooling** | A scoped, paced, logged HTTP sender. A duplicate-header sender for layer-disagreement bugs. A CDP browser driver with a harness self-test. A machine-wide rate limiter. Recon and ranking scripts. |
| **Skills** | 121 Claude Code skills — `hunt-*` per vulnerability class, methodology, OSINT, reporting — plus 57 slash commands. |
| **Method** | Eight pages in `methodology/`: the loop, wave planning, the instrument-fault catalogue, floor/ceiling/missing-link, chaining, bypass shapes, reporting, learning. |
| **Learning loop** | `vates learn` turns lessons from a live hunt into indexed technique entries in this repository, behind a gate that refuses anything naming a target. The knowledge base is meant to be heavier after every engagement than before it. |
| **Recording** | Optional integration with [ARTEX](https://github.com/BaaRai/ARTEX) (AGPL-3.0, installed separately): `vates artex push` mirrors a target's evidence log into it, so findings stay bound to the traffic that proves them. VATES hunts fine without it. |
| **Guardrails** | A scope sentry and a secret sink as Claude Code hooks, and a repository audit that blocks a push carrying engagement data. |

## The ideas it is built on

**Scope is enforced by code, not by memory.** Every sender calls
`tools/scope.py` before a byte goes out. A hook blocks out-of-scope commands
before they run. An agent that is confused or reading an attacker-controlled
page cannot reach a host your config does not list.

**The rate limiter is machine-wide or it is nothing.** Two scripts, each
politely spaced at 3 seconds, once combined into a WAF block that cost five
hours. `tools/pace.py` is a flock shared by every process. Per-script pacing is
not pacing.

**Suspect the harness before the target.** A null from an untested instrument
is not a negative. `methodology/02-INSTRUMENTS.md` is a catalogue of nine ways a
tool lied — fingerprinted TLS silently dropped, a sha256 taken over a truncated
body and used as an identity oracle, a tab sitting on an error page while the
tab list says otherwise. Every tool here self-tests.

**Report the floor you proved.** Every finding carries a floor, a ceiling and
the missing link between them. You report the floor. That is the difference
between a finding that pays and one closed as theoretical.

**The rig should get better every time you use it.** Working knowledge normally
dies in the session that produced it. `vates learn` catches it as it happens —
an instinct, a dead end, a confirmed chain — and once a lesson has held up it
becomes a technique entry in `kb/`, searchable in every future hunt. The
scrub gate between learning and publishing refuses any lesson that still names
the target it came from, which is the same work as making it portable.

**Engagement data never enters the repository.** Notes, evidence and credentials
live in `$VATES_HOME` and `$VATES_WORKSPACE`, outside the tree, by design.
`vates doctor --audit` is a hard gate on every push.

## Using it

```bash
vates target new acme          # write the scope — record what is OUT, too
vates target set acme

vates kb search "how do I approach a SameSite=Strict bypass"
vates method 02-instruments    # read this before you trust a negative

vates browser build-ext        # researcher header, from your config
vates browser launch A         # log in by hand, once
vates cdp health A             # self-test before you believe anything

vates req https://acme.com/api/me --api --tag w1-auth-probe
vates req-dup --selftest       # before any header-pollution lane

vates learn emit "INSTINCT: ordinal ids are often unscoped on DELETE #idor when the GET is scoped"
vates learn promote            # reinforced lessons -> kb/, in this repo
vates learn push               # audits, then commits and pushes
```

Full walkthrough: [`docs/WORKFLOW.md`](docs/WORKFLOW.md).
Setup detail: [`docs/SETUP.md`](docs/SETUP.md).
Layout and design notes: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Authorisation

VATES is for testing you are authorised to perform: your own systems, a bug
bounty program whose scope covers the asset, or an engagement with a signed
contract. The tooling assumes authorisation; it does not grant it.

Read the program's rules before the first request, including its AI policy —
several programs reject AI-assisted reports outright, and others require a human
in the loop. That is a rule about your submission, not a suggestion.

## Licence and attribution

VATES is MIT (see [`LICENSE`](LICENSE)).

It vendors reference material and some third-party code so the tree is
self-contained and editable rather than a pile of submodules. Upstream licences
travel with each vendored directory, and
[`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md) records what came from where.
