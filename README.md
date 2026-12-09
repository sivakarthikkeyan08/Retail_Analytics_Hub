# Retail Analytics Hub – E-Commerce Data Analytics & Business Intelligence

**Retail Analytics Hub** is an SQL-based e-commerce analytics project that focuses on analysing business data and extracting meaningful insights from customer transactions, product sales, delivery performance and seller activities.

The project uses the Brazilian E-Commerce Public Dataset by Olist. It combines MySQL, Python and Power BI to explore business performance, identify patterns and present the results through interactive dashboards.

## Project Overview

The main objective of this project is to understand how an e-commerce business performs using data analysis and SQL queries.

The project focuses on answering important business questions such as:

- Which product categories generate the highest revenue?
- Who are the most valuable customers?
- How does delivery performance affect customer satisfaction?
- Which sellers have poor performance?
- How frequently do customers return to make another purchase?
- Which regions contribute the most to overall sales?

## Technologies Used

| Technology | Purpose                                 |
| ---------- | --------------------------------------- |
| MySQL      | Database management and SQL analysis    |
| Python     | Data loading and processing             |
| Pandas     | CSV data manipulation                   |
| Power BI   | Dashboard development and visualization |
| SQL        | Business queries and data analysis      |

## Dataset

This project uses the **Brazilian E-Commerce Public Dataset by Olist**, available on Kaggle.

Dataset: [Olist Brazilian E-Commerce Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The dataset contains information about:

- 99,441 customer orders
- 112,650 order items
- 3,095 sellers
- Customer details and locations
- Product information
- Payment details
- Order reviews
- Delivery information

The dataset covers the period from September 2016 to October 2018.

## Project Modules

### 1. Database Design and Setup

Created a relational database to organize the e-commerce data into multiple tables.

The database includes:

- Customers
- Orders
- Order Items
- Products
- Sellers
- Order Payments
- Order Reviews
- Product Category Translation

### 2. Revenue Analysis

Analysed sales performance to understand revenue distribution across different product categories, months and geographical regions.

Key areas:

- Monthly revenue trends
- Top-performing product categories
- Revenue contribution by category
- Regional sales performance
- Pareto analysis

### 3. Customer Segmentation (RFM Analysis)

Used Recency, Frequency and Monetary analysis to segment customers based on their purchasing behaviour.

The analysis helps identify:

- High-value customers
- Loyal customers
- Potential customers
- Customers at risk of leaving
- Customers requiring re-engagement

### 4. Delivery Performance Analysis

Examined order delivery information to understand delays and their impact on customer experience.

Key areas:

- Average delivery time
- Late delivery percentage
- Estimated versus actual delivery dates
- Delivery performance across states
- Relationship between delivery delays and customer reviews

### 5. Seller Performance Analysis

Evaluated seller performance based on order fulfilment and customer feedback.

The analysis includes:

- Seller revenue
- Order cancellation rates
- Customer review scores
- Seller performance ranking
- Identification of underperforming sellers

### 6. Customer Cohort Analysis

Analysed customer purchasing patterns over time to understand retention and repeat purchases.

This module helps examine:

- Customer acquisition periods
- Repeat purchase behaviour
- Customer retention trends
- Cohort-based purchasing patterns

## SQL Concepts Implemented

Several SQL concepts were used to perform the analysis:

| SQL Concept                     | Application                         |
| ------------------------------- | ----------------------------------- |
| JOINs                           | Combining data from multiple tables |
| GROUP BY                        | Aggregating business data           |
| Common Table Expressions (CTEs) | Organizing complex queries          |
| Window Functions                | Customer and seller ranking         |
| RANK and DENSE_RANK             | Ranking categories and sellers      |
| LAG and LEAD                    | Comparing data across periods       |
| ROW_NUMBER                      | Assigning row-level rankings        |
| NTILE                           | Dividing customers into segments    |
| CASE WHEN                       | Conditional classification          |
| Subqueries                      | Nested business calculations        |
| Stored Procedures               | Reusable analytical queries         |
| Indexing                        | Improving query performance         |

## Key Insights

The following insights were obtained from the analysis results:

| Analysis              | Observation                                                                                |
| --------------------- | ------------------------------------------------------------------------------------------ |
| Revenue               | The top 10 product categories contribute approximately 62.4% of total revenue.             |
| Monthly Sales         | Revenue increased by 53.6% in November 2017 compared to October 2017.                      |
| Regional Sales        | São Paulo generated approximately R$5.77 million in revenue.                               |
| Delivery              | Average delivery time was approximately 12.5 days.                                         |
| Late Deliveries       | Approximately 8.1% of orders were delivered late.                                          |
| Customer Satisfaction | On-time orders received an average review score of 4.29, compared to 2.57 for late orders. |
| RFM Analysis          | At-risk customers represented 14.7% of revenue.                                            |
| Seller Performance    | Underperforming sellers showed higher cancellation rates and lower customer review scores. |

## Power BI Dashboard

An interactive Power BI dashboard was developed to present the analytical results in a visual format.

The dashboard consists of five sections:

1. **Executive Summary** – Overall business performance and important KPIs.
2. **Revenue Analysis** – Revenue trends, product categories and regional sales.
3. **Customer Intelligence** – Customer segmentation and purchasing behaviour.
4. **Delivery Performance** – Delivery timelines and late delivery analysis.
5. **Seller Scorecard** – Seller performance and customer satisfaction.

The dashboard uses a star-schema data model, DAX measures and drill-through functionality.

## Project Structure

```text
Retail_Analytics_Hub/
│
├── data/
│   └── Olist CSV datasets
│
├── sql/
│   ├── 01_schema_setup.sql
│   ├── 02_data_exploration.sql
│   ├── 03_revenue_analysis.sql
│   ├── 04_customer_rfm.sql
│   ├── 05_delivery_analysis.sql
│   ├── 06_seller_performance.sql
│   ├── 07_cohort_analysis.sql
│   └── 08_stored_procedures.sql
│
├── results/
│   └── Analysis output CSV files
│
├── powerbi/
│   └── Dashboard documentation and screenshots
│
├── Dashboard.pbix
├── load_data.py
├── run_analysis.py
└── README.md
```

## How to Run the Project

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate into the project directory:

```bash
cd Retail_Analytics_Hub
```

### Step 2: Install Required Python Libraries

```bash
pip install pandas mysql-connector-python
```

### Step 3: Configure MySQL

- Install MySQL Server and MySQL Workbench.
- Create the database using `01_schema_setup.sql`.
- Update the database credentials in `load_data.py` and `run_analysis.py`.

### Step 4: Add the Dataset

Download the Olist dataset from Kaggle and place the required CSV files inside the `data/` directory.

### Step 5: Load the Dataset

```bash
python load_data.py
```

### Step 6: Run SQL Analysis

```bash
python run_analysis.py
```

The analysis results will be exported into the `results/` directory.

### Step 7: Open the Dashboard

Open `Dashboard.pbix` using Power BI Desktop to explore the interactive reports.

## Project Outcome

Through this project, I explored how SQL can be used to solve practical business problems using real-world e-commerce data.

It provided practical experience in relational database management, complex SQL queries, customer segmentation, business analysis and data visualization.

The project demonstrates how raw transactional data can be transformed into meaningful information that supports business decision-making.

---

**Project:** Retail Analytics Hub – E-Commerce Data Analytics & Business Intelligence

**Technologies:** MySQL | Python | Pandas | Power BI | SQL

**Dataset:** Olist Brazilian E-Commerce Public Dataset
