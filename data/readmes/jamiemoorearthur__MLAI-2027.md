# Machine Learning for Materials Discovery: Predicting Oxide Bandgaps from Chemical Composition

## Project Overview

This project explores the application of **Machine Learning (ML) and AI to materials discovery**, focusing on predicting and identifying potentially promising oxide compounds from chemical data.

Using a curated dataset of **2,000 compounds selected from a larger collection of approximately 580,000 molecules**, the project investigates how data-driven techniques can help uncover patterns in chemical properties and support the discovery of novel materials.

The aim is to develop an end-to-end machine learning workflow, from data preprocessing and exploratory analysis to model development, evaluation, and interpretation.

## Team

| Name | Role |
|---|---|
|Jamie Moore-Arthur|Team member task 3 and 4|
| Samuel Marriage | Team member task 2: PCA selection & task 4 |
| Mariam Ajala | Team member double checking the code & Report write up |
| Michael Bolarinwa | Team member task 2 and task 3 |
| Tomachi Egereonu | Team member task 3 & Report write-up |
| Chinecherem John-Mark Obiajulu| Team member Report write up

## Objectives

- **Explore Chemical Data:** Analyse chemical datasets to understand distributions, relationships, and patterns within oxide compounds.
- **Data Preprocessing:** Apply data cleaning, transformation, and feature preparation techniques to make datasets suitable for machine learning.
- **Predictive Modelling:** Develop and experiment with machine learning algorithms to investigate their ability to predict promising oxide compounds.
- **Model Evaluation:** Assess model performance using appropriate evaluation metrics and compare different modelling approaches.
- **Materials Discovery:** Explore how machine learning can support data-driven research and accelerate the identification of potentially useful materials.

## Tech Stack & Tools

| Technology | Application |
|---|---|
| Python | Core programming and model development |
| Pandas | Data manipulation and preprocessing |
| NumPy | Numerical computing and array operations |
| Scikit-learn | Machine learning, model trainingand evaluation |
| Matplotlib | Data visualisation |
| Tensor-flow | Neural networks training|

## Key Learning Outcomes

This project provides practical experience in applying machine learning to a scientific research problem, developing both technical and analytical skills.

Through this project, we am developing my understanding of:

- **Exploratory Data Analysis (EDA):** Investigating datasets, identifying trends, understanding feature distributions, and recognising potential relationships.
- **Data Preprocessing:** Handling real-world scientific data and preparing features for predictive modelling.
- **Feature Engineering:** Understanding how chemical properties can be represented and used as inputs for machine learning algorithms.
- **Machine Learning Fundamentals:** Applying supervised learning techniques and understanding how different algorithms approach prediction problems.
- **Model Evaluation:** Learning to interpret performance metrics, assess model reliability, and recognise potential overfitting.
- **Scientific Problem-Solving:** Translating a materials science research question into a structured data science and machine learning workflow.
- **Critical Analysis:** Understanding the limitations of predictive models and the importance of validating computational predictions.

## Skills Demonstrated

**Technical Skills**
- Python Programming
- Machine Learning
- Data Science
- Data Cleaning & Preprocessing
- Exploratory Data Analysis
- Predictive Modelling
- Data Visualisation
- Statistical Analysis

**Transferable Skills**
- Analytical Thinking
- Scientific Research
- Problem-Solving
- Independent Learning
- Technical Documentation

## Project Development

This project is being developed iteratively, with an emphasis on understanding the underlying machine learning concepts rather than simply implementing algorithms.

Planned development stages include:

1. Dataset exploration and understanding.
2. Data cleaning and preprocessing.
3. Exploratory data analysis and visualisation.
4. Feature selection and engineering.
5. Machine learning model development.
6. Model evaluation and performance comparison.
7. Interpretation of findings and identification of potential improvements.

## Project Goals

The broader goal is to demonstrate how machine learning can be applied to scientific datasets to support materials research.

Beyond developing predictive models, this project is an opportunity to build practical experience in the complete data science workflow, strengthen my Python and machine learning skills, and understand the challenges of applying AI to real-world scientific problems.

## Current Project Progress

**Current stage:** Regression model development. The hybrid Linear Regression–Random Forest (LR–RF) system has **not yet been implemented**.

| Coursework task | Progress | Current position |
|---|---|---|
| **Task 1 – Data collection and processing** | Dataset available | The repository contains the group B feature dataset, `features_gB.csv`, with materials data and composition-based descriptors. |
| **Task 2 – PCA dimensionality reduction** | Outputs available | PCA notebooks cover 32 input features. Feature-ranking visualisations and reduced training, validation, and test CSV files are present. |
| **Task 3a – Linear Regression** | In progress | `Linear-Regression.py` contains linear and polynomial Ridge regression experiments, cross-validation, and RMSE/MAE/R² evaluation code. Final model selection and evaluation still need to be consolidated against the coursework split. |
| **Task 3b – Neural Network** | Initial implementation / in progress | `ANN.ipynb` contains an initial MLP regressor experiment using ReLU and standardised features. An initial MSE output is recorded, but the notebook also reports a convergence warning. Further training, tuning, validation, and evaluation are required. |
| **Task 3c – Hybrid LR–RF system** | **Not started** | The hybrid model has not been implemented. The planned approach is to train LR as the baseline, fit a Random Forest regressor to the LR residuals, and add the predicted residuals to the LR output. |
| **Task 4 – Model comparison and conclusions** | Pending | A complete comparison requires results from LR, NN, and hybrid LR–RF. Accuracy, generalisation, and transparency will be assessed once all three approaches have been evaluated. |

### Current evaluation and group problem-solving

The team is currently evaluating the model's performance and working collaboratively to investigate areas for improvement. At the current stage, the training-data evaluation reports an **R² score of 0.23 (23%)**, meaning the model currently explains approximately 23% of the variance in the training target values.

This is a preliminary result from the model currently being evaluated, not a final performance figure. The group is reviewing the modelling approach, investigating potential causes of the current result, and identifying improvements together. Performance will need to be reassessed after further model development and checked against the validation and held-out test datasets before drawing conclusions about generalisation.

### Work completed so far

- Prepared and stored the group B materials feature dataset.
- Developed PCA analysis for the 32 composition-based features.
- Generated feature contribution rankings and visualisations.
- Produced reduced training, validation, and test datasets for downstream modelling.
- Created an initial Linear Regression workflow, including polynomial feature expansion and Ridge regularisation.
- Built an initial neural-network experiment using an MLP regressor.

### Remaining work

1. Finalise the PCA-selected feature set and confirm the data split used by each modelling workflow.
2. Complete and validate the Linear Regression experiments, including the effect of Ridge regularisation and polynomial degree.
3. Improve the neural-network model through architecture and hyperparameter experiments, and address the current convergence warning.
4. Implement the hybrid LR–RF residual model:
   - Fit Linear Regression as the baseline.
   - Calculate LR residuals using the training data.
   - Train a Random Forest regressor to predict those residuals.
   - Add the predicted residuals to the LR predictions.
   - Compare LR and hybrid residuals.
5. Evaluate all final models on the same unseen test set using RMSE, MAE, and R².
6. Complete the model comparison, scientific discussion, report, and presentation.

> **Data-split requirement:** The coursework brief specifies a 70% training, 20% validation, and 10% test split. This split must be applied consistently across the final model comparisons. Hyperparameter tuning should use the validation set, with the test set kept unseen until final evaluation.

## Modelling Approach

The coursework requires three regression approaches:

### 1. Linear Regression

Linear Regression provides the baseline model. Current experiments include ordinary and polynomial regression, with Ridge (L2) regularisation considered to control coefficient magnitude and reduce sensitivity to correlated features.

### 2. Neural Network

The neural-network approach uses a multilayer perceptron to learn nonlinear relationships between composition descriptors and bandgap values. The coursework specifies ReLU hidden-layer activations, a Softplus output activation to enforce non-negative predictions, backpropagation, and experiments with L2 regularisation and early stopping. The current ANN notebook is an initial experiment and still requires further development against these requirements.

### 3. Hybrid Linear Regression–Random Forest

**Not yet implemented.** The planned hybrid model will use LR to estimate the bandgap, then train a Random Forest regressor to predict the residual error between the true bandgap and the LR prediction. The final prediction will be:

```
Hybrid prediction = Linear Regression prediction + Random Forest residual prediction
```

The hybrid model's residuals will be compared with those of the LR baseline to assess whether residual learning improves prediction.

## Evaluation and Comparison

The final models will be evaluated using the same training, validation, and test partitions, with:

- **RMSE:** penalises larger prediction errors.
- **MAE:** measures average absolute prediction error.
- **R²:** measures the proportion of target variance explained.

The comparison will consider predictive accuracy on unseen materials, generalisation capability, model transparency, and the effect of model complexity and regularisation. The current preliminary training evaluation reports **R² = 0.23 (23%)**; this result is being investigated collaboratively by the group and must not be treated as the final validation or test performance. No final comparative conclusion is claimed yet because the hybrid model and consolidated evaluation are outstanding.

**Final status summary:** Task 1 dataset and Task 2 PCA outputs are available; LR and initial NN experiments are in progress; hybrid LR–RF has not started; Task 4 is pending.
