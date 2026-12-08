# buy-me-a-car

<!-- generated:languages -->
**English** | [简体中文](README_CN.md)
<!-- /generated:languages -->

A car-buying skill for Claude Code that helps US buyers compare listings, estimate out-the-door prices and review written dealer quotes.

<!-- generated:badges -->
[![Claude Code: Skill](https://img.shields.io/badge/Claude%20Code-Skill-D97757)](https://docs.claude.com/en/docs/claude-code/skills)
[![Version: v1.4.0](https://img.shields.io/badge/Version-v1.4.0-blue)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![Config Schema: v2](https://img.shields.io/badge/Config%20Schema-v2-informational)](CONFIG.md)
[![Built with: skill-smith](https://img.shields.io/badge/Built%20with-skill--smith-blueviolet)](https://github.com/DaizeDong/skill-smith)
<!-- /generated:badges -->

## Compare Cars and Dealer Quotes

Start with your budget and the cars you’re considering. After the first round of research, you get a private comparison and a Chinese buyer report in HTML and PDF. It labels asking prices, estimated out-the-door (OTD) totals and written quotes separately, so you can see which figures a dealer has confirmed. For a single task, such as reviewing a CARFAX report or drafting a dealer reply, use one of the [individual skills](skills/).

<p align="center">
  <a href="docs/diagrams/workflow-en.png"><img width="760" src="docs/diagrams/workflow-en.png" alt="Car purchase workflow: requirements, market research and initial report, optional quote and vehicle checks, then the buyer's decision to close, revise or pause."></a>
</p>

Your budget ceiling stays private. Contacting a dealer, booking an inspection or making a payment requires your authorization. [Buying workflow](skills/orchestrator/SKILL.md) · [Design principles](PHILOSOPHY.md)

## Alternatives

<!-- generated:comparison -->
| Project | When to Use It | What You Get |
|---|---|---|
| **[buy-me-a-car](skills/orchestrator/SKILL.md)** | Follow a US purchase from the first listings through written quotes and pickup | A private shortlist and buyer report, dealer reply drafts and a checklist for pickup |
| [car-buying-analysis](https://github.com/anchensun/car-buying-analysis#what-it-does) | Decide whether to pay cash, finance or lease, or check a contract before signing | Comparable sales and listings, effective monthly costs and a line-by-line check of lease or loan figures |
| [Car Lease Negotiator](https://github.com/assafkip/car-lease-negotiator#whats-included) | Negotiate a lease by email after receiving a dealer offer | A suggested email reply and a payment breakdown that checks the quoted money factor against the lender's buy rate |
| [Before the Lot MCP](https://github.com/benburich/before-the-lot-mcp#before-the-lot-mcp-connector) | Check a dealer quote or estimate local taxes and fees through a hosted MCP connector | An itemized quote check, an out-the-door estimate and state rules with sources and dates |

Project documentation checked on 2026-12-06.

- The calculator returned USD 2,002.00 in tax and USD 33,122.50 out the door for the synthetic Maryland dealer example. (2026-12-06, [evidence](README.md#example))
<!-- /generated:comparison -->

## Install

In Claude Code 2.1.275 or later, use the first command. For other agents supported by the skills CLI, use the second.

<!-- generated:install -->
```text
/plugin install buy-me-a-car --marketplace DaizeDong/buy-me-a-car
```

```bash
npx skills add DaizeDong/buy-me-a-car
```
<!-- /generated:install -->

Requires Python 3.10+, Git, Chromium or Edge for PDFs, and local
[fleet-guards](https://github.com/DaizeDong/fleet-guards) and
[fleet-style](https://github.com/DaizeDong/fleet-style) checkouts named by
`git config --global fleet.guards` and `fleet.style`. The source installation below registers the skills as local links.

```sh
git clone https://github.com/DaizeDong/buy-me-a-car.git
cd buy-me-a-car
git config core.hooksPath .githooks
python -m pip install -r requirements.txt -e "$(git config --get fleet.guards)"
python tools/install.py            # preview
python tools/install.py --apply    # link all 16 skills under ~/.agents/skills (--target for another host)
python tools/doctor.py
```

Start a new agent session after installing. Set up private storage before saving buyer records.

## Private Storage

Real criteria, captures, quotes, inbox state, reports and feedback live only in a PRIVATE companion
Git repository, never in this one. Point one selector at it, then check the destination:

```sh
export BUY_ME_A_CAR_CONFIG="<private-companion-root>"
python tools/runtime_paths.py --write
```

Initialize a new companion once with
`python skills/orchestrator/scripts/config_cli.py init --config-dir "<private-companion-root>"`.
Writes must land in a place the companion layout declares; reads without a companion report `UNINITIALIZED`.
Settings (PDF browser and timeout) all have defaults; [CONFIG.md](CONFIG.md) lists them.
[DATA.md](DATA.md) covers initialization, selector order and switching; the companion layout is
[layout.json](layout.json), one tree with a description on every node.

## Example

A synthetic Maryland dealer calculation with demonstration fees:

```sh
python skills/orchestrator/scripts/otd_calculator.py --state MD --sales 30000 --doc 800 --title 200 --reg 120.50 --forward --json
```

[examples/](examples/README.md) holds nine generated, fictional scenarios; they show expected
behavior, not measured outcomes.

## Limits

- State data covers 50 states and DC, but verified calculation profiles are narrower and expire when
  their evidence is stale; unknown fields stay unknown.
- Inventory, incentives, CPO terms and fees are verified at use from their sources; a captured
  listing shows what was seen, not current availability.
- The buyer research renderer writes Chinese; dealer proposals have EN, CN and ES layouts; the
  dealer-email renderer writes ASCII English.
- Mail, scheduling, delivery and booking depend on host integrations and authorization.

## Documentation

<!-- generated:docs -->
- [CONFIG.md](CONFIG.md)
- [DATA.md](DATA.md)
- [PHILOSOPHY.md](PHILOSOPHY.md)
- [ROADMAP.md](ROADMAP.md)
<!-- /generated:docs -->

## Acknowledgements and Citation

Built with [skill-smith](https://github.com/DaizeDong/skill-smith) (MIT); buy-me-a-car keeps its own [LICENSE](LICENSE). To cite buy-me-a-car, use [CITATION.cff](CITATION.cff) ("Cite this repository" on GitHub).

## License

MIT, see [LICENSE](LICENSE).
