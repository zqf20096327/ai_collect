# Spam Detection Using Machine Learning

A Machine Learning project focused on classifying emails as Spam or Not Spam using supervised learning algorithms.

## Project Overview

This project explores email spam detection using the Spambase dataset. It covers the main stages of a Machine Learning workflow, including data exploration, preprocessing, model training, and evaluation.

The main goal is to compare different classification algorithms and evaluate their performance on unseen data.

## Dataset

- **Dataset:** Spambase
- **Total Samples:** 4,601 emails
- **Features:** 57 numerical features
- **Target:** `is_spam`
- **Task:** Binary Classification

The features represent word frequencies, character frequencies, and capital-letter patterns in emails.

## Project Structure

```text
spam/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_data_preprocessing.ipynb
│   └── 03_model_training.ipynb
│
├── models/
│
├── reports/
│
└── src/
    └── config.py
```

## Machine Learning Workflow

### 1. Data Exploration
- Dataset inspection
- Statistical analysis
- Feature analysis
- Missing value investigation
- Duplicate detection

### 2. Data Preprocessing
- Removing duplicate records
- Separating features and target labels
- Train-test splitting
- Handling outliers
- Feature scaling using StandardScaler

### 3. Model Training

Two classification algorithms were trained and evaluated:

- Logistic Regression
- Random Forest Classifier

## Model Performance

| Model | Accuracy |
|---|---:|
| Logistic Regression | 93.5% |
| Random Forest | 94.4% |

Random Forest achieved the best accuracy in this experiment.

### Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## Technologies & Libraries

- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Key Findings

- Both models achieved over 93% accuracy.
- Random Forest performed slightly better than Logistic Regression.
- Character frequencies and word frequencies played an important role in classification.
- Feature importance analysis helped identify the most influential features.

## Limitations & Future Improvements

- Apply Cross-Validation.
- Perform Hyperparameter Tuning.
- Save the trained model.
- Build a prediction interface.
- Improve model generalization.

## Author

**Farhan Shayan**

Machine Learning Developer

GitHub: [@farhanshn](https://github.com/farhanshn)

---

*This project is part of my Machine Learning learning journey.*
