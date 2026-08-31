# Financial Loan Risk Assessment and Credit Scoring Engine
A machine learning pipeline designed for FinTech Innovations to modernize and automate the traditional
loan approval process, reduce decision latency, and mitigate portfolio default risk.  

**Overview**
This repository contains an end-to-end data science project that transitions a legacy manual credit
review workflow into an automated risk scoring engine. Utilizing a historical dataset of 20,000 loan
applications, the project implements robust exploratory data analysis (EDA), automated feature 
engineering pipelines, and optimized classification models (Logistic Regression and Random Forest) 
to evaluate applicant creditworthiness.  

**Key Features and Architecture**
Data Preprocessing Pipelines: Built using Scikit-learn's Pipeline and ColumnTransformer to safely 
handle imputation, standard scaling for numerical features, and one-hot encoding for categorical 
attributes without data leakage.  

**Model Experimentation:**
Baseline Model: Interpretable Logistic Regression model achieving high baseline accuracy and a strong
ROC-AUC score.  
Optimized Ensemble: Random Forest Classifier tuned via GridSearchCV with custom class weighting 
(class_weight='balanced') to heavily prioritize default recall and protect financial assets.  

Business Impact Analytics: Evaluates model utility through confusion matrices, ROC-AUC curves, 
and feature importance extractions (e.g., highlighting Credit Score, Debt-to-Income Ratio, and 
Credit Utilization) to provide clear auditability for loan officers.  

**Tech StackLanguage:**
Python 3.x  
Libraries: Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn
