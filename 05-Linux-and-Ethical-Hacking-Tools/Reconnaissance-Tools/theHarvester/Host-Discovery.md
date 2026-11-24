---
title: Host Discovery with theHarvester
aliases:
  - theHarvester Hostnames
  - Subdomain Discovery theHarvester
tags:
  - linux
  - ethical-hacking
  - reconnaissance
  - theharvester
  - dns
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Host Discovery with theHarvester

> [!info]+ Key idea
>
> theHarvester discovers hostnames and subdomains by extracting them from public source results and, where configured, by resolving them through DNS, producing a candidate inventory that must be scoped, deduplicated, and validated before it can be treated as a confirmed external asset.

## The role of host discovery

Host discovery is the part of reconnaissance that answers "what names exist for this organization?" It is the bridge between passive collection and active assessment. The names you find become the input for DNS validation, Amass graph building, and eventually port and service scanning in Module 3.

theHarvester approaches host discovery from the public-data side. Rather than guessing names against DNS as a primary strategy, it harvests names that sources have already published: certificate entries, search results, DNS databases, and security platforms. The result is a broad candidate set that often includes names no wordlist would guess. Amass, by contrast, combines public evidence with brute force and permutation; the two tools are complementary and their outputs should be compared.

## Where hostnames come from

Certificate transparency logs are a major source. A certificate for `www.example.com` that also covers `dev.example.com` reveals both names in one record. This makes certificate data one of the highest-yield inputs for subdomain discovery, and it is usually available without credentials.

Search-engine results contribute hostnames mentioned in indexed pages. A support article might reference `vpn.example.com`; a public error page might reveal an internal-looking name. These references are informal and can be stale, but they often expose assets that structured sources miss.

DNS repositories and passive DNS databases provide names observed in resolver traffic, including historic records. Security platforms contribute names they have seen during scanning and research. Code repositories may reveal hostnames in configuration examples.

Each source has a different bias. Certificates reflect issuance, search reflects publication, DNS databases reflect observation, and security platforms reflect scanning. Combining them increases the chance that at least one source has seen a given asset.

```mermaid
flowchart TD
    CT["Certificate logs"] --> AGG["Hostname candidates"]
    SE["Search results"] --> AGG
    DNSDB["DNS databases"] --> AGG
    SEC["Security platforms"] --> AGG
    AGG --> SCOPE["Scope and dedupe"]
    SCOPE --> VAL["Optional DNS validation"]
    VAL --> OUT["Confirmed and candidate hosts"]
```

The diagram shows multiple sources feeding a shared candidate set, followed by scope filtering and optional validation. Notice that scope filtering precedes validation, so an out-of-scope name is never confirmed by contacting its infrastructure.

## Extraction and normalization

Hostname extraction scans source text for labels that look like DNS names related to the target domain. The tool then normalizes them: lowercasing, removing a trailing dot where present, and stripping obvious punctuation. The aggregator removes exact duplicates and merges findings from multiple sources.

Normalization matters because DNS names are case-insensitive and can be written with a trailing dot. Without canonicalization, the same host could appear several times. Once merged, a name that appears in multiple sources is a stronger lead than one appearing once, though still not proof of availability.

## Live resolution versus published evidence

By default, theHarvester reports names as published evidence. If you enable DNS resolution options where your version supports them, it can also query DNS to see which names currently resolve. That changes the nature of the finding from "a source published this name" to "this name resolved when queried." The latter is stronger, but it is also active: the query touches DNS infrastructure and may be logged.

Distinguish these two kinds of findings in your notes. A published-but-unresolved name might be decommissioned, or it might be hidden behind split-horizon DNS and only exist internally. A resolved name is current in external DNS at that moment but still says nothing about whether a service is listening on a port.

> [!note+] Resolution is not a service scan
>
> A DNS answer provides an address. It does not prove that a web server, mail server, or any other service is reachable there. Port and service discovery belongs to Nmap in Module 3. Keep the phases separate so your evidence is clear.

## Running host discovery

A broad collection against an authorized domain is:

```bash
theHarvester -d lab.example -l 200 -b all -f /tmp/harvest-hosts
```

Purpose: collect hostnames from all configured sources for a lab domain. Syntax: `-d` domain, `-l` limit, `-b all` sources, `-f` output base. Required privileges: none. Expected output: a report with a hosts or domains section. Common errors: sources skipped due to missing keys, or noisy results from look-alike domains. Security implications: queries go to third parties, and any enabled resolution is active. Verification: compare a few names with `dig` and with your own zone records.

To select specific sources, use `-b` with valid source names confirmed from `theHarvester -h`. Named runs are easier to reproduce and attribute. If your version exposes a resolve option, enable it only after confirming active testing authorization and choose a resolver you trust, as described in [[DNS-Integration]].

## Interpreting host findings

Group findings by evidence strength. Names reported by a recent certificate and confirmed by DNS are strong. Names reported by one search snippet are weak. Names that resemble the domain but belong to another registrable domain are out of scope and must be excluded.

Look for patterns that justify deeper investigation. A cluster of environment names such as `dev`, `stage`, and `qa` suggests a naming convention and may warrant a careful, authorized permutation pass with Amass. A hostname pointing to an external cloud provider reveals hosting relationships. A name that appears in many sources but no longer resolves may be a candidate for cleanup if you own it.

Watch for false positives from shared certificates. A certificate covering both `example.com` and `partner.example.net` will cause the partner name to appear in results. Unless the partner domain is in your written scope, discard it. Discovering it does not authorize testing it.

## Limits of host discovery

theHarvester cannot find hosts that no source has published. A private service with no certificate, no indexed mention, and no DNS database observation is invisible. It cannot find hosts that exist only on internal networks. It cannot guarantee that a published name is current. It cannot enumerate all subdomains of a large zone, because public sources are incomplete by nature.

Wildcard DNS affects interpretation here too. If a zone resolves arbitrary names, a resolution-based check can produce apparent confirmations that are artifacts. Validate with a random-name query before trusting a large set of resolved hosts.

The tool also does not build the rich relationship graph that Amass provides. It tells you that a host was observed, but not how that host relates to networks, autonomous systems, and organizations. Use Amass for that layer; see [[Asset-Relationships]].

## Security, privacy, and authorization

Collecting hostnames is low-risk when queries go to third parties, but any live resolution is active and must be authorized. Keep source selection and resolution settings explicit so you know whether a run was passive or active. Respect provider terms and rate limits. If a discovered hostname is out of scope, exclude it and do not probe it.

Personal data is less central here than in email discovery, but documentation and code sources can still surface names of individuals. Keep the focus on infrastructure and avoid building profiles.

## Detection and defensive value

A defender can run host discovery against owned domains to find shadow IT: services deployed without going through normal inventory processes. If the tool reveals a hostname nobody recognizes, that is a prompt to investigate. If it reveals old names that still have certificates, that is a prompt to decommission them.

Defenders can also monitor certificate transparency logs for their own domains. When a certificate is issued for a hostname the organization did not request, that may indicate a mis-issuance or an unauthorized deployment. This monitoring is a direct counter to the technique theHarvester uses.

## Performance and troubleshooting

Host discovery time scales with source count and result limit. Start moderate and expand. If a source returns nothing, check whether it exists in your version, needs a key, or is blocked. If results include many look-alike domains, tighten your own review process; the tool does not know your scope. If resolution produces thousands of names, suspect a wildcard zone. See [[Troubleshooting-Harvester]] and [[Limitations-Harvester]] for more.

## Summary

Host discovery in theHarvester extracts hostnames and subdomains from public sources and optionally validates them through DNS. It excels at finding names that were published but never guessed, and it complements Amass's brute-force and graph approach. Every finding is a lead with a source and a timestamp, not a confirmed live service. Filter by scope, canonicalize duplicates, distinguish published from resolved evidence, and feed the confirmed set into later phases only within authorization.

## Worked example: reconciling two host lists

A realistic exercise is to compare hostnames from theHarvester with those from Amass, because the two tools sample different sources. Run a broad collection against your authorized domain and save JSON:

```bash
theHarvester -d lab.example -l 200 -b all -f /tmp/harvest-hosts.json
```

Then run an Amass enumeration as described in [[Amass-Overview]] and save its JSON. Load both into Python and compare sets of names:

```python
import json
from pathlib import Path

def harvest_hosts(path):
    with Path(path).open(encoding="utf-8") as handle:
        report = json.load(handle)
    return {h.rstrip(".").lower() for h in report.get("hosts", [])}

def amass_names(path):
    with Path(path).open(encoding="utf-8") as handle:
        records = json.load(handle)
    return {r["name"].rstrip(".").lower() for r in records if r.get("name")}

h = harvest_hosts("/tmp/harvest-hosts.json")
a = amass_names("/tmp/amass.json")

print("Only in theHarvester:", *sorted(h - a), sep="\n  ")
print("Only in Amass:", *sorted(a - h), sep="\n  ")
print("In both:", *sorted(h & a), sep="\n  ")
```

Purpose: compare hostname sets from two recon tools. Prerequisites: Python 3.11 or newer and two JSON exports. The helpers normalize case and trailing dots before comparing. Expected output: three lists. Common errors: a different schema in either tool, or an empty report from a failed source. Verification: spot-check a few names with `dig`. Security note: use only authorized data.

Interpret the result. Names found by both tools are the most credible. Names only in theHarvester often came from search results or certificate data that Amass's source set did not include. Names only in Amass often came from brute force or permutation, which theHarvester does not emphasize. Both unique lists deserve investigation, but with different expectations: the first may be historic publication, the second may be a guessed name that happens to resolve.

This comparison is a practical argument for using multiple tools. It also shows why you should record the tool and source for every finding, because a list without provenance cannot support this kind of analysis.

## Classification framework for host findings

Adopt a simple three-level framework. A confirmed host is published by at least one source and resolves in external DNS at the time of checking, with the resolver and timestamp recorded. A historic host is published but does not currently resolve. A lead is a single-source observation that has not been corroborated or validated.

Use these labels in your notes and report. They prevent the common error of treating every line in the output as equivalent. They also make change tracking meaningful: a lead that becomes confirmed is a real event, while a confirmed host that becomes historic may indicate decommissioning.

## Common mistakes and misconceptions

One mistake is assuming that a hostname found in search results is a subdomain of the authorized root. Look-alike domains and shared certificates produce names that merely mention the target. Filter strictly.

Another misconception is that resolution proves service availability. It proves a DNS answer existed. Port and service discovery is a separate phase with its own tools and authorization requirements.

A third mistake is running resolution without checking for wildcards first. A wildcard zone can turn a short finding list into hundreds of false confirmations.

## Knowledge check

1. What source families contribute hostnames? Answer: certificates, search results, DNS databases, security platforms, and code repositories.
2. How do theHarvester and Amass differ in emphasis? Answer: theHarvester harvests published names; Amass adds brute force, permutation, and graph relationships.
3. What does a DNS answer prove? Answer: that a name mapped to an address in external DNS at that time.
4. What is a historic host finding? Answer: a published name that no longer resolves.
5. Why compare two tools? Answer: their source sets differ, so agreement raises confidence and unique results point to blind spots.

## Key terms

Hostname: a human-readable name for a host within a DNS zone.
Subdomain: a name beneath a registrable domain, such as dev.example.com.
Certificate transparency: a public log of issued TLS certificates.
Passive DNS: historical DNS observations collected from many networks.
Canonicalization: normalizing a name to a standard form before comparison.
NXDOMAIN: a DNS response indicating that a name does not exist.
Scope: the boundary of domains an assessment is authorized to cover.
False positive: a result that looks like a finding but is an artifact.
Confidence level: a label such as confirmed, historic, or lead that describes evidence strength.
Corroboration: agreement between independent sources about the same finding.

## Study notes

Host discovery is the point where public evidence becomes an asset inventory. The skill is not collecting the most names; it is classifying them honestly. A name confirmed by DNS and a name mentioned once in an old snippet are different kinds of finding and should never share a single undifferentiated list. Compare your results with another tool where possible, because each samples a different slice of the public record, and record the source for every name you keep.

## Quick reference: host finding workflow

1. Collect hostnames from the selected public sources and save a structured report.
2. Normalize names by lowercasing and removing trailing dots so comparisons are meaningful.
3. Check that each name is actually beneath an authorized root domain.
4. Discard names at look-alike domains or those introduced by shared certificates.
5. Mark each name with its evidence: which sources reported it and how recent they are.
6. Check for wildcard DNS before trusting any resolution-based confirmation.
7. If authorized, resolve names and record the resolver and timestamp separately from publication.
8. Assign a confidence label: confirmed, historic, or lead.
9. Compare with a second tool where possible and note any disagreements.
10. Feed only confirmed, in-scope names into later phases of the assessment.

This workflow is deliberately linear because each step depends on the previous one. Filtering before validation keeps you from probing out-of-scope infrastructure. Labelling evidence before comparison keeps you from treating a weak single-source observation as equivalent to a corroborated and resolved name. When a step is skipped, the final report becomes harder to defend, even if the raw data was good.

## References

- [theHarvester Documentation](https://theharvester.readthedocs.io/en/latest/) — theHarvester contributors, current. Accessed 2026-11-25.
- [theHarvester Source Repository](https://github.com/laramies/theHarvester) — theHarvester contributors, version 4.11.1, 2026-06-03. Accessed 2026-11-25.
- [RFC 1035: Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, November 1987. Accessed 2026-11-25.
- [Certificate Transparency](https://certificate.transparency.dev/) — Certificate Transparency community, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Gather Victim Network Information (T1590)](https://attack.mitre.org/techniques/T1590/) — MITRE, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Search Open Technical Databases (T1596)](https://attack.mitre.org/techniques/T1596/) — MITRE, current. Accessed 2026-11-25.
