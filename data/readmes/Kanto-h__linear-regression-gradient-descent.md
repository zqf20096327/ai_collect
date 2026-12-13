# Linear Regression with Gradient Descent

Univariate linear regression trained with batch gradient descent written from scratch in NumPy, without ML libraries.

## What is inside

- Manual computation of the MSE gradients for weight and bias.
- Training with three learning rates, with the weights and loss printed after every epoch.
- Evaluation on a separate test set and a plot of the fitted line.

## Results

| Learning rate | Epochs | w | b | Train MSE |
|---|---|---|---|---|
| 0.05 | 1500 | 2.0525 | 19.9373 | 0.036601 |
| 0.1 | 1500 | 1.9877 | 19.9572 | 0.036519 |
| 0.2 | 984 (converged) | 1.9812 | 19.9592 | 0.036518 |

Test MSE: 0.0376, nearly the same as on the training data, so the model does not overfit.

## Run

```
pip install numpy matplotlib
jupyter notebook main.ipynb
```
