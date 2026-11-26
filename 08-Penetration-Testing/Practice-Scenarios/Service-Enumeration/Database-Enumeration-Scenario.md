---
title: Database Enumeration Scenario
aliases:
  - Database Enumeration Lab Exercise
tags:
  - penetration-testing
  - practice-scenario
  - service-enumeration
  - databases
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Module 10 Practice Scenarios
difficulty: Intermediate
---

# Database Enumeration Scenario

This scenario teaches safe database service enumeration in a local lab. You will identify database listeners, read version banners, and check whether authentication is required. You will not query table contents or extract data. The goal is a service inventory with clear limits.

> [!info]+ Key idea
>
> A database service reveals its type and version before you authenticate. That information is useful for inventory and patch planning. Reading application data is a different activity and needs separate authorization.

Code validation label: NOT_TESTED. Commands were reviewed against official documentation but were not executed in a live lab during writing.

---

## Scenario Title

Database Service Identification on Lab Host `10.10.40.51`.

Modern stacks often place several database systems on one host or on nearby containers. A tester needs to recognize the listeners. Common examples include MySQL on TCP port 3306, PostgreSQL on 5432, Redis on 6379, and MongoDB on 27017. Ports can be changed, so a port number is a clue, not a guarantee.

The lab target is a local VM with four database services in containers. Authorization AUTH-2026-11-032 permits banner reads and metadata queries. It forbids data queries, credential guessing, and writes.

---

## Difficulty Level

| Attribute | Value |
|---|---|
| Overall difficulty | Intermediate |
| Prior knowledge needed | TCP service scanning and banner reading |
| New concepts introduced | Database protocol banners, authentication requirement, metadata endpoints |
| Technical risk in lab | Moderate. Some clients send handshake data automatically. |

The risk is subtle. Connecting with a normal client may send more than a banner request. In this lab you will use read-only metadata commands and stop. Each command is explained before use.

---

## Estimated Completion Time

| Activity | Time |
|---|---|
| Review authorization and client behaviour | 30 minutes |
| Scan database ports | 30 minutes |
| Read banners safely | 45 minutes |
| Query metadata endpoints | 40 minutes |
| Write the inventory | 30 minutes |
| Total | About 175 minutes |

Allow extra time for client installation if your lab image lacks tools. Use package managers only. Do not download database clients from unknown sources.

---

## Learning Objectives

After finishing this scenario you can:

1. List common default ports for several database systems.
2. Confirm database listeners with Nmap service detection.
3. Read a version banner without authenticating.
4. Explain why a banner is a clue and not a confirmed vulnerability.
5. Check whether a service requires authentication using safe metadata commands.
6. Distinguish metadata from application data.
7. Record every command that could send handshake data.
8. State defensive options for database exposure.

---

## Background Story

Aster Range Academy runs a fictional project host with several database containers. The academy wants an inventory of listeners and versions. The containers were deployed for a workshop with loose defaults. Authorization AUTH-2026-11-032 permits safe identification only.

Your team must produce a database service inventory. It should list each port, the identified product, the version banner, and the authentication observation. It must not contain any row of application data.

The instructor has configured one service to return a generic banner. That forces you to use a second source. Another service requires authentication. A failed anonymous connection is a valid result.

---

## Lab Architecture

The lab uses a student VM and one lab host running four containers. The containers bind to the lab address only. The switch has no internet gateway.

```mermaid
flowchart TD
  A["Student VM 10.10.40.10"] --> B["Isolated lab switch"]
  B["Isolated lab switch"] --> C["Lab host 10.10.40.51"]
  C["Lab host 10.10.40.51"] --> D["MySQL container port 3306"]
  C["Lab host 10.10.40.51"] --> E["PostgreSQL container port 5432"]
  C["Lab host 10.10.40.51"] --> F["Redis container port 6379"]
  C["Lab host 10.10.40.51"] --> G["MongoDB container port 27017"]
  A["Student VM 10.10.40.10"] --> H["Nmap and safe clients"]
```

The diagram shows four listeners. Each may behave differently. The student VM runs Nmap first, then targeted clients. Evidence is written locally.

---

## Required Software

| Software | Purpose | Availability and licence status on 2026-11-26 |
|---|---|---|
| Nmap | Port and service detection | Free for end users under NPSL. Verified 2026-11-26 from official legal notice. |
| `mysql` client | Read MySQL banner | Free open-source client. Confirm package name. |
| `psql` | Read PostgreSQL banner | Free open-source client. Confirm package name. |
| `redis-cli` | Read Redis metadata | Free open-source tool. Confirm package name. |
| `mongosh` | Read MongoDB metadata | Free community tool. Confirm current availability and licence from the official project. |

Community client licences and package names can change. Verify each from official documentation before the session. If a client is unavailable, rely on Nmap service detection and record the limitation. Do not install a client from an untrusted source.

---

## Network Topology

| Host | Address | Role |
|---|---|---|
| Student VM | 10.10.40.10 | Enumeration workstation |
| Lab host | 10.10.40.51 | Runs database containers |
| Isolated network | 10.10.40.0/24 | No internet gateway |
| Scope | Four named ports on one host | No other hosts |

Confirm the container port bindings. A container mapped to all interfaces may be reachable from the host machine. The instructor should bind each to 10.10.40.51 only.

Confirm that no client on your VM points at a public database by default. Some tools read configuration files on startup. Check your environment before connecting.

---

## Scope and Authorization

> [!warning]+ Authorization boundary
>
> Connect only to 10.10.40.51 on ports 3306, 5432, 6379, and 27017. Read banners and metadata only. Do not query tables, do not write data, and do not guess credentials.

Authorization AUTH-2026-11-032 states:

- Authorized assets: the four named database listeners.
- Authorized actions: service detection, banner reads, and safe metadata commands.
- Authorized window: the practical session.
- Prohibited actions: data queries, writes, credential guessing, and connections to other hosts.
- Data handling: do not copy application data into notes.
- Emergency stop: instructor can halt activity.

The line between metadata and data matters. A version string is metadata. A list of rows is data. A list of database names is borderline. In this exercise, do not request database names. Record only what the protocol returns during a normal unauthenticated handshake.

---

## Initial Conditions

Confirm these before you begin:

1. Your VM has address 10.10.40.10.
2. Nmap supports `-sV`.
3. The four containers are running on the lab address.
4. Client tools are installed or you have recorded their absence.
5. Your evidence folder exists.

If a service is not running, ask the instructor. Do not start a container yourself with a public binding.

---

## Starting Information

```text
Engagement: ATR-2026-032
Client: Aster Range Academy (fictional)
Target: 10.10.40.51
Ports: 3306, 5432, 6379, 27017
Authorization: AUTH-2026-11-032
Deliverable: database service inventory
```

The brief names the ports. You must identify the products and versions. Do not assume that each port hosts the expected product. The lab may have changed a port on purpose.

---

## Reconnaissance Tasks

Each database protocol has its own greeting. Understanding the greeting helps you read output correctly. A MySQL server sends an initial handshake packet as soon as a TCP connection opens. That packet contains a protocol version and a server version string. The client normally replies with authentication data. In this lab you read the greeting and stop before sending credentials.

PostgreSQL uses a startup message from the client. The server replies with an authentication request and often includes a parameter list with the server version. Even when authentication fails, the first response can reveal the product. Redis uses a simple text protocol. The `INFO` command returns sections of plain text server metadata. MongoDB uses a binary wire protocol. The `buildInfo` command returns a document with version fields.

These mechanisms explain why a normal client can reveal useful data. They also explain why you should be careful. A client is a program that follows protocol rules. It may send more than a single read command. That is why each command in this scenario is explained before use.

A port reference helps with planning:

| Service | Common default port | Notes |
|---|---|---|
| MySQL | 3306 | Initial handshake reveals version |
| PostgreSQL | 5432 | Startup message and parameters |
| Redis | 6379 | Text protocol, `INFO server` is read-only metadata |
| MongoDB | 27017 | `buildInfo` returns version data |

A port number is only a convention. An administrator can move a service to any port. Service detection is stronger than a port assumption.

Start with service detection.

```bash
nmap -sT -sV --max-rate 100 -p 3306,5432,6379,27017 10.10.40.51
```

Purpose: detect service names and versions on the four ports. Expected output shows a state and a service column for each port. This output is illustrative, not captured from a real run. A generic service name means Nmap could not identify the product. That is a valid result.

Read the MySQL greeting banner with a client connection that sends no query.

```bash
mysql --protocol=TCP -h 10.10.40.51 -P 3306 --connect-timeout=3 -e ''
```

Purpose: connect and read the server greeting without issuing a query. The `-e ''` flag sends an empty command. Expected output is a greeting line or an access denied message. This output is illustrative. An access denied message still reveals a server version in many builds. Record exactly what appeared.

Read the PostgreSQL banner with `psql` in a way that avoids a password prompt.

```bash
PGCONNECT_TIMEOUT=3 psql "postgresql://lab@10.10.40.51:5432/postgres" -c '' 2>&1 | head -n 5
```

Purpose: attempt a harmless connection and capture the first lines. The empty command sends no query. Expected output includes a version or authentication error. This output is illustrative. Do not supply a password.

For tool background, see [[Database-Enumeration]] and [[Nmap-for-Enumeration]].

---

## Enumeration Tasks

Redis provides a metadata command that returns server information. Use only the server section and stop.

```bash
redis-cli -h 10.10.40.51 -p 6379 --raw INFO server
```

Purpose: read Redis server metadata. Expected output includes version and process details. This output is illustrative. Do not run `KEYS *` and do not read stored values. Those are data operations.

MongoDB exposes a build information command. Use the official client in read-only mode.

```bash
mongosh "mongodb://10.10.40.51:27017" --quiet --eval 'db.runCommand({buildInfo: 1}).version' --norc
```

Purpose: read the MongoDB server version. Expected output is a version string or an authentication error. This output is illustrative. If authentication is required, record that and stop. Do not list databases.

Compare each product with the Nmap result. If they disagree, state both. A generic Nmap banner plus a client version string is a good combination. Two matching strings raise confidence.

Container deployment adds a detail worth recording. A container may publish a port on the host address while the database process believes it is on an internal network. The version string comes from the process inside the container. The address you connect to belongs to the host. Both are true. Write them separately so a reviewer does not think the version was read from a different machine. If the instructor changed a port mapping, note the change in your evidence header.

Record negative results as carefully as positive ones. If a client is missing from your image, write "client not available" in the evidence file rather than leaving a gap. If a port is filtered, check the container state and then record the state. A reviewer should see why each line is present. Silence in a report is easy to misread as an oversight.

Another caution concerns authentication errors. A client may print a long error that includes configuration details. Keep only the lines needed to prove that authentication was required. Do not paste an entire stack trace into the report. Trimmed raw output is acceptable if you state that you trimmed it and keep the original file unchanged.

Record the authentication observation for each service. A service that denies anonymous access is not a finding. It is a configuration fact. A service that answers anonymously is also a fact. Do not label either as vulnerable without a tested impact.

---

## Vulnerability Analysis Tasks

A version string is a lead for research, not a vulnerability. Write questions for the next phase.

Valid notes include:

- Port 3306 returned a MySQL style greeting.
- Redis returned server metadata without authentication.
- MongoDB required authentication.

Invalid notes include:

- Redis is vulnerable because it answered anonymously.
- The database version is outdated.
- Anonymous access means full data exposure.

Each invalid note requires evidence you did not collect. If you need a method for version research, use path text `08-Penetration-Testing/Vulnerability-Analysis/` and review [[Software-Version-Analysis]].

---

## Exploitation Validation Tasks

No exploitation is authorized or performed. You read handshake banners and metadata. You did not query a table, write a key, or authenticate.

Record "no exploit executed" in your notes. Add a line stating that no data retrieval command was used. This matters because some metadata commands can be confused with data commands by a reviewer. Naming them explicitly removes doubt.

---

## Privilege Analysis Tasks

You connected without valid credentials. That is an anonymous protocol context. It is not a user account in the application.

Write one sentence stating that no credentials were supplied. Add a sentence stating that no data read or write occurred. Do not claim you had database privileges. A greeting is not a login.

---

## Evidence Collection Tasks

Save raw output from each source.

```text
evidence/
  nmap-databases.txt
  mysql-banner.txt
  postgres-banner.txt
  redis-server-info.txt
  mongo-version.txt
  database-inventory.md
```

Add a header with the command, target, date, and authorization reference. Do not edit bodies. If a client returned an error, save the error text. An error often proves that authentication is required.

Mark all output as illustrative if it came from the lab dataset. Never present invented version strings as captured evidence. Do not include any application data.

---

## Reporting Tasks

Write the inventory with columns for port, identified product, version evidence, authentication observation, and confidence. Add a short paragraph on method.

Include a data handling statement:

```text
No table, document, key, or record was read. No credential was supplied.
No write command was sent. Output contains protocol metadata only.
```

Add a defensive section. Bind database services to trusted interfaces. Require authentication. Remove public metadata where possible. Monitor repeated connections from one source. State these as options.

Peer-review by asking a classmate to match one version string to a raw file. If they cannot, lower the confidence.

Close the report with a short note on patch planning. Version information is most useful when it feeds a maintenance process. A client can compare the observed string with vendor advisories. That comparison is a separate task and belongs in the vulnerability identification module. Keeping the tasks separate prevents a service inventory from turning into an unsupported severity list.

---

## Expected Observations

A correct submission identifies four services. It shows at least one version string from a client and one from Nmap. It shows an authentication observation for each service.

You should see at least one generic Nmap banner or one denied connection. That is intentional. You should not see any application data.

You should not report a vulnerability severity. If you have one, remove it from this deliverable.

---

## Hints

Use Nmap first. It gives you a neutral view before any client sends a handshake.

Keep client commands empty of queries. An empty command is enough to read a greeting.

Read only the `server` section of Redis information. Other sections may include operational data.

Treat a denied connection as evidence of authentication. It is a useful inventory result.

Write the exact command in each evidence header. Some clients send more than you expect.

---

## Common Mistakes

Running `KEYS *` or listing databases. Those are data operations outside the brief.

Supplying a password from a previous lab. That is credential use.

Treating a version string as proof of a vulnerability. Research is required.

Assuming port numbers define products. Services can run on any port.

Copying application data into notes. Keep output to metadata.

Skipping the data handling statement. A reviewer needs to know what you did not do.

---

## Cleanup Instructions

1. Save all evidence files.
2. Close all database client sessions.
3. Confirm no client process remains. Use `ps` on Linux or Task Manager on Windows.
4. Restore the student VM snapshot if requested.
5. Confirm the containers remain bound only to the lab address.
6. Do not publish the inventory outside the course.

```powershell
Get-Process mysql,psql,redis-cli,mongosh -ErrorAction SilentlyContinue | Select-Object Id,ProcessName
```

Purpose: confirm no database client remains running. Privileges: none. Expected output is empty. This output is illustrative.

---

## Discussion Questions

1. Why is a greeting banner only a clue?
2. What is the difference between metadata and application data?
3. How does an anonymous context differ from an authenticated database user?
4. Why should a tester avoid `KEYS *` during enumeration?
5. What does a denied connection prove?
6. How would you restrict database exposure in a production network?
7. What changes if the services run in containers on a shared host?

---

## Further Learning Resources

- [[Database-Enumeration]] — database discovery theory.
- [[Service-Enumeration]] — where database enumeration fits in the lifecycle.
- [[Version-Detection]] — how service detection works.
- [[Nmap-for-Enumeration]] — flag reference.
- `07-Web-Security/` — how applications connect to databases.
- `02-System-Security/` — service hardening background.

---

## References

- [MySQL Documentation — Connecting to the Server](https://dev.mysql.com/doc/refman/8.4/en/connecting.html) — Oracle. Accessed 2026-11-26.
- [PostgreSQL Documentation — psql](https://www.postgresql.org/docs/current/app-psql.html) — PostgreSQL Global Development Group. Accessed 2026-11-26.
- [Redis Documentation — INFO](https://redis.io/docs/latest/commands/info/) — Redis. Accessed 2026-11-26.
- [MongoDB Manual — buildInfo](https://www.mongodb.com/docs/manual/reference/command/buildInfo/) — MongoDB. Accessed 2026-11-26.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project. Accessed 2026-11-26.
- [Nmap Legal Notices](https://nmap.org/book/man-legal.html) — Nmap Project. Accessed 2026-11-26.
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
