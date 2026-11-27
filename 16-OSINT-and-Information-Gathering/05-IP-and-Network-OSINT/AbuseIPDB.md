---
title: AbuseIPDB
aliases:
  - Abuse IP Database
  - IP Abuse Confidence Score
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

# AbuseIPDB

> [!info]+ Key idea
>
> AbuseIPDB is a community database where people report IP addresses they associate with abusive activity. Its confidence score summarizes report density and recency, but it is an indicator built from user claims, not proof that an address is malicious.

## 1. Fundamentals

AbuseIPDB is a public service that collects reports about IP addresses. A report says that an observer saw activity from an address and classified it in a category, such as brute-force login attempts, spam, port scanning, or web application attacks. The service publishes a web interface for manual lookups and an API (Application Programming Interface) for automated queries. An API is a defined way for software to request data from a service.

The core output is the abuse confidence score. It is a number from 0 to 100. A higher number means the address has more recent reports from more reporters. A score of 0 means no reports were found in the queried window. A score of 100 means the service considers the reporting pattern very strong. The score is a summary of submissions, not a measurement of maliciousness. This distinction is the most important idea in the note.

Reports include several fields. The category identifies the type of activity. The comment is a short description written by the reporter. The reported date records when the activity was observed. The reporter country gives a rough origin of the submission. The total report count shows how many reports exist for the address. The `lastReported` value shows the most recent report.

AbuseIPDB is useful in OSINT (open-source intelligence) for a narrow purpose. It answers the question: "Have people reported this address, and when?" It does not answer "Is this address malicious?" It does not answer "Who operates this address?" and it does not answer "Where is the user?" Those questions require registry data, routing data, and independent telemetry.

The service offers free and paid API tiers. Free tiers have daily and per-minute limits. The exact limits change over time, so an investigator must read the current pricing and API documentation before building a script. Respecting these limits is part of responsible use. A public database depends on its community, and aggressive queries harm every user.

The project grew out of a practical problem. Security teams saw the same addresses in their logs and had no simple way to share that observation. A centralized list of reports made the pattern visible. The model has a strength and a weakness. The strength is breadth. Many observers contribute, so an address that attacks many networks is likely to appear. The weakness is uneven quality. A report written by a careful analyst and a report generated automatically by a noisy tool carry the same category label. The score cannot tell the two apart. An investigator who understands this origin story will read the result with the right level of caution.

Categories deserve a closer look. Common categories include brute force, spam, port scanning, web application attack, phishing, and denial of service. A category describes what the reporter believed they saw. It is not a verified classification. One reporter may label a vulnerability scan as a web application attack. Another may label the same traffic as port scanning. Category counts in the response are therefore a rough signal. They help a researcher decide which secondary checks to run. They do not establish a fact.

> [!note]+ Terminology note
>
> A false positive is a result that flags something as suspicious when it is not. In reputation data, a false positive appears when a legitimate address is reported incorrectly or when shared infrastructure causes an innocent user to inherit another user's reputation. False positives are common in IP reputation work.

## 2. Technical Internals

To interpret an AbuseIPDB result, an investigator must know how the data is produced.

The database is community-driven. Users submit reports through the website or the API. Each report contains an IP address, one or more category codes, a comment, and a timestamp. The service stores the report and updates the aggregate score for that address. Some reports are submitted automatically by security tools such as web application firewalls or intrusion detection systems. Automated reporting increases volume but can also increase low-quality data.

The confidence score is derived from several inputs. The number of reports matters. The age of the reports matters because recent reports weigh more. The number of distinct reporters matters because many reports from one source are weaker than reports from many sources. The exact formula is documented only at a high level by the provider. An investigator should not pretend to know the precise weighting. The safe statement is that the score reflects reporting activity, not verified guilt.

The check API is the main query interface. Version 2 is reached at `https://api.abuseipdb.com/api/v2/check`. The request uses an API key in the `Key` header and accepts `application/json`. Common parameters are:

- `ipAddress`: the address to check.
- `maxAgeInDays`: how many days of reports to include.
- `verbose`: whether to include individual reports in the response.

A report endpoint also exists at `/api/v2/report`. It is intended for verified abuse observations. Submitting inaccurate reports degrades the database. An investigator should never use it to test the API with fabricated data.

The response contains fields such as `ipAddress`, `isPublicAddress`, `abuseConfidenceScore`, `lastReportedAt`, `totalReports`, `numDistinctUsers`, and `usageType`. The `usageType` field is especially useful. It can indicate fixed line, mobile, hosting, proxy, or VPN usage. A hosting or proxy classification explains why an address may carry reports from many unrelated users. It is a strong alternative explanation for a high score.

The following Mermaid diagram shows how a report becomes a score and then an OSINT indicator.

```mermaid
flowchart TD
  A["Observer sees suspicious activity"] --> B["Observer submits a report"]
  B --> C["Service stores category and time"]
  C --> D["Service aggregates reports"]
  D --> E["Service publishes confidence score"]
  E --> F["Investigator queries the API"]
  F --> G["Read score, age, and usage type"]
  G --> H["Treat result as an indicator"]
  H --> I["Corroborate with other sources"]
```

The diagram ends with corroboration. That step is not optional. Without it, a score is a single-source claim.

Rate limits are enforced by the provider. A 429 status means too many requests. The correct response is to slow down, cache results, and use the bulk data feed if a large dataset is needed. AbuseIPDB publishes a bulk list for authorized use. Bulk data has a clear capture time, which makes a report reproducible.

The `isPublicAddress` field is a small but useful guard. Private address ranges such as `192.168.0.0/16` and `10.0.0.0/8` cannot be routed on the public Internet. If a query returns a private address, the input may be an internal log value rather than a public address. The investigator should stop and fix the input instead of interpreting the result. This guard prevents a basic but common error in log analysis.

The `verbose` parameter changes the shape of the response. With verbose enabled, the response includes individual reports with dates, categories, and comments. This detail helps an investigator judge report quality. Several well-written reports from distinct observers are more useful than a large number of terse automated reports. Comments can also reveal an alternative explanation, such as a misconfigured mail server. The trade-off is a larger response and possible additional API cost. Use verbose mode for a small number of important addresses, not for a bulk sweep.

## 3. Verification and Analysis

The guiding rule is that reputation is not proof. A score is a summary of reports. Reports are claims from observers. Claims can be wrong, stale, or misleading.

Analysis should separate four layers. Observed facts are the literal fields returned, with the query time. Source claims are the individual reports and their categories. Corroborated findings appear when independent sources agree, such as a second reputation service, a public news report, or the investigator's own authorized telemetry. Analytical assessments are inferences such as "this address is likely part of a shared hosting range." Unverified assumptions must be labelled.

False positives arise in several ways. Shared infrastructure is the most common. A cloud provider, a VPN service, or a mobile carrier may assign one address to many users over time. Reports about one user stick to the address and affect later users. A home router with an exposed service may generate reports without its owner's knowledge. A security tool may misclassify normal scanning from a research probe. A compressed or cached report may lack context.

Another source of error is the reporting window itself. An address may have a high lifetime score but no recent reports. The activity that generated the reports may have stopped years ago. A query with a long window will still show a high score and may lead an investigator to a wrong conclusion. The reverse also happens. A new address may have a low score simply because few people have seen it. Low score never means safe. It only means few or no reports in the chosen window.

Reporter concentration is a third issue. If most reports come from one organization, the score reflects that organization's view. A disagreement between two large reporters may cancel out in the aggregate. Verbose output reveals this pattern. An investigator who sees one dominant reporter should treat the score as a single-source claim and look for independent evidence. This is the same principle used in source reliability assessment in `01-OSINT-Fundamentals/`.

Recency matters more than total count. An address with twenty reports from five years ago is less interesting than an address with three reports from the last week. The `maxAgeInDays` parameter lets an investigator control this window. Choosing a short window reduces stale noise. Choosing a long window may reveal a long-running pattern. State the window in the evidence record so the result can be interpreted.

The `usageType` field supports alternative explanations. If an address is classified as hosting or proxy, a high score may reflect shared use rather than a single malicious actor. This is a critical check before writing any strong conclusion. A report that says "the address has a high abuse score" is factual. A report that says "the operator is malicious" is not supported by the score alone.

When sources conflict, record the conflict. If AbuseIPDB shows a high score but a second service shows nothing, both values belong in the evidence table. Explain possible reasons, such as different collection windows or different communities of reporters. Lower the confidence level. Do not delete a result because it is inconvenient.

> [!warning]+ Privacy boundary
>
> AbuseIPDB reports are about IP addresses, which are network identifiers. Use them to assess infrastructure, not to accuse or locate individuals. Never treat an address as proof of a person's identity. Do not submit reports about systems you do not own or monitor, and never fabricate reports.

### A worked organizational example

Imagine a safe classroom scenario. A public library website sees repeated failed login attempts from an address. An investigator queries AbuseIPDB and finds a confidence score of 85 with several reports in the last month, all classified as brute force. The `usageType` field says hosting provider.

The correct finding has two parts. First, the address has a recent reporting history for brute-force attempts. Second, the address belongs to a hosting range, so the reports may describe many different customers over time. The investigator then checks the registry to identify the hosting provider and compares with a second reputation source. If both sources agree on recent activity, confidence rises. The investigator still does not claim to know a person's identity. The report describes an address and a pattern, with the shared-infrastructure limitation stated clearly.

### Common mistakes and misconceptions

| Mistake | Why it is wrong | Better practice |
|---|---|---|
| Treating the score as probability of malice | It summarizes reports | Call it a reporting indicator |
| Ignoring the age of reports | Old reports can be irrelevant | Set and record `maxAgeInDays` |
| Ignoring `usageType` | Shared hosting explains many flags | Check the usage classification |
| Claiming a person from an address | Addresses are network identifiers | Report at the network level |
| Submitting fabricated test reports | It degrades a public database | Use read-only checks for learning |

## 4. Practical Implementation

The examples use the documented version 2 API with a placeholder key. They make a single request each.

### 4.1 Query the API with curl

The objective is to retrieve the abuse record for an address. `curl` is a command-line transfer tool available on Linux, macOS, and modern Windows. An API key must be obtained from the provider.

```bash
# Replace API_KEY with your own key. The address is a documentation example.
curl -sS -G "https://api.abuseipdb.com/api/v2/check" \
  -H "Key: API_KEY" \
  -H "Accept: application/json" \
  --data-urlencode "ipAddress=192.0.2.10" \
  --data-urlencode "maxAgeInDays=30" | python3 -m json.tool
```

`-G` places the data fields in the query string. The `Key` header authenticates the request. `--data-urlencode` handles special characters safely. `maxAgeInDays=30` limits the window. Expected output is a JSON object with `ipAddress`, `abuseConfidenceScore`, `totalReports`, `lastReportedAt`, and `usageType`. A 401 error means the key is missing or invalid. A 429 error means the rate limit was reached.

### 4.2 Parse the result with Python

The objective is to extract the fields needed for an evidence table. Install the dependency with `python3 -m pip install requests`.

```python
import requests

api_key = "REPLACE_WITH_YOUR_KEY"
url = "https://api.abuseipdb.com/api/v2/check"
headers = {"Key": api_key, "Accept": "application/json"}
params = {"ipAddress": "192.0.2.10", "maxAgeInDays": 30}

response = requests.get(url, headers=headers, params=params, timeout=15)
response.raise_for_status()
data = response.json().get("data", {})

print("address:", data.get("ipAddress"))
print("score:", data.get("abuseConfidenceScore"))
print("reports:", data.get("totalReports"))
print("last reported:", data.get("lastReportedAt"))
print("usage type:", data.get("usageType"))
```

`requests.get` sends the query with headers and parameters. `raise_for_status` stops on an HTTP error. `.json()` parses the response. The prints create a compact evidence record. Common errors are 401 for a bad key, 429 for rate limits, and 422 for an invalid address. Cache results so the same address is not queried repeatedly.

### 4.3 Handle rate limits in PowerShell

The objective is to make a respectful query and handle a 429 response. `Invoke-WebRequest` exposes the status code.

```powershell
$headers = @{ Key = "REPLACE_WITH_YOUR_KEY"; Accept = "application/json" }
$uri = "https://api.abuseipdb.com/api/v2/check?ipAddress=192.0.2.10&maxAgeInDays=30"
try {
    $result = Invoke-WebRequest -Uri $uri -Headers $headers -TimeoutSec 15
    ($result.Content | ConvertFrom-Json).data | Select-Object ipAddress, abuseConfidenceScore, totalReports
} catch {
    Write-Warning "Request failed: $($_.Exception.Message)"
}
```

The `try` and `catch` block prevents a script from stopping on an error. `ConvertFrom-Json` parses the body. `Select-Object` chooses key fields. If the provider returns a 429, the warning is shown and the script continues. In a batch job, the correct action is to back off and resume later.

### 4.4 Record the evidence

Save the raw JSON response with a timestamp. Record the exact URL, the query parameters, and the account used. A hash of the saved file supports later review. Never edit the saved response. This practice is described in `10-Reporting-and-Operational-Security/`. Code validation status: NOT_TESTED. Output shown here is illustrative syntax, not captured data.

## 5. Advanced Topics

Advanced use of AbuseIPDB treats the API as one input in a triage workflow. A typical workflow starts with an address seen in logs, queries the registry for the holder, queries AbuseIPDB for reporting history, queries a scanner-noise service such as [[GreyNoise]] to see if the activity is mass scanning, and queries an aggregate service such as [[VirusTotal-OSINT]] for a second view. Agreement across sources raises confidence. Disagreement becomes a documented question.

Automation limits are real. Free tiers restrict daily and per-minute requests. A script that processes many addresses must cache results, add delays, and use a descriptive `User-Agent`. If a large dataset is needed, use the published bulk feed. Bulk data has a clear capture time and is easier to archive. Aggressive polling can exhaust a key and harm a shared service.

API costs matter in professional work. Paid tiers allow more requests and additional features. An investigator should estimate the request volume before choosing a tier. A one-time classroom exercise needs the free tier. A continuous monitoring program may need a paid plan. Document the tier and the date of the documentation that described it, because limits change.

Enterprise self-audit is a defensive use case. An organization can check its own public addresses for abuse reports. A high score on an address used by outbound email may explain delivery problems. A report about a compromised host may prompt an investigation. This use is fully authorized and avoids all concerns about targeting third parties. It is a good first exercise for learners.

OPSEC (operational security) applies to reputation queries. Query patterns can reveal what an investigator is studying. Use a dedicated research account and keep it separate from personal accounts. Do not paste API keys into shared documents or public code repositories. Rotate a key if it is exposed. These habits protect both the investigation and the service provider.

Historical tracking adds depth. Recording scores over time can show whether an address has a persistent reporting pattern or a short burst. A burst may follow a temporary compromise. A persistent pattern may reflect a long-running service. Both are observations. Neither proves an underlying cause without supporting evidence. Store each observation with a timestamp and the query window.

Review questions help consolidate the method. What does a confidence score of zero mean? It means no reports were found in the selected window, not that the address is safe. Why does `usageType` matter? Because shared hosting and proxy ranges produce reports from many unrelated users. Why record `maxAgeInDays`? Because the same address can have different scores for different windows. How should a conflict with another service be handled? Record both values, explain the possible cause, and lower confidence.

A final advanced consideration is the difference between detection and attribution. Reputation data can help detect a pattern. It cannot attribute that pattern to a person or an organization without additional evidence. Attribution requires registry data, routing data, service records, and often information that is not public. An OSINT report should stay within what public sources can support. When attribution is not possible, say so plainly. This restraint is a mark of professional work, not a weakness.

Finally, keep reports precise. Write "AbuseIPDB returned a confidence score of X with Y reports in the last Z days, usage type hosting." Avoid writing "this address is malicious." The first statement is verifiable. The second is an assessment that needs much more evidence. This discipline is the subject of [[Reputation-vs-Proof]].

## Summary

AbuseIPDB aggregates community reports about IP addresses into a confidence score. The score reflects report volume, age, and distinct reporters. It is an indicator, not proof. Always check report age and usage type, corroborate with independent sources, and respect rate limits and privacy boundaries. Use the data to describe networks and patterns, never to accuse individuals.

## References

- [AbuseIPDB official website](https://www.abuseipdb.com/) — AbuseIPDB. Accessed 2026-11-27.
- [AbuseIPDB API version 2 documentation](https://docs.abuseipdb.com/) — AbuseIPDB. Accessed 2026-11-27.
- [AbuseIPDB FAQ](https://www.abuseipdb.com/faq) — AbuseIPDB. Accessed 2026-11-27.
- [AbuseIPDB category definitions](https://docs.abuseipdb.com/#categories) — AbuseIPDB. Accessed 2026-11-27.
- [NIST SP 800-61 — Computer Security Incident Handling Guide](https://csrc.nist.gov/publications/detail/sp/800-61/rev-2/final) — NIST. Accessed 2026-11-27.
- [RFC 5737 — IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. Accessed 2026-11-27.
