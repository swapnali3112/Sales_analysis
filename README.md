# Sales_analysis
<img width="846" height="436" alt="image" src="https://github.com/user-attachments/assets/ddf054a1-8c46-4a06-8023-01a002f530f1" />

End to End Data Analytics Project | Excel + Python + SQL + Power BI (Step-by-Step)
<img width="596" height="215" alt="image" src="https://github.com/user-attachments/assets/e18e6ab1-f3c0-4753-847c-6e999e02d23e" />
📌 Project Overview
This project demonstrates a full-scale data engineering and analytics workflow. The objective was to transform raw sales data into an interactive business dashboard, providing actionable insights into regional performance and product profitability.
Stage,Tool,Purpose
Data Cleaning,Excel / Python,Initial audit and cleaning
Analysis,Python (Pandas/NumPy),Exploratory Data Analysis & Transformation
Database,PostgreSQL,Data storage and structured querying
Visualization,Power BI,Interactive Dashboarding

📊 The Dataset
The analysis was performed on a multi-column dataset including:

Order Tracking: Order_ID, Order_Date

Geography & Customer: Customer, Region

Product Details: Product, Sales, Cost

Derived Metrics: Profit, Year, Month

🚀 Implementation Steps1. Data Transformation (Python)Handled missing values, formatted date columns, and calculated the profit margin using:$$Profit = Sales - Cost$$

2. Database Integration
The cleaned data was migrated to a PostgreSQL instance. This allows for scalable reporting and ensures a "Single Source of Truth."

3. Power BI Dashboard
The final dashboard features:

Trend Analysis: Monthly sales growth.

Geospatial Insights: Regional performance maps.

Product Deep-dive: Identifying top-performers by profit margin.

📈 Key Insights
Profitability Leakage: Identified products with high sales volume but low-profit margins due to high costs.

Regional Growth: Noted a [X]% increase in sales in the [Region Name] during Q3.


 note while conecting  to postgresql i  had faced issue .sales table saved in public schema and i was looking in table and when i run i get error there is no such table named sales_data 
<img width="1199" height="279" alt="image" src="https://github.com/user-attachments/assets/79b67d95-2e99-49ae-9138-054437aba0fc" />



 power bi dashboard :
 <img width="1165" height="657" alt="image" src="https://github.com/user-attachments/assets/fcad5c80-5453-44ca-8e33-8954a84a512a" />
