---
title: Introduction to Reconnaissance
aliases:
  - Recon Introduction
  - Information Gathering Overview
tags:
  - penetration-testing
  - reconnaissance
  - osint
  - fundamentals
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reconnaissance Concepts
difficulty: beginner
---

# Introduction to Reconnaissance

> [!info]+ Key idea
>
> Reconnaissance is the first technical phase of an authorized penetration test. The tester collects and analyses information about an in-scope target before any intrusive action, so later phases work from evidence rather than guesswork.

> [!warning]+ Authorization boundary
>
> Perform every exercise in this note on assets you own, on a target with written permission, or on an isolated lab dataset. Publicly visible data still belongs to someone. Collection does not create authorization to test, access, or modify a system.

---

## 1. Fundamentals

Reconnaissance means the systematic collection and study of information about a target. The word comes from military practice, where a small unit observes an area before the main force moves. In penetration testing, the tester observes an organization, its networks, its domains, and its public records before running scans or attempting exploitation. The output of reconnaissance is a set of facts, a list of candidate targets, and a map of the attack surface.

The purpose of reconnaissance is to reduce uncertainty. A tester who knows the exact domain names, IP ranges, technologies, and public records of a client can plan precise tests. A tester who guesses wastes time and risks touching systems outside the scope. Reconnaissance also protects the client. It identifies third-party services and shared infrastructure early, so the tester knows which assets need extra permission.

Reconnaissance matters because modern organizations are large and distributed. A single company may own dozens of domains, hundreds of subdomains, several cloud accounts, and thousands of records in public databases. No human can hold that picture in memory. A structured collection process turns scattered public data into an inventory. That inventory drives enumeration, vulnerability analysis, and reporting.

Students often confuse reconnaissance with scanning. Scanning sends packets to a target and interprets the replies. Reconnaissance may never touch the target at all. A tester can learn a great deal by reading public records, certificate logs, and search engine results. This distinction leads to the two main modes of collection, described in [[Passive-vs-Active-Reconnaissance]].

The following terms appear throughout this module.

- A target is an asset or a set of assets named in the scope document.
- An asset is anything of value that the client owns or operates, such as a domain, a server, an application, or a cloud bucket.
- An indicator is a piece of data that suggests a fact, such as a DNS record that suggests the existence of a mail server.
- A source is the system that published the data, such as a registry, a search engine, or a certificate log.
- Attribution is the linking of an asset to an organization or a person. Recon establishes attribution from public evidence only.
- An attack surface is the full set of points where an unauthorized user could interact with the target.
- A tool is a program that automates a collection step. [[whois-Command]] and [[dig-and-nslookup-and-host]] are examples.

Reconnaissance has three practical use cases. First, it defines the asset inventory for a test. Second, it finds forgotten assets, such as an old subdomain that still resolves to a live server. Third, it provides context for later findings. A web application that runs an old framework is more concerning when public job postings confirm that the framework is no longer maintained internally.

> [!note]+ Scope first
>
> Read the scope and rules of engagement before collecting anything. Define which domains, IP ranges, and organizations are in scope. Record the source of every collected item. If a discovered asset is not clearly in scope, ask the client before testing it.

---

## 2. Core theory

Reconnaissance follows an intelligence cycle. The cycle has six stages and it repeats as new questions appear.

1. Requirements. The tester writes down what must be learned. Examples include all in-scope domains, all public IP addresses, all mail servers, and all technologies in use.
2. Collection. The tester gathers raw data from sources. Collection may be passive or active.
3. Processing. The tester normalizes the data. Names are converted to lowercase, duplicate records are merged, and timestamps are recorded.
4. Analysis. The tester interprets the data. A subdomain that points to a cloud provider is marked as a cloud asset. A record with a short time to live suggests a service that changes often.
5. Dissemination. The tester records findings in a working file or a note such as [[Reconnaissance-Documentation]] and shares them with the team.
6. Feedback. New findings create new requirements. A discovered subdomain raises a new requirement to inspect its certificates.

```mermaid
flowchart TD
  A["Write collection requirements"] --> B["Collect from public sources"]
  B --> C["Process and normalize data"]
  C --> D["Analyse and interpret"]
  D --> E["Record and share findings"]
  E --> F["Refine requirements"]
  F --> B
```

The diagram shows a loop, not a straight line. Each pass adds detail. A first pass may produce a domain list. A second pass may produce a technology list for each host. A third pass may reveal a forgotten staging server.

Passive collection reads data that another party published. The target receives no packet from the tester. Examples include reading a DNS record from a public resolver, reading a certificate from a public log, and reading a search engine result. Active collection interacts with the target or its systems. A port scan, a request to a web server, and a zone transfer attempt are active. The boundary is not always perfect. A DNS lookup to a public resolver is passive with respect to the target, but the resolver operator sees the query.

The MITRE ATT&CK framework places reconnaissance under a dedicated tactic. It groups techniques such as searching public files, gathering victim organization information, searching victim-owned websites, active scanning, and gathering host information. Reading that catalogue helps a tester explain defensive relevance later, because each offensive technique has a matching detection idea.

Confidence is central to analysis. A fact copied from one source has low confidence. The same fact confirmed by two independent sources has higher confidence. A tester records confidence explicitly. A label such as "confirmed by DNS and certificate log" is more useful than an unqualified claim. [[Reconnaissance-Data-Correlation]] develops this practice in detail.

Timestamps matter. Public data changes. A WHOIS record may show a registration date, a DNS record may have a time to live, and a certificate log entry has a date of issuance. A tester records when each observation was made. A finding from three months ago may no longer describe the target.

Legal and ethical rules frame the cycle. Passive collection is usually lawful because the data is public, yet terms of service may restrict bulk access to a search engine or a code repository. Active collection may be unlawful without permission because it sends traffic to a system. Written authorization and scope are required before the tester moves from passive to active work.

---

## 3. Technical internals

To interpret reconnaissance data, a tester needs a working model of the underlying systems.

DNS is a distributed database that maps names to values. A fully qualified domain name, or FQDN, is a complete name such as `www.example.test`. The trailing dot denotes the root of the tree. A zone is a portion of the tree managed by one authority. Resolver software follows a referral chain from the root, through top-level domain servers, to the authoritative server for the zone. Caching at each level reduces traffic. The time to live field in a record tells a resolver how long it may keep a copy. See [[DNS-Reconnaissance]] for the resolution walkthrough and [[DNS-Records-Security-Relevance]] for record meanings.

The certificate system provides a second source of names. A certificate authority issues an X.509 certificate for a domain. Certificate Transparency, or CT, requires many authorities to publish every issued certificate in an append-only public log. Anyone can query those logs. A tester can therefore discover subdomains that were never linked from a website. [[Certificate-Transparency]] explains the log structure.

WHOIS and its successor Registration Data Access Protocol, or RDAP, provide registration data. A registry operator holds the authoritative record for a domain. A registrar collects the data from the registrant. Since 2018, privacy rules have removed many personal fields from public view. A modern tester expects redacted data and treats names in a record as leads, not facts.

Search engines maintain an index of web pages. An operator is a special keyword that narrows a query to a site, a file type, or a phrase. A tester uses operators to find indexed documents, configuration files, and subdomains belonging to the target. [[Search-Engine-Reconnaissance]] and [[Search-Engine-Operators]] cover this source.

HTTP responses carry metadata. Headers such as `Server`, `X-Powered-By`, and `Location` reveal software and routing behaviour. Cookies carry names that hint at frameworks. TLS certificates carry subject names and validity dates. [[HTTP-Metadata-Analysis]] explains how to read these signals without drawing conclusions too quickly.

```mermaid
flowchart TD
  A["Public source"] --> B["Collection tool"]
  B --> C["Raw record"]
  C --> D["Normalized field"]
  D --> E["Evidence store"]
  E --> F["Analyst judgement"]
  F --> G["Report statement"]
```

The diagram shows the data path. A public source publishes a record. A tool collects it. The tester normalizes the record into a field and stores it as evidence. Only after interpretation does the statement reach a report. This separation protects accuracy.

A tester must also understand data provenance. Provenance means the origin and history of a piece of data. A subdomain found in a certificate log originated from a certificate request. A subdomain found in DNS originated from a zone record. The two may disagree because a certificate can exist for a name that no longer resolves. Recording provenance prevents false statements.

Edge cases appear often. Internationalized domain names use Unicode characters and are stored in a punycode form beginning with `xn--`. Wildcard DNS records match any name under a zone. A wildcard can make a brute force subdomain scan appear successful for every guess. A content delivery network, or CDN, may host many unrelated domains on one IP address, so an IP address does not prove ownership.

---

## 4. Practical implementation

This section describes a safe workflow on an owned lab domain. Use a domain you registered for testing, or use a local lab with a controlled DNS zone. Do not run these steps against a domain you do not control.

1. Write the requirement list. Include the owned domain, its subdomains, its mail records, and its public IP addresses.
2. Confirm registration data with `whois`. Use the owned domain only. Record the registrar, the name servers, and the dates.
3. Resolve names with `dig`. Query each record type you need. Record the answers and the time to live.
4. Enumerate names from public sources. Use a certificate log query and a search engine query. Add each candidate name to a spreadsheet.
5. Verify each candidate against DNS. Mark a name as live only when a resolver returns an answer.
6. Inspect web metadata with `curl` on the owned host. Read headers and the TLS certificate.
7. Correlate the results and write a short inventory.

```bash
# Replace lab.example.test with a domain you own.
whois lab.example.test
dig lab.example.test A +noall +answer
dig lab.example.test MX +noall +answer
curl -sS -I https://lab.example.test
```

The first command reads registration data. The second and third commands read address and mail records. The fourth command sends a HEAD request to the owned web host and prints response headers. All four commands are read-only. They still create log entries at the resolver and the web server, so an authorized lab remains the correct setting.

Expected output varies by domain. The `dig` commands return lines with the name, the record class, the record type, the time to live, and the value. The `curl` command returns a status line and a set of headers. Do not copy sample output from a tutorial into a report. Capture your own output and label it with the date and the target.

Common errors have simple causes. A `SERVFAIL` answer means the resolver could not complete the query. An `NXDOMAIN` answer means the name does not exist in that zone. A missing header means the server did not send it, not that the feature is absent. A certificate log match does not prove that a host is live. Record the error text and continue.

Limitations are important. Public sources are incomplete. A company may own domains that never appear in a search engine. A private DNS zone may hold internal names that no public source reveals. A tester must state coverage limits in the report. The absence of a finding is not proof of absence.

Defensive relevance follows directly. An organization can reduce its public footprint by removing stale DNS records, using privacy-preserving registration, monitoring certificate logs for its own domains, and avoiding revealing headers. A blue team can watch public sources for the same data an attacker collects. The same facts support both attack and defence.

---

## 5. Advanced practice

In an enterprise assessment, reconnaissance is a managed workflow. The lead tester assigns collection requirements to teammates. Each teammate works from the same scope document and writes observations into a shared evidence store. The store has fields for source, observation, timestamp, confidence, and scope status. This structure lets a reviewer verify any claim later.

Automation increases coverage. A pipeline can run a subdomain enumerator, a certificate log query, and a header collector on a schedule. Each run writes structured output. A diff between runs highlights new assets. [[Reconnaissance-Automation]] describes the pipeline design. Automation must respect rate limits and terms of service. A tester set a conservative request rate and stop a job that produces errors.

Correlation turns a list into a picture. A tester may join a subdomain from a certificate log to an IP address from DNS to a technology from an HTTP header. If two independent sources agree, confidence rises. If they conflict, the tester investigates rather than choosing one. A conflict often reveals a migration, a CDN, or a stale record.

Operational security matters for the tester. Collection activity leaves traces. Search engines log queries. Registries log bulk access. Certificate log services log requests. A tester uses a dedicated assessment account, avoids personal credentials, and follows the client's rules on data storage. No personal data is copied into a report.

Continuous reconnaissance is a modern practice. Organizations monitor their own external footprint in real time. They alert on a new certificate for a look-alike domain, a newly exposed cloud bucket, or a DNS record change. A penetration tester can recommend this practice as a remediation item. It converts a one-time project into an ongoing control.

Metrics help judge coverage. Useful measures include the number of in-scope domains resolved, the number of candidate names verified, the percentage of findings with two independent sources, and the number of out-of-scope assets referred to the client. These measures describe the work, not the risk. Risk rating belongs to `05-Vulnerability-Analysis/` and later modules.

Trade-offs are unavoidable. Broad collection finds more assets but creates noise. Narrow collection is clean but may miss forgotten systems. A good tester starts broad, then narrows through verification. The process ends when new collection stops producing in-scope facts, or when the agreed time budget is spent.

> [!important]+ Stop condition
>
> Stop collection when the requirement list is satisfied and the evidence store contains a source for every claim. If a new source keeps producing unverified items, record them as leads and move on. Do not convert a lead into a finding without verification.

---

## Data quality and verification

Not all sources deserve the same trust. A tiered model helps the tester decide how strongly to state a claim.

1. Tier one, authoritative. The data comes from the operator of the system. An authoritative DNS answer, a registry RDAP response, and a certificate in a log are tier one sources.
2. Tier two, derived. The data comes from a service that copied or indexed tier one data. A search engine result and a subdomain aggregator are tier two sources.
3. Tier three, inferred. The data comes from a guess or a pattern. A name guessed from a naming convention is tier three.

A statement backed by two tier one sources is strong. A statement backed only by a tier three source is a lead. The evidence store should carry a source tier field, a timestamp, and a short note on how the item was verified. That structure makes the report auditable.

Verification is a small repeatable loop. The tester takes an item, identifies its source, queries a second source, and records whether the two agree. If they agree, the item becomes a fact. If they disagree, the item stays a lead with both values recorded. If the second source cannot be queried, the tester records the limitation. This loop prevents the most common reporting error, which is presenting an unverified lead as a confirmed asset.

A beginner should be able to explain four things after this note. First, why reconnaissance comes before scanning. Second, the difference between passive and active collection. Third, why provenance and timestamps matter. Fourth, how a public fact becomes a verified finding. These four ideas support every other note in the module.

---

## Common mistakes

- Treating a public search result as proof of ownership. Verify against DNS or registration data.
- Skipping the scope document and querying an out-of-scope domain.
- Copying example output from a tutorial into a client report.
- Reporting a certificate log name as a live host.
- Forgetting to record the collection date.
- Using default tool settings that send more traffic than the rules allow.

---

## Defensive perspective

A defender can apply the same model. Build an inventory of all owned domains and subdomains. Monitor certificate logs for unexpected issuance. Remove DNS records that point to retired infrastructure. Configure registration privacy where possible. Review public code repositories for exposed configuration files. Watch for search engine results that reveal internal paths. Each control reduces the data available to an adversary and improves the organization's own visibility.

---

## References

- [NIST Special Publication 800-115, Technical Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Final. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Current release. Accessed 2026-11-26.
- [ATT&CK Tactic: Reconnaissance](https://attack.mitre.org/tactics/TA0043/) — MITRE ATT&CK. Accessed 2026-11-26.
- [RFC 1035: Domain names, implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — RFC Editor. November 1987. Accessed 2026-11-26.
- [RFC 9162: Certificate Transparency Version 2.0](https://www.rfc-editor.org/rfc/rfc9162) — RFC Editor. December 2021. Accessed 2026-11-26.
- [RFC 7484: Registration Data Access Protocol (RDAP)](https://www.rfc-editor.org/rfc/rfc7484) — RFC Editor. March 2015. Accessed 2026-11-26.
- [BIND 9 Administrator Reference Manual, dig documentation](https://downloads.isc.org/isc/bind9/cur/9.20/doc/arm/html/tools.html) — Internet Systems Consortium. Current stable branch. Accessed 2026-11-26.
- [curl manual page](https://curl.se/docs/manpage.html) — curl project. Current documentation. Accessed 2026-11-26.
