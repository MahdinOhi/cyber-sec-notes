---
title: DNS Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: beginner
status: UNVERIFIED
last_verified: 2026-11-27
tags:
  - cheat-sheet
  - networking
  - dns
url: https://www.rfc-editor.org/rfc/rfc1035.txt
related_modules:
  - 01-Networking-Fundamentals/
  - 03-Network-Security/
  - 07-Web-Security/
  - 15-References-and-Resources/
---

# DNS Cheat Sheet

> [!info]+ Key idea
>
> The Domain Name System translates human-readable names into IP addresses and stores other records such as mail exchangers and text policies. It is a distributed, cached, hierarchical database defined chiefly by RFC 1034 and RFC 1035.

## 1. Topic and Purpose

The Domain Name System (DNS) solves two problems. It lets humans use names such as `www.example.com` instead of numeric addresses, and it lets administrators change the underlying address without changing the name. DNS is hierarchical: the root zone delegates to top-level domains, which delegate to authoritative servers for individual domains.

A resolver is the component that performs lookups on behalf of a client. It checks a local cache, then queries recursive servers, which in turn query authoritative servers. A record is one entry in a DNS zone. Each record has a name, a type, a class, a time to live, and data. The time to live (TTL) controls how long a resolver may cache the answer.

This cheat sheet lists the record types, the lookup commands, their flags, the answer format, the errors, and the security considerations. It supports lab exercises in `01-Networking-Fundamentals/Network-Services/` and `07-Web-Security/`. It does not repeat the full protocol theory.

> [!note]+ DNS is not a directory of truth
>
> A DNS answer tells you what a zone says at a point in time. It does not prove ownership of the domain or identity of the service.

## 2. Prerequisites

- Understanding of IP addresses from [[IPv4-IPv6-Cheat-Sheet]].
- A lab shell with `dig`, `nslookup`, or `host` installed.
- Knowledge that port 53 carries DNS, usually over UDP for queries and TCP for large responses or zone transfers.
- Permission to query only systems you own or public resolvers whose terms you accept.

## 3. Command Summary

| Command | Purpose | Basic syntax |
|---|---|---|
| `dig` | Flexible DNS query tool | `dig +short A www.example.com` |
| `dig @server` | Query a specific resolver | `dig @192.168.56.1 www.example.com` |
| `dig +trace` | Follow delegation from the root | `dig +trace www.example.com` |
| `nslookup` | Older interactive and batch query tool | `nslookup www.example.com` |
| `host` | Compact query tool | `host -t MX example.com` |
| `getent hosts` | Query the operating system name service | `getent hosts www.example.com` |
| `resolvectl` | Inspect modern Linux resolver configuration | `resolvectl status` |
| `cat /etc/resolv.conf` | Show classic Linux resolver configuration | `cat /etc/resolv.conf` |

## 4. Syntax and Parameters

### Common record types

| Type | Number | Purpose | Example data |
|---|---:|---|---|
| A | 1 | Map a name to an IPv4 address | `192.0.2.10` |
| AAAA | 28 | Map a name to an IPv6 address | `2001:db8::10` |
| CNAME | 5 | Alias one name to another name | `www.example.com` |
| MX | 15 | Identify a mail exchanger with preference | `10 mail.example.com` |
| NS | 2 | Identify an authoritative name server | `ns1.example.com` |
| SOA | 6 | Start of authority, zone metadata | primary server and admin mailbox |
| PTR | 12 | Map an address back to a name, used in reverse zones | `host.example.com` |
| TXT | 16 | Text data, often used for verification and policy | `v=spf1 -all` |
| SRV | 33 | Service location with priority, weight, port, target | `_sip._tcp.example.com` |
| CAA | 257 | Certification authority authorization | `issue letsencrypt.org` |
| DNSKEY | 48 | Public key used in DNSSEC | key data |
| RRSIG | 46 | Signature over a record set in DNSSEC | signature data |

A CNAME cannot coexist with other data at the same name. An MX record uses a preference value where a lower number is preferred. A PTR record lives in a reverse zone under `in-addr.arpa` for IPv4 and `ip6.arpa` for IPv6.

### Query classes and flags

`IN` is the internet class and is the default. `CHAOS` is a historical class occasionally used for version queries. The table below lists the `dig` options most useful in a lab.

| Option | Meaning |
|---|---|
| `+short` | Print only the answer data |
| `+noall` | Remove the default sections from output |
| `+answer` | Show only the answer section when combined with `+noall` |
| `+trace` | Iterate from the root servers to the authoritative server |
| `+recurse` | Ask the resolver to recurse |
| `+norecurse` | Do not ask for recursion |
| `+dnssec` | Request DNSSEC records |
| `@server` | Send the query to a specific server |
| `-x` | Perform a reverse lookup from an address |
| `+time=2` | Set the query timeout in seconds |
| `+tries=1` | Set the number of retry attempts |

### `dig`

The general form is `dig [@server] [name] [type] [options]`. The name is the owner being queried. The type selects the record type. Options change output or behaviour. Querying a specific resolver with `@` is useful for comparing a local resolver with a public one.

```bash
dig +short A www.example.com
dig @192.168.56.1 -x 192.168.56.10
dig +noall +answer MX example.com
```

The first command returns A records. The second performs a reverse lookup against the lab resolver. The third prints only the MX answer.

### `nslookup`

`nslookup` works in interactive and batch modes. In interactive mode, typing a name performs a lookup, `set type=MX` changes the record type, and `server 192.168.56.1` selects a resolver. `exit` ends the session.

```text
nslookup
> set type=A
> www.example.com
> server 192.168.56.1
> exit
```

This is a tool session transcript, shown as `text` because it is not a script.

### `host`

`host` is a compact tool. `-t` selects the record type. `-a` is equivalent to `-t ANY` in many builds, although ANY queries are often limited by operators. `-v` enables verbose output.

```bash
host -t MX example.com
```

### Resolver configuration

On many Linux systems `/etc/resolv.conf` lists `nameserver` lines and a `search` domain. Modern systems may use `resolvectl status` instead. Windows stores similar settings per interface and exposes them through `Get-DnsClientServerAddress`.

```powershell
Get-DnsClientServerAddress -AddressFamily IPv4
```

This cmdlet returns objects with interface index, address family, and server addresses.

## 5. Practical Examples

### Example 1 — Resolve a name to IPv4 and IPv6

```bash
dig +short A www.example.com
dig +short AAAA www.example.com
```

An answer may contain several addresses because a service can use load balancing. The order is not guaranteed to be meaningful to a client.

### Example 2 — Find the mail exchanger

```bash
dig +noall +answer MX example.com
```

The answer shows a preference number and a hostname. A domain with no MX record may still receive mail using its A record, which is a subtle rule described in mail standards.

### Example 3 — Follow delegation from the root

```bash
dig +trace www.example.com
```

The output lists root servers, top-level domain servers, and authoritative servers, then the final answer. This teaches the hierarchy and helps locate where a delegation error occurs.

### Example 4 — Reverse lookup in the lab

```bash
dig @192.168.56.1 -x 192.168.56.10
```

The answer should be a PTR record if the lab DNS server has a reverse zone. A missing PTR record is not an error for most services, but it can affect logging and mail checks.

### Example 5 — Compare two resolvers

```bash
dig +short @192.168.56.1 A labhost.example
dig +short @1.1.1.1 A labhost.example
```

The first query uses the lab resolver; the second uses a public resolver. Different answers indicate split-horizon DNS or a stale cache. Only query public resolvers from a network where that is permitted.

## 6. Output Format

Illustrative `dig` full output for an A query contains five sections:

```text
;; QUESTION SECTION:
;www.example.com.               IN      A

;; ANSWER SECTION:
www.example.com.        300     IN      A       192.0.2.10

;; AUTHORITY SECTION:
example.com.            170000  IN      NS      ns1.example.com.

;; ADDITIONAL SECTION:
ns1.example.com.        170000  IN      A       192.0.2.53
```

The question section repeats the query. The answer section holds the requested records. The authority section names the servers for the zone. The additional section provides addresses for those servers. The number before `IN` is the remaining TTL in seconds. This output is illustrative and was not generated by a live query.

Common `dig` status values are `NOERROR`, `NXDOMAIN`, `SERVFAIL`, and `REFUSED`. `NOERROR` with an empty answer is a valid negative response called NODATA.

## 7. Common Errors

| Error | Cause | Fix |
|---|---|---|
| `NXDOMAIN` | The name does not exist in the zone | Check spelling and search domain |
| `SERVFAIL` | Resolver could not complete the query | Retry, use `@` with another resolver, check the network |
| `REFUSED` | Server will not answer the query | Check access control on the lab DNS server |
| `dig: command not found` | Package not installed | Install dnsutils or bind-utils in the lab |
| Empty answer with `NOERROR` | Name exists but type does not | Query another type such as AAAA or TXT |
| CNAME loop | Alias points back to itself | Fix the zone configuration |
| Slow resolution | Missing or unreachable resolver | Inspect `/etc/resolv.conf` or `resolvectl status` |

## 8. Troubleshooting

1. Confirm the resolver list with `cat /etc/resolv.conf` or `resolvectl status`.
2. Query the name with `dig +short A` and `dig +short AAAA`.
3. If both are empty, query with `dig +noall +answer ANY` or check the specific type.
4. Use `dig +trace` to find the point where delegation breaks.
5. Query the authoritative server directly with `@` to bypass local cache.
6. Check TTL values. A recently changed record may still be cached elsewhere.
7. For reverse lookup failures, confirm that a PTR zone exists and that the address is in the correct reverse domain.
8. Record the query, server, timestamp, and status in the lab notes.

## 9. Security Considerations

- DNS is often unencrypted. Observers can see queried names unless encrypted DNS is configured. Treat DNS logs as sensitive data.
- DNS cache poisoning can return false addresses. DNSSEC signs records to protect integrity, but it does not provide confidentiality.
- A CNAME can redirect a name to a domain controlled by another party. Verify the target before trusting it.
- Typosquatting and homograph domains are common. Compare character by character, especially in punycode form.
- Zone transfers can reveal the full internal namespace. Restrict AXFR to authorized secondaries.
- Do not enumerate or scan third-party domains. Use public lookups only for learning with low volume and respect rate limits.
- Split-horizon DNS means internal and external answers differ. Do not assume one answer applies everywhere.
- Avoid sending internal hostnames to public resolvers when working on a real engagement.

## 10. Related Notes

- [[TCP-IP-Cheat-Sheet]] — IP addresses that DNS maps to.
- [[IPv4-IPv6-Cheat-Sheet]] — A and AAAA address families.
- [[HTTP-HTTPS-Cheat-Sheet]] — how a browser uses DNS before a request.
- [[TLS-Cheat-Sheet]] — certificate names and DNS identity.
- [[Active-Directory-Cheat-Sheet]] — Windows-integrated DNS.

## References

- [RFC 1035: Domain names — implementation and specification](https://www.rfc-editor.org/rfc/rfc1035.txt) — IETF, November 1987. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [RFC 1034: Domain names — concepts and facilities](https://www.rfc-editor.org/rfc/rfc1034.txt) — IETF, November 1987. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [RFC 6891: Extension Mechanisms for DNS (EDNS(0))](https://www.rfc-editor.org/rfc/rfc6891.txt) — IETF, April 2013. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [ISC BIND 9 Administrator Reference Manual](https://docs.isc.org/) — Internet Systems Consortium. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark Foundation. Fetched 2026-11-27. The `dns` protocol family is listed in the reference.
