# Lab 12: NLP – Spam Classification using Naive Bayes

## Overview
This lab introduces Natural Language Processing (NLP) through the development of an SMS spam classification system. The project uses text vectorization techniques and Machine Learning algorithms to classify messages as either spam or ham (legitimate messages).

## Dataset
- **Dataset:** SMS Spam Collection
- **Total Messages:** 5,574
- **Ham Messages:** 4,827
- **Spam Messages:** 747
- **Problem Type:** Binary Text Classification

## Objectives
- Understand basic Natural Language Processing concepts.
- Load and explore a text dataset.
- Clean and preprocess SMS messages.
- Convert text into numerical features.
- Understand Bag of Words and TF-IDF.
- Train Naive Bayes and Logistic Regression models.
- Evaluate classification performance.
- Analyze false positives and false negatives.
- Perform decision threshold tuning.
- Test the model using custom SMS messages.

## Text Vectorization Techniques
- CountVectorizer (Bag of Words)
- TfidfVectorizer (TF-IDF)

## Machine Learning Models
- DummyClassifier (Baseline)
- Multinomial Naive Bayes with CountVectorizer
- Multinomial Naive Bayes with TF-IDF
- Logistic Regression with TF-IDF

## Implementation Workflow
1. Import required libraries.
2. Load the SMS Spam Collection dataset.
3. Inspect dataset structure and class distribution.
4. Clean and preprocess text messages.
5. Handle duplicate and conflicting messages.
6. Perform Exploratory Data Analysis.
7. Split data into training and testing sets.
8. Apply CountVectorizer.
9. Apply TF-IDF vectorization.
10. Train a DummyClassifier baseline.
11. Train Multinomial Naive Bayes models.
12. Train Logistic Regression.
13. Compare model performance.
14. Generate classification reports and confusion matrices.
15. Identify words associated with spam and ham.
16. Analyze false positives and false negatives.
17. Perform decision threshold analysis.
18. Inspect misclassified messages.
19. Test custom SMS messages.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- False Positive Rate
- False Negative Rate

## How to Run
1. Open the Lab 12 notebook in Google Colab.
2. Upload the SMS Spam CSV dataset.
3. Run all notebook cells sequentially.
4. Review model comparison, evaluation metrics, and threshold analysis.
5. Test custom SMS messages.

## Expected Output
- Dataset analysis and visualizations.
- Bag of Words and TF-IDF features.
- Trained classification models.
- Model comparison table.
- Confusion matrices and classification reports.
- Spam-associated and ham-associated words.
- Decision threshold comparison.
- Misclassified message analysis.
- Custom SMS predictions.

## Learning Outcome
This lab demonstrates how Natural Language Processing and Machine Learning can be combined to build an SMS spam detection system using text vectorization and classification algorithms.
