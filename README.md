# Loan Default Risk Prediction with Business Cost Optimization

This project builds a machine learning model to predict loan default risk and optimizes the loan approval decision using a business cost–based threshold instead of a fixed probability cutoff.

The focus is on minimizing financial loss rather than maximizing accuracy, which better reflects real-world banking and credit risk systems.

---

## Dataset

The dataset contains borrower demographic, financial, and credit history information.

**Target**
- `loan_status`  
  - 1: Default  
  - 0: Non-default

**Features**
- `person_age`
- `person_income`
- `person_home_ownership`
- `person_emp_length`
- `loan_intent`
- `loan_grade`
- `loan_amnt`
- `loan_int_rate`
- `loan_percent_income`
- `cb_person_default_on_file`
- `cb_person_cred_hist_length`

---

## Objective

- Predict the probability of loan default
- Optimize the classification threshold using business costs
- Reduce losses caused by approving high-risk borrowers

---

## Business Cost Assumptions

| Error Type | Description | Cost |
|----------|------------|------|
| False Positive | Rejecting a reliable customer | $1,000 |
| False Negative | Approving a defaulter | $10,000 |

---

## Models Used

- Logistic Regression
- CatBoost Classifier

Both models output probabilities, allowing threshold-based decision optimization.

---

## Methodology

- Data cleaning and preprocessing
- Categorical encoding and feature scaling
- Train-test split with stratification
- Probability-based prediction
- Threshold sweeping from 0.1 to 0.9
- Business cost calculation using confusion matrix
- Selection of minimum-cost threshold
- Feature importance analysis

---

## Results

- Optimized threshold significantly reduces total business cost
- False negatives are reduced compared to the default 0.5 threshold
- Business-driven optimization outperforms accuracy-based decisions

---

## Feature Importance

Key risk drivers identified by the models include:
- Loan-to-income ratio
- Interest rate
- Previous default history
- Loan grade
- Credit history length

---

## Key Takeaway

Optimizing loan approval decisions using business cost considerations leads to more financially effective risk management than relying on accuracy alone.

