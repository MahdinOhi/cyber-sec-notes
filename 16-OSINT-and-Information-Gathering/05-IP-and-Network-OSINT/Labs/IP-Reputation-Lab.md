---
title: IP Reputation Lab
aliases:
  - Reputation Lab
tags:
  - osint
  - ip-network
  - lab
  - reputation
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# IP Reputation Lab

> [!info]+ Key idea
>
> This lab collects reputation indicators for one authorized public address from several services. The analyst records each source, tests independence, searches for benign explanations, and writes a finding that never confuses an indicator with proof.

## Objective

Collect reputation data for one authorized public IP address from at least three public services. Record the score, label, timestamp, and method for each. Identify which sources are independent. Find at least two benign explanations for a negative indicator. Write an evidence table and a short finding with a confidence level.

The lab applies [[IP-Reputation]] and [[Public-Threat-Intel]]. Its central rule comes from [[Reputation-vs-Proof]]: reputation is not proof. The specific services are covered in [[AbuseIPDB]], [[VirusTotal-OSINT]], and [[GreyNoise]].

## Difficulty

Intermediate. The learner needs basic command-line skills and the ability to read JSON (JavaScript Object Notation). Some services require a free API key.

## Prerequisites

- Reading of [[Reputation-vs-Proof]] and [[IP-Reputation]].
- Basic Python 3 syntax.
- Understanding of rate limits and API keys.
- A dedicated research browser profile.
- Reading of `01-OSINT-Fundamentals/Legal-and-Ethical-Boundaries.md`.

## Required Tools

- A modern browser.
- `curl` and Python 3.11 or later with the `requests` package.
- A text editor for the evidence table.
- Free API keys for the selected reputation services. Obtain them from official provider sites.
- Optional: an RIR (Regional Internet Registry) RDAP (Registration Data Access Protocol) lookup for ownership context.

Use only a public address that you own or that an organization publishes for its public service. Do not submit reports to any service during this lab. Do not use the results to accuse a person or an organization.

## Environment Setup

1. Create a working folder named `reputation-lab` with a `raw` subfolder.
2. Create an evidence file with columns for source, endpoint, query time, literal observation, method, independence, alternative, and layer.
3. Prepare the Python environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install requests
```

PowerShell uses `.\.venv\Scripts\Activate.ps1`.

4. Store API keys in environment variables, not in scripts. On Linux or macOS:

```bash
export ABUSEIPDB_KEY="your-key-here"
export VT_KEY="your-key-here"
export GN_KEY="your-key-here"
```

On PowerShell:

```powershell
$env:ABUSEIPDB_KEY = "your-key-here"
$env:VT_KEY = "your-key-here"
$env:GN_KEY = "your-key-here"
```

5. Open a dedicated browser profile for research.
6. Choose one authorized target address and write a one-sentence scope reason.

## Scope and Authorization

> [!warning]+ Scope boundary
>
> Use an owned or publicly published organizational address. Do not target private individuals. Do not submit abuse reports, do not probe the address, and do not attempt to contact anyone. All lookups are read-only. Store API keys safely and never commit them to a repository.

The purpose is to learn how reputation sources behave. It is not to build a case against a network or a person. If the result suggests real abuse on an address you own, follow your organization's incident process instead of continuing this exercise.

## Procedure

1. Write the research question: "What do independent public sources report about this address, and how much confidence do those reports deserve?"
2. Query a community abuse service for the address. Record the confidence score, the report count, the last reported date, and the usage type.
3. Query a vendor aggregation service. Record the malicious, suspicious, undetected, and harmless counts, plus the analysis date.
4. Query a noise-focused service. Record the noise flag, the trusted-infrastructure flag, the classification, and the last seen date.
5. Query the RIR for ownership context. Record the holder and the country. This is context, not reputation.
6. Save each raw response to `raw/` with a descriptive filename.
7. For each source, identify the method. Community reports, vendor verdicts, and sensor observations are different methods.
8. Test independence. Ask whether any source consumes another's data. If the upstream data is shared, count them as one source.
9. Search for benign explanations. Consider shared hosting, address reuse, benign scanning, stale data, and reporting errors.
10. Build the evidence table. Place literal values in the observed-fact layer and labels in the source-claim layer.
11. Assign a confidence level to each finding, not to each source.
12. Write a finding of three or four sentences that states what is supported and what is not.

The workflow is shown below.

```mermaid
flowchart TD
  A["Authorized public address"] --> B["Community abuse service"]
  A --> C["Vendor aggregation service"]
  A --> D["Noise focused service"]
  A --> E["Registry ownership context"]
  B --> F["Record literal values and times"]
  C --> F
  D --> F
  E --> F
  F --> G["Test source independence"]
  G --> H["Search for benign explanations"]
  H --> I["Write finding with confidence"]
```

The diagram shows that the registry is context, not a reputation signal. It also shows that independence and alternative explanations are required steps.

## Commands and Code

### Query a community abuse service

```bash
# Replace the address with your authorized target.
# The address below is a documentation example.
curl -sS -G "https://api.abuseipdb.com/api/v2/check" \
  -H "Key: $ABUSEIPDB_KEY" \
  -H "Accept: application/json" \
  --data-urlencode "ipAddress=192.0.2.10" \
  --data-urlencode "maxAgeInDays=30" > raw/abuse.json

python3 -m json.tool raw/abuse.json
```

The `Key` header authenticates. `maxAgeInDays` sets the reporting window. Record that window in the evidence table because a different window changes the score.

### Query a vendor aggregation service

```bash
curl -sS -H "x-apikey: $VT_KEY" \
  "https://www.virustotal.com/api/v3/ip_address/192.0.2.10" > raw/vt.json

python3 -m json.tool raw/vt.json
```

The `x-apikey` header authenticates. The response includes `last_analysis_stats` and `last_analysis_date`. Record both. A 404 means no record exists, which is not the same as a clean result.

### Parse the results with Python

```python
import json

with open("raw/abuse.json", encoding="utf-8") as handle:
    abuse = json.load(handle).get("data", {})

with open("raw/vt.json", encoding="utf-8") as handle:
    vt = json.load(handle).get("data", {}).get("attributes", {})

print("abuse score:", abuse.get("abuseConfidenceScore"))
print("reports:", abuse.get("totalReports"))
print("usage type:", abuse.get("usageType"))
print("malicious verdicts:", vt.get("last_analysis_stats", {}).get("malicious"))
print("undetected verdicts:", vt.get("last_analysis_stats", {}).get("undetected"))
print("owner:", vt.get("as_owner"))
```

`json.load` reads the saved evidence. The prints extract the fields needed for the table. The script makes no network request, so it can be rerun after the responses are archived. Code validation status: NOT_TESTED. Output shown here is illustrative syntax, not captured data.

### Build the evidence table

| Source | Literal observation | Method | Independent | Alternative |
|---|---|---|---|---|
| Community abuse | `<score, count, window>` | User reports | Yes | Shared hosting |
| Vendor aggregation | `<counts, date>` | Vendor verdicts | Partial | Common feed |
| Noise service | `<flags, class, date>` | Sensor observation | Yes | Benign scanner |
| Registry | `<holder, country>` | Primary record | Yes | Sub-allocation |

Replace placeholders with your own observed values. Never copy values from the template.

## Expected Output

A successful lab produces at least three saved responses, an evidence table with four rows, and a finding. The finding should name the indicators, the independence assessment, the benign explanations, and the confidence level.

Use this template:

```text
For address [target], [source one] reported [literal value] and [source two]
reported [literal value] within [window]. These sources are [independent or
not independent] because [reason]. A benign explanation is [explanation].
The finding is [confidence] that [qualified claim]. No claim is made about
a person or about intent.
```

## Interpretation

Read each result literally. A score of 75 from a community service means that the service aggregated reports into a value of 75 in the selected window. It does not mean a 75 percent chance of maliciousness. A count of malicious verdicts from a vendor service means that a number of vendors classified the address that way on a given date. It does not mean the address is malware.

Record the time window and the analysis date. A community score with a thirty-day window can differ from the same service with a one-year window. A vendor analysis from months ago may describe a different operator. Both fields belong in the evidence record.

Test independence carefully. Community reports and sensor observations usually have different origins. Vendor verdicts may share an upstream blocklist with another service. If two services trace to one feed, count them as one source. Agreement between them adds little confidence.

Search actively for benign explanations. A high score on a hosting address may reflect a previous customer. A malicious label on a scanning address may reflect broad automated probing rather than a targeted act. A trusted-infrastructure flag explains a source that many tools see. A stale date explains a result that no longer applies. Write these explanations even if you later reject them.

Assign confidence to the finding, not to the source. A finding supported by two independent sources with no strong alternative can be medium confidence. Three independent sources can raise it. One source or an unresolved benign explanation keeps it low. A claim about a person is never supportable from this data.

Base rates help interpret the result. Mass scanning is common on the public Internet. Because it is common, a noise label adds little to a claim about a targeted attack. A specific and rare indicator adds more. State the base rate in the finding when it matters. For example, say that broad scanning is routine and that the observed pattern is consistent with it. This prevents an ordinary observation from becoming an alarming conclusion.

Compare the target with its neighbours. Query an address a few values away in the same prefix and record its reputation results. If every address in the range carries similar flags, the pattern probably reflects the network or the provider. If only the target is flagged, the pattern may be specific to that host. This comparison is a network-level technique and does not involve any private information. Record it as supporting context.

A final discipline is to keep the language calibrated. Use "reports," "indicates," and "is consistent with" for assessments. Reserve "shows" and "confirms" for direct observations with strong support. Avoid absolute words such as "proves." A report written this way is easy to review because each statement carries its own level of certainty. That is the practical value of the rule in [[Reputation-vs-Proof]].

### Keeping the window consistent

Use the same reporting window for every community query in the lab. A thirty-day score and a one-year score are different measurements. If a second query uses a different window, record it as a separate row and explain why. Consistency makes the table comparable. It also makes the finding repeatable by another analyst.

## Limitations

Reputation services measure different things. Their scores are not directly comparable.

Public rate limits restrict the number of queries. Cache results and add delays.

Free tiers may provide fewer fields than paid tiers. Record the tier used.

Coverage is uneven. An address with no record may simply be new or unobserved.

Shared infrastructure and address reuse produce false positives. A score attaches to an address, not to a person.

The lab does not establish intent, identity, or physical location. It produces indicators only.

## Cleanup

1. Close research browser tabs.
2. Delete the working folder or archive the evidence table for study.
3. Revoke API keys if they were created only for the lab. Otherwise store them outside the project folder.
4. Check that no key appears in a script, a log, or a saved response.
5. Delete screenshots that contain keys or personal data.

## Review Questions

1. Why is a reputation score not a probability of maliciousness?
2. Why must the query window and analysis date be recorded?
3. How do you test whether two reputation sources are independent?
4. Name three benign explanations for a high abuse score.
5. Why does a trusted-infrastructure flag matter in triage?
6. What confidence level is appropriate with one source and an unresolved alternative?
7. Why can this lab never identify a person?

## References

- [AbuseIPDB API documentation](https://docs.abuseipdb.com/) — AbuseIPDB. Accessed 2026-11-27.
- [VirusTotal API v3 documentation](https://docs.virustotal.com/reference/overview) — VirusTotal. Accessed 2026-11-27.
- [GreyNoise API documentation](https://docs.greynoise.io/) — GreyNoise Intelligence. Accessed 2026-11-27.
- [NIST SP 800-61 — Computer Security Incident Handling Guide](https://csrc.nist.gov/publications/detail/sp/800-61/rev-2/final) — NIST. Accessed 2026-11-27.
- [RFC 5737 — IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. Accessed 2026-11-27.
- [Reputation vs Proof concept note](05-IP-and-Network-OSINT/Reputation-vs-Proof.md) — This vault. Accessed 2026-11-27.
