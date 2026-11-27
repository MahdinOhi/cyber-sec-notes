---
title: MySQL Documentation
module: References and Resources
category: Platform Documentation
resource_type: official-documentation
difficulty: Beginner to Intermediate
status: UNVERIFIED
last_verified: 2026-11-27
tags:
  - references
  - official-documentation
  - mysql
  - database
  - sql
url: https://dev.mysql.com/doc/
related_modules:
  - "02-System-Security"
  - "06-Operating-System-Security"
  - "07-Web-Security"
  - "11-Identity-and-Access-Management"
  - "14-Practical-Labs-and-CTFs"
  - "15-References-and-Resources"
---

# MySQL Documentation

> [!info]+ Key idea
>
> MySQL documentation covers the MySQL server, client tools, reference manual, and related products. This note explains the structure of that documentation and identifies the pages that matter for database security work.

> [!warning]+ Verification limitation
>
> Direct fetches to `dev.mysql.com/doc/`, a version-specific reference manual path, and `mysql.com` all returned HTTP 403 on 2026-11-27. These are the known official addresses, but the automated check was blocked. This note is marked `UNVERIFIED`. Open the pages in a normal browser and update the status after a human check.

## Introduction

MySQL is a widely used relational database system owned by Oracle. Its documentation includes the MySQL Reference Manual, guides for client tools, and product documentation for related components. The manual is the primary source for SQL syntax, server options, user management, and replication.

A learner meets MySQL in web stacks and in lab exercises. Database security with MySQL depends on user accounts, privileges, network exposure, and transport protection. The official manual defines each mechanism. This note explains how to find those definitions without relying on copied configuration snippets.

This note does not invent a version number or a release date. The version you read must be selected on the official site and recorded in your own notes.

## Reference record

| Field | Value |
|---|---|
| Official organization | Oracle and the MySQL documentation team |
| Documentation name | MySQL Reference Manual and product guides |
| Official URL | https://dev.mysql.com/doc/ |
| Purpose | Document MySQL server, clients, SQL syntax, administration, and related products |
| Main sections | Reference manual, installation and upgrade guides, client tool guides, connector guides, release notes |
| Important technical topics | Users, privileges, authentication, TLS, logging, backup, replication, SQL syntax |
| Version information | The manual is published in version-specific editions selected from the documentation index; no version is asserted here because fetches were blocked |
| Target audience | Database administrators, application developers, security learners |
| Recommended starting point | Open the documentation index in a browser, select your server version, then open the security chapter of the reference manual |
| Related vault modules | `02-System-Security`, `06-Operating-System-Security`, `07-Web-Security`, `11-Identity-and-Access-Management`, `14-Practical-Labs-and-CTFs`, `15-References-and-Resources` |
| Known limitations | Automated fetches were blocked; version selection is essential; some content covers licensed enterprise features |
| Last verified | 2026-11-27, with blocked fetches recorded |

## What the documentation contains

The MySQL documentation site groups material by product and version. The Reference Manual is the largest part. It contains chapters on SQL syntax, data types, server administration, security, replication, and optimization. Separate manuals cover MySQL Shell, Workbench, connectors, and utilities.

A version selector is central to using the site. MySQL publishes several release lines, and options differ between them. A setting documented for one line may not exist in another. A learner should select the version that matches the installed server before reading a chapter.

The official pages were blocked for automated fetching on the verification date. That response is typical of sites with automated traffic controls. It is not evidence that the documentation is missing. The status `UNVERIFIED` records the limitation of the check, not a judgment about the publisher.

## Important technical topics

### User accounts and privileges

MySQL uses accounts to control access. An account has a name, authentication details, and privileges. The manual documents how accounts are created and how privileges are granted and revoked. A learner should read those chapters before changing a lab server.

The security principle is small and clear. Give each application or lab task the privileges it needs and no more. A learner can test this by creating a restricted account and attempting an operation outside its privileges.

### Authentication

The manual documents authentication methods and password handling. It explains how accounts are matched to client connections. This topic connects to `11-Identity-and-Access-Management`. The documentation gives exact syntax. NIST guidance explains the assurance concepts behind authentication choices.

### Transport security

MySQL supports encrypted connections. The manual explains how to configure certificates and require encrypted transport. The certificate material itself is documented in `[[OpenSSL-Documentation]]`. Combine the two sources for a complete picture.

### Logging and auditing

The manual describes server logs and audit capabilities. A learner in `09-Digital-Forensics` should understand which logs exist, but this vault does not claim a specific configuration. The available options depend on the server version and edition.

### SQL injection context

MySQL documentation defines SQL syntax and privileges. It does not define application security. A learner studying SQL injection should use the OWASP cheat sheet in `[[OWASP-Documentation]]`. The database manual helps explain what a query can do once it reaches the server.

## Navigating the documentation

The following diagram shows a safe route through a versioned documentation set.

```mermaid
flowchart TD
  A["MySQL question"] --> B["Open the documentation index in a browser"]
  B --> C["Select the installed server version"]
  C --> D["Choose the manual and chapter"]
  D --> E["Read syntax and notes"]
  E --> F["Apply in an isolated lab"]
  F --> G["Verify with a query"]
  G --> H["Record version and date"]
```

The browser step is explicit because the automated check was blocked. The version step comes before the chapter step because options differ between release lines. The final step records what was actually read.

A practical sequence for a learner studying privileges looks like this. Open the documentation index in a browser. Select the version installed in your lab. Open the chapter on account management. Read the syntax for creating an account and granting a privilege. Apply one change in a local database. Verify with a query.

```text
https://dev.mysql.com/doc/
https://dev.mysql.com/doc/refman/8.4/en/
https://www.mysql.com/
```

The second address is recorded as an example of a version-specific manual path that was attempted. It returned HTTP 403 during verification. Do not treat the example version as a recommendation. Select the version that matches your lab.

```sql
CREATE USER 'lab_reader'@'localhost' IDENTIFIED BY 'synthetic_value';
GRANT SELECT ON lab_db.lab_table TO 'lab_reader'@'localhost';
```

These statements use synthetic names and a synthetic value. They are meant only for an isolated lab. The expected result is an account that can read one table and cannot modify it. No output is fabricated because it depends on your configuration.

## Important pages for practical implementation

| Page or pattern | What it gives you | Limitation |
|---|---|---|
| Documentation index | Entry point and version selector | Automated fetch blocked on verification date |
| Reference Manual | SQL, administration, security chapters | Must select the correct version |
| Installation guides | Setup steps for a version | Platform-specific detail |
| Client and connector guides | Tool behaviour | Separate from server manual |
| Release notes | Changes and fixes | Version-specific |
| Account management chapter | Users and privileges | Requires careful lab testing |

> [!warning]+ Check your version
>
> A copied statement from a tutorial may use an option that your server does not support. Always match the documentation version to the installed server.

## Practical example

A learner wants to confirm that a restricted account cannot modify a table. Read the account management chapter in the manual for your version. Create a synthetic table and account in a local lab. Grant one privilege. Connect as that account and attempt an update. Record the observed result.

```text
1. Select the manual version
2. Read the account management chapter
3. Create a synthetic table and account
4. Grant one privilege
5. Attempt an action outside that privilege
6. Record the result
```

The documentation supplies the syntax. The lab supplies the evidence. No command output is invented in this note.

## Target audience and prerequisites

The manual suits database administrators and developers. A learner should know basic SQL before reading the administration chapters. Security learners should complete introductory database work before studying authentication and privilege configuration.

## Reliability and limitations

The MySQL documentation is a primary source, but the verification method failed. The 403 responses mean this note cannot assert that the exact URLs serve the expected pages at the time of writing. A human should open them and update the status.

Another limitation is version selection. MySQL has multiple release lines. Some features belong to licensed editions. This vault does not claim that a feature is available in your edition. Check the manual for the server you installed.

The manual documents the database, not the application that uses it. Secure application code is a separate subject covered by OWASP material.

## Recommended starting point

Open the documentation index in a normal browser. Select your server version. Read the security chapter of the reference manual and the account management section. Create one restricted account in a local lab and test it. Record the version and the date.

For web security work, continue with `[[OWASP-Documentation]]`. For an alternative open-source database with a fully verified documentation set, read `[[PostgreSQL-Documentation]]`.

## Related vault notes

- [[PostgreSQL-Documentation]] — an alternative relational database with verified documentation paths.
- [[OpenSSL-Documentation]] — certificate material for encrypted connections.
- [[OWASP-Documentation]] — application-side guidance for database-backed systems.
- [[00-Documentation-Index]] — the entry point for this folder.

Use path text for modules outside this domain. Write `07-Web-Security/` as a folder reference rather than an Obsidian wiki link.

## Questions learners ask

Why is this note unverified? The official addresses returned HTTP 403 to an automated fetch. The addresses are known official paths, but the check could not confirm the page content.

Which manual version should I read? The version installed in your lab. The documentation index provides the selector.

Does the manual explain SQL injection prevention? It explains SQL and database privileges. Use the OWASP cheat sheet for prevention guidance.

## Common mistakes

The first mistake is copying a statement from a tutorial without checking the manual version. MySQL has several release lines. An option in one line may be absent in another. Select the version that matches your server before reading a chapter.

The second mistake is using a broad account in a lab. A convenient account with many privileges teaches the wrong habit. Create a narrow account and test what it cannot do. The manual explains the syntax.

The third mistake is treating a blocked fetch as a dead link. The official MySQL addresses returned HTTP 403 to an automated check. That response often means bot protection. Open the page in a normal browser before changing the status of this note.

The fourth mistake is ignoring the application layer. A database can be configured carefully while an application exposes credentials. Read the OWASP material in `[[OWASP-Documentation]]` for the application side.

## Practice plan

A learner can follow a simple cycle. Open the documentation index in a browser. Select the installed server version. Read one account management section. Apply one change in a local database. Verify with a query. Record the version and the result.

For security study, use this order. Start with accounts and privileges. Move to authentication. Then read the transport security chapter. Finish with logging and audit capabilities. Each step depends on the previous one.

For comparison, read `[[PostgreSQL-Documentation]]` after this note. Both are relational databases with similar concepts and different terminology. Comparing the two helps a learner separate general database principles from product-specific syntax.

Use synthetic data in every exercise. Snapshot the database before changing privileges. Remove test accounts when the lab ends.

## Deep dive: using a manual that you cannot fetch automatically

### Why the version selector matters

The MySQL manual is published in editions for different release lines. Options and defaults differ. A statement copied from an edition for a different line may be rejected. The documentation index provides the selector. A learner should choose the installed server version before reading any chapter.

This note cannot assert a specific current version because the automated fetch was blocked. That is a deliberate limitation. The reader must confirm the version on the official site and record it in their own notes.

### Reading the account chapters

The account chapters describe how identities are named and matched to client connections. A user name includes a host component. The documentation explains how the server selects the matching account. A learner who ignores the host component may create an account that cannot connect from the intended machine.

Privileges are granted on objects and scopes. The manual lists each privilege and what it permits. A lab account should receive the smallest set that allows the exercise.

### Transport and data protection

The manual describes encrypted connections and key configuration. Pair the relevant chapter with `[[OpenSSL-Documentation]]` for certificate concepts. The database documentation states what to configure. The toolkit documentation explains the material you configure.

Data at rest is documented separately. A learner should record which protection is enabled in the lab and what it does not cover.

### Handling blocked pages

A blocked fetch is a common situation with vendor documentation. HTTP 403 often means automated traffic control. The correct response is to open the page in a browser and then update the note with a human-verified status. Do not replace an official URL with a mirror just because the mirror is easier to fetch.

This principle applies across the library. The status label records the verification method. It does not judge the publisher.

## Questions learners ask

Why is this note unverified? The official addresses returned HTTP 403 to an automated request. The addresses are known official paths. A human check in a browser can change the status to active.

Which manual edition should I use? The one matching your installed server. The index provides a selector. Do not rely on a version from an old tutorial.

Where is the SQL injection guidance? In the OWASP material described in `[[OWASP-Documentation]]`. The MySQL manual defines queries and privileges; it does not define application security.

How does this compare with PostgreSQL? Read `[[PostgreSQL-Documentation]]` for a verified alternative. The concepts transfer, but the syntax and terminology differ.

## Verification record

Three official addresses were attempted on 2026-11-27. The documentation root, a version-specific manual path, and the vendor home page all returned HTTP 403. The note is marked `UNVERIFIED` because the automated check could not confirm the content. The addresses are known official paths and are recorded as such.

A human check in a normal browser may succeed. If it does, update the status and the last verified date. Record which manual edition you opened. Do not replace the official address with a third-party mirror just because the mirror is easier to fetch.

No version number is asserted in this note. MySQL publishes several release lines. A learner must select the matching edition on the official site before relying on any syntax or option.

The verification limitation applies to the addresses, not to the reputation of the publisher. It is recorded so that later agents know the exact state of the check and can repeat it.

## References

- [MySQL documentation](https://dev.mysql.com/doc/) — Oracle. Direct fetch returned HTTP 403 on 2026-11-27; UNVERIFIED by fetch.
- [MySQL reference manual example path](https://dev.mysql.com/doc/refman/8.4/en/) — Oracle. Direct fetch returned HTTP 403 on 2026-11-27.
- [MySQL home page](https://www.mysql.com/) — Oracle. Direct fetch returned HTTP 403 on 2026-11-27.
