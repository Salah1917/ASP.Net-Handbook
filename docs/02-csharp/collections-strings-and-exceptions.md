# 02. C# — Day 3: Collections, Strings & Exceptions

> **Topic 02** is split into four study days:
> [Day 1: First Program & Fundamentals](first-program-and-fundamentals.md) → [Day 2: Control Flow & Methods](control-flow-and-methods.md) → [Day 3: Collections, Strings & Exceptions](collections-strings-and-exceptions.md) → [Day 4: Advanced C#](advanced-csharp-features.md)
>
> Today: the data structures you'll store real data in — arrays, `List<T>`, and `Dictionary` — plus working with strings and handling errors safely.

A variable holds one value. A program handles thousands. Today you learn **collections** (holding many values), **strings** (the text you'll process everywhere), and **exceptions** (handling errors instead of crashing).

---

## Arrays — Fixed-Size Collections

An array holds a fixed number of items of one type:

```csharp
int[] scores = new int[3];      // 3 slots, all zeroed
scores[0] = 90;
scores[1] = 85;
scores[2] = 77;

int[] grades = { 90, 85, 77 };  // initialize directly — the common way

Console.WriteLine(grades.Length);   // 3
Console.WriteLine(grades[0]);       // 90 — first item
Console.WriteLine(grades[^1]);      // 77 — last item (index from the end)
```

- Indexing starts at **0**. `grades[3]` throws an error — the valid range is 0 to `Length - 1`.
- The size is **fixed**: you can't add items to an array.

## `List<T>` — The Workhorse Collection

A `List<T>` is a dynamic array — it grows as you add items. This is the collection you'll use most in real .NET code:

```csharp
List<int> numbers = new List<int>();        // empty list
numbers.Add(10);
numbers.Add(20);

List<string> names = new List<string> { "Ahmed", "Sara" };
names.Add("Omar");              // → [Ahmed, Sara, Omar]
names.Remove("Sara");           // → [Ahmed, Omar]

Console.WriteLine(names.Count);     // 2 — NOT Length (arrays use Length, lists use Count)
Console.WriteLine(names[0]);        // Ahmed — same indexing
Console.WriteLine(names.Contains("Omar"));   // True

names.Sort();                      // sorts in place
```

Looping over a list is where `foreach` shines:

```csharp
List<int> prices = new List<int> { 10, 25, 40 };
int total = 0;
foreach (int price in prices)
{
    total += price;
}
Console.WriteLine(total);   // 75
```

> `List<T>` is **generic** — the `<T>` is a placeholder for the type: `List<int>`, `List<string>`, `List<Order>`. Generics get their own treatment tomorrow; for now read `<int>` as "of integers".

## `Dictionary<TKey, TValue>` — Lookups by Key

A dictionary stores **key-value pairs** — think of a phone book (name → number) or a config (setting → value):

```csharp
Dictionary<string, int> ages = new Dictionary<string, int>
{
    ["Ahmed"] = 25,     // key in brackets, value assigned
    ["Sara"] = 30
};

ages["Omar"] = 22;               // add a new pair (or update an existing key)

Console.WriteLine(ages["Ahmed"]);       // 25 — look up by key
Console.WriteLine(ages.Count);          // 3
```

Reading a key that doesn't exist **throws** — always check first:

```csharp
if (ages.ContainsKey("Sara"))
{
    Console.WriteLine(ages["Sara"]);
}

// or use TryGetValue — the professional pattern:
if (ages.TryGetValue("Sara", out int saraAge))
{
    Console.WriteLine(saraAge);
}
```

Iterating gives you pairs:

```csharp
foreach (KeyValuePair<string, int> pair in ages)
{
    Console.WriteLine($"{pair.Key} is {pair.Value} years old");
}
```

| When you need… | Use |
|----------------|-----|
| Fixed-size data | `int[]` |
| A growing list, preserving order | `List<T>` |
| Fast lookups by a key | `Dictionary<TKey, TValue>` |

## Strings — Working with Text

Strings are everywhere in backend work: names, emails, JSON, URLs, SQL. The core operations:

```csharp
string name = "  Ahmed Mohamed  ";

string trimmed = name.Trim();                  // "Ahmed Mohamed" — removes surrounding spaces
string upper  = trimmed.ToUpper();             // "AHMED MOHAMED"
string lower  = trimmed.ToLower();             // "ahmed mohamed"
int length    = trimmed.Length;                // 13

bool startsWith = trimmed.StartsWith("Ahmed"); // True
bool contains   = trimmed.Contains("Moh");     // True
bool endsWith   = trimmed.EndsWith("ed");      // True

string replaced = trimmed.Replace("Mohamed", "Ali");   // "Ahmed Ali"
string[] parts  = "a,b,c".Split(',');                  // ["a", "b", "c"]
string joined   = string.Join("-", parts);             // "a-b-c"
```

**The critical rule: strings are immutable.** Every method above returns a **new** string; the original is untouched.

```csharp
string s = "hello";
s.ToUpper();        // returns "HELLO" but s is still "hello"
s = s.ToUpper();    // now s IS "HELLO" — you must assign the result
```

Interpolation (`$"..."`) from Day 1 is the cleanest way to build strings — prefer it over `+` concatenation for anything beyond one or two pieces.

## Exceptions — Handling Errors Without Crashing

When something goes wrong at runtime (bad input, missing file, failed connection), C# **throws an exception**. If nothing catches it, the program crashes with an ugly error.

```csharp
// This crashes if the user types "abc":
int age = int.Parse(Console.ReadLine()!);
```

Wrap risky code in `try`/`catch`:

```csharp
try
{
    Console.Write("Enter your age: ");
    int age = int.Parse(Console.ReadLine()!);
    Console.WriteLine($"You were born around {2026 - age}.");
}
catch (FormatException)
{
    Console.WriteLine("That wasn't a number.");
}
catch (Exception ex)
{
    Console.WriteLine($"Something went wrong: {ex.Message}");
}
```

- Catch the **specific** exception first (`FormatException`), then general ones.
- `ex.Message` gives you the human-readable description.
- `catch (Exception)` is the safety net — but never *silently swallow* errors. An empty `catch { }` hides bugs; always at least log or inform the user.

### Common Exceptions You'll Meet

| Exception | When it happens |
|-----------|-----------------|
| `FormatException` | Parsing `"abc"` as a number |
| `DivideByZeroException` | `x / 0` (with integers) |
| `IndexOutOfRangeException` | `arr[5]` on a 3-item array |
| `KeyNotFoundException` | `dict["missing"]` |
| `NullReferenceException` | Calling a method on `null` |
| `ArgumentException` | A method got an invalid argument (you throw this) |

### Throwing Your Own

When your code detects an invalid state, throw — don't return a magic value and hope the caller checks:

```csharp
decimal ApplyDiscount(decimal price, decimal percent)
{
    if (percent < 0 || percent > 100)
    {
        throw new ArgumentException("Percent must be between 0 and 100.");
    }
    return price - (price * percent / 100);
}
```

### `finally` — Cleanup That Always Runs

```csharp
try
{
    // risky work
}
finally
{
    // ALWAYS runs — with or without an exception.
    // The place for cleanup: closing files, releasing resources.
}
```

> **The professional mindset:** catch an exception only where you can actually *do* something about it (retry, fall back, inform the user). Let exceptions you can't handle propagate up to a place that can. You'll see this philosophy throughout the handbook.

## Putting It Together

A small inventory program using everything from today:

```csharp
// Inventory.cs — track stock by product name
Dictionary<string, int> stock = new Dictionary<string, int>
{
    ["Keyboard"] = 12,
    ["Mouse"] = 30,
    ["Monitor"] = 5
};

Console.WriteLine("Current stock:");
foreach (KeyValuePair<string, int> item in stock)
{
    Console.WriteLine($"  {item.Key}: {item.Value}");
}

Console.Write("\nProduct to check: ");
string product = Console.ReadLine()!.Trim();

try
{
    Console.WriteLine($"{product}: {stock[product]} in stock");
}
catch (KeyNotFoundException)
{
    Console.WriteLine($"Unknown product: {product}");
}
```

## Practice Checkpoint

Type each exercise, run it, and fix your own mistakes:

1. **Average calculator** — keep reading numbers into a `List<double>` until the user enters `0`, then print the average.
2. **Word frequency** — read a sentence, split it into words, and use a `Dictionary<string, int>` to count how many times each word appears.
3. **Safe input parser** — a loop that keeps asking for a number until `int.TryParse`/`try-catch` succeeds. (Bonus: add a "you must enter a positive number" rule.)
4. **Contact book** — a dictionary menu (add / find / list / delete) like the MiniBank program from Day 2, but for names → phone numbers.
5. **Order formatter** — take a product name and quantity, and build a clean order line with `string` methods: trim whitespace, capitalize the first letter, and print `"3x Keyboard — $37.50"`.

Rules of practice: type every line yourself, run after every small change, and read every error message out loud before fixing it.

---

## What Comes Next

You now handle data and errors like a real developer. Tomorrow, the last C# day: **advanced features** — generics, delegates, events, async/await, and modern C#.

[→ Day 4: Advanced C#](advanced-csharp-features.md)
