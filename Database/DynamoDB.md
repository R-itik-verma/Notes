# ⚡ DynamoDB - Database

DynamoDB is a fully managed AWS NoSQL database designed for predictable low-latency access at large scale.

---

## Introduction

DynamoDB is commonly used when applications need high availability, simple key-based access, and managed scaling. It works best when access patterns are known before designing the table.

Common use cases:

- User sessions
- Shopping carts
- IoT events
- Metadata stores
- Serverless application backends

---

## Core Concepts

- **Table**: A collection of items.
- **Item**: A single record.
- **Attribute**: A field on an item.
- **Partition Key**: The primary value used to distribute data.
- **Sort Key**: An optional key used to order related items in the same partition.
- **GSI**: Global Secondary Index with its own partition and optional sort key.
- **LSI**: Local Secondary Index that uses the same partition key as the base table.
- **TTL**: Time To Live for automatic item expiration.

---

## Main Content

### Keys

A table can use:

- **Simple primary key**: Partition key only.
- **Composite primary key**: Partition key plus sort key.

Good key design spreads traffic evenly and supports the application's most important access patterns.

### Indexes

| Index | Purpose |
|-------|---------|
| GSI | Query data using alternate keys |
| LSI | Query alternate ordering within the same partition |

### Capacity Modes

| Mode | Description |
|------|-------------|
| On-demand | Automatically handles variable traffic |
| Provisioned | You set read and write capacity |

### Single-Table Design

Single-table design stores multiple entity types in one table and uses key patterns to support different queries. It can reduce network calls but requires careful planning.

---

## Trade-Offs And Comparisons

| DynamoDB | Relational Database | When To Prefer |
|----------|---------------------|----------------|
| Query by keys and indexes | Flexible ad hoc SQL queries | DynamoDB for known access patterns |
| Managed scaling | More direct relational modeling | Relational DB for complex joins |
| Limited joins | Strong relational constraints | DynamoDB for high-scale key-value workloads |
| Denormalized design | Normalized design | DynamoDB when read speed is the priority |

---

## Practical Examples

### Single-Table Item Shapes

```json
{
  "PK": "USER#u123",
  "SK": "PROFILE",
  "name": "Asha",
  "email": "asha@example.com"
}
```

```json
{
  "PK": "USER#u123",
  "SK": "ORDER#2026-05-02#o456",
  "orderId": "o456",
  "totalAmount": 149.99
}
```

### Query User Orders

```text
PK = USER#u123
SK begins_with ORDER#
```

---

## Cheat Sheet

| Need | DynamoDB Feature |
|------|------------------|
| Fast lookup by ID | Partition key |
| Ordered records under one key | Sort key |
| Alternate query path | GSI |
| Auto-expire records | TTL |
| Change events | Streams |
| Variable traffic | On-demand capacity |
| Predictable traffic | Provisioned capacity |

---

## Hands-On Drills

1. List access patterns for an e-commerce order system.
2. Design partition and sort keys for users and orders.
3. Add a GSI to query orders by status.
4. Identify a possible hot partition in a leaderboard design.
5. Decide when TTL would be useful for session records.

---

## Real-World Scenarios And Failure Modes

- **Hot partitions**: One partition key receives too much traffic.
- **Unknown access patterns**: Leads to expensive scans or redesigns.
- **Overusing GSIs**: Adds cost and write overhead.
- **Large items**: Increase read and write costs.
- **Scan-heavy workloads**: Usually indicate the table is not modeled for the query.

---

## Interview Q&A

**Q1: What is DynamoDB?**  
> DynamoDB is a fully managed AWS NoSQL database for low-latency key-value and document access.

**Q2: What is the difference between a partition key and a sort key?**  
> The partition key distributes data. The sort key orders related items within the same partition.

**Q3: What is a GSI?**  
> A Global Secondary Index provides an alternate query path with its own key structure.

**Q4: Why are scans discouraged?**  
> Scans read many items and can become slow and expensive at scale.

**Q5: What is single-table design?**  
> Single-table design stores multiple entity types in one table using key patterns that support known access patterns.

---

## 🔗 Related Topics

- [NoSQL](NoSQL.md)
- [SQL](SQL.md)

---

*Last updated: May 2026*
