# 22. Databases: MongoDB / PostgreSQL / MySQL / Redis

Everything so far used SQL Server (Topics 05–07). Real systems keep more than one kind of database: a **document store** for flexible data, **PostgreSQL/MySQL** for relational needs where SQL Server isn't the choice, and **Redis** — not a database in the usual sense but an *in-memory data store* that makes your app fast. This topic covers each: what it's for, its core concepts, and how .NET talks to it.

---

## The Landscape: SQL vs NoSQL

| | SQL (Relational) | NoSQL (Document) | In-Memory |
|--|------------------|------------------|-----------|
| **Examples** | SQL Server, PostgreSQL, MySQL | MongoDB | Redis |
| **Shape** | Tables, rows, strict schema, JOINs | Documents, flexible schema | Key-value + data structures |
| **Strengths** | Relationships, transactions, reporting | Flexibility, speed of change, scale-out | Blazing-fast reads, caching, queues |
| **Best when** | Data is highly related and rules are strict | Data shape evolves, or you store whole denormalized entities | Caching, sessions, rate limits, temporary data |

**The mindset shift:** "which database" isn't a competition — modern .NET apps routinely use **two or three in one system** (SQL for orders, MongoDB for product catalogs, Redis for cache). You choose per *data's nature*, not per "favorite database."

---

## MongoDB — The Document Database

**The idea:** you store **documents** (JSON-like objects) instead of rows. One document = one whole entity, no JOINs.

```json
// A document in the "books" collection
{
  "_id": "507f1f77bcf86cd799439011",
  "title": "Design Patterns",
  "author": { "name": "Erich Gamma", "country": "US" },
  "tags": ["architecture", "patterns"],
  "price": 45.99,
  "published": 1994
}
```

**Concepts → SQL translation:**

| MongoDB | SQL Equivalent |
|---------|----------------|
| Collection | Table |
| Document | Row |
| Field | Column |
| `_id` | Primary key |
| Embedded document / array | JOIN (denormalized instead) |

**The relational difference:** with SQL Server you *normalize* (topic 05 — split `author` into a table, FK, JOIN). MongoDB *embeds* — the author lives inside the book document. You design documents around **how you read the data** (one read = one document), not around eliminating duplication.

### Integration with .NET

```csharp
// dotnet add package MongoDB.Driver
var client = new MongoClient("mongodb://localhost:27017");
var db = client.GetDatabase("bookstore");
var books = db.GetCollection<Book>("books");

// Insert
await books.InsertOneAsync(new Book { Title = "Clean Architecture", Price = 39.99m });

// Query — LINQ-like, no SQL, no schema to migrate
var cheap = await books.Find(b => b.Price < 50).ToListAsync();
```

With EF Core you needed a migration for every shape change. MongoDB: change the C# class, start saving — **no schema, no migrations**. That flexibility is the whole appeal.

---

## PostgreSQL — The Advanced Open-Source SQL

**The idea:** a full relational database (tables, JOINs, transactions, constraints — all of Topic 05) with features that often *exceed* SQL Server's — and it's free and open-source. Currently one of the most in-demand databases in the industry.

**Standout features:**

- **Advanced data types** — arrays, JSON (`jsonb`), range types, network addresses.
- **Powerful indexing** — partial, expression, GIN/GiST (for full-text and JSON).
- **Full-text search** — serious search built in (you'll see dedicated search in Topic 28, but PostgreSQL alone covers many cases).
- **Concurrency** — excellent MVCC behavior under heavy load.

### Integration with .NET

Your Topic 07 skills transfer **almost 1:1** — EF Core supports PostgreSQL with a different NuGet package and connection string:

```csharp
// dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
builder.Services.AddDbContext<BookstoreContext>(options =>
    options.UseNpgsql(builder.Configuration.GetConnectionString("Postgres")));
```

```json
// appsettings.json — same shape, different server
"ConnectionStrings": {
  "Postgres": "Host=localhost;Database=bookstore;Username=postgres;Password=secret"
}
```

Migrations, `DbSet`, `Include`/`ThenInclude` — everything from Topic 07 works unchanged. **The mental model is identical; only the provider package and connection string change.**

---

## MySQL — The Ubiquitous SQL

**The idea:** the world's most widely deployed open-source relational database — the default in countless hosting stacks (PHP/WordPress heritage, but a first-class citizen for .NET too).

**Integration with .NET** — same pattern as PostgreSQL:

```csharp
// dotnet add package Pomelo.EntityFrameworkCore.MySql
builder.Services.AddDbContext<BookstoreContext>(options =>
    options.UseMySql(connectionString,
        ServerVersion.AutoDetect(connectionString)));
```

Your SQL Server knowledge (Topic 05) transfers nearly verbatim. MySQL differs in cases: subtle syntax variations (backticks, `AUTO_INCREMENT`, `LIMIT` instead of `TOP`), a lighter feature set than PostgreSQL's deepest corners — and for a .NET storefront it's a perfectly solid relational choice.

---

## Redis — The In-Memory Data Store

**The idea (why it's different):** Redis keeps **everything in RAM** — reads are microseconds, orders of magnitude faster than any disk database. You don't put your source of truth in Redis; you put the *hot copies* there — cache, sessions, and ephemeral data.

### The Data Structures

| Structure | What It Is | Classic Use |
|-----------|-----------|-------------|
| **String** | Key-value | Cache values, counters, rate limits (Topic 12) |
| **List** | Ordered strings | Queues, recent items |
| **Set / Sorted Set** | Unique values (with scores) | Tags, leaderboards, deduplication |
| **Hash** | Field-value map | A cached entity's fields |

### Integration with .NET — Caching

The most common .NET pattern: **cache-aside** — check Redis, miss → load from database, store in Redis, next read hits Redis.

```csharp
// dotnet add package Microsoft.Extensions.Caching.StackExchangeRedis
builder.Services.AddStackExchangeRedisCache(options =>
    options.Configuration = "localhost:6379");
```

```csharp
public class BookService
{
    private readonly IDistributedCache _cache;
    private readonly BookstoreContext _db;

    public BookService(IDistributedCache cache, BookstoreContext db)
    {
        _cache = cache;
        _db = db;
    }

    public async Task<Book?> GetBookAsync(Guid id)
    {
        var key = $"book:{id}";

        // 1. Try the cache (fast path)
        var cached = await _cache.GetStringAsync(key);
        if (cached is not null) return JsonSerializer.Deserialize<Book>(cached);

        // 2. Miss → load from the database
        var book = await _db.Books.FindAsync(id);

        // 3. Store in Redis with a TTL, so it goes stale on its own
        if (book is not null)
            await _cache.SetStringAsync(key, JsonSerializer.Serialize(book),
                new DistributedCacheEntryOptions { AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(10) });

        return book;
    }
}
```

**The two Redis rules that matter:** (1) **set a TTL** — cached data must expire, or users read stale data forever; (2) **invalidate on write** — when the entity changes, delete/refresh the key.

Beyond caching, Redis is also how real systems implement queues and rate limiting (Topic 12's rate limiter, Topic 24's message queues) **without adding a separate broker**.

---

## Choosing a Database — The Decision Guide

| Your Data Looks Like... | Reach For |
|--------------------------|-----------|
| Highly related, strict rules, reports | SQL (SQL Server / PostgreSQL / MySQL) |
| Whole entities with flexible shape that evolves | MongoDB |
| Search & advanced types, open source | PostgreSQL (the "SQL +" option) |
| Needs to be read thousands of times per second | Redis in front of any of the above |
| Temporary data: sessions, queues, counters | Redis |

And the honest default: **master one SQL database deeply (you did — Topic 05/07), know MongoDB's model, and treat Redis as the speed layer** — that combination covers most real-world .NET systems.

---

## Practice Checkpoint

1. **Run the stack** — spin up MongoDB, PostgreSQL, and Redis with docker-compose (Topic 17) — one `docker-compose up -d` for all three.
2. **MongoDB CRUD** — save, query, update, delete a `Book` document with `MongoDB.Driver`.
3. **Embed vs reference** — model `Book.author` embedded; write one sentence on when you'd split instead.
4. **PostgreSQL via EF Core** — switch one project from SQL Server to PostgreSQL: change the provider package + connection string, run the migrations — confirm nothing else changed.
5. **MySQL via EF Core** — same exercise with the Pomelo provider.
6. **Cache-aside in Redis** — implement `GetBookAsync` above with a 10-minute TTL; add caching to your app's hot endpoint.
7. **Invalidate on write** — delete the Redis key when the entity is updated; verify the next read is fresh.
8. **The decision** — for production, write 3 sentences: which database for which part of your app, and why.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Database | Source | Notes | Cost | Link |
|----------|--------|-------|------|------|
| MongoDB | Mohamed R Abdallah | First step into MongoDB | Free | [YouTube](https://www.youtube.com/playlist?list=PLd6o9p13Lc5387FWk_GXU0Rh5AhrBGod5) |
| MongoDB | Maximilian Schwarzmüller | Comprehensive — professional mastery | Paid | [Udemy](https://www.udemy.com/course/mongodb-the-complete-developers-guide/) |
| MongoDB | Mohamad Lawand | Apply MongoDB with .NET | Free | [YouTube](https://www.youtube.com/watch?v=7NN6xR_Pfx4) |
| PostgreSQL | freeCodeCamp | Very good course for a very in-demand database | Free | [YouTube](https://www.youtube.com/watch?v=SpfIwlAYaKk) |
| PostgreSQL | ZetBit | ASP.NET integration | Free | [YouTube](https://www.youtube.com/watch?v=z7G6HV7WWz0) |
| MySQL | Bro Code | Very good course | Free | [YouTube](https://www.youtube.com/playlist?list=PLZPZq0r_RZOMskz6MdsMOgxzheIyjo-BZ) |
| MySQL | ZetBit | ASP.NET integration | Free | [YouTube](https://www.youtube.com/watch?v=W8Rjt54GBuo) |
| Redis | Net Ninja | Best explanation to start | Free | [YouTube](https://www.youtube.com/playlist?list=PL4cUxeGkcC9h3V2eqhi8rRdIDJshP-b4P) |
| Redis | Mohamad Lawand | Practical application with .NET | Free | [YouTube](https://www.youtube.com/watch?v=6HZVu3kGOrg) |
| Redis | Ahmed Al Wakeel | Highly recommended — comprehensive with .NET, in Arabic | Paid | [Udemy](https://www.udemy.com/course/mastering-redis-with-net6) |

---

## What Comes Next

You can now store anything. Next: how you **expose** APIs to the world — your toolset so far is one style (REST/JSON from Topic 10). **GraphQL, SOAP, and gRPC** are the other architectural styles used in real systems, and knowing when to pick each is a senior signal.

[→ 23. Web API Architectural Styles](../23-web-api-architectural-styles.md)