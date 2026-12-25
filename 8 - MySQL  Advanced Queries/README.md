# MySQL Advanced Queries

<div align="center">

![Module](https://img.shields.io/badge/Module-08-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Completed-success?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-PrepInsta-green?style=for-the-badge)
![Language](https://img.shields.io/badge/Language-SQL-orange?style=for-the-badge)
![Database](https://img.shields.io/badge/Database-MySQL-4479A1?style=for-the-badge)

</div>

---

## 📖 Overview

This module focuses on **advanced MySQL queries and data analysis techniques**, covering comparison operators, NULL handling, logical operators, aggregate functions, window functions, ranking operations, grouping, filtering grouped records, and SQL keyword execution order.

The module provides practical knowledge of SQL concepts such as `WHERE`, comparison operators, `IS NULL`, `AND`, `OR`, `NOT`, `COUNT()`, `SUM()`, `AVG()`, `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`, `GROUP BY`, and `HAVING`.

It builds the foundation for writing advanced SQL queries, performing data analysis, and handling complex database operations.

---

## 🎯 Learning Objectives

* Understand WHERE conditions and comparison operators.
* Learn how to handle NULL values in SQL.
* Apply logical operators to combine multiple conditions.
* Understand and implement aggregate functions.
* Explore window functions using ROW_NUMBER().
* Understand ranking operations using RANK() and DENSE_RANK().
* Group records using GROUP BY.
* Filter grouped results using HAVING.
* Understand the order of SQL query keywords.
* Develop advanced SQL querying and analytical skills.

---

# 📚 Topics Covered

## MySQL Advanced Queries

| Topic | Duration | Status |
| --- | --- | --- |
| Where, Comparison Operators, NULL | 13 mins | ✅ |
| Logical Operators | 22 mins | ✅ |
| Aggregate Function | 15 mins | ✅ |
| Window Function: Row Number | 19 mins | ✅ |
| Window Function: RANK & DENSERANK | 7 mins | ✅ |
| Group By & Having Clause | 24 mins | ✅ |
| Order of Keywords | 7 mins | ✅ |
| Earn While You Learn | 25 sec | ✅ |

**Total Lessons:** 8

**Total Duration:** 1 Hour 47 Minutes

---

## 🛠 Concepts Learned

### 1. WHERE, Comparison Operators & NULL

| Concept | Status |
| --- | --- |
| WHERE Clause | ✅ |
| Comparison Operators | ✅ |
| Equal to (=) | ✅ |
| Greater Than (>) | ✅ |
| Less Than (<) | ✅ |
| Greater Than or Equal To (>=) | ✅ |
| Less Than or Equal To (<=) | ✅ |
| Not Equal To (!= / <>) | ✅ |
| NULL Value Handling | ✅ |
| IS NULL and IS NOT NULL | ✅ |

### 2. Logical Operators

| Concept | Status |
| --- | --- |
| AND Operator | ✅ |
| OR Operator | ✅ |
| NOT Operator | ✅ |
| Combining Multiple Conditions | ✅ |
| Conditional Filtering | ✅ |

### 3. Aggregate Functions

| Concept | Status |
| --- | --- |
| COUNT() | ✅ |
| SUM() | ✅ |
| AVG() | ✅ |
| MIN() | ✅ |
| MAX() | ✅ |
| Aggregate Calculations | ✅ |

### 4. Window Function: ROW_NUMBER()

| Concept | Status |
| --- | --- |
| Window Functions | ✅ |
| ROW_NUMBER() | ✅ |
| OVER() Clause | ✅ |
| PARTITION BY | ✅ |
| ORDER BY within Window Functions | ✅ |
| Assigning Sequential Row Numbers | ✅ |

### 5. Window Functions: RANK & DENSE_RANK

| Concept | Status |
| --- | --- |
| RANK() | ✅ |
| DENSE_RANK() | ✅ |
| Ranking Records | ✅ |
| Handling Duplicate Values | ✅ |
| Understanding Ranking Differences | ✅ |

### 6. GROUP BY & HAVING Clause

| Concept | Status |
| --- | --- |
| GROUP BY Clause | ✅ |
| HAVING Clause | ✅ |
| Grouping Records | ✅ |
| Aggregate Functions with GROUP BY | ✅ |
| Filtering Grouped Results | ✅ |
| WHERE vs HAVING | ✅ |

### 7. Order of Keywords

| Concept | Status |
| --- | --- |
| SQL Query Structure | ✅ |
| Order of SQL Clauses | ✅ |
| Understanding Query Execution Order | ✅ |
| Writing Structured SQL Queries | ✅ |

---

## 💻 SQL Commands Practiced

### WHERE & Comparison Operators

```sql
SELECT *
FROM employees
WHERE salary > 50000;
```

```sql
SELECT *
FROM employees
WHERE department_id IS NULL;
```

### Logical Operators

```sql
SELECT *
FROM employees
WHERE salary > 30000
AND department_id = 10;
```

```sql
SELECT *
FROM employees
WHERE department_id = 10
OR department_id = 20;
```

### Aggregate Functions

```sql
SELECT
    COUNT(*) AS total_employees,
    SUM(salary) AS total_salary,
    AVG(salary) AS average_salary,
    MIN(salary) AS minimum_salary,
    MAX(salary) AS maximum_salary
FROM employees;
```

### ROW_NUMBER()

```sql
SELECT
    employee_id,
    employee_name,
    salary,
    ROW_NUMBER() OVER (
        ORDER BY salary DESC
    ) AS row_num
FROM employees;
```

### RANK() & DENSE_RANK()

```sql
SELECT
    employee_name,
    salary,
    RANK() OVER (
        ORDER BY salary DESC
    ) AS rank_value,
    DENSE_RANK() OVER (
        ORDER BY salary DESC
    ) AS dense_rank_value
FROM employees;
```

### GROUP BY & HAVING

```sql
SELECT
    department_id,
    COUNT(*) AS total_employees
FROM employees
GROUP BY department_id;
```

```sql
SELECT
    department_id,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department_id
HAVING AVG(salary) > 40000;
```

---

## 💡 Skills Gained

* Advanced MySQL Queries
* SQL Comparison Operators
* NULL Value Handling
* Logical Operators
* Aggregate Functions
* Window Functions
* ROW_NUMBER()
* RANK() and DENSE_RANK()
* GROUP BY and HAVING
* SQL Query Execution Order
* Data Aggregation and Analysis
* Advanced SQL Problem Solving

---

## 🎯 Outcome

After completing this module, I have gained practical knowledge of **advanced MySQL querying and analytical operations**.

I can filter records using comparison and logical operators, handle NULL values, perform aggregate calculations, assign row numbers, rank records, group data, and filter aggregated results.

This module strengthens my ability to write complex SQL queries and prepares me for advanced database operations, analytical problem-solving, and data-driven applications.

---

## 🚀 Next Module

➡ **Next: MySQL More Advanced Queries**
