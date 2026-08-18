# 05. Databases — Day 1: SQL Fundamentals

> **Topic 05** is split into three study days:
> [Day 1: SQL Fundamentals](sql-fundamentals.md) → [Day 2: Relationships, JOINs & Normalization](relationships-and-joins.md) → [Day 3: Indexes, Transactions & Advanced Queries](indexes-transactions-and-advanced.md)
>
> Today: relational databases, tables, and the core SQL statements — the foundation every backend application stands on.

---

## Why Databases

Every real application persists data: users, orders, products, logs. You *could* store data in files or in-memory variables, but both fall apart immediately:

- **Variables** disappear when the program stops.
- **Files** have no structure, no way to query efficiently, and no protection against two users writing at once.

A **database management system** (DBMS) solves all three problems: it stores data permanently, enforces structure, and handles concurrent access safely. For ASP.NET applications, **MS SQL Server** is the primary choice — the roadmap's courses use it, and the .NET ecosystem is built around it.

---

## The Relational Model

A relational database stores data in **tables** (also called *relations*). Each table represents one concept — `Customers`, `Products`, `Orders` — and has:

- **Columns** (fields): the attributes — `Id`, `Name`, `Email`, `Price`.
- **Rows** (records): one row = one entity — a specific customer or product.
- **Primary key**: a column (or combination) that uniquely identifies each row — almost always an `INT IDENTITY` or `UNIQUEIDENTIFIER`.

```sql
CREATE TABLE Customers (
    Id        INT IDENTITY(1,1) PRIMARY KEY,
    Name      NVARCHAR(100) NOT NULL,
    Email     NVARCHAR(200) NOT NULL UNIQUE,
    CreatedAt DATETIME2 DEFAULT GETDATE()
);
```

### Common Data Types

| Type | Use |
|------|-----|
| `INT` | Whole numbers (IDs, counts) |
| `BIGINT` | Very large whole numbers |
| `DECIMAL(18,2)` | Exact money values (never use `FLOAT` for money) |
| `NVARCHAR(n)` | Variable-length Unicode text |
| `VARCHAR(n)` | Variable-length ASCII text |
| `DATETIME2` | Date and time |
| `BIT` | Boolean (0 or 1) |
| `UNIQUEIDENTIFIER` | GUIDs |

### Constraints

Constraints protect data integrity at the database level — they run before your application code even sees the row:

| Constraint | Purpose | Example |
|------------|---------|---------|
| `PRIMARY KEY` | Unique identifier for each row | `Id INT IDENTITY(1,1) PRIMARY KEY` |
| `FOREIGN KEY` | Points to another table's PK | Covered in Day 2 |
| `NOT NULL` | Column must have a value | `Name NVARCHAR(100) NOT NULL` |
| `UNIQUE` | No duplicate values allowed | `Email NVARCHAR(200) UNIQUE` |
| `DEFAULT` | Value when none is supplied | `CreatedAt DATETIME2 DEFAULT GETDATE()` |
| `CHECK` | Custom validation rule | `Price DECIMAL(18,2) CHECK (Price > 0)` |

---

## SQL Fundamentals

SQL (*Structured Query Language*) is the language you use to talk to the database. Every operation falls into four categories: read, create, update, delete.

### INSERT — Adding Data

```sql
INSERT INTO Customers (Name, Email)
VALUES ('Ahmed', 'ahmed@example.com');

-- Multiple rows at once
INSERT INTO Products (Name, Price)
VALUES
    ('C# Handbook', 39.99),
    ('ASP.NET Core Book', 49.99),
    ('Clean Architecture', 45.00);
```

### SELECT — Reading Data

```sql
-- Everything
SELECT * FROM Customers;

-- Specific columns only
SELECT Name, Email FROM Customers;

-- With a filter
SELECT * FROM Customers
WHERE Email = 'ahmed@example.com';

-- Ordered alphabetically
SELECT * FROM Customers
ORDER BY Name ASC;

-- Pagination (SQL Server syntax)
SELECT * FROM Customers
ORDER BY Id
OFFSET 10 ROWS FETCH NEXT 10 ROWS ONLY;
```

### UPDATE — Modifying Data

```sql
UPDATE Customers
SET Email = 'newemail@example.com'
WHERE Id = 1;
```

### DELETE — Removing Data

```sql
DELETE FROM Customers
WHERE Id = 1;
```

**The critical rule:** every `UPDATE` and `DELETE` *must* include a `WHERE` clause unless you intend to affect every row in the table. Forgetting `WHERE` is the single most common source of production data loss.

---

## Building a Small Schema

Let's practice with a concrete example — a bookstore. Create two tables:

```sql
CREATE TABLE Authors (
    Id   INT IDENTITY(1,1) PRIMARY KEY,
    Name NVARCHAR(100) NOT NULL
);

CREATE TABLE Books (
    Id       INT IDENTITY(1,1) PRIMARY KEY,
    Title    NVARCHAR(200) NOT NULL,
    Price    DECIMAL(18,2) NOT NULL CHECK (Price > 0),
    AuthorId INT NOT NULL
);
```

Now populate them:

```sql
INSERT INTO Authors (Name) VALUES ('Robert C. Martin'), ('Andrew Hunt');

INSERT INTO Books (Title, Price, AuthorId)
VALUES
    ('Clean Code', 39.99, 1),
    ('The Pragmatic Programmer', 49.99, 2),
    ('Clean Architecture', 45.00, 1);
```

Query them:

```sql
-- All books by Robert C. Martin
SELECT Title, Price
FROM Books
WHERE AuthorId = 1
ORDER BY Title;

-- Count how many books each author has
SELECT AuthorId, COUNT(*) AS BookCount
FROM Books
GROUP BY AuthorId;
```

`GROUP BY` groups rows by a column so aggregate functions (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`) operate per group instead of per table. You'll see more of this in Day 3.

---

## WHERE Clauses in Practice

The `WHERE` clause is how you filter rows. Beyond equality, you have a full set of comparison operators:

```sql
-- Comparison operators
SELECT * FROM Books WHERE Price > 40;
SELECT * FROM Books WHERE Price <= 39.99;
SELECT * FROM Books WHERE AuthorId <> 3;

-- Range
SELECT * FROM Books WHERE Price BETWEEN 40 AND 50;

-- Pattern matching
SELECT * FROM Books WHERE Title LIKE '%Clean%';

-- Multiple values
SELECT * FROM Books WHERE AuthorId IN (1, 2);

-- Null check
SELECT * FROM Books WHERE AuthorId IS NOT NULL;

-- Combining conditions
SELECT * FROM Books
WHERE Price > 30 AND AuthorId = 1;
```

---

## Practice Checkpoint

Type each exercise, run it, and fix your own mistakes:

1. **Create the schema** — write and run `CREATE TABLE` statements for `Authors` and `Books` as above.
2. **Basic inserts** — insert at least 5 books and 3 authors.
3. **Filtered select** — select all books cheaper than $45.
4. **Update** — change the price of one book.
5. **Delete** — remove the most expensive book.
6. **GROUP BY** — write a query that counts how many books each author has written.

Rules of practice: type every line yourself, run after every small change, and read every error message out loud before fixing it.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md) — pick **one** course to follow through, and solve at least a few of the LeetCode problems alongside it:

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Mohamed El Desouki | Pick one course from this list as a starting point — all use MS SQL Server | Free | [YouTube](https://www.youtube.com/playlist?list=PL1DUmTEdeA6J6oDLTveTt4Z7E5qEfFluE) |
| Metigator | Pick one course from this list as a starting point — all use MS SQL Server | Free | [YouTube](https://www.youtube.com/playlist?list=PL4n1Qos4Tb6RP_OovpgjoHLkCVaYFy-aj) |
| Mahara Tech | Three courses available — pick one | Free | [Course 1](https://maharatech.gov.eg/course/view.php?id=740) · [Course 2](https://maharatech.gov.eg/course/view.php?id=2305) · [Course 3](https://maharatech.gov.eg/course/view.php?id=2288) |
| LeetCode SQL 50 | 50 SQL problems to solve over time — start alongside your course | — | [LeetCode](https://leetcode.com/studyplan/top-sql-50/) |

After (or alongside) your beginner course, pick **one** deeper resource to understand how databases actually work under the hood:

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Hussein Nasser | One of the best and most comprehensive database courses — you'll understand everything from one place | Paid | [Udemy](https://www.udemy.com/course/database-engines-crash-course/) |
| Tech Vault | Five excellent playlists, in Arabic — no less valuable than any other courses listed here | Free | [Part 1](https://www.youtube.com/playlist?list=PLE8kQVoC67Py5LnCUHp_wp2uzbaBZWSmx) · [Part 2](https://www.youtube.com/playlist?list=PLE8kQVoC67PzGwMMsSk3C8MvfAqcYjusF) · [Part 3](https://www.youtube.com/playlist?list=PLE8kQVoC67PzNdFSsYm-af0j8qeV8l2fW) · [Part 4](https://www.youtube.com/playlist?list=PLE8kQVoC67PwDlBRwm2QrKk5Go7p_zHPL) · [Part 5](https://www.youtube.com/playlist?list=PLE8kQVoC67Py5LnCUHp_wp2uzbaBZWSmx) |
| Eng/Hammad Post | Recommendations from Eng. Mohamed Hammad, including book suggestions alongside these courses — read this post before starting any course here | — | [LinkedIn](https://www.linkedin.com/posts/mohamed-hammad-a720a622_%D8%A7%D8%B9%D8%A7%D8%AF%D8%A9-%D9%86%D8%B4%D8%B1-%D8%B3%D8%A8%D8%A8-%D8%A7%D8%B9%D8%A7%D8%AF%D8%A9-%D8%A7%D9%84%D9%86%D8%B4%D8%B1-%D8%AD%D8%A7%D8%AC%D8%AA%D9%8A%D9%86-%D8%A7%D9%86%D9%8A-%D8%A8%D8%AA%D9%84%D9%82%D9%8A-activity-7309523844011122688-vIRG/) |
| CMU Database | Two playlists + university assignments — for those who want a deep, academic understanding | Free | [Playlist 1](https://www.youtube.com/playlist?list=PLSE8ODhjZXjYDBpQnSymaectKjxCy6BYq) · [Playlist 2](https://www.youtube.com/playlist?list=PLSE8ODhjZXjYa_zX-KeMJui7pcN1rIaIJ) · [Assignments](https://15445.courses.cs.cmu.edu/spring2025/assignments.html) |

---

## What Comes Next

Tables and single-table queries are the starting point. Real applications need data from *multiple* tables at once — customers alongside their orders, products alongside their categories. Day 2 introduces **foreign keys**, **JOINs**, and **normalization** — the tools that make relational databases genuinely powerful.

[→ Day 2: Relationships, JOINs & Normalization](relationships-and-joins.md)
