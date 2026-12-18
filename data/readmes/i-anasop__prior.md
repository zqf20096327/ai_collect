<div align="center">

<img src="assets/logo.png" alt="Prior logo" width="96">

# Prior

**Explainable student outcome estimator built on Naive Bayes**

Answer a few questions. Get the probability of Dropout, Enrolled or Graduate, and see exactly why.

[**Live demo**](https://i-anasop.github.io/prior/) &nbsp;|&nbsp; [**Notebook**](notebooks/Prior_KRR_Bayesian_Project.ipynb) &nbsp;|&nbsp; [Open in Colab](https://colab.research.google.com/github/i-anasop/prior/blob/main/notebooks/Prior_KRR_Bayesian_Project.ipynb)

![License](https://img.shields.io/badge/license-MIT-02A84B) ![Model](https://img.shields.io/badge/model-Naive%20Bayes%20%2B%20TAN-046B34) ![Backend](https://img.shields.io/badge/backend-none-09CD65) ![Data](https://img.shields.io/badge/data-4%2C424%20students-4F46E5)

<img src="assets/screenshots/02-estimate.png" alt="Prior estimate screen" width="860">

</div>

## Overview

Institutions need to spot students who may drop out early, and they need to understand why. A black box score is hard to trust and harder to act on. Prior is a probabilistic, explainable alternative: a Naive Bayes classifier whose every number comes from a table of counts that anyone can read.

The project has two parts:

- **A Jupyter notebook** that builds the model from scratch and covers probability foundations, Laplace smoothing, inference queries, evaluation, error analysis and a Tree-Augmented Naive Bayes (TAN) extension.
- **A web app** that runs the trained model in the browser as a short conversation, then explains the result in plain terms.

It was built as the semester project for Knowledge Representation and Reasoning (KRR) at NUTECH.

## The app

| | |
|---|---|
| **Guided conversation** | Eleven short questions, one at a time, with a progress tracker and a skip option for anything unknown. |
| **A clear estimate** | An animated result card with the three probabilities and the most likely outcome. |
| **Full explanation** | A full-screen view shows which answers pushed the estimate, your answers, and the exact calculation. |
| **Learn by touch** | The documentation page has live demos for Bayes' rule, combining evidence, smoothing and independence. |
| **Model card** | Data, model comparison, metrics, confusion matrix, base rates and likelihood tables. |
| **No backend** | The trained tables are embedded in a single HTML file and the arithmetic runs in the browser. |
| **Responsive** | Works on phones, tablets and desktops. |

<table>
<tr>
<td width="50%"><img src="assets/screenshots/01-assess.png" alt="Question screen with CGPA slider"></td>
<td width="50%"><img src="assets/screenshots/03-why.png" alt="Why view with evidence"></td>
</tr>
<tr>
<td><img src="assets/screenshots/04-how-it-works.png" alt="How it works page"></td>
<td><img src="assets/screenshots/05-results.png" alt="Results page with confusion matrix"></td>
</tr>
</table>

<div align="center"><img src="assets/screenshots/06-mobile.png" alt="Mobile view" width="280"></div>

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

The notebook also trains a TAN Bayesian network that lets each feature depend on one other feature, to measure what the independence assumption costs.

## Results

Evaluated on a stratified held-out test set of 1,328 students (70/30 split, seed 42), using 10 engineered features.

| Model | Accuracy | Macro F1 | Log loss |
|---|---|---|---|
| Naive Bayes | 0.715 | 0.651 | 0.851 |
| Logistic Regression (10 features) | 0.740 | 0.652 | 0.628 |
| Logistic Regression (34 raw features) | 0.770 | 0.686 | 0.577 |
| TAN Bayesian network | 0.739 | 0.650 | 0.643 |

Naive Bayes per outcome:

| Outcome | Precision | Recall | F1 |
|---|---|---|---|
| Dropout | 0.81 | 0.68 | 0.74 |
| Enrolled | 0.36 | 0.42 | 0.39 |
| Graduate | 0.81 | 0.84 | 0.82 |

What the numbers say:

- Naive Bayes matches Logistic Regression on the same features in macro F1 while staying fully explainable.
- Its probabilities are more overconfident (higher log loss) because correlated answers, such as the two semesters, are counted twice. The TAN network corrects part of this.
- Enrolled is the hardest outcome: these students sit between Dropout and Graduate.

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
├── index.html                  Built single-file app (served by GitHub Pages)
├── src/index.template.html     App source with placeholders for logo and model
├── scripts/build_app.py        Inlines the logo and trained model into index.html
├── model/prior_model.json      Trained Naive Bayes tables plus evaluation results
├── notebooks/                  Full analysis notebook with saved outputs
├── data/                       Dataset and source notes
├── assets/                     Logo and screenshots
├── requirements.txt            Python packages for the notebook
└── LICENSE
```

## Run it yourself

**The app.** Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
```

**Rebuild the app** after changing the template or the model:

```bash
python scripts/build_app.py
```

**The notebook.** Open it in [Colab](https://colab.research.google.com/github/i-anasop/prior/blob/main/notebooks/Prior_KRR_Bayesian_Project.ipynb) and choose Run all. It loads the dataset from this repository. To run it locally:

```bash
pip install -r requirements.txt
jupyter notebook notebooks/Prior_KRR_Bayesian_Project.ipynb
```

Running the notebook regenerates `prior_model.json`. Copy it to `model/` and run the build script to update the app.

## Data and credits

The dataset is *Predict Students' Dropout and Academic Success* (4,424 students, 3 outcomes), released under CC BY 4.0. See [data/README.md](data/README.md) for details.

> Realinho, V., Machado, J., Baptista, L., and Martins, M. V. (2022). Predicting Student Dropout and Academic Success. *Data*, 7(11), 146.

Built with Python, scikit-learn, pgmpy, and plain HTML, CSS and JavaScript.

## Limitations and responsible use

- The model learned from students at one Portuguese institution. Estimates for students elsewhere are a demonstration of the method, not a validated prediction.
- Naive Bayes can be overconfident when answers agree with each other. Treat high values as a strong signal, not a certainty.
- Binning loses detail, and the CGPA conversion is an assumption.
- Prior supports decisions, it does not make them. Use it to offer help such as tutoring or financial advice, never to penalise a student, and check results across groups before any real use.

## Team

Group project for Knowledge Representation and Reasoning, National University of Technology (NUTECH), submitted to Mam Faria.

M. Anas, Ismail Shah, M. Rehan, Inshal Raza

## License

Code is released under the [MIT License](LICENSE). The dataset keeps its original CC BY 4.0 license.
