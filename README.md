# 📚 Online Book Store Data Analysis Using SQL

## 📌 Project Overview

This project focuses on analyzing an Online Book Store database using SQL. The main objective is to explore book sales, customer purchasing behaviour, order patterns, and inventory information to generate meaningful business insights.

Using SQL queries, I analyzed the relationships between books, customers, and orders to understand the business performance.

## 🎯 Project Objectives

- Analyze total sales and revenue.
- Identify the most frequently ordered books.
- Understand customer purchasing behaviour.
- Identify repeat customers.
- Analyze book inventory and stock availability.
- Extract meaningful business insights using SQL.

## 🗂️ Database Structure

The project uses three datasets:

| Table | Description |
|---|---|
| Books | Contains book details, prices, and stock information. |
| Customers | Contains customer information. |
| Orders | Contains order details and purchasing information. |

These tables are connected through their respective IDs to perform relational data analysis.

## 🛠️ Tools & Technologies

- PostgreSQL
- SQL
- CSV Datasets
- GitHub

## 🔍 SQL Concepts Applied

The following SQL concepts were used:

- SELECT and DISTINCT
- WHERE and ORDER BY
- LIMIT
- Aggregate Functions (SUM, AVG, COUNT, MIN, MAX)
- GROUP BY and HAVING
- JOIN Operations
- Subqueries
- Data Filtering and Sorting

## 📊 Key Insights

The analysis provided the following findings:

- **Total Revenue:** $75,628.66
- **Total Books Sold:** 2,697
- **Repeat Customers:** 139
- Inventory analysis helped identify books with low or zero stock.
- Sales analysis helped identify popular books and customer purchasing patterns.

*Note: These figures represent the findings from the project report and should be verified against the final SQL queries.*

## 📁 Repository Structure

```text
online-bookstore-sql-analysis/
│
├── Dataset/
│   ├── Book_Id.csv
│   ├── Customer_Id.csv
│   └── Order_Id.csv
│
├── SQL_Queries/
│   └── Project SQL on online Book Store.sql
│
├── Report/
│   └── Online_Book_Store_SQL_Project_Report.pdf
│
└── README.md
```

## 🚀 How to Run This Project

1. Clone or download this repository.
2. Create a database in PostgreSQL.
3. Import the three CSV datasets into their respective tables.
4. Open the SQL query file in PostgreSQL.
5. Execute the queries to explore the data and generate insights.

## 📌 Conclusion

This project provided practical experience in SQL-based data analysis and database management. It helped strengthen my understanding of relational databases, joins, aggregate functions, subqueries, and extracting meaningful insights from structured data.

Through this project, I gained hands-on experience in using SQL to answer business-related questions and support data-driven decision-making.

---

**Thank you for visiting my project!**
