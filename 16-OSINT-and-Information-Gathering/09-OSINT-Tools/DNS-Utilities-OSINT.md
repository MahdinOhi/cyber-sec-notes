---
title: DNS Utilities OSINT
aliases:
  - DNS Tools
  - dig and nslookup for OSINT
tags:
  - osint
  - tools
  - dns
  - commands
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# DNS Utilities OSINT

> [!info]+ Key idea
>
> DNS utilities query the public Domain Name System for records such as addresses, mail servers, and name servers. They turn a domain into verifiable observations. A DNS answer is a current response from a resolver, not proof of ownership or security.

This note covers the common utilities and how to interpret their output. The theory of DNS records is in `04-Domain-and-Website-OSINT/` of the wider vault; use path text for that module.

## Purpose and Use Cases

### What the tools do

DNS utilities ask resolvers for records. A resolver may be recursive and fetch the answer from authoritative servers. The answer can include A records, AAAA records, MX records, NS records, TXT records, CNAME records, and SOA records.

In OSINT, these answers help:

- confirm that a discovered hostname resolves,
- identify the authoritative name servers,
- find mail infrastructure,
- check DNS-based email authentication records,
- compare current answers with historical sources.

> [!warning]+ Boundary
>
> Query only domains you own or that are in scope. DNS queries are usually passive, but a query to a resolver reveals the name to that resolver. Do not use DNS utilities to enumerate third-party networks without authorisation.

## Features

### Common utilities

| Utility | Platform | Strength |
|---|---|---|
| `dig` | Linux, macOS, Windows via packages | Detailed, scriptable output |
| `nslookup` | Windows, Linux, macOS | Simple interactive and one-shot queries |
| `host` | Linux, macOS | Concise output |
| `resolvectl` | Linux with systemd | Query the configured resolver |
| PowerShell `Resolve-DnsName` | Windows | Structured objects |

### Record types

Common record types in OSINT work include A for IPv4 address, AAAA for IPv6 address, MX for mail exchange, NS for name server, TXT for text data, CNAME for alias, and SOA for start of authority. SPF, DKIM, and DMARC are published as TXT records in many deployments.

### Output sections

A `dig` response normally includes a question section, an answer section, an authority section, and additional sections. The status line reports the result code. Reading these sections prevents common mistakes.

## Architecture and Working Method

### Resolution path

A stub resolver on the computer asks a recursive resolver. The recursive resolver asks root servers, top-level domain servers, and authoritative name servers. It returns an answer with a time to live, often shortened to TTL.

```mermaid
flowchart TD
  A["Utility asks a resolver"] --> B["Recursive resolver receives query"]
  B --> C["Root and TLD servers refer the resolver"]
  C --> D["Authoritative name server answers"]
  D --> E["Resolver caches the answer with TTL"]
  E --> F["Utility prints the answer section"]
  F --> G["Operator records time, server, and records"]
```

Caching matters. Two answers from different resolvers can differ if one has an older cached copy. Record the resolver address and the time.

### Answer versus authority

The answer section contains records that match the query. The authority section often contains NS records for the zone. A CNAME chain may include several aliases. Do not read authority records as answers to the original question.

### TTL and freshness

TTL is the number of seconds a resolver may cache the answer. A low TTL suggests frequent changes or planned failover. A high TTL suggests stability. TTL is a configuration choice, not a security claim.

## Installation and Dependencies

### dig

On Linux, `dig` is part of the BIND DNS utilities package. On macOS it is included. On Windows, it may be available through a package manager or a bundled tool set. Check with:

```bash
dig -v
```

On some systems `dig` reports its version with `dig -v`; on others use the package manager. Record the installed version if available.

### Other utilities

`nslookup` is included with Windows and many Unix systems. `host` is common on Linux and macOS. PowerShell includes `Resolve-DnsName` on modern Windows versions.

### Dependencies

- Network access to a resolver.
- No API key.
- Optional `jq` or a text editor for records.

### Common errors

- A command not found means the utility is not installed or not on the path.
- A `SERVFAIL` status means the resolver could not get an answer.
- An `NXDOMAIN` status means the name does not exist in the DNS at that time.
- A timeout may mean a network or firewall issue.

## Basic Usage

Query an A record with `dig`:

```bash
dig example.com A
```

Expected output includes a status line, a question section, and an answer section with an address. Use a domain you own for practice.

Query a specific resolver and record type:

```bash
dig @1.1.1.1 example.com MX +short
```

The `@` symbol selects a resolver. The `+short` option prints a concise answer. Expected output is a list of mail exchanges with preferences. Do not assume that this resolver is the authoritative server.

Query from PowerShell:

```powershell
Resolve-DnsName -Name example.com -Type A
```

Expected output is a structured table with record types and addresses.

## Commands and Options

| Command or option | Purpose |
|---|---|
| `dig DOMAIN TYPE` | Query a record type. |
| `dig @SERVER DOMAIN TYPE` | Query a chosen resolver. |
| `+short` | Print a concise answer. |
| `+noall +answer` | Show only the answer section. |
| `+trace` | Show the referral path from root to authoritative servers. |
| `nslookup DOMAIN` | Perform a simple query. |
| `host -t TYPE DOMAIN` | Query a specific type with `host`. |
| `Resolve-DnsName -Name NAME -Type TYPE` | Query with PowerShell. |

Check the installed documentation for exact option support. `+trace` generates several queries and should be used sparingly.

## Output Interpretation

### Reading a dig answer

A short answer line for an A record shows a name, a TTL, a class, a type, and an address. For example, a record may contain the name, a TTL of 300, the class IN, the type A, and an address from the reserved documentation range. This structure is illustrative, not captured output.

### Status codes

- `NOERROR` means the query succeeded.
- `NXDOMAIN` means the name does not exist.
- `SERVFAIL` means the resolver failed to get an answer.
- `REFUSED` means the server refused the query.

An `NXDOMAIN` result for a hostname is useful evidence about that name at that time. It does not prove that the organisation does not exist.

### Common mistakes in interpretation

A CNAME answer points to another name. The final address appears after further resolution. An MX record names a mail server; it does not prove that mail is delivered. A TXT record may contain several strings. Email authentication records must be parsed according to their own rules.

Corroborate DNS answers with registration data from `[[WHOIS-RDAP-Utilities]]` and with certificate data. `[[Amass-OSINT]]` and `[[theHarvester]]` can provide additional hostnames to test.

## Recommended Workflow

1. Confirm the domain is owned or in scope.
2. Record the utility, resolver, time, and record type.
3. Query A, AAAA, MX, NS, and TXT records as needed.
4. Use `+short` for a clean record and full output when diagnosing.
5. Compare answers from two resolvers if a result matters.
6. Record TTL values.
7. Corroborate important answers with another source.
8. Save the query and output in the source record.

## Limitations

- Answers depend on resolver caching.
- DNS data can change quickly.
- A name that does not resolve today may have resolved earlier.
- DNS does not prove ownership of an address.
- Some utilities differ in output format between platforms.
- A `+trace` query sends several requests.
- DNSSEC validation is a separate topic and is not covered here.

## Privacy, Legal and Ethical Notes

DNS queries reveal the queried name to the resolver. Use a resolver you trust and avoid sending sensitive internal names to a public service. Query owned domains for practice. Keep a log of queries when the work is part of an engagement. Do not use DNS enumeration to map third-party networks without permission. [[Operational-Security-OSINT]] explains research hygiene.

## Common Mistakes

- Reading authority records as answers.
- Ignoring resolver differences and TTL.
- Treating an address as proof of ownership.
- Using `+trace` repeatedly without need.
- Reporting `NXDOMAIN` as proof that a service never existed.
- Forgetting to record the query time.

## Resolution Theory for Researchers

A DNS query starts at a stub resolver on the user's device. The stub asks a recursive resolver. The recursive resolver walks the hierarchy. It asks root servers, then top-level domain servers, then the authoritative name servers for the zone. It caches each answer for the time stated in the record. The final answer is returned to the utility.

An authoritative answer is different from a cached answer. The authority flag in `dig` output indicates which kind was returned. A cached answer can be old. This matters when a hostname was recently created or changed. Querying two resolvers can reveal a difference. Record the resolver address with the query.

A CNAME answer is an alias. The utility may follow the alias and return the final address in the answer section. Read the whole chain. An MX answer gives a preference and a mail server name. It does not confirm that the mail server accepts messages. A TXT answer can contain several strings and may include email authentication records.

## Worked Query Set for an Owned Domain

Objective: build a small DNS profile for a domain you own.

1. Write the domain and confirm ownership.
2. Query A and AAAA records with `dig`.
3. Query NS records and note the authoritative servers.
4. Query MX records and note the mail exchanges.
5. Query TXT records and note which ones are email authentication records.
6. Repeat the A query against a second resolver.
7. Record the time, resolver, and TTL for each query.
8. Compare the NS records with the registration data from `[[WHOIS-RDAP-Utilities]]`.
9. Write one finding about agreement and one about a difference.

Expected output is a set of answers and a short comparison note. No captured output is included here. Use a domain you own. Do not query third-party domains for practice.

## Comparing the Utilities

| Utility | Best for | Output style |
|---|---|---|
| `dig` | Detailed answers and diagnostics | Structured sections |
| `nslookup` | Quick queries on Windows | Simple text |
| `host` | ConciseUnix queries | Short lines |
| `Resolve-DnsName` | PowerShell pipelines | Structured objects |

Choose one tool for the record and use it consistently. If a result matters, confirm it with a second utility or resolver. A difference can come from caching rather than from the tool. [[DNS-Records-Overview]] in `04-Domain-and-Website-OSINT/` of the wider vault explains record types in more detail; use path text for that module.

## Self-Check Questions

1. Which resolver answered your query?
2. Which records did you retrieve?
3. What was the TTL on the A record?
4. Did two resolvers return the same answer?
5. How did you treat a CNAME chain?
6. Did NS records agree with registration data?
7. Why is an MX record not proof of mail delivery?


## Additional Notes and Practice

A DNS answer is a response to a question asked at a moment. It is not a permanent property of a domain. A record can change when an operator updates a zone. A cached answer can persist after a change. This is why the record includes the resolver address and the query time. A result without those fields cannot be compared with a later result.

The authority section of a `dig` response is often misread. It usually lists name servers for the zone. It is not the answer to an A or MX query. The additional section can contain addresses for those name servers. Read the answer section first. Then use the authority section to understand who is authoritative for the zone.

A TTL value is a caching instruction. A short TTL does not mean a record is unsafe. A long TTL does not mean a record is trustworthy. It means resolvers may keep the answer for a stated number of seconds. Write the TTL when comparing two runs. A difference in answers accompanied by a low TTL is a normal outcome.

Practice task: query the same owned domain twice with an hour between the runs. Record the answers and TTL values. If the answers differ, write two ordinary explanations before considering a configuration change. If they agree, write a short statement about stability over that window. [[Historical-DNS]] in Module 4 covers older records; use path text for that module.


## Closing Practice Notes

A DNS answer is a response to a specific question at a specific time. Write the domain, the record type, the resolver, and the time. A record without those fields cannot be compared with a later record. The TTL explains how long a resolver may cache the answer. A difference between two resolvers is often caching rather than a change at the authoritative server.

Read the answer section before the authority section. An NS record in the authority area is not the answer to an A query. A CNAME chain must be followed to the final address. An MX answer gives a name and a preference. It does not confirm mail delivery. A TXT answer may contain several records.

DNS utilities are quiet tools but not invisible. The resolver sees the queried name. Use a resolver you trust and avoid sensitive internal names. Query owned domains for practice. [[Operational-Security-OSINT]] explains research hygiene. Corroborate answers with `[[WHOIS-RDAP-Utilities]]` and certificate data.

| Field | Record it because |
|---|---|
| Resolver address | Answers can differ by cache |
| Query time | Answers can change |
| TTL | Explains caching behaviour |
| Answer section | Contains the requested records |

Practice task: query an owned domain twice with an hour between runs. Record answers and TTLs. If they differ, write two ordinary explanations before considering a configuration change.


A final reminder about scope: an A record is a public mapping, not an invitation to scan the returned address. Keep the query set to names you own or that are in scope. Record the resolver even for a simple `+short` answer, because a later comparison depends on it. [[Operational-Security-OSINT]] explains how a small query log supports clean work.


## Key Takeaways

1. DNS utilities return current answers from resolvers.
2. Read the status, answer section, and TTL.
3. Record the resolver and time with every query.
4. Corroborate DNS answers with registration and certificate data.
5. Stay inside owned or authorised domains.

## References

- [RFC 1035 — Domain names — implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF. Accessed 2026-11-27.
- [ISC BIND utilities documentation](https://www.isc.org/bind/) — Internet Systems Consortium. Accessed 2026-11-27.
- [dig manual page](https://linux.die.net/man/1/dig) — Linux man-pages project. Accessed 2026-11-27.
- [Microsoft Learn — Resolve-DnsName](https://learn.microsoft.com/en-us/powershell/module/dnsclient/resolve-dnsname) — Microsoft. Accessed 2026-11-27.
- [RFC 7484 — RDAP](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [RFC 3912 — WHOIS Protocol Specification](https://www.rfc-editor.org/rfc/rfc3912) — IETF. Accessed 2026-11-27.
- [ICANN RDAP overview](https://www.icann.org/rdap) — ICANN. Accessed 2026-11-27.
