---
title: Database Logs
aliases:
  - Database Audit Logs
  - DBMS Log Analysis
tags:
  - digital-forensics
  - log-analysis
  - database
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Log Sources
---

# Database Logs

> [!info]+ Key idea
>
> Database logs record connections, statements, errors, and administrative actions. They can show who queried a table and when. They describe database activity, not the person who caused it.

## 1. Fundamentals

### What database logs are

A database management system, abbreviated DBMS, stores and retrieves data. It writes logs about its own operation. The main types are error logs, audit logs, transaction logs, and slow query logs. An error log records startup, shutdown, and failures. An audit log records connections, statements, and privilege changes. A transaction log records changes to data for recovery. A slow query log records statements that took too long.

These logs answer different questions. An error log may show a crash. An audit log may show a query. A transaction log may show a change to a row. A slow query log may show a heavy report. An investigator must know which log is available before asking a question.

### Why database logs matter

Databases hold high value data. An attacker who reaches a database may read records or change them. Application logs may show a web request. Database logs may show the statement that ran. That statement reveals the scope of access. A query that reads one row differs from a query that exports a table.

Database logs also show administrative actions. A new user, a privilege grant, or a disabled audit setting may indicate persistence. A backup operation may show when a copy was made. These events matter in an intrusion.

### Terminology

A statement is a command sent to the database. A query reads data. A transaction is a group of changes treated as one unit. A schema is the structure of tables. A privilege grants permission to act. A connection is a session between a client and the server. A bind variable is a placeholder in a prepared statement. Structured Query Language, abbreviated SQL, is the language used by relational databases.

### A simple example

```text
2026-11-27T09:20:11Z user=app_user db=records action=SELECT rows=1200 duration_ms=42 client=192.0.2.55
```

This line says that a session using `app_user` ran a SELECT against the `records` database. It returned 1200 rows in 42 milliseconds. The client address is `192.0.2.55`. The observation is a report by the database. It does not prove that a person wrote the query. An application may generate it.

> [!note]+ Application accounts hide people
>
> Many applications connect with a shared account. The database sees one user for all web visitors. Attribution requires joining with application logs that track the real user.

### Comparing log types

The table below helps an investigator choose the right source for a question.

| Question | Best log | Why |
|---|---|---|
| Did a connection succeed? | Error log or audit log | Both record connection outcomes |
| Which statement ran? | Audit log or general query log | These record statement text |
| Which row changed? | Transaction or binary log | These record changes |
| Which query was slow? | Slow query log | It records timing |
| Who changed a privilege? | Audit log | It records administrative actions |
| When did the service start? | Error log | It records lifecycle events |

A case may need several types. A statement in an audit log shows intent. A binary log shows the resulting change. An error log shows a crash. Together they support a fuller reconstruction.

### Statement anatomy

A statement in a log may be a SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, or DROP. A SELECT reads rows. An INSERT adds rows. An UPDATE changes rows. A DELETE removes rows. CREATE and ALTER change structure. DROP removes objects. An investigator should classify statements by verb. A count per verb reveals behavior.

A statement may use bind variables. The log may show a placeholder instead of a value. That reduces sensitivity but hides the value. A prepared statement repeated many times with different values may appear identical. Ask whether bind values were logged. Preserve the statement text as written.

### Historical background

Early databases wrote simple text logs. Modern systems write structured logs and support detailed auditing. Some write binary formats that need vendor tools. Compliance requirements have expanded audit capabilities. An investigator should read the vendor documentation for the exact version.

## 2. Technical Internals

### Log types by product

MySQL and MariaDB write an error log, a slow query log, a binary log, and a general query log. PostgreSQL writes a server log and can log statements. Microsoft SQL Server writes error logs and supports SQL Server Audit. Oracle writes an alert log, a listener log, and audit records. MongoDB writes structured logs in JSON. Each product has different field names.

| Product | Log location example | Format | Notes |
|---|---|---|---|
| MySQL | `/var/log/mysql/` | Text and binary | General query log is off by default |
| PostgreSQL | `/var/log/postgresql/` | Text or CSV | Logging can be configured per statement |
| SQL Server | Error log and audit files | Text and binary | Audit requires configuration |
| Oracle | `$ORACLE_BASE/diag/` | Text and binary | Audit settings vary |
| MongoDB | Configurable | JSON | Structured fields aid parsing |

### What auditing captures

Auditing is not automatic in every product. An administrator must enable it. A policy decides which events are recorded. A policy may audit all statements, only failed logins, or only admin actions. An investigator must check the policy. A gap may be configuration. The absence of a statement record does not prove that no statement ran.

A general query log records every statement. It is verbose and often disabled in production. A slow query log records only statements above a time threshold. A binary log records changes, not reads. An audit log may record both. Know the difference.

### Transaction logs and recovery

A transaction log records changes before they are written to data files. It supports recovery after a crash. It is not an audit log. It may show that a row changed but not which application user requested it. An investigator can use it to find the time of a change. Attribution requires another source.

### Connection and session identifiers

A session identifier links statements from one connection. A process identifier links to the operating system. A client address links to network evidence. Keep all three. A shared application account makes the session identifier essential. Without it, statements from many users blur together.

```mermaid
flowchart TD
  C["Client connects with credentials"] --> S["Session created with identifier"]
  S --> Q["Statement sent"]
  Q --> A["Database checks privileges"]
  A --> R["Statement executed"]
  R --> L["Audit or slow query record written"]
  R --> B["Transaction log records change"]
  L --> X["Parser normalizes and correlates"]
  B --> X
```

The diagram shows two records from one statement. An audit record shows the request. A transaction record shows the change. Both help reconstruction. Neither proves who typed the statement.

### Time and timezone

Database servers may log local time or UTC. A session that crosses a daylight saving change can be confusing. Record the server timezone. Normalize to UTC. Keep the raw timestamp too. Some products store microseconds. Preserve precision when available.

### Audit policy details

An audit policy defines what is recorded. It may target a user, a table, or an action. It may record successes, failures, or both. A policy that logs only failures will not show a successful data theft. A policy that covers one database will not show another. Collect the policy definition with the logs.

Some products store audit records in a table inside the database. A privileged user can modify that table. Other products write to files. A file on the host is still writable by a host administrator. A collector with separate credentials is safer. Ask where records were stored and who could write them.

### Slow query configuration

A slow query log uses a threshold. Statements above the threshold are recorded. The threshold may be in milliseconds. A change to the threshold changes which statements appear. Record the threshold during the incident window. A long running legitimate report may dominate the log. An attacker can hide a fast query under a high threshold.

### Storage and retention

Database logs can grow quickly. Rotation deletes old files. A collector may copy them off-host. Retention is often short. Request logs early. Export with a hash record. Never query the live database during collection if it changes evidence. A query against a live system can change caches and timestamps. Use an approved read only method.

## 3. Forensic Analysis

### Observable evidence

The investigator observes connections, statements, errors, and changes. Useful patterns include a new account, a privilege grant, a large export, many failed logins, and a statement that accesses an unusual table. A large result row count may indicate data theft. A repeated failed statement may indicate exploit testing.

Error messages may reveal versions and internal paths. A failed statement that references a system table may show reconnaissance. Keep error logs with audit logs.

### Artifact creation and storage

The database writes a record when an event occurs and logging is enabled. The record may go to a file or to a table. A log stored inside the database can be altered by a user with enough privileges. A file on the host is safer but still writable by an administrator. A collector copy is strongest.

### Recording database evidence

Record an identifier for each log file. Note the server name, the database product and version, the path, the collector, the acquisition time, the timezone, and the hash of the working copy. Note the audit policy and the slow query threshold. These settings explain what the logs can and cannot show. Keep the record with chain-of-custody material in `02-Chain-of-Custody/`.

### Worked interpretation example

An audit log shows a SELECT statement against a customer table at 09:20 UTC. The row count field says 12000. The client address is `192.0.2.55`. A web log from the same minute shows a request from the same address. A firewall flow shows a large outbound transfer at 09:21. The observations support a narrow chain. The interpretation is that a data export may have followed the query. The assumption is that the web request caused the query. A shared application account makes that assumption hard to test.

Alternative explanations exist. A scheduled report may run at that time. The outbound transfer may be a backup. The query may belong to a different user behind the same address. State these alternatives before concluding.

### Recovery method

Collect all log types. Read the audit policy. Parse records into a common schema. Normalize time. Group by session and by account. Look for changes in privilege and large reads. Join with application logs and with network flows.

If audit logs are missing, check transaction logs for changes. Check error logs for connections. The absence of an audit record does not prove that no query ran.

### Supported and unsupported conclusions

A statement record supports the statement that the database logged a query. It does not prove that the query completed successfully unless a status field says so. It does not prove that a person wrote it. A row count field supports a claim about returned rows, not about what the client did with them.

### Session reconstruction

A session identifier links statements in order. Start with the connection record. List every statement in that session with times. Note privilege changes mid session. A session that begins as a low privilege user and ends with admin statements is a strong lead. Check whether the privilege change was expected.

A session that stays open for days may be a connection pool. A short session with many statements may be a script. Classify the pattern before calling it suspicious. The account inventory helps. A service account behaving like an interactive user deserves review.

### Alternative explanations

A large export may be a scheduled report. A new account may be a deployment. A failed login burst may be a stale password in an application. Ask the owner and check change records. A privilege grant may be part of a software upgrade. A statement against a sensitive table may be a routine audit job.

### Failed logins and enumeration

A run of failed logins against many user names suggests enumeration. A run against one account suggests guessing. The database may record a source address and a client program. Collect both. A failed login may also be an application with an expired password. Check the account owner.

### Time ordering within a session

Statements in one session have an order. Use both the timestamp and the sequence number if available. Two statements may share a timestamp at coarse precision. A sequence field resolves the order. If no sequence exists, state the uncertainty. Do not invent an order from line position alone.

### Reliability and limitations

Database logs are strong for activity inside the DBMS. They are weak for attribution when shared accounts are used. They depend on configuration. A disabled audit policy produces no records. Encryption at rest does not hide logs. A compromised administrator may alter both data and logs.

### Correlation

Join database sessions to application logs by time and client address. Join to authentication logs by account. Join to web logs by request time. See `[[Event-Correlation]]`. A useful sequence is a web request, an application log line, a database statement, and a large response.

## 4. Practical Implementation

### Command-line inspection

```bash
# Show slow queries from a MySQL slow query log
grep -h '^# Query_time' /var/log/mysql/mysql-slow.log | head -n 25
```

`grep` selects query time headers. `head` limits output. Expected output is a set of timing records. Interpret each as a report by the server.

```bash
# Count failed connection attempts in a PostgreSQL log
grep -hi 'authentication failed' /var/log/postgresql/*.log | wc -l
```

`grep -i` ignores case. `wc -l` counts lines. A high count needs review. Compare with a baseline.

### Python parsing of structured database logs

The script below parses JSON Lines database logs. It extracts time, user, database, action, row count, duration, and client address. It writes a CSV timeline.

```python
import csv
import json
from datetime import datetime, timezone


def parse_db_log(paths, output_path):
    rows = []
    for path in paths:
        with open(path, 'r', encoding='utf-8', errors='replace') as handle:
            for line in handle:
                line = line.strip()
                if not line:
                    continue
                try:
                    event = json.loads(line)
                except json.JSONDecodeError:
                    continue
                raw = event.get('time', '')
                try:
                    stamp = datetime.fromisoformat(
                        raw.replace('Z', '+00:00')).astimezone(
                        timezone.utc).isoformat()
                except ValueError:
                    stamp = ''
                rows.append({
                    'time_utc': stamp,
                    'user': event.get('user', ''),
                    'database': event.get('db', ''),
                    'action': event.get('action', ''),
                    'rows': event.get('rows', ''),
                    'duration_ms': event.get('duration_ms', ''),
                    'client': event.get('client', ''),
                    'statement': event.get('statement', ''),
                })
    rows.sort(key=lambda r: r['time_utc'])
    with open(output_path, 'w', newline='', encoding='utf-8') as handle:
        writer = csv.DictWriter(handle, fieldnames=list(rows[0].keys()))
        writer.writeheader()
        writer.writerows(rows)
    return len(rows)


if __name__ == '__main__':
    print(f'Wrote {parse_db_log(["db.jsonl"], "db_timeline.csv")} rows')
```

Objective: normalize JSON database logs into a CSV timeline. Dependencies: Python 3 standard library. Installation: none. Structure: `json.loads` decodes each line. `datetime.fromisoformat` normalizes time. `parse_db_log` writes sorted CSV. Execution: run in a working directory. Expected output: a row count. Interpretation: an empty time means a parse failure. Limitations: field names differ by product. Adjust the mapping after reading a sample. Validation status: NOT_TESTED.

### Parsing MySQL slow query text

MySQL slow query logs use a header line followed by statement text. The header carries timing fields.

```python
import re

TIME_RE = re.compile(r'# Query_time:\s*([\d.]+)')
ROWS_RE = re.compile(r'# Rows_sent:\s*(\d+)')

def parse_slow_block(block):
    time_match = TIME_RE.search(block)
    rows_match = ROWS_RE.search(block)
    statement = '\n'.join(
        line for line in block.splitlines()
        if line and not line.startswith('#'))
    return {
        'query_time': time_match.group(1) if time_match else '',
        'rows_sent': rows_match.group(1) if rows_match else '',
        'statement': statement,
    }
```

`parse_slow_block` extracts timing and statement text. Expected output is a dictionary. Limitations: formats differ by MySQL version. Read a sample first. Validation status: NOT_TESTED.

### Finding large reads

```python
def large_reads(rows, threshold=1000):
    result = []
    for row in rows:
        try:
            count = int(row['rows'])
        except ValueError:
            continue
        if count >= threshold:
            result.append(row)
    return result
```

The function returns rows with a row count above a threshold. `int` converts the value. Bad values are skipped. The threshold should come from a baseline. Validation status: NOT_TESTED.

### Privilege change extraction

```python
def privilege_changes(rows):
    words = ('GRANT', 'REVOKE', 'CREATE USER', 'ALTER USER', 'DROP USER')
    return [r for r in rows if any(w in r['statement'].upper() for w in words)]
```

The function searches statement text for privilege keywords. It returns matching rows. A match is a lead. A statement in a comment may produce a false match. Read the full statement. Validation status: NOT_TESTED.

### Counting statements by verb

```python
from collections import Counter

VERBS = ('SELECT', 'INSERT', 'UPDATE', 'DELETE', 'CREATE', 'ALTER', 'DROP')

def verb_counts(rows):
    counts = Counter()
    for row in rows:
        statement = row['statement'].strip().upper()
        for verb in VERBS:
            if statement.startswith(verb):
                counts[verb] += 1
                break
    return counts
```

The function counts statements by their first word. `Counter` tallies values. A spike in DELETE or DROP needs review. A spike in SELECT may be reporting. Compare with a baseline. Validation status: NOT_TESTED.

### JSON output

```python
import json

def write_jsonl(rows, output_path):
    with open(output_path, 'w', encoding='utf-8') as handle:
        for row in rows:
            handle.write(json.dumps(row, sort_keys=True) + '\n')
```

JSON Lines preserves the statement text. Keep the output separate from source logs. Preserve the raw log line in each object. A parser may trim whitespace from a statement. The raw text supports verification.

## 5. Advanced Topics

### Encryption and sensitive data

Database logs may contain statement text with personal data. They may contain bind values. Restrict access to the working copy. Record who read the logs. Use masking where policy requires it. Do not alter the source evidence.

### Cross-source correlation

Join database events with web logs and process creation. A statement that follows a suspicious request gains meaning. A service account used from a new host may indicate credential theft. See `[[Application-Logs]]` and `[[Event-Correlation]]`.

### Anti-forensic indicators

An attacker with database administrator rights may disable auditing. Indicators include a gap in statement records, an audit table that was truncated, and a policy changed during the incident. Compare with a collector copy. See `[[Log-Tampering-Indicators]]`.

### Large-scale processing

A busy database writes many statements. Use a parser that streams records. Keep the original log. Normalize in a working directory. Count parsed and rejected records. A rejection spike may indicate a format change.

### Cloud databases

Managed database services write logs to provider monitoring. Fields differ from on-premises products. Preserve the request identifier. See `[[Cloud-Audit-Logs]]`. Export early because retention is short. A managed service may hide host level evidence. The provider log becomes the main source of database activity.

### Transaction log limits

A transaction log records changes for recovery. It may be truncated after a backup. An investigator should ask about backup and truncation policy. A truncated log cannot show older changes. Do not treat a missing transaction as proof that no change occurred.

### Privacy and minimization

Statement text may contain personal data. A log of a query may include an email address or an identifier. Handle working copies under the organization's privacy rules. Record access. Use masking only on derived output. Keep the source intact.

### Research and validation

Read the vendor documentation for the version in the case. Parse a small sample by hand. Compare with script output. Record the validation result. A parser that assumes the wrong field order can misattribute a statement. Label output as preliminary until checked.

## Common mistakes to avoid

Do not assume audit logging was enabled. Check the policy. Do not treat a shared application account as a person. Do not assume a transaction log is an audit log. Do not ignore error logs. Do not parse a vendor format without a sample.

## Summary

Database logs record connections, statements, errors, and changes. Types differ by product. Check the audit policy before interpreting gaps. Parse into a common schema, normalize time, and group by session. Correlate with application and network evidence. Protect statement text because it may contain personal data. Absence of an audit record does not prove that no statement ran.

### Practical checks before reporting

A database finding needs four checks. First, confirm that auditing was enabled for the event type in question. A statement that was never audited leaves no record. Second, confirm that the account in the record is the account that actually ran the statement. Shared application accounts are common. Third, confirm that the client address in the record matches the application server, not the end user. Fourth, confirm that the timestamp uses the timezone you assumed. A local time record can appear an hour off during daylight saving changes.

Record each check in the case notes. A reader should see why a statement was accepted as evidence or set aside. A negative check limits the conclusion. It does not end the investigation.

### Handling derived database timelines

A parsed database timeline is derived evidence. Store it in a working directory. Record the parser version, the field mapping, and the time normalization rule. A vendor may change field names between versions. A mapping that worked for one export may fail for another. Keep the raw line or raw JSON object in the timeline. A reviewer can then verify a field without reopening the source log.

Sensitive values may appear in statement text. Apply the organization's privacy rules to derived output. Do not alter the source evidence. Record who accessed the working copy. See `02-Chain-of-Custody/` for access records.

### Limits of statement evidence

A statement record shows a request to the database. It does not show the result unless a status or row count field exists. It does not show what the client did with returned data. A query that returned rows supports a conclusion about reading, not about copying. A copy conclusion needs network or file evidence. Keep that boundary explicit in the report.

### Reporting database findings

A database finding should name the statement, the account, the session, the client address, and the time. It should state whether the account was shared by an application. It should state whether auditing covered the statement. It should list an alternative explanation such as a scheduled report. A statement supports a conclusion about a request to the database. A conclusion about a person needs application or identity evidence.

When a row count is large, compare it with normal application behavior. A bulk export may be routine. Ask the data owner before calling it theft. Keep the raw statement text in the timeline. A summary can lose the qualifiers that explain the query.

A database server may write to several files at once. List every file in the case inventory. A single error log rarely tells the whole story.

A final reminder about scope. A database may host many applications. A statement in one database says nothing about another database on the same server. Record the database name in every timeline row. A query that names a table without a database may be ambiguous when several databases share table names. Read the session context and the connection record before assigning the statement to a case database.

An investigator should also record the database product version. Field names and log locations change between releases. A parser validated on one version may not work on another. Keep the version with the case notes and label parsed output as preliminary until the mapping is checked on a sample.

## References

- [MySQL server logs documentation](https://dev.mysql.com/doc/refman/8.0/en/server-logs.html) — Oracle. Accessed 2026-11-27.
- [PostgreSQL logging configuration](https://www.postgresql.org/docs/current/runtime-config-logging.html) — PostgreSQL Global Development Group. Accessed 2026-11-27.
- [SQL Server Audit documentation](https://learn.microsoft.com/en-us/sql/relational-databases/security/auditing/sql-server-audit-database-engine) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-92, Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
- [Python json module documentation](https://docs.python.org/3/library/json.html) — Python Software Foundation. Accessed 2026-11-27.
