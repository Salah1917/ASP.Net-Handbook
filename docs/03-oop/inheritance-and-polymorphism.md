# 03. OOP — Day 2: Inheritance, Polymorphism & Abstraction

> **Topic 03** is split into three study days:
> [Day 1: Classes & Objects](classes-and-objects.md) → [Day 2: Inheritance, Polymorphism & Abstraction](inheritance-and-polymorphism.md) → [Day 3: Object Relationships & Applied OOP](object-relationships-and-project.md)
>
> Today: reusing and generalizing code — inheritance, `virtual`/`override`, abstract classes, and interfaces.

Day 1 gave you single classes with protected state. Today you learn how classes **relate to each other**: inheriting behavior from a base, overriding it, and defining contracts that many classes can fulfill. This is where OOP goes from "organized" to "powerful".

---

## Inheritance — "Is a" Relationships

**Inheritance** lets one class (the **derived** class) take all the members of another (the **base** class) and add or change behavior. The rule: a `Dog` **is an** `Animal`.

```csharp
class Animal                     // base class
{
    public string Name { get; set; }

    public Animal(string name) => Name = name;

    public virtual void Speak()      // virtual = "may be overridden"
    {
        Console.WriteLine($"{Name} makes a sound.");
    }
}

class Dog : Animal                // derived class — inherits Name, Speak(), the constructor
{
    public Dog(string name) : base(name) { }    // base(...) passes arguments up

    public override void Speak()                 // override = "replace the base version"
    {
        Console.WriteLine($"{Name} barks!");
    }
}
```

```csharp
var rex = new Dog("Rex");
Console.WriteLine(rex.Name);   // Rex — inherited
rex.Speak();                   // Rex barks! — overridden
```

The mechanics:

- **`:`** means "inherits from". `Dog : Animal` — one base class only (C# has single class inheritance).
- The derived class inherits all `public` and `protected` members — no copying needed.
- **`virtual`** in the base marks a method as overridable; **`override`** in the derived replaces it.
- **`base`** refers to the base class: `base(name)` calls its constructor, `base.Speak()` calls its method.
- **`sealed`** blocks further inheritance: `sealed class Dog : Animal` — no one can derive from `Dog`.

### Why Inheritance Exists

It removes duplication. Instead of three unrelated classes each implementing `Name` and `Speak`, you write the common parts once in `Animal` and let `Dog`, `Cat`, `Bird` add only what's different. A system of "is a" relationships mirrors how we think about the world.

## Polymorphism — "Many Forms"

**Polymorphism** is the ability to treat different derived objects **as their base type** and still get the *right* behavior. One variable of type `Animal` can hold a `Dog` or a `Cat` — and calling `Speak()` runs the correct overridden version:

```csharp
List<Animal> zoo = new List<Animal>
{
    new Dog("Rex"),
    new Cat("Mimi"),
    new Duck("Donald")
};

foreach (Animal animal in zoo)
{
    animal.Speak();    // Rex barks! / Mimi meows! / Donald quacks!
}
```

The loop only knows `Animal` — but each object "remembers" its real type, and the right `Speak()` runs. **One interface, many behaviors.** This is the single most powerful idea in OOP: code written against the base class works for *every* current and future derived class.

### Casting Between Types

```csharp
Animal a = new Dog("Rex");     // upcast — derived → base. Always safe.
// Dog d = (Dog)a;             // downcast — base → derived. Needs a cast, can fail.

if (a is Dog dog)              // the safe pattern — checks AND casts
{
    dog.Fetch();
}
```

## Abstraction — Abstract Classes & Interfaces

**Abstraction** means defining *what* something does without pinning down *how*. C# gives you two tools for it — and choosing between them is a daily decision.

### Abstract Classes

An **abstract class** is a base class that's deliberately incomplete: you can't `new` it, and its `abstract` members have no body — derived classes *must* implement them.

```csharp
abstract class Shape
{
    public abstract double Area();   // no body — every shape defines its own

    public void Describe()           // concrete member — shared code, inherited as-is
    {
        Console.WriteLine($"Area: {Area():F2}");
    }
}

class Circle : Shape
{
    public double Radius { get; set; }

    public override double Area() => Math.PI * Radius * Radius;
}

class Square : Shape
{
    public double Side { get; set; }

    public override double Area() => Side * Side;
}
```

```csharp
List<Shape> shapes = new List<Shape>
{
    new Circle { Radius = 2 },
    new Square { Side = 3 }
};

foreach (var shape in shapes)
    shape.Describe();    // prints each area — polymorphically
```

**Abstract class = "an incomplete blueprint"**: it can hold state and implemented members (shared code), but you can't create it directly, and abstract members force a common shape on all derived classes.

### Interfaces

An **interface** is a pure contract: a list of member signatures with **no implementation at all**. A class *implements* it by promising to provide every member.

```csharp
interface IPaymentProcessor
{
    bool ProcessPayment(decimal amount);   // signature only — no body
}

class StripeProcessor : IPaymentProcessor
{
    public bool ProcessPayment(decimal amount)
    {
        // ...call the Stripe API...
        return true;
    }
}

class PayPalProcessor : IPaymentProcessor
{
    public bool ProcessPayment(decimal amount)
    {
        // ...call the PayPal API...
        return true;
    }
}
```

Now the payment logic is swappable — the caller works against the contract, not a specific company:

```csharp
IPaymentProcessor processor = new StripeProcessor();   // swap this line to change providers
processor.ProcessPayment(49.99m);
```

Interface rules that matter:

- Members are `public` by default and have **no bodies**.
- A class can implement **many** interfaces: `class OrderService : IOrderService, IDisposable`.
- Real interfaces you've already met: `IComparable<T>` (sorting), `IEnumerable<T>` (`foreach`), and tomorrow: your own.

### Abstract Class vs Interface — How to Choose

| | Abstract class | Interface |
|---|----------------|-----------|
| Can have implementation | Yes — shared code lives here | No — contract only |
| Can hold state (fields) | Yes | No |
| How many can a class inherit | One | Many |
| Meaning | "Is a" — a family with shared DNA | "Can do" — a capability |
| Use when | Derived classes share real code | You define what objects can *do*, from any family |

**Rule of thumb:** ask "is it a *kind of* thing, or a *thing that can* do X?" — a `Dog` *is a* `Animal`; a `PaymentProcessor` *can* process payments. Capabilities → interfaces, shared implementation → abstract class. When unsure, **prefer interfaces** — they're more flexible.

## `object` — The Base of Everything

Every class in C# ultimately derives from `object`. That's why `ToString()` exists on everything — and it's `virtual`, so you should override it to make your objects print meaningfully:

```csharp
class Product
{
    public string Name { get; set; }
    public decimal Price { get; set; }

    public override string ToString() => $"{Name} — ${Price}";
}

Console.WriteLine(new Product { Name = "Keyboard", Price = 49.99m });
// Keyboard — $49.99  (instead of the useless default: OOP.Product)
```

## Putting It Together

A notification system that combines everything from today — and shows how a small, clean design stays open to new kinds of notifications:

```csharp
// Program.cs
var notifications = new List<Notification>
{
    new EmailNotification("user@example.com", "Order shipped"),
    new SmsNotification("+201234567890", "Your code is 4821")
};

foreach (var n in notifications)
{
    n.Send();     // polymorphic dispatch — each type sends its own way
}

abstract class Notification
{
    public string Message { get; }

    protected Notification(string message) => Message = message;

    public abstract void Send();    // every channel must define how it sends
}

class EmailNotification : Notification
{
    public string Email { get; }

    public EmailNotification(string email, string message) : base(message) => Email = email;

    public override void Send() =>
        Console.WriteLine($"Email to {Email}: {Message}");
}

class SmsNotification : Notification
{
    public string Phone { get; }

    public SmsNotification(string phone, string message) : base(message) => Phone = phone;

    public override void Send() =>
        Console.WriteLine($"SMS to {Phone}: {Message}");
}
```

Add a `PushNotification` later? Just derive from `Notification`, override `Send`, drop it in the list — **the loop doesn't change**. That's the payoff of abstraction and polymorphism.

## Practice Checkpoint

Type each exercise, run it, and fix your own mistakes:

1. **Shape family** — build the `Shape` example above with `Circle`, `Square`, and add a `Rectangle`. Loop over a `List<Shape>` printing all areas.
2. **Employee hierarchy** — abstract `Employee` (`Name`, `abstract decimal CalculateSalary()`), then `FullTimeEmployee` (fixed salary) and `PartTimeEmployee` (hourly × hours). Sum salaries polymorphically.
3. **Payment processors** — `IPaymentProcessor` with two implementations; write a `Checkout` method that takes the interface and works with either.
4. **`ToString` everywhere** — override `ToString()` on three of your classes and verify `Console.WriteLine(obj)` prints something human-readable.
5. **Logger contract** — an `ILogger` interface (`Log(string)`), implemented by a `ConsoleLogger` and a `FileLogger` (write to a file). Swap between them with one line.

Rules of practice: type every line yourself, run after every small change, and read every error message out loud before fixing it.

---

## What Comes Next

Classes, encapsulation, inheritance, polymorphism, abstraction — you now have the four pillars. The last OOP day ties it together: **object relationships** (composition, aggregation, association) and a hands-on project.

[→ Day 3: Object Relationships & Applied OOP](object-relationships-and-project.md)
