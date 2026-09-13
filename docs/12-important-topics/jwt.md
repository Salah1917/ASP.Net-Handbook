# 12. Important Topics in .NET — JWT

**JWT (JSON Web Token)** is the standard way to authenticate **stateless APIs**. Instead of holding session state on the server (like cookies), the server hands the client a signed token that *proves who they are*. The client sends it with every request; the server simply verifies the signature — no session lookup, no server-side state. That makes JWT ideal for Web APIs, mobile apps, and SPAs.

---

## What a JWT Looks Like

A JWT is three base64-encoded parts separated by dots:

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxIiwibmFtZSI6ImFkbWluIn0.7R8q...
```

1. **Header** — the algorithm (e.g. `HS256`).
2. **Payload** — the **claims** (facts about the user: subject, name, role, expiry).
3. **Signature** — proves the token wasn't tampered with.

The payload is only *base64-encoded*, not encrypted — anyone can read it. That's why you **never put secrets in a JWT**, only non-sensitive identity data. Security comes from the signature.

---

## The JWT Flow

```
  Client                        API
    |  1. POST /api/auth/login    |
    |  username + password        |
    |---------------------------->|
    |  2. validates, creates JWT  |
    |  3. Bearer <token>          |
    |<----------------------------|
    |  4. GET /api/books          |
    |  Authorization: Bearer <tok>|
    |---------------------------->|
    |  5. verifies signature      |
    |  (no session lookup!)       |
```

The server never stores the user's session — it only verifies the token's signature on each request. This is what "stateless" means.

---

## Adding JWT to ASP.NET Core

```bash
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
```

### 1. Configure the issuer signing key

In `appsettings.json` (use a real, secret, strong key in production — never commit it):

```json
{
  "Jwt": {
    "Key": "a-very-long-and-secret-signing-key-here-that-is-at-least-32-characters",
    "Issuer": "MyStore.Api",
    "Audience": "MyStore.Client",
    "ExpireMinutes": 60
  }
}
```

### 2. Register JWT authentication

```csharp
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.Tokens;
using System.Text;

var builder = WebApplication.CreateBuilder(args);
var jwt = builder.Configuration.GetSection("Jwt");

builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidIssuer = jwt["Issuer"],
            ValidateAudience = true,
            ValidAudience = jwt["Audience"],
            ValidateIssuerSigningKey = true,
            IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(jwt["Key"]!)),
            ValidateLifetime = true,
        };
    });

builder.Services.AddAuthorization();

var app = builder.Build();
app.UseAuthentication();   // before UseAuthorization
app.UseAuthorization();
// ...endpoints...
app.Run();
```

---

## Generating a Token at Login

Use `System.IdentityModel.Tokens.Jwt` (bundled with the `Microsoft.IdentityModel.Tokens` package) to build and sign a token with claims:

```csharp
using System.IdentityModel.Tokens.Jwt;
using System.Security.Claims;
using Microsoft.IdentityModel.Tokens;
using System.Text;

public class TokenService
{
    private readonly IConfiguration _config;

    public TokenService(IConfiguration config) => _config = config;

    public string CreateToken(ApplicationUser user, IList<string> roles)
    {
        var claims = new List<Claim>
        {
            new(JwtRegisteredClaimNames.Sub, user.Id),
            new(JwtRegisteredClaimNames.Email, user.Email!),
            new(ClaimTypes.NameIdentifier, user.Id),
        };

        claims.AddRange(roles.Select(r => new Claim(ClaimTypes.Role, r)));

        var key = new SymmetricSecurityKey(
            Encoding.UTF8.GetBytes(_config["Jwt:Key"]!));
        var creds = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);

        var token = new JwtSecurityToken(
            issuer: _config["Jwt:Issuer"],
            audience: _config["Jwt:Audience"],
            claims: claims,
            expires: DateTime.UtcNow.AddMinutes(
                double.Parse(_config["Jwt:ExpireMinutes"]!)),
            signingCredentials: creds);

        return new JwtSecurityTokenHandler().WriteToken(token);
    }
}
```

The roles become *claim values* in the token, so authorization can read them later.

---

## Login Endpoint

```csharp
[ApiController]
[Route("api/auth")]
public class AuthController : ControllerBase
{
    private readonly UserManager<ApplicationUser> _userManager;
    private readonly TokenService _tokenService;

    public AuthController(UserManager<ApplicationUser> userManager, TokenService tokenService)
    {
        _userManager = userManager;
        _tokenService = tokenService;
    }

    [HttpPost("login")]
    public async Task<IActionResult> Login(LoginDto dto)
    {
        var user = await _userManager.FindByEmailAsync(dto.Email);
        if (user is null || !await _userManager.CheckPasswordAsync(user, dto.Password))
            return Unauthorized();

        var roles = await _userManager.GetRolesAsync(user);
        var token = _tokenService.CreateToken(user, roles);

        return Ok(new { token, expiresIn = 3600 });
    }
}
```

---

## Protecting Endpoints and Using Claims

Now protect controllers with the same `[Authorize]` you know from Identity — but backed by the JWT:

```csharp
[Authorize]
public class BooksController : ControllerBase { }

[Authorize(Roles = "admin")]
public class AdminController : ControllerBase { }
```

Inside a request, **claims become the user's identity** — read them from `User`:

```csharp
[Authorize]
[HttpGet("me")]
public IActionResult Me()
{
    var userId = User.FindFirstValue(ClaimTypes.NameIdentifier);
    var email  = User.FindFirstValue(ClaimTypes.Email);
    return Ok(new { userId, email });
}
```

---

## The Elephant in the Room — Short-Lived Tokens

The biggest JWT weakness: a token is valid until it expires, and you can't easily "revoke" it server-side (no state!). The industry answer is **short-lived access tokens + refresh tokens** — see the Refresh Tokens file. A stolen access token matters little if it expires in 15 minutes.

---

## Practice Checkpoint

1. Add the `JwtBearer` package and configure an `Issuer`, `Audience`, and strong `Key`.
2. Register `AddAuthentication().AddJwtBearer()` with full validation parameters.
3. Build a `TokenService` that creates a signed token with user + role claims.
4. Create a `/api/auth/login` endpoint that validates password and returns a token.
5. Protect an endpoint with `[Authorize]` and verify an unauthenticated request gets `401`.
6. Protect an endpoint with `[Authorize(Roles = "admin")]` and test with/without an admin role claim.
7. Read a claim from `User` inside an endpoint and confirm it matches the token's payload.
8. Decode your JWT at jwt.io to inspect its header, payload, and signature.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| JWT | Excellent course by Mohamed Elhelaly (uses .NET 6; concepts still apply) | Free | [YouTube](https://www.youtube.com/playlist?list=PL62tSREI9C-eYNE1Pyw0yv1tETs5V8WGd) |
