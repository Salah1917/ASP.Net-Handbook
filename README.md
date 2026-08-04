# ASP.NET Handbook

A complete, practical, from-zero-to-professional handbook for building modern web applications and APIs with **C# and ASP.NET Core**.

No prior experience assumed. No fluff. Every concept explained, every example runnable, every phase building toward production-grade skills.

---

## About

The ASP.NET Handbook is a single, structured learning resource that takes you from your very first line of C# all the way to designing, securing, deploying, and scaling production .NET applications — and beyond.

Most tutorials teach you a feature in isolation. This handbook teaches you a **path**. Each phase assumes nothing beyond the previous one, pairs every concept with hands-on examples, and culminates in capstone projects that mirror real-world development.

The philosophy is simple:

- **Learn by building** — every phase ends with something you can run.
- **Progressive difficulty** — concepts are layered, never dumped.
- **Production mindset** — patterns used by professional teams are introduced from day one, not bolted on at the end.

---

## Who This Is For

- **Complete beginners** with no C# or programming experience.
- **Developers coming from other languages** (JavaScript, Python, Java, PHP) who want to learn .NET properly.
- **Students** looking for a structured curriculum that goes beyond their coursework.
- **Working developers** who want to deepen their ASP.NET Core skills and reach professional-level architecture.

---

## Prerequisites

Before you start, you need:

- A computer running **Windows, macOS, or Linux** (any modern machine will do).
- The **.NET SDK** installed — the current LTS versions (`.NET 8`, `.NET 10`) are recommended. Download from [dotnet.microsoft.com](https://dotnet.microsoft.com/).
- An editor — **Visual Studio**, **Visual Studio Code** (with the C# extension), or **JetBrains Rider**. Any of them works; the handbook is editor-agnostic.
- Basic comfort with a terminal/command line.

That's it. **No C# experience, no database experience, no web experience required** — all of it is taught inside the handbook.

---

## The Learning Path

| Phase | Level | Focus |
|-------|-------|-------|
| [Phase 0 — Foundations](#phase-0--foundations-the-absolute-basics) | Beginner | C#, .NET, tooling |
| [Phase 1 — Your First ASP.NET Core App](#phase-1--beginner-your-first-aspnet-core-app) | Beginner | Web fundamentals, MVC |
| [Phase 2 — Building Web APIs](#phase-2--intermediate-building-web-apis) | Intermediate | REST, EF Core, APIs |
| [Phase 3 — Security & Real-World Features](#phase-3--advanced-security--real-world-features) | Advanced | Auth, caching, real-time |
| [Phase 4 — Architecture & Production Readiness](#phase-4--professional-architecture--production-readiness) | Professional | Clean architecture, testing, DevOps |
| [Phase 5 — Scale, Cloud & Modern Patterns](#phase-5--beyond-professional-scale-cloud--modern-patterns) | Beyond | Microservices, cloud, performance |

---

### Phase 0 — Foundations (The Absolute Basics)

*Level: Beginner · Goal: become comfortable writing and running C# code*

Before touching the web, you need a solid foundation in the language and the platform. This phase covers:

- What **.NET** is — .NET Framework vs .NET Core vs modern .NET, and why it matters.
- Installing the SDK and understanding the **dotnet CLI** (`new`, `run`, `build`, `test`, `add package`).
- Project templates and the anatomy of a .NET solution (`.sln`, `.csproj`, folders, namespaces).
- **C# essentials**: variables, value vs reference types, operators, control flow, loops.
- **Object-oriented programming**: classes, structs, inheritance, interfaces, polymorphism.
- **Async/await** and the `Task` model — the foundation of every modern .NET app.
- **Generics and LINQ** — writing type-safe, expressive code.
- **NuGet** — finding, installing, and managing packages.
- Exception handling, strings, collections, and everyday C# idioms.

> **Capstone:** a small console application (e.g., a task manager) that exercises OOP, LINQ, and async I/O.

---

### Phase 1 — Beginner: Your First ASP.NET Core App

*Level: Beginner · Goal: understand how ASP.NET Core works end to end*

This phase takes you from "hello world" to a working web application you actually understand:

- How **ASP.NET Core** works — the request pipeline, Kestrel, and how a web server differs from a console app.
- **Middleware** — what it is, how to write custom middleware, and pipeline ordering.
- **Routing** — conventional and attribute routing.
- The **MVC pattern** — Models, Views, Controllers, and how they fit together.
- **Razor Pages** — the simpler page-based alternative to MVC.
- **Model binding and validation** — `[Required]`, `[Range]`, custom validators, and `ModelState`.
- **Dependency Injection** — why it exists, the three lifetimes (`Singleton`, `Scoped`, `Transient`), and how to register services.
- **Configuration** — `appsettings.json`, environment variables, and the options pattern.
- **Logging** — `ILogger`, log levels, and structured logging basics.
- **Environments** — Development vs Production and `launchSettings.json`.
- Serving static files, views with Razor syntax, and form handling.

> **Capstone:** a small CRUD web app (e.g., a blog or contact manager) using Razor Pages or MVC with validation and DI.

---

### Phase 2 — Intermediate: Building Web APIs

*Level: Intermediate · Goal: build real, data-driven REST APIs*

Now you build what most modern .NET jobs are about — APIs:

- **RESTful API design** — resources, verbs, and status codes done right.
- **Controllers vs Minimal APIs** — when to use which, and how they compare.
- **HTTP fundamentals** — requests, responses, headers, content negotiation.
- **JSON with System.Text.Json** — serialization options, naming policies, cycles.
- Action results (`Ok`, `Created`, `NoContent`, `Problem`), model binding from body/query/route.
- **OpenAPI / Swagger** — documenting and exploring your API automatically.
- **Entity Framework Core** — `DbContext`, migrations, `DbSet`, LINQ-to-entities.
- Database design — relationships (one-to-many, many-to-many), seeding, indexes.
- **DTOs and mapping** — why you never expose entities directly, AutoMapper vs manual mapping.
- **Global error handling** — exception middleware and RFC 7807 problem details.
- API basics — **CORS**, HTTPS enforcement, and versioning.

> **Capstone:** a fully functional REST API (e.g., a bookstore or e-commerce catalog) with EF Core, migrations, validation, and Swagger documentation.

---

### Phase 3 — Advanced: Security & Real-World Features

*Level: Advanced · Goal: make your apps secure, fast, and real-time*

Production apps need more than CRUD. This phase covers:

- **Authentication vs authorization** — the mental model that prevents security bugs.
- **ASP.NET Core Identity** — user registration, login, roles, and claims.
- **JWT bearer tokens** — issuing, validating, and refreshing tokens.
- **Authorization** — role-based, policy-based, and resource-based authorization.
- **Security best practices** — password hashing (never store plaintext), secrets management, OWASP basics.
- **Caching** — in-memory, distributed, and response caching; when caching hurts.
- **Background work** — `IHostedService`, `BackgroundService`, and scheduled jobs.
- **Real-time apps with SignalR** — WebSockets, hubs, and live updates.
- File uploads and streaming, pagination/filtering/sorting in APIs.
- **Rate limiting** — protecting your API from abuse.
- **Resilience** — `HttpClientFactory`, retries, and circuit breakers with Polly.

> **Capstone:** secure a multi-user app with Identity + JWT, role-based access, caching, and a SignalR live-notification feature.

---

### Phase 4 — Professional: Architecture & Production Readiness

*Level: Professional · Goal: write code that teams can maintain, test, and ship*

This is where you stop writing "working" code and start writing **professional** software:

- **Clean Architecture** (Onion) and **Vertical Slice** — separating concerns that actually stay separated.
- **CQRS with MediatR** — commands, queries, and pipelines.
- Repository patterns — when they help, and when they're needless abstraction.
- **SOLID principles** in real ASP.NET code, not textbook examples.
- **Unit testing** — xUnit, mocking with NSubstitute/Moq, FluentAssertions.
- **Integration testing** — `WebApplicationFactory`, in-memory databases, and Testcontainers.
- Test-driven development workflow with ASP.NET Core.
- **Health checks** and readiness/liveness probes.
- **Structured logging with Serilog** — sinks, enrichment, and correlation IDs.
- **Observability** — metrics and tracing with OpenTelemetry.
- **Docker** — containerizing your app, multi-stage builds, compose for local dev.
- **CI/CD** — GitHub Actions and Azure DevOps pipelines: build, test, and deploy automatically.
- Deployment — Kestrel vs IIS, Azure App Service, Linux hosting.

> **Capstone:** take an existing phase-3 app and professionalize it — clean architecture, full test suite, containerization, and a CI/CD pipeline.

---

### Phase 5 — Beyond Professional: Scale, Cloud & Modern Patterns

*Level: Beyond · Goal: design systems, not just applications*

The final phase is about breadth, scale, and staying current:

- **Microservices** — what they really buy you, and when to avoid them.
- **Event-driven architecture** — message queues (RabbitMQ, Azure Service Bus), events vs commands.
- **gRPC** — high-performance RPC for internal services.
- **GraphQL with HotChocolate** — when it beats REST.
- **Distributed caching with Redis**.
- Background job frameworks — **Hangfire**, **Quartz.NET**.
- **Cloud-native development on Azure** — storage, databases, and managed services.
- **Blazor** — full-stack .NET in the browser.
- **Performance tuning** — profiling, benchmarking with BenchmarkDotNet, allocation-free paths.
- **Minimal APIs at scale** — organizing, versioning, and securing them.
- **.NET Native AOT** — what it is, when it matters, and its trade-offs.
- Security hardening and penetration testing basics.
- Contributing to open source and staying current with the .NET ecosystem.

> **Capstone:** design and build a small event-driven system with multiple services, a message broker, and Redis — deployed to the cloud.

---

## How to Use This Handbook

1. **Follow the phases in order.** Each phase builds directly on the previous one. Skipping ahead will cost you more time than it saves.
2. **Code along.** Reading is not learning. Type every example yourself — muscle memory matters.
3. **Finish the capstones.** They exist to force you to apply everything without hand-holding.
4. **Don't rush.** The goal is understanding, not completion. It's normal to spend weeks in a phase.

---

## Repository Structure (Planned)

```
asp.net-handbook/
├── 00-foundations/          # Phase 0 — C#, .NET, tooling
├── 01-beginner/             # Phase 1 — ASP.NET Core basics, MVC, Razor Pages
├── 02-intermediate/         # Phase 2 — Web APIs, EF Core, DTOs
├── 03-advanced/             # Phase 3 — Security, caching, SignalR
├── 04-professional/         # Phase 4 — Architecture, testing, DevOps
├── 05-beyond/               # Phase 5 — Microservices, cloud, performance
├── samples/                 # Standalone runnable example projects
└── README.md                # You are here
```

---

## Resources & Recommended Tools

- **Official documentation** — [learn.microsoft.com/aspnet/core](https://learn.microsoft.com/aspnet/core) is the authoritative reference for every topic in this handbook.
- **.NET downloads & releases** — [dotnet.microsoft.com](https://dotnet.microsoft.com/) for SDKs, runtimes, and LTS schedules.
- **ASP.NET Core source** — [github.com/dotnet/aspnetcore](https://github.com/dotnet/aspnetcore), open source; reading it is how professionals stay sharp.
- **The .NET Blog** — official announcements on new versions and breaking changes.

---

## Contributing

Contributions are welcome and appreciated. This handbook gets better with every correction, clarification, and new example.

- **Found a mistake?** Open an issue describing the error and the correct information.
- **Want to add a topic?** Open a PR with a complete, runnable example and a clear explanation.
- **Quality expectations** — examples must compile, explanations must be accurate, and every addition must fit the progressive structure of the handbook.

---

## License

This project is licensed under the [MIT License](LICENSE). Code samples may be used freely in your own projects.
