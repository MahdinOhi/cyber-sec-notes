---
title: Public Threat Intel
aliases:
  - Public Threat Intelligence
  - OSINT Threat Feeds
tags:
  - osint
  - threats
  - correlation
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Public Threat Intel

> [!info]+ Key idea
>
> Public threat intelligence is reporting about malicious activity that anyone can read. An analyst uses it to add context to an address or domain. A feed entry is a claim from its publisher, not proof of current behaviour or of who is responsible.

Threat intelligence includes indicators such as addresses, domains, file hashes and network patterns, together with context about observed activity. Much of it is published openly by security companies, non-profit projects and government agencies. This note explains the main public sources, the standards used to share data and the limits of the evidence. It connects to [[IP-Reputation]], [[Reputation-vs-Proof]], [[AbuseIPDB]], [[GreyNoise]] and [[VirusTotal-OSINT]].

## Fundamentals

Public threat intelligence comes in several forms. Reports are written documents describing a campaign or a technique. Feeds are machine-readable lists of indicators. Databases let a user search for an indicator and see related reports. Knowledge bases describe adversary techniques rather than individual incidents.

Why does this matter in OSINT? An address found in DNS data may have a public history. A domain may appear in a report about a phishing campaign. An analyst can add that context to a report, but must label it as a source claim. A public report does not prove that a specific organization was responsible or that the activity continues.

Terminology. An indicator of compromise, or IOC, is an artefact associated with malicious activity, such as an address or a domain. A tactic, technique and procedure, or TTP, describes behaviour rather than a single artefact. STIX is a structured language for sharing threat intelligence, maintained by OASIS. TAXII is a transport protocol for STIX data. A feed is a regularly updated source of indicators. Confidence is an assessment of how reliable a piece of information is.

A simple example. An analyst finds a domain in certificate data and searches public threat sources. One database lists it in a report from 2024. The analyst records that a public source associated the domain with an event in 2024. The analyst does not claim the domain is currently malicious.

## Technical Internals

Public sources differ in scope and method. The MITRE ATT&CK knowledge base describes adversary behaviour and is not an indicator feed. The CISA Known Exploited Vulnerabilities catalog lists vulnerabilities with confirmed exploitation; it is about software flaws, not addresses. AlienVault OTX lets communities share pulses of indicators. MISP is a platform for sharing indicators between organizations. AbuseIPDB focuses on reported address abuse. GreyNoise focuses on internet-wide scanning and separates benign research scanners from malicious activity. VirusTotal aggregates results from many security products and public submissions.

STIX provides structured objects such as indicators, observables, relationships and reports. TAXII defines how to exchange those objects. These standards help automation, but public feeds vary in detail. Some provide only a list of values with no context. A bare indicator without a date or a source is weak evidence.

False positives are common. A domain may be shared or compromised and later cleaned. An address may belong to a VPN used by both researchers and attackers. A security product may flag a legitimate tool. A report may contain an indicator that was later found to be wrong. Each of these argues for corroboration.

Time is a critical dimension. An indicator from five years ago may be irrelevant. An indicator published yesterday may be based on recent telemetry. Analysts should record the publication date, the first-seen date if available and the retrieval date.

The following diagram shows how public intelligence contributes to an assessment.

```mermaid
flowchart TD
  A["Observed domain or address"] --> B["Search public reports"]
  B --> C["Record publisher and date"]
  C --> D["Check for corroboration"]
  D --> E{"Independent sources agree"}
  E -->|Yes| F["Add context with confidence"]
  E -->|No| G["Record single source claim"]
```

The diagram shows that the output is context. It is not a verdict.

A generic API query uses an official endpoint and an authorized token:

```bash
curl -sS 'DOCUMENTED_ENDPOINT_FROM_PROVIDER' -H 'Authorization: TOKEN_FROM_YOUR_ACCOUNT'
```

The placeholder is not a real address. Use the provider's exact documentation. Expected output is JSON. Common errors include an invalid token, a rate limit and an unknown indicator.

## Verification and Analysis

Evidence categories. Observed fact: a public source returned a record for an indicator at a stated time. Source claim: the publisher associates the indicator with activity. Corroborated finding: two independent sources agree. Analytical assessment: the indicator appeared in public reporting. Unverified assumption: the indicator is currently used for malicious activity. Avoid the last one.

Common false positives include shared infrastructure, stale reports, false submissions and benign security research. GreyNoise exists partly to distinguish mass scanning from targeted attacks. A scanning flag alone does not establish malicious intent.

Corroboration uses [[IP-Ownership]] for the network holder, [[Passive-DNS]] for historical associations, [[Certificate-Transparency]] for hostname history and [[Public-Web-Archives]] for past content. Agreement across infrastructure and intelligence sources raises confidence.

Ethical boundaries. Public intelligence often concerns real incidents and sometimes real people. Do not use it to accuse, harass or locate individuals. Do not collect private information. Use owned or authorized indicators for practice. A reputation flag or an intel match is an indicator, not proof.

## Practical Implementation

Use documented endpoints only. A Python script can read a saved public report export:

```python
import json
from pathlib import Path

data = json.loads(Path("threat-report.json").read_text(encoding="utf-8"))
for item in data.get("indicators", []):
    print(
        item.get("type"),
        item.get("value"),
        item.get("published"),
        item.get("source"),
    )
```

The objective is to preserve source and date with each indicator. `get` tolerates different schemas. Expected output is one line per indicator. Common errors include a changed field name and a missing date. The limit is that a bare list carries no context; keep the original report.

A second script counts indicators by type:

```python
import json
from collections import Counter
from pathlib import Path

data = json.loads(Path("threat-report.json").read_text(encoding="utf-8"))
counts = Counter(item.get("type") for item in data.get("indicators", []))
for kind, count in counts.most_common():
    print(kind, count)
```

`Counter` tallies types. Expected output is a frequency table. Common errors include null types. This helps a reader judge the report's focus.

## Advanced Topics

Automation should store the raw response, provider, endpoint version, retrieval time and indicators separately from interpretation. Normalize dates to Coordinated Universal Time. Deduplicate indicators but keep all source records.

Multi-source workflows combine public intel with infrastructure evidence. An indicator in a threat report that also appears in certificate logs and passive DNS is better supported. An indicator with no infrastructure corroboration stays a single source claim.

Operational security matters. Some services log queries and require accounts. Use a dedicated research account with no personal data. Never publish API tokens.

Enterprise self-audit checks whether owned domains or addresses appear in public reports. A false positive can harm reputation. Publishers usually accept correction requests with evidence.

## Limitations and Common Mistakes

Public reporting is incomplete and sometimes wrong. Indicators become stale. Shared infrastructure creates collateral flags. Different providers use different definitions. An intel match is not proof of malicious activity. These limits must appear in a report.

## Related Notes

- [[IP-Reputation]] covers scoring services.
- [[Reputation-vs-Proof]] develops the indicator argument.
- [[GreyNoise]] explains scanner classification.
- [[AbuseIPDB]] and [[VirusTotal-OSINT]] cover specific providers.
- Related vault path: `10-Reporting-and-Operational-Security/`.

## Supplementary discussion

### Intelligence versus an indicator

A bare indicator is a value such as an address or a domain. Intelligence adds context: when it was seen, in what activity, by whom and with what confidence. Public sources vary in how much context they provide. A list of addresses with no dates has little value. A report with a timeline and a description has more.

An analyst should preserve the context with the indicator. Copying only the value into a table loses the evidence. Keep the report title, publisher, publication date and retrieval date.

### Source comparison

| Source | Focus | Best use |
|---|---|---|
| MITRE ATT&CK | Adversary behaviour | Understanding techniques |
| CISA KEV | Exploited vulnerabilities | Patch prioritization |
| Community pulse feeds | Shared indicators | Lead generation |
| MISP | Organizational sharing | Structured exchange |
| Scanner-focused services | Internet-wide scanning | Separating noise from targeting |

### Worked case

An analyst finds a domain in public certificate data and searches public intelligence sources. One community report lists the domain in connection with an event two years earlier. A second source has no record. The analyst records one source claim with its date.

The analyst checks passive DNS and finds that the domain resolved to an address during the same period. A registry query shows the prefix holder. The report states that the domain appeared in one public report and had historical DNS activity in that period. It does not claim current malicious use.

The analyst lists alternative explanations: the domain may have been compromised, reused or misreported. Confidence in any malicious-activity claim remains low.

### Defensive perspective

Public intelligence can help an organization understand what is reported about its assets. A false positive can be disputed with the publisher. Keep a record of the evidence submitted.

Analysts must avoid accusing people based on a feed entry. Public reporting is often incomplete and sometimes wrong. Treat every entry as a claim with a source and a date.

## Glossary
- Threat intelligence: Reporting about malicious activity with context.
- IOC: Indicator of compromise, an artefact associated with activity.
- TTP: Tactics, techniques and procedures describing behaviour.
- STIX: A structured language for sharing threat intelligence.
- TAXII: A transport protocol for STIX data.
- Feed: A regularly updated source of indicators.
- Pulse: A community collection of related indicators.

## Review questions
1. What turns an indicator into intelligence?

   Answer: Context such as date, activity, publisher and confidence.
2. Why keep the report title with an indicator?

   Answer: Because copying only the value loses the evidence and context.
3. Is a feed match proof of current malicious activity?

   Answer: No. Reporting may be old, wrong or about a reused asset.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — CISA. Accessed 2026-11-27.
- [AlienVault OTX documentation](https://otx.alienvault.com/api) — AT&T Cybersecurity. Accessed 2026-11-27.
- [MISP — Malware Information Sharing Platform](https://www.misp-project.org/) — MISP Project. Accessed 2026-11-27.
- [OASIS — STIX documentation](https://docs.oasis-open.org/cti/stix/v2.1/stix-v2.1.html) — OASIS. Accessed 2026-11-27.
- [GreyNoise — Documentation](https://docs.greynoise.io/) — GreyNoise. Accessed 2026-11-27.
