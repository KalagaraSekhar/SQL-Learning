# MySQL More Advanced Queries

<div align="center">

![Module](https://img.shields.io/badge/Module-09-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Completed-success?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-PrepInsta-green?style=for-the-badge)
![Language](https://img.shields.io/badge/Language-SQL-orange?style=for-the-badge)
![Database](https://img.shields.io/badge/Database-MySQL-4479A1?style=for-the-badge)

</div>

---

## 📖 Overview

This module focuses on **advanced relational database querying using SQL joins and subqueries**, covering different types of joins used to retrieve and combine related information from multiple tables.

The module explores concepts such as `INNER JOIN`, `NATURAL JOIN`, `LEFT JOIN`, `RIGHT JOIN`, `FULL OUTER JOIN`, and Subqueries.

It provides practical knowledge of retrieving related records, combining information from multiple tables, and writing complex SQL queries using relational database operations.

---

## 🎯 Learning Objectives

* Understand the fundamentals of SQL joins.
* Learn how to combine records from multiple tables.
* Understand INNER JOIN operations.
* Explore NATURAL JOIN.
* Retrieve matching and non-matching records using LEFT JOIN.
* Understand RIGHT OUTER JOIN.
* Explore FULL OUTER JOIN concepts.
* Understand subqueries and nested SQL statements.
* Develop skills for writing complex multi-table SQL queries.
* Improve relational database querying and problem-solving abilities.

---

# 📚 Topics Covered

## MySQL More Advanced Queries

| Topic | Duration | Status |
| --- | --- | --- |
| Joins and Inner Join | 11 mins | ✅ |
| Natural Join | 7 mins | ✅ |
| Left Outer Join | 7 mins | ✅ |
| Right Outer Join | 5 mins | ✅ |
| Full Outer Join | 6 mins | ✅ |
| Subqueries | Not visible | ✅ |
| Additional Lesson | Not visible | ✅ |

**Total Lessons:** 7

**Total Duration:** 52 Minutes

---

## 🛠 Concepts Learned

### 1. Joins and INNER JOIN

| Concept | Status |
| --- | --- |
| Introduction to SQL Joins | ✅ |
| INNER JOIN | ✅ |
| Matching Records | ✅ |
| Joining Multiple Tables | ✅ |
| ON Condition | ✅ |
| Table Relationships | ✅ |

### 2. NATURAL JOIN

| Concept | Status |
| --- | --- |
| NATURAL JOIN | ✅ |
| Common Column Matching | ✅ |
| Combining Related Tables | ✅ |
| Automatic Join Conditions | ✅ |

### 3. LEFT OUTER JOIN

| Concept | Status |
| --- | --- |
| LEFT JOIN | ✅ |
| LEFT OUTER JOIN | ✅ |
| Matching Records | ✅ |
| Non-Matching Left Table Records | ✅ |
| NULL Values in Joined Results | ✅ |

### 4. RIGHT OUTER JOIN

| Concept | Status |
| --- | --- |
| RIGHT JOIN | ✅ |
| RIGHT OUTER JOIN | ✅ |
| Matching Records | ✅ |
| Non-Matching Right Table Records | ✅ |
| NULL Values in Joined Results | ✅ |

### 5. FULL OUTER JOIN

| Concept | Status |
| --- | --- |
| FULL OUTER JOIN | ✅ |
| Matching Records from Both Tables | ✅ |
| Non-Matching Records | ✅ |
| Understanding Full Join Results | ✅ |

### 6. Subqueries

| Concept | Status |
| --- | --- |
| Subqueries | ✅ |
| Nested SQL Queries | ✅ |
| Inner and Outer Queries | ✅ |
| Subquery-Based Filtering | ✅ |
| Using Subqueries in SQL | ✅ |

---

## 💻 SQL Commands Practiced

### INNER JOIN

```sql
SELECT
    employees.employee_name,
    departments.department_name
FROM employees
INNER JOIN departments
ON employees.department_id = departments.department_id;
```

### NATURAL JOIN

```sql
SELECT *
FROM employees
NATURAL JOIN departments;
```

### LEFT OUTER JOIN

```sql
SELECT
    employees.employee_name,
    departments.department_name
FROM employees
LEFT JOIN departments
ON employees.department_id = departments.department_id;
```

### RIGHT OUTER JOIN

```sql
SELECT
    employees.employee_name,
    departments.department_name
FROM employees
RIGHT JOIN departments
ON employees.department_id = departments.department_id;
```

### FULL OUTER JOIN

```sql
SELECT *
FROM employees
LEFT JOIN departments
ON employees.department_id = departments.department_id

UNION

SELECT *
FROM employees
RIGHT JOIN departments
ON employees.department_id = departments.department_id;
```

### Subqueries

```sql
SELECT *
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);
```

---

## 💡 Skills Gained

* Advanced SQL Joins
* INNER JOIN
* NATURAL JOIN
* LEFT OUTER JOIN
* RIGHT OUTER JOIN
* FULL OUTER JOIN Concepts
* Subqueries
* Nested SQL Queries
* Multi-Table Data Retrieval
* Relational Database Operations
* Complex SQL Query Writing
* Database Problem Solving

---

## 🎯 Outcome

After completing this module, I have gained practical knowledge of **advanced SQL joins and subqueries**.

I can combine related information from multiple tables, retrieve matching and non-matching records, understand different join operations, and use nested queries to solve complex database problems.

This module strengthens my understanding of relational databases and prepares me for real-world SQL challenges involving multiple tables, relationships, and complex data retrieval.

---

## 🚀 Next Module

➡ **Next: MySQL Creating and Modifying Databases**
