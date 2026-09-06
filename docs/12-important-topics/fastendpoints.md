# 12. Important Topics in .NET — FastEndpoints

**FastEndpoints** is a web framework that builds on top of **Minimal APIs** — so it inherits Minimal API's low overhead and fast performance — but brings back the structure and features of controllers: request/response classes, built-in validation, filters, and clean endpoint organization. The slogan: *"Minimal API performance with controller organization."*

---

## Why FastEndpoints

Minimal APIs are fast but can get messy as they grow — thousands of `Map*` calls in `Program.cs`. Controllers are organized but carry overhead. FastEndpoints splits the difference:

| Concern | Minimal API | Controllers | FastEndpoints |
|---------|-------------|-------------|----------------|
| Performance | Fast | Slower | Fast (built on Minimal API) |
| Organization | Messy as it grows | Well-organized | Well-organized |
| Validation | Manual | Auto via `[ApiController]` | Built-in, per-endpoint |
| Request/Response types | Manual mapping | DTOs | First-class |
| Filters (auth, validation) | Manual | Attributes | Built-in |

If you're building an API with many endpoints and want structure *plus* speed, FastEndpoints is an excellent choice.

---

## Getting Started

```bash
dotnet add package FastEndpoints
```

```csharp
// Program.cs
using FastEndpoints;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddFastEndpoints();

var app = builder.Build();
app.UseFastEndpoints();
app.Run();
```

That wires up routing with no `Map*` calls — every endpoint class is discovered automatically.

---

## Your First Endpoint

An endpoint is a class that inherits from `Endpoint<TRequest, TResponse>`. Define the request/response DTOs, then implement `HandleAsync`:

```csharp
// Endpoints/Books/CreateBookEndpoint.cs
using FastEndpoints;

public class CreateBookRequest
{
    public string Title { get; set; } = string.Empty;
    public decimal Price { get; set; }
}

public class CreateBookResponse
{
    public int Id { get; set; }
}

public class CreateBookEndpoint : Endpoint<CreateBookRequest, CreateBookResponse>
{
    private readonly IBookService _service;

    public CreateBookEndpoint(IBookService service) => _service = service;

    public override void Configure()
    {
        Post("/api/books");
        AllowAnonymous();
    }

    public override async Task HandleAsync(CreateBookRequest req, CancellationToken ct)
    {
        var id = await _service.CreateAsync(req);
        await SendCreatedAtAsync<GetBookEndpoint>(new { Id = id }, new CreateBookResponse { Id = id });
    }
}
```

`Configure()` declares the route and metadata; `HandleAsync` does the work. DI is resolved through the constructor — exactly like controllers.

---

## Built-in Validation

FastEndpoints ships **validator support** out of the box. Create a validator class and it runs automatically before `HandleAsync`:

```csharp
using FastEndpoints;
using FluentValidation;

public class CreateBookValidator : Validator<CreateBookRequest>
{
    public CreateBookValidator()
    {
        RuleFor(x => x.Title)
            .NotEmpty()
            .MaximumLength(200);
        RuleFor(x => x.Price)
            .GreaterThan(0);
    }
}
```

Endpoints automatically invoke any `Validator<TRequest>` matching their request type. A failed validation returns **400** with the error messages — no manual `ModelState` checking.

---

## Authentication / Authorization

Apply auth policies in `Configure()`:

```csharp
public class DeleteBookEndpoint : EndpointWithoutRequest
{
    public override void Configure()
    {
        Delete("/api/books/{id:int}");
        Roles("admin");                  // require the "admin" role
        // Policies("AdminOnly");        // or a named policy
    }

    public override Task HandleAsync(CancellationToken ct)
    {
        // Only authorized users reach this code
        var id = Route<int>("id");
        // ... delete ...
        return SendNoContentAsync();
    }
}
```

FastEndpoints also provides **pre/post processors** (the equivalent of action filters) for cross-cutting concerns like logging, audit, or ratcheting validation before the handler runs.

---

## When to Use FastEndpoints vs Minimal APIs vs Controllers

| You want… | Choose |
|-----------|--------|
| Absolute minimal code, tiny service | Minimal API |
| Structure + validation + performance in one | **FastEndpoints** |
| Full MVC/controller ecosystem, team familiarity | Controllers |

FastEndpoints is not a replacement for everything — MVC still wins for apps that also render views. But for API-only services, it's a modern, opinionated sweet spot.

---

## Practice Checkpoint

1. Add the `FastEndpoints` package and `AddFastEndpoints()` / `UseFastEndpoints()`.
2. Create a `CreateBookEndpoint : Endpoint<CreateBookRequest, CreateBookResponse>`.
3. Add a `CreateBookValidator` and confirm a blank title returns `400`.
4. Create a `GetBookEndpoint` and return `SendCreatedAtAsync` pointing at it after a create.
5. Protect a `DeleteBookEndpoint` with the `Roles("admin")` requirement.
6. Add a pre-processor that logs every incoming request before the handler runs.
7. Compare the startup code to a pure Minimal API version and note the difference in organization.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| FastEndpoints | Minimal API performance with controller organization, ready-made features | Free | [YouTube](https://www.youtube.com/watch?v=oqNu0xavAyc) |
