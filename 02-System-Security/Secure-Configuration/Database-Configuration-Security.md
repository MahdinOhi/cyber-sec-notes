---
title: Database Configuration Security
aliases:
  - PostgreSQL Secure Configuration
  - pg_hba.conf Hardening
tags:
  - system-security
  - secure-configuration
  - databases
  - postgresql
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Database Configuration Security

> [!info]+ Key idea
>
> A database concentrates an organisation's most valuable data, so its configuration must enforce strong authentication, encrypted connections, and least-privilege roles. In PostgreSQL, `pg_hba.conf` controls who may connect and how, while `postgresql.conf` controls server-wide behaviour. A mistake in either can expose every row in the database.

## Version assumptions

Assume PostgreSQL 16 on Ubuntu 24.04. File locations in this note use the Debian layout under `/etc/postgresql/16/main/`. RHEL-family systems use `/var/lib/pgsql/16/data/`. Confirm the version and config location before copying anything:

```bash
psql --version
sudo -u postgres psql -c 'SHOW config_file;'
sudo -u postgres psql -c 'SHOW hba_file;'
```

> [!warning]+ Options differ by version
>
> PostgreSQL 14 changed default password encryption to SCRAM-SHA-256 in many distributions, and older `md5` entries still appear in legacy `pg_hba.conf` files. Always check the effective settings with `SHOW` commands and test a connection after changes. A wrong `pg_hba.conf` edit can lock out all clients, including your own.

## The two configuration files

- `pg_hba.conf` is the host-based authentication file. Each line says which clients may connect to which database as which user, using which authentication method. It is evaluated top-down and the first matching line wins.
- `postgresql.conf` holds server-wide parameters such as listening address, TLS settings, password encryption, and logging.

The diagram shows how a connection is evaluated.

```mermaid
flowchart TD
    C["Client connection request"] --> L["Check listen_addresses and port"]
    L --> H["Scan pg_hba.conf top-down"]
    H --> M{"First matching record"}
    M -->|reject| D["Connection refused"]
    M -->|trust| T["Connected without credentials"]
    M -->|scram-sha-256| A["Password challenge and verification"]
    A --> V{"Credentials valid?"}
    V -->|No| D
    V -->|Yes| OK["Session established"]
    M -->|hostssl| S["Require TLS then authenticate"]
    S --> OK
```

The important detail is the first-match rule. A broad `trust` line placed above a restrictive line overrides everything below it, which is a classic and serious misconfiguration.

## pg_hba.conf: before and after

INSECURE example, a permissive rule set:

```text
# INSECURE pg_hba.conf (do not use)
TYPE  DATABASE  USER  ADDRESS         METHOD
local all       all                   trust
host  all       all   0.0.0.0/0        trust
host  all       all   ::0/0            md5
```

Why it is insecure: `trust` requires no password at all, and `0.0.0.0/0` exposes every database to every network. `md5` is weaker than SCRAM and vulnerable to offline attack if the hash is captured.

SECURE replacement:

```text
# Secure pg_hba.conf for PostgreSQL 16 (lab, Ubuntu 24.04)
# TYPE  DATABASE  USER      ADDRESS          METHOD
local   all       postgres                   peer
local   all       all                        peer
hostssl all       appuser   192.168.56.0/24  scram-sha-256
host    all       all       127.0.0.1/32     scram-sha-256
host    all       all       ::1/128          scram-sha-256
# Explicitly reject everything else
host    all       all       0.0.0.0/0        reject
host    all       all       ::0/0            reject
```

What changed and why:

- Local connections use `peer`, which authenticates by the operating system user and avoids storing a password for administrative tasks.
- Remote application access requires `hostssl`, so the connection must be encrypted, and comes only from the lab subnet.
- `scram-sha-256` uses a salted, challenge-response password mechanism, stronger than `md5`.
- Loopback connections use SCRAM for tools that connect over TCP locally.
- Final `reject` lines make the default explicit, so an overlooked broader rule higher up is the only way traffic could be allowed.

Required privileges: edit as root or the `postgres` OS user, and note that `pg_hba.conf` is read at connection time, so a reload is enough; no restart is required.

```bash
sudo -u postgres psql -c "SELECT pg_reload_conf();"
sudo -u postgres psql -c "SELECT type, database, user_name, address, auth_method FROM pg_hba_file_rules;"
```

Expected result: the rules view shows the new entries with no parse errors. Common errors: a syntax error that stops all connections, or placing a broad `trust` rule above the intended ones. Keep an existing `postgres` session open and test from a second terminal.

> [!warning+] Lockout risk
>
> A malformed `pg_hba.conf` or wrong password method can lock out clients. Keep a local `postgres` session open, back up the file first, and use `pg_reload_conf()` rather than a restart. Verify with `pg_hba_file_rules` before relying on the change.

## postgresql.conf: before and after

INSECURE example:

```text
# INSECURE postgresql.conf settings
listen_addresses = '*'
password_encryption = md5
ssl = off
log_connections = off
log_disconnections = off
```

SECURE replacement:

```text
# Secure postgresql.conf settings for PostgreSQL 16
listen_addresses = 'localhost,192.168.56.10'
port = 5432
password_encryption = 'scram-sha-256'
ssl = on
ssl_cert_file = '/etc/ssl/certs/lab-pg.crt'
ssl_key_file  = '/etc/ssl/private/lab-pg.key'
ssl_min_protocol_version = 'TLSv1.2'
log_connections = on
log_disconnections = on
log_failed_connections = on
logging_collector = on
log_directory = 'log'
log_filename = 'postgresql-%Y-%m-%d.log'
```

What changed and why:

- `listen_addresses` binds to specific addresses rather than all interfaces, reducing exposure.
- `password_encryption = scram-sha-256` ensures newly set passwords are stored with the stronger algorithm.
- `ssl = on` with certificate and key paths enables encrypted connections; `ssl_min_protocol_version` refuses old TLS.
- Connection logging records who connected and when, supporting detection and investigation.
- `logging_collector` writes logs to files that can be shipped to a central system.
- The private key must be root- or postgres-owned with mode 0600; see [[Certificate-Management]].

Apply with a reload for settings that allow it, or a restart for `ssl` and `listen_addresses`:

```bash
sudo -u postgres psql -c "SELECT pg_reload_conf();"
sudo systemctl restart postgresql
sudo -u postgres psql -c 'SHOW ssl;'
sudo -u postgres psql -c 'SHOW password_encryption;'
sudo -u postgres psql -c "SHOW listen_addresses;"
```

Expected result: `ssl` is `on`, encryption is `scram-sha-256`, and the listen addresses match. Common error: a key file with wrong permissions, which prevents startup; check the PostgreSQL log.

## Least-privilege roles

Avoid using the `postgres` superuser for applications. Create roles with only the rights they need.

INSECURE example, an application connecting as superuser:

```sql
-- Insecure: application uses the superuser
-- connection user: postgres
```

SECURE replacement:

```sql
-- Secure: dedicated login role with minimum rights
CREATE ROLE appuser LOGIN PASSWORD 'P@ssw0rd-Lab-Only';
CREATE ROLE app_reader NOLOGIN;
GRANT CONNECT ON DATABASE labdb TO appuser;
GRANT USAGE ON SCHEMA public TO appuser;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO app_reader;
GRANT app_reader TO appuser;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO app_reader;
```

What changed and why:

- `appuser` is a login role with a dummy password, used only by the application.
- `app_reader` is a group role with no login rights; it holds the read privilege, which is granted to `appuser`.
- `GRANT CONNECT` and `GRANT USAGE` give only the ability to reach the database and schema.
- `ALTER DEFAULT PRIVILEGES` ensures future tables inherit the read grant, avoiding a gap when new tables are created.

Verify with:

```sql
\du appuser
SELECT rolname, rolsuper, rolcanlogin FROM pg_roles WHERE rolname IN ('appuser','app_reader');
```

Expected result: `appuser` is not a superuser and can log in; `app_reader` cannot log in. Common error: granting `ALL PRIVILEGES` to simplify development; avoid this in production.

## Testing TLS from a client

```bash
# Verify the server presents a certificate and TLS 1.2 or higher
openssl s_client -starttls postgres -connect 192.168.56.10:5432 </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer
psql 'host=192.168.56.10 dbname=labdb user=appuser sslmode=verify-full sslrootcert=/etc/ssl/certs/internal-ca.pem'
```

Expected result: the certificate subject and issuer are correct, and the connection succeeds with `verify-full`. Common error: a self-signed certificate not trusted by the client, which `verify-full` correctly rejects.

## Summary

PostgreSQL security rests on `pg_hba.conf` and `postgresql.conf`. Use `peer` for local administration, `hostssl` with `scram-sha-256` for remote application access, explicit `reject` lines as a backstop, and bind only to needed addresses. Enable TLS with a minimum of TLS 1.2, log connections, and create least-privilege roles rather than using the superuser. Reload after `pg_hba.conf` changes, restart for `ssl` and listen changes, and verify with `SHOW` commands and the rules view.

## References

- [PostgreSQL Documentation — pg_hba.conf](https://www.postgresql.org/docs/16/auth-pg-hba-conf.html) — PostgreSQL Global Development Group, 16, current. Accessed 2026-11-23.
- [PostgreSQL Documentation — Authentication methods](https://www.postgresql.org/docs/16/auth-methods.html) — PostgreSQL Global Development Group, 16, current. Accessed 2026-11-23.
- [PostgreSQL Documentation — SSL support](https://www.postgresql.org/docs/16/ssl-tcp.html) — PostgreSQL Global Development Group, 16, current. Accessed 2026-11-23.
- [PostgreSQL Documentation — Database roles and privileges](https://www.postgresql.org/docs/16/ddl-priv.html) — PostgreSQL Global Development Group, 16, current. Accessed 2026-11-23.
- [CIS Benchmark for PostgreSQL](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5 — Access Control family](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
