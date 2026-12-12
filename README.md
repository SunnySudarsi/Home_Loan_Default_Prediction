# Home_Loan_Default_Prediction
Machine Learning Project for Home Loan Default Risk Prediction
# 🏠 Home Loan Default Prediction and Risk Management

## 📌 Project Overview

Home Loan Default Prediction is a Machine Learning project that aims to identify customers who are likely to default on their home loans based on their financial information, loan application details, and historical credit behaviour.

The project uses customer application data and historical financial records to perform exploratory data analysis, feature engineering, and predictive modelling. Multiple machine learning algorithms are trained and evaluated to identify patterns associated with loan defaults.

The final objective is to estimate customer default risk and categorize applicants into different risk segments to support better-informed lending decisions.

## 🎯 Project Objectives

- Analyze customer loan application and financial data.
- Identify important factors associated with loan defaults.
- Perform data cleaning and exploratory data analysis (EDA).
- Combine multiple historical datasets through customer-level feature aggregation.
- Engineer meaningful financial and repayment-related features.
- Build and compare machine learning classification models.
- Evaluate model performance using appropriate classification metrics.
- Segment customers based on predicted default probabilities.

## 📂 Datasets Used

This project uses seven datasets:

| Dataset | Description |
|---|---|
| `application_train.csv` | Customer application details and loan default target |
| `bureau.csv` | Previous credit information from other financial institutions |
| `bureau_balance.csv` | Monthly status information of previous credits |
| `POS_CASH_balance.csv` | Historical POS and cash-loan information |
| `credit_card_balance.csv` | Previous credit-card balance and payment information |
| `previous_application.csv` | Customer's previous loan application records |
| `installments_payments.csv` | Historical installment payments and payment delays |

**Target Variable:**

- `0` – Non-Defaulter
- `1` – Defaulter

## ⚙️ Project Workflow

1. **Data Collection:** Load and understand the seven datasets.
2. **Data Understanding:** Examine dataset dimensions, data types, duplicate records, and missing values.
3. **Exploratory Data Analysis:** Analyze customer characteristics, financial variables, and default patterns.
4. **Feature Engineering:** Aggregate historical customer records and create financial and repayment-related features.
5. **Data Preprocessing:** Handle missing values, convert categorical variables using one-hot encoding, and prepare numerical features.
6. **Model Building:** Train multiple machine learning classification algorithms.
7. **Model Evaluation:** Compare model performance using classification metrics and visualization.
8. **Feature Importance:** Identify influential predictive features using permutation importance.
9. **Risk Segmentation:** Categorize customers into different risk levels based on predicted default probabilities.

## 🤖 Machine Learning Algorithms

The following algorithms are implemented:

- Logistic Regression
- Random Forest Classifier
- HistGradientBoosting Classifier

## 📊 Model Evaluation Metrics

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- PR-AUC
- Confusion Matrix
- ROC Curve
- Precision-Recall Curve

## 📈 Customer Risk Segmentation

Based on predicted default probabilities, customers are categorized into four risk segments:

| Risk Category | Predicted Default Probability |
|---|---|
| Low Risk | Below 20% |
| Moderate Risk | 20% – Below 40% |
| High Risk | 40% – Below 60% |
| Very High Risk | 60% and Above |

These categories help make model predictions easier to interpret and support risk-based customer assessment.

## 🛠️ Technologies and Libraries

**Programming Language**
- Python

**Data Analysis and Visualization**
- Pandas
- NumPy
- Matplotlib

**Machine Learning**
- Scikit-learn

**Development Environment**
- Jupyter Notebook

## 📁 Project Structure

```text
Home-Loan-Default-Prediction/
│
├── Home_Loan_Prediction.ipynb
├── README.md
│
└── datasets/
    ├── application_train.csv
    ├── bureau.csv
    ├── bureau_balance.csv
    ├── POS_CASH_balance.csv
    ├── credit_card_balance.csv
    ├── previous_application.csv
    └── installments_payments.csv
```

## 🚀 How to Run the Project

1. Clone this repository:

```bash
git clone https://github.com/YourUsername/Home-Loan-Default-Prediction.git
```

2. Navigate to the project directory:

```bash
cd Home-Loan-Default-Prediction
```

3. Install the required libraries:

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
```

4. Place the required datasets in the project directory.

5. Launch Jupyter Notebook:

```bash
jupyter notebook
```

6. Open `Home_Loan_Prediction.ipynb` and execute the notebook cells in order.

## 💡 Key Learning Outcomes

- Working with multiple related financial datasets.
- Performing exploratory data analysis on large datasets.
- Handling missing values and imbalanced classification data.
- Applying customer-level aggregation and feature engineering.
- Building and comparing different machine learning models.
- Understanding classification evaluation metrics.
- Interpreting model predictions using feature importance.
- Applying machine learning concepts to financial risk management.

## ⚠️ Limitations

This project is an academic machine learning prototype. Its predictions are intended for analytical and decision-support purposes, not as automatic loan approval or rejection decisions. Further validation, including threshold selection on validation data, probability calibration, fairness assessment, and testing on future data, is required before real-world deployment.

## 👨‍💻 Author

**Sudarsi Guruchandra**

Machine Learning | Data Science | AI Engineering

