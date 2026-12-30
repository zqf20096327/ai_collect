# Lung Cancer Survival Prediction

Predicting overall survival of lung cancer patients (TCGA LUAD & LUSC) from clinical data, using Cox regression and XGBoost, with SHAP-based explanations.

## Problem statement
Using information available at diagnosis (age, gender, stage, tumor type), rank patients by their risk of death. Many patients are censored (still alive at last follow-up), so this is a survival analysis problem.

## Data
TCGA Pan-Cancer Clinical Data Resource (Liu et al., Cell 2018), from
[Hugging Face](https://huggingface.co/datasets/gabrielaltay/tcga-pancanatlas-cdr).
Download the `cdr` parquet file into `data/`.

## Structure
```
├── data/
├── notebooks/lung_survival.ipynb
├── reports/
├── requirements.txt
└── README.md
```

## Run
```bash
pip install -r requirements.txt
jupyter notebook notebooks/lung_survival.ipynb
```

## Results (5-fold cross-validation)
| Model | C-index |
|---|---|
| Cox | 0.613 ± 0.024 |
| XGBoost (Cox) | 0.613 ± 0.030 |
## Features

### Model inputs (known at diagnosis)
| Feature | Original column | Description |
|---|---|---|
| `age` | `age_at_initial_pathologic_diagnosis` | Patient's age in years when the cancer was first diagnosed. |
| `gender` | `gender` | Patient's sex as recorded: MALE or FEMALE. |
| `stage` | `ajcc_pathologic_tumor_stage` | How advanced the cancer is (AJCC system), grouped into I, II, III and IV. Stage I is early and localized; Stage IV has spread to distant parts of the body. |
| `type` | `type` | Lung cancer subtype. LUAD is lung adenocarcinoma, which starts in mucus-producing gland cells. LUSC is lung squamous cell carcinoma, which starts in the flat cells lining the airways. |

### Target (what the model predicts)
| Column | Description |
|---|---|
| `OS` | Overall survival event: 1 = the patient died (any cause), 0 = alive at last follow-up (censored). |
| `OS.time` | Days from diagnosis to death or to the last follow-up. |

The models output a **risk score**: a higher score means a higher predicted risk of death. It is not a probability or a number of days.

### Column used only for filtering
| Column | Description |
|---|---|
| `Redaction` | Marks patients whose records were withdrawn by TCGA. They are removed. |

### Excluded columns
Columns such as `vital_status`, `death_days_to`, `tumor_status`, `DSS`, `DFI` and `PFI` contain information collected after diagnosis. Using them as inputs would leak the answer to the model. Other columns in the dataset are not used in this version of the project.

### Encoded features in the SHAP plot
`stage_I`, `stage_II`, `stage_III`, `stage_IV`, `gender_MALE` and `type_LUSC` are yes/no (1/0) versions of the categories above.
