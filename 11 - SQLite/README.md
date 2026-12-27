# SQLite – Database Management and Python Integration

<div align="center">

![Module](https://img.shields.io/badge/Module-11-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Completed-success?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-PrepInsta-green?style=for-the-badge)
![Language](https://img.shields.io/badge/Language-SQL%20%7C%20Python-orange?style=for-the-badge)
![Database](https://img.shields.io/badge/Database-SQLite-003B57?style=for-the-badge)

</div>

---

## 📖 Overview

This module focuses on **SQLite database fundamentals, database operations, SQL queries, and Python database integration**.

The module introduces SQLite, its installation, working environment, fundamental SQL clauses, built-in database functions, and CRUD (Create, Read, Update, Delete) operations.

It also covers Python database connectivity through connector-based lessons and practical SQL problem-solving using an IMDb dataset.

Through these topics, the module provides practical exposure to relational database operations, SQL query execution, database interaction, and working with structured datasets.

---

## 🎯 Learning Objectives

* Understand SQLite and its architecture.
* Learn the fundamentals of SQLite databases.
* Install and configure SQLite.
* Work with SQLite databases and tables.
* Understand basic SQL clauses.
* Explore SQLite built-in functions.
* Perform CRUD operations on database records.
* Understand Python database connectivity.
* Explore database connector concepts.
* Execute SQL queries on structured datasets.
* Solve practical database problems using IMDb data.
* Develop practical SQL and database management skills.

---

# 📚 Topics Covered

## SQLite

| Topic | Duration | Status |
| --- | --- | --- |
| Resource Set | 5 mins | ✅ |
| Introduction to SQLite | 8 mins | ✅ |
| Install SQLite | 12 mins | ✅ |
| Working with SQLite | 9 mins | ✅ |
| Basic SQL Clauses | 14 mins | ✅ |
| SQLite Functions | — | ✅ |
| CRUD Operations | 16 mins | ✅ |
| Python MySQL Connector Part 1 | 10 mins | ✅ |
| Python MySQL Connector Part 2 | 14 mins | ✅ |
| Python MySQL Connector Part 3 | 12 mins | ✅ |
| Python MySQL Connector Part 4 | 7 mins | ✅ |
| IMDb Questions with SQLite3 | — | ✅ |

**Total Items:** 14

**Total Duration:** 2 Hours 20 Minutes

---

## 🛠 Concepts Learned

### 1. Introduction to SQLite

| Concept | Status |
| --- | --- |
| Introduction to SQLite | ✅ |
| SQLite Database Fundamentals | ✅ |
| Understanding Relational Databases | ✅ |
| SQLite Features and Applications | ✅ |
| SQLite Database Environment | ✅ |

### 2. Installing SQLite

| Concept | Status |
| --- | --- |
| SQLite Installation | ✅ |
| Environment Setup | ✅ |
| SQLite Configuration | ✅ |
| Preparing the Database Environment | ✅ |

### 3. Working with SQLite

| Concept | Status |
| --- | --- |
| Working with SQLite Databases | ✅ |
| Database Interaction | ✅ |
| Creating and Managing Tables | ✅ |
| Executing SQL Statements | ✅ |
| Working with Database Records | ✅ |

### 4. Basic SQL Clauses

| Concept | Status |
| --- | --- |
| SELECT Clause | ✅ |
| FROM Clause | ✅ |
| WHERE Clause | ✅ |
| ORDER BY Clause | ✅ |
| GROUP BY Clause | ✅ |
| HAVING Clause | ✅ |
| LIMIT Clause | ✅ |

### 5. SQLite Functions

| Concept | Status |
| --- | --- |
| SQLite Built-in Functions | ✅ |
| Aggregate Functions | ✅ |
| String Functions | ✅ |
| Numeric Functions | ✅ |
| Date and Time Functions | ✅ |
| Function-based SQL Queries | ✅ |

### 6. CRUD Operations

| Concept | Status |
| --- | --- |
| Create Operations | ✅ |
| Read Operations | ✅ |
| Update Operations | ✅ |
| Delete Operations | ✅ |
| INSERT Statements | ✅ |
| SELECT Statements | ✅ |
| UPDATE Statements | ✅ |
| DELETE Statements | ✅ |
| Managing Database Records | ✅ |

### 7. Python Database Connector

| Concept | Status |
| --- | --- |
| Python Database Connectivity | ✅ |
| Database Connector Concepts | ✅ |
| Establishing Database Connections | ✅ |
| Executing SQL Queries through Python | ✅ |
| Database Interaction using Python | ✅ |
| Working with Query Results | ✅ |
| Python and Database Integration | ✅ |

### 8. IMDb Questions with SQLite3

| Concept | Status |
| --- | --- |
| IMDb Dataset Analysis | ✅ |
| SQLite3 Database Queries | ✅ |
| Retrieving Structured Data | ✅ |
| Filtering Dataset Records | ✅ |
| SQL-based Data Analysis | ✅ |
| Practical SQL Problem Solving | ✅ |

---

## 💻 SQL Commands Practiced

### SELECT

```sql
SELECT *
FROM employees;
```

### WHERE

```sql
SELECT *
FROM employees
WHERE salary > 50000;
```

### ORDER BY

```sql
SELECT *
FROM employees
ORDER BY salary DESC;
```

### GROUP BY

```sql
SELECT department_id, COUNT(*) AS employee_count
FROM employees
GROUP BY department_id;
```

### HAVING

```sql
SELECT department_id, AVG(salary) AS average_salary
FROM employees
GROUP BY department_id
HAVING AVG(salary) > 50000;
```

### INSERT

```sql
INSERT INTO employees (
    employee_id,
    employee_name,
    salary
)
VALUES (101, 'Sekhar', 50000);
```

### UPDATE

```sql
UPDATE employees
SET salary = 60000
WHERE employee_id = 101;
```

### DELETE

```sql
DELETE FROM employees
WHERE employee_id = 101;
```

### LIMIT

```sql
SELECT *
FROM employees
LIMIT 5;
```

---

## 🐍 Python Database Integration

Python provides database connectivity through database-specific libraries and connectors.

### Import SQLite3

```python
import sqlite3
```

### Establish Database Connection

```python
connection = sqlite3.connect("company.db")

cursor = connection.cursor()
```

### Execute SQL Queries

```python
cursor.execute("""
    CREATE TABLE IF NOT EXISTS employees (
        employee_id INTEGER PRIMARY KEY,
        employee_name TEXT,
        salary REAL
    )
""")
```

### Insert Records

```python
cursor.execute(
    "INSERT INTO employees VALUES (?, ?, ?)",
    (101, "Sekhar", 50000)
)

connection.commit()
```

### Retrieve Records

```python
cursor.execute("SELECT * FROM employees")

records = cursor.fetchall()

for record in records:
    print(record)
```

### Close Database Connection

```python
connection.close()
```

---

## 💡 Skills Gained

* SQLite Database Management
* SQL Query Writing
* Basic SQL Clauses
* SQLite Built-in Functions
* CRUD Operations
* Database Connectivity
* Python Database Integration
* SQLite3 Library
* SQL Query Execution
* Relational Database Concepts
* Structured Dataset Analysis
* IMDb Dataset Querying
* Practical SQL Problem Solving

---

## 🎯 Outcome

After completing this module, I have strengthened my understanding of **SQLite database management, SQL query execution, CRUD operations, and Python database integration**.

I gained practical exposure to creating and managing database records, retrieving structured information, applying SQL clauses and functions, and working with database queries through Python.

The IMDb dataset exercises also provide practical experience in applying SQL concepts to structured real-world data.

This module strengthens my database fundamentals and supports my learning in Python development, backend engineering, and data analytics.

---

## 🚀 Next Module

➡ **Next: Advanced SQL Practice and Database Problem Solving**
