---
title: Public Asset Discovery
aliases:
  - Public Asset Discovery
  - External Asset Discovery
tags:
  - reconnaissance
  - attack-surface
  - osint
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Public Asset Discovery

> [!info]+ Key idea
>
> Public asset discovery finds the systems an organization exposes to the internet by combining registration data, DNS records, certificate logs, routing information, and direct confirmation. It produces the inventory that all later reconnaissance work depends on.

> [!warning]+ Authorized use only
>
> Work only with domains you own and the private lab range `192.168.56.0/24`. Examples use the synthetic name `lab.example.test`. Never probe a discovered asset outside a written scope.

## Introduction

An organization's public assets are the systems that can be reached from outside its network: websites, mail servers, name servers, APIs, and other services. Public asset discovery is the process of finding all of them. It is different from a port scan, which examines one known host in detail. Discovery answers the earlier question of which hosts exist at all.

The discipline exists because inventories are unreliable. Assets are deployed quickly, forgotten, and left running. A development server may be exposed for a week and never entered into a register. A certificate may be issued for a hostname that nobody documents. An outsider can find these assets by watching public sources, often before the organization notices them.

This note brings together the sources introduced earlier in the domain and explains how to combine them into a single inventory. It connects to [[Attack-Surface-Discovery]], [[Domain-Enumeration]], [[Subdomain-Enumeration]], [[Certificate-Transparency]], and [[ASN-Discovery]].

## What Counts as a Public Asset

A public asset is anything reachable from an untrusted network that is associated with the organization. The category includes several types.

- Hostnames and domains, including registered domains and subdomains.
- Address ranges and autonomous systems announced by the organization.
- Services reachable at those addresses, such as web, mail, and DNS.
- Cloud and third-party services that use the organization's name.
- Public documents and configuration files that reveal internal structure.

The boundary is not always clear. A hostname may resolve to a content delivery network, so the name belongs to the organization but the infrastructure does not. A range may be announced by a provider on behalf of a customer. These cases should be recorded with a scope note rather than resolved by assumption.

> [!important+] Discovery is observation
>
> Finding an asset does not authorize scanning it. Record the finding, its source, and an ownership note. Only probe systems that the written scope includes.

## Why Public Sources Are Enough to Start

Much of an organization's external structure is published deliberately. DNS is a public directory. Certificates are logged publicly. Registration data is available through registries. Search engines index documents. None of these sources requires special access.

An attacker can use the same sources, which is why defenders should use them first. An external asset discovery pipeline run by the organization will find forgotten systems before an adversary does. This is the central argument for treating discovery as a continuous process rather than a one-time exercise.

## Discovery Workflow

The workflow moves from an organization name to a structured inventory. Each step adds candidates and confidence.

```mermaid
flowchart TD
    A["Organization name"] --> B["Registered domains"]
    B --> C["DNS and certificate names"]
    C --> D["Addresses and prefixes"]
    D --> E["Reachability checks in lab"]
    E --> F["Assign owners and scope notes"]
    F --> G["Store dated inventory"]
```

The final storage step matters because change detection depends on having earlier inventories. A new asset is interesting only when compared with a previous snapshot.

## Sources and Their Strengths

Different sources produce different kinds of evidence. The table summarises them.

| Source | Produces | Strength | Limitation |
| --- | --- | --- | --- |
| WHOIS and RDAP | Registered domains and dates | Authoritative for registration | Privacy masking |
| DNS records | Hostnames, aliases, mail servers | Current at query time | Cached answers |
| Certificate logs | Historical and current hostnames | Hard to forge silently | May include unused names |
| Routing registries | Prefixes and autonomous systems | Strong for network ownership | Does not show live hosts |
| Search engines | Documents and mentions | Finds unpublished names | Inconsistent indexing |
| Direct confirmation | Live hosts and services | Authoritative for reachability | Active and visible |

A good inventory combines several sources and records which ones produced each entry. A hostname seen in both a certificate log and DNS is stronger than one seen only once.

## Practical: Building an Inventory in the Lab

The following sequence uses lab-owned data. It gathers names passively and then confirms reachability with a narrow, authorized probe.

```bash
# Prepare a dated output directory
STAMP=$(date -u +%Y%m%dT%H%M%SZ)
OUT=~/recon-lab/outputs/$STAMP
mkdir -p "$OUT"

# Registration and DNS data for a lab-owned synthetic domain
whois lab.example.test > "$OUT/whois.txt"
dig @192.168.56.53 +noall +answer lab.example.test > "$OUT/dns.txt"

# Certificate log query for the same domain
curl -s 'https://crt.sh/?q=lab.example.test&output=json' \
  > "$OUT/certificates.json"

# Confirm only the private lab range
nmap -sn -T3 192.168.56.0/24 -oX "$OUT/hosts.xml"

printf '%s\n' "$OUT" > ~/recon-lab/latest-run.txt
ls -l "$OUT"
```

Each command writes to the dated directory so that the evidence stays together. The zone transfer equivalent here is replaced by querying the lab authoritative server directly at `192.168.56.53`. No public target is contacted.

Expected result in a prepared lab is a small zone, a set of certificate records for a synthetic domain (often empty), and one or two live hosts. A result where every address responds should be checked against the network configuration before it is interpreted.

## Correlating Sources with Python

The next step joins names from different files into one inventory with provenance.

```python
import json
import xml.etree.ElementTree as ET
from pathlib import Path

base = Path.home() / "recon-lab"
run = Path((base / "latest-run.txt").read_text().strip())

findings = {}

# DNS names from the saved answer section
for line in (run / "dns.txt").read_text().splitlines():
    parts = line.split()
    if len(parts) >= 4 and not line.startswith(";"):
        findings.setdefault(parts[0].rstrip(".").lower(), set()).add("dns")

# Certificate names from the saved JSON response
try:
    records = json.loads((run / "certificates.json").read_text())
    for record in records:
        for item in record.get("name_value", "").splitlines():
            name = item.strip().lower().rstrip(".").lstrip("*.")
            if name:
                findings.setdefault(name, set()).add("certificate-log")
except ValueError:
    pass

# Live addresses from the Nmap discovery scan
root = ET.parse(run / "hosts.xml").getroot()
for host in root.findall("host"):
    address = host.findtext("address[@addrtype='ipv4']")
    if address:
        findings.setdefault(address, set()).add("lab-discovery")

rows = [
    f"{name}\t{','.join(sorted(sources))}"
    for name, sources in sorted(findings.items())
]
(run / "assets.tsv").write_text("\n".join(rows) + "\n")
print(f"Wrote {len(rows)} assets to {run / 'assets.tsv'}")
```

The script uses only standard-library modules. `json` reads the certificate response, `ElementTree` reads the Nmap XML, and `pathlib` manages paths. Each asset is stored with the set of sources that mentioned it, which is the provenance needed for a report.

Expected output is a tab-separated file of names or addresses and their sources. In the lab it should contain only entries inside the private range for the discovery source.

## Assigning Ownership and Scope

An inventory entry should carry a scope note. The note answers whether the asset belongs to the organization, is third-party infrastructure, or is uncertain. A hostname that resolves to a cloud provider may still be in scope if the organization operates the service on it. A hostname that resolves to a shared content delivery network is usually out of scope unless explicitly included.

```bash
# Check the path to a resolved lab address before any active step
ip route get 192.168.56.10
```

This simple check prevents a mistaken scan from reaching a network outside the lab. Record the result with the asset.

## Security Analysis

From an attacker's perspective, a comprehensive public inventory identifies every possible entry point. A forgotten subdomain may run older software. A newly issued certificate may reveal a deployment that is not yet monitored.

From a defender's perspective, the same inventory is the basis of external attack surface management. The goal is to know every asset, assign an owner, and decide whether it should be exposed. An asset with no owner is a gap to fix before anything else.

Detection of adversarial discovery is limited because most sources are public. The later active phase is more visible. Monitoring certificate logs for your own domains and watching DNS changes are the most effective defensive measures.

## Legal and Operational Risks

Collecting public data can still raise privacy issues when personal information appears in records. Collect only what is needed for the engagement. Do not probe discovered systems outside the scope. When a discovery reveals a third-party service, record the observation and stop.

Operational risk is concentrated in the confirmation step. A narrow discovery scan on the lab range is safe. A broad scan of discovered addresses may not be. Verify every address against the scope before sending packets.

## Limitations

Public sources are incomplete. Internal-only systems never appear. A hostname with no certificate and no public reference will not be found. A wildcard DNS record can make many candidate names appear to resolve. Results change over time, so an inventory is a snapshot rather than a permanent truth.

## Common Errors

One error is treating a certificate log entry as proof of a live host. Another is assuming that a hostname's registrant owns the infrastructure it resolves to. A third is skipping provenance and later being unable to explain where a finding came from.

## Historical Context

Public asset discovery grew as organizations moved services into cloud providers and began losing track of their own external footprint. The term external attack surface management describes the modern practice of continuous discovery from an outsider's perspective. The techniques are older than the term, but the automation is newer.

## Advanced Considerations

A mature pipeline runs on a schedule, stores each snapshot, and alerts on changes. New hostnames, changed addresses, and newly issued certificates become signals. The comparison pattern is covered in [[Reconnaissance-Automation]] and the output format in [[Reconnaissance-Reporting]].

## Extended Discussion: Reconciling Conflicting Sources

Sources disagree. A certificate may cover a name that no longer resolves. A DNS record may exist without a certificate. A registration record may list name servers that differ from the zone. None of these disagreements should be silently resolved. Keep both values with their sources and mark the entry as unresolved.

Disagreement is often the most interesting finding. A name in a certificate with no DNS answer may be a deployment that was cancelled. A DNS record without a certificate may be an internal-only service or one using a private certificate. Both are worth investigating, but neither is a vulnerability on its own.

## Summary

Public asset discovery combines registration, DNS, certificate, routing, and public-document sources into an inventory with provenance. Confirm reachability only inside the authorized range, assign a scope note to every asset, and keep dated snapshots so that change can be detected.

## Detailed Source Analysis

Each source has a different failure mode, and understanding those failures is the main skill in discovery. Registration data is stable but often masked. DNS is current but can be cached, so a queried resolver may return an answer recorded days earlier. Certificate logs are difficult to forge but include names that were planned and never deployed. Routing data describes reachability at the network level and says nothing about whether a host is running. Search results depend on an index that changes without notice.

Because of these differences, a single source should never be treated as complete. A careful tester records the source and time for each asset and assigns confidence accordingly. An asset confirmed by two independent primary sources deserves high confidence; one mentioned only by a search result deserves low confidence.

## Verification With a Second Source

A practical verification step is to query the same name through a different path. If DNS and certificate logs agree, the name is likely real. If they disagree, keep both observations.

```bash
# Query the lab authoritative server directly
dig @192.168.56.53 +short A www.lab.example.test

# Query the same name through the local resolver
dig +short A www.lab.example.test
```

Agreement increases confidence. A disagreement may indicate a cached answer or a split-horizon configuration. Record which server supplied each answer so that the difference can be explained later.

## Security Analysis for Defenders

An organization can reduce what public discovery reveals. It can avoid publishing internal hostnames in documentation, remove unnecessary DNS records, monitor certificate logs for unexpected entries, and maintain an accurate external inventory. The goal is not secrecy, which is impossible for a public service, but awareness. A defender who knows the external surface can investigate changes quickly.

Monitoring is more effective than attempting to hide. A new certificate for one of your domains is a strong signal that someone has deployed something, legitimately or otherwise. A public asset inventory that is updated continuously turns that signal into an alert.

## Additional Practical Notes

A discovery run should begin with a written scope statement. The statement names the domains and address ranges that may be examined. Every discovered asset is then compared with that statement before any active step. This discipline prevents the most common error in discovery: following an interesting lead outside the authorized boundary.

## Extended Example: A Minimal Daily Snapshot

```bash
# A minimal daily snapshot script for lab use
STAMP=$(date -u +%Y%m%dT%H%M%SZ)
OUT=~/recon-lab/outputs/$STAMP
mkdir -p "$OUT"

dig @192.168.56.53 +noall +answer lab.example.test > "$OUT/dns.txt"
nmap -sn -T3 192.168.56.0/24 -oX "$OUT/hosts.xml"
printf '%s\n' "$OUT" > ~/recon-lab/latest-run.txt
```

Running this on a schedule produces a series of snapshots. A comparison step can then report new or removed hosts. This is the simplest useful version of a continuous discovery pipeline.

## Final Summary

Public asset discovery turns scattered public records into an inventory with sources, confidence, and scope notes. It begins passively, confirms reachability only inside the authorized range, and repeats on a schedule so that change becomes visible. The inventory is the starting point for every later reconnaissance and scanning decision.

## Practical Note on Tools

The techniques in this note use only standard Linux utilities: `dig`, `whois`, `curl`, `nmap`, and Python. Dedicated tools such as Amass automate the same ideas at greater scale, but they hide which sources were queried. Learning with basic utilities first makes provenance visible and makes it easier to stay inside scope. The tool-specific coverage begins in `Reconnaissance-Tools/Amass/` and `Reconnaissance-Tools/theHarvester/`.

## Knowledge Check

- Why is an inventory more useful than a list of hostnames?
- Which source is strongest for historical hostname discovery?
- Why should a finding about a third-party service be recorded but not probed?
- What does a scope note on an asset contain?

## References

- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [RFC 1035: Domain Names, Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-25.
- [RFC 6962: Certificate Transparency](https://www.rfc-editor.org/rfc/rfc6962) — IETF, 2013. Accessed 2026-11-25.
- [OWASP Amass Project](https://github.com/owasp-amass/amass) — OWASP, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Gather Victim Network Information T1590](https://attack.mitre.org/techniques/T1590/) — MITRE, current. Accessed 2026-11-25.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST, current. Accessed 2026-11-25.
- [Python json Documentation](https://docs.python.org/3/library/json.html) — Python Software Foundation, current. Accessed 2026-11-25.
