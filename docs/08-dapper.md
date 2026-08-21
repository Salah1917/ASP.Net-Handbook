# 08. Dapper (ORM)

You just finished EF Core — a full ORM that translates LINQ into SQL, tracks changes, and manages your schema with migrations. **Dapper** takes the opposite approach: it's a *micro-ORM* that does exactly one thing — execute your SQL and map the results to objects. Nothing more. It was created by the Stack Overflow team to serve millions of pages with near-raw ADO.NET speed, and it's now one of the most popular data-access libraries in .NET.

Dapper isn't a replacement for everything you learned in Topic 07 — it's an alternative tool, and knowing when to reach for each is a decision real backend developers make every week.

---

## What Dapper Actually Is

Dapper is a set of **extension methods on `IDbConnection`**. You write SQL yourself; Dapper sends it to the database and maps the result rows to C# objects:

| | EF Core | Dapper |
|--|---------|--------|
| You write | LINQ | SQL |
| Mapping | Automatic (LINQ → SQL → objects) | Automatic (SQL results → objects) |
| Change tracking | Yes | No |
| Migrations | Built-in | None — you manage schema |
| Overhead | More | Minimal |

That's the whole mental model: **EF Core generates your SQL; Dapper executes yours.**

---

## Getting Started

### 1. Create a Console Project

```bash
dotnet new console -n DapperDemo
cd DapperDemo
```

### 2. Install NuGet Packages

```bash
dotnet add package Dapper
dotnet add package Microsoft.Data.SqlClient
```

- **Dapper** — the micro-ORM itself.
- **Microsoft.Data.SqlClient** — the SQL Server ADO.NET provider. Dapper works with *any* provider (PostgreSQL, MySQL, SQLite...) because it extends `IDbConnection`.

### 3. Define Your Model

Same plain classes as EF Core — no attributes, no base class required:

```csharp
// Models/Book.cs
public class Book
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public int AuthorId { get; set; }
}
```

### 4. Open a Connection and Query

```csharp
using Dapper;
using Microsoft.Data.SqlClient;

var connectionString = "Server=.;Database=BookstoreDb;Trusted_Connection=True;TrustServerCertificate=True;";

using var connection = new SqlConnection(connectionString);

var books = connection.Query<Book>(
    "SELECT Id, Title, Price, AuthorId FROM Books");

foreach (var book in books)
    Console.WriteLine($"{book.Title} — ${book.Price}");
```

Compare this to the raw ADO.NET code from [EF Core Day 1](07-ef-core/from-ado-to-ef-core.md): no `SqlCommand`, no `ExecuteReader`, no reading columns by index. One line of SQL, one line of mapping.

> **Note:** `using Dapper;` is what adds the extension methods to `IDbConnection`. Without it, `connection.Query<Book>(...)` won't compile.

---

## Querying Data

Dapper gives you six query methods, differing only in what they promise about the result count:

```csharp
// All rows — returns IEnumerable<Book>
var all = connection.Query<Book>("SELECT * FROM Books");

// Zero or one — null if not found (most common for lookups)
var book = connection.QueryFirstOrDefault<Book>(
    "SELECT * FROM Books WHERE Id = @Id", new { Id = 1 });

// Exactly zero or one — throws if more than one row matches
var single = connection.QuerySingleOrDefault<Book>(
    "SELECT * FROM Books WHERE Id = @Id", new { Id = 1 });

// At least one — throws if empty
var first = connection.QueryFirst<Book>(
    "SELECT TOP 1 * FROM Books ORDER BY Price DESC");

// Exactly one — throws if zero or multiple rows
var only = connection.QuerySingle<Book>(
    "SELECT COUNT(*) FROM Books");
```

The rule: use `QueryFirstOrDefault` when "not found" is normal, and `QuerySingle`/`QuerySingle` variants when duplicates indicate a bug worth throwing on.

### Anonymous Types and Dynamic

You don't need a class for every query shape — anonymous types work for projections:

```csharp
var summaries = connection.Query(
    "SELECT Title, Price FROM Books WHERE Price > @minPrice",
    new { minPrice = 50m });
```

And without a type argument at all, you get `dynamic` rows:

```csharp
foreach (var row in connection.Query("SELECT Title, Price FROM Books"))
    Console.WriteLine($"{row.Title}: {row.Price}");
```

`dynamic` is convenient for throwaway scripts but loses compile-time safety — prefer typed queries in real applications.

---

## CRUD Operations

### Create — INSERT

`Execute` runs non-query statements and returns the number of affected rows:

```csharp
var sql = "INSERT INTO Books (Title, Price, AuthorId) VALUES (@Title, @Price, @AuthorId)";

var rowsAffected = connection.Execute(sql,
    new { Title = "Clean Code", Price = 39.99m, AuthorId = 1 });

Console.WriteLine($"{rowsAffected} row inserted");
```

To get the database-generated `Id` back, append `SCOPE_IDENTITY()` and use `ExecuteScalar`:

```csharp
var sql = @"
    INSERT INTO Books (Title, Price, AuthorId)
    VALUES (@Title, @Price, @AuthorId);
    SELECT CAST(SCOPE_IDENTITY() AS int);";

var newId = connection.ExecuteScalar<int>(sql,
    new { Title = "Clean Code", Price = 39.99m, AuthorId = 1 });
```

You can also insert many rows in one call — pass a collection of parameters and Dapper executes once per item:

```csharp
var books = new[]
{
    new { Title = "Clean Code", Price = 39.99m, AuthorId = 1 },
    new { Title = "Clean Architecture", Price = 45.00m, AuthorId = 1 },
};

var totalInserted = connection.Execute(sql, books); // 2
```

### Read — SELECT

Covered above — `Query<T>` family.

### Update

```csharp
var sql = "UPDATE Books SET Title = @Title, Price = @Price WHERE Id = @Id";

var rowsAffected = connection.Execute(sql,
    new { Id = 1, Title = "Clean Code (2nd Ed)", Price = 42.50m });

if (rowsAffected == 0)
    Console.WriteLine("No book with that Id");
```

Notice what's missing compared to EF Core: **no change tracking**. There's no context watching your objects — updating means writing the UPDATE statement yourself. That's the trade for Dapper's speed.

### Delete

```csharp
var rowsAffected = connection.Execute(
    "DELETE FROM Books WHERE Id = @Id", new { Id = 1 });
```

---

## Parameterized Queries

You've seen `@Name` placeholders throughout — parameters are how Dapper prevents **SQL injection**. Values are sent to the database as typed parameters, never concatenated into the SQL string:

```csharp
// ✅ Safe — value travels as a parameter
var user = connection.QueryFirstOrDefault<User>(
    "SELECT * FROM Users WHERE Email = @email", new { email = input });

// ❌ Never do this — string concatenation invites SQL injection
var sql = $"SELECT * FROM Users WHERE Email = '{input}'";
```

Parameters aren't only for values. Dapper expands lists automatically for `IN` clauses:

```csharp
var ids = new[] { 1, 2, 3 };

var books = connection.Query<Book>(
    "SELECT * FROM Books WHERE Id IN @Ids", new { Ids = ids });
// Expands to: WHERE Id IN (@Ids1, @Ids2, @Ids3)
```

And for `LIKE` searches, put the wildcards in the parameter value, not the SQL:

```csharp
var term = "clean";

var books = connection.Query<Book>(
    "SELECT * FROM Books WHERE Title LIKE @term",
    new { term = $"%{term}%" });
```

---

## Relationships — Multi-Mapping

In EF Core, `.Include(b => b.Author)` handled joins. In Dapper, you write the JOIN — and multi-mapping splits each row across two types:

```csharp
// Models/Book.cs — add a navigation property
public class Book
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public int AuthorId { get; set; }
    public Author? Author { get; set; }
}

var sql = @"
    SELECT b.Id, b.Title, b.Price, b.AuthorId,
           a.Id, a.Name
    FROM Books b
    INNER JOIN Authors a ON a.Id = b.AuthorId";

var books = connection.Query<Book, Author, Book>(
    sql,
    (book, author) => { book.Author = author; return book; },
    splitOn: "Id");
```

How it works:

- The generic arguments `<Book, Author, Book>` say: map the first columns to `Book`, the next to `Author`, then combine them with the function.
- **`splitOn: "Id"`** tells Dapper where the second object starts — it sees a second `Id` column and splits there.
- The mapping function wires them together (`book.Author = author`) because Dapper won't guess your navigation properties.

For three-way or deeper joins, add more generic arguments: `Query<A, B, C, TReturn>`.

---

## Multiple Result Sets — QueryMultiple

When one round trip should return several different results (common with stored procedures), use `QueryMultiple`:

```csharp
var sql = @"
    SELECT * FROM Authors WHERE Id = @Id;
    SELECT * FROM Books WHERE AuthorId = @Id;";

using var multi = connection.QueryMultiple(sql, new { Id = 1 });

var author = multi.ReadSingle<Author>();
var books  = multi.Read<Book>().ToList();
```

Each `Read<T>()` call consumes the next result set in order.

---

## Transactions

Without EF Core's `SaveChanges`, multi-statement operations need explicit transactions so they succeed or fail as a unit:

```csharp
connection.Open(); // transactions require an explicitly opened connection

using var transaction = connection.BeginTransaction();

try
{
    var authorId = connection.ExecuteScalar<int>(
        "INSERT INTO Authors (Name) VALUES (@Name); SELECT CAST(SCOPE_IDENTITY() AS int);",
        new { Name = "Robert C. Martin" },
        transaction);

    connection.Execute(
        "INSERT INTO Books (Title, Price, AuthorId) VALUES (@Title, @Price, @AuthorId)",
        new[] {
            new { Title = "Clean Code", Price = 39.99m, AuthorId = authorId },
            new { Title = "Clean Architecture", Price = 45.00m, AuthorId = authorId },
        },
        transaction);

    transaction.Commit();
}
catch
{
    transaction.Rollback();
    throw;
}
```

Pass the transaction to every command in the unit — any failure rolls back everything.

---

## Async and Stored Procedures

Every method has an async counterpart — use them in web applications where threads are precious:

```csharp
var books = await connection.QueryAsync<Book>("SELECT * FROM Books");
var book  = await connection.QueryFirstOrDefaultAsync<Book>(
    "SELECT * FROM Books WHERE Id = @Id", new { Id = 1 });
var rows  = await connection.ExecuteAsync(
    "DELETE FROM Books WHERE Id = @Id", new { Id = 1 });
```

Stored procedures work through the `commandType` argument:

```csharp
var books = await connection.QueryAsync<Book>(
    "sp_GetBooksByAuthor",
    new { AuthorId = 1 },
    commandType: CommandType.StoredProcedure);
```

---

## The Generic Repository Pattern with Dapper

You met the Repository Pattern conceptually in Topic 04 (Dependency Inversion). With Dapper, implementing a **generic repository** centralizes all the SQL in one place, so services never touch connections or queries directly.

### 1. The Interface

```csharp
// Repositories/IGenericRepository.cs
public interface IGenericRepository<T> where T : class
{
    Task<IEnumerable<T>> GetAllAsync();
    Task<T?> GetByIdAsync(int id);
    Task<int> AddAsync(T entity);
    Task<bool> UpdateAsync(T entity);
    Task<bool> DeleteAsync(int id);
}
```

### 2. A Connection Factory

Register one place that knows the connection string:

```csharp
// Data/SqlConnectionFactory.cs
using Microsoft.Data.SqlClient;

public interface ISqlConnectionFactory
{
    SqlConnection Create();
}

public class SqlConnectionFactory(string connectionString) : ISqlConnectionFactory
{
    public SqlConnection Create() => new(connectionString);
}
```

### 3. The Generic Implementation

```csharp
// Repositories/GenericRepository.cs
using Dapper;

public class GenericRepository<T>(ISqlConnectionFactory factory, string tableName)
    : IGenericRepository<T> where T : class
{
    protected readonly ISqlConnectionFactory _factory = factory;
    protected readonly string _table = tableName;

    public async Task<IEnumerable<T>> GetAllAsync()
    {
        using var connection = _factory.Create();
        return await connection.QueryAsync<T>($"SELECT * FROM {_table}");
    }

    public async Task<T?> GetByIdAsync(int id)
    {
        using var connection = _factory.Create();
        return await connection.QueryFirstOrDefaultAsync<T>(
            $"SELECT * FROM {_table} WHERE Id = @id", new { id });
    }

    public async Task<int> AddAsync(T entity)
    {
        var columns = string.Join(", ", GetColumns());
        var parameters = string.Join(", ", GetColumns().Select(c => "@" + c));

        using var connection = _factory.Create();
        return await connection.ExecuteScalarAsync<int>(
            $"INSERT INTO {_table} ({columns}) VALUES ({parameters}); SELECT CAST(SCOPE_IDENTITY() AS int);",
            entity);
    }

    public async Task<bool> UpdateAsync(T entity)
    {
        var assignments = string.Join(", ",
            GetColumns().Where(c => c != "Id").Select(c => $"{c} = @{c}"));

        using var connection = _factory.Create();
        var rows = await connection.ExecuteAsync(
            $"UPDATE {_table} SET {assignments} WHERE Id = @Id", entity);
        return rows > 0;
    }

    public async Task<bool> DeleteAsync(int id)
    {
        using var connection = _factory.Create();
        var rows = await connection.ExecuteAsync(
            $"DELETE FROM {_table} WHERE Id = @id", new { id });
        return rows > 0;
    }

    private static IEnumerable<string> GetColumns() =>
        typeof(T).GetProperties()
                 .Select(p => p.Name)
                 .Where(n => n != nameof(Models.Book.Author)); // skip navigation properties
}
```

The implementation reflects over `T`'s properties to build column lists — write it once, reuse it for every table.

### 4. Extend for Specific Queries

Generic repositories cover CRUD; table-specific queries go in derived repositories:

```csharp
// Repositories/BookRepository.cs
public interface IBookRepository : IGenericRepository<Book>
{
    Task<IEnumerable<Book>> GetByAuthorAsync(int authorId);
}

public class BookRepository(ISqlConnectionFactory factory)
    : GenericRepository<Book>(factory, "Books"), IBookRepository
{
    public async Task<IEnumerable<Book>> GetByAuthorAsync(int authorId)
    {
        using var connection = factory.Create();
        return await connection.QueryAsync<Book>(
            "SELECT * FROM Books WHERE AuthorId = @authorId", new { authorId });
    }
}
```

### 5. Register and Use

In an ASP.NET Core app (Topic 10 covers DI in depth):

```csharp
builder.Services.AddSingleton<ISqlConnectionFactory>(
    new SqlConnectionFactory(builder.Configuration.GetConnectionString("Default")!));
builder.Services.AddScoped<IBookRepository, BookRepository>();
```

Now any service can request `IBookRepository` — the SQL lives in one layer, and swapping or mocking the data access becomes trivial.

> **Heads up:** building SQL by concatenating *column names from reflection* is safe here because those names come from your own code, never from user input. User-supplied values must always travel as parameters.

---

## Choosing Between Dapper and EF Core

This is not a religious war — both ship in the same application all the time.

| Consideration | Choose EF Core | Choose Dapper |
|---------------|----------------|---------------|
| Standard CRUD with relationships | ✅ navigations, change tracking | — |
| Schema management | ✅ migrations | — |
| Raw reporting / read-heavy queries | — | ✅ hand-tuned SQL |
| Maximum performance per query | — | ✅ minimal overhead |
| Team knows SQL deeply | — | ✅ leverage it |
| Rapid development, less SQL to maintain | ✅ | — |
| Full control over generated SQL | — | ✅ you wrote it |

Practical guidance:

- **Default to EF Core** for application CRUD — change tracking, migrations, and navigational properties save enormous time.
- **Reach for Dapper** for performance-critical reads, complex reports, bulk operations, or when a DBA hands you tuned SQL.
- **Mixing them is normal**: EF Core owns writes and simple reads; Dapper owns hot paths. Both can share the same database and even the same connection string.

One more difference worth internalizing: EF Core fails at *compile time* when a LINQ query references a renamed property. Dapper's SQL strings fail at *runtime*. That safety is often the deciding factor for teams choosing EF Core as their default.

---

## Practice Checkpoint

1. **Setup** — create a console app with Dapper + Microsoft.Data.SqlClient pointed at the `BookstoreDb` from Topic 07.
2. **Typed queries** — fetch all books with `Query<Book>`, then a single book with `QueryFirstOrDefault`. Try fetching a nonexistent `Id` and observe the `null`.
3. **Full CRUD** — insert a book returning its new `Id` via `SCOPE_IDENTITY()`, update its price, delete it, checking `rowsAffected` at each step.
4. **Parameterized search** — implement a title search with `LIKE` and an `IN @Ids` filter; verify both against SQL injection by passing `' OR 1=1 --` as input.
5. **Multi-mapping** — join `Books` and `Authors` with `Query<Book, Author, Book>` and print each book with its author name.
6. **QueryMultiple** — return an author and all their books in one round trip.
7. **Transaction** — insert an author plus two books inside a transaction; force a failure on the second insert and verify nothing was saved.
8. **Generic repository** — build `IGenericRepository<T>`, `GenericRepository<T>`, and `BookRepository`; perform full CRUD through the repository only.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md) — follow **both** in order:

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Patrick God | The Dapper course — build a complete CRUD app with it | Free | [YouTube](https://www.youtube.com/playlist?list=PLF1jhYUTnHo4im4bJTTt8atBl54kQUgCF) |
| Code Maze | Implementing the Generic Repository Pattern with Dapper | Free | [YouTube](https://www.youtube.com/watch?v=C763K-VGkfc&ab_channel=CodeMaze) |

---

## What Comes Next

Your data layer is complete: SQL, LINQ, EF Core, and Dapper. But none of it matters if the code silently breaks. **Unit Testing** teaches you to prove your code works — tests first, refactoring with confidence, and mocking dependencies like the repositories you just built.

[→ 09. Unit Testing](../09-unit-testing.md)
