# 11. ASP.NET Core Projects

Theory is worthless until you ship. You now understand middleware, MVC, Web API, dependency injection, configuration, and logging — the whole machine behind an ASP.NET Core app. This topic is about **putting it together**: real, buildable applications that force you to apply everything from the previous ten topics. Reading about projects is not the same as building them — this is where the handbook stops holding your hand.

The goal of this topic is not to learn a new framework feature. It's to **internalize the architecture** — how a professional .NET codebase is organized, how layers talk to each other, and how the pieces from earlier topics (EF Core, Dapper, LINQ, SOLID, unit tests) fit into a real product.

---

## Why Build Projects

Every earlier topic gave you a *tool*. Projects give you a *system*. They matter because:

- **They connect the dots** — a `Book` entity moves through your repository, into a service, out through a controller, and into a JSON response. Each layer alone is simple; the **flow between layers** is what professionals are paid to get right.
- **They reveal stack gaps** — you'll hit routing issues, N+1 queries, and validation edge cases that no single tutorial prepares you for.
- **They build your portfolio** — a finished, working application is the strongest proof of skill in an interview.
- **They're reusable** — the structure you build once becomes your personal template for the next project.

Pick **one project, build it end to end, and polish it**. Depth beats breadth.

---

## The Project Options

The roadmap (Section 15 — ASP.NET Core Projects) lays out a set of capstone projects. They fall into a few distinct types. Choose based on what you want to practice:

| Project | Type | What You Practice | Architecture |
|---------|------|-------------------|--------------|
| E-Commerce (Coding Courses) | MVC | Classic MVC, payment integration (PayPal) | Monolith |
| E-Commerce (Bhrugen Patel) | MVC | MVC, N-Tier layering, payment (Stripe), identity | N-Tier |
| Blog Site (Raw Coding) | MVC | MVC basics, CRUD, simple CMS | Monolith |
| Small API (Jakub Kozera) | API | Clean Architecture, CQRS, testing, deploy to Azure | Clean Architecture |
| E-Commerce API (Neil Cummings) | API | Web API, Angular client, full product | API + Frontend |
| Applied architectures (Net Blueprints) | Architectures | N-Tier, Clean, Onion side by side | Multiple |

All are worth knowing. But for your **first** capstone, pick one of these three paths:

### Path A — Master MVC (recommended for MVC-focused roles)
Build the **E-Commerce MVC** project. It's a complete store: product catalog, shopping cart, checkout, and payments. You'll practice views, forms, model binding, validation, and session state — the full MVC experience.

### Path B — Master the API + Architecture (recommended for API-focused roles)
Build the **Jakub Kozera** or **Neil Cummings** API project. You'll structure a real API with **Clean Architecture and CQRS**, write tests, and publish it. This is the most relevant path for a modern backend engineer.

### Path C — Crank out a simple one first
If you're low on time or confidence, build a simple **Blog Site** first. One domain, straightforward CRUD, no payments. It locks in the fundamentals before you add architectural complexity.

---

## What a Professional Project Structure Looks Like

Before you start, know where you're going. A professional ASP.NET Core project is **layered** — each layer has one responsibility and depends only on the layer below it. The most common layering is **N-Tier** (also called Layered):

```
MyStore/
├── MyStore.Web/               # Presentation — controllers, views, DTOs, middleware
├── MyStore.Application/       # Business logic — services, use cases, validation
├── MyStore.Core/              # Domain — entities, enums, interfaces
└── MyStore.Infrastructure/    # Data access — DbContext, repositories, EF Core/Dapper
```

The dependency rule: **`Web` → `Application` → `Core`, and `Infrastructure` → `Core`**. `Core` knows nothing about EF Core, controllers, or JSON. This is exactly the dependency-inversion idea from Topic 04 (SOLID) — the high-level business logic never depends on low-level details.

> **Note:** This is the *N-Tier / Layered* structure. The roadmap mentions **Clean Architecture** and **Onion** too (Topics 20). The organizing principle is identical — the only difference is how aggressively you isolate the domain. Start with simple N-Tier; the others are refinements on the same instinct.

---

## A Walkthrough — Building an E-Commerce MVC App

To make this concrete, let's trace the full path of a single feature — **adding a product to a cart** — through a well-structured MVC app. This mirrors the step-by-step reality of building the project.

### 1. Scaffold the Projects

```bash
# The web project
dotnet new mvc -n MyStore.Web

# Support projects (a .NET 8+ solution-style layout)
dotnet new classlib -n MyStore.Core
dotnet new classlib -n MyStore.Application
dotnet new classlib -n MyStore.Infrastructure

# Wire them together
dotnet sln add MyStore.Web MyStore.Core MyStore.Application MyStore.Infrastructure
dotnet add MyStore.Application reference MyStore.Core
dotnet add MyStore.Infrastructure reference MyStore.Core
dotnet add MyStore.Web reference MyStore.Application
dotnet add MyStore.Web reference MyStore.Infrastructure
```

### 2. Define the Domain in `Core`

`Core` holds entities and the interfaces that the other layers depend on — no EF Core, no framework:

```csharp
// MyStore.Core/Entities/Product.cs
namespace MyStore.Core.Entities;

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public int Stock { get; set; }
}
```

```csharp
// MyStore.Core/Entities/CartItem.cs
namespace MyStore.Core.Entities;

public class CartItem
{
    public int ProductId { get; set; }
    public string ProductName { get; set; } = string.Empty;
    public decimal UnitPrice { get; set; }
    public int Quantity { get; set; }

    public decimal LineTotal => UnitPrice * Quantity;
}
```

```csharp
// MyStore.Core/Interfaces/IProductRepository.cs
namespace MyStore.Core.Interfaces;

public interface IProductRepository
{
    Task<Product?> GetByIdAsync(int id);
}
```

The interface lives in `Core`; the implementation lives in `Infrastructure`. That's dependency inversion in action.

### 3. Implement Persistence in `Infrastructure`

`Infrastructure` is the only layer allowed to touch EF Core:

```csharp
// MyStore.Infrastructure/Data/ProductRepository.cs
using Microsoft.EntityFrameworkCore;
using MyStore.Core.Entities;
using MyStore.Core.Interfaces;

namespace MyStore.Infrastructure.Data;

public class ProductRepository : IProductRepository
{
    private readonly AppDbContext _db;
    public ProductRepository(AppDbContext db) => _db = db;

    public async Task<Product?> GetByIdAsync(int id)
        => await _db.Products.FindAsync(id);
}
```

### 4. Write Business Logic in `Application`

`Application` coordinates repositories and business rules. It never talks to EF Core directly:

```csharp
// MyStore.Application/Services/Cart/CartService.cs
using MyStore.Core.Entities;
using MyStore.Core.Interfaces;

namespace MyStore.Application.Services.Cart;

public class CartService
{
    private readonly IProductRepository _products;

    public CartService(IProductRepository products) => _products = products;

    // Add a product to the cart; returns null if out of stock
    public async Task<CartItem?> AddToCartAsync(
        int productId, Dictionary<int, CartItem> cart, int quantity)
    {
        var product = await _products.GetByIdAsync(productId);
        if (product is null || product.Stock < quantity)
            return null;

        if (cart.TryGetValue(productId, out var existing))
            existing.Quantity += quantity;
        else
            cart[productId] = new CartItem
            {
                ProductId = product.Id,
                ProductName = product.Name,
                UnitPrice = product.Price,
                Quantity = quantity,
            };

        return cart[productId];
    }
}
```

### 5. Serve It From the Web Layer

The controller resolves services via DI (registered in `Program.cs`) and hands data to a view:

```csharp
// MyStore.Web/Controllers/CartController.cs
using Microsoft.AspNetCore.Mvc;
using MyStore.Application.Services.Cart;

namespace MyStore.Web.Controllers;

public class CartController : Controller
{
    private readonly CartService _cart;
    private const string CartSessionKey = "Cart";

    public CartController(CartService cart) => _cart = cart;

    [HttpPost]
    public async Task<IActionResult> Add(int productId, int quantity)
    {
        var cart = HttpContext.Session.Get<Dictionary<int, CartItem>>(CartSessionKey)
                   ?? new Dictionary<int, CartItem>();

        var item = await _cart.AddToCartAsync(productId, cart, quantity);
        if (item is null) return NotFound();

        HttpContext.Session.Set(CartSessionKey, cart);
        return RedirectToAction("Index");
    }

    public IActionResult Index()
    {
        var cart = HttpContext.Session.Get<Dictionary<int, CartItem>>(CartSessionKey)
                   ?? new Dictionary<int, CartItem>();
        return View(cart.Values);
    }
}
```

### 6. Register Services in `Program.cs`

```csharp
// MyStore.Web/Program.cs
builder.Services.AddScoped<IProductRepository, ProductRepository>();
builder.Services.AddScoped<CartService>();
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("Default")));
builder.Services.AddSession();   // needed for the cart

var app = builder.Build();
// ... standard middleware ...

app.UseSession();                // must come before UseAuthorization
app.UseAuthorization();
app.MapControllers();
app.Run();
```

### 7. The View

```cshtml
@model IEnumerable<CartItem>
<h1>Your Cart</h1>
<table class="table">
    <thead>
        <tr><th>Product</th><th>Price</th><th>Qty</th><th>Total</th></tr>
    </thead>
    <tbody>
    @foreach (var item in Model)
    {
        <tr>
            <td>@item.ProductName</td>
            <td>@item.UnitPrice</td>
            <td>@item.Quantity</td>
            <td>@item.LineTotal</td>
        </tr>
    }
    </tbody>
</table>
<a asp-action="Checkout" class="btn btn-primary">Checkout</a>
```

---

## Where the Other Technologies Fit

A complete project pulls in tools from earlier topics. Map them out before you build so nothing is new *at the same time you're* learning the architecture:

| Handbook Topic | Where It Appears in the Project |
|----------------|-------------------------------|
| Git & GitHub | Version control from the first commit; branches for features |
| SOLID | Layers and interfaces that let you swap implementations |
| Database + SQL | Designing the schema before EF Core touches it |
| EF Core / Dapper | Data access in the `Infrastructure` layer |
| LINQ | Querying collections in services (filtering, ordering carts) |
| Unit Testing | Testing `CartService` logic without a real database |
| ASP.NET Core MVC / API | The presentation layer this whole topic runs on |

If a topic feels shaky, go back and review it *before* it shows up in the project. Knowing roughly where each fits is half the battle.

---

## Testing as You Build

A project is the perfect place to practice Topic 09 (Unit Testing), because you finally have logic worth testing. `CartService` is a clean test target — it depends only on an interface:

```csharp
// MyStore.Tests/CartServiceTests.cs
using MyStore.Application.Services.Cart;
using MyStore.Core.Entities;
using MyStore.Core.Interfaces;
using Moq;

public class CartServiceTests
{
    private readonly Mock<IProductRepository> _repo = new();

    [Fact]
    public async Task AddToCart_WhenInStock_AddsItem()
    {
        _repo.Setup(r => r.GetByIdAsync(1))
             .ReturnsAsync(new Product { Id = 1, Name = "Book", Price = 20m, Stock = 5 });

        var service = new CartService(_repo.Object);
        var cart = new Dictionary<int, CartItem>();

        var item = await service.AddToCartAsync(1, cart, 2);

        Assert.NotNull(item);
        Assert.Equal(2, item!.Quantity);
    }

    [Fact]
    public async Task AddToCart_WhenOutOfStock_ReturnsNull()
    {
        _repo.Setup(r => r.GetByIdAsync(1))
             .ReturnsAsync(new Product { Id = 1, Name = "Book", Price = 20m, Stock = 1 });

        var service = new CartService(_repo.Object);

        var item = await service.AddToCartAsync(1, new Dictionary<int, CartItem>(), 5);

        Assert.Null(item);
    }
}
```

Notice what this proves: you tested the **business rule** (stock validation, quantity accumulation) without touching a database, a browser, or a server. That speed and confidence is what enables you to refactor fearlessly.

---

## Practice Checkpoint

1. **Pick a path** — choose the MVC E-Commerce, the API + Clean Architecture, or the Blog project. Commit to one.
2. **Scaffold the structure** — create `Web` / `Application` / `Core` / `Infrastructure` / `Tests` projects and wire the references.
3. **Design the schema first** — write the database tables (products, categories, orders) before any code.
4. **Implement one feature end to end** — product list → product detail → add to cart — following the layer flow above.
5. **Add EF Core** — map your entities, run a migration, persist the data.
6. **Write four unit tests** — two happy-path and two edge-case tests for your service layer.
7. **Add payments** — integrate either PayPal (Coding Courses) or Stripe (Bhrugen Patel).
8. **Polish** — validation, error handling, HTTPS, a clean readme, and a `git log` full of focused commits.
9. **Ship it** — deploy to a free host (Azure free tier, Railway, or Render) so you have a live URL.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Resource | What You Get | Cost | Link |
|----------|--------------|------|------|
| Coding Courses | E-Commerce MVC (monolith + PayPal) | Paid | [Udemy](https://www.udemy.com/course/aspnet-core-mvc-guide/) |
| Bhrugen Patel | E-Commerce MVC (N-Tier + Stripe) | Paid | [Udemy](https://www.udemy.com/course/complete-aspnet-core-21-course) |
| Raw Coding | Blog site (MVC) — note: older, useful to recognize version differences | Free | [YouTube](https://www.youtube.com/playlist?list=PLOeFnOV9YBa6dkT4-FxFXtS9Xr-mfE09y) |
| Jakub Kozera | Small API: Clean Architecture, CQRS, testing, Azure publish | Paid | [Udemy](https://www.udemy.com/course/aspnet-core-web-api-clean-architecture-azure/) |
| Neil Cummings | E-Commerce API + Angular client | Paid | [Udemy](https://www.udemy.com/course/build-an-app-with-aspnet-core-and-angular-from-scratch/) |
| algorithm bytes | Broad set of technologies, free | Free | [YouTube](https://www.youtube.com/playlist?list=PLroxM4FSDWG3F0F51Ov6a2LcTulpMkv1Y) |
| Code with C | 40 finished projects + 23 ideas | Free | [Code with C](https://www.codewithc.com/asp-net-projects-with-source-code/) |
| Net Blueprints | 5 architecture projects (N-Tier, Clean, Onion...) — usable as templates | Free | [Net Blueprints PDF](https://attachments.convertkitcdnn2.com/341605/06b40d82-313e-46f8-bdfb-1b8e0844ce32/net-blueprints.pdf) |

---

## What Comes Next

You've built your first real application — congratulations. That alone qualifies you as a working backend developer. But two things still separate a junior from someone who can own a system: the *patterns* professionals reuse daily (Repository, UnitOfWork, JWT, Identity, logging, background jobs) and a formal way to organize larger codebases (Clean Architecture, Vertical Slice, DDD, Docker).

The next topic introduces the **Important Topics in .NET** — the everyday tools and patterns real teams reach for, starting with the Repository Pattern & Unit of Work and moving through authentication, logging, and beyond.

[→ 12. Important Topics in .NET](../12-important-topics/)
