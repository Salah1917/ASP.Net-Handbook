# 05. Databases — Day 2: Relationships, JOINs & Normalization

> **Topic 05** is split into three study days:
> [Day 1: SQL Fundamentals](sql-fundamentals.md) → [Day 2: Relationships, JOINs & Normalization](relationships-and-joins.md) → [Day 3: Indexes, Transactions & Advanced Queries](indexes-transactions-and-advanced.md)
>
> Today: how tables relate to each other through foreign keys, how to combine them with JOINs, and how to organize your schema to avoid redundancy with normalization.

Day 1 gave you single-table CRUD. The real power of a relational database is the *relational* part — connecting tables so you can ask questions like "show me every customer and all the orders they placed." Today you learn exactly how that works.

---

## Foreign Keys — Linking Tables

A **foreign key** (FK) is a column in one table that points to the primary key of another. It enforces a rule: every value in the FK column *must* exist in the referenced table, or the row is rejected. This prevents orphaned data — you can't have an order that belongs to a nonexistent customer.

```sql
CREATE TABLE Customers (
    Id    INT IDENTITY(1,1) PRIMARY KEY,
    Name  NVARCHAR(100) NOT NULL,
    Email NVARCHAR(200) NOT NULL UNIQUE
);

CREATE TABLE Orders (
    Id         INT IDENTITY(1,1) PRIMARY KEY,
    CustomerId INT NOT NULL,
    OrderDate  DATETIME2 DEFAULT GETDATE(),
    CONSTRAINT FK_Orders_Customers FOREIGN KEY (CustomerId)
        REFERENCES Customers(Id)
);
```

The `CONSTRAINT` line names the foreign key — naming constraints is a good habit; it makes error messages readable ("FK_Orders_Customers failed" tells you exactly which relationship broke).

```sql
-- This works: Customer 1 exists
INSERT INTO Orders (CustomerId) VALUES (1);

-- This fails: Customer 99 does not exist
INSERT INTO Orders (CustomerId) VALUES (99);
-- Error: The INSERT statement conflicted with the FOREIGN KEY constraint "FK_Orders_Customers"
```

---

## The Three Relationship Types (Database Version)

From OOP Day 3 you learned association, aggregation, and composition. In the database, those map to three structural patterns:

### One-to-Many (most common)

One customer has many orders. One author has many books. The FK lives on the "many" side:

```
Customers  1 ──────< *  Orders
   (PK) Id                  (FK) CustomerId → Customers.Id
```

### Many-to-Many

An order contains many products; a product appears in many orders. You can't put an FK in both tables — you need a **junction table** (also called a bridge or linking table):

```
Orders   1 ──────< * OrderLines * >────── 1 Products
   (PK) Id    (FK) OrderId → Orders.Id   (FK) ProductId → Products.Id
                                         Quantity
```

The junction table (`OrderLines`) holds the FKs to both sides, plus any attributes of the relationship (like `Quantity`).

### One-to-One (rare)

One row in table A corresponds to exactly one row in table B. Implemented with a unique foreign key or by sharing the same primary key:

```sql
CREATE TABLE UserProfiles (
    UserId INT PRIMARY KEY REFERENCES Users(Id),
    Bio    NVARCHAR(500)
);
```

---

## JOINs — Combining Tables

A `SELECT` on one table is simple. Real queries need data from *multiple* tables — that's what `JOIN` is for.

### INNER JOIN — Only Matching Rows

Returns rows where there is a match in **both** tables. Customers with no orders are excluded, and orders without customers (shouldn't exist with a FK) are excluded too.

```sql
SELECT c.Name, o.Id AS OrderId, o.OrderDate
FROM Customers c
INNER JOIN Orders o ON o.CustomerId = c.Id;
```

### LEFT JOIN — All from Left, Matching from Right

Returns **all** rows from the left table, with `NULL` in the right-table columns when there is no match. Customers with no orders still appear — their `OrderId` and `OrderDate` are `NULL`.

```sql
SELECT c.Name, o.Id AS OrderId, o.OrderDate
FROM Customers c
LEFT JOIN Orders o ON o.CustomerId = c.Id;
```

### RIGHT JOIN — All from Right, Matching from Left

The mirror of `LEFT JOIN`. Rarely used — you can almost always rewrite it as a `LEFT JOIN` by swapping the table order.

```sql
SELECT c.Name, o.Id AS OrderId
FROM Orders o
RIGHT JOIN Customers c ON c.Id = o.CustomerId;
-- equivalent to the LEFT JOIN above, just written differently
```

### Visual Summary

```
INNER JOIN         LEFT JOIN            RIGHT JOIN
Only A ∩ B         All A + matching B   Matching A + all B

   [A]               [██A]                 [A]
 ∩  ║              +    ║               ║    + [██B]
   [B]               [  B]                 [  ]
```

**Practical rule:** start with `INNER JOIN`. Switch to `LEFT JOIN` when you need rows from the main table even if the related table has no matches. You'll rarely reach for `RIGHT JOIN`.

### JOINs in the Bookstore Schema

```sql
-- Every book with its author's name
SELECT b.Title, b.Price, a.Name AS Author
FROM Books b
INNER JOIN Authors a ON a.Id = b.AuthorId;

-- Authors who have no books (LEFT JOIN)
SELECT a.Name, COUNT(b.Id) AS BookCount
FROM Authors a
LEFT JOIN Books b ON b.AuthorId = a.Id
GROUP BY a.Id, a.Name;
```

---

## Normalization

Normalization is the process of organizing tables to **reduce redundancy** and **prevent anomalies** — update and delete bugs caused by duplicated data. The first three normal forms cover 99% of real-world needs.

### 1NF — Atomic Values, No Repeating Groups

Every column holds exactly one value. No comma-separated lists, no arrays, no repeating columns.

```sql
-- ❌ Violates 1NF — Orders column has multiple values
| Id | Name  | Orders          |
|----|-------|-----------------|
| 1  | Ahmed | 101, 102, 103   |

-- ✅ 1NF — one row per order
| Id | Name  | OrderId |
|----|-------|---------|
| 1  | Ahmed | 101     |
| 1  | Ahmed | 102     |
| 1  | Ahmed | 103     |
```

### 2NF — No Partial Dependencies

Every non-key column depends on the **entire** primary key. This mainly matters with composite keys (multi-column PKs). With a single-column primary key, 2NF is automatically satisfied.

### 3NF — No Transitive Dependencies

No non-key column depends on another non-key column. If `ZipCode` determines `City`, extract that relationship into its own table.

```sql
-- ❌ City depends on ZipCode, not directly on Customer Id (transitive dependency)
CREATE TABLE Customers (
    Id      INT PRIMARY KEY,
    ZipCode NVARCHAR(10),
    City    NVARCHAR(100)
);

-- ✅ Extracted — ZipCode → City lives in its own table
CREATE TABLE ZipCodes (
    ZipCode NVARCHAR(10) PRIMARY KEY,
    City    NVARCHAR(100)
);

CREATE TABLE Customers (
    Id      INT PRIMARY KEY,
    ZipCode NVARCHAR(10) REFERENCES ZipCodes(ZipCode)
);
```

**The practical takeaway:** you don't need to formally check every normal form — just ask: "am I repeating data across rows, and does changing one copy require updating every other copy?" If yes, split the table.

---

## Practice Checkpoint

Using the `Authors` / `Books` schema from Day 1 (add more tables as needed):

1. **Add foreign keys** — rewrite the `Books` table with a proper `FOREIGN KEY` constraint to `Authors`.
2. **INNER JOIN** — list every book with its author name.
3. **LEFT JOIN** — list every author with their book count, including authors with zero books.
4. **Many-to-many** — create a `Genres` table and a `BookGenres` junction table; insert data; query every book with its genres.
5. **Normalization audit** — take a flat table you've used before and identify any 1NF or 3NF violations; split it into proper tables.

---

## What Comes Next

JOINs work, but they can be slow on large tables — and transactions keep multiple operations atomic when failures happen mid-execution. Day 3 covers **indexes** (faster queries), **transactions** (data safety), and **advanced query patterns** (`GROUP BY`, `HAVING`, subqueries) that you'll use every day.

[→ Day 3: Indexes, Transactions & Advanced Queries](indexes-transactions-and-advanced.md)
