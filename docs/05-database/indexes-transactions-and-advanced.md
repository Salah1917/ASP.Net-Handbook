# 05. Databases — Day 3: Indexes, Transactions & Advanced Queries

> **Topic 05** is split into three study days:
> [Day 1: SQL Fundamentals](sql-fundamentals.md) → [Day 2: Relationships, JOINs & Normalization](relationships-and-joins.md) → [Day 3: Indexes, Transactions & Advanced Queries](indexes-transactions-and-advanced.md)
>
> Today: making queries fast with indexes, keeping data safe with transactions, and mastering advanced query patterns.

Day 1 gave you CRUD. Day 2 gave you JOINs and normalization. Today you learn the tools that turn a *correct* database into a *performant, reliable* one — and a few query patterns that come up in every real application.

---

## Indexes — Faster Queries

An **index** is a data structure (think: a sorted lookup table) that lets the database find rows without scanning the entire table. Without an index, a `WHERE Email = '...'` query reads every row — on a table with millions of rows, that takes seconds. With an index, it takes milliseconds.

### How an Index Works (Intuition)

Without an index, the database does a **full table scan** — it reads every row to find matches. An index is like a book's index at the back: instead of reading the whole book to find "transactions," you look it up in the index and jump straight to page 247.

### Clustered vs Non-Clustered

| | Clustered Index | Non-Clustered Index |
|---|-----------------|---------------------|
| What it does | Sorts the actual rows on disk by this key | Builds a separate lookup structure pointing to the rows |
| One per table | Yes (exactly one) | Many (up to 999 in SQL Server) |
| Created automatically | Yes — on the `PRIMARY KEY` | No — you create them explicitly |
| When to add manually | — | On columns used in `WHERE`, `JOIN`, or `ORDER BY` |

```sql
-- Non-clustered index on Email (frequently searched)
CREATE INDEX IX_Customers_Email ON Customers(Email);

-- Non-clustered index on Orders by CustomerId (used in JOINs)
CREATE INDEX IX_Orders_CustomerId ON Orders(CustomerId);

-- Composite index (covers queries filtering on two columns together)
CREATE INDEX IX_OrderLines_OrderProduct
    ON OrderLines(OrderId, ProductId);
```

### When to Add an Index

- A column appears in `WHERE` clauses frequently.
- A column is used in `JOIN` conditions.
- A column is used in `ORDER BY`.

### When Not To

- **Small tables** (< 1,000 rows) — the overhead isn't worth it; a full scan is fast enough.
- **Columns that change frequently** and are rarely queried — each `INSERT`/`UPDATE` must also update the index.
- **Low-selectivity columns** (e.g., a `Gender` column with only 2 values) — the index barely narrows the search.

### Checking If an Index Is Used

SQL Server's `SET STATISTICS IO ON` and execution plans (`EXPLAIN`) tell you whether the optimizer chose your index or fell back to a scan. In SSMS, press `Ctrl+M` to include the actual execution plan before running a query.

---

## Transactions — All-or-Nothing

A **transaction** is a group of operations that either *all succeed* or *all fail* — no partial updates. This is essential for data integrity: if your code crashes between two related `UPDATE` statements, the database shouldn't be left half-updated.

```sql
BEGIN TRANSACTION;

UPDATE Accounts SET Balance = Balance - 100 WHERE Id = 1;
UPDATE Accounts SET Balance = Balance + 100 WHERE Id = 2;

-- Everything worked:
COMMIT;

-- Something failed — undo everything:
-- ROLLBACK;
```

### ACID Properties

Every transaction in a relational database is **ACID**:

| Property | Meaning |
|----------|---------|
| **Atomicity** | All operations in the transaction succeed, or all are rolled back |
| **Consistency** | The database moves from one valid state to another — constraints are always enforced |
| **Isolation** | Concurrent transactions don't interfere with each other |
| **Durability** | Once committed, the data survives crashes — it's written to disk |

You don't need to memorize isolation levels right now — just know that SQL Server uses locks (or row versioning) to keep concurrent transactions from reading dirty data, and that being explicit (`BEGIN`/`COMMIT`/`ROLLBACK`) is always better than relying on defaults.

### A Practical Pattern

```sql
BEGIN TRANSACTION;

IF NOT EXISTS (SELECT 1 FROM Customers WHERE Id = @CustomerId)
BEGIN
    ROLLBACK;
    THROW 50001, 'Customer not found.', 1;
END

INSERT INTO Orders (CustomerId) VALUES (@CustomerId);

-- Capture the new order's Id
DECLARE @OrderId INT = SCOPE_IDENTITY();

INSERT INTO OrderLines (OrderId, ProductId, Quantity)
VALUES (@OrderId, @ProductId, @Quantity);

COMMIT;
```

If any step fails — customer doesn't exist, constraint violation, connection lost — `ROLLBACK` undoes everything. No half-created orders in the database.

---

## Advanced Query Patterns

### GROUP BY with HAVING

`GROUP BY` groups rows so aggregates (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`) work per group. `HAVING` filters *after* grouping (unlike `WHERE`, which filters *before*).

```sql
-- Customers with more than 3 orders
SELECT CustomerId, COUNT(*) AS OrderCount
FROM Orders
GROUP BY CustomerId
HAVING COUNT(*) > 3;
```

The order matters: `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY`.

### Subqueries

A subquery is a `SELECT` inside another `SELECT`. Used for comparisons, filters, and derived tables.

```sql
-- Books more expensive than the average
SELECT Title, Price
FROM Books
WHERE Price > (SELECT AVG(Price) FROM Books);

-- Customers who placed at least one order (without duplicates)
SELECT Name
FROM Customers
WHERE Id IN (SELECT DISTINCT CustomerId FROM Orders);
```

### ISNULL / COALESCE

Replace `NULL` with a meaningful value:

```sql
-- ISNULL (SQL Server specific)
SELECT Name, ISNULL(Phone, 'No phone') FROM Customers;

-- COALESCE (standard SQL, works everywhere — preferred)
SELECT Name, COALESCE(Phone, Email, 'No contact') FROM Customers;
```

### CASE — Conditional Logic Inside Queries

```sql
SELECT
    Title,
    Price,
    CASE
        WHEN Price < 30 THEN 'Budget'
        WHEN Price < 50 THEN 'Standard'
        ELSE 'Premium'
    END AS PriceTier
FROM Books;
```

### Common Table Expressions (CTEs)

A CTE (`WITH` clause) creates a temporary named result set — like a subquery, but readable and reusable within a single statement. Essential for complex reporting queries.

```sql
-- Monthly revenue for 2025
WITH MonthlyRevenue AS (
    SELECT
        YEAR(OrderDate) AS OrderYear,
        MONTH(OrderDate) AS OrderMonth,
        SUM(TotalAmount) AS Revenue
    FROM Orders
    WHERE YEAR(OrderDate) = 2025
    GROUP BY YEAR(OrderDate), MONTH(OrderDate)
)
SELECT * FROM MonthlyRevenue
ORDER BY OrderMonth;
```

CTEs also support **recursion** — useful for hierarchical data (org charts, category trees):

```sql
-- Recursive CTE: find all sub-categories under a parent
WITH CategoryTree AS (
    SELECT Id, Name, ParentId
    FROM Categories
    WHERE Name = 'Electronics'  -- the root

    UNION ALL

    SELECT c.Id, c.Name, c.ParentId
    FROM Categories c
    INNER JOIN CategoryTree ct ON c.ParentId = ct.Id
)
SELECT * FROM CategoryTree;
```

### Window Functions

Window functions perform calculations across a set of rows *without collapsing them* (unlike `GROUP BY`). They "slide" a window over the result and compute per row.

```sql
-- Rank customers by total spending, without losing individual rows
SELECT
    c.Name,
    SUM(o.TotalAmount) AS TotalSpent,
    RANK() OVER (ORDER BY SUM(o.TotalAmount) DESC) AS SpendingRank
FROM Customers c
INNER JOIN Orders o ON o.CustomerId = c.Id
GROUP BY c.Id, c.Name;
```

Common window functions:

| Function | Purpose |
|----------|---------|
| `ROW_NUMBER()` | Sequential number (no ties) |
| `RANK()` | Rank with gaps on ties |
| `DENSE_RANK()` | Rank without gaps on ties |
| `LAG(col, 1)` | Previous row's value |
| `LEAD(col, 1)` | Next row's value |

```sql
-- Compare each order to the previous order for the same customer
SELECT
    CustomerId,
    OrderDate,
    TotalAmount,
    LAG(TotalAmount) OVER (PARTITION BY CustomerId ORDER BY OrderDate) AS PrevOrderAmount
FROM Orders;
```

---

## Putting It Together — A Complex Query

Everything from all three days in one query — JOINs, aggregation, filtering, NULL handling, and conditional logic:

```sql
-- Top 5 customers by total order amount, including those with no orders
SELECT TOP 5
    c.Name,
    c.Email,
    ISNULL(SUM(p.Price * ol.Quantity), 0) AS TotalSpent,
    COUNT(DISTINCT o.Id) AS OrderCount
FROM Customers c
LEFT JOIN Orders o      ON o.CustomerId = c.Id
LEFT JOIN OrderLines ol ON ol.OrderId = o.Id
LEFT JOIN Products p    ON p.Id = ol.ProductId
GROUP BY c.Id, c.Name, c.Email
HAVING ISNULL(SUM(p.Price * ol.Quantity), 0) > 0
ORDER BY TotalSpent DESC;
```

Trace each line back to its section: table references and `LEFT JOIN` (Day 2), `SUM` / `COUNT` / `GROUP BY` (today), `ISNULL` (today), `ORDER BY` and `TOP` (Day 1). Type it, run it, and read the execution plan to verify your indexes are being used.

---

## Practice Checkpoint

1. **Index audit** — add an index on `Orders(CustomerId)` and compare the execution plan before and after.
2. **Transaction exercise** — write a transfer operation: begin transaction, debit account A, credit account B, commit. Add a balance check that rolls back if the debit would go negative.
3. **GROUP BY** — write a query showing each product's total units sold and total revenue, sorted by revenue descending.
4. **HAVING** — filter the above to show only products with more than 10 units sold.
5. **Subquery** — find every customer whose total spending is above the average.
6. **CTE** — write a CTE that calculates monthly revenue, then query it for the top 3 months.
7. **Window function** — rank all customers by total orders using `RANK()`.
8. **SQL practice** — the roadmap specifically recommends this: solve at least 10 problems from the [LeetCode SQL 50](https://leetcode.com/studyplan/top-sql-50/) list.

---

## What Comes Next

You can now write correct, fast, safe SQL. But writing raw SQL strings inside C# code is tedious and error-prone — there's no compile-time checking, no IntelliSense, and schema changes silently break your strings. **LINQ** gives you a type-safe, C#-native way to query collections and databases — the first step toward letting an ORM write the SQL for you.

[→ 06. LINQ](../06-linq.md)
