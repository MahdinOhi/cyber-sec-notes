---
title: BGPtools
aliases:
  - BGP Tools
  - BGP Looking Glass
tags:
  - osint
  - ip-network
  - bgp
  - sources
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# BGPtools

> [!info]+ Key idea
>
> BGPtools are public services that show how IP prefixes are routed on the Internet. They reveal which Autonomous System Numbers (ASNs) announce a prefix and which paths packets may take, but they are views from collection points, not proof of a single global route.

## 1. Fundamentals

Border Gateway Protocol (BGP) is the routing protocol that connects the networks of the Internet. Each network has an Autonomous System Number (ASN). Networks exchange reachability information by announcing prefixes. A prefix is a range of IP addresses written with a length, such as `198.51.100.0/24`. An announcement says, in effect, "this network can reach this prefix." Other networks choose paths based on those announcements and local policy.

BGPtools are services that collect, store, and display BGP announcements. They answer questions that a registry cannot. A registry says who holds a prefix. BGP data says who is announcing it right now and along which path. That difference makes BGPtools a core source for network OSINT (open-source intelligence).

The name "BGPtools" is used for more than one public service. One long-running academic resource is hosted by Washington University in St. Louis at `bgptools.wustl.edu`. A separate community project operates at `bgp.tools`. Both present routing data, but they differ in interface, coverage, and ownership. Because these services evolve, an investigator must confirm the current provider and read its documentation before relying on it. This note explains the common concepts and methods rather than the exact layout of one website.

A related concept is a looking glass. A looking glass is a server that lets anyone run a limited routing query, such as "show me the BGP route to this address from this vantage point." Many network operators and research projects host looking glasses. They are safe, read-only tools. They do not scan or probe a target. They simply display what the router already knows.

Why does this matter in OSINT? Three reasons. First, routing data can confirm that a prefix is active. Second, it can reveal the operator that currently announces an address, which may differ from the registered holder. Third, sudden changes in routing can be a lead in an investigation. A route origin change, a path change, or a new more-specific prefix may indicate a configuration change or an incident. Each of those is an indicator, not proof of malicious activity.

> [!note]+ Terminology note
>
> An AS path, or `AS_PATH`, is the list of ASNs that a BGP announcement has passed through. It is used in route selection. An origin ASN is the last ASN in the path and the network that first announced the prefix. The origin ASN is the value most often used in OSINT correlation.

BGP was standardized in the 1990s as the Internet moved away from an earlier routing system. Its design reflects trust between network operators. Each operator announces the prefixes it can reach and relies on peers to pass those announcements along. There is no central authority that checks every announcement in real time. That openness is why routing incidents happen and why public BGP data is valuable. A looking glass gives any observer a read-only window into this otherwise opaque process. Researchers used early looking glasses to debug routing problems. The same tools now support OSINT and security research.

Public BGP data also supports education. A student can watch a prefix appear in a collector, see the path change during maintenance, and compare the view from two regions. This builds intuition for how the Internet holds together. The habit of asking "which collector saw this" becomes natural with practice. It is the same habit that later protects the investigator from over-claiming in a report.

## 2. Technical Internals

To read BGP data correctly, an investigator needs a basic model of how the data is collected.

Routers exchange announcements with peers. A collector is a system that peers with many routers and records the announcements it hears. The recorded set is called a Routing Information Base (RIB). A RIB is a table of all known routes from the collector's point of view. Two well-known public collection programs are the Route Views Project and the RIPE NCC Routing Information Service (RIS). Many web-based BGPtools build their views on data from such collectors.

A collector sees the Internet from its own location and peer set. That view is partial. A route that reaches one collector may not reach another. An operator can also apply import and export policy that changes the path a peer sees. This is why a BGP lookup returns a view, not a universal truth. An investigator should say "collector X observed this path at this time," not "the Internet routes this way."

Several attributes matter in BGP analysis:

- `AS_PATH`: the sequence of ASNs in the announcement.
- Origin ASN: the network that originated the prefix.
- Next hop: the address of the next router on the path.
- Communities: tags that carry policy information.
- More-specific prefixes: a longer prefix such as `/24` announced inside a broader `/16`.

More-specific prefixes are especially important. An operator may announce a broad prefix and then a narrower one inside it. Routing usually prefers the narrower one because longest prefix match wins. A new more-specific prefix can change traffic flow without changing the holder of the address space.

The following Mermaid diagram shows how a prefix becomes a BGP-based observation.

```mermaid
flowchart TD
  A["Operator announces a prefix"] --> B["Peer routers receive the announcement"]
  B --> C["Collector records it in a RIB"]
  C --> D["BGP tool indexes the RIB"]
  D --> E["Investigator queries prefix or ASN"]
  E --> F["Tool shows paths and origin ASN"]
  F --> G["Investigator records collector and time"]
  G --> H["Treat as a view with known limits"]
```

The diagram shows why the result is a view. The chain starts with an operator announcement and passes through peers and a collector before reaching the investigator. Each step can filter or alter what is seen.

RPKI (Resource Public Key Infrastructure) adds a validation layer. A Route Origin Authorization (ROA) is a signed object that says which ASN may originate a prefix. A validator checks announcements against ROAs and labels them valid, invalid, or unknown. An "invalid" label means the origin is not authorized by the signed object. It may be a hijack, but it may also be a misconfiguration. Always look for a benign explanation first.

IRR (Internet Routing Registry) data is a second layer. Operators publish route objects in an IRR to describe the prefixes they plan to announce. An IRR comparison can show whether a live announcement matches the operator's declared policy. A mismatch is a lead, not a conclusion.

It helps to distinguish the control plane from the data plane. The control plane is the set of routing decisions and announcements. The data plane is the actual forwarding of packets. BGP data describes the control plane. A traceroute describes part of the data plane. They often agree, but they can differ because of filtering, load balancing, or asymmetric routing. An investigator who needs to know the path of a specific connection must measure the data plane directly. A BGP lookup alone cannot answer that question.

Collector bias is another technical detail. A collector's peer set determines what it sees. A collector peered with large transit providers sees broad paths. A collector peered with regional networks may see more-specific routes that the large providers filter. Neither view is wrong. They are different samples. Comparing several collectors is the only way to approach a complete picture. This is why serious routing analysis uses multiple data sources instead of one website.

BGP communities are tags attached to announcements. Operators use them for traffic engineering and policy. A community value can indicate the region where a route was learned or the action a peer should take. Communities are meaningful only inside the operator community that defines them. An investigator should not interpret a community value without its documentation. Recording the raw value is safe. Guessing its meaning is not.

## 3. Verification and Analysis

BGP data is strong evidence for routing observations and weak evidence for identity or intent. Analysis should separate four layers.

Observed facts are the exact values returned by a tool, with the collector and the time. Source claims are the operator's announcements and IRR objects. Corroborated findings appear when two independent collectors show the same origin and path, or when routing data agrees with a registry record and a valid ROA. Analytical assessments are inferences such as "traffic is likely entering through this provider." Unverified assumptions must be labelled.

Several failure modes matter. First, partial visibility. A collector may miss a path that exists elsewhere. Second, stale data. A cached view may show an announcement that was withdrawn hours ago. Third, AS path prepending. An operator may repeat its own ASN in the path to make a route look longer and less preferred. That is normal traffic engineering, not deception. Fourth, route leaks and hijacks. A leak is the announcement of routes to an unintended audience. A hijack is the announcement of a prefix by an unauthorized ASN. Both are real, but both are rare compared with ordinary configuration changes.

A common error is to equate origin ASN with the organization that operates a website. A prefix may be announced by a cloud provider or a content delivery network while the website belongs to a different organization. The origin ASN identifies the network that originates the address range. It does not identify the owner of every service on that range.

Another error is to treat a path as the route that a specific packet took. BGP paths describe control-plane decisions. They do not guarantee the data-plane path of a particular connection. Latency measurements and traceroutes are needed to study the actual path.

When sources conflict, record every value with a timestamp. Prefer a recent observation from more than one collector. Check whether a ROA or IRR object explains the difference. If uncertainty remains, lower the confidence level. A report that documents conflicting views is more trustworthy than one that picks a single answer.

> [!warning]+ Privacy boundary
>
> BGPtools show network-level routing data. Use them to study infrastructure, not individuals. Do not use routing data to locate or target private people. Read-only lookups are safe. Do not attempt to modify routing or to probe systems beyond authorized scope.

### A worked organizational example

Consider a classroom scenario. A university publishes a public service on an address inside a prefix it owns. The university wants to verify that the prefix is reachable through its expected provider. An investigator queries a public BGP data service for the prefix and sees two origins. One is the university's ASN. The other is a provider ASN that announces a more-specific prefix.

The correct finding is descriptive. The collector observed two announcements. The provider announcement is more specific and therefore likely preferred. The investigator then checks the university's IRR objects and finds a documented arrangement with that provider. This corroborates a legitimate explanation. The investigator does not call it a hijack. Without the IRR check, the second origin could have been misread as an incident. This example shows why BGP data must be paired with operator-declared policy.

### Common mistakes and misconceptions

| Mistake | Why it is wrong | Better practice |
|---|---|---|
| Treating one collector view as global truth | Each collector sees a partial view | Compare two or more collectors |
| Equating origin ASN with site owner | Hosting and CDN networks share prefixes | Corroborate with registry and DNS data |
| Reading prepending as deception | Prepending is normal traffic engineering | Check the pattern and operator policy |
| Calling every invalid ROA a hijack | Misconfiguration is common | Look for a benign explanation first |
| Assuming the BGP path is the packet path | BGP describes control-plane decisions | Use traceroute and latency data for paths |

## 4. Practical Implementation

The examples use public, documented endpoints and a single request each. They avoid aggressive polling.

### 4.1 Query routing data with curl

The objective is to retrieve the origin ASNs for a prefix. The example uses the documented RIPEstat API, which is a stable public source of routing data. `curl` is a command-line transfer tool available on Linux, macOS, and modern Windows.

```bash
# Documentation prefix from RFC 5737. Safe syntax example.
curl -sS "https://stat.ripe.net/data/bgp-ris-peer-routes/data.json?resource=192.0.2.0/24" \
  | python3 -m json.tool
```

The endpoint name and parameters should be confirmed against the live RIPEstat documentation, because public APIs evolve. The `resource` parameter is the prefix. `python3 -m json.tool` formats the JSON. Expected output is a JSON object with lists of peers and the routes each peer observes. An empty list means no collector saw a route for that prefix. That is a valid result for a documentation prefix.

### 4.2 Query ASN routes with Python

The objective is to list prefixes originated by an ASN. Install the dependency with `python3 -m pip install requests`.

```python
import requests

asn = "AS64496"  # Documentation ASN from RFC 6996
url = "https://stat.ripe.net/data/announced-prefixes/data.json"
params = {"resource": asn}

response = requests.get(url, params=params, timeout=15)
response.raise_for_status()
data = response.json()

prefixes = data.get("data", {}).get("prefixes", [])
for entry in prefixes[:10]:
    print(entry.get("prefix"), entry.get("timelines"))
```

`requests.get` sends the query. `params` builds the query string. `raise_for_status` stops on an HTTP error. The loop prints the first ten prefixes and their timelines. A timeline shows when a prefix was observed. Common errors are DNS failure, timeout, HTTP 404 for an unknown ASN, and HTTP 429 for excessive requests. On a 429, slow down. Do not retry in a tight loop.

### 4.3 Check a registry record for the prefix holder

The objective is to pair routing data with registration data. This second step prevents a common attribution error.

```bash
# RFC 5737 documentation prefix. Syntax example only.
curl -sS -H "Accept: application/rdap+json" \
  "https://rdap.db.ripe.net/ip/192.0.2.10" | python3 -m json.tool
```

The response names the holder of the prefix. Compare that name with the origin ASN from the routing query. Agreement supports a network-level association. Disagreement calls for more sources, such as RPKI validation and IRR objects.

### 4.4 Interpret an AS path

The objective is to read a returned AS path without over-claiming. A path such as `64500 64510 64496` is read from left to right. The rightmost value is the origin ASN. The leftmost value is the network closest to the collector. Repeated ASN values indicate prepending. This is a syntax example, not captured data. Code validation status: NOT_TESTED.

## 5. Advanced Topics

Advanced routing analysis combines collectors, registries, RPKI, and measurement data. A strong workflow starts with a prefix, queries two independent collectors for the current origin, checks the registry holder, validates the ROA, and then runs a traceroute from an authorized vantage point. Agreement across these layers raises confidence. Each layer still has a distinct meaning.

Route origin monitoring is a defensive use case. An operator watches for changes to the origin ASN of its own prefixes. A sudden change can indicate a misconfiguration or a hijack. This is a self-audit activity and stays within the operator's authorization. It does not involve probing third parties.

Historical routing data supports timeline analysis. Collectors archive RIB snapshots. A researcher can trace when a prefix first appeared, when the origin changed, and how long a change lasted. Each observation must carry a date and a collector name. A timeline of routing changes is more accurate than a single current snapshot.

Automation must respect public infrastructure. BGP data services publish rate limits and usage policies. Scripts should cache results, add delays, and use a clear `User-Agent`. If a large dataset is needed, use bulk RIB snapshots from Route Views or RIPE RIS instead of many live API calls. Bulk data is reproducible because the file can be identified and hashed.

OPSEC (operational security) still applies. Query logs can reveal what an investigator is studying. Use a dedicated research profile and keep it separate from personal accounts. Read-only lookups leave little trace on a target, but they are still records in the investigator's own environment.

Route leaks are worth studying as an advanced pattern. A leak happens when a network announces routes it learned from one provider to another provider, creating a path that bypasses normal policy. The result can be a sudden change in observed paths across many collectors. A route leak is usually an operational mistake, not an attack. An investigator who sees an unusual path should first check for a leak or a maintenance window. Only after benign explanations are ruled out should a more serious assessment be considered. This ordering prevents alarmist conclusions.

Historical analysis can also reveal how a service changed providers. A prefix that moves from one origin ASN to another over a period of days may reflect a migration. A RIB archive can show the exact transition. When paired with a public announcement from the organization, the routing change becomes a corroborated finding. When no public explanation exists, the change remains an observation with unknown cause. Both outcomes are acceptable. The report must state which one applies.

Finally, keep conclusions narrow. Say "collector X observed origin ASN Y for prefix Z at time T." Avoid saying "the traffic came from organization Y" unless registry, ROA, and DNS evidence all agree. Precision protects the credibility of the report and prevents a routing observation from becoming an unsupported claim about people.

## Summary

BGPtools are public services that display BGP routing data from collection points. They reveal origin ASNs, AS paths, and more-specific prefixes. They are views, not global truth. Pair routing data with registry records, IRR objects, RPKI validation, and measurement data. Record the collector and the time. Use the data for network-level analysis and never to target individuals.

## References

- [BGPtools at Washington University in St. Louis](https://bgptools.wustl.edu/) — WUSTL. Accessed 2026-11-27.
- [bgp.tools community project](https://bgp.tools/) — bgp.tools project. Accessed 2026-11-27.
- [RIPE NCC Routing Information Service](https://www.ripe.net/analyse/internet-measurements/routing-information-service-ris) — RIPE NCC. Accessed 2026-11-27.
- [Route Views Project](https://routeviews.uoregon.edu/) — University of Oregon. Accessed 2026-11-27.
- [RIPEstat API documentation](https://stat.ripe.net/docs/) — RIPE NCC. Accessed 2026-11-27.
- [RFC 4271 — Border Gateway Protocol 4](https://www.rfc-editor.org/rfc/rfc4271) — IETF. Accessed 2026-11-27.
- [RFC 6483 — Validation of Route Origin](https://www.rfc-editor.org/rfc/rfc6483) — IETF. Accessed 2026-11-27.
