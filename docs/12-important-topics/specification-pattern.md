# 12. Important Topics in .NET — Specification Pattern

Complex filtering is one of the messiest parts of data access. You end up with repository methods like `GetBooksByYearAndAuthorAndInPriceRange()` — or worse, a service stuffed with `if` chains building different queries. The **Specification pattern** solves this by packaging a query's *criteria* (and its eager-loaded includes) into a reusable, composable object.

It's one of the most useful patterns for applying **SOLID** and **Clean Architecture** to real filtering problems.

---

## The Problem It Solves

Imagine you need queries for: new books, expensive books, books by a certain author, or *any combination*. Without the pattern, you either:

- Write a repository method per combination — explodes combinatorially.
- Pass a bucket of parameters and branch on them — hard to read and test.

A **specification** is a small, self-contained class that says *"given this query, here are the criteria and includes"*. One class per filter, composable for combinations.

---

## Building a Specification

A minimal specification carries a predicate (the `where` clause) and optional eager-load includes:

```csharp
public interface ISpecification<T>
{
    Expression<Func<T, bool>>? Criteria { get; }
    List<Expression<Func<T, object>>> Includes { get; }
    Expression<Func<T, object>>? OrderBy { get; }
}

public abstract class BaseSpecification<T> : ISpecification<T>
{
    public Expression<Func<T, bool>>? Criteria { get; private set; }
    public List<Expression<Func<T, object>>> Includes { get; } = new();
    public Expression<Func<T, object>>? OrderBy { get; private set; }

    protected void AddCriteria(Expression<Func<T, bool>> criteria) => Criteria = criteria;
    protected void AddInclude(Expression<Func<T, object>> include) => Includes.Add(include);
    protected void AddOrderBy(Expression<Func<T, object>> orderBy) => OrderBy = orderBy;
}
```

Now each filter is its own readable class:

```csharp
public class NewBooksSpecification : BaseSpecification<Book>
{
    public NewBooksSpecification(int year)
        => AddCriteria(b => b.PublishedYear >= year);
}

public class BooksByAuthorSpecification : BaseSpecification<Book>
{
    public BooksByAuthorSpecification(int authorId)
    {
        AddCriteria(b => b.AuthorId == authorId);
        AddInclude(b => b.Author);   // eager-load the author with this query
    }
}
```

Composition happens naturally by chaining criteria at the call site:

```csharp
var spec = new BaseSpecification<Book>();
spec.AddCriteria(b => b.PublishedYear >= 2020 && b.Price > 50);
```

---

## The Repository Side

The repository exposes a `Where` / `List` method that accepts a specification:

```csharp
public interface IBookRepository
{
    Task<IReadOnlyList<Book>> ListAsync(ISpecification<Book> spec);
}

public class BookRepository : IBookRepository
{
    private readonly AppDbContext _db;

    public BookRepository(AppDbContext db) => _db = db;

    public async Task<IReadOnlyList<Book>> ListAsync(ISpecification<Book> spec)
    {
        IQueryable<Book> query = _db.Books.AsQueryable();

        if (spec.Criteria is not null)
            query = query.Where(spec.Criteria);

        // Apply eager-load includes
        foreach (var include in spec.Includes)
            query = query.Include(include);

        if (spec.OrderBy is not null)
            query = query.OrderBy(spec.OrderBy);

        return await query.ToListAsync();
    }
}
```

The repository handles *how to translate a spec to SQL* (with EF Core) — the specification just describes *what you want*. Separation of concerns at its cleanest.

---

## Why It Fits Clean Architecture

The `ISpecification<T>` interface lives in `Core` (your domain), so services own their filtering rules without knowing anything about EF Core's `Include` or `Where`. EF Core specifics stay inside `Infrastructure`. That's the dependency rule from Topics 04 and 11, applied to queries:

- **Single responsibility** — each filter is its own class.
- **Open/closed** — add a new filter by creating a class, never by editing the repository.
- **Testable** — specifications are pure expression objects; services can be tested against mocked repositories.

---

## The Composite Pattern for Complex Searches

For genuinely complex, user-driven searches (search box + filters + sort), you can chain multiple specifications into one:

```csharp
public class BookSearchSpecification : BaseSpecification<Book>
{
    public BookSearchSpecification(string? search, decimal? minPrice, string? sortBy)
    {
        // Build criteria conditionally, no branching inside the repository
        if (!string.IsNullOrWhiteSpace(search))
            AddCriteria(b => b.Title.Contains(search) || b.Author.Name.Contains(search));
        if (minPrice.HasValue)
            AddCriteria(b => b.Price >= minPrice.Value);
        if (sortBy == "price")
            AddOrderBy(b => b.Price);
    }
}
```

All the *conditions* live in the specification. The repository stays one simple method.

---

## Practice Checkpoint

1. Define `ISpecification<T>` and `BaseSpecification<T>` with `Criteria` and `Includes`.
2. Create a `NewBooksSpecification` and a `BooksByAuthorSpecification`.
3. Add a `ListAsync(ISpecification<Book>)` to your repository that applies criteria and includes.
4. Combine `PublishedYear >= 2020` and `Price > 50` into one composite spec at the call site.
5. Verify the generated SQL uses `Include` for the author (check with logging).
6. Add an `OrderBy`-enabled spec and confirm ordering works through the same repository method.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Specification Pattern | Essential for complex filtering; reinforces SOLID & Clean Architecture | Free | [YouTube](https://www.youtube.com/watch?v=bEyBtpnCqVY) |
