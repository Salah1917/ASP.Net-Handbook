# 21. TDD — Test-Driven Development

Topic 09 taught you to write tests. **TDD** flips the order: you write the test *first*, watch it fail, then write just enough code to make it pass. It sounds backwards — and that's exactly the point. Test-first **locks your API design before implementation**, forces you to name what "done" means, and gives you a safety net that catches regressions the moment you introduce them. Combined with the architecture from Topics 15, 16, and 20, it's the discipline behind professional teams.

---

## The Red-Green-Refactor Cycle

TDD is a strict, three-step loop:

```
     RED ────▶ GREEN ────▶ REFACTOR ────▶ (repeat)
 write test    make test    improve code
 that fails    pass         tests stay green
```

| Phase | What You Do | Why |
|-------|-------------|-----|
| **RED** | Write a failing test for the *next* behavior | You define the contract before the code exists |
| **GREEN** | Write the simplest code that makes it pass | You implement exactly what's needed — nothing more |
| **REFACTOR** | Clean up the code; tests must stay green | The tests catch any regression from the cleanup |

The loop tightness matters: **small steps**. One behavior, one test, one passing change. Not "write the whole feature, then test it" — that's testing, but it's not TDD.

---

## TDD in Action

**RED — write the test first.** It's failing because `Reservation` doesn't even have `Confirm`:

```csharp
// ReservationTests.cs — xUnit from Topic 09
public class ReservationTests
{
    [Fact]
    public void Confirm_WhenPending_SetsStatusToConfirmed()
    {
        var reservation = new Reservation();

        reservation.Confirm();

        Assert.Equal(ReservationStatus.Confirmed, reservation.Status);
    }
}
```

```powershell
dotnet test          # ── RED: test fails (code doesn't compile yet)
```

**GREEN — write the minimum to pass:**

```csharp
public class Reservation
{
    public ReservationStatus Status { get; private set; } = ReservationStatus.Pending;

    public void Confirm() => Status = ReservationStatus.Confirmed;
}
```

```powershell
dotnet test          # ── GREEN: test passes
```

**REFACTOR — clean up while the test guards you.** Rename, extract, simplify — then run `dotnet test` again. If green, you're safe. Then write the *next* failing test (e.g. "Confirm when already confirmed throws") and repeat.

The payoff hides in the first step: **you designed the API from the caller's perspective.** The test you wrote is the living documentation of how the class behaves.

---

## What TDD Actually Gives You

- **Design pressure at the right time.** You can't write the test without deciding *how* the code should behave and be called — so the design gets pressure *before* the implementation locks in.
- **A specification you can run.** The test suite *is* the spec, executable, forever.
- **Fearless refactoring.** When you restructure (Topics 14–16), the tests tell you instantly if behavior changed.
- **Regression detection.** The test that proved "confirmed → throw" breaks the day someone removes that rule. You hear about it in CI, not from a customer.
- **Focus.** You implement exactly what the tests demand — the classic TDD side-effect is killing the "feature creep" urge.

---

## The Discipline Rules (and When They Bend)

| Rule | Reality |
|------|---------|
| Never write code without a failing test | The core discipline — code exists to make a test pass |
| Smallest change to pass | Avoids speculative code; you'll refactor anyway |
| Tests stay green during refactor | If red during refactor, you broke something |
| Test one behavior per test | Keeps failure diagnosis instant |

**When it bends honestly:**
- **Exploration spikes** — when you don't know the framework yet, prototype freely, then *throw the spike away* and TDD the real thing.
- **Adapters/glue code** — configuration, DI wiring, and framework plumbing (Topics 10, 12) are tested lightly or by integration tests, not strict TDD.
- **UI and hard-to-mock edges** — the letter of TDD fits the domain and application layers best (that's why topic 09 called services the sweet spot).

---

## Where to Be Strict: The Domain

TDD shines brightest exactly where DDD (Topic 20) put your business rules — the domain model:

```
Domain rule:  "A pending reservation can be confirmed exactly once.
               Confirming an already-confirmed or cancelled one throws."

Tests (RED):
  ✔ Confirm_WhenPending_SetsStatusToConfirmed
  ✔ Confirm_WhenConfirmed_Throws
  ✔ Confirm_WhenCancelled_Throws
  ✔ Cancel_WhenConfirmed_Throws

Then implement Reservation.Confirm / Reservation.Cancel to satisfy them.
```

Domain objects have no database, no HTTP, no I/O — pure behavior in, behavior out. That's the *perfect* TDD environment: fast, isolated, deterministic. This is why DDD's rich model and the architecture patterns pay off — they hand TDD a testable core.

---

## Applying TDD Alongside Your Architectures

| Architecture (Topic) | How TDD Fits |
|----------------------|--------------|
| **Clean Architecture** | Test the Application handlers with mocked interfaces (Topic 09 / 15) — no database needed |
| **Vertical Slice** | Each feature slice ships with its tests; the handler is a testable unit |
| **DDD** | Pure domain-model behavior tests — the strictest, fastest TDD |
| **Infrastructure** | Integration tests (real DbContext) — TDD bends here, testing the mapping really works |

The combined workflow a professional team actually runs:

1. Pick one behavior (from the ubiquitous language, Topic 20).
2. Write the domain test → RED.
3. Implement in the domain model → GREEN.
4. Write the handler test (mock the repository) → RED.
5. Implement the handler → GREEN.
6. Refactor → tests still green.
7. CI runs the whole suite on every push (Topic 29).

---

## Practice Checkpoint

1. **Pick a domain rule** — e.g. "a reservation can be confirmed only once."
2. **Write it RED** — the failing test *first*; run `dotnet test` and watch it fail for the right reason.
3. **Write it GREEN** — the smallest implementation; watch it pass.
4. **Refactor** — improve the implementation, keep tests green.
5. **Chain a second behavior** — the throw-case test, then the code — the full cycle again.
6. **TDD a handler** — a use case from Topic 15/16 with a mocked repository (Topic 09).
7. **Reflect** — write two sentences on how designing via tests changed the API you produced vs. coding first.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Mohamad Lawand | You know unit testing (Topic 09) — now apply it with the architecture | Free | [YouTube](https://www.youtube.com/watch?v=7YghGdGE7d0) |

---

## What Comes Next

Your code is now designed, tested, and deployable — but everything so far lives in SQL Server (Topic 05–07). Real systems use more than one database: **MongoDB, PostgreSQL, MySQL, and Redis** — when to reach for each, and how .NET talks to them.

[→ 22. Databases: MongoDB / PostgreSQL / MySQL / Redis](../22-databases.md)