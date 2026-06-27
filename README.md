📉 Customer Churn Prediction & Retention Analytics

<h3 align="center">Machine Learning • Customer Analytics • Risk Segmentation • Tableau Dashboard</h3>
<p align="center">
  <img src="https://img.shields.io/badge/Python-FFD43B?style=for-the-badge&logo=python&logoColor=black"/>
  <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
  <img src="https://img.shields.io/badge/Tableau-005571?style=for-the-badge&logo=tableau&logoColor=white"/>
  <img src="https://img.shields.io/badge/Machine_Learning-228B22?style=for-the-badge"/>
</p>

⸻

🧠 Project Overview

This project predicts customer churn using Machine Learning and identifies high-risk customers through business-focused risk segmentation.

The objective is to help telecom companies reduce customer loss by understanding the factors driving churn and implementing targeted retention strategies.

⸻

📂 Repository Structure

customer-churn-prediction
│
├── Customer_Churn_Prediction.ipynb
├── customer_churn_final.csv
├── dashboard.png
├── requirements.txt
└── README.md

⸻

📊 Dataset Information

Metric	Value
Total Customers	7,032
Total Churned	1,869
Churn Rate	26.58%
Features	24+
Domain	Telecom

⸻

🔄 Project Workflow

flowchart TD
    A[Load Dataset] --> B[Data Cleaning]
    B --> C[Exploratory Data Analysis]
    C --> D[Feature Engineering]
    D --> E[Risk Score Creation]
    E --> F[Machine Learning Models]
    F --> G[Business Insights]
    G --> H[Tableau Dashboard]

⸻

🔍 Exploratory Data Analysis

Key findings discovered during analysis:

✔ Month-to-month customers have the highest churn rate

✔ Customers with longer contracts churn significantly less

✔ Fiber optic users show higher churn behaviour

✔ Online Security reduces churn substantially

✔ Tech Support users are less likely to leave

✔ Customer tenure strongly impacts retention

⸻

🧩 Feature Engineering

Custom business-focused features were created:

Feature	Description
RiskScore	Customer churn risk score
RiskTier	Low Risk / Medium Risk / High Risk
Tenure Group	Customer lifecycle segmentation

Risk segmentation results:

Risk Tier	Churn Behaviour
Low Risk	5.88% churn
Medium Risk	25.63% churn
High Risk	58.27% churn

⸻

🤖 Machine Learning Models

Logistic Regression

Metric	Score
Accuracy	79.39%
Precision	63.46%
Recall	52.94%
F1 Score	57.73%

Random Forest

Used for:

* Churn prediction
* Feature importance analysis
* Business interpretation

Top Predictive Features:

* Total Charges
* Monthly Charges
* Tenure
* Risk Score
* Contract Type
* Internet Service

⸻

📈 Tableau Dashboard

Dashboard Overview

Dashboard Components:

* KPI Cards
* Churn Rate Monitoring
* Contract Analysis
* Internet Service Analysis
* Risk Tier Analysis
* Tenure Analysis

⸻

💡 Business Recommendations

1. Target High-Risk Customers

Implement proactive retention campaigns for High Risk segments.

2. Improve Fiber Optic Experience

Investigate service quality issues among Fiber Optic customers.

3. Promote Long-Term Contracts

Offer discounts and incentives for annual plans.

4. Increase Security & Support Adoption

Encourage customers to subscribe to Online Security and Tech Support services.

⸻

🛠 Tech Stack

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-Learn
* Tableau Public
* Jupyter Notebook

⸻

🚀 Skills Demonstrated

* Data Cleaning
* Exploratory Data Analysis
* Feature Engineering
* Machine Learning
* Customer Analytics
* Data Visualization
* Business Intelligence
* Tableau Dashboarding

⸻

👨‍💻 Author

Sujal Singh

BCA (Data Science) | UPES Dehradun

GitHub: https://github.com/sujal128

LinkedIn: https://www.linkedin.com/in/sujal-singh-40657728b/
