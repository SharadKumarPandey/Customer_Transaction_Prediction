Customer_Transaction_Prediction

This data science project analyzes banking customer data to predict term deposit subscriptions. It includes data cleaning, exploratory data analysis, feature engineering, and machine learning models using Python to uncover patterns and support smarter, data-driven banking and marketing decisions.

----------------

Project Overview

This project aims to predict whether a customer will make a transaction using machine learning models.

The dataset contains 200 anonymized features and a binary target variable indicating whether a transaction occurred.

The project includes:

Exploratory Data Analysis (EDA)

Handling imbalanced data

Training multiple machine learning models

Comparing model performance

Selecting the best model

Project Workflow
1. Data Analysis

Steps performed:

Checked dataset structure

Analyzed target variable distribution

Explored feature distributions

Key Findings

Dataset contains 200 features

Data is clean (no missing values)

Target variable is imbalanced

Features have different ranges and distributions

Handling Imbalanced Data

The dataset contains significantly more class 0 samples than class 1 samples.

Technique Used

SMOTE (Synthetic Minority Oversampling Technique)

SMOTE works by:

Selecting minority class samples

Finding nearest neighbors

Creating synthetic samples between them

Result:

Balanced dataset

Improved model learning

Machine Learning Models Used

The following models were trained and evaluated:

Logistic Regression

Decision Tree

Random Forest

Naive Bayes

XGBoost

Each model was trained on the same processed dataset.

Model Evaluation Metrics

Since the dataset is imbalanced, accuracy alone is not reliable.

Metrics used:

Accuracy

Precision

Recall

F1 Score

ROC-AUC Score (Primary Metric)

Why ROC-AUC?

Works well with imbalanced datasets

Measures model ability to distinguish classes

Value range:

0.5 → Random prediction

1.0 → Perfect model

Model Comparison

All models were compared using evaluation metrics and visualizations.

Steps performed:

Calculated performance metrics

Visualized model results

Selected best model based on ROC-AUC

Best Model

The best performing model was selected based on highest ROC-AUC score.

This model can be used for:

Customer transaction prediction

Business decision support

Customer targeting strategies
----------------
Technologies Used

Python

Pandas

NumPy

Scikit-learn

XGBoost

Matplotlib

Seaborn

Imbalanced-learn (SMOTE)

-----------------------------
Future Improvements

Possible improvements:

Feature selection techniques

Hyperparameter tuning

Deep learning models

Model deployment (API)
