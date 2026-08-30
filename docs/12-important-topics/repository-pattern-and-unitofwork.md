# 12. Important Topics in .NET — Repository Pattern & Unit of Work

Two of the most important patterns a .NET developer must know. The **Repository pattern** abstracts your data access behind an interface, and the **Unit of Work** keeps multiple repository operations in a single transaction. Together they make your business logic clean, testable, and independent of EF Core or Dapper.

If you built the project in Topic 11, you already used a hint of this — an `IProductRepository` living in `Core` with its implementation in `Infrastructure`. This topic formalizes that instinct.

---

## Why Repository Pattern

The Repository pattern gives you an **abstraction over your data source**. Your services depend on an interface (`IBookRepository`), not on `AppDbContext` directly:

```csharp
public interface IBookRepository
{
    Task<IEnumerable<Book>> GetAllAsync();
    Task<Book?> GetByIdAsync(int id);
    Task AddAsync(Book book);
    Task UpdateAsync(Book book);
    Task DeleteAsync(Book book);
}
```

Why bother? Three reasons:

- **Testability** — you can swap the real repository for a mock in unit tests (Topic 09). No database needed.
- **Swappability** — you can swap EF Core for Dapper (or an in-memory store) behind the same interface. Exactly SOLID's dependency inversion (Topic 04).
- **Centralization** — all your querying logic lives in one place instead of scattered across services.

The implementation uses EF Core *only here*, in the `Infrastructure` layer:

```csharp
public class BookRepository : IBookRepository
{
    private readonly AppDbContext _db;

    public BookRepository(AppDbContext db) => _db = db;

    public async Task<IEnumerable<Book>> GetAllAsync()
        => await _db.Books.AsNoTracking().ToListAsync();

    public async Task<Book?> GetByIdAsync(int id)
        => await _db.Books.FindAsync(id);

    public async Task AddAsync(Book book) => await _db.Books.AddAsync(book);

    public Task UpdateAsync(Book book) => Task.FromResult(_db.Books.Update(book));

    public Task DeleteAsync(Book book) => Task.FromResult(_db.Books.Remove(book));
}
```

> **Heads-up:** Notice the repository methods above only queue changes — they don't `SaveChangesAsync()`. That's where the Unit of Work comes in.

---

## The Unit of Work Pattern

A **Unit of Work** groups several operations into one logical transaction, committing them together. Registering a new order that updates stock should either both succeed or both fail — never leave the database half-changed.

EF Core's `DbContext` *is* a Unit of Work: it tracks all changes and commits them in one `SaveChangesAsync()`. That's why many .NET apps go one step further and wrap all repositories in a single `IUnitOfWork` that shares one `DbContext`:

```csharp
public interface IUnitOfWork
{
    IBookRepository Books { get; }
    IAuthorRepository Authors { get; }
    Task<int> CompleteAsync();
}
```

```csharp
public class UnitOfWork : IUnitOfWork
{
    private readonly AppDbContext _db;

    public UnitOfWork(AppDbContext db)
    {
        _db = db;
        Books = new BookRepository(db);
        Authors = new AuthorRepository(db);
    }

    public IBookRepository Books { get; }
    public IAuthorRepository Authors { get; }

    public async Task<int> CompleteAsync() => await _db.SaveChangesAsync();
}
```

Now a service coordinates a real business transaction across multiple repositories:

```csharp
public class OrderService
{
    private readonly IUnitOfWork _uow;

    public OrderService(IUnitOfWork uow) => _uow = uow;

    public async Task<bool> PlaceOrderAsync(int bookId, int quantity)
    {
        var book = await _uow.Books.GetByIdAsync(bookId);
        if (book is null || book.Stock < quantity)
            return false;

        book.Stock -= quantity;
        await _uow.Books.UpdateAsync(book);
        await _uow.Authors.AddAsync(new Author { Name = "buyer_" + bookId }); // contrived, but same transaction

        // One commit — either both change or neither does
        return await _uow.CompleteAsync() > 0;
    }
}
```

### Does the generic `IRepository<T>` make sense?

You'll often see a generic variant:

```csharp
public interface IRepository<T> where T : class
{
    Task<T?> GetByIdAsync(int id);
    Task<IEnumerable<T>> GetAllAsync();
    Task AddAsync(T entity);
    Task UpdateAsync(T entity);
    Task DeleteAsync(T entity);
}
```

Generic repositories reduce boilerplate for *simple* CRUD. The trade-off: they're often too generic to express real queries, which pushes complexity back into services (or toward the Specification pattern — see its own file). A common middle ground is a generic `IRepository<T>` for base CRUD plus specific repositories for complex queries.

---

## Registering Everything

```csharp
// Program.cs
builder.Services.AddScoped<IBookRepository, BookRepository>();
builder.Services.AddScoped<IAuthorRepository, AuthorRepository>();
builder.Services.AddScoped<IUnitOfWork, UnitOfWork>();
builder.Services.AddScoped<OrderService>();
```

All are **scoped**: one instance per HTTP request, matching the `DbContext` lifetime (see Topic 10, DI lifetimes).

---

## When to Use Them — and When Not To

| Situation | Use repositories? |
|-----------|-------------------|
| Large app, complex domain, need Dapper/EF swap or heavy mocking | **Yes** — worth the abstraction |
| Simple CRUD app that only ever uses EF Core | Maybe not — EF Core's `DbSet` already abstracts a lot |
| Test-heavy codebase that must isolate data access | **Yes** |

Repositories are a tool, not a mandate. If the abstraction buys you nothing (no swapping, no mocking, no complex queries), it's just extra layers. Modern guidance often favors **fewer abstractions** — sometimes injecting `AppDbContext` directly — and applying repositories where they genuinely pay off.

---

## Practice Checkpoint

1. Create an `IBookRepository` with `GetByIdAsync`, `GetAllAsync`, `AddAsync`, `UpdateAsync`, `DeleteAsync`.
2. Implement it with EF Core in an `Infrastructure` project.
3. Create an `IUnitOfWork` exposing `IBookRepository` and `IAuthorRepository`, sharing one `DbContext`.
4. Write an `OrderService` that updates stock across two repositories in one `CompleteAsync()`.
5. Register everything as **scoped** in `Program.cs`.
6. Write a unit test that mocks `IUnitOfWork` to test `OrderService` without a database.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Repository Pattern & UnitOfWork | Two of the most important patterns to know | Free | [YouTube](https://www.youtube.com/playlist?list=PL62tSREI9C-e6nQ47brLj00iSGddiee73) |
