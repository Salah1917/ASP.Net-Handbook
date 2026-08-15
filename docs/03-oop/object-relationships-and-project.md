# 03. OOP — Day 3: Object Relationships & Applied OOP

> **Topic 03** is split into three study days:
> [Day 1: Classes & Objects](classes-and-objects.md) → [Day 2: Inheritance, Polymorphism & Abstraction](inheritance-and-polymorphism.md) → [Day 3: Object Relationships & Applied OOP](object-relationships-and-project.md)
>
> Today: the relationships between objects — association, aggregation, composition — and a complete hands-on project that puts all three OOP days together.

You can build good single classes (Day 1) and good class *families* (Day 2). The last piece is understanding how objects **relate to each other** — and then proving it with a real project. This is the day OOP becomes a habit instead of a concept.

---

## The Three Object Relationships

Real systems aren't one big class — they're networks of objects that know about each other. The three standard relationships differ in **how strongly** one object owns another:

| Relationship | Meaning | Ownership | Lifetime |
|--------------|---------|-----------|----------|
| **Association** | "knows about" / "uses" | None — loose connection | Independent |
| **Aggregation** | "has a" | Weak — whole has parts, but parts live on alone | Independent |
| **Composition** | "owns a" | Strong — parts are *made of* the whole | Parts die with the whole |

### Association — "Knows About"

The loosest relationship: one object knows about another and uses it, but neither owns the other. A `Customer` places `Order`s — an order remembers *who* placed it, but a customer isn't made of orders, and orders aren't made of customers. They simply know each other.

```csharp
class Order
{
    public Customer Customer { get; }   // association: "this order belongs to a customer"

    public Order(Customer customer) => Customer = customer;
}
```

### Aggregation — "Has a" (Weak Ownership)

The whole contains parts, but the parts **can exist independently**. A `Store` has a catalog of `Product`s — but a product is a real thing that exists even if it's not in this store. Delete the store; the products survive somewhere.

```csharp
class Store
{
    public List<Product> Products { get; } = new();   // aggregation: the store has products

    public void AddProduct(Product product) => Products.Add(product);
}
```

### Composition — "Owns a" (Strong Ownership)

The strongest bond: the part **cannot exist without the whole** — it's created by the whole and destroyed with it. An `Order` is made of `OrderLine`s: a line only makes sense inside its order. Cancel the order, and its lines are gone.

```csharp
class Order
{
    public List<OrderLine> Lines { get; } = new();   // composition: lines are born and die with the order

    public void AddLine(OrderLine line) => Lines.Add(line);
}
```

**How to tell them apart:** ask *"if I delete the whole, does the part still make sense?"* — If yes → aggregation. If no → composition.

### Is-a vs Has-a (One Rule to Rule Them)

| Question | Answer | Use |
|----------|--------|-----|
| Is a `Dog` an `Animal`? | Yes | **Inheritance** (Day 2) |
| Does a `Store` have `Products`? | Yes | **Aggregation** |
| Is an `Order` made of `OrderLines`? | Yes | **Composition** |
| Does an `Order` know its `Customer`? | Yes | **Association** |

> **The beginner's mistake:** reaching for inheritance first. In real code, **prefer composition over inheritance** — most "has a" needs are modeled better with a field (`List<Product>`) than with a base class. Inheritance is for genuine "is a" families.

### Dependency (the quiet fourth)

A **dependency** is the lightest connection: a method or constructor *receives* an object it needs. `CheckoutService` doesn't know `StripeProcessor` by name — it depends on the `IPaymentProcessor` contract it's given. This is Dependency Injection, which you'll use constantly from the ASP.NET Core topic onward:

```csharp
class CheckoutService
{
    private readonly IPaymentProcessor _payment;   // dependency: handed in, not created inside

    public CheckoutService(IPaymentProcessor payment) => _payment = payment;
}
```

## The Project: MiniBookstore

Time to prove it. We'll build a small **e-commerce checkout system** that uses every idea from the three OOP days: encapsulation, inheritance/abstraction, polymorphism, and all three relationships.

### Requirements

1. A store with a **catalog of products** (name, price, stock).
2. A **customer** who builds a **cart** of products + quantities.
3. A **checkout** that validates stock, creates an **order** with **order lines**, and charges a payment processor.
4. Payment must be **swappable** — the checkout shouldn't care which processor it talks to.

### Design — Where Each Relationship Lives

| Piece | Relationship | Why |
|-------|--------------|-----|
| `Order` → `OrderLine` | **Composition** | Lines are created by the order and die with it |
| `Store` → `Product` | **Aggregation** | The store has a catalog; products exist independently |
| `Order` → `Customer` | **Association** | The order knows who placed it, owns nobody |
| `CheckoutService` → `IPaymentProcessor` | **Dependency** | Handed in via constructor (DI) |
| `StripeProcessor`/`ConsolePaymentProcessor` → `IPaymentProcessor` | **Implementation** | Day 2's abstraction in action |

### Step 1 — Product (encapsulation: protected stock)

```csharp
class Product
{
    public string Name { get; }
    public decimal Price { get; }
    public int Stock { get; private set; }   // only the class can change it

    public Product(string name, decimal price, int stock)
    {
        if (stock < 0)
            throw new ArgumentException("Stock can't be negative.", nameof(stock));
        Name = name;
        Price = price;
        Stock = stock;
    }

    public void ReduceStock(int quantity) => Stock -= quantity;
}
```

### Step 2 — Customer (a plain data holder)

```csharp
class Customer
{
    public string Name { get; }
    public string Email { get; }

    public Customer(string name, string email)
    {
        Name = name;
        Email = email;
    }
}
```

### Step 3 — Order with OrderLine (composition)

```csharp
class OrderLine
{
    public string ProductName { get; }
    public int Quantity { get; }
    public decimal UnitPrice { get; }

    public decimal Total => UnitPrice * Quantity;

    public OrderLine(string productName, decimal unitPrice, int quantity)
    {
        ProductName = productName;
        UnitPrice = unitPrice;
        Quantity = quantity;
    }
}

class Order
{
    public int Id { get; }
    public Customer Customer { get; }
    public List<OrderLine> Lines { get; } = new();   // composition

    public decimal Total
    {
        get
        {
            decimal total = 0;
            foreach (var line in Lines)
                total += line.Total;
            return total;
        }
    }

    public Order(int id, Customer customer)
    {
        Id = id;
        Customer = customer;
    }

    public void AddLine(OrderLine line) => Lines.Add(line);

    public string Summary()
    {
        string result = $"Order #{Id} for {Customer.Name}\n";
        foreach (var line in Lines)
            result += $"  {line.Quantity} x {line.ProductName} = ${line.Total}\n";
        result += $"  TOTAL: ${Total}";
        return result;
    }
}
```

### Step 4 — Store (aggregation) and Cart

```csharp
class Store
{
    public string Name { get; }
    public List<Product> Products { get; } = new();   // aggregation

    public Store(string name) => Name = name;

    public void AddProduct(Product product) => Products.Add(product);

    public void ReserveStock(Product product, int quantity)
    {
        if (product.Stock < quantity)
            throw new InvalidOperationException($"Not enough stock for {product.Name}.");
        product.ReduceStock(quantity);
    }
}

class CartItem
{
    public Product Product { get; }
    public int Quantity { get; set; }

    public CartItem(Product product, int quantity)
    {
        Product = product;
        Quantity = quantity;
    }
}

class Cart
{
    public Customer Customer { get; }
    public List<CartItem> Items { get; } = new();   // association: cart belongs to a customer

    public Cart(Customer customer) => Customer = customer;

    public void Add(Product product, int quantity) => Items.Add(new CartItem(product, quantity));
}
```

### Step 5 — Payment abstraction (interface + two implementations)

```csharp
interface IPaymentProcessor
{
    bool Charge(decimal amount, string customerEmail);
}

class ConsolePaymentProcessor : IPaymentProcessor
{
    public bool Charge(decimal amount, string customerEmail)
    {
        Console.WriteLine($"[simulated] Charging {customerEmail} ${amount:F2}... done.");
        return true;
    }
}

class StripeProcessor : IPaymentProcessor
{
    public bool Charge(decimal amount, string customerEmail)
    {
        // ...real Stripe API call would live here...
        Console.WriteLine($"[Stripe] Charging {customerEmail} ${amount:F2}... done.");
        return true;
    }
}
```

### Step 6 — CheckoutService (dependency injection)

```csharp
class CheckoutService
{
    private readonly IPaymentProcessor _payment;   // dependency — swap implementations freely
    private int _nextOrderId = 1;

    public CheckoutService(IPaymentProcessor payment) => _payment = payment;

    public Order PlaceOrder(Cart cart, Store store)
    {
        var order = new Order(_nextOrderId++, cart.Customer);

        foreach (var item in cart.Items)
        {
            store.ReserveStock(item.Product, item.Quantity);          // validates + reduces stock
            order.AddLine(new OrderLine(item.Product.Name, item.Product.Price, item.Quantity));
        }

        _payment.Charge(order.Total, cart.Customer.Email);
        return order;
    }
}
```

### Step 7 — Run It

```csharp
// Program.cs — top-level statements
var store = new Store("Code Books");
store.AddProduct(new Product("C# Handbook", 39.99m, 10));
store.AddProduct(new Product("ASP.NET Core Book", 49.99m, 5));
store.AddProduct(new Product("Clean Architecture", 45.00m, 3));

var customer = new Customer("Ahmed", "ahmed@example.com");

var cart = new Cart(customer);
cart.Add(store.Products[0], 2);
cart.Add(store.Products[1], 1);

// Swap this one line to change the payment provider:
IPaymentProcessor payment = new StripeProcessor();

var checkout = new CheckoutService(payment);
Order order = checkout.PlaceOrder(cart, store);

Console.WriteLine(order.Summary());
Console.WriteLine($"\nRemaining stock of {store.Products[0].Name}: {store.Products[0].Stock}");
```

Expected output:

```text
[Stripe] Charging ahmed@example.com $129.97... done.
Order #1 for Ahmed
  2 x C# Handbook = $79.98
  1 x ASP.NET Core Book = $49.99
  TOTAL: $129.97

Remaining stock of C# Handbook: 8
```

**Notice what's happening under the hood:** the cart never touches stock directly (encapsulation), the checkout never names a payment company (abstraction), the order lines are born inside the order (composition), and swapping payment providers is one line (dependency injection). That's the whole point of OOP — and it's exactly how real .NET backends are structured.

### Extension Challenges

1. **Add `PushNotificationProcessor`** — implement `IPaymentProcessor` differently (email yourself the receipt instead).
2. **Prevent negative quantities** — add validation to `Cart.Add`.
3. **Order history** — give `Customer` a `List<Order>` (association) and print it after checkout.
4. **Free shipping rule** — add a `ShippingCalculator` dependency to `CheckoutService` (orders over $100 ship free).
5. **Discount codes** — a `DiscountCode` class applied in `PlaceOrder` before charging.

## Where You Are Now

OOP is done. You can model real domains: classes with protected state, families of types with inheritance and interfaces, and networks of objects connected by the right relationships. The roadmap's **Piece of Cake Dev** course (Day 1 resources) finishes with three hands-on projects — go build at least one of them; there's no better test of these three days.

The next topic takes your well-structured objects and makes them *maintainable at scale*: **SOLID Principles** — the five rules professional codebases live by.

[→ 04. SOLID Principles](../04-solid-principles.md)
