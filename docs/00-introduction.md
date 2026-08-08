# 00. Introduction — The ASP.NET Backend Development Path

Welcome to the handbook. This is topic zero: before writing a single line of code, you need to understand **what** you're about to learn, **why** this path exists, and **where** it leads. Everything you study from here on fits into the map you're about to see.

---

## What Is .NET?

.NET is one of the largest and most powerful development platforms in the world. It's a free, open-source, cross-platform framework created by Microsoft, and it gives you everything you need to build and run modern applications:

- **Languages** — primarily C#, plus F# and VB.NET.
- **The runtime** — a high-performance virtual machine that executes your code (the CLR).
- **Class libraries** — thousands of built-in, battle-tested components for everything from file I/O to cryptography to HTTP servers.

Because the platform is so broad, learning it is not just learning a language — it's learning an **ecosystem** you can build almost anything with.

## What Can You Build with .NET?

The .NET track is one of the biggest and strongest tracks in programming because it covers nearly every kind of application:

| Application type | Technology | You'll see it in this handbook? |
|------------------|------------|--------------------------------|
| Web applications (server-rendered) | ASP.NET Core MVC | ✅ Core focus |
| Web APIs (JSON, REST) | ASP.NET Core Web API | ✅ Core focus |
| Real-time web apps (chat, dashboards) | ASP.NET Core + SignalR | ✅ Advanced section |
| Desktop applications | WPF, WinForms | ⚠️ Side resources only |
| Games | Unity (C#) | ❌ Out of scope |
| Mobile apps | .NET MAUI | ❌ Out of scope |
| Cloud services, background jobs, microservices | Azure, Hangfire, Kafka, etc. | ✅ Advanced sections |

> This handbook focuses **exclusively on the backend web side**: ASP.NET Core MVC and Web API, and everything a professional backend developer around them. Desktop (WPF/WinForms) gets a brief mention in the roadmap but is not taught here. Frontend technologies (HTML, CSS, JavaScript, Angular, React, Vue) are deliberately excluded — except for the skills you need to understand how your API is consumed.

## Why ASP.NET Core for Backend?

Of all the things .NET can do, **web development with ASP.NET Core is the most in-demand in the job market today**. That's why this handbook centers on it:

- **Huge job demand** — .NET backend roles are among the most advertised software jobs worldwide, and ASP.NET Core is the primary skill employers filter on.
- **Cross-platform** — ASP.NET Core runs on Windows, Linux, and macOS. Your code runs in production on Linux containers just as easily as on Windows servers.
- **High performance** — ASP.NET Core consistently ranks among the fastest web frameworks in independent benchmarks, competing with (and often beating) Node.js and Go frameworks.
- **One language, one ecosystem** — C# is used across the entire stack: APIs, tests, DevOps tooling, cloud functions, and (if you ever go there) desktop, mobile, and games.
- **Enterprise trust** — Microsoft backs the platform with long-term support (LTS), and thousands of large companies run their core systems on it.
- **First-class tooling** — Visual Studio, VS Code, and JetBrains Rider all provide excellent .NET support.

## The Two Career Paths

This handbook prepares you for two destinations. You pick which one is yours:

### 1. Backend Developer / Backend Engineer

You focus on the **server side** — APIs, databases, business logic, security, performance, and architecture. You build the systems that power websites and mobile apps; someone else builds the screens.

This is the default path of this handbook. Everything here serves it.

### 2. Full Stack Developer

You combine the backend with a **frontend framework** (Angular, React, or Vue). The roadmap covers these too, but they are intentionally separated: you finish the entire backend core first, then branch into frontend once you're comfortable.

> The roadmap marks two milestones along the way:
>
> - After finishing the **core backend track** (topics 01–13), you are a **Junior Backend .NET Developer** — employable, able to build and ship real API projects.
> - After finishing the **frontend branch** (topic 18 of the roadmap), you are a **Full Stack ASP.NET Developer**.
>
> The order is yours: you can go deep into backend first, add frontend later, or even the reverse. What matters is that you follow each track in order.

## The Roadmap at a Glance

Here is the entire journey, grouped into stages. Each stage builds on the previous one — **do not skip the foundations**, no matter how eager you are to write APIs.

| Stage | Topics | What you'll be able to do |
|-------|--------|---------------------------|
| **1. Foundations** | Git & GitHub, C#, OOP, SOLID | Version your code, write clean C#, model real-world problems with objects, keep code maintainable |
| **2. Data & Persistence** | Database (SQL), LINQ, EF Core, Dapper | Design databases, query them, and talk to them from C# with ORMs |
| **3. Testing** | Unit Testing | Write automated tests that protect your code from day one |
| **4. The Web Framework** | ASP.NET Core, ASP.NET Core Projects | Build MVC apps and Web APIs, understand the request pipeline, and ship real projects |
| **5. Essential .NET Topics** | Repository & Unit of Work, Files, Rate Limiting, Serilog, Minimal API, Identity, JWT, Health Checks, Interview prep, AI tools | Use the patterns and tools professional teams actually rely on, and interview well |
| 🎉 **Milestone 1** | Agile | **You are now a Junior Backend .NET Developer** — you can apply for jobs |
| **6. Architecture & Design** | Design Patterns, Clean Architecture, Vertical Slice, DDD, TDD | Design systems that scale in complexity without collapsing into spaghetti |
| **7. Containers & Cloud** | Docker, Kubernetes, Terraform, Cloud (Azure/AWS/GCP) | Package, deploy, and run your apps in the cloud like a professional |
| **8. Advanced Backend & Scale** | SignalR, more databases, Web API styles, Message Brokers, Microservices, Elasticsearch | Build real-time, distributed, high-scale systems |
| **9. Professional Extras** | Integration Testing, CI/CD (GitHub Actions, Jenkins) | Automate quality and delivery pipelines |

> **Full-stack branch:** the roadmap's Frontend section (Angular / React / Vue) sits after Milestone 1. It's the only part of the journey that is not backend, and it's entirely optional for the Backend path.

## API-Only vs MVC & Full-Stack — Choose Your Focus

The roadmap gives clear guidance depending on your goal:

- **You only want to build APIs** → the HTML/CSS/Bootstrap/JavaScript stage is minimal for you. You only need a basic understanding of HTML (to know what your API is feeding). You can **skip** CSS, Bootstrap, and JavaScript entirely.
- **You want MVC, Web APIs, or Full-Stack** → study HTML, CSS, Bootstrap, and JavaScript **now**, in order. MVC views are built with these, and your frontend work will depend on them.

If you're unsure: backend APIs are the safest, most in-demand focus, and everything you learn for them applies to MVC too.

## Watch These First

Before you start studying, the roadmap recommends **three videos**. Watch all three — they cover different, complementary angles and will anchor everything you learn afterwards:

| Source | Why watch it | Cost | Link |
|--------|--------------|------|------|
| **Codographia** (Eng. Ahmed Mohy) | The best video to watch *before* you begin the track at all — it lays the groundwork and sets expectations for the whole journey | Free | [YouTube](https://www.youtube.com/watch?v=oRzjtOJGvWA) |
| **Metigator** (Eng. Essam Abdelnabi) | Walks through **all the topics** you're expected to cover in the track — your preview of the entire map above | Free | [YouTube](https://www.youtube.com/watch?v=6xe5elw7JCY&list=PL4n1Qos4Tb6RTBCFt9Qa3y-4RoGSVc4F-&index=3) |
| **Ed Andersen** | Covers the **red flags** to avoid and the **most important .NET books** — a strong foundation to stand on | Free | [YouTube](https://www.youtube.com/watch?v=Vu_Naq3iWUA) |

> **Note:** If you're following an older copy of the roadmap, the videos above are newer than what it lists.

## How to Use This Handbook

1. **Follow the topics in order.** Each one builds directly on the ones before it. Skipping ahead will cost you more time than it saves.
2. **Code along.** Reading is not learning. Type every example yourself — muscle memory matters.
3. **Build the projects.** The projects exist to force you to apply everything without hand-holding.
4. **Use it as a reference.** Once you finish the path, come back to any topic whenever you need it.
5. **Don't rush.** The goal is understanding, not completion. It's normal to spend weeks on a topic.

Every resource in this handbook (courses, books, channels, articles) has been **tried and tested** — by the handbook authors or by professional developers in the field. Read the description next to each source, pick what matches your level, and follow the recommended order, because some courses build on each other.

---

## What Comes Next

The journey begins with the foundations: **Git & GitHub** — version control, the first tool every professional developer uses, and the prerequisite for everything that follows.

[→ 01. Git & GitHub — Day 1: Git Basics](01-git-and-github/day-1-git-basics.md)
