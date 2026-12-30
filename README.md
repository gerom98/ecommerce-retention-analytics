# E-commerce Customer Retention & LTV Analytics

## Business Problem
E-commerce companies often bleed revenue due to hidden customer churn and lack of segmentation. Marketing budgets are wasted on low-value users while high-LTV customers are ignored. This project builds an automated analytical pipeline to segment customers, track cohort retention, and identify revenue leaks.

## Analytical Approach
The pipeline implements three core retail analytics frameworks:
1. RFM Segmentation (Recency, Frequency, Monetary): Customers are scored and clustered into VIP, At-Risk, and Lost segments.
2. Cohort Retention Analysis: Tracks user behavior over time to identify the exact month where churn peaks.
3. Profitability & Freight Analysis: Correlates shipping costs and delivery times with customer satisfaction scores.

## Tech Stack
* Data Manipulation: Python, Pandas, NumPy
* Storage & Querying: SQLite3, Advanced SQL (CTEs, Window Functions)
* Visualization: Looker Studio (Dashboarding)
* Methodologies: Exploratory Data Analysis (EDA), Customer Lifetime Value (LTV) modeling

## Key Insights (Example)
* Cohort data reveals a 40% drop-off in customer purchases after Month 2, indicating a critical need for automated re-engagement email flows.
* RFM analysis identified that the top 15% of customers generate 65% of total revenue, suggesting a shift towards loyalty programs over broad discount campaigns.

## Repository Structure
* /data: Raw and cleaned datasets.
* /notebooks: Jupyter Notebooks for EDA and data transformation.
* /sql: Business logic and aggregation queries.
* /assets: Dashboard screenshots and data models.

## Setup
1. Clone the repository.
2. Install dependencies: pip install -r requirements.txt
3. Run the main transformation script: python src/etl_pipeline.py
