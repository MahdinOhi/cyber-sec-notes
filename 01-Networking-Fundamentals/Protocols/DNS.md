---
title: Domain Name System
aliases:
  - DNS
  - DNS Protocol
tags:
  - networking
  - application-layer
  - name-resolution
  - protocol
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Domain Name System

> [!info]+ Key idea
>
> DNS is the distributed, hierarchical directory that translates human-friendly names like `www.example.com` into IP addresses. It runs at Layer 7, uses UDP/TCP port 53, and is a critical dependency of almost every other internet protocol, including [[HTTP]], [[SMTP]], and [[HTTPS]].

## Introduction and purpose

Humans remember names; computers route by numbers. The Domain Name System (DNS) bridges that gap by mapping domain names to IP addresses and other useful information. Before DNS, a central file (HOSTS.TXT) had to be copied to every machine, which did not scale. DNS, defined in RFC 1034 and RFC 1035 (1983-1984), solved this with a distributed database administered by many independent organizations.

DNS is a client-server system at the application layer (Layer 7). It normally uses [[UDP]] on port 53 for queries because a typical question and answer fit in one datagram. It switches to [[TCP]] port 53 when a response is larger than 512 bytes (or when the UDP reply is truncated), for zone transfers between servers, and for DNSSEC validation in some cases. DNS over HTTPS ([[HTTPS]]) and DNS over TLS are newer encrypted variants.

> [!note]+ Distributed and hierarchical
>
> No single server holds the whole DNS database. Responsibility is divided into zones arranged in a tree. This distribution is why DNS scales to billions of names and why no central authority needs to know every record.

## The DNS hierarchy

DNS names are read from right to left, with each dot marking a boundary in a tree:

- The root (`.`) sits at the top. It is served by 13 logical root server identities operated by different organizations, with hundreds of physical instances worldwide (anycast).
- Top-level domains (TLDs) come next: generic TLDs such as `.com`, `.org`, and `.net`, and country-code TLDs such as `.uk` and `.jp`.
- Below TLDs are second-level domains such as `example.com`, controlled by the domain owner.
- Further labels (subdomains) such as `www.example.com` are delegated by the owner.

A zone is a portion of this tree for which a particular server is authoritative. An authoritative name server holds the actual records for its zone. A recursive resolver is a server (usually run by an ISP or a public provider) that does the work of querying the hierarchy on behalf of a client.

## Resource record types

The DNS database consists of resource records (RRs). Each record has a name, a type, a class (usually IN for Internet), a time to live, a data length, and a value (the RDATA). Common types:

| Type | Purpose | Example value |
|---|---|---|
| A | Maps a name to an IPv4 address | `93.184.216.34` |
| AAAA | Maps a name to an IPv6 address | `2606:2800:220:1:248:1893:25c8:1946` |
| CNAME | Canonical name; aliases one name to another | `www.example.com → example.com` |
| MX | Mail exchange; identifies servers that accept email for the domain | `10 mail.example.com` |
| NS | Delegates a zone to a name server | `ns1.example.com` |
| SOA | Start of authority; zone metadata (primary server, admin, timers) | primary NS, serial, refresh/retry/expire values |
| PTR | Pointer; maps an IP address back to a name (reverse DNS) | `34.216.184.93.in-addr.arpa → example.com` |
| TXT | Arbitrary text; used for verification, SPF, and DKIM | `"v=spf1 -all"` |
| SRV | Service location; hostname, port, priority, weight for a service | `_sip._tcp.example.com` |
| CAA | Restricts which CAs may issue certificates for the domain | `issue "letsencrypt.org"` |

> [!note]+ CNAME rules
>
> A CNAME points one name to another name, never to an IP address. A hostname with a CNAME should not have other records at the same name, because the alias redirects all queries. MX and NS records must never point to a CNAME.

## Recursive vs iterative resolution

When your browser asks for `www.example.com`, your machine usually sends a recursive query to a recursive resolver. "Recursive" means the resolver takes on the job of finding the full answer, following referrals until it gets a definitive result or an error.

The resolver then performs iterative queries: it asks each server in turn, and each server either answers or refers it to a more authoritative server. Iterative means "I will ask you; if you don't know, tell me who to ask next."

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Recursive resolver
    participant ROOT as Root server
    participant TLD as .com TLD server
    participant AUTH as Authoritative server
    C->>R: Recursive query: www.example.com A?
    R->>ROOT: Iterative: www.example.com A?
    ROOT->>R: Referral: ask .com TLD servers
    R->>TLD: Iterative: www.example.com A?
    TLD->>R: Referral: ask example.com NS
    R->>AUTH: Iterative: www.example.com A?
    AUTH->>R: Answer: A 93.184.216.34
    R->>C: Answer: A 93.184.216.34 (cached)
```

The diagram shows the division of labor: the client makes one request, while the resolver walks down the tree from root to TLD to authoritative server. Each referral narrows the search. The final answer is returned to the client and cached by the resolver.

## Caching and TTL

Every DNS record has a time to live (TTL), given in seconds, which says how long a resolver may cache it. Caching dramatically reduces traffic and speeds up lookups: once a resolver has answered for `example.com`, it can answer the next client from its cache without walking the tree again.

When the TTL expires, the resolver must query again. A negative cache (SOA record indicating a name does not exist, called NXDOMAIN) also has a TTL. Long TTLs improve performance but slow down changes; short TTLs let administrators change records quickly at the cost of more queries. This tradeoff is why administrators often lower the TTL shortly before a planned migration.

## DNS message format

DNS uses a single message format for queries and responses, with five sections:

| Section | Purpose |
|---|---|
| Header | Contains an ID, flags (QR, opcode, AA, TC, RD, RA, RCODE), and counts of the sections below |
| Question | The name being queried, the record type, and the class |
| Answer | Resource records that answer the question |
| Authority | Referrals or SOA records pointing to authoritative servers |
| Additional | Extra records, such as A/AAAA addresses for servers named in the answer |

The 16-bit transaction ID matches responses to queries. The flags include RD (Recursion Desired, set by the client) and RA (Recursion Available, set by the resolver), AA (Authoritative Answer), TC (Truncated, indicating TCP should be used), and RCODE (the result, such as 0 for success or 3 for NXDOMAIN).

```text
; Example of a DNS answer as shown by a tool such as dig
;; QUESTION SECTION:
;www.example.com.            IN      A

;; ANSWER SECTION:
www.example.com.     3600    IN      A       93.184.216.34
```

You can generate output like this yourself with `dig` (labeled safe to run; it only sends a normal DNS query):

```bash
# Query the A record for a domain (safe, read-only)
dig www.example.com A
# Query a specific record type
dig example.com MX
# Ask a particular resolver
dig @1.1.1.1 www.example.com A
```

## DNSSEC

DNS was not designed with security in mind and provides no authentication by default. DNSSEC (DNS Security Extensions, RFC 4033, RFC 4034, RFC 4035) adds cryptographic signatures to DNS records. A validating resolver can verify that the answer came from the authoritative zone and was not modified, using a chain of trust from the root down through TLDs to the zone.

DNSSEC provides integrity and authentication, not confidentiality: DNS queries and answers are still visible in cleartext unless you use DoT or DoH. DNSSEC also introduces new records (DNSKEY, DS, RRSIG, NSEC/NSEC3) and larger responses, which historically made amplification attacks worse and complicated deployment.

## Security implications

### DNS spoofing and cache poisoning

If an attacker can make a resolver accept a forged answer, they can redirect victims to malicious servers. The classic cache poisoning attack guessed the 16-bit transaction ID and used birthday attacks to increase the chance of a match (the Kaminsky attack, 2008). Defenses include randomizing transaction IDs and source ports, DNSSEC validation, and using encrypted transports (DoT/DoH).

### DNS tunneling

DNS tunneling encodes data in DNS queries and responses, using the DNS protocol as a covert channel. Because DNS traffic is often allowed through firewalls, attackers use it for command-and-control and data exfiltration. Detection looks for unusually long labels, high query volumes, unusual record types such as TXT, and odd domain names.

### DGA and fast flux

Malware uses domain generation algorithms (DGAs) to produce many pseudo-random domain names, making command-and-control infrastructure hard to block. Fast flux changes DNS records rapidly to hide the true location of malicious servers. Both are detected by analyzing query patterns and reputation.

### Other issues

- Open resolvers (servers that answer recursive queries from anyone) are abused for amplification attacks; they should be restricted.
- A record changes can be exploited through typosquatting and homograph domains.
- DNS-based email security (SPF, DKIM, DMARC — see [[SMTP]]) depends on TXT records, so DNS integrity matters for email too.

> [!warning]+ Lab boundary
>
> Study spoofing and tunneling with local resolvers and captures you create. Do not send forged DNS replies on a network you do not own.

## Inspecting DNS in Wireshark

```text
dns
dns.qry.name
dns.a
dns.resp.type == 1
dns.flags.rcode != 0
udp.port == 53
tcp.port == 53
```

The `dns` filter shows queries and responses with the queried name and answer in the Info column. Look at the transaction ID to match a response to its query, the flags to see whether recursion was desired or available, and the Answer section for the returned records. A capture of a simple `dig` command shows the full query-response flow described above. See [[Analyzing-DNS]] for a guided lab.

## Real-world use cases

- Turning names into addresses for web browsing, email routing ([[SMTP]] uses MX records), and service discovery.
- Load balancing and content delivery: a name may resolve to several addresses, or to different addresses over time.
- Email authentication: SPF, DKIM, and DMARC rely on DNS TXT records.
- Network troubleshooting: tools such as `dig`, `nslookup`, and `host` are standard.

## References

- [RFC 1034: Domain Names — Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 1035: Domain Names — Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035)
- [RFC 4033: DNS Security Introduction and Requirements](https://www.rfc-editor.org/rfc/rfc4033)
- [RFC 4034: Resource Records for the DNS Security Extensions](https://www.rfc-editor.org/rfc/rfc4034)
- [RFC 4035: Protocol Modifications for the DNS Security Extensions](https://www.rfc-editor.org/rfc/rfc4035)
- [Wireshark: DNS display filters](https://www.wireshark.org/docs/dfref/d/dns.html)
