---
title: LDAP Enumeration Scenario
aliases:
  - LDAP Enumeration Lab Exercise
tags:
  - penetration-testing
  - practice-scenario
  - service-enumeration
  - ldap
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Module 10 Practice Scenarios
difficulty: Intermediate
---

# LDAP Enumeration Scenario

This scenario teaches Lightweight Directory Access Protocol (LDAP) enumeration in a local lab. LDAP is a protocol for reading and maintaining directory information. Directories hold records about users, groups, and resources. You will query a lab directory with read-only tools and interpret the tree structure.

> [!info]+ Key idea
>
> A directory is a structured database of identities. LDAP queries return entries and attributes. An anonymous bind may expose more than expected. What you can read is not the same as what you can change.

Code validation label: NOT_TESTED. Commands were reviewed against official documentation but were not executed in a live lab during writing.

---

## Scenario Title

Directory Information Enumeration of Lab LDAP Server `10.10.40.31`.

LDAP organizes data as entries in a tree. Each entry has a distinguished name (DN) that identifies its position. Attributes hold values such as a common name or a group member. A base DN is the starting point for a search. Understanding this model is required before you read tool output.

The lab target is a local OpenLDAP server with a fictional directory tree. Authorization AUTH-2026-11-030 covers anonymous read queries. Authentication, modification, and password attacks are forbidden.

---

## Difficulty Level

| Attribute | Value |
|---|---|
| Overall difficulty | Intermediate |
| Prior knowledge needed | Basic client-server concepts, name and address ideas |
| New concepts introduced | LDAP tree, distinguished name, base DN, bind, naming context, object class |
| Technical risk in lab | Low. Queries are read-only and rate limited. |

Intermediate is appropriate because the directory model is new to many students. The commands are short. The structure takes time to understand.

---

## Estimated Completion Time

| Activity | Time |
|---|---|
| Study the directory model and authorization | 35 minutes |
| Confirm LDAP ports and TLS settings | 25 minutes |
| Perform anonymous and authenticated-safe queries | 50 minutes |
| Read naming contexts and user attributes | 35 minutes |
| Write the directory report | 30 minutes |
| Total | About 175 minutes |

Allow extra time if the directory tree is new. Drawing the tree on paper often helps more than reading raw output.

---

## Learning Objectives

After finishing this scenario you can:

1. Describe a directory as a tree of entries.
2. Explain what a distinguished name identifies.
3. Perform a read-only LDAP search against a lab server.
4. Identify the naming contexts advertised by the server.
5. Explain the role of an anonymous bind.
6. List user and group attributes returned by a search.
7. Explain the difference between reading an entry and modifying it.
8. Write a report that separates facts from guesses.

---

## Background Story

Aster Range Academy operates a fictional directory for student accounts. The directory was created for a workshop. The academy wants to know what information is visible to an unauthenticated client. Authorization AUTH-2026-11-030 permits read-only LDAP queries against 10.10.40.31.

Your team must produce a directory report. It should list the base DN, naming contexts, and the types of entries visible. It should not include password hashes or any data that looks like a real person's private information. The dataset is fictional, but the habit of restraint matters.

The instructor has included a group entry that reveals a naming convention. That is the main teaching point. A convention is a clue, not a credential.

---

## Lab Architecture

The lab uses a student VM and one LDAP server on an isolated switch. The server listens on TCP port 389 for LDAP and TCP port 636 for LDAP over TLS (LDAPS). The directory contains fictional users, groups, and organizational units.

```mermaid
flowchart TD
  A["Student VM 10.10.40.10"] --> B["Isolated lab switch"]
  B["Isolated lab switch"] --> C["LDAP server 10.10.40.31"]
  C["LDAP server 10.10.40.31"] --> D["TCP port 389 LDAP"]
  C["LDAP server 10.10.40.31"] --> E["TCP port 636 LDAPS"]
  C["LDAP server 10.10.40.31"] --> F["Directory tree dc=range,dc=example"]
  F["Directory tree dc=range,dc=example"] --> G["People and Groups containers"]
  A["Student VM 10.10.40.10"] --> H["ldapsearch client"]
```

The diagram shows the two listeners and the tree root. LDAPS wraps LDAP in Transport Layer Security. In this lab the server uses a local certificate. You will use `ldapsearch` with the lab option that accepts the local certificate. Do not carry that option into a real engagement.

---

## Required Software

| Software | Purpose | Availability and licence status on 2026-11-26 |
|---|---|---|
| `ldapsearch` | Query the directory | Part of OpenLDAP utilities. Free open source. Confirm package name. |
| Nmap | Confirm ports and version | Free for end users under NPSL. Verified 2026-11-26 from official legal notice. |
| `jq` or text tools | Organize output | Free tools. Confirm package availability. |
| Text editor | Draw the tree and write the report | Any local editor. No licence concern. |

OpenLDAP utilities are included in most Linux distributions. Windows students can use a lab Linux VM. Do not install an unknown directory client from a third-party site.

---

## Network Topology

| Host | Address | Role |
|---|---|---|
| Student VM | 10.10.40.10 | Query workstation |
| LDAP server | 10.10.40.31 | Target directory |
| Isolated network | 10.10.40.0/24 | No internet gateway |
| Root DN | `dc=range,dc=example` | Fictional directory root |

Confirm the target address and that the resolver points at the lab DNS. A public resolver will not answer for the fictional domain. Check before you run any query.

Confirm that port 389 is reachable. If it is filtered, check the VM state before assuming a firewall rule. A powered-off VM produces the same port result as a filtered one.

---

## Scope and Authorization

> [!warning]+ Authorization boundary
>
> Query only 10.10.40.31. Perform read searches only. Do not bind with a password, modify entries, add entries, or submit password guesses. Do not query any other directory server.

Authorization AUTH-2026-11-030 states:

- Authorized assets: LDAP and LDAPS on 10.10.40.31.
- Authorized actions: anonymous bind, base search, subtree search, and attribute reads.
- Authorized window: the practical session.
- Prohibited actions: writes, password guessing, and queries to other servers.
- Data handling: do not copy password hashes or personal data into notes.
- Emergency stop: instructor can halt activity.

The prohibition on password hashes is absolute. If a search returns one, do not paste it into your evidence. Note that the attribute exists and move on. Reporting a hash without permission would expose material that the exercise does not need.

---

## Initial Conditions

Confirm these before you begin:

1. Your VM has address 10.10.40.10.
2. `ldapsearch` is installed and reports its version.
3. The target VM is at the clean snapshot.
4. The fictional root DN is known from the brief.
5. Your evidence folder exists.

If you are unsure about the root DN, ask the instructor. A wrong base DN returns an empty result that looks like a hidden directory. That is a common beginner error.

---

## Starting Information

```text
Engagement: ATR-2026-030
Client: Aster Range Academy (fictional)
Target: 10.10.40.31 LDAP and LDAPS
Base DN: dc=range,dc=example
Authorization: AUTH-2026-11-030
Deliverable: directory information report
```

The brief provides the base DN. In many real assessments you must discover it from naming contexts. This beginner-friendly variant gives it so you can focus on reading entries.

---

## Reconnaissance Tasks

Understand the entry model before you query. An entry is a record in the directory. Every entry has one or more object classes. An object class defines which attributes the entry may hold. A person class commonly holds a common name and a mail address. A group class commonly holds member references. The filter you send to `ldapsearch` selects entries by object class or by attribute value. If you do not know the object class, a broad filter such as `(objectClass=*)` lists everything. That is useful for discovery but noisy for reporting.

Distinguished names are built from relative names joined with commas. For example, a user entry might sit under a people container under the root. Reading the DN from right to left moves from the root toward the specific entry. This is the opposite of a file path. Beginners often reverse it and then misplace entries in their tree drawing.

Confirm the ports and service.

```bash
nmap -sT -sV --max-rate 100 -p 389,636 10.10.40.31
```

Purpose: confirm LDAP ports and service detail. Expected output shows port states and a version string. This output is illustrative, not captured from a real run. A filtered result means you should check the VM state first.

Read the server's naming contexts. The root DSE is a special entry that describes the server. It often advertises naming contexts supported by the directory.

```bash
ldapsearch -x -H ldap://10.10.40.31 -b "" -s base namingContexts
```

Purpose: read naming contexts from the root DSE with an anonymous bind. The `-x` flag selects simple authentication with an empty identity. The `-b ""` flag sets an empty base. The `-s base` flag limits the search to one entry. Expected output includes a `namingContexts` attribute with the fictional root. This output is illustrative.

Now search the directory tree for entries. Keep the attribute set small.

```bash
ldapsearch -x -H ldap://10.10.40.31 -b "dc=range,dc=example" -s sub "(objectClass=*)" dn
```

Purpose: list distinguished names under the base DN. The `-s sub` flag searches the whole subtree. The filter `(objectClass=*)` matches every entry. The final `dn` requests only the distinguished name attribute. Expected output is a list of DNs. This output is illustrative.

Review [[LDAP-Enumeration]] for directory concepts and [[LDAP-and-SNMP-Utilities]] for tool details.

---

## Enumeration Tasks

Read user-related attributes with a narrow filter.

```bash
ldapsearch -x -H ldap://10.10.40.31 -b "dc=range,dc=example" -s sub "(objectClass=person)" cn uid mail
```

Purpose: list common names, user identifiers, and mail attributes for person entries. Expected output includes several entries with those attributes. This output is illustrative. Do not request password attributes. If a server returns them without being asked, do not record the values.

Read group membership next.

```bash
ldapsearch -x -H ldap://10.10.40.31 -b "dc=range,dc=example" -s sub "(objectClass=groupOfNames)" cn member
```

Purpose: list group names and member DNs. Expected output shows group entries and their member lists. This output is illustrative. A member DN reveals a naming convention. Record the convention as a clue, not as a credential.

Test LDAPS with the lab certificate option.

```bash
LDAPTLS_REQCERT=never ldapsearch -x -H ldaps://10.10.40.31 -b "" -s base namingContexts
```

Purpose: read naming contexts over TLS with the local certificate. The environment variable disables certificate verification. Use it only in this lab. Expected output matches the plain LDAP result. This output is illustrative. In a real engagement, verify the certificate properly.

Draw the tree on paper. Start at the root DN. Add the containers you saw. Add a few representative entries. A drawing makes the structure easier to explain than a long list.

Certificate verification deserves a clear warning. The lab uses a local certificate that no public authority signed. Skipping verification is acceptable only because the target is an isolated lab VM whose identity the instructor confirmed. In a real engagement, a skipped check could send your query to an impostor. Use the proper trust store and confirm the subject name. Record in your report that the lab exception was used and why. A reader should never mistake the lab command for a production recommendation.

---

## Vulnerability Analysis Tasks

Directory visibility is a fact. A weakness requires policy and impact.

Valid notes include:

- Anonymous bind returned naming contexts.
- Person entries expose common names and mail attributes.
- Group entries reveal a DN naming convention.

Invalid notes include:

- The directory is vulnerable because it uses LDAP.
- The naming convention gives passwords.
- Anonymous bind means full administrative access.

Write questions instead. For example: should anonymous bind be restricted on a production directory? That is a policy question, and the answer depends on the organization. Do not answer it from a lab observation alone.

---

## Exploitation Validation Tasks

No exploitation is authorized or performed. LDAP searches are read operations. An anonymous bind is a normal protocol feature. It creates log entries but does not change the directory.

Record "no exploit executed" in your notes. If a search returns sensitive attributes, stop reading that attribute and report the observation to the instructor. Do not use the data.

---

## Privilege Analysis Tasks

You used an anonymous bind. That is a context with no authenticated identity. It is not an account and not a privileged role.

Write one sentence stating that no credentials were supplied. Add a sentence stating that no entry was modified. This closes the privilege question without pretending the anonymous context is a user account.

---

## Evidence Collection Tasks

Save raw search output in separate files.

```text
evidence/
  nmap-ldap.txt
  root-dse.txt
  dn-list.txt
  person-attributes.txt
  group-members.txt
  ldaps-root-dse.txt
  directory-report.md
```

Add a header with the command, target, date, and authorization reference. Do not edit the body of a raw file. If a file contains an attribute you must not keep, remove that value and note the removal in the report.

Mark all output as illustrative if it came from the lab dataset. Never present invented entries as captured evidence. Keep the tree drawing with the report so a reader can follow the DN structure.

---

## Reporting Tasks

Write the report with these parts:

1. Authorization, scope, and target.
2. Ports and service information.
3. Naming contexts and tree structure.
4. Entry types and attributes observed.
5. Data handling note stating that no password material was copied.
6. Defensive options and limitations.

Add a short defensive section. Restrict anonymous bind where it is not needed. Limit attributes visible to unauthenticated clients. Use LDAPS with proper certificate validation. Monitor repeated subtree searches from one source. State these as options, not as deployed controls.

Peer-review by asking a classmate to locate one attribute value in the raw file. If they cannot, fix the report.

The report should also state the search scope you used. A base search reads one entry. A one-level search reads children of the base. A subtree search reads the base and everything below it. Each scope has a different cost and a different meaning. Writing the scope beside each result makes your evidence reproducible.

Add a short noise note. A subtree search can return thousands of entries in a real directory. Each entry costs processing time on the server and bandwidth on the network. In a lab the tree is small. In a real engagement you would narrow the base and the filter. Recording that habit here prevents an accidental denial of service later. Write the search scope beside each command in your evidence header so a reviewer can see that you chose `base` or `sub` deliberately.

---

## Expected Observations

A correct submission shows the naming context. It shows several DNs under the base. It shows a few person and group entries with the requested attributes.

You should see at least one entry that reveals a naming convention. You should not see password hashes in your report. If you do, remove them.

You should not report a vulnerability severity. The deliverable is a directory information report.

---

## Hints

Use `-s base` with an empty base to read the root DSE. It is a small query with useful results.

Limit attributes in every search. Requesting everything often returns material you do not need.

Draw the tree before you write prose. A diagram prevents confusion about parent and child entries.

Treat LDAPS with care. The lab option that skips verification is not acceptable outside the lab.

Record a naming convention as an observation. Do not turn it into a password guess.

---

## Common Mistakes

Requesting all attributes and then copying sensitive values. Ask only for what the task needs.

Using `LDAPTLS_REQCERT=never` outside the lab. It disables a real protection.

Trying to bind with a guessed account. That is authentication testing and is out of scope.

Assuming anonymous bind is a vulnerability in every directory. Context matters.

Skipping the data handling note. A reviewer needs to know what you chose not to record.

Confusing a DN with a password. A DN identifies an entry.

---

## Cleanup Instructions

1. Save all evidence files.
2. Close any LDAP client sessions.
3. Delete temporary files outside the evidence folder.
4. Restore the student VM snapshot if requested.
5. Confirm no search process remains.
6. Do not publish the directory report outside the course.

```powershell
Get-Process ldapsearch -ErrorAction SilentlyContinue | Select-Object Id,ProcessName
```

Purpose: confirm no search process remains. Privileges: none. Expected output is empty. This output is illustrative.

---

## Discussion Questions

1. What does a naming context tell you about a directory?
2. Why is the root DSE useful to a tester?
3. How does a distinguished name identify an entry?
4. What is the difference between anonymous bind and an authenticated account?
5. Why should attribute requests be narrow?
6. How would you restrict anonymous reads on a production directory?
7. What did the group naming convention reveal, and what did it not reveal?

---

## Further Learning Resources

- [[LDAP-Enumeration]] — directory model and enumeration theory.
- [[LDAP-and-SNMP-Utilities]] — tool reference.
- [[Active-Directory-Enumeration]] — domain directory concepts for later study.
- [[Windows-Domain-Enumeration]] — related domain discovery.
- `06-Operating-System-Security/` — identity and access control background.
- `11-Identity-and-Access-Management/` — use path text for directory design concepts.

---

## References

- [RFC 4511 — Lightweight Directory Access Protocol (LDAP)](https://www.rfc-editor.org/rfc/rfc4511) — IETF. 2006. Accessed 2026-11-26.
- [RFC 4512 — LDAP Directory Information Models](https://www.rfc-editor.org/rfc/rfc4512) — IETF. 2006. Accessed 2026-11-26.
- [RFC 4514 — LDAP String Representation of Distinguished Names](https://www.rfc-editor.org/rfc/rfc4514) — IETF. 2006. Accessed 2026-11-26.
- [OpenLDAP Software Documentation](https://www.openldap.org/doc/) — OpenLDAP Project. Accessed 2026-11-26.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project. Accessed 2026-11-26.
- [RFC 1918 — Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF. 1996. Accessed 2026-11-26.
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
