<p align="center">
  <img src="https://raw.githubusercontent.com/jgyasu/skscout/main/docs/_static/skscout.png" alt="skscout logo: a fluffy white dog with glasses and a magnifying glass" width="240">
</p>

<h1 align="center">skscout</h1>

<p align="center">LLM-driven scouting for scikit-learn and compatible estimators.</p>

skscout finds estimators for your data. You call `fit` on an skscout estimator, and a language model does what you would otherwise do by hand: it proposes a few models, looks at how they score, and uses the results to propose better ones. What you get back is the best model it found as a scikit-learn compatible estimator or a pipeline.

skscout is inspired by sktime's
[`AutoResearchForecaster`](https://www.sktime.net/docs/api-reference/sktimeforecastingagenticautoresearchforecaster/)
and Andrej Karpathy's [autoresearch](https://github.com/karpathy/autoresearch).

## How it works

Unlike in a grid search, you do not choose the models or the settings to try. The LLM does,
and it learns from each iteration:

1. **Describe:** The LLM is told what your data looks like, the data description is built into the prompt from column names, types and summary statistics. LLM never sees the rows themselves.
2. **Propose:** It answers with a few *blueprints*. A blueprint is a complete model description, it might be a single estimator or a pipeline including preprocessing steps, written as text. For example,

   ```txt
   "Pipeline([('impute', SimpleImputer()), ('scale', StandardScaler()), ('model', Ridge(alpha=1.0))])"
   ```

3. **Test:** skscout builds each blueprint as live instances and cross-validates it on your data. If one fails, the LLM sees the error and can repair it.
4. **Refine:** The LLM is fed with the scores after cross-validation of all the proposed blueprints and then it proposes the next blueprints to try out.

After the last iteration, the best blueprint is fitted on all of your data. Based on your time and compute budget, change `n_iterations` (default 3) and `n_blueprints` (default 5).

## Installation

```bash
pip install "skscout[llm]"
```

The `llm` extra installs [litellm](https://docs.litellm.ai), which connects to most LLM
providers. You can choose to not use it if you write your own LLM function.

## Usage

```python
import pandas as pd
from sklearn.datasets import load_breast_cancer
from sklearn.model_selection import train_test_split

from skscout import AutoResearchClassifier

X, y = load_breast_cancer(return_X_y=True, as_frame=True)
X_train, X_test, y_train, y_test = train_test_split(X, y, random_state=0)

# The example uses OpenRouter's API and the key is read from the environment.
# You can choose to use any model provider. The calls in this example are
# routed via litellm.
clf = AutoResearchClassifier(
    llm="openrouter/deepseek/deepseek-v4-flash-0731",
    scoring="roc_auc",
    verbose=1,
)
clf.fit(X_train, y_train)  # runs the search, then fits the winning model

clf.predict(X_test)
clf.best_spec_  # the winning model, as text
clf.best_estimator_  # the same, fitted
pd.DataFrame(clf.history_)  # everything that was tried, along with scores and reasoning
```

`AutoResearchRegressor` works the same way. The [user guide](https://skscout.readthedocs.io/en/latest/user_guide.html)
shows how to choose an LLM, the metric and the cross-validation strategy. There are example notebooks for using skscout with
[a hosted LLM API](https://github.com/jgyasu/skscout/blob/main/examples/01_skscout_with_hosted_llm.ipynb) and
[a local LLM with Ollama](https://github.com/jgyasu/skscout/blob/main/examples/00_skscout_with_local_llm.ipynb).

## Before you use it on your data

- **Privacy:** The LLM sees column names, types, summary statistics, scores and error
  messages, but never the rows themselves.
- **Safety:** The LLM's answers can only construct known estimators, not run arbitrary code.

Look at [privacy and safety](https://skscout.readthedocs.io/en/latest/privacy_and_safety.html) for more details.
