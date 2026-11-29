# Customer Churn Prediction App

An interactive machine learning web app that predicts whether a telecom customer is likely to churn, and explains why using SHAP.

🔗 **Live demo:**  https://customer-churn-prediction-lveljucgz8mcuejanpps2m.streamlit.app/

---

## Overview

Customer churn is expensive: keeping an existing customer costs far less than acquiring a new one. This project trains and compares three classification models on telecom customer data, then serves them through a Streamlit app where you can enter a customer's details and instantly get a churn probability, a risk level and a per-prediction explanation.

## Features

- **Churn prediction** with a choice of three models: Logistic Regression, Random Forest and XGBoost
- **Risk banding:** Low (< 30%), Medium (30–60%) and High (> 60%) risk customers
- **Prediction explanation:** SHAP waterfall plot showing which features pushed this customer's risk up or down
- **Model Insights tab:** top churn drivers, SHAP summary (beeswarm) and SHAP feature importance plots
- **Model comparison table** with ROC AUC, F1, Precision and Recall
- **Business insights and recommendations** drawn from the analysis

## Tech Stack

Python · Pandas · NumPy · scikit-learn · XGBoost · SHAP · Matplotlib · Streamlit · Joblib

## Model Performance

| Model               | ROC AUC | F1 Score | Precision | Recall |
|---------------------|---------|----------|-----------|--------|
| Logistic Regression | 0.86    | 0.64     | 0.52      | 0.84   |
| Random Forest       | 0.85    | 0.65     | 0.56      | 0.78   |
| XGBoost             | 0.85    | 0.63     | 0.55      | 0.75   |

Recall is prioritised, since missing a customer who is about to leave is usually costlier than flagging one who would have stayed.

## Key Findings

- **Short tenure:** new customers are much more likely to churn.
- **Contract type:** month-to-month customers churn the most; one- and two-year contracts sharply reduce churn.
- **Monthly charges:** higher bills are associated with higher churn probability.
- **Fiber optic internet:** users show higher churn than DSL users.
- **Missing add-ons:** customers without online security, tech support or device protection churn more.

## Business Recommendations

- Encourage long-term contracts through discounts or loyalty rewards.
- Bundle services such as security and tech support to improve retention.
- Offer targeted retention deals to high-charge customers.
- Focus retention campaigns on new, low-tenure customers.

## Project Structure

```
Customer-churn-prediction/
├── app/
│   └── app.py              # Streamlit application
├── models/
│   ├── logistic_model.pkl  # Trained pipelines (preprocessing + model)
│   ├── rf_model.pkl
│   └── xgb_model.pkl
├── requirements.txt
└── README.md
```

## Run Locally

```bash
# 1. Clone the repository
git clone https://github.com/ridhimabhatti421-arch/Customer-churn-prediction.git
cd Customer-churn-prediction

# 2. Install dependencies
python -m pip install -r requirements.txt

# 3. Start the app
python -m streamlit run app/app.py
```

The app opens at `http://localhost:8501`.

## How It Works

1. Customer details are entered in the app (demographics, services, contract, billing).
2. The saved scikit-learn pipeline preprocesses the input and the selected model returns a churn probability.
3. SHAP values are computed to show how each feature contributed to the prediction.




**YOUR NAME**
[GitHub] https://github.com/ridhimabhatti421-arch 
[LinkedIn] www.linkedin.com/in/ridhima-bhatti-6601172a0
