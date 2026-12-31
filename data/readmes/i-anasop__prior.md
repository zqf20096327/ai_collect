<div align="center">

<img src="assets/logo.png" alt="Prior logo" width="96">

# Prior

**Explainable student outcome estimator built on Bayesian models**

Answer a few questions. Get the probability of Dropout, Enrolled or Graduate, and see exactly why.

[**Live site**](https://i-anasop.github.io/prior/) &nbsp;|&nbsp; [**Open the app**](https://i-anasop.github.io/prior/app/) &nbsp;|&nbsp; [**Notebook**](notebooks/bayesian_analysis.ipynb) &nbsp;|&nbsp; [Open in Colab](https://colab.research.google.com/github/i-anasop/prior/blob/main/notebooks/bayesian_analysis.ipynb)

[![Deploy](https://github.com/i-anasop/prior/actions/workflows/pages.yml/badge.svg)](https://github.com/i-anasop/prior/actions) ![Release](https://img.shields.io/github/v/release/i-anasop/prior?color=02A84B) ![Last commit](https://img.shields.io/github/last-commit/i-anasop/prior?color=4F46E5) ![License](https://img.shields.io/badge/license-MIT-02A84B) ![Model](https://img.shields.io/badge/model-semi--naive%20Bayes-046B34) ![Backend](https://img.shields.io/badge/backend-none-09CD65) ![Data](https://img.shields.io/badge/data-4%2C424%20students-4F46E5)

<img src="docs/images/estimate.png" alt="Prior estimate screen" width="860">

</div>

**Contents:** [Overview](#overview) · [The site](#the-site) · [The app](#the-app) · [How it works](#how-it-works) · [Results](#results) · [Dataset mapping](#from-your-answers-to-the-dataset) · [Repository](#repository-structure) · [Run it yourself](#run-it-yourself) · [FAQ](#faq) · [Data and credits](#data-and-credits) · [Limitations](#limitations-and-responsible-use)

## Overview

Institutions need to spot students who may drop out early, and they need to understand why. A black box score is hard to trust and harder to act on. Prior is a probabilistic, explainable alternative: a Bayesian classifier whose every number comes from a table of counts that anyone can read.

The project has two parts:

- **A Jupyter notebook** that builds the models from scratch and covers probability foundations, Laplace smoothing, inference queries, evaluation, error analysis, a Tree-Augmented Naive Bayes (TAN) network and the semi-naive model used by the app.
- **A web app** that runs the trained model in the browser as a short conversation, then explains the result in plain terms.

It started as a university course project on Bayesian methods in machine learning.

## Quick start

1. **Try it now:** open the [live app](https://i-anasop.github.io/prior/app/).
2. **Run it locally:** `python -m http.server 8000 --directory web`, then visit `localhost:8000`.
3. **Reproduce the results:** open the [notebook in Colab](https://colab.research.google.com/github/i-anasop/prior/blob/main/notebooks/bayesian_analysis.ipynb) and choose Run all.

## The site

The home page introduces Prior and links straight into the app. A minimal hero sits over an animated dot-matrix background of drifting whales.

<div align="center"><img src="docs/images/landing.png" alt="Prior landing page" width="860"></div>

## The app

| | |
|---|---|
| **Guided conversation** | Eleven short questions, one at a time, with a progress tracker and a skip option for anything unknown. |
| **A clear estimate** | An animated result card with the three probabilities and the most likely outcome. |
| **Full explanation** | A full-screen view shows which answers pushed the estimate, your answers, and the exact calculation. |
| **Learn by touch** | The documentation page has live demos for Bayes' rule, combining evidence, smoothing and independence. |
| **See the data** | Browse a preview of the real dataset, then open or download the full file. |
| **Model card** | Model comparison, metrics, confusion matrix, base rates and likelihood tables. |
| **No backend** | The trained tables are embedded in one HTML file and the arithmetic runs in the browser. |
| **Responsive** | Designed for phones, tablets and desktops. |

<table>
<tr>
<td width="50%"><img src="docs/images/assess.png" alt="Question screen with CGPA slider"></td>
<td width="50%"><img src="docs/images/why.png" alt="Why view with evidence"></td>
</tr>
<tr>
<td><img src="docs/images/how-it-works.png" alt="How it works page"></td>
<td><img src="docs/images/results.png" alt="Results page with metrics"></td>
</tr>
</table>

<table>
<tr>
<td width="33%"><img src="docs/images/mobile-assess.png" alt="Mobile question screen"></td>
<td width="33%"><img src="docs/images/mobile-estimate.png" alt="Mobile estimate screen"></td>
<td width="33%"><img src="docs/images/mobile-dataset.png" alt="Mobile dataset preview"></td>
</tr>
</table>

## How it works

Naive Bayes updates a base rate with each answer:

```
P(outcome | answers)  is proportional to  P(outcome) x P(answer 1 | outcome) x P(answer 2 | outcome) x ...
```

1. **Prior.** Start from how common each outcome is in the training data.
2. **Likelihoods.** Each answer is looked up in a table that shows how common that value is among students with each outcome.
3. **Combine.** Multiply the prior and the looked-up values for each outcome, then scale the three results to sum to 100%.
4. **Explain.** Each answer gets a score, the log of how much more likely it is under the chosen outcome than under the others.

Counts are smoothed with Laplace smoothing (add one) so that a value never seen with an outcome cannot force a probability to zero. Questions a user skips are left out of the product, which is the same as summing them out of the joint distribution.

**Semi-naive extension.** Plain Naive Bayes counts a semester's coursework and grade as two separate pieces of evidence, although they say almost the same thing. Prior keeps one joint table per semester, `P(coursework, grade | outcome)`, and treats the rest as independent. If only one of the two is answered, the other is summed out of the joint table. This makes the probabilities noticeably more honest (see log loss below).

## Results

Evaluated on a stratified held-out test set of 1,328 students (70/30 split, seed 42), using 10 engineered features. The three classes are Dropout, Enrolled and Graduate.

| Model | Accuracy | Macro F1 | Log loss | Dropout vs rest (accuracy / AUC) |
|---|---|---|---|---|
| Semi-naive Bayes (Prior) | 72.6% | 0.652 | 0.702 | 85.2% / 0.898 |
| Naive Bayes | 71.5% | 0.651 | 0.851 | 84.6% / 0.890 |
| TAN Bayesian network | 73.9% | 0.650 | 0.643 | 85.3% / 0.896 |
| Logistic Regression (10 features) | 74.0% | 0.652 | 0.628 | 86.0% / 0.899 |
| Logistic Regression (34 raw features) | 77.0% | 0.686 | 0.577 | 87.1% / 0.914 |

Per outcome for Prior:

| Outcome | Precision | Recall | F1 |
|---|---|---|---|
| Dropout | 0.81 | 0.69 | 0.75 |
| Enrolled | 0.37 | 0.37 | 0.37 |
| Graduate | 0.80 | 0.87 | 0.83 |

**Why isn't accuracy higher?**

- **Enrolled overlaps with the other two groups.** These students have not finished yet, so their profiles look like both future dropouts and future graduates. It is the hardest outcome for every model.
- **The ceiling is modest on this data.** Even Logistic Regression on all 34 raw columns reaches 77% three-class accuracy.
- **The question that matters most is answered well.** Telling dropouts from everyone else is 85% accurate with an AUC of 0.90.
- **Probabilities matter, not just labels.** Joint semester tables cut log loss from 0.851 to 0.702 compared with plain Naive Bayes, so the percentages shown to users are far less overconfident.

The notebook contains the full evaluation, including confusion matrices, calibration plots, cross-validation, error analysis and a fairness check by gender, scholarship and age.

## From your answers to the dataset

| The app asks | Dataset field | How it is used |
|---|---|---|
| Gender | Gender | As is |
| Age when you started | Age at enrollment | Four bands: 19 or less, 20 to 22, 23 to 29, 30 or more |
| Moved away from home | Displaced | Yes or no |
| Tuition fees up to date | Tuition fees up to date | Yes or no |
| Scholarship | Scholarship holder | Yes or no |
| Owes the university money | Debtor | Yes or no |
| Coursework passed (per semester) | Curricular units approved and enrolled | Approved divided by enrolled, in four bands |
| CGPA (per semester) | Curricular units grade (0 to 20) | HEC baseline: percentage = CGPA x 25, then grade = percentage / 5, so grade = CGPA x 5 |

CGPA bands: up to 2.0 maps to "10 or less", up to 2.4 to "10 to 12", up to 2.8 to "12 to 14", above 2.8 to "above 14". NUTECH grades relatively and publishes no official conversion formula, so the HEC baseline is a documented assumption. Replace it with an official table if one is issued.

The dataset's Course column is not used. Its 17 programs belong to a Portuguese institution and cannot be mapped honestly to other universities.

## Repository structure

```
prior/
├── web/                          Deployed site (served by GitHub Pages)
│   ├── index.html                Animated landing page
│   ├── app/index.html            The app (single file, built from src/)
│   └── assets/                   Landing page images and logo
├── src/
│   ├── landing.html              Landing page source
│   └── index.template.html       App source with placeholders for logo and model
├── scripts/
│   └── build_site.py             Builds web/ (inlines logo and trained model into the app)
├── model/
│   └── prior_model.json          Trained tables and evaluation results
├── notebooks/
│   └── bayesian_analysis.ipynb   Full analysis with saved outputs
├── data/
│   ├── dataset.csv               Source dataset
│   └── README.md                 Source, license and citation
├── docs/
│   ├── architecture.md           Pipeline diagram and design decisions
│   └── images/                   Screenshots
├── assets/                       Logo files
├── tests/                        Model, dataset, build and escaping checks
├── .github/workflows/            Pages deployment and CI
├── requirements.txt
└── LICENSE
```

## Run it yourself

**The site.** Open `web/index.html` (landing page) or `web/app/index.html` (the app) in a browser, or serve the folder:

```bash
python -m http.server 8000 --directory web
```

**Rebuild the site** after changing a template or the model:

```bash
python scripts/build_site.py
```

**The notebook.** Open it in [Colab](https://colab.research.google.com/github/i-anasop/prior/blob/main/notebooks/bayesian_analysis.ipynb) and choose Run all. It loads the dataset from this repository. To run it locally:

```bash
pip install -r requirements.txt
jupyter notebook notebooks/bayesian_analysis.ipynb
```

Running the notebook writes `prior_model.json`. Copy it to `model/` and run the build script to update the app.

**Deployment.** Every push to `main` that touches `web/` is published to GitHub Pages by the workflow in `.github/workflows/pages.yml`. There is no server to maintain.

## FAQ

<details><summary><b>Does Prior store my answers?</b></summary>

No. There is no server and no account. The model runs in your browser and nothing leaves it.
</details>

<details><summary><b>Why is three-class accuracy only in the low 70s?</b></summary>

Enrolled students overlap with both other groups, and even Logistic Regression on all 34 columns reaches 77%. Spotting dropouts versus everyone else is 85% accurate. See [Results](#results).
</details>

<details><summary><b>Can I use it for my own university?</b></summary>

Treat it as a demonstration. The model learned from one Portuguese institution, so retrain it on local data and use an official grade conversion before any real use.
</details>

<details><summary><b>How do I update the model?</b></summary>

Run the notebook, copy `prior_model.json` to `model/`, then run `python scripts/build_site.py`. Pushing to `main` redeploys the site.
</details>

## Data and credits

The dataset is *Predict Students' Dropout and Academic Success* (4,424 students, 3 outcomes), released under CC BY 4.0. See [data/README.md](data/README.md) for details.

> Realinho, V., Machado, J., Baptista, L., and Martins, M. V. (2022). Predicting Student Dropout and Academic Success. *Data*, 7(11), 146.

Built with Python, scikit-learn, pgmpy, and plain HTML, CSS and JavaScript. Icons from [Lucide](https://lucide.dev).

## Limitations and responsible use

- The model learned from students at one Portuguese institution. Estimates for students elsewhere are a demonstration of the method, not a validated prediction.
- Bayesian models can still be overconfident when answers agree with each other. Treat high values as a strong signal, not a certainty.
- Binning loses detail, and the CGPA conversion is an assumption.
- Prior supports decisions, it does not make them. Use it to offer help such as tutoring or financial advice, never to penalise a student, and check results across groups before any real use.

## Contributing

Ideas and fixes are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for setup, the build workflow and style notes.

## License

Code is released under the [MIT License](LICENSE). The dataset keeps its original CC BY 4.0 license.
