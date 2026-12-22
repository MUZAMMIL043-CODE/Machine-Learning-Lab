# Lab 10: Neural Networks with TensorFlow and Keras

## Overview
This lab introduces Deep Learning by developing Artificial Neural Networks (ANNs) using TensorFlow and Keras. The Pima Indians Diabetes dataset is used to predict whether a patient has diabetes based on medical attributes.

## Dataset
- **Dataset:** Pima Indians Diabetes Dataset
- **Problem Type:** Binary Classification
- **Target Variable:** Outcome
  - 0 = No Diabetes
  - 1 = Diabetes

## Objectives
- Understand the basic structure of Artificial Neural Networks.
- Prepare and preprocess a real-world dataset.
- Handle missing values represented by zero values.
- Apply feature scaling.
- Build neural network architectures.
- Train and validate neural networks.
- Monitor training and validation loss.
- Apply EarlyStopping to prevent overfitting.
- Evaluate model performance using classification metrics.
- Compare neural network performance with a Random Forest reference model.

## Implementation Workflow
1. Import required libraries.
2. Load and inspect the diabetes dataset.
3. Identify zero-coded missing values.
4. Handle missing values using imputation.
5. Separate features and target variable.
6. Split data into training and testing sets.
7. Apply feature scaling.
8. Build neural network architectures using Keras.
9. Train models with validation data.
10. Visualize training and validation loss.
11. Apply EarlyStopping.
12. Evaluate model performance.
13. Compare model results.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- TensorFlow
- Keras
- Google Colab

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix
- Training and Validation Loss

## How to Run
1. Open the Lab 10 notebook in Google Colab.
2. Upload or load the Pima Indians Diabetes dataset.
3. Run all cells sequentially.
4. Review the training graphs and evaluation results.

## Expected Output
- Preprocessed diabetes dataset.
- Neural network architectures.
- Training and validation loss graphs.
- Model evaluation results.
- Confusion matrix.
- ROC-AUC comparison.

## Learning Outcome
This lab provides practical experience in designing, training, and evaluating Artificial Neural Networks for binary classification problems using TensorFlow and Keras.
