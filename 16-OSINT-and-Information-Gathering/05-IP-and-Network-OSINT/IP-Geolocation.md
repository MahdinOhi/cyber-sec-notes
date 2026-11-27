---
title: IP Geolocation
aliases:
  - Address Geolocation
  - IP Location Inference
tags:
  - osint
  - geolocation
  - limits
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# IP Geolocation

> [!info]+ Key idea
>
> IP geolocation estimates the location of a network by mapping an address to a place. The result is an approximation with variable accuracy. It identifies a network endpoint, never a person, and a reputation flag or location result is an indicator, not proof.

A geolocation database answers a simple question: where is this address? The answer may be a country, a city, a region, a postal code or coordinates. Web services and commercial databases provide such answers. For an OSINT analyst, geolocation can support infrastructure mapping and fraud analysis, but it is also one of the most misused sources. This note explains how geolocation works and how to treat its output. It connects to [[Geolocation-Limitations]], [[IP-Ownership]] and [[Network-Ownership]].

## Fundamentals

Geolocation services build a mapping from address ranges to locations. They use several inputs. Registration records may contain an organization address. Network operators may publish the location of a point of presence. Latency measurements can estimate distance from known landmarks. Public data such as language, time zone and routing topology can narrow a region. Some providers use Wi-Fi access point databases, but those are separate from IP mapping.

The output is a hierarchical record. A typical result includes country code, country name, region, city, postal code, latitude, longitude and time zone. Accuracy varies by field. Country is usually reliable. City is often wrong. Coordinates can be precise-looking but meaningless at street level.

Why does this matter in OSINT? Geolocation helps an analyst understand where infrastructure sits. A content delivery network edge in a particular country suggests local caching. A registry country that disagrees with a geolocation city may indicate a multinational operator. These are leads. They do not identify a person or prove where a device is physically located.

Terminology. A geolocation database is a table mapping prefixes to locations. Accuracy is the closeness of the estimate to the true location. Precision is the level of detail in the output, such as coordinates. Confidence is the provider's own measure of reliability. An anycast address is announced from several locations, so it has no single physical position. A VPN or proxy masks the original network path.

A simple example. A lookup returns country `DE`, city `Frankfurt` and coordinates near the city centre. An analyst records that the provider estimates the address in Frankfurt. The analyst does not say the user is in Frankfurt.

## Technical Internals

The mapping from prefix to location is maintained at the network level, not the device level. A provider assigns a location to an entire block, with varying granularity. A `/24` may get one city. A larger block may get a country only. When an address falls into a block, the user receives the block's location.

Registration data is a common input. A regional registry record includes a country field. That field reflects the administrative address of the holder, not the physical location of servers. A provider that maps country from registry data will inherit that limitation.

Latency-based methods measure the time for packets to travel from known measurement points. Distance is estimated from delay. This approach can narrow a region but is affected by routing paths, congestion and filtering. It works better for fixed infrastructure than for mobile devices.

Commercial databases add proprietary signals. They may use peering information, domain registration, language of websites hosted in the block, and user-contributed corrections. Because the methods are proprietary, an analyst cannot fully audit the result. Treat the output as a source claim.

Anycast breaks location entirely. A service may announce the same address from dozens of points of presence. A lookup returns one location, often the provider's headquarters or a default registry address. The address simultaneously exists in many places.

The following diagram shows how a lookup produces an estimate.

```mermaid
flowchart TD
  A["Address"] --> B["Find covering prefix in provider database"]
  B --> C["Read stored country, city and coordinates"]
  C --> D["Apply provider confidence value"]
  D --> E["Return estimate"]
  E --> F["Analyst records as source claim"]
```

The diagram shows that the output is a database record. It is not a measurement of the device.

A public lookup against one's own address can illustrate the format:

```bash
curl -sS 'https://ipinfo.io/json'
```

This query reports the public address of the machine making the request. Use it only on a network you control. Expected output is JSON with country, region, city and location fields. Common errors include a rate limit and a VPN that changes the result.

## Verification and Analysis

Evidence categories matter. Observed fact: a provider returned a specific city for an address at a stated time. Source claim: the provider asserts that location. Corroborated finding: two independent providers agree. Analytical assessment: the network probably has a presence in that country. Unverified assumption: the user is in that city. Avoid the last one.

Common false positives include treating coordinates as a home address, assuming that a city result identifies a device, and ignoring VPNs, mobile networks and cloud hosting. Another mistake is using geolocation to infer nationality or identity. That crosses the boundary into personal profiling.

Corroboration uses registry data from [[IP-Ownership]], ASN data from [[ASN-Lookup]] and reverse DNS from [[Reverse-DNS-OSINT]]. If a city matches a published data centre location, confidence improves. If it conflicts, record the conflict. See [[Geolocation-Limitations]] for a deeper treatment.

Ethical boundaries are strict. Do not use geolocation to locate private individuals. Do not combine an address with social media to infer where someone lives. Do not publish coordinates for a person. Use owned or authorized addresses for practical work. A location result is an indicator, not proof of identity or wrongdoing.

## Practical Implementation

Query an owned public address through a public service:

```bash
curl -sS 'https://ipinfo.io/203.0.113.10/json'
```

The documentation address will likely return a not-found or reserved result. Use an owned address for real practice. Expected output is JSON. Common errors include an unknown address and a rate limit.

Compare two providers for the same owned address and save both responses:

```bash
curl -sS 'https://ipinfo.io/json' -o geo1.json
curl -sS 'https://ipapi.co/json/' -o geo2.json
```

Both requests come from the local machine. Expected output is two JSON files. Common errors include a service outage.

A Python script can compare the saved records:

```python
import json
from pathlib import Path

first = json.loads(Path("geo1.json").read_text(encoding="utf-8"))
second = json.loads(Path("geo2.json").read_text(encoding="utf-8"))
for key in ("country", "city", "region"):
    print(key, first.get(key), "|", second.get(key))
```

`get` tolerates different field names. Expected output is three comparison lines. Common errors include a different key naming scheme. The limit is that agreement does not prove accuracy; two providers may use the same upstream data.

## Advanced Topics

Automation should store the provider name, API version, retrieval time and raw response. Compare results over time. A change in city may reflect a database update rather than a network move.

Multi-source workflows compare geolocation with hosting provider data and published data centre lists. A result that matches a provider's published region is more useful than one that points to an unrelated city. Keep the assessment separate from the raw claim.

Operational security matters. A lookup from the analyst's own machine reveals the analyst's address to the service. Use a research network. Do not use personal accounts.

Enterprise self-audit checks how the organization's public addresses map in major databases. Incorrect mappings can cause access control errors and misleading fraud decisions. Corrections can be submitted to providers.

## Limitations and Common Mistakes

Country-level accuracy is usually acceptable. City-level accuracy is often wrong. Coordinates should never be treated as a physical address. VPNs, proxies, mobile networks, anycast and cloud hosting all distort the result. A geolocation result never identifies a person. These points belong in every report.

## Related Notes

- [[Geolocation-Limitations]] develops the uncertainty argument.
- [[IP-Ownership]] explains registry country fields.
- [[Network-Ownership]] combines location with routing data.
- [[CDN-Identification]] explains anycast distortion.
- Related vault path: `01-Networking-Fundamentals/`.

## Supplementary discussion

### How providers differ

Commercial geolocation providers use different combinations of registry data, operator-published locations, latency measurement and user corrections. Some emphasize country accuracy. Others publish city and coordinate values with a confidence field. Two providers may appear to disagree because one reports a billing address and the other reports a network location.

An analyst should read the provider's own documentation about methodology. A provider that explains its methods allows a better confidence judgement. A provider that gives coordinates without any accuracy statement should be treated cautiously.

### Field by field reliability

| Field | Typical reliability | Reason |
|---|---|---|
| Country code | High | Registry data is widely available |
| Region or state | Medium | Derived from multiple sources |
| City | Low to medium | Often block-level assignment |
| Postal code | Low | Rarely tied to network data |
| Coordinates | Low for precise use | Representative point |
| Time zone | Medium | Often inferred from country |

### Worked case

An analyst looks up an owned address in two services. Both agree on the country and disagree on the city. One service includes a confidence value of low for the city field. The analyst records the country as corroborated and the city as a conflict. No coordinates are used.

A registry query for the covering prefix names a cloud provider. The analyst lowers confidence further and writes that the result probably reflects a data centre region rather than a customer location. The report explicitly states that no person or device location is inferred.

### Defensive perspective

Organizations can check how their public addresses map in major databases. Incorrect country values can trigger wrong language or access decisions. Submit corrections with evidence when possible.

Users should understand that location-based access controls are approximate. A service that blocks or allows content based on geolocation will make mistakes. Design systems that allow legitimate users to correct an error.

## Glossary
- Geolocation database: A table mapping address prefixes to locations.
- Accuracy: Closeness of an estimate to the true location.
- Precision: The level of detail shown in an output.
- Confidence: A provider measure of reliability.
- Anycast address: An address announced from several locations.
- VPN: A virtual private network that masks the original path.
- Proxy: An intermediary that forwards requests for a client.
- Point of presence: A location where a provider has equipment.

## Review questions
1. Which field is usually most reliable?

   Answer: Country code, because registry data is widely available.
2. Why can coordinates be misleading?

   Answer: They are often a representative point rather than a measured location.
3. Does geolocation identify a person?

   Answer: No. It estimates a network endpoint only.

## References

- [RFC 5737 — IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. Accessed 2026-11-27.
- [MaxMind GeoLite2 documentation](https://dev.maxmind.com/geoip/geolite2-free-geolocation-data) — MaxMind. Accessed 2026-11-27.
- [ipinfo.io API documentation](https://ipinfo.io/developers) — ipinfo. Accessed 2026-11-27.
- [ipapi.co documentation](https://ipapi.co/api/) — ipapi. Accessed 2026-11-27.
- [IANA — IPv4 Address Space Registry](https://www.iana.org/assignments/ipv4-address-space/) — IANA. Accessed 2026-11-27.
- [RFC 4271 — A Border Gateway Protocol 4](https://www.rfc-editor.org/rfc/rfc4271) — IETF. Accessed 2026-11-27.
