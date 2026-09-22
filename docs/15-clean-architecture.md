# 15. Clean Architecture

Design patterns (Topic 14) are small building blocks. **Clean Architecture** is about the *whole system* — how the layers of an application sit, and — critically — how **business logic stays independent of frameworks, databases, and UI**. It's the architecture behind most professional ASP.NET Core codebases, and the mental model that makes large projects survive years of change.

---

## The Core Idea: The Dependency Rule

Clean Architecture arranges the system in concentric circles. The rule that holds it all together:

> **Source code dependencies always point inward. The inner circle knows nothing about the outer circles.**

```
          ┌───────────────────────────────────┐
          │  Presentation (Web/API)           │  → controllers, views, DTOs
          │   ┌─────────────────────────────┐ │
          │   │ Application (Use Cases)     │ │  → services, commands, queries
          │   │   ┌───────────────────────┐ │ │
          │   │   │ Domain (Entities)     │ │ │  → entities, value objects, rules
          │   │   └───────────────────────┘ │ │
          │   └─────────────────────────────┘ │
          └───────────────────────────────────┘

      dependencies point ↓ (inward)
```

| Layer | Also Called | Knows About | Knows Nothing About |
|-------|-------------|-------------|---------------------|
| **Domain** | Core / Entities | Business entities & rules | EF Core, databases, JSON, controllers |
| **Application** | Use Cases | Domain + interface abstractions | EF Core, databases, controllers |
| **Infrastructure** | Data | Frameworks, EF Core, external services | Controllers, views |
| **Presentation** | Web/API | Whatever it needs to serve the request | — (outermost) |

Because *everything depends on the Domain* — and the Domain depends on nothing — your business logic is **framework-agnostic**. You can swap SQL Server for PostgreSQL, EF Core for Dapper, or MVC for Angular, and the business rules (the most valuable part) don't change.

---

## The Dependency Inversion Trick

How does the Presentation layer use the Database layer *without* depending on it? 

**You invert it with interfaces.** The inner layer defines the interface; the outer layer implements it; and composition wires them at startup.

```csharp
// Domain — defines the abstraction (no EF Core here!)
namespace MyApp.Domain.Interfaces;

public interface IOrderRepository
{
    Task<Order?> GetByIdAsync(Guid id);
}
```

```csharp
// Infrastructure — implements it (EF Core lives here)
namespace MyApp.Infrastructure.Repositories;

public class OrderRepository : IOrderRepository
{
    private readonly AppDbContext _db;
    public OrderRepository(AppDbContext db) => _db = db;

    public async Task<Order?> GetByIdAsync(Guid id)
        => await _db.Orders.FindAsync(id);
}
```

```csharp
// Application — depends on the abstraction, never on EF Core
namespace MyApp.Application.UseCases;

public class GetOrderUseCase
{
    private readonly IOrderRepository _orders;

    public GetOrderUseCase(IOrderRepository orders) => _orders = orders;

    public async Task<Order?> ExecuteAsync(Guid id) => await _orders.GetByIdAsync(id);
}
```

```csharp
// Presentation — the only place that knows about Infrastructure
// Program.cs
builder.Services.AddScoped<IOrderRepository, OrderRepository>();   // the "composition root"
builder.Services.AddScoped<GetOrderUseCase>();
```

The `IOrderRepository` interface lives in **Domain/Application**. The `OrderRepository` implementation lives in **Infrastructure**. The controller depends on `GetOrderUseCase` (or the interface) — not on `AppDbContext`. That's dependency inversion (SOLID, Topic 04) applied at the system scale.

---

## The Same Layout in ASP.NET Core

The typical project structure for a Clean Architecture API (you'll recognize this from Topic 11):

```
MyApp/
├── MyApp.Domain/              # Entities, value objects, interfaces (INFRASTRUCTURE-FREE)
│   ├── Entities/Order.cs
│   └── Interfaces/IOrderRepository.cs
├── MyApp.Application/         # Use cases, DTOs, validation, CQRS handlers
│   └── Orders/GetOrderHandler.cs
├── MyApp.Infrastructure/      # EF Core, DbContext, repositories, external services
│   ├── Data/AppDbContext.cs
│   └── Repositories/OrderRepository.cs
├── MyApp.Api/                 # Controllers, middleware, Program.cs (composition root)
└── MyApp.Tests/               # Unit tests — test Application with mocked interfaces
```

The project references only point inward: `Api → Application`, `Application → Domain`, `Infrastructure → Domain`. The `Api` also references `Infrastructure` *only* at the composition root (for registration).

---

## Onion Architecture

You'll hear "Onion Architecture" used almost interchangeably with Clean Architecture — they're the same instinct:

```
         ┌─────────────────────────────┐
         │   Infrastructure (outer)    │
         │   ┌───────────────────────┐ │
         │   │  Application          │ │
         │   │   ┌─────────────────┐ │ │
         │   │   │ Domain (center) │ │ │
         │   │   └─────────────────┘ │ │
         │   └───────────────────────┘ │
         └─────────────────────────────┘
```

Clean Architecture and Onion both: put the **domain at the center**, depend inward, and invert dependencies with interfaces. The difference is mostly naming and emphasis. If you understand one, you understand the other — and in interviews, saying "Clean Architecture (also called Onion/Ctrl+C style)" shows you know they're the same family.

---

## CQRS with MediatR

For bigger applications, the Application layer often uses **CQRS (Command Query Responsibility Segregation)** — separate the *commands* (actions that change state: create, update, delete) from the *queries* (reads):

- **Commands** — mutate state, return void/result. Named `CreateOrderCommand`, `CancelOrderCommand`.
- **Queries** — read data, return DTOs. Named `GetOrderQuery`, `GetOrdersByCustomerQuery`.

**MediatR** is the standard library that dispatches these. Each command/query is a small class + handler:

```bash
dotnet add package MediatR
```

```csharp
// Application layer
public record CreateOrderCommand(Guid CustomerId, List<OrderLineDto> Lines) : IRequest<Guid>;

public class CreateOrderHandler : IRequestHandler<CreateOrderCommand, Guid>
{
    private readonly IOrderRepository _orders;

    public CreateOrderHandler(IOrderRepository orders) => _orders = orders;

    public async Task<Guid> Handle(CreateOrderCommand cmd, CancellationToken ct)
    {
        var order = Order.Create(cmd.CustomerId, cmd.Lines);   // domain logic
        await _orders.AddAsync(order, ct);
        return order.Id;
    }
}
```

```csharp
// Program.cs
builder.Services.AddMediatR(cfg => cfg.RegisterServicesFromAssembly(typeof(CreateOrderHandler).Assembly));
```

```csharp
// Controller — one line to dispatch
[HttpPost]
public async Task<IActionResult> Create(CreateOrderCommand cmd)
{
    var id = await _mediator.Send(cmd);
    return CreatedAtAction(nameof(GetById), new { id }, new { id });
}
```

Why CQRS helps: the controller becomes a thin dispatcher, each use case is one testable handler class, and read vs write can evolve independently (different queries, caching, eventual reporting models later). For small CRUD apps, plain services are perfectly fine — add CQRS when the Application layer starts getting crowded and cross-cutting behaviors (validation, logging, transactions) repeat across handlers.

---

## Applying It to a Real Project

A pragmatic recipe — the roadmap's **Jakub Kozera** course (from Topic 11) is exactly this:

1. **Start with the domain** — design entities and the business rules around them before any framework.
2. **Define interfaces** in the Application/Domain for what you'll need (repositories, notifications).
3. **Implement use cases** as small service or CQRS handler classes.
4. **Add infrastructure** — DbContext, repositories implementing those interfaces.
5. **Compose at the root** — register everything in `Program.cs`.
6. **Test the Application** with mocked interfaces (Topic 09) — no database required.
7. **Refactor toward it** — you don't need the full layer split on day one; extract layers as the code grows (Topic 14's refactoring rule).

The honest caveat: full Clean Architecture has **real overhead** — more projects, more indirection, more ceremony. It pays off on systems that live for years, change frequently, and have a rich domain. For a small CRUD prototype, a simpler layout (even a single project with folders) is the *right* architectural decision.

---

## Practice Checkpoint

1. **Draw the circles** — sketch the four layers and label which direction dependencies point.
2. **Separate projects** — create `Domain`, `Application`, `Infrastructure`, `Api` projects and wire references so they only point inward.
3. **Move the entities** — relocate your Topic 11 entities into `Domain` and remove all EF Core attributes/usings from them.
4. **Invert a dependency** — define `IBookRepository` in `Application`, implement it in `Infrastructure`, and register it in `Program.cs`.
5. **CQRS** — split one controller into a `CreateBookCommand` + handler and a `GetBookQuery` + handler via MediatR.
6. **Test the Application** — unit-test a handler with a mocked repository, no database.
7. **Swap a dependency** — replace the repository implementation with an in-memory one and verify nothing in `Application` changes.
8. **The judgment question** — write one sentence explaining when you'd *skip* Clean Architecture for a simpler layout.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Coding-Future | Complete Arabic explanations with a full project | Free | [YouTube](https://www.youtube.com/playlist?list=PLPZvv4Sjz6uECy67jbHG7QtM2nCylp4YR) |
| Milan Jovanović | Different ideas and applications of Clean Architecture | Free | [YouTube](https://www.youtube.com/playlist?list=PLYpjLpq5ZDGstQ5afRz-34o_0dexr1RGa) |

---

## What Comes Next

Clean Architecture organizes code by **technical layer** — Domain, Application, Infrastructure. But many teams find that layer-based organization scatters one feature across many folders. **Vertical Slice Architecture** is the alternative: organize by *feature* instead — and it's next.

[→ 16. Vertical Slice Architecture](../16-vertical-slice-architecture.md)