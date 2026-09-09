# 12. Important Topics in .NET — Quartz

**Quartz.NET** is a full-featured job **scheduling** library for .NET — the framework behind many production schedulers. Where **Hangfire** shines at fire-and-forget with a friendly dashboard, Quartz is the specialist for precise, cron-driven **scheduled** work: run jobs at exact times, on cron expressions, with complex triggers. If you need "run job X every Friday at 2:00 AM," Quartz is a natural fit.

---

## Quartz vs Hangfire

Both run background work, but they have different strengths:

| | Hangfire | Quartz |
|--|----------|--------|
| Best at | Fire-and-forget, delayed, recurring with a dashboard | Precise cron scheduling, complex triggers |
| Scheduling | `Cron.Daily()`, `RecurringJob.AddOrUpdate` | Full cron expressions, calendars, multiple triggers per job |
| Dashboard UI | Built-in, excellent | None built-in |
| Persistence | SQL Server etc. | ADO.NET job store |

**Rule of thumb:** if you mostly need "run this occasionally + retry + see it in a dashboard," use Hangfire. If you need *hard cron scheduling* with precise triggers, Quartz is the better tool. Many projects use both for different jobs.

---

## Core Concepts

Quartz is built around three ideas:

- **Job** — the unit of work (a class implementing `IJob`).
- **Trigger** — *when* the job runs (simple or cron).
- **Scheduler** — connects jobs and triggers, and runs them.

```csharp
public class CleaningJob : IJob
{
    public async Task Execute(IJobExecutionContext context)
    {
        // do the cleanup work
        await Task.Delay(1);
    }
}
```

A `Job` has an `Execute` method that runs each time the scheduler fires its trigger(s).

---

## Getting Started

```bash
dotnet add package Quartz
dotnet add package Quartz.Extensions.Hosting
dotnet add package Quartz.AspNetCore
```

The ASP.NET Core integration makes configuration declarative:

```csharp
// Program.cs
using Quartz;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddQuartz(q =>
{
    // Register the job
    q.AddJob<CleaningJob>(j => j.WithIdentity("cleaning-job"));

    // Attach a cron trigger
    q.AddTrigger(t => t
        .ForJob("cleaning-job")
        .WithCronSchedule("0 0 2 * * ?"));   // every day at 2:00 AM
});

builder.Services.AddQuartzHostedService();   // starts the scheduler with the app

var app = builder.Build();
app.Run();
```

The `AddQuartzHostedService()` integration starts the scheduler automatically and runs it as a background service — no manual `Start()` call needed.

---

## Triggers in Depth

### Simple trigger — run after a delay, possibly repeated

```csharp
q.AddTrigger(t => t
    .ForJob("cleanup")
    .StartNow()
    .WithSimpleSchedule(s => s
        .WithIntervalInSeconds(30)
        .RepeatForever()));
```

### Cron trigger — precise scheduling

A cron expression has 6-7 fields: seconds, minutes, hours, day-of-month, month, day-of-week (optional year).

```csharp
// Every day at 2:00 AM
.WithCronSchedule("0 0 2 * * ?")

// Every Monday-Friday at 9:30 AM
.WithCronSchedule("0 30 9 ? * MON-FRI")

// At 15:00 on the last day of every month
.WithCronSchedule("0 0 15 L * ?")
```

### Multiple triggers on one job

```csharp
q.AddTrigger(t => t.ForJob("report").WithCronSchedule("0 0 6 * * ?"));   // 6 AM
q.AddTrigger(t => t.ForJob("report").WithCronSchedule("0 0 18 * * ?"));  // 6 PM
```

The same job runs at both times.

---

## Passing Data to a Job

Use **job data maps** to parameterize a job when you schedule it:

```csharp
q.AddJob<EmailJob>(j => j
    .WithIdentity("welcome-email")
    .UsingJobData("template", "welcome"));

// In the job:
public class EmailJob : IJob
{
    public async Task Execute(IJobExecutionContext context)
    {
        string template = context.MergedJobDataMap.GetString("template")!;
        // send email using the template name
    }
}
```

---

## Practice Checkpoint

1. Add the Quartz packages and declare a simple `CleaningJob : IJob`.
2. Register it with `AddQuartz` and give it a **cron** trigger for every day at 2:00 AM.
3. Start the scheduler with `AddQuartzHostedService()`.
4. Add a **simple** trigger that runs every 30 seconds and verify it fires.
5. Add a second trigger to the same job at a different time.
6. Pass a `UsingJobData` value and read it from `MergedJobDataMap` inside the job.
7. Write a cron for "every Monday at 9:00 AM" and confirm it matches with a cron validator.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Quartz | Background jobs — learn the latest and the older ones for existing projects | Free | [YouTube](https://www.youtube.com/playlist?list=PLzATctVhnsggHnboJ_FUtgsR4-KveqkzX) |
