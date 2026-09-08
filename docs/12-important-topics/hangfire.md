# 12. Important Topics in .NET — Hangfire

Some work should not hold up an HTTP request: sending emails, generating PDFs, processing uploads, cleaning up stale data. **Background jobs** run this work later, outside the request. **Hangfire** is the most popular background job library for .NET — it gives you fire-and-forget jobs, delayed jobs, and recurring jobs, all backed by a persistent store and surfaced in a convenient dashboard.

---

## Why Background Jobs

A web request should be fast. If an email send or a report generation takes three seconds, that's three seconds every client waits. Background jobs move that work out of the request path:

- **Better UX** — the request returns immediately; the job finishes in the background.
- **Resilience** — if the job fails, Hangfire retries it (it doesn't live and die with the web request like an in-memory `Task`.
- **Scheduling** — run things on a timer (nightly cleanup, weekly reports).

Hangfire is one of three job-techs in the roadmap, alongside **Quartz** and **TickerQ** (see their own files). Hangfire excels at the "fire-and-forget + dashboard" style.

---

## Getting Started

```bash
dotnet add package Hangfire
dotnet add package Hangfire.AspNetCore
```

Hangfire needs a persistent store for its job data. The most common is **SQL Server**:

```bash
dotnet add package Hangfire.SqlServer
```

```csharp
// Program.cs
using Hangfire;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddHangfire(config =>
    config.UseSqlServerStorage(builder.Configuration.GetConnectionString("Default")));
builder.Services.AddHangfireServer();   // starts the background workers

var app = builder.Build();

app.UseHangfireDashboard();             // the web UI

app.Run();
```

---

## The Three Job Types

Hangfire gives you three flavors:

### 1. Fire-and-Forget — run once, as soon as possible

```csharp
public class EmailService
{
    public async Task SendWelcomeAsync(string email)
    {
        // ... actually send ...
    }
}

// In a controller/service:
BackgroundJob.Enqueue<EmailService>(s => s.SendWelcomeAsync("user@example.com"));
```

`Enqueue` schedules the job to run on a background worker. `BackgroundJob.Enqueue<T>(...)` resolves `EmailService` from DI when the job runs — no manual instantiation.

### 2. Delayed — run once, after a delay

```csharp
BackgroundJob.Schedule<EmailService>(
    s => s.SendWelcomeAsync("user@example.com"),
    TimeSpan.FromMinutes(1));   // run in 1 minute
```

### 3. Recurring — run on a schedule

```csharp
RecurringJob.AddOrUpdate<ReportService>(
    "daily-report",                          // job id
    s => s.GenerateDailyReport(),            // method to call
    Cron.Daily());                           // schedule
```

`Cron` provides presets: `Cron.Daily()`, `Cron.Hourly()`, `Cron.Weekly()`, `Cron.Minutely()`, or any cron string.

---

## The Dashboard

`app.UseHangfireDashboard()` exposes a web UI (default at `/hangfire`) where you can:

- See all jobs and their status (succeeded, failed, processing, scheduled).
- Retry failed jobs with one click.
- Trigger recurring jobs manually.
- Watch real-time processing statistics.

Any job that **throws** shows as failed with the full exception — ideal for debugging background work.

---

## Retries and Failures

Hangfire **retries failed jobs automatically** (default 10 attempts with growing backoff), tracking every attempt in the dashboard. If a job keeps failing after all retries, it's marked failed and shown in the dashboard for manual review.

> **Important:** Because jobs can retry, your job method should be **idempotent** where it matters — running the same job twice shouldn't corrupt data (e.g. generate a report *into a file by date* rather than duplicating rows with no key).

---

## Practice Checkpoint

1. Add the Hangfire, `Hangfire.AspNetCore`, and `Hangfire.SqlServer` packages.
2. Configure a SQL Server storage and `AddHangfireServer()` in `Program.cs`.
3. Enable the dashboard and open `/hangfire` to see the empty UI.
4. Create an `EmailService` and `Enqueue` a fire-and-forget welcome email from a controller.
5. `Schedule` a job to run 5 minutes from now.
6. `AddOrUpdate` a daily recurring job and verify it appears on the dashboard.
7. Make your job throw, then click **Retry** in the dashboard and watch it succeed the second time.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Hangfire | Background jobs — learn the latest and the older ones for existing projects | Free | [YouTube](https://www.youtube.com/playlist?list=PL62tSREI9C-ccQuNXXAty3Vfxi0QcqCJP) |
