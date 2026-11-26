---
title: Scope Definition Template
aliases:
  - Scope Annex Template
  - Asset List Form
tags:
  - penetration-testing
  - rules-of-engagement
  - template
  - scope
type: template
category: Reusable Templates
difficulty: beginner
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Scope Definition Template

> [!info]+ Key idea
>
> Use this template to list the exact assets a test covers and the exclusions that override them. Every entry uses an identifier a tool can check. Anything unlisted is out of scope. A discovered asset is an observation, not a target.

> [!warning]+ Authorization boundary
>
> The fictional example uses only reserved addresses and names. It contains no real private data and grants no permission to test anything.

---

## How to Use This Template

Copy the reusable text into a new document. Replace each placeholder with an exact asset identifier. Use CIDR notation for address ranges, fully qualified names for hosts, exact base URLs for applications, and paths plus methods for APIs. List exclusions with the same precision. State the override rule. [[Scope-Definition]] explains how to build the list, and [[In-Scope-and-Out-of-Scope-Assets]] explains the classification.

A scope annex is referenced by the authorization letter and the rules document. It is versioned. A change to the asset list produces a new version and a written approval. [[Scope-Change-Request-Template]] provides the form.

---

## Reusable Text

```text
SCOPE ANNEX

Document identifier: <unique identifier>
Version: <version number>
Date issued: <date>
Status: DRAFT / APPROVED
Classification: <TLP label>

OVERRIDE RULE
An exclusion takes precedence over an inclusion. If an asset appears
in both lists, it is out of scope.

DISCOVERY RULE
An asset discovered during testing is recorded as an observation.
It is not tested until this annex is amended in writing.

INCLUDED NETWORKS
  <CIDR range>  <label>
  <CIDR range>  <label>

INCLUDED HOSTS
  <fully qualified name>  <address>  <role>

INCLUDED APPLICATIONS
  <scheme://host/base path>  <methods if applicable>

INCLUDED APIS
  <scheme://host/base path>  <version>  <permitted methods>

INCLUDED CLOUD RESOURCES
  <account or subscription identifier>  <resource tag>  <region>

EXCLUDED ASSETS
  <CIDR range or address>  <reason>
  <hostname or URL>  <reason>
  <third party or provider layer>  <reason>
  <any other excluded category>  <reason>

CONSTRAINTS
  Test window: <dates, daily hours, time zone>
  Maximum request rate: <value>
  Maximum concurrency: <value>
  Prohibited techniques: <list or reference to rules document>

SIGNOFF
Client asset owner: __________________  Date: __________
Test lead:           __________________  Date: __________
```

---

## Field Guidance

### Network entries

Use the narrowest range that covers the intended assets. A single host uses a `/32` prefix in IPv4. A range uses a CIDR prefix such as `/24`. Private ranges are defined in RFC 1918. Documentation ranges are defined in RFC 5737. [[Scope-Definition]] explains why broad ranges increase risk.

### Host entries

Write fully qualified names. A short name depends on a resolver suffix and can be ambiguous. Record the address to which the name resolves at the time of scoping. A name can change later. [[In-Scope-and-Out-of-Scope-Assets]] covers the reasons.

### Application entries

State the scheme, host, port if nonstandard, and base path. `https://lab.example.test/` is precise. A name such as the website is not. If only certain paths are permitted, list them. [[Allowed-and-Prohibited-Activities]] covers the activity side.

### API entries

State the version and the permitted methods. A scope that permits GET does not permit DELETE. This prevents accidental data changes. [[Data-Handling-and-Privacy]] covers the data risk.

### Cloud entries

Use account identifiers and tags rather than addresses alone. Cloud resources change quickly. A new resource inherits scope only when the annex says so and the client confirms it. [[Cloud-Provider-Restrictions]] covers provider limits.

### Exclusions

List infrastructure owned by others, shared hosts, management interfaces, production systems when a staging copy is used, third parties, and any asset discovered during testing that is not listed. [[Third-Party-Infrastructure]] covers the ownership analysis.

---

## Mermaid: Scope Validation

The diagram shows how to check a proposed target before use.

```mermaid
flowchart TD
  A["Proposed target"] --> B{"In included list"}
  B -->|No| C["Do not test"]
  B -->|Yes| D{"Matches an exclusion"}
  D -->|Yes| C
  D -->|No| E{"Owner consent recorded"}
  E -->|No| C
  E -->|Yes| F{"Annex version current"}
  F -->|No| G["Stop and request renewal"]
  F -->|Yes| H["Add to tool target list"]
  H --> I["Review generated list manually"]
```

The manual review at the end matters. A generated list can contain a typo or a stale entry. [[Testing-Boundaries]] covers enforcement layers.

---

## Fictional Example

The following example is fictional and contains no real private data.

```text
SCOPE ANNEX

Document identifier: LAB-SCOPE-1.2
Version: 1.2
Date issued: 2026-11-26
Status: APPROVED
Classification: TLP:AMBER

OVERRIDE RULE
An exclusion takes precedence over an inclusion.

DISCOVERY RULE
A discovered asset is recorded but not tested until this annex is amended.

INCLUDED NETWORKS
  192.168.56.10/32  lab-web
  192.168.56.20/32  lab-client

INCLUDED HOSTS
  lab.example.test  192.168.56.10  test web service

INCLUDED APPLICATIONS
  https://lab.example.test/  GET and POST

INCLUDED APIS
  None

INCLUDED CLOUD RESOURCES
  None, lab is isolated

EXCLUDED ASSETS
  192.168.56.1  host interface, not owned by the lab exercise
  192.168.56.0/24 except listed hosts  other lab infrastructure
  Any external address  outside the lab
  Any subdomain not listed  not approved
  Any management interface  provider layer

CONSTRAINTS
  Test window: 2026-11-28 to 2026-12-05, 09:00 to 12:00 Europe/London
  Maximum request rate: 100 packets per second
  Maximum concurrency: 1
  Prohibited techniques: as listed in LAB-ROE-2.1

SIGNOFF
Client asset owner: Fictional signature  Date: 2026-11-26
Test lead:          Fictional signature  Date: 2026-11-26
```

[[Sample-Rules-of-Engagement-Document]] shows how this annex fits into the full document set.

---

## Common Errors

- Listing a whole subnet when only a few hosts belong to the client.
- Omitting the override rule.
- Using a short hostname instead of a fully qualified name.
- Forgetting API methods.
- Leaving the discovery rule out.
- Treating a cloud tag as permission without confirming ownership.
- Using a real public address in an example.

---

## Lab Practice

1. Build an isolated lab using `192.168.56.0/24`.
2. Copy the reusable text into a local document.
3. Fill the network, host, and application sections with your lab values.
4. Write three exclusions, including the host interface.
5. State the override and discovery rules.
6. Sign and version the annex.
7. Generate a target file from the included entries and review it manually.
8. Run a slow scan against the approved targets only. Record the version in the activity log header.
9. Record which exclusions were enforced by the tool.
10. Review the result and note any gap.

### Troubleshooting

- A hostname resolves outside the lab. Stop and correct the entry.
- A tool target file contains an excluded address. Clear it and regenerate.
- A new host appears during the test. Record it and request a change.
- A tag is missing on a cloud resource in a practice exercise. Treat the resource as excluded.

---

## Review Questions for the Client

A scope annex is only as accurate as the inventory behind it. The tester asks the client four questions before signoff.

1. Does every included address belong to the organization today?
2. Are any included hosts shared with other tenants?
3. Are all management interfaces and provider layers excluded?
4. Which assets are in production, and should a staging copy be used instead?

The answers often change the list. An address that was owned last quarter may have been reassigned. A host may sit in a shared environment. A production database may be replaced with a restored copy. Recording the answers in the document prevents a reviewer from guessing later. [[Third-Party-Infrastructure]] covers the ownership analysis.

### Expiry and reconciliation

Every entry should carry an expiry date or a review date. A standing program reconciles the annex with the live inventory before each engagement. New assets are not added automatically. Removed assets are marked expired. A tool target list is generated only from current approved entries. [[Rules-of-Engagement-Documentation]] covers version control.

---

## Worked Change Example

Suppose the fictional lab adds a host at `192.168.56.30`. The tester does not edit the current annex. A scope change request is completed with the new address, the reason, and the impact on limits. The client approves it. Version 1.3 is issued and signed. The activity log header references the new version. The target file is regenerated and reviewed. Only then is the new host tested. Version 1.2 is archived with its original date. [[Scope-Change-Request-Template]] provides the request form.

### Why versioning matters here

A scope list is a permission boundary. Editing it in place would erase the evidence of what was permitted at the start of the test. A reviewer could not tell whether an action was authorized. Versioning preserves the chain from permission to action. It is a small habit with a large protective value.

---

## Summary

A scope annex names the exact assets a test covers and the exclusions that override them. Use precise identifiers, state the override and discovery rules, and version the document. Generate tool target lists from it and review them manually. The fictional example shows the form with reserved addresses. Related forms are in [[Authorization-Letter-Template]] and [[Rules-of-Engagement-Template]].

## Related Notes

- [[Scope-Definition]]
- [[In-Scope-and-Out-of-Scope-Assets]]
- [[Scope-Change-Request-Template]]
- [[Authorization-Letter-Template]]
- [[Sample-Rules-of-Engagement-Document]]

## References

- [Technical Guide to Information Security Testing and Assessment, NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. September 2008. Accessed 2026-11-26.
- [RFC 1918 — Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF. Accessed 2026-11-26.
- [RFC 5737 — IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. Accessed 2026-11-26.
- [Traffic Light Protocol version 2.0](https://www.first.org/tlp/) — FIRST. August 2022. Accessed 2026-11-26.
- [Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Version 4.2. Accessed 2026-11-26.
- [RFC 2606 — Reserved Top Level DNS Names](https://www.rfc-editor.org/rfc/rfc2606) — IETF. Accessed 2026-11-26.
