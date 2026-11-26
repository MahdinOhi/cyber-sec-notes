---
title: Database Architecture for the Web
aliases:
  - Web Database Architecture
  - Database Tier
tags:
  - web-security
  - web-fundamentals
  - architecture
  - database
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Database Architecture for the Web

> [!info]+ Key idea
>
> The database tier stores the application's durable data. Web applications reach it through an application layer that validates requests and builds queries. The database is a high-value target, so access control, parameterized queries, least privilege, and careful connection management are essential parts of its architecture.

## 1. Introduction and Fundamentals

A web application without storage can only display static content. To remember users, orders, messages, and settings, it needs a database (an organized store of data that can be queried and updated). The database tier is usually the most sensitive part of the system because it holds the information an attacker wants.

Most web applications use a relational database, which stores data in tables of rows and columns and is queried with SQL (Structured Query Language, the standard language for relational databases). Some applications use a NoSQL database, a category of databases that use other data models such as documents or key-value pairs. Both can be secure when configured correctly, and both can be dangerous when application code builds queries from untrusted input.

Application code rarely sends raw SQL typed by a user. It uses an ORM (Object-Relational Mapper, a library that maps Python or JavaScript objects to database rows) or a query builder. These tools help but do not remove the need for care. A developer can still write an unsafe query through an ORM if they concatenate user input into a raw expression.

Key terms include schema (the definition of tables and columns), row (one record in a table), primary key (a unique identifier for a row), foreign key (a field that references a row in another table), transaction (a group of operations that succeed or fail together), and connection pool (a set of reusable database connections).

## 2. Architecture of the Database Tier

The following diagram shows where the database sits relative to the rest of the application.

```mermaid
flowchart TD
  A["Frontend in browser"] --> B["Backend API"]
  B --> C["Business logic layer"]
  C --> D["ORM or data access layer"]
  D --> E["Connection pool"]
  E --> F["Database server"]
  F --> G["Tables and indexes"]
  C --> H["Audit log store"]
```

In the diagram, the backend reaches the database through a data access layer and a connection pool. The pool keeps a small number of connections open and reuses them, which is faster than opening a new connection for every request. An audit log store records important actions separately from the main data.

### 2.1 Relational Model

A relational database organizes data into tables. A users table might have columns for id, email, and password hash. An orders table might reference a user with a foreign key. Structured data with clear relationships fits this model well. SQL provides strong consistency and transaction support.

### 2.2 NoSQL Model

A document database stores whole documents, often in JSON-like form. It can be easier to evolve when the data shape changes. A key-value store retrieves a value by a key and is very fast for simple lookups. These databases often trade strong consistency for scale, so developers must understand the guarantees they provide.

### 2.3 The Data Access Layer

A data access layer centralizes database interaction. It is the right place to enforce parameterized queries, connection settings, and error handling. When every part of an application writes its own queries, consistency is impossible and mistakes spread.

## 3. Technical Internals

### 3.1 Parameterized Queries

A parameterized query separates SQL code from data. The application sends a statement with placeholders and a list of values. The database driver sends them separately, so a value cannot change the meaning of the statement. This is the primary defense against SQL injection.

### 3.2 ORM Behavior

An ORM generates SQL from method calls. Django's ORM, for example, turns `User.objects.get(id=5)` into a parameterized SELECT. It protects against injection when used as intended. Danger appears when developers use raw queries or interpolate values into field names and ordering clauses, which are not always parameterized.

### 3.3 Transactions and Consistency

A transaction groups operations so that either all succeed or none do. A transfer between accounts is the classic example: debit one and credit the other in a single transaction. Transactions have properties summarized by the acronym ACID (Atomicity, Consistency, Isolation, Durability). Isolation levels control how transactions see each other's work, and wrong choices can cause race conditions.

### 3.4 Connection Pooling and Credentials

Each database connection is a valuable resource. A pool limits the number of open connections and recycles them. The application authenticates to the database with an account that should have only the permissions it needs. Using a single all-powerful account for every part of an application is a common and dangerous mistake.

## 4. Security Analysis

### 4.1 Threat Model

The attacker may send input that reaches a query, may steal application credentials, or may gain direct network access to the database. The database often sits in an internal network, but internal networks are not trustworthy. An attacker who gains a foothold can scan for database ports.

### 4.2 Injection and Its Root Cause

SQL injection occurs when untrusted data is treated as SQL code. The root cause is concatenation of input into a query string. A value such as `1 OR 1=1` can change a WHERE clause so that every row is returned. A more damaging value can terminate a statement and append another. Parameterized queries remove the root cause because data and code travel separately. SQL injection is examined in detail in `[[SQL-Injection]]`.

### 4.3 Excessive Privilege

If the application account can drop tables or read unrelated schemas, a bug or injection becomes catastrophic. Least privilege means granting only the operations the application actually performs. Separate accounts for reporting and writing reduce risk further.

### 4.4 Detection and Mitigation

Detection includes database query logging, alerting on unusual statements, and static analysis of code for string concatenation near query calls. Mitigation includes parameterized queries, least privilege, network segmentation, encryption of backups, and patching the database software.

## 5. Practical Implementation

### 5.1 A Vulnerable and Secure Django Query

The vulnerable example interpolates user input into a raw query.

```python
from django.db import connection

def find_user(email):
    with connection.cursor() as cursor:
        cursor.execute("SELECT id FROM users WHERE email = '%s'" % email)
        return cursor.fetchone()
```

The secure example uses a parameter placeholder.

```python
from django.db import connection

def find_user(email):
    with connection.cursor() as cursor:
        cursor.execute("SELECT id FROM users WHERE email = %s", [email])
        return cursor.fetchone()
```

Purpose: contrast string formatting with parameter binding. In the vulnerable version, a value containing a quote changes the SQL structure. In the secure version, the driver sends the value separately so it cannot become code. Dependencies: Django with a configured database. Expected behavior: both return a row for a normal email, but only the secure version rejects an injection payload. Security implication: use the ORM where possible; if raw SQL is required, always pass parameters. Common error: interpolating a table name or sort column, which cannot be parameterized; use an allowlist instead. Verification: pass a value containing a single quote and confirm the secure version treats it as data.

### 5.2 A Parameterized Query in Express.js

Node.js applications commonly use the `pg` driver for PostgreSQL.

```javascript
const { Pool } = require('pg');
const pool = new Pool({ host: '127.0.0.1', database: 'lab', user: 'app', password: 'labpass' });

async function findUser(email) {
  const result = await pool.query('SELECT id FROM users WHERE email = $1', [email]);
  return result.rows[0];
}
```

Purpose: query a local database with a placeholder. `$1` is a positional parameter in PostgreSQL. The values array supplies the data. Dependencies: the `pg` package and a local lab database. Expected output is the first matching row. Security implication: the placeholder prevents the value from changing the query. Common error: building the SQL string with template literals and user data. Verification: pass an injection-style string and confirm it is treated as a literal email value.

### 5.3 Creating a Least-Privilege Database User

The following SQL creates a restricted account for a lab application.

```sql
CREATE ROLE app_user LOGIN PASSWORD 'labpass';
GRANT SELECT, INSERT, UPDATE ON TABLE users TO app_user;
GRANT USAGE ON SEQUENCE users_id_seq TO app_user;
REVOKE CREATE ON SCHEMA public FROM app_user;
```

Purpose: grant only the operations the application needs. `CREATE ROLE` makes a login account. `GRANT` allows specific operations on a table. `USAGE` on the sequence permits generating new primary keys. `REVOKE CREATE` prevents the account from creating new objects. Dependencies: PostgreSQL and administrator access in the lab. Expected output is a success message for each statement. Security implication: an injected query under this account cannot drop tables or create functions. Common error: granting ALL privileges for convenience. Verification: connect as `app_user` and attempt a forbidden operation; confirm it fails.

### 5.4 A Vulnerable and Secure Migration Habit

Migrations change the schema over time. The vulnerable habit applies an unreviewed migration directly to production.

```text
Vulnerable: run an untested DROP COLUMN migration during peak traffic.
```

The secure habit tests the migration on a copy and uses a versioned tool.

```bash
python manage.py migrate --plan
```

Purpose: preview Django migrations before applying them. `--plan` lists the operations without executing them. Dependencies: Django and a configured database. Expected output is a list of migration steps. Security implication: schema changes can cause outages or data loss; review them like code. Common error: editing applied migration files instead of creating new ones. Verification: compare the plan with the intended change.

## 6. Advanced Topics

### 6.1 Encryption at Rest

Databases often store sensitive values encrypted on disk. Full-disk encryption protects against stolen hardware but not against an application that reads decrypted data. Column-level encryption protects specific fields, but key management becomes harder. Applications should still hash passwords with a slow algorithm rather than encrypt them reversibly.

### 6.2 Replication and Failover

Read replicas improve performance and provide redundancy. A primary accepts writes and replicas receive copies. Security implications include protecting the replication channel and ensuring replicas do not expose data to a wider audience. Failover must preserve access control settings.

### 6.3 Database Firewalls and Query Allowlists

Some systems learn an application's normal query shapes and block deviations. This can catch injection attempts that slip past application checks. It is a defense in depth measure, not a replacement for parameterized queries.

## 7. Common Mistakes and Misconceptions

Believing an ORM makes injection impossible is wrong. Raw expressions, field names, and ordering clauses can still be dangerous.

Using the database administrator account for the application gives an attacker far too much power.

Assuming an internal database does not need network controls is a mistake. Internal attackers and lateral movement are real.

Forgetting that backups contain all the data means backups need the same protection as the live database.

## 8. Worked Example: Reviewing a Data Access Function

### 8.1 The Code Under Review

```python
def search(query):
    sql = "SELECT name FROM products WHERE name LIKE '%" + query + "%'"
    cursor.execute(sql)
    return cursor.fetchall()
```

### 8.2 The Review

The function builds SQL by concatenating a user-supplied string. A value containing a quote and a UNION clause can change the result set. The fix binds the value as a parameter and keeps the wildcards in the data.

```python
def search(query):
    sql = "SELECT name FROM products WHERE name LIKE %s"
    cursor.execute(sql, ["%" + query + "%"])
    return cursor.fetchall()
```

Purpose: show that wildcards can live in the parameter value while the structure stays fixed. Dependencies: a Python database driver. Expected behavior: a normal search returns matches; an injection payload returns no extra rows. Common error: putting the wildcard inside the SQL string but the quotes around the parameter, which breaks syntax. Verification: search for a partial name and confirm expected results.

### 8.3 Boundary Summary

| Boundary | Control |
|---|---|
| Request to business logic | Validate type and size |
| Business logic to ORM | Use ORM methods or parameters |
| ORM to database | Parameterized statement |
| Application to database account | Least privilege |
| Database to backup | Encryption and access control |

> [!important]+ The database is the last line of defense
>
> Once data is written, a mistake is durable. Validation before the write is cheaper than cleanup afterward.

## 9. Operational Detail

### 9.1 Indexes and Query Plans

An index is a sorted structure that lets the database find rows without scanning a whole table. Indexes speed up reads but slow down writes, because the index must be updated too. An attacker can sometimes turn a missing index into a denial of service by requesting a full scan of a large table repeatedly.

```sql
EXPLAIN SELECT id FROM users WHERE email = 'ada@example.com';
```

Purpose: show the plan the database will use for a query. `EXPLAIN` prints the operations, estimated cost, and whether an index is used. Dependencies: PostgreSQL and a lab table. Expected output is a plan table. This output is illustrative. Interpretation: a sequential scan over a large table may indicate a missing index. Security implication: expensive queries can be abused for resource exhaustion. Common error: assuming adding every possible index is free. Verification: compare the plan before and after creating an index.

```sql
CREATE INDEX idx_users_email ON users(email);
```

Purpose: add an index on a frequently searched column. Dependencies: PostgreSQL and appropriate privileges. Expected output is a success message. Verification: run `EXPLAIN` again and confirm the plan uses the index.

### 9.2 Connection Limits and Resource Exhaustion

Each connection consumes memory. A pool that allows too many connections can exhaust the database. A pool that is too small causes requests to wait. A sensible limit is chosen from the database capacity and the number of application instances. Rate limiting at the API layer protects the database from a flood of expensive queries.

### 9.3 Backup and Recovery

Backups must be encrypted and stored separately from the production database. A backup that can be read by the application account is a tempting target for an attacker who gains code execution. Restore procedures should be tested regularly; an untested backup is not a backup. Retention policies must balance recovery needs against the risk of keeping old sensitive data.

### 9.4 Separation of Environments

Development, testing, and production databases should be separate. Production data must never be copied into a development environment without masking, because developers often have broad access there. Synthetic data is safer and avoids privacy issues.

| Concern | Weak practice | Better practice |
|---|---|---|
| Credentials | One shared admin account | Per-service least-privilege accounts |
| Backups | Unencrypted, same network | Encrypted, isolated storage |
| Schema changes | Manual edits in production | Versioned, reviewed migrations |
| Test data | Copied production data | Synthetic or masked data |
| Query cost | Unbounded searches | Indexes, limits, timeouts |

> [!warning]+ Never log full query values
>
> Query logs often contain personal data and tokens. Mask or omit sensitive values before writing logs, and restrict access to log stores.

## 10. Summary

The database tier stores durable data and is reached through a data access layer and connection pool. Relational and NoSQL models suit different needs. Parameterized queries, ORMs used correctly, transactions, least privilege, and careful migration practices form the security core. SQL injection comes from mixing code and data, and the fix is to keep them separate. Encryption and replication add protection but introduce key management and access control concerns.

## References

- [PostgreSQL documentation](https://www.postgresql.org/docs/current/) — PostgreSQL Global Development Group. Accessed 2026-11-26.
- [Django database documentation](https://docs.djangoproject.com/en/5.2/topics/db/) — Django Software Foundation. Accessed 2026-11-26.
- [node-postgres documentation](https://node-postgres.com/) — node-postgres contributors. Accessed 2026-11-26.
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Database Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Database_Security_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
