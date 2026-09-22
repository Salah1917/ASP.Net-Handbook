# 16. Vertical Slice Architecture

Clean Architecture (Topic 15) organizes code by **technical layer** — Domain, Application, Infrastructure — which means one *feature* is scattered across many folders. **Vertical Slice Architecture** flips the organizing principle: it groups code **by feature**, so everything a feature needs — request, handler, validation, data access — lives together in one "slice". When you change a feature, you touch one folder, not five layers.

---

## The Problem With Layer-First

In a layered app, a single feature touches every layer:

```
MyApp/
├── Controllers/OrdersController.cs        ← presentation
├── Application/GetOrder.cs                ← use case
├── Domain/Order.cs                        ← entity
└── Infrastructure/OrderRepository.cs      ← data access
```

Adding a "Get Order" feature means opening **four** folders. Worse: every unrelated feature (products, users, reports) spreads through those same four folders, so the codebase reads as *"here are all controllers, here are all entities"* — which says nothing about what the app *does*.

---

## The Vertical Slice Idea

Organize by feature instead. Each feature is a self-contained **slice**:

```
MyApp/
├── Features/
│   ├── Orders/
│   │   ├── GetOrder/
│   │   │   ├── GetOrderQuery.cs        ← request + handler
│   │   │   └── GetOrderResult.cs       ← response shape
│   │   ├── CreateOrder/
│   │   │   ├── CreateOrderCommand.cs
│   │   │   ├── CreateOrderHandler.cs
│   │   │   └── CreateOrderValidator.cs
│   │   └── Order.cs                    ← domain entity shared by the feature
│   ├── Products/
│   │   └── ...
│   └── Users/
│       └── ...
```

Within **one slice**, each feature decides its own structure. The slices share only genuine, cross-cutting abstractions — domain entities, the `DbContext`, common base classes.

The mental shift:

- **Layered (Clean/N-Tier):** "Where does *Get Order* live? ...controllers, then the service, then the repo."
- **Vertical Slice:** "Where does Get Order live? `Features/Orders/GetOrder/`. Done."

---

## A Slice End to End

A typical slice with MediatR (from Topic 15) looks like this:

```csharp
// Features/Orders/GetOrder/GetOrderQuery.cs
public record GetOrderQuery(Guid Id) : IRequest<OrderDto>;
```

```csharp
// Features/Orders/GetOrder/GetOrderHandler.cs
public class GetOrderHandler : IRequestHandler<GetOrderQuery, OrderDto>
{
    private readonly AppDbContext _db;

    public GetOrderHandler(AppDbContext db) => _db = db;

    public async Task<OrderDto> Handle(GetOrderQuery query, CancellationToken ct)
    {
        var order = await _db.Orders
            .Include(o => o.Lines)
            .FirstOrDefaultAsync(o => o.Id == query.Id, ct);

        return order is null
            ? throw new NotFoundException(nameof(Order), query.Id)
            : new OrderDto(order.Id, order.Total, order.Lines.Count);
    }
}
```

```csharp
// Features/Orders/GetOrder/OrderDto.cs
public record OrderDto(Guid Id, decimal Total, int LineCount);
```

Notice what's **inside the slice**: the query, the handler, and the response DTO. The handler talks to `AppDbContext` directly — no repository interface between them. That's not "bad layering"; it's the point. Vertical slices favor **direct, simple data access inside the feature** over a shared abstraction that exists mostly for ceremony.

---

## Vertical Slice vs Clean Architecture

| | Clean Architecture | Vertical Slice |
|--|--------------------|----------------|
| Organizes by | Technical layer (Domain, Application, Infra) | Feature (GetOrder, CreateOrder) |
| Change a feature | Touch multiple layers | Touch one folder |
| Data access | Behind repository interfaces | Direct (`AppDbContext`) inside the slice |
| Best when | Rich domain, many shared rules | CRUD-heavy apps, clear feature boundaries |
| Learning curve | Higher ceremony | Lower ceremony |

Both share one cornerstone: **the domain/entities stay central and business rules stay isolated** — Vertical Slice doesn't throw that away. It just stops *scattering* a feature across layers.

---

## When to Choose Each

- **Choose Clean Architecture** when you have a rich business domain with complex shared rules, multiple teams owning separate layers, or a strong need to keep the domain framework-free at all costs (Topic 15's recipe).
- **Choose Vertical Slice** when your features are fairly independent, the app is CRUD-centric, and you want changes to be **locally isolated** — most backend APIs fit this profile.
- **Honest middle ground:** most teams end up somewhere between — layer *some* shared abstractions (domain, `DbContext`) but slice the features on top.

---

## Combining Both Approaches

They're not enemies — **Clean Architecture's discipline with Vertical Slice's organization** is one of the most popular production setups (see the roadmap's Code Maze playlist):

```
MyApp/
├── Domain/                      ← shared entities + business rules (Clean)
├── Application/
│   └── Common/                  ← shared abstractions only: interfaces, mediatr config
├── Infrastructure/              ← DbContext, EF Core, external services (Clean)
└── Features/                    ← vertical slices on top (Slice)
    ├── Orders/CreateOrder/
    ├── Orders/GetOrder/
    └── Products/ListProducts/
```

The domain layer still enforces business rules; infrastructure still owns EF Core; but *application logic* is sliced by feature. Features can use shared abstractions when they genuinely repeat — without forcing *every* feature through them.

---

## Other Architectures You'll Meet

The roadmap groups several architecture styles together — know them by name and one-liner:

| Architecture | One-Liner |
|--------------|-----------|
| **N-Tier / Layered** | Presentation → Business → Data; simple sequential layers, good starting point |
| **Onion / Clean** | Domain at the center, dependencies point inward, interfaces invert dependencies |
| **Vertical Slice** | Code organized by feature; each feature self-contained |
| **Event-Driven** | Components communicate via events; decoupled, scalable, harder to trace |

There's no "best" — there's *best for this system*. These names mostly describe **where you put a feature's code and how it communicates** — and that's a decision you'll make and revisit as the project grows.

---

## Practice Checkpoint

1. **Restructure** — take one project from Topic 11 and reorganize it as `Features/<Feature>/...` folders.
2. **Slice by feature** — move `GetBook` and `CreateBook` into separate feature folders, each containing its request, handler, and DTO.
3. **Go direct** — in one slice, talk to `AppDbContext` directly instead of a repository; confirm it's simpler.
4. **Compare** — write a short paragraph on what changed vs the layered version: where did code *move*?
5. **Pick the winner** — for your project, argue Clean vs Vertical Slice (or a hybrid) in 3 sentences.
6. **Hybrid setup** — keep `Domain` + `Infrastructure` projects (Clean) but move application logic into feature folders (Slice).
7. **Explore the alternatives** — write one-sentence definitions for N-Tier, Onion, and Event-Driven from memory, then check them against this file.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Milan Jovanović 1 | The explanation of Vertical Slice Architecture | Free | [YouTube](https://www.youtube.com/watch?v=dQdXHRkePr8) |
| Milan Jovanović 2 | Differences vs Clean Architecture, when to use each, and combining them | Free | [YouTube](https://www.youtube.com/watch?v=Az4Z0HJYl-U) |
| Code Maze | Overview of Vertical Slice, Onion, Clean, and Event-Driven architectures | Free | [YouTube](https://www.youtube.com/playlist?list=PLkOmPTFOxKBo_uI0AfU2S1J6Tx5R3J08J) |

---

## What Comes Next

Your code is now well-structured and testable. But it still runs *on your machine*. The next topics get it into production: **Docker** — containerizing your ASP.NET Core apps so they run identically anywhere, from your laptop to the cloud.

[→ 17. Docker](../17-docker.md)