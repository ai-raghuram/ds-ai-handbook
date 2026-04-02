# ML Libraries

---

## Core ML

| Library | Purpose | Install | Docs |
|---------|---------|---------|------|
| ⭐ scikit-learn | Classical ML algorithms, pipelines, preprocessing | `pip install scikit-learn` | [scikit-learn.org](https://scikit-learn.org/) |
| ⭐ XGBoost | Gradient boosting (fast, regularised) | `pip install xgboost` | [xgboost.readthedocs.io](https://xgboost.readthedocs.io/) |
| ⭐ LightGBM | Gradient boosting (fastest for large data) | `pip install lightgbm` | [lightgbm.readthedocs.io](https://lightgbm.readthedocs.io/) |
| CatBoost | Gradient boosting (native categorical support) | `pip install catboost` | [catboost.ai](https://catboost.ai/) |
| imbalanced-learn | SMOTE, ADASYN, under-sampling | `pip install imbalanced-learn` | [imbalanced-learn.org](https://imbalanced-learn.org/) |

---

## Hyperparameter Tuning

| Library | Purpose | Install |
|---------|---------|---------|
| ⭐ Optuna | Bayesian optimisation, pruning | `pip install optuna` |
| scikit-learn | GridSearchCV, RandomizedSearchCV | built-in |
| Ray Tune | Distributed hyperparameter tuning | `pip install ray[tune]` |

---

## Model Explainability

| Library | Purpose | Install |
|---------|---------|---------|
| ⭐ SHAP | Model-agnostic feature importance (Shapley values) | `pip install shap` |
| LIME | Local surrogate model explanations | `pip install lime` |
| ELI5 | Permutation importance, weight inspection | `pip install eli5` |
| Alibi | Counterfactual explanations, anchors | `pip install alibi` |

---

## Data Validation and Profiling

| Library | Purpose | Install |
|---------|---------|---------|
| ⭐ ydata-profiling | One-command EDA reports | `pip install ydata-profiling` |
| Great Expectations | Data quality tests and expectations | `pip install great-expectations` |
| Pandera | DataFrame schema validation | `pip install pandera` |
| Pydantic | Data validation with type hints | `pip install pydantic` |

---

## Statistics

| Library | Purpose | Install |
|---------|---------|---------|
| ⭐ scipy | Statistical tests, distributions, optimisation | `pip install scipy` |
| statsmodels | ARIMA, OLS, GLMs, statistical tests | `pip install statsmodels` |
| pingouin | User-friendly statistical tests | `pip install pingouin` |

---

## Recommendation Systems

| Library | Purpose | Install |
|---------|---------|---------|
| Surprise | Collaborative filtering (SVD, KNN, NMF) | `pip install scikit-surprise` |
| LightFM | Hybrid recommendation (collaborative + content) | `pip install lightfm` |
| Implicit | Fast ALS for implicit feedback | `pip install implicit` |
