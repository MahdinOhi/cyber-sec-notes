---
title: ARIN
aliases:
  - American Registry for Internet Numbers
  - ARIN WHOIS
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

# ARIN

> [!info]+ Key idea
>
> ARIN is the Regional Internet Registry (RIR) for Canada, the United States, and parts of the Caribbean. Its public WHOIS and RDAP records identify the registered holder of an IP prefix or an Autonomous System Number (ASN), but a registration record is an allocation fact, not proof of current use or physical location.

## 1. Fundamentals

ARIN stands for American Registry for Internet Numbers. It is one of five Regional Internet Registries (RIRs) that manage Internet number resources by region. An RIR allocates and registers IPv4 addresses, IPv6 addresses, and Autonomous System Numbers (ASNs). An ASN is a unique number for a network that exchanges routes with other networks using Border Gateway Protocol (BGP), the core routing protocol of the Internet.

ARIN was established in 1997. Its service region covers Canada, the United States, and many Caribbean nations. An investigator who holds an IP address in that region should query ARIN first. Using the wrong registry produces a "not found" result, which is easy to misread as a lack of data. The IANA (Internet Assigned Numbers Authority) registry maps top-level address blocks to the correct RIR and is a good first stop.

ARIN maintains several public resources. ARIN WHOIS is the legacy query service for registration data. RDAP (Registration Data Access Protocol) is the modern replacement, defined in RFC 7484 and RFC 9083, which returns the same kind of data as structured JSON (JavaScript Object Notation). ARIN also operates an Internet Routing Registry (IRR), a database where network operators publish routing policies. An IRR differs from a WHOIS registry. WHOIS says who holds an address, while an IRR says which prefixes an operator intends to announce and to whom.

ARIN runs a resource transfer market. Because IPv4 addresses are exhausted globally, organizations can buy and sell address blocks under ARIN's transfer policy. This is important for OSINT because an old registration record may name an organization that no longer uses the addresses. A transfer changes the registered holder, but many third-party tools keep stale copies of the earlier record. Always read the current registry as the primary source.

> [!note]+ Terminology note
>
> A sub-allocation is a smaller block that a large holder assigns to a customer or a department. In ARIN data this is often called SWIP, from the Shared WHOIS Project, a process for reporting sub-allocations. A sub-allocation record can name the actual operator even when the top-level record names a cloud or hosting provider.

## 2. Technical Internals

ARIN stores network records as objects with named attributes. When an investigator queries RDAP for an IP address, the response is the most specific network object that contains the address. Key fields include:

- `handle`: the registry identifier, often a network name such as `NET-198-51-100-0-1`.
- `name`: the display name of the network.
- `startAddress` and `endAddress`: the first and last address in the range.
- `ipVersion`: `4` or `6`.
- `country`: the two-letter country code of the registered holder.
- `events`: dated actions such as `last changed` and `registration`.
- `entities`: organization and contact objects with roles such as `registrant`, `admin`, and `technical`.

The `entities` section is where the organization name usually appears. ARIN introduced a privacy policy that reduces personal contact details. Many records now show a role contact or a generic organizational address. An investigator should not treat a reduced contact as suspicious. It is the normal result of the policy.

ARIN RDAP is served at `https://rdap.arin.net/registry/`. A query for an IP uses the path `/ip/<address>`. A query for an ASN uses `/autnum/<asn>`. A query for an organization uses `/entity/<handle>`. RDAP also supports a help endpoint at `/help/` that lists the available paths and rate limits. Reading that endpoint before a bulk task is good practice.

ARIN's WHOIS service historically used port 43 and the server `whois.arin.net`. The `whois` client takes the target as an argument. Modern deployments increasingly redirect users to RDAP, so RDAP is the more stable interface for scripts.

The following Mermaid diagram shows the path from an IP address to a corroborated ARIN-based finding.

```mermaid
flowchart TD
  A["Investigator has a public IP"] --> B["Check IANA registry for the RIR"]
  B --> C["Query ARIN RDAP at rdap.arin.net"]
  C --> D["Read network object and entity"]
  D --> E["Check for a SWIP sub-allocation"]
  E --> F["Compare with ARIN IRR route objects"]
  F --> G["Record source, URL, and query time"]
  G --> H["State allocation finding with limits"]
```

The diagram emphasizes two steps that beginners often skip. The IANA check prevents a wrong-registry error. The SWIP check finds the specific record that may name the actual operator instead of the parent provider.

ARIN's IRR holds `route` and `aut-num` objects written in RPSL (Routing Policy Specification Language). A `route` object links a prefix to an origin ASN. A `aut-num` object describes import and export policy. These objects are operator-maintained, so they are source claims rather than verified facts. They are still useful for cross-checking an RDAP result. If RDAP names an organization and the IRR shows a route object from an ASN with the same organization name, the two sources corroborate each other.

ARIN also publishes daily bulk data snapshots. A researcher who needs a full dataset can download a snapshot instead of making thousands of live requests. This respects rate limits and produces a reproducible dataset with a known date.

## 3. Verification and Analysis

An ARIN record answers a narrow question: who is registered as the holder of the resource. It does not answer who is using a specific address right now, where a user is, or whether activity is malicious. Keeping those questions separate is the core verification discipline.

Consider four categories of information. Observed facts are the literal values in the response, captured with a timestamp. Source claims are ARIN's assertions about the holder. Corroborated findings appear when a second independent source agrees, such as an IRR route object, a reverse DNS name, or a routing-data provider. Analytical assessments are conclusions that go beyond the data, such as "the service is likely hosted in a cloud platform." Unverified assumptions must be labelled as such.

Several failure modes are common. First, stale data. A transfer may not yet appear, or a third party may cache an older version of the record. Second, over-broad records. A large cloud provider may hold a `/16` that contains thousands of customers. The registry names the provider, not the customer. Third, circular geolocation. A geolocation service may read the ARIN `country` field and report that location as an independent estimate. When two sources share the same upstream data, they are not independent. Fourth, reduced contacts. A role address is not evidence of an attempt to hide identity.

Conflicts should be recorded, not smoothed over. If RDAP and the IRR disagree about the origin ASN, write down both values and the retrieval times. Prefer the source that is closer to the data origin and the more specific record. When uncertainty remains, lower the confidence level in the report. A careful statement such as "ARIN currently lists organization X as the holder, while the IRR shows a different origin ASN" is more credible than a confident but wrong claim.

### A worked organizational example

Consider a safe classroom scenario. A public web server used by a university club records a request from an address in a block that ARIN lists as belonging to that university. The club wants to understand the source of automated traffic in its logs. The investigator queries ARIN RDAP and sees the university as the registered holder, a nearby city in the address field, and a recent change date.

The correct finding is narrow. The address is inside a prefix allocated to the university. That is an allocation fact. The investigator then checks reverse DNS and sees a generic host name that matches the university's naming pattern. This corroborates the network association. The investigator does not claim that a specific person made the request. The registry cannot support that claim. The city in the address is the registered address of the organization, not the location of the host. By separating these layers, the report stays accurate and useful.

### Common mistakes and misconceptions

| Mistake | Why it is wrong | Better practice |
|---|---|---|
| Treating the registry city as the host location | The city is the holder's registered address | Use routing and latency data for location hints |
| Assuming the holder operates every address in the block | Large blocks are often sub-allocated | Look for SWIP records and the most specific object |
| Reading a role contact as an individual's identity | ARIN reduces personal contact data | Report the organization, not a person |
| Trusting a third-party copy over the registry | Copies can be stale | Query ARIN directly and record the time |
| Claiming malicious activity from a name alone | A name describes a network, not behavior | Corroborate with independent telemetry |

> [!warning]+ Privacy boundary
>
> ARIN records may include organizational addresses and contact roles. Use them to identify networks and organizations. Do not assemble contact details into profiles of private individuals. Do not use the data to contact, harass, or locate people. Follow ARIN's privacy policy and applicable law.

## 4. Practical Implementation

All examples use public endpoints and a single request each. This respects ARIN's rate limits.

### 4.1 Query ARIN RDAP with curl

The objective is to retrieve the registry record for a public address. `curl` is a command-line data transfer tool available on Linux, macOS, and modern Windows.

```bash
# The address below is from the RFC 5737 documentation range.
# It is a syntax example and will not return a live registration.
curl -sS -H "Accept: application/rdap+json" \
  "https://rdap.arin.net/registry/ip/192.0.2.10" | python3 -m json.tool
```

The `-sS` flags suppress progress messages but keep errors visible. The `Accept` header requests RDAP JSON. `python3 -m json.tool` pretty-prints the result. Expected output is a JSON object with `handle`, `name`, `startAddress`, `endAddress`, `country`, `events`, and `entities`. A 404 response means the address is not in the ARIN region or has no object. In that case, query the other RIRs.

### 4.2 Query an ASN with PowerShell

The objective is to retrieve the record for an Autonomous System Number. `Invoke-RestMethod` parses JSON automatically in PowerShell.

```powershell
# Documentation ASN range. Replace with a real, authorized ASN for live work.
$uri = "https://rdap.arin.net/registry/autnum/64496"
$record = Invoke-RestMethod -Uri $uri -Headers @{ Accept = "application/rdap+json" }
$record.name
$record.country
$record.entities | Select-Object roles
```

The `/autnum/` path targets an ASN record. The script prints the network name, country, and entity roles. A 404 error indicates that the ASN is registered elsewhere. Handle errors with `try` and `catch` in production scripts so that one failed lookup does not stop a batch.

### 4.3 Understand the response fields

A beginner can misread an RDAP response. The `handle` is an internal registry identifier. It is not a name chosen by the organization in everyday speech. The `name` field is the display label and is often more readable. The `startAddress` and `endAddress` values define the exact range. If the target address falls outside that range, the response does not apply to it. The `events` array is a history, so the most recent event matters most for freshness. The `entities` array carries roles. A `registrant` role points to the holder. An `administrative` or `technical` role points to a contact. Treat these as organizational roles, not as people to investigate.

A practical habit is to save the raw response to a file before parsing it. The file becomes evidence with a fixed timestamp. A hash of the file can be recorded in the evidence table. This is the same discipline used in digital forensics and is developed in `09-Digital-Forensics/`. It prevents a later dispute about what the registry returned at the time of the query.

### 4.4 Parse key fields with Python

The objective is to extract a small set of fields for an evidence table. Install the dependency with `python3 -m pip install requests`.

```python
import requests

address = "192.0.2.10"  # RFC 5737 documentation address
url = f"https://rdap.arin.net/registry/ip/{address}"
response = requests.get(url, headers={"Accept": "application/rdap+json"}, timeout=15)
response.raise_for_status()
record = response.json()

print("handle:", record.get("handle"))
print("range:", record.get("startAddress"), "-", record.get("endAddress"))
print("country:", record.get("country"))
for event in record.get("events", []):
    print("event:", event.get("eventAction"), event.get("eventDate"))
```

`raise_for_status` converts HTTP errors into exceptions. `.json()` parses the body. The loop prints event history, which helps detect stale records. Common errors are DNS failure, timeout, HTTP 404, and HTTP 429 (too many requests). On a 429, slow down and add a descriptive `User-Agent` header. Do not retry in a tight loop.

All output in this section is illustrative syntax examples. It is not captured output. Code validation status: NOT_TESTED.

## 5. Advanced Topics

ARIN becomes more useful in advanced workflows when combined with routing and transfer data. A network operator can monitor ARIN records for changes to its own prefixes. An unexpected transfer or a new origin ASN in the IRR can indicate a misconfiguration or an unauthorized change. This is a defensive self-audit use case.

Bulk analysis should use ARIN's published data snapshots. A snapshot has a clear capture date, which makes a report reproducible. Fetching one file is also more polite than thousands of API calls. Scripts should cache responses, add delays, and identify themselves with a clear `User-Agent`. Automation limits are a real constraint. Public registries are shared infrastructure, and aggressive scraping harms every user.

RPKI (Resource Public Key Infrastructure) is another advanced topic. ARIN operates a trust anchor and lets members sign Route Origin Authorizations (ROAs). A ROA binds a prefix to the ASN that is authorized to originate it. A validator checks these signatures and produces a set of valid origins. For an investigator, a valid ROA that matches the ARIN record and the live BGP origin is strong corroboration. A mismatch is a lead, not proof of an attack, because temporary routing arrangements and misconfigurations are common.

IPv4 transfers deserve special care in reporting. When an address block moves, older OSINT articles and third-party tools may keep the previous holder. Treat the registry as current and any older source as historical. State the date of each record in the evidence table. This habit prevents a common error where an investigator attributes current activity to the previous owner. Transfers also explain why a prefix registered to one organization may be announced from an ASN that belongs to another. A lease or a managed service arrangement can separate the holder from the operator. Record the arrangement as an open question until evidence resolves it.

OPSEC (operational security) applies to registry research too. Query logs can reveal what an investigator is studying. Use a dedicated research profile, keep it separate from personal accounts, and avoid storing queries in a system the subject can read. The goal is to protect the investigation and to respect the privacy of everyone involved.

Finally, consider how ARIN fits with the other RIRs. The five registries publish similar data with regional differences in policy and privacy rules. A multi-region investigation should use each registry directly rather than a single aggregator. Direct queries are primary sources and make the report easier to defend.

Bulk data workflows deserve a closer look. ARIN publishes daily snapshots of its registration database. A snapshot is a complete dataset with a known capture time. A researcher can load it into a local database and run queries offline. That approach is reproducible because the exact file can be archived and hashed. It also avoids the rate limits that apply to live queries. The trade-off is freshness. A snapshot may be a day old, so an investigator must state the capture date in the report and verify time-sensitive findings with a live query.

A related advanced topic is historical registration data. Third-party services keep copies of older WHOIS records. These can be useful when studying how a prefix changed hands, but they must be labelled as historical. Two records from different dates do not conflict. They describe different moments. A timeline of holder changes is a legitimate research output, provided every entry carries a source and a date. Never present an old holder as the current one.

Finally, think about how registration data combines with reputation sources. An ARIN record identifies the network holder. A reputation service may report that an address has been observed in scanning or spam. The two facts belong in different columns of an evidence table. The registry answers "who holds this range." The reputation source answers "what has been reported about this address." Neither answer proves the other. This separation is the foundation of responsible IP analysis and is developed further in [[Reputation-vs-Proof]].

A final practical point is worth adding. ARIN records can include a city and state for the registered organization. Those values describe the holder's address. They do not describe the location of the host that uses an address. A report should place them in a column labelled holder address. Routing data and latency measurements belong in a separate column. Keeping the two apart prevents a registry field from becoming a false location claim.

## Summary

ARIN is the primary source for IP and ASN registration in Canada, the United States, and parts of the Caribbean. Its WHOIS and RDAP services reveal the registered holder, range, country, and event history. Cross-check with the IRR and look for SWIP sub-allocations. Registration data shows allocation, not current use or location. Respect rate limits, privacy rules, and the boundary between evidence and assumption.

## References

- [ARIN — About ARIN](https://www.arin.net/about/) — ARIN. Accessed 2026-11-27.
- [ARIN RDAP service documentation](https://www.arin.net/resources/registry/rdap/) — ARIN. Accessed 2026-11-27.
- [ARIN WHOIS and Registration Data](https://www.arin.net/resources/registry/whois/) — ARIN. Accessed 2026-11-27.
- [ARIN Internet Routing Registry](https://www.arin.net/resources/registry/irr/) — ARIN. Accessed 2026-11-27.
- [ARIN IPv4 Transfer Policy](https://www.arin.net/policy/nrpm.html#four8) — ARIN. Accessed 2026-11-27.
- [RFC 7484 — Registration Data Access Protocol](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [RFC 9083 — JSON Responses for RDAP](https://www.rfc-editor.org/rfc/rfc9083) — IETF. Accessed 2026-11-27.
- [IANA IPv4 address space registry](https://www.iana.org/assignments/ipv4-address-space/) — IANA. Accessed 2026-11-27.
