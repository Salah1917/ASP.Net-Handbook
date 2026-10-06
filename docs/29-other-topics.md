# 29. Other Topics

The last topic covers the three practical skills that round out the toolkit and appear in almost every job posting: **integration testing** (testing the app *for real* — real database, real pipeline), and the **CI/CD pipelines** that run it all automatically — **GitHub Actions** and **Jenkins**. Together they close the loop: everything you've built, tested, containerized, and deployed (Topics 00–28) now ships on every commit.

---

## Integration Testing

Unit tests (Topic 09) mock the outside world — fast and focused, but they can't catch a broken connection string, a missing migration, or middleware misconfiguration. **Integration tests** spin up the *real thing* — the actual HTTP pipeline, the real database — and assert on what a real client sees.

| | Unit Test | Integration Test |
|--|-----------|------------------|
| Scope | One class, mocked dependencies | The whole app (or a vertical slice of it) |
| Speed | Milliseconds | Seconds |
| Catches | Logic bugs | Wiring bugs: DI, config, mapping, SQL |
| Runs on | Every commit | Every commit (but slower) |

**The standard tool: `WebApplicationFactory`** — it boots your `Program.cs` in-memory and hands you an `HttpClient`:

```csharp
// dotnet add package Microsoft.AspNetCore.Mvc.Testing
public class OrdersApiTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;

    public OrdersApiTests(WebApplicationFactory<Program> factory)
        => _client = factory.CreateClient();   // the app, booted for real

    [Fact]
    public async Task GetOrder_ReturnsOk_WhenExists()
    {
        var response = await _client.GetAsync("/orders/1");

        response.EnsureSuccessStatusCode();
        var order = await response.Content.ReadFromJsonAsync<OrderDto>();
        Assert.Equal(1, order.Id);
    }
}
```

**The two strategies for the database:**

1. **Testcontainers** (recommended) — the test starts a real PostgreSQL/SQL Server *inside a Docker container* (Topic 17), runs against it, disposes it. Fully isolated, production-faithful.
2. **A dedicated test database** — a separate database wiped before each run. Simpler, less isolated.

**The payoff** — and why it pairs with CI: an integration suite that boots the real app and verifies a real database makes "it works on my machine" verifiable *by the machine that's about to deploy it*. That's the bridge into the next section.

---

## GitHub Actions (CI/CD)

**CI/CD** = **Continuous Integration** (every push: build + test automatically) and **Continuous Delivery/Deployment** (a green pipeline can ship to production). The payoff: broken code is caught in minutes, not at release time.

**GitHub Actions** is GitHub's built-in CI/CD — a workflow file lives *in your repo* and runs on your events:

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build-test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4                      # get the code
      - uses: actions/setup-dotnet@v4                  # .NET SDK
        with:
          dotnet-version: '8.0.x'
      - run: dotnet restore
      - run: dotnet build --no-restore                 # compile
      - run: dotnet test --no-build                    # unit + integration tests (Testcontainers works here)
      - run: dotnet publish -c Release -o publish      # ready for deploy
```

Add a deploy job (push the Topic 17 image to a registry, `kubectl apply` your Topic 25 manifests, or App Service deploy from Topic 19) and you have **CD**. The complete mental model:

```
push / PR ──▶ build ──▶ test ──▶ publish ──▶ deploy (staging) ──▶ (manual gate) ──▶ prod
             └──────────── CI ────────────┘  └────────────── CD ──────────────┘
```

Every concept you learned now *composes*: unit + integration tests gate the build, Docker builds the image, Kubernetes runs it, Terraform provisions under it — the pipeline is where the whole handbook becomes one automated machine.

---

## Jenkins

**Jenkins** is the older, **self-hosted** CI/CD server — you run it yourself (often as a container), which means: any language, any infrastructure, any plugin — total control, and full responsibility for hosting, upgrading, and securing it.

A Jenkinsfile (pipeline as code, committed next to your app):

```groovy
pipeline {
    agent any
    stages {
        stage('Build')  { steps { sh 'dotnet build' } }
        stage('Test')   { steps { sh 'dotnet test' } }
        stage('Deploy') { steps { sh './deploy.sh' } }
    }
}
```

The shape is deliberately the same as Actions — *build → test → deploy* — different runtime, different config language.

---

## GitHub Actions vs Jenkins — Choosing

| | GitHub Actions | Jenkins |
|--|----------------|---------|
| Hosting | Managed by GitHub | You host it |
| Setup | A YAML file in the repo | Install, configure, maintain a server |
| Cost | Free minutes on public repos | Free software, you pay for the server |
| Power | Broad ecosystem of marketplace actions | Plugin ecosystem, nearly limitless customization |
| Best when | Your code is on GitHub (default for most teams) | You need self-hosted control, legacy systems, or air-gapped networks |

**The pragmatic take:** start with **GitHub Actions** — zero infrastructure, fastest time-to-value, and the skill most job postings mean by "CI/CD." Learn **Jenkins** as the *other major one* — conceptually they're the same pipeline, and you'll recognize it the moment you see it.

---

## Practice Checkpoint

1. **Boot your API in a test** — add `Microsoft.AspNetCore.Mvc.Testing`; one happy-path `WebApplicationFactory` test.
2. **A real database** — run one integration test against Testcontainers (docker-compose from Topic 17 proves its worth again).
3. **Catch a real bug** — deliberately break something only the pipeline would catch (a config value); watch the test fail.
4. **First workflow** — create `.github/workflows/ci.yml`; push; watch the build + test run on GitHub.
5. **Red → green** — push a failing test, see CI go red; fix it, see it go green.
6. **Add deploy** — extend the workflow to publish the app (or the Docker image) after tests pass.
7. **Jenkins reconnaissance** — run Jenkins as a container; convert your `.yml` pipeline into a `Jenkinsfile` with the same stages.
8. **The judgment** — write 3 sentences: which CI/CD you'd pick for your project and why.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Topic | Source | Notes | Cost | Link |
|-------|--------|-------|------|------|
| Integration Testing | Integration Testing | The best course for integration testing with ASP.NET | Paid | [Udemy](https://www.udemy.com/course/aspnetcore-integration-testing-with-cicd-githubactions-azurewebapp/) |
| GitHub Actions | GitHub Actions | Excellent, by Ahmed Elfakharany | Free | [YouTube](https://www.youtube.com/watch?v=7gJFHjXscr8) |
| Jenkins | Jenkins | Excellent & well-organized, by Mustafa Magdy | Free | [YouTube](https://youtu.be/CdMjaoeZ5EY) |

---

## What Comes Next

This was the last numbered topic — you've walked the entire path: **Git → C# → OOP → SOLID → SQL → LINQ → EF Core → Dapper → Testing → ASP.NET Core → patterns → architectures → Docker → SignalR → cloud → DDD → TDD → databases → API styles → brokers → Kubernetes → Terraform → microservices → search → CI/CD.**

The roadmap's closing advice: *you can rely on this reference for anything you want to learn across the ASP.NET Core track* — come back to it whenever you need it. And two things to keep going:

- **Official docs** — Microsoft's ASP.NET Core documentation is genuinely excellent, and Microsoft Learn has filtered ASP.NET training paths — bookmark them.
- **Keep building** — the topics stick only through projects that stretch them. When something's unclear, revisit its file here, read the docs, and *build it*.

The path doesn't end — the map just stops handing you stops.

[→ Back to the Roadmap](../../ASP.NET%20Roadmap.md)