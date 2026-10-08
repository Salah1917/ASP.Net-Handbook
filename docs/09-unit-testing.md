# 09. Unit Testing

Testing code the right way — not after the fact, but as a discipline that makes refactoring safe, catches bugs early, and forces you to think about how your code is actually used.

---

## Why Unit Tests

Without tests, every change is a gamble. With tests, every change is verified in seconds. Unit tests:

- **Catch regressions** — a test that passed yesterday and fails today tells you exactly what broke.
- **Enable refactoring** — change the implementation freely; if the tests still pass, the behavior is preserved.
- **Document behavior** — a good test shows exactly how a method is supposed to be used.
- **Force better design** — if your code is hard to test, it's probably too coupled or does too much.

---

## Testing Frameworks

.NET has three testing frameworks. They do the same thing with different syntax. **xUnit** is the most popular and the default choice for new projects:

| Framework | Attribute Style | Runner | Notes |
|-----------|----------------|--------|-------|
| **xUnit** | `[Fact]`, `[Theory]` | `dotnet test` | Most popular, ASP.NET Core default |
| **NUnit** | `[Test]`, `[TestCase]` | `dotnet test` | Mature, attribute-rich |
| **MSTest** | `[TestMethod]` | `dotnet test` | Microsoft's own, simplest |

We'll use **xUnit** throughout — it's what the .NET ecosystem converges on.

---

## First Test Project

```bash
dotnet new xunit -n Bookstore.Tests
cd Bookstore.Tests
dotnet add reference ../Bookstore/Bookstore.csproj
```

The `xunit` template creates a `UnitTest1.cs` with one test:

```csharp
namespace Bookstore.Tests;

public class UnitTest1
{
    [Fact]
    public void Test1()
    {

    }
}
```

Run tests:

```bash
dotnet test
```

---

## The AAA Pattern

Every unit test follows **Arrange → Act → Assert**:

```csharp
public class CalculatorTests
{
    [Fact]
    public void Add_TwoPositiveNumbers_ReturnsSum()
    {
        // Arrange — set up inputs and dependencies
        var calculator = new Calculator();

        // Act — call the method under test
        var result = calculator.Add(2, 3);

        // Assert — verify the outcome
        Assert.Equal(5, result);
    }
}
```

- **Arrange**: create the object, set up test data.
- **Act**: call the single method you're testing.
- **Assert**: check the result matches expectations.

One assertion per test is ideal. One test per behavior.

---

## Naming Conventions

A test name tells you *what* was tested and *what* should happen:

```
Method_Scenario_ExpectedResult
```

```csharp
[Fact]
public void CalculateDiscount_VipCustomer_ReturnsTwentyPercentDiscount()

[Fact]
public void CalculateDiscount_RegularCustomer_ReturnsZeroDiscount()

[Fact]
public void Divide_ByZero_ThrowsDivideByZeroException()
```

When a test fails, the name tells you exactly what broke without reading the code.

---

## Assertions

xUnit provides a rich set of assertions:

```csharp
// Equality
Assert.Equal(expected, actual);
Assert.NotEqual(0, result);

// Booleans
Assert.True(condition);
Assert.False(condition);

// Null
Assert.Null(value);
Assert.NotNull(value);

// Collections
Assert.Contains(item, collection);
Assert.DoesNotContain(item, collection);
Assert.Empty(collection);
Assert.NotEmpty(collection);
Assert.Equal(3, collection.Count());

// Exceptions
Assert.Throws<InvalidOperationException>(() => calculator.Divide(1, 0));
Assert.ThrowsAsync<ArgumentNullException>(async () => await service.GetAsync(null));

// Type
Assert.IsType<Book>(result);
Assert.IsAssignableFrom<EntityBase>(result);
```

---

## Theory — Data-Driven Tests

`[Fact]` runs once. `[Theory]` runs once per data set — use it when the same logic needs testing with different inputs:

```csharp
[Theory]
[InlineData(1, 2, 3)]
[InlineData(0, 0, 0)]
[InlineData(-1, 1, 0)]
[InlineData(100, 200, 300)]
public void Add_VariousInputs_ReturnsCorrectSum(int a, int b, int expected)
{
    var calculator = new Calculator();
    var result = calculator.Add(a, b);
    Assert.Equal(expected, result);
}
```

For complex data, use `[ClassData]` or `[MemberData]` to supply test cases from a method or property.

---

## Testing Exceptions

```csharp
[Fact]
public void Withdraw_ExceedsBalance_ThrowsInsufficientFundsException()
{
    var account = new BankAccount(balance: 100);

    var exception = Assert.Throws<InsufficientFundsException>(
        () => account.Withdraw(200));

    Assert.Contains("insufficient", exception.Message, StringComparison.OrdinalIgnoreCase);
}
```

For async code:

```csharp
[Fact]
public async Task GetBookAsync_NonexistentId_ThrowsNotFoundException()
{
    var service = new BookService(mockRepo);

    await Assert.ThrowsAsync<NotFoundException>(
        async () => await service.GetBookAsync(999));
}
```

---

## Test Doubles — Mocks, Stubs, Fakes

Unit tests should test *one class in isolation*. When that class depends on a database, API, or file system, you replace the dependency with a **test double**:

| Type | Purpose | Example |
|------|---------|---------|
| **Stub** | Returns predefined data | A fake repository that returns a fixed list of books |
| **Mock** | Verifies interactions | A fake email service that asserts `Send` was called once |
| **Fake** | Working simplified implementation | An in-memory database |

### Using Moq (the standard mocking library)

```bash
dotnet add package Moq
```

```csharp
public interface IBookRepository
{
    Task<Book?> GetByIdAsync(int id);
    Task<IEnumerable<Book>> GetAllAsync();
}

[Fact]
public async Task GetBook_ExistingId_ReturnsBook()
{
    // Arrange — create a mock that returns a book
    var mockRepo = new Mock<IBookRepository>();
    mockRepo.Setup(r => r.GetByIdAsync(1))
            .ReturnsAsync(new Book { Id = 1, Title = "Clean Code", Price = 39.99m });

    var service = new BookService(mockRepo.Object);

    // Act
    var result = await service.GetBookAsync(1);

    // Assert
    Assert.NotNull(result);
    Assert.Equal("Clean Code", result.Title);
}

[Fact]
public async Task DeleteBook_ExistingId_CallsDeleteOnRepository()
{
    var mockRepo = new Mock<IBookRepository>();
    mockRepo.Setup(r => r.GetByIdAsync(1))
            .ReturnsAsync(new Book { Id = 1, Title = "Clean Code" });

    var service = new BookService(mockRepo.Object);

    await service.DeleteBookAsync(1);

    // Verify the mock was called exactly once
    mockRepo.Verify(r => r.DeleteAsync(1), Times.Once);
}
```

### When NOT to Mock

- **Value objects and pure functions** — test directly, no mocks needed.
- **The class under test itself** — don't mock what you're testing.
- **Simple data containers** — if a class just holds data, test its behavior, not its properties.

---

## Testing Real Code — Service Layer Example

```csharp
// The service we're testing
public class BookService
{
    private readonly IBookRepository _repo;

    public BookService(IBookRepository repo) => _repo = repo;

    public async Task<Book?> GetBookAsync(int id)
        => await _repo.GetByIdAsync(id);

    public async Task<decimal> GetTotalValueAsync()
    {
        var books = await _repo.GetAllAsync();
        return books.Sum(b => b.Price);
    }

    public async Task DeleteBookAsync(int id)
    {
        var book = await _repo.GetByIdAsync(id)
            ?? throw new NotFoundException($"Book {id} not found");
        await _repo.DeleteAsync(id);
    }
}
```

```csharp
// Tests
public class BookServiceTests
{
    private readonly Mock<IBookRepository> _mockRepo = new();

    [Fact]
    public async Task GetTotalValue_EmptyRepository_ReturnsZero()
    {
        _mockRepo.Setup(r => r.GetAllAsync())
                 .ReturnsAsync(new List<Book>());

        var service = new BookService(_mockRepo.Object);
        var result = await service.GetTotalValueAsync();

        Assert.Equal(0m, result);
    }

    [Fact]
    public async Task GetTotalValue_MultipleBooks_ReturnsSum()
    {
        _mockRepo.Setup(r => r.GetAllAsync())
                 .ReturnsAsync(new List<Book>
                 {
                     new() { Price = 39.99m },
                     new() { Price = 45.00m }
                 });

        var service = new BookService(_mockRepo.Object);
        var result = await service.GetTotalValueAsync();

        Assert.Equal(84.99m, result);
    }

    [Fact]
    public async Task DeleteBook_NonexistentId_ThrowsNotFoundException()
    {
        _mockRepo.Setup(r => r.GetByIdAsync(999))
                 .ReturnsAsync((Book?)null);

        var service = new BookService(_mockRepo.Object);

        await Assert.ThrowsAsync<NotFoundException>(
            () => service.DeleteBookAsync(999));
    }

    [Fact]
    public async Task DeleteBook_ExistingId_CallsDeleteOnce()
    {
        _mockRepo.Setup(r => r.GetByIdAsync(1))
                 .ReturnsAsync(new Book { Id = 1 });

        var service = new BookService(_mockRepo.Object);
        await service.DeleteBookAsync(1);

        _mockRepo.Verify(r => r.DeleteAsync(1), Times.Once);
    }
}
```

---

## What Makes a Good Test

| Good Test | Bad Test |
|-----------|----------|
| Tests one behavior | Tests multiple unrelated things |
| Has a clear, readable name | Named `Test1`, `Test2` |
| Runs fast (< 100ms) | Hits a real database or network |
| Is independent of other tests | Relies on test execution order |
| Uses mocks for external dependencies | Requires a running SQL Server |
| Asserts specific expected values | Only asserts `!= null` |

---

## Running and Organizing Tests

```bash
dotnet test                              # run all tests
dotnet test --filter "FullyQualifiedName~Calculator"  # run matching tests
dotnet test --logger "console;verbosity=detailed"     # detailed output
```

Organize test classes to mirror your source structure:

```
Bookstore.Tests/
├── Services/
│   ├── BookServiceTests.cs
│   └── OrderServiceTests.cs
└── Models/
    └── BankAccountTests.cs
```

---

## Practice Checkpoint

1. **Create a test project** — set up `Bookstore.Tests` referencing your Bookstore project.
2. **Test a calculator** — write a `Calculator` class and test `Add`, `Subtract`, `Multiply`, `Divide` (including division by zero).
3. **Test a service** — create a `BookService` with a repository interface; mock the repository and test `GetBook`, `GetTotalValue`, and `DeleteBook`.
4. **Theory tests** — rewrite your calculator tests as `[Theory]` with `[InlineData]`.
5. **Exception testing** — write a test that verifies `Divide(1, 0)` throws `DivideByZeroException`.
6. **Mock verification** — verify that a mock's method was called exactly once using `Times.Once`.
7. **Test the repository** — if you built the Generic Repository from Topic 08, write an integration test against a real database (or an in-memory SQLite database).

---

## Roadmap Resources

From the [ASP.NET Roadmap](../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Metigator | Study both in order — enough to put you on the testing path | Free | [YouTube](https://www.youtube.com/playlist?list=PL4n1Qos4Tb6RrQpmpGWALaE1PVvWR8d3A) |
| Passionate Coders | The second of the pair — study in order | Free | [YouTube](https://www.youtube.com/playlist?list=PLsV97AQt78NS2O4QeWFVHOOALoehl22vU) |
| Teddy Smith | Excellent, with different testing ideas | Free | [YouTube](https://www.youtube.com/playlist?list=PL82C6-O4XrHeyeJcI5xrywgpfbrqdkQd4) |
| Raw Coding | Excellent, with different testing ideas | Free | [YouTube](https://www.youtube.com/playlist?list=PLOeFnOV9YBa4Q1a7V5jWTGG9RSpKMYTpK) |

---

## What Comes Next

You can write code *and* prove it works. Now it's time to build the actual web applications: **ASP.NET Core** — the framework that handles HTTP requests, routing, middleware, dependency injection, and everything that turns C# code into a running web server.

[→ 10. ASP.NET Core](10-aspnet-core/foundation-and-middleware.md)
