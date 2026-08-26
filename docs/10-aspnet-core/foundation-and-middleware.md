# 10. ASP.NET Core — Day 1: Foundation & Middleware

How ASP.NET Core actually works under the hood — the hosting model, Kestrel, the request pipeline, and middleware. Before you build controllers and APIs, you need to understand what happens between an HTTP request arriving and a response going back.

---

## How an ASP.NET Core App Starts

When you run `dotnet run`, here's what happens:

1. **.NET host starts** — the Generic Host boots up, loading configuration and logging.
2. **Kestrel starts** — the built-in web server opens a TCP port and listens for HTTP requests.
3. **Middleware pipeline is built** — a chain of components that process each request.
4. **App starts listening** — requests flow through the middleware chain, get handled, and responses go back.

You don't manage threads, sockets, or HTTP parsing — Kestrel handles all of that.

---

## Kestrel — The Built-In Web Server

Kestrel is the web server that ships with ASP.NET Core. It's fast, cross-platform, and production-ready:

- **HTTP/1.1, HTTP/2, HTTP/3** — supports all modern protocols.
- **Cross-platform** — runs on Windows, macOS, Linux.
- **Self-hosted** — the app manages its own web server (no IIS/Apache required for development).
- **Runs behind a reverse proxy** — in production, you typically put Nginx, IIS, or a load balancer in front of Kestrel.

In development, Kestrel is all you need. In production, you run behind a reverse proxy that handles SSL termination, static files, and load balancing — then forwards requests to Kestrel.

---

## The Host and Program.cs

Every ASP.NET Core app starts with a host. The modern (minimal hosting) template puts everything in `Program.cs`:

```csharp
// Program.cs — minimal hosting (default since .NET 6)
var builder = WebApplication.CreateBuilder(args);

// Add services to the container (DI, logging, configuration, etc.)
builder.Services.AddControllers();

var app = builder.Build();

// Configure the request pipeline (middleware)
app.MapControllers();

app.Run();
```

Two phases:
- **Build phase** (`builder.Services.*`) — register services: dependency injection, logging, configuration, MVC, etc.
- **Configure phase** (`app.*`) — set up middleware: what handles each request.

The `WebApplication.CreateBuilder(args)` does a lot behind the scenes:
- Reads `appsettings.json` and environment variables.
- Sets up logging (console, debug, event source).
- Configures Kestrel with default settings.
- Creates a `WebApplicationBuilder` with a service collection and configuration.

---

## What Is Middleware

Middleware is software that sits in the request pipeline. Each middleware can:

1. **Process the request** — do work before passing it on.
2. **Call the next middleware** — pass the request further down the chain.
3. **Short-circuit** — stop the pipeline and return a response immediately.

Think of it as a pipeline of handlers:

```
Request → [Middleware 1] → [Middleware 2] → [Middleware 3] → [Endpoint]
Response ← [Middleware 1] ← [Middleware 2] ← [Middleware 3]
```

Each middleware sees the request, does something, and decides whether to pass it on. When the endpoint returns, the response flows back through the same middleware in reverse.

---

## Built-In Middleware

ASP.NET Core ships with middleware for common tasks:

```csharp
var app = builder.Build();

app.UseExceptionHandler("/error");      // catches unhandled exceptions
app.UseHsts();                          // HTTP Strict Transport Security
app.UseHttpsRedirection();              // redirects HTTP → HTTPS
app.UseStaticFiles();                   // serves wwwroot/ files
app.UseRouting();                       // endpoint routing
app.UseAuthentication();                // who are you?
app.UseAuthorization();                 // are you allowed?
app.MapControllers();                   // maps controller endpoints

app.Run();
```

**Order matters.** Middleware runs in the order it's added. Authentication must come before Authorization. Routing must come before endpoint mapping. The documentation lists the recommended order.

---

## Custom Middleware

### Inline Middleware (Lambda)

For simple cases, use a lambda:

```csharp
app.Use(async (context, next) =>
{
    // Before the next middleware
    var start = Stopwatch.StartNew();

    await next();  // call the next middleware

    // After the response comes back
    start.Stop();
    var elapsed = start.ElapsedMilliseconds;
    Console.WriteLine($"Request {context.Request.Path} took {elapsed}ms");
});
```

### Custom Middleware Class

For reusable, testable middleware, write a class:

```csharp
// Middleware/RequestTimingMiddleware.cs
public class RequestTimingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<RequestTimingMiddleware> _logger;

    // Constructor receives the next middleware and dependencies
    public RequestTimingMiddleware(RequestDelegate next, ILogger<RequestTimingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    // InvokeAsync is called for each request
    public async Task InvokeAsync(HttpContext context)
    {
        var start = Stopwatch.StartNew();

        await _next(context);  // pass to next middleware

        start.Stop();
        _logger.LogInformation("Request {Path} took {Elapsed}ms",
            context.Request.Path, start.ElapsedMilliseconds);
    }
}
```

Register it in `Program.cs`:

```csharp
app.UseMiddleware<RequestTimingMiddleware>();
```

### Extension Method (Convention)

Wrap middleware registration in an extension method for clean `Program.cs`:

```csharp
// Middleware/RequestTimingMiddlewareExtensions.cs
public static class RequestTimingMiddlewareExtensions
{
    public static IApplicationBuilder UseRequestTiming(this IApplicationBuilder builder)
    {
        return builder.UseMiddleware<RequestTimingMiddleware>();
    }
}
```

Now `Program.cs` reads:

```csharp
app.UseRequestTiming();
```

---

## Middleware Pipeline — Visual

A typical ASP.NET Core pipeline:

```
Request arrives
    ↓
Exception Handler (catches errors)
    ↓
HSTS (security header)
    ↓
HTTPS Redirect
    ↓
Static Files (serves CSS/JS/images, short-circuits if matched)
    ↓
Routing (matches URL to endpoint)
    ↓
Authentication (identifies the user)
    ↓
Authorization (checks permissions)
    ↓
Controller / Minimal API endpoint
    ↓
Response goes back up through the pipeline
```

If any middleware short-circuits (e.g., `UseStaticFiles` finds the file), the rest of the pipeline is skipped — the response goes directly back.

---

## Endpoint Routing

Endpoint routing is how ASP.NET Core matches a URL to code:

```csharp
app.UseRouting();

app.MapControllers();                              // MVC controllers
app.MapGet("/hello", () => "Hello World!");       // minimal API
app.MapGet("/users/{id}", (int id) => $"User {id}");
```

`UseRouting()` evaluates all endpoints and picks the best match. `MapControllers()` maps controller actions. `MapGet()`/`MapPost()` map minimal API endpoints.

The `[Route]` attribute on controllers and the `[HttpGet]`/`[HttpPost]` attributes on actions define the URL patterns:

```csharp
[Route("api/[controller]")]
public class BooksController : ControllerBase
{
    [HttpGet("{id}")]
    public IActionResult GetById(int id) => Ok();
}
```

---

## The HttpContext

Every request creates an `HttpContext` — the single object that carries everything about the current request:

```csharp
app.MapGet("/demo", (HttpContext context) =>
{
    var method  = context.Request.Method;         // "GET"
    var path    = context.Request.Path;           // "/demo"
    var query   = context.Request.Query["name"];  // query string
    var header  = context.Request.Headers["Accept"];
    var body    = await context.Request.ReadFromJsonAsync<Book>();
    var user    = context.User;                   // authenticated user

    context.Response.StatusCode = 200;
    context.Response.ContentType = "application/json";
});
```

In controllers, you access it through inherited properties (`HttpContext`, `Request`, `Response`, `User`).

---

## appsettings.json and Configuration

Configuration lives in `appsettings.json` and environment-specific overrides:

```json
{
  "ConnectionStrings": {
    "Default": "Server=.;Database=BookstoreDb;Trusted_Connection=True;"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```

Read configuration in `Program.cs` or inject `IConfiguration`:

```csharp
// In Program.cs
var connectionString = builder.Configuration.GetConnectionString("Default");

// In a service
public class BookService(IConfiguration config)
{
    private readonly string _connectionString = config.GetConnectionString("Default")!;
}
```

Environment overrides: `appsettings.Development.json`, `appsettings.Production.json`.

---

## Practice Checkpoint

1. **Create a project** — `dotnet new webapi -n MiddlewareDemo` (minimal API template).
2. **Trace the pipeline** — add `app.Use()` to log before and after every request; observe the output for different URLs.
3. **Build custom middleware** — write a `RequestTimingMiddleware` that logs how long each request takes.
4. **Short-circuit** — add middleware that returns a `503 Service Unavailable` for any request to `/maintenance`.
5. **Middleware order** — move your timing middleware before and after `UseRouting()` and observe what changes.
6. **Configuration** — add a custom setting to `appsettings.json`, read it in a minimal endpoint, and return it.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Codographia | MVC & API course | Free | [YouTube](https://www.youtube.com/playlist?list=PLX1bW_GeBRhAjpkPCTpKXJoFGe2ZpYGUC) |
| Passionate Coders | Covers most concepts up to building an API App | Free | [YouTube](https://www.youtube.com/watch?v=u6qKcApsX4E) |
| Metigator 1 | — | Free | [YouTube](https://www.youtube.com/playlist?list=PL3ewn8T-zRWgO-GAdXjVRh-6thRog6ddg) |

---

## What Comes Next

Now that you understand the foundation and middleware pipeline, the next day builds on it with **MVC** — Models, Views, Controllers, Razor syntax, routing, model binding, and validation.

[→ Day 2: MVC](mvc.md)
