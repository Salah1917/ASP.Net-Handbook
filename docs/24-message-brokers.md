# 24. Message Brokers

API-to-API calls (Topics 10, 23) are **synchronous**: the caller waits for the answer, and if the target is down — the caller fails or retries. Production systems decouple services with **message brokers** — RabbitMQ and Kafka — where services *publish* messages and *subscribe* to them, without ever calling each other directly. The sender doesn't care who consumes, and the consumer doesn't care when the sender runs.

---

## Messaging Fundamentals

Three concepts before any broker:

| Concept | What It Is |
|---------|-----------|
| **Message** | A unit of data sent between services (an event or a command) |
| **Producer** | The service that *sends* a message |
| **Consumer** | The service that *receives* and processes it |
| **Broker** | The middleman that stores and routes messages |

**The shift that matters:** with HTTP, if the consumer is down, the producer fails. With a broker, the producer succeeds *immediately* — the message sits in the broker until a consumer is ready. Services become **temporally decoupled** (they don't need to be up at the same time) and **spatially decoupled** (they don't know each other's addresses).

### Queues vs Topics (Publish/Subscribe)

| Pattern | How It Works | Analogy |
|---------|--------------|---------|
| **Queue (point-to-point)** | Each message is consumed by **exactly one** consumer — competing workers split the load | Customer support tickets: one agent handles each ticket |
| **Topic (publish/subscribe)** | Each message is delivered to **every** subscriber | A newsletter: everyone on the list gets a copy |

**Queue** = *"whoever picks it up"* (work distribution). **Topic** = *"everyone interested hears it"* (broadcast). Both brokers support both — you choose the routing shape per use case.

---

## RabbitMQ — The Classic Broker

**What it is:** the most popular open-source broker. Smart routing, tons of patterns (queues, topics, RPC, work queues), and a clean web dashboard. The natural first broker for .NET.

**The mental map:**

```
  Producer ──▶ Exchange ──▶ (bindings/routing) ──▶ Queue ──▶ Consumer

  like a post office: the exchange decides which mailbox (queue) gets the letter,
  based on the routing key on the envelope.
```

**In .NET with the RabbitMQ.Client package:**

```csharp
// dotnet add package RabbitMQ.Client

// PRODUCER — send a message, fire and forget
var factory = new ConnectionFactory { HostName = "localhost" };
using var connection = await factory.CreateConnectionAsync();
using var channel = await connection.CreateChannelAsync();

await channel.QueueDeclareAsync("orders", durable: true, exclusive: false, autoDelete: false);

var body = Encoding.UTF8.GetBytes(JsonSerializer.Serialize(order));
await channel.BasicPublishAsync(exchange: "", routingKey: "orders", body: body);
```

```csharp
// CONSUMER — a background service (Topic 12) that processes messages
public class OrderConsumer : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        using var connection = await _factory.CreateConnectionAsync(ct);
        using var channel = await connection.CreateChannelAsync(ct);

        var consumer = new AsyncEventingBasicConsumer(channel);
        consumer.Received += async (_, ea) =>
        {
            var order = JsonSerializer.Deserialize<Order>(ea.Body.ToArray());
            await _orderProcessor.ProcessAsync(order, ct);   // your business logic
            await channel.BasicAckAsync(ea.DeliveryTag, false, ct);   // confirm done → safe delete
        };

        await channel.BasicConsumeAsync("orders", autoAck: false, consumer: consumer, ct);
        await Task.Delay(Timeout.Infinite, ct);
    }
}
```

**Two details that matter:**
- **`autoAck: false` + `BasicAck`** — the consumer *acknowledges* after success. If the consumer crashes mid-process, RabbitMQ redelivers the message. No ack = no lost messages.
- **`durable: true`** — the queue survives a broker restart.

---

## Kafka — The Event-Streaming Platform

**What it is:** not a queue — a **distributed event log**. Producers *append* events to **topics**; consumers read the log at their own pace, from any point. Kafka keeps history (usually days/weeks), and thousands of consumers can replay it. That's why Kafka powers event sourcing, analytics pipelines, and "the system of record for events."

**How it differs from RabbitMQ in practice:**

| | RabbitMQ | Kafka |
|--|----------|-------|
| Model | Smart routing to queues | Append-only log per topic |
| Consumption | Message is *removed* after ack | Events *persist* — consumers read by offset |
| Replay | No | Yes — any consumer can re-read history |
| Throughput | High | **Massive** (the industry standard for scale) |
| Best for | Task distribution between services | Event streams, analytics, event sourcing |

**Concept snapshot:** a topic is partitioned; each partition is an ordered, immutable log; consumers track their **offset** (position) and can rewind. Consumer groups split partitions among members.

**In .NET with the Confluent.Kafka package:**

```csharp
// dotnet add package Confluent.Kafka

// PRODUCER
using var producer = new ProducerBuilder<string, string>(new ProducerConfig
    { BootstrapServers = "localhost:9092" }).Build();

await producer.ProduceAsync("order-events",
    new Message<string, string> { Key = order.Id.ToString(), Value = JsonSerializer.Serialize(order) });
```

```csharp
// CONSUMER — read continuously, track the offset automatically
using var consumer = new ConsumerBuilder<string, string>(new ConsumerConfig
{
    BootstrapServers = "localhost:9092",
    GroupId = "order-processor",
    AutoOffsetReset = AutoOffsetReset.Earliest
}).Build();

consumer.Subscribe("order-events");

while (true)
{
    var result = consumer.Consume();                     // blocks until a new event
    await _orderProcessor.ProcessAsync(JsonSerializer.Deserialize<Order>(result.Message.Value)!);
    consumer.Commit(result);                             // save the offset — resume here on restart
}
```

---

## Messaging Patterns with .NET

| Pattern | What It Does | Where It's Used |
|---------|--------------|-----------------|
| **Event-driven** | Services publish facts, others react (`OrderPlaced` → send email, update stock) | The default modern style (and DDD's events, Topic 20, delivered by a real broker) |
| **Outbox pattern** | Write the DB transaction *and* the message in one transaction; a relay publishes it | Guarantees no lost messages when publishing from a DB handler |
| **Work queue** | A queue shared by N competing consumers — each message handled by one | Email sending, image processing, report generation |
| **Fan-out** | A topic delivering every message to all subscribers | Analytics + notifications listening to the same events |

**API Gateway tie-in (Topic 27):** brokers are how microservices *avoid* calling each other synchronously — the alternative to gRPC (Topic 23) is async via a broker.

---

## Which Broker Should You Learn First?

**RabbitMQ.** It teaches the *concepts* (exchanges, queues, acks, routing) with a small footprint and a dashboard you can see immediately, and RabbitMQ with .NET is a well-trodden path — the roadmap's paid course covers it from zero to hero. **Then Kafka**, when you need replay/scale/event-sourcing — because the mental model of "log + offset" is genuinely different and takes a second learning pass.

---

## Practice Checkpoint

1. **Run RabbitMQ** — in docker-compose (Topic 17): `rabbitmq:3-management`; open the dashboard at `http://localhost:15672`.
2. **Publish** — send your first message from a console app to an `orders` queue.
3. **Consume** — a BackgroundService consumer with manual acks; kill it mid-run and verify no message is lost.
4. **Work queue** — run two consumers on one queue; observe messages split between them.
5. **Publish/subscribe** — a fan-out exchange: two subscribers, both receive every message.
6. **Run Kafka** — `bitnami/kafka` (or `confluentinc/cp-kafka`) in compose; produce and consume from the same console app.
7. **Replay** — rewind a consumer to an old offset and re-read history — the move RabbitMQ can't do.
8. **The decision** — write 3 sentences: queue vs topic, and RabbitMQ vs Kafka for your own system.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Source | Notes | Cost | Link |
|--------|-------|------|------|
| RabbitMQ First | Theoretical first — understand the idea, then a quick example | Free | [YouTube](https://www.youtube.com/playlist?list=PLZd2bo_SbAm9uJ2J5ryEOZV7ojLwGkATc) |
| RabbitMQ Second | Quick example with .NET | Free | [YouTube](https://www.youtube.com/watch?v=eEipVEq8F1k) |
| RabbitMQ (كامل) | Complete — you can rely on it alone and skip the two above | Paid | [Udemy](https://www.udemy.com/course/rabbitmq-with-net-6-from-zero-to-hero/) |
| Kafka | Kafka for beginners | Paid | [Udemy](https://www.udemy.com/course/apache-kafka/) |

---

## What Comes Next

Messages scale your services' *communication*. But when your containers (Topic 17) grow to dozens — restarting, scaling, and wiring them — running them by hand breaks down. **Kubernetes** automates that orchestration.

[→ 25. Kubernetes](../25-kubernetes.md)