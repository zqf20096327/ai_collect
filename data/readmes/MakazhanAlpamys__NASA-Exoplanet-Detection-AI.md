# NASA Exoplanet Detection

A machine-learning system that flags exoplanet candidates in NASA mission data (Kepler, K2, TESS), with a Streamlit app for predictions, model comparison and validation on independent datasets.

## What it does

- **Models:** LightGBM, RandomForest, ExtraTrees, AdaBoost, XGBoost and a stacking ensemble, trained on Kepler Objects of Interest.
- **Predictions:** one object by manual entry, or a CSV batch with downloadable results. You can pick a model per prediction or compare all of them.
- **External validation:** the models are tested on the TESS TOI and K2 datasets, reporting accuracy, precision, recall, F1 and ROC-AUC.
- **Threshold and calibration:** an adjustable decision threshold and optional isotonic calibration.
- **Explainability:** SHAP feature importance and per-prediction waterfall plots.
- **Retraining:** full retraining, or quick hyperparameter changes for RandomForest and LightGBM.
- **Reports:** performance report exportable as HTML.

## Files

```
data_preprocessing.py       loading, cleaning, feature engineering
models.py                   model creation, training, evaluation
train_models.py             end-to-end training pipeline
web_app.py                  Streamlit app
normalize_external_csvs.py  normalises the TOI and K2 CSVs
generate_test_data.py       generates mock CSVs for testing
data/                       KOI, TOI and K2 CSV files
models/                     trained models (*.joblib)
reports/                    generated performance reports
```

## Run

```bash
python -m venv nasa_exoplanet_env
source nasa_exoplanet_env/bin/activate      # Windows: nasa_exoplanet_env\Scripts\activate
pip install -r requirements.txt
```

Download the data from the [NASA Exoplanet Archive](https://exoplanetarchive.ipac.caltech.edu/) and put these files in the project root with exactly these names:

- `Kepler Objects of Interest (KOI).csv`
- `TESS Objects of Interest (TOI).csv`
- `K2 Planets and Candidates.csv`

Train (optional; this writes `exoplanet_models_*.joblib` and reports):

```bash
python train_models.py
```

Start the app:

```bash
streamlit run web_app.py
```

Then open `http://localhost:8501`.

## Training pipeline

`train_models.py` loads and preprocesses the data, runs 5-fold cross-validation and a hold-out evaluation, validates on TOI and K2, and saves the models. Outputs: `reports/model_performance_report.png` and `reports/performance_report.txt`.

## External validation data

- **TOI:** needs column `tfopwg_disp` with values `CP`, `PC`, `FP`.
- **K2:** needs column `disposition` with values `CONFIRMED`, `CANDIDATE`, `FALSE POSITIVE`.
- Features are mapped to the KOI schema automatically (for example `pl_orbper` to `koi_period`, `pl_trandurh` to `koi_duration`, `st_teff` to `koi_steff`).
- To clean the files first, make copies named `TESS Objects of Interest (TOI) copy.csv` and `K2 Planets and Candidates copy.csv`, then run `python normalize_external_csvs.py`. It standardises labels, trims whitespace and fills missing RA/Dec from alternative columns.

## Threshold

A lower threshold finds more candidates (higher recall, lower precision); a higher one gives fewer false alarms (lower recall, higher precision).

## Test data

`python generate_test_data.py` writes four CSVs for the upload page: realistic, simple, large and edge-case data.

## Troubleshooting

| Problem | Fix |
|---|---|
| Models not loaded | Refresh the page or run `train_models.py` |
| SimpleImputer error | Open "Make Predictions" once to initialise the processor |
| External validation is empty | Check file names and the label columns |
| Feature mismatch | Check the dataset format against the requirements above |
| Memory errors | Use a smaller batch |

## Data

[NASA Exoplanet Archive](https://exoplanetarchive.ipac.caltech.edu/): Kepler, K2 and TESS mission data.

## License

MIT.
