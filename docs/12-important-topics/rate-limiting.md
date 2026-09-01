# 12. Important Topics in .NET — Rate Limiting

A public API can be hammered by a bad client, a misbehaving script, or a deliberate **Denial-of-Service (DoS) attack**. **Rate limiting** is how you protect your server — you decide *how many requests a caller may make within a time window* and reject the rest. ASP.NET Core ships with a built-in rate limiter since .NET 7, so you don't need a third-party library for the basics.

---

## What Rate Limiting Solves

Without limits, a single client (or one IP) can:

- **Exhaust CPU / memory** by flooding your endpoints.
- **Consume your database** with thousands of queries a second.
- **Spike your cloud bill** (each request costs money at scale).

Rate limiting caps the damage by enforcing a policy: *"at most 100 requests per minute per client."*

---

## Enabling the Built-in Rate Limiter

Add the package, then register policies in `Program.cs`:

```bash
dotnet add package Microsoft.AspNetCore.RateLimiting
```

```csharp
// Program.cs
builder.Services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;

    options.AddFixedWindowLimiter("fixed", opt =>
    {
        opt.PermitLimit = 10;          // max 10 requests...
        opt.Window = TimeSpan.FromMinutes(1);  // ...per 1 minute
        opt.QueueLimit = 2;            // allow 2 to wait in queue
    });
});

var app = builder.Build();
app.UseRateLimiter();   // must come before endpoint mapping
```

Now apply the policy to an endpoint group or controller:

```csharp
// Minimal API
app.MapGet("/api/search", (string q) => Results.Ok($"Searching: {q}"))
   .RequireRateLimiting("fixed");

// Or limit a whole group
var api = app.MapGroup("/api");
api.RequireRateLimiting("fixed");
```

For controllers, use the `[EnableRateLimiting("fixed")]` attribute on the action or controller class.

---

## The Four Built-in Algorithms

| Algorithm | How It Works | Good For |
|-----------|--------------|----------|
| **Fixed Window** | A counter resets at the start of each fixed window | Simple, predictable |
| **Sliding Window** | Counts over a window that slides with each request — smoother bursts | Fairer than fixed |
| **Token Bucket** | Tokens refill at a steady rate; each request spends one | Natural bursts, steady long-term rate |
| **Concurrency** | Limits simultaneous in-flight requests, not rate | Protecting compute-heavy endpoints |

```csharp
// Sliding window
options.AddSlidingWindowLimiter("sliding", opt =>
{
    opt.PermitLimit = 10;
    opt.Window = TimeSpan.FromMinutes(1);
    opt.SegmentsPerWindow = 5;      // 5 x 12-second segments
    opt.QueueLimit = 2;
});

// Token bucket
options.AddTokenBucketLimiter("token", opt =>
{
    opt.TokenLimit = 10;
    opt.QueueLimit = 2;
    opt.ReplenishmentPeriod = TimeSpan.FromSeconds(1);
    opt.TokensPerPeriod = 1;
});

// Concurrency
options.AddConcurrencyLimiter("concurrency", opt =>
{
    opt.PermitLimit = 20;
    opt.QueueLimit = 5;
});
```

---

## Per-Client Limits and Partitions

Out of the box, limits apply per partition. The **default partitioner keys on a per-server basis**, but you usually want to key per user or per IP. Use a custom `PartitionedRateLimiter` to key on the client identity:

```csharp
options.GlobalLimiter = PartitionedRateLimiter.Create<HttpContext, string>(context =>
{
    // Key by IP address
    string key = context.Connection.RemoteIpAddress?.ToString() ?? "unknown";
    return RateLimitPartition.GetFixedWindowLimiter(key, _ => new FixedWindowRateLimiterOptions
    {
        AutoReplenish = true,
        PermitLimit = 20,
        Window = TimeSpan.FromMinutes(1)
    });
});
```

Now each distinct IP gets **its own** 20-request-per-minute budget — exactly what protects a public API from one abusive caller.

---

## How the Client Sees Rejection

When a request exceeds the limit, ASP.NET Core returns **429 Too Many Requests**, optionally with a `Retry-After` header telling the client when to try again:

```json
{
  "status": 429,
  "title": "Too Many Requests",
  "detail": "Request limit exceeded"
}
```

Good clients should **back off** on a 429 and retry after `Retry-After`.

---

## Practice Checkpoint

1. Add the `Microsoft.AspNetCore.RateLimiting` package.
2. Configure a **fixed window** policy of 10 requests per minute with a queue of 2.
3. Apply it to a `/api/search` minimal API endpoint with `.RequireRateLimiting("fixed")`.
4. Add a **token bucket** policy and reason about when it fits better than a fixed window.
5. Create a `PartitionedRateLimiter` that keys per client IP.
6. Call your endpoint rapidly in a browser/tool and confirm you get a `429` after the limit.
7. Read the `Retry-After` header and verify it matches your window.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Rate Limiting | Protects your server from DoS attacks | Free | [YouTube](https://www.youtube.com/watch?v=bOfOo3Zsfx0&ab_channel=MohamadLawand) |
