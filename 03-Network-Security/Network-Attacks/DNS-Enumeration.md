---
title: DNS Enumeration
aliases:
  - DNS Enumeration
  - DNS Recon
  - DNS Interrogation
tags:
  - network-security
  - reconnaissance
  - dns
  - information-gathering
type: technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# DNS Enumeration

> [!info]+ Key idea
>
> DNS enumeration is the process of extracting as much information as possible from the Domain Name System: host addresses, mail servers, name servers, subdomains, and sometimes entire zone listings. DNS was built to be publicly queryable, so it is one of the richest sources in reconnaissance.

> [!warning]+ Authorized use only
>
> Query public records only for domains you own or are explicitly authorized to test, and keep all active probing inside your lab network (`192.168.56.0/24`). Never enumerate third-party domains. A zone transfer attempt against a server you do not control is unauthorized access in many jurisdictions.

## What DNS enumeration is

DNS (the Domain Name System, defined in RFC 1034 and RFC 1035) maps human-readable names to IP addresses and stores other information about a domain. DNS enumeration systematically queries this system to learn the structure of a target's namespace.

Information commonly revealed:

- A records: name to IPv4 address.
- AAAA records: name to IPv6 address.
- MX records: mail servers, which reveal the mail provider.
- NS records: authoritative name servers, which reveal DNS hosting.
- CNAME records: aliases that often expose internal service names.
- TXT records: verification strings, SPF policy, sometimes sensitive notes.
- Subdomains: forgotten or development hosts that may be weakly protected.

DNS enumeration can be passive (reading public data or captures) or active (sending queries). The overview is in [[Network-Reconnaissance]] and the split is in [[Passive-Reconnaissance]] and [[Active-Reconnaissance]].

## Prerequisites

- How DNS resolution works, from [[DNS]].
- UDP and TCP basics, from [[UDP]] and [[TCP]].
- The idea of authoritative versus recursive name servers.
- Familiarity with `dig` on Ubuntu 24.04.

## Network layer, protocol, and ports

DNS is an application-layer protocol. It normally uses UDP port 53 for queries and TCP port 53 for large transfers and zone transfers (AXFR). Understanding this split matters for detection and filtering.

A DNS message has a fixed 12-byte header followed by variable sections. Only the fields relevant to enumeration are shown.

| Field | Size (bits) | Meaning |
|---|---|---|
| ID | 16 | Matches query to reply |
| Flags | 16 | Includes QR (query/reply), Opcode, AA (authoritative), RD (recursion desired), RA (recursion available), RCODE (result code) |
| QDCOUNT | 16 | Number of questions |
| ANCOUNT | 16 | Number of answer records |
| NSCOUNT | 16 | Number of authority records |
| ARCOUNT | 16 | Number of additional records |

Each resource record carries NAME, TYPE, CLASS, TTL, RDLENGTH, and RDATA. The RCODE in theFlags field is important for detection: value 3 is NXDOMAIN (name does not exist), a common signal of brute-force subdomain guessing.

## Communication flow

Normal resolution: a client asks a recursive resolver, which walks the hierarchy to an authoritative server and returns the answer. Enumeration adds systematic, repeated queries and sometimes a direct zone transfer request.

```mermaid
sequenceDiagram
    participant Enum as "Lab enumeration host"
    participant Resolver as "Recursive resolver"
    participant Auth as "Authoritative DNS server (lab)"
    Note over Enum,Auth: "Normal query"
    Enum->>Resolver: "A query for host.lab.example.internal"
    Resolver->>Auth: "Iterative query"
    Auth-->>Resolver: "A record + TTL"
    Resolver-->>Enum: "Answer"
    Note over Enum,Auth: "Enumeration: subdomain guessing and zone transfer"
    Enum->>Auth: "Many A queries for guessed names"
    Auth-->>Enum: "Answers or NXDOMAIN (RCODE=3)"
    Enum->>Auth: "AXFR (TCP 53) full zone request"
    alt "Server allows transfer"
        Auth-->>Enum: "All zone records"
    else "Server refuses (normal)"
        Auth-->>Enum: "Refused or no transfer"
    end
```

In the diagram, the normal exchange is a single query. Enumeration is characterized by volume (many guessed names) and by the AXFR request. A correctly configured authoritative server refuses AXFR to unauthorized clients, so the "allowed" branch should only be seen in your own lab.

## Normal versus abnormal flow

Normal DNS traffic is driven by real name lookups and is spread across many names with cache hits reducing repetition. Abnormal enumeration shows:

- High rates of queries for names that do not exist (NXDOMAIN burst).
- Sequential or dictionary-like name patterns.
- Direct AXFR requests from unusual sources.
- TXT or ANY queries used to harvest all available records.

## Attack mechanism

Enumeration works by exploiting the design goal of DNS: to make name information available. Specific techniques:

1. Record-type queries: ask for MX, NS, TXT, and A records of the base domain to map infrastructure.
2. Zone transfer (AXFR): request a full copy of the zone. If the server is misconfigured to allow it, the attacker gets every record at once.
3. Subdomain brute force: try a wordlist of likely names and record those that resolve.
4. Reverse lookup: query PTR records over an IP range to find names.
5. Certificate transparency and search: find names that were never in DNS brute-force wordlists (a passive supplement).

## Security weakness and root cause

The weakness is not a code bug but a configuration and design issue:

- DNS is public by design; designers assumed names are not secrets.
- Some administrators leave AXFR open to anyone, which leaks the whole zone.
- TXT and other records are sometimes used to store sensitive data ("shadow IT" documentation).
- NXDOMAIN replies are informative, enabling brute-force confirmation.

## Impact

- Reveals internal naming schemes and host roles (for example `vpn.lab.example.internal`).
- Exposes mail providers and infrastructure for targeted phishing.
- Finds forgotten subdomains that may run outdated software.
- In the case of a successful AXFR, hands over the complete address book of a domain.

## Detection methods

Defensive detection focuses on authoritative and recursive server logs:

- Alert on AXFR requests from sources other than authorized secondary name servers.
- Track NXDOMAIN rate per source; a sudden burst indicates subdomain brute force.
- Monitor query volume and distinct-name counts per client.
- Watch for ANY or TXT queries from unusual hosts.

Useful lab capture filters:

```bash
# Capture DNS traffic on the lab interface
sudo tcpdump -i eth0 -n 'port 53'

# Capture only zone-transfer attempts (AXFR is a TCP query type 252)
sudo tcpdump -i eth0 -n 'tcp port 53 and tcp[13] & 8 != 0'
```

Wireshark display filters: `dns` for all DNS, `dns.qry.type == 252` for AXFR, and `dns.response.code == 3` for NXDOMAIN replies.

## Prevention and mitigation

- Restrict AXFR to authorized secondary servers using ACLs on the DNS server (for example BIND `allow-transfer`).
- Remove or minimize sensitive TXT records and stale DNS entries.
- Use split-horizon DNS so internal names are not exposed publicly.
- Rate-limit or monitor NXDOMAIN responses and block abusive sources.
- Monitor certificate transparency logs for unexpected names.
- Keep authoritative servers patched and disable recursion where it is not needed.

## Authorized lab example

Use a domain and zone you control, or a prepared lab DNS server. Assume BIND on Ubuntu 24.04 and the zone `lab.example.internal` served by `192.168.56.53`.

```bash
# Query several record types for the lab domain
dig lab.example.internal MX +short
dig lab.example.internal NS +short
dig lab.example.internal TXT +short

# Attempt a zone transfer against your own lab server
dig @192.168.56.53 lab.example.internal AXFR

# Test whether recursion is open on a lab resolver
dig @192.168.56.53 www.example.com A +short
```

Purpose and flags: `dig` is a DNS query tool. `@server` selects the server to query, bypassing the system resolver. `MX`, `NS`, `TXT`, and `AXFR` select the record type or transfer. `+short` prints only the answer. The first group maps infrastructure; the AXFR command shows whether your server is misconfigured; the last command checks if the server answers for names outside its zone (open recursion), which should be disabled on an authoritative-only server.

Expected output (illustrative): MX and NS queries return hostnames; AXFR returns either a full record list (misconfigured lab) or a "Transfer failed" / "REFUSED" message (correct). Errors like ";; communications error to 192.168.56.53#53: timed out" mean the server is unreachable; check the lab IP and firewall.

Verification: capture with the tcpdump filters above while running the commands and confirm the AXFR request appears as a TCP connection to port 53.

## Limitations and misconceptions

- DNS enumeration finds names that exist in DNS, not necessarily live hosts. Confirm with [[Host-Discovery]].
- Brute force only finds names in your wordlist; it is never complete.
- NXDOMAIN can be caused by DNSSEC-signed negative answers or wildcard records; interpret carefully.
- Public DNS data can be stale.

## Relationship to the rest of this module

DNS enumeration complements [[WHOIS-Information]] (registration data) and feeds [[Network-Mapping]] and [[Host-Discovery]]. DNS-based attacks that abuse the same protocol are covered in [[DNS-Spoofing]] and [[DNS-Cache-Poisoning]].

## References

- [RFC 1034: Domain Names - Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034) — IETF, 1987. Accessed 2026-11-23.
- [RFC 1035: Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-23.
- [RFC 5936: DNS Zone Transfer Protocol (AXFR)](https://www.rfc-editor.org/rfc/rfc5936) — IETF, 2010. Accessed 2026-11-23.
- [MITRE ATT&CK: DNS Passive Surveying / Ingress Tool Transfer context](https://attack.mitre.org/techniques/T1590/) — MITRE, current. Accessed 2026-11-23.
- [ISC BIND 9 Administrator Reference Manual](https://kb.isc.org/docs/bind-9-administrator-reference-manual) — Internet Systems Consortium, version 9.x. Accessed 2026-11-23.
- [Wireshark Display Filter Reference: DNS](https://www.wireshark.org/docs/dfref/d/dns.html) — Wireshark, current. Accessed 2026-11-23.
