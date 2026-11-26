---
title: WHOIS and Registration Information
aliases:
  - WHOIS Recon
  - Domain Registration Intelligence
tags:
  - penetration-testing
  - reconnaissance
  - whois
  - osint
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reconnaissance Concepts
difficulty: beginner
---

# WHOIS and Registration Information

> [!info]+ Key idea
>
> Registration records identify the registrar, name servers, and lifecycle dates of a domain. WHOIS is the legacy text protocol and RDAP is its structured successor. Both supply leads, not proof of ownership.

> [!warning]+ Authorization boundary
>
> Query owned domains, in-scope targets, or lab datasets respectfully. Bulk automated queries may breach registry terms. Do not use registration data to contact or target individuals.

---

## 1. Fundamentals

WHOIS is a query and response protocol that returns registration data for a domain, an IP address block, or an autonomous system. The protocol was standardised in RFC 3912. A client sends a plain text query to a server on port 43 and receives a plain text response. The response is human readable but not machine friendly. Its fields and formatting vary by registry.

RDAP, the Registration Data Access Protocol, is a modern replacement defined in RFC 7484. It uses HTTPS and returns JSON. A client queries a bootstrap service to find the correct RDAP server for a domain or an address range. The structured output makes parsing reliable. RDAP also supports differentiated access, which means a registry can show different fields to different classes of user.

Registration data answers several questions. Which registrar manages the domain? Which name servers serve it? When was it created, last updated, and due to expire? Which organisation is listed as registrant, if the field is not redacted? Which registrar abuse contact is published? Each answer is a lead for further verification.

The lifecycle dates deserve attention. The creation date shows when the domain was first registered. An old domain may indicate a long-running service or an acquisition. The updated date shows the last registration change. A recent update may coincide with a migration. The expiry date shows when renewal is due. A domain close to expiry may be at risk of lapse. None of these facts proves anything about current reachability.

Registration data matters in penetration testing because it supplies the first independent evidence about a domain. The name servers tell the tester where to query for zone data. The registrar tells the tester which registry rules apply. The dates tell the tester whether a domain is likely to be active. [[Domain-Intelligence]] places these facts in a wider map.

Privacy changed this source substantially. Since 2018, many registries redact personal contact fields for private registrants. A modern WHOIS response usually hides the name, street, phone, and email of an individual. A tester should expect redaction and treat it as normal. A missing contact field is not evidence of a problem.

Organisations may publish a registrar abuse contact. That address is useful for reporting abuse, not for testing. A penetration tester does not contact a registrant through it as part of an assessment. Any communication goes through the agreed client channel.

---

## 2. Core theory

Registration is a chain of relationships. A registry operates the database for a top-level domain. A registrar is accredited to sell registrations in that registry. A registrant holds the registration. A reseller may sit between the registrar and the registrant. A privacy service may replace the registrant's contact details in public view.

The chain explains why data can be incomplete. A registry may publish only the registrar and name servers. A registrar may publish a redacted contact. A privacy service may publish a forwarding address. A tester reads the fields that are present and states which party supplied them.

Each top-level domain has its own policy. Country code domains often have local presence requirements. Generic domains follow different privacy rules. A tester who queries many domains will see different field sets. That variation is normal. Record the registry with the response.

WHOIS and RDAP differ in transport and structure. WHOIS uses port 43 with no encryption. RDAP uses HTTPS and returns JSON with standard objects such as `entity`, `event`, and `nameserver`. A tester prefers RDAP for automation because JSON parsing is reliable. Text WHOIS remains useful for a quick read.

The bootstrap process matters for RDAP. A client asks the Internet Assigned Numbers Authority, or IANA, which server handles a given suffix. It then sends the query to that server. The response includes events such as registration and last change. A tester can follow the same steps manually to understand where the answer came from.

Thin and thick registries are a historical distinction. A thin registry stores only basic data and points to a registrar for details. A thick registry stores the full record. Modern practice varies by suffix. A tester may need to follow a referral to obtain the full record.

Historical registration data can be queried through specialised services that archive past responses. Those services are derived sources. They are useful for timeline work and weaker than a current authoritative response. A tester labels them as historical.

```mermaid
flowchart TD
  A["Domain name"] --> B["IANA bootstrap"]
  B --> C["Registry RDAP server"]
  C --> D["Registration record"]
  A --> E["WHOIS port 43 server"]
  E --> F["Text response"]
  D --> G["Normalized fields"]
  F --> G
```

The diagram shows two paths to the same fields. RDAP follows a bootstrap service and returns structured data. WHOIS contacts a text server directly. Both end in a normalized view.

A tester must separate facts from inference. The presence of a privacy service does not prove that the registrant is an individual. A registrar name does not prove where servers are hosted. A creation date does not prove when the service started. The record describes registration only.

---

## 3. Technical internals

A traditional WHOIS response is a set of key and value lines. Common keys include `Domain Name`, `Registry Domain ID`, `Registrar WHOIS Server`, `Registrar URL`, `Updated Date`, `Creation Date`, `Registry Expiry Date`, `Registrar`, `Registrar IANA ID`, `Name Server`, and `Domain Status`. The exact spelling varies. A tester reads the values, not the layout.

Domain status codes carry operational meaning. A status such as `clientTransferProhibited` means the registrar blocks transfers. A status such as `serverDeleteProhibited` means the registry blocks deletion. These are protective settings. A domain with no protective statuses may be at higher risk of hijack. A tester records statuses without overstating the risk.

The `Registrar IANA ID` is a numeric identifier assigned to the registrar. It is stable and useful for correlation. The `Registry Domain ID` is unique within a registry. These identifiers survive name changes better than organisation names.

Glue records may appear in registration responses. A glue record is an address for a name server that sits inside the zone it serves. Without glue, resolution would loop. A tester notes glue records because they reveal addresses even before a DNS query.

RDAP objects follow a defined structure. An `entity` object describes a person or organisation. An `event` object holds an action and a date. A `nameserver` object holds a name and addresses. A `notice` object holds policy text. A tester can extract fields with a JSON parser and store them in a table.

IANA publishes a bootstrap registry as JSON. It maps suffixes to RDAP service URLs. A tester can read that file to find the correct endpoint. The file is updated when new top-level domains are delegated. A cached copy may be stale.

Rate limits are common. Registries and registrars limit automated queries to prevent abuse. A tester reads the policy before a bulk run. A respectful script sends a small number of requests per minute and stops on an error. Aggressive retries may lead to a block.

```mermaid
flowchart TD
  A["Raw response"] --> B["Extract registrar"]
  A --> C["Extract name servers"]
  A --> D["Extract dates"]
  A --> E["Extract statuses"]
  B --> F["Evidence table"]
  C --> F
  D --> F
  E --> F
```

The diagram shows field extraction. Each field goes into the same evidence table. The tester keeps the raw response beside the parsed fields.

Redaction is a policy outcome, not a parsing failure. A tester records the exact redaction text. A value such as a privacy service name is useful because it identifies the service. A tester does not try to defeat redaction. Doing so would breach policy and the engagement ethics.

---

## 4. Practical implementation

Use a domain you own. The workflow reads registration data and turns it into evidence.

1. Confirm the domain is in scope.
2. Query WHOIS for a quick human readable response.
3. Query RDAP for the same domain and compare the fields.
4. Extract the registrar, the name servers, the dates, and the statuses.
5. Record which fields are redacted.
6. Cross-check the name servers against an `NS` DNS query.
7. Store the raw response and the parsed table.

```bash
# Text WHOIS for an owned domain.
whois lab.example.test

# Structured RDAP response using curl.
curl -sS https://rdap.org/domain/lab.example.test
```

The first command uses the `whois` client described in [[whois-Command]]. The second command uses `curl` to read a JSON response from an RDAP bootstrap service. Both are read-only. They contact registry or registrar systems, not the target host.

Expected output from WHOIS is a text block with key and value lines. Expected output from RDAP is a JSON document with objects and arrays. A tester should not paste large raw responses into a report. Store them as evidence attachments and summarise the fields in the note.

Interpretation is conservative. A registrar name tells the tester where registration is managed. Name servers tell the tester where to query DNS. Dates describe the registration lifecycle. Statuses describe protective locks. Redacted fields are recorded as redacted.

Common errors include a `No match` response for a typo, a connection timeout on port 43, a rate limit message from an RDAP service, and a thin response that refers to another server. Record the response and retry once after a pause. Do not loop rapidly.

Limitations include redaction, registry variation, and staleness. Registration data may lag behind a change. Some suffixes publish few fields. A tester states these limits in [[Reconnaissance-Documentation]].

Defensive relevance is practical. An organisation can keep registration data accurate, enable transfer and delete locks, use multi-factor authentication on the registrar account, and monitor for unauthorised changes. These controls reduce domain hijack risk.

---

## 5. Advanced practice

At enterprise scale, registration data feeds a domain portfolio inventory. The tester compares the canonical list with current records. Differences reveal domains that changed registrar, name servers that drifted from the standard set, and domains nearing expiry. Each difference is an observation to verify.

Registrar concentration is a resilience topic. A portfolio held at one registrar depends on one account and one provider. A compromise of that account could affect every domain. A tester can note the concentration as an operational risk. The recommendation is to use strong authentication and registry locks, not to scatter domains without governance.

Look-alike domains are a separate analysis. A tester may find a registration that resembles the client brand. This is not evidence of an attack. It is a lead for the client's brand protection team. The tester reports it through the agreed channel and does not probe it.

Historical registration analysis uses archived WHOIS records. A tester can see when name servers changed or when a registrant organisation changed. Those events may align with a migration or an acquisition. Archived data is derived and must be labelled as such.

Automation needs restraint. A script can query a list of domains through RDAP and write JSON records. It should store the endpoint used and the query time. It should respect the published rate limit and stop on an error. [[Reconnaissance-Automation]] describes the pipeline pattern.

Correlation joins registration data to DNS and certificates. A name server in the registration record that does not appear in the current `NS` answer suggests a pending change. A creation date that precedes the first certificate by years suggests a long dormant domain. [[Reconnaissance-Data-Correlation]] explains the method.

Trade-offs involve depth and politeness. A full RDAP harvest across a large portfolio may take hours. A quick WHOIS read takes seconds. A tester chooses the method that answers the requirement. The requirement drives the tool, not the reverse.

> [!important]+ Redaction rule
>
> Never try to unmask redacted registration data. Record the redaction and move to another source. The engagement does not need personal contact details.

---

## Guided lab exercise

The objective is to compare WHOIS and RDAP output for a domain you own. Prerequisites are a domain, a text WHOIS client, and `curl`. Record all raw responses in a temporary evidence folder.

Follow these steps. First, run the WHOIS command and save the output. Second, run the RDAP command and save the JSON. Third, list every field present in both responses. Fourth, list fields present in only one response. Fifth, note every redacted value. Sixth, run an `NS` DNS query and compare the name servers with both registration responses. Seventh, write a short paragraph that states what the two sources agree on.

Expected observations vary by registry. Both responses should include the registrar and the name servers. Dates may appear in different formats. RDAP usually carries more structured events. WHOIS may include registrar-specific notes. Redacted contacts are expected. A mismatch between the registered name servers and the live `NS` answer may reflect a recent change.

Interpretation stays within what the sources prove. State that the record describes registration, not reachability. State that redaction is policy. State that any mismatch is a lead that requires a second check. Do not infer ownership from an organisation string.

Cleanup is light. Delete the temporary folder after the report records the extracted fields. Keep no personal data. Restore nothing, because the exercise is read-only.

## Depth checkpoints

At the fundamentals level, the reader should be able to name the four fields that a registration record usually supplies and explain why redaction is normal. At the core theory level, the reader should be able to describe the registry, registrar, registrant chain and explain why a thin record may refer to another server. At the internals level, the reader should be able to read a status code, identify a glue record, and distinguish a creation date from an updated date. At the practical level, the reader should be able to query an owned domain through both protocols and store the extracted fields with their source. At the advanced level, the reader should be able to compare a current record with a historical one and state exactly what changed without inferring a cause.

A short self-test reinforces the lesson. Take one registration response and write five lines. Line one names the registrar. Line two names the name servers. Line three lists the three lifecycle dates. Line four lists the protective status codes. Line five names every redacted field. A student who can produce those five lines understands the source.

## Comparison table

| Feature | WHOIS | RDAP |
|---|---|---|
| Transport | Plain text on port 43 | HTTPS with JSON |
| Standard | RFC 3912 | RFC 7484 |
| Parsing | Registry specific | Structured objects |
| Discovery | Per suffix server | IANA bootstrap file |
| Automation | Fragile | Reliable |
| Redaction support | Limited | Differentiated access |

## Case note: interpreting a registrar change

A tester is mapping a domain they own. The current registration record shows one registrar and a set of name servers. An archived response from a derived source shows a different registrar two years earlier. The name servers also changed. The tester must interpret those changes without overstating them.

The tester starts by separating current and historical evidence. The live RDAP response is authoritative for the current registrar and name servers. The archived response is a derived record of a past state. Both are stored with their dates. Neither proves why the change happened.

Next, the tester compares the change with other sources. A certificate issued around the time of the change may indicate a migration to a new provider. A DNS record with a low time to live may indicate a recent change. A public announcement on the owned site may confirm a platform move. If two independent sources point to the same period, confidence rises. If they do not, the tester records the uncertainty.

The tester then checks protective status codes. A domain with transfer and delete locks is in a stronger position than one without them. The tester notes the statuses as an operational observation. The recommendation is to keep locks enabled and to use strong authentication on the registrar account. A registrar change by itself is not a finding. It is a lead that may explain the current configuration.

Ownership is treated carefully. The registrant field may be redacted. The tester does not infer a new owner from a change in registrar. In the engagement, ownership comes from the scope document. Public registration data supports the map but never expands the scope.

The report states three things. It states the current registrar and name servers. It states the historical difference with its source and date. It states that the reason for the change is not established from public data. That wording is precise and useful. A reader gets the fact, the history, and the limit.

The defensive lesson is to keep registration data accurate and to review changes. Unexpected changes may indicate an account compromise. Regular review catches them early. A tester can recommend that review as part of a domain governance program.
## Common mistakes

- Treating redacted data as a gap to fill.
- Assuming a registrant name proves ownership.
- Ignoring protective domain status codes.
- Running a bulk query without checking the rate limit.
- Forgetting to compare registration name servers with live DNS.

## Defensive perspective

Keep registration data accurate and current. Enable transfer and delete locks. Use multi-factor authentication on registrar accounts. Review the domain portfolio for unauthorised changes. Monitor for look-alike registrations and report them through the proper channel. These controls protect the domain, which is often the first asset an attacker studies.

## References

- [RFC 3912: WHOIS protocol specification](https://www.rfc-editor.org/rfc/rfc3912) — RFC Editor. September 2004. Accessed 2026-11-26.
- [RFC 7484: Registration Data Access Protocol (RDAP)](https://www.rfc-editor.org/rfc/rfc7484) — RFC Editor. March 2015. Accessed 2026-11-26.
- [RFC 7480: HTTP Usage in the Registration Data Access Protocol](https://www.rfc-editor.org/rfc/rfc7480) — RFC Editor. March 2015. Accessed 2026-11-26.
- [IANA RDAP Bootstrap Registry](https://data.iana.org/rdap/dns.json) — IANA. Current registry file. Accessed 2026-11-26.
- [RFC 1035: Domain names, implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — RFC Editor. November 1987. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Final. Accessed 2026-11-26.
- [curl manual page](https://curl.se/docs/manpage.html) — curl project. Current documentation. Accessed 2026-11-26.
