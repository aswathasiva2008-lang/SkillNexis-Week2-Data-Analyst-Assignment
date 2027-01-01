# SkillNexis Week 2 – Data Analyst Assignment

## Task 1: SQL for Data Analysis

### 1. Retrieve All Records
```sql
SELECT * FROM customers;
```

### 2. Filter Records
```sql
SELECT * FROM customers
WHERE city = 'Chennai';
```

### 3. Sort Records
```sql
SELECT * FROM customers
ORDER BY customer_name ASC;
```

### 4. Group and Count Records
```sql
SELECT city, COUNT(*) AS total_customers
FROM customers
GROUP BY city;
```

### 5. Calculate Total and Average
```sql
SELECT SUM(amount) AS total_sales,
       AVG(amount) AS average_sales
FROM orders;
```

### 6. Join Two Tables
```sql
SELECT customers.customer_name, orders.amount
FROM customers
JOIN orders
ON customers.customer_id = orders.customer_id;
```

### 7. CASE Statement
```sql
SELECT customer_name,
CASE
    WHEN age >= 18 THEN 'Adult'
    ELSE 'Minor'
END AS age_category
FROM customers;
```

## Task 2: Python for Data Analysis

### 1. Import Libraries
```python
import pandas as pd
import numpy as np
```

### 2. Read a CSV File
```python
df = pd.read_csv("data.csv")
print(df.head())
```

### 3. Find Missing Values
```python
print(df.isnull().sum())
```

### 4. Remove Duplicate Records
```python
df = df.drop_duplicates()
print(df)
```

### 5. Handle Missing Values
```python
df = df.fillna(0)
print(df)
```

### 6. Category-wise Revenue
```python
result = df.groupby("Category")["Revenue"].sum()
print(result)
```

### 7. Sort Data
```python
sorted_data = df.sort_values(
    by="Revenue",
    ascending=False
)
print(sorted_data)
```

### 8. Correlation Matrix
```python
print(df.corr(numeric_only=True))
```

## Conclusion
Through this assignment, I practised SQL queries and Python Pandas operations for data analysis. I learned how to retrieve, filter, group, clean, sort, and analyze data.

## Submitted By
**Name:** Aswatha S.  
**Program:** SkillNexis Data Analyst Internship  
**Week:** 2

---
**Note:** These are example solutions using assumed table and column names. Verify them against the official Week 2 questions and dataset before submitting.
