---
title: IP Ownership
aliases:
  - Address Ownership
  - IP Allocation Lookup
tags:
  - osint
  - registry
  - ownership
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# IP Ownership

> [!info]+ Key idea
>
> IP ownership records show which organization holds an address block in a regional registry. They identify the holder of a prefix, not the operator of a particular host or the person using it. Ownership must be corroborated with routing and DNS data.

Every public address belongs to a prefix that was allocated through a formal chain. The Internet Assigned Numbers Authority, or IANA, assigns large blocks to five regional Internet registries. The registries assign smaller blocks to members, such as internet service providers, cloud companies and large organizations. Those members may assign even smaller blocks to customers. This chain is documented in public databases. This note explains how to read those records and what they can prove. It connects to [[Network-Ownership]], [[RIPE-NCC]], [[ARIN]] and [[APNIC]].

## Fundamentals

Ownership in this context means holding a registry record for a prefix. It is a legal and administrative relationship, not a physical one. A registry record may list an organization name, a country, a range of addresses, an allocation date and an abuse contact.

The allocation chain has three levels. IANA manages the global pool. Regional Internet Registries, or RIRs, manage regional pools. There are five: RIPE NCC for Europe and parts of Asia, ARIN for North America, APNIC for Asia and the Pacific, LACNIC for Latin America and the Caribbean, and AFRINIC for Africa. A local Internet registry or an ISP then assigns addresses to end users.

Why does this matter in OSINT? Knowing the holder of a prefix tells an analyst which organization is responsible for the address space. That supports abuse reporting, infrastructure mapping and corporate relationship analysis. A cloud provider's prefix indicates hosting rather than a private deployment. A university prefix indicates an academic network. These are leads, not conclusions about content.

Terminology. An allocation is a block assigned to a registry or a large organization. An assignment is a smaller block given to an end user. A prefix is the network part of an address, written with a length such as `/24`. An inetnum or inet6num object is the RIPE database record for an address range. An abuse contact is the address designated for reports about misuse. A transfer is the movement of a prefix between holders.

A simple example. A query for a public address returns a registry record with an organization name and a prefix. The analyst records that the address falls inside that prefix. The analyst does not claim that the named organization operates the specific host.

## Technical Internals

WHOIS and RDAP are the two query interfaces. WHOIS is the older text protocol defined in RFC 3912. RDAP is the structured JSON replacement defined in RFC 7484. Both can answer address queries. The local `whois` client uses a referral table to select the right RIR server. RDAP uses bootstrap data from IANA to find the correct service.

A registry record for IPv4 typically includes fields such as `inetnum`, `netname`, `descr`, `country`, `org`, `admin-c`, `tech-c`, `abuse-c`, `mnt-by`, `status` and `source`. IPv6 records use `inet6num`. The `descr` field is a human description. The `org` field points to an organisation object. The `source` field names the RIR database.

The status field matters. `ASSIGNED PA` means provider aggregatable assignment. `ASSIGNED PI` means provider-independent assignment. `ALLOCATED PA` means an allocation to a provider. These values describe the administrative state. They do not guarantee current routing.

Ownership and routing are different facts. A registry may show one holder while the prefix is announced by an autonomous system belonging to a different organization. This happens with hosting, mergers and transfers. An analyst must record both the registry holder and the routing origin separately. See [[Autonomous-System-Numbers]] and [[BGP-Fundamentals]].

IPv4 transfers became common after address exhaustion. A block can move between organizations and registries. Historical records may still show the previous holder for years. RDAP often includes an event history with registration and transfer dates.

The following diagram shows the allocation chain and the analyst's query path.

```mermaid
flowchart TD
  A["IANA"] --> B["Regional Internet Registry"]
  B --> C["ISP or cloud provider"]
  C --> D["Customer assignment"]
  D --> E["Observed address"]
  E --> F["WHOIS or RDAP query"]
  F --> G["Registry record"]
  G --> H["Compare with routing origin"]
```

The diagram shows that a registry record is one view. The routing origin is a second, independent view.

RDAP can be queried with `curl`:

```bash
curl -sS 'https://rdap.arin.net/registry/ip/8.8.8.8' | head -c 2000
```

The URL selects the ARIN RDAP service for an address. Expected output is JSON. Common errors include a referral to another RIR and a rate limit. Use the IANA bootstrap registry to find the correct service for a given address.

## Verification and Analysis

Classify evidence carefully. Observed fact: a registry returned a specific organisation name for a prefix at a stated time. Source claim: the record describes that organization as the holder. Corroborated finding: RDAP and WHOIS agree. Analytical assessment: the prefix is likely operated by a cloud provider. Unverified assumption: the organization controls every host in the prefix. Avoid the last one.

Common false positives include reading a registrar-style privacy service as the holder, assuming that the country field locates the servers, and treating an old allocation date as the start of current use. A prefix may be reassigned. A country field may reflect the address of an administrative contact rather than the physical location of infrastructure.

Corroboration uses several sources. Compare the registry holder with the routing origin from [[ASN-Lookup]] and with [[BGPtools]]. Compare the prefix with DNS answers from [[dig-Command]]. Compare the organization name with public corporate information. If all agree, confidence rises.

Ethical boundaries. Registry data is public. Using it to identify or locate private individuals is not acceptable. Many older records contain personal names; do not collect or publish them for that purpose. Use abuse contacts for their intended purpose only. Respect rate limits.

A reputation flag is still an indicator. A prefix held by a hosting company is not suspicious. A reputation report about one address in a large prefix says nothing about the rest. Keep the caution from [[Reputation-vs-Proof]].

## Practical Implementation

Query an address with `whois`:

```bash
whois 8.8.8.8
```

The client selects the correct server. Expected output is a registry record. Common errors include a referral chain and a truncated response.

Query the RIPE database directly for a documentation prefix:

```bash
whois -h whois.ripe.net 198.51.100.0/24
```

The documentation range will return a reservation note. This is safe for practice.

Query RDAP and save the result:

```bash
curl -sS 'https://rdap.arin.net/registry/ip/8.8.8.8' -o rdap.json
```

Save the raw response for the source log. Expected output is a JSON file. Common errors include an HTTP 404 for an unknown address.

A Python script can read a saved RDAP file and print the key fields:

```python
import json
from pathlib import Path

data = json.loads(Path("rdap.json").read_text(encoding="utf-8"))
print("name:", data.get("name"))
print("type:", data.get("type"))
print("start:", data.get("startAddress"))
print("end:", data.get("endAddress"))
for event in data.get("events", []):
    print("event:", event.get("eventAction"), event.get("eventDate"))
```

`json.loads` parses the structured response. `get` tolerates missing fields. Expected output is a short summary. The limit is that RDAP schemas differ slightly between RIRs; inspect the raw JSON before automating.

## Advanced Topics

Automation should prefer RDAP. Store the raw JSON, the service URL and the retrieval time. Normalize organisation names carefully because spelling varies. Track transfer events separately from original allocation dates.

Multi-source workflows combine ownership with autonomous system data and reverse DNS. A prefix whose registry holder matches the AS description and the reverse DNS domain is strongly correlated. A mismatch is a signal to investigate, not a conclusion.

Operational security is simple. Queries go to registries, not to the target. Use a research network and moderate rates. Do not query in bulk without a legitimate reason.

Enterprise self-audit verifies that the organization's own prefixes have correct abuse contacts, current organisation records and no stale assignments. A common problem is an abuse mailbox that no longer exists.

## Limitations and Common Mistakes

A registry record does not prove operational control. It does not locate servers. It does not identify users. It may be out of date after a transfer. It may contain personal data that should not be republished. These limits must accompany any ownership finding.

## Related Notes

- [[Network-Ownership]] combines registry, routing and DNS evidence.
- [[Autonomous-System-Numbers]] explains the routing identity.
- [[IP-Geolocation]] explains why registry country is not location.
- [[WHOIS]] and [[RDAP]] cover the query protocols.
- Related vault path: `01-Networking-Fundamentals/Addressing-and-Routing/`.

## Supplementary discussion

### The allocation chain in practice

The global address pool is managed by IANA. IANA allocates large blocks to five regional Internet registries. Each registry allocates or assigns smaller blocks to members. Members may be internet service providers, cloud companies, universities or large enterprises. Some members further assign addresses to their customers.

A registry record shows one point in that chain. It does not show every downstream assignment. A cloud provider may hold a large prefix and divide it among thousands of customers. A registry query returns the provider, not the customer. That is why ownership data is a starting point rather than a conclusion.

### Record fields and their limits

| Field | Meaning | Limit |
|---|---|---|
| inetnum or inet6num | Address range | Administrative block, not routing |
| netname | Human label | May be informal |
| descr | Description | May be stale |
| country | Registered country | Not server location |
| org | Organisation object | May be a parent company |
| abuse-c | Abuse contact | Must be verified separately |

### Worked case

An analyst queries an owned public address and receives a registry record with an organisation name, a country code and an abuse contact. An RDAP query returns the same prefix and a registration event date. A routing query shows an origin AS whose description matches the organisation.

The analyst records agreement between registry and routing data as a corroborated finding about the network holder. The country code is labelled a registered country, not a physical location. The registration date is recorded as a registry event and is not described as the date the service began.

A reverse DNS query returns a hostname that includes a regional code. The analyst adds it as a separate observation. No claim is made about which customer uses the address.

### Defensive perspective

Keep registry records accurate. Update organisation details after a merger, monitor abuse mailboxes and track allocation dates. An incorrect abuse contact prevents reports from reaching the right team and can lead to unnecessary blocking.

Registries also publish transfer history. Review it periodically so old records do not mislead partners. Do not publish personal contact data where role-based contacts are available.

## Glossary
- Allocation: A block assigned to a registry or large organization.
- Assignment: A smaller block given to an end user.
- RIR: Regional Internet Registry, one of five regional database operators.
- Inetnum: A RIPE database record for an IPv4 address range.
- Abuse contact: The address designated for reports about misuse.
- Transfer: The movement of a prefix between holders.
- Provider aggregatable: An assignment intended for further subdivision by a provider.
- Source: The RIR database that produced a record.

## Review questions
1. Why is a registry country not a server location?

   Answer: The country field usually reflects the administrative address of the holder, not where infrastructure runs.
2. What does a transfer event tell an analyst?

   Answer: It shows that the prefix moved between holders, which may explain conflicting historical records.
3. Can an abuse contact prove who operates a host?

   Answer: No. It identifies the channel for reports, not the operator of a specific service.

## References

- [RFC 7484 — Registration Data Access Protocol (RDAP)](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [RFC 3912 — WHOIS protocol specification](https://www.rfc-editor.org/rfc/rfc3912) — IETF. Accessed 2026-11-27.
- [IANA — IPv4 Address Space Registry](https://www.iana.org/assignments/ipv4-address-space/) — IANA. Accessed 2026-11-27.
- [RIPE NCC — Database documentation](https://www.ripe.net/manage-ips-and-asns/db/support/documentation/ripe-database-documentation/) — RIPE NCC. Accessed 2026-11-27.
- [ARIN — Whois and RDAP](https://www.arin.net/resources/registry/whois/) — ARIN. Accessed 2026-11-27.
- [APNIC — Whois documentation](https://www.apnic.net/manage-ip/using-whois/) — APNIC. Accessed 2026-11-27.
- [curl documentation](https://curl.se/docs/) — curl project. Accessed 2026-11-27.
