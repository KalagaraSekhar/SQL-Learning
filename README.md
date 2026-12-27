# SQL Learning Journey 🚀

<div align="center">

![SQL](https://img.shields.io/badge/Language-SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Python](https://img.shields.io/badge/Language-Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Learning-PrepInsta-00C853?style=for-the-badge)

![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)
![Modules](https://img.shields.io/badge/Completed-11%2F11-blue?style=for-the-badge)
![Repository](https://img.shields.io/badge/Repository-SQL%20Roadmap-orange?style=for-the-badge)

</div>

---

> A comprehensive repository documenting my SQL and Database Management System learning journey through structured theoretical concepts, hands-on query practice, database operations, and practical Python database integration.

---

## 📌 About This Repository

This repository serves as a centralized collection of my SQL learning journey through the **PrepInsta SQL Roadmap**.

It contains organized module-wise notes, SQL queries, practical exercises, database concepts, and hands-on implementations covering relational database fundamentals, MySQL, and SQLite.

Throughout this journey, I have explored database creation and management, data manipulation, SQL querying, aggregate functions, advanced query techniques, database constraints, and Python database connectivity.

The primary objective is to strengthen my understanding of relational databases, develop efficient SQL problem-solving skills, and apply database concepts to real-world software engineering and data analytics applications.

---

## 🎯 Learning Objectives

- Build a strong foundation in Relational Database Management Systems (RDBMS).
- Understand relational database models, keys, and constraints.
- Master SQL syntax and database operations.
- Perform data retrieval, filtering, sorting, and aggregation.
- Develop problem-solving skills using SQL.
- Understand MySQL database creation and management.
- Work with SQLite databases and SQLite3.
- Perform CRUD operations on relational databases.
- Understand Python database connectivity.
- Practice SQL queries using structured datasets.
- Strengthen database concepts for technical interviews and placements.

---

# 📚 Course Roadmap

<details open>
<summary><b>Completed Modules (11/11)</b></summary>

| Module | Topics | Status |
|---|---|---|
| 01 | Relational Database Model | ✅ Completed |
| 02 | SQL Part 1 | ✅ Completed |
| 03 | SQL Part 2 | ✅ Completed |
| 04 | SQL Part 3 | ✅ Completed |
| 05 | SQL Part 4 | ✅ Completed |
| 06 | MySQL Introduction | ✅ Completed |
| 07 | MySQL Basics | ✅ Completed |
| 08 | MySQL Advanced Queries | ✅ Completed |
| 09 | MySQL More Advanced Queries | ✅ Completed |
| 10 | MySQL Creating and Modifying Databases | ✅ Completed |
| 11 | SQLite | ✅ Completed |

</details>

<badge color="success">11/11 Modules Completed</badge>

---

# 🧠 Topics Covered

## 1. Relational Database Model

- Introduction to DBMS
- Relational Database Model
- Codd's Rules
- Database Keys
- Super Key
- Candidate Key
- Primary Key
- Alternate Key
- Composite Key
- Foreign Key
- Unique Key
- Primary Key vs Candidate Key
- Relational Database Concepts
- Practice Problems

## 2. SQL Fundamentals

- Introduction to SQL
- SQL Syntax and Statements
- Data Definition Language (DDL)
- Data Manipulation Language (DML)
- Data Control Language (DCL)
- Transaction Control Language (TCL)
- CREATE DATABASE
- CREATE TABLE
- INSERT
- UPDATE
- DELETE
- ALTER TABLE
- DROP
- TRUNCATE

## 3. SQL Constraints and Data Types

**Constraints:**
- PRIMARY KEY
- FOREIGN KEY
- UNIQUE
- NOT NULL
- CHECK
- DEFAULT
- AUTO_INCREMENT

**Data Types:**
- INT
- VARCHAR
- CHAR
- DATE
- DECIMAL
- Numeric Data Types
- String Data Types

## 4. SQL Querying and Data Retrieval

- SELECT Statement
- DISTINCT
- FROM Clause
- WHERE Clause
- ORDER BY
- LIMIT
- Filtering Data
- Sorting Records
- Conditional Data Retrieval
- Pattern Matching
- LIKE Operator
- Wildcards (%) and (_)

## 5. Aggregate Functions and Data Analysis

- COUNT()
- SUM()
- AVG()
- MIN()
- MAX()
- GROUP BY
- HAVING
- Aggregate Data Analysis
- Group-Based Filtering
- Statistical Query Operations

## 6. Advanced SQL Querying

- Nested Queries
- Subqueries
- Query Optimization Concepts
- Multiple Conditions
- Complex Filtering
- Ranking-Based Queries
- Highest Salary
- Lowest Salary
- Nth Highest Salary
- Nth Lowest Salary
- Salary-Based SQL Problems

## 7. MySQL Database Management

- MySQL Introduction
- MySQL Installation and Configuration
- Database Creation
- Table Creation
- Database Modification
- INSERT Operations
- UPDATE Operations
- DELETE Operations
- ALTER TABLE
- DROP and TRUNCATE
- Database Constraints
- MySQL Data Types
- GRANT and REVOKE
- Database Permissions
- User Privilege Management

## 8. SQLite Database Management

- Introduction to SQLite
- SQLite Installation
- Working with SQLite
- Basic SQL Clauses
- SQLite Functions
- CRUD Operations
- SQLite3 Database Interaction
- Database Record Management
- IMDb Dataset Querying
- Practical SQL Problem Solving

## 9. Python Database Integration

- Python Database Connectivity
- Database Connector Concepts
- Establishing Database Connections
- Executing SQL Queries through Python
- Working with Query Results
- Python and Database Integration
- SQLite3 Library
- Database Operations using Python

---

# 💻 Practical SQL Examples

### SELECT and WHERE

```sql
SELECT *
FROM employees
WHERE salary > 50000;
```

### GROUP BY and HAVING

```sql
SELECT department_id, AVG(salary) AS average_salary
FROM employees
GROUP BY department_id
HAVING AVG(salary) > 50000;
```

### ORDER BY

```sql
SELECT employee_name, salary
FROM employees
ORDER BY salary DESC;
```

### INSERT

```sql
INSERT INTO employees
(employee_id, employee_name, salary)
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

### Nth Highest Salary

```sql
SELECT DISTINCT salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 2;
```

### Python SQLite3 Connectivity

```python
import sqlite3

connection = sqlite3.connect("company.db")
cursor = connection.cursor()

cursor.execute("SELECT * FROM employees")

records = cursor.fetchall()

for record in records:
    print(record)

connection.close()
```

---

# 🗂️ Repository Structure

```text
SQL-PrepInsta-Learning/
│
├── 01-Relational-Database-Model/
│
├── 02-SQL-Part-1/
│
├── 03-SQL-Part-2/
│
├── 04-SQL-Part-3/
│
├── 05-SQL-Part-4/
│
├── 06-MySQL-Introduction/
│
├── 07-MySQL-Basics/
│
├── 08-MySQL-Advanced-Queries/
│
├── 09-MySQL-More-Advanced-Queries/
│
├── 10-Creating-and-Modifying-Databases/
│
├── 11-SQLite/
│
└── README.md
```

---

# 🛠️ Technologies & Tools

| Technology | Application |
|---|---|
| SQL | Database querying and management |
| MySQL | Relational database management |
| SQLite | Lightweight relational database |
| Python | Database integration |
| SQLite3 | Python-based SQLite connectivity |
| PrepInsta | Structured SQL learning platform |
| Git & GitHub | Version control and documentation |

---

# 🎯 Repository Highlights

- Structured 11-module learning roadmap.
- Complete course progression from DBMS fundamentals to SQLite.
- Topic-wise SQL notes and practical examples.
- Hands-on database creation and modification.
- SQL query practice and problem-solving.
- MySQL and SQLite database exposure.
- Python database connectivity.
- IMDb dataset-based SQL exercises.
- Interview-oriented database concepts.
- Organized GitHub documentation for future reference.

---

# 📈 Learning Progress

<div align="center">

![Progress](https://img.shields.io/badge/Course_Completion-100%25-success?style=for-the-badge)

**Modules Completed: 11 / 11**

**Learning Status: Successfully Completed**

</div>

---

# 🚀 Future Learning Goals

With the foundational SQL roadmap completed, my next focus is to strengthen advanced database concepts and practical query-solving capabilities.

- Solve 300+ SQL practice questions.
- Master complex JOIN operations.
- Strengthen correlated and nested subqueries.
- Learn Common Table Expressions (CTEs).
- Explore Window Functions.
- Understand Views and Indexes.
- Learn Stored Procedures and Triggers.
- Master Transactions and ACID properties.
- Explore query execution plans and optimization.
- Build SQL-based data analytics projects.
- Practice real-world database design and optimization.
- Prepare for SQL and DBMS technical interviews.

---

# 📖 Learning Resources

- PrepInsta SQL Course
- [MySQL Official Documentation](https://dev.mysql.com/doc/)
- [SQLite Official Documentation](https://www.sqlite.org/docs.html)
- [Python SQLite3 Documentation](https://docs.python.org/3/library/sqlite3.html)
- SQL Practice Platforms
- Technical Interview Question Sets

---

## ⭐ Acknowledgements

Thanks to PrepInsta for providing a structured learning roadmap covering SQL, MySQL, and SQLite fundamentals.

---

<div align="center">

**11 Modules Completed | Stronger SQL Fundamentals | Continuous Learning**

*"Consistency in learning compounds into expertise."* 🚀

</div>
