---
title: Passive vs Active Reconnaissance
aliases:
  - Passive Reconnaissance
  - Active Reconnaissance
tags:
  - penetration-testing
  - reconnaissance
  - osint
  - methodology
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reconnaissance Concepts
difficulty: beginner
---

# Passive vs Active Reconnaissance

> [!info]+ Key idea
>
> Passive reconnaissance reads data that others have already published and sends no traffic to the target. Active reconnaissance interacts with the target and generates observable logs. The choice affects authorization, noise, and evidence quality.

> [!warning]+ Authorization boundary
>
> Passive work uses owned assets, authorized targets, or public lab datasets. Active work requires written permission that explicitly covers the systems and the traffic volume. A public web page is not permission to scan the server that hosts it.

---

## 1. Fundamentals

Passive reconnaissance means collecting information without sending a packet to a system that the client operates. The tester reads a public record, a search engine index, a certificate log, or a cached page. The target does not observe the test. The source observes it instead. A query to a public DNS resolver is a common example. The resolver sees the request. The authoritative name server for the target usually does not, because the answer comes from cache.

Active reconnaissance means sending traffic to the target or to systems that the target operates. A port scan, an HTTP request, a zone transfer attempt, and a traceroute are active actions. The target can observe these actions in logs. Active reconnaissance produces fresher and more precise data, but it also creates noise and carries legal risk.

The two modes are not a strict binary. There is a continuum. Reading a cached DNS answer is passive with respect to the target. Querying the authoritative name server directly is active. Fetching a public web page with `curl` sends traffic to the server, so it is active, even though the page is public. A tester classifies an action by asking one question: does this action create a log entry on a system in scope? If the answer is yes, treat it as active.

Passive collection is usually performed first. It is cheap, quiet, and broad. It produces a list of names, records, and leads. Active collection then verifies and extends that list. This order reduces the number of packets sent to the target and keeps the test inside the agreed scope.

The importance of the distinction is practical. A rules of engagement document may allow passive OSINT during a preparation window but restrict active scans to a test window. A tester who mixes the two without tracking them can violate the agreement. Recording the mode for every collection step is a simple control.

Examples make the idea concrete. A tester reads a company's public job advert to learn which firewall product it uses. That is passive. The tester then sends a crafted TLS request to a login page to identify the same product from a header. That is active. Both produce a technology fact, but only one touches the system.

---

## 2. Core theory

The choice between modes depends on five factors.

1. Authorization. What does the written permission allow?
2. Freshness. How current must the data be?
3. Precision. Does the tester need a confirmed answer or only a lead?
4. Noise. How much traffic will the action generate?
5. Risk. Can the action disrupt a service?

Passive data may be stale. A search engine index can lag behind a site change by days or weeks. A certificate log is append-only and current, but it records issuance rather than current reachability. Active data is current at the moment of the request. A tester who needs a precise answer uses active verification.

The intelligence cycle applies to both modes. Requirements define the question. Collection gathers data. Processing normalizes it. Analysis interprets it. Dissemination records it. Feedback creates new requirements. The mode changes only the collection step.

MITRE ATT&CK separates the two ideas into different techniques. Searching public sources and gathering organization information sit under reconnaissance techniques that do not require direct interaction. Active scanning is a separate technique that sends traffic to target systems. A defender can use that separation to design detections. Passive collection is hard to detect because the defender sees nothing. Active collection leaves logs.

```mermaid
flowchart TD
  A["Collection requirement"] --> B{"Does the action touch the target?"}
  B -->|No| C["Passive source"]
  B -->|Yes| D["Active source"]
  C --> E["Low noise"]
  C --> F["Possible staleness"]
  D --> G["High freshness"]
  D --> H["Visible in logs"]
  E --> I["Evidence store"]
  F --> I
  G --> I
  H --> I
```

The diagram shows the decision point. Every collection requirement passes through the same question. The two branches produce different trade-offs, yet both feed the same evidence store. A mature workflow records the branch in the store.

Passive sources fall into groups. Registration data comes from registries and registrars. DNS data comes from public resolvers and zone files. Certificate data comes from transparent logs. Web data comes from search engine indexes and archives. Organization data comes from public filings, job adverts, and social platforms. Code data comes from public repositories. [[Open-Source-Intelligence]] surveys these groups.

Active sources include DNS queries to authoritative servers, HTTP requests, TLS handshakes, and port scans. A tester keeps active volume low and avoids tests that can crash a service. Denial of service is outside the allowed activity in most engagements. The rules of engagement document states the limit.

Data confidence differs by mode. A passive lead may be correct but outdated. An active answer is current but may be affected by load balancers, proxies, or filters. A tester reads both with care. A load balancer may return a different header on each request. A firewall may answer a scan with a reset even when a service is open.

---

## 3. Technical internals

To see why the modes differ, a tester needs to understand where a request is answered.

DNS resolution shows the boundary clearly. A recursive resolver receives a query from a client. If the answer is in its cache, the resolver replies immediately. No packet reaches the authoritative name server. If the cache has expired, the resolver queries the root, then the top-level domain servers, then the authoritative server. The authoritative server logs the query. A `dig` query with a low time to live value is more likely to trigger an authoritative lookup. A query to a public resolver such as the one used in a lab is passive toward the target unless the cache is cold.

HTTP adds another layer. A request to a origin server creates an access log entry with an IP address, a timestamp, a path, and a user agent. A request served by a content delivery network creates a log at the edge instead. The origin operator may never see it. A tester cannot assume that a public page is invisible to the target, nor that it is fully visible.

Certificate Transparency logs are append-only Merkle trees. A certificate authority submits a precertificate, the log returns a signed receipt, and the certificate is published. Querying a log does not contact the certificate holder. The log operator sees the query. A subdomain discovered there may have been issued years ago and may no longer resolve.

WHOIS and RDAP operate through registry servers. A query goes to a server operated by a registry or a registrar, not to the target organization. The response may contain redacted contact fields. The registration date and the name servers remain useful leads. [[WHOIS-and-Registration-Information]] covers the fields.

Search engines build an index by crawling. A result tells the tester that a crawler saw a page at some time. It does not tell the tester that the page exists now. Cached copies can preserve deleted content. That is useful for history and dangerous for accuracy.

```mermaid
flowchart TD
  A["Tester query"] --> B["Public resolver cache"]
  B -->|Cache hit| C["Answer from cache"]
  B -->|Cache miss| D["Authoritative server"]
  D --> E["Answer and log entry"]
  C --> F["Target sees nothing"]
  E --> G["Target can observe query"]
```

The diagram shows a DNS cache hit and a cache miss. The same tool produces a passive or an active action depending on the cache state. This is why a tester records the resolver used and the observed time to live.

Rate limiting shapes active work. Many services cap requests per second. A tester who exceeds the cap receives errors and may be blocked. A block is itself observable and may trigger an alert. Conservative pacing is both polite and safer.

Privacy rules shape passive work. Registration data is redacted. Some search engines restrict automated queries. Some code platforms require authentication for bulk access. A tester uses official application programming interfaces where available and follows the terms. A tester never uses stolen credentials to read private data.

---

## 4. Practical implementation

Use an owned domain and a lab web host for this workflow. The commands below are read-only. They still create entries at a resolver or a web server, so keep them inside the authorized boundary.

1. Start with a passive query. Read a public record through a resolver. Record the answer and the time to live.
2. Add a second passive source. Query a certificate log for the owned domain. Record any names you find.
3. Move to active verification. Query the authoritative name server for one name. Record that this step is active.
4. Fetch a public page from the owned host and read its headers. Record the request time.
5. Compare the sources. Mark each item as confirmed, contradicted, or unverified.

```bash
# Passive toward the target when the answer is cached.
dig lab.example.test A +noall +answer

# Active verification against the authoritative server.
dig @ns1.example.test lab.example.test A +noall +answer

# Active HTTP request to an owned host.
curl -sS -I https://lab.example.test
```

The first command asks a configured resolver. The second command asks the name server directly and is active. The third command sends a request to the owned host. Each command is harmless on a domain the tester controls. On a third-party domain, the second and third commands require permission.

Expected output is an answer section with record fields, or a status such as `NXDOMAIN`. The `curl` command returns a status line and headers. Interpretation depends on the source tier. An authoritative answer is strong evidence. A cached answer is strong evidence about the resolver's view, not necessarily about the current zone.

Common errors include a timeout when the authoritative server is unreachable, a `REFUSED` status when the server denies the query, and a connection error when the web host blocks the request. Record the error rather than retrying rapidly. Repeated failures waste time and create alerts.

Limitations deserve emphasis. Passive work cannot find an unindexed internal host. Active work cannot reveal a host that is offline during the test. A tester states both limits in the report. Coverage is never complete.

Defensive relevance is direct. An organization can assume that passive collection has already happened before an attack. Reducing public data lowers the quality of that collection. An organization can also monitor its authoritative DNS logs and web access logs for unusual query patterns. A burst of random subdomain queries is a common sign of enumeration. [[Service-and-Infrastructure-Discovery-Recon]] continues this topic.

---

## 5. Advanced practice

Enterprise engagements separate passive and active phases in the schedule. Passive collection happens during preparation, often before the test window. Active collection happens inside the window, with a named contact available. The activity log records which mode was used for each step. That log is evidence of compliance with the rules.

Tool selection follows the mode. Passive tools include certificate log clients, search operators, archive readers, and public record lookups. Active tools include DNS query tools, `curl`, and port scanners. [[amass-and-subfinder]] and [[theHarvester-and-crt.sh]] show how tools can mix modes. A tester reads the tool documentation and knows which data source each module contacts.

Correlation across modes is powerful. A passive source suggests a name. An active query confirms that it resolves. A header read confirms the technology. Each step raises confidence. A mismatch, such as a certificate for a name that returns `NXDOMAIN`, is a finding in its own right. It may indicate a retired service or a typo.

Operational security differs by mode. Passive queries still identify the tester to the source. Use assessment accounts and respect rate limits. Active queries identify the tester to the target. Use the source IP range agreed with the client where possible. Never hide activity from a client's monitoring without written permission. A purple team exercise may agree to announce the test.

Advanced detection engineering uses both modes. A defender can run the same passive collection against their own domain and alert on changes. They can also watch authoritative DNS logs for high-entropy subdomain queries. A high query rate from one source is a signal. A single query is not. Tuning avoids false positives from legitimate monitoring services.

Trade-offs guide the final plan. If the engagement is black box and the client wants a realistic view, passive work dominates early. If the goal is maximum coverage in a short window, active verification starts sooner. The tester agrees the approach with the client before starting. [[Attack-Surface-Mapping]] explains how the collected data becomes a map.

> [!important]+ Mode label
>
> Write the mode beside every collection step in the working notes. A reviewer can then confirm that active actions stayed inside the authorized window.

---

## Decision matrix

The following comparison helps a tester choose a mode for each requirement. The rows describe typical behaviour, not absolute rules. A specific rules of engagement document always overrides the general guidance.

| Dimension | Passive mode | Active mode |
|---|---|---|
| Traffic to target | None | Direct requests |
| Visible target logs | None | Access logs, DNS logs, firewall logs |
| Data freshness | Can lag by days or weeks | Current at request time |
| Coverage | Public data only | Reachable services only |
| Legal exposure | Lower, still subject to terms | Requires explicit permission |
| Noise | Very low | Proportional to request rate |
| Typical tools | Log clients, archives, public resolvers | `dig`, `curl`, port scanners |
| Best use | Building the first inventory | Verifying and extending the inventory |

Read the table as a sequence rather than a menu. A tester begins in the left column because it is quiet and broad. The tester moves to the right column only for items that need confirmation and are covered by written permission. A requirement that cannot be satisfied passively is a reason to request an active window, not a reason to bypass the rules.

A second judgement concerns source independence. A passive source and an active source may appear to disagree because they observe different things. A cached DNS answer and a direct authoritative answer can differ during a zone change. A search result and a live page can differ because the index is old. The tester records both and describes the discrepancy instead of choosing one silently.

A third judgement concerns proportionality. A single HTTP request is low impact. A thousand requests to random paths is a load test, even if each request is harmless on its own. The rules of engagement define the acceptable rate. A tester who needs more data asks for a wider window rather than raising the rate alone.

## Troubleshooting field guide

A passive query that returns no data usually means the source has no record, not that the asset is absent. Check the spelling of the domain. Check whether the source requires authentication. Check whether a rate limit response was returned. Record the exact response text.

An active DNS query that times out may mean the name server is unreachable from the test network. It may also mean a firewall drops the packet. Try the same query through the configured resolver before concluding the name server is down. Record both results.

A web request that returns a status of `403` means the server refused the request. It does not prove the page is missing. A request that returns a redirect means the tester must decide whether following the redirect stays inside the scope. A redirect to a different domain is a common scope boundary.

Certificate log results can include names that never resolved. Treat those entries as historical leads. A tester verifies with DNS before listing them as active assets. A wildcard name covers one label only. A tester must not claim that a wildcard covers deeper names.

## Data quality checklist

- Record the source name and the query time.
- Record whether the answer came from cache or from an authoritative server.
- Mark items as confirmed, contradicted, or unverified.
- Keep passive leads separate from active confirmations.
- Refer out-of-scope discoveries to the client. Do not test them.

---

## Common mistakes

- Assuming a public page makes the host in scope.
- Running a port scan during a passive-only preparation window.
- Treating a cached answer as a live service check.
- Forgetting that a certificate log entry is historical.
- Ignoring terms of service on data platforms.

---

## Defensive perspective

Defenders should assume that passive reconnaissance has already occurred. They can reduce exposed registration details, avoid publishing internal hostnames in job adverts, and monitor certificate logs for their own domains. For active reconnaissance, they can log DNS queries at authoritative servers, watch web access logs for unusual paths and user agents, and alert on bursts of failed name lookups. These controls convert an attacker's reconnaissance into a defender's signal.

---

## References

- [NIST Special Publication 800-115, Technical Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Final. Accessed 2026-11-26.
- [ATT&CK Technique: Active Scanning](https://attack.mitre.org/techniques/T1595/) — MITRE ATT&CK. Accessed 2026-11-26.
- [ATT&CK Tactic: Reconnaissance](https://attack.mitre.org/tactics/TA0043/) — MITRE ATT&CK. Accessed 2026-11-26.
- [RFC 1035: Domain names, implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — RFC Editor. November 1987. Accessed 2026-11-26.
- [RFC 9162: Certificate Transparency Version 2.0](https://www.rfc-editor.org/rfc/rfc9162) — RFC Editor. December 2021. Accessed 2026-11-26.
- [BIND 9 Administrator Reference Manual, dig documentation](https://downloads.isc.org/isc/bind9/cur/9.20/doc/arm/html/tools.html) — Internet Systems Consortium. Current stable branch. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Current release. Accessed 2026-11-26.
