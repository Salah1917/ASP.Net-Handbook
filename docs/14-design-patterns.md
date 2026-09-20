# 14. Design Patterns

**Design patterns** are reusable solutions to *recurring design problems*. They're not code you copy — they're proven blueprints for how to structure classes and objects so your code stays flexible, testable, and maintainable. When a senior developer says "this needs a strategy pattern" or "wrap that in a façade", they're speaking a shared language that describes a neighborhood of your architecture without drawing every line.

Most courses show you *how* to implement a pattern. The harder question — and the one that makes the difference — is **when** to use it. This topic teaches both: the catalog, and the judgment to pick the right tool (or no tool at all).

---

## The Three Families

The classic catalog (from the "Gang of Four" book) organizes 23 patterns into three families by purpose:

| Family | Question It Answers | Examples |
|--------|---------------------|----------|
| **Creational** | How are objects *created*? | Singleton, Factory, Builder, Prototype |
| **Structural** | How are classes/objects *composed*? | Adapter, Facade, Decorator, Proxy |
| **Behavioral** | How do objects *communicate*? | Strategy, Observer, Command, Template Method |

A family tells you *why the pattern exists* — creation, composition, or behavior — which is the first filter when you're deciding what you need.

---

## Creational Patterns

### Singleton — one instance, global access

```csharp
public sealed class AppConfig
{
    private static readonly Lazy<AppConfig> _instance =
        new(() => new AppConfig());

    public static AppConfig Instance => _instance.Value;

    private AppConfig() { }

    public string DefaultCulture { get; } = "en-US";
}
```

**Use when:** exactly one instance must exist (configuration, logging).
**Avoid when:** you can inject a singleton via DI instead — in ASP.NET Core, `AddSingleton<T>()` *is* the pattern, without global access. Hand-rolled singletons create hidden global state that makes testing painful.

### Factory Method — let subclasses decide the product

```csharp
public abstract class NotificationFactory
{
    public abstract INotification Create();

    public void Send(string message)
        => Create().Deliver(message);
}

public class EmailNotificationFactory : NotificationFactory
{
    public override INotification Create() => new EmailNotification();
}

public class SmsNotificationFactory : NotificationFactory
{
    public override INotification Create() => new SmsNotification();
}
```

**Use when:** the type you need depends on context, and you want creation logic in one place.
**Avoid when:** a simple `switch` in one method is enough — factories add a class per variant.

---

## Structural Patterns

### Adapter — make incompatible interfaces talk

```csharp
// A third-party legacy logger we can't change:
public class LegacyLogger
{
    public void LogToFile(string text) { /* ... */ }
}

// The interface our app expects:
public interface ILogger
{
    void Log(string message);
}

// The adapter makes the legacy class fit our interface:
public class LegacyLoggerAdapter : ILogger
{
    private readonly LegacyLogger _legacy = new();

    public void Log(string message) => _legacy.LogToFile(message);
}
```

**Use when:** integrating a library/API that doesn't match your interface.
**Avoid when:** you control both sides — change one side instead of adding a layer.

### Facade — a simple door to a complex subsystem

```csharp
public class OrderFacade
{
    private readonly PaymentService _payment = new();
    private readonly InventoryService _inventory = new();
    private readonly NotificationService _notifier = new();

    public void PlaceOrder(Order order)
    {
        _inventory.Reserve(order);
        _payment.Charge(order);
        _notifier.SendConfirmation(order);
    }
}
```

**Use when:** you want to hide a complex subsystem behind a simple, single entry point. The client calls `PlaceOrder` — it never touches three services.

---

## Behavioral Patterns

### Strategy — swap algorithms at runtime

```csharp
public interface IShippingStrategy
{
    decimal Calculate(Order order);
}

public class ExpressShipping : IShippingStrategy
{
    public decimal Calculate(Order order) => order.Weight * 10m;
}

public class StandardShipping : IShippingStrategy
{
    public decimal Calculate(Order order) => order.Weight * 3m;
}

// Usage: pick the strategy at runtime
IShippingStrategy strategy = order.IsUrgent
    ? new ExpressShipping()
    : new StandardShipping();

decimal cost = strategy.Calculate(order);
```

**Use when:** you have several interchangeable algorithms and want to select one at runtime — and when you'd otherwise write a growing `if` chain.
**Avoid when:** there's only ever one algorithm. A pattern for one variation is ceremony.

### Observer — notify dependents when state changes

```csharp
public class OrderStatusChangedEvent;   // the event args

public class OrderService
{
    // Subscribers subscribe via events (C# has this built in!)
    public event EventHandler<OrderStatusChangedEvent>? StatusChanged;

    public void SetStatus(Order order, string status)
    {
        order.Status = status;
        StatusChanged?.Invoke(this, new OrderStatusChangedEvent());
    }
}

// Subscriber
orderService.StatusChanged += (_, _) => _notifier.SendOrderUpdate();
```

**Use when:** several parts of the app must react to a change without the source knowing them.
**Avoid when:** you can simply call the method directly. Events/observers make the flow harder to trace — use them for genuinely decoupled reactions.

---

## The Golden Rule: Patterns Are Not Goals

The most important lesson in this topic:

> **A pattern is justified by a problem you actually have — not by its existence.**

Tempting-but-wrong thinking:
- "I should use the Singleton pattern here" ❌ → "Do I need exactly one instance, and is DI insufficient?" ✅
- "This needs an Observer" ❌ → "Do multiple unknown parties need to react to this change?" ✅
- "Let me add a Factory" ❌ → "Is object creation genuinely complex or varying?" ✅

Bad pattern use (pattern-driven design) creates the exact complexity the patterns were meant to avoid. The roadmap's Mahmoud Youssef course exists specifically because most courses skip this judgment — **when** matters as much as **how**.

The best teacher for detecting smells is **Refactoring Guru** — it shows each pattern alongside the *code smell* that signals you need it, and when the pattern is *not* the answer.

---

## Refactoring Toward Better Design

Patterns often *emerge* from refactoring: you notice a smell, and the pattern is the remedy.

| Code Smell | Pattern Remedy |
|------------|----------------|
| A big `switch`/`if` choosing behavior | Strategy |
| New object types keep appearing | Factory Method |
| Many classes all create one special object | Singleton (or DI singleton) |
| Client tangled in a complex subsystem | Facade |
| Third-party API doesn't fit | Adapter |
| Many components must react to one change | Observer / events |

Refactor step by step, **with tests** (Topic 09) — patterns refactored into place under test coverage are safe; patterns added blindly up front are speculative.

---

## Practice Checkpoint

1. **Identify the family** — for each of: Singleton, Facade, Strategy, Adapter, say whether it's creational, structural, or behavioral *and why*.
2. **Strategy** — refactor a shipping calculator with an `if (urgent)` chain into a `IShippingStrategy` with two implementations.
3. **Factory** — create a notification factory with email and SMS variants; add a third variant without touching callers.
4. **Adapter** — wrap a "legacy" logger class in a `ILogger` adapter and inject it via DI.
5. **Facade** — simplify a multi-service order flow behind one method.
6. **Observer** — use a C# `event` to notify subscribers when an order's status changes.
7. **The judgment test** — for each pattern you implemented, write one sentence: *the specific problem it solved here* and *a case where you would NOT use it*.
8. **Refactor with tests** — pick one smell from your Topic 11 project, write a failing test, then apply the pattern until the test passes.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Metigator | Implementing Design Patterns with C# | Free | [YouTube](https://www.youtube.com/playlist?list=PL4n1Qos4Tb6STYkwXrOdYxj_dlGqzozZN) |
| Passionate Coders | Implementing Design Patterns with C# | Free | [YouTube](https://www.youtube.com/playlist?list=PLsV97AQt78NTrqUAZM562JbR3ljX19JFR) |
| Mahmoud Youssef | Focuses on **when** to use each pattern — the thing most courses miss | Paid | [Udemy](https://www.udemy.com/course/ultimate-design-patterns/) |
| Refactoring Guru | Patterns + refactoring, clear and simple — great reference | Free | [Refactoring Guru](https://refactoring.guru/) |

---

## What Comes Next

Patterns give you reusable building blocks for small structures. But as projects grow, the *overall layout* of the system matters more — how the layers sit, and how business logic stays independent of frameworks and databases. That's the question **Clean Architecture** answers next.

[→ 15. Clean Architecture](../15-clean-architecture.md)