# 02. C# — Day 2: Control Flow & Methods

> **Topic 02** is split into four study days:
> [Day 1: First Program & Fundamentals](first-program-and-fundamentals.md) → [Day 2: Control Flow & Methods](control-flow-and-methods.md) → [Day 3: Collections, Strings & Exceptions](collections-strings-and-exceptions.md) → [Day 4: Advanced C#](advanced-csharp-features.md)
>
> Today: making decisions with `if` and `switch`, repeating work with loops, and packaging logic into reusable methods.

Programs that just run top-to-bottom can't do much. Today you learn the two things that make code *intelligent*: **control flow** (decisions and repetition) and **methods** (reusable units of logic). Almost every line of code you'll ever write lives inside one of these constructs.

---

## Conditionals: `if` / `else if` / `else`

The most common decision in all of programming:

```csharp
int age = 17;

if (age >= 18)
{
    Console.WriteLine("Adult");
}
else if (age >= 13)
{
    Console.WriteLine("Teenager");
}
else
{
    Console.WriteLine("Child");
}
```

Rules that will save you hours:

- The condition must be a `bool` — `if (age = 18)` (single `=`) is an assignment and won't compile. `if (age == 18)` is correct.
- **Order matters.** The first matching branch wins. Check the most specific conditions first (`age >= 18` before `age >= 13`).
- The `else if` and `else` parts are optional.

## `switch` — Many Options, One Value

When you're comparing one value against many cases, `switch` is cleaner than a chain of `if`s:

```csharp
string role = "admin";

switch (role)
{
    case "admin":
        Console.WriteLine("Full access");
        break;
    case "user":
        Console.WriteLine("Limited access");
        break;
    default:
        Console.WriteLine("No access");
        break;
}
```

- Each `case` ends with `break;` (or `return`) to stop the switch.
- `default` runs when nothing matches — always include it.

Modern C# has a **switch expression** that returns a value in a single line:

```csharp
string access = role switch
{
    "admin" => "Full access",
    "user"  => "Limited access",
    _       => "No access"        // _ is the "anything else" case
};

Console.WriteLine(access);
```

This style is common in real codebases — learn to read and write it.

## Loops: Repeating Work

### `for` — when you know how many times

```csharp
for (int i = 0; i < 5; i++)
{
    Console.WriteLine(i);       // prints 0 1 2 3 4
}
```

The three parts: `(start; condition; step)`. Loop while the condition is true.

### `while` — repeat while a condition holds

```csharp
int attempts = 0;
while (attempts < 3)
{
    Console.WriteLine("Trying...");
    attempts++;
}
```

### `do-while` — runs at least once

```csharp
int number;
do
{
    Console.Write("Enter a positive number: ");
    number = int.Parse(Console.ReadLine()!);
} while (number <= 0);
```

The body always executes once before checking the condition — perfect for "ask until valid input" patterns.

### `foreach` — iterate over a collection

```csharp
int[] scores = { 90, 85, 77 };

foreach (int score in scores)
{
    Console.WriteLine(score);
}
```

`foreach` is the loop you'll use most in backend work (looping over lists from a database). You'll meet collections properly tomorrow.

### `break` and `continue`

- `break` — leave the loop immediately.
- `continue` — skip the rest of this iteration and go to the next.

```csharp
for (int i = 0; i < 10; i++)
{
    if (i == 3) continue;   // skip printing 3
    if (i == 7) break;      // stop entirely at 7
    Console.WriteLine(i);   // prints 0 1 2 4 5 6
}
```

> **Choose the right loop:** `for` for a known count, `while` for a condition, `do-while` for "at least once", `foreach` for collections. Don't force everything into `while`.

## Methods: Packaging Logic

A **method** is a named, reusable unit of logic. Instead of repeating the same calculation everywhere, you write it once and call it:

```csharp
// Program.cs — top-level statements; methods live at the bottom
int total = CalculateTotal(3, 12.50m);
Console.WriteLine($"Total: {total}");

decimal CalculateTotal(int quantity, decimal unitPrice)
{
    return quantity * unitPrice;
}
```

A method has four parts:

| Part | Example | Purpose |
|------|---------|---------|
| Return type | `decimal` (or `void` for nothing) | What the method hands back |
| Name | `CalculateTotal` | PascalCase for methods |
| Parameters | `(int quantity, decimal unitPrice)` | Inputs it needs |
| Body | `{ return quantity * unitPrice; }` | The logic |

Call it by name with matching arguments:

```csharp
int result = CalculateTotal(3, 12.50m);   // arguments match parameters by position
```

> In the console-app setup (top-level statements), methods declared at the bottom of `Program.cs` are *local functions*. When you meet classes (OOP topic), you'll see the same methods with a `static` keyword in front — the concept is identical.

### `void` — Methods That Do, Not Return

```csharp
void Log(string message)
{
    Console.WriteLine($"[LOG] {message}");
}

Log("User logged in");       // prints [LOG] User logged in
```

`void` means "returns nothing" — the method does its job (printing, saving, etc.) and hands nothing back.

### Return Early

A method can have multiple `return` points — check conditions and bail out early. This is cleaner than nesting deep `if`s:

```csharp
string Classify(int score)
{
    if (score < 0)  return "Invalid";
    if (score >= 90) return "A";
    if (score >= 80) return "B";
    return "C";
}
```

### Overloading — Same Name, Different Parameters

C# lets several methods share a name as long as their **parameter lists differ**. The compiler picks the right one from the arguments:

```csharp
int Add(int a, int b) => a + b;
double Add(double a, double b) => a + b;

Add(2, 3);          // calls the int version → 5
Add(2.5, 3.5);      // calls the double version → 6.0
```

### Default Parameters & Named Arguments

```csharp
void Log(string message, string level = "INFO")
{
    Console.WriteLine($"[{level}] {message}");
}

Log("User logged in");                  // [INFO] User logged in
Log("Login failed", "ERROR");           // [ERROR] Login failed
Log(level: "WARN", message: "Slow query");  // named arguments — order doesn't matter
```

Default parameters keep call sites simple; named arguments make complex calls self-documenting.

## Scope: Where Variables Live

A variable is visible only inside the block (`{ }`) where it was declared:

```csharp
int x = 10;              // visible for the rest of the method

if (x > 5)
{
    int y = 20;          // visible ONLY inside this if block
    Console.WriteLine(x + y);   // OK — both in scope
}
// y is NOT accessible here — compile error
```

Scope rules keep methods predictable. If a variable needs to live past a block, declare it outside.

## Putting It Together

A complete menu program using most of today's tools:

```csharp
// MiniBank.cs — a tiny console menu
Console.WriteLine("Welcome to MiniBank!");

decimal balance = 1000m;
bool running = true;

while (running)
{
    Console.WriteLine("\n1. Check balance   2. Deposit   3. Withdraw   4. Exit");
    Console.Write("Choose: ");
    int choice = int.Parse(Console.ReadLine()!);

    switch (choice)
    {
        case 1:
            Console.WriteLine($"Balance: ${balance}");
            break;
        case 2:
            balance += ReadAmount("Deposit amount: ");
            break;
        case 3:
            balance -= ReadAmount("Withdraw amount: ");
            break;
        case 4:
            running = false;
            break;
        default:
            Console.WriteLine("Invalid choice.");
            break;
    }
}

Console.WriteLine("Goodbye!");

decimal ReadAmount(string prompt)
{
    Console.Write(prompt);
    return decimal.Parse(Console.ReadLine()!);
}
```

## Practice Checkpoint

Type each exercise, run it, and fix your own mistakes:

1. **Grade classifier** — take a score (0–100) and print A/B/C/D/F using `if`/`else if`.
2. **FizzBuzz** — the classic interview warm-up: for numbers 1 to 100, print `Fizz` if divisible by 3, `Buzz` if by 5, `FizzBuzz` if by both, else the number. Use a `for` loop + `%`.
3. **Sum calculator** — a method `Sum(int n)` that returns `1 + 2 + ... + n` using a loop.
4. **Input validator** — use a `do-while` to keep asking for a password until it's at least 8 characters.
5. **Calculator with a menu** — extend MiniBank's pattern: a menu (`+ - * /`) that reads two numbers and prints the result. Handle division by zero (`if` the divisor is `0`, print an error instead of crashing).

Rules of practice: type every line yourself, run after every small change, and read every error message out loud before fixing it.

---

## What Comes Next

Your programs can now make decisions and repeat work. Tomorrow you meet the data structures you'll actually store things in: **collections, strings, and exceptions**.

[→ Day 3: Collections, Strings & Exceptions](collections-strings-and-exceptions.md)
