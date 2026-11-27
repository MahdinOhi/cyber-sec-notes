---
title: IP Reputation
aliases:
  - Address Reputation
  - Reputation Scoring
tags:
  - osint
  - reputation
  - threats
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# IP Reputation

> [!info]+ Key idea
>
> IP reputation is a score or label that summarizes reported behaviour associated with an address. It is an indicator built from other people's observations. It is not proof that an address is malicious or that a particular person is responsible.

Reputation services collect reports about addresses and produce a score. A low score may mean the address appeared in spam, scanning or malware traffic. A high score may mean few reports. The score is useful for triage but dangerous as a conclusion. This note explains how reputation data is built, how to read it and how to avoid overclaiming. It connects to [[Reputation-vs-Proof]], [[Public-Threat-Intel]], [[AbuseIPDB]], [[VirusTotal-OSINT]] and [[GreyNoise]].

## Fundamentals

A reputation system gathers reports from many sources. Sources may include spam traps, honeypots, malware telemetry, user submissions and security vendor sensors. Each report associates an address with a category and a time. The service combines them into a score, a category list or both.

Why does this matter in OSINT? An analyst may want to know whether an address has a history of unwanted activity. Reputation data provides a quick summary. It can guide further research, such as checking [[IP-Ownership]] or looking for public reports. It should never be the final word.

Terminology. A report is a submitted observation about an address. A category is a label such as spam, scanning or malware. A score is a numeric summary. Confidence is the provider's measure of data quality. A false positive is a flag applied to an address that did not deserve it. Staleness means the report is old. Shared infrastructure means many customers use the same address.

A simple example. A service reports that an address has ten abuse reports in the last month. The analyst records ten reports as an observed fact from that source. The analyst does not say the address is malicious. The analyst checks the date of the last report and the owner of the prefix.

## Technical Internals

Reputation providers differ in methodology. Some rely on user reports, which can be inaccurate or malicious. Some rely on honeypots, which record connections to decoy systems. Some use telemetry from security products. Each method has a bias. Honeypots see scanning. Spam traps see messaging abuse. Endpoint telemetry sees malware communication.

Scores are computed with proprietary formulas. A recent report may weigh more than an old one. A report from a trusted submitter may weigh more. Repeated reports from one source may be collapsed. Because the formula is not public, an analyst cannot reproduce the score from raw reports. The score is therefore a source claim.

Time windows matter. A service may show reports in the last day, week, month or year. An address that was abusive three years ago and clean since may still carry a historical label. The analyst must check the date of the most recent report.

Shared infrastructure is the largest source of error. A cloud provider, a VPN service or a mobile gateway may have many customers. One customer's behaviour affects the address for everyone. A reputation flag against such an address says little about a specific user. Carrier-grade NAT amplifies this problem.

The following diagram shows how reports become a score.

```mermaid
flowchart TD
  A["Spam trap reports"] --> D["Reputation provider"]
  B["Honeypot observations"] --> D
  C["User submissions"] --> D
  D --> E["Combine with time weighting"]
  E --> F["Publish score and categories"]
  F --> G["Analyst reads indicator"]
  G --> H["Corroborate before concluding"]
```

The diagram shows that the score is a summary of reports. It is not a measurement of current behaviour.

A typical API query uses a documented endpoint and a token:

```bash
curl -sS 'DOCUMENTED_ENDPOINT_FROM_PROVIDER' -H 'Authorization: TOKEN_FROM_YOUR_ACCOUNT'
```

The placeholder is not a real address. Use the exact URL from the provider's documentation. Expected output is JSON with a score and report list. Common errors include an invalid token, a rate limit and an unknown address.

## Verification and Analysis

Evidence categories. Observed fact: a provider returned a score and a report count at a stated time. Source claim: the provider categorizes the address. Corroborated finding: two providers with different methods agree. Analytical assessment: the address has a history of reported activity. Unverified assumption: the address is currently attacking systems. Avoid the last one.

Common false positives include shared cloud addresses, stale reports, misconfigured devices and deliberate false submissions. A legitimate security scanner may trigger a scanning category. A mail server may be flagged after a compromised account sends spam. None of these proves ongoing malicious intent.

Corroboration uses [[Public-Threat-Intel]] sources, [[IP-Ownership]] for the prefix holder, [[Reverse-DNS-OSINT]] for the hostname and [[Network-Ownership]] for context. Two providers with different data sources agreeing is stronger than one provider repeated. Record the method of each.

Ethical boundaries. Reputation data often relates to real systems and sometimes to people behind them. Do not use a flag to accuse or harass anyone. Do not use it to locate individuals. Use owned or authorized addresses for exercises. A reputation flag is an indicator, never proof.

## Practical Implementation

Use a provider's documented API with a token from an authorized account. The generic pattern above shows the request shape. Never embed a real token in a note or a script committed to a repository.

A Python script can read a saved reputation response:

```python
import json
from pathlib import Path

data = json.loads(Path("reputation.json").read_text(encoding="utf-8"))
print("score:", data.get("data", {}).get("abuseConfidenceScore"))
print("reports:", data.get("data", {}).get("totalReports"))
print("last reported:", data.get("data", {}).get("lastReportedAt"))
```

`get` chains tolerate missing fields. Expected output is three lines. Common errors include a changed schema and a rate-limit response saved instead of data. The limit is that the script presents the provider's fields as claims, not verified facts.

A comparison script can read two responses:

```python
import json
from pathlib import Path

for name in ("provider-a.json", "provider-b.json"):
    data = json.loads(Path(name).read_text(encoding="utf-8"))
    print(name, data.get("score"), data.get("classification"))
```

The objective is to surface agreement and conflict. Expected output is one line per provider. Common errors include different key names. Agreement does not prove accuracy.

## Advanced Topics

Automation should store the provider, endpoint version, retrieval time and raw response. Track changes in score over time. A rising score may reflect new reports or a policy change at the provider.

Multi-source workflows combine reputation with threat intelligence feeds and ownership data. A flagged address in a cloud prefix with a public abuse contact is best handled through that contact. A flagged address with no corroboration should stay low confidence.

Operational security matters. An API token identifies the account. Store it in an environment variable, never in a note. Use a research account with limited scope.

Enterprise self-audit checks the organization's public addresses in reputation services. A false positive can block legitimate email or access. Providers usually accept dispute requests with evidence.

## Limitations and Common Mistakes

A score is not a verdict. Reports can be false or stale. Shared infrastructure causes collateral flags. Different providers measure different things. An address may be clean today and flagged tomorrow. These limits belong in every report.

## Related Notes

- [[Reputation-vs-Proof]] develops the indicator argument.
- [[Public-Threat-Intel]] covers public intelligence sources.
- [[AbuseIPDB]], [[VirusTotal-OSINT]] and [[GreyNoise]] compare providers.
- [[IP-Ownership]] identifies the responsible network.
- Related vault path: `10-Reporting-and-Operational-Security/`.

## Supplementary discussion

### How scores are built

Reputation providers combine reports from several sources. Some reports come from users, some from automated systems and some from honeypots. Each report associates an address with a category and a time. The provider applies a weighting formula that is usually proprietary. Recent reports often weigh more than old ones. Repeated reports from one source may be collapsed.

Because the formula is not public, a score cannot be reproduced from the raw reports. That makes the score a source claim. An analyst can record the score but should also record the report count and the date of the most recent report.

### Categories and their meaning

| Category | Typical source | Caution |
|---|---|---|
| Spam | Mail traps and user reports | May reflect a compromised account |
| Scanning | Honeypots | Security research also scans |
| Malware | Endpoint telemetry | Shared exits affect many users |
| Abuse | User submissions | Can be false or retaliatory |

### Worked case

An analyst checks an owned address that received a reputation flag. The service reports a moderate score, five reports and a most recent report from the previous month. A second service reports no flags. The analyst records the disagreement.

The prefix holder is a cloud provider and the address is shared. The analyst writes that the flag is an indicator with a plausible explanation in shared infrastructure. No claim is made that the organization conducted the reported activity. A review of internal logs finds no matching behaviour, which is recorded as a separate observation.

The report does not use the score as a verdict. It lists the sources and dates and assigns low confidence to any claim of malicious behaviour.

### Defensive perspective

Monitor the reputation of owned public addresses. A sudden change may indicate a compromised system or a false report. Providers usually accept disputes with evidence. Keep evidence of legitimate behaviour where possible.

Do not treat reputation as a security control. It is a summary of other people's observations. A clean score does not prove safety and a poor score does not prove guilt.

## Glossary
- Reputation: A score or label summarizing reported behaviour.
- Report: A submitted observation about an address.
- Category: A label such as spam, scanning or malware.
- Honeypot: A decoy system that records unwanted connections.
- False positive: A flag applied to an address that did not deserve it.
- Shared infrastructure: Many customers using the same address.
- Time window: The period over which reports are counted.

## Review questions
1. Why is a score a source claim?

   Answer: The weighting formula is proprietary and cannot be reproduced from raw reports.
2. How does shared infrastructure create false positives?

   Answer: One customer's behaviour affects the address for all customers.
3. Should a flag be used as a verdict?

   Answer: No. It is an indicator that needs corroboration.

## References

- [AbuseIPDB — API documentation](https://docs.abuseipdb.com/) — AbuseIPDB. Accessed 2026-11-27.
- [VirusTotal — API documentation](https://docs.virustotal.com/) — VirusTotal. Accessed 2026-11-27.
- [GreyNoise — Documentation](https://docs.greynoise.io/) — GreyNoise. Accessed 2026-11-27.
- [RFC 5737 — IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. Accessed 2026-11-27.
- [IANA — IPv4 Address Space Registry](https://www.iana.org/assignments/ipv4-address-space/) — IANA. Accessed 2026-11-27.
- [RIPE NCC — Database documentation](https://www.ripe.net/manage-ips-and-asns/db/support/documentation/ripe-database-documentation/) — RIPE NCC. Accessed 2026-11-27.
