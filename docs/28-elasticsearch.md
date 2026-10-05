# 28. Elasticsearch

A user types `"clean arch"` into your bookstore's search — and SQL's `WHERE Title LIKE '%clean arch%'` can't find `Clean Architecture` (order differs), ranks nothing by relevance, and crawls to a halt past a few thousand rows. **Elasticsearch** is a dedicated search engine built for exactly this: **inverted indexes, relevance ranking, and search that stays fast at billions of documents** — plus the analytics (aggregations) that make it a complete search-and-analytics layer for .NET systems.

---

## Search Engine Fundamentals

The database problem isn't just finding rows — it's finding *relevant* rows fast:

| | SQL `LIKE` / Full-Text | Elasticsearch |
|--|------------------------|---------------|
| Finding "clean arch" in "Clean Architecture" | `LIKE` = no; SQL `MATCH` = yes, but awkward | **Yes — built for it** |
| Relevance ranking | None — arbitrary row order | **Core feature** — score every hit |
| Autocomplete, fuzzy ("clen arhc") | No | Yes (n-grams, fuzzy queries) |
| Speed over millions of rows | Collapses | Stays fast |
| Analytics ("top genres this month") | Slow, bolted on | **Aggregations** — first-class |

### How it works: indexing

Elasticsearch is fundamentally an **inverted index** — the opposite of how databases store data:

```
Database row order:    Doc1(title=Clean Arch), Doc2(title=Clean Code), Doc3(title=Refactoring)

Inverted index:        "clean"   → [Doc1, Doc2]
                       "arch"    → [Doc1]
                       "code"    → [Doc2]
                       "refactor"→ [Doc3]
```

When the query `"clean arch"` arrives, the engine *looks up* both terms in the index (milliseconds across millions of docs) and computes a **relevance score** per document (BM25 — rarer terms weigh more). That's where search engines get both their speed and their "best match first" ordering — SQL has neither by default.

---

## Elasticsearch Concepts

| Concept | What It Is | SQL/Document Analogy |
|---------|-----------|----------------------|
| **Index** | A collection of searchable documents | ~ Table / Collection |
| **Document** | The unit of data (JSON) | ~ Row / Document |
| **Mapping** | The schema — field names + types | ~ Column definitions |
| **Field** | One value inside a document | ~ Column |
| **Aggregation** | Group/sum/count analytics over results | ~ GROUP BY + SUM |
| **Cluster / Node** | The server(s) holding your indices | ~ The database server |

A document in an index:

```json
{
  "title": "Clean Architecture",
  "author": "Robert C. Martin",
  "price": 39.99,
  "genre": "architecture",
  "published": 2017,
  "tags": ["architecture", "solid", "patterns"]
}
```

**Mappings** declare the shape — `title` as `text` (analyzed, searchable word-by-word), `price` as `double`, `published` as `date`. The distinction that trips everyone up: a `text` field is *tokenized* into words for searching; a `keyword` field is stored *exactly* (for sorting/faceting — like `genre`). Pick wrong and your aggregations break — that's what mappings are for.

### Aggregations — search's twin

The other half of "search and analytics": after (or alongside) querying, you *group and compute*:

```json
{ "aggs": {
    "by_genre": { "terms": { "field": "genre" } },
    "avg_price": { "avg": { "field": "price" } }
} }
```
→ *"3 books in patterns (avg $42), 2 in architecture (avg $40)"* — the analytics powering filters, dashboards, and "customers also bought," in one pass.

---

## Integration with .NET

Elasticsearch ships an official .NET client (`NEST` / the newer `Elastic.Clients.Elasticsearch`) and a docker image you can run from Topic 17:

```yaml
# docker-compose addition
elasticsearch:
  image: docker.elastic.co/elasticsearch/elasticsearch:8.14.0
  environment:
    - discovery.type=single-node
    - xpack.security.enabled=false
  ports:
    - "9200:9200"
```

```csharp
// dotnet add package Elastic.Clients.Elasticsearch
var settings = new ElasticsearchClientSettings(new Uri("http://localhost:9200"))
    .DefaultIndex("books");

var client = new ElasticsearchClient(settings);

// INDEX a document
var book = new { Id = Guid.NewGuid(), Title = "Clean Architecture", Price = 39.99m };
await client.IndexAsync(book, book.Id);

// SEARCH — full-text + relevance
var response = await client.SearchAsync<Book>(s => s
    .Query(q => q.MultiMatch(mm => mm
        .Query("clean arch")
        .Fields(f => f.Field(b => b.Title).Field(b => b.Author)))));

foreach (var hit in response.Documents)
    Console.WriteLine($"{hit.Title} — {hit}");
```

**The standard production pattern** — *don't* make Elasticsearch your source of truth:

```
Write path:  app writes to SQL (Topic 05/22) ──▶ sync to Elasticsearch (or read-model event)
Read path:   user searches ──▶ query Elasticsearch (fast, ranked)
             business page  ──▶ query SQL (authoritative data)
```

SQL stays the system of record; Elasticsearch is the **search projection** built from it (indexes lag slightly — eventual consistency, the same mindset as Topic 24). This is *CQRS-shaped*: write side and read side optimized separately.

---

## The Honest Guidance

- **Reach for it when search is a product feature** — typo tolerance, relevance, faceted filters, autocomplete. For 200 rows, SQL is fine.
- **It's a whole new system** — a Java-based cluster to run, tune, back up. It earns its operational cost on search-heavy apps; otherwise it's overhead.
- **The trap** — syncing SQL → Elasticsearch incorrectly = silently stale search results. Start with the simplest sync (re-index on write) and only add streaming when volume demands it.
- **The mental upgrade** — you stop asking *"how do I query this?"* and start asking *"what does the user actually want, and how do I rank it?"* — relevance is the whole game.

---

## Practice Checkpoint

1. **Run it** — add `elasticsearch` to your docker-compose (Topic 17); `curl http://localhost:9200` to confirm.
2. **First index** — index a book document via curl; `GET /books/_search` it back.
3. **Inverted index in action** — search `"clean arch"` and confirm it matches "Clean Architecture" — then compare to SQL `LIKE`.
4. **Mapping mistake** — try aggregating on a `text` field, see it fail, then fix it by mapping `genre` as `keyword`.
5. **Aggregation** — terms aggregation by genre + average price; interpret the output.
6. **.NET client** — index and search from your app with `Elastic.Clients.Elasticsearch`.
7. **The production pattern** — write to SQL *and* sync to Elasticsearch; run a user search against Elasticsearch only.
8. **The judgment** — write 3 sentences on when Elasticsearch is worth its operational cost vs. SQL full-text.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Source | Notes | Cost | Link |
|--------|-------|------|------|
| FreeCodeCamp | First — a complete course | Free | [YouTube](https://www.youtube.com/watch?v=a4HBKEda_F8) |
| Mohamed Lawand | Second — .NET application | Free | [YouTube](https://www.youtube.com/watch?v=FTqN7pB5DXM) |

---

## What Comes Next

You've now covered the full technical path — from C# basics to distributed search. **Other Topics** rounds out the toolbox with three practical skills every job posting expects: integration testing, and the CI/CD pipelines that ship it all — GitHub Actions and Jenkins.

[→ 29. Other Topics](../29-other-topics.md)