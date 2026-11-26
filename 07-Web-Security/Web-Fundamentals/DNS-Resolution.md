---
title: DNS Resolution
aliases:
  - Domain Name System Resolution
  - DNS Lookup
tags:
  - web-security
  - web-fundamentals
  - networking
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# DNS Resolution

> [!info]+ Key idea
>
> The Domain Name System translates human-readable hostnames into IP addresses. Resolution follows a hierarchy of root, top-level domain, and authoritative servers, with caching at each step. Because DNS often lacks authentication, attackers spoof replies, poison caches, and use DNS as a covert channel.

## What DNS Is and Why It Exists

The Domain Name System, abbreviated DNS, is a distributed directory service that maps names to values. Its most familiar job is translating a hostname such as `www.example.test` into an IP address such as `93.184.215.14`. Humans remember names; network equipment routes packets using numeric addresses. DNS bridges that gap.

DNS was created in the 1980s to replace a single hosts file that listed every machine. As the network grew, a central file became impossible to maintain. DNS distributes the data across many servers and lets each organization manage its own names. It is a client-server system that runs mostly over the User Datagram Protocol (UDP) on port 53, with Transmission Control Protocol (TCP) used for large replies and zone transfers.

> [!note]+ Names and addresses
>
> A hostname is a label that identifies a machine or service. An IP address is a numeric label used by the Internet Protocol. The mapping is not one-to-one: one hostname can have several addresses, and one address can serve many hostnames.

## The DNS Hierarchy

DNS is organized as a tree. The root sits at the top. Below it are top-level domains (TLDs), such as `.com`, `.org`, and country codes such as `.uk`. Below TLDs are second-level domains, such as `example.test`, and then subdomains such as `www.example.test`.

The servers that hold the data are divided by role:

- Root name servers point to the servers for each TLD.
- TLD name servers point to the authoritative servers for each second-level domain.
- Authoritative name servers hold the actual records for a domain.
- Recursive resolvers do the lookup on behalf of clients. They query the hierarchy and cache results. An example is a resolver run by an internet service provider or a public service such as 1.1.1.1.

A client usually talks to a recursive resolver, not directly to root servers. The resolver performs the walk through the hierarchy.

### Common Record Types

| Type | Purpose | Example value |
|---|---|---|
| A | Maps a name to an IPv4 address | 93.184.215.14 |
| AAAA | Maps a name to an IPv6 address | 2606:2800:220:1:248:1893:25c8:1946 |
| CNAME | Aliases one name to another name | www.example.test to example.test |
| MX | Names a mail server | 10 mail.example.test |
| NS | Names an authoritative server | ns1.example.test |
| TXT | Holds text data, often verification or policy | v=spf1 -all |
| SOA | Holds start of authority data for a zone | primary server and serial number |
| CAA | Restricts which certificate authorities may issue certificates | letsencrypt.org |

## How Resolution Works Internally

The diagram shows a recursive lookup for a hostname.

```mermaid
sequenceDiagram
    participant C as Client browser
    participant R as Recursive resolver
    participant RT as Root server
    participant T as TLD server
    participant A as Authoritative server
    C->>R: Resolve www.example.test
    R->>RT: Query for www.example.test
    RT->>R: Referral to .test TLD servers
    R->>T: Query for www.example.test
    T->>R: Referral to example.test authoritative servers
    R->>A: Query for www.example.test
    A->>R: A record with an IP address
    R->>C: Return IP address with TTL
```

The resolver asks the root server, which does not know the address but knows which TLD servers to ask. The TLD server refers to the authoritative server for the domain. The authoritative server returns the record. The resolver caches the answer for a time to live (TTL), which is the number of seconds the answer may be kept.

### Recursive and Iterative Queries

A recursive query asks the server to do the full lookup and return a final answer. A client sends recursive queries to its resolver. An iterative query asks for the best answer the server has, often a referral to another server. Resolvers use iterative queries when walking the hierarchy.

Caching happens at many levels: in the browser, the operating system, the resolver, and sometimes the CDN. A browser may keep DNS results for a short period. The `ipconfig /displaydns` command on Windows or `systemd-resolve --statistics` on Linux can show local cache behavior. A cached answer speeds resolution but can also spread a poisoned record.

Reverse DNS maps an IP address back to a hostname using pointer records in a special zone. It is used in logging and some anti-spam checks, but it is not a security proof because anyone controlling the reverse zone can set the name.

## Security Analysis

DNS was designed for a more trusting era. Its original protocol has no built-in authentication of replies, which creates several attack classes.

Threats and root causes:

- DNS cache poisoning. An attacker sends forged replies to a resolver and guesses the transaction identifier. If a forged answer arrives first and is accepted, the resolver caches it. The famous Kaminsky attack improved this by targeting many names at once. Modern defenses include random source ports and 0x20 case encoding, but misconfigured resolvers remain vulnerable.
- DNS spoofing on the local network. An attacker who can observe or inject packets replies to a lookup with a malicious address. Without DNS Security Extensions (DNSSEC), the client accepts it.
- DNS rebinding. An attacker uses a short TTL and changes a hostname from a public address to a private address. A browser that loaded malicious script from the public address can then make requests to internal services, bypassing the Same-Origin Policy because the hostname appears the same. See [[Browser-Request-Journey]] and the SSRF notes in the Common Vulnerabilities chapter.
- Domain generation algorithms (DGAs). Malware generates many domain names to find a command-and-control server, making blocking harder.
- DNS tunneling. Attackers encode data in DNS queries and replies to move information through a network that allows only DNS.
- Subdomain takeover. If a subdomain points to a service that has been deprovisioned, an attacker can claim that service and serve content under the trusted name.
- Amplification denial of service. Attackers spoof a victim's address in small DNS queries that produce large replies, flooding the victim.
- NXNSAttack. A malicious authoritative server returns many referrals, causing resolvers to generate a flood of queries.

Prerequisites for cache poisoning include a resolver that accepts forged replies and weak randomness. Spoofing needs a network position. Rebinding needs control of a domain and a page the victim visits.

Impact includes redirecting users to malicious sites, stealing credentials, bypassing network controls, and outages.

Detection includes monitoring for sudden address changes, unusual query patterns, high NXDOMAIN rates, and domains with random-looking names.

Prevention and mitigation:

- Deploy DNSSEC validation where possible. DNSSEC signs records so a validator can detect tampering.
- Use encrypted DNS transports such as DNS over HTTPS (DoH) or DNS over TLS (DoT) to protect queries from local observers.
- Use resolvers with source port randomization and strict reply checks.
- Keep TTLs short for records used in dynamic systems, but understand the performance cost.
- Inventory all DNS records and remove dangling entries to prevent subdomain takeover.
- Monitor for DGA-like domains and tunneling patterns.
- Apply rate limiting and response size limits on authoritative servers to reduce amplification.

> [!warning]+ DNSSEC is not encryption
>
> DNSSEC authenticates records; it does not hide queries. DoH and DoT provide confidentiality. Use both when both properties matter.

Limitations include partial DNSSEC adoption and operational complexity. Encrypted DNS can bypass organizational filtering, so enterprises often manage it centrally.

## Practical Examples

These examples use public lookup tools for read-only queries and a local Python call. They do not attack any resolver.

### Example 1: Querying a record with dig

```bash
dig www.example.test A +short
```

Purpose: `dig` queries DNS and prints the result. The `A` argument selects IPv4 address records. `+short` prints only the answer.

Prerequisites: the `dig` tool, usually in the `dnsutils` package on Debian-based systems.

Expected output is illustrative: one or more IP addresses. Some hostnames in examples may not exist; use a real domain you are allowed to query.

Security implications: DNS queries reveal browsing interests to the resolver. Use encrypted DNS when privacy matters.

Common errors: an `NXDOMAIN` answer means the name does not exist. A `SERVFAIL` means the resolver could not get a valid answer.

Verification: run the query twice and compare the TTL value with and without `+short` removed.

### Example 2: Tracing the hierarchy

```bash
dig www.example.test +trace
```

Purpose: `+trace` makes dig walk from the root servers down to the authoritative server. This shows the referral chain described in the diagram.

Prerequisites: `dig` and network access to DNS servers.

Expected output is illustrative: sections for root, TLD, and authoritative servers, each showing referrals and finally an address.

Security implications: seeing the chain helps you understand where trust is placed. Each referral is unauthenticated unless DNSSEC is validated.

Verification: add `+dnssec` to see signature records when the zone is signed.

### Example 3: Resolving in Python

```python
import socket

hostname = "localhost"
address = socket.gethostbyname(hostname)
print(hostname, "->", address)
```

Purpose: `socket.gethostbyname` asks the operating system resolver to map a hostname to an IPv4 address. It uses the same resolver configuration as other local programs.

Prerequisites: Python 3.11 or later. No extra packages are needed.

Expected output is illustrative: `localhost -> 127.0.0.1`.

Security implications: this function does not validate DNSSEC and gives no control over timeouts. For detailed queries, use the `dnspython` library in a lab.

Common errors: a `gaierror` means the name could not be resolved.

Verification: compare the result with `nslookup localhost` or `dig localhost`.

## Advanced Topics

0x20 encoding improves resistance to spoofing by randomizing the case of letters in a DNS query. DNS names are case-insensitive, but the resolver checks that the reply preserves the exact case it sent. An attacker guessing the transaction identifier must also guess the case pattern, which greatly increases difficulty.

EDNS0 extends DNS with additional fields and larger reply sizes. It supports features such as DNSSEC and client subnet information. The client subnet can leak part of a user's address to authoritative servers, which is a privacy consideration.

DNS over HTTPS encapsulates DNS queries in HTTPS to a resolver, and DNS over TLS wraps them in TLS on a dedicated port. Both protect queries from local observers but move trust to the resolver provider. Research continues on balancing privacy, performance, and policy needs.

Anycast is used by root servers and many public resolvers. The same address is announced from many locations, and routing sends a query to a nearby instance. This improves availability and resilience.

## Common Misconceptions

- Misconception: DNS converts names to addresses using one central server. Correction: it is a distributed hierarchy with caching.
- Misconception: DNSSEC encrypts DNS traffic. Correction: it signs records. Encryption requires DoH or DoT.
- Misconception: a private IP address in DNS is unreachable from the Web. Correction: DNS rebinding can make a browser contact it under a familiar hostname.
- Misconception: a short TTL prevents all stale answers. Correction: caches may ignore TTLs, and browser or operating system caches have their own timers.

## Worked Scenario: Investigating a Strange Name Resolution

A user reports that a lab site occasionally loads a different address. An engineer begins by querying the name repeatedly with `dig` and records the answers and TTL values. All answers are short-lived, around one second. A short TTL is a warning sign because it allows rapid changes.

The engineer then runs `dig +trace` and sees that the authoritative server returns different A records over time. One address belongs to the expected lab server. The other belongs to a machine the engineer does not recognize. Because the resolver is caching the answer for only one second, users alternate between the two addresses. This behavior is consistent with DNS rebinding or with a compromised authoritative zone.

Next the engineer checks whether DNSSEC is enabled for the zone. The absence of signature records means a client cannot detect tampering. The engineer enables validation on the lab resolver and repeats the queries. If the forged answers are rejected, the problem was spoofing. If they are accepted, the authoritative zone itself may be compromised and the credentials used to update it must be rotated.

The engineer also checks local machines for malware that changes resolver settings. The operating system resolver configuration is compared with the expected address. A public resolver that was added without approval could be logging queries or returning manipulated answers. The team then enables DNS over HTTPS on lab browsers and confirms that queries are no longer visible to the local observer.

Finally, the engineer reviews all DNS records for the domain. A dangling CNAME pointing to a deprovisioned hosting service is found and removed, preventing subdomain takeover. A low TTL is retained only where dynamic behavior is required, such as lab services that move between hosts.

The scenario shows that DNS problems require evidence from several places: repeated queries, the delegation chain, signature records, local configuration, and the record inventory. A single lookup rarely tells the whole story.

## Common Mistakes and How to Avoid Them

- Relying on short TTLs for security. A short TTL limits how long a bad record persists, but it does not authenticate the record. Use DNSSEC validation where possible.

- Assuming encrypted DNS hides everything. DNS over HTTPS and DNS over TLS protect queries from local observers but shift trust to the resolver provider. They do not validate the answer unless DNSSEC is also used.

- Leaving dangling records. A subdomain that points to a removed hosting resource can be claimed by someone else. Remove DNS entries when a service is decommissioned.

- Ignoring resolver configuration on endpoints. Malware and misconfigured network tools can change resolver settings. Inventory the configured resolvers on managed hosts.

- Using DNS names as access control. A name can resolve to different addresses over time. Decide authorization from authenticated identity and validated addresses, not from a name alone.

- Exposing zone transfer. An unrestricted zone transfer lets anyone enumerate every record in a domain. Restrict transfers to authorized secondary servers.

- Confusing reverse DNS with identity. A pointer record is set by whoever controls the reverse zone. It is useful for logs but not proof of ownership.

Verification steps include repeated queries with dig, a trace to see the delegation path, a check for DNSSEC signatures, and an inventory of records. Record the answers and TTLs so changes can be detected. DNS is infrastructure that attackers rely on quietly, so routine measurement is more valuable than occasional investigation.

## Summary

DNS translates hostnames into addresses through a hierarchy of root, TLD, and authoritative servers, with recursive resolvers doing the work for clients. Caching improves speed but spreads bad data when records are forged. Key defenses include DNSSEC validation, encrypted DNS transports, careful TTL management, and inventory of records to prevent takeover. The next note explains how a resolved address becomes a TCP connection protected by TLS.

## References

- [Domain Names — Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034) — P. Mockapetris, RFC 1034 — RFC Editor. Accessed 2026-11-26.
- [Domain Names — Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — P. Mockapetris, RFC 1035 — RFC Editor. Accessed 2026-11-26.
- [DNS Security Extensions](https://www.rfc-editor.org/rfc/rfc4033) — R. Arends et al., RFC 4033 — RFC Editor. Accessed 2026-11-26.
- [DNS over HTTPS](https://www.rfc-editor.org/rfc/rfc8484) — P. Hoffman and J. Wood, RFC 8484 — RFC Editor. Accessed 2026-11-26.
- [DNS over TLS](https://www.rfc-editor.org/rfc/rfc7858) — R. Hoffman and P. Hoffman, RFC 7858 — RFC Editor. Accessed 2026-11-26.
- [ICANN: DNS explained](https://www.icann.org/en/system/files/files/dns-simple-guide-en.pdf) — Internet Corporation for Assigned Names and Numbers. Accessed 2026-11-26.
- [OWASP: DNS Rebinding](https://owasp.org/www-community/attacks/DNS_Rebinding) — OWASP. Accessed 2026-11-26.
