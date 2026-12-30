# Data Science Competitions

ML and data science competition solutions (2019–2023), organized by domain and year.

> **Note:** This repository was expanded from `COVID-19-Tweet-Classification-using-Roberta-and-Bert-Simple-Transformers`, now located in [`nlp/2020_zindi_covid19_tweet_classification/`](./nlp/2020_zindi_covid19_tweet_classification/).

## Competitions

Sorted newest to oldest.

| Year | Domain | Competition | Platform / Host | Result | Task & Metric | Primary Models |
|---:|---|---|---|---|---|---|
| 2023 | Regression | [5G Energy Consumption Modelling](./regression/2023_itu_5g_energy_consumption/) | ITU AI/ML in 5G / Zindi *(Team Farzi Data Scientists)* | Private Rank 1 (WMAPE: 0.0435) | Cross-device regression (WMAPE) | Keras ANN, FastAI ANN, SHAP |
| 2023 | Classification | [Fault Impact Analysis](./classification/2023_itu_fault_impact_analysis/) | ITU AI/ML in 5G / Zindi | Private LB F1: 0.7545 *(best single LGBM: 0.7661)* | Binary classification (F1) | LightGBM, CatBoost, XGBoost, HistGradientBoosting |
| 2021 | Classification | [AV JOB-A-THON (May 2021)](./classification/2021_av_jobathon_may/) | Analytics Vidhya | Private LB: 0.8734 *(baseline ~20th: 0.8733)* | Binary classification (ROC-AUC) | CatBoost, LightGBM, XGBoost |
| 2021 | Classification | [AV JOB-A-THON (Mar 2021)](./classification/2021_av_jobathon_mar/) | Analytics Vidhya | Private 10 / Public 15 | Cross-sell classification (ROC-AUC) | CatBoost, LightGBM, XGBoost |
| 2021 | Classification | [LTFS Data Science FinHack 3](./classification/2021_ltfs_finhack_3/) | LTFS / Analytics Vidhya | Private 13 / 500 (Public 14) | Multiclass classification (F1) | LightGBM + RFM features |
| 2020 | NLP | [COVID-19 Tweet Classification](./nlp/2020_zindi_covid19_tweet_classification/) | Zindi (`#ZindiWeekendz`) | Rank 1 / 216 | Text classification (Log Loss) | `roberta-large`, `bert-large` (`simpletransformers`) |
| 2020 | Time Series | [Women in the Loop DS Hackathon](./time_series_forecasting/2020_bain_women_ds_hackathon/) | Bain & Co. / Analytics Vidhya | Private 9 / Public 14 | Time series forecasting (RMSLE) | ExtraTrees, RF, XGBoost, GradientBoosting |
| 2020 | Time Series | [LTFS Data Science FinHack 2](./time_series_forecasting/2020_ltfs_finhack_2/) | LTFS / Analytics Vidhya | Public 24 / Private 32 / 6,300 *(RF v32: 22.85, ~8th)* | Time series forecasting (MAPE) | Random Forest, Bagging, Prophet, LightGBM, XGBoost |
| 2020 | Regression | [Chartbusters Song Popularity](./regression/2020_machinehack_chartbusters_popularity/) | MachineHack | AIR 5 / 600 | Regression + text features (RMSE) | XGBoost, GradientBoosting, TF-IDF |
| 2019 | Classification | [Amex Analyze This 2019](./classification/2019_amex_analyze_this/) | American Express *(Team KMAnalytica)* | AIR 1 / 1,500+ | Multiclass classification — fraud risk | XGBoost, AdaBoost, GradientBoosting |
| 2019 | Classification | [Predicting Food Delivery Time](./classification/2019_machinehack_food_delivery_time/) | IMS Proschool / MachineHack | AIR 2 / 1,400+ | Multiclass classification | CatBoost (Stratified 5-Fold, Max Voting) |
| 2019 | Classification | [ZS Data Science Challenge 2019](./classification/2019_zs_data_science_challenge/) | ZS Associates | AIR 11 / 8,000+ | Binary + NLP classification (ROC-AUC, Accuracy) | CatBoost, XGBoost, RF, LinearSVC, LogReg, NLTK |
| 2019 | Classification | [HDFC Bank ML Hiring Challenge '19](./classification/2019_hdfc_ml_hiring_challenge/) | HDFC Bank | AIR 33 / 4,330 | Imbalanced binary classification (ROC-AUC, F1) | XGBoost, CatBoost, ADASYN |

## Structure

```text
data_science_competitions/
├── classification/
│   ├── 2019_amex_analyze_this/
│   ├── 2019_hdfc_ml_hiring_challenge/
│   ├── 2019_machinehack_food_delivery_time/
│   ├── 2019_zs_data_science_challenge/
│   ├── 2021_av_jobathon_mar/
│   ├── 2021_av_jobathon_may/
│   ├── 2021_ltfs_finhack_3/
│   └── 2023_itu_fault_impact_analysis/
├── nlp/
│   └── 2020_zindi_covid19_tweet_classification/
├── regression/
│   ├── 2020_machinehack_chartbusters_popularity/
│   └── 2023_itu_5g_energy_consumption/
└── time_series_forecasting/
    ├── 2020_bain_women_ds_hackathon/
    └── 2020_ltfs_finhack_2/
```

Inside each folder (where available):
- `README.md` — problem statement, approach, and results
- `notebooks/` — Jupyter notebooks
- `data/` — datasets or submission files
- `docs/` — technical reports and reproduction guides
- `slides/` — presentation decks

## Author

Krishna Priya — [LinkedIn](https://www.linkedin.com/in/krishnapriya18) · [GitHub](https://github.com/krishnapriya-18)

## License

Code and documentation are licensed under the [MIT License](./LICENSE). Competition datasets remain subject to their original host terms.
