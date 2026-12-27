# Titanic Survival Analysis

This project analyzes the Titanic dataset to identify factors that influenced passenger survival and builds machine learning models to predict survival outcomes.

## Problem Statement
Predict whether a passenger survived the Titanic disaster based on demographic and socio-economic features.

## Notebooks

Each notebook runs independently and includes saved outputs for GitHub viewing.

| Stage | Analysis |
|---|---|
| [01 · EDA](notebooks/01_eda.ipynb) | Survival patterns by passenger group, age and fare |
| [02 · Feature engineering](notebooks/02_feature_engineering.ipynb) | Missing values, deck, family size, solo travel and categorical encoding |
| [03 · Model training](notebooks/03_model_training.ipynb) | Logistic regression, random forest and feature importance |
| [04 · Evaluation](notebooks/04_evaluation.ipynb) | Confusion matrices, validation accuracy and submission generation |

## How to run

Install dependencies with `python -m pip install -r requirements.txt`. Extract `train.csv` and `test.csv` from the [Kaggle Titanic competition](https://www.kaggle.com/competitions/titanic/data) into `data/`. Open any notebook in Jupyter or VS Code. The evaluation notebook writes `submission.csv` in the working directory.

## Approach
- Exploratory Data Analysis (EDA)
- Feature engineering (Deck extraction, FamilySize, IsAlone)
- Logistic Regression and Random Forest models
- Model comparison and interpretation

## Results
- Logistic Regression Accuracy: ~82%
- Random Forest Accuracy: ~82%

These results use the original 80/20 split of the labeled passengers. Preprocessing was done before splitting, so the scores are exploratory. The Kaggle submission is separate.

## Key Insights
- Gender and passenger class were the strongest predictors
- Deck location significantly influenced survival
- Family structure affected evacuation outcomes

## Tools Used
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
