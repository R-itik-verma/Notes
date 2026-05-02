# ⚡ DynamoDB - Database

DynamoDB is a fully managed AWS NoSQL database for predictable, low-latency key-value and document access at scale.

---

## Introduction

DynamoDB works best when access patterns are known before modeling. It is not designed for arbitrary joins or ad hoc SQL-style exploration. It is designed for direct key-based access, high availability, and managed scaling.

Use DynamoDB when:

- You are building on AWS and want a managed database.
- Access patterns are known and stable.
- You need low-latency reads and writes at high scale.
- Data can be modeled by partition key and sort key.
- Denormalization is acceptable.
- Serverless integration matters.

Avoid DynamoDB when:

- You need complex joins.
- You need many ad hoc queries.
- Access patterns are unknown.
- You need relational constraints.
- You cannot tolerate careful key design.

---

## Core Concepts

| Concept | Meaning |
|---------|---------|
| Table | Collection of items |
| Item | Single record in a table |
| Attribute | Field on an item |
| Partition key | Required key used to distribute data |
| Sort key | Optional key used to order items within a partition |
| Primary key | Partition key alone or partition key plus sort key |
| GSI | Global Secondary Index with separate key schema |
| LSI | Local Secondary Index using same partition key as base table |
| TTL | Time To Live for automatic expiration |
| Stream | Change log of table item modifications |
| RCU | Read Capacity Unit |
| WCU | Write Capacity Unit |

### Primary Key Types

| Key Type | Structure | Use |
|----------|-----------|-----|
| Simple key | Partition key only | Direct lookup by ID |
| Composite key | Partition key + sort key | One-to-many access patterns |

### Example Key Patterns

| Entity | PK | SK |
|--------|----|----|
| User profile | `USER#u123` | `PROFILE` |
| User order | `USER#u123` | `ORDER#2026-05-02#o456` |
| Product metadata | `PRODUCT#p100` | `META` |
| Product review | `PRODUCT#p100` | `REVIEW#2026-05-02#r900` |

---

## Main Content

### Access Pattern First Design

Start with a table like this:

| Access Pattern | Key Design |
|----------------|------------|
| Get user profile | `PK = USER#id`, `SK = PROFILE` |
| List user orders | `PK = USER#id`, `SK begins_with ORDER#` |
| Get product | `PK = PRODUCT#id`, `SK = META` |
| List product reviews | `PK = PRODUCT#id`, `SK begins_with REVIEW#` |
| Query orders by status | GSI with `GSI1PK = STATUS#status` |

If an access pattern is missing from the design, DynamoDB will usually require a scan or a new index/read model.

### Partition Key

Good partition keys:

- Have high cardinality.
- Spread traffic evenly.
- Match important lookup patterns.
- Avoid single values that receive huge traffic.

Risky partition keys:

- `status` when most records are `active`.
- `country` when one country dominates traffic.
- `date` if all writes go to today.
- A celebrity user ID if traffic is extremely concentrated.

### Sort Key

Sort keys support:

- Ordering items within a partition.
- Prefix queries with `begins_with`.
- Time-ordered access.
- Multiple entity types in one partition.

Common sort key patterns:

| Pattern | Use |
|---------|-----|
| `PROFILE` | Single profile record |
| `ORDER#2026-05-02#o123` | Time-sortable orders |
| `COMMENT#2026-05-02T10:00:00Z#c1` | Time-sortable comments |
| `ROLE#admin` | Category-like related record |

### Indexes

| Index | Key Schema | Use | Notes |
|-------|------------|-----|-------|
| GSI | Different partition key and optional sort key | Alternate access pattern | Eventually consistent by default |
| LSI | Same partition key, different sort key | Alternate ordering in same partition | Must be created with table |

### Capacity Modes

| Mode | Best For | Trade-Off |
|------|----------|-----------|
| On-demand | Unknown or spiky traffic | Simpler, can cost more |
| Provisioned | Predictable traffic | Requires capacity planning |

### Read Consistency

| Read Type | Meaning |
|-----------|---------|
| Eventually consistent | May return stale data briefly |
| Strongly consistent | Returns latest committed data from base table or LSI |

GSIs do not support strongly consistent reads.

### Single-Table Design

Single-table design stores multiple entity types in one table. The goal is to answer application queries with few requests.

Benefits:

- Fewer network calls.
- Efficient access for known patterns.
- Co-located related items.

Costs:

- Harder to understand.
- Requires careful key naming.
- Changes are harder if access patterns change.
- Denormalized data needs update strategy.

---

## Trade-Offs And Comparisons

| DynamoDB Choice | Benefit | Trade-Off |
|-----------------|---------|-----------|
| Single-table design | Efficient known queries | More complex modeling |
| Multiple tables | Easier mental model | More requests and duplicated access logic |
| On-demand capacity | Simple scaling | Potentially higher cost |
| Provisioned capacity | Cost control | Capacity planning required |
| GSI | Supports alternate queries | Extra write cost and eventual consistency |
| Denormalization | Fast reads | More complex updates |
| Strong reads | Latest data | Higher read cost and not available on GSI |

### DynamoDB Vs Relational Database

| Need | DynamoDB | Relational Database |
|------|----------|---------------------|
| Key-based lookup | Excellent | Good |
| Complex joins | Poor fit | Excellent |
| Ad hoc queries | Poor fit | Good |
| Managed AWS scale | Excellent | Depends on service |
| Strict constraints | App-managed | Database-enforced |
| Access-pattern modeling | Required | Helpful but less strict |

---

## Practical Examples

### Single-Table User Profile

```json
{
  "PK": "USER#u123",
  "SK": "PROFILE",
  "entityType": "User",
  "name": "Asha",
  "email": "asha@example.com",
  "createdAt": "2026-05-02T10:00:00Z"
}
```

### User Order Item

```json
{
  "PK": "USER#u123",
  "SK": "ORDER#2026-05-02#o456",
  "entityType": "Order",
  "orderId": "o456",
  "status": "PAID",
  "totalAmount": 149.99,
  "GSI1PK": "STATUS#PAID",
  "GSI1SK": "2026-05-02#o456"
}
```

### Query User Orders

```text
Operation: Query
KeyConditionExpression:
  PK = "USER#u123"
  AND begins_with(SK, "ORDER#")
```

### Query Orders By Status Using GSI

```text
Index: GSI1
GSI1PK = "STATUS#PAID"
GSI1SK between "2026-05-01" and "2026-05-31"
```

### Conditional Write

```text
PutItem condition:
  attribute_not_exists(PK)

Purpose:
  Create item only if it does not already exist.
```

### TTL Attribute

```json
{
  "PK": "SESSION#s123",
  "SK": "META",
  "userId": "u123",
  "expiresAt": 1770000000
}
```

TTL values are stored as Unix epoch seconds.

---

## Cheat Sheet

### Operation Selection

| Need | Operation |
|------|-----------|
| Get one item by full key | `GetItem` |
| Get multiple known keys | `BatchGetItem` |
| Find items by partition key | `Query` |
| Read many unrelated items | `Scan` |
| Create or replace item | `PutItem` |
| Modify existing item | `UpdateItem` |
| Delete item | `DeleteItem` |
| Atomic multi-item write | `TransactWriteItems` |

### Query Vs Scan

| Operation | Meaning | Scale |
|-----------|---------|-------|
| `Query` | Reads items with same partition key or index key | Preferred |
| `Scan` | Reads every item or large parts of table | Avoid for core paths |

### Key Design Rules

| Rule | Reason |
|------|--------|
| Use high-cardinality partition keys | Spread load |
| Avoid hot keys | Prevent throttling |
| Use sort key prefixes | Support multiple query types |
| Keep item size controlled | Reduce cost and latency |
| Add GSIs only for real access patterns | Avoid unnecessary write cost |
| Prefer query over scan | Scale predictably |

### Common Prefixes

| Prefix | Meaning |
|--------|---------|
| `USER#` | User entity |
| `ORDER#` | Order entity |
| `PRODUCT#` | Product entity |
| `STATUS#` | Status lookup |
| `ORG#` | Organization or tenant |
| `SESSION#` | Session entity |

---

## Hands-On Drills

1. List access patterns for a shopping cart application.
2. Design keys for user profile and user orders.
3. Add a GSI for querying orders by status.
4. Identify hot partition risk in a leaderboard.
5. Model sessions with TTL.
6. Decide whether a query needs base table, GSI, or redesign.
7. Explain why `Scan` is not acceptable for a checkout flow.
8. Create sort key prefixes for comments, likes, and metadata.
9. Compare single-table and multi-table design for an e-commerce system.
10. Explain how duplicated user display names should be updated.

---

## Real-World Scenarios And Failure Modes

| Scenario | Symptom | Fix |
|----------|---------|-----|
| Hot partition | Throttling for one key | Add distribution or redesign key |
| Unknown access pattern | Requires scan | Add GSI or redesign table |
| Overuse of GSIs | Higher write cost | Keep only necessary indexes |
| Large item | High cost and latency | Split item by access pattern |
| GSI stale read | Newly written item missing from GSI query | Design for eventual consistency |
| Bad partition key | Uneven throughput | Use high-cardinality key |
| Scan in API | Latency grows with table size | Use `Query` |
| Single-table confusion | Hard maintenance | Use strict naming conventions and docs |
| Uncontrolled item growth | Item size limit risk | Store large data elsewhere |

---

## Interview Q&A

**Q1: What is DynamoDB?**  
> DynamoDB is a fully managed AWS NoSQL database for low-latency key-value and document workloads.

**Q2: What is a partition key?**  
> The partition key determines where data is stored and is required for item distribution.

**Q3: What is a sort key?**  
> A sort key orders items within the same partition and enables range or prefix queries.

**Q4: What is a GSI?**  
> A Global Secondary Index supports an alternate query pattern using different keys.

**Q5: What is an LSI?**  
> A Local Secondary Index uses the same partition key as the table but a different sort key.

**Q6: Why are scans bad?**  
> Scans read large portions of the table and become slow and expensive at scale.

**Q7: What is single-table design?**  
> A DynamoDB modeling approach where multiple entity types are stored in one table using key patterns.

**Q8: What causes hot partitions?**  
> Too many reads or writes targeting the same partition key.

**Q9: Can DynamoDB do joins?**  
> DynamoDB does not support relational joins. Data is usually denormalized or fetched through multiple queries.

**Q10: Are GSI reads strongly consistent?**  
> No. GSI reads are eventually consistent.

**Q11: What is TTL?**  
> Time To Live automatically expires items using an epoch-seconds timestamp attribute.

**Q12: When should you not use DynamoDB?**  
> Avoid DynamoDB for complex relational queries, unknown access patterns, and heavy ad hoc analytics.

---

## 🔗 Related Topics

- [NoSQL](NoSQL.md)
- [SQL](SQL.md)
- [PostgreSQL](PostgreSQL.md)
- [MySQL](MySQL.md)

---

*Last updated: May 2026*
