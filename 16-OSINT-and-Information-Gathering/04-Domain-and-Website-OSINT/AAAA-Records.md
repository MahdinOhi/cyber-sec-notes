---
title: AAAA Records
aliases:
  - AAAA Record
  - IPv6 Address Record
tags:
  - osint
  - dns
  - ipv6
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# AAAA Records

> [!info]+ Key idea
>
> An AAAA record maps a domain name to an IPv6 address. It is the IPv6 twin of the A record, and its presence shows that a zone publishes an IPv6 path, although that path may not work.

This note explains IPv6 addressing, the AAAA record, and the practical limits of interpreting IPv6 data in an investigation. Examples use the documentation prefix reserved for teaching.

## Fundamentals

### Why IPv6 exists

Internet Protocol version 4 (IPv4) uses 32-bit addresses. That allows about four billion values. The growth of the internet used them faster than expected. Internet Protocol version 6 (IPv6) uses 128-bit addresses. That is a far larger space. It supports not only more devices but also a different approach to network design.

An IPv6 address is written as eight groups of four hexadecimal digits separated by colons. Hexadecimal is base sixteen, using digits 0 to 9 and letters A to F. A full address might look like `2001:0db8:0000:0000:0000:0000:0000:0001`. Two rules shorten this. Leading zeros in a group may be removed. One run of consecutive zero groups may be replaced with a double colon. The shortened form above becomes `2001:db8::1`. The double colon may appear only once in an address, because otherwise the number of missing groups would be ambiguous. A tool that sees two double colons will reject the value. When cleaning data, expand addresses to their full form before comparing them so that two spellings of the same value do not look different.

### The AAAA record

An AAAA record maps a name to an IPv6 address. The name has four A characters because an IPv4 address is 32 bits and an IPv6 address is 128 bits, four times as long. The record type was defined in Request for Comments (RFC) 3596. It exists alongside the A record and does not replace it. A name may have an A record, an AAAA record, both, or neither.

When both exist, many clients prefer IPv6. A client that cannot reach the IPv6 address may fall back to IPv4. This means the address a user actually uses can differ from the first answer a tool displays. An investigator who checks only A records can miss the preferred path. An investigator who checks only AAAA records can miss the fallback path.

### Address ranges you will see

IPv6 has several ranges with different purposes.

- The range `2001:db8::/32` is reserved for documentation. It appears in teaching material only.
- The range `2000::/3` holds globally routable unicast addresses. It covers most public IPv6 addresses.
- The range `fe80::/10` holds link-local addresses used on a single network segment.
- The range `fc00::/7` holds unique local addresses, the IPv6 equivalent of private space.
- The address `::1` is the loopback address, equivalent to `127.0.0.1` in IPv4.

Seeing a link-local or unique local address in a public AAAA record is unusual. It can indicate a configuration error or a split-horizon view. It is not proof of exposure by itself. Record it and check the context.

> [!note]+ Comparison
>
> An A record contains one 32-bit address. An AAAA record contains one 128-bit address. Both are stored in the DNS zone of the name. Neither contains a port number or a protocol.

## Technical Internals

### AAAA records in a zone

A zone file line for an AAAA record looks like `www 3600 IN AAAA 2001:db8::10`. The fields are owner name, time to live, class, type, and address. The address is stored as 16 bytes. DNS tools expand or compress the text form for display. A single name may have several AAAA records, just as it may have several A records.

The TTL behaves the same way as for other records. A resolver may cache the answer for that many seconds. A short TTL is common when a provider moves traffic. An investigator should record the TTL because it limits how long an observation remains useful.

### Dual stack and client behaviour

Dual stack means a service is reachable over both IPv4 and IPv6. When a client asks for a name, it may request both record types. It then chooses an address using rules defined by the operating system. Many systems try IPv6 first. If the connection fails, they try IPv4. This process is called Happy Eyeballs when the two attempts are made in parallel.

A broken AAAA record can therefore be invisible to most users. The site still loads over IPv4. From an OSINT point of view, the record is still a published fact. The investigator should not claim that the service is reachable over IPv6 unless a connection test confirms it. A connection test is direct interaction and needs authorisation.

### DNS64 and NAT64

Some IPv6-only networks reach IPv4 services through translation. DNS64 synthesises AAAA answers from A records when no real AAAA record exists. NAT64 then translates the connection at the network boundary. A resolver using DNS64 can return a AAAA answer that the zone operator never published. This is another reason to query the authoritative server directly when the record matters.

### Reverse DNS for IPv6

Reverse DNS maps an address back to a name. For IPv4 it uses the `in-addr.arpa` zone. For IPv6 it uses `ip6.arpa`. Each hexadecimal digit of the address becomes a separate label in reverse order. Because an IPv6 address has 32 hexadecimal digits, the reverse name is long. Reverse DNS for IPv6 is covered in Module 5. The main point here is that the reverse name rarely matches the forward name on shared infrastructure.

## Verification and Analysis

### Check both address families

A useful check compares the A and AAAA answers for the same name.

| Observation | Possible meaning | Confidence rule |
|---|---|---|
| Both A and AAAA exist | Dual stack published | High for the records, not for reachability. |
| Only A exists | No IPv6 delegation, or IPv6 not deployed | High for the answer, low for intent. |
| Only AAAA exists | IPv6-only service | Confirm with a second resolver. |
| AAAA exists but connection fails | Broken delegation, filtering, or client issue | Test only on authorised targets. |
| AAAA differs by resolver | Traffic policy or DNS64 | Record resolver and location. |

### Corroborate with other sources

Certificate data can show that the same name is used for a public service. Registration data can show which name servers are delegated. A passive DNS archive can show when the AAAA record first appeared. A sudden new AAAA record may indicate an IPv6 rollout. It may also indicate a recent change of hosting provider. Without a second source, neither explanation is proven.

Check the address range. A global unicast address is consistent with a public service. A unique local address in a public record needs explanation. Compare the prefix with the address space recorded by a Regional Internet Registry. If the prefix belongs to a cloud provider, the domain owner probably rents capacity there. That is an assessment, not an ownership fact.

### Privacy effects in IPv6

IPv6 clients often use temporary addresses that change over time. This is a privacy feature called address randomisation. It affects client addresses in logs, not the AAAA records published for servers. Do not assume an IPv6 address observed in one context is stable. Server AAAA records tend to be more stable than client addresses, but they can still change with traffic policy.

> [!warning]+ Boundary
>
> Do not scan IPv6 address ranges to find live hosts. The address space is enormous and scanning is intrusive. Use published records and authorised connection tests only. Do not use IPv6 data to locate private individuals.

## Practical Implementation

### Query with dig

The command below asks for the AAAA record of a name.

```bash
dig +short AAAA example.com
```

Expected output is one or more compressed IPv6 addresses. An empty result means no AAAA answer was returned. It does not prove the service lacks IPv6, because a resolver or query error can also produce an empty answer. Remove `+short` to see status and TTL. Query the authoritative server with `dig @ns1.example.com example.com AAAA +norecurse` when current data matters.

### Ask for both types together

```bash
dig +short A example.com
dig +short AAAA example.com
```

Running both commands gives a complete picture of published addresses. Put each answer in the evidence table with its own timestamp. A service may change one family without changing the other. A change in only the AAAA record can indicate a provider migration in progress.

### Work with addresses in Python

The `ipaddress` library is part of the Python standard library. It validates addresses and expands or compresses them safely. It sends no network traffic.

```python
import ipaddress

value = "2001:db8::1"
address = ipaddress.IPv6Address(value)
print("compressed:", address.compressed)
print("exploded:", address.exploded)
print("private:", address.is_private)
print("global:", address.is_global)
```

The `IPv6Address` constructor checks that the value is valid. `compressed` and `exploded` show the two text forms. `is_private` and `is_global` report address scope based on current rules. Expected output is four short lines. A `ValueError` means the string is not a valid IPv6 address. This script is useful for cleaning data before comparison. Code in this note is `NOT_TESTED`; treat the described output as illustrative.

### Query with dnspython

Install `dnspython` in a virtual environment with `python -m pip install dnspython`. The script prints each address with its TTL.

```python
import dns.resolver

answer = dns.resolver.resolve("example.com", "AAAA")
for record in answer:
    print(record.address, "ttl", answer.rrset.ttl)
```

The type `AAAA` selects IPv6 answers. `record.address` gives the text form. A `NoAnswer` exception means the name has no AAAA record. A `NXDOMAIN` exception means the name does not exist. Expected output is one line per address.

## Advanced Topics

### Deployment patterns

Organisations deploy IPv6 in stages. Some publish AAAA records only on subdomains used for testing. Others publish them on the apex and on every service. A domain with AAAA records on some names but not others is in a partial deployment. This is normal and does not indicate a problem. A timeline of AAAA appearances can show the pace of deployment. Passive DNS is the usual source for that timeline.

### CDN interactions

Content delivery networks often publish both address families. The AAAA answer may point to a provider address rather than to infrastructure owned by the domain owner. Different regions may receive different answers. When an investigation depends on the address, record the resolver and the location. Do not describe a provider address as the domain owner's server.

### Enterprise self-audit

An organisation can check that every intended public service has the expected AAAA records. Compare the published answers with an internal inventory. Look for stale IPv6 records after a migration, missing records on new services, and addresses outside approved prefixes. Keep the results internal. An address inventory reveals network structure.

### Safe testing

A reachability test sends traffic to the service. On an owned or authorised host, a simple connection test is acceptable. On a third-party system, keep to passive records. Do not sweep address ranges. Do not attempt to enumerate neighbouring IPv6 addresses. The size of the space makes such attempts both intrusive and inefficient.

### Investigator OPSEC

DNS queries go through a resolver that can log them. Use a dedicated research environment when the topic is sensitive. Public DNS dashboards may store query history in a browser profile. Keep that profile separate from personal accounts. More guidance is in `10-Reporting-and-Operational-Security/`.

## Worked Investigation Scenario

### Setting the question

Imagine an authorised audit of a domain that the reader owns. The question is narrow: does the domain publish an IPv6 path, and has that path changed recently? The investigator does not need to connect to the service. Passive records are enough. The audit uses a reserved example domain in this teaching version.

### Step one: collect current records

The investigator runs two `dig` queries, one for A and one for AAAA. Both answers are copied into an evidence table with the resolver address, the time, and the TTL. The AAAA answer contains one address in the global unicast range. The A answer contains one address in a documentation range for this exercise. The investigator records both as observed facts. No conclusion is written yet.

### Step two: check authority

The investigator queries the authoritative server directly using the name server from the registration record. The AAAA answer matches. This corroborates the published value. A second public resolver returns the same address. Confidence in the observed record is now high. Confidence in service reachability is not addressed, because no connection test was performed.

### Step three: add history

A passive DNS service shows that the AAAA answer appeared several months after the domain was created. The investigator records this as a source claim with the service name and query date. The pattern is consistent with an IPv6 rollout. It is also consistent with a hosting change. Without a change ticket or an announcement, the investigator writes both explanations as alternatives. The report does not choose one.

### Step four: check the address range

The address prefix is looked up in a registry record. The record names a hosting provider. The investigator records this as a source claim from the registry. The assessment says the address falls inside a block allocated to that provider. It does not say the domain owner owns the address. That distinction is important, because shared infrastructure is common.

### Step five: write the finding

The final finding contains four parts. First, the domain published one AAAA address at the stated time. Second, the authoritative server and a public resolver agreed. Third, historical data shows the address appeared after the initial registration. Fourth, the prefix belongs to a hosting provider. The limitations section states that reachability was not tested and that the reason for the change is unknown. This is a defensible finding built from small, verified pieces.

### What the scenario teaches

Each step answers one question and stops. The investigator never guesses a missing fact. A source claim stays labelled as a claim. A conflict would have been recorded rather than resolved by assumption. The same structure works for any record type in this module. Use it as a model for the labs.

## Common Zone File Mistakes

A missing IPv6 suffix is a frequent error. A zone file may contain `2001:db8::1` where the operator meant `2001:db8::10`. The record remains valid, so validation tools may not complain. Only comparison with the intended inventory reveals it. Another mistake is a double colon used twice in one address. That address is invalid and the zone may fail to load.

Some operators publish an AAAA record but forget to open the firewall for IPv6. The record is correct and the service is unreachable. DNS alone cannot detect this. A connection test is required, and it must be authorised. Another error is publishing a unique local address in a public zone. Clients outside the site cannot use it. It may be harmless if the record is covered by a more specific internal view, but it should be reviewed.

When reading zone text, remember that a name without a trailing dot is relative to the zone. An address is not a name, so this rule does not apply to the final field. Confusing the two leads to misplaced records. Write absolute names in evidence notes to avoid ambiguity.

## Limitations and Common Mistakes

- An AAAA record proves publication, not reachability.
- DNS64 can create a synthetic AAAA answer.
- Clients may prefer IPv6 and fall back to IPv4, so published records do not show the used path.
- Temporary client addresses are unstable. Server records are different.
- Reverse names on shared infrastructure rarely identify the true host.
- A resolver in another region may return a different address.
- Compressed and expanded address forms are the same address. Normalise before comparing.
- A record at the apex and a record at `www` are separate entries. Do not merge them.
- Historical observations have their own timestamps. Do not assign them the current query time.

An AAAA record is one published fact about a name. Treat it with the same care as any other source. Record the answer, the TTL, the server, the resolver, and the time. Then state only what those pieces support. A record that publishes an IPv6 path is useful, but it is never the whole picture of a service.

## Historical Background

IPv6 was designed in the 1990s. The first specification appeared in 1995 and the current addressing architecture was published in 2006. Adoption was slow because IPv4 worked well and because translation mechanisms extended its life. DNS support arrived in 2003 with RFC 3596. That order explains why some old documentation discusses only A records. It also explains why many zones still have partial IPv6 coverage.

Global rollout increased as address registries exhausted their IPv4 pools. Large providers now publish AAAA records by default. A domain without an AAAA record is no longer unusual, but it is a deliberate or inherited state. An investigator should describe it neutrally. The absence of a record is an observation. Calling it misconfiguration requires evidence of intent.

## Related Notes

- [[A-Records]] covers the IPv4 equivalent.
- [[DNS-Records-Overview]] explains how DNS answers are produced.
- [[NS-Records]] shows where authoritative data lives.
- [[Historical-DNS]] can show when an AAAA record first appeared.
- [[DNS-Record-Analysis-Lab]] queries both address families.

## References

- [RFC 3596 — DNS extensions to support IP version 6](https://www.rfc-editor.org/rfc/rfc3596) — IETF, 2003. Accessed 2026-11-27.
- [RFC 4291 — IP version 6 addressing architecture](https://www.rfc-editor.org/rfc/rfc4291) — IETF, 2006. Accessed 2026-11-27.
- [RFC 5952 — IPv6 address text representation](https://www.rfc-editor.org/rfc/rfc5952) — IETF, 2010. Accessed 2026-11-27.
- [RFC 6147 — DNS64](https://www.rfc-editor.org/rfc/rfc6147) — IETF, 2011. Accessed 2026-11-27.
- [RFC 8499 — DNS terminology](https://www.rfc-editor.org/rfc/rfc8499) — IETF, 2019. Accessed 2026-11-27.
- [IANA IPv6 address space registry](https://www.iana.org/assignments/ipv6-address-space/ipv6-address-space.xhtml) — IANA. Accessed 2026-11-27.
