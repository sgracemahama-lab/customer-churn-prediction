# Customer Churn Prediction Using Machine Learning

## 1. Project Overview

Customer churn occurs when customers discontinue their services with a company.

For telecommunications companies, customer churn can affect revenue, profitability and long-term business growth.

This project uses exploratory data analysis and machine learning techniques to investigate customer churn patterns and predict customers who are likely to discontinue their telecommunications services.

The project demonstrates how data analytics and machine learning can support data-driven business decisions and customer retention strategies.

## 2. Project Objectives

The objectives of this project are to:

- Explore customer data and identify patterns associated with churn.
- Clean and prepare customer data for machine learning.
- Develop classification models to predict customer churn.
- Evaluate and compare different machine learning algorithms.
- Identify important features associated with churn predictions.
- Provide business recommendations based on the findings.

## 3. Dataset Description

The project uses the IBM Telco Customer Churn sample dataset.

The dataset contains:

- 7,043 customer records.
- 21 original columns.
- Customer demographic information.
- Account and billing information.
- Telecommunications service subscriptions.
- Customer churn status.

The target variable is `Churn`, which indicates whether a customer discontinued their services.

## 4. Tools and Technologies

The following tools and libraries were used:

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 5. Project Methodology

The project followed these stages:

### Data Loading and Inspection
Examined the dataset structure, dimensions, columns and data types.

### Data Cleaning
Identified and handled blank entries in the TotalCharges column and checked for duplicate records.

### Exploratory Data Analysis
Investigated customer demographics, contract types, service subscriptions, tenure and billing patterns to understand factors associated with churn.

### Data Preparation
Selected relevant features, encoded categorical variables, scaled numerical variables and divided the dataset into training and testing sets.

### Model Development
Developed four classification models:

1. Logistic Regression
2. Weighted Logistic Regression
3. Random Forest
4. Weighted Random Forest

### Model Evaluation
Evaluated and compared the models using accuracy, precision, recall and F1-score.

### Feature Analysis
Examined logistic regression coefficients to understand features associated with the model's predictions.

## 6. Model Performance

Four classification models were evaluated.

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Logistic Regression | 80.62% | 65.83% | 56.15% | 60.61% |
| Weighted Logistic Regression | 73.88% | 50.52% | 78.34% | 61.43% |
| Random Forest | 77.86% | 60.62% | 47.33% | 53.15% |
| Weighted Random Forest | 76.15% | 54.40% | 62.83% | 58.31% |

### Selected Model

Weighted Logistic Regression was selected as the preferred model because it achieved the highest recall of 78.34% and the highest F1-score of 61.43%.

Its higher recall indicates that it identified a larger proportion of customers who actually discontinued their services.

However, its precision of 50.52% indicates that some customers predicted to churn would actually remain.

## 7. Key Findings

The exploratory data analysis revealed several important patterns:

- Approximately 26.54% of customers had discontinued their services.
- Month-to-month contract customers recorded a churn rate of 42.71%.
- Customers who churned had shorter average tenure than customers who remained.
- Fiber optic customers recorded a higher churn rate than DSL customers.
- Customers without technical support recorded a higher churn rate.
- Customers without online security services also recorded a higher churn rate.

Feature coefficient analysis highlighted tenure, contract type and internet service as important features associated with the model's churn predictions.

These findings represent statistical associations and should not be interpreted as proof of causation.

## 8. Business Recommendations

Based on the analysis, the following recommendations were proposed:

1. Improve onboarding and support for new customers.
2. Introduce attractive incentives for longer-term contracts.
3. Investigate customer experiences with fiber optic services.
4. Improve access to technical support and online security.
5. Monitor customer billing and perceived service value.
6. Use churn predictions to support proactive customer retention strategies.

## 9. Project Limitations

- The analysis uses an IBM sample dataset rather than actual telecommunications customer records from Ghana.
- The selected model produces false positive predictions.
- Further model optimisation and validation could improve performance.
- Additional information, such as customer complaints, network interruptions and customer satisfaction, could provide deeper insights.

## 10. Future Improvements

Future work could explore:

- Hyperparameter tuning.
- XGBoost and Gradient Boosting algorithms.
- Cross-validation.
- Prediction threshold optimisation.
- Model explainability using SHAP.
- Testing with real telecommunications data from Ghana.

## 11. Project Structure

```text
customer_churn_prediction/
│
├── data/
├── notebooks/
│   └── 01_customer_churn_analysis.ipynb
├── images/
├── README.md
└── requirements.txt
```

## 12. Author

Data Analyst | MSc Data Science and Machine Learning Student

This project demonstrates practical application of data analysis, machine learning and predictive modelling to a real-world business problem.

## Visualisations

### 1. Customer Churn Distribution
![Churn Distribution](images/churn_distribution.png)

### 2. Churn by Contract Type
![Contract Churn](images/contract_churn.png)

### 3. Churn by Internet Service
![Internet Service Churn](images/internet_service_churn.png)

### 4. Monthly Charges by Churn Status
![Monthly Charges Churn](images/monthly_charges_churn.png)

### 5. Tenure by Churn Status
![Tenure by Churn Status](images/tenure_by_status_churn.png)

### 6. Confusion Matrix
![Confusion Matrix](images/confusion_matrix_logistic_regression.png)

### 7. Top 10 Features Associated with Churn
![Top 10 Features](images/top_10_features_associated_with_churn.png)