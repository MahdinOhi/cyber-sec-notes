---
title: DNS Enumeration Scanning
aliases:
  - DNS Enumeration
  - DNS Scanning
tags:
  - scanning
  - enumeration
  - dns
  - gobuster
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# DNS Enumeration Scanning

> [!info]+ Key idea
>
> DNS enumeration extracts host names, subdomains, and record data from the Domain Name System, using legitimate query types such as AXFR, standard record lookups, and brute-force name guessing. It maps names to addresses before any service on those addresses is probed.

## Introduction and purpose

The Domain Name System, abbreviated DNS, translates human-readable names such as `www.example.com` into IP addresses and stores other records such as mail exchangers and name servers. During scanning and enumeration, DNS is valuable because names often reveal more than addresses. A subdomain list can expose development, staging, VPN, and administration hosts that were never linked from the public site.

DNS enumeration asks the DNS infrastructure questions: which name servers are authoritative, which subdomains exist, which records point where, and whether a zone transfer is permitted. The answers produce a target list that can then be scanned with Nmap or probed with web tools. For a defender, knowing what DNS data is publicly visible is essential because it is often the first step in an attack chain.

DNS enumeration occupies a boundary in this vault. Querying public DNS data is reconnaissance and is covered in `05-Linux-and-Ethical-Hacking-Tools/Reconnaissance-Tools/`. The scanning-stage version uses brute-force tools such as Gobuster in DNS mode against a domain you own in the lab, plus direct queries to an authorized name server. This note covers the techniques used in that authorized local context, while authoritative DNS background lives in `01-Networking-Fundamentals/Protocols/`.

## How DNS differs from other enumeration targets

Most enumeration targets are a single host that answers on a port. DNS is distributed: the data lives on name servers, and a query may be answered by a recursive resolver, an authoritative server, or a cache. This changes three things.

First, no single machine necessarily holds the whole picture, so multiple query types are needed. Second, a query to a public resolver does not touch the target host, which makes this technique quieter than a port scan. Third, a misconfigured authoritative server can disclose an entire zone in one response, turning a slow brute-force into an instant win.

The distinction between a recursive resolver and an authoritative name server matters. A recursive resolver, such as the one at 8.8.8.8, queries other servers on your behalf and caches the answer. An authoritative server holds the definitive records for a zone and answers zone transfers. Gobuster's DNS mode normally sends queries to a resolver, while a zone transfer attempt is sent directly to an authoritative server.

## Technical internals: record types and query behaviour

DNS records are stored in a zone, a collection of names and resource records. The record types most useful in enumeration are:

- A, which maps a name to an IPv4 address.
- AAAA, which maps a name to an IPv6 address.
- CNAME, which aliases one name to another.
- MX, which names the mail exchangers for a domain.
- NS, which names the authoritative servers for a zone.
- SOA, which holds the primary name server and administrative data for a zone.
- TXT, which holds free-form text often used for verification and policy records.
- PTR, which maps an address back to a name through reverse DNS.

A zone transfer uses the AXFR record type and the TCP protocol on port 53. RFC 5936 specifies that an authoritative server may send the entire zone to a client that requests AXFR. If a server permits this to arbitrary clients, an attacker obtains every record in the zone without guessing. A related incremental transfer, IXFR, sends only changes.

Standard queries use UDP on port 53 for small responses and TCP when the response is large or when a transfer is requested. The DNS message format is defined in RFC 1035 and includes a header with a transaction identifier, flags, and counters for the sections that follow. Tools such as `dig` display these sections directly.

Brute-force subdomain enumeration sends a query for each candidate name in a wordlist, such as `admin`, `dev`, or `vpn` appended to the domain. A positive answer, usually an A or CNAME record, indicates the name exists. Gobuster's DNS mode automates this and uses goroutines to run many queries concurrently, which is why thread count matters. See [[DNS-Enumeration-Gobuster]] for the tool-specific workflow and [[Wordlists]] for choosing a list.

Wildcard DNS is a complication. A wildcard record such as `*.example.com` resolves every unmatched name to the same address. If the tester does not detect this, every guessed subdomain appears valid and the result is worthless. Gobuster warns about wildcards, and a robust workflow probes a few random names first to establish the baseline.

```mermaid
flowchart TD
    A["Authorized domain"] --> B["Query NS and SOA records"]
    B --> C["Attempt AXFR on authoritative servers"]
    C --> D{"Transfer allowed?"}
    D -->|"Yes"| E["Record full zone from transfer"]
    D -->|"No"| F["Run brute-force name queries"]
    F --> G["Check for wildcard answers"]
    G --> H["Filter results against baseline"]
    H --> I["List of valid names"]
    E --> I
    I --> J["Resolve to addresses then scan"]
```

The diagram shows that a permitted transfer replaces brute force, while a denied transfer leads to name guessing. The wildcard check sits inside the brute-force branch because it determines whether guessed names are meaningful.

## Practical: DNS enumeration in the lab

The following assumes you control the domain `lab.local` in an isolated virtual network, with an authoritative name server at 192.168.56.53 and an attacker VM on the same private range. Replace these with your own lab values. Output is illustrative and not a recording of a specific machine.

Find the authoritative servers and the start of authority record:

```bash
dig NS lab.local @192.168.56.53 +short
dig SOA lab.local @192.168.56.53 +short
```

The `@` symbol selects the server to query, and `+short` prints only the answer. The NS records identify servers that may allow a transfer.

Attempt a zone transfer directly against the authoritative server:

```bash
dig AXFR lab.local @192.168.56.53
```

A successful transfer prints every record in the zone. In a lab you can configure the server to allow this deliberately and observe the result. A failed attempt returns a transfer-failed status or a refusal. Never attempt transfers against domains you do not own or have written permission to test.

Query common record types for a name:

```bash
dig A www.lab.local @192.168.56.53 +short
dig MX lab.local @192.168.56.53 +short
dig TXT lab.local @192.168.56.53 +short
```

Reverse lookup maps an address back to a name:

```bash
dig -x 192.168.56.10 @192.168.56.53 +short
```

The `-x` option performs a reverse query using the `in-addr.arpa` zone. Reverse records are often missing, so an empty answer is common and not an error.

Brute-force subdomains with Gobuster in DNS mode. Version 3.8 and later use `-do` for the domain:

```bash
gobuster dns -do lab.local -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -t 20 -r 192.168.56.53:53
```

The `-r` flag selects a resolver, which here is your lab server. `-t` sets concurrent workers. Illustrative output:

```text
===============================================================
Gobuster v3.x
===============================================================
[+] Resolving: lab.local
[+] Wildcard check: no wildcard found
---------------------------------------------------------------
Found: www.lab.local
Found: dev.lab.local
Found: vpn.lab.local
---------------------------------------------------------------
```

This is illustrative and not a recording of a specific run. A wildcard warning means the results need manual filtering. Options differ between Gobuster versions; check `gobuster dns --help` on your installation. See [[DNS-Enumeration-Gobuster]] for a full option reference.

Verify each discovered name by resolving it and then decide whether to scan it:

```bash
getent hosts dev.lab.local
```

`getent` uses the system resolver and confirms the name resolves from the attacker VM. Only names that resolve to addresses inside your lab scope may be scanned.

## Security analysis: exposure, detection, and mitigation

DNS enumeration exposes the naming structure of an organisation, which often reveals more about its internal layout than its public web presence. An attacker who finds `vpn.lab.local` or `git.lab.local` has more targeted places to probe. The attack surface is the combination of publicly answerable names, permissive zone transfers, and predictable naming conventions.

Detection is split between the recursive resolver and the authoritative server. Resolvers see a burst of name lookups generated from a common base, which is the signature of brute force. Authoritative servers log AXFR requests, and an unsolicited transfer from an unfamiliar source is a strong indicator. Rate limiting and query logging on the lab server make these patterns visible.

Mitigation is concrete. Configure authoritative servers to permit AXFR only from designated secondary servers, using access control lists or transaction signatures. This is the single highest-value control because it stops whole-zone disclosure. Avoid placing sensitive internal names in publicly queryable zones, and use split-horizon DNS so internal names are visible only on internal resolvers. Rate-limit NXDOMAIN responses to slow brute force, and monitor query volume for a single source.

> [!warning]+ Authorized use only
>
> Enumerate only domains you own or have explicit written permission to test, using a lab name server on a private range such as 192.168.56.0/24. Do not enumerate public domains you do not control, do not attempt transfers against third-party servers, and use synthetic names and dummy records.

> [!tip]+ Wildcard check first
>
> Before trusting brute-force results, query several random names under the domain. If all of them resolve to the same address, the zone uses a wildcard and the results need filtering. This check is fast and prevents an entire category of false positives.

## Advanced: performance, accuracy, and automation

DNS brute force is dominated by network round trips, so concurrency and resolver choice matter more than CPU. Gobuster's `-t` flag controls worker count; too few workers are slow, too many cause timeouts and may be rate-limited by the resolver. A lab resolver on the local network tolerates higher concurrency than a public one. The `--timeout` flag sets how long a query may wait, and `--delay` adds a pause between requests when a server applies rate limits.

Accuracy problems arise from wildcards, CNAME chains, and stale records. A CNAME may point to a host outside your scope, so resolve the final address before scanning. Stale records point to addresses that no longer serve anything, which wastes scan time. Comparing results from two resolvers can reveal cache differences. IPv6 records are easy to overlook, so query AAAA as well as A.

Automation combines DNS enumeration with scanning. A Python script can take the list of discovered names, resolve each, filter addresses to the authorized lab range with the `ipaddress` module, and write a target file for Nmap. This enforces scope automatically and prevents accidental scanning of out-of-range addresses. Using the standard library `socket.getaddrinfo` and `ipaddress.ip_address` avoids adding dependencies.

Detection engineering uses the lab name server as a sensor. Enable query logging, run the Gobuster command, and count distinct names requested from one source in a short interval. A rule based on that count can be tested against normal DNS traffic to measure false positives. Attempting an AXFR from the lab host and confirming the server logs the refusal verifies the monitoring path.

## Common mistakes and misconceptions

Believing that brute force finds every name is wrong; it finds only names in the wordlist. Believing that a resolved name is in scope is wrong; verify the address. Ignoring wildcards produces a long list of false positives. Confusing the recursive resolver with the authoritative server leads to queries against the wrong machine. Assuming a failed AXFR means the domain has no useful names is wrong; brute force still applies.

Another error is forgetting IPv6. A name may have only an AAAA record, and an IPv4-only scan will miss it entirely.

## Summary

DNS enumeration extracts names and records through standard queries, zone transfers, and brute-force name guessing. Authorization must cover the domain and the name server. Zone transfers disclose whole zones when misconfigured; otherwise Gobuster's DNS mode guesses names from a wordlist, with thread count, resolver, and wildcard detection controlling speed and accuracy. Every discovered name must be resolved and checked against scope before scanning. Mitigation centres on restricting AXFR, split-horizon DNS, and monitoring query volume. The resulting names feed [[Virtual-Host-Discovery]] and the host and port scanning stages.

## Understanding DNS message structure

Reading a DNS reply directly explains why some enumeration results look odd. The DNS message format from RFC 1035 has a header and four sections: question, answer, authority, and additional. The header includes a 16-bit transaction identifier that links a query to its reply, flags that mark the message as a response and record the response code, and counters for the entries in each section.

The response code is especially important. NOERROR means the query succeeded, but a successful query for a name that does not exist may still return an empty answer section. NXDOMAIN means the name does not exist. SERVFAIL means the server failed to complete the query, which can look like a negative result but is actually a server problem. A brute-force tool that treats SERVFAIL as absent will misreport names during a transient outage.

CNAME answers add a chain. A query for `dev.lab.local` may return a CNAME to `app.lab.local` followed by an A record for the target. The name exists even if the final address is outside the lab, so resolve the chain and check scope at the end. TXT records can hold many strings and are often used for verification and policy; they may contain internal details that were not intended to be public.

Resources for reading replies include `dig` with `+dnssec` or `+multiline` and prepared packet captures. `01-Networking-Fundamentals/Protocols/` holds the authoritative message-format explanation; this note uses only the parts that affect enumeration.

## Zone transfers in depth

AXFR is a full zone transfer. The client sends a query with type AXFR to an authoritative server over TCP. The server responds with a series of DNS messages containing every record in the zone, ending with a second copy of the start-of-authority record. Because the response can be large, TCP is required rather than UDP.

IXFR is an incremental transfer that sends only changes since a particular serial number. It is used by secondary name servers to keep a zone synchronised. An attacker does not normally need IXFR because AXFR gives everything, but a server that permits IXFR from arbitrary clients has the same class of misconfiguration.

A refused transfer typically returns a response code of REFUSED or NOTAUTH. A server may also accept the TCP connection and then return no records. Record the exact result rather than writing "transfer failed," because the distinction between a refusal and an empty zone matters.

Restricting transfers is a standard control. BIND uses an allow-transfer access control list on the zone, and other servers have equivalent settings. Transaction signatures, abbreviated TSIG, add authentication to transfers between authorised servers. Verify the control with a direct AXFR attempt from the lab host after configuration.

## Wildcard behaviour and result filtering in detail

Wildcards produce a characteristic pattern. Querying `a8f7.lab.local`, `b4e2.lab.local`, and `c1d9.lab.local` all returning the same address is strong evidence of a wildcard record. The next step is to compare every candidate against that address. A candidate resolving elsewhere is interesting; one resolving to the wildcard address is not, unless another signal distinguishes it.

Some zones use multiple wildcards at different levels. `*.lab.local` and `*.dev.lab.local` may coexist, producing different baseline addresses for different suffixes. Check a random name under each suspected suffix. Gobuster's automatic wildcard check helps, but manual verification prevents a subtle false positive from reaching the report.

A wildcard may be intentionally configured for catch-all hosting. From a defensive perspective that is a design choice, not a vulnerability. The finding is not "wildcard exists" but "the wildcard prevented reliable enumeration" if it did, or "real names were found among wildcard answers" if they were.

## Extended detection and remediation detail

Resolver logs record the queries generated by brute force. The signature is a burst of names sharing a common suffix from one source, often with many NXDOMAIN responses. Authoritative servers see AXFR requests and queries for names that do not exist. A defender can alert on the query rate from a single source and on any AXFR request from an address that is not a known secondary server.

Remediation is concrete and verifiable. Restrict AXFR to designated secondaries, use TSIG where supported, implement response rate limiting to slow NXDOMAIN floods, and use split-horizon DNS so internal names are not visible from external resolvers. After each change, repeat the exact enumeration command and record the difference. A control that does not change the live result has not taken effect.

## Advanced integration with the lab workflow

DNS enumeration is the first stage of a name-driven workflow. Resolve each discovered name, filter addresses to the authorized range with the `ipaddress` module, and feed the survivors into host discovery or a web virtual host scan. This ordering avoids probing addresses that are out of scope. [[Automation-Gobuster]] shows the same filtering pattern for HTTP results.

Detection engineering can replay a saved list of candidate names against the lab resolver and measure alert coverage. Because the list is predictable, a defender can plant a canary name that should never be queried and alert when it appears. Testing with and without rate limiting shows how a control changes the observable pattern.

## Common mistakes extended

Brute force cannot find names absent from the wordlist. A wildcard inflates results. A CNAME may point outside scope. IPv6 records are easy to overlook. Confusing the recursive resolver with the authoritative server leads to queries against the wrong machine. Treating SERVFAIL as absence misinterprets a server error. Assuming a resolved name is in scope risks probing shared infrastructure.

## References

- [RFC 1035: Domain Names — Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-25.
- [RFC 5936: DNS Zone Transfer Protocol (AXFR)](https://www.rfc-editor.org/rfc/rfc5936) — IETF, 2010. Accessed 2026-11-25.
- [ISC BIND 9 Administrator Reference Manual](https://bind9.readthedocs.io/) — Internet Systems Consortium, current. Accessed 2026-11-25.
- [Gobuster repository and documentation](https://github.com/OJ/gobuster) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [MITRE ATT&CK T1083: File and Directory Discovery](https://attack.mitre.org/techniques/T1083/) — MITRE, current. Accessed 2026-11-25.
- [MITRE ATT&CK T1590: Gather Victim Network Information](https://attack.mitre.org/techniques/T1590/) — MITRE, current. Accessed 2026-11-25.
