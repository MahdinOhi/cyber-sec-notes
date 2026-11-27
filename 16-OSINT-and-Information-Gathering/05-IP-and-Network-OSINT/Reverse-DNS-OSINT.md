---
title: Reverse DNS OSINT
aliases:
  - PTR Lookup
  - Reverse DNS Lookup
tags:
  - osint
  - dns
  - infrastructure
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Reverse DNS OSINT

> [!info]+ Key idea
>
> Reverse DNS maps an IP address back to a hostname using PTR records in special domains. The result describes how a network operator labelled an address. It does not prove ownership, current service or identity.

Forward DNS maps a name to an address. Reverse DNS does the opposite. It is implemented with a special naming tree: `in-addr.arpa` for IPv4 and `ip6.arpa` for IPv6. A query for an address returns a PTR record, which is a pointer to a canonical name. This note explains the mechanism, the meaning of the answer and the common pitfalls. It connects to [[dig-Command]], [[Passive-DNS]] and [[Network-Ownership]].

## Fundamentals

Reverse DNS was defined as part of the original DNS specifications. To reverse an IPv4 address, the octets are written in reverse order and the suffix `in-addr.arpa` is added. The address `203.0.113.10` becomes `10.113.0.203.in-addr.arpa`. A PTR query on that name may return a hostname. For IPv6, each hexadecimal nibble is reversed and the suffix `ip6.arpa` is used.

Why does this matter in OSINT? A PTR name often reveals the purpose of an address. Mail servers commonly have PTR names that match their hostnames. Cloud providers use PTR names that include a region or service code. A shared hosting address may return a generic provider name. These are leads about infrastructure.

Terminology. A PTR record is a pointer to a canonical name. Forward-confirmed reverse DNS, or FCrDNS, exists when the PTR name resolves back to the original address. A zone is a portion of the DNS namespace under one authority. Delegation assigns responsibility for a subzone. A wildcard PTR is a record that answers for many addresses in a block.

A simple example. An analyst performs a reverse lookup on an owned address and receives `mail.example.test`. A forward lookup of that name returns the same address. The analyst records that forward-confirmed reverse DNS is present. The analyst does not claim that the name is the only service on the address.

## Technical Internals

The reverse tree is maintained separately from forward zones. Control of the forward zone does not automatically give control of the reverse zone. For IPv4, the reverse zone is often delegated at a `/24` boundary. An ISP or cloud provider that holds a block can set PTR records for addresses in it. A customer may need to request that the provider set a specific name.

The `dig -x` option builds the reverse name automatically. A raw query can also be written by hand. The answer appears in the answer section as a PTR record. An empty answer with `NOERROR` means no PTR record is set. `NXDOMAIN` means the reverse name does not exist at all. Both are common.

Forward-confirmed reverse DNS is a verification technique. The analyst takes the PTR name and performs a forward lookup. If the returned address matches the original, the two records agree. Mail servers often require this. A mismatch may indicate a stale PTR record or a shared host.

IPv6 reverse lookups use `ip6.arpa` and a nibble-based name. The `dig -x` option handles this. The zone is often delegated at a `/64` boundary. Manual construction is error-prone, so tools are preferred.

The following flowchart shows a reverse lookup workflow.

```mermaid
flowchart TD
  A["Observed address"] --> B["Build reverse name"]
  B --> C["Query PTR record"]
  C --> D{"PTR present"}
  D -->|No| E["Record absence"]
  D -->|Yes| F["Forward lookup of PTR name"]
  F --> G{"Address matches"}
  G -->|Yes| H["Forward-confirmed reverse DNS"]
  G -->|No| I["Record mismatch"]
```

The diagram shows that the PTR name is only the first step. Forward confirmation adds evidence.

A basic reverse query:

```bash
dig -x 203.0.113.10 +short
```

The documentation address will likely return no PTR record. Use an owned address for real practice. Common errors include an empty answer and a resolver that refuses reverse queries.

## Verification and Analysis

Evidence categories. Observed fact: a resolver returned a specific PTR name at a stated time. Source claim: the operator labelled the address with that name. Corroborated finding: the PTR name resolves back to the address. Analytical assessment: the address probably serves the named service. Unverified assumption: the named organization owns the address. Avoid the last one.

Common false positives include treating a provider's generic PTR as the customer's hostname, assuming that a PTR name means the service is live, and reading a stale name as current. Shared hosting and cloud environments make both errors likely. A wildcard PTR can produce plausible names that carry no specific meaning.

Corroboration uses forward DNS from [[dig-Command]], registry data from [[IP-Ownership]], ASN data from [[Autonomous-System-Numbers]] and passive DNS from [[Passive-DNS]]. Agreement raises confidence. A mismatch is recorded.

Ethical boundaries. Reverse DNS is public infrastructure data. Do not use PTR names to identify or locate private individuals. Do not enumerate large address blocks to map home users. Keep queries low volume and authorized.

## Practical Implementation

Query an owned address:

```bash
dig -x 203.0.113.10
```

Expected output includes a question name ending in `in-addr.arpa` and an answer section. Common errors include an empty answer and a timeout.

Confirm forward resolution:

```bash
dig mail.example.test A +short
```

Compare the result with the original address. If they match, forward-confirmed reverse DNS exists.

A Python script can check confirmation from two saved files:

```python
from pathlib import Path

ptr = Path("ptr.txt").read_text(encoding="utf-8").strip().rstrip(".")
forward = Path("forward.txt").read_text(encoding="utf-8").split()
original = "203.0.113.10"
print("PTR:", ptr)
print("forward matches original:", original in forward)
```

`rstrip(".")` removes the DNS root dot. Expected output is two lines. Common errors include multiple forward addresses and trailing whitespace. The limit is that the script does not query the network; it compares saved results.

## Advanced Topics

Automation should store the address, the PTR name, the resolver, the timestamp and the forward result. Normalize trailing dots. Track changes in PTR names over time; a change may indicate a service migration.

Multi-source workflows combine reverse DNS with passive DNS history. A PTR name that used to resolve to an address in another block suggests a move. Combine with hosting provider data to separate customer names from provider defaults.

Operational security follows the passive-first rule. Queries go to resolvers. Direct queries to authoritative reverse servers may be logged by the operator. Use a research network.

Enterprise self-audit verifies that owned addresses have correct PTR records, especially for mail servers. A common failure is a missing PTR record that causes mail rejection at other providers.

## Limitations and Common Mistakes

A PTR record is not proof of ownership. It may be set by a provider. It does not guarantee a live service. It may be stale. An empty answer is normal. These points must be stated in reports.

## Related Notes

- [[dig-Command]] covers reverse query syntax.
- [[Passive-DNS]] provides historical PTR records.
- [[Network-Ownership]] combines reverse names with routing data.
- [[IP-Ownership]] covers registry records.
- Related vault path: `01-Networking-Fundamentals/Network-Services/`.

## Supplementary discussion

### Why reverse zones are configured separately

Forward and reverse DNS are separate trees. The owner of a domain can set address records without any ability to set the PTR record for the resulting address. The reverse zone is controlled by whoever holds the address block, usually a provider. This separation explains many of the surprises in reverse lookups.

For an analyst, the practical consequence is that a PTR name reflects the provider's labelling or the customer's request to the provider. It is not a self-declared name in the same sense as a forward record. A customer may need to open a ticket to change it, so stale names are common.

### Record types and interpretation

| Result | Meaning | Confidence |
|---|---|---|
| PTR name present | Operator set a label | Medium for labelling |
| Forward matches PTR | Forward-confirmed reverse DNS | Higher for identity |
| Empty answer with NOERROR | No PTR set | High for absence |
| NXDOMAIN | Reverse name absent | High for absence |
| Generic provider name | Default configuration | Low for customer identity |

### Worked case

An analyst checks an owned address used for mail. A reverse query returns a hostname. A forward query for that hostname returns the same address. The analyst records forward-confirmed reverse DNS as present. A public mail configuration document lists the same hostname, which provides a second source.

The analyst then checks a second address in the same prefix and receives a generic name containing a regional code. No forward confirmation is attempted. The report states that the second name appears to be a provider default and makes no claim about the customer.

A third address returns no PTR record at all. The analyst records the absence with the resolver and timestamp. Absence is not described as misconfiguration because many addresses do not need a PTR name.

### Defensive perspective

Set PTR records for addresses that send mail. Confirm that the PTR name resolves back to the same address. Review generic provider names and replace them where a meaningful name is needed. Track stale names after a service is retired.

Reverse DNS is public. Do not put internal hostnames that reveal sensitive roles into PTR records. Use naming that is meaningful but not revealing.

## Glossary
- PTR record: A pointer from an address to a canonical name.
- In-addr.arpa: The reverse domain used for IPv4 addresses.
- Ip6.arpa: The reverse domain used for IPv6 addresses.
- FCrDNS: Forward confirmed reverse DNS, where the name resolves back to the address.
- Delegation: Assignment of responsibility for a subzone.
- Wildcard PTR: A record that answers for many addresses in a block.
- Nibbles: Individual hexadecimal digits used in IPv6 reverse names.

## Review questions
1. Why can a customer not always set a PTR name?

   Answer: The reverse zone is controlled by whoever holds the address block.
2. What does forward confirmation add?

   Answer: It shows that the PTR name resolves back to the original address.
3. Does an empty PTR answer prove a host is absent?

   Answer: No. It only shows that no PTR record was returned.

## References

- [RFC 1035 — Domain names — implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF. Accessed 2026-11-27.
- [RFC 1034 — Domain names — concepts and facilities](https://www.rfc-editor.org/rfc/rfc1034) — IETF. Accessed 2026-11-27.
- [RFC 3597 — Handling of Unknown DNS Resource Record Types](https://www.rfc-editor.org/rfc/rfc3597) — IETF. Accessed 2026-11-27.
- [ISC BIND 9 — dig manual](https://bind9.readthedocs.io/en/latest/manpages.html) — Internet Systems Consortium. Accessed 2026-11-27.
- [RFC 5737 — IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. Accessed 2026-11-27.
