# Lab 11: Mini Project – Image Classifier with GUI

## Overview
This lab focuses on developing an image classification system using Machine Learning. The project uses the Scikit-learn Digits dataset to recognize handwritten digits from 0 to 9.

The project also includes a graphical user interface (GUI) that allows users to upload an image and receive a predicted digit with a confidence score.

## Dataset
- **Dataset:** Scikit-learn Digits Dataset
- **Total Images:** 1,797
- **Image Dimensions:** 8 × 8 pixels
- **Features:** 64 pixel values
- **Classes:** Digits 0–9
- **Problem Type:** Multi-class Classification

## Objectives
- Understand image classification using Machine Learning.
- Load and explore an image dataset.
- Preprocess image data.
- Train multiple classification models.
- Compare model performance.
- Predict handwritten digits.
- Test predictions on unseen images.
- Develop a graphical user interface.
- Display prediction confidence.
- Handle uncertain predictions using a confidence threshold.

## Machine Learning Models
- K-Nearest Neighbors (KNN)
- Random Forest Classifier
- Support Vector Machine (SVM)

## Implementation Workflow
1. Import required libraries.
2. Load the Digits dataset.
3. Explore sample handwritten digit images.
4. Prepare image features and labels.
5. Split the dataset into training and testing sets.
6. Train KNN, Random Forest, and SVM models.
7. Evaluate and compare model performance.
8. Select the best-performing model.
9. Test predictions on unseen images.
10. Analyze prediction confidence.
11. Save the trained model using Joblib.
12. Develop a Tkinter graphical user interface.
13. Allow users to upload and preview images.
14. Display predicted digits and confidence scores.
15. Show an uncertain prediction message when confidence is below the selected threshold.

## Technologies Used
- Python
- NumPy
- Matplotlib
- Scikit-learn
- Tkinter
- Pillow
- Joblib
- Google Colab

## Project Files
- `ML_Lab_11_Image_Classifier.ipynb` – Model training and evaluation notebook.
- `digit_classifier_app.py` – Graphical user interface application.
- `digit_model.joblib` – Saved trained model.
- `README.md` – Project documentation.

## How to Run
### Step 1: Install Required Libraries
```bash
pip install numpy pillow joblib scikit-learn matplotlib
```

### Step 2: Keep Project Files Together
Make sure the following files are in the same folder:
- `digit_classifier_app.py`
- `digit_model.joblib`

### Step 3: Run the Application
Open Command Prompt inside the project folder and execute:

```bash
python digit_classifier_app.py
```

### Step 4: Use the Application
1. Open the image classifier.
2. Select an image.
3. Preview the selected image.
4. Click the prediction button.
5. View the predicted digit and confidence score.

## Expected Output
- Sample handwritten digit visualizations.
- Model accuracy comparison.
- Classification reports.
- Confusion matrices.
- Saved trained model.
- Functional desktop GUI.
- Digit predictions with confidence scores.

## Learning Outcome
This project demonstrates how Machine Learning models can be applied to image classification and integrated into a desktop application using Python and Tkinter.
