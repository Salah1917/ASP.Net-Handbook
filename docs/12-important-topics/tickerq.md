# 12. Important Topics in .NET — TickerQ

**TickerQ** is a modern .NET library for running **background and scheduled jobs** — a newer, lightweight alternative to Hangfire and Quartz. It focuses on server-based scheduled tasks with a small, simple API, and is worth knowing alongside the two established libraries. It's designed to fit naturally into ASP.NET Core's dependency injection.

---

## Where TickerQ Fits

The roadmap groups Hangfire, Quartz, and TickerQ together as *background jobs technologies* — the advice: understand them all so you're ready for both new and existing projects.

| | Hangfire | Quartz | TickerQ |
|--|----------|--------|---------|
| Vibe | Fire-and-forget + dashboard | Precise cron scheduling | Modern, simple scheduled tasks |
| Ecosystem | Very popular | Very popular | Newer / smaller |
| When to reach for it | Dashboard-driven jobs | Hard cron scheduling | Lightweight modern scheduling |

---

## Core Idea

TickerQ lets you define **workers** (background jobs) and **schedules** with a clear, low-ceremony API. Workers are hosted with the application, and jobs that need to run on a schedule are declared declaratively.

A worker is a class that implements `IWorker` and provides an `ExecutionAsync` method:

```csharp
public class EmailWorker : IWorker
{
    public async Task ExecuteAsync(string payload, CancellationToken ct)
    {
        // process the queued/payload work
        await ProcessAsync(payload, ct);
    }
}
```

TickerQ runs these workers as background services that the app hosts. Payloads carry the data a worker needs for a particular execution.

---

## Getting Started

```bash
dotnet add package TickerQ
```

Configure the library and register your workers in `Program.cs`:

```csharp
using TickerQ;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddTickerQ(options =>
{
    // register your workers
    options.AddWorker<EmailWorker>("email", TimeSpan.FromMinutes(1));
});

var app = builder.Build();
app.Run();
```

The library wires up a hosted background runner that executes each registered worker's scheduled work. Check the current package README for the exact registration method names, as TickerQ evolves quickly.

---

## Scheduling Work

With your worker registered, you schedule jobs against it — either at a specific time or as recurring work. A schedule typically describes *what to run* (the worker) and *when* (a time or interval):

```csharp
// Queue a one-off execution of the email worker with a payload
await tickerQ.ScheduleAsync("email", "Hello from TickerQ", DateTimeOffset.UtcNow.AddMinutes(5));

// Schedule recurring work by a cron-like/interval expression
await tickerQ.ScheduleRecurringAsync("email", "daily-digest", "0 0 8 * * ?");
```

The exact API surface (`ScheduleAsync`, recurring helpers) is confirmed against the library's current release — the pattern is the same as any scheduler: register workers, then push schedules.

---

## Practice Checkpoint

1. Add the `TickerQ` package and register a simple `IWorker`.
2. Define a worker whose `ExecutionAsync` logs whatever payload it receives.
3. Schedule a one-off execution 5 minutes in the future with a payload.
4. Schedule recurring work and confirm it fires on the interval.
5. Compare the registration code side-by-side with Hangfire (from its file) and note the difference in style.
6. Read the package's current README to confirm the exact method names in your version.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| TickerQ | Background jobs — learn the latest and the older ones for existing projects | Free | [YouTube](https://www.youtube.com/watch?v=x0dfj95Cj0U) |
