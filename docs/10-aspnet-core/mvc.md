# 10. ASP.NET Core — Day 2: MVC

The Model-View-Controller pattern — how ASP.NET Core handles server-rendered web applications. MVC gives you clean separation between data (Model), presentation (View), and logic (Controller).

---

## The MVC Pattern

MVC separates an application into three concerns:

- **Model** — the data and business logic. Your domain classes, services, validation rules.
- **View** — the presentation layer. Razor templates that render HTML.
- **Controller** — the coordinator. Receives HTTP requests, calls services, selects a view, and returns a response.

```
HTTP Request → Controller → Model (data/service) → View → HTML Response
```

The controller doesn't know how the view renders HTML. The view doesn't know how the controller gets data. The model doesn't know about either. Clean separation.

---

## Creating an MVC App

```bash
dotnet new mvc -n BookstoreMVC
cd BookstoreMVC
dotnet run
```

Project structure:

```
BookstoreMVC/
├── Controllers/          # Controllers handle requests
│   └── HomeController.cs
├── Models/               # Data models and view models
│   └── ErrorViewModel.cs
├── Views/                # Razor views
│   ├── Home/
│   │   └── Index.cshtml
│   ├── Shared/
│   │   └── _Layout.cshtml
│   └── _ViewImports.cshtml
├── wwwroot/              # Static files (CSS, JS, images)
├── Program.cs
└── appsettings.json
```

---

## Controllers

Controllers are classes that handle HTTP requests. Each public method is an **action** that handles a specific route:

```csharp
// Controllers/BooksController.cs
public class BooksController : Controller
{
    // GET /Books
    public IActionResult Index()
    {
        var books = GetBooks();  // fetch from service/repository
        return View(books);      // pass to view
    }

    // GET /Books/Details/5
    public IActionResult Details(int id)
    {
        var book = GetBookById(id);
        if (book == null) return NotFound();
        return View(book);
    }

    // GET /Books/Create
    [HttpGet]
    public IActionResult Create()
    {
        return View();  // show empty form
    }

    // POST /Books/Create
    [HttpPost]
    [ValidateAntiForgeryToken]
    public IActionResult Create(Book book)
    {
        if (!ModelState.IsValid)
            return View(book);  // show form with errors

        SaveBook(book);
        return RedirectToAction(nameof(Index));
    }
}
```

### What Controller Provides

| Property | Purpose |
|----------|---------|
| `HttpContext` | Access to request, response, user, session |
| `Request` | HTTP request details (method, headers, body) |
| `Response` | HTTP response (status code, headers) |
| `User` | Authenticated user (claims principal) |
| `ModelState` | Validation state for model binding |

### Return Types

| Return | What It Does |
|--------|-------------|
| `View(model)` | Renders a Razor view with the model |
| `PartialView(model)` | Renders a partial view (no layout) |
| `RedirectToAction("Action")` | 302 redirect to another action |
| `NotFound()` | 404 response |
| `BadRequest()` | 400 response |
| `Content("text")` | Plain text response |
| `Json(model)` | JSON response |
| `File(path, contentType)` | File download |

---

## Models

Models represent your data. In MVC, you typically have:

- **Domain models** — your actual entities (`Book`, `Author`).
- **View models** — shapes specifically for a view (`BookCreateViewModel`, `BookDetailsViewModel`).

```csharp
// Models/Book.cs
public class Book
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public int AuthorId { get; set; }
}
```

```csharp
// Models/BookCreateViewModel.cs
public class BookCreateViewModel
{
    [Required]
    [StringLength(200)]
    public string Title { get; set; } = string.Empty;

    [Required]
    [Range(0.01, 9999.99)]
    public decimal Price { get; set; }

    public int AuthorId { get; set; }
}
```

View models let you shape data exactly what the view needs — no more, no less.

---

## Razor Views

Razor is the templating engine. Views are `.cshtml` files that mix HTML with C#:

```html
@model BookstoreMVC.Models.Book

<h1>@Model.Title</h1>
<p>Price: $@Model.Price</p>
```

### Razor Syntax

```html
<!-- C# expression -->
<p>@Model.Title</p>
<p>@(Model.Price * 1.1)</p>

<!-- C# code block -->
@{
    var discount = 0.1m;
    var finalPrice = Model.Price * (1 - discount);
}

<!-- Loops -->
@foreach (var book in Model.Books)
{
    <tr>
        <td>@book.Title</td>
        <td>$@book.Price</td>
    </tr>
}

<!-- Conditionals -->
@if (Model.InStock)
{
    <span class="badge bg-success">In Stock</span>
}
else
{
    <span class="badge bg-danger">Out of Stock</span>
}

<!-- Razor tag helpers -->
<a asp-action="Details" asp-route-id="@Model.Id">View Details</a>
<form asp-action="Create" method="post">
    <input asp-for="Title" />
    <span asp-validation-for="Title"></span>
</form>
```

### Layout

`_Layout.cshtml` is the shared template — the common HTML structure that wraps every page:

```html
<!DOCTYPE html>
<html>
<head>
    <title>@ViewData["Title"] - Bookstore</title>
    <link rel="stylesheet" href="~/css/site.css" />
</head>
<body>
    <nav><!-- navigation --></nav>

    <main>
        @RenderBody()  <!-- each view's content goes here -->
    </main>

    <footer><!-- footer --></footer>

    @await RenderSectionAsync("Scripts", required: false)
</body>
</html>
```

Views declare which layout they use:

```html
@{
    Layout = "_Layout";
}
```

---

## Passing Data to Views

### Strongly-Typed Model (Preferred)

```csharp
// Controller
public IActionResult Index()
{
    var books = GetBooks();
    return View(books);  // pass model
}
```

```html
<!-- View -->
@model IEnumerable<Book>
@foreach (var book in Model) { ... }
```

### ViewBag (Dynamic, Less Safe)

```csharp
// Controller
ViewBag.Title = "All Books";
ViewBag.Message = "Welcome to the bookstore";
```

```html
<!-- View -->
<h1>@ViewBag.Title</h1>
<p>@ViewBag.Message</p>
```

`ViewBag` is dynamic — no compile-time safety. Use sparingly.

### ViewData (Dictionary)

```csharp
// Controller
ViewData["Title"] = "All Books";
```

```html
<!-- View -->
<h1>@ViewData["Title"]</h1>
```

### Temp Data (Persists Across One Redirect)

```csharp
// Controller
TempData["SuccessMessage"] = "Book created successfully!";
return RedirectToAction(nameof(Index));
```

```html
<!-- Next view after redirect -->
@if (TempData["SuccessMessage"] != null)
{
    <div class="alert alert-success">@TempData["SuccessMessage"]</div>
}
```

`TempData` survives one redirect, then disappears. Stored in session by default.

---

## Routing

### Attribute Routing (Controllers)

```csharp
[Route("api/[controller]")]
public class BooksController : Controller
{
    [HttpGet]                           // GET /api/books
    public IActionResult Index() { }

    [HttpGet("{id}")]                   // GET /api/books/5
    public IActionResult Details(int id) { }

    [HttpPost]                          // POST /api/books
    public IActionResult Create(Book book) { }

    [HttpPut("{id}")]                   // PUT /api/books/5
    public IActionResult Update(int id, Book book) { }

    [HttpDelete("{id}")]                // DELETE /api/books/5
    public IActionResult Delete(int id) { }
}
```

### Conventional Routing (Program.cs)

```csharp
app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");
```

This maps `/Books/Details/5` → `BooksController.Details(5)`.

### Route Constraints

```csharp
[HttpGet("{id:int}")]           // only matches integer IDs
[HttpGet("{slug:regex(^[a-z-]+$)}")]  // only lowercase letters and hyphens
```

---

## Model Binding

Model binding automatically maps HTTP request data to C# parameters:

```csharp
// From query string: /Books/Search?term=clean&sort=price
public IActionResult Search(string term, string sort) { }

// From route: /Books/Details/5
public IActionResult Details(int id) { }

// From form body: POST with form data
[HttpPost]
public IActionResult Create(BookCreateViewModel model) { }

// From JSON body: POST with JSON
[HttpPost]
public IActionResult CreateJson([FromBody] Book book) { }
```

Bind from specific sources:

```csharp
public IActionResult Update(
    [FromRoute] int id,
    [FromForm] string title,
    [FromQuery] decimal? minPrice) { }
```

---

## Validation

Model validation happens automatically when you decorate properties with validation attributes:

```csharp
public class BookCreateViewModel
{
    [Required(ErrorMessage = "Title is required")]
    [StringLength(200, MinimumLength = 3)]
    public string Title { get; set; }

    [Required]
    [Range(0.01, 9999.99, ErrorMessage = "Price must be between 0.01 and 9999.99")]
    public decimal Price { get; set; }

    [EmailAddress]
    public string? ContactEmail { get; set; }

    [RegularExpression(@"^[A-Z]{2,10}$")]
    public string? Category { get; set; }
}
```

### Validation Attributes

| Attribute | Purpose |
|-----------|---------|
| `[Required]` | Non-null, non-empty |
| `[StringLength(max)]` | Maximum string length |
| `[Range(min, max)]` | Numeric range |
| `[EmailAddress]` | Valid email format |
| `[RegularExpression(pattern)]` | Must match regex |
| `[Compare("OtherProperty")]` | Two properties must match (e.g., password confirm) |
| `[Url]` | Valid URL format |

### Checking Validation in Controller

```csharp
[HttpPost]
public IActionResult Create(BookCreateViewModel model)
{
    if (!ModelState.IsValid)
    {
        // Re-show form with validation errors
        return View(model);
    }

    // Validation passed — proceed
    SaveBook(model);
    return RedirectToAction(nameof(Index));
}
```

### Displaying Validation Errors in View

```html
<form asp-action="Create" method="post">
    <div>
        <label asp-for="Title"></label>
        <input asp-for="Title" class="form-control" />
        <span asp-validation-for="Title" class="text-danger"></span>
    </div>

    <div>
        <label asp-for="Price"></label>
        <input asp-for="Price" class="form-control" />
        <span asp-validation-for="Price" class="text-danger"></span>
    </div>

    <div asp-validation-summary="All"></div>

    <button type="submit">Create</button>
</form>

@section Scripts {
    <partial name="_ValidationScriptsPartial" />
}
```

The `_ValidationScriptsPartial` includes jQuery validation for client-side validation.

---

## Tag Helpers

Tag helpers are C# classes that enhance HTML elements. They look like HTML attributes but generate server-side output:

```html
<!-- Anchor tag helper — generates /Books/Details/5 -->
<a asp-action="Details" asp-route-id="@book.Id">Details</a>

<!-- Form tag helper — generates anti-forgery token -->
<form asp-action="Create" method="post">
    <input asp-for="Title" />              <!-- binds to model property -->
    <select asp-for="AuthorId" asp-items="@ViewBag.Authors"></select>
    <span asp-validation-for="Title"></span>
</form>

<!-- Image tag helper — cache busting -->
<img src="~/images/logo.png" asp-append-version="true" />

<!-- Environment tag helper — only in development -->
<environment include="Development">
    <script src="~/js/site.js"></script>
</environment>
```

---

## Practice Checkpoint

1. **Create an MVC project** — `dotnet new mvc -n BookstoreMVC`.
2. **Build a controller** — `BooksController` with `Index`, `Details`, `Create` (GET + POST).
3. **Create views** — `Index` (list all books), `Details` (show one book), `Create` (form to add a book).
4. **Model validation** — add `[Required]` and `[Range]` to your model; verify that submitting an empty form shows validation errors.
5. **Layout** — customize `_Layout.cshtml` with your own navigation bar.
6. **TempData** — show a success message after creating a book (redirect + TempData).
7. **Tag helpers** — use `asp-action`, `asp-route-id`, and `asp-for` throughout your views.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Codographia | MVC & API course | Free | [YouTube](https://www.youtube.com/playlist?list=PLX1bW_GeBRhAjpkPCTpKXJoFGe2ZpYGUC) |
| Passionate Coders | Covers most concepts up to building an API App | Free | [YouTube](https://www.youtube.com/watch?v=u6qKcApsX4E) |
| Metigator 1 | — | Free | [YouTube](https://www.youtube.com/playlist?list=PL3ewn8T-zRWgO-GAdXjVRh-6thRog6ddg) |

---

## What Comes Next

You've built server-rendered apps with MVC. The next day covers **Web API** — building REST APIs with action results, content negotiation, and the service infrastructure (dependency injection, configuration, logging) that powers production ASP.NET Core apps.

[→ Day 3: Web API & Services](web-api-and-services.md)
