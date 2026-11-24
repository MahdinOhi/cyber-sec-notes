---
title: Asset Relationships in Amass
aliases:
  - Amass Graph Analysis
  - Amass Asset Graph
tags:
  - linux
  - ethical-hacking
  - reconnaissance
  - amass
  - graph
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Asset Relationships in Amass

> [!info]+ Key idea
>
> Amass stores discoveries as a graph of nodes and relationships rather than a flat list, so the same subdomain can carry multiple pieces of evidence and be linked to IP addresses, networks, autonomous systems, certificates, and organizations, revealing infrastructure connections that a simple name list cannot show.

## From a list to a graph

A flat list of subdomains answers one question: which names exist? It cannot answer questions that involve connections. Do two subdomains share an address? Does a network belong to the same organization as a domain? Which names are tied to a particular certificate? These are relationship questions, and they are exactly what a graph data structure is designed for.

A graph consists of nodes and edges. A node is an entity: a domain, a subdomain, an IP address, an IP network, an autonomous system (AS), a certificate fingerprint, or an organization. An edge is a relationship between two nodes, such as "resolves to," "is a member of," "is signed by," or "is registered to." Amass builds this graph as it collects data, which is why the tool's internal model was introduced in [[Amass-Architecture]].

## The node types

Understanding node types helps you read graph exports and plan queries.

Domain nodes represent root domains and the subdomains discovered beneath them. They are the most familiar type and usually the starting point for analysis.

IP address nodes represent individual IPv4 or IPv6 addresses that names resolve to. They connect the naming layer to the network layer.

Network nodes represent IP prefixes, such as `192.0.2.0/24`, that contain addresses. They come from registration data and from grouping observed addresses.

Autonomous system nodes represent routing domains identified by an AS number. They help identify which network operator controls a block of addresses.

Certificate nodes represent TLS certificates, often identified by a fingerprint. They connect names that appear together on the same certificate.

Entity or organization nodes represent registrants, registrars, or other parties named in registration data. These are the links that can associate infrastructure with an organization.

## The relationships that matter

The value of the graph lies in the edges. The most useful relationship types include the following.

A name resolves to an address. This is the primary edge created during DNS resolution ([[DNS-Resolution-Amass]]) and is the strongest evidence that a name currently exists in DNS.

An address is a member of a network. This comes from registration data and turns individual addresses into blocks.

A network is registered to an entity. This connects infrastructure to an organization through WHOIS or RDAP data, which the Whois path covers in detail.

Two names share a certificate. If a single certificate covers `www.example.com` and `shop.example.com`, the graph links them through the certificate node. This often reveals related services that were never guessed by name.

A name is an alias of another name. CNAME chains create alias edges and reveal dependencies on external hosting.

An address is associated with an autonomous system. This identifies the network operator and helps reason about routing and hosting.

```mermaid
flowchart LR
    SUB["dev.lab.example"] --> IP["192.0.2.10"]
    SUB2["api.lab.example"] --> IP
    IP --> NET["192.0.2.0/24"]
    NET --> AS["AS64500"]
    AS --> ORG["Example Org"]
    SUB --> CERT["Certificate fingerprint"]
    SUB2 --> CERT
```

This fictional diagram within an authorized lab domain shows the power of the model. Two subdomains are connected through a shared IP address and also through a shared certificate. The address leads to a network, an autonomous system, and an organization. A flat list would show only the two names; the graph shows that they are related in several independent ways.

## Evidence and provenance

A key design choice in Amass is that nodes carry evidence. When a data source reports a name, the graph records which source said it and when. If five sources report the same subdomain, that node has five pieces of provenance. This matters for analysis because not all evidence is equal. A recent certificate entry combined with a fresh DNS resolution is strong. A single old archive entry is weak.

Provenance also supports defensibility. In a professional report, you should be able to say where each finding came from. A JSON export that preserves evidence lets you do exactly that. When a client questions a finding, you can point to the source and timestamp rather than to an unexplained tool output.

> [!important]+ Presence is not verification
>
> An edge in the graph means some source asserted a relationship. It does not mean the relationship was independently verified as current, and it certainly does not mean an email address found in registration data is a verified or monitored account. Graph evidence is a statement about observation, not truth about identity or reachability.

## Analyzing relationships in practice

Several analytical questions become easy once the graph exists.

Finding shared infrastructure: select an IP address node and list all names that resolve to it. If an unknown subdomain shares an address with a production service, investigate it.

Finding orphaned assets: look for names whose only evidence is an old certificate and whose DNS no longer resolves. These may be candidates for cleanup.

Finding external dependencies: follow CNAME edges to hostnames outside the authorized domain. This shows where your organization's services are hosted and which third parties are in your supply chain.

Finding scope anomalies: if a network or organization node connects an in-scope name to an out-of-scope domain, note the connection but do not expand testing into the other domain. This is where relationship analysis meets authorization discipline.

Finding clusters: names that share a certificate or an address often belong to the same application family. A cluster of staging-like names can reveal an entire environment that was never formally documented.

## Working with graph exports

Amass can export graph-oriented formats such as GraphML or DOT, in addition to name lists and JSON. A graph export opens in visualization tools where nodes can be colored by type and edges labeled by relationship. This is useful for presentations and for spotting clusters visually.

For programmatic analysis, JSON is usually more convenient. A Python script can load the JSON, build an adjacency structure, and answer questions such as "which subdomains resolve to the same address?" The following illustrative example assumes a JSON export whose exact structure you should confirm against your version's output before use:

```python
import json
from collections import defaultdict

with open("amass-output.json", encoding="utf-8") as handle:
    data = json.load(handle)

by_address = defaultdict(list)
for record in data:
    name = record.get("name")
    for address in record.get("addresses", []):
        by_address[address["ip"]].append(name)

for address, names in by_address.items():
    if len(names) > 1:
        print(address, "is shared by", ", ".join(names))
```

Purpose: group discovered names by shared IP address. Prerequisites: a JSON export from your Amass version and Python 3.11 or newer. The code reads the file, builds a mapping from address to names, and prints addresses shared by more than one name. Expected output: lines showing an address and the names pointing to it. Common errors: a different JSON schema in your version, or an empty file. Verification: compare one printed group with direct DNS queries. Security note: use only data from authorized domains. Because record layouts change between releases, inspect your export first and adapt the field names; this example is illustrative, not a guaranteed schema.

## Detection and defensive applications

Relationship analysis is a defensive tool as well. If you map your own attack surface and see a subdomain sharing infrastructure with an unknown domain, that may indicate a compromised or misconfigured asset. If a certificate covers a hostname nobody claims, investigate who requested it. Graph thinking helps defenders see the same connections an attacker would.

From a detection standpoint, an attacker performing graph analysis does so offline after collecting data, so there is no direct signal to detect. The detectable part is the collection phase, which is why rate control and authorized scope remain important throughout the process.

## Limitations and pitfalls

A graph is only as accurate as the data fed into it. Stale records create edges that no longer reflect reality. A shared certificate may link domains owned by different organizations, so a relationship does not imply common control. Wildcard DNS can create misleading resolution edges. Registration data is often redacted, so organization nodes may be missing or generic.

Graphs can also become overwhelming. A large engagement can produce thousands of nodes and edges, and a visualization that tries to show everything is unreadable. Analyze in slices: start from one domain, expand one hop, and record what you learn. Let the question drive the view rather than admiring the whole picture.

Finally, a relationship is not a vulnerability. Two subdomains sharing an address is an observation, not a finding of weakness. The value comes from what you decide to verify next within authorized scope.

## Performance considerations

Storing and exporting a graph costs more memory and time than a flat list, but Amass is designed to handle this efficiently. Large graphs produce large JSON and GraphML files, so plan disk space. Parsing a large export in Python is usually fine on a lab VM, but loading every record into memory at once can be heavy; for very large files, consider streaming parsers. Start with a small domain to learn the structure before scaling up.

## Automation

Relationship analysis can be automated to produce regular reports. A scheduled job can run enumeration, export JSON, compute changes in shared infrastructure or new organization nodes, and flag differences from the previous run. Because the analysis is offline, it can run without additional network load. The automation patterns in [[Automation-Amass]] cover parsing and scheduling, and those techniques extend naturally to graph queries.

## Summary

The asset graph is what separates Amass from a simple subdomain lister. Nodes represent domains, addresses, networks, autonomous systems, certificates, and organizations; edges represent the relationships between them; evidence records where each fact came from. This lets you find shared infrastructure, external dependencies, orphaned assets, and scope anomalies that a name list hides. The model demands cautious interpretation because relationships reflect observations, not guaranteed current truth, and they never expand your authorization. Use graph exports for visualization and JSON for programmatic analysis, and always let a specific question guide the analysis.

## Worked example: interpreting a small graph

Consider a graph exported from an authorized lab domain. It contains four name nodes, two addresses, one network, one autonomous system, and two certificates. The questions an analyst asks are relationship questions, and the answers illustrate why the graph matters.

First question: which names share infrastructure? Reading the edges shows that `dev.lab.example` and `old.lab.example` both resolve to `192.0.2.10`, while `api.lab.example` resolves to `192.0.2.11`. The two addresses fall inside `192.0.2.0/24`, which is registered to an organization node. The conclusion is that all three names sit in the same small block, but only two share an exact address. That distinction matters: shared address suggests the same host, while shared block suggests the same network operator.

Second question: which evidence is strongest for each name? `dev.lab.example` has a recent certificate event, a DNS resolution, and a search-index observation. `old.lab.example` has only a certificate from several years ago and no current resolution. `api.lab.example` was found by DNS brute force only. The analyst records three confidence levels: confirmed and current, historic, and single-source lead. This classification is not something a name list can express.

Third question: are there out-of-scope connections? A certificate node links `dev.lab.example` to `partner.example.net`. That name must be excluded from testing, but the relationship is worth noting because it may explain shared infrastructure. The graph makes the connection visible without expanding scope.

Fourth question: what changed since last week? A comparison with the previous export shows that `api.lab.example` is new and that `192.0.2.11` appeared for the first time. That is the kind of change a continuous-monitoring program alerts on, and it is derived entirely from comparing graph nodes.

The analyst then writes the report in the language of observation: the graph records a DNS resolution edge from these two names to one address, supported by one source each; a certificate links one name to an out-of-scope domain that was excluded; one node is new since the prior snapshot. No claim is made about live services or ownership.

## A small knowledge-graph query in Python

The following illustrative script answers a concrete relationship question: which addresses are shared by more than one name, and which names are attached to them. Adapt field names to your version's JSON schema.

```python
import json
from collections import defaultdict
from pathlib import Path

with Path("amass-output.json").open(encoding="utf-8") as handle:
    records = json.load(handle)

names_by_ip = defaultdict(set)
for record in records:
    name = record.get("name")
    if not name:
        continue
    for address in record.get("addresses", []):
        names_by_ip[address.get("ip")].add(name)

for ip, names in sorted(names_by_ip.items()):
    if len(names) > 1:
        print(ip)
        for name in sorted(names):
            print("  -", name)
```

Purpose: find addresses referenced by multiple discovered names. Prerequisites: Python 3.11 or newer and a valid JSON export. The script builds a mapping from address to a set of names and prints only addresses with more than one name. Expected output: an address followed by indented names. Common errors: a different field name for addresses, or records nested under a top-level key. Verification: confirm one group with direct DNS queries. Security note: use only authorized data. This is a small example of graph querying; larger analyses benefit from a real graph library.

## Common mistakes and misconceptions

The most common mistake is treating an edge as a verdict. A resolves-to edge records an observation, not a guarantee that the relationship is current. A certificate edge records co-appearance on a certificate, not common ownership. Write reports accordingly.

A second mistake is trying to display the whole graph at once on a large engagement. Thousands of nodes produce an unreadable image and no insight. Slice the graph: choose one domain, expand one hop, answer one question, and record the answer.

A third mistake is forgetting that redaction and provider policy shape the graph. An organization node may be generic or absent because registration data is redacted. Missing data is a limitation of the source, not evidence of a clean asset.

## Knowledge check

1. What are the two basic elements of a graph? Answer: nodes representing entities and edges representing relationships.
2. What does evidence on a node record? Answer: which source reported the fact and when.
3. Why is a shared address a stronger signal than a shared registrar? Answer: it suggests shared hosting at a point in time rather than a common supplier with many customers.
4. What does a certificate edge prove? Answer: that names appeared together on a certificate, not that they are owned by one party.
5. Why should analysis be sliced? Answer: because full graphs are unreadable and analysis should be question-driven.

## References

- [Amass Documentation](https://owasp-amass.github.io/docs/) — OWASP Amass contributors, current. Accessed 2026-11-25.
- [Amass Source Repository](https://github.com/owasp-amass/amass) — OWASP Amass contributors, version 5.1.3, 2026-10-25. Accessed 2026-11-25.
- [RFC 9083: JSON Responses for the Registration Data Access Protocol (RDAP)](https://www.rfc-editor.org/rfc/rfc9083) — IETF, June 2021. Accessed 2026-11-25.
- [GraphML Primer](https://graphml.graphdrawing.org/primer/graphml-primer.html) — GraphML community, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Gather Victim Network Information (T1590)](https://attack.mitre.org/techniques/T1590/) — MITRE, current. Accessed 2026-11-25.
- [Certificate Transparency](https://certificate.transparency.dev/) — Certificate Transparency community, current. Accessed 2026-11-25.
