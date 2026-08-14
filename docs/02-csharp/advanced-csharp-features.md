# 02. C# — Day 4: Advanced C#

> **Topic 02** is split into four study days:
> [Day 1: First Program & Fundamentals](first-program-and-fundamentals.md) → [Day 2: Control Flow & Methods](control-flow-and-methods.md) → [Day 3: Collections, Strings & Exceptions](collections-strings-and-exceptions.md) → [Day 4: Advanced C#](advanced-csharp-features.md)
>
> Today: nullability, generics, delegates, events, async/await, and modern C# — the features that separate "knows C#" from "writes professional .NET".

This is the last C# day. Everything here is what real .NET codebases are written in — especially **async/await**, which powers every ASP.NET Core request you'll build. Take your time with this one.

---

## Nullability — Handling "No Value"

Day 1 promised this. Modern C# treats `null` as a **type-level concept**: by default, a `string` can't be null, and a `string?` explicitly can be.

```csharp
string name = "Ahmed";    // non-nullable — the compiler guarantees it's never null
string? maybe = null;     // nullable — it MIGHT hold null
```

The compiler warns you when you use a nullable where a non-nullable is expected. Three tools to handle null safely:

```csharp
// 1. ??  — null-coalescing: "use this fallback if null"
string display = input ?? "Guest";

// 2. ?.  — null-conditional: "call this only if not null"
int? length = name?.Length;      // null if name is null, else the length

// 3. !   — null-forgiving: "trust me, it's not null" (you've seen it: ReadLine()!)
int age = int.Parse(input!);
```

```csharp
// A robust pattern: combine them
string GetGreeting(string? name) => $"Hello, {name ?? "Guest"}!";
```

> **The rule:** prefer `??` and `?.` over `!`. The `!` operator silences the compiler — use it only when you truly know the value can't be null (like right after checking it).

## Generics — Code That Works for Any Type

You've used generics since Day 3: `List<int>`, `Dictionary<string, int>`. The `<T>` is a **type parameter** — a placeholder that the caller fills in. You can write your own:

```csharp
// A generic method — works for any type T
T FirstOrDefaultItem<T>(List<T> items, T fallback)
{
    return items.Count > 0 ? items[0] : fallback;
}

int first = FirstOrDefaultItem(new List<int> { 1, 2, 3 }, 0);         // 1
string none = FirstOrDefaultItem(new List<string>(), "empty");        // "empty"
```

Generic classes work the same way:

```csharp
class Box<T>
{
    public T? Value { get; set; }
}

var intBox = new Box<int> { Value = 42 };
var stringBox = new Box<string> { Value = "hello" };
```

**Constraints** restrict what `T` can be — needed when your code calls methods on `T`:

```csharp
T Max<T>(T a, T b) where T : IComparable<T>
{
    return a.CompareTo(b) >= 0 ? a : b;
}
```

> Generics give you type safety **without** duplicating code. You'll see them everywhere in .NET: `List<T>`, LINQ, EF Core, dependency injection. When you write a method that "could work for many types", make it generic.

## Delegates & Lambdas — Functions as Data

A **delegate** is a type that holds a reference to a method. It lets you pass behavior around — the foundation of LINQ, events, and callbacks.

```csharp
// Declare a delegate type
delegate int Operation(int a, int b);

// Assign a lambda (the => arrow) to it
Operation add = (a, b) => a + b;
Operation multiply = (a, b) => a * b;

// Call it like a method
Console.WriteLine(add(3, 4));        // 7
Console.WriteLine(multiply(3, 4));   // 12
```

In practice you'll rarely declare your own — .NET provides the two you need:

| Built-in | What it is | Example |
|----------|------------|---------|
| `Func<...>` | Takes inputs, **returns** a value (last type param is the return) | `Func<int, int, int> add = (a, b) => a + b;` |
| `Action<...>` | Takes inputs, returns **nothing** (`void`) | `Action<string> print = s => Console.WriteLine(s);` |

```csharp
Func<string, int> wordCount = s => s.Split(' ').Length;
Console.WriteLine(wordCount("hello world"));   // 2

List<int> numbers = new List<int> { 5, 3, 8, 1 };
numbers.Sort((x, y) => x.CompareTo(y));        // sorting with a custom rule
```

A **lambda** (`(a, b) => a + b`) is an anonymous method — the modern way to write delegates. Wherever you see `=>`, behavior is being passed around. LINQ (Topic 06) is built entirely on this.

## Events — "Something Happened"

An **event** is a delegate that other code can subscribe to. An object raises it; subscribers react. It's how objects say "something happened, if you care, do something".

```csharp
class Alarm
{
    public event EventHandler? Ringing;    // the event — standard delegate shape

    public void Ring()
    {
        Ringing?.Invoke(this, EventArgs.Empty);   // raise it (?. = only if someone listens)
    }
}
```

```csharp
var alarm = new Alarm();

alarm.Ringing += (sender, e) => Console.WriteLine("Wake up!");   // subscribe with +=
alarm.Ringing += (sender, e) => Console.WriteLine("Snooze...");  // multiple subscribers OK

alarm.Ring();   // prints both lines
```

- **`+=` subscribes, `-=` unsubscribes.**
- The standard shape is `EventHandler` — `(object? sender, EventArgs e)`.
- Events are the backbone of UI frameworks; in backend work you'll meet them in libraries (and occasionally your own design). Delegates and lambdas matter more day-to-day — but know how events work.

## async/await — Non-Blocking Code (The Most Important Topic Today)

Backend servers handle thousands of requests. If a request waits for a database *by blocking a thread*, the server runs out of threads fast. **async/await** lets a thread step aside while I/O is in progress, so it can serve other requests.

```csharp
// Program.cs — top-level statements can await directly
string html = await DownloadAsync("https://example.com");
Console.WriteLine($"Downloaded {html.Length} characters");

async Task<string> DownloadAsync(string url)
{
    using var client = new HttpClient();
    return await client.GetStringAsync(url);   // yields here; thread is freed
}
```

The rules:

- `async` marks a method that can use `await`. The method must return `Task` (like `void`) or `Task<T>` (like returning `T`).
- `await` is the suspension point: the method pauses *without blocking a thread*, and resumes when the I/O finishes.
- **Async is for I/O**: HTTP calls, database queries, file access, network. Not for CPU-bound loops.
- **Never** use `.Result` or `.Wait()` on a task you could `await` — it blocks and can deadlock your server.
- Async is **contagious**: an async method calls other async methods with `await`. You'll see `Task`/`async`/`await` in every ASP.NET Core controller and service.

Run independent work in parallel with `Task.WhenAll`:

```csharp
Task<string> t1 = DownloadAsync("https://example.com");
Task<string> t2 = DownloadAsync("https://example.org");

await Task.WhenAll(t1, t2);        // both run concurrently
Console.WriteLine($"Got {t1.Result.Length} + {t2.Result.Length} chars");
```

> **This is the feature that makes ASP.NET Core scale.** If you take one thing from today into Topic 10 (ASP.NET Core), take this.

## Modern C# — Records & Pattern Matching

Modern C# (10+) adds syntax that makes data code much shorter. **Records** are immutable data carriers — perfect for the DTOs you'll model in APIs:

```csharp
record User(int Id, string Name, string Email);

var user = new User(1, "Ahmed", "ahmed@example.com");

Console.WriteLine(user.Name);              // Ahmed — properties from the parameters
var updated = user with { Name = "Omar" }; // a copy with one change; user is untouched
```

**Pattern matching** inspects the *shape* of data — combined with `switch` expressions it's very expressive:

```csharp
string Describe(object? value) => value switch
{
    int i when i > 0 => $"Positive int {i}",
    int i            => $"Non-positive int {i}",
    string s         => $"String, length {s.Length}",
    null             => "Nothing",
    _                => "Something else"
};
```

You don't need to master these today — but you must be able to *read* them, because real codebases use them constantly.

## Problem Solving with C#

The roadmap's advice: solve problems regularly with C# — it's how language fluency becomes engineering skill.

- Start with the **linked problem sets** from [Day 1's resources](first-program-and-fundamentals.md#resources) — the roadmap's [Problem Solving post](https://www.linkedin.com/posts/abdelrahman-mohamed14_problem-solving-roadmap-activity-7383125598442868736-CQVa/) and LeetCode-style beginner problems.
- Solve **one problem a day** going forward, in parallel with the rest of this handbook. Ten minutes daily beats a marathon monthly.
- When a problem is solved, refactor it: extract methods, handle edge cases, add validation. The second pass is where learning compounds.

### Practice Checkpoint

1. **Palindrome checker** — `bool IsPalindrome(string s)` ignoring case and spaces. Test with `"racecar"`, `"A man a plan a canal Panama"`.
2. **Sieve of Eratosthenes** — return all primes up to `n` (hint: a `bool[]` and nested loops).
3. **Generic `Swap`** — `void Swap<T>(ref T a, ref T b)`.
4. **Event demo** — a `StockTicker` class raising a `PriceChanged` event; subscribe two handlers and verify both fire.
5. **Async word count** — fetch two URLs with `HttpClient` concurrently via `Task.WhenAll` and print each page's length. (Run against `https://example.com` and `https://example.org`.)
6. **Order summary with records** — model an `OrderLine(int ProductId, string Name, decimal Price, int Qty)` record, build a list, and print a total with pattern matching.

Rules of practice: type every line yourself, run after every small change, and read every error message out loud before fixing it.

---

## Where You Are Now

You can write real C#: variables, control flow, methods, collections, error handling, generics, delegates, async — and you can read modern code with records and pattern matching. That's the language foundation done. Resources for the whole topic live in [Day 1](first-program-and-fundamentals.md#resources) — if you haven't finished your chosen course, keep going with it.

The next topic is where C# gets its soul: **OOP** — classes, objects, and the four pillars that organize everything you'll build.

[→ 03. OOP — Day 1: Classes & Objects](../03-oop/classes-and-objects.md)
