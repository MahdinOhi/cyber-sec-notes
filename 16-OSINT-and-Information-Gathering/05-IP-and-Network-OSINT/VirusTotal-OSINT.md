---
title: VirusTotal OSINT
aliases:
  - VirusTotal
  - VT IP lookup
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

# VirusTotal OSINT

> [!info]+ Key idea
>
> VirusTotal aggregates results from many security products and publishes them for public IP, domain, URL, and file lookups. Its detection counts are a useful indicator, but a multi-engine verdict is still a collection of vendor opinions, not proof of malicious activity.

## 1. Fundamentals

VirusTotal is a public service owned by Google. It accepts files, URLs, domains, and IP addresses and returns results from many antivirus and security vendors. For an IP address, the service reports how many participating engines classified the address as malicious, suspicious, harmless, or undetected. It also adds its own data, such as community votes, network ownership, and observed resolutions.

The key output for IP research is the analysis summary. It is usually shown as counts, such as a number of engines marking the address malicious and a number marking it undetected. A common mistake is to read those counts as a vote of certainty. They are not. Each vendor uses its own data and heuristics. Several vendors may share a common upstream feed, so their agreement is not independent. A high malicious count is a strong signal to investigate. It is not a verdict.

VirusTotal also shows an `as_owner` field, which names the Autonomous System (AS) operator that owns the network. The `country` field gives a country code. The `categories` field reflects community votes about the type of site or service. The `reputation` value is a community-driven score. The service lists recent URLs and samples associated with the address. These relationships can be valuable leads when studying infrastructure that supports a public website or a malware campaign.

Access is available through a web interface and an API (Application Programming Interface). The public API requires an API key and enforces strict rate limits. Paid tiers provide higher limits and additional features. The exact limits change, so an investigator must read the current documentation. Respecting the limits is part of responsible use.

Why use VirusTotal in OSINT (open-source intelligence)? It adds a second and independent view to reputation research. If a community service such as [[AbuseIPDB]] reports abuse and VirusTotal also shows detections, the finding is stronger. If they disagree, the conflict is informative. VirusTotal is also useful for domains and URLs, which makes it a bridge between network research and web research.

The service launched in the mid-2000s and was acquired by Google in 2012. Its original purpose was to let a user check a suspicious file against many antivirus products without installing them all. That origin explains the design. The service is an aggregator, not a laboratory that performs original analysis. It displays what its contributors report. Over time it added URLs, domains, and IP addresses, along with community features and graph relationships. Knowing this history prevents a common error. An investigator should not describe a VirusTotal verdict as an independent laboratory finding. It is a compiled set of contributor verdicts.

Aggregation has a clear benefit. It saves time and exposes disagreement between vendors. It also has a clear cost. The service cannot validate the quality of every contributor. A vendor with a broad blocklist may flag many addresses that other vendors consider harmless. A vendor with narrow rules may miss real threats. The counts reflect this mix. An investigator who compares the per-vendor results gains more insight than one who reads only the summary counts.

> [!note]+ Terminology note
>
> An engine is a security product that contributes a verdict. A verdict is the classification that the engine returns, such as malicious or harmless. An aggregation service such as VirusTotal collects many verdicts and displays them together. Aggregation reduces the cost of checking many products but does not remove the limits of each product.

## 2. Technical Internals

For IP addresses, VirusTotal exposes a REST API. REST is a style of web API where the URL identifies a resource and the HTTP method describes the action. Version 3 of the API uses the header `x-apikey` for authentication. The main IP endpoint is `https://www.virustotal.com/api/v3/ip_address/{ip}`. A successful response is JSON (JavaScript Object Notation).

Important response fields include:

- `data.id`: the IP address.
- `data.attributes.last_analysis_stats`: counts for malicious, suspicious, undetected, harmless, and timeout.
- `data.attributes.last_analysis_results`: a per-vendor dictionary with each engine's category and result.
- `data.attributes.last_analysis_date`: a Unix timestamp for the most recent analysis.
- `data.attributes.as_owner` and `data.attributes.asn`: network operator information.
- `data.attributes.country`: a country code.
- `data.attributes.reputation`: a community-driven score.
- `data.attributes.categories`: community labels for the service type.
- `data.attributes.total_votes`: counts of harmless and malicious votes.

VirusTotal also supports relationships. A relationship is a link between the IP and other objects, such as URLs, domains, or files that were seen communicating with it. The endpoint form is `/api/v3/ip_address/{ip}/relationships/{relationship}`. Relationships are leads. They show that an association was observed. They do not explain the association.

The per-vendor results deserve attention. Two engines can both say malicious for different reasons. One may use a blocklist, while another uses behavior from a sandbox. A sandbox is an isolated environment where a file or URL is executed safely for analysis. Agreement from different mechanisms is more valuable than agreement from the same feed. Investigators can inspect the vendor name and the result string to understand the basis, but the detailed reasoning is usually not public.

The `last_analysis_stats` object contains five categories. `malicious` means a vendor classified the object as harmful. `suspicious` means a vendor saw something unusual but did not commit to a verdict. `undetected` means a vendor found nothing of concern. `harmless` means a vendor explicitly classified the object as safe. `timeout` means the analysis did not finish in time. A timeout is not a clean result. It is a missing observation. An investigator should count timeouts separately and avoid treating them as harmless.

The `total_votes` and `categories` fields come from the community. A user can vote an address harmless or malicious and assign a category such as hosting, gambling, or education. These values are opinions. They can help a researcher form a question, but they should not be reported as findings. The `reputation` score is also community-driven. It is useful as a rough signal and weak as evidence. Keep all three fields in a separate part of the evidence table from verified facts.

The timestamp is critical. An analysis from years ago may not reflect the current state of an address. VirusTotal analyses are triggered when someone submits the object or when the service refreshes it. An address can change hands or change behavior between analyses. Record `last_analysis_date` in every evidence record and convert it to a human-readable date.

The following Mermaid diagram shows how an IP lookup becomes an OSINT indicator.

```mermaid
flowchart TD
  A["Investigator has an IP address"] --> B["Submit to VirusTotal API"]
  B --> C["Service returns per-vendor verdicts"]
  C --> D["Service returns ownership and votes"]
  D --> E["Read last_analysis_stats and date"]
  E --> F["Inspect relationships for leads"]
  F --> G["Corroborate with registry and other sources"]
  G --> H["Record source and time"]
```

The diagram ends with corroboration. VirusTotal is one source. Its value grows when it agrees with an independent source and shrinks when it stands alone.

Rate limits are enforced per key. A 429 status means too many requests. The correct response is to slow down and cache. VirusTotal also asks users not to automate aggressive submissions. Bulk research should use official data products rather than repeated API calls.

## 3. Verification and Analysis

The central rule is that detection counts are indicators. Analysis should separate four layers. Observed facts are the literal counts, fields, and timestamp returned by the API. Source claims are the vendor verdicts and community votes. Corroborated findings appear when independent sources agree, such as a registry record, a second reputation service, and a public report. Analytical assessments are inferences, such as "this address is part of infrastructure used by a malicious campaign." Unverified assumptions must be labelled.

Several limits shape interpretation. First, vendor coverage is uneven. Some vendors specialize in malware files, while others specialize in URLs or network reputation. Their verdicts for an IP may not be comparable. Second, shared feeds create correlated verdicts. Ten engines that use the same blocklist are effectively one source. Third, community votes can be wrong or manipulated. A vote is an opinion, not evidence. Fourth, analysis dates can be old. A stale analysis may describe a different operator.

False positives appear when an address is shared. A cloud provider, a virtual private network (VPN) service, or a mail gateway can host many customers. Detections associated with one customer attach to the shared address. A later customer inherits the record. The `as_owner` field can reveal this situation. If the owner is a large hosting network, lower the confidence in any assessment about a specific user.

False negatives are equally important. An address with zero detections may simply be new, or no vendor may have submitted it recently. Zero detections never mean safe. The correct statement is that no participating engine flagged the address in the latest analysis. That statement is precise and defensible.

Circular reporting is a subtle risk. It happens when several sources appear to agree because they all copied the same original claim. In VirusTotal, several engines may rely on one blocklist. Their matching verdicts look like independent confirmation but are not. The same risk appears when a news article and a blog both cite a single reputation page. To test independence, trace each source back to its data origin. If two paths converge on the same upstream feed, count them as one source. This test is described in the source reliability material in `01-OSINT-Fundamentals/`.

Another consideration is the object type. A verdict about a file does not transfer to an IP address, and a verdict about a URL does not transfer to a domain. Relationships show associations, not identity of behavior. An investigator who follows a relationship from an IP to a domain must treat the domain as a new object with its own analysis and date. Carrying a verdict across objects is a common analytical error.

When sources conflict, record both. If VirusTotal shows several detections and a noise-focused service shows benign scanning, both observations may be true. The address may be a mass scanner that some vendors flag. Explain the possible cause and lower confidence. Do not force agreement.

> [!warning]+ Privacy boundary
>
> VirusTotal data describes network objects and public artifacts. Use it to study infrastructure, not to identify or target people. Do not upload private documents or files containing personal data. Do not submit content you are not authorized to share. Public submission may reveal that an investigator is studying a topic.

### A worked organizational example

Consider a safe classroom scenario. A public university wants to understand why one of its public web addresses appears in security alerts. An investigator queries VirusTotal and sees a small number of malicious detections, a large number of undetected results, and an analysis date from the previous day. The `as_owner` field matches the university's provider. The community categories describe the site as educational.

The correct finding is narrow. The latest analysis shows a minority of engines flagging the address. The address belongs to the expected network. The site is categorized as educational by community votes. The investigator does not claim that the university is malicious. They check the vendor results and find that one detection refers to a hosting reputation rather than specific content. They then compare with a community abuse service. With no corroboration of harmful activity, the assessment remains low confidence. This example shows how per-vendor detail prevents a misleading conclusion.

### Common mistakes and misconceptions

| Mistake | Why it is wrong | Better practice |
|---|---|---|
| Reading counts as probability of malice | Counts are vendor verdicts | Call them detection counts |
| Ignoring the analysis date | Results can be stale | Record `last_analysis_date` |
| Treating community votes as evidence | Votes are opinions | Report votes separately |
| Assuming zero detections means safe | Coverage is uneven | Say no engine flagged it |
| Uploading private files | Submission is public | Use only authorized public material |

## 4. Practical Implementation

The examples use the documented version 3 API with a placeholder key and a single request each.

### 4.1 Query an IP with curl

The objective is to retrieve the analysis summary for an address. `curl` is a command-line transfer tool available on Linux, macOS, and modern Windows. An API key must be obtained from the provider.

```bash
# Replace API_KEY with your own key. Address is from RFC 5737.
curl -sS -H "x-apikey: API_KEY" \
  "https://www.virustotal.com/api/v3/ip_address/192.0.2.10" | python3 -m json.tool
```

The `x-apikey` header authenticates the request. Expected output is a JSON object with `data`, `id`, and `attributes`. Inside `attributes`, the `last_analysis_stats` object holds the counts. A 401 error means the key is invalid. A 429 error means the rate limit was reached. A 404 error means the address has no record, which is common for documentation addresses.

### 4.2 Parse the summary with Python

The objective is to build a compact evidence record. Install the dependency with `python3 -m pip install requests`.

```python
import datetime
import requests

api_key = "REPLACE_WITH_YOUR_KEY"
ip = "192.0.2.10"  # RFC 5737 documentation address
url = f"https://www.virustotal.com/api/v3/ip_address/{ip}"
headers = {"x-apikey": api_key}

response = requests.get(url, headers=headers, timeout=15)
response.raise_for_status()
attrs = response.json()["data"]["attributes"]

stats = attrs.get("last_analysis_stats", {})
print("address:", ip)
print("malicious:", stats.get("malicious"))
print("suspicious:", stats.get("suspicious"))
print("undetected:", stats.get("undetected"))
print("owner:", attrs.get("as_owner"))
print("country:", attrs.get("country"))
ts = attrs.get("last_analysis_date")
if ts:
    print("last analysis:", datetime.datetime.fromtimestamp(ts).isoformat())
```

`requests.get` sends the query. `raise_for_status` stops on an HTTP error. `datetime.fromtimestamp` converts the Unix timestamp. The prints create a structured record. Common errors are 401, 404, and 429. Cache results and add delays in a batch job.

### 4.3 Read per-vendor results in PowerShell

The objective is to list which vendors contributed detections. `Invoke-RestMethod` parses JSON automatically.

```powershell
$headers = @{ "x-apikey" = "REPLACE_WITH_YOUR_KEY" }
$uri = "https://www.virustotal.com/api/v3/ip_address/192.0.2.10"
try {
    $response = Invoke-RestMethod -Uri $uri -Headers $headers -TimeoutSec 15
    $results = $response.data.attributes.last_analysis_results
    $results.PSObject.Properties |
        Where-Object { $_.Value.category -eq "malicious" } |
        Select-Object Name, @{N="Result";E={$_.Value.result}}
} catch {
    Write-Warning "Request failed: $($_.Exception.Message)"
}
```

`PSObject.Properties` iterates over the vendor dictionary. The filter keeps only malicious verdicts. `Select-Object` prints the vendor name and result string. The `try` and `catch` block handles errors. This view helps identify correlated vendors.

### 4.4 Record the evidence

Save the raw JSON with a timestamp and the exact endpoint URL. Record the key identifier, not the key value. Never place an API key in a shared document. Code validation status: NOT_TESTED. Output shown here is illustrative syntax, not captured data.

## 5. Advanced Topics

Advanced work uses VirusTotal as one node in a broader graph. Relationships can connect an IP to domains, URLs, and files. A researcher can follow these links to map infrastructure that supports a public service. Each link is an observed association. It is not proof of control or intent. Correlate with registry data and public documentation before drawing conclusions.

RPKI (Resource Public Key Infrastructure) and routing data provide independent checks. If VirusTotal names an AS owner and a routing service shows the same origin ASN, the two sources corroborate the network association. If they differ, the address may be announced by a provider rather than the registered holder. Record the discrepancy and investigate.

Automation limits are strict on public API keys. A script must cache results, add delays, and identify itself where possible. If a large dataset is needed, use official data products instead of thousands of live requests. Aggressive automation can exhaust a key and harm a shared service.

Enterprise self-audit is a clean defensive use case. An organization can check its own domains, URLs, and public IP addresses for detections. A flagged public download may indicate a false positive or a real problem. A flagged outbound address may prompt a review of that host. This use is authorized and avoids any concern about targeting third parties.

OPSEC (operational security) deserves attention. Submissions to public services may become visible to others. An investigator who uploads a file could reveal what they are studying. Use only public or owned material. Keep API keys out of source control. Use a dedicated research account that is separate from personal accounts. Rotate a key if it appears in a log or a shared file.

Historical tracking adds another layer. Recording detection counts over time can show whether a verdict is stable or changing. A rise may follow a new campaign. A fall may follow a cleanup or a stale analysis refresh. Each observation needs a timestamp. Without it, a trend cannot be reconstructed.

Review questions reinforce the method. Why are per-vendor results more informative than summary counts? Because they reveal which mechanisms produced the verdicts. Why must `last_analysis_date` be recorded? Because an analysis is a snapshot and can become stale. What does a timeout mean? It means the vendor produced no verdict in time, not that the object is safe. How should community votes be reported? As opinions, separate from verified facts.

Another advanced practice is to compare detection counts across related addresses in the same prefix. If one address has many detections and its neighbours have none, the pattern may point to a specific host. If every address in a hosting prefix has detections, the pattern more likely reflects the provider's reputation. This comparison uses context to reduce false attribution. It is a network-level technique and does not identify people.

Finally, keep conclusions precise. Write "VirusTotal reported X malicious and Y undetected verdicts in the analysis dated Z." Avoid writing "the address is malware." The first statement is verifiable. The second confuses a network identifier with a file. This discipline is developed further in [[Reputation-vs-Proof]].

## Summary

VirusTotal aggregates verdicts from many security vendors and adds ownership, community, and relationship data. Detection counts are useful indicators with important limits. Check the analysis date, inspect per-vendor results, note shared infrastructure, and corroborate with independent sources. Use only authorized public material and respect rate limits.

## References

- [VirusTotal official website](https://www.virustotal.com/) — Google. Accessed 2026-11-27.
- [VirusTotal API v3 documentation](https://docs.virustotal.com/reference/overview) — VirusTotal. Accessed 2026-11-27.
- [VirusTotal IP address API reference](https://docs.virustotal.com/reference/ip-info) — VirusTotal. Accessed 2026-11-27.
- [VirusTotal FAQ](https://www.virustotal.com/gui/about) — VirusTotal. Accessed 2026-11-27.
- [Google Cloud — VirusTotal overview](https://cloud.google.com/security/products/virustotal) — Google Cloud. Accessed 2026-11-27.
- [NIST SP 800-61 — Computer Security Incident Handling Guide](https://csrc.nist.gov/publications/detail/sp/800-61/rev-2/final) — NIST. Accessed 2026-11-27.
- [RFC 5737 — IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. Accessed 2026-11-27.
