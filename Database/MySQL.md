# 🐬 MySQL - Database

MySQL is a widely used open-source relational database commonly used in web applications, CMS platforms, e-commerce systems, and traditional backend services.

---

## Introduction

MySQL is popular because it is mature, fast for common workloads, widely supported, and available in many managed database platforms. Most modern MySQL applications use the InnoDB storage engine.

Use MySQL when:

- You need a reliable relational database for common application workloads.
- Your framework, hosting platform, or existing system already uses MySQL.
- You need transactions, indexes, and replication with a broad support ecosystem.
- You are building read-heavy web applications with predictable query patterns.

---

## Core Concepts

| Concept | Meaning |
|---------|---------|
| InnoDB | Default transactional storage engine |
| Storage engine | Component responsible for storing and retrieving table data |
| Clustered index | InnoDB stores table rows organized by primary key |
| Secondary index | Index that points back to the primary key |
| Binary log | Log of changes used for replication and recovery |
| Replica | Server that copies data from a primary |
| Replication lag | Delay between primary changes and replica visibility |
| Isolation level | Rule controlling transaction visibility |

### Common Data Types

| Type | Use |
|------|-----|
| `INT`, `BIGINT` | Whole numbers |
| `DECIMAL(p, s)` | Exact decimal values, good for money |
| `VARCHAR(n)` | Variable-length string |
| `TEXT` | Long text |
| `BOOLEAN` | Alias commonly represented as tiny integer |
| `DATE` | Date |
| `DATETIME` | Date and time |
| `TIMESTAMP` | Timestamp with MySQL-specific timezone behavior |
| `JSON` | JSON document data |

---

## Main Content

### InnoDB

InnoDB supports:

- ACID transactions
- Row-level locking
- Foreign keys
- Crash recovery
- Clustered primary key storage
- MVCC-like consistent reads

Primary key choice matters in InnoDB because the table is physically organized around the primary key. Small, stable, increasing primary keys are often efficient.

### Indexes

| Index Type | Use |
|------------|-----|
| Primary index | Row identity and clustered storage |
| Unique index | Enforce uniqueness |
| Secondary index | Speed lookup by non-primary column |
| Composite index | Support multi-column filters and sorting |
| Full-text index | Text search |
| Prefix index | Index part of long string |

### Composite Index Order

For an index on `(customer_id, status, created_at)`:

| Query Filter | Uses Index Well? |
|--------------|------------------|
| `customer_id = ?` | Yes |
| `customer_id = ? AND status = ?` | Yes |
| `status = ?` | Not usually |
| `customer_id = ? ORDER BY created_at` | Partially; status gap matters |

Rule: composite indexes work best from the leftmost column onward.

### Transactions And Locking

| Concept | Meaning |
|---------|---------|
| Row lock | Locks specific rows touched by query |
| Gap lock | Locks gaps between index records in some isolation levels |
| Deadlock | Two transactions wait on each other |
| Autocommit | Each statement commits automatically unless transaction started |

### Replication

Replication is used for:

- Read scaling
- Backups
- Disaster recovery
- High availability

Replica reads can be stale because replication is usually asynchronous.

---

## Trade-Offs And Comparisons

| Choice | Benefit | Trade-Off |
|--------|---------|-----------|
| Auto-increment primary key | Compact and insert-friendly | Can reveal growth and is not globally unique |
| UUID primary key | Globally unique | Larger and can fragment indexes |
| Read replica | Offload reads | Replica lag and consistency complexity |
| Many secondary indexes | Faster reads | Slower writes and more storage |
| Foreign keys | Strong integrity | More migration/load complexity |
| Denormalization | Faster reads | More update complexity |

### MySQL Vs PostgreSQL

| Area | MySQL | PostgreSQL |
|------|-------|------------|
| Common fit | Web apps, CMS, e-commerce | Complex relational apps, advanced SQL |
| Storage engine | InnoDB is standard | Single integrated engine |
| JSON | Good JSON support | Strong `jsonb` support |
| Extensions | More limited | Major feature |
| Query features | Good for common workloads | Richer SQL feature set |
| Operational ecosystem | Very broad | Very broad and growing |

---

## Practical Examples

### Create A Table With InnoDB

```sql
CREATE TABLE products (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(150) NOT NULL,
    sku VARCHAR(64) NOT NULL UNIQUE,
    price DECIMAL(10, 2) NOT NULL,
    stock_quantity INT NOT NULL DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE = InnoDB;
```

### Composite Index For A Common Query

```sql
CREATE INDEX idx_orders_customer_status_created
ON orders (customer_id, status, created_at);

SELECT id, total_amount, created_at
FROM orders
WHERE customer_id = 42
  AND status = 'paid'
ORDER BY created_at DESC
LIMIT 20;
```

### Transaction

```sql
START TRANSACTION;

UPDATE products
SET stock_quantity = stock_quantity - 1
WHERE id = 10
  AND stock_quantity > 0;

INSERT INTO order_items (order_id, product_id, quantity)
VALUES (1001, 10, 1);

COMMIT;
```

### Explain Query

```sql
EXPLAIN
SELECT *
FROM orders
WHERE customer_id = 42
ORDER BY created_at DESC
LIMIT 20;
```

### JSON Query

```sql
SELECT id, JSON_EXTRACT(profile, '$.plan') AS plan
FROM users
WHERE JSON_EXTRACT(profile, '$.plan') = 'pro';
```

---

## Cheat Sheet

### MySQL Shell Commands

| Task | Command |
|------|---------|
| Login | `mysql -u user -p` |
| Show databases | `SHOW DATABASES;` |
| Use database | `USE database_name;` |
| Show tables | `SHOW TABLES;` |
| Describe table | `DESCRIBE table_name;` |
| Show create table | `SHOW CREATE TABLE table_name;` |
| Show indexes | `SHOW INDEX FROM table_name;` |
| Show process list | `SHOW PROCESSLIST;` |
| Show variables | `SHOW VARIABLES LIKE 'name';` |

### Common Syntax

| Task | Syntax |
|------|--------|
| Auto ID | `BIGINT PRIMARY KEY AUTO_INCREMENT` |
| Current timestamp | `CURRENT_TIMESTAMP` |
| Upsert | `INSERT ... ON DUPLICATE KEY UPDATE ...` |
| Limit | `LIMIT 20 OFFSET 40` |
| Explain | `EXPLAIN SELECT ...` |
| Start transaction | `START TRANSACTION;` |
| Commit | `COMMIT;` |
| Rollback | `ROLLBACK;` |

### Query Tuning Checklist

| Check | Why |
|-------|-----|
| Is there a selective `WHERE` clause? | Avoid scanning unnecessary rows |
| Does an index match the filter? | Improve lookup |
| Does index order match query order? | Avoid extra sort |
| Are functions applied to indexed columns? | May prevent index use |
| Are data types consistent? | Avoid implicit conversion |
| Is the query selecting only needed columns? | Reduce IO |

---

## Hands-On Drills

1. Create an InnoDB table with `AUTO_INCREMENT`.
2. Add a unique index to `email` or `sku`.
3. Create a composite index and test leftmost-prefix behavior.
4. Use `EXPLAIN` to compare indexed and non-indexed queries.
5. Write a transaction that prevents negative stock.
6. Simulate a duplicate key and handle it with upsert.
7. Explain why replica reads may be stale.
8. Identify whether a query can use `(customer_id, status, created_at)`.
9. Compare `DELETE`, `TRUNCATE`, and soft delete behavior.
10. Explain why UUID primary keys can affect InnoDB performance.

---

## Real-World Scenarios And Failure Modes

| Scenario | Symptom | Prevention |
|----------|---------|------------|
| Replica lag | User sees old data after write | Read-after-write from primary |
| Missing index | Slow query and high CPU | Add query-specific index |
| Wrong composite index order | Index not used effectively | Match leftmost query pattern |
| Long transaction | Lock waits and deadlocks | Keep transactions short |
| Implicit type conversion | Index skipped or wrong comparison | Match parameter and column types |
| Huge `OFFSET` | Slow pagination | Use keyset pagination |
| Random UUID primary key | Index fragmentation | Use ordered IDs or surrogate keys |
| Over-indexing | Slow writes | Remove unused indexes |
| Unbounded text columns | Large row reads | Select only needed columns |

---

## Interview Q&A

**Q1: What is MySQL?**  
> MySQL is an open-source relational database widely used for web and business applications.

**Q2: What is InnoDB?**  
> InnoDB is MySQL's default transactional storage engine with row-level locking, crash recovery, and foreign keys.

**Q3: Why does primary key choice matter in InnoDB?**  
> InnoDB stores table data clustered by primary key, so key size and insertion order affect storage and performance.

**Q4: What is the leftmost-prefix rule?**  
> A composite index is most useful when queries filter using columns from the left side of the index definition.

**Q5: What is replication lag?**  
> Replication lag is the delay between a write on the primary and that write becoming visible on a replica.

**Q6: What is a deadlock?**  
> A deadlock occurs when transactions wait on each other in a cycle. The database aborts one transaction to recover.

**Q7: What is `EXPLAIN` used for?**  
> It shows how MySQL plans to execute a query, including indexes and join strategy.

**Q8: How do indexes affect writes?**  
> Each write may need to update indexes, so too many indexes slow insert, update, and delete operations.

**Q9: What is `ON DUPLICATE KEY UPDATE`?**  
> MySQL syntax for updating an existing row when an insert conflicts with a unique or primary key.

**Q10: Why can functions on indexed columns be bad?**  
> They can prevent the optimizer from using the index efficiently.

---

## 🔗 Related Topics

- [SQL](SQL.md)
- [PostgreSQL](PostgreSQL.md)
- [NoSQL](NoSQL.md)
- [DynamoDB](DynamoDB.md)

---

*Last updated: May 2026*
