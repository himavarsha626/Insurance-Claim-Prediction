# Customer Purchase Prediction

## Overview
This project uses machine learning techniques to predict whether a customer will make a purchase based on customer behavior and e-commerce activity data.

## Dataset
Dataset Source:
https://www.kaggle.com/datasets/rt4rtr/customer-purchase-prediction

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Imbalanced-learn (SMOTE)
- Jupyter Notebook

## Features Used
- Age
- Gender
- AnnualIncome
- NumberOfPurchases
- ProductCategory
- TimeSpentOnWebsite
- LoyaltyProgram
- DiscountsAvailed

## Machine Learning Workflow
- Data Preprocessing
- Exploratory Data Analysis
- SMOTE for Class Balancing
- Logistic Regression
- Model Evaluation
- Feature Importance Analysis

## Performance Metrics

| Metric | Value |
|--------|--------|
| Accuracy | 0.833 |
| Classification Type | Binary Classification |
| Model | Logistic Regression |

## Results
- Achieved 83.33% accuracy.
- Generated confusion matrix and ROC curve.
- Identified important features affecting customer purchase decisions.
- Applied SMOTE to improve minority class prediction.

## Files
- `customer_purchase_prediction.ipynb` – Model implementation
- `customer_purchase_data.csv` – Dataset
- `README.md` – Project documentation

## Outcome
Built a machine learning model capable of analyzing customer behavior and predicting purchase outcomes effectively.