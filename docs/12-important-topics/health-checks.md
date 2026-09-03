# 12. Important Topics in .NET — Health Checks

When your app crashes or its dependencies (database, cache, external API) go down, you want to know *before* users do. **Health checks** expose an endpoint that reports whether your app and its critical dependencies are alive and healthy. Load balancers, orchestration platforms, and monitoring tools poll this endpoint to decide whether your instance is fit to serve traffic.

---

## Why They Matter

- **Load balancers** remove an unhealthy instance from the rotation.
- **Orchestrators** (Kubernetes, Docker) restart or replace unhealthy containers.
- **Monitoring** alerts your team when a dependency fails.
- **Debugging** gives a quick, structured snapshot of what's up and what's not.

Every production-ready .NET app you'll meet (especially at scale) exposes a `/health` endpoint. This one is non-negotiable for real deployments.

---

## A Basic Health Check

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddHealthChecks();

var app = builder.Build();

app.MapHealthChecks("/health");

app.Run();
```

That single endpoint returns **200 OK** when healthy and **503** when unhealthy — the HTTP status is the whole contract for load balancers.

---

## Checking Dependencies on Top

A health check that only reports "the process is up" misses the point. Use the **EF Core integration** to also verify database connectivity:

```bash
dotnet add package Microsoft.Extensions.Diagnostics.HealthChecks.EntityFrameworkCore
```

```csharp
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(conn));

builder.Services
    .AddHealthChecks()
    .AddDbContextCheck<AppDbContext>();   // pings the DB
```

Now if the database goes down, the endpoint returns **503** even though the process is running — this is what actually protects you.

---

## Custom Health Checks

For anything EF Core doesn't cover (an external API, a Redis cache), write an `IHealthCheck`:

```csharp
public class ExternalApiHealthCheck : IHealthCheck
{
    private readonly HttpClient _http;

    public ExternalApiHealthCheck(HttpClient http) => _http = http;

    public async Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context, CancellationToken ct)
    {
        try
        {
            var response = await _http.GetAsync("https://api.example.com/ping", ct);
            return response.IsSuccessStatusCode
                ? HealthCheckResult.Healthy("External API is reachable.")
                : HealthCheckResult.Unhealthy("External API returned an error.");
        }
        catch (Exception ex)
        {
            return HealthCheckResult.Unhealthy("External API is unreachable.", ex);
        }
    }
}
```

Register it:

```csharp
builder.Services.AddHttpClient();
builder.Services
    .AddHealthChecks()
    .AddDbContextCheck<AppDbContext>()
    .AddCheck<ExternalApiHealthCheck>("external-api");
```

---

## Health Check Options and Response Format

Customize what comes back with `HealthCheckOptions`. A common pattern is returning all individual results as JSON so operators can see *which* dependency failed:

```csharp
app.MapHealthChecks("/health", new HealthCheckOptions
{
    ResponseWriter = async (context, report) =>
    {
        context.Response.ContentType = "application/json";

        var result = JsonSerializer.Serialize(new
        {
            status = report.Status.ToString(),
            checks = report.Entries.Select(e => new
            {
                name = e.Key,
                status = e.Value.Status.ToString(),
                description = e.Value.Description,
                duration = e.Value.Duration
            })
        });

        await context.Response.WriteAsync(result);
    }
});
```

Output:

```json
{
  "status": "Unhealthy",
  "checks": [
    { "name": "AppDbContext", "status": "Healthy", "duration": "00:00:00.0100000" },
    { "name": "external-api", "status": "Unhealthy", "description": "External API is unreachable." }
  ]
}
```

Now you can see at a glance: *the app is up, but the external API is down.*

---

## Readiness vs Liveness

Large deployments split health into two checks:

| Check | Question | Status if failing |
|-------|----------|-------------------|
| **Liveness** | Is the process running? | Restart the container |
| **Readiness** | Is it ready to serve traffic (deps up)? | Remove from load balancer, don't restart |

In Kubernetes terms, `/health/live` decides whether to restart the pod; `/health/ready` decides whether to route traffic to it. The `MapHealthChecks` approach maps naturally to two endpoints.

---

## Practice Checkpoint

1. Enable `AddHealthChecks()` and `MapHealthChecks("/health")`.
2. Add the EF Core integration and verify the endpoint returns 503 when the DB is down.
3. Write a custom `IHealthCheck` that pings an external API.
4. Add a custom JSON response writer that lists each dependency's status.
5. Stop your database and confirm `/health` flips from 200 to 503.
6. Reason about liveness vs readiness and sketch two endpoints for `/health/live` and `/health/ready`.
7. Wire a local loader to poll `/health` and confirm an unhealthy status takes the app out of rotation.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Health Check 1 | One of the most important ideas to apply in your projects | Free | [YouTube](https://www.youtube.com/watch?v=4abSfjdzqms) |
| Health Check 2 | A second take with a different angle | Free | [YouTube](https://www.youtube.com/watch?v=p2faw9DCSsY) |
