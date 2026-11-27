---
title: Maltego
aliases:
  - Maltego Graph
  - Maltego OSINT
tags:
  - osint
  - tools
  - visualization
  - commercial
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Maltego

> [!info]+ Key idea
>
> Maltego is a commercial visual investigation platform. It shows entities and relationships as a graph and runs transforms that query data sources. Use it on owned or authorised targets and record the transform behind every result.

This note describes Maltego as a tool family, not a single free utility. Some products in the family are paid. Check current licensing before planning a workflow.

## Purpose and Use Cases

### What the tool does

Maltego presents investigation data as a graph. Entities represent things such as a domain, a DNS name, an IP address, a website, or a person found in public data. Links represent relationships. A transform is an operation that takes an entity and returns new entities or links from a data source.

The value is visual correlation. A researcher can see that two domains share an address or that a hostname appears in a certificate. The challenge is that a picture of a graph can look convincing even when the underlying evidence is weak.

### Typical use cases

- Map public assets of an owned domain.
- Visualise relationships between hostnames, addresses, and certificates.
- Run transforms that query public registration, DNS, and web data.
- Export a graph as evidence for a report.
- Use a cases product for collaborative, documented work.

> [!warning]+ Boundary
>
> Do not use Maltego to map private individuals or to build profiles for harassment. Entity links are leads. A graph edge does not prove ownership, control, or intent.

### Maintenance status at a glance

Maltego Technologies publishes a knowledge base and regular product releases. The documentation page noted Graph Desktop 4.14.1 with a security fix for a Java vulnerability at the time of writing. This is an actively maintained commercial product line. See `[[Tool-Maintenance-Status]]`.

## Features

### Product family

The official documentation index lists several products, including Maltego Graph for browser and desktop, Maltego Admin, Maltego Cases, Maltego Evidence, Maltego Monitor, Maltego Search, Maltego Data, and Hunchly. This note focuses on the graph products used for OSINT.

### Entities and transforms

Entities are typed. A Domain entity is different from a DNSName or an IPv4Address entity. Transforms are typed too. A transform that accepts a domain may not accept an IP address.

Transforms can be built in, provided by data partners, or custom. Some require a licence or an API key. The result of a transform is a set of entities and links that must be reviewed.

### Visualisation and export

The graph view supports filtering, grouping, and layout changes. Results can be exported for reports. Maltego Cases and Evidence products add collaboration and evidence handling. Check which features are in the edition available to the reader.

## Architecture and Working Method

### Graph model

The graph stores entities and links. An entity has a type and properties. A link has a type and often a source transform. The transform origin is important for verification. It tells the reviewer which data source produced the entity.

```mermaid
flowchart TD
  A["Seed entity from authorised domain"] --> B["Select a transform"]
  B --> C["Transform queries a data source"]
  C --> D["New entities and links appear"]
  D --> E["Operator marks unverified items"]
  E --> F["Operator opens underlying source"]
  F --> G["Verified links exported with transform record"]
```

The step that marks unverified items is essential. A newly created graph entity is a claim from a data source, not a fact.

### Transform chains

Running one transform can produce entities that feed the next transform. A domain may produce DNS names, which produce addresses, which produce other domains. This is powerful and risky. The graph grows quickly, and scope can drift. Record which starting entities were authorised and stop when a branch leaves scope.

### Cases and evidence

The product family includes separate evidence and case tools. These are designed to keep a record of what was collected and why. If a case product is used, keep the transform history with the graph export.

## Installation and Dependencies

### Installation

Maltego Graph Desktop is installed with an installer from the vendor. A browser variant is also documented. Account setup and licensing are handled through the vendor. Because installers and licence terms change, use the official download and documentation pages rather than a third-party guide.

```text
Official route: vendor download page, then sign in and apply the licence.
```

This is a procedure description, not a shell command. No command is invented.

### Dependencies

- A supported desktop operating system or a browser for the browser product.
- A vendor account and licence.
- Internet access for transforms that query external data.
- Optional API keys for partner transforms.

### Common setup issues

- An old desktop version. The vendor posts security updates, so update before use.
- A transform that fails because a licence or key is missing.
- A sign-in problem caused by a mismatched account.

Record the product version in the lab notes.

## Basic Usage

The exact menus depend on the product version and edition. The general workflow is stable.

1. Sign in with a research account that is separate from personal accounts.
2. Create a new graph.
3. Add a seed entity for a domain you own.
4. Right-click the entity and choose a transform from the menu.
5. Review returned entities and links.
6. Open the underlying source for each important result.
7. Mark results as unverified until checked.
8. Export the graph and the transform history.

Expected output is a graph with entities and links plus a review record. No captured interface output is included here.

## Commands and Options

Maltego Graph is primarily a graphical tool. There is no single universal command-line syntax across the product family. The table describes controls rather than invented flags.

| Control | Purpose |
|---|---|
| Entity type selector | Choose what the seed represents. |
| Transform menu | Run a data-source operation on an entity. |
| Transform settings | Supply keys or parameters for a transform. |
| Filter and group controls | Organise a large graph. |
| Export | Save the graph for a report. |
| Cases or Evidence tools | Record collection and review steps. |

Use the vendor documentation for the exact names in the installed edition.

## Output Interpretation

### Reading a graph edge

An edge says that a transform reported a relationship. It does not say that the relationship is current, exclusive, or meaningful. Shared hosting is a common reason for shared addresses. Large certificates can cover many unrelated names.

### Verifying an entity

Open the source behind a transform result. Record the source address, the time, and the claim. A graph export without source records is a diagram, not evidence. [[Visual-Source-Verification]] explains the source chain method.

### Confidence

Mark each link as observed, corroborated, or unverified. Observed means the tool returned it. Corroborated means an independent source supports it. Unverified means it has not been checked. Do not colour a link as fact before that check. [[Confidence-Levels]] gives the shared scale.

## Recommended Workflow

1. Write the question and the authorised target list.
2. Create a new graph with a single seed entity.
3. Run a small set of relevant transforms.
4. Record each transform name and data source.
5. Open underlying sources for important results.
6. Stop any branch that leaves authorised scope.
7. Corroborate key links with tools such as `[[DNS-Utilities-OSINT]]` or `[[WHOIS-RDAP-Utilities]]`.
8. Export the graph with a written limitations section.

## Limitations

- The product line is commercial and licensing changes.
- Transforms depend on third-party data coverage and quotas.
- A graph can imply certainty that the evidence does not support.
- Large graphs are hard to audit.
- Some transforms may contact the target or a third party.
- Interface names change between editions and versions.
- Custom transforms need maintenance when APIs change.

## Privacy, Legal and Ethical Notes

Use owned or authorised targets. Do not build graphs about private individuals. Be careful with person entities that appear as a side effect of a domain transform. Delete them from the working graph when they are outside the question.

Partner transforms may send entity values to external providers. Check the transform description and terms. Keep research accounts separate. Protect graph exports that may contain personal data. [[Tool-Limits-and-API-Costs]] explains cost control. [[Legal-and-Ethical-Boundaries]] explains the ethical frame.

## Common Mistakes

- Treating a graph edge as proof of ownership.
- Running broad transform chains until the graph leaves scope.
- Exporting a graph without transform history.
- Ignoring licences and quotas for partner transforms.
- Using a personal account for research.
- Confusing the commercial product with a free utility.

## Product Context and Editions

Maltego is a commercial product family from Maltego Technologies. The documentation index lists graph products for browser and desktop, plus admin, cases, evidence, monitor, search, data, and Hunchly. A reader may encounter guides that refer to older desktop versions. Use the current knowledge base for menu names and licensing details.

The commercial nature of the product shapes the workflow. Some transforms come from data partners and require a licence or key. The results can be powerful, but the operator must know which data source produced each entity. A graph without transform history is difficult to audit.

## Worked Graph Exercise

Objective: map public assets of a domain you own.

1. Confirm ownership and write the question in the lab notes.
2. Create a new graph and add one Domain entity for the owned domain.
3. Run a small transform that returns DNS names.
4. Run a second transform on one returned DNS name.
5. For each new entity, record the transform name and the time.
6. Open the underlying source for two entities and record the addresses.
7. Mark unverified entities clearly in the graph or the notes.
8. Export the graph with a short limitations paragraph.

Expected output is a small graph and a source table. No captured interface output is included here. Dynamic graphical results cannot be reproduced safely in text. Do not add person entities or branches outside the owned domain.

## Reading a Graph as Evidence

A graph communicates relationships quickly. That speed is also a risk. A dense cluster can look authoritative even when every edge comes from one weak source. Ask four questions of any graph. Which seed created the branch? Which transform produced each edge? What is the underlying source? Was the source read at the time of the graph?

Write answers in a table beside the graph. A link with no source record stays unverified. A link with one source stays a lead. A link with two independent sources can support an assessment. [[Confidence-Levels]] gives the shared scale. [[Visual-Source-Verification]] explains how to keep the source chain.

## Scope Control in Transform Chains

A transform chain can grow until the graph includes unrelated organisations. Stop when an entity leaves the owned domain or authorised scope. Do not delete the branch silently. Record that it appeared and that it was excluded. This shows the reviewer that scope was enforced rather than ignored.

Some transforms may query services outside the vendor. Check the transform description. Do not use a transform that collects personal data about private individuals. [[Legal-and-Ethical-Boundaries]] explains the ethical frame.

## Self-Check Questions

1. Which product and edition did you use?
2. What was the seed entity?
3. Which transforms ran and in what order?
4. How did you record transform history?
5. Which edges were unverified?
6. Where did you stop the chain and why?
7. How did you export the graph and its limitations?


## Additional Notes and Practice

A graph is a presentation format. It should be accompanied by a table. The table lists each entity, its type, the transform that produced it, the source address, the observation time, and the verification status. The graph helps a reader see relationships. The table lets a reader audit them. One without the other is incomplete.

Licensing can affect a learning path. A transform that appears in a demonstration may not be available in the free edition or may need a partner account. Record which edition was used. If a transform is unavailable, write that as a limitation rather than substituting an unrelated source silently. [[Tool-Limits-and-API-Costs]] explains cost decisions.

Entity types carry meaning. A Domain entity and a DNSName entity may appear similar in a graph but represent different claims. A domain is a registrable name. A DNS name is a name that may resolve. An address is a network location. Keep the type visible in the table so a reader does not treat all nodes as equivalent.

Practice task: create a graph from one owned Domain entity. Run two transforms and record their names. Export the graph and write a table with five rows. Mark at least one entity as unverified and explain why. [[Visual-Source-Verification]] gives the source record method.


## Closing Practice Notes

A Maltego graph is a presentation of collected claims. It should always be paired with a table that names the transform and the source for each entity. A graph without that table asks the reader to trust the picture. [[Visual-Source-Verification]] explains the source record format.

Editions and licences change. Write which product and version were used. A transform available in one edition may not exist in another. If a transform cannot run, record that as a coverage gap. [[Tool-Limits-and-API-Costs]] explains cost decisions. Use a research account, not a personal one.

Scope discipline is the hardest habit. A transform chain can add entities outside the owned domain. Record the branch and stop it. Do not delete the evidence that it appeared. [[Legal-and-Ethical-Boundaries]] explains why person entities must not become targets.

| Graph element | Meaning |
|---|---|
| Seed entity | Authorised starting point |
| Transform | Data-source operation |
| Edge | Claim from a provider |
| Verification status | Whether the source was opened |

Practice task: build a graph from one owned Domain entity, run two transforms, and write a five-row table. Mark at least one entity unverified and explain why.


A final reminder about exports: a graph file can contain entities that were never verified. Add a limitations paragraph to the export itself, not only to the surrounding email or report. A reviewer may open the graph months later without the original conversation. [[Limitations-Reporting]] in `10-Reporting-and-Operational-Security/` of the wider vault gives the format; use path text for that module.


## Key Takeaways

1. Maltego is a commercial visual investigation platform.
2. Entities and links come from named transforms.
3. Transform results are leads until the underlying source is opened.
4. Start with one seed entity and bound the transform chain.
5. Export the graph with source records and limitations.

## References

- [Maltego Knowledge Base](https://docs.maltego.com/) — Maltego Technologies. Accessed 2026-11-27.
- [Maltego Knowledge Base — product guides](https://docs.maltego.com/) — Maltego Technologies. Accessed 2026-11-27.
- [SpiderFoot project](https://github.com/smicallef/spiderfoot) — project maintainers. Accessed 2026-11-27.
- [RFC 1035 — Domain names](https://www.rfc-editor.org/rfc/rfc1035) — IETF. Accessed 2026-11-27.
- [RFC 7484 — RDAP](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [Certificate Transparency](https://certificate.transparency.dev/) — CT project. Accessed 2026-11-27.
