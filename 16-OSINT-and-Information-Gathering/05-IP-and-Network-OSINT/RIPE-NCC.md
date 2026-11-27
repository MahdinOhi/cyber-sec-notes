---
title: RIPE NCC
aliases:
  - RIPE Database
  - RIPEstat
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

# RIPE NCC

> [!info]+ Key idea
>
> RIPE NCC is the Regional Internet Registry (RIR) for Europe, the Middle East, and parts of Central Asia. Its public databases tell an investigator who was allocated an IP prefix or an Autonomous System Number (ASN), but registration data is a record of allocation, not proof of current use.

## 1. Fundamentals

RIPE NCC stands for Réseaux IP Européens Network Coordination Centre. It is one of five Regional Internet Registries (RIRs) in the world. An RIR is an organization that manages the allocation and registration of Internet number resources in a specific region. Those resources are IPv4 addresses, IPv6 addresses, and Autonomous System Numbers (ASNs). An ASN is a unique number that identifies a network that speaks Border Gateway Protocol (BGP) to other networks.

The organization grew out of the RIPE community, which began meeting in 1989. RIPE NCC was established in 1992 as the first RIR. The original task was to coordinate the allocation of IP addresses for European network operators. As the Internet grew, the RIR model spread to other regions and RIPE NCC became a reference point for registry practice. Understanding this history helps explain why the RIPE Database is rich in routing-policy data. The community wrote routing policy specifications before modern databases existed. Those specifications became RPSL.

RIPE NCC serves Europe, the Middle East, and parts of Central Asia. The other RIRs cover different regions. ARIN covers North America and part of the Caribbean. APNIC covers the Asia Pacific region. LACNIC covers Latin America and the Caribbean. AFRINIC covers Africa. When an investigator looks up an IP address, the first job is to find which RIR holds the record. That choice decides which registry database to query.

The main public resource is the RIPE Database. It stores records written in a format called RPSL (Routing Policy Specification Language). RPSL is a structured text format for describing networks, routing policies, and the people or organizations responsible for them. A typical RPSL object describes an inetnum (an IPv4 range), an inet6num (an IPv6 range), an aut-num (an ASN), or a route object (a prefix that a network announces). Each object has attributes such as `descr` (description), `org` (organization), `country`, `mnt-by` (maintainer), and `source: RIPE`.

Why does this matter for open-source intelligence (OSINT)? Because the RIPE Database is public and authoritative for its region. It is a primary source. A primary source is an original record created by the organization that manages the data. When an investigator needs to know which organization holds a block of addresses, the RIR record is a better starting point than a third-party geolocation website. The record also carries timestamps and references that support verification.

RIPE NCC also operates two tools that are widely used in network research. RIPEstat is a web service and API that aggregates routing, registration, and measurement data for IPs, prefixes, and ASNs. RIPE Atlas is a global network of small probes that measure connectivity, latency, and DNS behavior from many vantage points. Both tools are public and are documented by RIPE NCC.

> [!note]+ Terminology note
>
> A prefix is a range of IP addresses written with a length, for example `198.51.100.0/24`. The number after the slash is the prefix length. It says how many bits are fixed. A shorter prefix such as `/16` covers more addresses than a longer prefix such as `/24`.

The five RIRs divide the world by region. The table below is a quick reference for choosing a registry.

| RIR | Main region | RDAP base URL |
|---|---|---|
| RIPE NCC | Europe, Middle East, parts of Central Asia | `https://rdap.db.ripe.net/` |
| ARIN | Canada, United States, parts of the Caribbean | `https://rdap.arin.net/registry/` |
| APNIC | Asia Pacific | `https://rdap.apnic.net/` |
| LACNIC | Latin America and Caribbean | `https://rdap.lacnic.net/rdap/` |
| AFRINIC | Africa | `https://rdap.afrinic.net/rdap/` |

The boundaries are not always intuitive. Some operators in the Middle East are served by RIPE NCC, while others are served by AFRINIC or APNIC. An investigator should confirm the region with the IANA (Internet Assigned Numbers Authority) registry. IANA allocates address blocks to the RIRs and publishes the authoritative list at `iana.org/assignments/ipv4-address-space`. That list is the cleanest way to map a top-level block to a registry before a query.

## 2. Technical Internals

To understand what RIPE returns, an investigator must understand how the registry data is organized and served.

The RIPE Database stores objects. Each object has a type and a set of attributes. Important object types for IP OSINT include:

- `inetnum` and `inet6num`: the IPv4 and IPv6 address ranges that were allocated or assigned.
- `aut-num`: the ASN and its routing policy.
- `route` and `route6`: the IPv4 and IPv6 prefixes that a network announces in BGP.
- ` organisation` and `person`: contact and ownership records. These are heavily reduced today because of privacy rules.
- `mnt-by`: the maintainer object that controls who may change a record.

RIPE publishes this data in several ways. The classic interface is the RIPE Database web query at `apps.db.ripe.net/search`. The modern machine-readable interface is RDAP (Registration Data Access Protocol). RDAP is defined in RFC 7484 and RFC 9083. It returns registration data as JSON (JavaScript Object Notation, a lightweight data format). The RIPE RDAP endpoint is `https://rdap.db.ripe.net/`. A query for an IP address returns the closest matching object with fields such as `handle`, `name`, `startAddress`, `endAddress`, `ipVersion`, and `country`.

RIPEstat exposes a different set of data through an API at `https://stat.ripe.net/data/`. Each call targets a specific "data module." Examples include:

- `overlay-network-info`: basic information about a prefix or ASN.
- `bgp-ris-asn-routes`: prefixes originated by an ASN.
- `dns-lookup`: historical DNS data for a name.
- `geolocation`: RIPE's own geolocation estimate for an IP or prefix.
- `asn-neighbours`: ASNs that connect to a given ASN.

RIPE Atlas returns measurement data from probes. A measurement can be a ping (ICMP Echo), a traceroute (a test that shows the path packets take), a DNS query, or an HTTP request. Results show real network behavior from thousands of vantage points.

The following Mermaid diagram shows how an IP address becomes registry data and then an OSINT observation.

```mermaid
flowchart TD
  A["Investigator has an IP address"] --> B["Find the correct RIR by region"]
  B --> C["Query RIPE RDAP or RIPE Database"]
  C --> D["Receive inetnum or inet6num object"]
  D --> E["Read prefix, org, country, timestamps"]
  E --> F["Cross-check with RIPEstat routing data"]
  F --> G["Record source URL and query time"]
  G --> H["Treat result as allocation data, not current use"]
```

The diagram has two important limits built into the last two steps. First, every query is a snapshot with a time, so it must be recorded. Second, the registry shows allocation, not live use. An organization may hold a prefix and lease part of it to a hosting provider, a virtual private network (VPN) service, or a cloud platform. The RIR record names the holder. It does not name the customer that uses a specific address at a specific moment.

RPSL also supports hierarchical allocations. A large organization can receive a big block and then assign smaller sub-blocks to customers. Those smaller assignments appear as nested objects. An investigator who stops at the top-level object may miss the more specific record that names the actual operator. The correct method is to look for the longest, most specific prefix that contains the IP.

RIPE NCC also operates a Resource Public Key Infrastructure (RPKI). RPKI is a security framework that binds an IP prefix to the ASN that is authorized to announce it. The binding is stored in a signed object called a Route Origin Authorization (ROA). A relying party validator checks ROAs and produces a list of valid route origins. Network operators use that list to reject routes that claim a prefix from an unauthorized ASN. For an investigator, a valid ROA is strong evidence about which ASN is authorized to originate a prefix. It is still not evidence about physical location or about who controls a host inside the prefix. RIPE NCC acts as a certification authority and a trust anchor in this system, and its RPKI dashboard publishes the signed objects for resources in its region.

## 3. Verification and Analysis

Registration data is strong evidence for allocation and weak evidence for identity. This distinction drives the verification workflow.

Consider the claim: "This IP address belongs to a company in Germany." The RIPE record may show a German organization and a German country code. That supports the claim about the registered holder. It does not prove that traffic from the address originates in Germany. The holder may announce the prefix from data centers in several countries. BGP (Border Gateway Protocol, the routing protocol of the Internet) can move a prefix to a different location in minutes. A geolocation service that places the IP in Germany may simply be reading the registry country field. That is circular reasoning, not independent confirmation.

Good analysis separates four categories of information:

1. Observed facts: the RDAP response contained a specific `country` and `name` value at a specific time.
2. Source claims: RIPE asserts that the organization is the holder of the resource.
3. Corroborated findings: RIPEstat routing data, reverse DNS, and a second registry or routing source all point to the same network.
4. Analytical assessments and unverified assumptions: any statement about who is currently using the address or where the user is located.

False positives are common. Privacy rules introduced after the General Data Protection Regulation (GDPR) reduced the personal contact data in RIR databases. Many records now show a role account or a registrar-style contact instead of an individual. An investigator must not infer a person's identity from a reduced record. The absence of a name is not evidence of concealment. It is usually the result of a privacy policy.

Another limitation is data staleness. A record can remain unchanged after a transfer of addresses. RIPE supports transfers, but the database may lag behind the commercial reality. The `last-modified` attribute helps, but it is only as accurate as the registrant's updates.

### A worked organizational example

Consider a safe classroom scenario. A public research institute publishes a web service and sees traffic from an address inside a RIPE-managed prefix. The institute wants to understand the source of automated requests in its own logs. The investigator queries RDAP and finds the prefix registered to a hosting company in a European country. The record includes a change date and an organization handle.

The correct finding is narrow. The address lies within a prefix allocated to that hosting company. That is an allocation fact. The investigator then queries RIPEstat for the origin ASN and sees the same company. This corroborates the network association at the routing level. The investigator does not claim that the hosting company caused the traffic. A hosting prefix contains many customers. The investigator also does not claim a physical location for the host. The country in the record belongs to the registered holder. By keeping these statements separate, the report remains accurate and useful.

### Common mistakes and misconceptions

| Mistake | Why it is wrong | Better practice |
|---|---|---|
| Treating the registry country as the host location | The country belongs to the holder | Use routing and measurement data for location hints |
| Stopping at the top-level block | Sub-blocks can name the actual operator | Find the most specific prefix that contains the IP |
| Reading a role contact as a person | Privacy rules reduced personal data | Report the organization, not an individual |
| Trusting a cached copy of a record | Caches become stale after transfers | Query RIPE directly and record the time |
| Assuming a geolocation service is independent | It may reuse the registry country | Check the upstream source of each estimate |

When conflicts appear, prefer the more specific record, the newer timestamp, and the source closer to the data origin. Document every conflict instead of forcing agreement. A report that says "two sources disagree about the holder" is more trustworthy than a report that silently picks one.

> [!warning]+ Privacy boundary
>
> RIPE Database records are public, but they are not a license to collect personal data about individuals. Use the data to identify networks and organizations. Do not build profiles of private people from contact attributes. Follow the privacy policy of the registry and the law of the relevant region.

## 4. Practical Implementation

This section shows three ways to query RIPE data. All use public endpoints and low request rates.

### 4.1 Query RDAP with curl

The objective is to retrieve the registry record for a public IP address. `curl` is a command-line tool for transferring data with URLs. It is installed on most Linux and macOS systems and on Windows 10 and later.

```bash
# Replace the example address with a public address you are authorized to research.
curl -sS -H "Accept: application/rdap+json" \
  "https://rdap.db.ripe.net/ip/192.0.2.10" | python3 -m json.tool
```

The `-sS` flags keep progress output quiet but still show errors. The `Accept` header asks the server for RDAP JSON. The URL path `/ip/` is followed by the address. `python3 -m json.tool` formats the JSON for reading. Expected output is a JSON object with fields such as `handle`, `name`, `startAddress`, `endAddress`, `country`, and `events`. An error object with a 404 status means the address is not managed in the RIPE region or has no object. In that case, try the other RIRs.

The address `192.0.2.10` is from the documentation range reserved by RFC 5737. It is used here only as a safe example. It will not return a real registration record.

### 4.2 Query RIPEstat with Python

The objective is to fetch routing information for a prefix. The dependency is the `requests` library, installed with `python3 -m pip install requests`. The script respects rate limits by making a single request.

```python
import requests

# Documentation prefix from RFC 5737. Safe for a classroom example.
prefix = "192.0.2.0/24"
url = "https://stat.ripe.net/data/overlay-network-info/data.json"
params = {"resource": prefix}

response = requests.get(url, params=params, timeout=15)
response.raise_for_status()
data = response.json()

for item in data.get("data", {}).get("sources", []):
    print(item.get("resource"), item.get("origin_AS"))
```

`requests.get` sends the HTTP GET request. `params` builds the query string. `raise_for_status` stops the script on an HTTP error. `.json()` parses the response. The loop prints the resource and the originating ASN from each source. If the prefix has no route in the RIPEstat data, the loop prints nothing. That is a valid result and not an error.

Common errors include a DNS failure, a timeout, and an HTTP 429 (too many requests). Handle a 429 by slowing down, not by retrying faster.

### 4.3 Query the RIPE Database with whois-style RDAP fallback

The objective is to find the most specific object for an address. Many systems still ship a `whois` client. RIPE reduced legacy port-43 WHOIS in favor of RDAP, so RDAP is the reliable path. The `whois` command may still work against other registries.

```powershell
# On Windows PowerShell, Invoke-RestMethod performs the same job as curl.
$uri = "https://rdap.db.ripe.net/ip/192.0.2.10"
$record = Invoke-RestMethod -Uri $uri -Headers @{ Accept = "application/rdap+json" }
$record.name
$record.country
$record.events | Format-Table eventAction, eventDate
```

`Invoke-RestMethod` parses JSON automatically. The final lines print the object name, country, and event history. `Format-Table` arranges the events as columns.

All output shown in this section is illustrative. It is not captured output from a live query. Code validation status: NOT_TESTED.

## 5. Advanced Topics

At an advanced level, RIPE data becomes one input in a multi-source workflow. An investigator can combine RDAP registration, RIPEstat routing, RIPE Atlas measurements, and passive DNS into a single evidence record. The goal is to reduce dependence on any one provider.

Automation must stay gentle. RIPE publishes rate limits for its APIs. A script that queries thousands of addresses should add delays, cache results, and use a descriptive User-Agent header. Bulk scraping can block the investigator and harms a shared public resource. If a larger dataset is needed, use the bulk data downloads and data mirrors that RIPE provides for research instead of hammering the API.

Operational security (OPSEC) matters here. OPSEC is the practice of protecting information about one's own activities. Query patterns can reveal what an investigator is researching. Use a dedicated research account, keep research separate from personal accounts, and avoid logging queries into shared systems that the target can read.

Enterprise teams use RIPE data defensively. A network operator can monitor RIPEstat for unexpected changes in the origin ASN of its own prefixes. That detection technique is called route origin monitoring. A sudden change may indicate a misconfiguration or a hijack. This is a self-audit use case and is fully defensive.

Research value also comes from RIPE Atlas. Measurements from many probes can show whether a service is reachable from different regions and whether DNS answers differ by location. That helps an investigator test a geolocation claim without relying on a commercial map. A traceroute from a probe in one continent may show a different last hop than a traceroute from another continent. That difference can reveal which regional anycast node answers. Anycast is a technique where the same IP address is announced from multiple locations and the network routes a user to the nearest one. This is why an IP can appear in several cities at once. RIPE Atlas is one of the few public tools that can demonstrate this directly.

RPKI data adds another advanced check. An investigator can query a validator or a public RPKI view to see whether a prefix has a ROA and which ASN it authorizes. A match between the RIR record, the RIPEstat origin ASN, and the ROA is a strong corroborated finding. A mismatch is a signal to investigate further, not proof of an attack. Misconfigurations are common. A prefix may be announced from a different ASN because of a legitimate temporary arrangement. Always look for a second explanation before writing a strong conclusion.

Finally, keep the terminology precise in reports. Say "the RIPE Database lists the holder of this prefix as organization X as of date Y." Do not say "the IP is in Germany" unless independent evidence supports the physical location. Precision protects the credibility of the whole report.

## Summary

RIPE NCC is a primary source for IP and ASN registration in its region. Its RIPE Database, RDAP service, RIPEstat, and RIPE Atlas give an investigator authoritative data and measurements. The data shows allocation and routing, not current physical location or individual identity. Verify with more specific records and independent sources, respect rate limits and privacy rules, and state limits clearly.

## References

- [RIPE NCC — About the RIR](https://www.ripe.net/about-us/what-we-do/) — RIPE NCC. Accessed 2026-11-27.
- [RIPE Database documentation](https://docs.ripe.net/User-Manuals/ripe-database/) — RIPE NCC. Accessed 2026-11-27.
- [RIPEstat API documentation](https://stat.ripe.net/docs/) — RIPE NCC. Accessed 2026-11-27.
- [RIPE Atlas documentation](https://atlas.ripe.net/docs/) — RIPE NCC. Accessed 2026-11-27.
- [RFC 7484 — Registration Data Access Protocol (RDAP)](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [RFC 9083 — JSON Responses for RDAP](https://www.rfc-editor.org/rfc/rfc9083) — IETF. Accessed 2026-11-27.
- [RPSL — Routing Policy Specification Language](https://www.rfc-editor.org/rfc/rfc2282) — IETF. Accessed 2026-11-27.
- [IANA IPv4 address space registry](https://www.iana.org/assignments/ipv4-address-space/ipv4-address-space.xhtml) — IANA. Accessed 2026-11-27.
- [RIPE NCC RPKI documentation](https://docs.ripe.net/manuals/rpki/) — RIPE NCC. Accessed 2026-11-27.
