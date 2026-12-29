# 🗄️ Complete SQL Study Guide (With Real-Life Examples, Outputs & Errors)

---

## 1. Core Concepts & RDBMS

* **SQL (Structured Query Language):** The standard language used to communicate with a Relational Database.
* **RDBMS (Relational Database Management System):** Software that stores and manages data in the form of **related tables** (rows and columns).
  * *💡 Real-Life Example:* Think of an RDBMS like an **Excel workbook** with multiple sheets (`Customers`, `Orders`, `Products`) that are linked together using ID numbers so you don't repeat customer addresses on every single order.

### Categories of SQL Statements
1. **DDL (Data Definition Language):** Deals with table structure (`CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME`).
2. **DML (Data Manipulation Language):** Deals with table data (`INSERT`, `UPDATE`, `DELETE`).
3. **DQL (Data Query Language):** Fetches data (`SELECT`).
4. **DCL (Data Control Language):** Manages permissions (`GRANT`, `REVOKE`).
5. **TCL (Transaction Control Language):** Manages transactions (`COMMIT`, `ROLLBACK`).

---

## 2. Table Operations (DDL & DML)

### `CREATE` & `INSERT`
* *💡 Real-Life Example:* `CREATE` is like printing a blank attendance register with columns (`EmpID`, `Dept`). `INSERT` is writing a new employee's name on a blank line.

```sql
-- Creating the Employee Table
CREATE TABLE Emp (
    EmpID INT,
    Dept VARCHAR(10),
    Salary INT
);

-- Inserting complete row
INSERT INTO Emp (EmpID, Dept, Salary) VALUES (101, 'HR', 50000);

-- Inserting partial row (Salary becomes NULL)
INSERT INTO Emp (EmpID, Dept) VALUES (102, 'IT');
```

**✅ Output (`SELECT * FROM Emp;`):**
| EmpID | Dept | Salary |
| :--- | :--- | :--- |
| 101 | HR | 50000 |
| 102 | IT | NULL |

**❌ Common Error Scenario:**
```sql
INSERT INTO Emp (EmpID, Dept) VALUES (103, 'HumanResourcesDept');
```
> **Error:** `String or binary data would be truncated.`  
> **Why:** `'HumanResourcesDept'` has 18 characters, exceeding the `VARCHAR(10)` limit defined during `CREATE`.

---

### `UPDATE` & `ALTER`
* *💡 Real-Life Example:* `UPDATE` changes the ink written inside a cell (e.g., giving someone a raise). `ALTER` tapes a new column onto the side of the register.

```sql
-- Update specific row
UPDATE Emp SET Salary = 60000 WHERE EmpID = 102;

-- Add a new column
ALTER TABLE Emp ADD City VARCHAR(20);
```

---

### `DELETE` vs. `TRUNCATE` vs. `DROP`
* *💡 Real-Life Example:*
  * **`DELETE`:** Erasing specific pencil entries from a notebook page (can undo with an eraser/`ROLLBACK`).
  * **`TRUNCATE`:** Ripping out all written pages, leaving a blank notebook cover (faster, resets identity).
  * **`DROP`:** Throwing the entire notebook into a shredder (structure + data gone).

| Feature | `DELETE` (DML) | `TRUNCATE` (DDL) | `DROP` (DDL) |
| :--- | :--- | :--- | :--- |
| **Scope** | Specific rows (`WHERE`) or all rows | All rows only (no `WHERE`) | Entire table + structure |
| **Speed** | Slower (logs each row) | Faster than Delete | Fastest |
| **Rollback** | Possible | DB-dependent (requires `BEGIN TRAN`) | DB-dependent (requires `BEGIN TRAN`) |

```sql
DELETE FROM Emp WHERE EmpID = 101; -- Removes only 101
TRUNCATE TABLE Emp;                -- Empties all rows
DROP TABLE Emp;                    -- Deletes the table completely
```

**❌ Common Error Scenario:**
```sql
TRUNCATE TABLE Emp WHERE EmpID = 101;
```
> **Error:** `Incorrect syntax near the keyword 'WHERE'.`  
> **Why:** `TRUNCATE` cannot filter individual rows.

---

## 3. Filtering & Operators (`WHERE`)

* *💡 Real-Life Example:* Shopping on Amazon and ticking checkboxes on the left sidebar (`Brand = Apple`, `Price BETWEEN 500 AND 1000`).

```sql
-- Comparison, IN, BETWEEN, IS NULL, and LIKE operators
SELECT * FROM Emp WHERE Dept IN ('HR', 'IT');             -- Multiple exact matches
SELECT * FROM Emp WHERE Salary BETWEEN 40000 AND 70000;   -- Inclusive range
SELECT * FROM Emp WHERE Dept IS NULL;                     -- Checks for missing data
SELECT * FROM Emp WHERE EmpName LIKE 'A%';                -- Starts with 'A'
SELECT * FROM Emp WHERE EmpName LIKE '%a';                -- Ends with 'a'
SELECT * FROM Emp WHERE EmpName LIKE '[A,P]%';            -- Starts with A or P
```

**❌ Common Error Scenario:**
```sql
SELECT * FROM Emp WHERE Dept = NULL;
```
> **Output:** `0 rows returned` (Silent logical error!)  
> **Why:** `NULL` means "unknown," not a value. You cannot equal an unknown; always use `IS NULL` or `IS NOT NULL`.

---

## 4. Aggregations, Grouping & Execution Order

* *💡 Real-Life Example:* Imagine a basket of mixed receipts. `GROUP BY` sorts them into separate piles by category (`Electronics`, `Clothing`). `SUM()` adds up each pile. `HAVING` throws away piles whose total is under ₹25,000.

### SQL Order of Execution
1. `FROM` (Pick the table)
2. `WHERE` (Filter individual rows)
3. `GROUP BY` (Create buckets/groups)
4. `HAVING` (Filter the aggregated buckets)
5. `SELECT` (Choose columns & calculate aggregates)
6. `ORDER BY` (Sort final output)

```sql
SELECT Category, SUM(Sale) AS TotalSale
FROM SalesTable
WHERE Category IS NOT NULL        -- Filters raw rows before grouping
GROUP BY Category                 -- Groups by Category
HAVING SUM(Sale) > 25000          -- Filters groups after summing
ORDER BY TotalSale DESC;          -- Sorts highest to lowest
```

**✅ Output:**
| Category | TotalSale |
| :--- | :--- |
| Electronics | 95000 |
| Clothing | 32000 |

**❌ Common Error Scenario:**
```sql
SELECT Category, SUM(Sale) 
FROM SalesTable 
WHERE SUM(Sale) > 25000 
GROUP BY Category;
```
> **Error:** `An aggregate may not appear in the WHERE clause unless it is in a subquery.`  
> **Why:** `WHERE` runs *before* `GROUP BY`, so SQL hasn't calculated `SUM(Sale)` yet. Use `HAVING` instead.

---

## 5. Constraints & Identity

* *💡 Real-Life Example:*
  * **Primary Key:** Your Government Aadhaar/SSN ID (Unique + Never Empty).
  * **Unique:** Your Personal Email on a signup form (Unique, but could be left blank once).
  * **Check:** A theme park height sign ("Must be > 120cm to ride").
  * **Default:** Auto-filling `"Pune"` as your city if you leave the box blank.
  * **Foreign Key:** Your Employee ID on a Parking Pass—it must exist in the main HR Employee table first.

```sql
CREATE TABLE Employees (
    EmpID INT IDENTITY(1,1) PRIMARY KEY,               -- Auto-increment + PK
    Email VARCHAR(50) UNIQUE,                          -- No duplicates, 1 NULL allowed
    EmpName VARCHAR(20) NOT NULL,                      -- Mandatory field
    Marks INT CHECK (Marks > 30),                      -- Validation rule
    City VARCHAR(20) DEFAULT 'Pune',                   -- Fallback value
    DeptID INT FOREIGN KEY REFERENCES Dept(DeptID)     -- Links to parent table
);
```

**❌ Common Error Scenario:**
```sql
INSERT INTO Employees (EmpName, Marks) VALUES ('Rohan', 25);
```
> **Error:** `The INSERT statement conflicted with the CHECK constraint "CK__Employees__Marks".`  
> **Why:** `25` violates the `CHECK (Marks > 30)` rule. *(Note: Inserting `NULL` into `Marks` WOULD succeed if `NOT NULL` isn't specified).*

---

## 6. Joins & Set Operations

### Joins (Combining Columns Horizontally)
* *💡 Real-Life Example:* You have a list of **Students** (Left) and a list of **Library Books Borrowed** (Right).
  * **INNER JOIN:** Only students who currently have a book.
  * **LEFT JOIN:** All students, showing `NULL` next to students who haven't borrowed any book.
  * **RIGHT JOIN:** All books, showing `NULL` if a book hasn't been borrowed by anyone.
  * **FULL JOIN:** Every student and every book, matched where possible.

```sql
-- Customer-wise total transaction amount across 3 tables
SELECT c.CName, SUM(p.Price * o.Quantity) AS TotalSpent
FROM Customer c
INNER JOIN Orders o ON c.CID = o.CID
INNER JOIN Product p ON o.PID = p.PID
GROUP BY c.CName;
```

### Set Operations (Stacking Rows Vertically)
* `UNION`: Combines two queries and **removes duplicates**.
* `UNION ALL`: Combines two queries and **keeps duplicates** (faster).
* `INTERSECT`: Returns only rows present in **both** queries.
* `EXCEPT`: Returns rows in the first query that are **not** in the second.

**❌ Common Error Scenario:**
```sql
SELECT EmpID, EmpName FROM Emp
UNION
SELECT DeptID FROM Dept;
```
> **Error:** `All queries combined using a UNION, INTERSECT or EXCEPT operator must have an equal number of expressions in their target lists.`  
> **Why:** Both `SELECT` statements must have the exact same number of columns and compatible data types.

---

## 7. Window Functions (Ranking & Value-Based)

Unlike `GROUP BY` (which collapses rows into one summary row), **Window Functions (`OVER`)** keep every individual row intact while calculating rankings or running totals alongside them.

### Ranking Functions (`ROW_NUMBER`, `RANK`, `DENSE_RANK`)
* *💡 Real-Life Example (Olympic Race Times):* Two runners tie for 1st place at 10.0s, and the next runner finishes at 10.2s.
  * **`ROW_NUMBER()`:** Assigns `1, 2, 3` arbitrarily (no ties).
  * **`RANK()`:** Assigns `1, 1, 3` (skips 2nd place because two people took the top two spots).
  * **`DENSE_RANK()`:** Assigns `1, 1, 2` (never skips a rank number).

```sql
SELECT 
    Category, Product, Amount,
    ROW_NUMBER() OVER(PARTITION BY Category ORDER BY Amount DESC) AS Row_Num,
    RANK()       OVER(PARTITION BY Category ORDER BY Amount DESC) AS Rnk,
    DENSE_RANK() OVER(PARTITION BY Category ORDER BY Amount DESC) AS Dense_Rnk
FROM ProductSales;
```

**✅ Output (Based on Notes):**
| Category | Product | Amount | Row_Num | Rnk | Dense_Rnk |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Clothing | Shirt | 6000 | 1 | 1 | 1 |
| Clothing | Shirt | 5000 | 2 | 2 | 2 |
| Clothing | Shirt | 5000 | 3 | 2 | 2 |
| Clothing | Shirt | 3000 | 4 | 4 | 3 |

### Value-Based Functions (`LEAD` & `LAG`)
* *💡 Real-Life Example:* Looking at a monthly bank statement to compare this month's spending with **last month (`LAG`)** and **next month (`LEAD`)**.

```sql
SELECT 
    Month, Amount,
    LAG(Amount)  OVER(ORDER BY MonthNum) AS Prev_Month,
    LEAD(Amount) OVER(ORDER BY MonthNum) AS Next_Month
FROM MonthlySales;
```

**✅ Output (Based on Notes):**
| Month | Amount | Prev_Month (`LAG`) | Next_Month (`LEAD`) |
| :--- | :--- | :--- | :--- |
| Jan | 10000 | NULL | 20000 |
| Feb | 20000 | 10000 | 15000 |
| Mar | 15000 | 20000 | 25000 |

---

## 8. Essential Scalar Functions (String, Date, Math & `CASE`)

```sql
-- String Functions
SELECT UPPER('sql') AS Up,                   -- 'SQL'
       LEFT('Database', 4) AS Lft,           -- 'Data'
       CHARINDEX('q', 'sql') AS Pos,         -- 2 (1-based index, 0 if not found)
       LEN('sql ') AS LenCount,              -- 3 (ignores trailing spaces)
       DATALENGTH('sql ') AS ByteCount,      -- 4 (counts trailing spaces)
       TRIM('  sql  ') AS Cleaned;           -- 'sql'

-- Date & Math Functions
SELECT GETDATE() AS CurrentTime,                        -- Current system timestamp
       DATEDIFF(DAY, '2026-01-01', '2026-01-10') AS D,  -- 9
       EOMONTH('2026-02-10') AS LastDay,                -- '2026-02-28'
       CEILING(10.1) AS CeilVal,                        -- 11 (rounds up)
       FLOOR(10.9) AS FloorVal;                         -- 10 (rounds down)

-- CASE Statement (If-Else Logic)
SELECT EmpName, Salary,
    CASE 
        WHEN Salary >= 80000 THEN 'High'
        WHEN Salary >= 40000 THEN 'Medium'
        ELSE 'Entry'
    END AS SalaryBand
FROM Emp;
```

---

## 9. Database Objects (Views, Stored Procedures, Indexes & Triggers)

### 1. Views (Virtual Tables)
* *💡 Real-Life Example:* A **tinted window** into a room. HR can see everyone's Salary, while an Intern View hides the `Salary` column and only shows `EmpID` and `Email`.
* **Normal View:** Stores only the SQL query definition (runs live every time).
* **Materialized View:** Physically stores the query result on disk for faster reads.

```sql
CREATE VIEW EmpPublicDetails AS
SELECT EmpID, EmpName, Email FROM Employees;

SELECT * FROM EmpPublicDetails;
```

### 2. Stored Procedures (Pre-Written Scripts)
* *💡 Real-Life Example:* A **speed-dial button** on your phone. Instead of typing a 10-digit number (a long daily ETL query) every morning, you press one button (`EXEC DailyReport`).

```sql
CREATE PROCEDURE GetDeptEmployees @DeptName VARCHAR(10)
AS
BEGIN
    SELECT * FROM Emp WHERE Dept = @DeptName;
END;

EXEC GetDeptEmployees 'IT';
```

### 3. Indexes (Fast Lookup)
* *💡 Real-Life Example:* The **index at the back of a 1,000-page textbook**. Instead of flipping through every page (Full Table Scan), you jump straight to page 412.
* **Clustered Index:** Sorts and stores the actual data rows in order (like a dictionary). **Only 1 per table** (created automatically on Primary Key).
* **Non-Clustered Index:** A separate lookup table with pointers to the actual rows. **Multiple allowed per table**.

```sql
CREATE INDEX IX_Emp_Dept ON Emp(Dept); -- Creates Non-Clustered Index by default
```

### 4. Triggers (Event-Driven Automation)
* *💡 Real-Life Example:* A **motion-sensor security camera**. Whenever someone opens a door (`INSERT`, `UPDATE`, or `DELETE`), the camera automatically records a log entry without human intervention.

```sql
CREATE TRIGGER trg_AuditInsert
ON Emp
AFTER INSERT
AS
BEGIN
    PRINT 'A new employee record was inserted!';
END;
```

---

## 10. Quick Interview Cheat Sheet (Conceptual FAQs)

1. **Can we use `WHERE` and `HAVING` in the same query?**  
   Yes. `WHERE` filters individual rows before grouping; `HAVING` filters groups after aggregation.
2. **If we run `SELECT DISTINCT Dept, Salary`, which duplicates are removed?**  
   Only rows where **both** `Dept` and `Salary` match together.
3. **Does `SELECT TOP 5 Salary` always return the 5 highest salaries?**  
   No—without `ORDER BY Salary DESC`, it simply returns 5 arbitrary rows.
4. **Can we drop a Primary Key if another table references it via Foreign Key?**  
   No, you must drop the child Foreign Key constraint or child table first.
5. **Can we delete or drop a Primary Key table if the child Foreign Key table is empty?**  
   You can `DELETE` rows from it, but you still cannot `DROP` the parent table while the Foreign Key relationship exists.
6. **Difference between `COUNT(*)` and `COUNT(Col_Name)`?**  
   `COUNT(*)` counts all rows including `NULL`s; `COUNT(Col_Name)` counts only non-null values in that column.
