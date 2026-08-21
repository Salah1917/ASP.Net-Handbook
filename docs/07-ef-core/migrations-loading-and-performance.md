# 07. EF Core — Day 3: Migrations, Loading & Performance

> **Topic 07** is split into three study days:
> [Day 1: From ADO.NET to EF Core](from-ado-to-ef-core.md) → [Day 2: CRUD & Relationships](crud-and-relationships.md) → [Day 3: Migrations, Loading & Performance](migrations-loading-and-performance.md)
>
> Today: managing database schema with migrations, controlling how related data is loaded, and keeping your queries fast.

Day 1 gave you the connection. Day 2 gave you CRUD. Now you need to create the database from your models, manage schema changes over time, and avoid the performance traps that trip up every EF Core beginner.

---

## Migrations — Schema from Code

Migrations let you create and evolve your database schema directly from your C# model classes. When you change a model, you generate a migration; EF Core creates the SQL to update the schema.

### Initial Setup

```bash
dotnet tool install --global dotnet-ef
dotnet add package Microsoft.EntityFrameworkCore.Design
```

### Creating the Database

```bash
dotnet ef migrations add InitialCreate
dotnet ef database update
```

- `InitialCreate` — generates a migration file containing the SQL to create all tables based on your models.
- `database update` — runs that migration against the database.

After this, the database exists with tables matching your `DbContext`'s `DbSet` properties.

### What a Migration Looks Like

The migration file (in `Migrations/`) is generated C# code:

```csharp
protected override void Up(MigrationBuilder migrationBuilder)
{
    migrationBuilder.CreateTable(
        name: "Authors",
        columns: table => new
        {
            Id = table.Column<int>(nullable: false)
                .Annotation("SqlServer:Identity", "1, 1"),
            Name = table.Column<string>(maxLength: 100, nullable: false)
        },
        constraints: table =>
        {
            table.PrimaryKey("PK_Authors", x => x.Id);
        });

    migrationBuilder.CreateTable(
        name: "Books",
        columns: table => new
        {
            Id = table.Column<int>(nullable: false)
                .Annotation("SqlServer:Identity", "1, 1"),
            Title = table.Column<string>(maxLength: 200, nullable: false),
            Price = table.Column<decimal>(nullable: false),
            AuthorId = table.Column<int>(nullable: false)
        },
        constraints: table =>
        {
            table.PrimaryKey("PK_Books", x => x.Id);
            table.ForeignKey(
                name: "FK_Books_Authors_AuthorId",
                column: x => x.AuthorId,
                principalTable: "Authors",
                principalColumn: "Id",
                onDelete: ReferentialAction.Cascade);
        });
}
```

You never edit this file. EF Core generates it; you run it.

### Evolving the Schema

When you add a property or change a model:

```csharp
// Add to Book.cs
public string? Description { get; set; }
```

```bash
dotnet ef migrations add AddBookDescription
dotnet ef database update
```

EF Core diffs the current model against the last migration and generates only the changes (in this case, an `ALTER TABLE` adding the `Description` column).

### Common Migration Commands

```bash
dotnet ef migrations add <Name>    # Generate a new migration
dotnet ef database update          # Apply pending migrations
dotnet ef migrations list          # List all migrations
dotnet ef migrations remove        # Undo the last migration (if not yet applied)
```

---

## Eager Loading — .Include

When you query an entity with navigation properties, related data isn't loaded by default. You must explicitly ask for it:

```csharp
// ❌ Books load, but Author is null
var book = await context.Books.FirstAsync(b => b.Id == 1);
Console.WriteLine(book.Author?.Name);  // null — Author wasn't loaded
```

### .Include — Load Related Data

```csharp
// ✅ Include loads the Author alongside the Book
var book = await context.Books
    .Include(b => b.Author)
    .FirstAsync(b => b.Id == 1);
Console.WriteLine(book.Author.Name);  // Robert C. Martin
```

### .ThenInclude — Load Nested Related Data

```csharp
// Load authors → their books → each book's genres
var authors = await context.Authors
    .Include(a => a.Books)
        .ThenInclude(b => b.BookGenres)
            .ThenInclude(bg => bg.Genre)
    .ToListAsync();
```

### Multiple .Include Calls

```csharp
var order = await context.Orders
    .Include(o => o.Customer)
    .Include(o => o.OrderLines)
        .ThenInclude(ol => ol.Product)
    .FirstOrDefaultAsync(o => o.Id == 1);
```

---

## Lazy Loading — and Why to Avoid It

**Lazy loading** automatically loads related data the moment you access a navigation property. It sounds convenient but hides database queries:

```csharp
// EF Core lazy loads Author the moment you access book.Author
// This triggers a SECOND database query — you don't see it in the code
Console.WriteLine(book.Author.Name);
```

Every `.Include` you forget becomes a hidden query. In a loop, this creates the **N+1 problem** (below). Lazy loading is disabled by default in EF Core — don't enable it.

---

## The N+1 Problem

This is the most common EF Core performance mistake:

```csharp
var books = await context.Books.ToListAsync();   // 1 query: SELECT * FROM Books

foreach (var book in books)
{
    // Each access to book.Author triggers a separate query!
    Console.WriteLine($"{book.Title} by {book.Author.Name}");
}
// If there are 100 books, this runs 101 queries (1 + 100)
```

### Fix: Eager Loading

```csharp
var books = await context.Books
    .Include(b => b.Author)         // loads authors in the same query
    .ToListAsync();

foreach (var book in books)
{
    Console.WriteLine($"{book.Title} by {book.Author.Name}");  // no extra queries
}
// Total: 1 query with a JOIN
```

### Detecting N+1

Enable EF Core logging to see every query:

```csharp
options.UseSqlServer(connectionString)
    .LogTo(Console.WriteLine, LogLevel.Information);
```

Watch for repeated similar queries in the output — that's N+1.

---

## Projection — Select Only What You Need

Loading full entities when you only need a few columns wastes memory and time. Use `Select` to project into anonymous types or DTOs:

```csharp
var bookSummaries = await context.Books
    .Select(b => new
    {
        b.Title,
        b.Price,
        AuthorName = b.Author.Name
    })
    .ToListAsync();
```

This generates a single SQL query that joins and selects only the three columns — no entity tracking overhead, no extra queries.

---

## Raw SQL When Needed

EF Core can't translate every LINQ expression. When you need SQL directly:

```csharp
// FromSqlRaw — parameterized
var expensive = await context.Books
    .FromSqlRaw("SELECT * FROM Books WHERE Price > {0}", 50m)
    .ToListAsync();
```

Use raw SQL as a last resort — you lose type safety and LINQ composability.

---

## Performance Tips

| Tip | Why |
|-----|-----|
| Use `.AsNoTracking()` for read-only queries | No change tracking overhead |
| Use `Select` to project only needed columns | Less data transferred, no entity overhead |
| Use `.ToListAsync()` / `.FirstOrDefaultAsync()` | Non-blocking async I/O |
| Use `.Include()` to avoid N+1 | One query instead of many |
| Use `Any()` instead of `Count() > 0` | `Any` short-circuits; `Count` scans all rows |
| Avoid loading everything into memory first | Use `Where` to filter at the database level |

---

## Putting It Together — Full Example

```csharp
// Program.cs — complete working example
using var context = new BookstoreContext();

// Ensure database exists (creates it from migrations)
await context.Database.EnsureCreatedAsync();

// Seed data
if (!await context.Books.AnyAsync())
{
    var author = new Author { Name = "Robert C. Martin" };
    context.Authors.Add(author);
    await context.SaveChangesAsync();

    context.Books.AddRange(
        new Book { Title = "Clean Code", Price = 39.99m, AuthorId = author.Id },
        new Book { Title = "Clean Architecture", Price = 45.00m, AuthorId = author.Id }
    );
    await context.SaveChangesAsync();
}

// Query with eager loading
var books = await context.Books
    .Include(b => b.Author)
    .AsNoTracking()
    .Select(b => new { b.Title, b.Price, Author = b.Author.Name })
    .ToListAsync();

foreach (var b in books)
    Console.WriteLine($"{b.Title} by {b.Author} — ${b.Price}");
```

---

## What Comes Next

EF Core handles object-relational mapping beautifully, but it's not always the right tool. **Dapper** is a lightweight micro-ORM that gives you raw SQL performance with minimal overhead — and understanding when to use EF Core vs Dapper is a key decision every .NET backend developer makes.

[→ 08. Dapper (ORM)](../08-dapper.md)
