# 12. Important Topics in .NET — ASP.NET Core Identity

**ASP.NET Core Identity** is Microsoft's built-in authentication and authorization system. It handles everything you don't want to build yourself: user registration, password hashing, login/logout, roles, claims, and the security-sensitive cookie plumbing. For most apps that need real users — not just API tokens — Identity is the starting point.

---

## What Identity Gives You

Out of the box, Identity covers:

- **User management** — create, find, update users; unique emails/usernames.
- **Password hashing** — never store plaintext; Identity hashes with a strong algorithm.
- **Authentication cookies** — secure login/session handling.
- **Roles & authorization** — `[Authorize(Roles = "admin")]` etc.
- **Claims** — attach extra facts about a user (email, name, tenant ID).
- **External logins** — hooks for Google/Facebook/OAuth (covered more in the OAuth/SSO resource).

---

## Getting Started

```bash
dotnet add package Microsoft.AspNetCore.Identity.EntityFrameworkCore
```

Your `DbContext` switches from `DbContext` to `IdentityDbContext`:

```csharp
public class AppDbContext : IdentityDbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options)
        : base(options) { }
}
```

Register the Identity services in `Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("Default")));

builder.Services
    .AddIdentity<IdentityUser, IdentityRole>(options =>
    {
        options.Password.RequiredLength = 8;
    })
    .AddEntityFrameworkStores<AppDbContext>()
    .AddDefaultTokenProviders();

builder.Services.AddControllersWithViews();

var app = builder.Build();
app.UseAuthentication();   // order matters: authentication before authorization
app.UseAuthorization();
// ...endpoints...
app.Run();
```

`AddIdentity<TUser, TRole>` wires up the managers, stores, and cookie auth in one call.

---

## The Managers

Identity exposes three "manager" services you inject to work with users:

| Manager | Purpose |
|---------|---------|
| `UserManager<TUser>` | Create/find users, manage passwords, roles, claims |
| `SignInManager<TUser>` | Handle login/logout (cookies) |
| `RoleManager<TRole>` | Create roles, assign role permissions |

### Registering a user

```csharp
public class AccountController : Controller
{
    private readonly UserManager<IdentityUser> _userManager;
    private readonly SignInManager<IdentityUser> _signInManager;

    public AccountController(
        UserManager<IdentityUser> userManager,
        SignInManager<IdentityUser> signInManager)
    {
        _userManager = userManager;
        _signInManager = signInManager;
    }

    [HttpPost]
    public async Task<IActionResult> Register(string email, string password)
    {
        var user = new IdentityUser { UserName = email, Email = email };
        var result = await _userManager.CreateAsync(user, password);

        if (result.Succeeded)
        {
            await _userManager.AddToRoleAsync(user, "Customer");
            await _signInManager.SignInAsync(user, isPersistent: false);
            return RedirectToAction("Index", "Home");
        }

        foreach (var error in result.Errors)
            ModelState.AddModelError(string.Empty, error.Description);

        return View();
    }
}
```

`CreateAsync(user, password)` hashes the password for you — you never touch plaintext.

### Logging in and out

```csharp
public async Task<IActionResult> Login(string email, string password)
{
    var result = await _signInManager.PasswordSignInAsync(
        email, password, isPersistent: true, lockoutOnFailure: false);

    if (result.Succeeded)
        return RedirectToAction("Index", "Home");

    ModelState.AddModelError(string.Empty, "Invalid login attempt.");
    return View();
}

public async Task<IActionResult> Logout()
{
    await _signInManager.SignOutAsync();
    return RedirectToAction("Index", "Home");
}
```

---

## Roles and Authorization

Create roles at startup and assign users:

```csharp
// Program-scoped: ensure roles exist
var roleManager = app.Services.GetRequiredService<RoleManager<IdentityRole>>();
string[] roles = { "Admin", "Customer" };
foreach (var role in roles)
    if (!await roleManager.RoleExistsAsync(role))
        await roleManager.CreateAsync(new IdentityRole(role));
```

Then protect actions:

```csharp
[Authorize]                                // any logged-in user
public IActionResult Cart() => View();

[Authorize(Roles = "Admin")]               // only admins
public IActionResult Manage() => View();
```

---

## Customizing the User

For real apps, `IdentityUser` is rarely enough — add your own fields with a custom user class:

```csharp
public class ApplicationUser : IdentityUser
{
    public string FullName { get; set; } = string.Empty;
    public DateTime CreatedOn { get; set; }
}
```

```csharp
// Generator: the UserManager resolves the custom type
builder.Services
    .AddIdentity<ApplicationUser, IdentityRole>()
    .AddEntityFrameworkStores<AppDbContext>();
```

---

## Identity vs JWT — Which One?

- **Identity** issues **cookie-based** authentication — perfect for MVC apps that serve HTML pages in the browser.
- **JWT** (see its own file) is for **stateless API authentication** — mobile apps, SPAs, and services that call your API.

They're not either/or. Many production apps use **Identity for user/role management** and add **JWT for the API layer** on top.

---

## Practice Checkpoint

1. Add the Identity packages and swap `AppDbContext` to inherit from `IdentityDbContext`.
2. Register Identity with `AddEntityFrameworkStores<AppDbContext>()` and `AddDefaultTokenProviders()`.
3. Create a custom `ApplicationUser` with a `FullName` property.
4. Build a register action using `UserManager.CreateAsync` and a login action using `SignInManager`.
5. Create `Admin` and `Customer` roles at startup.
6. Protect a controller action with `[Authorize(Roles = "Admin")]` and verify access control.
7. Run a migration and confirm the Identity tables are created in your database.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Identity 1 | A good course to start with | Free | [YouTube](https://www.youtube.com/watch?v=tXUtSGvHMeg&ab_channel=FullstackDev) |
| Identity 2 | Applies ideas like OAuth, SSO and more | Free | [YouTube](https://www.youtube.com/playlist?list=PLOeFnOV9YBa4yaz-uIi5T4ZW3QQGHJQXi) |
| Identity 3 | Official docs — everything else you need | Free | [Microsoft Docs](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/identity) |
