---
title: ASN Information
aliases:
  - Autonomous System WHOIS
  - RDAP autnum Object
tags:
  - linux
  - ethical-hacking
  - reconnaissance
  - whois
  - rdap
  - networking
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# ASN Information

> [!info]+ Key idea
>
> An autonomous system number identifies a network under a single routing policy, and its registration data, available through legacy WHOIS or the RDAP autnum object, reveals the holder, allocation dates, country, and related entities, helping map who operates the infrastructure behind a discovered address.

## What an autonomous system is

An autonomous system, usually shortened to AS, is a collection of IP networks under the control of one organization that presents a common routing policy to the rest of the internet. Each AS has a number, called an autonomous system number or ASN. The Border Gateway Protocol, or BGP, uses these numbers to route traffic between networks. An ASN therefore identifies a routing entity, such as an internet service provider, a cloud provider, a large enterprise, or a university.

AS numbers come in ranges. Some are allocated globally by regional internet registries; others are reserved for private use, analogous to private IP address ranges. A 16-bit ASN range originally existed, and 32-bit ASNs were introduced to expand capacity, so you may see both short and long numbers.

Understanding ASNs matters in reconnaissance because it connects an IP address to the organization that operates the network. When two subdomains resolve to addresses in the same AS, they likely share a network operator. When an address belongs to a cloud provider's AS, you learn that the service is hosted rather than on premises. This is infrastructure context, not proof of ownership of a specific host.

## Where ASN data comes from

Regional internet registries allocate ASNs and publish registration data for them, just as they do for IP address blocks. A legacy WHOIS query can ask for information about an ASN, and RDAP provides a dedicated query path and object class. In addition to registration data, public routing databases and BGPlooking-glass services can show which prefixes an AS announces and how those prefixes are reached. Registration data and routing data are related but distinct: the former is an administrative record, while the latter describes actual routing behaviour.

## WHOIS queries for ASNs

Most `whois` clients accept an ASN in a form such as `AS64500` or `64500` and route the query to the appropriate registry. The exact convention varies by client and registry, so check the client's help if a query fails. A representative command against a lab or reserved example is:

```bash
whois AS64500
```

Purpose: query registration data for an autonomous system number. Syntax: `whois AS<number>`. Required privileges: none. Expected output: a record describing the ASN holder, allocation date, and related details, or a message that the number is private or unallocated. Common errors: an unsupported format, a referral, or no record for a private ASN. Security implications: the query goes to a registry server. Verification: compare with the RDAP autnum response if available. AS64500 falls in the 16-bit private-use range, so a real registry will typically have no public record; it is used here only to illustrate syntax.

For a meaningful exercise, query an ASN assigned to a network you are authorized to investigate, or one provided by your instructor, and compare the WHOIS and RDAP views.

## RDAP autnum objects

RFC 9083 defines the autnum object class for autonomous system registrations. A query to `/autnum/<asn>` returns an object whose `objectClassName` is `autnum`, with members such as `handle`, `startAutnum` and `endAutnum` for a range, a `name`, `type`, `country`, `status`, `events`, `remarks`, `links`, and embedded `entities` that may identify the organization holding the allocation. The `port43` member may name the legacy WHOIS server.

```json
{
  "objectClassName": "autnum",
  "handle": "AS64500",
  "startAutnum": 64500,
  "endAutnum": 64500,
  "name": "LAB-AS",
  "type": "DIRECT ALLOCATION",
  "country": "US",
  "status": ["active"]
}
```

This illustrative response is fabricated for learning. It shows the core shape of an autnum object. Real responses vary by registry and may omit optional fields. The structured form avoids the guesswork of parsing different registries' text layouts.

Discovery of the authoritative RDAP server uses the IANA AS number bootstrap registry, with a longest-match lookup over number ranges. RFC 7484 introduced this mechanism and RFC 9224 is its current specification; RFC 9082 defines the query format and RFC 9083 the response.

## Interpreting ASN data

An ASN record tells you who was allocated the number, not necessarily who operates every address inside the networks it routes. Large providers allocate sub-blocks to customers, and those customers may use their own ASNs or the provider's. A cloud provider's ASN appearing in a query result usually means the address is hosted in that provider's network, which is useful for scoping but not for identifying the specific customer.

Allocation dates indicate when the ASN was assigned. A recently allocated ASN may indicate a new network. The holder's name may be a parent organization or a generic entity. Country codes indicate the registration jurisdiction, not the physical location of every router. Redaction and policy can hide contact details. As with IP registration data, treat these fields as administrative facts with limited technical inference.

## Relationship to routing data

Registration data tells you who holds an ASN. Routing data tells you what that AS announces. Public route views and looking-glass services can show the prefixes an AS originates and the paths traffic takes to reach them. Combining the two is powerful: you can map that an address belongs to a prefix announced by an AS whose registration record names an organization. That is exactly the kind of relationship Amass records in its graph, described in [[Asset-Relationships]].

Routing data is not authoritative in the same way registration data is. It reflects what routers observe, which can be affected by routing incidents, hijacks, and filtering. Disagreement between registration and routing is a prompt for investigation, not an error to ignore.

```mermaid
flowchart TD
    IP["Discovered IP address"] --> NET["Containing network block"]
    NET --> AS["Originating ASN from routing data"]
    AS --> REG["ASN registration record"]
    REG --> ORG["Holder organization"]
```

The diagram shows the chain from an address to an organization through network and routing data, ending at the registration record. Each link is a separate observation and should be recorded as such.

## Security and detection considerations

ASN data is public and passive to query. It is used defensively to understand internet exposure and to investigate where traffic originates. In incident response, an ASN can help identify the provider to contact, but it must not be treated as proof that the registered holder was responsible for an attack. Attribution requires much stronger evidence.

Route hijacking and misorigination are real security issues, but detecting them requires dedicated monitoring of routing data and is beyond basic reconnaissance. Knowing that registration and routing are separate sources is the foundational step.

## Practical uses in a lab

In an authorized lab, you can map your own address ranges: query the address, identify the containing block, find the ASN from routing data where applicable, and read the registration record. Document each source separately. If your lab uses private address ranges such as `192.168.56.0/24`, there will be no public registration record, which is itself a useful lesson: private labs are deliberately invisible to public recon. This reinforces the authorized-use boundary, because public tools cannot see internal networks.

## Troubleshooting ASN queries

If a WHOIS query for an ASN returns nothing, check the number format and whether the ASN is in a private range. If RDAP returns a 404, confirm you used the AS bootstrap registry and the correct number. If the holder looks generic, remember that registries sometimes register ASNs to parent entities or providers. If routing data disagrees with registration data, record both and investigate rather than choosing one arbitrarily. Full diagnostics are in [[Limitations-Whois]] and [[Troubleshooting-Harvester]] where relevant.

## Summary

An autonomous system number identifies a network under a single routing policy, and its registration data reveals the holder, allocation dates, country, status, and related entities through WHOIS or the RDAP autnum object. Discovery uses the IANA AS bootstrap registry. ASN data connects addresses to network operators, but it describes administrative allocation rather than specific hosts, and routing data is a separate source that can disagree. Use ASNs as infrastructure context, keep sources distinct in your notes, and never treat a registered holder as proof of responsibility for activity.

## Worked example: from address to operator

This exercise traces an address through network and routing data to a registration record, using only public sources and an authorized target. Start with an address you discovered through DNS in your lab inventory.

First ask which network contains the address by querying registration data with the methods in [[IP-WHOIS]]. Record the block and the organization that holds it. Next consult public routing data, such as a route-views or looking-glass service, to find which autonomous system originates that prefix. These are separate steps: the registry tells you who holds the allocation, while routing observation tells you who announces it.

With the ASN in hand, query its registration data:

```bash
whois AS64500
```

Purpose: request the registration record for an ASN. Expected output: a record for a public ASN, or a notice for a private one. AS64500 is private, so no public record is expected; use a public ASN from your authorized target for a meaningful result. Common errors: an unsupported number format or a registry that needs a different query syntax. Verification: compare with the RDAP autnum response.

Then fetch the RDAP autnum object using the IANA AS bootstrap registry as described in [[RDAP]]. Extract the handle, name, country, status, and any embedded entities. Compare with the WHOIS text. The structured form makes it straightforward to record the holder and dates, but the interpretation is unchanged.

Now combine the observations. The address belongs to a prefix announced by an AS whose registration record names an organization. That is a chain of three separate facts, each with its own source. Write them as three statements, not one conclusion. The holder of an ASN is not necessarily the operator of every host inside every prefix it announces, and routing data can be affected by misconfiguration or hijacking.

## Common correlation uses and their limits

Analysts use ASN data to learn whether two assets share a network operator. If two discovered subdomains resolve to addresses announced by the same AS, they likely share infrastructure, which is useful for scoping. If the AS belongs to a cloud provider, you learn the hosting model. These are legitimate observations.

The limits are equally important. A single provider serves many unrelated customers, so a shared AS is weak evidence of common ownership. Registration data may name a parent entity or a generic organization. Routing data reflects what routers observe, not what is formally allocated. Never treat an ASN holder as proof of responsibility for activity originating from an address; attribution requires much stronger evidence and a proper process.

## Knowledge check

1. What does an ASN identify? Answer: a network under a single routing policy.
2. Which protocol uses ASNs for routing between networks? Answer: BGP.
3. What does an autnum object describe? Answer: the registration of an autonomous system number.
4. How is the RDAP server for an ASN discovered? Answer: through the IANA AS bootstrap registry with a range match.
5. Why is a shared ASN weak evidence of common ownership? Answer: providers serve many unrelated customers.
6. Are private ASNs registered publicly? Answer: no, they are reserved for internal use.

## Key terms and study notes

Autonomous system: a collection of IP networks under one routing policy.
ASN: the numeric identifier assigned to an autonomous system.
BGP: the Border Gateway Protocol used to exchange routing information between systems.
Prefix: a block of IP addresses described by an address and a length, such as 192.0.2.0/24.
Origination: the act of announcing a prefix in routing, usually by its owning AS.
RIR: a regional internet registry that allocates ASNs and address space.
autnum object: the RDAP object class describing an ASN registration.
startAutnum and endAutnum: fields giving the range of numbers an object covers.
Lookup service: a public service that lets you query routing tables from a remote vantage point.
Route hijack: an incident where a prefix is announced by an unauthorized party.
Private ASN: a number reserved for internal use and not publicly registered.
Holder: the organization to which an ASN was allocated, which may not operate every host inside it.

ASN data is a bridge between the naming side of reconnaissance and the routing side. It is passive to query and useful for understanding hosting relationships, but it operates at the level of networks rather than hosts. Keep the three sources separate in your notes: the allocation record from the registry, the routing observation from a looking glass, and the DNS answer that gave you the address in the first place. Each answers a different question, and agreement among them raises confidence without proving ownership of a specific machine.

A practical habit is to record the query format you used, because WHOIS clients differ in whether they expect a number with or without the AS prefix. If a query returns nothing, try the alternate format before concluding the number is unregistered. For RDAP, always discover the server through the IANA AS bootstrap registry rather than guessing an endpoint.

## Quick reference: ASN lookup steps

| Step | Action | Source |
|---|---|---|
| 1 | Resolve a hostname to an address | DNS resolver |
| 2 | Find the block containing the address | IP registration data |
| 3 | Find which AS originates the block | Routing data or looking glass |
| 4 | Query the ASN registration record | WHOIS on the responsible registry |
| 5 | Query the RDAP autnum object | Server found via IANA AS bootstrap |
| 6 | Record the holder, dates, and status | Both registration sources |

Following these steps in order keeps the sources separate. It also makes it clear which fact supports which conclusion: DNS gives the address, registration gives the block, routing gives the originating AS, and the ASN record gives the holder. Skipping a step and jumping straight from an address to an owner produces an unsupported claim.

## Final note

An ASN record is a useful piece of infrastructure context, but it is a map of administrative allocation rather than a description of machines. Keep it in that role. When you record an ASN finding, name the source, the number, and the date, and avoid language that implies control of specific hosts.

## References

- [RFC 9083: JSON Responses for RDAP](https://www.rfc-editor.org/rfc/rfc9083) — S. Hollenbeck, A. Newton, IETF, June 2021. Accessed 2026-11-25.
- [RFC 9082: RDAP Query Format](https://www.rfc-editor.org/rfc/rfc9082) — S. Hollenbeck, A. Newton, IETF, June 2021. Accessed 2026-11-25.
- [RFC 9224: Finding the Authoritative Registration Data (RDAP) Service](https://www.rfc-editor.org/rfc/rfc9224) — IETF, February 2022. Accessed 2026-11-25.
- [RFC 1930: Guidelines for creation, selection, and registration of an Autonomous System](https://www.rfc-editor.org/rfc/rfc1930) — J. Hawkinson, T. Bates, IETF, March 1996. Accessed 2026-11-25.
- [IANA Autonomous System Number Registry](https://www.iana.org/assignments/as-numbers/as-numbers.xhtml) — IANA, current. Accessed 2026-11-25.
- [RFC 6996: Autonomous System Numbers Reserved for Private Use](https://www.rfc-editor.org/rfc/rfc6996) — J. Mitchell, IETF, August 2013. Accessed 2026-11-25.
