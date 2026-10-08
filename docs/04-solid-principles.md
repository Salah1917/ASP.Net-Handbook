# 04. SOLID Principles

The five principles that separate "it works" from "it stays maintainable." Every example in the remaining topics follows these. Learn them now; reference them every day.

---

## Why SOLID

Code that ignores SOLID is *brittle*: one change breaks three things, testing requires half the codebase, and nobody wants to touch it. SOLID gives you five rules that keep your code:

- **Simple to change** — one reason to modify, not five.
- **Simple to test** — small, focused units with clear boundaries.
- **Simple to extend** — add features without rewriting what already works.
- **Simple to read** — the name on the door tells you what's inside.

---

## S — Single Responsibility Principle

**A class should have exactly one reason to change.**

Every class does one job. If it handles business logic *and* file I/O *and* email sending, it has three reasons to change — and a change in one area can break the others.

```csharp
// ❌ Bad — three responsibilities in one class
class UserService
{
    public void Register(string name, string email)
    {
        // validation...
        // save to database...
        // send welcome email...
    }
}

// ✅ Good — each class does exactly one thing
class UserService
{
    private readonly UserRepository _repo;
    private readonly NotificationService _notifications;

    public UserService(UserRepository repo, NotificationService notifications)
    {
        _repo = repo;
        _notifications = notifications;
    }

    public void Register(string name, string email)
    {
        var user = new User(name, email);
        _repo.Add(user);
        _notifications.SendWelcomeEmail(email);
    }
}

class UserRepository
{
    public void Add(User user) { /* database logic */ }
}

class NotificationService
{
    public void SendWelcomeEmail(string email) { /* email logic */ }
}
```

**The test:** describe what the class does in one sentence. If you need "and" to connect the parts, it has more than one responsibility.

## O — Open/Closed Principle

**Classes should be open for extension, closed for modification.**

When you add a new feature, you should add *new code*, not rewrite existing code. The pattern: program against an interface, and add new implementations rather than editing the original.

```csharp
// ❌ Bad — adding a discount type means editing this method every time
class DiscountCalculator
{
    public decimal Calculate(string discountType, decimal price)
    {
        if (discountType == "percentage")
            return price * 0.9m;
        if (discountType == "fixed")
            return price - 10;
        if (discountType == "bogo")
            return price / 2;
        throw new ArgumentException("Unknown discount type");
    }
}

// ✅ Good — adding a new discount = one new class, no existing code changes
interface IDiscount
{
    decimal Apply(decimal price);
}

class PercentageDiscount : IDiscount
{
    public decimal Apply(decimal price) => price * 0.9m;
}

class FixedDiscount : IDiscount
{
    public decimal Apply(decimal price) => price - 10;
}

class DiscountCalculator
{
    public decimal Calculate(IDiscount discount, decimal price)
        => discount.Apply(price);
}
```

**The test:** to add a new feature, are you editing an existing `if`/`switch` chain, or adding a new class? If the former, you're violating OCP.

## L — Liskov Substitution Principle

**Derived classes must be usable anywhere their base class is expected — without breaking behavior.**

If `Dog` inherits from `Animal`, passing a `Dog` where an `Animal` is expected should work correctly. If you find yourself writing `if (x is Dog)` inside a method that takes `Animal`, the interface is wrong or the inheritance is wrong.

```csharp
// ❌ Bad — Square silently breaks Rectangle's assumptions
class Rectangle
{
    public virtual int Width { get; set; }
    public virtual int Height { get; set; }
    public int Area => Width * Height;
}

class Square : Rectangle
{
    public override int Width
    {
        set { base.Width = value; base.Height = value; }
    }
    public override int Height
    {
        set { base.Width = value; base.Height = value; }
    }
}

var r = new Square();
r.Width = 5;
r.Height = 3;
Console.WriteLine(r.Area);    // 9 — not 15. Subtly wrong.
```

```csharp
// ✅ Good — each class stands on its own; no inherited assumptions to break
class Shape
{
    public virtual double Area => 0;
}

class Rectangle : Shape
{
    public int Width { get; }
    public int Height { get; }
    public override double Area => Width * Height;

    public Rectangle(int width, int height) { Width = width; Height = height; }
}

class Square : Shape
{
    public int Side { get; }
    public override double Area => Side * Side;

    public Square(int side) { Side = side; }
}
```

**The test:** in any method that takes a base type or interface, does every derived type produce *correct* behavior without special-casing? If not, LSP is broken.

## I — Interface Segregation Principle

**Clients shouldn't be forced to depend on methods they don't use.**

A fat interface — one that bundles unrelated capabilities — forces classes to implement (or depend on) code they don't need. Prefer several small, focused interfaces over one large one.

```csharp
// ❌ Bad — a robot doesn't need Eat() or Sleep()
interface IWorker
{
    void Work();
    void Eat();
    void Sleep();
}

// ✅ Good — each interface represents one capability
interface IWorkable { void Work(); }
interface IFeedable { void Eat(); }
interface ISleepable { void Sleep(); }

class Human : IWorkable, IFeedable, ISleepable
{
    public void Work() { /* ... */ }
    public void Eat()  { /* ... */ }
    public void Sleep() { /* ... */ }
}

class Robot : IWorkable
{
    public void Work() { /* ... */ }
}
```

**The test:** if an implementation method throws `NotSupportedException`, the interface has methods that don't belong to this client — split it up.

## D — Dependency Inversion Principle

**High-level modules shouldn't depend on low-level modules. Both should depend on abstractions.**

Your business logic should never name a concrete dependency like `StripeProcessor` or `SqlDatabase`. It should depend on an interface; the specific implementation is handed in from the outside. You already did this in the OOP Day 3 project — DI is DIP in practice.

```csharp
// ❌ Bad — CheckoutService is married to StripeProcessor
class CheckoutService
{
    private readonly StripeProcessor _payment = new StripeProcessor();

    public void Checkout(Order order) =>
        _payment.Charge(order.Total);
}

// ✅ Good — depends on the abstraction; the concrete type is provided externally
class CheckoutService
{
    private readonly IPaymentProcessor _payment;

    public CheckoutService(IPaymentProcessor payment) => _payment = payment;

    public void Checkout(Order order) =>
        _payment.Charge(order.Total);
}

// Wiring happens at the composition root — top of Program.cs:
var payment = new StripeProcessor();
var checkout = new CheckoutService(payment);
```

**The test:** can you swap a dependency (database, API, file system) by changing one line of code at the top of the program — without touching the class that uses it? If yes, DIP is applied.

---

## How They Reinforce Each Other

SOLID isn't five isolated rules — they're a system:

- **SRP** (one job per class) produces small classes that are easy to depend on via interfaces, which makes **DIP** practical.
- **OCP** (extend, don't modify) is *achieved through* **LSP** — new implementations are drop-in replacements because they respect the base contract.
- **ISP** (small interfaces) makes **DIP** workable — you depend on a focused contract, not a bag of methods you don't need.

When you see code with long `if`/`switch` chains, methods that do five things at once, or concrete classes wired inside other concrete classes — SOLID violations are almost always the diagnosis.

---

## Practice Checkpoint

1. **SRP audit** — open a class you've written recently and count its responsibilities. Split it until each class does exactly one thing.
2. **OCP exercise** — take the `DiscountCalculator` above and add a `BuyOneGetOneFree` class *without changing a single line of existing code*.
3. **LSP test** — write a method that takes a `List<Shape>` (from the LSP example) and prints each area. Verify it works with `Rectangle` and `Square` without any `if (x is Rectangle)` checks.
4. **ISP cleanup** — refactor a fat interface into two or three focused ones; remove any `throw new NotImplementedException()` methods.
5. **DIP refactor** — take a class that creates dependencies with `new` inside itself; move the creation outside and pass them via constructor.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Metigator 1 | Comprehensive playlist covering all the design principles, with a practical example on each | Free | [YouTube](https://www.youtube.com/playlist?list=PL4n1Qos4Tb6ThSyydEJTm7xJ3qEwE8Oyu) |
| Metigator 2 | Workshop showing practically how SOLID positively affects the systems you build | Free | [YouTube](https://www.youtube.com/watch?v=c_UnR7F900s) |
| Passionate Coders | Explains the 5 principles with a practical application of each | Free | [YouTube](https://www.youtube.com/playlist?list=PLsV97AQt78NRT1GmH2EJ-o-2_ILFM9feq) |

---

## What Comes Next

Your classes are clean, structured, and SOLID. The next step is persisting them: **databases** — SQL fundamentals, relational design, and the CRUD operations that power every real application.

[→ 05. Databases — Day 1: SQL Fundamentals](05-database/sql-fundamentals.md)
