---
title: Domain Registration
aliases:
  - How Domain Registration Works
  - Registries and Registrars
tags:
  - linux
  - ethical-hacking
  - reconnaissance
  - whois
  - dns
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Domain Registration

> [!info]+ Key idea
>
> Domain registration is a layered process in which a registrar submits a request through EPP to a registry that manages the top-level domain, which then publishes delegation records in the DNS root and zone, while the resulting registration record is what WHOIS and RDAP later expose.

## Why registration matters to reconnaissance

When you read a WHOIS or RDAP record, you are looking at the output of a registration process. Understanding that process explains why the record contains what it does, why some data lives at the registry and some at the registrar, why dates have specific meanings, and why certain fields are missing or redacted. This note builds the mental model behind the registration data notes that follow: [[Registrar-Data]], [[Registrant-Privacy]], [[Nameservers]], and [[Registration-Dates]].

## The layers of the domain system

Several distinct parties participate in making a domain name work.

The registrant is the person or organization that wants to use the domain. The registrar is an accredited company that sells registrations to registrants. The registry is the operator of a top-level domain, such as `.com` or `.org`, which maintains the authoritative list of domains beneath it and publishes the zone. IANA coordinates the root zone and delegates top-level domains to registry operators. Root server operators serve the root zone that tells resolvers where to find each top-level domain.

A useful analogy is a chain of custody. The registrant asks a registrar; the registrar talks to the registry; the registry updates its zone; and the root points resolvers to that zone. Each layer holds a piece of the information you later see in a registration record.

```mermaid
flowchart TD
    R["Registrant"] -->|"buys domain"| RG["Registrar"]
    RG -->|"EPP request"| RY["Registry for the TLD"]
    RY -->|"publishes zone"| DNS["Authoritative DNS servers"]
    IANA["IANA and root zone"] -->|"delegates TLD"| RY
    DNS --> RES["Resolvers worldwide"]
```

The diagram shows the flow from the party who wants a name to the resolvers that answer queries for it. The registration record is created along this chain, which is why the registry knows the name servers and the registrar knows the contact details in thin-registry models.

## The registration lifecycle

A registration begins when a registrant selects an available name through a registrar. The registrar checks availability with the registry, collects the required information, and submits a create command. If the name is available and the request is valid, the registry creates the object, assigns a creation date, and sets an initial expiration date based on the registration term.

The registrar then configures delegation: the name server names that tell the world where the zone is hosted. The registry publishes these in its top-level domain zone, often together with glue records when the name servers are themselves under the domain being registered. Glue records are addressed in [[Nameservers]].

Renewal extends the expiration date. Transfer moves sponsorship from one registrar to another, subject to authorization checks. Updates change contact details or name servers. Deletion or expiration eventually returns the name to the pool, sometimes after a redemption period during which it can still be recovered. Each of these events may appear in the `events` array of an RDAP response or as a date field in a WHOIS record; see [[Registration-Dates]].

## EPP: the protocol behind the scenes

Registrars and registries do not normally exchange registration data through WHOIS. They use the Extensible Provisioning Protocol, or EPP. RFC 5730 defines the base protocol; RFC 5731 defines domain object mappings, RFC 5732 host object mappings, and RFC 5733 contact object mappings; RFC 5734 defines EPP over TCP. EPP is an XML-based client-server protocol with a session layer, authentication, and a well-defined object model for domains, hosts, and contacts.

The important point for reconnaissance is that EPP is the write path, while WHOIS and RDAP are read paths for the public. A registration change made through EPP eventually appears in the public record. EPP itself is not a public query protocol and requires credentials, so it is not something you will use in a lab exercise. Knowing it exists explains why the public data is structured around domain, host, and contact objects, which is exactly how RDAP models it.

## Registry versus registrar data

A long-standing distinction is between thick and thin registries. In a thin registry, the registry stores only the sponsorship and name server data, and the registrar holds the fuller contact record. In a thick registry, the registry stores the full record. This distinction determines where a WHOIS query must go to get complete information and whether a referral is returned.

RDAP softens but does not erase this distinction. An RDAP server may be operated by the registry or by a registrar, and a response may reference other servers through links. The object classes in RFC 9083 are unified across both kinds of operator, which is one of RDAP's improvements, but deployment still varies.

## Delegation and DNS publication

Registration is not the same as hosting. Registering `example.com` gives you the right to use that name and creates a delegation in the parent zone. To actually serve a website, you must operate or configure authoritative DNS servers for the zone and publish records such as A, AAAA, MX, and TXT. The registry publishes the name server names you supplied; your authoritative servers publish the records inside the zone.

This separation explains two observations common in recon. First, a domain can be registered but have no working website. Second, a subdomain can exist in DNS without any separate registration; subdomains are created inside the zone by the zone operator and never appear as separate registration objects. Registration data therefore describes the root of a zone, while DNS discovery finds names inside it. Amass and theHarvester operate mostly on the DNS side, described in [[Subdomain-Discovery]] and [[Host-Discovery]].

## What registration data reveals and why it is limited

A registration record can reveal the age of a domain, its registrar, its name servers, its status codes, and its expiration date. These facts are useful for building a timeline of an asset and for understanding ownership structure at a coarse level. A domain registered recently may be a new deployment; one approaching expiry may be abandoned. Name servers can reveal the DNS provider. Status codes can show whether a domain is locked, on hold, or in a transfer process.

It cannot prove who actually controls the domain today. Registrant fields are heavily redacted, registration data can be outdated, and privacy or proxy services can mask the real party. A registrant name in a historic record is a lead, not a verified owner. Do not build claims about individuals from registration data, and do not treat a redaction as evidence of wrongdoing; it is usually a lawful privacy protection.

## Privacy and policy constraints

Since the General Data Protection Regulation and related policy changes, most registries and registrars redact personal contact data by default. ICANN's temporary specification and subsequent consensus policies have shaped how gTLD registries handle this. The result is that fields older tutorials show as populated are now commonly hidden, replaced by a privacy service, or returned only to authenticated parties with a legitimate purpose. See [[Registrant-Privacy]] for the detailed treatment.

Terms of service also restrict bulk collection of registration data. Querying individual domains for a legitimate purpose is normal; harvesting records at scale to build a personal database is usually prohibited and often unlawful. Keep collection focused on authorized domains.

## Defensive and operational uses

Organizations use registration data to maintain inventories of their domains, monitor expiry dates, detect unauthorized registrations that impersonate their brand, and verify that registrar accounts are configured with appropriate locks. A defender who sees an unexpected name server change may investigate a possible account compromise. Monitoring certificate logs and registration data together gives a stronger signal of new assets than either alone.

## Troubleshooting registration data questions

If a record seems sparse, check whether the top-level domain uses a thin registry and whether the registrar holds the fuller data. If a contact field is missing, assume lawful redaction. If a creation date looks wrong, remember that some domains have been transferred or recreated and that dates refer to registry events, not to when a website was built. If a name server appears that you do not recognize, verify with DNS before drawing conclusions; registration data can lag behind actual configuration. WHOIS- and RDAP-specific diagnostics are in [[Troubleshooting-Amass]], [[Command-Line-Usage]], and [[Limitations-Whois]].

## Summary

Domain registration is a layered process: a registrant works through a registrar, which uses EPP to create and maintain objects at the registry, which publishes delegation into DNS. This chain explains the structure of WHOIS and RDAP records, the thin versus thick distinction, the meaning of registration dates, and the separation between registering a name and hosting its zone. Registration data reveals age, registrar, name servers, status, and expiry, but not verified ownership, and it is shaped by privacy law and provider policy. Use it as one evidence source among several.

## Worked example: tracing a registration event

To connect the layers described above to a record you can read, trace a single change through the system. Suppose the owner of `lab.example` updates the name servers for the domain.

The registrant logs in to the registrar and submits the change. The registrar validates the request and sends an EPP update command to the registry that operates the top-level domain. RFC 5731 defines the domain object mapping used for such commands, and RFC 5734 defines the transport. The registry applies the change to its database and republishes the relevant part of the top-level domain zone with the new NS records and, if needed, glue records.

At this point several observable facts change. The registry's last-changed date advances. If the registrar is the source of a fuller record, its copy updates too. The public WHOIS and RDAP outputs now show different name servers and a newer update event. Meanwhile, resolvers around the world pick up the new delegation over the following hours according to the TTL of the old records.

An analyst who queries registration data immediately after the change may see a mismatch between the record and live DNS. That is not an error; it is propagation. The record reflects the registry state, while resolvers may hold cached answers. Recording both with timestamps lets you describe the situation accurately: the registry records this name server as of this time, while a resolver in this location still returned the old answer.

This example also shows why the registration record is an administrative artifact. It was created by a write path most users never see, and it is published through read paths with different formats and policies. Understanding the write path helps you interpret the read path.

## Ownership versus control

A subtle distinction matters in reporting. Registration data identifies the registrant of record, which is the party that submitted the registration. It does not necessarily identify who currently controls the domain's DNS or hosting. Control can be delegated to a hosting provider, a managed DNS service, or an employee whose name never appears in the record. Redaction adds another layer of separation.

For reconnaissance, the honest statement is that a record names a registrant of record and a sponsoring registrar, not that it proves operational control. If authoritative ownership information is genuinely required for a legal or operational purpose, obtain it through the proper channel rather than inferring it from public data.

## Common mistakes and misconceptions

A frequent mistake is believing that registration creates a website. It creates a delegation and an administrative record. Hosting and content are separate decisions made in DNS and on servers.

Another misconception is that a subdomain has its own registration. It does not; subdomains live inside the parent zone and are created by whoever controls that zone. This is why registration data cannot enumerate subdomains.

A third mistake is treating a registration date as the start of an organization's use of a name. Transfers, re-registrations, and acquisitions complicate this. Say "the registry records a creation event on this date."

## Knowledge check

1. What is the difference between a registrar and a registry? Answer: the registrar sells registrations to registrants; the registry operates the top-level domain.
2. Which protocol do registrars use to talk to registries? Answer: EPP, defined in RFC 5730 with object mappings in RFC 5731 to 5733.
3. What is a glue record? Answer: an address record in the parent zone that breaks a circular dependency when a name server is inside its own zone.
4. Does registration create a website? Answer: no; it creates delegation and a record.
5. Do subdomains have separate registration records? Answer: no.
6. Why can the record and live DNS disagree? Answer: propagation delays and caching.

## Key terms and study notes

Registrant: the party that registers a domain.
Registrar: an accredited seller of domain registrations.
Registry: the operator of a top-level domain that maintains its object database and zone.
IANA: the organization that coordinates the root zone and delegates top-level domains.
EPP: the Extensible Provisioning Protocol used between registrars and registries.
Thin registry: a registry storing minimal data, with fuller contact data at the registrar.
Thick registry: a registry storing the full registration record.
Delegation: the NS records in the parent zone that point to a zone's authoritative servers.
Glue: address records in the parent zone for in-bailiwick name servers.
Renewal: extending the registration term and therefore the expiry date.
Transfer: moving sponsorship from one registrar to another.
Redemption period: a phase after expiration during which the registration may still be recovered.

The layered model in this note explains why registration data is both useful and limited. It tells you about the administrative object created by a write path you never see, published through read paths that differ in format and policy. It does not tell you about the content, hosting, or security of the service. Keeping that distinction clear prevents most of the overclaiming seen in early recon reports.

A practical exercise is to query the same domain through both WHOIS and RDAP and map each returned field back to a layer. Registrar and dates come from the registry's object. Name servers reflect the delegation submitted at registration. Contact fields, where they remain, may come from the registrar in a thin model. When you can explain where each field originated, you can also explain why it might be stale or absent.

## References

- [RFC 5730: Extensible Provisioning Protocol (EPP)](https://www.rfc-editor.org/rfc/rfc5730) — S. Hollenbeck, IETF, August 2009. Accessed 2026-11-25.
- [RFC 5731: EPP Domain Name Mapping](https://www.rfc-editor.org/rfc/rfc5731) — S. Hollenbeck, IETF, August 2009. Accessed 2026-11-25.
- [RFC 5732: EPP Host Mapping](https://www.rfc-editor.org/rfc/rfc5732) — S. Hollenbeck, IETF, August 2009. Accessed 2026-11-25.
- [RFC 5733: EPP Contact Mapping](https://www.rfc-editor.org/rfc/rfc5733) — S. Hollenbeck, IETF, August 2009. Accessed 2026-11-25.
- [RFC 9083: JSON Responses for RDAP](https://www.rfc-editor.org/rfc/rfc9083) — S. Hollenbeck, A. Newton, IETF, June 2021. Accessed 2026-11-25.
- [ICANN: Registrar and Registry Information](https://www.icann.org/resources/pages/registrars-2012-02-25-en) — ICANN, current. Accessed 2026-11-25.
