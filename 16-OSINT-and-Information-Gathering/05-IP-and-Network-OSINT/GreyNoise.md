---
title: GreyNoise
aliases:
  - GreyNoise Intelligence
  - Noise and RIOT
tags:
  - osint
  - ip-network
  - reputation
  - sources
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# GreyNoise

> [!info]+ Key idea
>
> GreyNoise separates internet-wide scanning noise from targeted activity. It tells an investigator whether an address is seen probing many networks or is associated with more specific behavior, but its classification is a model output and an indicator, not proof.

## 1. Fundamentals

GreyNoise is a security data company and public lookup service. Its central idea is a distinction between noise and targeted activity. Noise is traffic that an address sends to many networks at once. Examples include mass port scans, automated vulnerability scans, and wide crawling. Targeted activity is traffic that appears directed at a smaller set of systems. Many security alerts are caused by noise. An investigator who can recognize noise avoids wasting time on irrelevant leads.

The service operates a network of sensors that observe inbound traffic across the Internet. Because the sensors are spread widely, the company can see whether the same address is touching many unrelated networks. An address that appears in many places at once is likely doing mass scanning. An address that appears only in one place may be targeted or may simply be a normal user. GreyNoise publishes this view through a web interface and an API (Application Programming Interface).

Three labels appear in most lookups. `noise` is a boolean value that says whether the address was observed scanning broadly. `riot` is a boolean value that says whether the address belongs to the RIOT list. RIOT stands for Rule It Out Trusted. The RIOT list contains infrastructure that is known to be benign, such as search engine crawlers, uptime monitors, and public research scanners. The idea is to let an analyst rule out these sources quickly. `classification` is a broader label such as benign, malicious, or unknown.

A fourth field, `last_seen`, gives the most recent observation. Recency matters because scanning behavior changes. An address that was noisy last year may be quiet today. An address that was quiet may have been reused. Record `last_seen` with every result.

Why does GreyNoise matter in OSINT (open-source intelligence)? It answers a different question from other reputation sources. [[AbuseIPDB]] answers "have people reported this address?" [[VirusTotal-OSINT]] answers "have vendors flagged this address?" GreyNoise answers "is this address part of background internet scanning?" Those are three different questions. An address can be flagged by a vendor and still be harmless noise. An address can be quiet in reputation databases and still be involved in targeted activity. Using all three reduces error.

The name captures the idea. Security data is often described as black or white, meaning clearly malicious or clearly safe. Most internet traffic is grey. It is automated, ambiguous, and not directed at any one target. GreyNoise was founded to bring order to that grey area. Its value is not a better list of bad addresses. Its value is the ability to say that a large share of alert traffic is background noise so that an analyst can focus on what remains.

This matters for a student of OSINT because it changes how a question is framed. Instead of asking "is this address bad?", the better question is "what kind of behavior has been observed from this address?" A scanner can be harmless in intent and still produce a real alert. A benign crawler can trigger a rule. A malicious address can be quiet in a database while active in targeted traffic. Precise questions produce precise answers.

> [!note]+ Terminology note
>
> A sensor is a system that observes traffic without acting on it. GreyNoise sensors record inbound connections from across the Internet. They are passive observers. A passive observer does not scan or probe the target in return. This makes the data safe to consult and distinct from active testing.

## 2. Technical Internals

GreyNoise collects data from a distributed sensor network. Each sensor logs inbound connections, including the source address, the destination port, and the time. The company correlates observations across sensors. If the same source address connects to many sensors in a short period, the system classifies it as noise. The exact detection logic is proprietary. An investigator should describe the output as a classification, not as a measurement of intent.

The public API has two commonly used tiers. The community API is reached at `https://api.greynoise.io/v3/community/{ip}` and uses a `key` header. It returns a small set of fields, including `ip`, `noise`, `riot`, `classification`, `name`, `link`, `last_seen`, and `message`. The full API uses a different endpoint and an `x-api-key` header, and it returns richer context. Exact paths and limits can change. Read the current documentation before writing a script.

The two tiers support different jobs. The community API is designed for a quick lookup by an individual investigator. It answers the basic question of whether an address is noise or known benign. The full API is designed for integration into security tools and returns additional detail such as ports, URLs, and scan history. A classroom exercise needs only the community tier. A security operations center may license the full tier. Choose the smallest tier that answers the question, and document which one produced a result.

Sensor coverage is not uniform. Some regions and networks contribute more observations than others. An address active in an area with few sensors may appear quiet even when it is not. This is a coverage limitation, not a flaw in the method. Record the possibility of limited coverage when writing about an `unknown` result. It is one more reason that unknown must never be converted into a clean verdict.

A typical community response is interpreted as follows. If `noise` is true, the address has been seen scanning broadly. If `riot` is true, the address is a known benign service. If `classification` is malicious, the service has associated the address with activity it considers malicious. If `classification` is unknown, the service has insufficient data. Unknown is not the same as harmless. It means no conclusion was reached.

The `name` field often identifies the scanning tool or service, such as a known search engine crawler or a common scanner. A name is a lead. It is not a verified identity of the operator. The `link` field points to the provider's page for the address. The `message` field gives a short human-readable explanation.

The `last_seen` value is a timestamp. An address may be reclassified over time. Store the retrieval time as well as `last_seen`, because the classification itself can change between queries. A report that records both values is reproducible.

The following Mermaid diagram shows how traffic becomes a GreyNoise result.

```mermaid
flowchart TD
  A["Address sends inbound traffic"] --> B["Distributed sensors observe it"]
  B --> C["System correlates across sensors"]
  C --> D{"Seen across many networks"}
  D -->|Yes| E["Label as noise"]
  D -->|No| F["Check RIOT and other signals"]
  F --> G["Assign a classification"]
  E --> G
  G --> H["Investigator queries the API"]
  H --> I["Record result, last_seen, and query time"]
```

The diagram shows that a broad observation leads to a noise label, while other signals lead to a classification. Both paths end with a recorded result. The last step is where the investigator adds context from other sources.

Rate limits apply to both API tiers. A 429 status means too many requests. The correct response is to slow down and cache. Community keys are intended for individual research. Automated bulk work should use an official data product or a properly licensed API tier.

## 3. Verification and Analysis

The guiding rule is that a classification is an indicator. Analysis should separate four layers. Observed facts are the literal field values and timestamps returned by the API. Source claims are the provider's labels and names. Corroborated findings appear when an independent source agrees, such as a registry record, a second reputation service, or the investigator's own authorized logs. Analytical assessments are inferences, such as "this address is likely a mass scanner." Unverified assumptions must be labelled.

The RIOT label deserves care. A RIOT address is known benign infrastructure. That does not mean every connection from it is harmless. A crawler may follow a link into a sensitive area of a site. A monitor may generate unexpected requests. The label describes the source, not the specific request. An investigator should use RIOT to rule out a source from further attention, not to declare an entire event harmless.

The opposite error is treating `noise` as a dismissal. A mass scanner may still find a real vulnerability. Noise means the activity is not targeted at the investigator's organization specifically. It does not mean the activity has no security value. If a noisy address successfully exploited a system, the noise label is irrelevant to that impact. Record the label and then assess the actual outcome.

An `unknown` classification is common. It means the sensors have not seen enough activity to decide. An address may be new, rarely used, or active in a region with limited sensor coverage. Do not convert unknown into benign. The correct statement is that the service has insufficient data.

False positives appear in several ways. A security researcher may run a wide scan from a personal address and be labelled noisy. A compromised home router may join a scanning botnet. A cloud address may be reused by a new customer after the previous customer scanned the Internet. In each case, the label describes observed traffic, not a stable identity. Pair the result with `usageType` or registry data where available.

Time is a dimension of the result. A classification is derived from observations that occurred before `last_seen`. If that value is months old, the label may no longer apply. An address can be reassigned, cleaned, or compromised after the last observation. A careful evidence record stores both the provider's `last_seen` and the investigator's query time. When the two are far apart, the report should say that the classification may be outdated. This is the same freshness discipline used with registration data and vendor analyses.

When sources conflict, record all values. An address can be noisy in GreyNoise and flagged malicious in a vendor aggregation service. Both observations can be true. The vendor may be reacting to the same scanning. Explain this possibility and lower confidence in any claim of targeted attack. Do not force a single narrative.

> [!warning]+ Privacy boundary
>
> GreyNoise data describes network behavior at the infrastructure level. Use it to triage alerts and study scanning patterns. Do not use it to identify, locate, or accuse individuals. Do not attempt to probe or interfere with any observed source. Read-only lookups are within scope.

### A worked organizational example

Consider a safe classroom scenario. A public organization sees a login attempt from an unfamiliar address. An investigator queries GreyNoise and finds `noise` true, `riot` false, `classification` benign, and a `name` that matches a known research scanner. The `last_seen` value is from the same day.

The correct finding is limited. The address is observed scanning broadly and is associated with a known research scanner. The organization's login attempt is consistent with automatic credential testing rather than a targeted campaign. The investigator then checks the organization's own logs and sees that the attempt failed and that many similar attempts arrived from other addresses the same hour. This corroborates the noise interpretation. The investigator does not claim to know who operates the scanner. The report describes a network-level pattern and states that the source is associated with broad scanning.

### Common mistakes and misconceptions

| Mistake | Why it is wrong | Better practice |
|---|---|---|
| Treating RIOT as a guarantee of safety | The label describes the source, not every request | Assess the specific event too |
| Dismissing all noise as harmless | Noisy scans can still succeed | Check impact in your own logs |
| Reading unknown as clean | It means insufficient data | Say the service has no conclusion |
| Assuming a scanner name identifies a person | Names describe tools or services | Report at the network level |
| Using one label as final proof | It is a single-source indicator | Corroborate with independent sources |

## 4. Practical Implementation

The examples use the documented community API with a placeholder key and one request each.

### 4.1 Query the community API with curl

The objective is to retrieve the classification for an address. `curl` is a command-line transfer tool available on Linux, macOS, and modern Windows. A community key must be obtained from the provider.

```bash
# Replace API_KEY with your own key. Address is from RFC 5737.
curl -sS -H "key: API_KEY" -H "Accept: application/json" \
  "https://api.greynoise.io/v3/community/192.0.2.10" | python3 -m json.tool
```

The `key` header authenticates the community API. Expected output is a JSON object with `ip`, `noise`, `riot`, `classification`, `name`, `link`, `last_seen`, and `message`. A 401 error means the key is invalid. A 429 error means the rate limit was reached. A 404 error means the address has no record. Confirm the current endpoint and header names in the provider documentation.

### 4.2 Parse the result with Python

The objective is to produce a compact triage record. Install the dependency with `python3 -m pip install requests`.

```python
import requests

api_key = "REPLACE_WITH_YOUR_KEY"
ip = "192.0.2.10"  # RFC 5737 documentation address
url = f"https://api.greynoise.io/v3/community/{ip}"
headers = {"key": api_key, "Accept": "application/json"}

response = requests.get(url, headers=headers, timeout=15)
response.raise_for_status()
data = response.json()

print("address:", data.get("ip"))
print("noise:", data.get("noise"))
print("riot:", data.get("riot"))
print("classification:", data.get("classification"))
print("name:", data.get("name"))
print("last seen:", data.get("last_seen"))
print("message:", data.get("message"))
```

`requests.get` sends the query. `raise_for_status` stops on an HTTP error. `.json()` parses the body. The prints create a triage record. Common errors are 401, 404, and 429. Cache results so the same address is not queried repeatedly.

### 4.3 Handle errors in PowerShell

The objective is to make a respectful query and continue after a failure. `Invoke-RestMethod` parses JSON automatically.

```powershell
$headers = @{ key = "REPLACE_WITH_YOUR_KEY"; Accept = "application/json" }
$uri = "https://api.greynoise.io/v3/community/192.0.2.10"
try {
    $result = Invoke-RestMethod -Uri $uri -Headers $headers -TimeoutSec 15
    $result | Select-Object ip, noise, riot, classification, last_seen
} catch {
    Write-Warning "Request failed: $($_.Exception.Message)"
}
```

The `try` and `catch` block keeps a batch job running. `Select-Object` chooses the key fields. If the provider returns a 429, the warning is shown and the script continues. In a batch job, back off and resume later.

### 4.4 Compare with another source

A single label is weak. A responsible workflow queries a second service and records both results. For example, compare the GreyNoise classification with the score from [[AbuseIPDB]]. Agreement raises confidence. Disagreement is a prompt to look for an explanation, such as a scanner that some users report as abuse. Record both raw responses with timestamps. Code validation status: NOT_TESTED. Output shown here is illustrative syntax, not captured data.

## 5. Advanced Topics

GreyNoise fits naturally into alert triage. A security team receives an alert from a public-facing service and enriches the source address with three lookups. The registry identifies the holder. GreyNoise says whether the address is broad scanning. A vendor aggregation service says whether others have flagged it. The analyst then decides which alerts deserve attention. This is a defensive workflow and stays within the team's own environment.

The distinction between commodity noise and targeted activity is central. Commodity noise is automated scanning that hits everyone. Targeted activity is directed at a specific organization. A high volume of noise can hide a small number of targeted attempts. An analyst who filters noise too aggressively may miss the targeted traffic. The correct approach is to label noise, not delete it. Keep a record of what was filtered and why.

Automation limits are real. Community keys have strict rates. Scripts should cache results, add delays, and avoid repeated queries. If a team needs continuous enrichment, use an official data feed with appropriate licensing. Bulk data has a capture time and is more reproducible than live lookups.

Historical tracking adds depth. Recording classifications over time can show when an address began scanning or when it changed from benign to malicious. A change may follow a compromise or a reassignment of the address. Each observation needs a timestamp. A timeline of changes is a stronger research output than a single current label.

OPSEC (operational security) applies. Query logs can reveal what an investigator is studying. Use a dedicated research account and keep it separate from personal accounts. Do not paste keys into shared documents or public repositories. Rotate a key if it is exposed. These habits protect the investigation and the provider.

Enterprise self-audit is a clean use case. An organization can check whether its own public addresses appear in the noise or RIOT data. An unexpected classification may indicate a compromised host or a misconfigured service. This use is authorized and avoids concerns about targeting third parties.

Review questions reinforce the method. What does `noise` true mean? The address was observed scanning broadly. What does `riot` true mean? The address is known benign infrastructure. Does `unknown` mean safe? No, it means insufficient data. Why record `last_seen`? Because classifications and behavior change over time.

Finally, keep conclusions narrow. Write "GreyNoise classified this address as noise with a benign label, last seen on date D." Avoid writing "the attacker was a research scanner." The first statement is verifiable. The second adds identity and intent that the source cannot support. This discipline is developed further in [[Reputation-vs-Proof]].

## Summary

GreyNoise distinguishes internet-wide scanning from more specific activity through a distributed sensor network. Its noise, RIOT, and classification fields are useful triage indicators. Treat them as model outputs, not proof. Check `last_seen`, avoid reading unknown as safe, corroborate with independent sources, and respect rate limits and privacy boundaries.

## References

- [GreyNoise official website](https://www.greynoise.io/) — GreyNoise Intelligence. Accessed 2026-11-27.
- [GreyNoise API documentation](https://docs.greynoise.io/) — GreyNoise Intelligence. Accessed 2026-11-27.
- [GreyNoise community API reference](https://docs.greynoise.io/reference/community-api) — GreyNoise Intelligence. Accessed 2026-11-27.
- [GreyNoise blog — Understanding noise and RIOT](https://www.greynoise.io/blog) — GreyNoise Intelligence. Accessed 2026-11-27.
- [NIST SP 800-61 — Computer Security Incident Handling Guide](https://csrc.nist.gov/publications/detail/sp/800-61/rev-2/final) — NIST. Accessed 2026-11-27.
- [RFC 5737 — IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. Accessed 2026-11-27.
