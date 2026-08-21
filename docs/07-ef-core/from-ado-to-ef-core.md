# 07. EF Core — Day 1: From ADO.NET to EF Core

> **Topic 07** is split into three study days:
> [Day 1: From ADO.NET to EF Core](from-ado-to-ef-core.md) → [Day 2: CRUD & Relationships](crud-and-relationships.md) → [Day 3: Migrations, Loading & Performance](migrations-loading-and-performance.md)
>
> Today: what raw database access looks like, why ORMs exist, and how EF Core introduces you to the world of database mapping in .NET.

You learned SQL in Topic 05 and LINQ in Topic 06. Now you'll connect them — use LINQ to query databases through Entity Framework Core, without writing SQL strings. But first, you need to understand what you're replacing.

---

## ADO.NET — The Raw Way

Before ORMs, .NET developers used **ADO.NET** — a set of classes for talking directly to databases. It works, but it's tedious and error-prone:

```csharp
using System.Data.SqlClient;

var connectionString = "Server=.;Database=Bookstore;Trusted_Connection=True;";

using var connection = new SqlConnection(connectionString);
await connection.OpenAsync();

var command = new SqlCommand("SELECT Id, Name, Price FROM Books WHERE Price > @minPrice", connection);
command.Parameters.AddWithValue("@minPrice", 50m);

using var reader = await command.ExecuteReaderAsync();
while (await reader.ReadAsync())
{
    var id = reader.GetInt32(0);
    var name = reader.GetString(1);
    var price = reader.GetDecimal(2);
    Console.WriteLine($"{id}: {name} - ${price}");
}
```

This works, but look at what's wrong:

- **SQL strings are invisible to the compiler** — typos become runtime errors, not build errors.
- **Manual mapping** — you read each column by index, cast it manually, and hope the query didn't change.
- **Connection management** — you must open, close, and dispose connections yourself.
- **No IntelliSense** — column names are magic strings. Rename a column in the database, and your code silently breaks.

ADO.NET is still there — you'll occasionally need it. But for everyday database work, an ORM solves all four problems.

---

## What an ORM Does

An **ORM** (*Object-Relational Mapper*) maps database tables to C# classes and SQL queries to LINQ. You write C# code; the ORM translates it to SQL, runs it, and maps the results back to objects.

| ADO.NET | ORM (EF Core) |
|---------|---------------|
| SQL strings in C# | LINQ queries the compiler checks |
| Manual column-to-property mapping | Automatic mapping to classes |
| Manual connection management | Managed connections and pooling |
| No schema awareness | Model knows the schema |

EF Core is Microsoft's ORM for .NET — it's the standard choice, deeply integrated with ASP.NET Core.

---

## Setting Up EF Core

### 1. Create a Console Project

```bash
dotnet new console -n Bookstore
cd Bookstore
```

### 2. Install NuGet Packages

```bash
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.Design
```

- **SqlServer** — the database provider (tells EF Core to generate SQL Server syntax).
- **Design** — needed for migrations (Day 3).

### 3. Define Your Model

A model is a C# class that maps to a database table:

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

```csharp
// Models/Author.cs
public class Author
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
}
```

### 4. Create a DbContext

The `DbContext` is your gateway to the database. It knows your models, manages connections, and tracks changes:

```csharp
// Data/BookstoreContext.cs
using Microsoft.EntityFrameworkCore;

public class BookstoreContext : DbContext
{
    public DbSet<Book> Books { get; set; }
    public DbSet<Author> Authors { get; set; }

    protected override void OnConfiguring(DbContextOptionsBuilder options)
    {
        options.UseSqlServer("Server=.;Database=BookstoreDb;Trusted_Connection=True;TrustServerCertificate=True;");
    }
}
```

### 5. Query the Database

```csharp
using var context = new BookstoreContext();

var expensiveBooks = context.Books
    .Where(b => b.Price > 50)
    .OrderByDescending(b => b.Price)
    .ToList();

foreach (var book in expensiveBooks)
    Console.WriteLine($"{book.Title} — ${book.Price}");
```

That's it. No SQL strings. No `ExecuteReader`. The compiler checks every property name, and EF Core translates the LINQ into SQL behind the scenes.

---

## How EF Core Translates LINQ to SQL

When you write:

```csharp
context.Books.Where(b => b.Price > 50).OrderByDescending(b => b.Price).ToList();
```

EF Core generates:

```sql
SELECT [b].[Id], [b].[Title], [b].[Price], [b].[AuthorId]
FROM [Books] AS [b]
WHERE [b].[Price] > 50.0
ORDER BY [b].[Price] DESC
```

You never see this SQL (unless you enable logging), but understanding that LINQ becomes SQL explains why certain operations work and others don't — anything that can't be translated to SQL will throw an exception at runtime.

```csharp
// ❌ This throws — C# method can't be translated to SQL
context.Books.Where(b => MyCustomFilter(b)).ToList();

// ✅ Filter in memory after fetching
context.Books.ToList().Where(b => MyCustomFilter(b)).ToList();
```

---

## Connection Strings

The connection string tells EF Core how to reach your database. In production, this goes in `appsettings.json`, not hardcoded:

```json
{
  "ConnectionStrings": {
    "Default": "Server=.;Database=BookstoreDb;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

And in your `DbContext`:

```csharp
protected override void OnConfiguring(DbContextOptionsBuilder options)
{
    options.UseSqlServer(
        configuration.GetConnectionString("Default"));
}
```

---

## Practice Checkpoint

1. **Create a project** — set up a console app with EF Core SqlServer provider.
2. **Define models** — create `Book` and `Author` classes.
3. **Create the DbContext** — wire up `BookstoreContext` with a connection string to a local SQL Server instance.
4. **First query** — add a few books to the database (manually or via SQL), then query them with LINQ and print the results.
5. **LINQ operators** — use `Where`, `OrderBy`, `Select`, `Count`, and `Any` on your `DbSet<Book>` and observe the generated SQL (enable logging to see it).

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md) — pick **one** course to follow through:

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Metigator | The most comprehensive course — includes ADO.NET overview and other ORMs before diving into EF Core; packed with detail | Free | [YouTube](https://www.youtube.com/playlist?list=PL4n1Qos4Tb6QZkbTWJx7wHqEABP8Pg6uv) |
| DevCreed | Solid course that also covers LINQ alongside EF Core | — | [DevCreed](https://www.devcreed.net/courses/) |

---

## What Comes Next

You can read data from the database with LINQ. But real applications also need to create, update, and delete records — and manage relationships between tables. Day 2 covers EF Core's **CRUD operations**, **change tracking**, and how to model **one-to-one**, **one-to-many**, and **many-to-many** relationships.

[→ Day 2: CRUD & Relationships](crud-and-relationships.md)
