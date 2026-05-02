# Database

Database notes for quick reference, interview preparation, and practical backend/system design decisions. This section covers relational fundamentals, PostgreSQL, MySQL, NoSQL concepts, and DynamoDB.

---

## Table Of Contents

| Topic | Best For | Read When You Need |
|-------|----------|--------------------|
| [SQL](SQL.md) | Relational fundamentals | Query syntax, joins, indexes, transactions, normalization |
| [PostgreSQL](PostgreSQL.md) | Advanced relational database usage | JSONB, MVCC, indexing, `EXPLAIN`, upserts, production gotchas |
| [MySQL](MySQL.md) | Common web application database usage | InnoDB, indexing, transactions, replication, query tuning |
| [NoSQL](NoSQL.md) | Non-relational database design | CAP theorem, denormalization, database categories, selection criteria |
| [DynamoDB](DynamoDB.md) | AWS managed NoSQL at scale | Partition keys, sort keys, GSIs, single-table design, hot partitions |

---

## Learning Path

| Step | Topic | Goal |
|------|-------|------|
| 1 | [SQL](SQL.md) | Learn relational data modeling and query basics |
| 2 | [PostgreSQL](PostgreSQL.md) | Learn advanced SQL features and PostgreSQL-specific tools |
| 3 | [MySQL](MySQL.md) | Learn the most common MySQL operational and query patterns |
| 4 | [NoSQL](NoSQL.md) | Learn why and when non-relational databases are used |
| 5 | [DynamoDB](DynamoDB.md) | Learn access-pattern-first modeling for AWS DynamoDB |

Recommended order:

1. Start with `SQL` until joins, grouping, indexes, and transactions feel natural.
2. Learn `PostgreSQL` if you want strong relational modeling, advanced SQL, JSONB, and analytics-friendly features.
3. Learn `MySQL` if you work with common web stacks, CMS systems, or traditional application backends.
4. Learn `NoSQL` before DynamoDB so the trade-offs make sense.
5. Learn `DynamoDB` by starting from access patterns, not from entities.

---

## Quick Database Selection Guide

| Requirement | Strong Candidate | Reason |
|-------------|------------------|--------|
| Complex joins and strict relationships | PostgreSQL or MySQL | Relational model fits naturally |
| Strong transactions and constraints | PostgreSQL or MySQL | ACID support and schema enforcement |
| Flexible JSON-like records | PostgreSQL JSONB or document database | Depends on query complexity |
| High-scale key-value access | DynamoDB | Designed for predictable key-based workloads |
| Cache/session data | Redis or DynamoDB | Fast key-value access |
| Graph traversal | Graph database | Relationships are first-class |
| Ad hoc analytics queries | PostgreSQL or analytical database | SQL is easier for exploration |
| Serverless AWS backend | DynamoDB | Managed scale and AWS integration |

---

## Interview Preparation Tips

- Always connect database choice to **access patterns**, **consistency**, **scale**, **latency**, and **operational complexity**.
- Practice explaining indexes with a real example: "Find all orders for customer 42 ordered by date."
- Know the difference between primary key, unique key, foreign key, and index.
- Understand transaction problems: dirty reads, non-repeatable reads, phantom reads, deadlocks, and lost updates.
- For SQL interviews, practice `JOIN`, `GROUP BY`, `HAVING`, window functions, and subqueries.
- For system design interviews, explain why a database is selected and what failure modes it creates.
- For NoSQL and DynamoDB, start with queries first. A model that cannot answer the required queries is not useful.

---

## Quick Glossary

| Term | Meaning |
|------|---------|
| ACID | Atomicity, Consistency, Isolation, Durability |
| BASE | Basically Available, Soft state, Eventually consistent |
| Index | Data structure that speeds reads but adds write/storage cost |
| Primary key | Unique row or item identifier |
| Foreign key | Relationship from one table to another |
| Transaction | Group of changes committed or rolled back together |
| Normalization | Reducing duplication by splitting data into related tables |
| Denormalization | Duplicating data to optimize reads |
| Partitioning | Splitting data into pieces for scale or manageability |
| Replication | Copying data across database nodes |
| Sharding | Splitting data horizontally across multiple nodes |
| Hot partition | One partition receives too much traffic |

---

## Related Topics

- [SQL](SQL.md)
- [PostgreSQL](PostgreSQL.md)
- [MySQL](MySQL.md)
- [NoSQL](NoSQL.md)
- [DynamoDB](DynamoDB.md)

---

*Last updated: May 2026*
