# Retail Data Engineering & Sales Analysis

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/liaamiraa/retail-data-engineering-analysis/blob/main/retail-data-engineering-analysis.ipynb)

A data engineering project focused on transforming raw retail transaction data into structured analytical datasets using Python, Pandas, and DuckDB SQL.

## Project Overview

This project explores synthetic retail transaction data to identify product categories that generate the highest revenue across customer cities.

The analysis covers data quality assessment, data cleaning, transformation, integration, SQL-based analysis, and business insights.

## Project Objectives

- Understand data structures, grain, primary keys, and table relationships.
- Identify and handle data quality issues.
- Clean and transform raw retail datasets.
- Integrate multiple datasets and validate join accuracy.
- Analyze revenue, sales quantity, and unique orders.
- Generate business insights to support marketing strategies.

## Tools & Technologies

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)

## Dataset

The project uses a Synthetic Retail dataset consisting of five main tables.

| Dataset | Number of Rows |
|---|---:|
| Customers | 50,100 |
| Products | 5,000 |
| Stores | 100 |
| Orders | 300,900 |
| Order Items | 1,203,600 |

## Entity Relationship Diagram (ERD)

The following diagram illustrates the logical relationships between the five retail datasets.

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : places
    STORES ||--o{ ORDERS : receives
    ORDERS ||--|{ ORDER_ITEMS : contains
    PRODUCTS ||--o{ ORDER_ITEMS : includes
```

The relational structure supports data integration and transaction-level analysis across customers, stores, orders, and products.

## Methodology

1. Data Understanding and Data Modeling
2. Data Profiling and Quality Assessment
3. Data Cleaning
4. Data Transformation
5. Data Integration and Join Validation
6. SQL-Based Revenue Analysis
7. Business Insights and Interpretation

## Key Results

| Metric | Result |
|---|---:|
| Integrated Transaction Rows | 1,124,355 |
| Unique Orders | 281,149 |
| Additional Rows After Join | 0 |
| City and Category Combinations | 1,030 |
| Highest Revenue Combination | Palembang - Personal Care |
| Highest Revenue | IDR 37.74 Billion |

## Data Visualization

### Top 10 Revenue by City and Product Category

![Top 10 Revenue](./images/top_10_revenue.png)

The chart highlights the ten city and product category combinations with the highest total revenue, providing insights into regional sales performance and product demand.

## Business Insights

- Palembang's Personal Care category generated the highest revenue in the analyzed dataset.
- High sales quantity does not always result in higher revenue, as product prices and categories also influence sales performance.
- City-level product preferences can support targeted marketing and promotional strategies.
- Join validation confirmed that the integration process did not introduce duplicate transaction rows.

## Data Quality Limitations

After data integration, 90,782 transaction rows had missing customer city information and 2,258 rows had missing product category information.

Rows with missing city or category information were excluded from the final city-category revenue analysis. The final SQL query also required at least 10 unique orders per combination.

## Repository Structure

```
retail-data-engineering-analysis/
├── data/
│   ├── customers.csv
│   ├── products.csv
│   ├── stores.csv
│   ├── orders.zip
│   └── order_items.zip
├── retail-data-engineering-analysis.ipynb
├── README.md
└── .gitignore
```

## Project Notebook

[View Analysis Notebook](./retail-data-engineering-analysis.ipynb)

## Disclaimer

This project was developed for academic purposes using synthetic retail data. The results do not represent actual company sales performance.

## Author

**Yulia Amira**

Information Systems Student  
Budi Luhur University

[GitHub Profile](https://github.com/liaamiraa)
