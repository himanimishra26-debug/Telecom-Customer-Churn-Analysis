Telecom Customer Churn Analysis

An end-to-end data analytics project analyzing customer churn for a telecom service provider — from raw data to an interactive dashboard and a business-ready recommendations report.

📌 Problem Statement

The telecom industry operates in a highly competitive market where retaining an existing customer is far cheaper than acquiring a new one. This project analyzes behavioral, contractual, and billing data of 7,043 customers to identify what drives churn and to turn those findings into concrete retention recommendations.

🎯 Objectives
Determine the overall churn rate and its revenue impact
Identify which customer segments churn the most (by contract type, tenure, internet service, payment method)
Uncover compounding risk factors — attribute combinations that produce disproportionately high churn
Translate findings into actionable business recommendations
Present results through an interactive dashboard

🗂️ Dataset

Telco Customer Churn (IBM Sample Dataset) — 7,043 records, 21 attributes, sourced from Kaggle.
Includes customer demographics, account/contract details, subscribed services, billing information, and churn status.

🛠️ Tools & Tech Stack
Tool	Purpose
MySQL	Data storage, exploratory querying, segment & combined-condition analysis
Microsoft Excel	Data cleaning, validation, pivot table cross-verification
Power BI	DAX measures, interactive dashboard, conditional-formatted risk matrix

🔍 Methodology
Data Cleaning (Excel) — handled 11 missing TotalCharges values (all zero-tenure new customers), verified data types, checked for duplicates, validated categorical fields
Exploratory Analysis (SQL) — grouped and combined-condition queries to quantify churn rate across segments
Dashboard (Power BI) — DAX measures, KPI cards, a tenure × contract risk matrix, and interactive slicers

📊 Key Findings
Overall churn rate: 26.54% — ~$139K in monthly recurring revenue at risk
Contract type is the strongest predictor: month-to-month customers churn at 42.71% vs. 2.83% for two-year contracts
Churn is concentrated in year one: 47.44% for 0–1 year tenure, dropping to 9.51% for 4+ years
Compounding risk: new customers on month-to-month contracts churn at 51.35% — the single highest-risk segment. New customers on two-year contracts show 0% churn
Fiber optic customers pay the highest average monthly charge ($91.50) and churn at more than double the rate of DSL customers (41.89% vs. 18.96%)
Customers paying by electronic check churn at 45.29%, vs. 15–17% for automatic payment methods

💡 Business Recommendations
Incentivize new customers to choose longer contracts at sign-up
Strengthen first-year onboarding with structured check-ins (30/90/180 days)
Review fiber optic pricing and perceived value
Encourage migration to automatic payment methods
Prioritize retention spend using the tenure × contract risk matrix

📁 Repository Contents
Telecom_Churn_Analysis_Report.docx — full write-up: problem statement, methodology, findings, and recommendations
telecom_churn_cleaned.xlsx — cleaned dataset with pivot table analysis
Telecom_Churn_Dashboard.pbix — interactive Power BI dashboard
