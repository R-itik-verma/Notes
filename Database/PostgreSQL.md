# 🐘 PostgreSQL - Database

PostgreSQL is an open-source relational database known for correctness, strong SQL support, extensibility, MVCC, advanced indexing, and rich data types.

---

## Introduction

PostgreSQL is a strong default choice for applications that need relational modeling, complex queries, transactions, JSON support, geospatial features, full-text search, and dependable correctness.

Use PostgreSQL when:

- You need complex joins, CTEs, and window functions.
- You need strong constraints and transactional correctness.
- You need advanced data types such as `jsonb`, arrays, ranges, or `uuid`.
- You need extensions such as `PostGIS`, `pg_trgm`, or full-text search.
- You want excellent query inspection through `EXPLAIN`.

---

## Core Concepts

| Concept | Meaning |
|---------|---------|
| MVCC | Multi-Version Concurrency Control; readers and writers can work concurrently |
| Schema | Namespace for database objects such as tables, views, and functions |
| Transaction | Atomic group of SQL statements |
| WAL | Write-Ahead Log used for durability and replication |
| Vacuum | Cleanup process for dead row versions |
| Extension | Installable feature package |
| JSONB | Binary JSON format that can be indexed and queried |
| Sequence | Object used to generate incrementing values |
| Role | User or group-like permission identity |

### Common Data Types

| Type | Use |
|------|-----|
| `smallint`, `integer`, `bigint` | Whole numbers |
| `numeric(p, s)` | Exact decimal values, good for money |
| `real`, `double precision` | Approximate numeric values |
| `text` | Variable-length string |
| `varchar(n)` | String with max length |
| `boolean` | `true` or `false` |
| `date` | Calendar date |
| `timestamp` | Date and time without timezone |
| `timestamptz` | Date and time with timezone awareness |
| `uuid` | UUID values |
| `jsonb` | Binary JSON |
| `text[]` | Array of text values |

---

## Main Content

### PostgreSQL Strengths

| Feature | Why It Matters |
|---------|----------------|
| MVCC | Better concurrency for many workloads |
| JSONB | Mix relational and document-style data |
| Advanced indexes | Tune specific query shapes |
| Extensions | Add features without changing database engine |
| Strong constraints | Keep invalid data out |
| `EXPLAIN ANALYZE` | Understand real query behavior |
| CTEs and window functions | Express complex queries clearly |

### Index Types

| Index Type | Best For | Example |
|------------|----------|---------|
| B-tree | Equality, ranges, sorting | `email`, `created_at` |
| Hash | Equality only | Rarely needed manually |
| GIN | JSONB, arrays, full-text search | `payload jsonb` |
| GiST | Geospatial, ranges, similarity | PostGIS geometry |
| SP-GiST | Partitioned search structures | Specialized search |
| BRIN | Very large naturally ordered tables | Logs by timestamp |

### Useful Index Patterns

| Pattern | Use |
|---------|-----|
| Single-column index | Frequent filter on one column |
| Composite index | Queries filter/sort by multiple columns |
| Partial index | Index only rows matching condition |
| Unique index | Enforce uniqueness |
| Expression index | Index computed expression |
| Covering index | Include columns to avoid extra table reads |

### MVCC And Vacuum

PostgreSQL updates create new row versions instead of overwriting rows in place. Old versions are cleaned later by vacuum.

Important terms:

- **Dead tuple**: Old row version no longer visible to active transactions.
- **Autovacuum**: Background process that cleans dead tuples.
- **Bloat**: Extra storage from old row versions and index growth.
- **Long transaction**: Can prevent cleanup because old row versions may still be needed.

### Query Planning

| Tool | Use |
|------|-----|
| `EXPLAIN` | Shows estimated query plan without running query |
| `EXPLAIN ANALYZE` | Runs query and shows actual timings |
| `EXPLAIN (ANALYZE, BUFFERS)` | Adds buffer/cache read details |
| `pg_stat_statements` | Tracks query performance across executions |

### Transactions

| Command | Use |
|---------|-----|
| `BEGIN` | Start transaction |
| `COMMIT` | Save changes |
| `ROLLBACK` | Undo changes |
| `SAVEPOINT name` | Create rollback point |
| `ROLLBACK TO SAVEPOINT name` | Undo part of transaction |

---

## Trade-Offs And Comparisons

| PostgreSQL Choice | Benefit | Trade-Off |
|-------------------|---------|-----------|
| JSONB | Flexible nested data with indexing | Can become messy if used instead of relational design |
| Many indexes | Faster reads | Slower writes and higher storage |
| UUID keys | Distributed ID generation | Larger indexes than integers |
| `timestamptz` | Safer timestamp handling | Requires timezone understanding |
| Partial indexes | Smaller, targeted indexes | Only help matching queries |
| Extensions | Powerful features | Operational compatibility must be checked |

### PostgreSQL Vs MySQL

| Area | PostgreSQL | MySQL |
|------|------------|-------|
| SQL features | Very rich | Strong for common workloads |
| JSON support | Excellent `jsonb` | Good JSON support |
| Extensions | Major strength | More limited |
| Default engine | PostgreSQL engine | InnoDB |
| Complex queries | Often preferred | Works well, sometimes less expressive |
| Common usage | Apps, analytics-adjacent workloads, GIS | Web apps, CMS, e-commerce |

---

## Practical Examples

### Create A Table With UUID And JSONB

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;

CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email TEXT NOT NULL UNIQUE,
    profile JSONB NOT NULL DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### JSONB Query And Index

```sql
CREATE INDEX idx_users_profile_gin
ON users USING GIN (profile);

SELECT id, email
FROM users
WHERE profile @> '{"plan": "pro"}';
```

### Partial Index

```sql
CREATE INDEX idx_orders_active_customer
ON orders (customer_id, created_at DESC)
WHERE status IN ('pending', 'paid');
```

### Upsert With `ON CONFLICT`

```sql
INSERT INTO users (email, profile)
VALUES ('asha@example.com', '{"plan": "free"}')
ON CONFLICT (email)
DO UPDATE SET
    profile = EXCLUDED.profile;
```

### Query Plan

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM orders
WHERE customer_id = 42
ORDER BY created_at DESC
LIMIT 10;
```

### Window Function

```sql
SELECT
    customer_id,
    id AS order_id,
    total_amount,
    RANK() OVER (
        PARTITION BY customer_id
        ORDER BY total_amount DESC
    ) AS customer_order_rank
FROM orders;
```

---

## Cheat Sheet

### `psql` Commands

| Task | Command |
|------|---------|
| List databases | `\l` |
| Connect database | `\c database_name` |
| List schemas | `\dn` |
| List tables | `\dt` |
| Describe table | `\d table_name` |
| List indexes | `\di` |
| List functions | `\df` |
| Show query timing | `\timing` |
| Run SQL file | `\i file.sql` |
| Quit | `\q` |

### Common PostgreSQL Syntax

| Task | Syntax |
|------|--------|
| Auto ID | `BIGSERIAL PRIMARY KEY` |
| UUID default | `UUID DEFAULT gen_random_uuid()` |
| Current timestamp | `now()` |
| JSONB contains | `payload @> '{"type": "x"}'` |
| Get JSON field | `payload -> 'user'` |
| Get JSON text | `payload ->> 'email'` |
| Array contains | `tags @> ARRAY['sql']` |
| Upsert | `ON CONFLICT (...) DO UPDATE` |
| Cast | `'123'::integer` |
| Limit | `LIMIT 10 OFFSET 20` |

### Monitoring Queries

| Need | Query |
|------|-------|
| Active queries | `SELECT * FROM pg_stat_activity;` |
| Table sizes | `SELECT pg_size_pretty(pg_total_relation_size('table_name'));` |
| Index usage | Check `pg_stat_user_indexes` |
| Installed extensions | `SELECT * FROM pg_extension;` |

---

## Hands-On Drills

1. Create a table using `uuid` as the primary key.
2. Store JSONB profile data and query a nested property.
3. Create a GIN index and compare `EXPLAIN` output before and after.
4. Create a partial index for active orders only.
5. Use `ON CONFLICT` to implement upsert by email.
6. Use `EXPLAIN (ANALYZE, BUFFERS)` on a slow query.
7. Create a transaction with a `SAVEPOINT`.
8. Use a window function to rank orders per customer.
9. Compare `timestamp` and `timestamptz`.
10. Explain why long transactions can cause bloat.

---

## Real-World Scenarios And Failure Modes

| Scenario | Symptom | Fix |
|----------|---------|-----|
| Missing index | Slow sequential scan | Add targeted index |
| Table bloat | Growing table, slower scans | Tune autovacuum, avoid long transactions |
| Bad JSONB modeling | Hard queries and inconsistent shapes | Move stable fields to columns |
| Unused indexes | Extra write overhead | Remove after checking usage |
| Wrong timestamp type | Timezone bugs | Prefer `timestamptz` for events |
| Long-running transaction | Vacuum cannot clean old rows | Keep transactions short |
| Lock contention | Queries waiting | Inspect locks and reduce transaction scope |
| `EXPLAIN ANALYZE` misuse | Accidentally runs expensive query | Use plain `EXPLAIN` first |
| Large offset pagination | Slow deep pages | Use keyset pagination |

---

## Interview Q&A

**Q1: What is PostgreSQL?**  
> PostgreSQL is an open-source relational database with strong SQL support, ACID transactions, extensibility, and advanced data types.

**Q2: What is MVCC?**  
> MVCC keeps multiple row versions so readers and writers can operate concurrently without many direct conflicts.

**Q3: Why does PostgreSQL need vacuum?**  
> Updates and deletes leave old row versions. Vacuum removes dead tuples so storage and indexes do not grow unnecessarily.

**Q4: What is JSONB?**  
> JSONB is PostgreSQL's binary JSON format. It can be queried and indexed efficiently.

**Q5: What is the difference between `EXPLAIN` and `EXPLAIN ANALYZE`?**  
> `EXPLAIN` estimates the plan. `EXPLAIN ANALYZE` runs the query and reports actual execution.

**Q6: What is a partial index?**  
> An index that only includes rows matching a condition.

**Q7: What is `ON CONFLICT`?**  
> PostgreSQL syntax for handling insert conflicts, commonly used for upsert.

**Q8: What is a GIN index good for?**  
> JSONB, arrays, and full-text search.

**Q9: Why prefer `timestamptz` for event times?**  
> It stores an absolute point in time and avoids many timezone interpretation bugs.

**Q10: When should you avoid JSONB?**  
> Avoid JSONB for stable, heavily queried relational fields that need constraints and joins.

---

## 🔗 Related Topics

- [SQL](SQL.md)
- [MySQL](MySQL.md)
- [NoSQL](NoSQL.md)
- [DynamoDB](DynamoDB.md)

---

*Last updated: May 2026*
