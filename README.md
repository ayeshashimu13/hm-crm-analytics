# H&M Customer Analytics (CRM) Project

## Overview
End-to-end customer analytics project using H&M's real transaction data (31.7M transactions, 1.3M customers, 105K products). Built a complete CRM analysis pipeline from raw data to interactive dashboard.

## Business Questions Answered
- Which customer segments drive the most revenue?
- How quickly do new customers drop off?
- What is the average customer lifetime value?
- Which customers are at risk of churning?

## Key Findings
- **Champions (36% of customers) generate 77% of total revenue** — protecting this segment is critical
- **500K+ customers purchased only once and never returned** — the biggest growth opportunity is converting first-time buyers into repeat customers
- **Customer retention drops sharply after month 1** — targeted re-engagement campaigns in the first 30 days could significantly improve retention
- **Summer months (June-July) consistently show peak transaction volumes** — seasonal marketing should align with this pattern

## Tech Stack
- **PostgreSQL** — data storage and querying (31.7M rows)
- **Python** — pandas, matplotlib, seaborn for analysis and visualization
- **SQL** — window functions, CTEs, aggregations, date manipulation
- **Jupyter Notebook** — interactive analysis and documentation
- **Tableau Public** — interactive dashboard

## Analysis Performed
1. **Exploratory Data Analysis** — monthly transaction trends, date ranges, data quality checks
2. **RFM Segmentation** — scored 1.3M customers on Recency, Frequency, and Monetary value, then classified into 7 segments (Champions, Loyal, At Risk, Hibernating, About to Sleep, New Customers, Lost)
3. **Cohort Retention Analysis** — tracked monthly cohorts over 24 months to measure customer retention rates
4. **Customer Lifetime Value (CLV)** — calculated average lifespan (273 days), purchase frequency, and spending patterns

## Customer Segments
| Segment | Customers | Description |
|---------|-----------|-------------|
| Champions | 488K | Recent, frequent, high-spend buyers |
| At Risk | 233K | Used to buy often, slipping away |
| Hibernating | 182K | Were frequent buyers, gone for months |
| Lost | 158K | Rarely bought, haven't returned |
| Loyal | 118K | Regular shoppers, moderate spend |
| About to Sleep | 106K | Low activity, about to disengage |
| New Customers | 76K | Shopped recently but only once or twice |

## Interactive Dashboard
[View the Tableau Dashboard](https://public.tableau.com/app/profile/ayesha.akter.shimo/viz/HMCRMDashboard/HMCustomerAnalyticsDashboard)

## Dataset
H&M Personalized Fashion Recommendations dataset from Kaggle (not included in repo due to size).
- transactions_train.csv — 31.7M transactions (3.2GB)
- customers.csv — 1.3M customers (198MB)
- articles.csv — 105K products (34MB)

## How to Run
1. Install PostgreSQL and create a database called `crm_project`
2. Create tables and load CSV data (see notebook for schema)
3. Install Python dependencies: `pip install jupyter psycopg2-binary pandas matplotlib seaborn`
4. Open `CRM_Analysis.ipynb` in Jupyter Notebook
