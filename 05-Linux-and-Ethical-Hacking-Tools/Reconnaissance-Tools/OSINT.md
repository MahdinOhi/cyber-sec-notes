---
title: Open-Source Intelligence OSINT
aliases:
  - OSINT
  - Open Source Intelligence
tags:
  - reconnaissance
  - osint
  - intelligence
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Open-Source Intelligence (OSINT)

> [!info]+ Key idea
>
> OSINT is intelligence produced from information that is publicly available. In reconnaissance it turns scattered public records into structured knowledge about an organization, its assets, and its people, without direct probing of the target.

> [!warning]+ Authorized use only
>
> Work only with lab-owned domains, synthetic identities, and public data you are permitted to process. Do not collect, store, or publish personal data about real individuals, and do not use OSINT findings to justify scanning systems outside a written scope.

## Introduction

Open-source intelligence, usually shortened to OSINT, is the discipline of turning publicly available information into useful knowledge. The word "source" here means a source that is open to the public, not a source that is free of restrictions. A public web page, a registration record, a job advertisement, or a conference talk can all be OSINT material.

In cybersecurity, OSINT is most visible in the early stages of an assessment. Before any scan is run, a tester can learn an organisation's domain names, subdomains, technologies, email conventions, and public documentation. This reduces the search space for later active work and helps keep that work inside the agreed scope. Defenders use the same material to understand what an attacker can see about them, which is the basis of external attack surface management.

The field is older than the internet, but the web made it dramatically more productive. What once required libraries and telephone calls can now be done with a browser and a few commands. That abundance creates a new skill: knowing which sources are reliable and how to weigh conflicting information.

## What OSINT Is and Is Not

OSINT is not simply searching the web. Searching is an activity; intelligence is the product of collecting, evaluating, and correlating information to answer a specific question. A list of email addresses is data. A reasoned conclusion that an organisation uses a particular naming convention and probably exposes a staging subdomain is intelligence.

It is also not the same as espionage or hacking. OSINT uses no unauthorised access and no special privilege. It stays within the boundary of what is publicly available. When a technique crosses into unauthorised access, such as guessing a password on a private login page, it is no longer OSINT.

A useful distinction is between three levels of material:

- Primary sources, such as an organisation's own website, its DNS records, or an official registry response.
- Secondary sources, such as a news article that quotes an organisation's statement.
- Tertiary sources, such as a blog post that summarises another article.

Primary sources are preferred because they can be checked directly. Each step away from the original increases the chance of error.

## History and Development

OSINT has military and intelligence roots. Analysis of publicly available media and broadcasts was a formal discipline long before the web. The internet expanded both the volume of material and the number of people who could collect it.

In the security community, OSINT became prominent through tools that automated collection. theHarvester gathered email addresses and hostnames from search engines and public sources. Maltego visualised relationships between domains, people, and documents. Amass specialised in external asset discovery. Certificate Transparency logs, introduced for a different purpose, became one of the most reliable sources of hostname data.

The modern trend is toward continuous monitoring. Instead of a one-time collection exercise, organisations run pipelines that watch for new certificates, changed DNS records, and leaked documents. This shift is described in [[Public-Asset-Discovery]] and [[Reconnaissance-Automation]].

## The OSINT Process

A professional OSINT workflow is deliberately structured. The structure prevents aimless browsing and makes the result reproducible.

```mermaid
flowchart TD
    A["Define the question"] --> B["Identify candidate sources"]
    B --> C["Collect and preserve evidence"]
    C --> D["Assess reliability"]
    D --> E["Correlate across sources"]
    E --> F["Produce an assessment"]
    F --> G["Record gaps and next steps"]
```

The process begins with a question, not a tool. "What subdomains does this lab domain expose?" is a question that can be answered. "Find everything about the company" cannot. Collection preserves the original evidence, because a summary written days later cannot be checked. Reliability assessment asks who produced the material and when. Correlation combines independent sources. The final assessment states conclusions and, just as importantly, what remains unknown.

## Core OSINT Sources for Reconnaissance

Different questions call for different sources. The most useful categories in technical reconnaissance are listed below.

- Domain registration data, which reveals registrars, dates, and name servers. See [[WHOIS-Fundamentals-Method]].
- DNS data, which reveals hostnames, address mappings, and mail infrastructure. See [[DNS-Enumeration-Linux]].
- Certificate Transparency logs, which reveal hostnames that were issued certificates. See [[Certificate-Transparency]].
- Search engines and web archives, which reveal documents and pages that may no longer be linked.
- Public code repositories, which can contain configuration files with internal hostnames or endpoints.
- Job postings and professional profiles, which often describe the technologies an organisation uses.
- Public network registries, which map organisations to address ranges and autonomous systems. See [[ASN-Discovery]] and [[IP-Range-Discovery]].

> [!note]+ People and privacy
>
> Information about individuals deserves particular care. Even when a detail is public, combining it with other details can create a profile that the person did not expect. In a learning context, use synthetic personas and lab-owned domains so that no real person is profiled.

## Reliability and Confidence

Not all sources are equal. A confident assessment records how each conclusion was reached. A simple confidence scale works well:

- High confidence: confirmed by two or more independent primary sources, or by direct observation in a lab.
- Medium confidence: supported by one primary source or by multiple secondary sources that agree.
- Low confidence: a single secondary source, or sources that conflict.

When sources disagree, do not silently choose one. Record both and mark the item for verification. This habit is especially important in reconnaissance because a wrong hostname or address can send an active scan to an out-of-scope system.

## Practical: Collecting OSINT with Linux Tools

Linux provides a small set of utilities that cover much of technical OSINT. The following sequence uses only lab-owned data and public lookups that are safe for a learning exercise.

```bash
# Create a dedicated evidence directory with a timestamp
STAMP=$(date -u +%Y%m%dT%H%M%SZ)
mkdir -p ~/recon-lab/osint/$STAMP

# Read registration data for a domain you own
whois lab.example.test > ~/recon-lab/osint/$STAMP/whois.txt

# Read DNS records for the same domain
dig +noall +answer lab.example.test > ~/recon-lab/osint/$STAMP/dns.txt

# Query a certificate log API for hostnames
curl -s 'https://crt.sh/?q=lab.example.test&output=json' \
  > ~/recon-lab/osint/$STAMP/certificates.json

# Save the exact URLs used, for later verification
printf '%s\n' 'whois lab.example.test' \
  'dig +noall +answer lab.example.test' \
  'https://crt.sh/?q=lab.example.test&output=json' \
  > ~/recon-lab/osint/$STAMP/sources.txt

ls -l ~/recon-lab/osint/$STAMP
```

Each command writes to a file rather than relying on terminal scrollback. The sources file records where each item came from. This is the single most important practical habit in OSINT: evidence that is not preserved cannot be cited.

Expected output is a WHOIS text record, a DNS answer section, and a JSON document containing certificate entries. If the domain is synthetic and not registered, the WHOIS output will say so; that is still valid evidence and should be preserved.

## Correlating Results with Python

The next step is to combine sources into a single inventory. The script below reads the saved certificate JSON and DNS text, extracts names, and writes a deduplicated list with a source label for each entry.

```python
import json
import re
from datetime import datetime, timezone
from pathlib import Path

stamp = datetime.now(timezone.utc).strftime("%Y%m%dT%H%M%SZ")
base = Path.home() / "recon-lab" / "osint" / stamp
if not base.exists():
    candidates = sorted((Path.home() / "recon-lab" / "osint").glob("*"))
    base = candidates[-1]

findings = []

cert_path = base / "certificates.json"
try:
    records = json.loads(cert_path.read_text())
    for record in records:
        for line in record.get("name_value", "").splitlines():
            name = line.strip().lstrip("*.")
            if name:
                findings.append((name, "certificate-log"))
except (OSError, ValueError) as exc:
    print(f"Skipping certificate source: {exc}")

dns_path = base / "dns.txt"
try:
    for line in dns_path.read_text().splitlines():
        if line.strip() and not line.startswith(";"):
            findings.append((line.strip(), "dns"))
except OSError as exc:
    print(f"Skipping DNS source: {exc}")

unique = sorted(set(findings))
out = base / "inventory.txt"
out.write_text("\n".join(f"{name}\t{source}" for name, source in unique) + "\n")
print(f"Wrote {len(unique)} findings to {out}")
```

The code uses only standard-library modules. `json` reads the API response, `re` is available for more complex parsing if needed, and `pathlib` handles paths. Each finding is stored as a pair of hostname and source, so the inventory retains provenance. The `try` blocks handle missing or malformed files, which is common when a collection step fails.

The expected result is a tab-separated file in which each line names a host and the source that produced it. Duplicates from different sources are kept as separate lines, which makes agreement visible.

## Legal and Ethical Boundaries

OSINT is lawful in many contexts, but boundaries still exist. Collecting personal data can trigger privacy obligations. Impersonating a person to obtain information moves the activity out of the open-source category. Using OSINT to plan an attack against a system without authorization is unlawful regardless of how the information was gathered.

A professional practitioner follows a few rules: work within a defined question and scope, prefer primary sources, minimise personal data, preserve evidence, and state uncertainty openly. In a learning lab, using lab-owned domains and synthetic people removes most of these risks while still teaching the method.

> [!warning]+ Do not weaponise findings
>
> A discovered email address or hostname is not permission to test the associated account or service. Keep OSINT separate from active testing, and only move to the latter when the scope explicitly allows it.

## Working With Search and Archive Sources

Search engines are useful precisely because they index material that an organisation did not intend to be part of an attack surface. A support forum post may mention an internal tool name. A presentation may include a screenshot with a visible hostname. A cached page may preserve a document that has since been removed. The challenge is not finding material but separating relevant details from noise.

When using search results, record the exact query string and the retrieval time. Search indexes change, and a result that is present today may disappear tomorrow. If a finding matters, fetch the page and store a local copy together with its URL. Web archive services can recover earlier versions of pages, which is helpful when a site has been redesigned.

Public code repositories deserve special attention in technical reconnaissance. Configuration files, deployment scripts, and example environment files often contain hostnames, API endpoints, or naming conventions. In a lab exercise, create a small synthetic repository with dummy values so that the practice does not involve real credentials or leaked data. Never use discovered real credentials, and treat any apparent secret as out of scope unless the engagement explicitly permits it.

## Common Errors

A common mistake is collecting material without a question in mind. The result is a large folder of files and no conclusions. Define the question first, then collect only what can answer it.

A second mistake is treating a single source as authoritative. WHOIS registrant details can be masked, job postings can be outdated, and certificate log entries can include hostnames that were never deployed. Corroborate important findings with a second independent source.

A third mistake is losing provenance. A hostname copied into a note with no URL or timestamp cannot be verified later. Preserve the raw evidence, the source, and the time of collection for every item that will appear in a report.

A fourth is scope drift. OSINT often reveals interesting systems that are outside the agreed boundary. Record them as observations but do not act on them. This is one of the most common ways an authorized exercise becomes an unauthorized one.

## Operational Limitations

Public sources are incomplete and uneven. A small organisation may have little publicly indexed material, while a large one may have so much that noise becomes the main problem. Search engines personalise results and change their indexes, which makes reproducibility difficult. Services change their APIs and rate limits, so automation built on them needs maintenance.

Another limitation is that OSINT cannot confirm the current state of a system. A hostname in a certificate log may point to an address that no longer exists. A job posting describing a technology may be years old. Only active reconnaissance can confirm what is running now, and even that is a snapshot.

## Detection and Defence

Organisations can reduce their OSINT exposure. They can avoid publishing internal hostnames in documentation, remove unnecessary personal details from public pages, monitor certificate transparency logs for unexpected certificates, and track their external asset inventory so that forgotten systems are found before an attacker finds them. These measures are explored in [[Attack-Surface-Discovery]] and [[Technology-Fingerprinting]].

From a detection perspective, an adversary's OSINT activity is largely invisible because it uses ordinary public services. The main observable signal is usually the later active phase. This is why external monitoring focuses on changes in public records rather than on detecting the lookups themselves.

## Tools and Their Roles

Linux does not require a single all-purpose OSINT tool. A small collection of utilities covers most needs, and each has a clear role. `whois` reads registration data. `dig` and `host` query DNS. `curl` retrieves web pages and JSON APIs. `python3` parses and correlates results. `grep`, `sort`, and `uniq` handle quick text filtering. Dedicated tools such as theHarvester and Amass automate broader collection and are introduced later in the domain.

The advantage of using basic utilities first is transparency. Every command shows exactly which source was contacted, which makes it easier to stay within scope and to explain the evidence later. A large automated tool is more productive but hides its internal queries, so it should be used only after the underlying sources are understood.

## Advanced Practice

At an advanced level, OSINT is a pipeline with provenance, scheduling, and change detection. Each run stores raw evidence, and a comparison step reports differences from the previous run. New subdomains, changed name servers, or newly issued certificates become alerts. Results are scored by confidence so that low-quality sources do not dominate.

Correlation across sources is the core skill. A hostname from a certificate log, an address from DNS, and an autonomous system from a registry become a single asset record when the identifiers match. When they conflict, the discrepancy is itself a finding worth investigating. The automation patterns are covered in [[Reconnaissance-Automation]] and [[Reconnaissance-Reporting]].

## Knowledge Check

- Why is a primary source preferred over a tertiary one?
- What three fields should an OSINT inventory record for each finding?
- Explain why OSINT cannot confirm that a host is currently running.
- Give one defensive measure that reduces OSINT exposure.

## References

- [MITRE ATT&CK: Reconnaissance Tactic](https://attack.mitre.org/tactics/TA0043/) — MITRE, current. Accessed 2026-11-25.
- [NIST Special Publication 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-25.
- [RFC 6962: Certificate Transparency](https://www.rfc-editor.org/rfc/rfc6962) — IETF, 2013. Accessed 2026-11-25.
- [theHarvester Project Repository](https://github.com/laramies/theHarvester) — laramies, current. Accessed 2026-11-25.
- [OWASP Amass Project](https://github.com/owasp-amass/amass) — OWASP, current. Accessed 2026-11-25.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [RFC 1035: Domain Names, Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-25.
