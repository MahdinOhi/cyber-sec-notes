---
title: Database Security
aliases:
  - Application Database Security
  - Secure Database Access
tags:
  - application-security
  - database
  - postgresql
  - least-privilege
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Database Security

> [!info]+ Key idea
>
> The database is where the data lives, so it is the final enforcement point for confidentiality and integrity. Application security must treat the database connection as a privileged trust boundary: use least-privilege accounts, keep data separate from code through parameterised queries, encrypt data in transit and at rest, and audit what happens.

## Why database security is an application responsibility

Developers often think of the database as a passive store that "just works". In reality, the way an application connects to and queries a database determines whether a single application flaw becomes a full data breach. A connection that uses a superuser account turns every SQL injection into a complete database takeover. A connection without TLS exposes credentials and results on the network. A query built by string concatenation hands an attacker control of the SQL grammar.

This note covers the controls the application and its deployment must apply, using PostgreSQL as the concrete example. PostgreSQL 16 on Ubuntu 24.04 is assumed for commands. Deep secure-configuration of database servers is in Module 3 ([[Database-Configuration-Security]]), and disk-level encryption is in Module 2 ([[Disk-Encryption]]); this note links to those rather than repeating them.

> [!warning]+ Scope and safety
>
> All commands and credentials are lab-only: a local PostgreSQL instance in an isolated VM, with dummy users such as `labuser` and passwords such as `P@ssw0rd-Lab-Only`. Never point a test at a production database, and never use real data or real credentials. Take a snapshot before changing roles or configuration.

> [!note]+ Relationship to other notes
>
> Parameterised queries are the direct fix for [[SQL-Injection-Fundamentals]]. Credentials and connection strings relate to [[Secrets-Management]] and [[Cryptographic-Implementation]]. Authorization logic in the application is in [[Authorization-Security]]. Logging of database events complements [[Logging-Security]].

---

## Level 1: the core controls

A secure database integration applies five controls:

1. Least privilege: the application connects with a dedicated role that has only the permissions it needs, never a superuser or the owner of the schema.
2. Separation of data and code: queries use parameters so user input is always treated as data, never as SQL. See [[SQL-Injection-Fundamentals]].
3. Encryption in transit: the connection uses TLS with certificate verification, so credentials and results are protected on the wire and the server is authenticated.
4. Encryption at rest: stored data is protected with disk or file-system encryption, and especially sensitive columns may be encrypted individually.
5. Auditing: security-relevant database events are logged and reviewed, so misuse is detectable.

## Level 2: least-privilege roles in PostgreSQL

PostgreSQL uses roles (a role can be a user or a group) and grant-based permissions. The safe pattern is to separate ownership from runtime access:

- A migration role owns the schema and can create tables. It is used only during deployments.
- A runtime role used by the application can only `SELECT`, `INSERT`, `UPDATE`, and `DELETE` on the specific tables it needs, with no `CREATE`, `DROP`, or superuser rights.
- A read-only role is used for reporting where possible.
- Row-level security (RLS) can restrict which rows a role sees, adding a second layer beneath application authorization.

```sql
-- Lab example: create a least-privilege runtime role (PostgreSQL 16)
CREATE ROLE app_runtime LOGIN PASSWORD 'P@ssw0rd-Lab-Only';
GRANT CONNECT ON DATABASE appdb TO app_runtime;
GRANT USAGE ON SCHEMA public TO app_runtime;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE orders, order_items TO app_runtime;
-- Explicitly do NOT grant CREATE, DROP, or SUPERUSER.

-- Optional row-level security: users see only their own rows.
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
CREATE POLICY orders_owner ON orders
    USING (owner_id = current_setting('app.current_user_id')::int);
```

Line by line:

- `CREATE ROLE ... LOGIN PASSWORD` creates a dedicated account with a dummy lab password. In production the password comes from a secrets manager, not a literal in a script (see [[Secrets-Management]]).
- `GRANT CONNECT ...` and `GRANT USAGE ON SCHEMA` allow the role to reach the database and schema at all.
- The table-level `GRANT` lists exactly the operations required; anything not granted is denied by default.
- The comment reminds the reader that the dangerous rights are deliberately omitted.
- `ENABLE ROW LEVEL SECURITY` turns on per-row filtering. The policy uses a session variable set by the application so that, even if application authorization is bypassed, the database limits the visible rows.
- `current_setting('app.current_user_id')` must be set by the application inside a trusted transaction, and the role must not be able to change it arbitrarily.

Verification: connect as `app_runtime` and attempt `CREATE TABLE test (...)`; it must fail with a permission denied error. Attempt `SELECT * FROM orders` without setting the session variable; the RLS policy must hide or block rows.

> [!important]+ Never connect as superuser
>
> A superuser or schema owner can read and modify every table, disable RLS, and read other users' data. If an SQL injection occurs on such a connection, the attacker inherits all of that power. The single change from superuser to a narrow runtime role dramatically reduces the blast radius of application bugs.

## Level 2: parameterised queries

Parameterised queries (prepared statements) send the SQL statement and the data separately. The database parses the SQL grammar first, then substitutes values as data, so input can never change the structure of the query. This is the primary defence against SQL injection and is explained fully in [[SQL-Injection-Fundamentals]]. In Python with `psycopg`:

```python
# CORRECTED - psycopg parameter binding with a dedicated role
import psycopg

conn = psycopg.connect(
    "host=lab-db port=5432 dbname=appdb user=app_runtime password=P@ssw0rd-Lab-Only sslmode=verify-full",
)
with conn:
    with conn.cursor() as cur:
        cur.execute("SELECT id, name FROM orders WHERE owner_id = %s", (user_id,))
        rows = cur.fetchall()
```

The `%s` placeholder is a parameter marker, not Python string formatting. The tuple `(user_id,)` supplies the value out of band. Note `sslmode=verify-full`, which enforces both encryption and server-certificate verification.

> [!warning]+ Password in a connection string
>
> The literal password above is for illustration in a lab only. Real applications must load credentials from a secrets manager or environment at runtime, and rotate them. See [[Secrets-Detection]] for CI checks that catch committed secrets.

## Level 2: encryption in transit and at rest

Encryption in transit for PostgreSQL is controlled by the server's `ssl = on` setting and by the `ssl` setting in `pg_hba.conf` (use `hostssl` rules to require TLS). On the client, `sslmode` values matter:

- `require`: encrypts but does not verify the server certificate; vulnerable to an active man-in-the-middle.
- `verify-ca`: verifies the certificate chain but not that the hostname matches.
- `verify-full`: verifies the chain and the hostname; the correct choice for production.

Encryption at rest is usually provided below the database layer: full-disk or volume encryption on the host (see [[Disk-Encryption]] in Module 2) protects backups and data files if storage is stolen. For finer control, PostgreSQL's `pgcrypto` extension can encrypt individual columns, but this complicates querying and key management. Application-layer encryption (see [[Cryptographic-Implementation]]) is appropriate when the database administrator must not be able to read certain fields.

## Level 2: auditing

PostgreSQL logs connections, disconnections, and (when configured) statements. Useful settings in `postgresql.conf` include `log_connections`, `log_disconnections`, `log_statement = 'ddl'` or `'all'`, and `log_duration`. The `pgaudit` extension provides finer, object-level audit records suitable for compliance.

```ini
# Lab-only snippet for postgresql.conf
ssl = on
log_connections = on
log_disconnections = on
log_statement = 'ddl'
log_line_prefix = '%m [%p] %q%u@%d '
shared_preload_libraries = 'pgaudit'
```

After changing configuration, restart PostgreSQL (`sudo systemctl restart postgresql` on Ubuntu 24.04; this briefly interrupts connections, so do it only in the lab or a planned window). Verify with `SHOW ssl;` and `SHOW log_statement;` in `psql`, and confirm audit entries appear in the log after a DDL statement.

> [!warning]+ Auditing cost and privacy
>
> `log_statement = 'all'` can record sensitive values in logs and generate huge volume. Use DDL-level logging plus targeted `pgaudit` rules for production, and protect logs as described in [[Logging-Security]].

## Level 3: threat surface

| Threat | Root cause | Mitigation |
|---|---|---|
| SQL injection | String-built SQL, excessive DB rights | Parameterised queries; least-privilege role; RLS |
| Credential theft | Plaintext connection, hardcoded password | TLS with `verify-full`; secrets manager |
| Data exfiltration by compromised app | Broad SELECT rights | Narrow grants; RLS; column encryption for sensitive fields |
| Privilege escalation | Application role owns schema or is superuser | Separate migration and runtime roles |
| Unauthorised changes go unnoticed | No audit logging | `pgaudit`; central log shipping; alerting |
| Backup theft | Unencrypted backups | Encrypt backups; restrict storage access |

## Level 4: end-to-end verification in the lab

Assume a local Ubuntu 24.04 VM with PostgreSQL 16 and Python 3.11.

1. Create the roles and grants shown above using `sudo -u postgres psql`. Confirm `app_runtime` cannot create a table.
2. Configure `ssl = on` and TLS certificates (self-signed is acceptable in a lab), restart PostgreSQL, and connect with `sslmode=verify-full`, supplying the lab CA certificate. Confirm with `SELECT ssl FROM pg_stat_ssl;` or by checking `sslmode` acceptance.
3. Run the parameterised query with `user_id` set to a benign value, then set it to `"1 OR 1=1"` and confirm it is treated as a literal string and returns no unintended rows.
4. Enable RLS and confirm that a query without the session variable cannot see another user's rows.
5. Execute a DDL statement with a privileged lab role and confirm an audit entry appears.
6. Attempt a connection with an expired or wrong certificate and confirm it fails when `verify-full` is required.

## Level 5: advanced considerations

- Connection pooling. Poolers such as PgBouncer reduce connection overhead but must be configured carefully with RLS session variables, because a pooled connection may be shared between users. Use transaction-level pooling with `SET LOCAL`.
- Separation of duties. No single human or service should be able to both deploy schema changes and read all production data unnoticed. Combine database roles with change approval and audit review.
- Secrets rotation. Rotate database passwords without downtime by supporting overlapping credentials or by using certificate-based / IAM authentication where the platform provides it.
- Managed databases. Cloud providers offer automated backups, encryption, and patching, but misconfiguration (public accessibility, overly broad network rules) is common; see [[Security-Misconfiguration]].
- Query cost controls. Set `statement_timeout` and `idle_in_transaction_session_timeout` to prevent a runaway or malicious query from holding resources. This supports availability (API4 of the API Security Top 10).
- Backup security and restore testing. Encrypt backups and periodically restore them into an isolated lab to prove they are usable. A backup you have never restored is not a control.

---

## References

- [PostgreSQL documentation: Security](https://www.postgresql.org/docs/current/security.html) — PostgreSQL Global Development Group, current version. Accessed 2026-11-23.
- [PostgreSQL documentation: Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) — PostgreSQL Global Development Group, current version. Accessed 2026-11-23.
- [PostgreSQL documentation: Secure TCP/IP Connections with SSL](https://www.postgresql.org/docs/current/ssl-tcp.html) — PostgreSQL Global Development Group, current version. Accessed 2026-11-23.
- [PostgreSQL documentation: pgaudit](https://www.postgresql.org/docs/current/pgaudit.html) — PostgreSQL Global Development Group, current version. Accessed 2026-11-23.
- [OWASP Database Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Database_Security_Cheat_Sheet.html) — OWASP Cheat Sheet Series. Accessed 2026-11-23.
- [CIS Benchmark for PostgreSQL](https://www.cisecurity.org/benchmark/postgresql) — Center for Internet Security, current version. Accessed 2026-11-23.
