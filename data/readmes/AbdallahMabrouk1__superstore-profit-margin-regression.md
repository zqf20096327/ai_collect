# Superstore — Profit Margin Regression

Machine learning regression project that predicts how profitable an order line will be — its **profit margin** (`Profit / Sales`) — using only information known at the time of sale.

## Overview

Raw profit is dominated by a few very large orders (up to ~$22,600 in sales), which makes it an unstable regression target. This project shows that predicting **profit margin** instead stabilizes modeling, then builds models progressively — from a naive baseline to tree ensembles — with leak-free preprocessing, cross-validation, a GroupKFold leakage check, and error analysis.

**Key finding:** discount is the primary driver of profitability (correlation `r = -0.86` with margin). A simple linear model (`Margin ≈ 0.425 − 1.944 × Discount`) puts the break-even point at about **22% discount**; every discount level from 30% upward loses money on average.

## Dataset

- **Sample - Superstore** — 9,994 order lines, 21 columns, 0 missing values.
- 18.7% of rows are loss-making.
- Target: `Margin = Profit / Sales`.
- Features (known at order time, `Profit` excluded to prevent leakage):
  - Numeric: `Sales`, `Quantity`, `Discount`
  - Categorical: `Category`, `Sub-Category`, `Segment`, `Ship Mode`, `Region` (one-hot encoded inside the scikit-learn pipeline)

## Approach

1. **EDA** — verified why margin beats raw profit as a target (5-fold CV R² of a 3-feature linear model: `0.153` on raw profit vs `0.747` on margin), margin by discount level, category/sub-category/region breakdowns (Central region's negative margin is explained by heavier discounting, not geography).
2. **Progressive modeling** — same 80/20 train/test split (`random_state=42`) for every model; preprocessing fit inside each training fold.
3. **Validation** — 5-fold cross-validation for model selection, plus a `GroupKFold` check by `Order ID` confirming scores are not inflated by split-order leakage (matches KFold within ±0.001).
4. **Error analysis** — where the best model is wrong, by category, sub-category, and discount tier.

## Results

| Model | Features | CV R² | Test R² | Test MAE | Test RMSE |
|---|---|---|---|---|---|
| Baseline (average margin) | None (mean) | -0.001 | 0.000 | 0.292 | 0.473 |
| Linear Regression (Discount only) | 1 numeric | 0.745 | 0.749 | 0.170 | 0.237 |
| Decision Tree (depth 3) | 3 numeric | 0.871 | 0.880 | 0.125 | 0.164 |
| Decision Tree (depth 6) | 3 numeric + 5 categorical | 0.939 | 0.944 | 0.076 | 0.112 |
| Random Forest | 3 numeric + 5 categorical | 0.956 | 0.961 | 0.059 | 0.093 |
| **Gradient Boosting** | 3 numeric + 5 categorical | **0.957** | **0.963** | **0.060** | **0.091** |

Best model: **HistGradientBoostingRegressor** — test R² = 0.963, MAE = 0.060.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook Gradient_Zero_Superstore_Regression.ipynb
```

Run all cells top to bottom. The notebook loads `Sample - Superstore.csv` from the same folder (with `encoding='windows-1252'` for special characters in product names).

## Files

| File | Description |
|---|---|
| `Gradient_Zero_Superstore_Regression.ipynb` | Main notebook: EDA, modeling, validation, error analysis |
| `Sample - Superstore.csv` | Dataset (9,994 rows) |
| `Gradient_Zero_ML_Project_Guide.html` | Full project guide (Arabic) — open in a browser |
| `requirements.txt` | Python dependencies |

## Project team

- Mustafa Darwish
- Abdullah Mabrouk
- Ziad Sultan
- Mohamed Hammad
- Abdullah Elfar
- Ammar Ali
- Esraa Masoud
- Esraa Elsaeed
- Mariam Mohamed
- Enas Badawy

## License

MIT — see [LICENSE](LICENSE).
