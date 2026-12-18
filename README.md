# Online Book Store | PostgreSQL Data Analysis

## Project Overview

This project focuses on analyzing an online bookstore database using PostgreSQL. The goal was to explore book sales, customer purchasing behavior, revenue performance, and inventory-related information to identify useful business insights.

I created the database, imported the raw data into three relational tables, and performed SQL analysis using 35 business and analytical questions.

## Database Structure

The project uses three tables:

- **Books:** Book ID, title, author, genre, published year, price, and stock.
- **Customers:** Customer ID, name, email, phone, city, and country.
- **Orders:** Order ID, customer ID, book ID, order date, quantity, and total amount.

## SQL Skills Used

- Data filtering and sorting (WHERE, ORDER BY, LIMIT)
- Aggregate functions (SUM, AVG, COUNT)
- GROUP BY and HAVING
- INNER JOIN and LEFT JOIN
- Common Table Expressions (CTEs)
- CASE WHEN statements
- Date and time analysis (DATE_TRUNC)
- Window functions (RANK, DENSE_RANK, LAG)
- Running totals and percentage calculations
- Customer segmentation

## Business Questions & Analysis

I answered 35 questions covering the following areas:

**1. Book Analysis**
- Book availability and stock levels
- Most and least expensive books
- Best-selling books
- Sales by genre and author
- Books with no recorded orders

**2. Customer Analysis**
- Top spending customers
- Customers with multiple orders
- Customers with no purchase history
- Customer purchasing frequency
- Customer segmentation

**3. Sales & Revenue Analysis**
- Total revenue and average order value
- Revenue by genre and author
- Monthly revenue trends
- Highest and lowest revenue months
- Month-over-month revenue growth
- Cumulative revenue analysis

**4. Advanced SQL Analysis**
- Book ranking using window functions
- Revenue contribution percentages
- Price categorization using CASE WHEN
- Customer segmentation using CTEs

## Key Business Insights

- **Total Revenue:** $75,628.66 generated across the recorded orders.
- **Average Order Value:** $151.26.
- **Top Revenue Genre:** Romance generated $13,086.98 (17.30% of total revenue).
- **Lowest Revenue Genre:** Fiction generated $7,271.22 (9.61%).
- **Best Sales Month:** May 2023, with $5,110.81 in revenue.
- **Lowest Sales Month:** December 2024, with $865.58.
- **Customer Retention:** 193 out of 500 customers had never placed an order, while only 2 were classified as regular customers.
- **Book Demand:** 183 books had no recorded orders.
- **Top-Selling Book:** Realigned multi-tasking installation, with 28 copies sold.
- **Top Revenue Author:** Sheena Harris, generating $1,104.69.

## Business Recommendations

- Focus marketing campaigns on high-revenue genres such as Romance and Mystery.
- Introduce targeted promotions to convert inactive and one-time customers into repeat buyers.
- Review books with no recorded orders to identify opportunities for better pricing or promotion.
- Monitor monthly revenue trends to investigate significant increases and declines.
- Use purchasing trends to support better inventory planning.

## Project Files

- `data/` – Original imported dataset files.
- `sql` – Database creation, table definitions, and analytical SQL queries.
- `insights` – Business insights and recommendations.
- `results/` – Query output screenshots and results.
## Tools Used

- PostgreSQL
- pgAdmin / PostgreSQL query tool


## Project Objective

To strengthen practical PostgreSQL skills and demonstrate how SQL can be used to analyze relational data, investigate business performance, and support data-driven decisions.
