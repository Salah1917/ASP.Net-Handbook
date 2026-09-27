# 20. DDD — Domain-Driven Design

Clean Architecture (Topic 15) keeps your business logic **framework-free**. DDD goes further and asks the harder question: *what should that business logic be?* **Domain-Driven Design** is a way of modeling — not just structuring code around the domain, but building the domain model *with* the domain experts, in their own language, so software and business meaning stay identical. It's the discipline behind the rich domain layer at the center of every serious .NET architecture.

---

## The Problem DDD Solves

The classic failure isn't technical — it's *translation*. The business says "a customer can hold several overlapping reservations, but not two on the same flight leg." The developer heard "a customer has bookings; check the date." Two models, one mismatch → bugs, rework, and a system that slowly drifts from what the business actually needs.

DDD's answer: **one shared model**. The business experts and the developers work from a *single language* and a *single model* of the domain. No translating, no guessing.

---

## Ubiquitous Language

The **ubiquitous language** is the set of terms — business terms, not framework terms — that *everyone* (domain experts, developers, product, QA) uses consistently, in conversation and in code.

| Business Says | Code Should Say |
|---------------|-----------------|
| "Reservation" | `Reservation` class |
| "Seat assignment" | `SeatAssignment` — never `TicketDetail` |
| "Flight leg" | `FlightLeg` |

If the business calls it a "cancellation charge" and your code calls it `PenaltyFee`, that's already a translation gap. DDD rule: **the vocabulary of your code must be the vocabulary of the business.** When you notice developers inventing their own words for business concepts, that's a smell that the ubiquitous language broke down.

---

## The Building Blocks

### Entities — things with identity

An **Entity** has a continuous identity across time — two objects with identical properties are *not* the same thing.

```csharp
public class Passenger
{
    public Guid Id { get; private set; }     // identity — this is what matters
    public string Name { get; private set; }
    public string FrequentFlyerNumber { get; private set; }

    public void UpdateName(string name) => Name = name;   // behavior lives here
}
```

If `p1` and `p2` both have `Name = "Ahmed"` but different `Id`s, they're different passengers. The identity is the `Id` — that's what makes it an Entity.

### Value Objects — things with equality by content

A **Value Object** has no identity — two VOs are equal when their *values* are equal. They're **immutable** by design.

```csharp
public record Money(decimal Amount, string Currency)
{
    public Money Add(Money other)
    {
        if (other.Currency != Currency)
            throw new InvalidOperationException("Currency mismatch");

        return new Money(Amount + other.Amount, Currency);
    }
}
```

`new Money(100, "EGP") == new Money(100, "EGP")` — same values, same object, no ID. (And yes — C# `record` was built for exactly this.) **The classic DDD mistake is modeling a value object as an entity** — giving `Address` an `Id`, `CreatedAt`, and `UpdatedAt` when all you mean is "a street, a city, a postal code."

### Aggregates — a cluster with one root

An **Aggregate** is a cluster of entities + value objects treated as *one unit* — with a single **Aggregate Root** that guards access to everything inside.

```
Reservation (AGGREGATE ROOT — "the ticket")
├── Id / departure / status          (invariants enforced from here)
├── Passenger (entity)
├── Money Total (value object)
└── List<SeatAssignment> (entities)
```

*"A reservation has a passenger, charged money, possibly seat assignments."* Changes to *any* part go **through the root** — you can't touch `SeatAssignment` without going through `Reservation`. The root is the transaction boundary: when you load/save a `Reservation`, you load/save the whole aggregate. If it fits in one transaction, it's one aggregate.

---

## The Strategic Side: Bounded Contexts

A large business is really several *subdomains*: sales, fulfillment, billing, inventory. Each has its own model of the same real-world things — and each deserves its own **Bounded Context**.

> A **Bounded Context** is a boundary inside which a model is *defined and consistent*. Outside it, the model doesn't apply.

**The killer insight: the same word can mean different things in different contexts.**

- **Sales context:** "a reservation" = the thing a customer is about to pay for.
- **Operations context:** "a reservation" = the thing that locks a seat on a flight.

One global `Reservation` class blessed by everyone is a trap. Instead: each bounded context owns *its* model, and they communicate through explicit interfaces. In code, bounded contexts naturally map to **separate projects or modules** — which you already know how to build from Topics 15 and 16:

```
MyApp.Sales/        ← its own Reservation, its own rules
MyApp.Operations/   ← its own Reservation, its own rules
MyApp.SharedKernel/ ← truly shared technical things only (Money, Ids)
```

A **Shared Kernel** holds the small set of genuinely common concepts — but the default should be *duplicate the model, don't share it*.

---

## Domain Events — Speaking in Business Terms

Cross-context communication should describe what *happened* in the business, not how to do something:

```csharp
// Domain — an event is a fact, named in the ubiquitous language, in the past tense
public record ReservationConfirmed(Guid ReservationId, Guid FlightId) : IDomainEvent;
```

```csharp
// The aggregate root raises it — a rule was satisfied
public void Confirm()
{
    if (Status != ReservationStatus.Pending)
        throw new InvalidOperationException("Only pending reservations can be confirmed");

    Status = ReservationStatus.Confirmed;
    _events.Add(new ReservationConfirmed(Id, FlightId));
}
```

A **domain event** is a *fact that already happened* (`ReservationConfirmed`, `OrderShipped`), named in the ubiquitous language, raised by the aggregate. Other contexts subscribe and react — this is the conceptual foundation of the **event-driven** ideas you'll meet again with message brokers in Topic 24.

---

## The Honest Practitioner's Guide

DDD is powerful — and often over-applied:

- **Start small.** You don't need DDD's full ceremony on a CRUD app. Its home is **complex business rules** — where a transaction spans several objects and the rules are the product.
- **One aggregate per transaction.** If you find yourself updating two aggregates in one transaction, question the aggregate boundaries first.
- **Anemic vs rich models.** Classes with only `{ get; set; }` properties (anemic) are just data bags — the classic anti-pattern. DDD pushes **behavior into the model**: `reservation.Confirm()` instead of a service checking `if (reservation.Status == ...)`. That's the "rich domain model" — and it's also exactly how Clean Architecture's Domain layer (Topic 15) earns its keep.
- **Language matters more than diagrams.** Teams that keep the ubiquitous language alive get more from DDD than teams that draw perfect aggregates and never talk to the business.

---

## Practice Checkpoint

1. **Find the ubiquitous language** — pick your bookstore (or flight) app; list 10 business terms and write the C# names they map to.
2. **Separate entities from value objects** — go through your Topic 11 entities; classify each: Entity or Value Object? Fix anything that's a VO wearing an entity costume.
3. **Model an aggregate** — design `Reservation` or `Order` as an aggregate root; what invariants does the root guard?
4. **Write behaviors** — move a rule from a service into an entity method (e.g. `Confirm()` with its status guard).
5. **Split contexts** — outline two bounded contexts for your app and list which model each owns; what's shared in the kernel?
6. **Raise an event** — add a domain event raised by an aggregate over a state change.
7. **The judgment question** — write one paragraph on whether your project *needs* DDD's full machinery or just its mindset.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Codewrinkles 1 | Free option — build a solid project with it | Free | [YouTube](https://www.youtube.com/watch?v=kLLsVT_53bw) |
| Codewrinkles 2 | Free option — full playlist | Free | [YouTube](https://www.youtube.com/playlist?list=PL2E-vlKoo_v2AM3Bw_lfVZE_iLW-YS0sE) |
| Passionate Coders | Excellent — incomplete (in progress) | Free | [YouTube](https://www.youtube.com/playlist?list=PLsV97AQt78NRTGAcWZdid9kS7vsXwL0x3) |
| Pluralsight 1 | Won't waste your time — no contest | Paid | [Pluralsight](https://www.pluralsight.com/courses/fundamentals-domain-driven-design) |
| Pluralsight 2 | DDD in practice | Paid | [Pluralsight](https://www.pluralsight.com/courses/domain-driven-design-in-practice) |

---

## What Comes Next

DDD gives you a rich, tested-able domain. **TDD (Test-Driven Development)** is the workflow that *forces* that testing habit in — write the failing test first, watch it fail, then write just enough code to make it pass. Combined with the architecture patterns you now know, it's how disciplined teams build.

[→ 21. TDD](../21-tdd.md)