# Lab 7: Applied ML – A Real-World Prediction Project

## Overview
This lab focuses on applying Machine Learning techniques to a real-world prediction problem using the Diamonds dataset. The main objective is to build, evaluate, compare, and improve regression models for predicting diamond prices.

## Dataset
- **Dataset:** `diamonds.csv`
- **Problem Type:** Regression
- **Target Variable:** Diamond Price (`price`)

## Objectives
- Perform data auditing and cleaning.
- Conduct Exploratory Data Analysis (EDA).
- Identify relationships between diamond features and prices.
- Apply feature engineering.
- Build preprocessing pipelines.
- Train and compare multiple regression models.
- Perform cross-validation and hyperparameter tuning.
- Evaluate model performance using regression metrics.
- Interpret model predictions and feature importance.

## Machine Learning Models
The project includes a baseline model and multiple regression algorithms, including:
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor
- Additional regression model comparisons

## Implementation Workflow
1. Dataset loading and inspection.
2. Data cleaning and preprocessing.
3. Exploratory Data Analysis.
4. Feature engineering.
5. Train-test splitting.
6. Model training and comparison.
7. Five-fold cross-validation.
8. Log transformation of the target variable.
9. Hyperparameter tuning using GridSearchCV.
10. Final model evaluation.
11. Permutation feature importance.
12. Error analysis across different diamond segments.
13. Model saving and loading using Joblib.
14. Prediction for new diamond samples.

## Evaluation Metrics
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Google Colab

## How to Run
1. Download or clone this repository.
2. Open the Lab 7 notebook in Google Colab or Jupyter Notebook.
3. Upload `diamonds.csv`.
4. Run all notebook cells sequentially.

## Expected Output
- Data analysis visualizations.
- Regression model comparison.
- Cross-validation results.
- Hyperparameter tuning results.
- Model evaluation metrics.
- Feature importance analysis.
- Diamond price predictions.

## Learning Outcome
This lab demonstrates how to develop a complete Machine Learning regression workflow, from raw dataset preparation to model deployment and prediction.
