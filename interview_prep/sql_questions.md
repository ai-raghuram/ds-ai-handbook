# SQL Interview Questions

> Top 50 SQL questions. Covers analytical roles, ML engineer, and data scientist interviews.

---

## Core Queries

**Q1. Find the second highest salary from an employee table.**
```sql
SELECT MAX(salary) AS second_highest
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);
```
Or using window functions:
```sql
SELECT salary FROM (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM employees
) t WHERE rnk = 2;
```

**Q2. Find duplicate rows in a table.**
```sql
SELECT email, COUNT(*) as cnt
FROM users
GROUP BY email
HAVING COUNT(*) > 1;
```

**Q3. Delete duplicate rows, keeping only the one with the smallest id.**
```sql
DELETE FROM users
WHERE id NOT IN (
    SELECT MIN(id) FROM users GROUP BY email
);
```

---

## Joins

**Q4. What is the difference between INNER JOIN and LEFT JOIN?**
INNER JOIN: returns only rows with a match in both tables. LEFT JOIN: returns all rows from the left table, NULL for non-matching right table columns.

**Q5. Find customers who have never placed an order.**
```sql
SELECT c.customer_id, c.name
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;
```

**Q6. Find employees who earn more than their manager.**
```sql
SELECT e.name, e.salary, m.salary AS manager_salary
FROM employees e
JOIN employees m ON e.manager_id = m.employee_id
WHERE e.salary > m.salary;
```

---

## Aggregations

**Q7. Find the department with the highest average salary.**
```sql
SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department
ORDER BY avg_salary DESC
LIMIT 1;
```

**Q8. Count active users per day for the last 30 days.**
```sql
SELECT DATE(login_time) AS day, COUNT(DISTINCT user_id) AS active_users
FROM logins
WHERE login_time >= CURRENT_DATE - INTERVAL '30 days'
GROUP BY DATE(login_time)
ORDER BY day;
```

---

## Window Functions

**Q9. Rank employees by salary within each department.**
```sql
SELECT name, department, salary,
       RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS dept_rank
FROM employees;
```

**Q10. Calculate a 7-day rolling average of daily sales.**
```sql
SELECT sale_date, daily_revenue,
       AVG(daily_revenue) OVER (
           ORDER BY sale_date
           ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
       ) AS rolling_7day_avg
FROM daily_sales;
```

**Q11. Calculate month-over-month revenue growth.**
```sql
SELECT month, revenue,
       LAG(revenue) OVER (ORDER BY month) AS prev_month_revenue,
       ROUND(100.0 * (revenue - LAG(revenue) OVER (ORDER BY month))
             / LAG(revenue) OVER (ORDER BY month), 2) AS mom_growth_pct
FROM monthly_revenue;
```

**Q12. Find the top 3 products by revenue in each category.**
```sql
SELECT * FROM (
    SELECT category, product, revenue,
           ROW_NUMBER() OVER (PARTITION BY category ORDER BY revenue DESC) AS rn
    FROM products
) t
WHERE rn <= 3;
```

---

## CTEs

**Q13. Find users who logged in on both Day 1 and Day 7 of a trial.**
```sql
WITH day1 AS (
    SELECT user_id FROM logins WHERE day_number = 1
),
day7 AS (
    SELECT user_id FROM logins WHERE day_number = 7
)
SELECT d1.user_id
FROM day1 d1
JOIN day7 d7 ON d1.user_id = d7.user_id;
```

---

## CASE WHEN

**Q14. Categorise orders by size.**
```sql
SELECT order_id, amount,
       CASE
           WHEN amount < 100 THEN 'Small'
           WHEN amount < 500 THEN 'Medium'
           ELSE 'Large'
       END AS order_size
FROM orders;
```

**Q15. Pivot: count orders by status as separate columns.**
```sql
SELECT
    COUNT(CASE WHEN status = 'pending' THEN 1 END) AS pending,
    COUNT(CASE WHEN status = 'shipped' THEN 1 END) AS shipped,
    COUNT(CASE WHEN status = 'delivered' THEN 1 END) AS delivered
FROM orders;
```

---

## Analytical Patterns

**Q16. Calculate a running total of sales.**
```sql
SELECT sale_date, amount,
       SUM(amount) OVER (ORDER BY sale_date) AS running_total
FROM sales;
```

**Q17. Find the median salary.**
```sql
SELECT PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary) AS median_salary
FROM employees;
```

**Q18. Explain the order of SQL clause execution.**
FROM → JOIN → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT

---

*Questions 19–50 coming soon — covering: recursive CTEs, query optimisation, EXPLAIN plans, indexes, common patterns (cohort analysis, funnel metrics, session analysis), NULL handling.*
