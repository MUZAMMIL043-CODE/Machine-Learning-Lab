# Machine Learning Lab 08 — Diabetes Prediction

## Overview
This lab focuses on developing a machine learning workflow using the Pima Indians Diabetes dataset.

## Objectives
- Perform data auditing and preprocessing.
- Handle missing values using median imputation.
- Train and evaluate classification models.
- Analyze overfitting in Decision Trees.
- Compare models using 5-fold cross-validation and ROC-AUC.
- Examine feature importance using Gini and Permutation Importance.
- Select a decision threshold based on prediction error costs.

## Models Used
1. Baseline Classifier
2. Decision Tree Classifier
3. Random Forest Classifier
4. Gradient Boosting Classifier

## Files
- `ML_LAB_08.ipynb` — Complete notebook and implementation.
- `pima_diabetes.csv` — Pima Diabetes dataset.
- `titanic.csv` — Titanic dataset used for data auditing.
- `ML_Lab_08_Report.pdf` — Final lab report.

## Model Comparison
| Model | Mean ROC-AUC |
|---|---:|
| Baseline | 0.500 |
| Decision Tree (Depth 3) | 0.727 |
| Decision Tree (Depth 6) | 0.675 |
| Random Forest | 0.814 |
| Gradient Boosting | 0.795 |

## Threshold Selection
The selected decision threshold was 0.25, with a minimum validation cost of 31 under the original cost assumption.

When the False Negative cost was doubled, the selected threshold remained 0.25, with a minimum validation cost of 37.

## Disclaimer
This project is for educational purposes only and is not intended for medical diagnosis.
