# 18. SignalR

HTTP is request/response — the browser asks, the server answers, and *that's it*. But chat messages, live dashboards, notifications, and stock tickers need the server to **push** data to the client the moment something happens, without the client asking. **SignalR** is ASP.NET Core's library for exactly that: real-time, server-to-client communication, with the transport details handled for you.

---

## Real-Time Web, Explained

The problem: HTTP is one-way (client → server). Real-time apps need the reverse (server → client). The options:

| Approach | How It Feels | Verdict |
|----------|--------------|---------|
| **Polling** | Client asks every few seconds | Works, wasteful, laggy |
| **Long polling** | Client holds the request open until there's data | Better, still awkward |
| **WebSockets** | A persistent two-way connection | The real solution |
| **Server-Sent Events** | One-way server→client stream | Good for pure pushes |

**SignalR** abstracts all of this: it uses **WebSockets** when available and automatically **falls back** to long polling / SSE when they're not. You write one API; SignalR picks the best transport per client.

---

## The Mental Model: Hubs

The centerpiece of SignalR is the **Hub** — a class that acts as a *conference call* between server and connected clients.

```
      Browser A ──┐
                  ├──▶ [ Hub ] ── server pushes ──▶ Browser A, B, C
      Browser B ──┤
      Browser C ──┘
```

- Clients **call methods on the hub** (client → server).
- The hub **calls methods on clients** (server → client).
- The hub can target **one client, a group, or everyone**.

---

## Your First Hub

```csharp
// Hubs/ChatHub.cs
using Microsoft.AspNetCore.SignalR;

public class ChatHub : Hub
{
    public async Task SendMessage(string user, string message)
    {
        // Called BY a client. Broadcasts TO everyone.
        await Clients.All.SendAsync("ReceiveMessage", user, message);
    }
}
```

Register and map the hub in `Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSignalR();

var app = builder.Build();
app.MapHub<ChatHub>("/chatHub");
app.Run();
```

That's a working chat endpoint. Any connected client can now call `SendMessage`, and every client receives `ReceiveMessage`.

---

## The JS Client Side

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/microsoft-signalr/8.0.0/signalr.min.js"></script>
<script>
    const connection = new signalR.HubConnectionBuilder()
        .withUrl("/chatHub")
        .build();

    // What to do when the server pushes "ReceiveMessage"
    connection.on("ReceiveMessage", (user, message) => {
        console.log(`${user}: ${message}`);
    });

    // Connect, then start sending
    connection.start().then(() => {
        connection.invoke("SendMessage", "Alice", "Hello everyone!");
    });
</script>
```

Name symmetry is the contract: the client's `invoke("SendMessage", ...)` calls the server's `SendMessage` method; the server's `Clients.All.SendAsync("ReceiveMessage", ...)` triggers the client's `connection.on("ReceiveMessage", ...)`.

---

## Targeting: Everyone, a Group, or One Client

The hub decides who receives a push:

| API | Sends To |
|-----|----------|
| `Clients.All` | Every connected client |
| `Clients.Client(connectionId)` | One specific client |
| `Clients.Group(groupName)` | Clients in a named group |
| `Clients.Others` | Everyone except the caller |
| `Clients.Caller` | Only the caller |

### Groups — the key to rooms

```csharp
public class ChatHub : Hub
{
    public async Task JoinRoom(string room)
    {
        await Groups.AddToGroupAsync(Context.ConnectionId, room);
        await Clients.Group(room).SendAsync("ReceiveMessage", "System", $"{Context.ConnectionId} joined {room}");
    }

    public async Task SendToRoom(string room, string message)
    {
        await Clients.Group(room).SendAsync("ReceiveMessage", Context.ConnectionId, message);
    }
}
```

Groups power chat rooms, live dashboards per user, and notification channels. Each connection has a unique `Context.ConnectionId` you use to target it.

---

## Calling SignalR from Outside a Hub

Controllers and services often need to push updates — e.g. notify the dashboard when an order is placed. Inject `IHubContext<ChatHub>` — *no connection needed*:

```csharp
public class OrderService
{
    private readonly IHubContext<DashboardHub> _hub;

    public OrderService(IHubContext<DashboardHub> hub) => _hub = hub;

    public async Task PlaceOrderAsync(Order order)
    {
        // ... persist order ...

        // Push to every connected dashboard client
        await _hub.Clients.All.SendAsync("OrderPlaced", order.Id, order.Total);
    }
}
```

This is the pattern for **live dashboards** and **notifications**: business logic does its work, then fires a SignalR push.

---

## The Practical Apps from the Roadmap

The roadmap's Milan Jovanović resources build three real apps — the same three you should build:

1. **Chat App** — a room-based chat with `JoinRoom` / `SendToRoom` (groups).
2. **Live Dashboard / Notifications** — an admin screen that updates in real time when orders are created (via `IHubContext`).
3. **Stock Ticker** — server periodically sends price updates to all connected clients (`Clients.All.SendAsync` on a timer).

All three use only the patterns above — hub methods, groups, `IHubContext`. The difference is which *trigger* fires the push: a user message, a business event, or a timer.

---

## Scaling (The Honest Caveat)

SignalR works perfectly in **one server**. But when you scale to **multiple servers** (load-balanced), a push from server A must reach clients connected to server B — and the default in-memory state can't do that. Production SignalR uses a **backplane** (Redis, Azure SignalR Service) to coordinate servers. That's a deployment concern — you'll get there with Docker/Kubernetes (Topics 17 and 25). For now, master the single-server flow.

---

## Practice Checkpoint

1. **Add SignalR** — `builder.Services.AddSignalR()`, map a `/chatHub` endpoint.
2. **Build a chat hub** — `SendMessage` broadcasting to `Clients.All`.
3. **Connect a client** — the JS snippet above; verify messages in the browser console.
4. **Add rooms** — `JoinRoom` + `SendToRoom` using groups.
5. **Push from a service** — inject `IHubContext` into an `OrderService` and push `OrderPlaced` to all dashboard clients.
6. **Build the three apps** — a chat app, a live order dashboard, and a stock-ticker that pushes on a timer.
7. **Targeting** — experiment with `Clients.Client`, `Clients.Group`, and `Clients.Others`; note when each is right.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Raw Coding | From zero — explains every detail | Free | [YouTube](https://www.youtube.com/playlist?list=PLOeFnOV9YBa7nzzuXnThdfsyY06AuCP5V) |
| Milan Jovanović 1 | Practical apps — Chat App, Stock Market, etc. | Free | [YouTube](https://www.youtube.com/watch?v=Oiepl-LLfIs) |
| Milan Jovanović 2 | Practical apps — Chat App, Stock Market, etc. | Free | [YouTube](https://www.youtube.com/watch?v=DTfqqe7NgMQ) |
| Milan Jovanović 3 | Practical apps — Chat App, Stock Market, etc. | Free | [YouTube](https://www.youtube.com/watch?v=A7eO2QpTqoE) |
| Ahmed Mohamady | Same ideas in Arabic | Free | [Udemy](https://www.udemy.com/course/realtime-application-with-signalr-arabic/) |

---

## What Comes Next

Your app is real-time and containerized — but it still runs on your own hardware. Production apps run in the cloud: **Azure, AWS, or GCP** — deploying, scaling, and managing .NET apps on managed infrastructure.

[→ 19. Cloud: Azure / AWS / GCP](../19-cloud.md)