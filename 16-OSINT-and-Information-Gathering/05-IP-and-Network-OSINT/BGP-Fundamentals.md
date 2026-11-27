---
title: BGP Fundamentals
aliases:
  - Border Gateway Protocol
  - BGP Routing Basics
tags:
  - osint
  - routing
  - bgp
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# BGP Fundamentals

> [!info]+ Key idea
>
> BGP is the protocol that networks use to exchange routing information on the Internet. It describes paths of autonomous system numbers rather than physical links. An analyst reads BGP data to see who announces a prefix and which networks carry traffic to it.

The Border Gateway Protocol, or BGP, is often called the glue that holds the Internet together. Each autonomous system announces the address prefixes it can reach. Neighbouring systems pass those announcements onward, adding their own number to the path. The result is a path vector: a list of autonomous systems that a packet would traverse. This note explains the protocol at a level useful for OSINT. It connects to [[Autonomous-System-Numbers]], [[ASN-Lookup]], [[Network-Ownership]] and [[BGPtools]].

## Fundamentals

BGP was standardized as version 4 in RFC 4271. It runs over a reliable transport connection on port 179. Two routers that exchange BGP messages are called peers or neighbours. A peer may be in the same autonomous system, which is internal BGP, or in a different system, which is external BGP.

The basic unit of BGP is a route announcement. An announcement contains a prefix and a set of path attributes. The most visible attribute is the AS path. Other attributes include next hop, local preference, multi-exit discriminator and communities. A router chooses among routes using a defined decision process.

Why does this matter in OSINT? Public routing data reveals infrastructure relationships. A prefix announced by a cloud provider shows hosting. An AS path that passes through a particular transit provider shows the network's upstream. A change in origin AS may indicate a transfer or a routing incident. Public looking glass services expose this data to anyone.

Terminology. A prefix is a block of IP addresses. An origin is the autonomous system that first announced the prefix. A path is the sequence of autonomous systems in an announcement. Aggregation means combining several smaller prefixes into one larger announcement. A route leak occurs when a network announces routes it should not. A hijack occurs when a network announces a prefix it does not own.

A simple example. A looking glass shows a route to a prefix with the path `64500 64496`. The origin is 64496 and one upstream is 64500. An analyst records that the prefix is announced by AS64496 and carried through AS64500.

## Technical Internals

A BGP session begins with an open message. The peers negotiate parameters and then exchange their full routing tables or incremental updates. Update messages carry withdrawn routes and announced routes. Keepalive messages maintain the session. Notification messages report errors.

The AS path has two roles. It prevents loops, because a router rejects a path that already contains its own ASN. It also influences route selection, because a shorter path is generally preferred. Networks can manipulate path length for traffic engineering by prepending their own number multiple times.

Route selection follows a sequence of criteria. Higher local preference wins. Shorter AS paths win. Lower origin type wins. Lower multi-exit discriminator wins for the same neighbouring AS. External routes are preferred over internal routes. Then the router considers the cost to the next hop and finally the router identifier as a tie-breaker. The exact order is specified in RFC 4271 and extended by later documents.

Resource Public Key Infrastructure, or RPKI, adds origin validation. A route origin authorization, or ROA, states which AS may announce a prefix. RFC 6811 defines how routers use that record. A route whose origin matches a ROA is valid. A route with no matching ROA is unknown. A route whose origin conflicts with a ROA is invalid. An analyst can read validation states in public tools.

Route leaks and hijacks are different events. A leak happens when a network propagates routes beyond the intended scope, often due to a configuration error. A hijack happens when an operator announces prefixes without authorization. Both are visible in public routing data, but neither can be confirmed from a single looking glass view. Multiple vantage points are needed.

The following flowchart shows how an announcement travels.

```mermaid
flowchart TD
  A["Origin AS announces prefix"] --> B["Neighbour receives update"]
  B --> C["Neighbour appends its ASN"]
  C --> D["Update sent to next peer"]
  D --> E["Looking glass records path"]
  E --> F["Analyst reads origin and upstreams"]
```

The diagram explains why the last number in the path is the origin. Each earlier hop appends its own number.

A simple view from a public looking glass API:

```bash
curl -sS 'https://api.bgpview.io/prefix/203.0.113.0/24' | head -c 1500
```

The documentation prefix may have no route because it is reserved. Use an owned prefix for real practice. Expected output is JSON with route details. Common errors include an unknown prefix and a rate limit.

## Verification and Analysis

Evidence types must be separated. Observed fact: a looking glass at a named vantage point returned a specific path at a stated time. Source claim: an RIR description names the organization behind an ASN. Corroborated finding: several looking glasses agree. Analytical assessment: the prefix probably uses that provider. Unverified assumption: a routing change was malicious. Avoid the last one.

Common false positives include treating a prepended path as a longer real route, reading a single vantage point as the whole Internet, and assuming that an invalid RPKI state proves a hijack. Routing policy can produce unusual paths for legitimate reasons.

Corroboration uses multiple looking glasses from [[BGPtools]], registry data from [[IP-Ownership]] and [[Autonomous-System-Numbers]], and RPKI status. Agreement across vantage points raises confidence. A conflict must be recorded.

Ethical boundaries. Routing data is public. Analysts should not use it to disrupt traffic or to test attacks. Do not announce prefixes in a lab unless the lab is isolated and authorized. Keep queries moderate.

## Practical Implementation

Query a looking glass for an owned prefix through a public API:

```bash
curl -sS 'https://api.bgpview.io/prefix/198.51.100.0/24' | head -c 1200
```

Use documentation ranges only for syntax practice. Expected output may be an error indicating no route. Common errors include an HTTP 429 response.

Read a saved JSON route record with Python:

```python
import json
from pathlib import Path

data = json.loads(Path("route.json").read_text(encoding="utf-8"))
routes = data.get("data", {}).get("prefixes", [])
for route in routes:
    print("prefix:", route.get("prefix"))
    print("asn:", route.get("asn", {}).get("asn"))
    print("name:", route.get("asn", {}).get("name"))
```

`get` chains tolerate missing fields. Expected output is one block per route. The limit is that each API uses a different schema; inspect the raw response.

Use RIPEstat through a plain HTTP query for an owned resource:

```bash
curl -sS 'https://stat.ripe.net/data/prefix-routes/data.json?resource=198.51.100.0/24' | head -c 1200
```

The response includes routes seen by RIPEstat. Common errors include an empty route list for documentation ranges.

## Advanced Topics

Automation should store the vantage point with each path. A path from one looking glass is a partial view. Normalize four-byte ASN notation. Track path changes over time with timestamps.

Multi-source workflows combine BGP with DNS and certificates. A prefix move that coincides with new address records and a new certificate suggests a provider migration. A path change without other changes may be a policy adjustment. Both are assessments.

Operational security follows the passive-first rule. Looking glass queries go to third parties. Do not connect to routers you do not own.

Enterprise self-audit verifies that owned prefixes are announced only by expected ASNs, that ROAs match current routing, and that no private ASNs leak into public paths. Monitoring should be continuous but low volume.

## Limitations and Common Mistakes

A looking glass is one view. BGP paths change for legitimate reasons. An invalid RPKI state is an indicator, not proof. A prefix may be announced but not used for web traffic. These limits must appear in reports.

## Related Notes

- [[Autonomous-System-Numbers]] explains the number space.
- [[ASN-Lookup]] covers lookup sources.
- [[IP-Ownership]] covers registry records.
- [[BGPtools]] describes public routing tools.
- Related vault path: `01-Networking-Fundamentals/Addressing-and-Routing/`.

## Supplementary discussion

### Route selection in plain language

When a router learns several paths to the same prefix, it applies a decision process. It prefers higher local preference, then shorter AS paths, then lower origin types and lower multi-exit discriminator values. External routes are preferred over internal ones. The remaining steps involve next-hop cost and a tie-breaker.

An analyst does not need to reproduce the full decision process. The important idea is that the path visible in a looking glass is the result of policy, not a map of physical links. A prepended path may look longer because the operator added repeats for traffic engineering. A path may exclude a shorter route because of a business agreement.

### Path attributes and evidence

| Attribute | Meaning | Analyst note |
|---|---|---|
| AS path | Sequence of networks | Last value is origin |
| Next hop | Next router to use | Not the destination |
| Local preference | Internal policy value | Not visible externally |
| Communities | Policy tags | May reveal internal grouping |
| Origin type | Source of route | Influences selection |

### Worked case

An analyst checks an owned prefix from two looking glasses. Both show the same origin AS. One path contains a repeated AS number at the beginning, which indicates path prepending. Both paths include the same upstream provider.

The analyst records the origin as corroborated. The prepending is recorded as a policy observation and is not described as a longer physical route. A third looking glass shows a different upstream. The analyst records that routing views differ and makes no claim about which path most users take.

A later check shows an origin change. The analyst does not call it a hijack. The possible explanations listed include a legitimate transfer, a new provider and a routing incident. Only additional evidence could narrow the list.

### Defensive perspective

Operators should publish route origin authorizations and monitor for unexpected origin changes. A stable prefix with a sudden new origin deserves investigation. Monitoring must use several vantage points because a single view can be misleading.

BGP is a trust-based system. Public routing data is a shared resource. Analysts should observe it without attempting to influence it.

## Glossary
- BGP: Border Gateway Protocol, the routing protocol of the Internet.
- Peer: A router that exchanges BGP messages with another.
- AS path: The list of autonomous systems in an announcement.
- Aggregation: Combining smaller prefixes into one larger announcement.
- Route leak: Propagation of routes beyond the intended scope.
- Hijack: Announcement of a prefix without authorization.
- RPKI: Resource Public Key Infrastructure, used for origin validation.
- Local preference: An internal policy value that influences route selection.

## Review questions
1. Why is a single looking glass insufficient?

   Answer: It shows one viewpoint. Other networks may see different paths.
2. What is the difference between a leak and a hijack?

   Answer: A leak is unintended propagation. A hijack is an unauthorized announcement.
3. Does an invalid RPKI state prove an attack?

   Answer: No. It is an indicator that needs corroboration.

## References

- [RFC 4271 — A Border Gateway Protocol 4](https://www.rfc-editor.org/rfc/rfc4271) — IETF. Accessed 2026-11-27.
- [RFC 6811 — BGP Prefix Origin Validation](https://www.rfc-editor.org/rfc/rfc6811) — IETF. Accessed 2026-11-27.
- [RFC 6793 — BGP Support for Four-Octet AS Number Space](https://www.rfc-editor.org/rfc/rfc6793) — IETF. Accessed 2026-11-27.
- [RIPEstat documentation](https://stat.ripe.net/docs/) — RIPE NCC. Accessed 2026-11-27.
- [BGPView API documentation](https://api.bgpview.io/docs) — BGPView. Accessed 2026-11-27.
- [IANA — Autonomous System Numbers Registry](https://www.iana.org/assignments/as-numbers/) — IANA. Accessed 2026-11-27.
