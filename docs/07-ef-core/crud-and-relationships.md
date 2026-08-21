# 07. EF Core — Day 2: CRUD & Relationships

> **Topic 07** is split into three study days:
> [Day 1: From ADO.NET to EF Core](from-ado-to-ef-core.md) → [Day 2: CRUD & Relationships](crud-and-relationships.md) → [Day 3: Migrations, Loading & Performance](migrations-loading-and-performance.md)
>
> Today: creating, reading, updating, and deleting data with EF Core — and modeling the relationships between tables.

Day 1 showed you how to query data. Now you need the full picture — every real application reads *and* writes data, and most tables relate to each other.

---

## Creating Data — Add + SaveChanges

EF Core doesn't write to the database the moment you call `Add`. It tracks the entity in memory and writes everything at once when you call `SaveChanges`:

```csharp
using var context = new BookstoreContext();

var author = new Author { Name = "Robert C. Martin" };
context.Authors.Add(author);

var book = new Book { Title = "Clean Code", Price = 39.99m, Author = author };
context.Books.Add(book);

await context.SaveChangesAsync();  // both inserts happen in one transaction
```

Notice: you set the `Author` navigation property, not `AuthorId`. EF Core handles the foreign key automatically.

### Adding Multiple Records

```csharp
context.Books.AddRange(
    new Book { Title = "Clean Architecture", Price = 45.00m, Author = author },
    new Book { Title = "The Pragmatic Programmer", Price = 49.99m, Author = author }
);

await context.SaveChangesAsync();
```

---

## Reading Data — Revisited

You already know `Where`, `OrderBy`, `ToList`. A few additions for reading:

```csharp
// First or default (returns null if not found)
var book = await context.Books.FirstOrDefaultAsync(b => b.Id == 1);

// Find by primary key (cached — won't hit the database if already tracked)
var author = await context.Authors.FindAsync(1);

// Count without loading all rows
var count = await context.Books.CountAsync(b => b.Price > 50);

// Any (existence check — efficient)
var hasExpensive = await context.Books.AnyAsync(b => b.Price > 100);
```

---

## Updating Data — Change Tracking

This is where EF Core shines. When you load an entity, EF Core **tracks it**. When you modify its properties, EF Core detects the change and generates an `UPDATE` statement when you call `SaveChanges`:

```csharp
var book = await context.Books.FindAsync(1);
book.Price = 42.99m;           // EF Core noticed this change
await context.SaveChangesAsync();  // generates: UPDATE Books SET Price = 42.99 WHERE Id = 1
```

You don't write `UPDATE` statements. You load, modify, save. That's the whole pattern.

---

## Deleting Data — Remove

```csharp
var book = await context.Books.FindAsync(1);
context.Books.Remove(book);
await context.SaveChangesAsync();  // generates: DELETE FROM Books WHERE Id = 1
```

---

## Change Tracking — Under the Hood

EF Core keeps three pieces of information for every tracked entity:

| State | Meaning |
|-------|---------|
| **Added** | New entity, will be `INSERT`ed |
| **Unchanged** | Loaded from DB, not modified |
| **Modified** | Loaded from DB, properties changed — will be `UPDATE`d |
| **Deleted** | Marked for deletion — will be `DELETE`d |
| **Detached** | Not tracked (e.g., created but never added to context) |

You can check the state:

```csharp
var entry = context.Entry(book);
Console.WriteLine(entry.State);  // Modified
```

### No-Tracking Queries

When you only need to *read* data (no updates), disable tracking for better performance — EF Core doesn't need to monitor changes it won't save:

```csharp
var books = await context.Books
    .AsNoTracking()
    .Where(b => b.Price > 50)
    .ToListAsync();
```

Use `.AsNoTracking()` for all read-only queries by default. Only track when you intend to modify.

---

## Relationships — Navigation Properties

EF Core models table relationships through **navigation properties** — C# properties that point to related entities.

### One-to-Many (Most Common)

One author has many books. The FK is on the "many" side:

```csharp
public class Author
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public List<Book> Books { get; set; } = new();   // navigation: author → books
}

public class Book
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public int AuthorId { get; set; }                 // foreign key
    public Author Author { get; set; } = null!;       // navigation: book → author
}
```

EF Core sees `AuthorId` + `Author` navigation and knows: one author, many books. The FK convention is `{NavigationProperty}Id`.

### One-to-One

One author has one biography (or one user has one profile):

```csharp
public class Author
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public AuthorBio? Bio { get; set; }
}

public class AuthorBio
{
    public int Id { get; set; }
    public string Content { get; set; } = string.Empty;
    public int AuthorId { get; set; }   // FK — or share the PK
    public Author Author { get; set; } = null!;
}
```

### Many-to-Many

Books have many genres; genres have many books. Use a **join entity** (junction table):

```csharp
public class Book
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public List<BookGenre> BookGenres { get; set; } = new();
}

public class Genre
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public List<BookGenre> BookGenres { get; set; } = new();
}

public class BookGenre   // the join entity
{
    public int BookId { get; set; }
    public Book Book { get; set; } = null!;
    public int GenreId { get; set; }
    public Genre Genre { get; set; } = null!;
}
```

EF Core maps `BookGenre` to a `BookGenres` table with a composite primary key (`BookId` + `GenreId`).

---

## Configuring Relationships — Fluent API

Convention handles most cases. When it doesn't, use the **Fluent API** in your `DbContext`:

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    // One-to-many with explicit FK name
    modelBuilder.Entity<Book>()
        .HasOne(b => b.Author)
        .WithMany(a => a.Books)
        .HasForeignKey(b => b.AuthorId)
        .OnDelete(DeleteBehavior.Restrict);   // prevent cascade delete

    // Many-to-many through join entity
    modelBuilder.Entity<BookGenre>()
        .HasKey(bg => new { bg.BookId, bg.GenreId });  // composite PK

    modelBuilder.Entity<BookGenre>()
        .HasOne(bg => bg.Book)
        .WithMany(b => b.BookGenres)
        .HasForeignKey(bg => bg.BookId);

    modelBuilder.Entity<BookGenre>()
        .HasOne(bg => bg.Genre)
        .WithMany(g => g.BookGenres)
        .HasForeignKey(bg => bg.GenreId);

    // Default string length
    modelBuilder.Entity<Book>()
        .Property(b => b.Title)
        .HasMaxLength(200)
        .IsRequired();
}
```

---

## Putting It Together

A minimal working example with relationships:

```csharp
using var context = new BookstoreContext();

// Create with relationships
var author = new Author
{
    Name = "Robert C. Martin",
    Books =
    {
        new Book { Title = "Clean Code", Price = 39.99m },
        new Book { Title = "Clean Architecture", Price = 45.00m }
    }
};

context.Authors.Add(author);
await context.SaveChangesAsync();

// Read with relationships
var loaded = await context.Authors
    .Include(a => a.Books)   // eager load — covers Day 3, but necessary here
    .FirstAsync(a => a.Name == "Robert C. Martin");

Console.WriteLine($"{loaded.Name}: {loaded.Books.Count} books");
```

---

## Practice Checkpoint

1. **CRUD** — create, read, update, and delete a `Book` using EF Core. Verify each operation by querying the database.
2. **Relationships** — add `Author` to `Book` with a one-to-many relationship. Create an author with 3 books, then query them.
3. **Many-to-many** — create `Genre` and `BookGenre` join entity. Add genres to a book, then query all genres for that book.
4. **No-tracking** — run the same query with and without `.AsNoTracking()` and compare performance (enable logging to see the SQL).
5. **Change tracking** — load an entity, modify it, check `entry.State`, then save.

---

## What Comes Next

EF Core can read and write data, but where does the database schema come from? How do you create tables from your C# models? Day 3 covers **migrations** — automatically generating schema changes from model changes — plus **eager and lazy loading**, the **N+1 problem**, and performance tips that keep your queries fast.

[→ Day 3: Migrations, Loading & Performance](migrations-loading-and-performance.md)
