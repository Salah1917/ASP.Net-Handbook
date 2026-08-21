# 06. LINQ

Querying collections with C# syntax the compiler can check — no more `foreach` loops with `if` chains to filter and transform data. LINQ (*Language Integrated Query*) is how you query in .NET, and it works on anything that implements `IEnumerable<T>`: arrays, lists, dictionaries, and later — databases through EF Core.

---

## Why LINQ

Without LINQ, filtering a list looks like this:

```csharp
var results = new List<string>();
foreach (var name in names)
{
    if (name.Length > 3)
        results.Add(name.ToUpper());
}
```

With LINQ:

```csharp
var results = names
    .Where(n => n.Length > 3)
    .Select(n => n.ToUpper());
```

Same result. Fewer lines. No mutable list. No `if` chain. And the compiler catches typos — if you misspell a property, it fails at build time, not runtime.

---

## Two Syntaxes

LINQ has two ways to write the same query. You'll see both in the wild — **method syntax** (fluent) is more common in modern C#, but **query syntax** reads more like SQL and is worth knowing.

### Method Syntax (Fluent)

Chains extension methods on `IEnumerable<T>`:

```csharp
var numbers = new[] { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };

var evenSquares = numbers
    .Where(n => n % 2 == 0)     // filter
    .Select(n => n * n);         // transform

// evenSquares: 4, 16, 36, 64, 100
```

### Query Syntax

Looks like SQL embedded in C#:

```csharp
var evenSquares =
    from n in numbers
    where n % 2 == 0
    select n * n;
```

Same result, different style. Use whichever your team prefers — most modern codebases lean toward method syntax. The compiler translates query syntax into method syntax anyway.

---

## The Essential Operators

### Filtering — `Where`

Returns elements that match a condition:

```csharp
var names = new[] { "Alice", "Bob", "Charlie", "David", "Eve" };

var shortNames = names.Where(n => n.Length <= 3);
// Bob, Eve
```

### Projection — `Select`

Transforms each element:

```csharp
var lengths = names.Select(n => n.Length);
// 5, 3, 7, 5, 3

var anonymous = names.Select(n => new { Name = n, Length = n.Length });
// { Name = "Alice", Length = 5 }, ...
```

### Ordering — `OrderBy` / `OrderByDescending`

```csharp
var sorted = names.OrderBy(n => n);             // Alice, Bob, Charlie, David, Eve
var sortedDesc = names.OrderByDescending(n => n.Length); // Charlie, Alice, David, Bob, Eve
```

### First / Last / Single

```csharp
var first = names.First();                     // Alice
var firstLong = names.First(n => n.Length > 4); // Alice
var count = names.Count();                     // 5
var hasAny = names.Any(n => n.Length > 10);     // false
```

### Grouping — `GroupBy`

Groups elements by a key, producing groups you can iterate:

```csharp
var grouped = names.GroupBy(n => n.Length);

foreach (var group in grouped)
{
    Console.WriteLine($"Length {group.Key}: {string.Join(", ", group)}");
}
// Length 3: Bob, Eve
// Length 5: Alice, David
// Length 7: Charlie
```

### Aggregation — `Sum`, `Average`, `Min`, `Max`

```csharp
var numbers = new[] { 10, 20, 30, 40, 50 };

var sum = numbers.Sum();         // 150
var avg = numbers.Average();     // 30
var max = numbers.Max();         // 50
```

### Distinct / Union / Intersect / Except

```csharp
var a = new[] { 1, 2, 3, 4 };
var b = new[] { 3, 4, 5, 6 };

var distinct = a.Union(b);           // 1, 2, 3, 4, 5, 6
var common = a.Intersect(b);         // 3, 4
var onlyInA = a.Except(b);           // 1, 2
var unique = new[] { 1, 1, 2, 3 }.Distinct(); // 1, 2, 3
```

---

## Deferred Execution

This is the single most important concept in LINQ: most operators **don't execute immediately** — they build a query that runs *later* when you iterate the results.

```csharp
var numbers = new List<int> { 1, 2, 3 };

var query = numbers.Where(n => n > 1);   // nothing happens yet

numbers.Add(4);                           // add after creating the query

var result = query.ToList();              // NOW it runs: 2, 3, 4
```

The query captured the *source* (`numbers`), not a snapshot. When it finally executes, it sees all four elements.

### Why This Matters

- **Performance**: no work done until you actually need the results.
- **Correctness risk**: if the source changes between building and executing the query, the results change. Call `.ToList()` to snapshot when you need a fixed result:

```csharp
var snapshot = numbers.Where(n => n > 1).ToList();  // runs NOW, creates a new list
```

### `IQueryable<T>` — The Database Connection

When you call `.Where()` on a `List<T>`, it filters in memory. When you call `.Where()` on an `IQueryable<T>` (from EF Core), it translates to SQL and runs on the database server. Same syntax — different execution. You'll see this fully in the EF Core topic.

---

## Method Syntax Deep Dive — Chaining

The power of LINQ is chaining: small, composable operations that read left to right:

```csharp
var results = products
    .Where(p => p.Price > 50)           // keep expensive products
    .OrderByDescending(p => p.Price)    // most expensive first
    .Select(p => new                     // reshape into anonymous type
    {
        p.Name,
        p.Price,
        Category = p.Category?.Name ?? "Uncategorized"
    })
    .Take(10);                          // first 10 only
```

Read it like a pipeline: *filter → sort → transform → limit*. Each operator receives the output of the previous one.

### `SelectMany` — Flattening Nested Collections

```csharp
var orders = new[]
{
    new { Customer = "Alice", Items = new[] { "Book", "Pen" } },
    new { Customer = "Bob", Items = new[] { "Laptop" } }
};

var allItems = orders.SelectMany(o => o.Items);
// "Book", "Pen", "Laptop" — flattened into a single sequence
```

### `Zip` — Combining Sequences

```csharp
var names = new[] { "Alice", "Bob", "Charlie" };
var scores = new[] { 95, 87, 91 };

var results = names.Zip(scores, (name, score) => $"{name}: {score}");
// "Alice: 95", "Bob: 87", "Charlie: 91"
```

---

## Putting It Together

A realistic example — filtering, transforming, and aggregating an order history:

```csharp
var orders = new List<Order>
{
    new Order { Id = 1, Total = 150m, Items = 3, Date = new DateTime(2025, 1, 15) },
    new Order { Id = 2, Total = 50m,  Items = 1, Date = new DateTime(2025, 2, 20) },
    new Order { Id = 3, Total = 200m, Items = 5, Date = new DateTime(2025, 2, 25) },
    new Order { Id = 4, Total = 75m,  Items = 2, Date = new DateTime(2025, 3, 10) },
};

// Orders over $100 in February, sorted by total, with average items
var report = orders
    .Where(o => o.Total > 100 && o.Date.Month == 2)
    .OrderByDescending(o => o.Total)
    .Select(o => new { o.Id, o.Total, o.Items });

var avgItems = orders
    .Where(o => o.Date.Month == 2)
    .Average(o => o.Items);

Console.WriteLine($"Average items in Feb: {avgItems}");
foreach (var o in report)
    Console.WriteLine($"Order #{o.Id}: ${o.Total} ({o.Items} items)");
```

---

## Practice Checkpoint

1. **Basic filtering** — given a `List<int>`, use `Where` to get only odd numbers.
2. **Projection** — transform a list of names into a list of `{ Name, Length }` anonymous objects.
3. **Ordering** — sort products by price descending, then by name alphabetically as a tiebreaker (`ThenBy`).
4. **Grouping** — group a list of words by their first letter; print each group.
5. **Aggregation** — calculate the sum, average, min, and max of a list of order totals.
6. **Deferred execution** — prove deferred execution by building a query, modifying the source, then calling `.ToList()` and observing the changed results.
7. **Chaining** — given a list of `Product` objects, filter by category, sort by price, select the top 3, and print their names.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md) — pick **one** course to follow through:

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Metigator | Pick one from this list; even if you start with another course, watch the first 3 videos from this one | Free | [YouTube](https://www.youtube.com/playlist?list=PL4n1Qos4Tb6Sj1Y4xJuJoWCuqleeG2yt6) |
| DevCreed | — | — | [YouTube](https://www.youtube.com/playlist?list=PL62tSREI9C-c8OrLP_atJC_2PXqHKnUme) |

---

## What Comes Next

LINQ queries in-memory collections perfectly. But when your data lives in a database, writing raw SQL strings in C# is fragile — schema changes silently break your code. **EF Core** takes the LINQ you just learned and translates it into SQL automatically, giving you type-safe database queries without writing a single SQL string.

[→ 07. EF Core — Day 1: From ADO.NET to EF Core](../07-ef-core/from-ado-to-ef-core.md)
