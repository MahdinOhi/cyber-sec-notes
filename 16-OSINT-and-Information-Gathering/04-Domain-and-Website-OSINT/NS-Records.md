---
title: NS Records
aliases:
  - NS Record
  - Name Server Record
tags:
  - osint
  - dns
  - delegation
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# NS Records

> [!info]+ Key idea
>
> NS records delegate a zone to authoritative name servers. They reveal which service controls DNS for a domain, and they are the starting point for checking whether published delegation matches live answers.

This note explains name server records, glue, primary and secondary servers, and the limits of delegation data. Examples use owned or reserved domains.

## Fundamentals

### Definition

An NS record is a resource record that names an authoritative server for a zone. NS stands for name server. The record appears in two places. It appears in the parent zone to delegate a child zone. It also appears inside the child zone to list its own servers. Both copies should agree. A mismatch is a common configuration error and a useful investigative lead.

Authoritative means the server holds the zone data and can answer for it with authority. A recursive resolver holds cached copies and answers on behalf of clients. The distinction matters. Only an authoritative answer proves what the zone currently says.

### Primary and secondary servers

A zone normally has at least two authoritative servers. One is the primary, which holds the editable copy. Others are secondaries, which receive copies through a zone transfer. The transfer protocol is called AXFR for a full copy and IXFR for an incremental copy. Having several servers improves resilience. If one is unavailable, another can answer.

The names in NS records do not by themselves say which server is primary. The start of authority (SOA) record names the primary server. Compare the NS list with the SOA value to see the division. Modern operators sometimes hide this distinction, so treat it as a hint rather than a firm fact.

### Glue records

A glue record is an address record published for a name server inside its own zone. Consider a domain whose name servers are `ns1.example.com` and `ns2.example.com`. To find those servers, a resolver must ask the parent zone for their addresses. Without glue, the resolver would be trapped in a loop. It would need to reach `example.com` to find the address needed to reach `example.com`. Glue breaks the loop by placing the address in the parent zone.

Glue is a copy. It can become stale if an operator changes a server address without updating the parent. A stale glue record can make a domain unreachable even though the zone itself is correct. An investigator who compares registration data, glue, and live answers can spot this pattern.

> [!note]+ Terminology
>
> A lame delegation occurs when a server listed in NS records is not authoritative for the zone. A client asking that server receives a referral or an error instead of an answer.

## Technical Internals

### The delegation path

Resolution walks down the tree. At each level, a server returns a referral that names more specific servers. The referral contains NS records and, when needed, glue addresses. The resolver follows the referral until it reaches an authoritative server.

```mermaid
flowchart TD
  A["Client asks for a name"] --> B["Recursive resolver"]
  B --> C["Root server returns TLD referral"]
  C --> D["TLD server returns NS records"]
  D --> E{"Glue needed"}
  E -->|Yes| F["Address records included with referral"]
  E -->|No| G["Resolver resolves server name separately"]
  F --> H["Authoritative server answers"]
  G --> H
  H --> I["Answer cached for TTL seconds"]
```

The diagram shows why NS records matter. They are the signposts that guide a resolver to the correct server. If a signpost is wrong, resolution fails even when the final zone is correct. An investigator who wants to check current data should query the authoritative servers directly, using the NS list as the address book.

### NS records in a zone file

An NS line contains the owner name, TTL, class, type, and server host name. For the apex of a zone, the line might read `example.com. 3600 IN NS ns1.example.com.`. The server name ends with a dot to make it absolute. For a delegated subzone, the NS records appear in the parent zone with the subzone as the owner name.

The TTL on NS records influences how long a resolver keeps the delegation. A long TTL can delay a change of DNS provider. An operator planning a migration often lowers the TTL in advance. An investigator who sees an unusually low NS TTL may infer that a change is planned. That is an assessment, not a fact, unless the operator confirms it.

### Zone transfers

Secondaries copy zone data with AXFR or IXFR. AXFR transfers the full zone. IXFR transfers only the changes since a serial number. Zone transfers use TCP and are a normal replication mechanism. An authoritative server should allow transfers only to known secondaries. An open transfer can expose the full list of records in a zone, including internal names that are not guessed easily.

Testing a zone transfer against a third party is intrusive and out of scope. On a domain you own, a controlled test from your own machine is a useful self-audit. Keep it inside the lab. Module 5 and Module 9 cover transfer tools and their limits.

### Parent and child consistency

The parent zone lists servers for the child. The child zone lists its own servers. These two sets should match. A difference can mean a recent change that has not propagated. It can also mean a mistake. When the sets disagree, record both with timestamps and query each listed server. A stale parent entry may still receive queries from resolvers that cached it.

## Verification and Analysis

### Check the authoritative set

Start with a recursive NS query. Then ask each listed server directly with a non-recursive query. A server that answers with the zone data is authoritative. A server that refuses or returns a referral is not. Record the result per server. This is a small, read-only check and is safe on owned or authorised domains.

Compare the NS set with the registration record. Registration data usually lists the same servers. Agreement across the two sources raises confidence. A difference may reflect a change in DNS hosting where the registrar record was not updated. Both values can be true at different times.

### Check glue

For each name server inside the zone, query its address record from the parent referral and from the authoritative zone. If the two addresses differ, the glue is stale. Record both and note the TTL. A stale glue record is a concrete finding, because it can break resolution. It does not prove that a site is down. Other servers may still answer.

### DNSSEC relationship

When DNSSEC is enabled, the parent publishes a delegation signer (DS) record that links the child zone to the parent's trust chain. The child publishes DNSKEY records. The NS records alone do not show whether DNSSEC is active. Check the parent for a DS record. More detail appears in [[DNSSEC-OSINT]].

### Common false leads

- An NS host name may belong to a provider rather than the domain owner.
- A list of four servers does not mean four physical machines. Anycast can share one address.
- A cached delegation may show servers that were recently removed.
- A server that is down at one moment is not necessarily misconfigured.
- A wildcard does not apply to NS records at the zone apex.

> [!warning]+ Boundary
>
> Do not attempt zone transfers against domains you do not own or administer. Do not probe third-party name servers beyond ordinary read-only queries. Keep all transfer tests inside an owned lab.

## Practical Implementation

### Query the NS set

```bash
dig +short NS example.com
```

Expected output is one host name per line. An empty result means no NS answer was received. That is unusual for a registered domain and may indicate a query error. Remove `+short` to see TTL and status.

### Find the authoritative servers

```bash
dig +nssearch example.com
```

The `+nssearch` option queries each server in the delegation and reports whether it is authoritative. Expected output lists each server with a status such as `NOERROR` and a serial number. A server that returns `REFUSED` is not serving that zone. Use this only on owned or authorised domains if you want to keep traffic minimal.

### Query one server directly

```bash
dig @ns1.example.com example.com SOA +norecurse
```

The `@` form selects a server. `+norecurse` asks it to answer only from its own data. A successful answer confirms authority. Expected output includes the SOA record with the primary server name and serial number. A `REFUSED` status means that server does not serve the zone.

### Python check

Install `dnspython` in a virtual environment with `python -m pip install dnspython`.

```python
import dns.resolver

answer = dns.resolver.resolve("example.com", "NS")
for server in answer:
    print(str(server))
```

The script prints each name server from the answer. Expected output is one host name per line. A `NoAnswer` exception means no NS record was returned. Code in this note is `NOT_TESTED`; treat the described output as illustrative.

## Advanced Topics

### DNS hosting patterns

Many domains use a managed DNS provider. The NS host names then point to that provider. The domain owner edits records through a web interface, while the provider operates the servers. This explains why NS records rarely reveal the owner's own infrastructure. It also explains why a provider outage can affect many unrelated domains at once.

Some organisations run their own authoritative servers. The NS names then sit inside their own domain and require glue. A self-hosted setup is more visible in passive data. It is also more fragile if glue is not maintained. Neither model is inherently better. Describe what the records show.

### Root servers and anycast

The root zone is served by a small set of root server operators. Most use anycast, so the same address is announced from many locations. A query reaches a nearby instance. The root servers return referrals, not final answers for ordinary domains. An investigator who sees a root server address in a trace has found the start of the path, not the host of the site.

### Split-horizon views

Some operators give different answers to internal and external clients. The public NS set may differ from the internal one. An outside investigator cannot see the internal view. Do not try to obtain it without authorisation. State in the report that only the public view was examined.

### Enterprise self-audit

An organisation can compare its NS set across the parent zone, the child zone, and the registration record. All three should agree. Check glue addresses and confirm that every listed server answers authoritatively. Look for servers that were retired but remain listed. Keep the audit private because delegation data maps the DNS architecture.

### Investigator OPSEC

Direct queries to authoritative servers reveal the researcher's address in the server logs. For sensitive work, prefer passive sources such as public DNS archives. Use a dedicated research environment and keep it separate from personal browsing. More guidance is in `10-Reporting-and-Operational-Security/`.

## Detailed Glue Analysis

Glue deserves closer attention because it is a common source of real outages. When a child zone uses its own domain for name server host names, the parent must carry address records for those hosts. Those records are copies of the values in the child zone. They are updated only when the registrar or operator sends a change to the registry. A change made only inside the child zone will not update the parent copy. Resolvers that still have the old referral will follow the old address.

To check glue, ask the parent server for the NS records of the child and request additional records in the answer. Then ask the authoritative server for the same host name. Compare the addresses. If they differ, check the TTL on both answers. A recent change with a long TTL can leave old glue in circulation for a long time. Record the exact addresses and the time of each query.

Glue is not required when the name server host name sits in a different zone. In that case the resolver can look up the address normally. An investigator should not describe the absence of glue as an error without checking where the server names live. A domain using a managed DNS provider will often have no glue at all, and that is entirely normal.

A related mistake is assuming that every name server host name must resolve to an address inside the same prefix. Providers use many prefixes and anycast addresses. A server name that resolves to an address in another network can still be correct.

## Zone Transfers and Serial Numbers

The SOA record contains a serial number. Secondaries compare this number with their own copy. If the parent number is higher, they request an incremental transfer. If the difference is too large or the secondary has no copy, they request a full transfer. The serial number is therefore a change indicator. It does not carry a date. An operator may use a date-like format such as `2026112701`, but that is a convention, not a standard.

On a domain you own, you can check that a secondary has the same serial as the primary. Ask each authoritative server for the SOA record and compare. A mismatch means replication is behind. This is a legitimate administrative check. Keep the results private.

Unauthorised transfers are different. A full zone transfer reveals every record in the zone, including names that are not linked from public pages. For a third party, attempting one is intrusive and outside the scope of this vault. Use passive sources instead. Certificate logs and public search results reveal many names without touching the zone server.

## Additional Command Guidance

`dig +trace example.com` shows the referral chain from the root. It is useful for learning how delegation works. Each referral line shows the server that answered. The final lines show the authoritative answer. Because `+trace` sends multiple queries, use it sparingly on domains you do not own.

`dig +nssearch example.com` is a compact way to test every listed server. It reports the serial number for each authoritative answer. A server that returns `SERVFAIL` or `REFUSED` should be noted. A single failed query does not prove a persistent problem. Repeat once after a short delay before recording a finding.

`host -t NS example.com` gives a short answer suitable for a quick check. It does not show authority flags. Use `dig` when the evidence will be cited in a report.

## Cross-Source Evidence Table

| Source | What it shows | Typical limit |
|---|---|---|
| Recursive NS query | The delegation most users get | May be cached |
| Direct non-recursive query | The zone's current answer | Only for servers that answer |
| Registration record | The delegated servers on file | May lag a hosting change |
| Parent glue | Copies of in-zone server addresses | May be stale |
| Passive DNS | Earlier server sets | Coverage varies |

Fill one row per source in the lab report. Add a column for query time and a column for the answer. Mark agreement between rows. If the registration record and the live NS set differ, state both rather than choosing one. This table turns a collection of commands into evidence that a reader can check.

## Historical Background and Edge Cases

DNS delegation was designed when the internet was small and static. The original documents assumed stable servers and manual zone edits. Modern DNS adds dynamic updates, anycast, and automated providers, but the delegation model has not changed. That continuity is why an old RFC still explains a current lookup.

One edge case is a zone with a single name server. It works until that server fails. An investigator can report the single server as an observation and note the reduced redundancy as an assessment. Another edge case is a delegation to a CNAME. The rules discourage this, because it adds a lookup step and can break glue. If it appears, record it as an unusual configuration rather than as proof of an attack.

A third edge case involves internationalised names. The DNS stores them in an encoded form. A name server host name with non-Latin characters may display differently across tools. Normalise the name before comparing sets. A visual mismatch may not be a real mismatch.

## Worked Scenario

A student audits a domain they own. A recursive NS query returns two servers. A direct query to each server with `+norecurse` returns authoritative SOA answers. The registration record lists the same two servers. A passive DNS record shows a third server two months earlier. The student writes three findings: the current set is two servers, both answer authoritatively, and an older set included a third server. The report does not claim to know why the third server was removed. Limitations state that no transfer test was performed and no internal view was examined.

## Limitations and Common Mistakes

- NS records show delegation, not ownership of the servers.
- Parent and child sets can differ during a change.
- Glue is a copy and can be stale.
- A listed server may not be authoritative.
- Anycast means one address can represent many locations.
- The SOA record, not NS, names the primary server.
- Zone transfer tests belong only in an owned lab.

## Related Notes

- [[DNS-Records-Overview]] places NS in the full record set.
- [[SOA-Records]] explains the serial number and primary server.
- [[DNSSEC-OSINT]] explains DS and DNSKEY records in delegation.
- [[Domain-Registration]] shows name servers in registration data.
- [[DNS-Record-Analysis-Lab]] checks delegation in practice.

## References

- [RFC 1034 — Domain names: concepts and facilities](https://www.rfc-editor.org/rfc/rfc1034) — IETF, 1987. Accessed 2026-11-27.
- [RFC 1035 — Domain names: implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-27.
- [RFC 5936 — DNS zone transfer protocol](https://www.rfc-editor.org/rfc/rfc5936) — IETF, 2010. Accessed 2026-11-27.
- [RFC 8499 — DNS terminology](https://www.rfc-editor.org/rfc/rfc8499) — IETF, 2019. Accessed 2026-11-27.
- [IANA root servers](https://www.iana.org/domains/root/servers) — IANA. Accessed 2026-11-27.
- [ISC BIND 9 documentation hub](https://www.isc.org/bind/) — Internet Systems Consortium. Accessed 2026-11-27.
