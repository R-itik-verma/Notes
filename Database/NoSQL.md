# 🧩 NoSQL - Database

NoSQL databases are non-relational databases designed around flexible data models, horizontal scaling, and access-pattern-driven design.

---

## Introduction

NoSQL is useful when data does not fit neatly into relational tables, when scale requirements are high, or when the application benefits from flexible schemas.

Common use cases:

- User profiles and documents
- Caching and session storage
- Event and telemetry data
- Large-scale distributed systems
- Graph relationships and recommendations

---

## Core Concepts

- **Document Database**: Stores JSON-like documents.
- **Key-Value Database**: Stores values accessed by keys.
- **Column-Family Database**: Stores data by partitioned rows and column groups.
- **Graph Database**: Stores nodes and relationships.
- **Eventual Consistency**: Data becomes consistent over time instead of immediately everywhere.
- **Denormalization**: Duplicating data to optimize reads.

---

## Main Content

### Types Of NoSQL Databases

| Type | Example | Good For |
|------|---------|----------|
| Document | MongoDB | Flexible records and nested data |
| Key-value | Redis, DynamoDB | Fast lookups by key |
| Column-family | Cassandra | Large-scale distributed writes |
| Graph | Neo4j | Relationship-heavy queries |

### CAP Theorem

In a distributed system, trade-offs exist between:

- **Consistency**: Every read receives the latest write.
- **Availability**: Every request receives a response.
- **Partition Tolerance**: The system continues despite network splits.

### Access Pattern Design

NoSQL modeling often starts with queries first. Instead of designing a normalized schema first, identify how the application reads and writes data.

---

## Trade-Offs And Comparisons

| SQL | NoSQL | When To Use |
|-----|-------|-------------|
| Fixed schema | Flexible schema | NoSQL when shape changes often |
| Strong relational joins | Query-specific modeling | SQL when relationships are complex |
| ACID transactions are common | Consistency varies by system | SQL for strict transactional workflows |
| Vertical and horizontal scaling | Often built for horizontal scale | NoSQL for massive distributed workloads |

---

## Practical Examples

### Document-Style User Profile

```json
{
  "userId": "u123",
  "name": "Asha",
  "email": "asha@example.com",
  "preferences": {
    "theme": "dark",
    "language": "en"
  },
  "roles": ["admin", "editor"]
}
```

### Key-Value Access Pattern

```text
Key: session:u123
Value: {"expiresAt":"2026-05-02T12:00:00Z","status":"active"}
```

---

## Cheat Sheet

| Concept | Meaning |
|---------|---------|
| Document | JSON-like record |
| Key-value | Lookup by unique key |
| Denormalization | Duplicate data for query speed |
| Eventual consistency | Updates propagate over time |
| Horizontal scaling | Add more machines to handle load |
| Access pattern | A known read or write query the database must support |

---

## Hands-On Drills

1. Model a user profile as a document.
2. Model shopping cart sessions as key-value records.
3. Compare SQL and NoSQL choices for a banking transaction system.
4. Identify access patterns for a social media feed.
5. Explain how denormalization can improve reads but complicate updates.

---

## Real-World Scenarios And Failure Modes

- **Choosing NoSQL without access patterns**: Can produce a model that is hard to query.
- **Overusing flexible schemas**: Can lead to inconsistent document shapes.
- **Ignoring consistency needs**: Can create stale reads in workflows that require current data.
- **Duplicated data drift**: Denormalized copies can become inconsistent.
- **Hot keys or partitions**: Uneven traffic can overload part of the system.

---

## Interview Q&A

**Q1: What is NoSQL?**  
> NoSQL is a category of non-relational databases that use data models such as document, key-value, column-family, or graph.

**Q2: When should you choose NoSQL?**  
> Choose NoSQL when flexible schema, horizontal scale, or access-pattern-specific modeling is more important than relational joins.

**Q3: What is eventual consistency?**  
> Eventual consistency means replicas may temporarily differ, but they converge if no new updates occur.

**Q4: What is denormalization?**  
> Denormalization duplicates data to make reads faster or simpler, usually at the cost of more complex writes.

**Q5: What is a hot partition?**  
> A hot partition occurs when too much traffic targets the same partition or key range.

---

## 🔗 Related Topics

- [SQL](SQL.md)
- [DynamoDB](DynamoDB.md)
- [PostgreSQL](PostgreSQL.md)
- [MySQL](MySQL.md)

---

*Last updated: May 2026*
