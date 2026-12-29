# SQL Complete Notes — Beginner to 4 Years Experience

> **Database focus:** Microsoft SQL Server / T-SQL  
> **Purpose:** Fundamentals, practical SQL commands, query writing, performance, stored procedures, and interview preparation.  
> **How to use:** Read the preserved notes first, then practise each practical section in SQL Server Management Studio (SSMS).

---

## Table of Contents

### Original notes
- [SQL & RDBMS Overview](#sql--rdbms-overview)
- [SQL Statement Categories](#sql-statement-categories)
- [DDL, DML, DQL, DCL & TCL](#ddl-dml-dql-dcl--tcl)
- [Creating Tables & Inserting Values](#creating-tables--inserting-values)

### Additional learning material
1. [SQL Server setup and practice database](#1-sql-server-setup-and-practice-database)
2. [Data types and NULL](#2-data-types-and-null)
3. [SELECT, aliases, DISTINCT and TOP](#3-select-aliases-distinct-and-top)
4. [WHERE, operators and filtering](#4-where-operators-and-filtering)
5. [ORDER BY and pagination](#5-order-by-and-pagination)
6. [SQL clauses and logical execution order](#6-sql-clauses-and-logical-execution-order)
7. [Aggregate functions, GROUP BY and HAVING](#7-aggregate-functions-group-by-and-having)
8. [Joins](#8-joins)
9. [Subqueries and correlated subqueries](#9-subqueries-and-correlated-subqueries)
10. [CTEs and recursive CTEs](#10-ctes-and-recursive-ctes)
11. [Set operators](#11-set-operators)
12. [CASE expressions](#12-case-expressions)
13. [Window functions](#13-window-functions)
14. [String, date, conversion and mathematical functions](#14-string-date-conversion-and-mathematical-functions)
15. [INSERT, UPDATE, DELETE and MERGE](#15-insert-update-delete-and-merge)
16. [Constraints, keys and identity](#16-constraints-keys-and-identity)
17. [Views](#17-views)
18. [Stored procedures and parameters](#18-stored-procedures-and-parameters)
19. [User-defined functions](#19-user-defined-functions)
20. [Temporary tables, table variables and CTEs](#20-temporary-tables-table-variables-and-ctes)
21. [Indexes and query performance](#21-indexes-and-query-performance)
22. [Transactions, ACID and locking](#22-transactions-acid-and-locking)
23. [Triggers](#23-triggers)
24. [Dynamic SQL](#24-dynamic-sql)
25. [Error handling](#25-error-handling)
26. [Importing, exporting and ETL-related SQL](#26-importing-exporting-and-etl-related-sql)
27. [Practical interview query set](#27-practical-interview-query-set)
28. [Four-year experience interview questions and answers](#28-four-year-experience-interview-questions-and-answers)
29. [SQL performance tuning checklist](#29-sql-performance-tuning-checklist)
30. [Common SQL mistakes](#30-common-sql-mistakes)
31. [Practice assignments](#31-practice-assignments)
32. [Quick revision sheet](#32-quick-revision-sheet)

---

# Original Notes

> The following section preserves the material supplied in the request. Additional explanations and examples are placed in later sections.

## SQL & RDBMS Overview
- **SQL (Structured Query Language):** Used to communicate with and query a relational database.
- **RDBMS (Relational Database Management System):** Software that stores and manages data in the form of related tables.

## SQL Statement Categories
1. **DDL** — Data Definition Language
2. **DML** — Data Manipulation Language
3. **DQL** — Data Query Language
4. **DCL** — Data Control Language
5. **TCL** — Transaction Control Language

## DDL, DML, DQL, DCL & TCL

| Category | Purpose | Common Commands | Notes |
| :--- | :--- | :--- | :--- |
| **DDL** | Deals with table structure | `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME` | Rollback depends on the database (e.g., if executing inside a transaction block such as `BEGIN TRANSACTION` where supported). |
| **DML** | Deals with table data | `INSERT`, `UPDATE`, `DELETE` | Rollback is generally possible. |
| **DQL** | Fetches table details | `SELECT` | Retrieves rows/columns. |
| **DCL** | Access/permission control | `GRANT`, `REVOKE` | Controls privileges. |
| **TCL** | Transaction control | `COMMIT`, `ROLLBACK` | Manages transaction boundaries. |

### Creating Tables & Inserting Values

```sql
CREATE TABLE table_Name (col datatype, ...);
CREATE TABLE Emp (Empid INT, dept VARCHAR(10));

INSERT INTO table_Name VALUES (data);
INSERT INTO table_Name (Empid, dept) VALUES (101, 'HR');
INSERT INTO table_Name (Empid) VALUES (102); -- dept populates as NULL
```

---

# Additional Learning Material

# 1. SQL Server Setup and Practice Database

Use SSMS to connect to your SQL Server instance. Open **New Query**, select the database, paste a script, and execute it with **F5**.

The following practice database is intentionally small and uses familiar employee and department examples.

```sql
-- Create a practice database (run once)
CREATE DATABASE SQLPractice;
GO

USE SQLPractice;
GO

CREATE TABLE dbo.Departments
(
    DepartmentID INT PRIMARY KEY,
    DepartmentName VARCHAR(50) NOT NULL
);

CREATE TABLE dbo.Employees
(
    EmployeeID INT IDENTITY(1,1) PRIMARY KEY,
    EmployeeName VARCHAR(100) NOT NULL,
    DepartmentID INT NULL,
    ManagerID INT NULL,
    Salary DECIMAL(12,2) NOT NULL,
    JoiningDate DATE NOT NULL,
    City VARCHAR(50) NULL,
    Email VARCHAR(150) NULL,
    IsActive BIT NOT NULL DEFAULT (1),
    CONSTRAINT FK_Employees_Departments
        FOREIGN KEY (DepartmentID)
        REFERENCES dbo.Departments(DepartmentID)
);

INSERT INTO dbo.Departments (DepartmentID, DepartmentName)
VALUES
(10, 'IT'),
(20, 'HR'),
(30, 'Finance'),
(40, 'Operations');

INSERT INTO dbo.Employees
(EmployeeName, DepartmentID, ManagerID, Salary, JoiningDate, City, Email, IsActive)
VALUES
('Amit', 10, NULL, 80000, '2021-01-15', 'Pune', 'amit@example.com', 1),
('Neha', 10, 1, 60000, '2022-03-10', 'Mumbai', 'neha@example.com', 1),
('Rahul', 20, NULL, 55000, '2020-07-20', 'Pune', 'rahul@example.com', 1),
('Priya', 30, NULL, 90000, '2019-11-05', 'Bengaluru', 'priya@example.com', 1),
('Karan', 10, 1, 60000, '2023-02-01', 'Pune', NULL, 1),
('Sneha', 40, NULL, 45000, '2024-01-12', 'Nashik', 'sneha@example.com', 1),
('Vikas', NULL, NULL, 40000, '2024-05-01', 'Pune', 'vikas@example.com', 0),
('Meera', 30, 4, 70000, '2022-08-18', 'Mumbai', 'meera@example.com', 1);

-- Verify the data
SELECT * FROM dbo.Departments;
SELECT * FROM dbo.Employees;
```

**What this teaches:**
- `IDENTITY(1,1)` generates EmployeeID values automatically, starting at 1 and increasing by 1.
- A primary key uniquely identifies a row and cannot be NULL.
- A foreign key enforces a relationship with a referenced table.
- `DECIMAL(12,2)` stores salary with two decimal places.
- `BIT` is commonly used for Boolean-like values in SQL Server.
- `DEFAULT (1)` supplies a value when an insert omits `IsActive`.

---

# 2. Data Types and NULL

Common SQL Server data types:

| Type | Use | Example |
|---|---|---|
| `INT`, `BIGINT` | Whole numbers | Employee ID |
| `DECIMAL(p,s)` | Exact decimal values | Salary, amount |
| `FLOAT` | Approximate floating-point values | Scientific measurements |
| `CHAR(n)` | Fixed-length text | Country code |
| `VARCHAR(n)` | Variable-length non-Unicode text | Name |
| `NCHAR`, `NVARCHAR` | Unicode text | Multilingual names |
| `DATE` | Date only | Joining date |
| `TIME` | Time only | Shift start |
| `DATETIME2` | Date and time, higher precision | Audit timestamp |
| `BIT` | 0, 1 or NULL | Active flag |
| `UNIQUEIDENTIFIER` | GUID | Distributed identifier |

### NULL is not zero or an empty string

`NULL` means the value is unknown, missing, or not applicable. Comparisons with NULL require `IS NULL` or `IS NOT NULL`.

```sql
SELECT *
FROM dbo.Employees
WHERE Email IS NULL;

SELECT *
FROM dbo.Employees
WHERE Email IS NOT NULL;

-- ISNULL replaces NULL with a chosen value in SQL Server
SELECT EmployeeName, ISNULL(City, 'Unknown') AS City
FROM dbo.Employees;

-- COALESCE returns the first non-NULL expression
SELECT EmployeeName,
       COALESCE(Email, City, 'No contact information') AS ContactInfo
FROM dbo.Employees;
```

**Interview point:** `COUNT(*)` counts rows. `COUNT(column)` counts only non-NULL values in that column.

---

# 3. SELECT, Aliases, DISTINCT and TOP

```sql
-- Select all columns (avoid this in production when only a few are needed)
SELECT *
FROM dbo.Employees;

-- Select specific columns
SELECT EmployeeID, EmployeeName, Salary
FROM dbo.Employees;

-- Alias changes the output column heading
SELECT EmployeeName AS Name,
       Salary AS MonthlySalary
FROM dbo.Employees;

-- DISTINCT returns unique combinations of selected columns
SELECT DISTINCT City
FROM dbo.Employees;

-- TOP returns a specified number of rows
SELECT TOP (3) EmployeeName, Salary
FROM dbo.Employees
ORDER BY Salary DESC;

-- TOP with ties includes rows tied at the boundary
SELECT TOP (2) WITH TIES EmployeeName, Salary
FROM dbo.Employees
ORDER BY Salary DESC;
```

**Important:** `TOP` without `ORDER BY` does not guarantee which rows are returned.

---

# 4. WHERE, Operators and Filtering

```sql
-- Comparison operators: =, <>, >, <, >=, <=
SELECT *
FROM dbo.Employees
WHERE Salary >= 60000;

-- AND: both conditions must be true
SELECT *
FROM dbo.Employees
WHERE DepartmentID = 10
  AND Salary >= 60000;

-- OR: at least one condition must be true
SELECT *
FROM dbo.Employees
WHERE City = 'Pune'
   OR City = 'Mumbai';

-- BETWEEN includes both endpoints
SELECT *
FROM dbo.Employees
WHERE Salary BETWEEN 50000 AND 80000;

-- IN checks membership in a list
SELECT *
FROM dbo.Employees
WHERE DepartmentID IN (10, 30);

-- LIKE pattern matching
SELECT *
FROM dbo.Employees
WHERE EmployeeName LIKE 'A%'; -- starts with A

SELECT *
FROM dbo.Employees
WHERE EmployeeName LIKE '%a'; -- ends with a

SELECT *
FROM dbo.Employees
WHERE EmployeeName LIKE '%ee%'; -- contains ee

-- NOT reverses a condition
SELECT *
FROM dbo.Employees
WHERE DepartmentID NOT IN (10, 20);
```

### LIKE wildcards in SQL Server

| Pattern | Meaning |
|---|---|
| `%` | Zero or more characters |
| `_` | Exactly one character |
| `[abc]` | One character from the set |
| `[a-z]` | One character in the range |
| `[^abc]` | One character not in the set |

**NULL caution:** `DepartmentID NOT IN (10, 20)` does not include NULL department IDs. Add `OR DepartmentID IS NULL` if those rows should be included.

---

# 5. ORDER BY and Pagination

```sql
-- Ascending order is the default
SELECT EmployeeName, Salary
FROM dbo.Employees
ORDER BY Salary ASC;

-- Descending order
SELECT EmployeeName, Salary
FROM dbo.Employees
ORDER BY Salary DESC;

-- Multiple sort columns
SELECT EmployeeName, DepartmentID, Salary
FROM dbo.Employees
ORDER BY DepartmentID ASC, Salary DESC;

-- SQL Server pagination
SELECT EmployeeID, EmployeeName, Salary
FROM dbo.Employees
ORDER BY EmployeeID
OFFSET 0 ROWS FETCH NEXT 5 ROWS ONLY;

-- Next page
SELECT EmployeeID, EmployeeName, Salary
FROM dbo.Employees
ORDER BY EmployeeID
OFFSET 5 ROWS FETCH NEXT 5 ROWS ONLY;
```

For stable pagination, use an `ORDER BY` that uniquely orders rows, often by including the primary key.

---

# 6. SQL Clauses and Logical Execution Order

A useful simplified logical order for a SELECT query is:

1. `FROM` and `JOIN`
2. `ON`
3. `WHERE`
4. `GROUP BY`
5. `HAVING`
6. `SELECT`
7. `DISTINCT`
8. `ORDER BY`
9. `TOP` / `OFFSET-FETCH` (presentation stage; exact processing can vary by query plan)

Example:

```sql
SELECT DepartmentID,
       AVG(Salary) AS AverageSalary
FROM dbo.Employees
WHERE IsActive = 1
GROUP BY DepartmentID
HAVING AVG(Salary) > 50000
ORDER BY AverageSalary DESC;
```

**Why this matters:** A SELECT alias is generally not available to `WHERE` because `WHERE` is logically evaluated before `SELECT`. The alias can be used in `ORDER BY`.

---

# 7. Aggregate Functions, GROUP BY and HAVING

Common aggregate functions:

- `COUNT()` — count rows or non-NULL values.
- `SUM()` — total.
- `AVG()` — average of non-NULL values.
- `MIN()` — smallest value.
- `MAX()` — largest value.

```sql
-- Total employees
SELECT COUNT(*) AS TotalEmployees
FROM dbo.Employees;

-- Count employees with a non-NULL email
SELECT COUNT(Email) AS EmployeesWithEmail
FROM dbo.Employees;

-- Department-level summary
SELECT DepartmentID,
       COUNT(*) AS EmployeeCount,
       SUM(Salary) AS TotalSalary,
       AVG(Salary) AS AverageSalary,
       MIN(Salary) AS MinimumSalary,
       MAX(Salary) AS MaximumSalary
FROM dbo.Employees
GROUP BY DepartmentID;

-- Filter groups after aggregation
SELECT DepartmentID, AVG(Salary) AS AverageSalary
FROM dbo.Employees
GROUP BY DepartmentID
HAVING AVG(Salary) > 60000;
```

### WHERE vs HAVING

| WHERE | HAVING |
|---|---|
| Filters individual rows before grouping | Filters groups after grouping |
| Normally used without aggregate conditions | Commonly used with aggregate conditions |
| Can reduce rows entering aggregation | Filters grouped results |

**Rule:** Every selected column that is not aggregated generally needs to be included in `GROUP BY`.

---

# 8. Joins

Joins combine rows from tables using a related column.

Assume `Employees.DepartmentID` relates to `Departments.DepartmentID`.

### INNER JOIN

Returns only matching rows.

```sql
SELECT e.EmployeeName, d.DepartmentName
FROM dbo.Employees AS e
INNER JOIN dbo.Departments AS d
    ON e.DepartmentID = d.DepartmentID;
```

### LEFT JOIN

Returns all rows from the left table and matching rows from the right table. Unmatched right-side columns are NULL.

```sql
SELECT e.EmployeeName, d.DepartmentName
FROM dbo.Employees AS e
LEFT JOIN dbo.Departments AS d
    ON e.DepartmentID = d.DepartmentID;
```

### RIGHT JOIN

Returns all rows from the right table and matching rows from the left table.

```sql
SELECT e.EmployeeName, d.DepartmentName
FROM dbo.Employees AS e
RIGHT JOIN dbo.Departments AS d
    ON e.DepartmentID = d.DepartmentID;
```

### FULL OUTER JOIN

Returns matched rows and unmatched rows from both sides.

```sql
SELECT e.EmployeeName, d.DepartmentName
FROM dbo.Employees AS e
FULL OUTER JOIN dbo.Departments AS d
    ON e.DepartmentID = d.DepartmentID;
```

### CROSS JOIN

Returns every possible combination of rows.

```sql
SELECT e.EmployeeName, d.DepartmentName
FROM dbo.Employees AS e
CROSS JOIN dbo.Departments AS d;
```

### SELF JOIN

Joins a table to itself. Useful for employee-manager relationships.

```sql
SELECT e.EmployeeName AS Employee,
       m.EmployeeName AS Manager
FROM dbo.Employees AS e
LEFT JOIN dbo.Employees AS m
    ON e.ManagerID = m.EmployeeID;
```

### Find employees without a matching department

```sql
SELECT e.*
FROM dbo.Employees AS e
LEFT JOIN dbo.Departments AS d
    ON e.DepartmentID = d.DepartmentID
WHERE d.DepartmentID IS NULL;
```

**Important interview point:** A filter on the right table placed in `WHERE` can turn a LEFT JOIN into behavior similar to an INNER JOIN. If unmatched left rows must remain, consider putting the right-table filter in the `ON` clause.

---

# 9. Subqueries and Correlated Subqueries

A subquery is a query nested inside another query.

### Scalar subquery

Returns one value.

```sql
SELECT EmployeeName, Salary
FROM dbo.Employees
WHERE Salary > (SELECT AVG(Salary) FROM dbo.Employees);
```

### Multi-row subquery with IN

```sql
SELECT EmployeeName, DepartmentID
FROM dbo.Employees
WHERE DepartmentID IN
(
    SELECT DepartmentID
    FROM dbo.Departments
    WHERE DepartmentName IN ('IT', 'Finance')
);
```

### EXISTS

Checks whether the subquery returns at least one row.

```sql
SELECT d.DepartmentID, d.DepartmentName
FROM dbo.Departments AS d
WHERE EXISTS
(
    SELECT 1
    FROM dbo.Employees AS e
    WHERE e.DepartmentID = d.DepartmentID
);
```

### NOT EXISTS

Find departments with no employees.

```sql
SELECT d.*
FROM dbo.Departments AS d
WHERE NOT EXISTS
(
    SELECT 1
    FROM dbo.Employees AS e
    WHERE e.DepartmentID = d.DepartmentID
);
```

### Correlated subquery

The inner query refers to a column from the outer query.

```sql
SELECT e.EmployeeName, e.DepartmentID, e.Salary
FROM dbo.Employees AS e
WHERE e.Salary >
(
    SELECT AVG(e2.Salary)
    FROM dbo.Employees AS e2
    WHERE e2.DepartmentID = e.DepartmentID
);
```

This returns employees earning more than their own department's average.

**Interview point:** `NOT EXISTS` is often safer than `NOT IN` when the subquery can return NULL. Actual performance depends on data, indexes, and the execution plan.

---

# 10. CTEs and Recursive CTEs

A Common Table Expression (CTE) is a named query expression scoped to one statement.

```sql
WITH DepartmentSalary AS
(
    SELECT DepartmentID,
           AVG(Salary) AS AverageSalary
    FROM dbo.Employees
    GROUP BY DepartmentID
)
SELECT e.EmployeeName,
       e.Salary,
       ds.AverageSalary
FROM dbo.Employees AS e
JOIN DepartmentSalary AS ds
    ON e.DepartmentID = ds.DepartmentID
WHERE e.Salary > ds.AverageSalary;
```

### Multiple CTEs

```sql
WITH ActiveEmployees AS
(
    SELECT *
    FROM dbo.Employees
    WHERE IsActive = 1
),
HighEarners AS
(
    SELECT *
    FROM ActiveEmployees
    WHERE Salary >= 60000
)
SELECT EmployeeName, Salary
FROM HighEarners;
```

### Recursive CTE: employee hierarchy

```sql
WITH EmployeeHierarchy AS
(
    -- Anchor member: employees without a manager
    SELECT EmployeeID, EmployeeName, ManagerID, 0 AS HierarchyLevel
    FROM dbo.Employees
    WHERE ManagerID IS NULL

    UNION ALL

    -- Recursive member: employees reporting to the previous level
    SELECT e.EmployeeID, e.EmployeeName, e.ManagerID,
           eh.HierarchyLevel + 1
    FROM dbo.Employees AS e
    INNER JOIN EmployeeHierarchy AS eh
        ON e.ManagerID = eh.EmployeeID
)
SELECT *
FROM EmployeeHierarchy
ORDER BY HierarchyLevel, EmployeeID
OPTION (MAXRECURSION 100);
```

**CTE notes:**
- A CTE is not automatically a stored or materialized result.
- It exists for the statement immediately following it.
- Multiple references may cause the underlying expression to be evaluated more than once; inspect the plan when performance matters.
- Recursive CTEs need a termination condition. Protect against cycles in hierarchical data.

---

# 11. Set Operators

Set operators combine results from multiple SELECT statements.

| Operator | Behavior |
|---|---|
| `UNION` | Combines results and removes duplicate rows |
| `UNION ALL` | Combines results and retains duplicates |
| `INTERSECT` | Returns rows common to both results |
| `EXCEPT` | Returns rows from the first result not found in the second |

```sql
SELECT City FROM dbo.Employees
UNION
SELECT City FROM dbo.Employees WHERE City IS NOT NULL;

SELECT City FROM dbo.Employees
UNION ALL
SELECT City FROM dbo.Employees WHERE City IS NOT NULL;
```

For practice with two genuinely different sets:

```sql
SELECT EmployeeID FROM dbo.Employees WHERE DepartmentID = 10
INTERSECT
SELECT EmployeeID FROM dbo.Employees WHERE Salary >= 60000;

SELECT EmployeeID FROM dbo.Employees WHERE DepartmentID = 10
EXCEPT
SELECT EmployeeID FROM dbo.Employees WHERE Salary >= 60000;
```

**Rules:** Each SELECT must return the same number of columns in compatible data types and in corresponding positions.

---

# 12. CASE Expressions

`CASE` applies conditional logic in a query.

```sql
SELECT EmployeeName,
       Salary,
       CASE
           WHEN Salary >= 80000 THEN 'High'
           WHEN Salary >= 50000 THEN 'Medium'
           ELSE 'Low'
       END AS SalaryCategory
FROM dbo.Employees;
```

### CASE inside aggregation

```sql
SELECT
    SUM(CASE WHEN IsActive = 1 THEN 1 ELSE 0 END) AS ActiveCount,
    SUM(CASE WHEN IsActive = 0 THEN 1 ELSE 0 END) AS InactiveCount
FROM dbo.Employees;
```

### Conditional totals

```sql
SELECT DepartmentID,
       SUM(CASE WHEN City = 'Pune' THEN Salary ELSE 0 END) AS PuneSalary,
       SUM(CASE WHEN City = 'Mumbai' THEN Salary ELSE 0 END) AS MumbaiSalary
FROM dbo.Employees
GROUP BY DepartmentID;
```

**Tip:** SQL Server also supports `IIF`, but `CASE` is more flexible and standard across database platforms.

---

# 13. Window Functions

Window functions calculate values across a set of related rows without collapsing them into one row per group.

### OVER and PARTITION BY

```sql
SELECT EmployeeName,
       DepartmentID,
       Salary,
       AVG(Salary) OVER (PARTITION BY DepartmentID) AS DepartmentAverage
FROM dbo.Employees;
```

Every employee row remains visible, with the department average added.

### ROW_NUMBER

Assigns a unique sequential number within each partition.

```sql
SELECT EmployeeName, DepartmentID, Salary,
       ROW_NUMBER() OVER
       (
           PARTITION BY DepartmentID
           ORDER BY Salary DESC, EmployeeID
       ) AS RowNum
FROM dbo.Employees;
```

### RANK and DENSE_RANK

```sql
SELECT EmployeeName, Salary,
       RANK() OVER (ORDER BY Salary DESC) AS SalaryRank,
       DENSE_RANK() OVER (ORDER BY Salary DESC) AS DenseSalaryRank
FROM dbo.Employees;
```

- `ROW_NUMBER`: always unique sequence numbers.
- `RANK`: ties share rank; next rank has a gap.
- `DENSE_RANK`: ties share rank; next rank has no gap.

### Running total

```sql
SELECT EmployeeName, JoiningDate, Salary,
       SUM(Salary) OVER
       (
           ORDER BY JoiningDate, EmployeeID
           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS RunningSalaryTotal
FROM dbo.Employees;
```

### LAG and LEAD

```sql
SELECT EmployeeName, JoiningDate, Salary,
       LAG(Salary) OVER (ORDER BY JoiningDate, EmployeeID) AS PreviousSalary,
       LEAD(Salary) OVER (ORDER BY JoiningDate, EmployeeID) AS NextSalary
FROM dbo.Employees;
```

### FIRST_VALUE and LAST_VALUE

```sql
SELECT EmployeeName, DepartmentID, Salary,
       FIRST_VALUE(EmployeeName) OVER
       (
           PARTITION BY DepartmentID
           ORDER BY Salary DESC, EmployeeID
       ) AS HighestPaidEmployee
FROM dbo.Employees;
```

For `LAST_VALUE`, define the window frame deliberately. The default frame may end at the current row, not at the end of the partition.

```sql
SELECT EmployeeName, DepartmentID, Salary,
       LAST_VALUE(EmployeeName) OVER
       (
           PARTITION BY DepartmentID
           ORDER BY Salary
           ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
       ) AS LowestPaidEmployee
FROM dbo.Employees;
```

### Find the second-highest distinct salary

```sql
WITH SalaryRanks AS
(
    SELECT Salary,
           DENSE_RANK() OVER (ORDER BY Salary DESC) AS SalaryRank
    FROM dbo.Employees
)
SELECT DISTINCT Salary
FROM SalaryRanks
WHERE SalaryRank = 2;
```

### Find the top two employees in each department

```sql
WITH RankedEmployees AS
(
    SELECT EmployeeID, EmployeeName, DepartmentID, Salary,
           ROW_NUMBER() OVER
           (
               PARTITION BY DepartmentID
               ORDER BY Salary DESC, EmployeeID
           ) AS rn
    FROM dbo.Employees
)
SELECT *
FROM RankedEmployees
WHERE rn <= 2;
```

---

# 14. String, Date, Conversion and Mathematical Functions

## String functions

```sql
SELECT
    UPPER(EmployeeName) AS UpperName,
    LOWER(EmployeeName) AS LowerName,
    LEN(EmployeeName) AS CharacterCount,
    LEFT(EmployeeName, 3) AS FirstThree,
    RIGHT(EmployeeName, 2) AS LastTwo,
    SUBSTRING(EmployeeName, 2, 3) AS ExtractedText,
    CONCAT(EmployeeName, ' - ', City) AS EmployeeLocation,
    REPLACE(EmployeeName, 'a', 'A') AS ReplacedName,
    TRIM(EmployeeName) AS TrimmedName
FROM dbo.Employees;
```

Other useful functions:
- `CHARINDEX()` — position of a substring.
- `PATINDEX()` — position matching a pattern.
- `STRING_AGG()` — concatenate values from multiple rows.
- `STRING_SPLIT()` — split a delimited string into rows.
- `FORMAT()` — formatted output; can be relatively expensive for large result sets.

## Date functions

```sql
SELECT
    GETDATE() AS CurrentDateTime,
    SYSDATETIME() AS HighPrecisionDateTime,
    CAST(GETDATE() AS DATE) AS Today,
    YEAR(JoiningDate) AS JoiningYear,
    MONTH(JoiningDate) AS JoiningMonth,
    DAY(JoiningDate) AS JoiningDay,
    DATEADD(DAY, 7, JoiningDate) AS AfterSevenDays,
    DATEDIFF(DAY, JoiningDate, GETDATE()) AS DaysSinceJoining,
    EOMONTH(JoiningDate) AS MonthEnd
FROM dbo.Employees;
```

### Filter a date range correctly

```sql
DECLARE @StartDate DATE = '2024-01-01';
DECLARE @EndDate   DATE = '2024-12-31';

SELECT *
FROM dbo.Employees
WHERE JoiningDate >= @StartDate
  AND JoiningDate < DATEADD(DAY, 1, @EndDate);
```

For a `DATE` column, `BETWEEN` is also valid when both boundaries are dates. For a `DATETIME` or `DATETIME2` column, the half-open range (`>= start` and `< day after end`) safely includes all times on the final day and is generally easier to use with indexes.

**Avoid when possible:**

```sql
-- Often prevents an efficient seek on JoiningDate
WHERE YEAR(JoiningDate) = 2024;
```

## Conversion functions

```sql
SELECT
    CAST(Salary AS INT) AS SalaryAsInteger,
    CONVERT(VARCHAR(10), JoiningDate, 23) AS ISODate,
    TRY_CAST('123' AS INT) AS ValidNumber,
    TRY_CAST('ABC' AS INT) AS InvalidNumberReturnsNULL;
```

- `CAST` and `CONVERT` raise an error when conversion fails.
- `TRY_CAST` and `TRY_CONVERT` return NULL when conversion fails.

## Mathematical functions

```sql
SELECT
    ABS(-25) AS AbsoluteValue,
    ROUND(123.456, 2) AS RoundedValue,
    CEILING(12.1) AS CeilingValue,
    FLOOR(12.9) AS FloorValue,
    POWER(2, 3) AS PowerValue,
    SQRT(81) AS SquareRoot;
```

---

# 15. INSERT, UPDATE, DELETE and MERGE

## INSERT

```sql
INSERT INTO dbo.Employees
(EmployeeName, DepartmentID, ManagerID, Salary, JoiningDate, City, Email, IsActive)
VALUES
('Anil', 10, 1, 50000, '2025-01-01', 'Pune', 'anil@example.com', 1);

-- Insert rows returned by a SELECT
INSERT INTO dbo.EmployeeArchive
(EmployeeID, EmployeeName, Salary)
SELECT EmployeeID, EmployeeName, Salary
FROM dbo.Employees
WHERE IsActive = 0;
```

The second example assumes `dbo.EmployeeArchive` has already been created with compatible columns.

## UPDATE

```sql
UPDATE dbo.Employees
SET Salary = Salary * 1.10
WHERE DepartmentID = 10;

-- Preview the target rows before updating
SELECT *
FROM dbo.Employees
WHERE DepartmentID = 10;
```

Always check the WHERE clause before executing an UPDATE in a production environment.

## DELETE

```sql
DELETE FROM dbo.Employees
WHERE EmployeeID = 5;
```

Without a WHERE clause, DELETE removes all rows from the table.

## TRUNCATE vs DELETE vs DROP

| Command | Effect | WHERE allowed? |
|---|---|---|
| `DELETE` | Removes rows | Yes |
| `TRUNCATE TABLE` | Removes all rows by deallocating data pages | No |
| `DROP TABLE` | Removes the table object and its data | No |

In SQL Server, TRUNCATE has restrictions involving foreign keys and other table features. It can be rolled back when executed inside an explicit transaction, subject to normal SQL Server transaction behavior. Identity values are reset by TRUNCATE.

## OUTPUT clause

Capture rows affected by DML.

```sql
UPDATE dbo.Employees
SET Salary = Salary + 1000
OUTPUT
    deleted.EmployeeID,
    deleted.Salary AS OldSalary,
    inserted.Salary AS NewSalary
WHERE EmployeeID = 2;
```

`deleted` contains the old row image and `inserted` contains the new row image for an UPDATE.

## MERGE

`MERGE` can combine insert/update/delete logic based on matching keys. It requires careful design and testing, especially with concurrency and multiple source matches. Many production teams prefer explicit UPDATE and INSERT statements for clarity and control.

A simple illustration:

```sql
-- Example source table
CREATE TABLE dbo.EmployeeSource
(
    EmployeeID INT PRIMARY KEY,
    EmployeeName VARCHAR(100),
    Salary DECIMAL(12,2)
);

-- MERGE example; source must have at most one row per target key
MERGE dbo.EmployeeTarget AS target
USING dbo.EmployeeSource AS source
    ON target.EmployeeID = source.EmployeeID
WHEN MATCHED THEN
    UPDATE SET
        target.EmployeeName = source.EmployeeName,
        target.Salary = source.Salary
WHEN NOT MATCHED BY TARGET THEN
    INSERT (EmployeeID, EmployeeName, Salary)
    VALUES (source.EmployeeID, source.EmployeeName, source.Salary);
```

This example assumes `dbo.EmployeeTarget` exists with the listed columns. For critical production upserts, assess locking, concurrency, duplicate source keys, and SQL Server version-specific guidance.

---

# 16. Constraints, Keys and Identity

| Constraint / key | Purpose |
|---|---|
| PRIMARY KEY | Uniquely identifies each row; cannot be NULL |
| FOREIGN KEY | Enforces a reference to a key in another table |
| UNIQUE | Prevents duplicate values in a key or column set |
| NOT NULL | Requires a value |
| CHECK | Enforces a Boolean condition |
| DEFAULT | Supplies a value when one is not provided |

```sql
CREATE TABLE dbo.Products
(
    ProductID INT IDENTITY(1,1) PRIMARY KEY,
    ProductName VARCHAR(100) NOT NULL,
    ProductCode VARCHAR(30) UNIQUE,
    Price DECIMAL(10,2) NOT NULL CHECK (Price >= 0),
    CreatedAt DATETIME2 NOT NULL DEFAULT SYSDATETIME()
);
```

### Add a constraint later

```sql
ALTER TABLE dbo.Employees
ADD CONSTRAINT CK_Employees_Salary
CHECK (Salary >= 0);
```

### Identity functions

```sql
SELECT SCOPE_IDENTITY() AS LastIdentityInCurrentScope;
SELECT @@IDENTITY AS LastIdentityAcrossCurrentSession;
```

`SCOPE_IDENTITY()` is generally safer for retrieving the identity created by your own insert because triggers can create other identity values in the same session.

### Primary key vs unique key

- A primary key is the table's main row identifier; a table has one primary key constraint, which may contain multiple columns.
- A table can have multiple UNIQUE constraints.
- SQL Server UNIQUE constraints allow NULL behavior that differs from some other database systems; for a single nullable column, a unique index generally permits only one NULL.

---

# 17. Views

A view is a saved SELECT definition. It normally does not store a separate copy of the result rows.

```sql
CREATE VIEW dbo.vw_ActiveEmployees
AS
SELECT EmployeeID, EmployeeName, DepartmentID, Salary
FROM dbo.Employees
WHERE IsActive = 1;
GO

SELECT *
FROM dbo.vw_ActiveEmployees;
```

Update the definition:

```sql
ALTER VIEW dbo.vw_ActiveEmployees
AS
SELECT EmployeeID, EmployeeName, DepartmentID, Salary, City
FROM dbo.Employees
WHERE IsActive = 1;
GO
```

**View notes:**
- Views can simplify complex queries and provide a controlled interface to data.
- A normal view does not automatically improve performance.
- Some views are updatable, but joins, aggregates, DISTINCT and other constructs can restrict updates.
- Indexed views have special requirements and maintenance costs.

---

# 18. Stored Procedures and Parameters

A stored procedure is a named database routine that can accept parameters and execute one or more SQL statements.

```sql
CREATE OR ALTER PROCEDURE dbo.GetEmployeesByDepartment
    @DepartmentID INT
AS
BEGIN
    SET NOCOUNT ON;

    SELECT EmployeeID, EmployeeName, Salary
    FROM dbo.Employees
    WHERE DepartmentID = @DepartmentID;
END;
GO

EXEC dbo.GetEmployeesByDepartment @DepartmentID = 10;
```

### Input and output parameters

```sql
CREATE OR ALTER PROCEDURE dbo.GetDepartmentEmployeeCount
    @DepartmentID INT,
    @EmployeeCount INT OUTPUT
AS
BEGIN
    SET NOCOUNT ON;

    SELECT @EmployeeCount = COUNT(*)
    FROM dbo.Employees
    WHERE DepartmentID = @DepartmentID;
END;
GO

DECLARE @Count INT;

EXEC dbo.GetDepartmentEmployeeCount
    @DepartmentID = 10,
    @EmployeeCount = @Count OUTPUT;

SELECT @Count AS EmployeeCount;
```

### Stored procedure with validation and transaction

```sql
CREATE OR ALTER PROCEDURE dbo.UpdateEmployeeSalary
    @EmployeeID INT,
    @NewSalary DECIMAL(12,2)
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON;

    IF @NewSalary < 0
        THROW 50001, 'Salary cannot be negative.', 1;

    BEGIN TRY
        BEGIN TRANSACTION;

        UPDATE dbo.Employees
        SET Salary = @NewSalary
        WHERE EmployeeID = @EmployeeID;

        IF @@ROWCOUNT = 0
            THROW 50002, 'Employee not found.', 1;

        COMMIT TRANSACTION;
    END TRY
    BEGIN CATCH
        IF XACT_STATE() <> 0
            ROLLBACK TRANSACTION;

        THROW;
    END CATCH
END;
GO
```

### Stored procedure interview points

- `SET NOCOUNT ON` suppresses per-statement row-count messages.
- Parameters should be typed and used instead of concatenating user input into SQL.
- A stored procedure can return result sets, output parameters and an integer return status.
- Stored procedures can help with permissions and code reuse.
- Plan reuse is common, but parameter-sensitive plans and parameter sniffing can affect performance.

---

# 19. User-Defined Functions

Functions return a scalar value or a table.

### Scalar function

```sql
CREATE OR ALTER FUNCTION dbo.CalculateAnnualSalary
(
    @MonthlySalary DECIMAL(12,2)
)
RETURNS DECIMAL(14,2)
AS
BEGIN
    RETURN @MonthlySalary * 12;
END;
GO

SELECT EmployeeName,
       dbo.CalculateAnnualSalary(Salary) AS AnnualSalary
FROM dbo.Employees;
```

### Inline table-valued function

```sql
CREATE OR ALTER FUNCTION dbo.GetEmployeesByDepartment
(
    @DepartmentID INT
)
RETURNS TABLE
AS
RETURN
(
    SELECT EmployeeID, EmployeeName, Salary
    FROM dbo.Employees
    WHERE DepartmentID = @DepartmentID
);
GO

SELECT *
FROM dbo.GetEmployeesByDepartment(10);
```

**Stored procedure vs function:**
- A function must return a value or table and is usable in queries according to function rules.
- A stored procedure is invoked with `EXEC` and is more flexible for procedural operations and transaction workflows.
- Functions have restrictions on side effects and data modification.

---

# 20. Temporary Tables, Table Variables and CTEs

## Temporary table

```sql
CREATE TABLE #HighSalaryEmployees
(
    EmployeeID INT,
    EmployeeName VARCHAR(100),
    Salary DECIMAL(12,2)
);

INSERT INTO #HighSalaryEmployees
SELECT EmployeeID, EmployeeName, Salary
FROM dbo.Employees
WHERE Salary >= 60000;

SELECT *
FROM #HighSalaryEmployees;

DROP TABLE #HighSalaryEmployees;
```

- `#TempTable` is a local temporary table, generally visible within the current session and nested scopes as applicable.
- `##GlobalTempTable` is visible to other sessions while it exists, subject to SQL Server lifecycle rules.

## Table variable

```sql
DECLARE @HighSalary TABLE
(
    EmployeeID INT,
    EmployeeName VARCHAR(100),
    Salary DECIMAL(12,2)
);

INSERT INTO @HighSalary
SELECT EmployeeID, EmployeeName, Salary
FROM dbo.Employees
WHERE Salary >= 60000;

SELECT *
FROM @HighSalary;
```

## Comparison

| Feature | Temp table | Table variable | CTE |
|---|---|---|---|
| Syntax | `#Temp` | `@Table` | `WITH` |
| Scope | Session / nested scope | Batch / procedure scope | One statement |
| Indexing | Supports indexes | Supports certain indexes/constraints | No independent index |
| Statistics | Has statistics | More limited; modern versions improve estimation in some cases | Uses underlying plan |
| Reuse across statements | Yes | Yes within scope | No, only next statement |
| Best fit | Multi-step or larger intermediate data | Small scoped intermediate data, depending on workload | Readability and one-statement logic |

Do not assume a table variable is always faster for small data or a temp table is always faster for large data. Test with representative row counts and execution plans.

---

# 21. Indexes and Query Performance

An index helps SQL Server locate rows without scanning the entire table in suitable cases. Indexes also require storage and add work to INSERT, UPDATE and DELETE operations.

## Clustered index

The clustered index defines the logical order of the table's data pages at the leaf level. A table can have only one clustered index.

```sql
-- The Employees table already has a clustered primary key by default
-- unless its primary key was created as NONCLUSTERED.
```

## Nonclustered index

A separate index structure that points to the underlying rows.

```sql
CREATE NONCLUSTERED INDEX IX_Employees_DepartmentID
ON dbo.Employees (DepartmentID);
```

## Composite index

```sql
CREATE NONCLUSTERED INDEX IX_Employees_Department_Salary
ON dbo.Employees (DepartmentID, Salary DESC)
INCLUDE (EmployeeName, City);
```

- Key columns are used to order and seek within the index.
- Included columns can cover a query without becoming key columns.
- Column order matters. An index on `(DepartmentID, Salary)` is not equivalent to one on `(Salary, DepartmentID)`.

## Inspect indexes

```sql
EXEC sys.sp_helpindex 'dbo.Employees';
```

## Drop an index

```sql
DROP INDEX IX_Employees_DepartmentID
ON dbo.Employees;
```

## SARGability

A SARGable predicate can often use an index efficiently.

Less index-friendly:

```sql
SELECT *
FROM dbo.Employees
WHERE YEAR(JoiningDate) = 2024;
```

More index-friendly:

```sql
SELECT *
FROM dbo.Employees
WHERE JoiningDate >= '2024-01-01'
  AND JoiningDate < '2025-01-01';
```

## Execution plan

In SSMS, enable **Include Actual Execution Plan** (Ctrl+M), then execute the query. Review:
- Index Seek vs Index Scan vs Table Scan.
- Estimated vs actual row counts.
- Key lookups.
- Sort and hash operations.
- Warnings and spills.
- Expensive operators, while remembering percentages are estimates, not elapsed-time measurements.

Useful commands:

```sql
SET STATISTICS IO ON;
SET STATISTICS TIME ON;

SELECT EmployeeID, EmployeeName, Salary
FROM dbo.Employees
WHERE DepartmentID = 10;

SET STATISTICS IO OFF;
SET STATISTICS TIME OFF;
```

**Important:** An index seek is not always better than a scan. If a query needs most of the table, a scan can be the right plan.

---

# 22. Transactions, ACID and Locking

A transaction groups statements into one logical unit of work.

```sql
BEGIN TRANSACTION;

UPDATE dbo.Employees
SET Salary = Salary + 500
WHERE DepartmentID = 10;

-- Inspect the result before deciding
SELECT *
FROM dbo.Employees
WHERE DepartmentID = 10;

-- If correct:
COMMIT TRANSACTION;

-- If incorrect, use ROLLBACK instead of COMMIT:
-- ROLLBACK TRANSACTION;
```

Do not execute both COMMIT and ROLLBACK for the same completed transaction.

## ACID properties

| Property | Meaning |
|---|---|
| Atomicity | All transaction operations succeed or the transaction is rolled back |
| Consistency | Constraints and rules remain satisfied |
| Isolation | Concurrent transactions are controlled according to isolation level |
| Durability | Committed changes survive failures according to database guarantees |

## Isolation levels

- `READ UNCOMMITTED`: permits dirty reads.
- `READ COMMITTED`: prevents dirty reads; default in many SQL Server configurations.
- `REPEATABLE READ`: prevents other transactions from changing rows already read until the transaction ends.
- `SERIALIZABLE`: strongest standard isolation; uses range protection to prevent qualifying inserts.
- `SNAPSHOT`: uses row versions for transaction-level consistency when enabled.

```sql
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
BEGIN TRANSACTION;

SELECT *
FROM dbo.Employees
WHERE DepartmentID = 10;

COMMIT TRANSACTION;
```

## Common concurrency terms

- **Dirty read:** Reading another transaction's uncommitted change.
- **Non-repeatable read:** Reading the same row twice and seeing a committed change between reads.
- **Phantom read:** Re-running a predicate and seeing new or missing qualifying rows.
- **Blocking:** One session waits for a lock held by another.
- **Deadlock:** Sessions form a cycle of dependencies; SQL Server chooses a victim and rolls back its transaction.

Avoid holding transactions open while waiting for user input or performing slow external work.

---

# 23. Triggers

A trigger runs automatically in response to a defined database event.

### AFTER trigger example

```sql
CREATE TABLE dbo.EmployeeAudit
(
    AuditID INT IDENTITY(1,1) PRIMARY KEY,
    EmployeeID INT,
    OldSalary DECIMAL(12,2),
    NewSalary DECIMAL(12,2),
    ChangedAt DATETIME2 NOT NULL DEFAULT SYSDATETIME()
);
GO

CREATE OR ALTER TRIGGER dbo.trg_Employees_SalaryAudit
ON dbo.Employees
AFTER UPDATE
AS
BEGIN
    SET NOCOUNT ON;

    INSERT INTO dbo.EmployeeAudit
        (EmployeeID, OldSalary, NewSalary)
    SELECT
        i.EmployeeID,
        d.Salary,
        i.Salary
    FROM inserted AS i
    INNER JOIN deleted AS d
        ON i.EmployeeID = d.EmployeeID
    WHERE i.Salary <> d.Salary;
END;
GO
```

`inserted` and `deleted` are logical tables provided to the trigger. A trigger must handle multiple rows because one UPDATE statement can affect many rows.

### Trigger types in SQL Server

- DML triggers: respond to INSERT, UPDATE and DELETE.
- DDL triggers: respond to database or server-level DDL events.
- Logon triggers: respond to logon events.

Use triggers carefully: they can make side effects less visible to application developers and can affect performance.

---

# 24. Dynamic SQL

Dynamic SQL builds and executes a SQL statement at runtime.

Prefer `sp_executesql` with parameters instead of concatenating user-provided values.

```sql
DECLARE @DepartmentID INT = 10;
DECLARE @SQL NVARCHAR(MAX);

SET @SQL = N'
    SELECT EmployeeID, EmployeeName, Salary
    FROM dbo.Employees
    WHERE DepartmentID = @DeptID;';

EXEC sys.sp_executesql
    @SQL,
    N'@DeptID INT',
    @DeptID = @DepartmentID;
```

**Security:** Never concatenate untrusted user input directly into executable SQL. Parameterize values. For dynamic object names, validate against an allowlist and use `QUOTENAME` where appropriate.

---

# 25. Error Handling

Use TRY/CATCH for runtime errors.

```sql
BEGIN TRY
    BEGIN TRANSACTION;

    UPDATE dbo.Employees
    SET Salary = Salary + 1000
    WHERE EmployeeID = 1;

    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    IF XACT_STATE() <> 0
        ROLLBACK TRANSACTION;

    SELECT
        ERROR_NUMBER() AS ErrorNumber,
        ERROR_MESSAGE() AS ErrorMessage,
        ERROR_LINE() AS ErrorLine,
        ERROR_PROCEDURE() AS ErrorProcedure;

    THROW;
END CATCH;
```

Useful functions:
- `ERROR_NUMBER()`
- `ERROR_MESSAGE()`
- `ERROR_LINE()`
- `ERROR_PROCEDURE()`
- `ERROR_SEVERITY()`
- `ERROR_STATE()`
- `XACT_STATE()`

`THROW` re-raises an error. `SET XACT_ABORT ON` causes many run-time errors to terminate and roll back the current transaction; understand its behavior before combining it with complex transaction logic.

---

# 26. Importing, Exporting and ETL-Related SQL

SQL is central to ETL and data engineering workflows.

## Staging table

A staging table temporarily holds incoming source data before validation and transformation.

```sql
CREATE TABLE dbo.Employee_Staging
(
    SourceEmployeeID VARCHAR(30),
    EmployeeName VARCHAR(100),
    SalaryText VARCHAR(30),
    JoiningDateText VARCHAR(30),
    LoadDate DATETIME2 NOT NULL DEFAULT SYSDATETIME()
);
```

## Validate and convert source values

```sql
SELECT
    SourceEmployeeID,
    EmployeeName,
    TRY_CONVERT(INT, SourceEmployeeID) AS EmployeeID,
    TRY_CONVERT(DECIMAL(12,2), SalaryText) AS Salary,
    TRY_CONVERT(DATE, JoiningDateText, 23) AS JoiningDate
FROM dbo.Employee_Staging;
```

## Find invalid rows

```sql
SELECT *
FROM dbo.Employee_Staging
WHERE TRY_CONVERT(INT, SourceEmployeeID) IS NULL
   OR TRY_CONVERT(DECIMAL(12,2), SalaryText) IS NULL
   OR TRY_CONVERT(DATE, JoiningDateText, 23) IS NULL;
```

## Incremental loading with a watermark

A watermark stores the last successfully processed value, such as the last source modification timestamp.

```sql
DECLARE @LastLoadDate DATETIME2 = '2024-01-01';

SELECT *
FROM dbo.SourceEmployee
WHERE ModifiedDate > @LastLoadDate;
```

In a production design:
1. Read the last successful watermark.
2. Extract rows after the watermark (often with a small overlap window if late updates are possible).
3. Validate and stage the rows.
4. Upsert or insert into the target using a controlled, duplicate-safe approach.
5. Record the new watermark only after successful completion.
6. Log row counts, errors and execution identifiers.

A timestamp watermark alone can miss late-arriving data or multiple updates with identical timestamps. Consider a composite watermark, change tracking, CDC, or source-specific change mechanism where appropriate.

## SCD Type 1 and Type 2

**SCD Type 1:** Overwrite the old attribute. No history is retained.

**SCD Type 2:** Insert a new version and expire the previous version. History is retained.

Example dimension design:

```sql
CREATE TABLE dbo.DimEmployee
(
    EmployeeKey INT IDENTITY(1,1) PRIMARY KEY,
    EmployeeID INT NOT NULL, -- business key from source
    EmployeeName VARCHAR(100) NOT NULL,
    City VARCHAR(50),
    EffectiveFrom DATETIME2 NOT NULL,
    EffectiveTo DATETIME2 NOT NULL,
    IsCurrent BIT NOT NULL
);
```

Illustrative Type 2 update pattern for one business key:

```sql
DECLARE @EmployeeID INT = 101;
DECLARE @LoadTime DATETIME2 = SYSDATETIME();

BEGIN TRANSACTION;

-- Expire the current version only if an attribute has changed
UPDATE d
SET EffectiveTo = @LoadTime,
    IsCurrent = 0
FROM dbo.DimEmployee AS d
JOIN dbo.Employee_Staging AS s
    ON TRY_CONVERT(INT, s.SourceEmployeeID) = d.EmployeeID
WHERE d.EmployeeID = @EmployeeID
  AND d.IsCurrent = 1
  AND
  (
      ISNULL(d.EmployeeName, '') <> ISNULL(s.EmployeeName, '')
      OR ISNULL(d.City, '') <> ISNULL(TRY_CONVERT(VARCHAR(50), s.EmployeeName), '')
  );

-- In a complete implementation, insert the new current version
-- from the validated source row when no current row exists or a change occurred.

COMMIT TRANSACTION;
```

> This is a teaching pattern, not a complete reusable SCD procedure. A production implementation must compare the correct source attributes, handle NULLs and late-arriving changes, prevent concurrent duplicate current rows, and insert the new version in the same controlled transaction. Review the source-to-target mapping carefully.

---

# 27. Practical Interview Query Set

Use the practice tables from Section 1.

## Q1. Find employees earning more than 60,000

```sql
SELECT EmployeeName, Salary
FROM dbo.Employees
WHERE Salary > 60000;
```

## Q2. Find the highest salary

```sql
SELECT MAX(Salary) AS HighestSalary
FROM dbo.Employees;
```

## Q3. Find the second-highest distinct salary

```sql
SELECT MAX(Salary) AS SecondHighestSalary
FROM dbo.Employees
WHERE Salary < (SELECT MAX(Salary) FROM dbo.Employees);
```

This returns NULL if there is no second distinct salary.

## Q4. Find the Nth-highest distinct salary

```sql
DECLARE @N INT = 3;

WITH SalaryRanks AS
(
    SELECT Salary,
           DENSE_RANK() OVER (ORDER BY Salary DESC) AS SalaryRank
    FROM dbo.Employees
)
SELECT DISTINCT Salary
FROM SalaryRanks
WHERE SalaryRank = @N;
```

## Q5. Find duplicate email addresses

```sql
SELECT Email, COUNT(*) AS DuplicateCount
FROM dbo.Employees
WHERE Email IS NOT NULL
GROUP BY Email
HAVING COUNT(*) > 1;
```

## Q6. Find departments with more than one employee

```sql
SELECT DepartmentID, COUNT(*) AS EmployeeCount
FROM dbo.Employees
WHERE DepartmentID IS NOT NULL
GROUP BY DepartmentID
HAVING COUNT(*) > 1;
```

## Q7. Find employees earning more than their department average

```sql
SELECT EmployeeName, DepartmentID, Salary
FROM
(
    SELECT EmployeeName,
           DepartmentID,
           Salary,
           AVG(Salary) OVER (PARTITION BY DepartmentID) AS DepartmentAverage
    FROM dbo.Employees
) AS x
WHERE Salary > DepartmentAverage;
```

## Q8. Find the highest-paid employee in each department

```sql
WITH Ranked AS
(
    SELECT EmployeeName, DepartmentID, Salary,
           ROW_NUMBER() OVER
           (
               PARTITION BY DepartmentID
               ORDER BY Salary DESC, EmployeeID
           ) AS rn
    FROM dbo.Employees
)
SELECT EmployeeName, DepartmentID, Salary
FROM Ranked
WHERE rn = 1;
```

Use `RANK()` instead of `ROW_NUMBER()` if all tied highest-paid employees must be returned.

## Q9. Find employees who joined in the last 12 months

```sql
SELECT *
FROM dbo.Employees
WHERE JoiningDate >= DATEADD(MONTH, -12, CAST(GETDATE() AS DATE));
```

## Q10. Find employees without a department

```sql
SELECT e.*
FROM dbo.Employees AS e
LEFT JOIN dbo.Departments AS d
    ON e.DepartmentID = d.DepartmentID
WHERE d.DepartmentID IS NULL;
```

## Q11. Find the department with the highest total salary

```sql
SELECT TOP (1) WITH TIES
       DepartmentID,
       SUM(Salary) AS TotalSalary
FROM dbo.Employees
GROUP BY DepartmentID
ORDER BY SUM(Salary) DESC;
```

## Q12. Get the latest joining employee

```sql
SELECT TOP (1) WITH TIES *
FROM dbo.Employees
ORDER BY JoiningDate DESC;
```

## Q13. Find employees whose salary is the same as another employee

```sql
SELECT e1.EmployeeName, e1.Salary
FROM dbo.Employees AS e1
WHERE EXISTS
(
    SELECT 1
    FROM dbo.Employees AS e2
    WHERE e2.Salary = e1.Salary
      AND e2.EmployeeID <> e1.EmployeeID
);
```

## Q14. Count active and inactive employees in one row

```sql
SELECT
    SUM(CASE WHEN IsActive = 1 THEN 1 ELSE 0 END) AS ActiveEmployees,
    SUM(CASE WHEN IsActive = 0 THEN 1 ELSE 0 END) AS InactiveEmployees
FROM dbo.Employees;
```

## Q15. Find consecutive records / gaps

A common approach uses `LAG` to compare a row with the previous row.

```sql
WITH x AS
(
    SELECT EmployeeID,
           JoiningDate,
           LAG(JoiningDate) OVER (ORDER BY JoiningDate, EmployeeID) AS PreviousJoiningDate
    FROM dbo.Employees
)
SELECT *,
       DATEDIFF(DAY, PreviousJoiningDate, JoiningDate) AS DaysBetween
FROM x;
```

---

# 28. Four-Year Experience Interview Questions and Answers

These answers are designed for someone who has worked with SQL in application development, reporting, production debugging or ETL. Explain the reasoning and trade-offs in an interview; do not merely memorize definitions.

## Fundamentals

### 1. What is the difference between DBMS and RDBMS?
A DBMS stores and manages data. An RDBMS stores data in related tables and supports relational concepts such as keys, constraints and joins. SQL Server is an RDBMS.

### 2. What is the difference between PRIMARY KEY and UNIQUE?
A primary key identifies each row and cannot contain NULL. A table has one primary key constraint, though it can be composite. A table can have multiple UNIQUE constraints to enforce uniqueness on other columns.

### 3. What is the difference between DELETE, TRUNCATE and DROP?
DELETE removes selected rows and supports WHERE. TRUNCATE removes all rows without WHERE and resets identity in SQL Server. DROP removes the table object itself.

### 4. What is the difference between CHAR and VARCHAR?
CHAR is fixed length and may pad values to the defined length. VARCHAR is variable length. For Unicode text use NCHAR/NVARCHAR.

### 5. What is NULL? How is it different from zero?
NULL represents missing or unknown information. Zero is a numeric value. Use `IS NULL`, not `= NULL`.

### 6. What is the difference between WHERE and HAVING?
WHERE filters rows before grouping. HAVING filters groups after GROUP BY and is commonly used with aggregates.

### 7. What is the difference between UNION and UNION ALL?
UNION removes duplicate result rows; UNION ALL retains them and is usually less expensive because it does not need duplicate elimination.

### 8. What is the difference between IN and EXISTS?
IN compares a value with a set of values. EXISTS checks whether a matching row exists. The optimizer may produce similar plans; NULL behavior matters especially with NOT IN.

### 9. What is a self join?
A table joined to itself, commonly used for employee-manager hierarchies or comparing rows within the same table.

### 10. What is a correlated subquery?
A subquery that refers to a value from the outer query. It is logically dependent on each outer row, although the optimizer may transform it into a different physical plan.

## Intermediate and advanced querying

### 11. Difference between RANK, DENSE_RANK and ROW_NUMBER?
ROW_NUMBER gives each row a unique sequence. RANK gives ties the same rank and leaves gaps. DENSE_RANK gives ties the same rank without gaps.

### 12. What is a CTE? Is it stored physically?
A CTE is a named query expression scoped to the following statement. It is not automatically materialized or stored as a physical table.

### 13. CTE vs temp table?
A CTE is useful for readable one-statement logic. A temp table can be reused across statements and can have indexes and statistics. Choose based on scope, row count, reuse and execution plan.

### 14. What is a window function?
It calculates a value across related rows while retaining the individual rows. Examples include ROW_NUMBER, RANK, SUM OVER, LAG and LEAD.

### 15. How do you find the second-highest salary?
Use MAX below the maximum for the second distinct value, or DENSE_RANK ordered by salary descending. Clarify whether ties count as one rank.

### 16. How do you find duplicate records?
Group by the columns defining a duplicate and use HAVING COUNT(*) > 1. Decide whether NULLs should be considered equal for the business definition.

### 17. What is the difference between CROSS JOIN and INNER JOIN?
CROSS JOIN produces every combination of rows. INNER JOIN returns rows satisfying a join condition.

### 18. What happens when a LEFT JOIN filter is placed in WHERE?
Filtering a right-side column in WHERE can remove unmatched rows because those columns are NULL. Put the filter in ON when unmatched left rows must remain.

## Stored procedures and database objects

### 19. What is a stored procedure?
A named database routine that can accept parameters, execute SQL statements, handle errors and transactions, and return result sets or output values.

### 20. Stored procedure vs function?
A procedure is invoked with EXEC and supports procedural workflows. A function returns a scalar or table value and can be used in queries subject to function restrictions.

### 21. What is a view?
A saved SELECT definition that provides a reusable query interface. A standard view generally stores the definition, not a separate copy of the result rows.

### 22. What is an index?
An index is a data structure that can speed up data access for suitable queries. It adds storage and write-maintenance overhead.

### 23. Clustered vs nonclustered index?
A clustered index defines the organization of the table's leaf-level data pages. A nonclustered index is a separate structure containing key values and row locators.

### 24. What is a composite index?
An index containing multiple key columns. Key order matters and should align with common filtering, joining and ordering patterns.

### 25. What is a covering index?
An index containing all columns required by a query, either as key or included columns, allowing SQL Server to satisfy the query from the index in suitable cases.

### 26. What is a trigger?
A database object that runs automatically in response to DML, DDL or logon events. DML triggers must handle multi-row operations.

## Performance and production troubleshooting

### 27. How do you optimize a slow query?
First reproduce the issue and capture the actual execution plan, IO and timing. Check row estimates, scans/seeks, joins, sorts, lookups, spills, predicates, indexes, parameter values and blocking. Change one thing at a time and compare with representative data.

### 28. What is an execution plan?
It describes how SQL Server intends to or did execute a query, including operators, access methods, join algorithms and estimated/actual row counts.

### 29. What is a table scan?
SQL Server reads all or a large portion of a table's data pages. It can be appropriate when many rows are needed or the table is small.

### 30. What is an index seek?
SQL Server navigates an index to locate a qualifying key range. A seek is not automatically optimal if it results in many lookups or reads.

### 31. What is parameter sniffing?
SQL Server can compile a parameterized query using the first or a particular set of parameter values and reuse that plan. If data distribution varies significantly, the reused plan may perform poorly for other values.

Possible remedies depend on evidence: improve statistics or indexes, rewrite the query, use `OPTION (RECOMPILE)` selectively, use `OPTIMIZE FOR`, or separate query paths. Do not apply hints blindly.

### 32. What is blocking?
A session waits for another session's lock. Identify the blocker and blocked request, inspect transaction duration and lock resources, then fix the underlying transaction or access pattern.

### 33. What is a deadlock?
Two or more sessions form a cycle of resource dependencies. SQL Server detects the cycle and terminates one transaction as the victim. Use deadlock graphs to identify the statements and resources involved.

### 34. What is a SARGable query?
A predicate that can use an index search argument effectively. Avoid wrapping indexed columns in functions or applying implicit conversions where possible.

### 35. Why can SELECT * be problematic?
It returns unnecessary columns, increases network and memory use, can prevent a covering index from being used, and makes code more sensitive to schema changes.

## Transactions and reliability

### 36. Explain ACID.
Atomicity, Consistency, Isolation and Durability describe core transaction guarantees.

### 37. COMMIT vs ROLLBACK?
COMMIT makes the transaction's changes permanent. ROLLBACK undoes uncommitted changes in the transaction.

### 38. What is isolation level?
It controls how concurrent transactions interact and what data changes a transaction can observe. Higher isolation can increase locking or version-store costs.

### 39. What is a dirty read?
Reading data modified by another transaction before that transaction commits.

### 40. What is XACT_STATE()?
It returns the current transaction state: 1 means active and committable, 0 means no active user transaction, and -1 means active but uncommittable.

## Data engineering and ETL

### 41. What is a staging table?
A temporary or intermediate database layer that receives source data before validation, cleansing and loading into final warehouse structures.

### 42. Full load vs incremental load?
A full load reloads the complete dataset. An incremental load processes only new or changed data using a watermark, CDC, Change Tracking or another source mechanism.

### 43. What is a watermark?
A saved boundary such as a timestamp or increasing key used to identify which source records should be processed next. It must be updated only after successful processing.

### 44. What is idempotency in ETL?
Running the same load again should not create incorrect duplicates or inconsistent results. Achieve it with stable business keys, deduplication, controlled upserts, batch IDs and transactions.

### 45. What is SCD Type 1 vs Type 2?
Type 1 overwrites an attribute and does not preserve its previous value. Type 2 creates a new dimension version and expires the previous version, preserving history.

### 46. Business key vs surrogate key?
A business key comes from the source/business domain, such as CustomerID. A surrogate key is generated in the warehouse, often an integer identity, to identify a dimension version.

### 47. Fact table vs dimension table?
A fact table stores measurable business events at a defined grain, such as order line or daily sales. A dimension table stores descriptive context such as customer, product, date or location.

### 48. How do you handle bad source records?
Validate data types, required fields, business rules and referential integrity. Route rejected rows to an error table or file with batch ID, source row identifier, reason and load timestamp. Do not silently discard failures.

### 49. How do you prevent duplicate loads?
Use a stable source/business key, unique constraints where appropriate, deduplication, batch tracking and an idempotent insert/update strategy. Do not rely only on a timestamp.

### 50. How do you troubleshoot a production stored procedure?
Capture the exact parameters and execution context, reproduce safely, inspect actual plan and IO/time, compare row counts and data distribution, check blocking/deadlocks and recent changes, then validate a fix against expected results before deployment.

---

# 29. SQL Performance Tuning Checklist

Use this checklist when a query or stored procedure is slow.

1. Confirm the exact query, parameter values, database and time of the issue.
2. Check whether the delay is CPU, IO, memory, network or blocking related.
3. Capture the actual execution plan.
4. Compare estimated and actual row counts.
5. Check for implicit conversions and non-SARGable predicates.
6. Select only required columns.
7. Check join conditions and unintended row multiplication.
8. Check indexes and their key order.
9. Review statistics freshness and data distribution.
10. Avoid unnecessary DISTINCT, sorts, scalar functions and repeated work.
11. Check parameter sniffing when performance varies by parameter.
12. Check transaction duration, blocking and deadlocks.
13. Test changes with representative data and concurrency.
14. Measure before and after using logical reads, CPU and elapsed time.
15. Deploy with a rollback plan and monitor after release.

### Useful diagnostic commands

```sql
-- Logical reads and CPU/time statistics for the session
SET STATISTICS IO ON;
SET STATISTICS TIME ON;

-- Run the query you are investigating here

SET STATISTICS IO OFF;
SET STATISTICS TIME OFF;

-- Active requests (requires appropriate permissions)
SELECT
    session_id,
    status,
    blocking_session_id,
    wait_type,
    wait_time,
    cpu_time,
    total_elapsed_time,
    logical_reads,
    reads,
    writes
FROM sys.dm_exec_requests
WHERE session_id <> @@SPID;
```

Dynamic management views may require server-level permissions. Use them according to your organization's access policy.

---

# 30. Common SQL Mistakes

| Mistake | Why it is risky | Better approach |
|---|---|---|
| `= NULL` | NULL comparisons are UNKNOWN | Use `IS NULL` |
| UPDATE without WHERE | May update every row | Preview and filter target rows |
| DELETE without WHERE | May delete every row | Use a validated predicate |
| SELECT * in production | Reads unnecessary columns | Select required columns |
| NOT IN with nullable subquery | NULL can change results | Consider NOT EXISTS |
| Function on indexed filter column | May prevent efficient seek | Use a range predicate |
| Assuming rows are ordered | SQL result order is not guaranteed | Use ORDER BY |
| Using DISTINCT to hide join duplicates | May mask incorrect join logic | Check join keys and grain |
| Long open transactions | Can cause blocking and log growth | Keep transactions short |
| Concatenating user input into SQL | SQL injection risk | Use parameterized SQL |
| Assuming an index always helps | Indexes add write/storage cost | Measure with execution plans |
| Updating ETL watermark too early | Can skip unprocessed data | Commit watermark after successful load |

---

# 31. Practice Assignments

Complete these without looking at the answers first.

## Beginner
1. Display all employees from Pune.
2. Display employees with salary between 50,000 and 80,000.
3. Display unique cities.
4. Display the top three salaries.
5. Count employees in each department.
6. Find employees whose email is NULL.
7. Display employees who joined after 2022-01-01.

## Intermediate
8. Display employee name and department name.
9. Display departments with no employees.
10. Find employees earning above their department average.
11. Find the second-highest distinct salary.
12. Find duplicate email addresses.
13. Display the top two salaries in each department.
14. Find employees who earn more than their manager.
15. Display a running total of salary ordered by joining date.

## Advanced / four-year experience
16. Write a stored procedure with optional DepartmentID and City filters.
17. Write a procedure that updates salary with TRY/CATCH and a transaction.
18. Design an audit mechanism for salary changes.
19. Load staging records while separating valid and invalid rows.
20. Design an incremental load using a watermark and duplicate prevention.
21. Design a Type 2 employee dimension with effective dates and current flag.
22. Investigate a deliberately slow query using the actual execution plan and STATISTICS IO/TIME.
23. Explain how you would diagnose blocking and a deadlock in production.
24. Design indexes for a query filtering by DepartmentID and sorting by Salary.

### Suggested optional procedure exercise

```sql
CREATE OR ALTER PROCEDURE dbo.SearchEmployees
    @DepartmentID INT = NULL,
    @City VARCHAR(50) = NULL,
    @MinimumSalary DECIMAL(12,2) = NULL
AS
BEGIN
    SET NOCOUNT ON;

    SELECT EmployeeID, EmployeeName, DepartmentID, Salary, City
    FROM dbo.Employees
    WHERE (@DepartmentID IS NULL OR DepartmentID = @DepartmentID)
      AND (@City IS NULL OR City = @City)
      AND (@MinimumSalary IS NULL OR Salary >= @MinimumSalary);
END;
GO

EXEC dbo.SearchEmployees
    @DepartmentID = 10,
    @City = 'Pune',
    @MinimumSalary = 50000;
```

This pattern is easy to read, but optional-parameter OR predicates can produce less-than-ideal plans for some workloads. For high-volume procedures, measure the plan and consider statement recompilation or parameterized dynamic SQL where justified.

---

# 32. Quick Revision Sheet

| Topic | Remember |
|---|---|
| DDL | CREATE, ALTER, DROP, TRUNCATE |
| DML | INSERT, UPDATE, DELETE |
| DQL | SELECT (common classification) |
| DCL | GRANT, REVOKE |
| TCL | COMMIT, ROLLBACK |
| Filtering | WHERE |
| Group filtering | HAVING |
| Grouping | GROUP BY |
| Sorting | ORDER BY |
| Inner join | Matching rows |
| Left join | All left rows + matching right rows |
| Union | Combines and removes duplicates |
| Union all | Combines and retains duplicates |
| CTE | Named query expression for one statement |
| ROW_NUMBER | Unique sequence |
| RANK | Ties share rank; gaps follow |
| DENSE_RANK | Ties share rank; no gaps |
| LAG / LEAD | Previous / next row value |
| Primary key | Unique row identifier |
| Foreign key | Referential integrity |
| Clustered index | Organizes table data at leaf level |
| Nonclustered index | Separate index structure |
| View | Saved SELECT definition |
| Stored procedure | Executable database routine |
| Trigger | Automatically runs on defined event |
| Transaction | Logical unit of work |
| ACID | Atomicity, Consistency, Isolation, Durability |
| SCD 1 | Overwrite; no history |
| SCD 2 | New version; preserve history |
| Watermark | Last successfully processed source boundary |

---

## Recommended Study Plan for a Four-Year SQL Developer

| Stage | Focus | Expected practical outcome |
|---|---|---|
| 1 | SELECT, filters, joins, grouping | Solve business data questions |
| 2 | Subqueries, CTEs, window functions | Write analytical queries |
| 3 | Procedures, views, functions, triggers | Build database-side application logic |
| 4 | Indexes, plans, statistics, tuning | Diagnose slow queries |
| 5 | Transactions, isolation, blocking | Handle production data safely |
| 6 | Staging, incremental loads, SCD | Build reliable ETL workflows |
| 7 | Mock interviews and assignments | Explain decisions and trade-offs |

### What an interviewer may expect at around four years

You should be able to:
- Write multi-table joins and analytical queries without relying on a query generator.
- Use CTEs, subqueries and window functions appropriately.
- Develop and debug stored procedures.
- Understand transactions, error handling and concurrency basics.
- Read an execution plan and explain common performance problems.
- Design practical indexes based on query patterns.
- Diagnose duplicate rows, incorrect totals and data-quality issues.
- Explain how you would safely change and deploy database code.
- Understand staging, incremental loading, audit columns and SCD concepts if your role involves ETL.

**Interview advice:** When answering a production scenario, explain the problem, how you reproduced it, what evidence you checked, the change you made, and how you verified that the fix did not break other cases.

---

## Official Microsoft References

Use Microsoft Learn for SQL Server-specific syntax and behavior:

- [Transact-SQL reference](https://learn.microsoft.com/en-us/sql/t-sql/language-reference)
- [SELECT](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-transact-sql)
- [JOIN](https://learn.microsoft.com/en-us/sql/relational-databases/performance/joins)
- [Window functions](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-over-clause-transact-sql)
- [Common table expressions](https://learn.microsoft.com/en-us/sql/t-sql/queries/with-common-table-expression-transact-sql)
- [Stored procedures](https://learn.microsoft.com/en-us/sql/relational-databases/stored-procedures/stored-procedures-database-engine)
- [Indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/indexes)
- [Execution plans](https://learn.microsoft.com/en-us/sql/relational-databases/performance/execution-plans)
- [Transactions](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transactions-transact-sql)
- [TRY...CATCH](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/try-catch-transact-sql)

---

## Notes and Version Considerations

- This handbook uses **Microsoft SQL Server T-SQL** syntax. Other databases such as MySQL, PostgreSQL and Oracle have differences.
- SQL Server features and optimizer behavior vary by version and compatibility level.
- Run practice scripts in a dedicated development database, not a production database.
- Review every UPDATE, DELETE, TRUNCATE and DDL command before execution.
- The original notes supplied in the request are retained above; the additional sections are supplementary learning material.
