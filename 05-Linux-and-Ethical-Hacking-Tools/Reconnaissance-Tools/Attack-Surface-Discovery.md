---
title: Attack Surface Discovery
aliases:
  - Attack Surface Discovery
  - External Attack Surface Mapping
tags:
  - reconnaissance
  - attack-surface
  - asset-management
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Attack Surface Discovery

> [!info]+ Key idea
>
> An attack surface is the sum of all points where an unauthorised party could interact with a system. Discovery means finding those points systematically so that an organization can see what it exposes and a tester can work from a complete, authorized inventory.

> [!warning]+ Authorized use only
>
> Map only lab-owned domains and the private range `192.168.56.0/24`. Do not probe discovered systems outside your written scope. A finding is an observation, not permission to test.

## Introduction

Every system has boundaries. A web server exposes a listening port, an application exposes input fields, an organisation exposes public records and email addresses. The collection of all such boundaries is the attack surface. Discovering it is the first step toward reducing it, because a surface that has not been mapped cannot be defended deliberately.

The concept is useful because it shifts attention from individual vulnerabilities to the structure that contains them. A single unpatched service is a problem, but an entire forgotten subdomain running old software is a structural problem. Attack surface discovery finds the forgotten subdomain.

For a learner, the topic is also a practical lesson in scope management. The discovery process produces many findings, some of which will be outside the intended boundary. The discipline of recording them without acting on them is as important as the technical collection itself.

## What Counts as Attack Surface

Attack surface is usually divided into layers. The division helps decide which discovery method applies.

- Network surface: IP ranges, live hosts, open ports, and reachable services.
- Domain surface: registered domains, subdomains, and DNS records.
- Application surface: web applications, APIs, parameters, and authentication endpoints.
- Identity surface: public accounts, email addresses, and naming conventions.
- Data surface: public documents, backups, and configuration files that are inadvertently exposed.
- Supply-chain surface: third-party services, hosting providers, and dependencies that are reachable through the organisation.

Not all of these are visible to an outsider. Internal-only services form part of the real attack surface but may only appear in documentation or public code. This is why discovery combines public records with active confirmation.

> [!tip]+ A useful distinction
>
> The known surface is what the organization documents. The discovered surface is what an outside observer can actually find. The gap between them is where the most interesting findings usually sit.

## History and Modern Practice

The idea of an attack surface became prominent as networks grew too large to track manually. Early practice relied on spreadsheets and periodic audits. As cloud services and dynamic infrastructure became common, inventories went stale almost immediately.

Modern practice uses the term external attack surface management, often shortened to EASM. It describes continuous discovery from an outsider's perspective: find assets, identify exposure, track changes, and alert on risk. The same data that helps a defender also helps an attacker, which is why the discipline emphasises finding your own assets first.

Standards and frameworks reinforce this. NIST guidance on information security testing treats reconnaissance as a formal phase, and MITRE ATT&CK describes discovery from the adversary's viewpoint. Both perspectives are useful because they describe the same activity from opposite sides.

## The Discovery Workflow

A discovery exercise moves from broad identifiers to concrete services. Each step narrows and validates the previous one.

```mermaid
flowchart TD
    A["Organization name"] --> B["Domains and IP ranges"]
    B --> C["DNS and certificate data"]
    C --> D["Hosts and services"]
    D --> E["Technologies and versions"]
    E --> F["Classify exposure"]
    F --> G["Compare with known inventory"]
    G --> H["Report gaps and changes"]
```

The final comparison with a known inventory is what makes the exercise valuable to a defender. An asset that appears in discovery but not in the inventory is a gap. An asset that appears in both but exposes an unexpected service is also a gap.

## Discovery Techniques by Layer

Each layer requires different sources and tools. The following list connects this note to the more detailed notes in the domain.

- Domains and registration: [[Domain-Enumeration]] and [[WHOIS-Fundamentals-Method]].
- Subdomains: [[Subdomain-Enumeration]], [[Certificate-Transparency]], and `Reconnaissance-Tools/Amass/` later in the plan.
- Addressing and routing: [[IP-Range-Discovery]] and [[ASN-Discovery]].
- DNS records: [[DNS-Enumeration-Linux]].
- Live hosts and ports: [[Active-Reconnaissance-Linux]] and `Reconnaissance-Tools/Nmap/`.
- Technologies: [[Technology-Fingerprinting]].
- Public-facing assets: [[Public-Asset-Discovery]].

Discovery is not a straight pipeline. A technology fingerprint on one host may reveal a naming pattern that leads to more subdomains, which in turn reveals more hosts. Expect to loop back.

## Passive and Active Discovery Together

Passive discovery uses public records and produces no target-side logs. Active discovery sends packets and confirms what is actually reachable. Both are needed because each has blind spots.

Passive sources can list a hostname that no longer resolves. Active scans can only find hosts that answer, so they miss systems that are firewalled from the tester's position. Combining the two gives a fuller picture: passive data proposes candidates, and active probing confirms them.

| Question | Best method | Why |
| --- | --- | --- |
| Which domains are registered to the organization? | WHOIS and RDAP | Registration data is authoritative for ownership records |
| Which subdomains exist historically? | Certificate logs and DNS | Certificates are logged and hard to forge silently |
| Which hosts are alive now? | ICMP and TCP probes | Only direct probing gives current state |
| Which services are exposed? | Port scanning | Responses classify open, closed, and filtered ports |
| Which framework is in use? | HTTP headers and page content | Fingerprints are visible in normal responses |

## Practical: Building a Lab Inventory

The following sequence builds a small inventory for a lab-owned domain. All targets are inside the authorized private range.

```bash
# Prepare dated output files
STAMP=$(date -u +%Y%m%dT%H%M%SZ)
OUT=~/recon-lab/outputs/$STAMP
mkdir -p "$OUT"

# Collect registration and DNS data passively
whois lab.example.test > "$OUT/whois.txt"
dig +noall +answer lab.example.test > "$OUT/dns.txt"

# Confirm which lab hosts are alive
nmap -sn -T3 192.168.56.0/24 -oX "$OUT/hosts.xml"

# Check common service ports on the confirmed lab host
nmap -sS -T3 -p 21,22,80,443,3306 192.168.56.10 -oX "$OUT/ports.xml"

# List the collected evidence
ls -l "$OUT"
```

The scope file created earlier should be checked before running these commands. `whois` and `dig` provide the passive layer. `nmap -sn` performs host discovery across the private range, and the final scan probes a small, explicit port list on one confirmed host. Keeping the port list short demonstrates the principle of narrowing the search rather than scanning everything.

Expected result in a prepared lab is a small number of live hosts and a few open ports. If every address in the range responds, verify the network setup before treating the result as real.

## Correlating Findings with Python

The inventory files need to be combined into records that can be compared later. The script below reads the Nmap XML output and writes a simple list of hosts and open ports.

```python
import xml.etree.ElementTree as ET
from pathlib import Path

base = sorted((Path.home() / "recon-lab" / "outputs").glob("*"))[-1]
path = base / "ports.xml"
root = ET.parse(path).getroot()

rows = []
for host in root.findall("host"):
    address = host.findtext("address[@addrtype='ipv4']", "unknown")
    for port in host.findall(".//port"):
        state = port.find("state")
        if state is not None and state.get("state") == "open":
            service = port.find("service")
            name = service.get("name", "unknown") if service is not None else "unknown"
            rows.append((address, port.get("portid"), name))

out = base / "open_ports.txt"
out.write_text("\n".join(f"{a}\t{p}\t{s}" for a, p, s in rows) + "\n")
print(f"Wrote {len(rows)} open ports to {out}")
```

`ElementTree.parse` reads the XML file, `findall("host")` selects each host element, and the nested loop examines each port. Only ports whose state is open are kept. The service name is read from the `service` element when Nmap was able to identify one. The output is tab-separated so that it can be loaded into a spreadsheet or a database later.

## Classifying and Prioritising Exposure

A raw list of discovered assets is not yet useful. The list must be classified so that the most important items receive attention first. A simple and effective scheme assigns each asset two labels: how reachable it is, and how much damage a compromise would cause.

Reachability describes whether the asset can be contacted from an untrusted network. An internet-facing service has high reachability. A host that answers only inside the lab network has low reachability from an outside position but may still be exposed to an insider. Record the position from which the observation was made, because reachability is relative to the observer.

Impact describes what the asset holds or can reach. A public marketing page has low impact. An authentication endpoint, a database port, or a management interface has high impact. Combining the two labels produces a priority: high reachability plus high impact is urgent, while low reachability plus low impact can wait.

This classification is what turns discovery into a decision. It explains why an exposed administrative interface should be fixed before a forgotten but harmless subdomain, even if both were found in the same scan.

> [!important]+ Confidence belongs in the inventory too
>
> An asset found only in a certificate log has lower confidence than one confirmed by a live scan. Keep the confidence label next to the priority so that nobody mistakes a possible asset for a confirmed one.

## Detecting Change Over Time

The value of discovery grows when it is repeated. A single snapshot tells you what exists now. Two snapshots tell you what changed, and change is often the most interesting signal. A new subdomain may mean a new deployment. A newly open port may mean a misconfiguration. A name server change may mean a migration or a takeover.

A practical comparison script reads two dated inventories and reports differences. The example below compares sets of hostnames from two text files.

```python
from pathlib import Path

base = Path.home() / "recon-lab" / "outputs"
snapshots = sorted(p for p in base.glob("*") if p.is_dir())
if len(snapshots) < 2:
    raise SystemExit("Need at least two dated snapshots to compare")

def load_names(directory):
    path = directory / "passive_hosts.txt"
    if not path.exists():
        return set()
    return {line.strip() for line in path.read_text().splitlines() if line.strip()}

old, new = load_names(snapshots[-2]), load_names(snapshots[-1])
print("Added:", ", ".join(sorted(new - old)) or "none")
print("Removed:", ", ".join(sorted(old - new)) or "none")
```

The script reads the two most recent dated directories, loads hostnames from each, and prints additions and removals. It uses only standard-library functions. In a real pipeline the comparison would write a report rather than print to the screen, and each finding would carry its source so that a change can be verified.

## Security Analysis

From an attacker's perspective, a large and poorly tracked surface means many possible entry points. From a defender's perspective, each discovered asset is an opportunity to reduce exposure before it is abused.

The main risks associated with a large surface are:

- Forgotten systems that are never patched because nobody knows they exist.
- Development or staging environments exposed to the internet with weak controls.
- Third-party services that hold data or provide access into the organisation.
- Public documents that reveal internal structure and naming conventions.

Mitigation starts with a maintained inventory. Once an asset is known, the organisation can decide whether it should be exposed, who owns it, and how it will be patched. Monitoring for new assets at the edge closes the gap that appears when someone deploys a service without informing the inventory team.

Detection of adversarial discovery relies on the same behaviours described in [[Active-Reconnaissance-Linux]]: port sequences, unusual flags, and repeated connections. Discovery that uses only public sources is much harder to detect, which is why reducing public exposure is worthwhile.

## Legal and Operational Risks

Discovery often reveals systems that belong to a hosting provider or a third party rather than the organisation under test. Those systems may be inside the same address range but outside the scope. The correct action is to record the finding and stop. Acting on it without authorization can violate computer misuse laws and damage a professional relationship.

Operational risk comes from active confirmation. Probing a fragile service with aggressive timing can disrupt it. Use conservative timing, avoid unnecessary probes, and stop if a target behaves unexpectedly.

## Defensive Remediation

Discovery is only useful if it leads to action. When an asset appears that should not be public, the first decision is whether to remove it or to secure it. Removal is preferable when the service has no legitimate purpose. Securing is appropriate when the service is needed but exposed more widely than intended.

Controls follow the type of exposure. A network service can be restricted with firewall rules so that only expected sources reach it. A web application can be placed behind authentication or a reverse proxy. A public document can be removed or edited to remove internal details. A forgotten subdomain can be retired once its owner confirms it is unused.

The most durable control is an inventory with an owner for every asset. When a new asset appears in discovery and cannot be matched to an owner, that gap is fixed before anything else. This is why the comparison step in the workflow matters as much as the collection step.

## Common Mistakes

One mistake is equating discovery with scanning. Scanning is only one technique, and a scan run without prior passive work often targets the wrong addresses.

A second is failing to distinguish ownership. A hostname may resolve to an address controlled by a content delivery network or a cloud provider. The hostname belongs to the organisation, but the infrastructure does not. Scope documents should state whether such services are included.

A third is treating the first inventory as complete. Discovery is iterative. A new subdomain found in a certificate log can reveal a new address range, which can reveal more hosts. Plan for several passes.

## Advanced Considerations

At enterprise scale, discovery is automated and continuous. Results are stored with timestamps, and a comparison step highlights changes. New certificates, changed DNS records, and newly reachable ports become alerts. The quality of the output depends on provenance and deduplication: the same asset may appear under several names, and merging them incorrectly loses information.

Integration with configuration management and asset databases is the natural next step. A discovered asset that matches a known record can be annotated automatically; one that does not becomes a candidate for investigation. The automation patterns are covered in [[Reconnaissance-Automation]] and the reporting format in [[Reconnaissance-Reporting]].

## Knowledge Check

- What is the difference between the known surface and the discovered surface?
- Why should a discovered out-of-scope asset be recorded but not tested?
- Give one example of a passive source and one of an active technique used in discovery.
- Why is a maintained inventory the most important mitigation?

## References

- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Reconnaissance Tactic](https://attack.mitre.org/tactics/TA0043/) — MITRE, current. Accessed 2026-11-25.
- [NIST SP 800-115: Technical Guide to Information Security Testing](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-25.
- [RFC 1035: Domain Names, Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-25.
- [RFC 6962: Certificate Transparency](https://www.rfc-editor.org/rfc/rfc6962) — IETF, 2013. Accessed 2026-11-25.
- [OWASP Amass Project](https://github.com/owasp-amass/amass) — OWASP, current. Accessed 2026-11-25.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST, current. Accessed 2026-11-25.
