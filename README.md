# Customer Churn Prediction & Analysis

## Project Overview

This project focuses on analysing customer churn in a telecommunications dataset using statistical analysis and machine learning techniques.

The objective is to identify customer characteristics associated with churn, develop predictive models, and provide data-driven recommendations to support customer retention.

## Business Problem

Customer churn occurs when customers discontinue a company's services. Understanding churn patterns can help businesses identify customers who may be at risk of leaving and plan suitable retention strategies.

## Dataset

- Dataset: IBM Telco Customer Churn
- Total Records: 7,043
- Original Variables: 21
- Target Variable: Churn
- Churn Rate: 26.54%

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Project Workflow

1. Data loading and inspection
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. Statistical hypothesis testing
5. Feature encoding and preparation
6. Train-test splitting
7. Machine learning model development
8. Model evaluation and comparison
9. Feature importance analysis
10. Business recommendations

## Machine Learning Models

- Logistic Regression
- Balanced Logistic Regression
- Random Forest Classifier

## Model Performance

| Model | Accuracy | Churn Recall |
|---|---:|---:|
| Logistic Regression | 80.7% | 56.7% |
| Balanced Logistic Regression | 74.0% | 78.6% |
| Random Forest | 78.2% | 65.0% |

The balanced Logistic Regression model achieved the highest churn recall, while standard Logistic Regression achieved the highest accuracy.

*Note: These are exploratory results. Further independent validation is required before practical deployment.*

## Key Findings

- Month-to-month contract customers showed the highest churn rate.
- Fiber optic internet customers showed relatively high churn.
- Customers who churned had lower average tenure.
- Tenure, TotalCharges and MonthlyCharges were among the most important Random Forest predictors.

## Business Recommendations

- Monitor customers with month-to-month contracts.
- Investigate service-related issues among fiber optic customers.
- Improve onboarding and early customer engagement.
- Use churn predictions to prioritise customer retention activities.

## Project Files

- `Untitled0.ipynb` – Python analysis and machine learning notebook.
- `customer_churn_freelance_portfolio_report.pdf` – Detailed project report.

## About This Project

This is an independent portfolio project developed to demonstrate practical skills in data analysis, statistical testing, machine learning and business interpretation.

**Areas of Interest:** Data Analytics | Statistical Analysis | Predictive Modelling | Customer Analytics
## Project Visualizations

### 1. Churn Rate by Contract
![Churn by Contract](churn_by_contract.png)

### 2. Churn Rate by Internet Service
![Churn by Internet Service](churn_by_internet_service.png)

### 3. Tenure by Churn Status
![Tenure by Churn](tenure_by_churn.png)

### 4. ROC Curve Comparison
![ROC Curve](roc_curve_comparison.png)

### 5. Feature Importance
![Feature Importance](feature_importance.png)
