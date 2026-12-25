# MySQL Creating and Modifying Databases

<div align="center">

![Module](https://img.shields.io/badge/Module-10-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Completed-success?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-PrepInsta-green?style=for-the-badge)
![Language](https://img.shields.io/badge/Language-SQL-orange?style=for-the-badge)
![Database](https://img.shields.io/badge/Database-MySQL-4479A1?style=for-the-badge)

</div>

---

## 📖 Overview

This module focuses on **MySQL database creation, modification, and management operations**, covering Data Manipulation Language (DML), Data Definition Language (DDL), and Data Control Language (DCL).

The module explores SQL commands such as `INSERT`, `UPDATE`, `DELETE`, `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `GRANT`, and `REVOKE`.

It provides practical knowledge of inserting, updating, and deleting records, defining database structures, modifying tables, understanding constraints and data types, and managing database access permissions.

This module builds a strong foundation for managing relational databases and performing essential database administration operations.

---

## 🎯 Learning Objectives

* Understand Data Manipulation Language (DML).
* Insert records into database tables.
* Modify existing records using UPDATE.
* Delete records using DELETE.
* Understand MySQL data types.
* Explore different database constraints.
* Create databases and tables using CREATE.
* Modify existing database structures using ALTER.
* Understand DROP and TRUNCATE operations.
* Compare DELETE, DROP, and TRUNCATE.
* Manage database permissions using GRANT and REVOKE.
* Develop practical database management skills.

---

# 📚 Topics Covered

## MySQL Creating and Modifying Databases

| Topic | Duration | Status |
| --- | --- | --- |
| DML Insert | 13 mins | ✅ |
| DML Update | 7 mins | ✅ |
| DML Delete | 5 mins | ✅ |
| DDL: Data Types | 6 mins | ✅ |
| DDL: Constraints | 10 mins | ✅ |
| DDL: Create | 9 mins | ✅ |
| DDL: Alter | 10 mins | ✅ |
| DDL: Drop & Truncate | 10 mins | ✅ |
| Comparison: Delete, Drop and Truncate | 10 mins | ✅ |
| DCL: Grant & Revoke | 11 mins | ✅ |

**Total Lessons:** 10

**Total Duration:** 1 Hour 31 Minutes

---

## 🛠 Concepts Learned

### 1. DML: INSERT

| Concept | Status |
| --- | --- |
| INSERT Statement | ✅ |
| Inserting Single Records | ✅ |
| Inserting Multiple Records | ✅ |
| Specifying Column Names | ✅ |
| Adding Data to Tables | ✅ |

### 2. DML: UPDATE

| Concept | Status |
| --- | --- |
| UPDATE Statement | ✅ |
| Modifying Existing Records | ✅ |
| SET Clause | ✅ |
| WHERE Condition with UPDATE | ✅ |
| Updating Specific Columns | ✅ |

### 3. DML: DELETE

| Concept | Status |
| --- | --- |
| DELETE Statement | ✅ |
| Deleting Table Records | ✅ |
| WHERE Condition with DELETE | ✅ |
| Removing Specific Records | ✅ |

### 4. DDL: Data Types

| Concept | Status |
| --- | --- |
| MySQL Data Types | ✅ |
| INT | ✅ |
| VARCHAR | ✅ |
| CHAR | ✅ |
| DATE | ✅ |
| DECIMAL | ✅ |
| Numeric and String Data Types | ✅ |

### 5. DDL: Constraints

| Concept | Status |
| --- | --- |
| Database Constraints | ✅ |
| PRIMARY KEY | ✅ |
| FOREIGN KEY | ✅ |
| NOT NULL | ✅ |
| UNIQUE | ✅ |
| DEFAULT | ✅ |
| CHECK | ✅ |
| Data Integrity | ✅ |

### 6. DDL: CREATE

| Concept | Status |
| --- | --- |
| CREATE DATABASE | ✅ |
| CREATE TABLE | ✅ |
| Defining Table Structures | ✅ |
| Specifying Columns and Data Types | ✅ |
| Applying Constraints | ✅ |

### 7. DDL: ALTER

| Concept | Status |
| --- | --- |
| ALTER TABLE | ✅ |
| Adding Columns | ✅ |
| Modifying Columns | ✅ |
| Renaming Columns | ✅ |
| Dropping Columns | ✅ |
| Modifying Table Structures | ✅ |

### 8. DDL: DROP & TRUNCATE

| Concept | Status |
| --- | --- |
| DROP Statement | ✅ |
| TRUNCATE Statement | ✅ |
| Removing Database Objects | ✅ |
| Removing All Table Records | ✅ |
| Understanding Structural Changes | ✅ |

### 9. Comparison: DELETE, DROP and TRUNCATE

| Concept | Status |
| --- | --- |
| DELETE vs DROP | ✅ |
| DELETE vs TRUNCATE | ✅ |
| DROP vs TRUNCATE | ✅ |
| Differences Between DML and DDL | ✅ |
| Understanding Data and Table Removal | ✅ |

### 10. DCL: GRANT & REVOKE

| Concept | Status |
| --- | --- |
| Data Control Language | ✅ |
| GRANT Statement | ✅ |
| REVOKE Statement | ✅ |
| Database Permissions | ✅ |
| User Privilege Management | ✅ |

---

## 💻 SQL Commands Practiced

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

### CREATE DATABASE & TABLE

```sql
CREATE DATABASE company_db;

USE company_db;
```

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(100) NOT NULL,
    salary DECIMAL(10,2),
    department_id INT
);
```

### ALTER TABLE

```sql
ALTER TABLE employees
ADD email VARCHAR(100);
```

```sql
ALTER TABLE employees
MODIFY employee_name VARCHAR(150);
```

### DROP & TRUNCATE

```sql
TRUNCATE TABLE employees;
```

```sql
DROP TABLE employees;
```

### GRANT & REVOKE

```sql
GRANT SELECT, INSERT
ON company_db.*
TO 'user1'@'localhost';
```

```sql
REVOKE INSERT
ON company_db.*
FROM 'user1'@'localhost';
```

---

## 💡 Skills Gained

* MySQL Database Management
* Data Manipulation Language (DML)
* Data Definition Language (DDL)
* Data Control Language (DCL)
* INSERT, UPDATE and DELETE
* MySQL Data Types
* Database Constraints
* CREATE and ALTER Operations
* DROP and TRUNCATE Operations
* SQL Command Comparisons
* GRANT and REVOKE
* Database Structure Management
* Database Access Control
* Relational Database Administration

---

## 🎯 Outcome

After completing this module, I have gained practical knowledge of **MySQL database creation, modification, and management operations**.

I can insert, update, and delete records, define database structures, apply constraints, modify existing tables, understand the differences between DELETE, DROP, and TRUNCATE, and manage database permissions.

This module strengthens my database management skills and provides practical knowledge required for working with relational databases and backend application development.

---

## 🚀 Next Module

➡ **Next: Advanced MySQL Practice and SQL Problem Solving**
