---
title: Open-Source Intelligence
aliases:
  - OSINT
  - Open Source Intelligence Gathering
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

# Open-Source Intelligence

> [!info]+ Key idea
>
> Open-source intelligence, or OSINT, is information collected from publicly available sources and turned into verified, decision-ready knowledge. In penetration testing it builds the target inventory before any intrusive step.

> [!warning]+ Authorization boundary
>
> Use owned assets, authorized targets, or public lab datasets. Public availability is not permission to access private accounts, bypass login walls, or test discovered systems. Respect platform terms and never collect personal data beyond the engagement need.

---

## 1. Fundamentals

Open-source intelligence is the practice of gathering data from sources that are publicly available and analysing it to answer a question. The word "open" refers to access, not to quality. A public record may be wrong, stale, or incomplete. The intelligence part is the analysis. A list of URLs is data. A statement that a subdomain is live, owned by the client, and running a specific framework is intelligence.

The word "source" needs care. A source is a system that publishes data. Examples include a domain registry, a certificate log, a search engine, a public code repository, a news archive, and a company website. A tool such as [[theHarvester-and-crt.sh]] queries several sources at once. The tool is not the source. Recording the real source lets a reviewer verify the claim.

OSINT matters in penetration testing for three reasons. First, it is quiet. An adversary commonly performs OSINT before an attack, so a tester who skips it misses the view an adversary would have. Second, it is broad. Public sources often reveal assets that the client forgot. Third, it is cheap. No scan budget is needed to read a public record.

The process turns data into intelligence through four steps. Collection obtains raw records. Processing converts them to a common form. Analysis interprets them in context. Dissemination delivers the result to the test team. [[Introduction-to-Reconnaissance]] introduces the full intelligence cycle.

Beginners often think OSINT means searching a name on the internet. That is only one small part. A complete OSINT effort covers registration data, DNS, certificates, web indexes, code repositories, public documents, job adverts, and organization information. Each source answers a different question. Combining them produces a reliable picture.

A simple example shows the value. A tester reads a public job advert that names a specific mail gateway. A DNS query confirms that the mail record points to a host in the client's address range. A certificate log entry confirms a hostname for that host. Three independent sources now support one technology fact. That fact can guide later enumeration without a single port scan.

Terminology is important. A lead is an unverified item. A fact is an item confirmed by at least one authoritative source. A finding is a fact plus its relevance to the engagement. Confidence is the tester's stated degree of certainty. Provenance is the record of where an item came from.

---

## 2. Core theory

OSINT follows question-driven collection. The tester writes questions first. Examples include: which domains does the client own, which subdomains exist, which technologies are visible, which email formats are used, and which public documents mention internal systems. Each question maps to sources. A question without a source is a guess and should be rewritten.

Source types divide into categories.

- Registry and registrar data gives domain ownership, name servers, and dates. See [[WHOIS-and-Registration-Information]].
- DNS data gives names, addresses, mail routing, and text records. See [[DNS-Reconnaissance]].
- Certificate logs give names that were certified, including internal-looking names. See [[Certificate-Transparency]].
- Search engine indexes give pages, files, and paths that crawlers have seen. See [[Search-Engine-Reconnaissance]].
- Public code repositories give configuration files, documentation, and sometimes accidental secrets. See [[Public-Code-Repository-Reconnaissance]].
- Public documents and job adverts give technology names, staff roles, and organizational structure. See [[Email-and-Organization-Information]].
- Cloud metadata and storage endpoints give service names and region hints. See [[Cloud-Asset-Discovery]].

Each category has a different freshness profile. Registries update on registration events. DNS changes with zone edits and time to live. Certificate logs update on issuance. Search indexes update on crawler schedules. Code repositories update on commits. A tester records the observation date and treats old data as historical evidence.

The intelligence cycle adds feedback. A new subdomain raises a new question about its certificate. A new certificate raises a question about its issuer. A new issuer raises a question about the client's cloud provider. The process continues until new questions stop producing in-scope facts.

```mermaid
flowchart TD
  A["Question"] --> B["Choose source category"]
  B --> C["Collect raw record"]
  C --> D["Normalize and tag"]
  D --> E["Verify with second source"]
  E --> F["Confidence rating"]
  F --> G["Intelligence statement"]
  G --> H["New question"]
  H --> B
```

The diagram shows the loop. A statement feeds a new question, which starts another pass. This is why OSINT work rarely finishes in one sweep.

Verification uses source independence. Two copies of the same indexed page are not independent. A DNS answer and a certificate log entry are independent because they come from different systems. A tester notes which sources agree. [[Reconnaissance-Data-Correlation]] develops a scoring method.

Legal and ethical rules vary by jurisdiction. Public data may still carry privacy obligations. Personal contact details in registration data are often redacted by policy. A tester collects only what the engagement needs. A tester does not use OSINT to target individuals, to impersonate staff, or to access private accounts. Social engineering requires separate authorization under the rules of engagement.

OPINT, sometimes written as OPSEC for open-source practice, refers to protecting the tester's own information. Use a dedicated assessment account. Do not mix personal and client data. Do not post findings publicly. These habits protect both the tester and the client.

---

## 3. Technical internals

Public sources expose technical structures with specific formats. Understanding those formats improves interpretation.

A domain name is a label in a hierarchical tree. The registry operates the top-level zone. The registrar manages the registration record. The authoritative name server serves the zone data. A tester can follow the chain from a name to a registrar to a name server to a record. Each step is a different source with different trust properties.

A DNS answer contains fields. The name field states the queried name. The type field states the record type. The class field is almost always `IN` for internet. The time to live field states cache duration in seconds. The data field holds the value. A tester records all fields, not just the value. Time to live helps judge how often the record changes.

An X.509 certificate contains a subject, an issuer, a validity window, a public key, and subject alternative names. The subject alternative name field holds the DNS names the certificate covers. Certificate logs publish this structure. A tester can read a name from a log without contacting the target. A wildcard entry such as `*.example.test` covers one label below the zone, not the whole tree.

A search engine result is built from a crawler snapshot. The index stores a URL, a title, a snippet, and a crawl time. Operators narrow the query. A `site:` operator restricts results to one domain. A `filetype:` operator restricts results to one extension. A tester must remember that a result may point to a deleted page.

A public code repository stores objects addressed by content hashes. A commit is a snapshot of a tree. A file path in a repository may reveal an internal hostname or a configuration value. A tester reads public repositories only and follows the platform's rate limits. Secrets found in public code are reported as exposure risks, not used for access.

HTTP metadata includes response headers and TLS details. A `Server` header may name a product. A `Location` header may reveal an internal path. A tester treats these as hints and verifies them against other evidence. [[HTTP-Metadata-Analysis]] covers the field-level reading.

```mermaid
flowchart TD
  A["Domain name"] --> B["Registration record"]
  A --> C["DNS zone"]
  A --> D["Certificate log"]
  A --> E["Search index"]
  A --> F["Code repository"]
  B --> G["Evidence store"]
  C --> G
  D --> G
  E --> G
  F --> G
```

The diagram shows one name feeding five sources. Each source answers a different question. The evidence store is the single place where the tester joins them.

Data normalization makes joining possible. Names are lowercased. A trailing dot is removed or recorded consistently. IP addresses are written in a canonical form. Timestamps are stored with a time zone. Duplicate items are merged while keeping all source references. Without normalization, the same host may appear twice and inflate the inventory.

---

## 4. Practical implementation

Use an owned domain for the following workflow. Each step produces evidence that the tester stores with a source and a date.

1. Write five questions about the owned domain.
2. Query registration data and record the name servers.
3. Query DNS for address, mail, and text records.
4. Query a certificate log for names under the domain.
5. Run two search operators against the domain.
6. Check a public code repository the tester controls for accidental strings.
7. Normalize and merge the results into one inventory.

```bash
# Read registration data for an owned domain.
whois lab.example.test

# Read core DNS records.
dig lab.example.test ANY +noall +answer

# Fetch a public page from the owned host and read headers.
curl -sS -I https://lab.example.test
```

The `whois` command reads a registration record. The `dig` command asks a resolver for records. The `curl` command sends a request to the owned host and prints headers. All three are read-only. The third is active because it touches the host, so keep it inside the lab.

Expected output differs by tool. Registration output lists registrar, name servers, and dates, often with redacted contacts. DNS output lists records with time to live values. HTTP output lists a status line and headers. The tester records the exact output as evidence and writes an interpretation beside it.

Common errors include a redacted registration record, a DNS status of `NXDOMAIN`, a search query with no results, and a rate limit response from a platform. None of these proves absence. They describe what the source returned at that time. Record the limitation.

Limitations include index lag, private data, and dead names. A search engine may not have crawled a page. A registration record may hide the owner. A certificate may exist for a name that no longer resolves. A tester states these limits in the documentation note.

Defensive relevance is strong. An organization can run the same OSINT process on itself and remove what it finds. It can monitor certificate logs for unexpected names. It can scan public repositories for exposed configuration. It can ask registrars to redact personal data. These steps shrink the public picture an adversary can build.

---

## 5. Advanced practice

At enterprise scale, OSINT runs as a repeatable program. The team keeps a source catalogue with the query syntax, the expected fields, the rate limit, and the legal note for each source. A new tester can follow the catalogue without guessing. The catalogue also records which sources need authentication.

Automation helps with breadth. A script can query a list of sources for a list of domains and write structured results. [[Reconnaissance-Automation]] shows the pattern. The script must store raw responses, not only parsed fields. Raw responses allow a reviewer to re-check a claim later. A pipeline should also stop on rate-limit errors rather than retry aggressively.

Correlation is where analysis creates value. A tester joins a subdomain from a certificate log to a DNS answer to a web header. Agreement raises confidence. Conflict triggers investigation. A common conflict is a certificate that covers a name which returns `NXDOMAIN`. That pattern may mean the service was retired, or it may mean the certificate was issued by mistake.

Scoring confidence keeps reports honest. A simple scale works well. Level one means a single unverified lead. Level two means one authoritative source. Level three means two independent authoritative sources. A report states the level beside each important claim. A reader can then decide how much weight to give it.

Research and tradecraft improve results. A tester learns the naming conventions used by a target. Old subdomains often follow a pattern such as a city name or a service name. A tester can search for that pattern across sources. This is inference and must be labelled as such until verified.

Trade-offs appear in every program. Broad automatic collection produces volume and noise. Manual analysis produces depth but does not scale. A good program uses automation for collection and human judgement for interpretation. It also reviews the source catalogue regularly, because platforms change their interfaces and terms.

Reporting connects to later modules. OSINT facts feed [[Attack-Surface-Mapping]], and technology facts feed enumeration. A verified weakness is rated later with CVSS v4.0 under the FIRST nomenclature. OSINT itself does not assign severity. It supplies the context that makes severity judgements possible.

> [!important]+ Evidence discipline
>
> Store the raw observation, the parsed field, the source name, the query time, and the confidence level. A report statement without those five items cannot be audited.

---

## Source comparison

Different sources answer different questions. The table below summarises the most useful ones for a first pass. A tester selects sources from the question list, not from habit.

| Source | Main question answered | Freshness | Authority |
|---|---|---|---|
| Registration record | Who holds the domain and which name servers serve it | Changes on registration events | High for name servers, redacted for contacts |
| Authoritative DNS | Which names and values exist now | Immediate | Highest for zone data |
| Certificate log | Which names were certified, including old names | Append-only, updated on issuance | High for issuance, not for reachability |
| Search engine index | Which pages and files were crawled | Index lag possible | Medium, derived from crawls |
| Public code repository | Which configuration and documentation is exposed | Changes on commit | High for the repository, low for inference |
| Job advert or public filing | Which technologies and roles are described | Publication date matters | Medium, self-reported |

Use the table to avoid a common mistake. A tester who only reads search results will miss names that exist in DNS but were never crawled. A tester who only reads DNS will miss names in certificates that no longer resolve. Breadth across sources is more valuable than depth in one source.

Authority is context specific. A registration record is authoritative for name servers but not for the identity of the person who registered the domain, because privacy rules redact that field. A certificate log is authoritative for issuance but not for reachability. A tester states what a source proves and what it does not prove.

## Troubleshooting field guide

A WHOIS response that shows redacted contacts is normal. The registrar, the name servers, and the dates are usually still present. Use RDAP as a structured alternative when the text output is unclear. Record which service answered.

A DNS response of `SERVFAIL` means the resolver could not complete the query. A response of `REFUSED` means the server declined it. `NXDOMAIN` means the name does not exist in that zone. None of these results prove that an asset is absent from the organization. They describe the view of the resolver at that moment.

A certificate log query that returns a large number of names may include domains that merely share a certificate. A tester filters by the exact in-scope suffix before recording results. A wildcard entry must be recorded as a wildcard, not expanded into guessed names.

A search query with no results may be caused by an overly narrow operator combination. Remove one operator and repeat. Record the revised query. A result that points to a deleted page can be kept as historical evidence but must not be described as live.

Rate limit responses are common on public data platforms. A tester stops the query series, records the response, and waits for the stated reset window. Aggressive retries damage the working relationship and may breach the platform terms.

## Worked example structure

A beginner can practise with a domain they own. Write the question "which names exist under this domain". Collect names from DNS, from a certificate log, and from a search engine. Normalize them into one list. Verify each name with a DNS query. Mark names that resolve as confirmed and names that do not as historical leads. Write three sentences that state what was found and which sources agreed. That short exercise contains the whole OSINT method.

---

## Common mistakes

- Trusting one source and skipping verification.
- Treating a credential or secret in public code as a login to use.
- Collecting personal data that the engagement does not need.
- Forgetting to record the source and the observation time.
- Assuming a retired name is still live because a certificate mentions it.

---

## Defensive perspective

A defender runs OSINT on their own organization. They look for stale DNS records, unexpected certificates, exposed configuration files, and job adverts that reveal internal products. They remove or correct what they find. They also monitor for look-alike domains and watch certificate logs. The goal is to reduce the useful data an adversary can collect without interacting with the network.

---

## References

- [NIST Special Publication 800-115, Technical Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Final. Accessed 2026-11-26.
- [ATT&CK Tactic: Reconnaissance](https://attack.mitre.org/tactics/TA0043/) — MITRE ATT&CK. Accessed 2026-11-26.
- [ATT&CK Technique: Gather Victim Org Information](https://attack.mitre.org/techniques/T1589/) — MITRE ATT&CK. Accessed 2026-11-26.
- [RFC 1035: Domain names, implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — RFC Editor. November 1987. Accessed 2026-11-26.
- [RFC 9162: Certificate Transparency Version 2.0](https://www.rfc-editor.org/rfc/rfc9162) — RFC Editor. December 2021. Accessed 2026-11-26.
- [RFC 7484: Registration Data Access Protocol (RDAP)](https://www.rfc-editor.org/rfc/rfc7484) — RFC Editor. March 2015. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Current release. Accessed 2026-11-26.
