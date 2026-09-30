# 23. Web API Architectural Styles

Since Topic 10 you've built APIs one way: **REST** — JSON over HTTP, resources + verbs. But REST is *one* style, not the only one. Real systems use several: **GraphQL** (client picks the exact data), **gRPC** (fast binary contracts between services), and **SOAP** (the legacy heavyweight still running in banks and enterprises). Knowing these four and *when to pick each* is a senior-level signal.

---

## The Four Styles at a Glance

| Style | Transport | Shape | Strengths | Weaknesses |
|-------|-----------|-------|-----------|------------|
| **REST** | HTTP/JSON | Resources + verbs | Simple, cacheable, universal browser support | Over/under-fetching; multiple round-trips |
| **GraphQL** | HTTP/JSON | One endpoint, client-shaped queries | Client asks for exactly what it needs | Caching harder; server complexity |
| **gRPC** | HTTP/2, binary (Protobuf) | Contract-first, strongly typed | Fast, tiny payloads, streaming | Not browser-native; tooling overhead |
| **SOAP** | HTTP/XML (often) | XML envelope contract | Strict contracts, standards, security | Heavy, verbose, legacy |

---

## GraphQL — The Client-Shaped Query

**The problem it solves:** REST returns fixed shapes. A mobile app wanting just `title` from a book gets the *whole* book document instead — and a screen listing books + authors needs *two* REST calls (over-fetching and round-trips). GraphQL lets the client ask for **exactly** the fields it wants, in **one** request.

```
POST /graphql    {"query": "{ book(id: 1) { title price } }"}

→ { "data": { "book": { "title": "Clean Architecture", "price": 39.99 } } }
```

**The core concepts:**

- **Schema** — the type system (`Book` has `title: String`, `price: Float`, `author: Author`).
- **Query** — how clients *read* (`book(id:)`, `books(byTag:)`).
- **Mutation** — how clients *write* (`addBook(...)`, `deleteBook(id:)`).
- **Resolver** — the server function that fetches each field. This is where your EF Core/Dapper code lives.
- **One endpoint** — typically `/graphql`, all operations go through it.

**In .NET** you'd use the **Hot Chocolate** library:

```csharp
[QueryType]
public class BookQueries
{
    [UsePaging]  // paging, filtering, sorting come from the library
    public IQueryable<Book> GetBooks(BookstoreContext db) => db.Books;
}
```

```csharp
builder.Services.AddGraphQLServer().AddQueryType<BookQueries>().AddFiltering().AddSorting();
app.MapGraphQL();
```

**When to choose GraphQL:** diverse clients (web + mobile) with very different data needs; dashboards needing selective fields; and when round-trip reduction matters more than cache simplicity. **When not to:** simple CRUD where REST's fixed shapes are fine — GraphQL's flexibility costs real server complexity.

---

## gRPC — The Fast Service-to-Service Protocol

**The problem it solves:** JSON is human-readable but *slow to parse and fat* — miserable between backend services making millions of calls. gRPC uses **HTTP/2 + Protobuf** (a compact binary format): smaller payloads, faster serialization, and built-in streaming.

**The contract-first idea:** you define the API in a `.proto` file — it's *binary* typed, not JSON-shaped:

```protobuf
// Books.proto
syntax = "proto3";

service BookService {
  rpc GetBook (BookRequest) returns (BookReply);
}

message BookRequest { int32 id = 1; }
message BookReply   { string title = 1; double price = 2; }
```

**The key word: `service`.** gRPC isn't a resource/verb style — it's a set of *procedures*: `GetBook`, `CreateOrder`, `StreamPrices`. The build tooling generates strongly typed client + server C# classes from the `.proto` — the client calls server methods like local methods.

```csharp
// Generated client — call it like a local method
var reply = await client.GetBookAsync(new BookRequest { Id = 1 });
Console.WriteLine(reply.Title);
```

**What makes gRPC special:**
- **Binary & tiny** — payloads often a fraction of JSON's size.
- **Streaming built in** — unary, server-streaming, client-streaming, and bidirectional, all first-class.
- **Single connection** — multiplexes many calls over one HTTP/2 connection (Topic 18's WebSocket ideas, but for RPC).

**The honest caveat:** gRPC is *not* browser-native — browsers speak it awkwardly without a proxy (gRPC-Web). Its natural home is **backend ↔ backend**: microservices talking to each other (you'll meet it again in Topic 27). The roadmap flags the crash course as basic — the professional depth comes with microservices.

---

## SOAP — The Enterprise Legacy Standard

**The problem it solves (historically):** before REST was standardized, SOAP set the standard for *strict, enforceable contracts* — XML envelopes with formal `WSDL` descriptions and enterprise-grade security extensions (WS-Security). It's still everywhere in banking, insurance, and government integrations.

```
POST /BookService
<soap:Envelope ...>
  <soap:Body>
    <GetBook><id>1</id></GetBook>
  </soap:Body>
</soap:Envelope>
```

**What defines it:**
- **XML envelopes** — request/response wrapped in structured envelopes.
- **WSDL** — the machine-readable contract of every operation and type.
- **Strict standards** — WS-* specifications for security, transactions, reliability.

**The honest take:** you'll rarely *build* new SOAP services — it's heavy XML, awkward with modern tools, and REST/gRPC replaced it for new work. But you *will* meet SOAP in the field: legacy systems expose only SOAP, and .NET can consume them via `svcutil`/`dotnet-svcutil` generated clients just fine. Know it well enough to **consume** it — don't volunteer to build it.

---

## Choosing the Right Style for the Job

| Scenario | Pick |
|----------|------|
| Public web/mobile API, standard CRUD | **REST** (Topic 10) — simple, cacheable, universal |
| Diverse clients needing custom shapes in few requests | **GraphQL** |
| High-performance backend ↔ backend calls | **gRPC** |
| Legacy/enterprise integrations (banks, government) | **SOAP** — consume it; rarely build it |
| Event streaming between services | gRPC (streaming) over message brokers (Topic 24) |

**The senior answer is "and," not "or":** a single modern system legitimately runs REST for public clients, gRPC between microservices, SOAP clients to a bank — and GraphQL for an internal dashboard. Knowing when a style is *wrong for the job* is more valuable than knowing one style perfectly.

---

## Practice Checkpoint

1. **GraphQL** — add Hot Chocolate to a project; serve the same `Book` entity with a query, filtering, and paging; run one query that fetches only `title` and `price`.
2. **Compare round-trips** — for a "book + author + reviews" screen, count REST requests vs one GraphQL query in the real world; write the difference down.
3. **gRPC** — create a service project, write a `.proto` with `GetBook`, generate the client, and call it from a test console app.
4. **Measure** — compare the JSON vs Protobuf payload for the same book object (you can log byte sizes).
5. **SOAP reconnaissance** — find a public SOAP service (some government/bank endpoints still publish WSDL) and generate a C# client for it — consume, don't build.
6. **The decision table** — for your own app, write one sentence per style: when you'd add it, and when you'd refuse.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Style | Source | Notes | Cost | Link |
|-------|--------|-------|------|------|
| GraphQL | GraphQL First | Beginner course | Free | [YouTube](https://www.youtube.com/playlist?list=PLZmfj7vJb0aGyyDkr68wCBPXxYPb_-ibv) |
| GraphQL | GraphQL Second | Very good crash course | Free | [YouTube](https://www.youtube.com/watch?v=HuN94qNwQmM&t=439s) |
| SOAP | SOAP | Good SOAP basics course | Free | [YouTube](https://www.youtube.com/playlist?list=PL9lzMEbdolKi6MHPS3cm6wmqhAsSUH7wL) |
| gRPC | gRPC | Solid intro crash course (depth comes with microservices) | Free | [YouTube](https://www.youtube.com/watch?v=Rqz9XiSqH3E) |

---

## What Comes Next

One API calling another is *synchronous* — if the target is down, the caller waits or fails. Production systems decouple services with **message brokers** — RabbitMQ and Kafka — where services *publish* and *subscribe* instead of calling each other directly.

[→ 24. Message Brokers](../24-message-brokers.md)