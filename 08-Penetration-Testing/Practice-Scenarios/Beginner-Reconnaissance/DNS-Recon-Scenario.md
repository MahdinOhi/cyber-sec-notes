---
title: DNS Reconnaissance Scenario
aliases:
  - DNS Recon Lab Exercise
tags:
  - penetration-testing
  - practice-scenario
  - reconnaissance
  - dns
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Module 10 Practice Scenarios
difficulty: Beginner
---

# DNS Reconnaissance Scenario

This scenario teaches you to read the Domain Name System (DNS) as a source of structural information. You query a lab resolver for a fictional zone. You interpret each record type and record what it proves. No public DNS server is contacted.

> [!info]+ Key idea
>
> DNS maps names to data. Every record type answers a different question. Reading those answers carefully reveals how an organization names and places its services. Reading them carelessly produces confident mistakes.

Code validation label: NOT_TESTED. Commands were reviewed against official documentation but were not executed in a live lab during writing.

---

## Scenario Title

DNS Record Mapping of the Fictional `range.example` Zone.

DNS is a distributed directory service. It translates human-readable names into addresses and other data. A resolver answers questions from cached or authoritative data. An authoritative server holds the real records for a zone. In this lab you query a local authoritative server for a zone that exists only inside the lab.

The exercise avoids the public internet. The zone uses the reserved `.example` suffix defined in RFC 2606. Resolver queries stay inside 10.10.20.0/24. Any unexpected external answer means your resolver setting is wrong.

---

## Difficulty Level

| Attribute | Value |
|---|---|
| Overall difficulty | Beginner |
| Prior knowledge needed | Basic networking terms: name, address, server |
| New concepts introduced | Record types, authoritative answers, zone transfer, record security relevance |
| Technical risk in lab | Low. Read-only queries against one lab server |

The task is beginner level because each command is short. The thinking is not short. You must decide what an answer means. A single `A` record tells you little. Five record types together tell a story about service placement.

Review [[DNS-Reconnaissance]] and [[DNS-Records-Security-Relevance]] before starting. They explain why each record matters to a tester. This scenario gives you the practice.

---

## Estimated Completion Time

| Activity | Time |
|---|---|
| Confirm resolver and zone settings | 15 minutes |
| Query each record type and save answers | 60 minutes |
| Interpret answers and rate confidence | 45 minutes |
| Attempt the authorized zone transfer | 20 minutes |
| Write the record table and summary | 40 minutes |
| Total | About 180 minutes |

Budget extra time if `dig` output is new to you. The answer section and the authority section look similar at first glance. Learning to separate them prevents most beginner errors.

---

## Learning Objectives

After finishing this scenario you can:

1. Explain the role of an authoritative DNS server in your own words.
2. Use `dig` to query `A`, `AAAA`, `MX`, `TXT`, `NS`, `SOA`, `CNAME`, and `PTR` records.
3. Identify which section of a `dig` answer is the actual answer.
4. Describe the security relevance of each record type.
5. Perform a zone transfer against an authorized lab server and explain the result.
6. Distinguish a name that exists from a service that is running.
7. Record each observed record with its source and timestamp.
8. Explain why public DNS queries are out of scope in this exercise.

---

## Background Story

Aster Range Academy operates a fictional training domain. The academy wants students to practice DNS reading without touching a real organization. The instructor built an authoritative server on 10.10.20.53. It holds a copy of the `range.example` zone. The zone contains names used by the academy in previous exercises.

Your team holds authorization AUTH-2026-11-022. It permits read-only DNS queries and one zone transfer from the lab server. It forbids queries to any resolver outside the lab network. It forbids modifying the zone. You are a reader, not an administrator.

The deliverable is a record table. For each record you write the owner name, record type, value, and what the record proves. You also write a short paragraph describing the shape of the zone.

---

## Lab Architecture

The lab contains one student VM, one authoritative DNS server, and one client target VM that is not used in this scenario. The authoritative server listens on User Datagram Protocol (UDP) port 53 and Transmission Control Protocol (TCP) port 53. UDP carries ordinary queries. TCP carries larger answers such as zone transfers.

```mermaid
flowchart TD
  A["Student VM 10.10.20.10"] --> B["Isolated lab switch"]
  B["Isolated lab switch"] --> C["Authoritative DNS 10.10.20.53"]
  B["Isolated lab switch"] --> D["Target VM 10.10.20.40"]
  C["Authoritative DNS 10.10.20.53"] --> E["Zone range.example"]
  E["Zone range.example"] --> F["A AAAA MX TXT NS SOA records"]
  E["Zone range.example"] --> G["PTR records in reverse zone"]
```

The diagram shows that the student VM reaches the DNS server through an isolated switch. The target VM is present for later scenarios. In this exercise it is not queried directly. The zone holds forward records and a reverse zone holds pointer records.

TCP port 53 matters for the zone transfer. If your transfer fails, check that TCP is allowed on the lab network before you assume the server refuses transfers. A blocked port and a configured refusal produce different errors.

---

## Required Software

| Software | Purpose | Availability and licence status on 2026-11-26 |
|---|---|---|
| `dig` | Send DNS queries and display answers | Part of BIND utilities on most Linux systems. Confirm package name in your distribution. |
| `nslookup` | Alternative query tool on Windows | Built into Windows. Confirm behaviour on your version. |
| `grep`, `awk` | Filter saved answers | Standard Unix utilities. Available through WSL on Windows. |
| Text editor | Build the record table | Any local editor. No licence concern. |

Install nothing new unless your distribution lacks `dig`. The BIND utilities package is free open source. Verify the current package name from your distribution documentation. Do not download binaries from unknown websites.

---

## Network Topology

| Host | Address | Role |
|---|---|---|
| Student VM | 10.10.20.10 | Query source |
| Authoritative DNS | 10.10.20.53 | Authoritative for `range.example` and the matching reverse zone |
| Target VM | 10.10.20.40 | Present but not used in this scenario |
| Isolated network | 10.10.20.0/24 | No internet gateway |

Before you begin, confirm the resolver on the student VM. On Linux the file `/etc/resolv.conf` lists resolver addresses. The only address in that file should be 10.10.20.53. On Windows use `nslookup` with no arguments to display the default server.

If a public resolver appears, change it or ask the instructor to fix the image. A query sent to a public resolver is outside the scope of this exercise. It may also leak the fictional name to a third party. The name is fictional, but the habit is not.

---

## Scope and Authorization

> [!warning]+ Authorization boundary
>
> Query only 10.10.20.53. Do not use a public resolver. Do not perform a zone transfer against any server other than the lab server named in AUTH-2026-11-022. Do not modify zone files.

The authorization letter states:

- Authorized assets: the authoritative server at 10.10.20.53 and the `range.example` zone.
- Authorized actions: standard queries, reverse lookups, and one full zone transfer.
- Authorized window: the practical session only.
- Prohibited actions: queries to external resolvers, edits to zone data, denial-of-service behaviour, and repeated high-rate transfers.
- Escalation: contact the instructor if an answer looks unexpected.
- Emergency stop: the instructor may end the exercise immediately.

Record the authorization reference on every artifact you produce. A `dig` output file without a reference is an untraceable artifact. Professional teams reject untraceable evidence.

---

## Initial Conditions

Confirm the following before you query:

1. The student VM can reach 10.10.20.53 on UDP port 53.
2. TCP port 53 is reachable for the zone transfer task.
3. `/etc/resolv.conf` or the Windows resolver list contains only the lab address.
4. The zone file snapshot is clean. The instructor confirms no student edited it.
5. Your evidence folder exists and is empty.

A quick reachability check uses `dig` with an explicit server address. That form bypasses the local resolver setting and proves that you are talking to the intended host. Use it for every command in this scenario. The explicit form also makes your evidence reproducible.

---

## Starting Information

```text
Engagement: ATR-2026-022
Client: Aster Range Academy (fictional)
Zone: range.example
Authoritative server: 10.10.20.53
Authorization: AUTH-2026-11-022
Deliverable: DNS record table plus zone-shape summary
```

The starting brief gives the zone name and server. It does not list any host names. You must discover them from the zone. Do not guess names from common conventions. The instructor will mark guesses as unsupported.

---

## Reconnaissance Tasks

Begin with the Start of Authority (SOA) record. The SOA record identifies the primary name server for the zone and holds timing values such as refresh and retry intervals.

```bash
dig @10.10.20.53 range.example SOA +noall +answer
```

Purpose: read the SOA record from the lab server. The `@` symbol selects the server explicitly. `+noall +answer` removes extra sections so only answers appear. Expected output contains a primary name server and a responsible mailbox encoded as a name. This output is illustrative, not captured from a live run. The mailbox encoding replaces the at sign with a dot.

Next query the name server records. Name server (NS) records list the servers that are authoritative for the zone.

```bash
dig @10.10.20.53 range.example NS +noall +answer
```

Purpose: list authoritative servers. Expected output shows one or more names ending in the zone name. Each name is a lead for further queries. A name server name is not proof that the server is reachable.

Now query address records. An `A` record maps a name to an IPv4 address. An `AAAA` record maps a name to an IPv6 address.

```bash
dig @10.10.20.53 academy.range.example A +noall +answer
dig @10.10.20.53 academy.range.example AAAA +noall +answer
```

Purpose: read IPv4 and IPv6 addresses for one known name. Expected output is an address for each existing record type. An empty answer means the record does not exist in this zone. It does not mean the host is down.

Mail exchange (MX) records identify mail servers for a domain. Text (TXT) records hold arbitrary text used for verification and policy statements.

```bash
dig @10.10.20.53 range.example MX +noall +answer
dig @10.10.20.53 range.example TXT +noall +answer
```

Purpose: find mail routing and published text records. Expected output includes a preference number and a host name for MX, and quoted strings for TXT. Read TXT values literally. Do not infer a vulnerability from a verification string.

Canonical name (CNAME) records alias one name to another. Pointer (PTR) records map an address back to a name in the reverse zone.

```bash
dig @10.10.20.53 www.range.example CNAME +noall +answer
dig @10.10.20.53 -x 10.10.20.40 +noall +answer
```

Purpose: read an alias and perform a reverse lookup. The `-x` flag builds the reverse query automatically. Expected output for the CNAME is a target name. Expected output for the reverse lookup is a PTR value if the lab zone defines one.

Save each answer to a file. Add a comment line with the command and the date. Your future self will not remember which query produced which file.

---

## Enumeration Tasks

DNS enumeration means extracting the full set of records for a zone. The cleanest authorized method is a zone transfer. A zone transfer (AXFR) copies the whole zone from the authoritative server to a client. It is allowed only with explicit permission because it reveals every record at once.

```bash
dig @10.10.20.53 range.example AXFR
```

Purpose: request a full zone transfer from the lab server. Privileges: none. Important flag: `AXFR` selects the transfer type. Expected output lists every record in the zone. If the server refuses, the answer section will state the refusal. A refusal is a valid result. Record it and continue with individual queries. This output is illustrative and depends on the lab configuration.

When the transfer succeeds, count the record types. Write a table with one row per type and the count. Then compare the table with the individual answers you collected earlier. Any difference means you missed a name or misread an answer.

Group names by function based on their labels. A label such as `www` suggests a web service. A label such as `mail` suggests a mail service. A label is a clue, not proof. Only a service check in a later phase can confirm a running service.

Do not attempt a transfer against any other server. Even a refused transfer attempt creates a log entry. Unauthorized attempts are out of scope and can damage trust with a real client.

---

## Vulnerability Analysis Tasks

DNS data can reveal configuration weaknesses, but a record alone rarely proves one. Write questions rather than verdicts.

Useful questions include:

- Does the MX record point to a name that resolves to an address in the lab range?
- Do the NS records agree with the SOA primary server?
- Does any TXT record reveal a service or vendor name?
- Are there old aliases that still point into the zone?

Avoid verdicts such as "DNS is insecure" or "mail server is exposed". Those statements need evidence from a service check and a defined impact. You have neither at this stage.

If a record looks inconsistent, label it as a discrepancy and record both values. A reviewer can then decide whether the discrepancy matters.

---

## Exploitation Validation Tasks

No exploitation is performed in this scenario. DNS reading is a reconnaissance activity. A zone transfer changes nothing on the server. It reads a copy of data that the server already publishes to authorized clients.

Record the phrase "no exploit executed" in your evidence notes. If you want to demonstrate a service later, that belongs in a network scanning scenario with its own authorization. Keep the phases separate in your notes. Mixing them produces a report that is hard to review.

---

## Privilege Analysis Tasks

Not applicable. You used no account and crossed no trust boundary. The zone transfer was an authorized read, not a privilege escalation.

Write one sentence in your summary stating that no credentials were used. This matters because some DNS queries can be protected by transaction signatures (TSIG). If the lab server used a key, the instructor would have provided it. You did not bypass anything. Say so plainly.

---

## Evidence Collection Tasks

Store raw `dig` output before you interpret it. Use a folder layout that mirrors the record types.

```text
evidence/
  soa.txt
  ns.txt
  a-aaaa.txt
  mx-txt.txt
  cname-ptr.txt
  axfr.txt
  interpretation.md
```

Purpose: keep each query reproducible. For each file, write a header comment with the full command and the date. Do not remove the header. A reviewer should be able to rerun the command and compare results.

When output is empty, save the empty file with a note saying "no answer returned". An empty file with a note is evidence. A missing file is a gap.

If you use Windows, the equivalent command is `nslookup`. Save output the same way. Label the tool in the file header because output formatting differs between tools.

---

## Reporting Tasks

Write a record table with these columns: owner name, type, value, source query, confidence. Add a short paragraph describing the zone shape. Mention the number of records by type. Mention any refusal you observed.

Include a short methods statement:

```text
All queries were sent to 10.10.20.53 under AUTH-2026-11-022.
No public resolver was used. No zone data was modified.
One AXFR request was made against the lab server.
```

Review your table for unsupported claims. If a line says "mail server" but the only evidence is an MX record, change it to "MX target host name". Precision is a professional habit.

Peer-review by asking a classmate to verify one row against the raw file. If the row cannot be verified, fix it.

---

## Expected Observations

A correct submission shows the SOA and NS records at the zone apex. It shows at least one address record for the known host. It may show an MX record and a few TXT records. The AXFR output, if permitted, should include the same records plus any names you did not query directly.

You should see at least one empty answer. Empty answers are normal in a small lab zone. They are not failures.

You should not see addresses outside 10.10.20.0/24. If you do, stop. That answer likely came from a resolver outside the lab. Check your resolver setting before you continue.

---

## Hints

Use the explicit `@10.10.20.53` form in every command. It removes doubt about which server answered.

Read the answer section only. The authority section repeats name server information. Counting it twice inflates your record count.

The `-x` flag constructs a reverse query from an address. It saves you from writing the reverse zone name by hand.

If AXFR is refused, do not keep retrying. One refusal is enough evidence. Repeated transfer attempts look like abuse even in a lab.

---

## Common Mistakes

Querying a public resolver by accident. The habit is common because most machines use one by default. Always set the lab resolver first.

Confusing a CNAME target with a running service. A name can point to another name while no service listens at either address.

Treating an empty answer as a missing host. The record may be absent while the host exists under another name.

Copying the authority section into the answer table. This double-counts NS records.

Skipping the authorization reference. Every artifact needs it.

Assuming that AXFR always works. Many real servers refuse it. Lab configurations vary too. Record the actual result.

---

## Cleanup Instructions

1. Save all evidence files in your evidence folder.
2. Close any terminal sessions that hold saved DNS output.
3. Restore your resolver setting if you changed it for the exercise.
4. Delete temporary query files outside the evidence folder.
5. Restore the student VM snapshot if the instructor requests a reset.
6. Do not publish the zone file outside the course.

```powershell
nslookup academy.range.example 10.10.20.53
```

Purpose: verify that the lab resolver still answers after cleanup. Privileges: none. Expected output is a lab address or a controlled refusal. This output is illustrative.

---

## Discussion Questions

1. What does an SOA record tell you that an A record does not?
2. Why is a zone transfer more revealing than individual queries?
3. Which record type would you check first when looking for mail infrastructure?
4. How can you tell an authoritative answer from a cached answer?
5. Why must a tester avoid public resolvers in a lab exercise?
6. What does a refused AXFR prove, and what does it not prove?
7. How would you verify that a CNAME target actually hosts a service?

---

## Further Learning Resources

- [[DNS-Reconnaissance]] — theory of DNS-based discovery.
- [[DNS-Records-Security-Relevance]] — what each record type means for a tester.
- [[dig-and-nslookup-and-host]] — detailed tool reference.
- [[Reverse-DNS]] — pointer records and reverse zones.
- `08-Penetration-Testing/Enumeration/TCP-Port-States.md` — use path text for that note because it belongs to a different module section.
- `01-Networking-Fundamentals/` — DNS resolution internals.

Full answers are deliberately withheld from this beginner scenario. The instructor solution set explains the reasoning for each record.

---

## References

- [RFC 1034 — Domain Names, Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034) — IETF. 1987. Accessed 2026-11-26.
- [RFC 1035 — Domain Names, Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF. 1987. Accessed 2026-11-26.
- [RFC 2606 — Reserved Top Level DNS Names](https://www.rfc-editor.org/rfc/rfc2606) — IETF. 1999. Accessed 2026-11-26.
- [RFC 1918 — Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF. 1996. Accessed 2026-11-26.
- [BIND 9 Administrator Reference Manual](https://docs.isc.org/) — Internet Systems Consortium. Accessed 2026-11-26.
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Current release. Accessed 2026-11-26.
