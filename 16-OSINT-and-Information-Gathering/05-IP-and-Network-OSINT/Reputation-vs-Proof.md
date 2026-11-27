---
title: Reputation vs Proof
aliases:
  - Reputation Is Not Proof
  - Indicator vs Evidence
tags:
  - osint
  - ip-network
  - verification
  - analysis
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Reputation vs Proof

> [!info]+ Key idea
>
> A reputation score summarizes what others have reported or observed. Proof requires verified evidence that directly supports a specific claim. In OSINT, reputation is a lead and an indicator. It becomes stronger only through independent corroboration and careful reasoning.

## 1. Fundamentals

Reputation is a summary of past observations or reports about an object. The object may be an IP address, a domain, a file, or an account. A reputation source collects signals and reduces them to a score, a label, or a count. Examples in this module include the abuse confidence score in [[AbuseIPDB]], the detection counts in [[VirusTotal-OSINT]], and the classification in [[GreyNoise]]. Each of those is useful. None of them is proof.

Proof, in an investigation, is evidence that directly supports a claim and survives scrutiny. In open-source intelligence (OSINT), proof is rarely absolute. Analysts work with confidence levels instead. A high-confidence finding is supported by multiple independent sources that agree and have no obvious alternative explanation. A low-confidence finding rests on a single source or has a plausible benign explanation. The word proof should be used carefully. It is better to say "the evidence supports this finding with high confidence."

An indicator is a signal that suggests something may be true. A high abuse score is an indicator. A geolocation estimate is an indicator. A host name in a reverse DNS record is an indicator. Indicators are starting points. They tell an investigator where to look next. They do not end the investigation.

Why does this distinction matter? Because reputation sources are designed for speed, not certainty. They help a security tool make a quick decision. A firewall can block an address with a high score. A triage queue can sort alerts by severity. Those uses are valid. An intelligence report has a different standard. It must explain what is known, how it was learned, how reliable the source is, and what remains uncertain. A score alone cannot meet that standard.

Reputation systems exist because raw observations do not scale. One analyst cannot read every log from every organization. A shared score compresses many observations into a form that a tool or a person can use quickly. That compression is useful and dangerous at the same time. It is useful because it makes a large signal small enough to act on. It is dangerous because the compression discards context. A report, a verdict, and a sensor observation become a single number. The number cannot tell the investigator which of them mattered most. Recovering that context requires going back to the source.

This is why the rule in this note applies across the whole vault. It applies to domain reputation, email reputation, account reputation, and source reputation. Whenever a number replaces a set of observations, the analyst must ask what was lost. The question is the same for an IP score and for a search engine ranking. Treat the summary as a pointer to evidence, not as the evidence itself.

Consider a simple example. An IP address has a high abuse confidence score. It is inside a prefix registered to a large cloud provider. The provider assigns addresses to many customers. The score may reflect one customer's behavior from last year. A new customer uses the address today. The score is real, but it does not describe the new customer. Treating the score as proof would produce a false accusation. Treating it as an indicator leads to a better question: what activity was reported, and when?

> [!note]+ Terminology note
>
> Corroboration is the process of finding independent support for a claim from a separate source. Two sources are independent when they do not share an upstream data origin. Agreement between independent sources raises confidence. Agreement between sources that copy one another does not.

## 2. Technical Internals

To judge reputation critically, an investigator needs a model of how scores are built.

Most reputation systems follow a similar pipeline. First, signals are collected. Signals may be user reports, vendor verdicts, sensor observations, or blocklist entries. Second, signals are weighted. Recent signals often weigh more than old ones. Signals from trusted reporters may weigh more. Third, signals are aggregated into a score or label. Fourth, the result is published through an interface or an API (Application Programming Interface). Each step introduces choices that affect the output.

Weighting and decay are important. Decay means that older signals gradually lose influence. A score from a system with decay describes recent behavior. A score from a system without decay may describe behavior from years ago. An investigator must read the provider's documentation to know which model is used. When the model is not documented, treat the score as opaque and lower confidence.

Base rates matter. A base rate is how common something is in the population being examined. Mass scanning is extremely common on the public Internet. Because it is common, a scanner label has little diagnostic value for a specific organization. It describes background conditions. Rare and specific signals carry more information. An investigator who ignores the base rate may over-react to a common indicator.

The false positive and false negative trade-off is built into every system. A strict system produces fewer false positives but misses more real cases. A loose system catches more cases but flags more harmless objects. A reputation score sits somewhere on that spectrum. The provider's threshold is a policy choice, not a fact of nature. Two services can examine the same address and reach different conclusions because they set different thresholds.

Circular reporting is a structural weakness. It occurs when several sources appear independent but trace back to one origin. In IP reputation, several vendors may consume the same blocklist. Their matching verdicts are not independent confirmation. The same problem appears when a blog, a news article, and a forum post all cite one original claim. The test is to trace each source to its upstream data. If the paths converge, count them as one source.

Opacity is a related issue. Some providers publish the exact formula for a score. Others publish only a description. When the formula is public, an investigator can reason about the inputs. When it is not, the score is a black box. A black-box score can still be used as an indicator, but it cannot be treated as a measurement. The report should say that the provider's method is not public. This is a limitation, not a defect. It simply limits what the score can support.

Shared infrastructure produces another structural problem. A prefix held by a cloud provider or a virtual private network (VPN) service contains many customers. Reputation attaches to the address, not to the customer. Addresses are reassigned. A score can outlive the behavior that created it. The `usageType` field in [[AbuseIPDB]] and the `as_owner` field in [[VirusTotal-OSINT]] help reveal this situation. They are alternative explanations, not conclusions.

The following Mermaid diagram shows the path from raw signals to a calibrated finding.

```mermaid
flowchart TD
  A["Raw signals from many sources"] --> B["Provider weights and aggregates"]
  B --> C["Score or label is published"]
  C --> D["Investigator reads the result"]
  D --> E["Check source independence"]
  E --> F["Look for alternative explanations"]
  F --> G["Corroborate with unrelated sources"]
  G --> H["Assign a confidence level"]
  H --> I["Write a qualified finding"]
```

The diagram makes corroboration and alternative explanations explicit steps. A workflow that jumps from result to conclusion skips the two most important checks.

## 3. Verification and Analysis

A practical analysis method uses four layers. Keeping them separate prevents most errors.

Observed facts are literal values with timestamps. "The API returned a score of 75 on 2026-11-27." Source claims are assertions from a provider. "The provider classifies the address as malicious." Corroborated findings require independent agreement. "A registry record, a routing source, and a second reputation service all identify the same network." Analytical assessments go beyond the data. "The address is probably part of a shared hosting range." Unverified assumptions are labelled as such. Every report should mark which layer each statement belongs to.

Independence is the key test. Ask where each source got its data. A registry and a routing collector are independent. A vendor aggregation service and the blocklist it consumes are not. A geolocation service that reads the registry country is not independent of the registry. A second service that uses the same geolocation database is also not independent. Independence is about data lineage, not about the number of websites visited.

Alternative explanations must be sought actively. Common alternatives include shared hosting, address reassignment, misconfiguration, benign scanning, stale data, and reporting errors. A finding is stronger when these alternatives have been checked and ruled out. A finding is weak when the investigator simply confirms the first impression. This habit is called searching for disconfirming evidence. It is a core analytical discipline.

Confidence levels express the result. A low-confidence finding rests on one source or has several plausible alternatives. A medium-confidence finding has two independent sources but some unresolved uncertainty. A high-confidence finding has multiple independent sources, no strong alternative explanation, and consistent timestamps. State the level and the reason for it. Do not use the score from a reputation service as the confidence level. They are different things.

When sources conflict, record the conflict. Two disagreeing sources are data, not noise. Explain the likely reason, such as different collection windows or different thresholds. If the conflict cannot be resolved, lower confidence. A report that says "sources disagree and the cause is unknown" is honest and useful. A report that silently chooses one source is not.

> [!warning]+ Privacy boundary
>
> Reputation data describes objects, not people. Never move from an address score to a claim about an individual. Do not use reputation to harass, exclude, or locate private people. Keep analysis at the network or organization level and state the limits of what public data can support.

### A worked organizational example

Consider a classroom scenario. A public organization receives an alert from an address with an abuse score of 90. The organization wants to decide whether to block it. An investigator gathers four pieces of evidence. The community abuse service reports many recent brute-force reports. A vendor aggregation service shows several malicious detections from vendors that use different mechanisms. A registry lookup shows the address belongs to a hosting provider. A noise-focused service classifies the address as broad scanning with a benign label.

The correct analysis separates the layers. The reporting history and detections are observed facts from two sources. The registry fact identifies the holder, not the customer. The noise classification is an alternative explanation for the pattern. The investigator writes a medium-confidence finding: the address has a strong recent reporting history, it belongs to shared hosting, and its activity is consistent with broad automated scanning rather than a targeted campaign against this organization. The report does not name a person and does not claim certainty. It recommends monitoring rather than a permanent block. This is what indicator-based reasoning looks like in practice.

### Common mistakes and misconceptions

| Mistake | Why it is wrong | Better practice |
|---|---|---|
| Treating a score as a probability | Scores reflect provider policy | Call it a reported score |
| Counting copied sources as independent | They share an upstream origin | Trace data lineage |
| Ignoring shared infrastructure | Addresses are reused by many users | Check owner and usage fields |
| Converting unknown into safe | Unknown means no conclusion | State insufficient data |
| Using reputation to claim identity | Addresses are not people | Stay at the network level |

## 4. Practical Implementation

The objective of this section is to build a simple evidence table that keeps facts, claims, and assessments apart. The example uses Python and the standard `csv` library. No third-party package is required.

### 4.1 Create an evidence table structure

```python
import csv
from datetime import datetime, timezone

rows = [
    {
        "source": "Community abuse service",
        "observation": "Confidence score 90 with 12 reports in 30 days",
        "layer": "Observed fact",
        "source_type": "Community reports",
        "independent": "Yes",
        "timestamp": "2026-11-27T10:00:00Z",
        "alternative": "Shared hosting range",
    },
    {
        "source": "Vendor aggregation service",
        "observation": "8 malicious and 60 undetected verdicts",
        "layer": "Observed fact",
        "source_type": "Vendor verdicts",
        "independent": "Partial",
        "timestamp": "2026-11-27T10:05:00Z",
        "alternative": "Vendors may share a feed",
    },
    {
        "source": "Regional registry",
        "observation": "Prefix holder is a hosting provider",
        "layer": "Observed fact",
        "source_type": "Primary registry",
        "independent": "Yes",
        "timestamp": "2026-11-27T10:10:00Z",
        "alternative": "Sub-allocation to a customer",
    },
]

fields = ["source", "observation", "layer", "source_type",
          "independent", "timestamp", "alternative"]

with open("evidence-table.csv", "w", newline="", encoding="utf-8") as handle:
    writer = csv.DictWriter(handle, fieldnames=fields)
    writer.writeheader()
    writer.writerows(rows)

print(f"Wrote {len(rows)} evidence rows")
```

The `rows` list holds one record per source. The `layer` column forces the analyst to classify each statement. The `independent` column records the independence test. The `alternative` column records a benign explanation. `csv.DictWriter` writes the records to a file. The final print reports the count. The values shown are illustrative examples, not captured data.

### 4.2 Add a confidence rule

```python
def confidence(independence_count, unresolved_alternatives):
    if independence_count >= 2 and unresolved_alternatives == 0:
        return "High"
    if independence_count >= 2:
        return "Medium"
    return "Low"

print(confidence(2, 0))
print(confidence(2, 1))
print(confidence(1, 0))
```

The function takes the number of truly independent sources and the number of unresolved alternative explanations. It returns a confidence label. The example prints High, Medium, and Low. This is a teaching aid, not a certified scoring model. A real investigation uses a documented analytic standard. Do not treat this function as a substitute for judgement.

### 4.3 Record provenance

Every row should keep the source URL, the exact query, and the retrieval time. A hash of a saved response supports later review. This practice is described in `10-Reporting-and-Operational-Security/`. Never edit a saved response after collection. Code validation status: NOT_TESTED. Output shown here is illustrative syntax, not captured data.

## 5. Advanced Topics

Bayesian thinking is a useful advanced frame. It does not require complex mathematics. Start with a prior belief about how common something is. Update that belief when new evidence arrives. Strong evidence changes the belief a lot. Weak evidence changes it a little. A common indicator changes the belief only slightly. A rare and specific signal changes it more. This is why a mass-scanning label barely affects a claim about a targeted attack, while a matching registry and routing record changes a claim about network ownership substantially.

The base rate fallacy is the error of ignoring the prior. If scanning is common, a scanner label is weak evidence of a targeted attack. If a specific tool is rare, a match to that tool is stronger. An analyst who states base rates explicitly makes a report easier to evaluate. Say how common the observed pattern is before saying how significant it is.

Analytic language matters. Verbs such as "suggests," "indicates," and "is consistent with" signal assessment. Verbs such as "shows" and "confirms" should be reserved for direct observation with strong support. Avoid absolute words such as "proves" and "certainly" unless the evidence genuinely warrants them. In OSINT, they rarely do. Calibrated language is a professional skill.

Reproducibility is another advanced goal. Another analyst should be able to repeat the queries and obtain the same results, or understand why the results changed. Record source URLs, query parameters, retrieval times, and raw responses. Note the API version and the documentation date when a service changes its fields. A report without provenance cannot be checked.

Automation limits affect reputation work. Public services rate-limit queries. Scripts should cache, delay, and identify themselves. Bulk research should use official data products. Aggressive queries harm shared resources and can block the investigator. The discipline of gentle automation is part of professional practice.

OPSEC (operational security) applies to the investigator. Query patterns can reveal research interests. Use a dedicated research profile and keep it separate from personal accounts. Do not expose API keys. Do not store sensitive research notes in a location the subject can read. These habits protect the investigation and respect privacy.

Review questions consolidate the method. What is the difference between an indicator and a finding? An indicator suggests a direction. A finding is supported by corroborated evidence with a stated confidence. Why is independence tested by data lineage? Because copied sources do not add support. What should be done with an unresolved alternative explanation? Record it and lower confidence. Why must reputation never become an identity claim? Because reputation attaches to objects, not people.

Finally, connect this note to the rest of the module. Every source covered here produces indicators. [[RIPE-NCC]], [[ARIN]], and [[APNIC]] produce allocation facts. [[BGPtools]] produces routing views. [[AbuseIPDB]], [[VirusTotal-OSINT]], and [[GreyNoise]] produce reputation signals. None of them alone completes an investigation. The analyst combines them, tests independence, seeks alternatives, and writes a qualified conclusion. That is the whole method.

One more habit strengthens the method. Write the source type next to every number in the evidence table. A score, a count, and a timestamp are different kinds of values. A score is a provider summary. A count is an observation by reporters or vendors. A timestamp is a platform record. Mixing them in one column invites the reader to treat them as equivalent. Separate columns make the differences visible.

A related habit is to state the question before listing the numbers. Reputation data is only meaningful relative to a question. A high score matters for a triage decision. It matters much less for a claim about identity. Writing the question first prevents the data from driving the conclusion.

## Summary

Reputation is a summarized signal from past reports or observations. Proof requires verified evidence that directly supports a claim. Treat scores and labels as indicators. Trace source independence, look for alternative explanations, corroborate with unrelated sources, and state confidence explicitly. Never convert a network-level indicator into a claim about a person.

## References

- [NIST SP 800-61 — Computer Security Incident Handling Guide](https://csrc.nist.gov/publications/detail/sp/800-61/rev-2/final) — NIST. Accessed 2026-11-27.
- [AbuseIPDB API documentation](https://docs.abuseipdb.com/) — AbuseIPDB. Accessed 2026-11-27.
- [VirusTotal API v3 documentation](https://docs.virustotal.com/reference/overview) — VirusTotal. Accessed 2026-11-27.
- [GreyNoise API documentation](https://docs.greynoise.io/) — GreyNoise Intelligence. Accessed 2026-11-27.
- [RFC 4086 — Randomness Requirements for Security](https://www.rfc-editor.org/rfc/rfc4086) — IETF. Accessed 2026-11-27.
- [Source reliability and information verification](01-OSINT-Fundamentals/Source-Reliability.md) — This vault. Accessed 2026-11-27.
- [Confidence levels](01-OSINT-Fundamentals/Confidence-Levels.md) — This vault. Accessed 2026-11-27.
- [RFC 5737 — IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. Accessed 2026-11-27.
