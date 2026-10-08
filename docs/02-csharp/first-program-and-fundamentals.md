# 02. C# — Day 1: First Program & Fundamentals

> **Topic 02** is split into four study days:
> [Day 1: First Program & Fundamentals](first-program-and-fundamentals.md) → [Day 2: Control Flow & Methods](control-flow-and-methods.md) → [Day 3: Collections, Strings & Exceptions](collections-strings-and-exceptions.md) → [Day 4: Advanced C#](advanced-csharp-features.md)
>
> Today: setting up the .NET SDK, writing your first program, and the building blocks of the language — variables, types, operators, and console input/output.

You know Git. Now the real language work begins. **C#** is the language you'll use to build every backend system in this handbook — every API endpoint, every service, every test. This day gets you from zero to writing and running your first real C# programs.

---

## What Is C#?

C# (pronounced "C sharp") is a modern, general-purpose programming language created by Microsoft in 2000. It's the primary language of the .NET platform. The things you need to know about it right now:

- **Statically typed** — every variable has a type the compiler checks, so whole categories of bugs are caught *before* your program runs.
- **Object-oriented** — built around classes and objects (you'll learn that properly in Topic 03).
- **General purpose** — web, APIs, desktop, games, cloud, mobile: the same language everywhere.
- **Modern and ergonomic** — it keeps evolving (C# 12+ today) with features that make code shorter and safer.

You write C# in plain text files with the `.cs` extension; the compiler turns them into a program that runs on .NET.

## Setting Up the .NET SDK

The **.NET SDK** (Software Development Kit) contains everything you need: the compiler, the runtime, and the command-line tools.

1. Download the SDK from [dotnet.microsoft.com](https://dotnet.microsoft.com/download) — pick the current **LTS** (Long-Term Support) version.
2. Install it. On Windows, `winget install Microsoft.DotNet.SDK.8` (or whatever the current LTS is) also works.
3. Verify the installation in your terminal:

```bash
dotnet --version     # e.g. 8.0.4xx — confirms the SDK is installed
dotnet --list-sdks   # shows all installed SDK versions
```

> **Editor choice is yours:** Visual Studio, Visual Studio Code (with the C# extension), or JetBrains Rider. This handbook is editor-agnostic — everything runs from the terminal, so the editor is just where you type.

## Your First Program

Create and run a console app:

```bash
dotnet new console -n HelloWorld    # create a new console project
cd HelloWorld
dotnet run                          # compile and run it
```

You'll see `Hello, World!` printed. Open `Program.cs` — the whole program is:

```csharp
Console.WriteLine("Hello, World!");
```

**One line.** Since .NET 6, C# uses *top-level statements*: the compiler wraps your file's statements into a `Main` method for you, so beginners (and everyone else) don't have to wade through boilerplate to see their first program.

## How a C# Project Is Organized

A minimal project has two files:

| File | Purpose |
|------|---------|
| `Program.cs` | Your code — where the program's entry point lives |
| `HelloWorld.csproj` | Project metadata: SDK, target framework, dependencies |

The `.csproj` for a new console app looks like this:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net8.0</TargetFramework>
  </PropertyGroup>
</Project>
```

> In real backend work you'll rarely touch `.csproj` by hand — the IDE and CLI manage it — but knowing what it is saves confusion later. A **solution** (`.sln`) is a container for multiple projects (your API + tests, for example) — you'll meet those in the ASP.NET Core topic.

## The Building Blocks of C# Code

```csharp
// Single-line comment — ignored by the compiler, read by humans

/* Multi-line
   comment */

int age = 25;                        // a statement: declaration + assignment
Console.WriteLine(age);              // every statement ends with a semicolon ;

if (age >= 18)                       // blocks are wrapped in braces { }
{
    Console.WriteLine("Adult");
}
```

- **Statements** are the instructions; each ends with `;`.
- **Blocks** group statements with `{ }`.
- **Comments** explain the *why* — use them to document intent, not obvious mechanics.

## Variables & Data Types

A variable is a named box that holds a value of a specific type:

```csharp
int age = 25;              // whole number
double price = 19.99;      // decimal number (64-bit)
decimal salary = 5000.50m; // decimal for money — note the m suffix
string name = "Ahmed";     // text
char grade = 'A';          // single character — single quotes!
bool isActive = true;      // true or false
```

The core types you'll use daily:

| Type | What it holds | Example |
|------|---------------|---------|
| `int` | Whole numbers | `42`, `-7` |
| `long` | Big whole numbers | `9000000000L` |
| `double` | Decimal numbers | `3.14159` |
| `decimal` | Exact decimals — **money** | `19.99m` |
| `bool` | True or false | `true` |
| `char` | One character | `'A'` |
| `string` | Text | `"Hello"` |

Two rules that will save you pain:

- **Decimals need a suffix.** `19.99` is a `double`; to get a `decimal` you must write `19.99m`. Money in backend systems = `decimal`.
- **C# is statically typed.** You can't put a `string` into an `int` variable — the compiler refuses, and that's a feature, not an annoyance.

### `var` — Let the Compiler Guess

When the type is obvious from the value, you can write `var` and the compiler infers it:

```csharp
var count = 10;          // int
var total = 9.99;        // double (no m suffix!)
var message = "Hi";      // string
```

> `var` does **not** mean "any type" — the type is still fixed and checked, just written for you. Prefer explicit types for clarity, `var` for local variables where the type is obvious.

### Naming Conventions (Follow These From Day 1)

- Local variables and parameters: **camelCase** → `orderTotal`, `userName`
- Methods and classes: **PascalCase** → `CalculateTotal`, `OrderService`
- Constants: **PascalCase** → `MaxRetries`
- Never start with a digit; never use C# keywords (`class`, `int`, ...) as names.

Consistent naming is how senior engineers read each other's code at speed. Start the habit now.

## Operators

| Category | Operators | Notes |
|----------|-----------|-------|
| Arithmetic | `+ - * / %` | `%` is the remainder: `7 % 3` is `1` |
| Assignment | `= += -= *= /=` | `x += 5` means `x = x + 5` |
| Comparison | `== != < > <= >=` | Result is always a `bool` |
| Logical | `&& \|\| !` | AND, OR, NOT |

**The integer-division trap** (every beginner hits this):

```csharp
int result = 7 / 2;    // 3  — NOT 3.5!
double result2 = 7.0 / 2;  // 3.5 — make at least one operand a double
```

When both operands are `int`, C# does integer division and *truncates* the remainder. This is correct behavior for counting, and a classic bug for money math. If you need the fraction, make one operand a decimal type.

## Console Input & Output

Your first interaction point: the console.

```csharp
Console.WriteLine("Hello!");   // prints text + a newline
Console.Write("Name: ");       // prints without a newline
string? name = Console.ReadLine();   // reads a line of text
```

Input comes in as text — to use it as a number, **parse** it:

```csharp
Console.Write("Enter your age: ");
string? input = Console.ReadLine();
int age = int.Parse(input!);   // convert "25" into the number 25
```

> `string?` and `!` are about **nullability** — the fact that `ReadLine` can give you "nothing" if input ends. Don't worry about the details today; Day 4 covers nullability properly. For now, copy the pattern.

### String Interpolation

Building text with `$"..."` is the modern way — far cleaner than gluing pieces together:

```csharp
string name = "Ahmed";
int age = 25;
Console.WriteLine($"Name: {name}, Age: {age}");   // Name: Ahmed, Age: 25
Console.WriteLine($"In 10 years you'll be {age + 10}.");  // expressions work too
```

## Putting It Together

A complete first program — read it, then type it yourself:

```csharp
// PizzaShop.cs — a tiny order program
Console.WriteLine("Welcome to the Pizza Shop!");

Console.Write("Your name: ");
string? name = Console.ReadLine();

Console.Write("How many pizzas? ");
int count = int.Parse(Console.ReadLine()!);

decimal pizzaPrice = 12.50m;
decimal total = pizzaPrice * count;

Console.WriteLine($"Thanks {name}! {count} pizza(s) = ${total}.");
```

```text
Welcome to the Pizza Shop!
Your name: Ahmed
How many pizzas? 3
Thanks Ahmed! 3 pizza(s) = $37.50.
```

## Practice Checkpoint

Type each exercise, run it, and fix your own mistakes:

1. **Greeting app** — ask for the user's name and age, then print `"Hello {name}, you are {age} years old."`
2. **Calculator** — ask for two numbers, print their sum, difference, product, and quotient (use `double` for the numbers).
3. **Remainder trick** — ask for a number and print whether it's even or odd using `% 2` and a comparison.
4. **Receipt** — pick three item prices, compute the total, and print a receipt using interpolation (`$"..."`).

Rules of practice: type every line yourself, run after every small change, and read every error message out loud before fixing it. Errors are information, not failure.

## Roadmap Resources

The roadmap's C# section says: **you take ONE course only** — pick the instructor you're comfortable with. They all cover the same fundamentals, so don't try to watch several at once:

| Source | What it covers | Cost | Link |
|--------|----------------|------|------|
| Metigator (Essam Abdelnabi) | The most comprehensive course — but it assumes some prior programming background, since it goes deep into details | Free | [YouTube](https://www.youtube.com/playlist?list=PL4n1Qos4Tb6SWPbJNpiznp-Ok4A8J_23l) |
| Passionate Coders 1 & 2 (Mohamed El Mahdy) | Two courses by Eng. Mohamed El Mahdy — **study both** | Free | [Part 1](https://www.youtube.com/playlist?list=PLsV97AQt78NT0H8J71qe7edwRpAirfqOI) · [Part 2](https://www.youtube.com/playlist?list=PLsV97AQt78NQYhO7NqlBTrJX_Nsk3SmyY) |
| Codographia 1 & 2 (Ahmed Mohy) | Two courses by Eng. Ahmed Mohy — **study both**. Note: course 2 repeats some material from course 1, and the order is a bit loose | Free | [Part 1](https://www.youtube.com/playlist?list=PLX1bW_GeBRhCU9l7examhVrARmXHHRrLR) · [Part 2](https://www.youtube.com/playlist?list=PLX1bW_GeBRhBbnebNayUDYlQJRBKwZKlo) |
| Piece of Cake Dev 1–4 (Hisham Medhat) | C# split into levels by Eng. Hisham Medhat — **study them all in order** | Free | [Level 1](https://www.youtube.com/playlist?list=PLfHpC6JZ316dbrFn-jAwMBZwMqkcAabWB) · [Level 2](https://www.youtube.com/playlist?list=PLfHpC6JZ316f6YXKyux0dHjJXA0Kg38p7) · [Level 3](https://www.youtube.com/playlist?list=PLfHpC6JZ316ciHMql4eXK1zfzuttajevf) · [Level 4](https://www.youtube.com/playlist?list=PLfHpC6JZ316dwb3MN8W6XuBuyaTA8RVaW) |
| freeCodeCamp | A Microsoft-certified course — take it **after** any course above; the exam and certificate are free | Free | [freeCodeCamp](https://www.freecodecamp.org/news/free-microsoft-c-sharp-certification/) |
| Problem Solving | Problems to keep in mind and solve with C# over time | — | [LinkedIn](https://www.linkedin.com/posts/abdelrahman-mohamed14_problem-solving-roadmap-activity-7383125598442868736-CQVa/) |

> Follow your chosen course alongside this handbook's days — the handbook keeps you on the path, the course gives you depth. And **type the code**: watching C# is not learning C#.

---

## What Comes Next

Variables, types, and operators are the alphabet. Tomorrow you learn how to make decisions and repeat work: **control flow and methods**.

[→ Day 2: Control Flow & Methods](control-flow-and-methods.md)
