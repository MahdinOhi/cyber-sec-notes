---
title: Cloud Asset Discovery
aliases:
  - Cloud Recon
  - Cloud Footprint Discovery
tags:
  - penetration-testing
  - reconnaissance
  - cloud
  - osint
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reconnaissance Concepts
difficulty: intermediate
---

# Cloud Asset Discovery

> [!info]+ Key idea
>
> Cloud asset discovery finds cloud-hosted services that belong to an in-scope target through DNS aliases, certificate names, provider patterns, and public endpoints. The tester records ownership and provider before any interaction.

> [!warning]+ Authorization boundary
>
> Discover only in-scope cloud assets. A bucket, endpoint, or instance may belong to another customer on the same provider. Do not access, download, or modify a cloud resource without explicit permission and provider approval where required.

---

## 1. Fundamentals

Cloud asset discovery is the process of finding services that an organization runs on a cloud provider. A cloud provider sells computing, storage, and networking as a service. The client rents resources rather than owning physical hardware. Those resources appear in public data through names, addresses, and certificates.

The assets of interest include object storage buckets, web applications, application programming interfaces, databases with public endpoints, virtual machines, and identity services. Each may appear as a hostname under the client's domain or as a generated name under the provider's domain. A tester must find both forms.

Why does this matter? Cloud resources can be created quickly by many teams. A developer may spin up a storage bucket for a project and forget it. A bucket that is publicly readable may expose data. A test API may remain online after a project ends. A penetration tester who maps these assets gives the client a fuller picture.

Discovery is mostly passive. DNS aliases reveal a provider. Certificate logs reveal names. Public web pages may reference a storage endpoint. A tester may also use provider specific naming patterns as leads. Any name found is verified through DNS or a certificate before it is called an asset.

The distinction between discovery and testing is vital. Finding a bucket name is discovery. Listing its contents is access and requires authorization. A tester reports the discovery and refers access to the client. The rules of engagement module covers cloud provider restrictions in detail.

Cloud assets often sit behind shared infrastructure. A generated hostname may resolve to an address used by many customers. A tester must not treat that address as the client's host. A tester records the provider and the service type instead.

The output is a cloud asset inventory. It holds the name, the provider, the service type, the evidence source, and the scope status. [[Attack-Surface-Mapping]] joins it to the rest of the map.

---

## 2. Core theory

Cloud discovery follows a chain from public signal to classified asset.

1. Collect names from DNS, certificates, search indexes, and code.
2. Identify provider patterns in names and aliases.
3. Classify the likely service type from the pattern.
4. Verify that the name resolves or was certified.
5. Check ownership and scope.
6. Record the asset as in scope, dependency, or unknown.

A CNAME is the strongest DNS signal. A name that points to a provider hostname indicates managed hosting. The provider hostname may include a region code or a service identifier. A tester records the full target name. A tester does not probe the provider domain.

Certificate data reveals cloud names that are not in DNS. A certificate for a storage style name may indicate a bucket. A certificate for an application style name may indicate a hosted app. A tester verifies with DNS. A name in a certificate that does not resolve is a historical lead.

Naming patterns help but must be labelled as inference. A name containing a provider word suggests that provider. A name containing a region code suggests a region. A generated random label may indicate an automatically created resource. None of these proves ownership. A tester records the inference level.

Public code often contains cloud endpoints. A deployment file may hold a storage name or an application endpoint. A tester searches owned repositories for provider strings. [[Public-Code-Repository-Reconnaissance]] covers the method. Any endpoint found is a lead.

Search indexes may reveal a public URL that points to cloud storage. A tester records the URL and its crawl time. A tester does not download content unless the scope allows it. A cached result is historical evidence.

Cloud identity services may appear as login redirects. A site that redirects to a provider login domain uses managed identity. A tester records the dependency. A tester does not attempt authentication.

```mermaid
flowchart TD
  A["In-scope suffix"] --> B["DNS aliases"]
  A --> C["Certificate names"]
  A --> D["Public code"]
  A --> E["Search indexes"]
  B --> F["Provider pattern"]
  C --> F
  D --> F
  E --> F
  F --> G["Verify and classify"]
  G --> H["Scope decision"]
```

The diagram shows four sources joining a classification step. The scope decision comes last. A tester never skips it.

Ownership is hard in cloud. A name may use the client's domain but point to a provider endpoint. A provider endpoint may host many tenants. A tester uses evidence of control, such as the client's scope statement or a matching public record, before calling an asset owned.

---

## 3. Technical internals

DNS aliases are the main technical signal. A `CNAME` record points a client name to a provider name. The provider name may encode a region, a service, and a generated identifier. A tester reads each part of the alias. A tester does not scan the provider address.

Some cloud services use `A` or `AAAA` records instead of aliases. A tester then reads address registration data to identify the provider. A record may show a range allocated to a cloud operator. That proves the provider, not the tenant.

Certificate subject alternative names reveal names that may not be linked anywhere. A tester extracts all names from a certificate. A wildcard name is recorded literally. A name under the client suffix is verified with DNS. A generated provider name is recorded as a provider lead.

Object storage naming varies by provider. Some providers place the bucket name in the hostname. Others place it in the path. A tester recognises the pattern without guessing bucket names at scale. Guessing names is a separate activity and needs explicit authorization.

Region codes appear in provider hostnames. A tester records the region as an observation. A region may matter for data residency and for the rules of engagement. A tester does not move data across regions.

Public endpoint types differ. A storage endpoint may serve files. An application endpoint may serve a web interface. An application programming interface endpoint may return structured data. A tester classifies from the name and the certificate, not from a response, unless a response is authorized.

Content delivery networks complicate classification. A client name may point to an edge provider while the origin sits in another cloud. A tester records both layers if evidence exists. A tester does not claim knowledge of the origin without evidence.

```mermaid
flowchart TD
  A["Client name"] --> B{"Alias present?"}
  B -->|Yes| C["Read provider hostname"]
  B -->|No| D["Read address range"]
  C --> E["Classify service"]
  D --> E
  E --> F["Record region and provider"]
```

The diagram shows classification from an alias or an address. Both paths end in a provider record. A tester records which path was used.

Generated names are a source of false positives. A random looking label may belong to a provider service rather than to the client. A tester checks whether the name appears under the in-scope suffix. A provider generated name alone is not an in-scope asset.

---

## 4. Practical implementation

Use a domain you own and a cloud account you control. The workflow discovers assets without accessing cloud resources.

1. List the in-scope suffixes.
2. Query DNS for aliases and addresses for known names.
3. Query a certificate log for names under the suffix.
4. Search an owned repository for provider strings.
5. Run one search query for the suffix and a provider word.
6. Classify each name by provider and likely service type.
7. Check scope and store evidence.

```bash
# Read aliases that may reveal a provider.
dig assets.lab.example.test CNAME +noall +answer

# Read addresses when no alias exists.
dig assets.lab.example.test A +noall +answer

# Query a certificate index for the owned suffix.
curl -sS "https://crt.sh/?q=%.lab.example.test&output=json"
```

The first command reads an alias. The second reads an address. The third queries a public certificate index. All target an owned domain. A tester does not request the discovered provider endpoint.

Expected output includes a provider hostname, an address, or empty answers. The certificate query returns records with names and dates. A tester records the exact fields.

Interpretation is conservative. An alias to a provider hostname indicates managed hosting. An address in a provider range indicates cloud hosting. A name in a certificate indicates issuance. None proves that the resource is publicly accessible or owned by the client.

Common errors include treating a provider address as a client host, guessing bucket names, and following a redirect to a provider login page. Record each event and stop before access.

Limitations include private accounts, names not published in DNS, and provider endpoints that do not use the client's domain. A tester states that discovery covers public signals only.

Defensive relevance is strong. An organisation can inventory its cloud accounts, review public endpoints, remove stale DNS records, and monitor certificate logs. It can scan for public storage and enforce a standard naming policy.

---

## 5. Advanced practice

Enterprise cloud discovery is part of cloud governance. The team keeps a list of approved accounts, projects, and public endpoints. A discovery run compares that list with public signals. An asset that is not in the list triggers an investigation. A listed asset that is not visible may be private, which is not an error.

Multi-cloud environments need a provider catalogue. The catalogue records the naming patterns and region codes used by each provider. A tester uses it to classify signals. The catalogue is maintained because providers change formats.

Dependency handling is important. A client may use a provider managed database or identity service. Those resources appear in DNS but are not owned by the client in the same way as a virtual machine. A tester records them as dependencies and seeks permission before interaction.

Correlation improves confidence. A name in a certificate, an alias to a provider, and a string in an owned repository form a strong chain. [[Reconnaissance-Data-Correlation]] explains the scoring. A conflict may indicate a migration between providers.

Automation collects signals at scale. A script resolves names, extracts aliases, queries certificate data, and classifies provider patterns. It stores raw responses. [[Reconnaissance-Automation]] describes the design. The script never probes a discovered endpoint.

Trade-offs involve inference and proof. Provider patterns give breadth but produce leads. DNS and certificates give proof but miss hidden resources. A tester uses patterns to generate candidates and proof to verify them. The report states which is which.

> [!important]+ Access rule
>
> Discovery stops at the boundary of access. Finding a name is allowed within scope. Reading or downloading from a cloud resource needs explicit permission.

---

## Guided lab exercise

The objective is to discover cloud-style assets in a domain you own. Prerequisites are a domain, a DNS query tool, a certificate index, and an owned repository. Store all raw responses in a lab folder.

Follow these steps. First, add a DNS alias under the owned domain that points to a hostname you control at a lab provider. Second, add a certificate for the same name if the lab allows it. Third, query the alias and address records. Fourth, query the certificate index for the suffix. Fifth, search the owned repository for the provider word. Sixth, classify each name by provider and service type. Seventh, write an inventory with name, provider, evidence, scope status, and date.

Expected observations include the alias, the provider hostname, a certificate entry, and a repository string. Some may point to the same asset. Some may be historical. All of these outcomes are normal.

Interpretation stays within evidence. State which signals came from DNS and which from certificates. State which names are in scope. State which are dependencies. Do not access the endpoint during the exercise.

Cleanup requires restoring the lab DNS and certificate records you added. Remove the temporary folder after the inventory is stored. Do not leave a public test endpoint behind.

## Depth checkpoints

At the fundamentals level, the reader should be able to name four cloud asset types. At the core theory level, the reader should be able to describe the chain from signal to classified asset. At the internals level, the reader should be able to read an alias and a provider hostname. At the practical level, the reader should be able to discover assets for an owned domain without accessing them. At the advanced level, the reader should be able to separate owned assets from dependencies and multi-cloud signals.

## Field reference

### What this note is for

cloud asset discovery supports one part of reconnaissance: find cloud-hosted services that belong to an in-scope target. The tester applies it to owned cloud accounts, in-scope domains, and lab datasets. It does not replace authorization, verification, or judgement. It produces observations that enter the evidence store with a source and a date. An observation is a record of what a source returned. A claim is an interpretation of that record. Keep the two apart.

### Sources and dependencies

The useful sources are DNS aliases, certificate names, public code, and search indexes. Each source has an operator and a policy. Record the operator beside an observation. Where a source requires an account, use an assessment account and keep keys out of the evidence store. Where a source is derived, label it as derived. A derived source repeats data published elsewhere. It is useful for breadth but weak for confirmation. A source that requires a key should be enabled only when the engagement needs it. Record which sources were enabled during a run.

### Standard procedure

The procedure has six steps. First, list the in-scope suffixes. Second, query DNS for aliases and addresses. Third, query a certificate index for names under each suffix. Fourth, search an owned repository for provider strings. Fifth, classify each name by provider and likely service type. Sixth, check scope and store evidence. Keep raw responses. Write a claim after the observation, not before it. If a step fails, record the failure and continue with another source. Do not turn a failed step into a negative claim. A negative claim needs a successful query that returned an empty or negative answer. An error is not an empty answer.

### Reading the output

An observation has several layers. The first layer is the raw response, which is stored unchanged. The second layer is the parsed field, such as a name, a provider, a service type, a source, and a scope status. The third layer is the claim, which states what the field supports. The fourth layer is the confidence level. A tester who skips a layer loses the ability to review the claim later. A claim must fit the evidence. A name in a log is an issuance claim. A name in DNS is a resolution claim. They are not the same claim. A value in a header is a claim made by a server. A value in a signed certificate is a stronger claim. State which kind supports the sentence.

### Error handling

Errors fall into groups. a shared address can mislead, a generated name can be a false lead, a redirect can leave scope, and a rate limit can truncate results. A rate limit response means the source asked for a slower pace. Stop the run. A timeout means no response arrived in time. Repeat once through a different resolver or endpoint and record both attempts. A refusal means the server declined the request. Record it. A parse error means the format changed. Keep the raw response and adjust the parser. None of these errors proves that a target asset is absent. A tester writes a limitation, not a negative finding.

### Limits

Every method has limits. private accounts, names not published in DNS, and provider endpoints that do not use the client domain. State the limit in the working note. A statement that sounds complete but is not is worse than a statement with a clear gap. A reader of the report should be able to see where the evidence ends. A limited observation is still useful. It becomes one piece of a larger picture when another source confirms it.

### Defensive application

The same method helps a defender. inventory cloud accounts, review public endpoints, and monitor certificates for unexpected names. A defensive team can repeat the observation on its own assets and compare the result with the official inventory. Differences reveal shadow assets and stale records. A tester can recommend that repetition as a remediation item. The recommendation stays general. It does not depend on an unauthorised action. The defender sees the same public data an adversary sees and can act on it first.

### Self-check

A reader should be able to answer five questions. What question does cloud asset discovery answer? Which sources supply the evidence? Which step in the procedure produces the raw response? Which error would stop the run? Which limit must be stated in the report? A reader who can answer these is ready to use the method in an authorised lab. A reader who cannot should return to the fundamentals section before continuing.

### Cross reference

See [[Service-and-Infrastructure-Discovery-Recon]] and [[Subdomain-Discovery]].

## Common mistakes

- Treating a provider address as the client's host.
- Guessing storage bucket names without permission.
- Accessing a discovered endpoint during discovery.
- Ignoring generated provider names.
- Claiming a region from a name without evidence.

## Defensive perspective

Inventory every cloud account and public endpoint. Review DNS aliases for forgotten services. Monitor certificate logs for names you did not request. Scan public storage according to policy. Remove stale records and enforce naming standards. These controls reduce shadow cloud assets.

## References

- [RFC 1035: Domain names, implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — RFC Editor. November 1987. Accessed 2026-11-26.
- [RFC 9162: Certificate Transparency Version 2.0](https://www.rfc-editor.org/rfc/rfc9162) — RFC Editor. December 2021. Accessed 2026-11-26.
- [ATT&CK Technique: Gather Victim Network Information](https://attack.mitre.org/techniques/T1590/) — MITRE ATT&CK. Accessed 2026-11-26.
- [NIST Cloud Computing Reference Architecture](https://www.nist.gov/publications/nist-cloud-computing-reference-architecture) — NIST. Current publication. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Current release. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Final. Accessed 2026-11-26.
