# 17. Docker

Your code works on your machine. The production server is a different OS, with different versions, and — surprise — it doesn't run. **Docker** solves this by packaging your application *and everything it needs* into a **container**: a standard, portable unit that runs identically anywhere Docker runs. For a .NET developer, Docker is how you ship — locally, in CI, and to the cloud.

---

## The Mental Model

Three concepts you build on:

| Concept | What It Is | Analogy |
|---------|-----------|---------|
| **Image** | A read-only template (code + runtime + dependencies) | A class / a recipe |
| **Container** | A running instance of an image | An object / a baked cake |
| **Registry** | A place to store and share images | GitHub for images (Docker Hub) |

You **build** an image from a Dockerfile, **run** it as containers, and **push/pull** images from a registry.

```
Dockerfile ──build──▶ Image ──run──▶ Container
                        │
                        └──push──▶ Registry ──pull──▶ (another machine)
```

---

## Why Containers Matter for Your App

- **Identical everywhere** — the image includes the .NET runtime, so no "works on my machine".
- **Isolation** — your app and its database run side by side without stepping on each other.
- **Reproducible deployments** — the same image in dev, staging, and production.
- **Scale** — run 1 or 100 containers of the same image (you'll see this again with Kubernetes, Topic 25).

---

## Your First Dockerfile

A Dockerfile is a recipe for building an image. The classic .NET pattern is a **multi-stage build**: one stage compiles, another runs — the final image stays small.

```dockerfile
# Stage 1: build
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

COPY ["MyApp/MyApp.csproj", "MyApp/"]
RUN dotnet restore "MyApp/MyApp.csproj"

COPY . .
WORKDIR "/src/MyApp"
RUN dotnet publish -c Release -o /app/publish

# Stage 2: run (tiny image — SDK not included)
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
WORKDIR /app
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "MyApp.dll"]
```

Key lines:
- `FROM ... sdk:8.0` — the build stage: the full SDK for compiling.
- `FROM ... aspnet:8.0` — the runtime stage: the smaller ASP.NET Core runtime only.
- `COPY --from=build` — moves the published output into the final image.
- `ENTRYPOINT ["dotnet", "MyApp.dll"]` — the command that starts the app.

The shell `dotnet` commands mirror what you run locally: `restore`, `publish` — Docker just does them in an isolated environment.

---

## Building and Running

```bash
# Build the image (the '.' is the build context = this folder)
docker build -t myapp .

# Run a container from the image
# -d: detached, -p 5000:8080: map host port 5000 -> container port 8080
docker run -d -p 5000:8080 --name myapp-instance myapp

# See what's running
docker ps

# See logs
docker logs myapp-instance

# Stop/remove
docker stop myapp-instance
docker rm myapp-instance
```

Your app is now reachable at `http://localhost:5000` — running inside a container, exactly as it would in production.

> **Port mapping:** inside the container, ASP.NET Core listens on its own port (8080 here). `-p 5000:8080` forwards your machine's port 5000 to the container's port 8080. The container is isolated — nothing reaches your app without an explicit mapping.

---

## docker-compose — Multi-Container Apps

Real apps aren't one container. Your API needs a database, maybe Redis, maybe a message broker. **docker-compose** defines the whole stack in one file and starts it with one command:

```yaml
# docker-compose.yml
services:
  api:
    build: .
    ports:
      - "5000:8080"
    environment:
      - ConnectionStrings__Default=Server=db;Database=BookstoreDb;User Id=sa;Password=Your_password123;TrustServerCertificate=True
    depends_on:
      - db

  db:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      - ACCEPT_EULA=Y
      - MSSQL_SA_PASSWORD=Your_password123
    ports:
      - "1433:1433"
```

```bash
# Start the whole stack
docker-compose up -d

# Stop everything
docker-compose down
```

Notice the connection string: `Server=db` — inside the compose network, the database is reachable by its **service name** (`db`), not `localhost`. That's a common source of confusion for newcomers: *inside* the containers, the host is the container network.

---

## The .NET Developer's Docker Workflow

1. **Dockerize the app** — add the multi-stage Dockerfile above.
2. **Compose the stack** — API + SQL Server (or PostgreSQL) in `docker-compose.yml`.
3. **Run everything locally with one command** — `docker-compose up -d`.
4. **Develop the same as production** — your `localhost:5000` now behaves like the real deployment.
5. **Push the image** — `docker tag myapp yourname/myapp:latest` + `docker push yourname/myapp`.
6. **Deploy** — on a server: `docker pull yourname/myapp` and `docker run` (or use a host that does this automatically — Azure, Railway, Render, etc.).

---

## Practice Checkpoint

1. **Install** — install Docker Desktop and run `docker --version`.
2. **Pull and run** — `docker run -d -p 8080:80 nginx` and open `http://localhost:8080`; then `docker stop` it.
3. **Dockerfile** — add the multi-stage Dockerfile to your Topic 11 API project.
4. **Build** — `docker build -t bookstore .` and fix any build errors.
5. **Run** — `docker run -d -p 5000:8080 bookstore` and hit your API.
6. **Compose** — write a `docker-compose.yml` with your API + PostgreSQL/SQL Server; run `docker-compose up -d`.
7. **Networking** — confirm the API reaches the DB by its service name, not `localhost`.
8. **Push** — create a Docker Hub account, tag your image, and `docker push` it.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Julio Casal | The best course to start with as a .NET developer | Free | [YouTube](https://www.youtube.com/watch?v=cWMztQwIQNs) |
| Codographia | Covers Docker in depth — great if you want to understand it fully | Free | [YouTube](https://www.youtube.com/playlist?list=PLX1bW_GeBRhDkTf_jbdvBbkHs2LCWVeXZ) |

---

## What Comes Next

Containers make your app portable. But when you have many containers — dozens of services that must restart, scale, and talk to each other — running them by hand breaks down. That orchestration problem is **Kubernetes** (Topic 25). First, though, comes real-time communication: **SignalR** — pushing updates from server to browser.

[→ 18. SignalR](../18-signalr.md)