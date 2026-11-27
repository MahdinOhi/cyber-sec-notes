---
title: dig Command
aliases:
  - Domain Information Groper
  - DNS Lookup with dig
tags:
  - osint
  - tool
  - dns
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# dig Command

> [!info]+ Key idea
>
> The `dig` command sends DNS queries and prints the full response, including the answer, authority and additional sections. An analyst uses it to inspect record types, follow delegation and check DNSSEC. Every displayed answer reflects the resolver and time of the query.

DNS is the directory system that maps names to addresses and other data. The `dig` tool, part of the BIND software suite maintained by the Internet Systems Consortium, is the standard command-line way to inspect DNS responses. Unlike simpler tools, `dig` shows the structure of the answer: the question, the answer records, the authority records and the additional records. This detail makes it essential for the domain work in [[DNS-Records-Overview]], [[A-Records]], [[MX-Records]] and [[DNSSEC-OSINT]].

## 1. Fundamentals: definition, purpose and importance

`dig` stands for Domain Information Groper. It performs a DNS lookup and prints a human-readable response. By default it queries a recursive resolver configured on the local system, such as the resolver listed in `/etc/resolv.conf` on Linux. The user can override that with the `@` symbol followed by a server address.

The purpose of the tool is inspection. A web browser only needs an address, but an analyst needs to know which name server answered, what the time to live value is, whether the answer was cached and whether DNSSEC validation succeeded. `dig` exposes those details.

Why does this matter in OSINT? DNS records reveal infrastructure. Address records show where a service points. Mail exchange records show the email provider. Name server records show who controls the zone. Text records may contain verification tokens for third-party services. Changes in these records over time can reveal a migration. See [[Historical-DNS]] for the time dimension.

Terminology. A resolver is a server that answers queries on behalf of clients. A recursive resolver follows the delegation chain until it finds an answer. An authoritative name server holds the actual zone data. A time to live, or TTL, is the number of seconds a response may be cached. The answer section contains records that directly answer the question. The authority section names the servers authoritative for the zone. The additional section holds extra records, such as addresses of those servers.

A basic query looks like this:

```bash
dig example.test A
```

The output includes a status line, a question section and an answer section. Common errors include `NXDOMAIN`, which means the name does not exist, and `SERVFAIL`, which means the resolver could not obtain an answer.

## 2. Technical internals: query flags and response sections

A `dig` invocation has three parts: options, the query name and the query type. Options start with a plus sign or a single dash. The query type names the record type, such as A, AAAA, MX, TXT, NS, CNAME, SOA or PTR. If the type is omitted, `dig` asks for A records.

The most used options follow. `+short` prints only the answer values, which is useful in scripts. `@server` selects the resolver. `+trace` walks the delegation chain from the root servers to the authoritative servers. `+dnssec` requests DNSSEC records and sets the DO bit. `+norecurse` sends the query without the recursion bit, which is useful when asking an authoritative server directly. `-x` performs a reverse lookup by building an in-addr.arpa or ip6.arpa name. `+time=2` and `+tries=1` bound the wait for automation.

The response has a fixed structure. The header shows the opcode, status and flags. The status `NOERROR` means the query succeeded, even when the answer is empty. Flags such as `qr`, `rd`, `ra` and `ad` describe the message: query response, recursion desired, recursion available and authenticated data. The `ad` flag matters for DNSSEC; see [[DNSSEC-OSINT]]. The question section repeats the query. The answer section holds the records. The authority section names name servers. The additional section holds addresses of those servers.

Reverse queries use a special domain. For IPv4, the name is built by reversing the address octets and appending `in-addr.arpa`. For IPv6, the name uses nibbles and `ip6.arpa`. The `-x` option does this automatically. The resulting PTR records are covered in [[Reverse-DNS-OSINT]].

The following flowchart shows how `dig` chooses between a cached answer and a full delegation walk.

```mermaid
flowchart TD
  A["dig query"] --> B{"Trace option set"}
  B -->|Yes| C["Query root servers"]
  C --> D["Query TLD servers"]
  D --> E["Query authoritative servers"]
  B -->|No| F["Query selected resolver"]
  F --> G{"Answer cached"}
  G -->|Yes| H["Return cached answer"]
  G -->|No| I["Resolver performs recursion"]
  I --> J["Return answer with TTL"]
```

The diagram explains why two `dig` commands for the same name can return different TTL values. A cached answer has a lower remaining TTL.

## 3. Verification and analysis: reliability and false positives

A DNS answer is a current view from a particular resolver. It is not a universal fact. Different resolvers can return different answers because of caching, geographic routing, split-horizon DNS or local policy. An analyst should record which resolver was used.

Common false positives follow. A CNAME may point to a content delivery network hostname, so the address record belongs to the provider rather than the site owner. A wildcard record may answer for names that were never configured. An empty answer with `NOERROR` means the name exists but has no records of the requested type. An `NXDOMAIN` answer may result from a typo, not from a deleted service. A low TTL may indicate recent changes or simply a short policy.

Corroboration improves interpretation. Compare the authoritative answer with the answer from a public resolver. Compare address records with [[IP-Ownership]] data to learn who holds the address space. Compare name servers with registration data from [[WHOIS]] and [[RDAP]]. Compare text records with public documentation from the service mentioned in the record. Compare historical answers from [[Historical-DNS]] to see when a value changed.

Confidence labels matter. Observed fact: a resolver returned a specific record at a stated time. Source claim: the zone administrator published that record. Corroborated finding: two independent resolvers agree. Analytical assessment: the service probably moved to a new provider. Unverified assumption: the new address belongs to the same organization. Avoid the last one.

Ethical boundaries are clear. Querying public DNS records is acceptable. Enumerating large numbers of names to discover hidden services is a different activity and may be outside scope. Do not use DNS data to locate private individuals or to map home networks. Respect the operator's published policies and keep query rates low.

## 4. Practical implementation: commands and code

Examples use an owned or authorized domain. All output shown is illustrative and was not captured in this environment. Commands are `NOT_TESTED`.

Query a single record type:

```bash
dig example.test MX +short
```

The `+short` flag prints only the answer values. Expected output is one mail exchange entry per line with preference and host name. Common errors include an empty answer and a temporary failure.

Query a specific resolver and request DNSSEC:

```bash
dig @1.1.1.1 example.test A +dnssec +multiline
```

The `@` symbol selects the resolver. `+dnssec` requests signatures and sets the DO bit. `+multiline` formats records for reading. Expected output includes RRSIG records if the zone is signed.

Trace delegation from the root:

```bash
dig +trace example.test NS
```

Expected output lists root servers, top-level domain servers and authoritative servers in sequence. Common errors include a firewall blocking some queries and a truncated trace. Use `+trace` sparingly because it sends many requests.

Reverse lookup:

```bash
dig -x 203.0.113.10 +short
```

The address `203.0.113.10` is from the documentation range RFC 5737, so the example is safe. Expected output is a PTR name or an empty answer.

A Python script can parse a saved `dig +short` answer list. It performs no network access.

```python
from pathlib import Path

lines = [
    line.strip() for line in Path("dig-short.txt").read_text(encoding="utf-8").splitlines()
    if line.strip()
]
values = []
for line in lines:
    parts = line.split()
    values.append(parts[-1].rstrip("."))

for value in sorted(set(values)):
    print(value)
```

The objective is to normalize answers for comparison. `rstrip(".")` removes the trailing dot that DNS uses to mark the root. `set` removes duplicates. Expected output is one normalized value per line. Common errors include quoted TXT records and lines containing TTL values. The limit is that this handles simple answers only; full DNS parsing needs a dedicated library.

For structured automation in a lab, the `dnspython` library is the standard choice. Install it in a virtual environment and query only authorized zones.

## 5. Advanced: automation, OPSEC and enterprise self-audit

Automation should record the resolver, query type, timestamp and raw response. Compare current answers with a baseline to detect changes. Use `+time` and `+tries` to bound each query. Keep the query rate low and avoid walking large name spaces.

Multi-source workflows combine DNS with registration, certificates and archives. A new address record that matches a new certificate issuer may indicate a provider migration. A name server change that coincides with a registration update may indicate a transfer. These are assessments that require corroboration.

Operational security is straightforward. DNS queries go to the selected resolver. If the analyst queries an authoritative server directly, the operator may log the request. Use a research network where policy allows. Do not use personal accounts or credentials.

Enterprise self-audit uses `dig` to check the organization's own zones. Verify that address records point to intended services, that mail exchange records match the email provider, that stale records are removed, and that DNSSEC signatures validate. A common error is leaving a development record in the production zone.

Common mistakes and misconceptions. `NOERROR` does not mean a record exists. A short TTL does not prove instability. An address record does not prove ownership of the address block. A CNAME target does not prove that the target hostname belongs to the same organization. Record these limits.

## 6. Historical background and evolution

`dig` was created as part of BIND, the Berkeley Internet Name Domain software that implemented the early DNS. Before `dig`, analysts used tools such as `nslookup`, which had an interactive interface and less predictable output. `dig` offered script-friendly output and exposed the full response structure. It became the default choice for DNS debugging and later for OSINT work. The related tool `host` provides an even simpler view; see [[nslookup-and-host]].

## 7. Components and responsibilities

| Response part | Content | Analyst value |
|---|---|---|
| Header | Status and flags | Shows recursion and validation state |
| Question | Queried name and type | Confirms what was asked |
| Answer | Matching records | Primary evidence |
| Authority | Name servers for the zone | Shows delegation |
| Additional | Addresses of named servers | Shows infrastructure |

The table helps a reader parse output systematically instead of scanning for familiar lines.

## 8. Worked scenario

An analyst checks an owned domain. A recursive resolver returns two address records with a TTL of 300 seconds. A query to the authoritative server returns the same two records with a TTL of 3600. The analyst records both observations and explains the difference by caching. A mail exchange query points to the organization's email provider. The report lists each record type separately with the resolver address and timestamp. No hidden names are enumerated.

## Supplementary discussion

### Choosing a resolver deliberately

The resolver shapes the answer. A local resolver may cache for a long time. A public resolver may apply filtering. An authoritative server returns the zone data but not a cached view. Record which one was used for every query.

When investigating a change, query both a recursive resolver and the authoritative server. A difference in TTL shows caching. A difference in values may show a recent update that has not propagated.

### Response flags worth reading

| Flag or status | Meaning | Analyst note |
|---|---|---|
| NOERROR | Query processed | Does not imply a record exists |
| NXDOMAIN | Name does not exist | May reflect a typo |
| SERVFAIL | Resolver failed | Retry before concluding |
| rd | Recursion desired | Set by client by default |
| ra | Recursion available | Resolver supports recursion |
| ad | Authenticated data | DNSSEC validation succeeded |

### A longer worked case

An analyst checks an owned domain. A query to the local resolver returns two address records with a TTL of 180 seconds. A query to the authoritative server returns the same two records with a TTL of 3600. A third query through a public resolver returns one of the addresses only.

The analyst records three observations with resolver addresses and timestamps. The TTL difference is explained by caching. The missing address at the public resolver is recorded as a conflict with no conclusion. A later query shows both addresses, so the earlier result was likely a transient state. The final report lists the evidence in order and marks the current state as two addresses.

### Defensive perspective

Operators should monitor their zones from several resolvers. A record that appears authoritative but not through public resolvers may signal a propagation problem. Check that TTL values match the intended change policy and that DNSSEC signatures are current.

Analysts should not treat a DNS answer as a stable identity. Records change, caches lag and providers use geographic routing. Every finding carries a time and a source.

## Glossary
- Resolver: A server that answers queries on behalf of clients.
- Authoritative server: A name server that holds the actual zone data.
- Time to live: The number of seconds a response may be cached.
- Answer section: The part of a response that holds matching records.
- Authority section: The part that names servers authoritative for the zone.
- Recursion: The process of following delegation until an answer is found.
- Reverse lookup: A query that asks for a name given an address.
- Trace: A mode that walks delegation from the root servers.

## Review questions
1. Does NOERROR guarantee a record exists?

   Answer: No. An empty answer with NOERROR is common.
2. Why record the resolver address?

   Answer: Different resolvers can return different answers because of caching and policy.
3. What does the ad flag indicate?

   Answer: DNSSEC validation produced authenticated data.

## References

- [RFC 1035 — Domain names — implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF. Accessed 2026-11-27.
- [RFC 1034 — Domain names — concepts and facilities](https://www.rfc-editor.org/rfc/rfc1034) — IETF. Accessed 2026-11-27.
- [ISC BIND 9 — dig manual](https://bind9.readthedocs.io/en/latest/manpages.html) — Internet Systems Consortium. Accessed 2026-11-27.
- [RFC 5737 — IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. Accessed 2026-11-27.
- [RFC 4034 — Resource Records for the DNS Security Extensions](https://www.rfc-editor.org/rfc/rfc4034) — IETF. Accessed 2026-11-27.
- [dnspython documentation](https://www.dnspython.org/docs/) — dnspython project. Accessed 2026-11-27.
- [ICANN — DNS explained](https://www.icann.org/en/system/files/files/dns-explained-25sep15-en.pdf) — ICANN. Accessed 2026-11-27.
