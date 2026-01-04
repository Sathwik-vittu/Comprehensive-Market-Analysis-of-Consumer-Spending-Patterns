# 📌 Project Overview
This project analyzes a dataset of 3,900 customer transactions to identify key drivers of shopping behavior. By examining demographics, product preferences, and subscription patterns, the analysis provides actionable insights to optimize marketing strategies, enhance customer loyalty, and drive revenue growth.
The project follows a full data lifecycle: Data Cleaning (Python) -> Structured Analysis (SQL) -> Visualization (Power BI).

# 🛠️ Tech Stack
- Data Processing: Python (Pandas, NumPy)
- Database Management: PostgreSQL / MySQL / MS SQL Server
- Data Visualization: Power BI
- SQL Integration: SQLAlchemy, Psycopg2

# 📂 Project Structure
- customer_shopping_behavior.csv: The raw transactional dataset.
- Customer_Shopping_Behavior_Analysis.ipynb: Python notebook for data cleaning and feature engineering.
- customer_behavior_sql_queries.sql: SQL scripts for business intelligence queries.
- Customer_Behavior_Dashboard.pbix: Interactive Power BI dashboard.

# 🚀 Workflow
## 1. Data Preparation (Python)
The raw data was cleaned and transformed to ensure high-quality analysis:
  - Imputation: Missing values in the Review Rating column were filled using the median rating of their respective product categories.
- Standardization: Renamed columns to snake_case for database compatibility.
- Feature Engineering: * Binned ages into categories: Young Adult, Adult, Middle-aged, and Senior.
- Mapped purchase frequencies to numerical values (purchase_frequency_days).
- Database Loading: Automated the transfer of the cleaned DataFrame into a PostgreSQL environment using SQLAlchemy.

## 2. Business Intelligence (SQL)
Using SQL, I performed deep-dive analysis into customer segments and revenue drivers:
- Revenue Analysis: Male customers contributed significantly higher total revenue ($157.8k) compared to females ($75.2k).
- Customer Segmentation: Classified users into New, Returning, and Loyal based on purchase history.
- Product Performance: Identified that Hats and Sneakers have the highest discount-to-purchase ratios.
- Shipping Impact: Analyzed how shipping preferences (Standard vs. Express) influence average order value.

## 3. Visualization (Power BI)
I developed an interactive dashboard to translate data into visual stories:
- Key Metrics: Total Customers (3.9K), Average Purchase Amount ($59.76), and Average Review Rating (3.75).
- Visual Breakdowns: Revenue by Category, Sales by Age Group, and Subscription Status distributions.

# 📈 Key Findings
- Loyalty: A massive majority of customers (3,116) fall into the Loyal segment.
- Subscribers: While they only make up 27% of the customer base, their average spend is nearly identical to non-subscribers, suggesting a need for better "subscriber-only" incentives.
- Ratings: Gloves and Sandals are the highest-rated products, maintaining an average rating above 3.8.

# 💡Business Recommendations
- Subscription Growth: Promote exclusive benefits to convert the 73% of non-subscribers.
- Targeted Marketing: Direct high-end apparel campaigns toward the Young Adult segment, which is the highest revenue contributor.
- Loyalty Rewards: Implement a tiered rewards program specifically targeting the "Returning" segment to move them into the "Loyal" bracket.
