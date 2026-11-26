# Week 4 Database Assignment: Advanced SQL Queries and Aggregations

## Overview
This repository contains the SQL solutions for the **Week 4 Database Assignment**, focusing on aggregate functions (`SUM()`, `AVG()`, `MAX()`), grouping (`GROUP BY`), sorting (`ORDER BY`), and limiting results (`LIMIT`) using the `sales` database.

## Project Structure
```text
week-4-sql-assignment/
├── README.md
└── answer.sql
```

## Queries Covered
1. **Total Payments by Date:** Calculates `SUM(amount)` per `paymentDate` from `payments`, sorted descending and limited to the top 5 latest dates.
2. **Average Customer Credit Limit:** Calculates `AVG(creditLimit)` grouped by `customerName` and `country` from `customers`.
3. **Total Price of Ordered Products:** Calculates `SUM(quantityOrdered * priceEach)` grouped by `productCode` and `quantityOrdered` from `orderdetails`.
4. **Highest Payment per Check:** Finds `MAX(amount)` grouped by `checkNumber` from `payments`.

## How to Run
1. Ensure the `sales` database is loaded in your MySQL server.
2. Execute the script in MySQL Workbench or via the terminal:
   ```bash
   mysql -u root -p < answer.sql
   ```
