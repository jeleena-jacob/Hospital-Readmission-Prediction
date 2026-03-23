## Project Overview
This project analyzes hospital patient data to identify key factors influencing 30-day readmissions and builds machine learning models to predict patient readmission risk. The results are presented through an interactive Power BI dashboard for actionable insights.

## Tools & Technologies
- Python (Pandas, Scikit-learn)
- Machine Learning (Logistic Regression, Decision Tree, Random Forest)
- Power BI

## Workflow
Data Collection → Data Cleaning → Exploratory Data Analysis → Feature Engineering → Machine Learning Modeling → Prediction → Power BI Dashboard

## Key Features
- Predicts patient readmission probability
- Identifies high-risk patients
- End-to-end pipeline from data preprocessing to business visualization

## Dashboard Preview
<img width="1431" height="801" alt="Hospital Readmission Dashboard" src="https://github.com/user-attachments/assets/ccc2755c-0e05-42ed-ba2e-57584bca9143" />

## Key Insights
- Patients with multiple previous admissions have the highest risk of readmission.
- Approximately 20% of patients are readmitted within 30 days, highlighting a key area for improvement.
- ICU patients show a higher likelihood of readmission compared to non-ICU patients.
- Older patients (50+ age group) are more prone to readmission.
- Longer hospital stays (7+ days) are associated with increased readmission risk.
- The machine learning model predicts ~22% of patients as high risk, closely aligning with the actual readmission rate (~19.6%).
- The models were evaluated using accuracy, precision, recall, and F1-score. Logistic Regression with class balancing provided reliable performance in identifying readmission risk, especially for minority (readmitted) cases.

## Conclusion
This project demonstrates an end-to-end healthcare analytics solution combining data analysis, machine learning, and interactive visualization. It highlights how predictive modeling can support early identification of high-risk patients and enable better healthcare decision-making.
