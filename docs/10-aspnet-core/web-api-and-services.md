# 10. ASP.NET Core — Day 3: Web API & Services

REST APIs, action results, content negotiation, and the service infrastructure that powers every production ASP.NET Core app — dependency injection, configuration, logging, and environments.

---

## Web API vs MVC

MVC returns HTML views. Web API returns data — typically JSON. The underlying framework is the same; the difference is what the controller returns:

| | MVC Controller | API Controller |
|--|----------------|----------------|
| Base class | `Controller` | `ControllerBase` |
| Returns | `View()`, `PartialView()` | `Ok()`, `NotFound()`, `Json()` |
| Content | HTML | JSON / XML |
| View engine | Razor | None |
| Used by | Browser-rendered apps | Mobile apps, SPAs, other services |

For APIs, inherit from `ControllerBase` — it's lighter, no view support:

```csharp
[ApiController]
[Route("api/[controller]")]
public class BooksController : ControllerBase
{
    // ...
}
```

The `[ApiController]` attribute enables:
- Automatic model validation (returns 400 without checking `ModelState.IsValid`).
- `[FromBody]` inferred for complex types.
- `[FromQuery]` / `[FromRoute]` inference.

---

## API Controllers — CRUD

```csharp
[ApiController]
[Route("api/[controller]")]
public class BooksController : ControllerBase
{
    private readonly IBookService _service;

    public BooksController(IBookService service) => _service = service;

    // GET /api/books
    [HttpGet]
    public async Task<IActionResult> GetAll()
    {
        var books = await _service.GetAllAsync();
        return Ok(books);                    // 200 + JSON
    }

    // GET /api/books/5
    [HttpGet("{id:int}")]
    public async Task<IActionResult> GetById(int id)
    {
        var book = await _service.GetByIdAsync(id);
        if (book == null)
            return NotFound();               // 404

        return Ok(book);                     // 200 + JSON
    }

    // POST /api/books
    [HttpPost]
    public async Task<IActionResult> Create([FromBody] CreateBookDto dto)
    {
        var book = await _service.CreateAsync(dto);
        return CreatedAtAction(
            nameof(GetById),
            new { id = book.Id },
            book);                           // 201 + Location header + JSON
    }

    // PUT /api/books/5
    [HttpPut("{id:int}")]
    public async Task<IActionResult> Update(int id, [FromBody] UpdateBookDto dto)
    {
        var result = await _service.UpdateAsync(id, dto);
        if (!result) return NotFound();      // 404

        return NoContent();                  // 204
    }

    // DELETE /api/books/5
    [HttpDelete("{id:int}")]
    public async Task<IActionResult> Delete(int id)
    {
        var result = await _service.DeleteAsync(id);
        if (!result) return NotFound();      // 404

        return NoContent();                  // 204
    }
}
```

---

## Action Results

Action results represent HTTP responses. Every result carries a status code and optional body:

| Result | Status Code | Body | When to Use |
|--------|-------------|------|-------------|
| `Ok(model)` | 200 | JSON | Successful read |
| `CreatedAtAction(nameof(Get), new { id }, model)` | 201 | JSON + Location | Successful create |
| `NoContent()` | 204 | None | Successful update/delete |
| `NotFound()` | 404 | None or problem | Resource not found |
| `BadRequest(model)` | 400 | JSON | Validation error |
| `Unauthorized()` | 401 | None | Not authenticated |
| `Forbid()` | 403 | None | Authenticated but not authorized |
| `Conflict()` | 409 | None | Duplicate resource |
| `StatusCode(500)` | 500 | None | Server error |
| `File(stream, contentType)` | 200 | Binary | File download |

### CreatedAtAction — The Right Way to Return 201

```csharp
var book = await _service.CreateAsync(dto);

return CreatedAtAction(
    nameof(GetById),             // action name
    new { id = book.Id },        // route values
    book);                       // response body
```

This returns:
- Status `201`
- `Location: http://localhost:5000/api/books/5` header
- The created book as JSON body

The client knows exactly where to find the new resource.

---

## Problem Details — Standard Error Responses

ASP.NET Core APIs return RFC 7807 Problem Details for errors. With `[ApiController]`, validation errors automatically return:

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "Title": ["The Title field is required."],
    "Price": ["The Price must be between 0.01 and 9999.99."]
  }
}
```

For custom errors:

```csharp
return Problem(
    detail: "The book you requested does not exist.",
    statusCode: 404,
    title: "Book Not Found");
```

---

## DTOs — Never Expose Domain Models Directly

DTOs (Data Transfer Objects) shape what the API sends and receives:

```csharp
// DTOs/CreateBookDto.cs
public class CreateBookDto
{
    [Required]
    [StringLength(200)]
    public string Title { get; set; } = string.Empty;

    [Required]
    [Range(0.01, 9999.99)]
    public decimal Price { get; set; }

    public int AuthorId { get; set; }
}

// DTOs/BookResponseDto.cs
public class BookResponseDto
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string AuthorName { get; set; } = string.Empty;
}
```

Why DTOs:
- **Security** — don't expose internal IDs, passwords, or sensitive fields.
- **Shape control** — the API response doesn't need to match your database schema.
- **Versioning** — evolve the API shape without changing domain models.
- **Input validation** — separate input shape from output shape.

Map between DTOs and domain models in your service layer (or use AutoMapper/Mapster).

---

## Dependency Injection

DI is how ASP.NET Core manages services. You register services in `Program.cs` and receive them through constructors:

### Registering Services

```csharp
// Program.cs
builder.Services.AddScoped<IBookService, BookService>();
builder.Services.AddScoped<IBookRepository, BookRepository>();
builder.Services.AddSingleton<ICacheService, MemoryCacheService>();
```

### Three Lifetimes

| Lifetime | Created | Lives Until | Use For |
|----------|---------|-------------|---------|
| **Transient** | Every request for the service | Short-lived | Lightweight, stateless services |
| **Scoped** | Once per HTTP request | End of request | DB context, repositories, unit of work |
| **Singleton** | Once at app startup | App lifetime | Caching, configuration, logging |

```csharp
builder.Services.AddTransient<IMyService, MyService>();    // new instance each time
builder.Services.AddScoped<IRepo, Repo>();                 // one per request
builder.Services.AddSingleton<ICache, MemoryCache>();       // one for entire app
```

### Constructor Injection

```csharp
public class BookService : IBookService
{
    private readonly IBookRepository _repo;
    private readonly ILogger<BookService> _logger;

    // DI gives you these — never new them up yourself
    public BookService(IBookRepository repo, ILogger<BookService> logger)
    {
        _repo = repo;
        _logger = logger;
    }

    public async Task<Book?> GetByIdAsync(int id)
    {
        _logger.LogInformation("Fetching book {Id}", id);
        return await _repo.GetByIdAsync(id);
    }
}
```

The framework resolves the dependency graph automatically. If `BookService` depends on `IBookRepository`, and `BookRepository` depends on `IDbConnection`, DI creates and injects everything.

### Service Registration Cheat Sheet

```csharp
// From third-party libraries
builder.Services.AddDbContext<BookstoreDbContext>(options =>
    options.UseSqlServer(connectionString));

builder.Services.AddHttpClient();

// Your own services
builder.Services.AddScoped<IBookService, BookService>();

// All services in an assembly (auto-registration)
builder.Services.Scan(scan => scan
    .FromAssemblyOf<BookService>()
    .AddClasses(classes => classes.WithDefaultInterface())
    .AsImplementedInterfaces()
    .WithScopedLifetime());
```

---

## Configuration

Configuration in ASP.NET Core is layered — each source overrides the previous:

```
appsettings.json
  → appsettings.{Environment}.json
    → Environment variables
      → Command-line arguments
```

### Reading Configuration

```csharp
// appsettings.json
{
  "ConnectionStrings": {
    "Default": "Server=.;Database=BookstoreDb;Trusted_Connection=True;"
  },
  "SmtpSettings": {
    "Host": "smtp.gmail.com",
    "Port": 587,
    "From": "noreply@example.com"
  }
}
```

```csharp
// Option 1: IConfiguration (direct)
public class BookService(IConfiguration config)
{
    private readonly string _connString = config.GetConnectionString("Default")!;
}
```

```csharp
// Option 2: Strongly-typed options (preferred)
public class SmtpSettings
{
    public string Host { get; set; } = string.Empty;
    public int Port { get; set; }
    public string From { get; set; } = string.Empty;
}

// Program.cs
builder.Services.Configure<SmtpSettings>(
    builder.Configuration.GetSection("SmtpSettings"));

// Usage
public class EmailService(IOptions<SmtpSettings> options)
{
    private readonly SmtpSettings _smtp = options.Value;

    public void Send(string to, string subject, string body)
    {
        // use _smtp.Host, _smtp.Port, etc.
    }
}
```

### User Secrets (Development)

Never put secrets in `appsettings.json`. For development, use the Secret Manager:

```bash
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:Default" "Server=.;Database=TestDb;..."
```

For production, use environment variables, Azure Key Vault, or AWS Secrets Manager.

---

## Logging

ASP.NET Core has a built-in logging abstraction. Inject `ILogger<T>` and use it:

```csharp
public class BookService(IBookRepository repo, ILogger<BookService> logger)
{
    public async Task<Book?> GetByIdAsync(int id)
    {
        logger.LogInformation("Fetching book {BookId}", id);

        var book = await repo.GetByIdAsync(id);

        if (book == null)
            logger.LogWarning("Book {BookId} not found", id);
        else
            logger.LogDebug("Found book: {Title}", book.Title);

        return book;
    }
}
```

### Log Levels

| Level | When to Use |
|-------|-------------|
| `LogTrace` | Most verbose — variable values, flow control |
| `LogDebug` | Diagnostic info for developers |
| `LogInformation` | Normal operations (request received, operation completed) |
| `LogWarning` | Unexpected but recoverable (retrying, fallback used) |
| `LogError` | Failures that need attention (exception caught) |
| `LogCritical` | App is about to crash (data loss, unrecoverable) |

### Configuration

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Bookstore": "Debug"
    }
  }
}
```

### Third-Party: Serilog

For structured logging and sinks (file, Seq, Elasticsearch), add Serilog:

```bash
dotnet add package Serilog.AspNetCore
```

```csharp
// Program.cs
builder.Host.UseSerilog((context, config) =>
    config.ReadFrom.Configuration(context.Configuration));
```

---

## Environments

ASP.NET Core has three built-in environments:

| Environment | Purpose |
|-------------|---------|
| `Development` | Local machine — detailed errors, developer exceptions |
| `Staging` | Pre-production — mirrors production, for testing |
| `Production` | Live — minimal logging, HTTPS, HSTS |

### Per-Environment Configuration

```
appsettings.json              ← shared config
appsettings.Development.json  ← dev overrides
appsettings.Staging.json      ← staging overrides
appsettings.Production.json   ← production overrides
```

### Per-Environment Middleware

```csharp
var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseDeveloperExceptionPage();  // detailed error page
    app.UseSwagger();
    app.UseSwaggerUI();
}

if (app.Environment.IsProduction())
{
    app.UseExceptionHandler("/error");
    app.UseHsts();
}

app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();
app.Run();
```

### Setting the Environment

```bash
# Windows
set ASPNETCORE_ENVIRONMENT=Development

# Linux/macOS
export ASPNETCORE_ENVIRONMENT=Development

# In launchSettings.json (Visual Studio)
"environmentVariables": {
    "ASPNETCORE_ENVIRONMENT": "Development"
}
```

---

## Minimal API — A Lighter Alternative

For small services or microservices, you don't need controllers. Minimal APIs put everything in `Program.cs`:

```csharp
var app = builder.Build();

var books = app.MapGroup("/api/books");

books.MapGet("/", async (IBookService service) =>
{
    var all = await service.GetAllAsync();
    return Results.Ok(all);
});

books.MapGet("/{id:int}", async (int id, IBookService service) =>
{
    var book = await service.GetByIdAsync(id);
    return book is not null ? Results.Ok(book) : Results.NotFound();
});

books.MapPost("/", async (CreateBookDto dto, IBookService service) =>
{
    var book = await service.CreateAsync(dto);
    return Results.Created($"/api/books/{book.Id}", book);
});

books.MapPut("/{id:int}", async (int id, UpdateBookDto dto, IBookService service) =>
{
    var result = await service.UpdateAsync(id, dto);
    return result ? Results.NoContent() : Results.NotFound();
});

books.MapDelete("/{id:int}", async (int id, IBookService service) =>
{
    var result = await service.DeleteAsync(id);
    return result ? Results.NoContent() : Results.NotFound();
});

app.Run();
```

Minimal APIs are great for:
- Microservices with few endpoints.
- Prototyping and small APIs.
- Performance-sensitive scenarios (no controller overhead).

For larger APIs with many endpoints, controllers organize better.

---

## Combining MVC and API in One App

You can serve both HTML pages and JSON API from the same app:

```csharp
// MVC Controllers — serve HTML
public class HomeController : Controller
{
    public IActionResult Index() => View();
}

// API Controllers — serve JSON
[ApiController]
[Route("api/[controller]")]
public class BooksApiController : ControllerBase
{
    // ...
}
```

Same `Program.cs`, same DI container, same middleware pipeline. The `/` routes serve HTML, `/api/` routes serve JSON.

---

## Practice Checkpoint

1. **Create an API project** — `dotnet new webapi -n BookstoreAPI`.
2. **Build a CRUD API** — `BooksController` with GET all, GET by id, POST, PUT, DELETE.
3. **DTOs** — create `CreateBookDto` and `BookResponseDto`; validate input with `[Required]` and `[Range]`.
4. **DI** — register a `BookService` as scoped, inject it into the controller.
5. **Strongly-typed config** — bind `SmtpSettings` from `appsettings.json` to an options class.
6. **Logging** — add `ILogger<BookService>` and log at different levels for create, read, not-found.
7. **Environment** — add a `/health` endpoint that returns different data in Development vs Production.
8. **Minimal API** — create a small API using minimal APIs (no controllers) for a simple resource.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Codographia | MVC & API course | Free | [YouTube](https://www.youtube.com/playlist?list=PLX1bW_GeBRhAjpkPCTpKXJoFGe2ZpYGUC) |
| Passionate Coders | Covers most concepts up to building an API App | Free | [YouTube](https://www.youtube.com/watch?v=u6qKcApsX4E) |
| DevCreed | MVC and API courses (paid) | Paid | [DevCreed](https://www.devcreed.net/courses/) |
| Metigator 1 | — | Free | [YouTube](https://www.youtube.com/playlist?list=PL3ewn8T-zRWgO-GAdXjVRh-6thRog6ddg) |

---

## What Comes Next

You know how ASP.NET Core works — middleware, MVC, Web API, DI, configuration, logging. The next topic puts it all together with **ASP.NET Core Projects** — real applications that apply everything you've learned.

[→ 11. ASP.NET Core Projects](../11-aspnet-core-projects.md)
