---
title: Certificate Transparency
aliases:
  - CT Logs
  - Certificate Transparency Recon
tags:
  - penetration-testing
  - reconnaissance
  - certificates
  - osint
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reconnaissance Concepts
difficulty: intermediate
---

# Certificate Transparency

> [!info]+ Key idea
>
> Certificate Transparency is a public, append-only log system for X.509 certificates. Because every issued certificate for a domain is recorded, the logs reveal subdomains and issuance history without contacting the target.

> [!warning]+ Authorization boundary
>
> Query logs for owned domains, in-scope targets, or lab datasets. A certificate name is a lead, not proof of a live host. Do not test a discovered host unless the client has named it in scope.

---

## 1. Fundamentals

Certificate Transparency, or CT, is a system that records certificate issuance in public logs. The system was created after several incidents in which certificate authorities issued certificates incorrectly. A public log makes every issuance visible to the domain owner and to the wider internet. A domain owner can monitor the logs and detect an unauthorized certificate.

The log is append-only. New entries are added at the end. Existing entries cannot be removed or changed without detection. The structure used is a Merkle tree, which lets a verifier prove that an entry is included. A signed certificate timestamp, or SCT, is a proof that a log accepted a certificate. Browsers may require SCTs before trusting a certificate.

For a penetration tester, CT is a discovery source. When a certificate authority issues a certificate for `dev.example.test`, that name enters a public log. The name may never appear on a web page or in DNS today. A tester can query the log for the in-scope suffix and collect names. [[Subdomain-Discovery]] places CT among the discovery sources. [[theHarvester-and-crt.sh]] shows a query tool.

CT reveals three useful facts. First, a name existed at the time of issuance. Second, an issuer certified it. Third, the issuance date is recorded. Together these form a timeline. A name certified years ago but absent from DNS today is a historical lead. A name certified last week and present in DNS is a likely live service.

CT also reveals certificate contents. The subject alternative name field may hold several names. A single certificate may cover an apex domain and many subdomains. A wildcard entry such as `*.example.test` covers one label below the zone. A tester records wildcard entries as wildcards and does not expand them into guessed names.

Privacy is a real consideration. CT makes certificate names public by design. Organisations should not put sensitive internal names in certificates intended for public trust. Internal certificate authorities that are not logged do not appear in CT. A tester notes that the absence of a name in CT does not prove the name does not exist.

The output of a CT query is a candidate list. Each candidate must be verified through DNS before it is called an asset. [[DNS-Reconnaissance]] explains verification. A tester keeps raw log responses as evidence.

---

## 2. Core theory

The CT ecosystem has four roles.

1. A certificate authority validates control of a domain and issues a certificate.
2. A CT log accepts submissions and issues signed receipts.
3. A monitor watches logs for names of interest.
4. A browser or relying party checks that a certificate has valid SCTs.

The flow begins when the authority prepares a precertificate. It submits the precertificate to one or more logs. Each log returns an SCT. The authority embeds the SCTs in the final certificate. The certificate is then published in the log. A monitor can query the log by domain name.

The Merkle tree is the core data structure. Entries are hashed in pairs. The hashes are combined upward until one root hash remains. A proof of inclusion shows the path from a leaf to the root. A verifier can confirm inclusion without downloading the whole log. This property makes auditing practical.

RFC 9162 defines Certificate Transparency Version 2.0. Earlier logs followed RFC 6962. A tester may encounter both. The log format and API differ between versions. A modern monitor supports both. A report should name the log version when the difference matters.

Log sharding divides the system into many logs. A log has a defined validity window and a maximum size. When a log fills, new submissions go to a new log. A monitor must query multiple logs to get complete coverage. A tester who queries only one log may miss older or newer certificates.

Signed certificate timestamps carry the log identifier, a timestamp, and a signature. A tester can read the timestamp to learn when the log accepted the entry. The timestamp is not the same as the certificate validity start. A certificate may be logged before its validity window begins.

CT is not a complete record of issuance. A certificate authority may fail to log a certificate. A browser may reject such a certificate, but an internal system may accept it. A private certificate authority may not be logged at all. A tester states these limits.

```mermaid
flowchart TD
  A["Certificate authority"] --> B["Precertificate"]
  B --> C["CT log"]
  C --> D["Signed certificate timestamp"]
  D --> E["Final certificate"]
  C --> F["Public log entry"]
  F --> G["Monitor query"]
  G --> H["Discovered name"]
```

The diagram shows issuance and discovery. The same log entry that supports browser validation supports reconnaissance. This dual use is why CT is valuable and why domain owners monitor it.

Domain owners use CT for defence. A monitor alerts on any new certificate for an owned domain. An unexpected issuance may indicate a compromised account or a mis-issued certificate. The owner can contact the authority and revoke the certificate. A penetration tester can recommend this control.

Attackers use CT for the same discovery. They collect names and then test them for live services. A tester who understands this can explain why a name in CT raises risk even when no page links to it.

---

## 3. Technical internals

A log entry has a type. Version 1 used an entry type of zero for an X.509 certificate and one for a precertificate. Version 2 uses a versioned structure with a different format. A tester reading raw JSON from a log API sees fields such as `leaf_index`, `timestamp`, and the certificate in base64.

The leaf certificate contains the subject and issuer distinguished names. The subject alternative name extension contains the DNS names. A tester extracts names from that extension, not only from the common name. The common name is legacy and often holds only one name. A tester records every subject alternative name.

Wildcard handling requires care. A name such as `*.example.test` indicates a wildcard certificate. A tester records the literal name. A wildcard covers exactly one label. It does not cover `a.b.example.test`. A tester must not generate deeper names from it.

Certificate validity has a not-before and a not-after date. A certificate outside its validity window is not trusted by a browser, but the log entry remains. A tester records both dates. A name certified in the past may relate to a service that no longer runs.

Log APIs support several endpoints. A client can fetch the tree size, get entries by index, and get proofs. A monitoring service simplifies this into a domain query. A tester who uses a query service should know which logs it covers. Coverage affects completeness.

The `crt.sh` service indexes CT data and offers a web interface and a structured endpoint. A tester can query a domain and receive certificate records with names and dates. [[theHarvester-and-crt.sh]] explains the tool usage. The service is a derived index of the logs, not a log itself.

Certificate revocation is separate from CT. A revoked certificate stays in the log. A tester cannot infer current trust from log presence. Only the certificate status and validity window speak to trust. A tester states this clearly in reports.

Rate limiting and bulk access matter. Log APIs are designed for monitors, which poll efficiently. A tester should avoid hammering endpoints. A derived index service may have its own limits. A tester reads the terms and uses a modest query rate.

```mermaid
flowchart TD
  A["Raw log entry"] --> B["Decode certificate"]
  B --> C["Read subject alternative names"]
  C --> D["Read validity window"]
  D --> E["Read issuer"]
  E --> F["Normalize names"]
  F --> G["Candidate list"]
```

The diagram shows entry processing. A tester decodes the certificate, extracts names, and records dates and issuer. Normalization merges duplicate names from different certificates.

Data quality depends on de-duplication. The same name may appear in many certificates over years. A tester keeps one row per name with the earliest and latest observation. That summary shows the name's history. A tester also keeps the raw entries as evidence.

---

## 4. Practical implementation

Use a domain you own. The workflow queries public CT data and verifies what it finds.

1. Write the in-scope suffix in the requirement list.
2. Query a CT index for the suffix.
3. Extract every subject alternative name from the results.
4. Normalize names and remove duplicate entries.
5. Mark wildcard names and do not expand them.
6. Verify each name with a DNS query.
7. Record the first and last observed certificate dates.
8. Store raw results as evidence.

```bash
# Query a CT index for an owned domain using curl.
curl -sS "https://crt.sh/?q=%.lab.example.test&output=json"

# Verify a discovered name with DNS.
dig dev.lab.example.test A +noall +answer
```

The first command asks a public CT index for records under the owned domain. The percent sign is a wildcard in the query syntax of that service. The second command verifies one discovered name. Both are read-only with respect to the target. The index service sees the query.

Expected output from the CT query is a set of JSON objects with certificate identifiers, names, dates, and issuer names. A tester extracts the `name_value` field and splits entries that contain newlines. The DNS answer returns an address, a CNAME, or a negative status.

Interpretation follows a simple rule. A name with a current DNS answer is a live candidate. A name without one is a historical lead. A wildcard name is recorded without expansion. A name with multiple certificate dates shows repeated issuance, which may indicate an active service.

Common errors include an empty result for a suffix that is too narrow, a duplicate name with different casing, a rate limit response, and confusion between the common name and subject alternative names. Record the exact response and adjust the query.

Limitations include log coverage, private certificates, and historical staleness. A name may exist without a public certificate. A certificate may exist for a name that never resolved. A tester states both limits.

Defensive relevance is direct. An organisation can monitor CT for its own domains and alert on unexpected issuance. It can remove internal names from public certificates. It can investigate any name it does not recognise. Monitoring turns a public data source into a control.

---

## 5. Advanced practice

Enterprise CT monitoring runs as a service. A team subscribes to log feeds or queries an index on a schedule. Each new certificate for an owned suffix creates an alert. The team checks whether the issuance was expected. An unexpected name triggers an investigation with the certificate authority. A tester can recommend this as a remediation item.

Historical analysis reveals changes over time. A tester may find that a subdomain appeared in certificates for two years and then stopped. That pattern suggests a retired service. A tester may find a sudden burst of names in one week, which suggests a new product launch or a misconfiguration. Dates turn a name list into a timeline.

Correlation improves confidence. A name in CT plus a current DNS answer plus a TLS handshake on the host is strong evidence of a live service. A name in CT alone is weak. [[Reconnaissance-Data-Correlation]] explains how to combine sources. A tester records which pieces agree.

Look-alike domains are a separate use. A tester may find certificates for names that resemble the client brand. Those names are not in scope for testing. They are leads for brand protection. The tester reports them through the agreed channel.

Automation needs careful parsing. A script should decode certificate fields from JSON, split newline-separated names, normalize case, and store both raw and parsed data. It should follow log version differences. [[Reconnaissance-Automation]] describes the pipeline. A script must respect service rate limits.

Trade-offs involve coverage and noise. Querying every log gives the best coverage but takes time. Querying one index is fast but may miss entries. A tester chooses based on the requirement. A test that needs historical depth uses several sources. A quick inventory uses one.

> [!important]+ Lead rule
>
> A certificate name proves issuance. It does not prove current ownership or reachability. Verify with DNS before listing an asset.

---

## Guided lab exercise

The objective is to build a CT-derived name inventory for a domain you own. Prerequisites are a domain, `curl`, and a DNS query tool. Store all raw responses in a temporary evidence folder.

Follow these steps. First, query the CT index for the in-scope suffix with a wildcard prefix. Second, save the raw JSON response. Third, parse the `name_value` field and split names on newlines. Fourth, normalize names to lowercase and remove duplicates. Fifth, mark any name that begins with an asterisk as a wildcard and keep it literal. Sixth, verify each name with a DNS query. Seventh, write a table with columns for name, record answer, first seen, last seen, and source. Eighth, classify each name as live, historical, or wildcard.

Expected observations include several names from old certificates, a smaller set with current DNS answers, and possibly a wildcard. Some names may share a certificate and have identical dates. Some may have been certified years apart. All of these are normal.

Interpretation stays narrow. State that the log records issuance. State that DNS confirms current resolution. State that a name with no answer is a historical lead. Explain any wildcard without expanding it. Do not claim that the name list is complete.

Cleanup is read-only. Delete the temporary folder after the parsed table is stored as evidence. Keep no personal data. Restore nothing because the exercise does not change configuration.

## Comparison table

| Property | CT log | DNS zone | Search index |
|---|---|---|---|
| Records | Issued certificates | Published records | Crawled pages |
| Time span | Historical and current | Current | Snapshot with lag |
| Reveals internal-looking names | Often | Only if published | Sometimes |
| Proves reachability | No | Yes for current answers | No |
| Query impact on target | None | Passive via cache or active direct | None |

## Case note: reading a certificate timeline

A useful lab exercise is to study the timeline of a single name rather than the whole domain. Choose a name under a domain you own that has appeared in more than one certificate. Collect every log entry for that name. Sort the entries by the signed certificate timestamp. Note the issuer, the validity window, and the subject alternative name list for each entry. The result is a small history of how the name was used.

Interpret the timeline carefully. Repeated issuance by the same issuer often means a routine renewal. A change of issuer may mean the organisation changed provider or added a second service. A name that disappears from the log after a certain date may have been retired. A name that appears with a wildcard may have been covered by a broader certificate. None of these patterns proves what the service did. They describe certificate issuance only.

For each entry, record the digest of the certificate and the log identifier. Those two fields let another person retrieve the same entry later. A digest is a fixed length value computed from the certificate bytes. Two certificates with the same digest are the same certificate. This is a reliable way to de-duplicate results from more than one index.

A timeline becomes more useful when combined with DNS and web evidence. If a name was certified in three different years and resolves today, it is a long running service. If it was certified once and does not resolve, it is likely retired. If it was certified and resolves to a cloud address, it may have moved to a hosted service. Each statement names the sources behind it.

The defensive reading of the same timeline is straightforward. A domain owner who sees an unfamiliar issuer should investigate. A domain owner who sees a name they do not recognise should find out who requested the certificate. A domain owner who sees a wildcard covering many names may want to narrow the certificate scope. These checks turn public log data into an operational control.

The case note reinforces a core habit. A list of names tells a tester what to check. A timeline tells a tester what changed. Change is often more important than the current state, because it points to transitions, forgotten services, and mistakes that are still visible.

## Common mistakes

- Expanding a wildcard into guessed names.
- Treating a log entry as a live host.
- Reading only the common name field.
- Querying one log and claiming complete coverage.
- Forgetting to remove duplicate names.

## Defensive perspective

Monitor certificate logs for every owned domain. Alert on issuance for names you do not recognise. Keep internal hostnames out of public certificates. Investigate unexpected issuers. Use a certificate authority account with strong authentication. These controls detect mis-issuance early and reduce the names an adversary can discover.

## References

- [RFC 9162: Certificate Transparency Version 2.0](https://www.rfc-editor.org/rfc/rfc9162) — RFC Editor. December 2021. Accessed 2026-11-26.
- [RFC 6962: Certificate Transparency](https://www.rfc-editor.org/rfc/rfc6962) — RFC Editor. June 2013. Accessed 2026-11-26.
- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and CRL Profile](https://www.rfc-editor.org/rfc/rfc5280) — RFC Editor. May 2008. Accessed 2026-11-26.
- [crt.sh certificate search](https://crt.sh/) — Sectigo. Current service. Accessed 2026-11-26.
- [Certificate Transparency project documentation](https://certificate.transparency.dev/) — CT community. Current documentation. Accessed 2026-11-26.
- [ATT&CK Technique: Search Victim-Owned Websites](https://attack.mitre.org/techniques/T1594/) — MITRE ATT&CK. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Final. Accessed 2026-11-26.
