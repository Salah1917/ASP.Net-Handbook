# 03. OOP — Day 1: Classes & Objects

> **Topic 03** is split into three study days:
> [Day 1: Classes & Objects](classes-and-objects.md) → [Day 2: Inheritance, Polymorphism & Abstraction](inheritance-and-polymorphism.md) → [Day 3: Object Relationships & Applied OOP](object-relationships-and-project.md)
>
> Today: the heart of C# — classes, objects, properties, constructors, and encapsulation.

You know the C# language. Now you learn how professional code is *organized*. Object-Oriented Programming (OOP) is the model behind almost every real-world .NET system — including everything you'll build in the ASP.NET Core topics. This day covers the foundation: what classes and objects are, and how to design your first ones.

---

## Why OOP? The Problem It Solves

Imagine a program that tracks products and orders. Without structure, your data floats around as loose variables and your logic as free functions — `products`, `prices`, `SellProduct()`, `Restock()`. As the program grows, nothing belongs anywhere, and changing one thing breaks another.

**OOP's answer: bundle data and the behavior that operates on it into one unit — a class.** A `Product` class owns its data (*name, price, stock*) *and* its behavior (*Sell, Restock*). The outside world deals with the `Product`, not with scattered pieces.

The payoff:

- **Modeling** — code mirrors the real-world entities it represents (Product, Order, User).
- **Safety** — an object controls who can change its data, so invalid states are prevented.
- **Reuse** — build once, extend and reuse everywhere (tomorrow's topic).
- **Maintainability** — related code lives together; a system of objects is easier to reason about than a pile of functions.

## Class vs Object

| | Class | Object |
|---|-------|--------|
| What it is | The **blueprint** — a definition of what a thing has and does | An **instance** — a concrete thing built from the blueprint |
| Analogy | The recipe for a cake | The actual cake you baked |
| In code | `class Product { ... }` | `new Product(...)` |
| How many? | Defined once | Created as many times as you need |

```csharp
class Product          // the blueprint
{
    public string Name { get; set; }
    public decimal Price { get; set; }
}

var book = new Product();      // an instance — a real object
book.Name = "C# Handbook";
book.Price = 39.99m;
```

Every `new` call creates a separate, independent object: two `Product` instances share the blueprint but hold their own data.

## The Anatomy of a Class

A class is made of **members** — the things it has and does:

| Member | What it is |
|--------|------------|
| **Field** | A variable inside the class — the raw data |
| **Property** | A controlled way to read/write data (what you'll use 95% of the time) |
| **Method** | Behavior — what the object can do |
| **Constructor** | Code that runs when an object is created |
| **Static member** | Belongs to the class itself, not to any object |

### Properties

A property looks like a field but wraps access with `get` (read) and `set` (write):

```csharp
class Product
{
    public string Name { get; set; }        // auto-property — compiler writes the backing field
    public decimal Price { get; set; }
    public int Stock { get; private set; }  // anyone can read; only the class can change it
}
```

- **Auto-properties** (`{ get; set; }`) are the default for simple data — the compiler generates the hidden backing field.
- **`private set`** means "readable everywhere, writable only inside the class" — your first taste of encapsulation.
- A property with **only** `get` is read-only.
- **Expression-bodied properties** compute on the fly:

```csharp
public decimal TotalValue => Price * Stock;   // computed whenever you read it
```

### Constructors — Building Valid Objects

A constructor runs at creation. Its real job: **make sure the object is born valid**.

```csharp
class Product
{
    public string Name { get; set; }
    public decimal Price { get; set; }
    public int Stock { get; private set; }

    // parameterized constructor — called via new Product("...", 39.99m, 10)
    public Product(string name, decimal price, int stock)
    {
        if (string.IsNullOrWhiteSpace(name))
            throw new ArgumentException("Name is required.", nameof(name));
        if (price < 0)
            throw new ArgumentException("Price can't be negative.", nameof(price));

        Name = name;
        Price = price;
        Stock = stock;
    }

    public void Sell(int quantity)
    {
        if (quantity > Stock)
            throw new InvalidOperationException("Not enough stock.");
        Stock -= quantity;
    }
}
```

```csharp
var book = new Product("C# Handbook", 39.99m, 10);   // clean creation
book.Sell(2);                                        // Stock is now 8
```

Rules that make constructors powerful:

- **Validate in the constructor.** An object should never exist in an invalid state — check arguments before assigning.
- **A class always has a constructor.** If you don't write one, C# provides an empty default one.
- **Overloading works here too** — multiple constructors with different parameters:

```csharp
public Product(string name, decimal price) : this(name, price, 0) { }
// the : this(...) delegates to the full constructor — no duplicated logic
```

## Encapsulation — The First Pillar

**Encapsulation** means: an object keeps its internal state **private** and exposes a carefully controlled public surface. Outsiders can't reach into the object and corrupt it — they must go through its methods, which enforce the rules.

```csharp
class BankAccount
{
    private decimal _balance;                // private field — the raw state

    public decimal Balance => _balance;      // read-only view

    public BankAccount(decimal openingDeposit)
    {
        if (openingDeposit < 0)
            throw new ArgumentException("Opening deposit can't be negative.");
        _balance = openingDeposit;
    }

    public void Deposit(decimal amount)      // controlled way to change state
    {
        if (amount <= 0)
            throw new ArgumentException("Amount must be positive.");
        _balance += amount;
    }
}
```

The balance **cannot** be set to `-100` directly — the only way to move money is through `Deposit`, which enforces the rules. That's encapsulation: *state stays private, behavior is the only door in*.

### Access Modifiers

| Modifier | Visible to |
|----------|------------|
| `public` | Everyone |
| `private` | Only inside the class |
| `protected` | Inside the class and its derived classes (tomorrow's topic) |

**Default rule for beginners:** fields `private`, properties `public` (or `private set`), methods `public` unless they're internal helpers.

## Static Members — Belonging to the Class

Most members belong to *objects*. **Static** members belong to the *class itself* — shared by all instances:

```csharp
class Product
{
    public static int TotalCreated { get; private set; }

    public Product(string name, decimal price, int stock)
    {
        // ...validation...
        TotalCreated++;    // counts across ALL Product objects
    }
}

Console.WriteLine(Product.TotalCreated);   // accessed via the class name, not an object
```

- Instance members: accessed through an object → `book.Name`.
- Static members: accessed through the class → `Product.TotalCreated`.
- `Console.WriteLine` is a static method — you've been using static members since Day 1.

## `this` — Referring to the Current Object

Inside a class, `this` refers to the object the code is running on. It's needed when a parameter shadows a member name:

```csharp
public void SetPrice(decimal price)
{
    this.Price = price;   // left side = the object's property, right side = the parameter
}
```

Modern C# (with auto-properties and clear naming) rarely needs `this` — but you'll see it in older code and in explicit styles. Know what it means.

## struct vs class — Value vs Reference

A `struct` is the lightweight cousin of a class:

```csharp
struct Money
{
    public decimal Amount { get; set; }
    public string Currency { get; set; }
}
```

| | `class` | `struct` |
|---|---------|----------|
| Kind | Reference type — variables hold a *reference* to the object | Value type — variables hold the *data itself* |
| Assignment | Copies the reference; both variables point to the same object | Copies the data; each variable is independent |
| Nullable? | Yes | Only as `Nullable<T>` (`struct?`) |
| Typical use | Most things | Small, immutable values: coordinates, money, keys |

```csharp
var a = new Money { Amount = 10m, Currency = "USD" };
var b = a;                    // b is a full COPY — changing b won't change a
```

**Rule of thumb:** default to `class`. Use `struct` for small, simple, immutable values (like a `Point`). The C# team's own guidance: prefer classes unless the type is tiny and immutable.

## Putting It Together

A complete small program — read it, then type it yourself:

```csharp
// Program.cs — classes live at the bottom of the file
var store = new Store("My Bookstore");

store.Add(new Product("C# Handbook", 39.99m, 10));
store.Add(new Product("ASP.NET Core Book", 49.99m, 5));

store.Sell("C# Handbook", 3);

Console.WriteLine($"{store.Name}: {store.Products.Count} products, " +
                  $"total value ${store.InventoryValue:F2}");

class Store
{
    public string Name { get; }
    public List<Product> Products { get; } = new();

    public decimal InventoryValue
    {
        get
        {
            decimal total = 0;
            foreach (var product in Products)
                total += product.TotalValue;
            return total;
        }
    }

    public Store(string name)
    {
        Name = name;
    }

    public void Add(Product product) => Products.Add(product);

    public void Sell(string productName, int quantity)
    {
        var product = Products.FirstOrDefault(p => p.Name == productName);
        if (product is null)
            throw new InvalidOperationException($"Unknown product: {productName}");
        product.Sell(quantity);
    }
}

class Product
{
    public string Name { get; set; }
    public decimal Price { get; set; }
    public int Stock { get; private set; }

    public decimal TotalValue => Price * Stock;

    public Product(string name, decimal price, int stock)
    {
        if (string.IsNullOrWhiteSpace(name))
            throw new ArgumentException("Name is required.", nameof(name));
        if (price < 0)
            throw new ArgumentException("Price can't be negative.", nameof(price));

        Name = name;
        Price = price;
        Stock = stock;
    }

    public void Sell(int quantity)
    {
        if (quantity > Stock)
            throw new InvalidOperationException("Not enough stock.");
        Stock -= quantity;
    }
}
```

> Note: `List<Product>` — a generic list of your own class. This is what "models your domain" looks like: real entities, real operations, protected state.

## Practice Checkpoint

Type each exercise, run it, and fix your own mistakes:

1. **Car class** — properties (`Make`, `Model`, `Speed` with `private set`), a constructor, and `Accelerate(int)` / `Brake(int)` methods that clamp speed at 0.
2. **Student class** — `Name`, `List<int> Grades`, a method `Average()` (return `0` if no grades), and a read-only property `IsPassing` (average ≥ 50).
3. **BankAccount with validation** — deposit/withdraw with negative-amount protection and an overdraft check; expose only a read-only `Balance`.
4. **Static counter** — a class that counts how many instances were created (like `TotalCreated` above); verify the count grows across `new` calls.
5. **Money struct** — a small `struct` with `Amount`/`Currency`; copy it, mutate the copy, and confirm the original is untouched.

Rules of practice: type every line yourself, run after every small change, and read every error message out loud before fixing it.

## Roadmap Resources

The roadmap's OOP section — these complement each other, so you can take **one course as your main path** and use the others for extra depth:

| Source | What it covers | Cost | Link |
|--------|----------------|------|------|
| Metigator (Essam Abdelnabi) | A genuinely excellent playlist — starts you off smoothly and progresses all the way to a great practical application | Free | [YouTube](https://www.youtube.com/playlist?list=PL4n1Qos4Tb6QqbzOaDvrEAW8C9LN9VSzj) |
| Piece of Cake Dev (Hisham Medhat) | All the OOP ideas, plus **3 solid projects at the end** that cement almost every concept | Free | [YouTube](https://www.youtube.com/playlist?list=PLfHpC6JZ316f6YXKyux0dHjJXA0Kg38p7) |
| Passionate Coders (Mohamed El Mahdy) | Explains the four pillars simply — good for a light overview, not deep | Free | [YouTube](https://www.youtube.com/playlist?list=PLsV97AQt78NQumtM4rQc77yjbkZcGOTX5) |

---

## What Comes Next

Today you built your first classes and learned encapsulation. Tomorrow the OOP family grows: **inheritance, polymorphism, and abstraction** — reusing and generalizing code with base classes and interfaces.

[→ Day 2: Inheritance, Polymorphism & Abstraction](inheritance-and-polymorphism.md)
