---
title: Geolocation Comparison Lab
aliases:
  - Geolocation Lab
tags:
  - osint
  - ip-network
  - lab
  - geolocation
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Geolocation Comparison Lab

> [!info]+ Key idea
>
> This lab compares geolocation estimates for one authorized public address across several public sources. The goal is not to pick a winner but to measure disagreement and explain why city-level IP location is uncertain.

## Objective

Collect geolocation estimates for one authorized public IP address from at least three public sources. Compare the results at country, region, and city level. Identify which sources are independent and which reuse the same upstream data. Explain at least three reasons the estimates may disagree. Write a finding that states the most supportable location claim and its confidence.

The lab applies [[IP-Geolocation]] and [[Geolocation-Limitations]]. It also practices the source independence test from `01-OSINT-Fundamentals/Source-Reliability.md`. The central lesson is that an estimate is not a measurement of a physical host.

## Difficulty

Intermediate. The learner needs basic command-line skills and comfort reading JSON (JavaScript Object Notation). No advanced networking knowledge is required.

## Prerequisites

- Reading of [[IP-Geolocation]] and [[Geolocation-Limitations]].
- Basic DNS (Domain Name System) concepts.
- Basic Python 3 syntax.
- A dedicated research browser profile.
- Understanding of the privacy boundary in `01-OSINT-Fundamentals/Legal-and-Ethical-Boundaries.md`.

## Required Tools

- A modern browser.
- `curl` and Python 3.11 or later with the `requests` package.
- A text editor for the comparison table.
- Public geolocation services that publish free lookups. Examples include the RIPEstat geolocation module, the GeoLite2 data from MaxMind, and the registry country field from an RIR (Regional Internet Registry) RDAP (Registration Data Access Protocol) response.
- Optional: a public routing data service for Autonomous System Number (ASN) context.

Use only a public address that you own or that an organization publishes for its public service. Never use this lab to locate a private individual. Do not attempt to verify a person's home or workplace.

## Environment Setup

1. Create a working folder named `geo-lab` with a `raw` subfolder.
2. Create a comparison table file with columns for source, country, region, city, latitude, longitude, method, and retrieval time.
3. Prepare the Python environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install requests
```

PowerShell uses `.\.venv\Scripts\Activate.ps1`.

4. Open a dedicated browser profile. Keep it separate from personal accounts.
5. Choose one authorized target address and write a one-sentence scope reason.
6. Confirm the address is public. Documentation ranges from RFC 5737 are safe for syntax practice but will not return useful location data.

## Scope and Authorization

> [!warning]+ Scope boundary
>
> Use an organizational or owned public address only. Do not attempt to locate a private individual. Do not use the results to contact, follow, or profile anyone. This lab studies how public data sources behave. It is not a tool for determining where a person is.

Record the target and the scope reason before starting. If the reason cannot be stated simply, choose another target.

## Procedure

1. Write the research question: "How much do public geolocation sources agree about this address?"
2. Query the RIR RDAP endpoint for the address and record the country field. Mark this as a holder address, not a host location.
3. Query a routing data service for the ASN and its registration country. Record it separately.
4. Query a database-based geolocation source and record country, region, city, and coordinates if provided.
5. Query a second database-based source from a different provider.
6. If a measurement-based source is available, record its result. Measurement sources infer location from latency or routing data.
7. For each result, identify the method. Common methods are database lookup, registry country, latency measurement, and routing inference.
8. Test independence. Ask whether source B reads the same database as source A. If the upstream data is the same, count them as one source.
9. Compare results at three levels: country, region, and city. Note where agreement ends.
10. Explain disagreement using at least three causes from [[Geolocation-Limitations]]. Common causes are anycast, cloud hosting, mobile networks, VPNs, stale data, and registry-derived estimates.
11. Write a finding that states the strongest supportable claim and its confidence.

The sources and their relationships are shown below.

```mermaid
flowchart TD
  A["Public IP address"] --> B["RIR registry country"]
  A --> C["Database provider one"]
  A --> D["Database provider two"]
  A --> E["Measurement or routing source"]
  B --> F["Compare at country level"]
  C --> F
  D --> F
  E --> F
  F --> G["Test independence of sources"]
  G --> H["Write qualified location claim"]
```

The diagram shows that several sources can read the same input but produce different answers. The independence test is the step that prevents false agreement.

## Commands and Code

### Query a geolocation API with curl

The objective is to retrieve a location estimate. Public endpoints and response fields change, so confirm the current documentation before running the command.

```bash
# Syntax example. Replace with a documented endpoint and authorized address.
curl -sS "https://stat.ripe.net/data/geoloc/data.json?resource=192.0.2.10" \
  | python3 -m json.tool
```

The `resource` parameter is the target address. `python3 -m json.tool` formats the result. A documentation address may return an empty result. That is a valid syntax test.

### Compare fields with Python

```python
import requests

address = "192.0.2.10"  # RFC 5737 documentation address
url = "https://stat.ripe.net/data/geoloc/data.json"

response = requests.get(url, params={"resource": address}, timeout=15)
response.raise_for_status()
data = response.json()

locations = data.get("data", {}).get("locations", [])
if not locations:
    print("No location estimate returned")
for item in locations:
    print("source:", item.get("source"))
    print("country:", item.get("country"))
    print("city:", item.get("city"))
    print("coordinates:", item.get("latitude"), item.get("longitude"))
```

`requests.get` sends the query. `raise_for_status` stops on an HTTP error. The loop prints each estimate and its source. A service may return several estimates for one address. Print all of them. Keep the raw response in `raw/` for review.

### Build a comparison table in Python

```python
import csv

rows = [
    # Replace placeholders with values from your own queries.
    ["Registry", "<country>", "", "", "", "Holder address", "<time>"],
    ["Database one", "<country>", "<region>", "<city>", "<coords>", "Database lookup", "<time>"],
    ["Database two", "<country>", "<region>", "<city>", "<coords>", "Database lookup", "<time>"],
]

with open("comparison.csv", "w", newline="", encoding="utf-8") as handle:
    writer = csv.writer(handle)
    writer.writerow(["source", "country", "region", "city",
                     "coordinates", "method", "retrieved"])
    writer.writerows(rows)

print("Wrote comparison table")
```

`csv.writer` creates a table. Replace each placeholder with an observed value. Do not fabricate a location. Code validation status: NOT_TESTED. Output shown here is illustrative syntax, not captured data.

## Expected Output

A successful run produces a comparison table with at least three rows. The rows should show agreement or disagreement at country, region, and city level. The finding should state the strongest claim that the sources support.

Use this template:

```text
For address [target], the sources agree that the registered holder is in
[country] and the database estimates place the prefix in [country or countries].
At city level the sources [agree or disagree]. Confidence in a city-level claim
is [level] because [reason]. No claim is made about a person or a specific host.
```

## Interpretation

Begin at the country level. Country estimates often agree because several sources read the registry country. That agreement is weak. Ask whether the sources are independent before treating it as confirmation.

At the region and city level, disagreement is normal. An address may be registered in one country and announced from a data center in another. Anycast can place the same address in several cities at once. A cloud provider may move a virtual machine between regions. A mobile carrier may route traffic through a central gateway far from the user. A VPN service may place the exit node in a different country. Stale data may reflect an earlier assignment.

A measurement-based estimate can be more informative than a database lookup, but it is still an estimate. Latency-based location assumes a relationship between delay and distance that does not always hold. Network paths are not straight lines. A nearby server can be reached through a long path, and a distant server through a short one.

Record coordinates carefully. A latitude and longitude in a database are usually the location of a registry entry, a data center, or a population centre. They are not a measurement of the host. Do not plot them on a map and treat the point as exact. Describe them as an estimate with uncertainty.

Assign confidence to the claim, not to the source. A country-level claim may be medium confidence if independent sources agree. A city-level claim is usually low confidence. A host-level claim is not supportable from public geolocation data. State that plainly.

Mapping the coordinates can be useful, but it is easy to over-read a map. A point plotted from a database is a centre of an estimate, not the location of a machine. Draw a circle or describe a region instead of a single point. If the sources disagree by hundreds of kilometres, show both positions. The visual gap communicates uncertainty better than a single marker. Never plot a map of a person's home or workplace. Keep every map at the network or service level.

The method column in the comparison table is as important as the location values. A registry country and a database lookup may produce the same country for different reasons. If the database reads the registry, the agreement is circular. If the database uses a different method, the agreement is meaningful. Record the method from the provider's documentation rather than guessing. When the method is not documented, write "unknown method" in the table. That honest label lowers confidence appropriately.

Consider the effect of anycast explicitly. A public service may announce the same address from several locations. A database may place the address in one city based on the registration, while latency measurements place it near another city based on the nearest node. Both results can be correct for different users. The concept is covered in [[CDN-Identification]] and [[IP-Geolocation]]. In the finding, say that multiple locations are possible instead of forcing one answer.

### Recording the method column

The method column is the part students most often leave blank. Fill it. A registry country comes from a primary record. A database estimate comes from a commercial or community dataset. A measurement comes from latency or routing observations. When two rows show the same country for different methods, that agreement is meaningful. When they show the same country because one reads the other, it is not. The method column is what lets a reader tell the difference.

## Limitations

Geolocation databases differ in coverage and accuracy. City-level accuracy is often poor. Rural areas and smaller networks are frequently misclassified.

Registry country describes the holder, not the host. A source that reads that field is not independent of the registry.

Anycast, mobile networks, VPNs, and cloud hosting break the idea of one fixed location for an address.

Measurements depend on vantage points. Limited coverage can produce misleading results.

The lab cannot and must not locate a private individual. Keep all conclusions at the network level.

Public services change their endpoints and fields. Confirm documentation before running commands.

## Cleanup

1. Close research browser tabs.
2. Delete the working folder or archive the comparison table for study.
3. Remove any API keys from scripts and rotate them if exposed.
4. Delete saved maps or screenshots that contain personal data.
5. Restore the browser profile if it was used only for this lab.

## Review Questions

1. Why is country-level agreement often weak evidence?
2. Name three technical reasons an address may appear in more than one city.
3. How do you test whether two geolocation sources are independent?
4. Why should coordinates not be treated as an exact host location?
5. What confidence level is usually appropriate for a city-level claim?
6. Why is a person's location outside the scope of this lab?
7. How does stale data affect a geolocation estimate?

## References

- [RIPEstat geolocation documentation](https://stat.ripe.net/docs/) — RIPE NCC. Accessed 2026-11-27.
- [MaxMind GeoLite2 documentation](https://dev.maxmind.com/geoip/geolite2-free-geolocation-data) — MaxMind. Accessed 2026-11-27.
- [RFC 7484 — Registration Data Access Protocol](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [RFC 5737 — IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. Accessed 2026-11-27.
- [Geolocation limitations concept note](05-IP-and-Network-OSINT/Geolocation-Limitations.md) — This vault. Accessed 2026-11-27.
- [NIST SP 800-61 — Computer Security Incident Handling Guide](https://csrc.nist.gov/publications/detail/sp/800-61/rev-2/final) — NIST. Accessed 2026-11-27.
