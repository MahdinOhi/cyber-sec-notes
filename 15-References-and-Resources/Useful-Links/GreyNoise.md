---
title: GreyNoise
module: References and Resources
category: Useful Links
resource_type: threat-intelligence
difficulty: intermediate
status: MAINTAINED
last_verified: 2026-11-27
tags:
  - greynoise
  - internet-noise
  - scanners
  - triage
  - api
url: https://www.greynoise.io/
related_modules:
  - 03-Network-Security/
  - 09-Digital-Forensics/
  - 13-Security-Research-and-Case-Studies/
  - 15-References-and-Resources/
---

# GreyNoise

> [!info]+ Key idea
>
> GreyNoise classifies internet background scanning activity. It helps a defender distinguish mass scanning noise from traffic that is actually relevant to their environment.

## 1. Purpose and Scope

GreyNoise is a security intelligence company that tracks internet wide scanning and classifies the IP addresses performing it. The main site `https://www.greynoise.io/` returned HTTP 200 on 2026-11-27. The documentation site `https://docs.greynoise.io/` also returned HTTP 200.

The problem GreyNoise solves is alert fatigue. A firewall or web server sees constant connection attempts from unknown addresses. Many come from research scanners, search engine crawlers, or large scale internet measurement projects. Those are noise. A smaller number relate to targeted activity. GreyNoise labels addresses so a defender can separate the two.

The common classification buckets are benign, malicious, and unknown. Benign means the address is associated with known scanning services. Malicious means the address has been observed in harmful activity. Unknown means the service does not have enough evidence. A learner should treat unknown as a gap, not as a verdict.

> [!note]+ Terminology
>
> Internet background noise is the constant stream of unsolicited traffic caused by scanners, crawlers, and misconfigured systems. It is not necessarily an attack against a specific organization.

## 2. Record

| Field | Value |
|---|---|
| Name | GreyNoise |
| Official URL | https://www.greynoise.io/ |
| Organization | GreyNoise Intelligence |
| Category | Threat and Malware Intel |
| Purpose | Classify internet scanning noise and reduce alert triage workload |
| Main features | IP classification, search, visualisation, API, integration options, threat hunting context |
| Access requirements | Public website. API access requires an account and API key. Some features require paid plans. |
| Free or paid status | Community and paid access models exist. No price is quoted here. |
| API availability | Confirmed. Official documentation site was reachable. Specific tier limits should be read there. |
| Practical use cases | Alert triage, log enrichment, scanner identification, SOC education |
| Limitations | Classification is contextual. Unknown results are common. Not a substitute for local investigation. |
| Related vault modules | `03-Network-Security/`, `09-Digital-Forensics/`, `13-Security-Research-and-Case-Studies/` |
| Last verified | 2026-11-27 |

## 3. Main Features and Content

The IP lookup is the core feature. A defender submits an address seen in logs and receives a classification with context. The context may include the scanner name, the observed behaviour, and timestamps. This turns a bare IP into a statement about what the address usually does.

The search interface supports exploration across addresses and behaviours. A learner can see how a particular scanner leaves fingerprints in logs. That supports `09-Digital-Forensics/` because it teaches log interpretation.

The API is documented. It allows enrichment within a triage workflow. A script can take a list of source addresses from an authorized log and add the GreyNoise classification. The key must be stored in an environment variable.

```mermaid
flowchart TD
  A["Extract source IPs from lab logs"] --> B["Query GreyNoise classification"]
  B --> C{"Classification"}
  C -->|Benign scanner| D["Mark as noise in notes"]
  C -->|Malicious| E["Escalate within the lab exercise"]
  C -->|Unknown| F["Keep as unresolved lead"]
```

The diagram shows a triage decision. Unknown is preserved as a lead. The learner does not discard it.

## 4. Why This Resource Is Useful

GreyNoise teaches triage discipline. A beginner often treats every failed login attempt as an attack. GreyNoise shows that much of it is automated noise. That changes how a learner reads logs.

The service also supports source evaluation. A classification is a judgement backed by observation. A learner can ask what evidence supports it and how current it is. That is a core objective in this module.

In a SOC style lab, GreyNoise style enrichment is a realistic step. It helps an analyst focus on the small set of events that deserve attention.

## 5. Practical Use in Authorized Work

1. Generate synthetic firewall logs in your lab with several source addresses.
2. Extract the unique source addresses.
3. Query each address through the documented interface.
4. Record the classification and any context returned.
5. Group the addresses into benign, malicious, and unknown buckets.
6. Write a short triage note in `03-Network-Security/`.
7. Keep unknown entries open rather than forcing a verdict.
8. Record the query date because classifications can change.

Use only logs from systems you own. Do not submit/log addresses obtained from unauthorized sources. Follow the service terms for automated queries.

## 6. Access Requirements and Cost

The website is public. API use requires a key. The documentation describes access tiers. This note does not quote a price or a request allowance because those were not verified on the checked pages. Read the official documentation for current limits.

Automated clients should cache results. A repeated query for the same address wastes quota. Use a low request rate.

## 7. API Availability

Confirmed through the reachable documentation site. The API supports IP lookups and related enrichment. A learner should read the current reference for endpoint paths, authentication method, and tier limits. Do not invent an endpoint or a response shape.

> [!warning]+ Context matters
>
> An address classified as benign may still be involved in an incident if it has been compromised. GreyNoise describes typical behaviour, not a guarantee about a specific session.

## 8. Limitations and Cautions

Classification is not proof. A benign scanner label does not mean the traffic was harmless for your environment. A malicious label does not prove a specific exploit attempt succeeded.

Coverage is uneven. Many addresses remain unknown. That is expected because the internet is large and observation is incomplete.

The service is a commercial product. Access terms can change. Record the verification date and re-check before relying on it in a script.

## 9. Reliability and Source Type

Vendor operated threat intelligence service with public documentation. Verification used direct fetches of the main site and the documentation site. Both returned HTTP 200.

## 10. Related Vault Modules and Notes

- `03-Network-Security/` for alert triage.
- `09-Digital-Forensics/` for log analysis.
- `13-Security-Research-and-Case-Studies/` for source evaluation.
- `[[AbuseIPDB]]` for community abuse reports.
- `[[Shodan]]` for device context.
- `[[Censys]]` for asset context.

## 11. Verification Record

The exact URL `https://www.greynoise.io/` returned HTTP 200 on 2026-11-27. The documentation at `https://docs.greynoise.io/` returned HTTP 200. Status is `MAINTAINED`.

## Worked Example

A learner has a synthetic firewall log with twenty source addresses. They extract the unique addresses and query each one through the documented interface. They keep the request rate low and cache results so the same address is not queried twice.

The responses fall into three groups. Several addresses are labelled benign because they belong to known scanners. One is labelled malicious. The rest are unknown. The learner writes a triage table with columns for address, classification, log count, and next step. Benign entries are marked as noise. The malicious entry is marked for a closer look inside the lab. Unknown entries stay open.

The learner then writes a paragraph about uncertainty. A benign label describes typical behaviour. It does not prove that a specific session was harmless. An unknown label is a gap in observation, not a verdict. That paragraph prevents an overclaim.

The final note cites the GreyNoise documentation for the classification model. It cites the lab log as a local observation. It records the query date because classifications can change.

A second example compares GreyNoise with `[[AbuseIPDB]]`. The learner takes one address and looks it up in both. They write two sentences explaining why the answers can differ. One service classifies scanning behaviour. The other collects user reports of abuse.

## Comparison with Related Resources

| Resource | Source type | Best for | Limitation |
|---|---|---|---|
| GreyNoise | Noise classifier | Separating mass scanning from relevant traffic | Unknown results are common |
| `[[AbuseIPDB]]` | Community abuse reports | Address reputation from reports | Reports can be wrong |
| `[[Shodan]]` | Asset search | Exposed services | Not behaviour classification |
| `[[Censys]]` | Asset search | Hosts and certificates | Not behaviour classification |

The table separates behaviour, reports, and asset data. A good triage process uses all three carefully.

## Common Mistakes and Misconceptions

1. Discarding an unknown result. Keep it as an open lead.
2. Treating a benign label as proof of safety. It describes typical scanning behaviour.
3. Treating a malicious label as proof of a specific exploit. It is a classification, not a session record.
4. Sending a high volume of queries. Cache results and follow the published limits.

## Glossary and Source Notes

Internet background noise is unsolicited traffic caused by scanners, crawlers, and measurement projects. It is constant and mostly irrelevant to a single organization. GreyNoise exists to label that noise.

A classification is a judgement about typical behaviour. The common buckets are benign, malicious, and unknown. The documentation is the place to confirm current label names.

An enrichment step adds context to a log entry. A script might take a source address and add a classification. That is a safe use of the API when the logs are from your own system.

A query cache stores results locally so an address is not fetched twice. Caching is polite and saves quota. Record the retrieval time with each cached result.

Citation practice follows the claim. Cite the documentation for the classification model and limits. Cite the local log for observations. Include the access date.

## Practice Exercises

1. Create twenty synthetic log lines with invented addresses. Group the unique sources.
2. Describe what you would do with each classification bucket.
3. Compare one address in GreyNoise and `[[AbuseIPDB]]`. Explain a possible disagreement.
4. Write a caching rule for a future enrichment script.

## Frequently Asked Questions

Is the service free? Community and paid access models exist. Read the documentation for current terms.

Is an API key needed? Yes for API use. Store it in an environment variable.

Does a classification prove an incident? No. It is context for triage.

Why cache results? To respect limits and reduce load on the service.

## Maintenance Checklist

- Confirm the documentation URL at a regular interval.
- Re-read the access tier page before automating.
- Store the key outside the vault.
- Record the access date with every classification.

## Self-Check Questions

1. Define internet background noise in your own words.
2. Name the three common classification buckets.
3. Why should an unknown classification stay open?
4. Why is a benign label not proof that a session was harmless?
5. How does caching help with rate limits?
6. What is the difference between GreyNoise and AbuseIPDB?
7. Why should a learner query only logs from systems they own?
8. How would you record a classification result in a triage note?
## Review Questions and Answers

Question: Define internet background noise. Answer: Constant unsolicited traffic from scanners, crawlers, and measurement projects. It is mostly irrelevant to one organization.

Question: What should happen to an unknown result? Answer: It stays open as a lead. An unknown label is a gap in observation, not a verdict.

Question: Why cache query results? Answer: It respects limits and avoids repeated requests for the same address.

Question: How does GreyNoise differ from AbuseIPDB? Answer: One classifies typical scanning behaviour. The other collects user reports of abuse.
## Final Verification Reminder

The main site and the documentation site both returned HTTP 200 on 2026-11-27. No price or numeric request allowance was quoted because none was verified on the checked pages. A classification is context for triage, not proof about a session. Keep unknown results open, cache repeated lookups, and query only logs from systems you own. That set of rules makes the resource safe for a learner.
## Last Checks

A final review should confirm three things. First, the canonical address is the one recorded in frontmatter. Second, the status matches the evidence: a redirect is not a failure, and a blocked automated request is not proof of closure. Third, every claim about price, rate limits, or access tier came from an official page that was actually opened. If any of those three is uncertain, state the uncertainty in the note rather than filling the gap with an assumption.
## References

- [GreyNoise home page](https://www.greynoise.io/) — GreyNoise Intelligence. Accessed 2026-11-27.
- [GreyNoise documentation](https://docs.greynoise.io/) — GreyNoise Intelligence. Accessed 2026-11-27.
- [AbuseIPDB documentation](https://docs.abuseipdb.com/) — AbuseIPDB, comparison source. Accessed 2026-11-27.
