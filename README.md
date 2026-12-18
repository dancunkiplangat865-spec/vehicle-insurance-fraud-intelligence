# Vehicle Insurance Fraud Intelligence

## Machine Learning and Power BI Analytics Project

### Project Overview

This project analyzes vehicle insurance claims to identify patterns associated with fraudulent claims and evaluate machine learning models for fraud detection.

The project combines Python-based machine learning with Power BI visualization to transform insurance claim data into meaningful analytical insights.

### Business Problem

Insurance fraud creates financial losses and increases operational costs for insurance companies. Identifying suspicious claims early can help insurance investigators prioritize cases for further review.

This project explores how machine learning can support fraud detection and how business intelligence dashboards can communicate model performance.

### Project Objectives

- Explore and clean vehicle insurance claim data.
- Identify patterns associated with fraudulent claims.
- Build and evaluate machine learning classification models.
- Compare Random Forest and Logistic Regression.
- Analyze model performance using appropriate evaluation metrics.
- Develop an interactive Power BI dashboard.
- Communicate findings through visual analytics.

### Dataset

- Dataset: Vehicle Insurance Fraud Detection
- Source: Kaggle
- Original records: 15,420
- Original features: 33
- Target variable: `FraudFound_P`
- Non-fraudulent claims: 14,497
- Fraudulent claims: 923

The target variable identifies whether a claim was classified as fraudulent.

The original dataset was retained during cleaning. Selected invalid placeholder values were handled, and missing values were addressed through preprocessing pipelines.

### Data Preparation

The preparation process included:

- Dataset inspection.
- Missing-value assessment.
- Duplicate checks.
- Handling invalid age and claim-date placeholders.
- Separating features from the target variable.
- Excluding the policy number from model training.
- Stratified training and testing split.
- Numerical and categorical preprocessing.
- Feature scaling and one-hot encoding.

### Machine Learning Models

Two classification algorithms were evaluated:

1. Random Forest Classifier
2. Logistic Regression

Class imbalance was considered during model development.

### Model Performance

| Metric | Random Forest | Logistic Regression |
|---|---:|---:|
| Accuracy | 82.62% | 65.27% |
| Precision | 17.80% | 13.21% |
| Recall | 52.43% | 85.95% |
| F1 Score | 26.58% | 22.89% |
| ROC-AUC | 83.55% | 80.37% |
| PR-AUC | 24.13% | 15.30% |

The Random Forest model achieved stronger F1, ROC-AUC, and PR-AUC results at the evaluated threshold.

Logistic Regression achieved higher recall, identifying more fraudulent claims but also generating more false alerts.

These results demonstrate the trade-off between detecting more fraud cases and limiting unnecessary investigations.

### Power BI Dashboard

The Power BI report presents:

- Executive overview of insurance fraud.
- Fraud distribution analysis.
- Policyholder and vehicle analysis.
- Additional fraud pattern analysis.
- Fraud prediction and model performance.

### Tools and Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook
- Microsoft Power BI
- DAX
- GitHub

### Project Outputs

- Model performance metrics.
- Individual model predictions.
- Random Forest feature importance.
- Interactive Power BI dashboard.
- Data analysis and machine learning notebooks.

### Important Notes

This project is an analytical demonstration and does not establish that an individual insurance claim is fraudulent.

Model predictions should support, not replace, human investigation and verification.

The dataset is sourced from Kaggle. Please refer to its original licence and usage conditions before redistribution.

---

**Project Focus:** Insurance Analytics | Fraud Detection | Machine Learning | Business Intelligence
