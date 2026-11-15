# 💳 Credit Risk Prediction using XGBoost

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-EC6B23?style=flat-square)
![SHAP](https://img.shields.io/badge/SHAP-7952B3?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

## Project Overview

This project builds a machine learning model to predict whether a borrower is likely to experience serious delinquency within two years.

The goal is to develop an interpretable credit risk screening model using borrower financial information, repayment history, and credit usage patterns.

The project covers the full data science workflow, including exploratory data analysis, preprocessing, feature engineering, model training, hyperparameter tuning, threshold tuning, and model interpretation.

## Dataset

The dataset used in this project is the [Give Me Some Credit](https://www.kaggle.com/datasets/brycecf/give-me-some-credit-dataset?select=sampleEntry.csv) dataset from Kaggle.

The target variable is:

* `SeriousDlqin2yrs`: whether a borrower experienced serious delinquency within two years.

The dataset is highly imbalanced, with only around 6.68% of borrowers in the serious delinquency class.

## Project Workflow

The project is organised into four notebooks:

1. `01_eda.ipynb`
   Exploratory data analysis, missing value checks, target distribution, outlier analysis, and correlation analysis.

2. `02_preprocessing.ipynb`
   Data cleaning, missing value imputation, feature engineering, abnormal value handling, and outlier capping.

3. `03_model_training.ipynb`
   Baseline model comparison, XGBoost tuning, threshold tuning, final model evaluation, and Kaggle test prediction generation.

4. `04_model_interpretation.ipynb`
   Feature importance and SHAP analysis to explain model predictions.

## Models Compared

Three models were compared:

* Logistic Regression
* Random Forest
* XGBoost

XGBoost was selected for tuning because it performed strongly on imbalanced-classification metrics such as recall, ROC-AUC, and PR-AUC.

## Final Model

The final model is a tuned XGBoost classifier with a selected classification threshold of 0.55.

Threshold tuning was used because the default threshold of 0.50 did not provide the best practical trade-off between precision and recall.

## Final Validation Performance

| Metric    | Final Tuned XGBoost |
| --------- | ------------------: |
| Accuracy  |              0.8282 |
| Precision |              0.2417 |
| Recall    |              0.7347 |
| F1-score  |              0.3638 |
| ROC-AUC   |              0.8672 |
| PR-AUC    |              0.4037 |

The selected threshold improves precision and F1-score compared with the default threshold while keeping recall reasonably high for a credit risk screening use case.

## Model Interpretation

SHAP analysis was used to explain the final XGBoost model.

SHAP values show how each feature contributes to predicted risk. Positive SHAP values increase predicted risk, while negative SHAP values reduce predicted risk.

The interpretation confirms that the model mainly relies on:

* Credit utilisation: `RevolvingUtilizationOfUnsecuredLines`, `HighRevolvingUtilization`
* Past repayment behaviour: `HasPastDue`, `TotalPastDue`, `NumberOfTime30-59DaysPastDueNotWorse`, `NumberOfTimes90DaysLate`, `NumberOfTime60-89DaysPastDueNotWorse`
* Borrower age: `age`
* Income and debt-related features: `MonthlyIncome`, `DebtRatio`, `IncomePerDependent`, `MonthlyIncome_missing`, `NumberOfDependents`, `NumberRealEstateLoansOrLines`

## Key Insights

Model interpretation shows that the strongest drivers of predicted credit risk are repayment history and credit utilisation.

High revolving utilisation increases predicted risk, while low revolving utilisation reduces predicted risk. Past-due behaviour, including previous late payments and total past-due counts, also increases predicted risk.

Age shows the opposite pattern, where older borrowers tend to have lower predicted risk, while younger borrowers are more associated with higher predicted risk.

Overall, the model learns reasonable credit risk patterns and can be used as a screening tool to identify borrowers who may require further review.

## Repository Structure

```text
credit-risk-prediction/
├── data/
│   ├── processed/
│   └── raw/
├── notebooks/
│   ├── 01_eda.ipynb
│   ├── 02_preprocessing.ipynb
│   ├── 03_model_training.ipynb
│   └── 04_model_interpretation.ipynb
├── outputs/
│   ├── figures/
│   ├── models/
│   └── submissions/
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run

1. Clone this repository.

2. Download the dataset from Kaggle and place the files in:

```text
data/raw/
```

Required files:

```text
cs-training.csv
cs-test.csv
sampleEntry.csv
Data Dictionary.xls
```

3. Install the required packages:

```bash
pip install -r requirements.txt
```

4. Run the notebooks in order:

```text
01_eda.ipynb
02_preprocessing.ipynb
03_model_training.ipynb
04_model_interpretation.ipynb
```

## Notes

The Kaggle test dataset does not contain true target labels, so it is used only to generate prediction probabilities for submission. Model evaluation is performed using the validation set created from the training data.

The model is intended for credit risk screening and interpretation practice. It should not be used as a fully automated lending decision system.
