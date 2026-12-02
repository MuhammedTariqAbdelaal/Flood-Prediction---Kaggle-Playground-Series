# Flood Probability Prediction (Kaggle Playground Series S4E5)

Regression model that predicts the probability of a flood in a region from 20 environmental and infrastructure factors, such as monsoon intensity, drainage, deforestation, urbanization and dam quality.

Competition: [Kaggle Playground Series S4E5](https://www.kaggle.com/competitions/playground-series-s4e5)

## Data

- 1.1M training rows and 745K test rows, 20 integer-valued features
- Target: `FloodProbability` (continuous, 0–1)

## Approach

1. Combined train and test features so encoding and scaling stay consistent.
2. Tried two feature setups: raw scaled features, and one-hot encoded features (second notebook).
3. Compared Linear Regression, SGD, XGBoost, LightGBM and CatBoost on a held-out validation split using R², MSE and MAE.
4. Trained the final CatBoost model on the full training set and generated the submission file.

## Results

| Model | Validation R² |
| --- | --- |
| Linear Regression | 0.845 |
| SGD Regressor | 0.827 |
| XGBoost | 0.809 |

CatBoost was chosen for the final submission.

## Files

- `flood-prediction-kaggle-playground-series.ipynb`: main notebook (scaled features, model comparison, final CatBoost)
- `flood-prediction-kaggle-playground-series-2.ipynb`: one-hot encoded feature experiment
- `FloodProbability_output.rar`: submission predictions

## Tools

Python, pandas, scikit-learn, XGBoost, LightGBM, CatBoost
