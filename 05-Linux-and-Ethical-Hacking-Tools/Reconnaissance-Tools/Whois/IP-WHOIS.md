---
title: IP Address WHOIS and RDAP
aliases:
  - IP WHOIS
  - RIR Registration Data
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

# IP Address WHOIS and RDAP

> [!info]+ Key idea
>
> IP registration data is held by regional internet registries that allocate address blocks, and querying it by address reveals the network prefix, the allocating registry, the organization that holds the allocation, abuse contacts, and dates, available through legacy WHOIS or structured RDAP ip network objects.

## Why IP registration data matters

When DNS resolution gives you an address, the next question is often who is responsible for that address. IP registration data answers at the network level. It identifies the block containing the address, the regional internet registry that allocated it, and the organization that holds the allocation. This is useful for understanding where a discovered asset is hosted, for distinguishing cloud infrastructure from an organization's own networks, and for finding the correct abuse contact when reporting a problem.

Unlike domain registration, address allocation follows a regional structure. IANA allocates large blocks to regional internet registries, which in turn allocate smaller blocks to organizations. The five RIRs are ARIN for North America and part of the Caribbean, RIPE NCC for Europe and parts of Asia and the Middle East, APNIC for the Asia-Pacific region, LACNIC for Latin America and the Caribbean, and AFRINIC for Africa. The exact service regions are defined by the RIRs and change over time.

## From address to allocation

Address allocation is hierarchical. IANA assigns a block to an RIR. The RIR allocates sub-blocks to local internet registries or directly to organizations. Those organizations may assign addresses further downstream. An IP registration record therefore describes a hierarchy: the parent allocation held by the RIR or a provider, and the more specific block assigned to an organization.

The record for a single address usually returns the most specific block known. It may include fields such as the network range, the organization name, an abuse contact, a country code, creation and update dates, and a source identifier. Because the data describes a block rather than a single host, you cannot determine which machine used an address from registration data alone.

```mermaid
flowchart TD
    IANA["IANA allocates large block"] --> RIR["Regional Internet Registry"]
    RIR --> LIR["Provider or LIR allocation"]
    LIR --> ORG["Organization block"]
    ORG --> HOST["Individual host address"]
    HOST --> Q["WHOIS or RDAP query returns block details"]
```

The diagram shows the allocation chain and where a query fits. A query about one host address returns details of the block that contains it, not a record for the host itself. This distinction is fundamental to interpreting the output.

## Regional differences

Each RIR operates its own WHOIS and RDAP service, with its own output format, query conventions, and access policies. ARIN, RIPE NCC, and APNIC were early adopters of RDAP and provide documented endpoints. Query syntax and the availability of fields differ. Some registries require an API key for higher rate limits or fuller data. Terms of service restrict bulk querying, and excessive automated queries can be blocked.

Because formats differ, a parser written for one RIR often fails on another. RDAP improves this by standardizing the object model, but deployment details still vary. Always record which registry answered a query, because that tells you how to interpret the result.

## WHOIS query practice for addresses

A WHOIS query for an address is sent to the registry that serves the address range. Most `whois` clients determine the correct server automatically from a built-in list, so the user simply queries the address:

```bash
whois 192.0.2.10
```

Purpose: query registration data for an address. Syntax: `whois <address>`. Required privileges: none. Expected output: a record describing the containing block and the responsible organization. Common errors: a referral to another server, a rate-limit message, or a record showing only the provider rather than the end customer. Security implications: the query goes to a registry server. Verification: compare the network range in the response with a known allocation list or with RDAP output. Use documentation addresses such as `192.0.2.10` from RFC 5737 for learning; real registries may not have meaningful records for them.

The exact address `192.0.2.10` is from the TEST-NET-1 block reserved for documentation, so a real query will typically return little or nothing. For a meaningful lab exercise, query an address from a network you control or one provided by your instructor, within authorized scope.

## RDAP for addresses

RFC 9083 defines the ip network object class for RIR data. A query to `/ip/<address>` returns an object with `objectClassName` of `ip network`, `startAddress` and `endAddress`, `ipVersion`, a `handle`, a `name`, a `type` such as DIRECT ALLOCATION, a `country`, a `parentHandle`, `status`, `events`, `remarks`, and embedded entities such as the organization holding the allocation. The `port43` member may name the legacy WHOIS server.

```json
{
  "objectClassName": "ip network",
  "handle": "EXAMPLE-RIR",
  "startAddress": "192.0.2.0",
  "endAddress": "192.0.2.255",
  "ipVersion": "v4",
  "name": "LAB-NET",
  "type": "DIRECT ALLOCATION",
  "country": "US",
  "status": ["active"],
  "port43": "whois.rir.example"
}
```

This illustrative response is fabricated for learning. It shows the core fields of an ip network object. Real responses include more detail and may redact contact entities. The structured form makes it far easier to automate than text WHOIS output.

Discovery of the correct RDAP server follows the bootstrap process described in [[RDAP]], using the IPv4 or IPv6 registry published by IANA and a longest-prefix match. RFC 7484 originally defined this mechanism and RFC 9224 is its current successor.

## Reverse DNS is separate

A common confusion is to treat IP registration data and reverse DNS as the same thing. They are not. Reverse DNS maps an address back to a hostname using the `in-addr.arpa` or `ip6.arpa` zones, which are delegated through DNS. Registration data describes the allocation of the block. An address may have a PTR record in DNS but no useful registration record, or the reverse. In RDAP, reverse DNS delegation points appear as domain objects for the corresponding `.arpa` names, which is one of the ways the model unifies related data. For the active side of reverse DNS, see [[Asset-Relationships]] and [[DNS-Resolution-Amass]] in the Amass path.

## Interpretation and limitations

IP registration data describes administrative allocation, not physical location or current use. The country code in a record indicates where the allocation is registered, not where a particular server sits. The organization in the record may be the provider rather than the customer using the address. Cloud and content-delivery networks deliberately complicate this: a single address can serve many unrelated customers, so registration data cannot tell you which one you are reaching.

Records can be stale, redacted, or deliberately vague. A provider may register a block generically. Privacy policies may remove contact names. Rate limits may prevent bulk queries. The data also cannot tell you whether a host at the address is alive or what services it offers. That requires scanning, performed only within authorized scope.

## Defensive and operational uses

Organizations use IP registration data to verify that they control the blocks they advertise, to keep abuse contacts current, and to investigate complaints. Security teams use it to attribute an attacking address to a provider for reporting, while being careful not to conclude that the registered holder launched the activity. Accurate registration data is part of good internet citizenship and supports incident response.

## Troubleshooting IP queries

If a WHOIS query returns only a parent allocation, the organization using the address may have received it from a provider; registration data may not expose downstream assignments. If RDAP returns a 404, confirm you used the correct bootstrap registry and address family. If output differs between WHOIS and RDAP, prefer RDAP for automation and note the source in your report. If an address belongs to a documentation range, little data is expected. If you need fuller data than the public tier provides, use the proper channel offered by the registry; do not try to bypass redaction. See [[Limitations-Whois]] for the broader set of boundaries.

## Summary

IP registration data is held by regional internet registries and describes the block containing an address, not the individual host. WHOIS returns registry-specific text; RDAP returns a structured ip network object with addresses, version, handle, type, status, events, and entities, discovered through the IANA bootstrap registries. Reverse DNS is a separate mechanism. Interpretation requires care because allocations may belong to providers, records can be stale or redacted, and the data says nothing about live services. Use it as infrastructure context within authorized scope.

## Worked example: mapping an address to its network

This exercise uses a documentation address for safe practice, then explains what would change with a real authorized address. Start with the WHOIS client:

```bash
whois 192.0.2.10
```

Purpose: query registration data for an address. Expected output: little or no data, because 192.0.2.0/24 is reserved for documentation by RFC 5737. Common errors: expecting a real organization record from a documentation range. Verification: check the address against the IANA IPv4 registry to confirm its special status.

Now imagine the address is one you are authorized to investigate and the query returns a block such as `203.0.113.0/24` with an organization and an abuse contact. Record the fields separately: the block, the registry that answered, the organization, the country code, the dates, and the status. Each comes from the administrative record and describes the allocation, not the host.

Repeat with RDAP using the IANA IPv4 bootstrap registry, as described in [[RDAP]]. The response should be an ip network object with `startAddress`, `endAddress`, `ipVersion`, `handle`, `name`, `type`, `country`, `status`, and possibly embedded entities. Compare the structured fields with the text WHOIS fields. Where they disagree, note the source and timestamp rather than choosing one.

Next ask what the record cannot tell you. It does not identify which machine used the address, whether that machine was live, or which service it offered. The country code is the registration jurisdiction, not the physical location of a server. The organization may be a provider that assigned the address to a customer. These qualifications belong in your notes.

Finally, connect the address to the rest of the recon picture. In Amass, an address discovered through DNS can be grouped into a network and linked to an organization, as described in [[Asset-Relationships]]. The registration data enriches that graph with administrative context. It does not replace DNS validation or scanning.

## Reading allocation hierarchy correctly

A single address query returns the most specific block the registry knows. If that block belongs to a provider, you may not see the customer using it. This is common with cloud services and content delivery networks: many unrelated customers share infrastructure, so an address tells you little about any one of them. To go further you need other evidence, such as the hostname that resolved to the address, a certificate, or application-level observation within authorized scope.

The reverse direction is also limited. A registration record for a block does not enumerate the addresses in use or the hosts behind them. It is an administrative map, not a host inventory.

## Common mistakes and misconceptions

One mistake is treating the country code as a physical location. It is a registration attribute. Another is assuming the organization in the record operates the specific host you found; it may be the provider. A third is expecting a public record for private address ranges such as `192.168.56.0/24`, which are intentionally unregistered and invisible to public recon.

## Knowledge check

1. Which registries hold IP allocation data? Answer: the five regional internet registries.
2. What does an ip network object describe? Answer: a block, not an individual host.
3. How is the RDAP server discovered? Answer: through the IANA IPv4 or IPv6 bootstrap registry with a longest-prefix match.
4. Is reverse DNS the same as registration data? Answer: no; they are separate mechanisms and can disagree.
5. Why is a provider often listed instead of the customer? Answer: the provider holds the allocation and may assign sub-blocks downstream.

## Key terms and study notes

Allocation: the assignment of an address block by a registry to an organization.
RIR: one of the five regional internet registries that allocate address space.
LIR: a local internet registry, often an internet service provider that receives an allocation and assigns sub-blocks.
CIDR: Classless Inter-Domain Routing, the notation used to describe address prefixes.
Prefix: a block of addresses such as 192.0.2.0/24.
Abuse contact: the address designated for reports about malicious use of a network.
ip network object: the RDAP object class describing an address block registration.
startAddress and endAddress: fields giving the first and last addresses in a block.
ipVersion: a field indicating whether a block is v4 or v6.
Reverse DNS: the delegated zones that map addresses back to names.
Documentation range: an address block reserved for examples, such as 192.0.2.0/24.
Hosting provider: an organization that assigns addresses from its own allocation to customers.

IP registration data answers a network-level question, not a host-level one. When you read a record, you are learning who was allocated the block containing an address, not who operates the machine at that address or what that machine does. This distinction matters most with cloud and content-delivery infrastructure, where a single block serves many unrelated customers. State the observation at the level you can support.

A reliable workflow is to record the registry that answered, the block, the organization, the dates, and the source method. Then compare with RDAP if available, because the structured fields make later automation easier. If the two disagree, keep both with timestamps rather than choosing one. Finally, connect the address to hostnames found through DNS in Amass, which creates the graph relationships described in [[Asset-Relationships]].

## Quick reference: interpreting an IP record

| Field | What it tells you | What it does not tell you |
|---|---|---|
| Network block | The allocation containing the address | Which host used the address |
| Organization | The holder of the allocation | The customer actually using it |
| Country | Registration jurisdiction | Physical server location |
| Dates | Allocation and update events | When a service started |
| Abuse contact | Where to report misuse | Who is responsible for a specific host |
| Status | Administrative state of the block | Whether hosts in it are live |

Reading a record against this table keeps the interpretation disciplined. Each field supports a narrow statement, and moving beyond that statement requires another source. A cloud provider's abuse contact, for example, is the right channel for reporting misuse of an address in its block but says nothing about which of its customers was using that address at the time.

## References

- [RFC 9083: JSON Responses for RDAP](https://www.rfc-editor.org/rfc/rfc9083) — S. Hollenbeck, A. Newton, IETF, June 2021. Accessed 2026-11-25.
- [RFC 7484: Finding the Authoritative Registration Data (RDAP) Service](https://www.rfc-editor.org/rfc/rfc7484) — M. Blanchet, IETF, March 2015. Accessed 2026-11-25.
- [RFC 9224: Finding the Authoritative Registration Data (RDAP) Service](https://www.rfc-editor.org/rfc/rfc9224) — IETF, February 2022. Accessed 2026-11-25.
- [RFC 5737: IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — M. Cotton, L. Vegoda, B. Haberman, IETF, January 2010. Accessed 2026-11-25.
- [IANA IPv4 Address Space Registry](https://www.iana.org/assignments/ipv4-address-space/ipv4-address-space.xhtml) — IANA, current. Accessed 2026-11-25.
- [Regional Internet Registries Statistics](https://www.nro.net/) — Number Resource Organization, current. Accessed 2026-11-25.
