---
title: Domain Intelligence
aliases:
  - Domain Name Intelligence
  - Domain Footprint Analysis
tags:
  - penetration-testing
  - reconnaissance
  - dns
  - osint
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reconnaissance Concepts
difficulty: beginner
---

# Domain Intelligence

> [!info]+ Key idea
>
> Domain intelligence answers who controls a domain, how it is configured, and what other names belong to the same owner. It combines registration data, name server data, DNS records, and historical evidence into an ownership map.

> [!warning]+ Authorization boundary
>
> Work with domains you own, targets named in a signed scope, or lab datasets. A domain that appears related to the target is a lead, not an in-scope asset. Ask the client before testing any discovered domain.

---

## 1. Fundamentals

A domain is a human readable name for a network resource. The domain name system, or DNS, translates that name into values such as an IP address. Domain intelligence is the study of the names an organization controls and the records that describe them. It answers four questions. Which domains does the client own? Which name servers serve those domains? Which records are published? How did the configuration change over time?

The word "intelligence" again means analysis, not just collection. A raw list of domains is data. A statement that a domain belongs to the client, is served by a specific name server, and was registered five years ago is intelligence. The tester builds that statement from several sources.

Domain intelligence matters because organizations rarely have a single clean domain. A company may own a primary domain, a country code domain, a short brand domain, a domain for a product, and several domains inherited from acquisitions. Some of these may point to live infrastructure. Others may be parked or forgotten. A tester who maps them all gives the client a realistic view of their public footprint.

The term "footprint" describes the full set of externally visible assets. A footprint map starts with domain names. It then adds subdomains, IP addresses, certificates, and services. [[Attack-Surface-Mapping]] continues the process.

Ownership is a careful concept. Registration data may show a registrant organization, but privacy rules often redact that field. A tester proves ownership through control, not through a name in a record. In an authorized engagement, the client supplies the in-scope list. The tester verifies that list through DNS and registration data. A domain that merely looks similar is not added to scope.

The main sources are registration records, DNS zone data, certificate logs, and public web content. [[WHOIS-and-Registration-Information]] covers registration. [[DNS-Reconnaissance]] covers zone data. [[Certificate-Transparency]] covers logs. This note explains how they fit together.

A beginner should learn one habit early. Record the source of every ownership claim. A domain found in a certificate log is certified to a name, not necessarily owned by the client today. A domain found in a job advert is mentioned, not proven. Only the scope document and control of the zone prove inclusion.

---

## 2. Core theory

Domain intelligence follows a chain of trust. The chain begins at the root of the DNS tree and ends at a record.

1. The root zone delegates top-level domains to registry operators.
2. A registry operates the zone for a suffix such as `.test` or `.com`.
3. A registrar sells registration services and collects registrant data.
4. The registrant configures name servers for the domain.
5. The name servers publish records in a zone.
6. Resolvers cache those records according to their time to live.

A tester can inspect each step. Registration data reveals the registrar and name servers. A query to a name server reveals the records. A certificate log reveals names that were certified. The chain explains why a single source is rarely enough.

The concept of a zone matters. A zone is a portion of the DNS namespace managed by one authority. A domain may have a parent zone and many delegated child zones. A subdomain such as `dev.example.test` may be delegated to a different name server. A tester who only queries the parent misses records in a delegated child. This is a common source of incomplete inventories.

Historical evidence adds a second dimension. Registration dates show when a domain was created. Certificate dates show when names were certified. Archive snapshots show what a site published in the past. A domain registered years before the main brand may indicate an acquisition. A name certified long before it appeared in DNS may indicate a service that was planned and later retired.

Naming conventions create patterns. Many organizations use short labels for environments, such as `dev`, `test`, and `staging`. Others use city names, product names, or employee names. A tester can infer candidate names from these patterns, but inference is a lead until DNS confirms it. [[Subdomain-Discovery]] explains enumeration methods.

```mermaid
flowchart TD
  A["Scope document"] --> B["Owned domain list"]
  B --> C["Registration data"]
  B --> D["Authoritative DNS"]
  B --> E["Certificate logs"]
  C --> F["Ownership leads"]
  D --> G["Record inventory"]
  E --> H["Name inventory"]
  F --> I["Correlated domain map"]
  G --> I
  H --> I
```

The diagram shows three evidence paths joining one map. The scope document anchors the work. Registration data, DNS, and certificates contribute independent evidence. The map is only as good as the scope list.

Confidence follows source independence. Registration data and DNS are independent because different operators publish them. Two subdomain lists from the same index are not independent. A tester records which sources agree on a name. A name seen in DNS and in a certificate log is strong. A name seen only in a guessed list is weak.

Change over time is a key analytical signal. A domain whose name servers changed recently may have migrated to a new provider. A domain with many certificate entries and few current records may be partly retired. A tester records dates beside each claim. A snapshot without a date has little value later.

---

## 3. Technical internals

A domain record has several standard fields. Understanding them prevents misinterpretation.

The registrar field names the company that manages the registration. The registrant field names the holder, often redacted. The name server field names the servers that serve the zone. The creation date records first registration. The updated date records the last change. The expiry date records when registration must be renewed. An expired domain that still resolves is a notable exposure because control may have changed.

Delegation uses `NS` records. A parent zone holds an `NS` record for a child zone and glue records with the child name server addresses. A tester reading only the parent sees the delegation but not the child records. A direct query to the child name server reveals them. This distinction is important during an authorized test.

DNS caching changes the observed answer. A resolver keeps a record for the stated time to live. A tester who changes a lab record may still see the old value from cache. Flushing a local cache or querying the authoritative server directly gives a fresh answer. Record which method was used.

Internationalized domain names use Unicode characters in display form and punycode in DNS form. A name beginning with `xn--` is a punycode label. A tester must record both forms when a brand uses non-Latin characters. A look-alike domain may use visually similar Unicode characters. That is a separate exposure worth reporting to the client.

Wildcard records match any single label that has no explicit record. A zone with a wildcard may return an address for every guessed subdomain. A tester detects a wildcard by querying a random name that is unlikely to exist. If the random name resolves, the results of a brute force enumeration need careful filtering.

Alias chains matter. A `CNAME` record points one name to another name. The resolution then continues from the target name. A tester follows the chain to the final address and records each hop. A chain that crosses into a third-party provider indicates hosting or content delivery rather than direct control.

```mermaid
flowchart TD
  A["Guessed name"] --> B{"Wildcard present?"}
  B -->|Yes| C["Random probe resolves"]
  B -->|No| D["Random probe fails"]
  C --> E["Filter enumeration results"]
  D --> F["Accept results with care"]
  E --> G["Verified name list"]
  F --> G
```

The diagram shows the wildcard check. A tester probes a random name before trusting enumeration results. Without that check, a wildcard turns every guess into a false positive.

Registration privacy changed the field landscape. Redaction hides names, organisations, and contact addresses in many public records. A tester should not treat a redacted field as missing data. It is a policy outcome. The registrar, dates, and name servers often remain visible.

---

## 4. Practical implementation

Use a domain you own for this workflow. The steps build a domain map without touching third-party systems.

1. Write the in-scope domain list from the authorization document.
2. Read registration data for each domain with `whois`.
3. Identify the name servers from the response.
4. Query the authoritative name server for `SOA`, `NS`, `A`, `AAAA`, `MX`, and `TXT` records.
5. Check for a wildcard with a random label.
6. Query a certificate log for names under the domain.
7. Merge the results into a table with source and date columns.

```bash
# Registration data for an owned domain.
whois lab.example.test

# Core records from the configured resolver.
dig lab.example.test SOA +noall +answer
dig lab.example.test NS +noall +answer
dig lab.example.test MX +noall +answer

# Wildcard probe using a random-looking label.
dig q7x9-random-probe.lab.example.test A +noall +answer
```

The first command reads the registration record. The next three read zone data. The last command tests for a wildcard. A random-looking label is used only on an owned domain. On any other domain, this would be an active query and requires permission.

Expected output includes an `SOA` record with the primary name server and the zone administrator mailbox, a list of `NS` records, mail records with preferences, and either an address or an `NXDOMAIN` status for the wildcard probe. Interpret each field. A low serial number in the `SOA` record suggests a zone that has changed recently, but serial numbers are not standardized across providers.

Common errors include a redacted registration record, a `REFUSED` response from a name server that restricts queries, and a wildcard that masks the random probe. If the random probe returns an address, mark the zone as wildcarded and filter results by comparing answers. A wildcard answer is often identical for every name.

Limitations include regional registration differences and privacy rules. Some registries publish more fields than others. Some registrars hide the name servers behind a managed service. A tester records the registry and the query date to explain gaps.

Defensive relevance is clear. An organization can audit its own domain portfolio, remove stale records, consolidate registrars, and enable registry lock where available. It can monitor for newly registered look-alike domains and alert on changes to its name server set. Those controls reduce the value of domain intelligence to an adversary.

---

## 5. Advanced practice

Enterprise domain intelligence is an inventory problem. The team maintains a canonical list of owned domains with a status for each one. Statuses include active, parked, retired, and acquisition pending. Each domain has an owner, a registrar, a name server set, and a renewal date. A tester compares that list with public data and reports gaps.

Registrar concentration is a risk indicator. If all domains sit with one registrar and one account, a single compromise affects the whole portfolio. A tester can note this as a resilience observation. Registry lock and multi-factor authentication on registrar accounts are common recommendations.

Look-alike domains require separate handling. A tester may find a domain that resembles the client brand but is not owned by the client. That is out of scope for technical testing. It is still useful intelligence. The tester refers it to the client through the agreed channel and does not probe it.

Historical analysis uses archives and certificate logs. A domain that hosted a public staging site years ago may still have certificates for those names. A tester records historical names separately from current names. A report must not imply that a historical name is live.

Automation supports breadth. A script can read a domain list, query registration data, resolve core records, and write a structured table. [[Reconnaissance-Automation]] describes the design. The script stores raw responses and applies rate limits. It flags domains whose name servers differ from the expected set.

Correlation joins domain data to other sources. A domain with mail records and a certificate for `mail` is likely an email service. A domain with a cloud name server and a storage style hostname may be a cloud asset. [[Cloud-Asset-Discovery]] follows that lead. A tester verifies before stating a conclusion.

Trade-offs involve time and noise. A full historical search across many sources is slow. A fast pass over registration and DNS data is quick but shallow. A tester agrees the depth with the client. The output is a map with confidence levels, not a claim of completeness.

> [!important]+ Ownership rule
>
> A domain is in scope only when the client names it in the authorization. Public evidence supports the map but never expands the scope.

---

## Guided lab exercise

The objective is to build a domain map for a domain you own. The only prerequisites are a registered test domain, access to its registrar account, and a resolver. Create a snapshot of the current zone before you start. Record all observations in a table with columns for name, type, value, source, and date.

Follow these steps. First, write the domain and its known subdomains in the table. Second, read the registration record and copy the registrar, name servers, and dates into separate rows. Third, query each name server for the `SOA` and `NS` records. Fourth, query `A`, `AAAA`, `MX`, and `TXT` records for every known name. Fifth, probe a random label to check for a wildcard. Sixth, query a certificate log for names under the domain and add any new names as unverified leads. Seventh, verify each lead with a DNS query and update its status.

Expected observations depend on your configuration. A zone with a wildcard returns an address for the random probe. A zone with no wildcard returns a negative answer. A certificate log may contain names that do not resolve. Those are historical leads. A name server that restricts queries may return a refusal. Record the refusal rather than repeating the request quickly.

Interpretation is the final step. For each name, state which sources agree. A name seen in DNS and in a certificate log has two independent sources. A name seen only in a guessed list stays a lead. Write a short paragraph that describes the map and names its gaps. Do not claim the map is complete.

Cleanup is simple because the work is read-only. Delete any temporary files that contain registrar credentials. Keep the observation table as evidence. Restore any zone setting you changed during the wildcard experiment. If you changed a TTL, restore the original value and note the change in the activity log.

This exercise teaches the core habit of domain intelligence. Every claim has a source. Every source has a date. Every gap is stated. A report built on those habits survives review.

## Comparison of evidence sources

| Source | Proves | Does not prove |
|---|---|---|
| Registration record | Registrar, dates, name servers | Current reachability or true registrant identity when redacted |
| Authoritative DNS | Current zone records for a served zone | Records in delegated child zones not queried |
| Certificate log | That a name was certified | That the name resolves today or is owned today |
| Search index | That a crawler saw content | That the content is current |
| Archive snapshot | Historical content | Present configuration |

Read each row as a boundary. A tester states both halves. A finding that crosses the boundary without evidence is a guess.

## Troubleshooting field guide

A registration query may return a thin response for a recently registered domain. Wait and repeat through the official RDAP service. A `SERVFAIL` on an `SOA` query may mean the name server is overloaded or restricting traffic. Query through a public resolver and note the difference. A wildcard probe that resolves to a parking address is a sign of a managed DNS service. Record the address and filter names that share it.

A delegated child zone may return an empty answer from the parent. Query the child name server directly. A certificate log may contain names with Unicode in punycode form. Decode them for readability but store the original string. A tester who cannot decode a label records it as-is and continues.

## Common mistakes

- Adding a similar-looking domain to scope without permission.
- Ignoring delegated child zones.
- Trusting a wildcard result as a real host.
- Treating a redacted registrant as missing ownership evidence.
- Reporting a historical name as a live service.

## Defensive perspective

Maintain an accurate domain inventory. Track registrar accounts, renewal dates, and name server sets. Enable multi-factor authentication and registry lock for critical domains. Remove stale DNS records when services retire. Monitor certificate logs for unexpected issuance and watch for look-alike registrations. Review delegated subzones so that no team operates an unknown zone outside central control.

## References

- [RFC 1035: Domain names, implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — RFC Editor. November 1987. Accessed 2026-11-26.
- [RFC 1034: Domain names, concepts and facilities](https://www.rfc-editor.org/rfc/rfc1034) — RFC Editor. November 1987. Accessed 2026-11-26.
- [RFC 7484: Registration Data Access Protocol (RDAP)](https://www.rfc-editor.org/rfc/rfc7484) — RFC Editor. March 2015. Accessed 2026-11-26.
- [RFC 3912: WHOIS protocol specification](https://www.rfc-editor.org/rfc/rfc3912) — RFC Editor. September 2004. Accessed 2026-11-26.
- [RFC 9162: Certificate Transparency Version 2.0](https://www.rfc-editor.org/rfc/rfc9162) — RFC Editor. December 2021. Accessed 2026-11-26.
- [BIND 9 Administrator Reference Manual, dig documentation](https://downloads.isc.org/isc/bind9/cur/9.20/doc/arm/html/tools.html) — Internet Systems Consortium. Current stable branch. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Final. Accessed 2026-11-26.
