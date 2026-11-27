---
title: APNIC
aliases:
  - Asia Pacific Network Information Centre
  - APNIC Whois
tags:
  - osint
  - ip-network
  - rir
  - sources
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# APNIC

> [!info]+ Key idea
>
> APNIC is the Regional Internet Registry (RIR) for the Asia Pacific region. Its public WHOIS and RDAP data identify the registered holder of an IP prefix or an Autonomous System Number (ASN), and its measurement projects add context, but registration data is an allocation record, not proof of current use or location.

## 1. Fundamentals

APNIC stands for Asia Pacific Network Information Centre. It is one of five Regional Internet Registries (RIRs). An RIR manages the allocation and registration of Internet number resources in a region. Those resources are IPv4 addresses, IPv6 addresses, and Autonomous System Numbers (ASNs). An ASN is a unique number for a network that exchanges routing information with other networks using Border Gateway Protocol (BGP).

APNIC was established in 1995. It serves the Asia Pacific region, which spans a very large number of economies and a wide range of network types. Because the region is so diverse, APNIC provides more than a registry. It runs training through APNIC Academy, measurement research through APNIC Labs, and a computer security incident response team. For an OSINT investigator, the registry is the primary source. The other programs are useful supporting material.

An investigator should query APNIC when an IP address falls inside an APNIC allocation. The IANA (Internet Assigned Numbers Authority) registry maps top-level address blocks to the correct RIR. Guessing the registry from geography alone is risky. Some economies in the Pacific are served by APNIC, while overlapping regions may be served by RIPE NCC or ARIN depending on the allocation. Checking IANA first avoids a false "not found" result.

APNIC publishes its registry through WHOIS and RDAP (Registration Data Access Protocol). RDAP is the modern standard, defined in RFC 7484 and RFC 9083, and it returns data as JSON (JavaScript Object Notation). The APNIC RDAP endpoint is `https://rdap.apnic.net/`. The legacy WHOIS server is `whois.apnic.net`.

> [!note]+ Terminology note
>
> An NIR, or National Internet Registry, is an organization that manages allocations inside a country under an RIR. APNIC coordinates with several NIRs in its region. When a record is held by an NIR, APNIC WHOIS may refer the investigator to that registry. Following the referral is part of a complete lookup.

## 2. Technical Internals

APNIC stores network records as objects with named attributes. An RDAP query for an IP address returns the most specific network object that contains the address. Important fields include:

- `handle`: the registry identifier for the object.
- `name`: the display name of the network.
- `startAddress` and `endAddress`: the range boundaries.
- `ipVersion`: `4` or `6`.
- `country`: the two-letter code of the registered holder.
- `events`: dated actions such as registration and last change.
- `entities`: organization and contact roles such as `registrant`, `administrative`, and `technical`.

APNIC follows the RPSL (Routing Policy Specification Language) tradition used across RIRs. RPSL objects such as `inetnum`, `inet6num`, `aut-num`, and `route` carry attributes like `descr`, `country`, `org`, and `mnt-by`. A maintainer object controls who can modify a record. Understanding the object type helps an investigator know which record is authoritative for a given question.

APNIC RDAP supports several path forms. The `/ip/<address>` path returns a network object. The `/autnum/<asn>` path returns an ASN object. The `/entity/<handle>` path returns an organization or contact object. The `/help/` path lists supported queries and rate-limit information. Reading the help endpoint before automation is a good practice because limits can change.

The following Mermaid diagram shows a typical APNIC lookup flow.

```mermaid
flowchart TD
  A["Investigator has an IP address"] --> B["Confirm region with IANA registry"]
  B --> C["Query APNIC RDAP at rdap.apnic.net"]
  C --> D["Read most specific network object"]
  D --> E{"Record held by an NIR"}
  E -->|Yes| F["Follow referral to the NIR registry"]
  E -->|No| G["Read holder, country, and events"]
  F --> G
  G --> H["Cross-check with routing data"]
  H --> I["Record source and retrieval time"]
```

The diagram includes the NIR referral because it is a common source of confusion. A record that says "refer to another registry" is not an empty result. It is a pointer to the registry that holds the detailed data.

APNIC Labs runs distributed measurements that can support verification. Projects have measured DNS behavior, network reachability, and latency from many vantage points in the region. Results can help an investigator test whether a service behaves differently in different countries. That is a form of corroboration for network-level claims. It does not identify individuals.

APNIC also maintains an RPKI (Resource Public Key Infrastructure) service. RPKI binds a prefix to the ASN authorized to originate it through a signed Route Origin Authorization (ROA). A validator checks ROAs and produces a list of valid origins. A matching ROA strengthens a finding about authorization. It says nothing about physical location or about the operator of a host inside the prefix.

## 3. Verification and Analysis

The central rule is simple. APNIC data proves allocation. It does not prove current use, physical location, or identity. Analysis should separate the following categories.

Observed facts are literal response values with a capture time. Source claims are APNIC's statements about the holder. Corroborated findings appear when an independent source agrees. Independent means the second source does not read the same registry field. Routing data, reverse DNS, and certificate data can be independent. A geolocation service that copies the registry country is not. Analytical assessments are inferences, such as "this prefix is likely used by a regional cloud service." Unverified assumptions must be labelled.

Common pitfalls include stale data, over-broad records, and circular reasoning. Stale data appears after a transfer or a reallocation. An over-broad record is common when a provider holds a large block and assigns sub-ranges to customers. The registry names the provider. Circular reasoning appears when two tools both read the registry country and appear to agree. To avoid it, trace each source back to its data origin.

False positives also appear in regional research. A network can announce a prefix from a data center outside the region where it is registered. BGP allows an operator to move a prefix quickly. Anycast can announce the same address from several continents. A registry country code is therefore a weak location signal.

When sources conflict, record both values and their timestamps. Prefer the more specific record and the source closer to the data origin. If the conflict cannot be resolved, lower the confidence level. A report that documents disagreement is stronger than one that hides it.

### A worked organizational example

Imagine a classroom scenario in which a public museum website sees a sudden increase in automated requests from addresses inside an APNIC-allocated prefix. The investigator queries APNIC RDAP and finds a regional internet service provider as the registered holder. The record includes a country code and a recent change date.

The correct finding is limited. The prefix is allocated to that provider. That is an allocation fact. The investigator then checks the origin ASN in a routing data service and finds the same provider. This is corroboration at the network level. The investigator does not claim that a specific customer caused the traffic. The provider may assign addresses to many customers, and the registry cannot resolve that layer. The country code describes the holder, not the physical host. By keeping these statements separate, the analysis remains defensible.

### Common mistakes and misconceptions

| Mistake | Why it is wrong | Better practice |
|---|---|---|
| Assuming the registry economy is the host location | The code is the holder's registered economy | Use routing and measurement data for location hints |
| Stopping at the top-level allocation | Sub-allocations can name the real operator | Follow the most specific record and NIR referrals |
| Treating an NIR referral as an error | It is a pointer to the holder registry | Follow the referral and record both sources |
| Trusting a cached copy of a record | Caches can be stale after transfers | Query APNIC directly and record the time |
| Inferring behavior from a network name | A name describes a network, not activity | Corroborate with independent telemetry |

> [!warning]+ Privacy boundary
>
> APNIC records are public, but they must be used to study networks and organizations. Do not build profiles of private individuals from contact attributes. Do not use registry data to locate, contact, or harass people. Follow APNIC's privacy policy and the law of the relevant economy.

## 4. Practical Implementation

The examples use public endpoints and one request each.

### 4.1 Query RDAP with curl

The objective is to retrieve the registration record for a public address. `curl` is a command-line transfer tool available on Linux, macOS, and modern Windows.

```bash
# RFC 5737 documentation address. Safe syntax example, no live record.
curl -sS -H "Accept: application/rdap+json" \
  "https://rdap.apnic.net/ip/192.0.2.10" | python3 -m json.tool
```

The `-sS` flags show errors but hide progress output. The `Accept` header requests RDAP JSON. `python3 -m json.tool` formats the output. Expected output is a JSON object with `handle`, `name`, `startAddress`, `endAddress`, `country`, and `events`. A 404 response means the address is not in the APNIC region. In that case, check another RIR.

### 4.2 Extract fields with Python

The objective is to build a small evidence record. Install the dependency with `python3 -m pip install requests`.

```python
import requests

address = "192.0.2.10"  # RFC 5737 documentation address
url = f"https://rdap.apnic.net/ip/{address}"
response = requests.get(url, timeout=15)
response.raise_for_status()
record = response.json()

print("handle:", record.get("handle"))
print("name:", record.get("name"))
print("range:", record.get("startAddress"), "-", record.get("endAddress"))
print("country:", record.get("country"))
for entity in record.get("entities", []):
    print("entity roles:", entity.get("roles"))
```

`requests.get` sends the request. `raise_for_status` stops on an HTTP error. `.json()` parses the body. The two loops print events and entity roles, which help detect referrals and stale records. Common errors are DNS failure, timeout, 404, and 429. On a 429, slow down and identify the script with a clear `User-Agent`.

### 4.3 Read the response carefully

The RDAP response contains several sections that are easy to confuse. The `handle` is the registry identifier, not a human-friendly name. The `name` field is the display label assigned to the network. The `startAddress` and `endAddress` values define the exact range. Confirm that the target address lies inside that range before using the record. The `events` array is a history. Use the most recent event to judge freshness. The `entities` array holds organization and contact roles. A `registrant` role identifies the holder. Administrative and technical roles identify contacts. These are organizational roles. Do not turn them into profiles of individuals.

A useful evidence habit is to save the raw response to disk before parsing it. The saved file has a fixed timestamp and can be hashed. That hash supports a claim that the record was not changed after collection. This practice comes from digital forensics and is covered in `09-Digital-Forensics/`. It is especially valuable when a report may be reviewed later.

### 4.4 Query an ASN with PowerShell

The objective is to retrieve an ASN record. `Invoke-RestMethod` parses JSON automatically.

```powershell
# Documentation ASN range. Replace with a real, authorized ASN for live work.
$uri = "https://rdap.apnic.net/autnum/64496"
$record = Invoke-RestMethod -Uri $uri -Headers @{ Accept = "application/rdap+json" }
$record.name
$record.country
```

The `/autnum/` path targets an ASN. The script prints the network name and country. A 404 means the ASN is registered in another region. In production code, wrap the call in `try` and `catch` so one failure does not stop a batch.

All output in this section is illustrative syntax. It is not captured live output. Code validation status: NOT_TESTED.

## 5. Advanced Topics

Advanced use of APNIC combines registry data with routing and measurement sources. One workflow starts with an IP, resolves its prefix, queries RDAP for the holder, checks the origin ASN in a routing data service, and then compares the result with RPKI validation. Agreement across these sources raises confidence. Disagreement becomes a lead for further study.

Automation must respect limits. APNIC publishes rate-limit information in its RDAP help endpoint. Scripts should cache results, add delays, and use a descriptive `User-Agent`. If a large dataset is required, use published bulk data rather than many live requests. Aggressive scraping of a shared public registry harms all users and can block the investigator.

OPSEC (operational security) matters in regional research. Query patterns can reveal what an investigator is studying. Use a dedicated research profile and keep it separate from personal accounts. Do not store research notes in a location that the subject can read. These habits protect the investigation and reduce the chance of accidental disclosure.

APNIC Labs measurements add a research dimension. Because the region spans many networks and conditions, measurements can show differences in DNS answers or reachability by economy. An investigator can use such data to test a claim about regional routing without relying on a single commercial map. Treat the results as network-level observations, and never as information about a person.

Reverse DNS is another useful cross-check. If an address in an APNIC prefix resolves to a host name that matches the registered organization's naming pattern, that agreement supports the network association. A generic name proves little. A name that points to an unrelated organization may indicate shared infrastructure or a third-party service. In both cases, the registry record and the DNS name belong in separate columns of the evidence table. Agreement raises confidence. Conflict lowers it and calls for more sources.

Enterprise teams can use APNIC data defensively. An operator with allocations in the region can monitor RDAP events and RPKI state for changes to its own resources. Unexpected changes can signal a misconfiguration or an unauthorized transfer. This is a self-audit use case and stays within authorized scope.

Finally, precision in reporting protects credibility. Write "APNIC RDAP lists the holder of this prefix as organization X as of date Y." Avoid writing "the IP is in economy Z" unless independent evidence supports the location. Separate fact, claim, corroboration, assessment, and assumption in the evidence table.

Historical data adds another advanced layer. Third-party archives keep older WHOIS records, which can show how a prefix moved between holders. This is legitimate research when the goal is to understand network changes over time. Each entry must carry a date and a source. Two records from different years do not conflict. They describe different moments. An investigator must never present a historical holder as the current holder. A timeline of changes is more accurate than a single undated claim.

Bulk data is also valuable. APNIC publishes datasets that can be downloaded and queried offline. A local copy with a known capture date makes an investigation reproducible. The investigator can hash the file, record the source URL, and reuse it later. Live queries then serve only to confirm time-sensitive details. This pattern reduces load on public services and improves the quality of the evidence record.

Regional variation is another advanced consideration. APNIC's region contains both large operators and small networks. Registration practices can differ between economies. Some records are detailed, while others are minimal. A thin record is not a sign of wrongdoing. It often reflects local policy or the age of the allocation. An investigator should adapt expectations to the region instead of assuming that every registry will look the same.

Consider how registry data interacts with the reputation sources covered later in this module. APNIC tells an investigator who holds a prefix. A reputation service may report that one address has appeared in abuse reports. These are different kinds of statements. One describes allocation. The other describes reported observations. Neither proves the other, and a shared cloud prefix can produce misleading associations. The discipline of keeping these columns apart is developed further in [[Reputation-vs-Proof]].

Finally, think about the limits of automation in a regional context. A script that queries many addresses will encounter referrals, reduced records, and occasional rate limits. Robust code logs each response status and continues after a single failure. It records the exact URL, the query time, and the raw response. It never guesses a missing value. A report built from such logs is transparent, and a reviewer can repeat the work. This is the difference between a collection script and a reliable research tool.

### Practical habit: read the events array last

A common mistake is to read the holder name and stop. The events array often carries the most useful freshness signal. A record created years ago and changed last month tells a different story from one that has never changed. Read the events after the holder and range. If the most recent event is old, say that the record may be stale. If a transfer event appears, treat the holder as current but note that the address space moved. This habit takes seconds and improves every registry finding.

Another small habit is to record the exact URL used for the query. RDAP endpoints can be reached through several hostnames, and a report that lists only the registry name is harder to repeat. Save the URL, the query time, and the raw response together. A reviewer can then see exactly what was returned. This is the same evidence discipline used in the other RIR notes and in [[Reputation-vs-Proof]].

## Summary

APNIC is the primary registry for IP and ASN allocations in the Asia Pacific region. Its WHOIS and RDAP services expose the holder, range, country, and event history. Follow NIR referrals, cross-check with routing data and RPKI, and record every source and time. Registration data shows allocation, not current use or physical location. Respect rate limits, privacy rules, and evidence boundaries.

## References

- [APNIC — About APNIC](https://www.apnic.net/about-apnic/) — APNIC. Accessed 2026-11-27.
- [APNIC WHOIS documentation](https://www.apnic.net/manage-ip/using-whois/) — APNIC. Accessed 2026-11-27.
- [APNIC RDAP service](https://www.apnic.net/manage-ip/using-whois/rdap/) — APNIC. Accessed 2026-11-27.
- [APNIC Labs](https://labs.apnic.net/) — APNIC. Accessed 2026-11-27.
- [APNIC Academy](https://academy.apnic.net/) — APNIC. Accessed 2026-11-27.
- [APNIC RPKI documentation](https://www.apnic.net/manage-ip/manage-resources/rpki/) — APNIC. Accessed 2026-11-27.
- [RFC 7484 — Registration Data Access Protocol](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [RFC 9083 — JSON Responses for RDAP](https://www.rfc-editor.org/rfc/rfc9083) — IETF. Accessed 2026-11-27.
