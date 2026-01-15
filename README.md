📊 Customer Churn Analysis – Telecom Industry


🔎 Project Summary

Customer churn poses a significant revenue risk for subscription-based telecom companies. This project analyzes customer behavior data to uncover key drivers of churn, quantify its financial impact, and identify high-risk customer segments that can be targeted with data-driven retention strategies.

The analysis combines exploratory data analysis (EDA), statistical visualizations, and feature engineering, with outputs prepared for Power BI dashboarding.


🎯 Business Objective

To help the business reduce customer churn by answering critical questions such as:

- Why do customers leave?

- Which customer segments are most at risk?

- How do contracts, pricing, and services influence churn?

- What is the estimated revenue impact of churn?


📌 Key Questions Answered

- What is the overall customer churn rate?

- How does churn vary by gender and senior citizen status?

- Which contract types have the highest churn?

- Do customers with shorter tenure churn more?

- Is churn linked to higher monthly charges?

- Which services help reduce churn?

- Which payment methods are associated with higher churn?

- What customer profiles represent the highest churn risk?

- How much revenue is lost due to churn?


🛠 Tools & Technologies

* Python

    - Pandas (data cleaning & analysis)

    - Matplotlib & Seaborn (data visualization)

* Power BI

    - Interactive dashboards and reporting


📂 Dataset

Source: IBM Telco Customer Churn Dataset

Records: 7,043 customers

Features:

    - Customer demographics

    - Service subscriptions

    - Contract details

    - Billing & payment information

    - Churn status


🔍 Analytical Approach

1. Data Validation & Cleaning

    - Checked for missing values and duplicates

    - Converted categorical churn variable into numeric format

    - Cleaned and standardized billing fields

2. Exploratory Data Analysis (EDA)

    - Calculated churn rates across customer segments

    - Visualized churn by demographics, tenure, contracts, and pricing

    - Compared churn behavior across services and payment methods

3. Feature Engineering

    - Created numeric churn flag

    - Grouped customers into tenure categories

    - Prepared clean dataset for Power BI analysis

4. Segment Analysis

    - Identified high-risk churn profiles by combining multiple attributes

    - Estimated revenue impact of churned customers


📈 Key Insights

- Month-to-month contracts show significantly higher churn than long-term contracts

- Customers with short tenure are more likely to churn

- Higher monthly charges are associated with increased churn

- Customers without value-added services (Online Security, Tech Support) churn more

- Fiber optic internet users exhibit higher churn rates

- Customers using electronic check payments churn more than those on automatic payments


💰 Business Impact

- Identified customer segments with the highest churn risk

- Quantified revenue lost due to churn

- Provided insights to support:

    - Contract optimization

    - Pricing strategy adjustments

    - Targeted retention campaigns

    - Service improvement initiatives


📊 Power BI Integration

The final cleaned dataset was exported for visualization and stakeholder reporting:

telco_churn_powerbi.csv


This dataset enables:

    - Interactive churn dashboards

    - Drill-down analysis by customer segment

    - Executive-level reporting

🚀 Next Steps

- Build a predictive churn model (Logistic Regression / Random Forest)

- Develop a customer churn risk scoring system

- Design retention-focused Power BI dashboards

- Simulate revenue impact of retention strategies


👤 About Me

Laju Okoro
Aspiring Data Analyst
Skilled in Python, SQL, Power BI, and Business Analytics
Focused on turning data into actionable business insights