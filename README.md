# Customer Shopping Behavior Analysis

Analysis of 3,900 retail purchases using Python, PostgreSQL and Power BI, to understand how customers shop and where marketing and product strategy could improve.

## Business question

> How can the company leverage consumer shopping data to identify trends, improve customer engagement, and optimize marketing and product strategies?

## Tools

- **Python (pandas):** data cleaning and feature engineering
- **PostgreSQL:** business analysis with SQL
- **Power BI:** interactive dashboard

## Workflow

1. Loaded and explored the dataset (3,900 rows, 18 columns).
2. Filled 37 missing review ratings with the median of each product category.
3. Converted column names to snake_case.
4. Added `age_group` and `purchase_frequency_days`.
5. Removed the redundant `promo_code_used` column.
6. Loaded the cleaned data into PostgreSQL and answered 10 business questions.
7. Built a Power BI dashboard.

## Key findings

| Area | Result |
|---|---|
| Revenue by gender | Male: $157,890; Female: $75,191 |
| Subscribers | 27% of customers |
| Average spend | Subscribers: $59.49; non-subscribers: $59.87 |
| Shipping | Express: $60.48; Standard: $58.46 |
| Segments | Loyal: 3,116; Returning: 701; New: 83 |
| Top-rated product | Gloves (3.86) |
| Most discounted product | Hat (50% of purchases) |
| Top age group by revenue | Young Adult ($62,143) |

## Recommendations

- Offer subscriber-only benefits.
- Reward repeat customers through a loyalty programme.
- Review the discount policy to protect margins.
- Feature top-rated and best-selling products in campaigns.
- Target high-revenue age groups and Express shipping users.

## Repository contents

| File | Description |
|---|---|
| `Business Problem  Document.pdf` | Problem statement and deliverables |
| `customer_shopping_behavior.csv` | Raw dataset |
| `customer_shopping_behaviour_EDA_analysis.ipynb` | Python data preparation and EDA |
| `customer_shopping_behavior_sql_queries.sql` | SQL queries |
| `customer_behavior_dashboard.pbix` | Power BI dashboard |
| `Customer_Shopping_Behaviour_Report.pdf` | Project report |

## How to use

1. Clone the repository:
   ```bash
   git clone https://github.com/PriyaR-2006/Customer_Behavior_Analysis.git
   ```
2. Create a PostgreSQL database named `customer_behavior`, set your own password in the notebook, then run it to clean the CSV and load the `customer` table.
3. Run the queries in the `.sql` file.
4. Open the `.pbix` file in Power BI Desktop.

## Author

[PriyaR-2006](https://github.com/PriyaR-2006)
