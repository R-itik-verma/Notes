# 📊 SQL - Database

SQL is the standard language for defining, querying, and modifying relational data. Use this note as a quick reference for syntax, joins, indexes, transactions, normalization, and interview preparation.

---

## Introduction

SQL is used when data has structure, relationships, constraints, and correctness requirements. Most backend applications, reporting systems, dashboards, finance systems, inventory systems, and business workflows rely on SQL directly or indirectly.

Use SQL when:

- Data is naturally relational.
- You need strong consistency and transactions.
- You need joins, grouping, filtering, and ad hoc queries.
- You want constraints enforced by the database.
- You need mature tooling for backups, reporting, and migrations.

---

## Core Concepts

| Concept | Meaning | Example |
|---------|---------|---------|
| Database | Container for schemas and tables | `app_db` |
| Table | Collection of rows with the same structure | `users` |
| Row | One record | One user |
| Column | One field in a row | `email` |
| Primary Key | Unique identifier for a row | `id` |
| Foreign Key | Reference to another table | `orders.customer_id` |
| Constraint | Rule enforced by database | `NOT NULL`, `UNIQUE` |
| Index | Lookup structure for faster reads | Index on `email` |
| View | Saved query exposed like a table | `active_users` |
| Transaction | Atomic group of statements | Transfer money |

### Keys

| Key Type | Purpose |
|----------|---------|
| Primary key | Uniquely identifies each row |
| Foreign key | Enforces relationship between tables |
| Candidate key | Any column set that could uniquely identify a row |
| Composite key | Key made from multiple columns |
| Surrogate key | Artificial key such as auto-increment ID or UUID |
| Natural key | Real-world value such as email or passport number |

### Constraints

| Constraint | Purpose |
|------------|---------|
| `NOT NULL` | Column must have a value |
| `UNIQUE` | No duplicate values |
| `PRIMARY KEY` | Unique and not null |
| `FOREIGN KEY` | Value must exist in referenced table |
| `CHECK` | Value must satisfy condition |
| `DEFAULT` | Value used when none is provided |

---

## Main Content

### SQL Command Categories

| Category | Full Form | Purpose | Examples |
|----------|-----------|---------|----------|
| DDL | Data Definition Language | Define schema | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` |
| DML | Data Manipulation Language | Modify rows | `INSERT`, `UPDATE`, `DELETE` |
| DQL | Data Query Language | Read rows | `SELECT` |
| DCL | Data Control Language | Manage permissions | `GRANT`, `REVOKE` |
| TCL | Transaction Control Language | Manage transactions | `BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT` |

### Query Execution Order

Logical order is different from the written order:

| Step | Clause |
|------|--------|
| 1 | `FROM` |
| 2 | `JOIN` |
| 3 | `WHERE` |
| 4 | `GROUP BY` |
| 5 | Aggregates |
| 6 | `HAVING` |
| 7 | `SELECT` |
| 8 | `DISTINCT` |
| 9 | `ORDER BY` |
| 10 | `LIMIT` / `OFFSET` |

### Joins

| Join Type | Returns | Common Use |
|-----------|---------|------------|
| `INNER JOIN` | Matching rows from both tables | Orders with existing customers |
| `LEFT JOIN` | All left rows plus matching right rows | Users with or without orders |
| `RIGHT JOIN` | All right rows plus matching left rows | Less common; can usually rewrite as left join |
| `FULL OUTER JOIN` | All rows from both sides | Compare two datasets |
| `CROSS JOIN` | Cartesian product | Generate combinations |
| Self join | Table joined to itself | Employee-manager hierarchy |

### Aggregates

| Function | Purpose |
|----------|---------|
| `COUNT(*)` | Count rows |
| `COUNT(column)` | Count non-null values |
| `SUM(column)` | Add values |
| `AVG(column)` | Average values |
| `MIN(column)` | Smallest value |
| `MAX(column)` | Largest value |

### Window Functions

Window functions calculate across related rows without collapsing them like `GROUP BY`.

| Function | Purpose |
|----------|---------|
| `ROW_NUMBER()` | Unique sequence per partition |
| `RANK()` | Ranking with gaps |
| `DENSE_RANK()` | Ranking without gaps |
| `LAG()` | Previous row value |
| `LEAD()` | Next row value |
| `SUM(...) OVER` | Running or partitioned total |

### Normalization

| Form | Rule | Example Problem Avoided |
|------|------|-------------------------|
| 1NF | Atomic values, no repeating groups | Multiple phone numbers in one text field |
| 2NF | No partial dependency on composite key | Order item depending only on product ID |
| 3NF | No transitive dependency | Customer city stored through postal code incorrectly |

### Indexes

Indexes help the database find rows faster. They are most useful for columns used in `WHERE`, `JOIN`, `ORDER BY`, and sometimes `GROUP BY`.

Good index candidates:

- Foreign keys used in joins.
- High-cardinality columns used in filters.
- Columns used in common sort patterns.
- Composite indexes matching frequent query predicates.

Bad index candidates:

- Columns that change constantly.
- Low-cardinality columns alone, such as boolean flags.
- Columns rarely used in queries.
- Too many indexes on write-heavy tables.

### Transactions And ACID

| Property | Meaning |
|----------|---------|
| Atomicity | All operations succeed or none do |
| Consistency | Data moves from one valid state to another |
| Isolation | Concurrent transactions do not corrupt each other |
| Durability | Committed data survives crashes |

### Isolation Problems

| Problem | Meaning |
|---------|---------|
| Dirty read | Read uncommitted data from another transaction |
| Non-repeatable read | Same row gives different values in one transaction |
| Phantom read | Same query returns different row sets in one transaction |
| Lost update | Two writes overwrite each other unexpectedly |
| Deadlock | Transactions wait on each other forever until one is aborted |

---

## Trade-Offs And Comparisons

| Choice | Benefits | Costs | Use When |
|--------|----------|-------|----------|
| Normalization | Less duplication, stronger consistency | More joins | Data correctness matters |
| Denormalization | Faster reads, fewer joins | More duplication, harder updates | Read performance matters |
| Integer primary key | Small, fast, ordered | Can expose sequence size | Internal relational IDs |
| UUID primary key | Globally unique, safer for distributed creation | Larger indexes | Distributed systems |
| Index | Faster reads | Slower writes, more storage | Query is frequent and selective |
| Foreign key | Data integrity | Migration/load complexity | Relationship must be enforced |
| Soft delete | Keeps history | Queries must filter deleted rows | Audit/recovery required |
| Hard delete | Simple, saves space | Harder recovery | Data can be safely removed |

---

## Practical Examples

### Create Tables With Constraints

```sql
CREATE TABLE customers (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    status VARCHAR(20) NOT NULL DEFAULT 'active',
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CHECK (status IN ('active', 'inactive', 'blocked'))
);

CREATE TABLE orders (
    id BIGINT PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    total_amount DECIMAL(10, 2) NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'pending',
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (customer_id) REFERENCES customers(id),
    CHECK (total_amount >= 0)
);
```

### Filtering, Sorting, And Limiting

```sql
SELECT id, email, created_at
FROM customers
WHERE status = 'active'
ORDER BY created_at DESC
LIMIT 20;
```

### Join With Aggregation

```sql
SELECT
    c.id,
    c.name,
    COUNT(o.id) AS order_count,
    SUM(o.total_amount) AS lifetime_value
FROM customers c
LEFT JOIN orders o
    ON o.customer_id = c.id
GROUP BY c.id, c.name
HAVING COUNT(o.id) >= 3
ORDER BY lifetime_value DESC;
```

### Window Function

```sql
SELECT
    customer_id,
    id AS order_id,
    total_amount,
    ROW_NUMBER() OVER (
        PARTITION BY customer_id
        ORDER BY created_at DESC
    ) AS recent_order_rank
FROM orders;
```

### Transaction

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

UPDATE accounts
SET balance = balance + 100
WHERE id = 2;

COMMIT;
```

### Common Table Expression

```sql
WITH high_value_customers AS (
    SELECT customer_id
    FROM orders
    GROUP BY customer_id
    HAVING SUM(total_amount) > 1000
)
SELECT c.*
FROM customers c
INNER JOIN high_value_customers hvc
    ON hvc.customer_id = c.id;
```

---

## Cheat Sheet

### Query Templates

| Task | Pattern |
|------|---------|
| Read columns | `SELECT col1, col2 FROM table_name;` |
| Filter | `WHERE column = value` |
| Multiple filters | `WHERE a = 1 AND b = 2` |
| Pattern match | `WHERE name LIKE 'A%'` |
| Null check | `WHERE deleted_at IS NULL` |
| Sort | `ORDER BY created_at DESC` |
| Pagination | `LIMIT 20 OFFSET 40` |
| Group | `GROUP BY customer_id` |
| Filter groups | `HAVING COUNT(*) > 1` |
| Join | `JOIN other_table ON other_table.id = table.other_id` |
| Insert | `INSERT INTO table (a, b) VALUES (1, 2);` |
| Update | `UPDATE table SET a = 1 WHERE id = 10;` |
| Delete | `DELETE FROM table WHERE id = 10;` |

### Operators

| Operator | Meaning |
|----------|---------|
| `=` | Equal |
| `<>` or `!=` | Not equal |
| `>` / `<` | Greater / less |
| `>=` / `<=` | Greater-or-equal / less-or-equal |
| `BETWEEN` | Inclusive range |
| `IN` | Match one value from list |
| `LIKE` | Pattern match |
| `IS NULL` | Null check |
| `EXISTS` | Subquery has rows |

### Null Rules

| Expression | Result |
|------------|--------|
| `column = NULL` | Wrong; use `IS NULL` |
| `column <> NULL` | Wrong; use `IS NOT NULL` |
| `COUNT(*)` | Counts all rows |
| `COUNT(column)` | Counts non-null column values |

---

## Hands-On Drills

1. Create `customers`, `orders`, and `order_items` tables with proper keys.
2. Write a query to find customers with no orders.
3. Write a query to find the top 5 customers by total order amount.
4. Add an index for `orders(customer_id, created_at)`.
5. Use a transaction to move money between two accounts.
6. Write a CTE to find duplicate emails.
7. Use `ROW_NUMBER()` to find the latest order per customer.
8. Compare `WHERE` and `HAVING` using grouped order data.
9. Explain why `SELECT *` is risky in application code.
10. Design a normalized schema for blog posts, authors, tags, and comments.

---

## Real-World Scenarios And Failure Modes

| Scenario | Risk | Prevention |
|----------|------|------------|
| Missing `WHERE` in `UPDATE` | Updates all rows | Use transactions and review affected rows |
| Missing `WHERE` in `DELETE` | Deletes all rows | Use backups, transactions, and safe SQL modes |
| N+1 queries | Many repeated queries | Use joins, batching, or eager loading |
| Over-indexing | Slow writes | Keep indexes tied to real queries |
| Under-indexing | Slow reads | Analyze frequent slow queries |
| Long transactions | Locks and contention | Keep transactions short |
| Using floats for money | Rounding errors | Use `DECIMAL` |
| `SELECT *` | Extra data and fragile apps | Select required columns |
| Offset pagination on huge tables | Slow deep pages | Use keyset pagination |
| Unbounded query | Memory and latency spikes | Use limits and filters |

---

## Interview Q&A

**Q1: What is SQL?**  
> SQL is a language for defining, querying, and manipulating data in relational databases.

**Q2: What is the difference between `WHERE` and `HAVING`?**  
> `WHERE` filters rows before grouping. `HAVING` filters groups after aggregation.

**Q3: What is a primary key?**  
> A primary key uniquely identifies each row and cannot be null.

**Q4: What is a foreign key?**  
> A foreign key enforces a relationship by referencing a key in another table.

**Q5: What is an index?**  
> An index is a lookup structure that speeds reads but adds write and storage cost.

**Q6: What is the difference between `INNER JOIN` and `LEFT JOIN`?**  
> `INNER JOIN` returns matching rows only. `LEFT JOIN` keeps all left-side rows even when there is no match.

**Q7: What is normalization?**  
> Normalization organizes data into related tables to reduce duplication and improve consistency.

**Q8: What are ACID properties?**  
> Atomicity, Consistency, Isolation, and Durability.

**Q9: What is a transaction?**  
> A transaction is a group of database operations committed or rolled back as one unit.

**Q10: Why can indexes slow down writes?**  
> Every insert, update, or delete may also need to update one or more index structures.

**Q11: What is a window function?**  
> A function that computes values across related rows while preserving individual rows.

**Q12: What is keyset pagination?**  
> Pagination based on the last seen key, often faster and more stable than large `OFFSET` values.

---

## 🔗 Related Topics

- [PostgreSQL](PostgreSQL.md)
- [MySQL](MySQL.md)
- [NoSQL](NoSQL.md)
- [DynamoDB](DynamoDB.md)

---

*Last updated: May 2026*
