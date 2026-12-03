# Online Bookstore SQL Data Analysis

A relational database and SQL data analysis project built in **PostgreSQL** to analyze book inventory, customer purchasing behavior, and sales performance.

## Database Schema
- **Books:** `Book_ID`, `Title`, `Author`, `Genre`, `Published_Year`, `Price`, `Stock`
- **Customers:** `Customer_ID`, `Name`, `Email`, `Phone`, `City`, `Country`
- **Orders:** `Order_ID`, `Customer_ID`, `Book_ID`, `Order_Date`, `Quantity`, `Total_Amount`

## Key Business Queries Solved
- **Sales & Revenue Analysis:** Total revenue generated, genre-wise books sold, and author-level sales volume.
- **Customer Insights:** Identified repeat buyers (2+ orders), high-value orders, top-spending customers, and customer city distributions.
- **Inventory Management:** Tracked available stock, lowest-stock titles, and remaining inventory after fulfilling all orders using `LEFT JOIN` and `COALESCE`.

## Tools Used
- **Database:** PostgreSQL (`pgAdmin` / `psql`)
- **Language:** SQL (DDL, DML, Joins, Aggregations, Group By, Having)
