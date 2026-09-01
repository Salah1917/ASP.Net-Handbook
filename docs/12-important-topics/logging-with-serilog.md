# 12. Important Topics in .NET — Logging with Serilog

ASP.NET Core has a solid built-in logging abstraction (Topic 10), but production teams usually reach for **Serilog** — the de-facto standard structured logging library for .NET. It takes the same `ILogger<T>` calls you already write and routes them to powerful **sinks** (console, files, databases, alerting) as structured, queryable events.

---

## Why Structured Logging

`LogInformation("Fetched book {Id}", id)` doesn't just format a string — it *captures structured data*:

```json
{
  "Timestamp": "2026-08-30T10:00:00Z",
  "Level": "Information",
  "MessageTemplate": "Fetched book {Id}",
  "Properties": { "Id": 42, "RequestId": "abc-123" }
}
```

Because `Id` is a **property**, not just text in a message, you can *query* on it later ("show me all errors where Id = 42"). Plain text logging can't do that. That's the whole point of Serilog.

---

## Getting Started

Install the packages:

```bash
dotnet add package Serilog.AspNetCore
```

Then configure Serilog as the logging provider in `Program.cs`:

```csharp
using Serilog;

var builder = WebApplication.CreateBuilder(args);

Log.Logger = new LoggerConfiguration()
    .WriteTo.Console()
    .WriteTo.File("logs/myapp.log", rollingInterval: RollingInterval.Day)
    .CreateLogger();

builder.Host.UseSerilog();

var app = builder.Build();
// ... endpoints ...
app.Run();
```

Now every `ILogger<T>` and every framework log goes through Serilog.

---

## Sinks — Where Logs Go

A **sink** is a destination. Serilog has sinks for everything:

| Sink | Where Logs Go | Use When |
|------|---------------|----------|
| `Console` | Terminal output | Development |
| `File` | Text files (with daily rolling) | Simple production setups |
| `Seq` | A log server with a searchable UI | You want to query logs |
| `Elasticsearch` | Centralized index | Large distributed systems |
| `Application Insights` | Azure monitoring data | Deploying to Azure |

```csharp
Log.Logger = new LoggerConfiguration()
    .WriteTo.Console()
    .WriteTo.Seq("http://localhost:5341")      // needs Serilog.Sinks.Seq
    .WriteTo.File("logs/myapp.log", rollingInterval: RollingInterval.Day)
    .CreateLogger();
```

`rollingInterval: RollingInterval.Day` creates one file per day (`myapp20260830.log`, ...), preventing a single file from growing forever.

---

## Minimum Level and Filtering

Control severity thresholds in code or in `appsettings.json`:

```csharp
Log.Logger = new LoggerConfiguration()
    .MinimumLevel.Information()                 // ignore Debug/Trace globally
    .MinimumLevel.Override("Microsoft", LogEventLevel.Warning)  // quiet the framework
    .WriteTo.Console()
    .CreateLogger();
```

Or read from configuration (the `Serilog` section):

```csharp
// appsettings.json
{
  "Serilog": {
    "MinimumLevel": {
      "Default": "Information",
      "Override": { "Microsoft.AspNetCore": "Warning" }
    },
    "WriteTo": [ { "Name": "Console" } ]
  }
}
```

```csharp
builder.Host.UseSerilog((context, config) =>
    config.ReadFrom.Configuration(context.Configuration));
```

---

## Enrichers — Add Context to Every Event

**Enrichers** attach extra properties to every log event — e.g. the HTTP request path, the user, or the machine name:

```csharp
Log.Logger = new LoggerConfiguration()
    .Enrich.FromLogContext()          // merge ambient properties set during the request
    .Enrich.WithMachineName()         // needs Serilog.Enrichers.Environment
    .WriteTo.Console()
    .CreateLogger();
```

You can also push extra context into a scope so a whole request's logs share it:

```csharp
app.Use(async (context, next) =>
{
    using (LogContext.PushProperty("Path", context.Request.Path))
    using (LogContext.PushProperty("User", context.User.Identity?.Name))
    {
        await next();
    }
});
```

Now every log emitted *during that request* carries `Path` and `User` — invaluable when tracing a single failed request across your logs.

---

## Using It in Your Code

You keep injecting `ILogger<T>` exactly as in Topic 10 — nothing changes in your services:

```csharp
public class BookService
{
    private readonly ILogger<BookService> _logger;
    private readonly IBookRepository _repo;

    public BookService(ILogger<BookService> logger, IBookRepository repo)
    {
        _logger = logger;
        _repo = repo;
    }

    public async Task<Book?> GetByIdAsync(int id)
    {
        _logger.LogInformation("Fetching book {BookId}", id);
        var book = await _repo.GetByIdAsync(id);

        if (book is null)
            _logger.LogWarning("Book {BookId} not found", id);

        return book;
    }
}
```

The `{BookId}` placeholder is a **named property** — Serilog stores it as structured data, searchable in Seq/Elasticsearch, in addition to the formatted message.

---

## Practice Checkpoint

1. Install `Serilog.AspNetCore`, write to the **Console** and a daily-rolling **File** sink.
2. Configure a `MinimumLevel` of Information, but override `Microsoft` to Warning.
3. Replace `builder.Host.UseSerilog()` and confirm framework logs appear.
4. Add an `Enrich.FromLogContext()` and push `Path` + `User` properties for every request.
5. Write service logs with named `{BookId}` placeholders and confirm they appear as structured properties.
6. Move the Serilog configuration into `appsettings.json` and read it at startup.
7. (Optional) Point a **Seq** sink at a local Seq instance and query for all errors with a given property.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Logging With Serilog | How to handle logs and store them in .NET | Free | [YouTube](https://www.youtube.com/watch?v=nVAkSBpsuTk) |
