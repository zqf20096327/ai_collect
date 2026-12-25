# Induction Motor Fault Classification

Classical-ML pipeline that classifies the health state of a three-phase induction motor from
synchronized multi-sensor recordings (3 accelerometers, 1 microphone, 1 thermocouple) sampled at
**42 kHz**. Two tasks: **binary** (Healthy vs Faulty) and **multiclass** (8 fault codes).

Dataset reference: *Comprehensive Fault Diagnosis of Three-Phase Induction Motors Using
Synchronized Multi-Sensor Data Collection* — Nature *Scientific Data*, 2025.

![Pipeline from raw sensor recordings to the saved fault classifier](docs/images/pipeline.svg)

**Contents:** [Results](#headline-results) · [How it works](#how-it-works) · [Setup](#setup) · [How to run](#how-to-run) · [Use the model](#use-the-saved-model) · [Repo layout](#repo-layout) · [Limitations](#limitations)

## Headline Results

| Task | Best model | F1-macro | Accuracy | ROC-AUC | Notes |
|---|---|---|---|---|---|
| **Multiclass** (8 fault codes) | **RandomForest** (baseline) | **0.7716** | 0.7844 | 0.9731 (macro-OvR) | Selected as the persisted `final_pipeline.joblib` |

### Multiclass leaderboard (top 5)

| Rank | Model | Status | F1-macro | Accuracy | Balanced acc. |
|---|---|---|---|---|---|
| 1 | **RandomForest** | baseline | 0.7716 | 0.7844 | 0.7986 |
| 2 | XGBoost | tuned | 0.7651 | 0.7700 | 0.7914 |
| 3 | XGBoost | baseline | 0.7602 | 0.7661 | 0.7877 |
| 4 | ExtraTrees | baseline | 0.7511 | 0.7696 | 0.7736 |
| 5 | HistGB | tuned | 0.7506 | 0.7622 | 0.7850 |

![Baseline F1-macro of the 12 estimators on the 8-class task](reports/figures/07_baseline_models/f1_macro_multiclass.png)

### Per-fault results

![Share of each fault's test windows classified correctly, with the largest confusion](docs/images/fault_results.svg)

The values come from the [final model's confusion matrix](reports/figures/09_model_comparison/final_confusion_multiclass.png). Full baseline and tuned results are in [`reports/tables/09_master_results.csv`](reports/tables/09_master_results.csv).

## How It Works

### 1. Signals

Each recording holds five sensor channels. The spectrograms below show a 1 s slice of accelerometer 1 for one recording of each class.

![Spectrograms of accelerometer 1, one panel per fault code](reports/figures/03_eda/08_spec_accelerometer1.png)

| Code | Condition | Code | Condition |
|---|---|---|---|
| `H_H` | Healthy | `R_M` | Rotor mass unbalance |
| `B_R` | Broken rotor bar | `R_U` | Rotor unbalance |
| `F_B` | Faulty bearing | `S_W` | Shaft wobble |
| `K_A` | Keyway misalignment | `V_U` | Voltage unbalance |

### 2. Windows and features

Recordings are cut into 0.2 s windows (8,400 samples) with 50 % overlap, and windows never cross recordings. Each window becomes one row of 119 features:

| Group | Applied to | Per sensor | Features |
|---|---|---|---|
| Time domain (mean, RMS, kurtosis, crest factor, zero-crossing rate, ...) | 3 accelerometers + microphone | 14 | 56 |
| Frequency domain (7 spectral shape values + 4 band energies) | 3 accelerometers + microphone | 11 | 44 |
| Hilbert envelope | 3 accelerometers + microphone | 4 | 16 |
| Temperature (mean, std, slope) | thermocouple | 3 | 3 |

### 3. Split, train, select

- **Split**: `GroupShuffleSplit` on `(source_file, experiment)` keeps each recording entirely in train (10,098 windows, 102 recordings) or test (2,574 windows, 26 recordings). Tuning uses `GroupKFold` on the same groups.
- **Preprocessing**: 2 near-zero-variance features are dropped (117 remain) and `StandardScaler` is fitted on the training data only.
- **Models**: 12 estimators (LogReg, kNN, GaussianNB, LinearSVM, RBF-SVM, DecisionTree, RandomForest, ExtraTrees, GradientBoosting, HistGB, AdaBoost, XGBoost).
- **Class imbalance**: the 8 classes are balanced overall. Notebook 06 runs a SMOTE check that would fire for the binary task, but the resampled data is not saved, so no model here is trained on SMOTE samples.
- **Final model**: `Pipeline([VarianceThreshold, StandardScaler, RandomForestClassifier(n_estimators=200)])`.

### Notebooks

| # | Notebook | Outputs |
|---|---|---|
| 01 | `01_data_understanding.ipynb` | schema dump, class summary, raw-signal small-multiples |
| 02 | `02_data_cleaning.ipynb` | `motor_clean.parquet`, MAD outlier flags, dtype QA |
| 03 | `03_exploratory_data_analysis.ipynb` | 23 EDA figures: FFT/Welch/Hilbert/correlation/spectrograms |
| 04 | `04_signal_segmentation_and_windowing.ipynb` | `motor_windows.parquet` (12,672 windows × 8,400 samples, 50% overlap) |
| 05 | `05_feature_engineering.ipynb` | `motor_features.parquet` (119 features), feature dictionary |
| 06 | `06_preprocessing_and_resampling.ipynb` | `data/features/splits/`, `scaler.joblib`, `label_encoder.joblib`, SMOTE diagnostic |
| 07 | `07_baseline_models.ipynb` | 24 untuned models (12 × 2 tasks, including XGBoost), F1 bars, confusion grids, ROC/PR overlays, train-time Pareto |
| 08 | `08_hyperparameter_tuning.ipynb` | 10 tuned models (top 5 per task), before/after F1, validation + learning curves |
| 09 | `09_model_comparison_and_evaluation.ipynb` | master results, McNemar tests, calibration, permutation importance, **`final_pipeline.joblib`** |
| 10 | `10_final_report_and_conclusions.ipynb` | narrative read-out (no retraining) |

## Setup

```bash
pip install -r requirements.txt
```

Place `motor_dataset.parquet` (553 MB) under `data/raw/`. The dataset is not included in this repository. It needs these columns: `time_s`, `Accelerometer 1 (m/s^2)`, `Accelerometer 2 (m/s^2)`, `Accelerometer 3 (m/s^2)`, `Microphone (V)`, `Temperature (Celsius)`, `label`, `fault_code`, `load`, `experiment`, `source_file`.

## How to Run

```bash
# 1. Execute notebooks 01 → 10 in order
for nb in notebooks/0*.ipynb notebooks/10*.ipynb; do
    jupyter nbconvert --to notebook --execute "$nb" --inplace
done

# 2. Run sanity tests (no dataset needed)
pytest tests/

# 3. Verify the final pipeline loads
python -c "import joblib; m = joblib.load('models/final/final_pipeline.joblib'); print(m)"
```

A full run takes a while: in the saved outputs, the hyperparameter searches in notebook 08 alone add up to about 40 minutes.

## Use the Saved Model

Model files are not committed, so run notebooks 01 → 09 first. Then, from the repo root:

```python
import joblib
import numpy as np
from src import config, features

pipeline = joblib.load("models/final/final_pipeline.joblib")
encoder = joblib.load("models/final/label_encoder.joblib")

# signals: {column name: 1-D array of 8,400 samples} for every name in config.SENSOR_COLS
feats = features.compute_features_for_window(
    signals, fs=config.SAMPLING_RATE_HZ,
    accel_cols=config.ACCEL_COLS, mic_col=config.MIC_COL, temp_col=config.TEMP_COL,
)
x = np.array([list(feats.values())])
print(encoder.inverse_transform(pipeline.predict(x))[0])   # a fault code such as "F_B"
```

## Repo Layout

```
induction-motor-fault-diagnosis/
├── data/{raw,interim,processed,features}/   # data (gitignored apart from small split metadata)
├── notebooks/01..10_*.ipynb                  # numbered, run in order
├── src/                                      # reusable pipeline modules
│   ├── config.py                             #   paths, constants, column and class names
│   ├── cleaning.py, windowing.py, features.py
│   ├── preprocessing.py, resampling.py
│   ├── modeling.py, tuning.py, evaluation.py
│   └── io_utils.py, plotting.py
├── models/{baseline,tuned,final}/            # serialized estimators (created by the notebooks)
├── reports/{figures,metrics,tables}/         # results artifacts (74 figures)
├── docs/images/                              # README diagrams
├── tests/                                    # pytest sanity checks (12 tests)
└── requirements.txt
```

## Reproducibility

- All randomness routed through `src.config.RANDOM_STATE = 42`.
- `src/config.py` stores the sampling rate (42 kHz; the timestamps imply about 41.94 kHz) and the line frequency (50 Hz, chosen from a 46 Hz peak in the healthy spectrum).
- Feature definitions canonicalized in `reports/tables/05_feature_dictionary.csv`.

## Tests

12 pytest sanity tests cover:
- Time-domain feature analytics (RMS, dominant frequency, spectral centroid) on a synthesized 1 kHz sine.
- Closed-form window-count formula and group-leakage invariants for `make_window_index`.

```bash
$ pytest tests/ -q
............                                                             [100%]
12 passed in 1.06s
```

## Limitations

- The final model was picked by its score on the same test fold reported above, so treat that score as slightly optimistic.
- `temp_mean` ranks first in [permutation importance](reports/figures/09_model_comparison/permutation_importance_top25.png). Temperature may reflect recording conditions as much as the fault itself.
- All data comes from one laboratory dataset, so results may not carry over to other motors or sites.

## License & Acknowledgments

Built on the public motor-fault dataset cited above. Classical-ML methodology only;
no deep-learning components.

Code is released under the [MIT License](LICENSE). The dataset keeps its own terms.
