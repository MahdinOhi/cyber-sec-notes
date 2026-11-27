---
title: CDN Identification
aliases:
  - Content Delivery Network Detection
  - CDN Fingerprinting
tags:
  - osint
  - web
  - infrastructure
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# CDN Identification

> [!info]+ Key idea
>
> A content delivery network serves copies of a site from many locations. An analyst identifies it through CNAME records, response headers, certificates and published ranges. A CDN fronting a site hides the origin, so failure to find the origin is a normal result, not a gap to work around.

A content delivery network, or CDN, is a distributed service that caches content close to users. It reduces latency and absorbs traffic spikes. It also changes what an analyst can see. The address in a DNS answer may belong to the CDN, not to the site operator. This note explains how CDNs work, how to identify them and what the identification means. It connects to [[Hosting-Providers]], [[Network-Ownership]], [[dig-Command]] and [[TLS-Certificate-Inspection]].

## Fundamentals

A CDN operates many points of presence. When a user requests a site, DNS directs the request to a nearby node. The node serves a cached copy if it has one. If not, it fetches content from the origin server and caches it. The origin may be hosted anywhere.

Why does this matter in OSINT? The visible address of a CDN-fronted site reveals the CDN, not the origin. An analyst who reports that address as the site's own infrastructure makes an error. Identifying the CDN explains the DNS and certificate evidence and sets a limit on what can be learned passively.

Terminology. A point of presence is a location where the CDN has equipment. An origin is the server that supplies the original content. Caching is storing a copy for later use. Anycast means announcing the same address from multiple locations so the network chooses the nearest. A CNAME record aliases one name to another; see [[CNAME-Records]]. An edge node is the server that answers a user's request.

A simple example. A DNS query for a site returns a CNAME pointing to a CDN hostname and then an address. The response headers include a vendor-specific header. The analyst records that the site uses that CDN. The analyst does not claim to know the origin address.

## Technical Internals

CDN identification uses several signals. The first is DNS. A CNAME chain often ends at a hostname controlled by the CDN. The address records then fall inside prefixes published by that provider. See [[Hosting-Providers]] for the range-check method and [[dig-Command]] for query syntax.

The second signal is response headers. CDNs add headers such as `Server: cloudflare`, `cf-ray`, `x-cache`, `Via` or vendor-specific cache status fields. These are reliable when present but can be removed by configuration. An analyst should record the exact header value rather than a remembered pattern.

The third signal is TLS. A CDN-fronted site may present a certificate issued to the site name but served by the CDN. The certificate chain and the subject alternative names can reveal shared infrastructure with other sites. See [[Certificate-Transparency]] for historical names.

The fourth signal is behaviour. A CDN may return different content or headers based on geography. Repeated requests from different networks may produce different edge addresses. This is normal anycast behaviour.

The following flowchart shows the identification sequence.

```mermaid
flowchart TD
  A["Observed hostname"] --> B["Query CNAME chain"]
  B --> C["Check address against CDN ranges"]
  C --> D["Inspect response headers"]
  D --> E["Inspect certificate chain"]
  E --> F{"Signals agree"}
  F -->|Yes| G["CDN assessment"]
  F -->|No| H["Record conflict"]
```

The diagram shows a passive-first order. DNS and published ranges are cheap. Header inspection is a direct request.

A simple DNS check:

```bash
dig example.test CNAME +short
dig example.test A +short
```

Use an owned or authorized domain. The first command may return a CDN hostname. The second returns an address. Common errors include an empty CNAME answer and a CDN that uses address records directly.

Header inspection:

```bash
curl -sS -I https://example.test/ | grep -Ei 'server|via|x-cache|cf-ray|cache-control'
```

Expected output is a short list of headers. Common errors include a CDN that strips identifying headers.

## Verification and Analysis

Evidence categories. Observed fact: a DNS query returned a CNAME to a vendor hostname. Observed fact: the address fell inside a published CDN prefix. Source claim: a response header names a vendor. Corroborated finding: DNS and headers agree. Analytical assessment: the site is fronted by that CDN. Unverified assumption: the origin is in a particular country. Avoid the last one.

Common false positives include treating a CDN address as the origin, assuming that a CDN hostname means the site is small or suspicious, and reading an anycast address as a physical location. Another mistake is attempting to discover the origin through clever queries. That is outside the passive-first method and may be outside scope.

Corroboration uses [[Hosting-Providers]] for published ranges, [[IP-Ownership]] for the prefix holder, [[Reverse-DNS-OSINT]] for the edge hostname and [[Certificate-Transparency]] for shared names. Agreement raises confidence.

Ethical boundaries. Identifying a CDN is infrastructure analysis. Do not use it to bypass protections or to locate a hidden origin. Do not treat a CDN flag as evidence of malicious activity. Use owned or authorized domains for practice. A CDN is a common service, not an indicator of wrongdoing.

## Practical Implementation

Check an owned domain with the two commands above. Then compare the address with a published CDN range list using the `ipaddress` method from [[Hosting-Providers]].

A small Python script reads a saved header block and flags known vendor markers:

```python
from pathlib import Path

MARKERS = ("cf-ray", "x-cache", "via", "x-served-by")
text = Path("headers.txt").read_text(encoding="utf-8")
for line in text.splitlines():
    if any(line.lower().startswith(marker) for marker in MARKERS):
        print(line.strip())
```

The objective is to extract candidate markers for review. `startswith` ignores case. Expected output is one line per matching header. Common errors include renamed headers and no matches. The limit is that a marker is a clue, not proof of a specific vendor.

## Advanced Topics

Automation should store the DNS answer, CNAME chain, header block and certificate fingerprint with timestamps. Re-check because CDN configurations change.

Multi-source workflows combine CDN identification with geolocation. A geolocation result for an anycast address is approximate; see [[Geolocation-Limitations]]. Record that the location describes an edge node or a database default, not the origin.

Operational security follows the passive-first rule. DNS queries go to resolvers. Header inspection is a direct request that may be logged. Use a research profile and low rates.

Enterprise self-audit verifies that a CDN is configured as intended, that origin addresses are not exposed in public DNS, and that certificates cover all edge hostnames. A common problem is a legacy DNS record that bypasses the CDN.

## Limitations and Common Mistakes

A CDN hides the origin. Anycast has no single location. Headers can be removed. Published ranges change. These limits belong in any report that identifies a CDN. Failure to find the origin is an expected result.

## Related Notes

- [[Hosting-Providers]] covers provider identification.
- [[Network-Ownership]] combines infrastructure evidence.
- [[Geolocation-Limitations]] explains anycast uncertainty.
- [[CNAME-Records]] explains DNS aliasing.
- Related vault path: `07-Web-Security/`.

## Supplementary discussion

### Anycast and the meaning of an address

Anycast allows the same address to be announced from many locations. The network selects a nearby node. An address therefore has no single physical location. A geolocation database must choose a representative point, often a headquarters or a default. This is why geolocation of CDN addresses is unreliable.

For an analyst, the practical rule is to stop at the CDN boundary. The visible address describes an edge node. The origin is hidden by design. Attempts to find it are outside passive collection and may be outside scope.

### Signals compared

| Signal | Strength | Failure mode |
|---|---|---|
| CNAME to vendor hostname | High | CDN may use address records only |
| Address in published CDN ranges | High | Lists change over time |
| Vendor response header | Medium | Can be removed |
| Certificate shared with other sites | Medium | Not unique to CDNs |

### Worked case

An analyst checks an owned domain. A DNS query returns a CNAME to a vendor hostname and an address inside the vendor's published prefix. A response header contains a vendor marker. The analyst records a high confidence assessment that the site uses that CDN.

A geolocation service reports a city for the address. The analyst does not use that result to locate the origin. The report states that the location describes an edge or a database default. A second lookup from a different network returns a different address, which supports the anycast interpretation.

The final report lists what was observed and what cannot be known passively. The origin host is recorded as not determined.

### Defensive perspective

Organizations should confirm that public DNS points to the CDN and that no legacy record bypasses it. Certificates should cover all public hostnames. Published origin addresses in old records can undermine the protection.

For analysts, a CDN assessment explains infrastructure. It is not evidence of malicious activity. Many legitimate sites use CDNs.

## Glossary
- CDN: A content delivery network that caches content near users.
- Point of presence: A location where the CDN has equipment.
- Origin: The server that supplies original content.
- Caching: Storing a copy of content for later delivery.
- Anycast: Announcing one address from many locations.
- Edge node: The server that answers a user request.
- Fronting: Placing a CDN in front of an origin to hide it.

## Review questions
1. Why is CDN geolocation unreliable?

   Answer: Anycast has no single physical location.
2. Which signal is strongest?

   Answer: A CNAME to a vendor hostname plus an address in published vendor ranges.
3. Is using a CDN suspicious?

   Answer: No. It is a common performance and availability service.

## References

- [RFC 1035 — Domain names](https://www.rfc-editor.org/rfc/rfc1035) — IETF. Accessed 2026-11-27.
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF. Accessed 2026-11-27.
- [Cloudflare — How CDN works](https://www.cloudflare.com/learning/cdn/what-is-a-cdn/) — Cloudflare. Accessed 2026-11-27.
- [MDN Web Docs — HTTP headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers) — Mozilla. Accessed 2026-11-27.
- [IANA — IPv4 Address Space Registry](https://www.iana.org/assignments/ipv4-address-space/) — IANA. Accessed 2026-11-27.
- [Python documentation — ipaddress](https://docs.python.org/3/library/ipaddress.html) — Python Software Foundation. Accessed 2026-11-27.
