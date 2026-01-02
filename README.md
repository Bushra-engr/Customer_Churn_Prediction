# 🏦 Lloyds Bank Customer Churn Prediction
## 📌 Project Overview

This project is an end-to-end Data Science simulation based on a real-world business problem for Lloyds Banking Group.
The objective is to predict customer churn by analyzing customer demographics, transactional behavior, service interactions, and online activity.

Customer retention is a critical challenge in the banking sector. By identifying customers at risk of leaving, banks can take proactive steps to improve engagement and reduce attrition.

## 🎯 Objectives

Perform Exploratory Data Analysis (EDA) to understand customer behavior patterns

Engineer meaningful features from raw transactional and date-based data

Build and evaluate a machine learning model to predict customer churn

Analyze model performance and highlight limitations due to data imbalance

## 📂 Dataset Description

The final dataset (df_final) is created by merging five different sheets into a single consolidated dataframe:

Demographics

Age, Gender, Marital Status, Income Level

Churn Status

Target variable

0 = Retained, 1 = Churned

Transactions

Spending amounts

Product categories

Service Interactions

Interaction type

Resolution status

Online Activity

Login frequency

Last login dates

## 📊 Exploratory Data Analysis (EDA) – Key Insights

Key insights derived from exploratory analysis include:

Overall Churn Rate: ~20.2% of customers have churned

Demographics:

Male customers tend to have higher income levels

Slightly higher churn observed among male customers

Spending Behavior:

Customers who churn generally exhibit higher spending patterns

Customer Engagement:

Churned customers show disengagement through longer gaps since:

Last login

Last transaction

Last service interaction

Service Experience:

A significantly higher proportion of churned customers have unresolved service issues

## ⚙️ Data Preprocessing Pipeline

A structured preprocessing pipeline was implemented to prepare the data for modeling:

🔹 Date & Recency Features

Converted date columns (e.g., LastLoginDate) to datetime format

Created recency-based features such as:

DaysSinceLastLogin

DaysSinceLastTransaction

DaysSinceLastInteraction

Used a fixed reference snapshot date for consistency

### 🔹 Categorical Encoding

Ordinal Encoding

IncomeLevel: Low → 0, Medium → 1, High → 2

One-Hot Encoding

Gender

Marital Status

Product Category

### 🔹 Feature Selection

Removed non-predictive identifier columns such as:

CustomerID

TransactionID

Other unique IDs

### 🔹 Feature Scaling

Applied StandardScaler to numerical features to normalize distributions

## 🤖 Model Development

A Random Forest Classifier was selected due to its robustness, ability to handle non-linear relationships, and interpretability.

### 🔹 Hyperparameter Tuning

Used GridSearchCV to optimize:

n_estimators

max_depth

min_samples_split

### 🔹 Best Hyperparameters
{
  'max_depth': 5,
  'min_samples_split': 4,
  'n_estimators': 100
}

### 📈 Model Performance

The model was evaluated on a 20% held-out test set.

Metric	Score
Accuracy	80.02%
ROC-AUC	0.8706
Precision (Churn = 1)	1.00
Recall (Churn = 1)	0.03
⚠️ Performance Interpretation

Although the model achieves high accuracy and ROC-AUC, the recall for churned customers is extremely low.

This indicates:

Strong bias toward the majority class (retained customers)

Poor identification of actual churners

Classic impact of class imbalance

👉 Accuracy alone is misleading for churn prediction problems.

🚀 Future Improvements

To improve churn detection (especially Recall), future work will focus on:

Handling Class Imbalance

SMOTE (Synthetic Minority Over-sampling Technique)

Class-weight adjustment

Threshold Optimization

Lowering the probability threshold for churn classification

Advanced Models

Gradient Boosting (XGBoost, CatBoost, LightGBM)

Business-Oriented Metrics

Optimizing recall and F1-score instead of accuracy

## 🛠️ Tech Stack

Language: Python

Libraries:

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

## 👤 Author

Created by [Bushra Khan]
as part of the Lloyds Banking Group Data Science Job Simulation
