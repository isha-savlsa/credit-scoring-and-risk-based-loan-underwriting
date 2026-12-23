# Credit Scoring and Risk-Based Loan Underwriting Using Machine Learning

## Project Overview

This project focuses on credit scoring and risk-based loan underwriting using machine learning techniques. It analyzes borrower information to predict credit risk and support better lending decisions.

The project applies different classification algorithms to identify risky and non-risky borrowers. It also develops a simple underwriting decision system based on predicted credit risk probabilities.

## Project Objectives

- Analyze borrower credit information.
- Predict credit risk using machine learning.
- Apply different classification algorithms.
- Compare model performance.
- Identify important factors affecting credit risk.
- Develop a risk-based loan underwriting system.
- Support data-driven loan approval decisions.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab / Jupyter Notebook

## Machine Learning Algorithms Used

### 1. Logistic Regression
Used to predict whether a borrower belongs to the risky or non-risky category.

### 2. Decision Tree Classifier
Classifies borrowers based on different financial and personal characteristics.

### 3. Random Forest Classifier
Uses multiple decision trees to improve credit risk prediction and analyze feature importance.

## Dataset Features

The project uses the following borrower-related features:

- Loan Duration
- Loan Amount
- Installment Percent
- Age
- Existing Credits Count
- Dependents
- Credit Risk

## Data Preprocessing

The following steps are performed:

- Loading and exploring the dataset.
- Checking dataset structure and information.
- Analyzing credit risk distribution.
- Converting credit risk categories into numerical values.
- Selecting relevant numerical features.
- Splitting data into training and testing sets.

## Model Evaluation

The classification models are evaluated using:

- Accuracy Score
- AUC Score
- Classification Report
- Risk Prediction Probabilities

## Feature Importance Analysis

Random Forest Feature Importance is used to identify which borrower characteristics have a greater influence on credit risk predictions.

A bar chart is created to visualize the relative importance of different features.

## Risk-Based Loan Underwriting

A simple underwriting decision system is developed using predicted risk probabilities.

It provides three possible decisions:

- **Approve – Standard Rate:** For borrowers with low predicted credit risk.
- **Approve – Higher Rate / Lower Limit:** For borrowers with moderate predicted credit risk.
- **Reject or Manual Review:** For borrowers with higher predicted credit risk.

## Project Files

- `lab_2_1.py` – Python source code.
- `Lab_2_1.ipynb` – Jupyter Notebook containing the project implementation.
- `CC GENERAL (1)-selected-columns.csv` – Uploaded dataset file.

## Conclusion

This project demonstrates how machine learning can be used in credit scoring and risk-based loan underwriting. By applying Logistic Regression, Decision Tree, and Random Forest, it helps understand borrower risk patterns and supports structured lending decisions.

**Note:** This project is developed for educational purposes. Machine learning predictions should not be used as the only factor in real-world lending decisions.
