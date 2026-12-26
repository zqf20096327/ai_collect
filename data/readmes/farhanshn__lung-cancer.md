# Lung cancer survey classification

A practice project: exploration, preprocessing and classification on survey data. **Not a diagnostic tool.**

## Data
309 rows, 15 features, target `LUNG_CANCER`. 33 duplicates are removed, leaving 276 rows (238 YES, 38 NO).
Copy taken from https://github.com/Uni-Creator/lung_cancer_prediction (license in `data/SOURCE_LICENSE`). It is widely shared on Kaggle as "Survey Lung Cancer"; its original collection method is unclear.

## Run
    pip install -r requirements.txt
    jupyter notebook lung_cancer.ipynb

## Results (5-fold cross-validation on the training set)
| Model | Accuracy | Balanced accuracy | ROC-AUC |
|---|---|---|---|
| Baseline (always YES) | 0.864 | 0.500 | 0.500 |
| Logistic regression | 0.841 | 0.810 | 0.930 |
| Random forest | 0.859 | 0.750 | 0.902 |
| SVM | 0.859 | 0.778 | 0.894 |

Logistic regression on the test set (56 rows, only 8 NO): balanced accuracy 0.927, ROC-AUC 0.958.

## Limitations
Small, imbalanced, self-reported data. Test scores are unstable and do not apply to real patients.
