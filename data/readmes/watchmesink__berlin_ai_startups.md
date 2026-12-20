# Product Radar

[**Browse AI product roles →**](https://watchmesink.github.io/berlin_ai_startups/) · [Companies hiring in Europe](https://watchmesink.github.io/berlin_ai_startups/?view=companies) · [Your shortlist](https://watchmesink.github.io/berlin_ai_startups/?view=saved)

Find product work in Berlin, elsewhere in Germany, or remotely across Europe. Start with [Berlin or Germany remote](https://watchmesink.github.io/berlin_ai_startups/?location=from-berlin), [AI agents](https://watchmesink.github.io/berlin_ai_startups/?theme=Agents), [developer tools](https://watchmesink.github.io/berlin_ai_startups/?theme=Developer+tools) or [the newest postings](https://watchmesink.github.io/berlin_ai_startups/?sort=recent).

## What the site tracks

**Companies** can be headquartered anywhere and at any funding stage. Each has a current vacancy in Europe in at least one team. The directory covers companies building models, compute infrastructure, developer tools, agents and AI applications, as well as dedicated AI teams inside larger businesses. An employer page shows evidence of hiring and links to the full board.

Where available, employer pages also show team size and funding from the December 2026 archive. Filter for [seed or angel financing](https://watchmesink.github.io/berlin_ai_startups/?view=companies&funding=seed) or [Series A](https://watchmesink.github.io/berlin_ai_startups/?view=companies&funding=a) under **More filters**. These historical figures may have changed since that research.

**Roles** include product managers, [builders](https://watchmesink.github.io/berlin_ai_startups/?type=Builder), [owners](https://watchmesink.github.io/berlin_ai_startups/?type=Owner), product leaders and [adjacent roles](https://watchmesink.github.io/berlin_ai_startups/?type=Adjacent) with evidence of product ownership. Some roles at AI companies cover the wider product. Use [Explicit AI work](https://watchmesink.github.io/berlin_ai_startups/?ai=1) for jobs with direct AI responsibilities. Diversified employers always need that signal.

**Location matters.** A London office, German customers or a European time zone alone cannot qualify a job for the roles view. [Check DE](https://watchmesink.github.io/berlin_ai_startups/?location=eu) marks broader remote regions such as Europe, EMEA or worldwide where employment in Germany needs confirmation. Read the posting for residence, office days, language, work authorization and travel.

## Keep a shortlist

- Search by title, company, location or topic. Filters and open listings have shareable URLs.
- Save employers and use [Saved companies only](https://watchmesink.github.io/berlin_ai_startups/?following=1) to see their matching roles.
- Track saved, applied, interviewing and archived roles. Saved items stay in this browser on this device. Export a CSV before clearing browser data.
- Check [new since the last refresh](https://watchmesink.github.io/berlin_ai_startups/?age=new). The initial import is the baseline. “Posted” is supplied by the employer and “Added” is the first time this tracker saw that opening.

## Updates and coverage

The [Check directory workflow](https://github.com/watchmesink/berlin_ai_startups/actions/workflows/check.yml) checks the date daily at 06:17 UTC. Once two UTC calendar days have passed, it reads the registered boards, validates the results, commits the snapshot and publishes GitHub Pages. **Run workflow** on `main` forces an immediate refresh. Pushes to `main` also publish validated changes. Pull requests run offline checks.

The [source registry](data/companies.json) includes employers with no current matches so that they can reappear when hiring resumes. A failed board is flagged and excluded from live counts. A broad outage or a sharp drop in matches stops publication. See [the plan and coverage limits](PLAN.md) and [contribution guide](CONTRIBUTING.md).

[Download the current public data](https://watchmesink.github.io/berlin_ai_startups/data.json) · [Report an issue or suggest an employer](https://github.com/watchmesink/berlin_ai_startups/issues/new/choose)

## Local development

Use Python 3.11 or newer. The tracker uses the Python standard library. The static site needs no bundler or API keys.

```sh
python3 -m unittest discover -s tests -v
python3 -m tracker.validate
python3 scripts/check.py
node --check site/app.js
python3 -m tracker.build
```

Open `_site/index.html` in a browser. Node is used only for the optional JavaScript syntax check. To read live employer boards, run `python3 -m tracker.refresh`, then build again. This replaces `data/current.json` after validation.

## Original research

The December 2026 [Berlin directory and Europe’s Compute 100](archive/README.md) and [Germany PM list and watchlist](archive/AI_PM_ROLES_IN_GERMANY.md) are preserved for historical research, including funding and team estimates.

Curated by [Gleb Melnikov](https://www.linkedin.com/in/melnikovgleb/). Contributions are welcome. See the [license](LICENSE) and [asset credits](NOTICE.md).
