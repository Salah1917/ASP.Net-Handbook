# 12. Important Topics in .NET — Refresh Tokens

JWT authentication has one structural weakness: a token is valid until it *expires*, and because the server keeps no session state, you **can't revoke** a token mid-flight. If a long-lived access token is stolen, the attacker stays authenticated for hours. **Refresh tokens** fix this: keep access tokens **short-lived** (minutes), and issue a separate **refresh token** that can be *rotated and revoked* to silently get a new access token when the old one expires.

---

## The Problem With Long-Lived Access Tokens

- An access token in the wrong hands is a full login.
- You can't "kick" a user or force a logout (no server state to delete).
- The longer the token lives, the bigger the blast radius of a leak.

The JWT file ended with: *short-lived access tokens*. This file is that solution.

---

## The Access + Refresh Flow

```
  Client                          API
   |  1. POST /auth/login          |
   |  username + password          |
   |------------------------------>|
   |  2. issue ACCESS (15 min)     |
   |     + REFRESH (7 days)        |
   |<------------------------------|
   |  3. calls API with ACCESS     |  -> still valid
   |------------------------------>|
   |  4. ACCESS expires            |
   |  5. POST /auth/refresh        |
   |     with REFRESH token        |
   |------------------------------>|
   |  6. verifies & ROTATES:       |
   |     issues NEW access + NEW   |
   |     refresh, invalidates old  |
   |<------------------------------|
```

Two tokens, two purposes:

- **Access token** — short-lived, sent with every API call.
- **Refresh token** — long-lived, used *only* to mint new access tokens. Sent rarely.

---

## Keeping the Refresh Token Safe

Because the refresh token grants access long-term, guard it:

- **Store it as an HttpOnly cookie** where possible (protected from JavaScript/XSS).
- **Or store it server-side** in a database flagged as "used/revoked".
- **Rotate it** — every refresh issues a *new* refresh token and invalidates the old one, so a stolen refresh token can't be reused.
- **Revoke on logout / password change** — delete the stored refresh token.

---

## Storage: The `RefreshToken` Table

A minimal server-side store:

```csharp
public class RefreshToken
{
    public int Id { get; set; }
    public string Token { get; set; } = string.Empty;   // the random refresh token
    public string UserId { get; set; } = string.Empty;
    public bool IsUsed { get; set; }
    public bool IsRevoked { get; set; }
    public DateTime ExpiryDate { get; set; }
}
```

Generate a cryptographically random token — never build it from guessable data:

```csharp
var randomBytes = RandomNumberGenerator.GetBytes(64);
var refreshToken = Convert.ToBase64String(randomBytes);
```

---

## The Refresh Endpoint

On `/auth/refresh`, the server verifies the incoming refresh token is **valid, unused, unrevoked, and unexpired**, then issues new tokens and **marks the old refresh token as used**:

```csharp
[HttpPost("refresh")]
public async Task<IActionResult> Refresh(RefreshDto dto)
{
    var stored = await _db.RefreshTokens
        .FirstOrDefaultAsync(rt => rt.Token == dto.RefreshToken);

    // Invalid, reused, revoked, or expired? -> reject
    if (stored is null || stored.IsUsed || stored.IsRevoked ||
        stored.ExpiryDate < DateTime.UtcNow)
        return Unauthorized();

    var user = await _userManager.FindByIdAsync(stored.UserId!);
    if (user is null) return Unauthorized();

    // ROTATE: invalidate the old refresh token, issue a brand-new one
    stored.IsUsed = true;

    var newRefreshToken = GenerateRefreshToken(user);
    _db.RefreshTokens.Add(newRefreshToken);

    var roles = await _userManager.GetRolesAsync(user);
    var newAccessToken = _tokenService.CreateToken(user, roles);

    await _db.SaveChangesAsync();
    return Ok(new { accessToken = newAccessToken, refreshToken = newRefreshToken.Token });
}
```

Because persistence uses a real store, this pattern also enables **revocation**: delete or `IsRevoked = true` the user's refresh tokens to *force* a logout.

---

## Client Handling

On the client:

- Keep the access token in memory; send as `Authorization: Bearer <access>`.
- When the API returns **401** (access expired), call `/auth/refresh` with the refresh token.
- If refresh also fails, the session is truly over — redirect to login.

---

## Putting It Together — Common Security Rules

- Access token lifetime: **10–30 minutes**.
- Refresh token lifetime: **days to weeks** (7–30 days typical).
- **Rotate** the refresh token on every use and revoke the old one.
- **Revoke** all refresh tokens on logout and on password change.
- Store secrets (signing key) in environment/config, never in code.
- Log out demands the refresh token be one-time and enforceable — which is exactly why this separate token exists.

---

## Practice Checkpoint

1. Add a `RefreshToken` entity/table with `Token`, `UserId`, `IsUsed`, `IsRevoked`, `ExpiryDate`.
2. Generate a random refresh token with `RandomNumberGenerator`.
3. Return both an access token and refresh token from `/auth/login`.
4. Build `/auth/refresh` that validates and **rotates** the refresh token (marks old as used).
5. Set access token to 15 minutes and refresh token to 7 days.
6. Add a logout endpoint that revokes the user's refresh tokens.
7. Simulate a stolen/reused refresh token and confirm the second use is rejected.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Refresh Token | Excellent by Mohamed Elhelaly | Free | [YouTube](https://www.youtube.com/playlist?list=PL62tSREI9C-foV0zXVpW_f0JNtTD6Wv2W) |
