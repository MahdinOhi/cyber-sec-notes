---
title: Service and Infrastructure Discovery Recon
aliases:
  - Infrastructure Discovery
  - Service Discovery Recon
tags:
  - penetration-testing
  - reconnaissance
  - infrastructure
  - osint
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reconnaissance Concepts
difficulty: intermediate
---

# Service and Infrastructure Discovery Recon

> [!info]+ Key idea
>
> Service and infrastructure discovery identifies the hosts, address ranges, providers, and services that belong to an in-scope target. It turns names into a structured map before any port scan runs.

> [!warning]+ Authorization boundary
>
> Use owned address ranges, in-scope targets, or lab datasets. A shared address or a cloud endpoint may host other customers. Never scan or probe an address that is not clearly in scope.

---

## 1. Fundamentals

Infrastructure discovery answers where an organization's services run. It complements subdomain discovery, which answers what the names are. Together they produce a two dimensional map: names on one axis and addresses or providers on the other.

The objects of discovery include address ranges, autonomous systems, hosting providers, name servers, mail exchangers, cloud endpoints, and third-party services. An autonomous system, or AS, is a set of IP address ranges under one routing policy. A network operator is identified by an autonomous system number. A tester can read public routing registries to learn which ranges belong to an organization.

Why does this matter? Because a domain name may hide the infrastructure behind it. A site may use a content delivery network, while mail runs at a provider, and a development service runs on a cloud virtual machine. A tester who only looks at the website misses the other two. An adversary does not.

Discovery also reveals scope boundaries. A service may be hosted by a third party and therefore excluded from the test. A tester must identify that relationship early. `02-Rules-of-Engagement/Third-Party-Infrastructure.md` belongs to the rules of engagement module and should be read before active work.

The sources are mostly public. DNS records give addresses and aliases. Registration data gives name servers. Routing registries give address ranges and autonomous system numbers. Certificate logs give names. Public web pages give provider hints. Active verification with `dig` or a light request is done only on owned or authorized systems.

A tester distinguishes a name from an address. A name is a label that may resolve to several addresses. An address is a numerical identifier for a network interface. A single address may host many names. A tester never assumes a one to one relationship.

The output is an infrastructure inventory. It holds addresses, ranges, providers, names, and the source for each item. [[Attack-Surface-Mapping]] turns the inventory into a map. `04-Enumeration/Introduction-to-Enumeration.md` covers the next phase, where ports and services are identified.

---

## 2. Core theory

Discovery follows a chain from name to infrastructure.

1. Start with the in-scope domain list.
2. Resolve each name to addresses.
3. Group addresses by provider or range.
4. Read routing registry data for each range.
5. Identify third-party services through aliases and certificates.
6. Verify the in-scope status of every candidate.
7. Store the results with sources and dates.

Address ranges are published in routing registries and in the registration data for address blocks. A tester can query those records through public services. A range tells the tester which addresses are allocated to an organization. It does not tell the tester which addresses are live.

Hosting relationships appear through aliases. A CNAME to a cloud platform indicates that the name is served by that platform. A certificate issued by a provider may indicate the same. A tester records the provider as a lead. A provider name does not prove that the client owns the underlying address.

Mail infrastructure is often separate from web infrastructure. Mail exchanger records point to hosts that may run at a filtering provider. A tester records those hosts and checks whether they are in scope. Mail services are frequently excluded from tests or restricted to specific methods.

Name servers are infrastructure too. A domain that uses a managed DNS provider relies on that provider for availability. A tester records the provider. A tester does not probe the provider's systems.

Load balancing and anycast distort discovery. A name may return several addresses. The same address may appear in many locations. A tester records all observed answers and the resolver used. A tester avoids mapping one address to one physical host.

```mermaid
flowchart TD
  A["In-scope domain"] --> B["Resolve names"]
  B --> C["Group addresses"]
  C --> D["Read routing data"]
  C --> E["Read aliases"]
  D --> F["Provider map"]
  E --> F
  F --> G["Scope check"]
  G --> H["Infrastructure inventory"]
```

The diagram shows the chain. A scope check precedes the inventory. An item that fails the check is referred to the client, not tested.

Third-party services need special handling. A client may use a hosted login service or a managed database. Those assets appear in DNS and certificates but are owned by another party. A tester records them as dependencies. Testing them requires separate permission from the provider. A tester never assumes that a dependency is in scope.

Historical data helps. An address range that was used years ago may still host a forgotten service. A tester can use archived DNS observations as leads. Those are derived sources and must be labelled. A lead is verified with a current query.

---

## 3. Technical internals

DNS answers give the first infrastructure facts. An `A` record holds an IPv4 address. An `AAAA` record holds an IPv6 address. A `CNAME` record holds another name. An `MX` record holds a mail exchanger name and a preference. A tester queries all relevant types for each in-scope name.

Address registration data is published by regional internet registries. A record lists the allocation, the holder, the autonomous system number, and contact information. A tester can query a registry through its public service. The response is a lead about ownership of the range.

Autonomous system numbers identify routing entities. A tester can read which prefixes an autonomous system announces. Prefix data is published by routing registries and public routing services. A tester records the prefix and the announcement source. A prefix is a block of addresses written with a length, such as a network and mask.

Reverse mapping connects an address to a name. A tester queries a pointer record for an address. Many addresses have no pointer record. A missing pointer is not an error. [[Reverse-DNS]] covers the topic in depth.

Certificate data supports discovery. A certificate for `vpn.lab.example.test` suggests a remote access service. A certificate for `s3.lab.example.test` suggests object storage. The certificate proves issuance, not reachability. A tester verifies with DNS.

Web responses reveal providers. A header may name a platform. A redirect may point to a login service. A tester records the signal and checks the scope. A request that follows a redirect to a third party leaves the authorized boundary.

Cloud endpoints have recognisable name patterns. A storage bucket may appear as a subdomain or in a certificate. A compute instance may appear as a generated name. A tester records the pattern and the provider. [[Cloud-Asset-Discovery]] covers the details.

```mermaid
flowchart TD
  A["DNS answer"] --> B["IPv4 or IPv6 address"]
  A --> C["Alias name"]
  B --> D["Address registration record"]
  C --> E["Provider identification"]
  D --> F["Range and holder"]
  E --> F
  F --> G["Scope decision"]
```

The diagram shows two paths to a provider map. Direct addresses lead to registration data. Aliases lead to provider identification. Both end in a scope decision.

Shared infrastructure is the main trap. A single address may serve hundreds of unrelated domains on a hosting platform. A tester who sees the client's domain resolve to that address must not claim that the whole address is the client's host. A certificate check or a controlled request on the owned host can reveal sharing. A tester records the uncertainty.

---

## 4. Practical implementation

Use a domain and address range you own. The workflow builds an infrastructure map.

1. List all in-scope names and ranges.
2. Resolve each name for address and alias records.
3. Query an address registration service for each owned range.
4. Query pointer records for owned addresses.
5. Identify providers from aliases and certificate names.
6. Check the scope status of every candidate.
7. Store each item with a source, a date, and a confidence level.

```bash
# Resolve core record types for an owned name.
dig lab.example.test A +noall +answer
dig lab.example.test AAAA +noall +answer
dig lab.example.test CNAME +noall +answer

# Check the pointer record for an owned address.
dig -x 192.0.2.10 PTR +noall +answer
```

The commands read DNS data for an owned domain and an owned documentation address. The address in the example is reserved for documentation and is not a real target. Replace it with an address you control during a lab exercise.

Expected output includes address records, alias records, or empty answers. A pointer query returns a name or a negative status. A tester records the exact status. An empty answer is common and valid.

Interpretation is conservative. An address proves that a name resolved to it at that time. It does not prove ownership of the host. An alias proves a hosting relationship. A registration record proves allocation, not service presence.

Common errors include confusing a documentation address with a live one, treating a shared address as dedicated, and ignoring IPv6. Record every error and repeat through a different resolver before concluding.

Limitations include private ranges, split horizon views, and third-party hosting. A tester states that only public data was reviewed. Active port scanning belongs to enumeration and needs its own authorization.

Defensive relevance is strong. An organisation can audit its public address ranges, remove stale DNS records, know which providers serve its names, and monitor for unexpected aliases. These steps improve both security and incident response.

---

## 5. Advanced practice

Enterprise infrastructure discovery is a governance activity. The team keeps a canonical list of owned ranges, autonomous systems, and providers. A discovery run compares the public view with the list. Unexpected addresses trigger an investigation. Missing addresses may indicate a service that was retired without updating the inventory.

Cloud and on-premises assets need separate handling. A cloud address may change often. A tester records the provider and region rather than relying on a fixed address. An on-premises range is more stable but may be behind a firewall. A tester notes the difference.

Dependency mapping records third-party services. A login provider, a mail filter, and a content delivery network are dependencies. A tester lists them without testing them. The client can then decide whether to request provider permission.

Correlation joins sources. A name in a certificate, an address in DNS, and a provider in a routing record form a chain. Agreement raises confidence. [[Reconnaissance-Data-Correlation]] explains the scoring. A conflict often reveals a migration or a shared platform.

Automation supports breadth. A script resolves a name list, groups addresses, and queries registration data. It stores raw responses and applies modest request rates. [[Reconnaissance-Automation]] describes the design. A script must never probe an out-of-scope address.

Trade-offs involve completeness and politeness. A broad routing query gives context but adds data that is hard to interpret. A narrow query is clean but misses context. A tester starts with the in-scope names and expands only where a lead justifies it.

> [!important]+ Scope discipline
>
> An address that belongs to a provider is not in scope. Record it as a dependency. Ask the client before any interaction.

---

## Guided lab exercise

The objective is to map the infrastructure of a domain you own. Prerequisites are a domain, a DNS query tool, and access to a public registration lookup service. Take a snapshot of current records before starting.

Follow these steps. First, resolve all known names for address and alias records. Second, group the answers by address and by provider. Third, query registration data for any address range you own. Fourth, query pointer records for those addresses. Fifth, identify providers from aliases and certificate names. Sixth, mark each item as in scope, dependency, or unknown. Seventh, write an inventory table with name, address, provider, source, and date.

Expected observations include multiple addresses for one name, empty IPv6 answers, aliases to a provider, and pointer records on only some addresses. All of these are normal. A shared address may appear for more than one name.

Interpretation stays within evidence. State which addresses belong to owned ranges. State which aliases indicate providers. State which items are dependencies. State which items remain unknown. Do not claim that an address is a dedicated client host without evidence.

Cleanup is read-only. Delete temporary query output after the inventory is stored. Restore nothing.

## Depth checkpoints

At the fundamentals level, the reader should be able to name four infrastructure objects. At the core theory level, the reader should be able to describe the chain from name to provider. At the internals level, the reader should be able to read an address record, a pointer record, and a registration response. At the practical level, the reader should be able to build an inventory for an owned domain. At the advanced level, the reader should be able to separate in-scope assets from dependencies.

## Field reference

### What this note is for

service and infrastructure discovery supports one part of reconnaissance: identify hosts, ranges, providers, and services behind in-scope names. The tester applies it to owned ranges, in-scope domains, and lab datasets. It does not replace authorization, verification, or judgement. It produces observations that enter the evidence store with a source and a date. An observation is a record of what a source returned. A claim is an interpretation of that record. Keep the two apart.

### Sources and dependencies

The useful sources are DNS answers, address registration data, certificate names, and aliases. Each source has an operator and a policy. Record the operator beside an observation. Where a source requires an account, use an assessment account and keep keys out of the evidence store. Where a source is derived, label it as derived. A derived source repeats data published elsewhere. It is useful for breadth but weak for confirmation. A source that requires a key should be enabled only when the engagement needs it. Record which sources were enabled during a run.

### Standard procedure

The procedure has six steps. First, list in-scope names and ranges. Second, resolve names for addresses and aliases. Third, query registration data for owned ranges. Fourth, query pointer records for owned addresses. Fifth, identify providers from aliases and certificates. Sixth, check scope and store the inventory. Keep raw responses. Write a claim after the observation, not before it. If a step fails, record the failure and continue with another source. Do not turn a failed step into a negative claim. A negative claim needs a successful query that returned an empty or negative answer. An error is not an empty answer.

### Reading the output

An observation has several layers. The first layer is the raw response, which is stored unchanged. The second layer is the parsed field, such as a name, an address, a provider, a source, and a scope status. The third layer is the claim, which states what the field supports. The fourth layer is the confidence level. A tester who skips a layer loses the ability to review the claim later. A claim must fit the evidence. A name in a log is an issuance claim. A name in DNS is a resolution claim. They are not the same claim. A value in a header is a claim made by a server. A value in a signed certificate is a stronger claim. State which kind supports the sentence.

### Error handling

Errors fall into groups. a shared address misleads, an IPv6 answer may be absent, a registration record may be thin, and an alias may point to a dependency. A rate limit response means the source asked for a slower pace. Stop the run. A timeout means no response arrived in time. Repeat once through a different resolver or endpoint and record both attempts. A refusal means the server declined the request. Record it. A parse error means the format changed. Keep the raw response and adjust the parser. None of these errors proves that a target asset is absent. A tester writes a limitation, not a negative finding.

### Limits

Every method has limits. private ranges, split horizon views, and third-party hosting. State the limit in the working note. A statement that sounds complete but is not is worse than a statement with a clear gap. A reader of the report should be able to see where the evidence ends. A limited observation is still useful. It becomes one piece of a larger picture when another source confirms it.

### Defensive application

The same method helps a defender. audit public ranges, remove stale records, and document dependencies. A defensive team can repeat the observation on its own assets and compare the result with the official inventory. Differences reveal shadow assets and stale records. A tester can recommend that repetition as a remediation item. The recommendation stays general. It does not depend on an unauthorised action. The defender sees the same public data an adversary sees and can act on it first.

### Self-check

A reader should be able to answer five questions. What question does service and infrastructure discovery answer? Which sources supply the evidence? Which step in the procedure produces the raw response? Which error would stop the run? Which limit must be stated in the report? A reader who can answer these is ready to use the method in an authorised lab. A reader who cannot should return to the fundamentals section before continuing.

### Cross reference

See [[Cloud-Asset-Discovery]] and [[DNS-Reconnaissance]].

## Common mistakes

- Scanning a shared address found through an alias.
- Assuming one address equals one host.
- Forgetting IPv6 records.
- Treating a registration record as proof of a live service.
- Ignoring third-party dependencies.

## Defensive perspective

Maintain an accurate map of owned ranges and providers. Review DNS records for stale entries. Monitor for unexpected aliases. Document third-party dependencies so that incident response knows who to contact. Remove internal details from public records where possible.

## References

- [RFC 1035: Domain names, implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — RFC Editor. November 1987. Accessed 2026-11-26.
- [RFC 3596: DNS Extensions to Support IP Version 6](https://www.rfc-editor.org/rfc/rfc3596) — RFC Editor. October 2003. Accessed 2026-11-26.
- [RFC 1034: Domain names, concepts and facilities](https://www.rfc-editor.org/rfc/rfc1034) — RFC Editor. November 1987. Accessed 2026-11-26.
- [RFC 9162: Certificate Transparency Version 2.0](https://www.rfc-editor.org/rfc/rfc9162) — RFC Editor. December 2021. Accessed 2026-11-26.
- [ATT&CK Technique: Gather Victim Network Information](https://attack.mitre.org/techniques/T1590/) — MITRE ATT&CK. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Final. Accessed 2026-11-26.
