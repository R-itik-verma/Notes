# 🧩 NoSQL - Database

NoSQL databases are non-relational databases designed for flexible schemas, horizontal scaling, high-volume workloads, and access-pattern-specific data modeling.

---

## Introduction

NoSQL is not one database model. It is a broad category that includes document databases, key-value stores, column-family databases, graph databases, search engines, and time-series databases.

Use NoSQL when:

- Data shape changes often.
- Queries are known and can be modeled directly.
- Horizontal scale is a major requirement.
- Low-latency key-based access matters.
- The application can accept denormalization.
- Relationships are not best represented by joins.

Be careful with NoSQL when:

- You need many ad hoc queries.
- You need complex joins.
- You need strict multi-row transactions across many entities.
- You do not know your access patterns yet.

---

## Core Concepts

| Concept | Meaning |
|---------|---------|
| Document database | Stores JSON-like documents |
| Key-value database | Retrieves values by key |
| Column-family database | Stores wide rows distributed by partition key |
| Graph database | Stores nodes and relationships |
| Denormalization | Duplicating data to optimize reads |
| Eventual consistency | Replicas converge over time |
| Partitioning | Splitting data across nodes |
| Sharding | Horizontal partitioning across servers |
| Access pattern | A specific query the application needs |
| Hot key | A key receiving too much traffic |

### SQL Vs NoSQL Mental Model

| SQL Thinking | NoSQL Thinking |
|--------------|----------------|
| Model entities first | Model access patterns first |
| Normalize data | Denormalize for reads |
| Use joins | Pre-compute or duplicate related data |
| Schema is enforced by database | Schema is often enforced by application |
| Queries can be flexible | Queries must match model |

---

## Main Content

### Types Of NoSQL Databases

| Type | Examples | Best For | Avoid When |
|------|----------|----------|------------|
| Document | MongoDB, Couchbase | Flexible JSON-like records | Heavy relational joins |
| Key-value | Redis, DynamoDB | Fast lookup by key | Ad hoc querying |
| Column-family | Cassandra, HBase | High write scale, distributed data | Small relational apps |
| Graph | Neo4j, Neptune | Relationship traversal | Simple key-value workloads |
| Search | Elasticsearch, OpenSearch | Text search, logs | Primary transactional store |
| Time-series | InfluxDB, TimescaleDB | Metrics and events over time | General relational workloads |

### CAP Theorem

In distributed systems, network partitions can happen. When they do, a system must make trade-offs between consistency and availability.

| CAP Term | Meaning |
|----------|---------|
| Consistency | Every read sees the latest write |
| Availability | Every request receives a non-error response |
| Partition tolerance | System continues despite network communication failure |

Practical meaning:

- You cannot ignore partition tolerance in distributed systems.
- Some systems prefer availability and eventual consistency.
- Some systems prefer consistency and may reject or delay requests during failures.

### BASE

| Term | Meaning |
|------|---------|
| Basically Available | System usually remains responsive |
| Soft State | State may change as replicas synchronize |
| Eventually Consistent | Data converges over time |

### Consistency Models

| Model | Meaning |
|-------|---------|
| Strong consistency | Reads see latest committed write |
| Eventual consistency | Reads may be stale temporarily |
| Read-your-writes | User sees their own latest write |
| Monotonic reads | Once a user sees a value, they do not later see older values |
| Causal consistency | Related events are seen in causal order |

### Data Modeling Steps

1. List every required read and write access pattern.
2. Estimate traffic for each pattern.
3. Identify required consistency for each pattern.
4. Choose partition keys that distribute load.
5. Denormalize data to answer reads directly.
6. Decide how duplicated data will be updated.
7. Plan for hot keys, large items, and growth.

---

## Trade-Offs And Comparisons

| Decision | Benefit | Trade-Off |
|----------|---------|-----------|
| Flexible schema | Easy to evolve records | Inconsistent shapes possible |
| Denormalization | Fast reads | More complex writes |
| Eventual consistency | Better availability and scale | Stale reads possible |
| Horizontal scaling | Handles large traffic | More distributed-systems complexity |
| Query-specific design | Fast known queries | Poor ad hoc query support |
| Application-level constraints | More flexibility | Bugs can create invalid data |

### SQL Vs NoSQL Selection

| Requirement | Prefer SQL | Prefer NoSQL |
|-------------|------------|--------------|
| Complex joins | Yes | Usually no |
| Strict constraints | Yes | Usually app-managed |
| Flexible document shape | Sometimes with JSON | Yes |
| Known high-scale key lookups | Sometimes | Yes |
| Ad hoc reporting | Yes | Usually no |
| Rapid schema changes | Sometimes | Often yes |
| Multi-row transactions | Yes | Depends on product |
| Global distribution | Possible | Often designed for it |

---

## Practical Examples

### Document Model

```json
{
  "userId": "u123",
  "name": "Asha",
  "email": "asha@example.com",
  "addresses": [
    {
      "type": "home",
      "city": "Pune",
      "country": "India"
    }
  ],
  "preferences": {
    "theme": "dark",
    "language": "en"
  }
}
```

Use this when the application usually reads the entire user profile together.

### Key-Value Model

```text
Key: session:u123
Value: {"status":"active","expiresAt":"2026-05-02T12:00:00Z"}
```

Use this when the main operation is direct lookup by key.

### Denormalized Read Model

```json
{
  "postId": "p100",
  "title": "Database Indexing Basics",
  "authorId": "u123",
  "authorName": "Asha",
  "tagNames": ["database", "sql", "indexing"]
}
```

`authorName` is duplicated so the post list can render without a join.

### Access Pattern Table

| Access Pattern | Possible Model |
|----------------|----------------|
| Get user by ID | Key-value or document |
| List orders for user | Partition by user ID, sort by order date |
| Search text | Search engine |
| Find friends of friends | Graph database |
| Store metrics by time | Time-series database |

---

## Cheat Sheet

### NoSQL Type Selection

| Need | Database Type |
|------|---------------|
| Store flexible nested records | Document |
| Fast exact lookup | Key-value |
| Massive distributed writes | Column-family |
| Relationship traversal | Graph |
| Full-text search | Search engine |
| Metrics over time | Time-series |

### Design Checklist

| Question | Why It Matters |
|----------|----------------|
| What are the exact queries? | Model must support access patterns |
| What is the partition key? | Determines distribution and scale |
| Can one key become hot? | Hot keys limit throughput |
| Is stale data acceptable? | Determines consistency choices |
| What data is duplicated? | Impacts update logic |
| How large can one item/document get? | Large records hurt performance |
| How will data be deleted or expired? | Prevents unbounded growth |

### Common Anti-Patterns

| Anti-Pattern | Problem |
|--------------|---------|
| Choosing NoSQL because it sounds scalable | Wrong model can be less scalable |
| Modeling entities without queries | Cannot answer real application needs |
| Recreating joins in application loops | Slow and expensive |
| Ignoring duplicated data updates | Inconsistent read models |
| Using scans for core workflows | Does not scale |
| Using one hot partition key | Bottlenecks throughput |

---

## Hands-On Drills

1. List access patterns for a blog application.
2. Design a document model for user profiles.
3. Design a key-value model for sessions.
4. Choose a database type for a recommendation system.
5. Explain why a banking ledger usually prefers SQL.
6. Model a product catalog with denormalized category names.
7. Identify hot-key risk in a celebrity follower system.
8. Compare strong consistency and eventual consistency for order confirmation.
9. Choose between document and graph databases for a social network.
10. Explain how duplicated data can drift and how to repair it.

---

## Real-World Scenarios And Failure Modes

| Scenario | Symptom | Fix |
|----------|---------|-----|
| Unknown access patterns | Many scans and expensive queries | Design from query list |
| Hot key | One partition overloaded | Add key distribution or redesign partition key |
| Duplicated data drift | Different screens show different values | Use events, transactions, or repair jobs |
| Flexible schema abuse | Many inconsistent document shapes | Add validation and versioning |
| Stale reads | User sees old data | Use stronger consistency where required |
| Large documents | Slow reads/writes | Split data by access pattern |
| No secondary access path | Query impossible without scan | Add index or new read model |
| Over-indexing | High write cost | Keep indexes tied to queries |

---

## Interview Q&A

**Q1: What is NoSQL?**  
> NoSQL is a broad category of non-relational databases using models such as document, key-value, column-family, graph, search, or time-series.

**Q2: When should you choose NoSQL?**  
> Choose NoSQL when access patterns are known, horizontal scale or flexible schema matters, and the workload does not require complex relational joins.

**Q3: What is eventual consistency?**  
> Eventual consistency means replicas may temporarily return stale data but converge over time.

**Q4: What is denormalization?**  
> Denormalization duplicates data to make reads faster or simpler.

**Q5: What is the CAP theorem?**  
> CAP describes trade-offs among consistency, availability, and partition tolerance in distributed systems.

**Q6: What is a hot key?**  
> A hot key receives too much traffic and overloads the partition or node responsible for it.

**Q7: Why are scans dangerous in NoSQL systems?**  
> Scans read large amounts of data and often become slow and expensive as the dataset grows.

**Q8: What is access-pattern-first design?**  
> Designing the data model around the exact reads and writes the application must perform.

**Q9: What is the difference between document and key-value databases?**  
> Document databases can query fields inside documents. Key-value databases mainly retrieve values by key.

**Q10: Why might SQL be better than NoSQL?**  
> SQL is often better for complex relationships, ad hoc queries, strong constraints, and multi-row transactions.

---

## 🔗 Related Topics

- [SQL](SQL.md)
- [PostgreSQL](PostgreSQL.md)
- [MySQL](MySQL.md)
- [DynamoDB](DynamoDB.md)

---

*Last updated: May 2026*
