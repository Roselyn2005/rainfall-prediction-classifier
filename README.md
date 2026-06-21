# Rainfall Prediction Classifier

## Overview

This project focuses on predicting whether rainfall will occur based on historical weather data using Machine Learning techniques. Multiple classification models were trained and evaluated to identify the most effective approach for rainfall prediction.

The project implements and compares:

* Logistic Regression
* Random Forest Classifier

Additionally, advanced techniques such as **Transformer-based feature processing** and **Stratified K-Fold Cross Validation** were utilized to improve model robustness and evaluation reliability.

---

## Objectives

* Predict rainfall occurrence using weather-related features.
* Compare the performance of Logistic Regression and Random Forest models.
* Ensure balanced and reliable model evaluation using Stratified K-Fold Cross Validation.
* Explore the impact of Transformer-based techniques on feature representation and model performance.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Transformers
* Matplotlib
* Seaborn

---

## Methodology

### 1. Data Preprocessing

* Cleaned and prepared the dataset.
* Handled missing values and inconsistencies.
* Performed feature selection and transformation.
* Prepared data for machine learning models.

### 2. Transformer-Based Processing

Transformer techniques were incorporated to enhance feature representation and capture complex relationships within the data, contributing to improved predictive performance.

### 3. Stratified K-Fold Cross Validation

To ensure fair evaluation and preserve class distribution across training and validation sets, **Stratified K-Fold Cross Validation** was employed.

Benefits:

* Reduces evaluation bias.
* Maintains class balance in each fold.
* Provides a more reliable estimate of model performance.

### 4. Model Training

#### Logistic Regression

* Used as a baseline classification model.
* Provides interpretable predictions.
* Efficient and computationally lightweight.

#### Random Forest Classifier

* Ensemble learning method based on multiple decision trees.
* Handles non-linear relationships effectively.
* More robust to noise and feature interactions.

---

## Results

| Model               | Performance           |
| ------------------- | --------------------- |
| Logistic Regression | Baseline Model        |
| Random Forest       | Best Performing Model |

### Key Finding

After evaluation using Stratified K-Fold Cross Validation:

**Random Forest outperformed Logistic Regression by approximately 1% in overall prediction performance.**

This indicates that the ensemble-based Random Forest model was better able to capture complex patterns within the rainfall dataset, making it the preferred model for this application.

---

## Project Workflow

```text
Dataset
   ↓
Data Cleaning & Preprocessing
   ↓
Transformer-Based Feature Processing
   ↓
Stratified K-Fold Cross Validation
   ↓
Model Training
   ├── Logistic Regression
   └── Random Forest
   ↓
Performance Evaluation
   ↓
Model Comparison
   ↓
Final Conclusion
```

---

## Evaluation Metrics

The models were evaluated using standard classification metrics such as:

* Accuracy
* Precision
* Recall
* F1-Score
* Cross-Validation Score

---

## Conclusion

This project demonstrates the application of machine learning techniques for rainfall prediction. By combining Transformer-based feature processing with Stratified K-Fold Cross Validation, a robust evaluation framework was established.

Among the models tested, **Random Forest achieved the highest performance, surpassing Logistic Regression by approximately 1%**, making it the most suitable model for rainfall prediction in this study.

---

## Future Improvements

* Hyperparameter tuning using Grid Search or Random Search.
* Testing additional ensemble models such as XGBoost and LightGBM.
* Incorporating more weather-related features.
* Deploying the model as a web application or REST API.
* Exploring deep learning architectures for improved prediction accuracy.

---

## Author

**Roselyn Miriam Sunil**

Rainfall Prediction using Machine Learning, Transformer-Based Feature Engineering, and Stratified K-Fold Cross Validation.
