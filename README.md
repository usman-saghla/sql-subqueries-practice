# SQL Subqueries Practice

This repository contains SQL practice scripts focused on **subqueries** in MySQL, built around the popular **Employees** sample database. It demonstrates how to use `IN`, `EXISTS`, nested selects, and `UNION` queries to solve real-world data problems.

---

## 📌 What’s Inside

- **Filter with Subqueries**  
  - Retrieve department managers hired within a date range using `IN`.  
  - Example:
    ```sql
    SELECT *
    FROM dept_manager
    WHERE emp_no IN (
        SELECT emp_no
        FROM employees
        WHERE hire_date BETWEEN '1990-01-01' AND '1995-01-01'
    );
    ```

- **Check Existence with EXISTS**  
  - Find employees who have held the title "Assistant Engineer".  
  - Example:
    ```sql
    SELECT *
    FROM employees e
    WHERE EXISTS (
        SELECT *
        FROM titles t
        WHERE t.emp_no = e.emp_no
          AND title = 'Assistant Engineer'
    );
    ```

- **Creating and Populating Custom Tables**  
  - Script to create a new table `emp_manager` and populate it using nested `SELECT` queries combined with `UNION`.  
  - Demonstrates assigning managers to employees based on conditions.  
  - Example snippet:
    ```sql
    CREATE TABLE emp_manager (
       emp_no INT NOT NULL,
       dept_no CHAR(4) NULL,
       manager_no INT NOT NULL
    );

    INSERT INTO emp_manager
    SELECT u.*
    FROM ( ... complex UNION subqueries ... ) AS u;
    ```

---

## 🎯 Learning Objectives

By studying and running these queries, you will learn:

- How to filter results using **subqueries inside `IN`**.
- How to use **`EXISTS`** to check conditions efficiently.
- How to combine **multiple nested queries with `UNION`**.
- How to build **custom tables from subquery results**.

---

## 🛠️ Prerequisites

- MySQL installed on your system.  
- The **Employees sample database** loaded (download from MySQL official docs).  

Run the script inside your MySQL shell or any SQL client (e.g., MySQL Workbench, DBeaver).

---

## 🚀 How to Use

1. Clone this repo:
   ```bash
   git clone https://github.com/your-username/sql-subqueries-practice.git
   cd sql-subqueries-practice
