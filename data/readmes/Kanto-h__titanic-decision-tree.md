# Titanic: Decision Tree Classifier

Survival prediction on the Titanic dataset with a decision tree.

## What is inside

- Filling missing values (`Age`, `Embarked`), dropping `Cabin`, encoding categorical features.
- An 80/20 train/test split.
- A `DecisionTreeClassifier` and analysis of its structure (depth, number of nodes).
- Accuracy, precision, recall, F1, confusion matrix and a look at class imbalance.
- Feature importance and a plot of the top of the tree.

## Results

| Metric | Value |
|---|---|
| Accuracy | 0.7821 |
| Precision | 0.7215 |
| Recall | 0.7703 |
| F1 | 0.7451 |

- The most important feature is `Sex` (0.31), followed by `Fare` (0.24) and `Age` (0.22).
- The unconstrained tree grows to depth 21 with 353 nodes, so it overfits. Limiting the depth is the next step.

## Run

```
pip install -r requirements.txt
jupyter notebook titanic.ipynb
```

The dataset is loaded from a public URL.
