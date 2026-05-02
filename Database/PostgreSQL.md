# 🐘 PostgreSQL - Database

PostgreSQL is an open-source relational database known for correctness, extensibility, strong SQL support, and advanced data types.

---

## Introduction

PostgreSQL is commonly used for transactional applications, analytics-friendly workloads, geospatial systems, and applications that need rich relational modeling.

Key strengths:

- Standards-compliant SQL
- Strong transaction support
- Advanced indexing
- JSONB and semi-structured data support
- Extensibility through extensions

---

## Core Concepts

- **MVCC**: Multi-Version Concurrency Control lets readers and writers work concurrently.
- **Schema**: A namespace for tables, views, functions, and other objects.
- **JSONB**: Binary JSON storage that supports indexing and efficient querying.
- **Extension**: A package that adds database features, such as `pg_trgm` or `PostGIS`.
- **Execution Plan**: The database strategy for running a query.

---

## Main Content

### Data Types

PostgreSQL supports common relational types and advanced types:

- Numeric: `integer`, `bigint`, `numeric`
- Text: `text`, `varchar`
- Time: `timestamp`, `timestamptz`, `date`
- Structured: `jsonb`, arrays, composite types
- Network and UUID: `inet`, `uuid`

### Indexes

| Index Type | Use Case |
|------------|----------|
| B-tree | Equality and range queries |
| GIN | JSONB, arrays, full-text search |
| GiST | Geospatial and similarity search |
| BRIN | Large ordered tables |

### MVCC And Transactions

PostgreSQL uses MVCC to avoid many read/write conflicts. Old row versions remain available until cleanup, which is why vacuuming matters.

### Query Optimization

Use `EXPLAIN` to see the plan and `EXPLAIN ANALYZE` to run the query and inspect actual execution.

---

## Trade-Offs And Comparisons

| PostgreSQL | MySQL | When To Prefer |
|------------|-------|----------------|
| Rich SQL features | Simpler operational profile in many stacks | PostgreSQL for complex queries and correctness-heavy apps |
| Strong JSONB support | Common in web hosting and legacy apps | MySQL for common LAMP-style workloads |
| Many advanced index types | InnoDB is mature and widely used | PostgreSQL for advanced indexing needs |

---

## Practical Examples

### JSONB Query

```sql
CREATE TABLE events (
    id BIGSERIAL PRIMARY KEY,
    payload JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_events_payload_type
ON events USING GIN (payload);

SELECT *
FROM events
WHERE payload @> '{"type": "user_signup"}';
```

### Analyze A Query

```sql
EXPLAIN ANALYZE
SELECT *
FROM orders
WHERE customer_id = 42
ORDER BY created_at DESC
LIMIT 10;
```

---

## Cheat Sheet

| Task | PostgreSQL Command |
|------|--------------------|
| List databases | `\l` |
| Connect to database | `\c database_name` |
| List tables | `\dt` |
| Describe table | `\d table_name` |
| Show query plan | `EXPLAIN SELECT ...` |
| Show actual execution | `EXPLAIN ANALYZE SELECT ...` |
| Create JSONB index | `CREATE INDEX ... USING GIN (jsonb_column);` |

---

## Hands-On Drills

1. Create a table with `jsonb` metadata and query nested fields.
2. Compare `EXPLAIN` output before and after adding an index.
3. Create a partial index for active users only.
4. Test a transaction with `BEGIN`, `COMMIT`, and `ROLLBACK`.
5. Use `ON CONFLICT` to implement an upsert.

---

## Real-World Scenarios And Failure Modes

- **Table bloat**: Heavy updates can leave dead row versions until vacuum cleans them.
- **Missing indexes**: Can cause sequential scans on large tables.
- **Bad JSONB usage**: JSONB is useful, but not every relational model should become a document.
- **Long-running transactions**: Can prevent cleanup and increase bloat.
- **Misread `EXPLAIN ANALYZE`**: It executes the query, so avoid using it casually with destructive statements.

---

## Interview Q&A

**Q1: What is PostgreSQL?**  
> PostgreSQL is an open-source relational database with strong SQL support, transactions, extensibility, and advanced data types.

**Q2: What is MVCC?**  
> MVCC allows concurrent access by keeping multiple row versions so readers do not always block writers.

**Q3: What is JSONB used for?**  
> JSONB stores semi-structured JSON data in a binary format that can be indexed and queried efficiently.

**Q4: What is the difference between `EXPLAIN` and `EXPLAIN ANALYZE`?**  
> `EXPLAIN` shows the planned query strategy. `EXPLAIN ANALYZE` runs the query and shows actual execution metrics.

**Q5: What is `ON CONFLICT` used for?**  
> It handles insert conflicts, commonly for upsert behavior.

---

## 🔗 Related Topics

- [SQL](SQL.md)
- [MySQL](MySQL.md)
- [NoSQL](NoSQL.md)

---

*Last updated: May 2026*
