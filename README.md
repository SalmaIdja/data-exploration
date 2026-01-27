# Sales Analytics SQL Project
This project contains SQL queries used to analyze sales performance using a star‑schema dataset stored in the gold layer of a data warehouse. The goal is to explore yearly and monthly trends, customer activity, product performance, and category contributions using analytical SQL techniques.

## Dataset Structure
The project uses three main tables:
* gold.fact_sales  
Contains transactional sales data:
order_date, sales_amount, quantity, customer_key, product_key
* gold.dim_products  
Product attributes:
product_key, product_name, category
* gold.dim_customers  
Customer attributes:
customer_key, customer_name, location, etc.

## Skills Demonstrated
* SQL window functions (OVER, PARTITION BY, running totals)
* Date manipulation (YEAR, MONTH, DATETRUNC)
* Joins between fact and dimension tables
* Aggregations and trend analysis
* CTEs for structured analysis
* Category contribution and percentage calculations


## Analysis Overview
This project includes SQL queries that answer key business questions:

### 1. Yearly Sales Performance
Calculate total sales, number of unique customers, and total quantity sold per year.

```sql
SELECT
    YEAR(order_date) AS order_year,
    SUM(sales_amount) AS total_sales,
    COUNT(DISTINCT customer_key) AS total_customers,
    SUM(quantity) AS total_quantity
FROM gold.fact_sales
WHERE order_date IS NOT NULL
GROUP BY YEAR(order_date)
ORDER BY YEAR(order_date);
```

### 2. Monthly Sales Performance
Break down performance by year and month.

```sql
SELECT
    YEAR(order_date) AS order_year,
    MONTH(order_date) AS order_month,
    SUM(sales_amount) AS total_sales,
    COUNT(DISTINCT customer_key) AS total_customers,
    SUM(quantity) AS total_quantity
FROM gold.fact_sales
WHERE order_date IS NOT NULL
GROUP BY YEAR(order_date), MONTH(order_date)
ORDER BY YEAR(order_date), MONTH(order_date);
```

### 3. Monthly Trends Using DATETRUNC
Standardize dates to the first day of each month.

```sql
SELECT
    DATETRUNC(month, order_date) AS order_date,
    SUM(sales_amount) AS total_sales,
    COUNT(DISTINCT customer_key) AS total_customers,
    SUM(quantity) AS total_quantity
FROM gold.fact_sales
WHERE order_date IS NOT NULL
GROUP BY DATETRUNC(month, order_date)
ORDER BY DATETRUNC(month, order_date);
```

### 4. Running Total of Monthly Sales
Track cumulative sales over time.

```sql
SELECT 
    order_date,
    total_sales,
    SUM(total_sales) OVER (ORDER BY order_date) AS running_total_sales
FROM (
    SELECT 
        DATETRUNC(month, order_date) AS order_date,
        SUM(sales_amount) AS total_sales
    FROM gold.fact_sales
    WHERE order_date IS NOT NULL
    GROUP BY DATETRUNC(month, order_date)
) t;
```

### 5. Running Total of Yearly Sales
```sql
SELECT 
    order_date,
    total_sales,
    SUM(total_sales) OVER (ORDER BY order_date) AS running_total_sales
FROM (
    SELECT 
        DATETRUNC(year, order_date) AS order_date,
        SUM(sales_amount) AS total_sales
    FROM gold.fact_sales
    WHERE order_date IS NOT NULL
    GROUP BY DATETRUNC(year, order_date)
) t;
```


### 6. Product Performance vs. Average
Compare each product’s yearly sales to its average performance.

```sql
WITH yearly_product_sales AS (
    SELECT 
        YEAR(f.order_date) AS order_year,
        p.product_name,
        SUM(f.sales_amount) AS current_sales
    FROM gold.fact_sales f
    LEFT JOIN gold.dim_products p
        ON f.product_key = p.product_key
    WHERE f.order_date IS NOT NULL
    GROUP BY YEAR(f.order_date), p.product_name
)
SELECT 
    order_year,
    product_name,
    current_sales,
    AVG(current_sales) OVER (PARTITION BY product_name) AS avg_sales,
    current_sales - AVG(current_sales) OVER (PARTITION BY product_name) AS diff_avg,
    CASE 
        WHEN current_sales > AVG(current_sales) OVER (PARTITION BY product_name) THEN 'ABOVE AVERAGE'
        WHEN current_sales < AVG(current_sales) OVER (PARTITION BY product_name) THEN 'BELOW AVERAGE'
        ELSE 'AVERAGE'
    END AS avg_change
FROM yearly_product_sales
ORDER BY product_name, order_year;
```


### 7. Category Contribution to Total Sales
Identify which product categories drive the most revenue.

```sql
WITH category_sales AS (
    SELECT 
        category,
        SUM(sales_amount) AS total_sales
    FROM gold.fact_sales f
    LEFT JOIN gold.dim_products p
        ON p.product_key = f.product_key
    GROUP BY category
)
SELECT 
    category,
    total_sales,
    SUM(total_sales) OVER () AS overall_sales,
    CONCAT(
        ROUND(
            (CAST(total_sales AS FLOAT) / SUM(total_sales) OVER ()) * 100, 
        2),
        '%'
    ) AS percentage_of_total
FROM category_sales
ORDER BY total_sales DESC;
```
