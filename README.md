# Pillar-5-Capstone-Project---Fraud-Detection
Ai Driven Expense Fraud Detection
## About This Project

This project delivers a production-ready machine learning pipeline that automatically 
detects fraudulent employee expense reimbursement claims. Built as a data science 
capstone, it covers the complete lifecycle from raw data ingestion through ethical 
deployment — including model explainability, bias auditing, and fairness remediation.

The dataset (`fraud_expense_db_v2.xlsx`) contains 120 synthetic corporate expense 
claims spanning January 2023 to September 2024 across 8 departments and 10 employees. 
No pre-labelled fraud flag exists — labels are derived programmatically from a bimodal 
Risk Score distribution (score ≥ 60 = fraud), yielding 80 fraudulent and 40 legitimate 
claims. The Risk Score is then excluded from all model features to prevent data leakage.

**Four perfectly separating signals were discovered during EDA:**
- Receipt status (Yes → 100% legitimate; No/Forged → 100% fraud)
- Submission lag > 5 days (100% fraud signal)
- Approval speed ≤ 2 days (rubber-stamp approvals, 100% fraud)
- Near-$500 amounts ($450–$499 split transactions, 13/13 fraud)

**29 behavioural features** were engineered from 15 raw columns across 8 groups: 
Receipt (3), Approval Chain (4), Temporal (6), Amount (8), Employee History (4), 
Organisation (2), Merchant (2), and Category (1).

**Six models** were trained and evaluated — five supervised classifiers (Logistic 
Regression, Decision Tree, Random Forest, Gradient Boosting, SVM with RBF kernel) 
and one unsupervised anomaly detector (Isolation Forest). All five supervised models 
achieved AUC-ROC = 1.0000 and F1 = 1.0000 with zero misclassifications on the 36-claim 
test set. The Isolation Forest achieved AUC = 0.809 without ever seeing a label, 
independently validating that fraud records are genuinely statistically anomalous.

**Logistic Regression** was selected as the deployment model for its compliance-grade 
interpretability, direct SHAP integration, and GDPR Article 22 compatibility.

The project includes a full **Ethical AI and Bias Audit** — SHAP and LIME 
explainability, PDP/ICE analysis, proxy variable fairness testing across departments, 
and measurement of demographic parity, equalised odds, and disparate impact ratio 
(HR 50% ÷ IT 82% = 0.61, below the EEOC 4/5 rule threshold of 0.80). Six fairness 
mitigations are proposed including Fairlearn reweighting, group-specific threshold 
adjustment, and monthly production monitoring dashboards.

All artefacts are saved for full reproducibility: 6 trained `.pkl` model files, 
`scaler.pkl`, `feature_names.json`, labelled datasets, all 120 predictions with fraud 
probabilities, run metadata, and 9 publication-quality dark-theme visualisations.
```
