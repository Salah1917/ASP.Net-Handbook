# 12. Important Topics in .NET — Minimal API

Since .NET 6, ASP.NET Core offers **Minimal APIs** — a lightweight way to build HTTP APIs with far less ceremony than controllers. Instead of a `ControllerBase` class with attributes, each endpoint is a single `MapGet`/`MapPost` call in `Program.cs`. You get faster startup, simpler code, and better performance for small services and microservices.

---

## Minimal API vs Controllers

Controllers were the only game in town for years. Minimal APIs are the modern, slim alternative:

| | Minimal API | Controller |
|--|-------------|------------|
| Implementation | Top-level functions in `Program.cs` | Classes with `[ApiController]` + `[Route]` |
| Syntax | `app.MapGet("/x", handler)` | `[HttpGet]` methods |
| Suggestions | Small APIs, microservices, prototypes | Large apps, many endpoints, MVC habits |
| Overhead | Near-zero | Small per-request overhead |
| Feature set | Everything you need for a clean API | Full framework (filters, conventions) |

**When to choose:** Minimal APIs shine for microservices, small services, and performance-sensitive endpoints. Controllers are better for large, organized applications with many features. You can mix both in the same project.

---

## Hello Minimal API

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/", () => "Hello World!");

app.Run();
```

That's a complete, runnable web API. No controller, no `[ApiController]`, no extra classes.

---

## CRUD with Map Verbs

```csharp
var books = new List<Book>();   // in-memory store for the example

// GET /api/books
app.MapGet("/api/books", () => Results.Ok(books));

// GET /api/books/5
app.MapGet("/api/books/{id:int}", (int id) =>
{
    var book = books.FirstOrDefault(b => b.Id == id);
    return book is not null ? Results.Ok(book) : Results.NotFound();
});

// POST /api/books
app.MapPost("/api/books", (Book book) =>
{
    book.Id = books.Count + 1;
    books.Add(book);
    return Results.Created($"/api/books/{book.Id}", book);
});

// PUT /api/books/5
app.MapPut("/api/books/{id:int}", (int id, Book updated) =>
{
    var book = books.FirstOrDefault(b => b.Id == id);
    if (book is null) return Results.NotFound();
    book.Title = updated.Title;
    book.Price = updated.Price;
    return Results.NoContent();
});

// DELETE /api/books/5
app.MapDelete("/api/books/{id:int}", (int id) =>
{
    var removed = books.RemoveAll(b => b.Id == id);
    return removed > 0 ? Results.NoContent() : Results.NotFound();
});

app.Run();
```

The `{id:int}` constraint restricts the route to integers. Each handler returns a `Results.*` helper — the same status codes you learned in Topic 10.

---

## Parameter Binding — Results and Services

Minimal APIs bind parameters automatically. Complex types come from the **body**, primitives from the **route/query**, and registered services from **DI**:

```csharp
app.MapGet("/api/search", (string q, int? page, IBookService service) =>
{
    // "q" and "page" come from the query string; "service" from DI
    return Results.Ok(service.Search(q, page ?? 1));
});
```

An empty constructor here:

- `string q` → from query string `?q=...`
- `int? page` → from query string (nullable so absence is not an error)
- `IBookService service` → resolved from the DI container (no `[FromServices]` required)

For a typed body, the framework deserializes the JSON into your class automatically.

---

## Grouping Endpoints with MapGroup

For a larger API, group related routes to keep `Program.cs` tidy:

```csharp
var api = app.MapGroup("/api/books");

api.MapGet("/", () => Results.Ok(books));                 // GET /api/books
api.MapGet("/{id:int}", (int id) => ...);                 // GET /api/books/5
api.MapPost("/", (Book book) => ...);                     // POST /api/books
api.MapPut("/{id:int}", (int id, Book b) => ...);         // PUT /api/books/5
api.MapDelete("/{id:int}", (int id) => ...);              // DELETE /api/books/5
```

Groups let you apply **shared middleware, filters, or rate limits** (Topic 12, rate-limiting) to every route in the group at once.

---

## Validation in Minimal APIs

The lightweight `[ApiController]` validation from Topic 10 doesn't auto-apply here. Add the **FluentValidation** package or use data annotations manually:

```csharp
app.MapPost("/api/books", (Book book, IBookService service) =>
{
    if (string.IsNullOrWhiteSpace(book.Title))
        return Results.BadRequest(new { error = "Title is required." });

    return Results.Created($"/api/books/{book.Id}", service.Create(book));
});
```

For larger apps, FluentValidation integrates cleanly with a single validator class per DTO (this pairs naturally with FastEndpoints, covered in its own file).

---

## Building a Realistic Config

```csharp
var builder = WebApplication.CreateBuilder(args);

// DI + services
builder.Services.AddScoped<IBookService, BookService>();
builder.Services.AddRateLimiter(options =>
    options.AddFixedWindowLimiter("fixed", opt =>
    {
        opt.PermitLimit = 50;
        opt.Window = TimeSpan.FromMinutes(1);
    }));

var app = builder.Build();

app.UseRateLimiter();
app.UseHttpsRedirection();

var api = app.MapGroup("/api/books").RequireRateLimiting("fixed");
// ... endpoints ...

app.Run();
```

---

## Practice Checkpoint

1. Create `dotnet new web -n MiniApi` and replace the template with a `Hello World` `MapGet`.
2. Build a full CRUD for a `Book` resource against an in-memory list.
3. Add a query-string search endpoint that binds `q` and an optional `page`.
4. Refactor the endpoints into an `app.MapGroup("/api/books")` group.
5. Inject an `IBookService` from DI into one handler.
6. Add manual validation on `POST` that returns `400` for a blank title.
7. (Optional) Mix in a `MapControllers()`-based controller alongside your minimal endpoints in one app.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Minimal API 1 | New way (since .NET 6) to build faster, simpler APIs | Free | [YouTube](https://www.youtube.com/watch?v=lFo3Yy8Ro7w) |
| Minimal API 2 | New way (since .NET 6) to build faster, simpler APIs | Free | [YouTube](https://www.youtube.com/watch?v=gsAuFIhXz3g) |
