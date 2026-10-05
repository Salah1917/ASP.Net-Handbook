# 27. Microservices

Everything so far was one *application* — however well-architected (Topics 15, 16). **Microservices** deliberately splits a system into **independent, separately deployable services**, each owning its own data and domain. The payoff is real — and so is the pain. The roadmap puts it bluntly: this topic is *very advanced*, not applied in every company, hard to grasp, and full of problems. The right response isn't to skip it — it's to understand it *and* know exactly when **not** to use it.

---

## What Microservices Actually Are

| | Monolith | Microservices |
|--|----------|---------------|
| Structure | One deployable, everything inside | Many small services, each one deployable |
| Data | One shared database | **A database per service** — no shared tables, ever |
| Deploy | Ship the whole app | Ship one service, others untouched |
| Team | Often one team fights for releases | Each team owns a service end-to-end |
| Failure | A bug takes everything down | One service fails; others keep running |

The definition that matters: microservices are a **deployment and ownership boundary**, not a code-organization trick. You can have three "modules" in one deployable (still a monolith — fine!) or thirty services with their own pipelines (microservices).

**The road that leads here** — you've walked it: DDD's bounded contexts (Topic 20) are the *natural* service boundaries; message brokers (Topic 24) are the async communication; Kubernetes (Topic 25) runs them; Terraform (Topic 26) provisions them. Microservices are the sum of everything before this topic — which is exactly why the roadmap says *gain experience first*.

---

## Service Decomposition: Where to Cut

The core design question: **what becomes a service?**

**Split by business capability, not by layer.**

```
❌ Wrong (monolith's layers, now across networks):
   UserService / OrderService / ProductService — everyone touching one database

✅ Right (DDD bounded contexts — Topic 20):
   Identity Service      → owns users & auth
   Ordering Service      → owns orders & carts (its own DB)
   Inventory Service     → owns stock levels (its own DB)
   Shipping Service      → owns shipments (its own DB)
```

The test for a good cut:
- **Owns its data exclusively** — if two services share tables, you haven't split anything (the #1 failure).
- **Clear ubiquitous language** — one bounded context per service.
- **Can be deployed without coordinating** with other teams.
- **Small enough** to be owned by one team.

---

## Inter-Service Communication: Sync vs Async

Once split, services must coordinate — two fundamentally different ways:

### Synchronous — REST / gRPC (Topics 10, 23)

Service A *calls* Service B and waits:

```
Ordering Service ──HTTP/gRPC──▶ Inventory Service ──▶ response
             (blocking — B must be up right now)
```

**Cost:** temporal coupling — if Inventory is down, Ordering is stuck. Retries, timeouts, and the **circuit breaker** pattern (below) exist to manage this.

### Asynchronous — Message Brokers (Topic 24)

Services *publish events* and carry on:

```
Ordering Service ──publish──▶ RabbitMQ/Kafka ──▶ Inventory Service (whenever it's ready)
             (non-blocking — the message waits)
```

**The production answer is usually both:** commands/queries where you need a reply (gRPC), events where you don't (broker). Async is the default for anything that doesn't need an answer *right now* — and Topic 24's outbox pattern makes it reliable.

---

## API Gateway, Service Discovery, Resilience

Three pieces of infrastructure that appear the moment you have many services:

| Piece | Job |
|-------|-----|
| **API Gateway** | The single front door for clients — routes `/api/orders` to the Order service, `/api/products` to Catalog; handles auth, rate limiting, TLS in one place |
| **Service Discovery** | Services move and scale constantly — how does A *find* B? (Kubernetes' Services from Topic 25 do this inside a cluster; Consul/Eureka outside it) |
| **Resilience** | When B is down or slow, A must not fall over: timeouts, retries with backoff, **circuit breakers** (stop calling a dead service; fail fast; probe later) |

The circuit breaker in one line: *if Inventory fails 5 times in a row, open the circuit for 30 seconds — return a friendly error immediately instead of letting every request hang.*

---

## Distributed Systems Challenges

This is the part newcomers underestimate. Once you cross a network boundary, everything gets harder:

| Problem | What Happens |
|---------|-------------|
| **Partial failure** | One service is down; the rest work — your system is *never* fully "up" or "down" |
| **Network is unreliable** | A timeout doesn't mean the message wasn't received — it means *you don't know* |
| **Distributed transactions** | "Reserve stock + charge card + create order" across 3 services — no single DB transaction covers it → you need **sagas** (a chain of local transactions with compensating rollbacks) |
| **Eventual consistency** | Data converges over time — "read your own writes" may fail briefly |
| **Observability** | You need **correlation IDs** to follow one request across services + centralized logs (Topic 12's Serilog) |

The aphorism worth memorizing: **"A distributed system is one where a machine you've never heard of can stop your app from working."** Every hard problem here is a *consequence* of trading the simplicity of one process for independent deployability.

---

## When NOT to Use Microservices

The roadmap's warning deserves its own section — this is the senior take:

> *This topic is very advanced, it isn't applied in every company, it's hard to grasp and has many problems. You need experience first and to have passed through the different architectures. Don't get ahead of reality — and any company that demands it of you while you're a Junior, know that the company doesn't understand.*

**Don't start with microservices when:**
- Your product is young and you're still *finding* the domain (boundaries move weekly — you'd be moving services weekly too).
- You're a small team — coordination tax alone eats the gains.
- You can't operate them yet — no CI/CD, no observability, no automated deploys. Microservices without automation = *more* manual work, not less.
- The monolith is still *fine* — a well-structured monolith (Topics 15/16!) is the correct starting architecture for most products.

**The professional progression** the roadmap is really prescribing:

```
Monolith (well-architected) ──▶ extract ONE service when pain demands it ──▶ maybe more
```
— the "monolith-first" philosophy. Microservices are something you **grow into**, not something you **start with**. Learn the topic, build the patterns in a lab, and recognize the *signals* (deployment contention, scaling one hot component) that justify the extraction.

---

## Practice Checkpoint

1. **Name the boundaries** — for your own app, list the DDD bounded contexts (Topic 20) that *would* become services if you ever split.
2. **Draw the cut** — which service owns which data? Write the rule: "no shared tables, ever."
3. **Sync vs async** — for each message between your hypothetical services, classify it: needs an answer now (gRPC) or fire-and-forget (broker)?
4. **Gateway** — sketch where a gateway would sit between a client and your 3 services.
5. **Failure drill** — describe step-by-step what should happen if Inventory Service is down: what does Ordering do? (Name the resilience pattern you'd use.)
6. **The saga problem** — write down a 3-step cross-service operation and its compensating action if step 2 fails.
7. **The judgment** — write your own "when NOT to use microservices" paragraph in your words — the test is whether you'd advise a junior *against* building them for their portfolio project.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Source | Notes | Cost | Link |
|--------|-------|------|------|
| Harsha Vardhan | Simplest/best course to start with in the microservices world | Paid | [Udemy](https://www.udemy.com/course/dot-net-microservices-ecommerce-project-azure-devops-kubernetes-aks) |
| Les Jackson | Excellent free course covering many details | Free | [YouTube](https://www.youtube.com/watch?v=DgVjEo3OGBI) |
| Mehmet Ozkaya | Advanced, applies nearly everything you've learned — treat it as your final stage | Paid | [Udemy](https://www.udemy.com/course/microservices-architecture-and-implementation-on-dotnet/) |

---

## What Comes Next

Your services talk to each other — but how does a user *find* products? As catalogs grow, SQL `LIKE '%term%'` and indexes stop scaling. **Elasticsearch** is the dedicated search engine: indexing, relevance, and analytics at scale, integrated with .NET.

[→ 28. Elasticsearch](../28-elasticsearch.md)