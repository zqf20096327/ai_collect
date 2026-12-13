# Credit Card Fraud Detection

### An Explainable Machine Learning Approach to Highly Imbalanced Classification

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-Gradient%20Boosting-orange)
![SHAP](https://img.shields.io/badge/SHAP-Explainable%20AI-red)
![License](https://img.shields.io/badge/License-MIT-green)

**Author:** [Javad Hazbavi](https://github.com/JavadHazbavi)

## Project Overview

Credit card fraud detection is a challenging machine learning problem characterized by extreme class imbalance, asymmetric classification costs, and the need for interpretable predictions.

This project implements a complete machine learning workflow for detecting fraudulent credit card transactions, with particular emphasis on methodological rigor, leakage prevention, decision threshold optimization, reproducibility, and model explainability.

Four classification models are evaluated, and the final model is selected using validation-based performance criteria before evaluation on an independent held-out test set.

The explainability analysis applies exact TreeSHAP to the complete validation dataset, providing global, class-specific, and transaction-level insights into model behavior.

## Key Results

The final XGBoost classifier achieved the following performance on 42,559 previously held-out test transactions:

| Metric | Test Performance |
|---|---:|
| Precision | 83.58% |
| Recall | 78.87% |
| F1-Score | 81.16% |
| ROC-AUC | 96.42% |
| Average Precision | 78.77% |
| Accuracy | 99.94% |
| Optimized Decision Threshold | 0.8770759702 |

The optimized threshold was selected exclusively using validation data and remained unchanged during final test evaluation.

## Project Highlights

- Complete end-to-end machine learning workflow.
- Exploratory data analysis of 284,807 transactions.
- Duplicate removal and stratified data splitting.
- Leakage-aware preprocessing using RobustScaler.
- Comparison of four classification models.
- Validation-based decision threshold optimization.
- Independent held-out test evaluation.
- Exact TreeSHAP analysis of 42,559 transactions.
- Global and class-specific feature importance.
- Local explanations of correct and incorrect predictions.
- Numerical verification of SHAP additivity.
- Reproducible notebooks and structured experimental reports.

## Dataset

The project uses the publicly available [Credit Card Fraud Detection dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud), collected through a research collaboration between Worldline and the Machine Learning Group of the Université Libre de Bruxelles (ULB).

The dataset contains European credit card transactions recorded over two days in September 2013.

### Dataset Statistics

| Statistic | Value |
|---|---:|
| Original transactions | 284,807 |
| Original fraudulent transactions | 492 |
| Removed duplicate transactions | 1,081 |
| Cleaned transactions | 283,726 |
| Normal transactions after cleaning | 283,253 |
| Fraudulent transactions after cleaning | 473 |
| Input features | 30 |
| Target variable | Class |
| Fraud prevalence after cleaning | 0.1667% |

The input variables include:

- V1–V28: Anonymized PCA-transformed numerical features.
- Time: Elapsed time since the first recorded transaction.
- Amount: Transaction amount.
- Class: Binary target, where 0 represents a normal transaction and 1 represents fraud.

### Class Imbalance

The dataset exhibits extreme class imbalance, making accuracy alone an inadequate measure of model performance.

![Class Distribution](reports/figures/class_distribution.png)

For this reason, precision, recall, F1-score, ROC-AUC, and average precision are emphasized throughout the evaluation process.

## Methodology

### Exploratory Data Analysis

The exploratory analysis examines:

- Dataset dimensions and feature types.
- Missing values and duplicate records.
- Target class distribution.
- Transaction amount distribution.
- Feature correlations.
- Characteristics of normal and fraudulent transactions.

![Transaction Amount Distribution](reports/figures/amount_distribution.png)

![Feature Correlation Matrix](reports/figures/correlation_matrix.png)

### Data Preprocessing

Duplicate records were removed before data splitting.

The cleaned dataset was divided into three stratified subsets using a fixed random state of 42.

| Dataset | Transactions | Split |
|---|---:|---:|
| Training | 198,608 | 70% |
| Validation | 42,559 | 15% |
| Test | 42,559 | 15% |
| Total | 283,726 | 100% |

RobustScaler was fitted exclusively on the training dataset. The resulting transformation was subsequently applied to validation and test data.

This procedure prevents preprocessing-related information leakage across the experimental subsets.

### Machine Learning Models

The following classification models were evaluated:

| Model | Purpose |
|---|---|
| Dummy Classifier | Baseline performance |
| Logistic Regression | Linear classification benchmark |
| Random Forest | Tree-based ensemble |
| XGBoost | Gradient-boosted tree ensemble |

The final XGBoost model was selected based on the highest optimized validation F1-score among the evaluated candidates.

Model comparison results are available in [model_comparison.csv](reports/model_comparison.csv).

### Decision Threshold Optimization

The default probability threshold of 0.5 is not necessarily optimal for highly imbalanced classification problems.

A validation-based threshold optimization procedure was therefore applied to improve the balance between precision and recall.

The final selected threshold was:

**0.8770759702**

The model classifies a transaction as fraudulent when its predicted fraud probability is greater than or equal to this threshold.

The threshold was frozen before final test evaluation.

Optimization results:

- [Threshold Optimization](reports/threshold_optimization.csv)
- [Threshold Comparison](reports/threshold_comparison.csv)

## Final Model Evaluation

**Selected model:** XGBoost

**Selection criterion:** Maximum optimized validation F1-score

**Recorded training time:** 4.84 seconds

### Validation and Test Performance

| Metric | Validation | Held-out Test |
|---|---:|---:|
| Precision | 0.947368 | 0.835821 |
| Recall | 0.760563 | 0.788732 |
| F1-Score | 0.843750 | 0.811594 |
| ROC-AUC | 0.977294 | 0.964196 |
| Average Precision | 0.823901 | 0.787709 |

The validation dataset was used for model selection and threshold optimization. The test dataset was reserved for final performance evaluation.

### Test Confusion Matrix

| Actual / Predicted | Normal | Fraud |
|---|---:|---:|
| Normal | 42,477 | 11 |
| Fraud | 15 | 56 |

The final classifier correctly identified 56 of the 71 fraudulent test transactions while incorrectly flagging 11 legitimate transactions.

Although the classifier achieved strong predictive performance, missed fraudulent transactions remain an important limitation.

Full evaluation results are available in [final_test_results.csv](reports/final_test_results.csv).

## Explainable AI with SHAP

Model explainability was investigated using exact TreeSHAP with tree-path-dependent feature perturbation and raw model output.

Unlike an explanation based on a small random subsample, this analysis includes the complete validation dataset.

### SHAP Computation Summary

| Metric | Result |
|---|---:|
| Explained transactions | 42,559 |
| Normal transactions | 42,488 |
| Fraudulent transactions | 71 |
| Features | 30 |
| Computed SHAP values | 1,276,770 |
| Computation time | 8.01 seconds |
| SHAP matrix memory | 4.87 MiB |
| Maximum additivity error | 8.5831 × 10⁻⁶ |
| Maximum probability reconstruction error | 4.1723 × 10⁻⁷ |
| Verified generated artifacts | 19/19 |

The additivity and probability reconstruction checks passed within the specified numerical tolerances.

### Global Feature Importance

V14 was identified as the most influential feature, followed by V4, V12, V10, V3, and V11.

| Rank | Feature | Mean Absolute SHAP | Relative Importance |
|---:|---|---:|---:|
| 1 | V14 | 1.855782 | 19.26% |
| 2 | V4 | 1.569930 | 16.29% |
| 3 | V12 | 0.730444 | 7.58% |
| 4 | V10 | 0.648920 | 6.73% |
| 5 | V3 | 0.556753 | 5.78% |
| 6 | V11 | 0.529374 | 5.49% |

Together, V14 and V4 accounted for approximately 35.55% of total relative global SHAP importance.

![Global SHAP Feature Importance](reports/figures/shap_feature_importance.png)

### SHAP Beeswarm Analysis

The beeswarm visualization reveals the direction, magnitude, and distribution of individual feature contributions.

Positive SHAP values increase the predicted fraud log-odds, while negative values decrease them.

![SHAP Beeswarm](reports/figures/shap_beeswarm.png)

### Class-Specific Explainability

Global feature importance can be dominated by the majority class in severely imbalanced datasets.

To address this issue, SHAP values were analyzed separately for normal and fraudulent transactions.

![Class-Specific SHAP Comparison](reports/figures/shap_class_comparison.png)

| Feature | Normal Rank | Fraud Rank | Fraud / Normal Importance |
|---|---:|---:|---:|
| V14 | 1 | 1 | 1.54× |
| V10 | 4 | 2 | 1.96× |
| V16 | 11 | 5 | 3.24× |
| V17 | 28 | 7 | 2.62× |

The substantial increase in the relative importance of V16 and V17 among fraudulent transactions demonstrates the value of class-specific explainability.

![Fraud-Specific SHAP Beeswarm](reports/figures/shap_beeswarm_fraud.png)

### Local Explainability and Error Analysis

Four representative validation transactions were selected using a deterministic median-probability selection rule within each classification outcome.

| Outcome | Transaction Index | Predicted Fraud Probability |
|---|---:|---:|
| True Positive | 11695 | 99.9527% |
| True Negative | 40964 | 0.0440% |
| False Positive | 31668 | 96.4230% |
| False Negative | 11899 | 5.8902% |

#### True Positive

![True Positive Explanation](reports/figures/shap_true_positive.png)

#### True Negative

![True Negative Explanation](reports/figures/shap_true_negative.png)

#### False Positive

![False Positive Explanation](reports/figures/shap_false_positive.png)

#### False Negative

![False Negative Explanation](reports/figures/shap_false_negative.png)

These explanations illustrate how individual feature contributions influence both correct and incorrect classification decisions.

The selected false negative example would also have been missed at the default threshold of 0.5, indicating that this particular error cannot be attributed solely to threshold optimization.

### Feature Dependence Analysis

The SHAP dependence analysis reveals a predominantly inverse and nonlinear relationship between V14 and its contribution to the model output.

![SHAP Dependence Plot](reports/figures/shap_dependence.png)

Because the PCA-transformed variables are anonymized, these relationships describe model behavior rather than identifiable financial mechanisms or causal effects.

## Experimental Integrity

The following methodological safeguards were applied:

- Duplicate removal before data splitting.
- Stratified training, validation, and test partitions.
- Training-only fitting of preprocessing transformations.
- Validation-based model selection.
- Validation-based threshold optimization.
- Independent held-out test evaluation.
- Validation-only SHAP analysis.
- Fixed random state for reproducibility.
- Numerical verification of SHAP explanations.
- No model retraining or threshold modification during explainability analysis.

## Repository Structure

```text
credit-card-fraud-detection/
│
├── notebooks/
│   ├── 01_exploratory_data_analysis.ipynb
│   ├── 02_data_preprocessing.ipynb
│   ├── 03_model_training.ipynb
│   ├── 04_model_evaluation.ipynb
│   └── 05_model_explainability.ipynb
│
├── models/
│   └── final_model_config.json
│
├── reports/
│   ├── figures/
│   ├── model_comparison.csv
│   ├── threshold_optimization.csv
│   ├── threshold_comparison.csv
│   ├── final_test_results.csv
│   ├── shap_feature_importance.csv
│   ├── shap_class_feature_importance.csv
│   ├── shap_case_analysis.csv
│   └── shap_analysis_summary.json
│
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

Raw datasets, processed datasets, trained model binaries, and transaction-level SHAP arrays are excluded from version control. These artifacts can be generated locally by executing the notebooks.

## Installation and Reproduction

### Clone the Repository

```bash
git clone https://github.com/JavadHazbavi/credit-card-fraud-detection.git
cd credit-card-fraud-detection
```

### Create a Virtual Environment

Python 3.12 is recommended.

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

On Linux or macOS:

```bash
source .venv/bin/activate
```

### Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### Prepare the Dataset

Download `creditcard.csv` from the [original Kaggle dataset page](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud).

Create the following local directory structure:

```text
data/
├── raw/
│   └── creditcard.csv
└── processed/
```

### Execute the Notebooks

Start Jupyter:

```bash
python -m jupyter notebook
```

Run the notebooks sequentially:

| Notebook | Purpose |
|---|---|
| 01_exploratory_data_analysis.ipynb | Dataset exploration |
| 02_data_preprocessing.ipynb | Cleaning, splitting, and scaling |
| 03_model_training.ipynb | Model training and comparison |
| 04_model_evaluation.ipynb | Final model evaluation |
| 05_model_explainability.ipynb | Global and local SHAP analysis |

Select the Python kernel associated with the project virtual environment.

Executing the complete workflow generates the processed datasets, trained models, experimental reports, and explainability artifacts.

## Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Python 3.12 |
| Numerical Computing | NumPy, SciPy |
| Data Analysis | Pandas |
| Machine Learning | Scikit-learn |
| Gradient Boosting | XGBoost |
| Explainable AI | SHAP |
| Visualization | Matplotlib, Seaborn |
| Model Persistence | Joblib |
| Development Environment | VS Code, Jupyter |
| Version Control | Git, GitHub |

## Limitations

- The dataset represents a limited two-day observation period in 2013.
- The number of fraudulent transactions is relatively small.
- Anonymized PCA features restrict domain-specific interpretation.
- Random stratified evaluation does not simulate chronological deployment conditions.
- Model probabilities are not assumed to be perfectly calibrated.
- F1-based threshold optimization does not explicitly incorporate financial fraud costs.
- SHAP explanations describe model behavior and do not establish causal relationships.
- Performance under future transaction distributions and concept drift has not been evaluated.

This project is an experimental machine learning implementation and is not intended to be used as a production-ready financial fraud detection system.

## Future Work

Potential extensions include:

- Cost-sensitive decision threshold optimization.
- Probability calibration.
- Temporal validation and concept drift analysis.
- Statistical uncertainty estimation.
- Interactive Streamlit dashboard.
- Modular inference pipeline.
- Automated software testing.
- Model monitoring and deployment.

## References

- [ULB Credit Card Fraud Detection Dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
- Chen, T., & Guestrin, C. (2016). [XGBoost: A Scalable Tree Boosting System](https://doi.org/10.1145/2939672.2939785).
- Lundberg, S. M., & Lee, S. I. (2017). [A Unified Approach to Interpreting Model Predictions](https://arxiv.org/abs/1705.07874).
- [SHAP Documentation](https://shap.readthedocs.io/)
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)

## License

The original project code and documentation are released under the [MIT License](LICENSE).

The external dataset remains subject to its original licensing terms:

- [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/1-0/)
- [Database Contents License (DbCL)](https://opendatacommons.org/licenses/dbcl/1-0/)

The MIT License of this repository does not supersede the dataset's original license.

## Author

**Javad Hazbavi**

- M.Sc. Student in Computer Engineering — University of Zanjan
- B.Sc. in Physics — University of Tehran
- Research Interests: Machine Learning, Deep Learning, Reinforcement Learning, and Explainable AI

GitHub: [github.com/JavadHazbavi](https://github.com/JavadHazbavi)