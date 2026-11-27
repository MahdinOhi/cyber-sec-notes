---
title: PostgreSQL Documentation
module: References and Resources
category: Platform Documentation
resource_type: official-documentation
difficulty: Beginner to Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - references
  - official-documentation
  - postgresql
  - database
  - sql
url: https://www.postgresql.org/docs/
related_modules:
  - "02-System-Security"
  - "06-Operating-System-Security"
  - "07-Web-Security"
  - "11-Identity-and-Access-Management"
  - "14-Practical-Labs-and-CTFs"
  - "15-References-and-Resources"
---

# PostgreSQL Documentation

> [!info]+ Key idea
>
> The official PostgreSQL documentation covers the SQL language, server administration, client tools, and internal design. This note explains how to find the right section and which pages support database security work.

> [!note]+ Current and archive paths
>
> The documentation root at `https://www.postgresql.org/docs/` and the current path `https://www.postgresql.org/docs/current/` were both fetched successfully on 2026-11-27. Use a version-specific path when you need a reproducible citation.

## Introduction

PostgreSQL is an open-source relational database system. It is widely used in applications, labs, and production systems. Its documentation is maintained by the PostgreSQL Global Development Group and published on the project website.

The documentation is large. It includes a tutorial, a full SQL reference, server configuration, client applications, server administration, internals, and extension guidance. A learner who arrives from a web security course usually needs only a small part of it. This note identifies that part.

Database security depends on two layers. The database controls who can connect and what they can do. The operating system controls the files and processes that support the database. This note covers the first layer. `[[Linux-Documentation]]` and `[[CIS-Documentation]]` cover the second.

## Reference record

| Field | Value |
|---|---|
| Official organization | PostgreSQL Global Development Group |
| Documentation name | PostgreSQL documentation |
| Official URL | https://www.postgresql.org/docs/ |
| Purpose | Document SQL, server administration, client tools, internals, and extensions |
| Main sections | Tutorial, SQL reference, server administration, client applications, developer guide, internals, release notes |
| Important technical topics | Roles, privileges, authentication, SSL, row security, audit logging, backups, SQL syntax |
| Version information | Versioned paths under `/docs/` plus a `current` path; both were verified on 2026-11-27 |
| Target audience | Database administrators, application developers, security learners, lab builders |
| Recommended starting point | Tutorial, then the SQL reference and the server administration chapter on roles |
| Related vault modules | `02-System-Security`, `06-Operating-System-Security`, `07-Web-Security`, `11-Identity-and-Access-Management`, `14-Practical-Labs-and-CTFs`, `15-References-and-Resources` |
| Known limitations | Large reference; version differences matter; security depends on application and OS configuration too |
| Last verified | 2026-11-27 |

## Main sections

### Tutorial

The tutorial introduces databases, SQL, tables, queries, joins, and transactions. It is the correct starting point for a learner who has not used a relational database. The examples are small and can be run in a local lab.

### SQL reference

The SQL reference documents every statement and function. It is organized alphabetically and by topic. A learner uses it to look up exact syntax, such as the form of a `CREATE ROLE` or `GRANT` statement. The pages include notes about behaviour and compatibility.

### Server administration

This part covers installation, configuration, roles, authentication, database creation, and monitoring. It is the most important part for security study. The chapters on client authentication and role privileges explain how access is controlled.

### Client applications

PostgreSQL ships client tools. The documentation describes their options and usage. A learner uses these tools to connect to a local database and inspect its state.

### Developer guide and internals

These sections explain extensions, procedural languages, and internal architecture. They are useful for advanced learners who need to understand query planning or storage. A beginner can skip them.

### Release notes

Release notes list changes and fixes by version. They matter when a behaviour changes between releases. Always check the notes for the version you use.

## Important technical topics

### Roles and privileges

PostgreSQL uses roles to represent users and groups. Privileges control what a role can do with an object. The documentation explains how roles are created, how membership works, and how privileges are granted and revoked. This connects directly to `11-Identity-and-Access-Management`.

The principle of least privilege is easy to apply in a lab. Create a role for a specific task, grant only the required privileges, and test what the role can and cannot do. The documentation defines the exact statements.

### Client authentication

The client authentication chapter explains how the server decides whether to accept a connection. It covers configuration rules, password-based methods, certificate-based methods, and the order in which rules are evaluated. A learner should read this chapter before changing an authentication setting in a lab.

### Transport security

The documentation explains how to require encrypted connections and how to configure certificates. This connects to `[[OpenSSL-Documentation]]` and `04-Cryptography`. The database documentation states the configuration. OpenSSL documentation explains the certificate material.

### Row-level security

Row-level security restricts which rows a user can see or change. The documentation describes policies and their evaluation. This is an advanced topic, but it is useful for a learner studying authorization in data systems.

### Audit logging

The documentation explains what can be logged and how to configure logging. A learner in `09-Digital-Forensics` should understand that database logs are one source of evidence among many. The documentation defines the available settings; the lab determines what is recorded.

## Navigating the documentation

The following diagram shows the route from a database task to a documented rule.

```mermaid
flowchart TD
  A["Database task"] --> B["Choose tutorial or reference"]
  B --> C["Find the chapter or statement"]
  C --> D["Check the version path"]
  D --> E["Read syntax and notes"]
  E --> F["Apply in a local lab"]
  F --> G["Verify with a query"]
  G --> H["Record version and result"]
```

The version check is important because SQL features and default settings change. The verification step matters because a statement can succeed while doing something other than what you intended. Read the result, not just the success message.

A practical sequence for a learner studying privileges looks like this. Open the tutorial if SQL is new. Open the server administration chapter on roles. Create a test role in a local lab. Grant one privilege. Connect as that role and attempt an action. Record what worked and what failed.

```sql
CREATE ROLE lab_reader LOGIN PASSWORD 'synthetic_value';
GRANT SELECT ON lab_table TO lab_reader;
```

These statements use synthetic names and a synthetic value. They are intended only for an isolated lab database. Do not use a real password. Replace the value in your own notes with a placeholder. The expected result is a role that can read the table but cannot change it.

## Important pages for practical implementation

| Page or pattern | What it gives you | When to use it |
|---|---|---|
| `https://www.postgresql.org/docs/` | Documentation index | Finding a chapter |
| `https://www.postgresql.org/docs/current/` | Current stable documentation | Reading today's guidance |
| Tutorial | Introductory SQL | Learning the basics |
| SQL reference | Exact statement syntax | Writing queries and roles |
| Server administration | Configuration and access control | Security study |
| Client applications | Tool options | Lab connections |
| Release notes | Version changes | Upgrades and behaviour checks |

> [!warning]+ Lab only
>
> Apply role and authentication changes only in a database you own. Do not modify a shared or production instance. Keep synthetic values in all examples.

## Practical example

A learner wants to confirm that a role cannot delete rows. Open the roles chapter and the reference page for `GRANT`. Create a table and a role in a local lab. Grant `SELECT` only. Connect as the role and attempt a delete. Record the error. No error text is fabricated here because it depends on your version and configuration.

```text
1. Create a synthetic table
2. Create a test role
3. Grant one privilege
4. Attempt an action outside that privilege
5. Record the observed result
```

The documentation supplies the syntax. The lab supplies the evidence.

## Target audience and prerequisites

The tutorial suits beginners. The server administration chapters suit learners who know basic SQL. A security learner should understand what a user, a privilege, and a connection are before reading authentication rules.

## Reliability and limitations

The PostgreSQL documentation is a primary source maintained by the project. It is detailed and stable for a given version. Its limitation is size. A learner should use the table of contents and the index rather than reading from start to finish.

Database security also depends on the operating system, the application, and the network. A secure role configuration cannot compensate for an application that exposes credentials. Combine this documentation with OWASP guidance and platform documentation.

Version differences matter. Use a version-specific path for a durable note. Record the version beside every configuration claim.

## Recommended starting point

Read the tutorial chapters on tables and queries. Then open the server administration chapter on roles. Create one role in a local lab and test its privileges. Finish by reading the client authentication chapter. This path moves from basic use to access control.

If your goal is web security, continue with `[[OWASP-Documentation]]` and the SQL injection cheat sheet. If your goal is system hardening, continue with `[[CIS-Documentation]]`.

## Related vault notes

- [[MySQL-Documentation]] — an alternative relational database with its own documentation set.
- [[OpenSSL-Documentation]] — certificate material used for encrypted database connections.
- [[Django-Documentation]] — a framework that connects to PostgreSQL through an object relational mapper.
- [[00-Documentation-Index]] — the entry point for this folder.

Use path text for modules outside this domain. Write `07-Web-Security/` as a folder reference rather than an Obsidian wiki link.

## Questions learners ask

Which documentation path should I bookmark? Use the version-specific path for your installed release. Use `current` when you want to track the latest stable version.

Does the documentation explain how to design a schema? It explains the tools and gives examples. Schema design is a separate skill that depends on the application.

Where does database security end and application security begin? The database controls access to data. The application controls how users reach that access. Both must be reviewed. OWASP material covers the application side.

## Common mistakes

The first mistake is reading documentation for the wrong server version. A setting or function may not exist in your installation. Check the server version before opening a chapter. Use a version-specific path for a durable note.

The second mistake is granting broad privileges in a lab. A convenient role with many permissions teaches bad habits. Create a narrow role and test its limits. The documentation gives exact syntax for each grant.

The third mistake is treating a framework's object relational mapper as a complete defence. The mapper builds parameterized queries, which reduce injection risk. Raw queries and dynamic fragments can still be unsafe. Read the OWASP SQL injection guidance alongside the database documentation.

The fourth mistake is forgetting that database security has two layers. The server controls access to data. The operating system controls files and processes. Hardening the server while leaving the host weak does not produce a secure system. Pair this note with `[[CIS-Documentation]]`.

## Practice plan

A short routine works well. Read one tutorial chapter. Write the query it describes in a local database. Open the matching reference page and read the notes. Then make one deliberate mistake and read the error. Record the server version.

For security study, use this order. Start with roles and privileges. Move to client authentication. Then read the transport security chapter. Finish with row-level security and logging. Each topic builds on the previous one.

For web security work, pair the query documentation with the OWASP cheat sheets. Build a small application with `[[Django-Documentation]]` and observe how the mapper generates queries. Then test a synthetic input that attempts to change a query. The lab result teaches more than a memorized rule.

Keep a copy of the database before each change. Use synthetic data only. Record which configuration you changed so the exercise can be repeated.

## Deep dive: the administrator chapters

### Client authentication

The client authentication chapter explains how the server evaluates a connection request. Rules are examined in order. A match determines whether a password, a certificate, or another method is required. The documentation gives the exact syntax for each rule.

A learner should read this chapter before changing a lab server. A rule placed in the wrong order can allow a connection you intended to block. Testing with a second local machine is safer than reasoning alone.

### Roles and privileges

The role chapters explain the difference between a login role and a group role, and how membership works. Privileges are granted on objects. The documentation states the default privileges and how they are changed. A learner can build a small table and grant `SELECT` to a test role, then confirm that `INSERT` fails.

This exercise teaches authorization in a concrete way. It supports `11-Identity-and-Access-Management` and prepares the learner for row-level security.

### Encryption and transport

The documentation explains how to require encrypted connections and how to configure certificates. A learner should pair this with `[[OpenSSL-Documentation]]`. The database page defines the configuration. The toolkit page explains how certificates are created and inspected.

Encryption at rest is a separate subject. The documentation describes the available options. A learner should record which option is used in a lab and what it protects.

### Logging and evidence

The logging chapters describe what the server can record. A learner in forensics should know which log shows a failed connection and which shows a query. The documentation defines the settings. The lab determines what is actually recorded.

For web application work, pair these chapters with `[[OWASP-Documentation]]`. The database controls access. The application decides how a user reaches that access. Both layers require review.

## Questions learners ask

Which path should I bookmark? Use the version-specific path for your installed server. The `current` path tracks the latest stable release and changes over time.

Does the documentation teach schema design? It explains the tools and gives examples. Good schema design depends on the application and is a separate skill.

Where should I record a configuration change? Keep a short table with the setting, the old value, the new value, the date, and the server version. That record makes later review possible.

How does this relate to MySQL? Both are relational databases with similar ideas and different terms. Read `[[MySQL-Documentation]]` after this note and compare the role and privilege models.

## Verification record

The documentation root and the `current` path were both reached on 2026-11-27. The root address is recorded in the frontmatter because it is the stable entry point. The `current` path is useful for reading the latest stable guidance.

No server version number is asserted in this note. PostgreSQL publishes version-specific documentation sets. A learner should select the set that matches the installed server and record that version in the lab notes. This is especially important for configuration parameters and SQL functions that changed between releases.

Verification here means the official addresses were reached. It does not mean every chapter was rechecked. A learner who needs exact syntax should open the relevant reference page for the selected version.

The documentation covers the database server and its tools. It does not cover the operating system, the network, or the application that connects to the database. Those layers have their own official sources in this folder.

## References

- [PostgreSQL documentation](https://www.postgresql.org/docs/) — PostgreSQL Global Development Group. Accessed 2026-11-27.
- [PostgreSQL current documentation](https://www.postgresql.org/docs/current/) — PostgreSQL Global Development Group. Accessed 2026-11-27.
