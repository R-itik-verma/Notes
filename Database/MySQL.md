# 🐬 MySQL - Database

MySQL is a widely used open-source relational database commonly found in web applications, content platforms, and business systems.

---

## Introduction

MySQL is popular because it is mature, fast for common workloads, widely hosted, and supported by a large ecosystem. It is often used with application frameworks and backend services.

Common use cases:

- Web application data storage
- Content management systems
- E-commerce systems
- Read-heavy business applications

---

## Core Concepts

- **InnoDB**: The default storage engine with transactions, row-level locking, and foreign keys.
- **Storage Engine**: The component that handles table storage and retrieval.
- **Clustered Index**: In InnoDB, table data is organized by the primary key.
- **Replication**: Copying data from one MySQL server to another.
- **Binary Log**: A log of changes used for replication and recovery.

---

## Main Content

### InnoDB

InnoDB is the standard choice for most MySQL applications because it supports ACID transactions, crash recovery, and row-level locking.

### Indexes

MySQL commonly uses B-tree indexes for filtering, sorting, and joins. Composite indexes are useful when queries filter by multiple columns.

### Transactions And Locking

Transactions group changes into a single reliable unit. Locking protects data correctness but can create contention if transactions are long or queries are poorly indexed.

### Replication Basics

Replication is often used for read scaling, backups, and high availability. Replicas can lag behind the primary server.

---

## Trade-Offs And Comparisons

| MySQL | PostgreSQL | When To Prefer |
|-------|------------|----------------|
| Very common in web stacks | More advanced SQL features | MySQL for common web workloads |
| Mature InnoDB engine | Richer type and extension system | PostgreSQL for complex relational modeling |
| Simple to host in many environments | Strong JSONB and indexing features | MySQL when ecosystem support is the deciding factor |

---

## Practical Examples

### Create A Table With InnoDB

```sql
CREATE TABLE products (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(150) NOT NULL,
    sku VARCHAR(64) NOT NULL UNIQUE,
    price DECIMAL(10, 2) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE = InnoDB;
```

### Composite Index

```sql
CREATE INDEX idx_orders_customer_created
ON orders (customer_id, created_at);

SELECT *
FROM orders
WHERE customer_id = 42
ORDER BY created_at DESC
LIMIT 20;
```

---

## Cheat Sheet

| Task | MySQL Command |
|------|---------------|
| Show databases | `SHOW DATABASES;` |
| Use database | `USE database_name;` |
| Show tables | `SHOW TABLES;` |
| Describe table | `DESCRIBE table_name;` |
| Show indexes | `SHOW INDEX FROM table_name;` |
| Explain query | `EXPLAIN SELECT ...;` |
| Start transaction | `START TRANSACTION;` |

---

## Hands-On Drills

1. Create a table with an `AUTO_INCREMENT` primary key.
2. Add a composite index and inspect it with `SHOW INDEX`.
3. Use `EXPLAIN` on a query before and after indexing.
4. Run a transaction that updates two related rows.
5. Compare query performance with and without a selective `WHERE` clause.

---

## Real-World Scenarios And Failure Modes

- **Replica lag**: Reads from replicas may return stale data.
- **Poor primary key choice**: Can affect InnoDB storage layout and performance.
- **Missing index on foreign key lookups**: Can make joins slow.
- **Long transactions**: Can hold locks and block other writes.
- **Implicit type conversion**: Can prevent index usage or produce surprising comparisons.

---

## Interview Q&A

**Q1: What is MySQL?**  
> MySQL is an open-source relational database widely used for web and business applications.

**Q2: What is InnoDB?**  
> InnoDB is MySQL's default transactional storage engine with row-level locking and foreign key support.

**Q3: What is a composite index?**  
> A composite index is an index on multiple columns, useful when queries filter or sort by those columns together.

**Q4: What is replication lag?**  
> Replication lag happens when a replica has not yet applied all changes from the primary database.

**Q5: Why should transactions be short?**  
> Short transactions reduce lock duration, contention, and the chance of blocking other queries.

---

## 🔗 Related Topics

- [SQL](SQL.md)
- [PostgreSQL](PostgreSQL.md)
- [NoSQL](NoSQL.md)

---

*Last updated: May 2026*
