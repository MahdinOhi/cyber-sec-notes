---
title: RDAP
aliases:
  - Registration Data Access Protocol
  - RDAP vs WHOIS
tags:
  - linux
  - ethical-hacking
  - reconnaissance
  - whois
  - rdap
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# RDAP

> [!info]+ Key idea
>
> RDAP is the IETF's modern replacement for WHOIS: it uses HTTP and JSON with defined object classes, standardized query paths, bootstrap discovery through IANA registries, and optional authentication and access control, while remaining constrained by the same privacy redaction that affects WHOIS.

## Why RDAP exists

WHOIS, specified in RFC 3912, is a product of an earlier internet. It has no structured response format, no internationalization, and no security services. The IETF began work on a replacement in the WEIRDS working group, and the result is the Registration Data Access Protocol. RDAP keeps the essential function of WHOIS, answering who is responsible for an internet resource, but rebuilds the delivery on modern web standards.

The precise relationship matters. RDAP is not a wrapper around WHOIS and not a new paint job on port 43. It is a different protocol with a different transport, a different data model, and a different discovery mechanism. Understanding which RFC does what is the cleanest way to avoid confusion.

## The RFC map

A precise reading of the standards is one of the main goals of this note. The relevant documents are:

- RFC 3912, WHOIS Protocol Specification, September 2004, defines the legacy port 43 protocol. It is the baseline, not part of RDAP.
- RFC 7480, HTTP Usage in RDAP, March 2015, defines how RDAP uses HTTP, including media types and error handling.
- RFC 7481, Security Services for RDAP, March 2015, describes authentication, authorization, and privacy considerations.
- RFC 7482, RDAP Query Format, March 2015, defined the original query paths. It has been obsoleted by RFC 9082.
- RFC 7483, JSON Responses for RDAP, March 2015, defined the original JSON structures. It has been obsoleted by RFC 9083.
- RFC 7484, Finding the Authoritative Registration Data (RDAP) Service, March 2015, defines the bootstrap registries used to discover which server answers a query. It has been obsoleted by RFC 9224 and updated by RFC 8521.
- RFC 9082, RDAP Query Format, June 2021, is the current query-format specification.
- RFC 9083, JSON Responses for RDAP, June 2021, is the current response specification and holds the status of an Internet Standard, STD 95.
- RFC 9224, Finding the Authoritative Registration Data Service, February 2022, is the current bootstrap specification and obsoletes RFC 7484.
- RFC 8521, RDAP Object Tagging, augments the model by defining tags that can mark objects, for example to indicate redaction.

> [!important]+ Cite the current documents
>
> Many articles still cite RFC 7484 as the RDAP bootstrap specification and RFC 7483 as the JSON response specification. Those documents were important historically but have been obsoleted. For current work, cite RFC 9224 for discovery and RFC 9083 for responses, while acknowledging RFC 7484 and RFC 7483 as their predecessors.

## Transport and query format

RDAP runs over HTTP, normally HTTPS, rather than a raw TCP socket. This brings familiar web infrastructure: TLS, status codes, caching, proxies, and standard authentication mechanisms. The media type for RDAP responses is `application/rdap+json`, and clients should send an Accept header requesting it.

Queries use predictable URL paths, defined by RFC 9082. The main forms are:

- `/domain/<name>` for a domain name, such as `/domain/example.com`.
- `/ip/<address>` for an IP address or prefix.
- `/autnum/<asn>` for an autonomous system number.
- `/nameserver/<name>` for a name server.
- `/entity/<handle>` for an entity such as a registrar or registrant handle.
- `/help` for information about what the server supports.

A complete query combines a base URL with one of these paths. Where WHOIS required knowing which port 43 server to ask and how it formatted replies, RDAP gives you a stable URL pattern and a machine-readable answer.

## Discovery through bootstrap registries

Before you can query a domain, you must know which RDAP server is authoritative for it. RFC 7484 introduced the idea of bootstrap service registries published by IANA; RFC 9224 is the current specification. IANA publishes JSON registries for the domain name space and for IPv4, IPv6, and autonomous system number space. A client fetches the appropriate registry, finds the longest matching entry, and uses the associated base URL.

For domain names, matching is done label by label from right to left. A query for `a.b.example.com` matches a `com` entry, and if a more specific `example.com` entry exists, the longest match wins. For IP addresses and AS numbers, matching follows longest-prefix rules similar to routing.

The registry files are available from IANA under the `data.iana.org/rdap/` path, with names such as `dns.json`, `ipv4.json`, `ipv6.json`, and `asn.json`. A client should cache these files and honor HTTP cache headers rather than downloading them on every query, which is exactly the behavior recommended in the bootstrap specification.

```mermaid
flowchart TD
    Q["Query example.com"] --> B["Fetch IANA dns.json bootstrap"]
    B --> M["Longest label match from right"]
    M --> U["Authoritative base URL"]
    U --> D["GET base URL plus /domain/example.com"]
    D --> J["Parse application/rdap+json response"]
```

The diagram shows the discovery and query sequence. The bootstrap step is the key difference from WHOIS: instead of a locally maintained list of servers, RDAP uses a machine-readable registry published by IANA, which reduces the staleness problem.

## The JSON data model

RFC 9083 defines a set of object classes. The main ones are domain, nameserver, entity, ip network, and autnum. Every object carries an `objectClassName` identifying its type. Responses include an `rdapConformance` array indicating which specifications the server follows, commonly `rdap_level_0`.

Common structures include `events`, which record actions such as registration and expiration with dates; `status`, an array of state strings; `links`, which provide related URLs including a self link; `notices` and `remarks`, which carry human-readable text such as terms of service or redaction explanations; `port43`, which names the legacy WHOIS server for the same object; and `publicIds`, which map identifiers such as an IANA registrar ID. Contact information is represented using jCard, a JSON form of vCard, in a `vcardArray`.

```json
{
  "rdapConformance": ["rdap_level_0"],
  "objectClassName": "domain",
  "ldhName": "example.com",
  "status": ["clientTransferProhibited"],
  "events": [
    { "eventAction": "registration", "eventDate": "1995-08-14T04:00:00Z" },
    { "eventAction": "expiration", "eventDate": "2027-08-13T04:00:00Z" }
  ],
  "port43": "whois.example-registry.test"
}
```

This illustrative response is fabricated for learning. It shows the shape of a domain object: a conformance marker, an object class, the name, a status array, events with dates, and the legacy WHOIS server reference. Real responses include many more fields and may omit optional ones. Note that a `port43` member is a hostname, not a URL, because WHOIS has no URI scheme.

Clients must ignore unrecognized members, because servers may add extensions. Extension members should carry a registered prefix, and conformance to extensions is indicated in `rdapConformance`. This extensibility is a deliberate design feature of RFC 9083.

## Authentication and privacy

RFC 7481 describes security services for RDAP. Unlike WHOIS, RDAP has a framework for authentication, authorization, and differentiated access. A server can return less data to an unauthenticated client and more to an authenticated one, and it can explain the reduction using notices and object tags. This is the mechanism by which registries comply with data-protection rules while still offering a useful public service.

In practice, most public RDAP endpoints return redacted data. Contact details are removed or replaced, and a notice explains why. The redaction is a policy decision driven by law and regulator requirements, not a bug in RDAP. Do not attempt to circumvent it. The Registrant-Privacy note covers this in detail.

## Advantages over WHOIS

RDAP offers several concrete improvements. Responses are structured JSON, so parsing is reliable. Queries use standard HTTP, so existing tools and libraries work. The bootstrap mechanism is machine-readable and centrally published. Internationalized domain names have defined representations. Error responses use HTTP status codes. Security services and differentiated access are part of the design rather than afterthoughts. Object classes give consistent semantics across registries.

## Remaining limitations

RDAP is not magic. Coverage depends on registry and registrar deployment, and some operators have been slower than others. Data is still redacted, so many fields that older tutorials assume are available are absent. Authentication may be required for fuller responses, which raises the question of who is entitled to access registration data and under what rules. Bootstrap registries may lag behind newly delegated resources. RDAP also does not solve the underlying problem that registration data can be stale or inaccurate. Finally, RDAP returns registration data, not evidence that a host is live or a service is vulnerable. See [[Limitations-Whois]] for the combined boundary.

## Practical use

A quick RDAP query can be made with standard command-line tools against a known base URL, or by fetching the bootstrap registry first. Python with `requests` is the most convenient approach for structured work and is developed fully in [[Python-Automation-Whois]]. The essential steps are: fetch the IANA bootstrap file for the resource type, find the longest match, build the URL, send a GET with the RDAP Accept header, and parse the JSON.

```bash
curl -s -H 'Accept: application/rdap+json' \
  https://rdap.verisign.com/com/v1/domain/example.com | head -c 800
```

Purpose: fetch the first part of an RDAP response for a domain from a known base URL. Syntax: `curl -s` for silent mode, `-H` sets the Accept header, and `head -c` limits output. Required privileges: none. Expected output: a JSON fragment. Common errors: a 404 if the base URL is wrong for the domain's registry, or a certificate error. Security implications: the query goes to the registry's RDAP server. Verification: check that the response contains `rdapConformance` and `objectClassName`. The base URL shown is illustrative and should be confirmed against the current IANA bootstrap registry rather than hard-coded.

## Summary

RDAP is the modern replacement for WHOIS, standardized across several RFCs. RFC 9082 defines queries, RFC 9083 defines JSON responses and is an Internet Standard, RFC 7480 defines HTTP usage, RFC 7481 defines security services, and RFC 9224 is the current bootstrap specification that obsoletes RFC 7484. RDAP provides structured data, predictable query paths, machine-readable discovery, internationalization, and a framework for authentication, while sharing WHOIS's exposure to redaction and stale data. Use it when you need reliable parsing and document the endpoint you queried.

## Worked example: a full RDAP lookup from scratch

This exercise performs an RDAP query without relying on a hard-coded server URL. It uses only `curl` and Python's standard library, then repeats with `requests` for convenience. Use a domain you own and record each step.

First fetch the IANA domain bootstrap registry:

```bash
curl -s https://data.iana.org/rdap/dns.json -o /tmp/dns-bootstrap.json
python -m json.tool /tmp/dns-bootstrap.json | head -n 30
```

Purpose: download and inspect the bootstrap registry. Expected output: JSON with a version, publication date, and services array. Common errors: a network failure or a changed layout. Verification: confirm a `services` key exists.

Next find the authoritative base URL for the domain's top-level domain:

```python
import json
from pathlib import Path

with Path("/tmp/dns-bootstrap.json").open(encoding="utf-8") as handle:
    registry = json.load(handle)

for entries, urls in registry["services"]:
    if "com" in [e.lower() for e in entries]:
        print(urls[0])
        break
```

Purpose: locate a base URL by matching the TLD entry. Expected output: an HTTPS URL. The code iterates over the services array and prints the first URL for a matching entry. Common errors: no match if the TLD differs, or a schema change. Verification: open the registry file and confirm the entry.

Finally query the domain and inspect key fields:

```python
import json
import urllib.request

url = "https://rdap.example-registry.test/v1/domain/example.com"
request = urllib.request.Request(url, headers={"Accept": "application/rdap+json"})
with urllib.request.urlopen(request, timeout=15) as response:
    data = json.load(response)

print(data.get("objectClassName"))
for event in data.get("events", []):
    print(event.get("eventAction"), event.get("eventDate"))
```

Purpose: fetch and summarize an RDAP domain object using the standard library. Prerequisites: Python 3.11 or newer and a real base URL from the previous step. Expected output: an object class and a list of events. Common errors: a 404 from a wrong base URL or an HTTP error from a provider. Verification: confirm `rdapConformance` appears. The URL shown is a placeholder.

This sequence makes the bootstrap mechanism concrete. You did not need to know in advance which registry served the domain; the IANA registry told you. That is the practical improvement RFC 7484 introduced and RFC 9224 now specifies.

## Comparing the two protocols directly

The following table summarizes the precise differences. It is worth memorizing because it encapsulates why the IETF built a replacement.

| Property | WHOIS | RDAP |
|---|---|---|
| Specification | RFC 3912 | RFC 9082 queries, RFC 9083 responses |
| Transport | Raw TCP port 43 | HTTP, normally HTTPS |
| Response format | Free-form text | Structured JSON |
| Media type | None defined | application/rdap+json |
| Discovery | Client server list and referrals | IANA bootstrap registries, RFC 9224 |
| Query paths | Provider-specific text | Standardized paths such as /domain/name |
| Internationalization | Absent | Defined representations |
| Security services | None | Framework in RFC 7481 |
| Error signalling | Text or connection close | HTTP status codes |
| Extensibility | None defined | Conformance flags and registered extensions |

Reading the rows, RDAP is not merely a new format; it rebuilds discovery, querying, error handling, and security on web standards. The remaining similarity is the underlying purpose and the exposure to redaction, which is a policy issue rather than a protocol issue.

## Common mistakes and misconceptions

One common error is citing RFC 7484 as the current bootstrap specification. It was important historically but has been obsoleted by RFC 9224. Similarly, RFC 7483 was obsoleted by RFC 9083. Use the current documents when you write references.

Another misconception is that RDAP always returns more data than WHOIS. Access policies differ, and an unauthenticated RDAP response may be as redacted as a WHOIS record. The advantage is structure and clarity about what was withheld, not necessarily volume.

A third mistake is hard-coding base URLs. Providers change endpoints; the bootstrap registry is the authoritative source.

## Knowledge check

1. Which RFC defines RDAP JSON responses? Answer: RFC 9083, an Internet Standard.
2. Which RFC defines query paths? Answer: RFC 9082.
3. Which RFC defines bootstrap discovery currently? Answer: RFC 9224, which obsoletes RFC 7484.
4. What media type does RDAP use? Answer: application/rdap+json.
5. How is the authoritative server found? Answer: through IANA bootstrap registries with a longest match.
6. Does RDAP eliminate redaction? Answer: no; it expresses it more clearly.

## References

- [RFC 9083: JSON Responses for the Registration Data Access Protocol (RDAP)](https://www.rfc-editor.org/rfc/rfc9083) — S. Hollenbeck, A. Newton, IETF, June 2021. Accessed 2026-11-25.
- [RFC 9082: Registration Data Access Protocol (RDAP) Query Format](https://www.rfc-editor.org/rfc/rfc9082) — S. Hollenbeck, A. Newton, IETF, June 2021. Accessed 2026-11-25.
- [RFC 7484: Finding the Authoritative Registration Data (RDAP) Service](https://www.rfc-editor.org/rfc/rfc7484) — M. Blanchet, IETF, March 2015. Accessed 2026-11-25.
- [RFC 9224: Finding the Authoritative Registration Data (RDAP) Service](https://www.rfc-editor.org/rfc/rfc9224) — IETF, February 2022. Accessed 2026-11-25.
- [RFC 7481: Security Services for the Registration Data Access Protocol](https://www.rfc-editor.org/rfc/rfc7481) — S. Hollenbeck, N. Kong, IETF, March 2015. Accessed 2026-11-25.
- [IANA RDAP Registries](https://data.iana.org/rdap/) — IANA, current. Accessed 2026-11-25.
