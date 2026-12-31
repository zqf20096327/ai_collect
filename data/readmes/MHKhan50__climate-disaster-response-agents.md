# Climate and Disaster Response: Will the Tweet Filter Work on the Next Disaster?

[![CI](https://github.com/MHKhan50/climate-disaster-response-agents/actions/workflows/ci.yml/badge.svg)](https://github.com/MHKhan50/climate-disaster-response-agents/actions/workflows/ci.yml)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25128645.svg)](https://doi.org/10.5281/zenodo.25128645)

**Responders filter social media for posts that help (damage, people affected, needs). A filter trained on past
disasters is used on a new one. How much worse is it there than the usual random-split score suggests, and how many
labels from the new disaster close the gap, and which tweets should be labelled first?**

Version `0.2.0` · Python 3.10+ · numpy, scikit-learn, matplotlib · CPU, about 8 minutes (plus about 45 minutes for
the label-selection study)

## For the people reading the posts

`crisisfilter.responder` helps a response desk read ranked posts faster; the study and its results are unchanged.
Nothing is hidden and nobody is tracked.

```bash
python -m crisisfilter.responder_cli posts.csv --places districts.csv --archive last_year.csv --lang ur
python -m crisisfilter.responder_cli agreement labels.csv          # Cohen's kappa between two labellers
```

| Part | What it does |
|---|---|
| Needs | rescue, medical, water, food, shelter, missing people, power and signal, transport, from English, Roman Urdu and Urdu words |
| Places | from a gazetteer you supply (place, lat, lon) or coordinates in the post |
| Same event | copies and close rewrites, or the same need in the same place, grouped within 12 hours |
| Rumour and recycling | wording that asks to be forwarded, unconfirmed claims, shouting, big claims to check; posts repeating an old one or naming a past year |
| Care | handles and phone numbers masked |
| Outputs | an hourly summary (needs, places, posts to read first) in English or Urdu, a needs map and a chart |
| Labelling | agreement between two labellers |

## Easy start (no terminal needed)

1. Download this repository (green **Code** button → **Download ZIP**) and unzip it, or clone it.
2. On a Mac, double-click **`start.command`** (the first time, right-click → Open, because it was downloaded).
   On Windows or Linux, run `python -m crisisfilter.ui` after `pip install -e .`.
3. A page opens in your browser. Pick the task, choose your files, press **Run**. The result and every file it
   writes appear on the page, with download links.

The page runs only on your computer and needs the private link printed in the window; nothing is uploaded anywhere.
It is built from the command line, so it always offers exactly what the tool can do.

## Key findings

1. **A random split overstates the filter by about seven AUROC points.** Mean AUROC per event is 0.917 on a random
   split and 0.850 on a disaster the model has not seen (difference +0.068, 95% interval +0.050 to +0.088).
2. **A new kind of disaster costs more again.** With no disaster of the same type in training, AUROC is 0.830, and
   the information-type macro-F1 falls from 0.599 to 0.446.
3. **Past disasters are worth far more than early labels.**
   - A model trained only on the first 25 tweets of the new disaster reaches AUROC 0.661.
   - The same 25 tweets added to past disasters reach 0.868.
   - Even with 200 new labels, the event-only model (0.834) stays below the past-data model with no new labels at all
     (0.853).
4. **Which tweets you label matters, but only a little.** At every budget from 25 to 200 tweets, picking the most
   uncertain or most diverse tweets beats labelling them in crawl order. The gain is significant but small, +0.5 to
   +0.9 AUROC points (at 100 tweets: uncertainty +0.009, 95% interval +0.003 to +0.014). Labelling more tweets matters
   more than choosing them cleverly.

## Use it: the response desk on day one

```bash
python -m crisisfilter.desk train --out filter.joblib                       # once: all 26 past disasters
python -m crisisfilter.desk triage posts.csv --model filter.joblib --out ranked.csv --ask 25
python -m crisisfilter.desk retrain --model filter.joblib --labels my_labels.csv --out filter2.joblib
```

The workflow the findings point to. Start from all past disasters (finding 3), rank the new disaster's posts by
the chance that they are informative and give each its information type, and expect the ranking to be weaker than
a random-split score suggests (findings 1 and 2). `triage` also writes the 25 posts the filter is least sure about,
for a person to label first (finding 4); `retrain` adds those labels to the past data rather than training on them
alone. The ranking is a reading order for people; nothing is hidden or deleted.

## After the response: recovery case files

`crisisfilter.recovery` checks applicant case files against a document checklist (identity, proof of occupancy,
damage evidence, insurance outcome) and against the OpenFEMA
[Disaster Declarations Summaries](https://www.fema.gov/openfema-data-page/disaster-declarations-summaries-v2): is the
county a designated area, is the damage date inside the incident period, was Individual Assistance declared there.
Each item is present (with the supporting document ids), missing or in conflict, and the queue puts conflicts first.

```bash
python -m crisisfilter.recovery examples/recovery/cases.json --declarations examples/recovery/declarations.csv
```

Completeness is not eligibility: the output never says that a household is eligible or not, and a check rejects text
that does. The example cases and disaster number are synthetic.

## Data
**CrisisLexT26** (Olteanu, Vieweg and Castillo, 2015, CSCW; MIT): 27,933 crowd-labelled tweets from 26 crises of
2012-2013 (floods, earthquakes, typhoons, wildfires, a meteor, haze, and ten human-induced events such as explosions,
train crashes and a building collapse). 60.3% are "related and informative". Informative tweets also carry an
information type (affected individuals, infrastructure and utilities, donations and volunteering, caution and advice,
sympathy, other useful information). Downloaded from the authors' GitHub repository; tweet text is not committed.

## Design
One model (TF-IDF word 1-2 grams and logistic regression), four ways to test it, from optimistic to realistic:

| Setting | What the model has seen |
|---|---|
| random | a 5-fold split over all tweets: the test disaster is in training |
| leave one event out (LOEO) | the other 25 disasters, not this one |
| leave one hazard type out (LOHO) | no disaster of this kind (e.g. no floods when testing floods) |
| LOEO + k | the other 25 disasters plus the first k labelled tweets of the new one (k = 50, 100) |

Tasks: informative or not (AUROC, F1) and the information type of informative tweets (macro-F1). Intervals: paired
bootstrap over the 26 events.

## Results

| Setting | AUROC (pooled) | AUROC (mean over events) | F1 informative | Type macro-F1 |
|---|---|---|---|---|
| random | 0.926 | 0.917 | 0.878 | 0.599 |
| LOEO | 0.847 | 0.850 | 0.819 | 0.502 |
| LOHO | 0.821 | 0.830 | 0.795 | 0.446 |
| LOEO + 50 | 0.874 | 0.869 | 0.830 | 0.515 |
| LOEO + 100 | 0.881 | 0.876 | 0.832 | 0.519 |

![Scores by evaluation setting](figures/generalisation.png)

- Random minus LOEO, AUROC per event: **+0.068 [+0.050, +0.088]**.
- LOEO + 100 minus LOEO: **+0.027 [+0.015, +0.041]**.
- Hardest unseen events: Savar building collapse 0.736, Costa Rica earthquake 0.742, Russian meteor 0.746. Easiest:
  NY train crash 0.955, Typhoon Pablo 0.920.

**What the numbers say**
1. **A random split overstates the filter by about seven AUROC points.** The honest test for a response tool is a
   disaster it has not seen.
2. **A new kind of disaster costs more again.** Without any disaster of the same type in training, AUROC drops to
   0.821 and the type of information is the most fragile (macro-F1 0.599 → 0.446): what counts as "infrastructure" or
   "caution" depends on the hazard.
3. **A hundred early labels recover about a third of the gap** (0.847 → 0.881 against 0.926). Labelling the first
   tweets of a new disaster is worth doing, but it does not replace data from similar past events.
4. **Unusual events are the hardest**, such as a meteor or a building collapse, where the vocabulary of help and damage
   differs from floods and storms, which make up most of the training data.

### Which tweets to label first

Each event's tweets are split once at random into a held-out half (the test set) and a pool. `k` tweets are labelled
from the pool by one of five strategies:
- the first `k` in crawl order
- `k` at random (3 seeds)
- the `k` most uncertain under the model trained on past disasters
- the `k` most diverse (one per k-means cluster)
- the first `k` alone, without past disasters

The model is retrained on past disasters plus the chosen tweets. Every strategy is scored on the same held-out half.

| Tweets labelled | first k | random | most uncertain | most diverse | first k, no past disasters |
|---|---|---|---|---|---|
| 0 | 0.853 | 0.853 | 0.853 | 0.853 | — |
| 25 | 0.868 | 0.874 | 0.875 | **0.877** | 0.661 |
| 50 | 0.876 | 0.880 | **0.885** | 0.884 | 0.737 |
| 100 | 0.886 | 0.890 | **0.894** | 0.890 | 0.797 |
| 200 | 0.893 | 0.899 | **0.902** | **0.902** | 0.834 |

Mean AUROC over the 26 events on the held-out half. Paired intervals against crawl order are in
`results/summary.json` (`labelling.summary`).

![Label selection](figures/label_selection.png)

**Limits.** Tweets from 2012-2013 in English, Spanish, Italian and Portuguese; one bag-of-words model (a multilingual
transformer is the next comparison); the "first k" tweets follow the file order, used as a stand-in for the first
labels collected; crowd labels contain noise.

## Run
```bash
pip install -e ".[dev]"
pytest -q
crisisfilter --data data --out results --figures figures          # full run with the label-selection study
crisisfilter --skip-labelling                                       # evaluation settings only (~8 min)
```
Output: `results/summary.json` and the figures in `figures/`.

## Changelog

- **0.2.0:**
  - added the label-selection study: five strategies, four budgets, a shared held-out half per event, and paired
    intervals
  - added the `crisisfilter` command, figures and 6 tests
- **0.1.0:** random, leave-one-event-out, leave-one-hazard-out and warm-start evaluation.

## Related work
- Olteanu, Vieweg and Castillo (2015). What to expect when the unexpected happens: social media communications across
  crises. CSCW.
- Imran, Mitra and Castillo (2016). Twitter as a lifeline: human-annotated Twitter corpora for NLP of crisis-related
  messages. LREC.
- Alam et al. (2021). HumAID: human-annotated disaster incidents data from Twitter. ICWSM.
- Settles, B. (2009). Active learning literature survey. University of Wisconsin–Madison, Computer Sciences Technical
  Report 1648.

## Licence and citation
Code: MIT. See `CITATION.cff`. CrisisLexT26 keeps its own licence (MIT) and Twitter's terms for tweet content.

## Development

```bash
make install   # dependencies
make test      # unit tests
make lint      # ruff lint and format check
```

Every push runs lint and tests on Python 3.10 and 3.12 (GitHub Actions).

## Limits

- The desk starts from a model trained on past disasters; on a new kind of event it is weakest exactly on day one,
  which is why it asks a person to label the messages it is least sure of.
- Results come from public crisis datasets; it has not run in a live response centre.
- It sorts messages for people to read; it never answers or dispatches on its own.

## Authors

**Muzammal Hussain**

Software engineer, data scientist and AI researcher based in Glasgow, United Kingdom (ORCID: [0009-0001-2570-5686](https://orcid.org/0009-0001-2570-5686)).
