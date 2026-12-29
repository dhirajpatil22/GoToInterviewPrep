# SSIS Complete Tutorial — From Zero to Practical Data Engineering

> Beginner edition | SQL Server Integration Services | Visual Studio + SSMS
> Based on the supplied course notes. Course timestamps are approximate and not independently verified.
> Official screenshots are linked at the point where they are useful. Open the links in a browser while reading this Markdown file.

## Table of contents

1. What is ETL and why do companies need it?
2. SSIS architecture and terminology
3. Installation and project creation
4. Your first CSV-to-SQL pipeline
5. Control Flow vs Data Flow
6. Essential transformations
7. Real-world staging and warehouse architecture
8. Variables, expressions and containers
9. Slowly Changing Dimensions (SCD)
10. Event handlers, deployment and scheduling
11. Performance and common errors
12. Comparison with other data engineering tools
13. Interview questions, exercises and learning roadmap

---

## 1. What is ETL?

Imagine a company receives daily sales files from Pune, Mumbai and Bangalore. Management wants one report showing total revenue by city.

The raw files may contain different column names, missing values, duplicate orders and inconsistent date formats. Someone must collect, clean and combine them before reporting.

**ETL means:**

| Step | Meaning | Example |
|---|---|---|
| Extract | Read data from source | Read sales.csv |
| Transform | Clean or modify data | Convert text to number |
| Load | Write data into target | Insert into SQL Server |

```mermaid
flowchart LR
    A[CSV / Excel / API / Database] --> B[Extract]
    B --> C[Transform and validate]
    C --> D[Load into SQL Server]
    D --> E[Power BI reports]
```

### ETL vs ELT

- **ETL:** Transform before loading into the final destination.
- **ELT:** Load raw data first, then transform inside the target platform.
- SSIS can participate in either pattern, depending on package design.

| Concept | Simple analogy |
|---|---|
| Source | Raw vegetables |
| Connection manager | Door to the kitchen/storage |
| Transformation | Cleaning and cooking |
| Destination | Serving plate |
| Package | Complete recipe |
| Scheduler | Automatic cooking timetable |

### Why not simply copy files manually?

Manual copying is acceptable for occasional work. A pipeline becomes useful when data arrives repeatedly, needs validation, must be audited or comes from many systems.

Benefits: automation, repeatability, validation, error handling, monitoring and consistent reporting.

---

## 2. What exactly is SSIS?

**SQL Server Integration Services (SSIS)** is Microsoft's integration platform for building data movement, transformation and workflow packages.

It can:
- Read CSV, SQL databases and other supported sources.
- Convert data types, join datasets, split rows and calculate values.
- Execute SQL and stored procedures.
- Move or rename files.
- Run loops and child packages.
- Log failures and automate recurring processes.

It is not itself a data warehouse, database engine or reporting dashboard.

### Architecture

```mermaid
flowchart TD
    A[Visual Studio + SSIS Projects extension] --> B[Integration Services Project .dtproj]
    B --> C[Package .dtsx]
    C --> D[Control Flow]
    C --> E[Connection Managers]
    D --> F[Data Flow Task]
    F --> G[Source]
    G --> H[Transformations]
    H --> I[Destination]
    B --> J[Build .ispac]
    J --> K[SSISDB Catalog]
    K --> L[Execution and monitoring]
    M[SQL Server Agent] --> K
```

### File extensions

| Extension | Meaning |
|---|---|
| `.sln` | Visual Studio solution |
| `.dtproj` | SSIS project |
| `.dtsx` | SSIS package |
| `.ispac` | Built project deployment artifact |

### Example project structure

```text
SalesETL/
├── SalesETL.sln
└── SalesETL/
    ├── SalesETL.dtproj
    ├── Project.params
    ├── LoadSales.dtsx
    ├── LoadCustomers.dtsx
    └── bin/Development/SalesETL.ispac
```

### Essential vocabulary

| Term | Meaning |
|---|---|
| Package | Executable unit of work |
| Task | A unit of work inside Control Flow |
| Component | A source, transformation or destination in Data Flow |
| Connection manager | Reusable connection configuration |
| Variable | Value that can change during execution |
| Parameter | Configurable input to package/project |
| Buffer | In-memory block of rows |
| Precedence constraint | Rule deciding whether the next task executes |
| Metadata | Data describing columns, types and lengths |
| Data lineage | Information about where data came from and how it changed |

---

## 3. Installation and creating your first project

### Tools and their roles

| Tool | Purpose |
|---|---|
| SQL Server | Stores source and destination tables |
| SSMS | Execute SQL, inspect data, manage deployed SSIS |
| Visual Studio | Design and debug packages |
| SSIS Projects extension | Adds Integration Services project templates |

### Create the project

1. Open Visual Studio.
2. Select **File → New → Project**.
3. Search for `Integration Services Project`.
4. Select the template.
5. Enter `SalesETL` as the project name.
6. Select Create.
7. Open the default `Package.dtsx`.

If the template is missing, check that the SSIS Projects extension is installed and compatible with your Visual Studio version. SSMS alone does not provide the full package designer.

### Screenshot reference 1 — Visual Studio SSIS Designer

[Open official Microsoft screenshot of SSIS Toolbox, designer, Solution Explorer and Properties](https://learn.microsoft.com/en-us/sql/integration-services/load-data-to-sql-database-with-ssis)

On that page, find the screenshot immediately after creating an Integration Services project.

Identify:
- Left: SSIS Toolbox.
- Centre: Control Flow/Data Flow canvas.
- Right: Solution Explorer and Properties.
- Bottom: Connection Managers.
- Top of designer: Control Flow, Data Flow, Parameters and Event Handlers.

**Why important?** Most beginner confusion happens because components are dragged into the wrong tab.

---

## 4. Practical project: CSV to SQL Server

We will build a real beginner pipeline.

### Business requirement

A company receives daily sales CSV files. Load valid sales into SQL Server and separate invalid rows.

### Step 1 — Create the input file

Save as `C:\SSISDemo\sales.csv`:

```csv
OrderID,CustomerName,City,Amount
101,Amit,Pune,1200.50
102,Neha,Mumbai,850.00
103,Ravi,Pune,-100
104,Priya,Nashik,2100.00
105,John,Mumbai,abc
```

There are five source rows:
- Three valid sales.
- One negative amount.
- One invalid numeric value.

For the first basic package, use a clean copy containing only the first two valid rows. Add error handling in the second exercise.

### Step 2 — Create SQL database and tables

Execute in SSMS:

```sql
CREATE DATABASE SSIS_Demo;
GO

USE SSIS_Demo;
GO

CREATE TABLE dbo.Sales_Staging
(
    OrderID      INT,
    CustomerName NVARCHAR(100),
    City         NVARCHAR(50),
    Amount       DECIMAL(12,2)
);
GO

CREATE TABLE dbo.Sales_Valid
(
    OrderID      INT,
    CustomerName NVARCHAR(100),
    City         NVARCHAR(50),
    Amount       DECIMAL(12,2)
);
GO

CREATE TABLE dbo.Sales_Rejected
(
    OrderID      INT NULL,
    CustomerName NVARCHAR(100),
    City         NVARCHAR(50),
    AmountText   NVARCHAR(100),
    RejectReason NVARCHAR(200)
);
GO
```

### Step 3 — Add a Flat File Connection Manager

1. In Visual Studio, right-click the Connection Managers area.
2. Select **New Flat File Connection**.
3. Browse to `sales.csv`.
4. Select Delimited format.
5. Enable **Column names in the first data row**.
6. Check Columns, Advanced and Preview.
7. Name it `CM_SalesCSV`.

### Screenshot reference 2 — Flat File configuration

[Official Flat File Connection Manager lesson](https://learn.microsoft.com/en-us/sql/integration-services/lesson-1-2-adding-and-configuring-a-flat-file-connection-manager)

Check the actual settings:
- File name and path.
- Column delimiter: comma.
- First-row column names.
- Data types and column widths.
- Preview.

**Important beginner rule:** For messy CSV files, initially read columns as strings. Convert them after validation. Otherwise a value such as `abc` may fail before reaching your business-rule split.

### Step 4 — Add SQL connection

1. Right-click Connection Managers.
2. Select New OLE DB Connection.
3. Select New.
4. Enter your SQL Server instance.
5. Choose authentication.
6. Select `SSIS_Demo`.
7. Test connection.
8. Name it `CM_SQL_SSISDemo`.

Connection manager = connection configuration. It does not read or write data by itself.

### Step 5 — Add Data Flow Task

1. Select Control Flow.
2. Drag **Data Flow Task** from SSIS Toolbox.
3. Rename it `DFT_Load_Sales`.
4. Double-click it.

[Screenshot: Microsoft Add Data Flow Task](https://learn.microsoft.com/en-us/sql/integration-services/lesson-1-4-adding-a-data-flow-task-to-the-package)

### Step 6 — Add Flat File Source

1. Open Data Flow tab.
2. Drag Flat File Source.
3. Double-click it.
4. Select `CM_SalesCSV`.
5. Check Columns.
6. Preview the rows.

[Screenshot/reference: Configure Flat File Source](https://learn.microsoft.com/en-us/sql/integration-services/lesson-1-5-adding-and-configuring-the-flat-file-source)

### Step 7 — Add OLE DB Destination

1. Drag OLE DB Destination below the source.
2. Connect the green output arrow.
3. Select `CM_SQL_SSISDemo`.
4. Select table `dbo.Sales_Staging`.
5. Open Mappings.
6. Map OrderID, CustomerName, City and Amount.
7. Run with F5.

[Screenshot: Basic source-to-destination Data Flow](https://learn.microsoft.com/en-us/sql/integration-services/load-data-to-sql-database-with-ssis)

```mermaid
flowchart TD
    A[Flat File Source] --> B[OLE DB Destination]
    B --> C[dbo.Sales_Staging]
```

### Step 8 — Verify results

```sql
SELECT * FROM dbo.Sales_Staging;

SELECT COUNT(*) AS TotalRows
FROM dbo.Sales_Staging;
```

For the clean two-row file, expected count = 2.

### Step 9 — Make the pipeline more realistic

Read all columns as text in the CSV connection manager. Load raw strings into a raw staging table first, then validate with SQL.

```sql
CREATE TABLE dbo.Sales_Raw
(
    OrderIDText NVARCHAR(50),
    CustomerName NVARCHAR(100),
    City NVARCHAR(50),
    AmountText NVARCHAR(100)
);
```

Use Flat File Source → OLE DB Destination → `Sales_Raw`.

Then add an Execute SQL Task to process the rows:

```sql
INSERT INTO dbo.Sales_Valid
    (OrderID, CustomerName, City, Amount)
SELECT TRY_CONVERT(INT, OrderIDText),
       CustomerName,
       City,
       TRY_CONVERT(DECIMAL(12,2), AmountText)
FROM dbo.Sales_Raw
WHERE TRY_CONVERT(INT, OrderIDText) IS NOT NULL
  AND TRY_CONVERT(DECIMAL(12,2), AmountText) >= 0;

INSERT INTO dbo.Sales_Rejected
    (OrderID, CustomerName, City, AmountText, RejectReason)
SELECT TRY_CONVERT(INT, OrderIDText),
       CustomerName,
       City,
       AmountText,
       'Invalid order ID or amount'
FROM dbo.Sales_Raw
WHERE TRY_CONVERT(INT, OrderIDText) IS NULL
   OR TRY_CONVERT(DECIMAL(12,2), AmountText) IS NULL
   OR TRY_CONVERT(DECIMAL(12,2), AmountText) < 0;
```

This is a SQL-based transformation pattern orchestrated by SSIS. For production, add batch IDs and prevent repeated processing of old raw rows.

Expected result for the five-row example:

| Metric | Count |
|---|---:|
| Input | 5 |
| Valid | 3 |
| Rejected | 2 |

---

## 5. Control Flow vs Data Flow

This is one of the most important SSIS interview concepts.

### Control Flow = what happens next?

Examples:
- Check whether file exists.
- Truncate staging table.
- Load data.
- Execute stored procedure.
- Archive file.
- Log failure.

### Data Flow = what happens to each row?

Examples:
- Read a row.
- Convert its data type.
- Add calculated column.
- Filter invalid rows.
- Write it to target.

```mermaid
flowchart TD
    A[Execute SQL: prepare staging] --> B[Data Flow: load sales]
    B -->|Success| C[Execute SQL: process data]
    C -->|Success| D[File System: archive]
    B -->|Failure| E[Log error]
```

Inside the Data Flow task:

```mermaid
flowchart LR
    A[CSV Source] --> B[Data Conversion]
    B --> C[Conditional Split]
    C -->|Valid| D[SQL Destination]
    C -->|Invalid| E[Rejected rows]
```

| Feature | Control Flow | Data Flow |
|---|---|---|
| Works with | Tasks and containers | Rows and columns |
| Main question | What runs next? | How is data processed? |
| Connectors | Precedence constraints | Data paths |
| Examples | Execute SQL, File System | Derived Column, Lookup |
| Scope | Package workflow | Inside Data Flow Task |

### Precedence constraints

| Constraint | Meaning |
|---|---|
| Success | Run next task only if previous succeeds |
| Failure | Run next task only if previous fails |
| Completion | Run regardless of success/failure |

Expressions can add conditions. Example: run archive task only when package variable `User::RowCount` is greater than zero.

---

## 6. Essential Data Flow transformations

### 6.1 Derived Column

Create a new column or replace an existing column using an expression.

Input:

| FirstName | LastName |
|---|---|
| Amit | Patil |
| Neha | Sharma |

Expression:

```text
FirstName + " " + LastName
```

Output:

| FullName |
|---|
| Amit Patil |
| Neha Sharma |

Common uses:
- Full name.
- Tax calculation.
- Default values.
- Audit timestamp.
- String cleaning.

[Microsoft Derived Column reference](https://learn.microsoft.com/en-us/sql/integration-services/data-flow/transformations/derived-column-transformation)

### 6.2 Data Conversion

Convert one SSIS data type into another.

| Source | Destination | Conversion |
|---|---|---|
| Text `123` | Integer | DT_I4 |
| Text `120.50` | Decimal | DT_NUMERIC |
| Non-Unicode string | Unicode string | DT_WSTR |
| Text date | Date/time | Compatible date type |

Example:
- CSV Amount: text `1200.50`
- Converted Amount: numeric 1200.50

Conversion may fail for `abc`. Use error output or validate raw data before conversion.

### 6.3 Copy Column

Duplicate a column before modifying it.

```text
OriginalAmount = Amount
```

Then transform Amount while keeping the original for auditing.

### 6.4 Character Map

Standardize text case, such as uppercase or lowercase.

| Input | Output |
|---|---|
| pune | PUNE |
| Mumbai | MUMBAI |

Useful before comparisons and matching.

### 6.5 Conditional Split

Like SQL CASE, but routes each row to one output.

Example conditions:

```text
Amount >= 0
```

Default output: InvalidSales.

The first true condition wins. A row is not automatically copied to every matching output.

[Official Conditional Split explanation and configuration](https://learn.microsoft.com/en-us/sql/integration-services/data-flow/transformations/conditional-split-transformation)

### 6.6 Multicast

Send every incoming row to multiple outputs.

```mermaid
flowchart LR
    A[Sales rows] --> B[Multicast]
    B --> C[SQL Server]
    B --> D[Audit destination]
    B --> E[Other processing]
```

Difference:
- Conditional Split routes rows according to rules.
- Multicast copies the stream to multiple paths.

### 6.7 Sort

Sort rows by selected columns.

Input: 104, 101, 103
Output: 101, 103, 104

Used when a downstream component requires sorted input, such as Merge Join.

For large database sources, consider sorting in the source SQL query and configuring sorted metadata correctly, rather than blindly adding a blocking Sort.

### 6.8 Union All

Append rows vertically. Does not remove duplicates.

| Source A | Source B |
|---|---|
| Pune sale 100 | Mumbai sale 200 |
| Pune sale 300 | Nashik sale 400 |

Combined: four rows.

Equivalent idea: SQL `UNION ALL`.

### 6.9 Merge

Combines two sorted inputs into one sorted output. Both inputs must meet sorting requirements.

### 6.10 Merge Join

Combines columns from two sorted inputs based on a join key.

| CustomerID | Name |
|---|---|
| 1 | Amit |
| 2 | Neha |

| CustomerID | City |
|---|---|
| 1 | Pune |
| 2 | Mumbai |

Result:

| CustomerID | Name | City |
|---|---|---|
| 1 | Amit | Pune |
| 2 | Neha | Mumbai |

Supports selected join types. Compare with SQL INNER JOIN and LEFT JOIN.

### 6.11 Lookup

Find a matching row in a reference dataset.

Example: incoming sales contains CustomerID. Lookup searches DimCustomer and returns CustomerKey.

```text
Sales.CustomerID → Lookup DimCustomer.CustomerID → CustomerKey
```

Possible outcomes:
- Match found.
- No match.
- Error.

Real-world use: convert business keys to dimension surrogate keys before loading fact tables.

### 6.12 Aggregate

Equivalent to GROUP BY.

Input:

| City | Amount |
|---|---:|
| Pune | 100 |
| Pune | 200 |
| Mumbai | 300 |

Output:

| City | SUM Amount |
|---|---:|
| Pune | 300 |
| Mumbai | 300 |

### 6.13 Row Count

Stores the number of rows passing through the component in a variable.

Create package variable:
- Name: `RowCount`
- Type: Int32 or suitable integer type.
- Initial value: 0.

Useful for audit logs and post-load validation.

### 6.14 Error outputs

Many components support configurable error handling.

Typical options:
- Fail component.
- Redirect row.
- Ignore failure (use carefully).

Use redirected rows to store invalid records with ErrorCode and ErrorColumn where supported. Never silently discard important business data.

### Transformation cheat sheet

| Transformation | SQL/Python equivalent |
|---|---|
| Derived Column | SELECT expression / pandas assign |
| Data Conversion | CAST / astype |
| Conditional Split | CASE / boolean filtering |
| Multicast | Copy stream |
| Sort | ORDER BY |
| Union All | UNION ALL / concat |
| Merge Join | JOIN / pandas merge |
| Lookup | Reference join |
| Aggregate | GROUP BY |
| Row Count | COUNT |
| Copy Column | Duplicate column |

---

## 7. Real-world ETL and data warehouse architecture

A beginner pipeline directly loads a table. Production systems usually separate raw, staging and warehouse layers.

```mermaid
flowchart LR
    A[ERP / CRM / CSV / API] --> B[Raw landing]
    B --> C[Staging validation]
    C --> D[Warehouse dimensions and facts]
    D --> E[Semantic model]
    E --> F[Power BI]
    C --> G[Reject and audit tables]
```

### Why staging?

Staging is an intermediate area used to prepare data before loading final tables.

Benefits:
- Keep original source data.
- Debug failures.
- Validate before publishing.
- Reprocess a batch.
- Separate extraction from business transformations.

### Example star schema

**DimCustomer**

| CustomerKey | CustomerID | Name | City |
|---:|---:|---|---|
| 1 | C101 | Amit | Pune |
| 2 | C102 | Neha | Mumbai |

**DimDate**

| DateKey | FullDate | Month | Year |
|---:|---|---:|---:|
| 20261229 | 2026-12-29 | 12 | 2026 |

**FactSales**

| OrderID | CustomerKey | DateKey | Amount |
|---:|---:|---:|---:|
| 101 | 1 | 20261229 | 1200 |

Fact table = measurable events. Dimension table = descriptive context.

### Business key vs surrogate key

- Business key: source identifier, e.g. `C101`.
- Surrogate key: warehouse-generated identifier, e.g. `CustomerKey = 1`.
- Surrogate keys allow multiple historical versions of the same business entity.

### Example daily production workflow

1. Receive source files.
2. Register batch ID.
3. Validate file and schema.
4. Load raw rows.
5. Clean and validate.
6. Update dimensions.
7. Resolve surrogate keys.
8. Load facts.
9. Reconcile row counts.
10. Archive files.
11. Publish success/failure status.

### Audit table example

```sql
CREATE TABLE dbo.ETL_Audit
(
    BatchID BIGINT IDENTITY(1,1) PRIMARY KEY,
    PackageName NVARCHAR(200),
    StartTime DATETIME2,
    EndTime DATETIME2,
    SourceRows INT,
    InsertedRows INT,
    RejectedRows INT,
    Status NVARCHAR(30),
    ErrorMessage NVARCHAR(2000)
);
```

### Full load vs incremental load

| Full load | Incremental load |
|---|---|
| Process all source rows | Process changed/new rows |
| Simpler initial design | Requires change detection |
| Can be expensive | Usually reduces repeated work |
| Useful for small datasets | Useful for growing datasets |

Incremental methods include:
- ModifiedDate watermark.
- SQL Server Change Tracking.
- Change Data Capture.
- Source-provided change flags.
- Comparing hashes or keys.

Do not use a timestamp watermark blindly if late-arriving or backdated records are possible.

---

## 8. Control Flow tasks

### Execute SQL Task

Run SQL statements or stored procedures.

Examples:
- Prepare staging table.
- Call `usp_LoadFactSales`.
- Insert audit record.
- Retrieve maximum processed date.

Common settings:
- ConnectionType.
- Connection.
- SQLStatement.
- ResultSet.
- Parameter Mapping.
- Result Set mapping.

### File System Task

Perform file operations:
- Copy.
- Move.
- Rename.
- Delete.
- Create directory.

Typical flow:
`C:\SSISDemo\Incoming\sales.csv`
→ load
→ `C:\SSISDemo\Archive\sales_20261229.csv`

Do not archive until load and reconciliation succeed.

### Execute Process Task

Run external programs or scripts. Examples:
- Python script.
- Command-line utility.
- Executable.

Check executable path, arguments, working directory, permissions and exit codes.

### Sequence Container

Group related tasks logically.

```mermaid
flowchart TD
    A[Sequence: Load Sales] --> B[Prepare]
    A --> C[Load]
    A --> D[Validate]
```

### Foreach Loop Container

Process a collection, commonly multiple files.

Example:
- Folder: `C:\SSISDemo\Incoming`
- Files: `*.csv`
- Retrieve: Fully qualified
- Map index 0 to `User::CurrentFile`

Use a connection manager expression so its ConnectionString uses the variable.

```text
@[User::CurrentFile]
```

This is an SSIS expression for a variable reference.

### For Loop Container

Repeat based on an expression.

```text
InitExpression:  @Counter = 1
EvalExpression:  @Counter <= 3
AssignExpression: @Counter = @Counter + 1
```

Create `User::Counter` as an integer variable first.

Difference:
- Foreach: iterate over a collection of files/items.
- For Loop: iterate based on an explicit condition.

---

## 9. Variables and expressions

Variables hold values that may change during package execution.

Examples:
- `User::CurrentFile`
- `User::RowCount`
- `User::BatchID`
- `User::LoadDate`
- `User::ArchivePath`

### Variables vs parameters

| Variables | Parameters |
|---|---|
| Can change during execution | Usually supplied as configuration input |
| Used for runtime state | Used for environment-specific configuration |
| Can be scoped | Project or package configuration |

### Dynamic filename example

```text
"C:\\SSISDemo\\Archive\\sales_"
+ (DT_WSTR,4)YEAR(GETDATE())
+ RIGHT("0" + (DT_WSTR,2)MONTH(GETDATE()),2)
+ RIGHT("0" + (DT_WSTR,2)DAY(GETDATE()),2)
+ ".csv"
```

This illustrates SSIS expression syntax; test it in the expression builder before using it.

### Current date

```text
GETDATE()
```

Returns current date and time in SSIS expressions.

[Microsoft SSIS expressions and GETDATE examples](https://learn.microsoft.com/en-us/sql/integration-services/expressions/integration-services-ssis-expressions)

### Common variable mistake

Creating a variable in the wrong scope can make it unavailable in a task or wizard. Check the Scope column in the Variables window.

---

## 10. Slowly Changing Dimensions (SCD)

SCD is a data warehouse concept, not exclusive to SSIS.

Imagine customer C101 lives in Pune in January and moves to Mumbai in February.

### SCD Type 0 — Keep original

Never update the historical value.

| CustomerID | City |
|---|---|
| C101 | Pune |

Use when the original value should remain unchanged.

### SCD Type 1 — Overwrite

Update existing value without preserving previous value.

Before:

| CustomerID | City |
|---|---|
| C101 | Pune |

After:

| CustomerID | City |
|---|---|
| C101 | Mumbai |

Use for corrections where historical values are not needed.

### SCD Type 2 — Preserve history

Expire the previous row and insert a new version.

| CustomerKey | CustomerID | City | StartDate | EndDate | IsCurrent |
|---:|---|---|---|---|---:|
| 1 | C101 | Pune | 2026-01-01 | 2026-02-01 | 0 |
| 2 | C101 | Mumbai | 2026-02-01 | NULL | 1 |

Here the end date is exclusive. Use one consistent interval convention.

### SCD Type 3 — Keep limited previous value

| CustomerID | CurrentCity | PreviousCity |
|---|---|---|
| C101 | Mumbai | Pune |

Stores limited history in additional columns.

### SQL dimension example

```sql
CREATE TABLE dbo.DimCustomer
(
    CustomerKey INT IDENTITY(1,1) PRIMARY KEY,
    CustomerID NVARCHAR(20) NOT NULL,
    CustomerName NVARCHAR(100),
    City NVARCHAR(50),
    StartDate DATETIME2 NOT NULL,
    EndDate DATETIME2 NULL,
    IsCurrent BIT NOT NULL
);

CREATE UNIQUE INDEX UX_DimCustomer_Current
ON dbo.DimCustomer(CustomerID)
WHERE IsCurrent = 1;
```

### How SSIS SCD wizard works

1. Add an OLE DB Source with incoming customer data.
2. Add Slowly Changing Dimension transformation.
3. Select SQL Server connection and target dimension.
4. Map incoming CustomerID to target CustomerID.
5. Set CustomerID as Business Key.
6. Choose attribute change type:
   - Changing attribute = Type 1.
   - Historical attribute = Type 2.
   - Fixed attribute = unexpected changes should be flagged.
7. Configure current/expired row identification.
8. Finish wizard.
9. Inspect generated components and paths.
10. Test new, changed and unchanged rows.

### Screenshot reference — SCD wizard and generated pipeline

[Microsoft: Slowly Changing Dimension Transformation](https://learn.microsoft.com/en-us/sql/integration-services/data-flow/transformations/slowly-changing-dimension-transformation)

[Microsoft: Configure outputs using the SCD wizard](https://learn.microsoft.com/en-us/sql/integration-services/data-flow/transformations/configure-outputs-using-the-slowly-changing-dimension-wizard)

### Your specific SCD problem: Start Date, End Date and date variable

You previously encountered a disabled Next button and a warning that a date variable must be selected.

Check the following in order:

1. Source has at least one mapped business key.
2. At least one non-key column is configured as **Historical attribute**.
3. Target table has suitable date/time columns for StartDate and EndDate.
4. Create a package-level variable:
   - Name: `LoadDate`
   - Data type: `DateTime`
   - Initial value: valid date/time.
5. If you want dynamic current date, configure its expression as `GETDATE()` using the variable properties and EvaluateAsExpression.
6. Reopen or refresh the wizard if the variable was created after the dialog opened.
7. Select StartDate, EndDate and the compatible date variable.
8. Ensure target metadata is refreshed if table columns were added after the destination/connection was configured.
9. Finish and inspect the generated pipeline.

Do not assume a literal SQL default automatically supplies the wizard's variable selection.

The wizard can use a current-row indicator instead of two date columns. This may be simpler for an initial exercise, but date ranges are valuable for historical fact-to-dimension matching.

[Official Historical Attribute Options screen and settings](https://learn.microsoft.com/en-us/sql/integration-services/data-flow/transformations/historical-attribute-options-slowly-changing-dimension-wizard)

### SCD wizard generated paths

| Output | Meaning |
|---|---|
| New Output | Insert new dimension member |
| Changing Attributes Updates | Type 1 update |
| Historical Attribute Inserts | Expire old row and insert new version |
| Fixed Attribute Output | Unexpected fixed attribute change |
| Unchanged Output | No change |

### Production note

The built-in SCD wizard is excellent for learning. For large dimensions, many teams use set-based SQL MERGE-like logic, staged comparisons or stored procedures instead of row-by-row updates. If using MERGE, understand concurrency and correctness issues; separate UPDATE/INSERT statements in a controlled transaction can be preferable.

---

## 11. Event handlers and error handling

Event handlers react to runtime events.

| Event | Example use |
|---|---|
| OnPreExecute | Prepare logging |
| OnPostExecute | Record completion |
| OnError | Capture error details |
| OnTaskFailed | Run failure workflow |

### Basic error handling design

```mermaid
flowchart TD
    A[Load data] -->|Success| B[Validate]
    A -->|Failure| C[Log error]
    C --> D[Notify operator]
```

Useful system variables include:
- `System::ErrorDescription`
- `System::SourceName`
- `System::PackageName`
- `System::StartTime`

Check event handler scope: package-level handlers may receive events propagated from child tasks. Avoid duplicate logging.

### Parent-child packages

Example:

```text
Master.dtsx
├── Execute Package Task → LoadCustomers.dtsx
├── Execute Package Task → LoadProducts.dtsx
└── Execute Package Task → LoadSales.dtsx
```

Benefits:
- Reuse.
- Easier debugging.
- Smaller packages.
- Separation of responsibilities.

Use project references or appropriate package deployment configuration and pass parameters explicitly where possible.

---

## 12. Blocking, semi-blocking and non-blocking

These categories explain how transformations handle buffers.

| Category | Typical behavior | Example |
|---|---|---|
| Non-blocking | Processes rows without waiting for the complete input | Derived Column |
| Semi-blocking | Creates new buffers or combines input streams | Union All, Merge Join |
| Blocking | Requires substantial/all input before output | Sort, Aggregate |

Exact behavior depends on component implementation. The classification is a learning model, not a guarantee that every component buffers identically.

### Why it matters

Large sorts and aggregations can increase memory usage, disk spill and latency. Push suitable operations into a database where it makes sense.

---

## 13. Performance tuning

### Beginner rules

1. Select only required columns.
2. Avoid `SELECT *` in production extraction.
3. Filter early.
4. Use suitable data types and lengths.
5. Use OLE DB Destination fast-load mode where appropriate.
6. Avoid unnecessary Sort transformations.
7. Prefer set-based SQL for large updates.
8. Index lookup and business-key columns appropriately.
9. Measure row counts and execution times.
10. Test with realistic data volumes.

### Example

Bad extraction:

```sql
SELECT * FROM dbo.Orders;
```

Better:

```sql
SELECT OrderID, CustomerID, OrderDate, Amount
FROM dbo.Orders
WHERE OrderDate >= ?;
```

Configure parameters according to the source provider and SSIS component.

### Common errors

| Error | Likely cause | Fix |
|---|---|---|
| Truncation | Column length too small | Increase source/target width |
| Cannot convert value | Invalid source data | Validate or redirect errors |
| Metadata mismatch | Source schema changed | Refresh component metadata |
| Login failed | Wrong authentication | Test connection |
| File not found | Wrong path/permissions | Verify execution account access |
| Duplicate key | Repeated load or bad source | Add deduplication/idempotency |
| SCD Next disabled | Missing configuration | Check business key, historical attribute, date variable |

### Idempotency

A pipeline is idempotent when rerunning the same batch does not create incorrect duplicate results.

Methods:
- Unique business keys.
- Batch IDs.
- Delete-and-reload for controlled staging batches.
- Upsert logic.
- Transaction and restart design.

---

## 14. Deployment and scheduling

### Build

1. Right-click the SSIS project.
2. Select Build.
3. Check output.
4. Locate generated `.ispac`.

### Deploy

1. Connect SSMS to the appropriate SQL Server instance.
2. Ensure Integration Services Catalog (`SSISDB`) is available/configured.
3. Deploy the project using the deployment wizard.
4. Configure project/package parameters.
5. Configure environments if needed.
6. Execute and inspect reports.

### Environment example

| Parameter | Development | Production |
|---|---|---|
| ServerName | DEV-SQL | PROD-SQL |
| DatabaseName | SSIS_Demo | SalesDW |
| InputPath | Dev folder | Production share |

### SQL Server Agent

SQL Server Agent availability depends on SQL Server edition and environment. For example, local editions without Agent need an alternative scheduler for practice.

Typical job:
1. Create new job.
2. Add SSIS package execution step.
3. Select SSIS Catalog package.
4. Configure schedule.
5. Configure failure notification.
6. Test job manually.
7. Check job history and SSISDB execution reports.

```mermaid
flowchart LR
    A[Schedule] --> B[SQL Agent job]
    B --> C[SSISDB package execution]
    C --> D[SQL warehouse]
    C --> E[Execution logs]
```

---

## 15. SSIS vs other data engineering tools

These tools overlap but are not identical. Some orchestrate pipelines, some transform data, and some provide broader cloud platforms.

| Tool | Main style | Typical environment | Best starting use |
|---|---|---|---|
| SSIS | Visual ETL + workflow | Microsoft/Windows/SQL Server | On-prem SQL and file integration |
| Azure Data Factory | Cloud orchestration + data movement | Azure | Cloud pipelines and scheduling |
| Informatica PowerCenter / IDMC | Enterprise integration | Enterprise/hybrid/cloud | Complex enterprise integration |
| Talend | Integration/ETL platform | Java-based/cloud offerings | Data integration workflows |
| Pentaho Data Integration (Kettle) | Visual ETL | On-prem/hybrid | Batch ETL and transformations |
| Apache NiFi | Flow-based data movement | Self-hosted/distributed | Routing and streaming-style ingestion |
| Apache Airflow | Workflow orchestration | Python/cloud/on-prem | Scheduling dependent tasks |
| dbt | SQL transformation | Warehouse/lakehouse | Analytics models and testing |
| PySpark | Distributed data processing | Spark platforms | Large-scale transformation |
| Microsoft Fabric Data Factory | Integrated cloud data pipelines | Microsoft Fabric | Unified analytics platform |

### Feature comparison (conceptual, not benchmark results)

| Feature | SSIS | ADF | dbt | Airflow | PySpark |
|---|---|---|---|---|---|
| Visual designer | Strong | Strong | Limited | Limited | No |
| Main language | Visual + SQL/C# | Visual + expressions | SQL | Python | Python/SQL |
| Orchestration | Yes | Yes | Limited workflow scope | Strong | Not primary role |
| Distributed compute | Not primary model | Via services | Warehouse dependent | Via external systems | Core capability |
| SQL transformation | Yes | Yes | Core | External tasks | Yes |
| Local learning | Good | Cloud-oriented | Possible with supported adapter | Possible | Possible |
| Main strength | Traditional ETL | Cloud integration | Analytics engineering | Workflow scheduling | Big data processing |

### Mapping SSIS knowledge to modern tools

| SSIS | Equivalent concept elsewhere |
|---|---|
| Control Flow | Airflow DAG / ADF pipeline |
| Data Flow Task | Transformation job / mapping |
| Connection Manager | Linked service / connection |
| Variable | Runtime parameter/state |
| Execute SQL Task | SQL activity/operator |
| Conditional Split | Filter/branch/CASE |
| Lookup | Join/reference lookup |
| Foreach Loop | ForEach activity / loop |
| SQL Agent | Scheduler/orchestrator |
| SSISDB | Deployment and execution management |

These are conceptual equivalents, not exact feature replacements.

### ETL vs orchestration vs transformation

```mermaid
flowchart TD
    A[Airflow / ADF orchestration] --> B[Copy or ingest data]
    B --> C[dbt SQL models or Spark transformations]
    C --> D[Warehouse]
    D --> E[BI reports]
```

A modern pipeline can use multiple tools together rather than choosing one tool for everything.

### What should a beginner learn first?

Recommended order:
1. SQL fundamentals.
2. ETL concepts and data modeling.
3. SSIS basics.
4. Python.
5. Azure Data Factory.
6. PySpark and Databricks.
7. Orchestration and cloud fundamentals.
8. dbt concepts.

Do not treat SSIS as a replacement for SQL or Python. It is one part of the data engineering toolkit.

---

## 16. Interview questions

### Q1. What is SSIS?
Microsoft's integration platform for creating data movement, transformation and workflow packages.

### Q2. Difference between Control Flow and Data Flow?
Control Flow controls task execution. Data Flow processes rows and columns.

### Q3. Difference between Merge and Union All?
Merge requires sorted inputs and combines two sorted datasets. Union All appends multiple inputs without requiring sorting.

### Q4. Conditional Split vs Multicast?
Conditional Split routes each row to a matching output. Multicast copies rows to multiple outputs.

### Q5. Lookup vs Merge Join?
Lookup searches reference data and returns matching columns. Merge Join combines two sorted datasets using join logic.

### Q6. What is SCD Type 2?
Preserves historical attribute values by expiring the old dimension row and inserting a new version.

### Q7. What is a business key?
A source-system identifier used to identify a business entity.

### Q8. What is a surrogate key?
A warehouse-generated identifier for a dimension row/version.

### Q9. What is a blocking transformation?
A component such as Sort that needs substantial/all input before releasing output.

### Q10. How do you handle rejected records?
Redirect or isolate invalid records, store reason and batch ID, then investigate/reprocess.

### Q11. How do you prevent duplicate loads?
Use idempotent logic, unique constraints, batch tracking and appropriate upsert or reload design.

### Q12. How do you deploy SSIS?
Build project to ISPAC, deploy to SSISDB, configure parameters/environments and schedule execution where supported.

---

## 17. Practical assignments

### Assignment 1 — Basic load
- Create 10-row sales CSV.
- Load into SQL staging.
- Verify count and totals.

### Assignment 2 — Clean data
- Add invalid numeric values.
- Separate valid and rejected rows.
- Store reject reason.

### Assignment 3 — Multiple files
- Create Pune.csv, Mumbai.csv and Nashik.csv.
- Use Foreach Loop.
- Load all files.
- Archive after successful processing.

### Assignment 4 — Lookup
- Create DimCustomer.
- Add CustomerID to sales.
- Retrieve CustomerKey using Lookup.
- Separate unmatched customers.

### Assignment 5 — SCD Type 1
- Change customer spelling.
- Overwrite existing dimension row.

### Assignment 6 — SCD Type 2
- Change customer city.
- Expire old record.
- Insert new version.
- Confirm exactly one current row per customer.

```sql
SELECT CustomerID, COUNT(*) AS CurrentCount
FROM dbo.DimCustomer
WHERE IsCurrent = 1
GROUP BY CustomerID
HAVING COUNT(*) <> 1;
```

### Assignment 7 — Production-style package
Build:

```text
MasterSalesETL.dtsx
├── Prepare batch
├── Load raw files
├── Validate
├── Update dimensions
├── Load facts
├── Reconcile
├── Archive
└── Audit status
```

---

## 18. Recommended learning plan

| Day | Topic | Practical outcome |
|---:|---|---|
| 1 | ETL, SSIS interface | Understand tabs and package |
| 2 | CSV to SQL | First working pipeline |
| 3 | Data types and errors | Valid/rejected rows |
| 4 | Derived Column, Split, Lookup | Transformation practice |
| 5 | Merge, Union, Aggregate | Combine datasets |
| 6 | Execute SQL and variables | Dynamic workflow |
| 7 | Foreach and file archive | Multi-file processing |
| 8 | Dimensions, facts, SCD | Warehouse loading |
| 9 | Logging and performance | Debuggable package |
| 10 | Deployment and scheduling | End-to-end demonstration |

### What to demonstrate in a fresher interview

Be ready to explain one project end to end:
- Business requirement.
- Sources and target.
- Data quality checks.
- Transformations used.
- Error handling.
- Row-count reconciliation.
- Incremental strategy.
- Deployment and monitoring.

Do not claim production experience from a practice project. Describe it honestly as a hands-on learning project.

---

## 19. Screenshot index — official Microsoft visual walkthroughs

The following are web-based references, not embedded image files. Open each page and locate the screenshot described.

| # | Screen to inspect | Official link |
|---:|---|---|
| 1 | SSIS project and designer layout | [Basic SSIS package tutorial](https://learn.microsoft.com/en-us/sql/integration-services/load-data-to-sql-database-with-ssis) |
| 2 | Dragging Data Flow Task | [Add Data Flow Task](https://learn.microsoft.com/en-us/sql/integration-services/lesson-1-4-adding-a-data-flow-task-to-the-package) |
| 3 | Flat File connection setup | [Flat File connection manager lesson](https://learn.microsoft.com/en-us/sql/integration-services/lesson-1-2-adding-and-configuring-a-flat-file-connection-manager) |
| 4 | Flat File Source editor | [Configure Flat File Source](https://learn.microsoft.com/en-us/sql/integration-services/lesson-1-5-adding-and-configuring-the-flat-file-source) |
| 5 | Source, destination and editor screens | [Basic package tutorial](https://learn.microsoft.com/en-us/sql/integration-services/load-data-to-sql-database-with-ssis) |
| 6 | Derived Column configuration | [Derived Column reference](https://learn.microsoft.com/en-us/sql/integration-services/data-flow/transformations/derived-column-transformation) |
| 7 | Conditional Split settings | [Conditional Split reference](https://learn.microsoft.com/en-us/sql/integration-services/data-flow/transformations/conditional-split-transformation) |
| 8 | SCD wizard output and generated components | [SCD transformation](https://learn.microsoft.com/en-us/sql/integration-services/data-flow/transformations/slowly-changing-dimension-transformation) |
| 9 | SCD Start/End date options | [Historical Attribute Options](https://learn.microsoft.com/en-us/sql/integration-services/data-flow/transformations/historical-attribute-options-slowly-changing-dimension-wizard) |

## Final mental model

```text
Control Flow = WHEN and IN WHAT ORDER?
Data Flow    = WHAT HAPPENS TO EACH ROW?
Connection   = WHERE IS THE DATA?
Variable     = WHAT CHANGES AT RUNTIME?
Parameter    = WHAT CAN BE CONFIGURED?
Staging      = WHERE DO WE PREPARE DATA?
Warehouse    = WHERE DO WE STORE ANALYTICAL DATA?
Scheduler    = WHEN DOES IT RUN AUTOMATICALLY?
```

**Start with one working pipeline, inspect the output after every step, then add transformations and automation gradually.**
