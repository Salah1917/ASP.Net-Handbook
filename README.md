# ASP.NET Handbook

A comprehensive, practical handbook for **ASP.NET Core backend development** — from your very first line of C# to designing, securing, deploying, and scaling production-grade .NET systems.

Backend only. Frontend is intentionally out of scope. No fluff — every topic in a logical order, each explained in its own dedicated file under `docs/`.

---

## About

This handbook is a single, structured learning reference that takes you through the entire ASP.NET Core track, step by step:

- **Foundations first** — version control, the C# language, OOP, and design principles.
- **Data & persistence** — SQL, LINQ, EF Core, and Dapper.
- **Testing** — writing tests that protect your code from day one.
- **ASP.NET Core** — MVC and Web API, from pipeline internals to real projects.
- **Essential .NET topics** — the patterns, tools, and techniques professional teams actually use.
- **Architecture & design** — Clean Architecture, Vertical Slice, DDD, and TDD.
- **Containers & cloud** — Docker, Kubernetes, Terraform, and the major cloud providers.
- **Advanced backend & scale** — real-time apps, message brokers, microservices, and search.

The content is organized as a sequence that covers the skills and concepts you need across your whole career as a **Backend Developer / Backend Engineer**. Every topic or tool lives in its own markdown file under `docs/`, linked from the table of contents below.

> **Note:** Frontend technologies (HTML, CSS, JavaScript, and frontend frameworks such as Angular, React, or Vue) are deliberately excluded. This is a backend-focused reference.

---

## Who This Is For

- **Complete beginners** with no C# or programming experience.
- **Developers from other languages** (JavaScript, Python, Java, PHP) who want to learn .NET properly.
- **Students** looking for a structured curriculum that goes beyond their coursework.
- **Working developers** who want to deepen their ASP.NET Core skills and reach professional-level architecture.

---

## Prerequisites

- A computer running **Windows, macOS, or Linux**.
- The **.NET SDK** installed — any current LTS version.
- An editor: **Visual Studio**, **Visual Studio Code** (with the C# extension), or **JetBrains Rider** — the handbook is editor-agnostic.
- Basic comfort with a terminal/command line.

That's it. **No C#, database, or web experience is required** — everything is taught inside the handbook.

---

## The Learning Path

Follow the topics in order. Each one builds on the ones before it.

| # | Topic | File |
|---|-------|------|
| 00 | Introduction | [docs/00-introduction.md](docs/00-introduction.md) |
| 01 | Git & GitHub | [docs/01-git-and-github/](docs/01-git-and-github/) |
| 02 | C# | [docs/02-csharp/](docs/02-csharp/) |
| 03 | OOP | [docs/03-oop/](docs/03-oop/) |
| 04 | SOLID Principles | [docs/04-solid-principles.md](docs/04-solid-principles.md) |
| 05 | Database | [docs/05-database/](docs/05-database/) |
| 06 | LINQ | [docs/06-linq.md](docs/06-linq.md) |
| 07 | EF Core (ORM) | [docs/07-ef-core/](docs/07-ef-core/) |
| 08 | Dapper (ORM) | [docs/08-dapper.md](docs/08-dapper.md) |
| 09 | Unit Testing | [docs/09-unit-testing.md](docs/09-unit-testing.md) |
| 10 | ASP.NET Core | [docs/10-aspnet-core/](docs/10-aspnet-core/) |
| 11 | ASP.NET Core Projects | [docs/11-aspnet-core-projects.md](docs/11-aspnet-core-projects.md) |
| 12 | Important Topics in .NET | [docs/12-important-topics/](docs/12-important-topics/) |
| 13 | Agile | [docs/13-agile.md](docs/13-agile.md) |
| 14 | Design Patterns | [docs/14-design-patterns.md](docs/14-design-patterns.md) |
| 15 | Clean Architecture | [docs/15-clean-architecture.md](docs/15-clean-architecture.md) |
| 16 | Vertical Slice Architecture | [docs/16-vertical-slice-architecture.md](docs/16-vertical-slice-architecture.md) |
| 17 | Docker | [docs/17-docker.md](docs/17-docker.md) |
| 18 | SignalR | [docs/18-signalr.md](docs/18-signalr.md) |
| 19 | Cloud: Azure / AWS / GCP | [docs/19-cloud.md](docs/19-cloud.md) |
| 20 | DDD | [docs/20-ddd.md](docs/20-ddd.md) |
| 21 | TDD | [docs/21-tdd.md](docs/21-tdd.md) |
| 22 | MongoDB / PostgreSQL / MySQL / Redis | [docs/22-databases.md](docs/22-databases.md) |
| 23 | Web API Architectural Styles | [docs/23-web-api-architectural-styles.md](docs/23-web-api-architectural-styles.md) |
| 24 | Message Brokers | [docs/24-message-brokers.md](docs/24-message-brokers.md) |
| 25 | Kubernetes | [docs/25-kubernetes.md](docs/25-kubernetes.md) |
| 26 | Terraform | [docs/26-terraform.md](docs/26-terraform.md) |
| 27 | Microservices | [docs/27-microservices.md](docs/27-microservices.md) |
| 28 | Elasticsearch | [docs/28-elasticsearch.md](docs/28-elasticsearch.md) |
| 29 | Other Topics | [docs/29-other-topics.md](docs/29-other-topics.md) |

---

### 00. Introduction — [docs/00-introduction.md](docs/00-introduction.md)

The ASP.NET backend development path — where it leads and how to walk it.

- What .NET is and what you can build with it
- Why ASP.NET Core for backend development
- Backend vs Full-Stack career paths
- The complete roadmap at a glance
- Videos to watch before you start

### 01. Git & GitHub — [docs/01-git-and-github/](docs/01-git-and-github/)

Version control fundamentals and collaboration, split into three study days.

- Day 1 — Git basics — [git-basics.md](docs/01-git-and-github/git-basics.md)
- Day 2 — Branching & history — [branching-and-history.md](docs/01-git-and-github/branching-and-history.md)
- Day 3 — GitHub & collaboration — [github-collaboration.md](docs/01-git-and-github/github-collaboration.md)

### 02. C# — [docs/02-csharp/](docs/02-csharp/)

The language itself, from first program to advanced features, split into four study days.

- Day 1 — First program & fundamentals — [first-program-and-fundamentals.md](docs/02-csharp/first-program-and-fundamentals.md)
- Day 2 — Control flow & methods — [control-flow-and-methods.md](docs/02-csharp/control-flow-and-methods.md)
- Day 3 — Collections, strings & exceptions — [collections-strings-and-exceptions.md](docs/02-csharp/collections-strings-and-exceptions.md)
- Day 4 — Advanced C#: nullability, generics, delegates, events, async/await — [advanced-csharp-features.md](docs/02-csharp/advanced-csharp-features.md)

Covers: language fundamentals (types, variables, operators, control flow, methods), collections and strings, exception handling, nullability, generics, delegates, events, async/await, modern C# features, and problem solving with C#.

### 03. OOP — [docs/03-oop/](docs/03-oop/)

Object-oriented programming, the heart of C#, split into three study days.

- Day 1 — Classes & objects — [classes-and-objects.md](docs/03-oop/classes-and-objects.md)
- Day 2 — Inheritance, polymorphism & abstraction — [inheritance-and-polymorphism.md](docs/03-oop/inheritance-and-polymorphism.md)
- Day 3 — Object relationships & applied OOP — [object-relationships-and-project.md](docs/03-oop/object-relationships-and-project.md)

Covers: classes, objects, interfaces, structs; the four pillars (encapsulation, inheritance, polymorphism, abstraction); object relationships (composition, aggregation, association); applied OOP through a hands-on MiniBookstore project.

### 04. SOLID Principles — [docs/04-solid-principles.md](docs/04-solid-principles.md)

The five principles that keep code maintainable.

Covers: single responsibility, open/closed, Liskov substitution, interface segregation, dependency inversion, and how the five reinforce each other.

### 05. Database — [docs/05-database/](docs/05-database/)

Relational databases and SQL with SQL Server, split into three study days.

- Day 1 — SQL fundamentals — [sql-fundamentals.md](docs/05-database/sql-fundamentals.md)
- Day 2 — Relationships, JOINs & normalization — [relationships-and-joins.md](docs/05-database/relationships-and-joins.md)
- Day 3 — Indexes, transactions & advanced queries — [indexes-transactions-and-advanced.md](docs/05-database/indexes-transactions-and-advanced.md)

Covers: relational model, CREATE/INSERT/SELECT/UPDATE/DELETE, constraints, foreign keys, JOINs, normalization (1NF/2NF/3NF), indexes, transactions, GROUP BY, HAVING, subqueries.

### 06. LINQ — [docs/06-linq.md](docs/06-linq.md)

Querying collections and data with LINQ.

Covers: query syntax vs method syntax, deferred execution, filtering, projection, ordering, grouping, aggregation, SelectMany, Zip, and LINQ to Objects.

### 07. EF Core (ORM) — [docs/07-ef-core/](docs/07-ef-core/)

The primary ORM for .NET, split into three study days.

- Day 1 — From ADO.NET to EF Core — [from-ado-to-ef-core.md](docs/07-ef-core/from-ado-to-ef-core.md)
- Day 2 — CRUD & relationships — [crud-and-relationships.md](docs/07-ef-core/crud-and-relationships.md)
- Day 3 — Migrations, loading & performance — [migrations-loading-and-performance.md](docs/07-ef-core/migrations-loading-and-performance.md)

Covers: ADO.NET basics, DbContext, DbSet, LINQ-to-entities, change tracking, CRUD operations, one-to-one/one-to-many/many-to-many relationships, Fluent API, migrations, eager/lazy loading, N+1 problem, performance tips.

### 08. Dapper (ORM) — [docs/08-dapper.md](docs/08-dapper.md)

The lightweight, fast micro-ORM.

Covers: Dapper fundamentals, parameterized queries, CRUD operations, multi-mapping, QueryMultiple, transactions, async, Generic Repository Pattern with Dapper, and choosing between Dapper and EF Core.

### 09. Unit Testing — [docs/09-unit-testing.md](docs/09-unit-testing.md)

Testing code the right way.

Covers: AAA pattern, naming conventions, xUnit (Fact/Theory), assertions, Moq (mocks/stubs), test doubles, testing services, exception testing, and what makes a good test.

### 10. ASP.NET Core — [docs/10-aspnet-core/](docs/10-aspnet-core/)

The framework itself: MVC, Web API, and everything in between, split into three study days.

- Day 1 — Foundation & middleware — [foundation-and-middleware.md](docs/10-aspnet-core/foundation-and-middleware.md)
- Day 2 — MVC — [mvc.md](docs/10-aspnet-core/mvc.md)
- Day 3 — Web API & services — [web-api-and-services.md](docs/10-aspnet-core/web-api-and-services.md)

Covers: Kestrel and the hosting model, request pipeline, middleware (built-in and custom), MVC (models, views, controllers, Razor syntax), Web API (routing, model binding, validation, action results), dependency injection, configuration, logging, and environments.

### 11. ASP.NET Core Projects — [docs/11-aspnet-core-projects.md](docs/11-aspnet-core-projects.md)

Capstone projects that put everything together.

- E-Commerce application (MVC)
- Blog application (MVC)
- Web API with Clean Architecture and CQRS
- E-Commerce API
- Applied architectures: N-Tier, Clean, Onion
- Architecture templates and project ideas

### 12. Important Topics in .NET — [docs/12-important-topics/](docs/12-important-topics/)

Essential topics and tools every .NET developer should know.

- Repository Pattern & Unit of Work — [repository-pattern-and-unitofwork.md](docs/12-important-topics/repository-pattern-and-unitofwork.md)
- Working with Files — [working-with-files.md](docs/12-important-topics/working-with-files.md)
- Rate Limiting — [rate-limiting.md](docs/12-important-topics/rate-limiting.md)
- Logging with Serilog — [logging-with-serilog.md](docs/12-important-topics/logging-with-serilog.md)
- Specification Pattern — [specification-pattern.md](docs/12-important-topics/specification-pattern.md)
- Minimal API — [minimal-api.md](docs/12-important-topics/minimal-api.md)
- FastEndpoints — [fastendpoints.md](docs/12-important-topics/fastendpoints.md)
- Background jobs:
  - Hangfire — [hangfire.md](docs/12-important-topics/hangfire.md)
  - Quartz — [quartz.md](docs/12-important-topics/quartz.md)
  - TickerQ — [tickerq.md](docs/12-important-topics/tickerq.md)
- Benchmarking with BenchmarkDotNet — [benchmarkdotnet.md](docs/12-important-topics/benchmarkdotnet.md)
- ASP.NET Core Identity — [identity.md](docs/12-important-topics/identity.md)
- JWT — [jwt.md](docs/12-important-topics/jwt.md)
- Refresh Tokens — [refresh-tokens.md](docs/12-important-topics/refresh-tokens.md)
- Health Checks — [health-checks.md](docs/12-important-topics/health-checks.md)
- Interview Preparation — [interview-preparation.md](docs/12-important-topics/interview-preparation.md)

**Prompt Engineering & AI-Assisted Development** — [prompt-engineering-and-ai-coding.md](docs/12-important-topics/prompt-engineering-and-ai-coding.md)

- Prompt engineering fundamentals
- MCP (Model Context Protocol)
- AI coding assistants: Claude Code, Cursor, Windsurf, Replit

### 13. Agile — [docs/13-agile.md](docs/13-agile.md)

How software teams actually work.

- Agile principles and mindset
- Scrum and Kanban
- Project management fundamentals
- Requirements, teamwork, and feature delivery

### 14. Design Patterns — [docs/14-design-patterns.md](docs/14-design-patterns.md)

Reusable solutions to recurring design problems.

- Creational, structural, and behavioral patterns
- When to use each pattern — and when not to
- Refactoring toward better design

### 15. Clean Architecture — [docs/15-clean-architecture.md](docs/15-clean-architecture.md)

Architecture that keeps business logic independent.

- Layers and the dependency rule
- Onion architecture
- CQRS with MediatR
- Applying Clean Architecture in real projects

### 16. Vertical Slice Architecture — [docs/16-vertical-slice-architecture.md](docs/16-vertical-slice-architecture.md)

Organizing code by feature instead of technical layer.

- Feature-based organization
- Vertical Slice vs Clean Architecture
- Combining both approaches
- Overview of other architectures: N-Tier, Onion, Event-Driven

### 17. Docker — [docs/17-docker.md](docs/17-docker.md)

Containerizing .NET applications.

- Containers, images, and registries
- Dockerfile and multi-stage builds
- docker-compose for local development
- Containerizing ASP.NET Core apps

### 18. SignalR — [docs/18-signalr.md](docs/18-signalr.md)

Real-time communication for ASP.NET Core.

- Real-time web and WebSockets
- Hubs and clients
- Practical apps: chat, live dashboards, stock tickers, notifications

### 19. Cloud: Azure / AWS / GCP — [docs/19-cloud.md](docs/19-cloud.md)

Deploying and running .NET apps in the cloud.

- Cloud fundamentals and deployment
- Azure: App Service, storage, databases, managed services
- AWS: EC2, S3, RDS, Lambda
- GCP: core services
- Publishing ASP.NET Core apps to the cloud

### 20. DDD (Domain-Driven Design) — [docs/20-ddd.md](docs/20-ddd.md)

Modeling complex business domains.

- Ubiquitous language and domain modeling
- Entities, value objects, and aggregates
- Bounded contexts and domain events
- Tackling complexity in business domains

### 21. TDD (Test-Driven Development) — [docs/21-tdd.md](docs/21-tdd.md)

Writing tests first, code second.

- The red-green-refactor cycle
- Writing tests before implementation
- Applying TDD alongside architecture patterns

### 22. Databases: MongoDB / PostgreSQL / MySQL / Redis — [docs/22-databases.md](docs/22-databases.md)

The databases .NET developers use beyond SQL Server.

- MongoDB: documents, CRUD, integration with .NET
- PostgreSQL: features, SQL, integration with .NET
- MySQL: SQL, integration with .NET
- Redis: caching, data structures, integration with .NET

### 23. Web API Architectural Styles — [docs/23-web-api-architectural-styles.md](docs/23-web-api-architectural-styles.md)

The different ways to build APIs.

- GraphQL
- SOAP
- gRPC
- Choosing the right style for the job

### 24. Message Brokers — [docs/24-message-brokers.md](docs/24-message-brokers.md)

Decoupling services with messaging.

- Messaging fundamentals: queues, topics, publish/subscribe
- RabbitMQ
- Kafka
- Messaging patterns with .NET

### 25. Kubernetes — [docs/25-kubernetes.md](docs/25-kubernetes.md)

Orchestrating containers in production.

- Container orchestration concepts
- Pods, deployments, and services
- Running .NET apps on Kubernetes
- Kubernetes alongside Docker

### 26. Terraform — [docs/26-terraform.md](docs/26-terraform.md)

Infrastructure as Code.

- Terraform fundamentals
- Managing cloud infrastructure declaratively
- Applying Terraform to .NET deployments

### 27. Microservices — [docs/27-microservices.md](docs/27-microservices.md)

Designing systems, not just applications.

- Service decomposition
- Inter-service communication: sync vs async
- API Gateway, service discovery, resilience
- Distributed systems challenges
- When NOT to use microservices

### 28. Elasticsearch — [docs/28-elasticsearch.md](docs/28-elasticsearch.md)

Search and analytics at scale.

- Search engine fundamentals: indexing and queries
- Elasticsearch concepts: documents, mappings, aggregations
- Integration with .NET

### 29. Other Topics — [docs/29-other-topics.md](docs/29-other-topics.md)

Useful topics that didn't fit a specific track.

- Integration Testing
- GitHub Actions (CI/CD)
- Jenkins (CI/CD)

---

## How to Use This Handbook

1. **Follow the topics in order.** Each one builds directly on the ones before it. Skipping ahead will cost you more time than it saves.
2. **Code along.** Reading is not learning. Type every example yourself — muscle memory matters.
3. **Build the projects.** The projects exist to force you to apply everything without hand-holding.
4. **Use it as a reference.** Once you finish the path, come back to any topic whenever you need it.
5. **Don't rush.** The goal is understanding, not completion. It's normal to spend weeks on a topic.

---

## Repository Structure

```
asp.net-handbook/
├── ASP.NET Roadmap.md            # The original roadmap this handbook is based on
├── README.md                     # You are here — the handbook index
├── LICENSE                       # MIT License
└── docs/                         # Handbook content — one file per topic/tool
    ├── 00-introduction.md
    ├── 01-git-and-github/
    │   ├── git-basics.md
    │   ├── branching-and-history.md
    │   └── github-collaboration.md
    ├── 02-csharp/
    │   ├── first-program-and-fundamentals.md
    │   ├── control-flow-and-methods.md
    │   ├── collections-strings-and-exceptions.md
    │   └── advanced-csharp-features.md
    ├── 03-oop/
    │   ├── classes-and-objects.md
    │   ├── inheritance-and-polymorphism.md
    │   └── object-relationships-and-project.md
    ├── 04-solid-principles.md
    ├── 05-database/
    │   ├── sql-fundamentals.md
    │   ├── relationships-and-joins.md
    │   └── indexes-transactions-and-advanced.md
    ├── 06-linq.md
    ├── 07-ef-core/
    │   ├── from-ado-to-ef-core.md
    │   ├── crud-and-relationships.md
    │   └── migrations-loading-and-performance.md
    ├── 08-dapper.md
    ├── 09-unit-testing.md
    ├── 10-aspnet-core/
    │   ├── foundation-and-middleware.md
    │   ├── mvc.md
    │   └── web-api-and-services.md
    ├── 11-aspnet-core-projects.md
    ├── 12-important-topics/
    │   ├── repository-pattern-and-unitofwork.md
    │   ├── working-with-files.md
    │   ├── rate-limiting.md
    │   ├── logging-with-serilog.md
    │   ├── specification-pattern.md
    │   ├── minimal-api.md
    │   ├── fastendpoints.md
    │   ├── hangfire.md
    │   ├── quartz.md
    │   ├── tickerq.md
    │   ├── benchmarkdotnet.md
    │   ├── identity.md
    │   ├── jwt.md
    │   ├── refresh-tokens.md
    │   ├── health-checks.md
    │   ├── interview-preparation.md
    │   └── prompt-engineering-and-ai-coding.md
    ├── 13-agile.md
    ├── 14-design-patterns.md
    ├── 15-clean-architecture.md
    ├── 16-vertical-slice-architecture.md
    ├── 17-docker.md
    ├── 18-signalr.md
    ├── 19-cloud.md
    ├── 20-ddd.md
    ├── 21-tdd.md
    ├── 22-databases.md
    ├── 23-web-api-architectural-styles.md
    ├── 24-message-brokers.md
    ├── 25-kubernetes.md
    ├── 26-terraform.md
    ├── 27-microservices.md
    ├── 28-elasticsearch.md
    └── 29-other-topics.md
```

---

## Contributing

Contributions are welcome and appreciated. This handbook gets better with every correction, clarification, and new example.

- **Found a mistake?** Open an issue describing the error and the correct information.
- **Want to add a topic?** Open a PR with a complete, well-explained markdown file that fits the existing structure.
- **Quality expectations** — explanations must be accurate, and every addition must fit the progressive structure of the handbook.

---

## License

This project is licensed under the [MIT License](LICENSE). Code samples may be used freely in your own projects.
