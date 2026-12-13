# Home Credit Default Risk

Predicting loan default for the Kaggle competition Home Credit Default Risk, step by step:
from a naive baseline, through data cleaning and feature engineering, to a tuned gradient boosting model.

## Results

| Stage | Model | Validation ROC-AUC | Kaggle public / private |
|---|---|---|---|
| 1. Baseline | Decision tree, no limits | 0.542 | 0.530 / 0.531 |
| 2. Feature engineering | Same decision tree | 0.547 | 0.546 / 0.530 |
| 3. Model comparison | Gradient boosting, tuned | 0.765 | 0.761 / 0.760 |

## Notebooks

| Notebook | Contents |
|---|---|
| `01_baseline.ipynb` | Minimal pipeline: drop sparse columns, fill gaps, one-hot encoding, unconstrained decision tree |
| `02_feature_engineering.ipynb` | EDA, column selection, anomaly and missing-value flags, five new features, each experiment averaged over 4 seeds, permutation importance |
| `03_model_comparison.ipynb` | Logistic regression, decision tree and gradient boosting with default parameters, then `GridSearchCV` with 6-fold cross-validation |

Shared data preparation lives in `src/home_credit.py`.

## Key findings

- `DAYS_EMPLOYED = 365243` in 18 % of rows marks pensioners and unemployed clients. Their default rate is 5.4 % against 8.7 % for the rest.
- In the fixed-model experiments no single new feature gets outside the noise. All five together give +0.0045 ROC-AUC over the cleaned data.
- `EXT_MEAN`, the mean of the three external scores, is the most important feature for every model.
- The unconstrained tree overfits (train ROC-AUC = 1.0). With `max_depth=7` and `min_samples_leaf=200` it reaches 0.733 on validation.
- Gradient boosting is the best model (0.765), logistic regression is close (about 0.75).

## Project structure

```
data/           application_train.csv and application_test.csv from Kaggle (not in the repository)
notebooks/      the three notebooks above
src/            shared data preparation
reports/        kept and dropped columns
images/         Kaggle submission screenshots
submissions/    generated submission files (not in the repository)
```

## Run

Download `application_train.csv` and `application_test.csv` from the competition page into `data/`, then:

```
pip install -r requirements.txt
cd notebooks
jupyter notebook
```

Run the notebooks in order. Notebook 2 takes about 10 minutes, notebook 3 about 7 minutes on a 2-core CPU.
