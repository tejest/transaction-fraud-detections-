## Financial Transaction Fraud Detection using Machine Learning

Developed an end-to-end fraud detection pipeline for identifying fraudulent financial transactions using advanced machine learning techniques on highly imbalanced transactional data. The project incorporates comprehensive data preprocessing, feature engineering, feature selection, model optimization, and cross-validation to improve fraud detection performance while minimizing false negatives.

The solution evaluates multiple classification algorithms including XGBoost, Random Forest, Support Vector Machine (SVM), Logistic Regression, K-Nearest Neighbors, and LightGBM. Model performance was assessed using fraud-sensitive metrics such as Recall, Precision, F1-Score, Balanced Accuracy, and Cohen's Kappa Score.
## Problem Statement

Financial institutions process millions of transactions daily, making it difficult to manually identify fraudulent activities. Fraudulent transactions typically represent a very small fraction of total transactions, creating a highly imbalanced classification problem.

This project aims to build a machine learning framework capable of accurately detecting fraudulent financial transactions while minimizing false negatives and improving fraud recall.

## Key Features

✔ Data Cleaning & Preprocessing

✔ Feature Engineering

✔ Feature Selection using Boruta

✔ One-Hot Encoding

✔ MinMax Scaling

✔ Stratified K-Fold Cross Validation

✔ Hyperparameter Tuning with GridSearchCV

✔ Multiple ML Algorithms Comparison

✔ Fraud-Oriented Performance Evaluation

🤖 Machine Learning Models

The following classification models were implemented and compared:

Logistic Regression

A baseline linear classification model.

Random Forest Classifier

Ensemble tree-based model that improves robustness and reduces variance.

Support Vector Machine (SVM)

Powerful classifier capable of handling complex decision boundaries.

K-Nearest Neighbors (KNN)

Distance-based classification algorithm.

XGBoost Classifier

Gradient boosting algorithm optimized for speed and performance.

LightGBM Classifier

Efficient boosting framework designed for large datasets.

Dummy Classifier

Used as a baseline benchmark.

🔧 Hyperparameter Optimization

GridSearchCV was used to find optimal model parameters.

Benefits:

Improved model performance
Better fraud recall
Reduced overfitting
Enhanced generalization
✅ Cross Validation

Stratified K-Fold Cross Validation (K=5) was applied to preserve fraud class distribution across folds.

Advantages:

Reliable model evaluation
Better performance estimation
Reduced bias
Improved generalization
📈 Evaluation Metrics

Due to class imbalance, traditional accuracy alone is insufficient.

The following metrics were used:

Balanced Accuracy

Measures classification accuracy while accounting for class imbalance.

Precision

Measures the proportion of predicted frauds that are actually fraud.

Recall

Measures the proportion of actual frauds correctly identified.

F1 Score

Harmonic mean of Precision and Recall.

Cohen Kappa Score

Measures agreement between predictions and actual labels while accounting for chance agreement.









