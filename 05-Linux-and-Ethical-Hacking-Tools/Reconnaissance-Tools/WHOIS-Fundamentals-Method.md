---
title: WHOIS Fundamentals and Method
aliases:
  - WHOIS Fundamentals
  - WHOIS and RDAP Method
tags:
  - reconnaissance
  - whois
  - rdap
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# WHOIS Fundamentals and Method

> [!info]+ Key idea
>
> WHOIS and its modern replacement RDAP expose registration data for domain names and IP ranges. In reconnaissance they establish who is responsible for an asset, when it was created, and which name servers or routing contacts are associated with it.

> [!warning]+ Authorized use only
>
> Query only domains and address ranges you own or are permitted to research. Examples use the synthetic name `lab.example.test` and the private range `192.168.56.0/24`. Do not collect or publish personal registrant data about real individuals.

## Introduction

When a domain or IP range is registered, the registry records a set of facts: who registered it, through which registrar, when, and for how long. WHOIS is the protocol developed to expose those facts. RDAP is the newer, structured replacement that delivers the same categories of information over HTTPS in JSON form.

For reconnaissance, registration data answers questions that DNS cannot. DNS tells you where a name points; WHOIS tells you who registered it and when. That distinction matters when deciding whether an asset belongs to the target organisation or to a provider, and when tracking changes over time.

The protocol is simple, but its output is easy to misread. Registration records can be masked by privacy services, fields differ between registries, and some values are intentionally inaccurate. A careful practitioner treats WHOIS as one source among several and records the exact query and retrieval time.

## History and Standardisation

WHOIS dates back to the early days of the internet, when the Network Information Center maintained a single directory of users and systems. The protocol was eventually formalised in RFC 3912, which describes a simple text exchange over TCP port 43. A client sends a domain name or address and receives a plain-text response.

The text format was never strictly standardised. Different registries produce different field names and layouts, which makes automatic parsing unreliable. Privacy concerns also changed the data: registrars began offering services that replace personal contact details with generic values.

RDAP was developed to address these problems. Defined in a series of RFCs beginning with RFC 7480, it provides a consistent JSON structure, uses HTTPS, and supports authenticated access where required. Regional internet registries now offer RDAP endpoints alongside WHOIS, and the long-term direction is toward RDAP as the primary interface.

## What Registration Data Contains

A typical record contains several categories of fields. Not every registry publishes every field.

- Registrar name and identifier.
- Creation date, last update date, and expiry date.
- Status codes such as client transfer prohibited or server delete prohibited.
- Name servers for a domain.
- Registrant, administrative, and technical contacts, where privacy rules permit.
- For IP ranges, the network prefix, the allocating registry, and contact information.

The dates are often the most useful fields. A recently created domain may indicate a new deployment. A domain with an approaching expiry date is an operational risk for its owner. A recent update can indicate a change of ownership or a configuration change.

> [!note]+ Privacy masking
>
> Many registrant details are replaced by a privacy service. A generic organisation name in the registrant field is not evidence of a false registration; it is the expected result of a privacy option. Never treat a masked value as a real identity.

## The WHOIS Protocol in Practice

The classic `whois` client connects to the appropriate server and sends a query. Most distributions include it, though some require a separate package installation.

```bash
# Check whether the client is installed
command -v whois || sudo apt install whois

# Query a synthetic domain name
whois lab.example.test

# Query an IP address to find the allocating registry
whois 192.168.56.10

# Limit output to the most useful fields
whois lab.example.test | grep -Ei 'registrar|creation|updated|expir|name server|status'
```

The first line checks for the command and installs it from the official repository if missing. The domain query contacts the registry that handles the name's top-level domain. The address query contacts the regional registry responsible for the range; private addresses such as `192.168.56.10` are reserved and will usually return a note explaining that they are not registered publicly.

Expected output for a synthetic `.test` name is a response stating that no match was found. That is a correct and useful observation. To practise with real-looking records in a lab, create a local WHOIS-like data file and parse it, or use a domain you own within an authorized exercise.

## Querying RDAP

RDAP returns JSON, which is easier to parse reliably. The endpoint depends on the registry or registrar. Many registries provide a bootstrap file that maps top-level domains to RDAP servers.

```bash
# Query an RDAP endpoint for a domain, using a placeholder lab URL
curl -s 'https://rdap.example.test/domain/lab.example.test' \
  | python3 -m json.tool

# Query RDAP for an IP address
curl -s 'https://rdap.example.test/ip/192.168.56.10' \
  | python3 -m json.tool

# Show only the event dates from a saved response
curl -s 'https://rdap.example.test/domain/lab.example.test' \
  | python3 -c 'import json,sys; d=json.load(sys.stdin); [print(e["eventAction"], e["eventDate"]) for e in d.get("events", [])]'
```

The `python3 -m json.tool` command pretty-prints JSON, making it readable. The third command extracts the `events` array, which holds registration and expiry dates. Placeholder URLs are shown because the correct endpoint depends on the registry; substitute the endpoint documented by the registry you are permitted to query.

> [!note]+ Endpoint verification
>
> RDAP endpoints change as registries update their services. Use the IANA bootstrap registry or the registry's own documentation to find the current endpoint before building automation. The URLs above are illustrative placeholders, not live services.

## The Enumeration Workflow

A methodical approach avoids the most common errors. The steps are simple but each one adds reliability.

```mermaid
flowchart TD
    A["Seed name or address"] --> B["Identify correct registry"]
    B --> C["Query WHOIS or RDAP"]
    C --> D["Save raw response with timestamp"]
    D --> E["Extract dates, registrar, name servers"]
    E --> F["Compare with DNS observations"]
    F --> G["Record confidence and gaps"]
```

Identifying the correct registry matters because a query sent to the wrong server returns little or nothing. Saving the raw response preserves evidence in case the record changes. Comparing with DNS reveals disagreements, such as name servers that differ between the registration record and the zone.

## Parsing Registration Data with Python

RDAP is structured, so a parser is straightforward. The script below reads a saved RDAP response and extracts key fields.

```python
import json
from pathlib import Path

path = Path.home() / "recon-lab" / "outputs" / "rdap.json"
try:
    data = json.loads(path.read_text())
except (OSError, ValueError) as exc:
    raise SystemExit(f"Cannot read RDAP response: {exc}")

print("Domain:", data.get("ldhName", "not present"))

for event in data.get("events", []):
    print("Event:", event.get("eventAction"), event.get("eventDate"))

for nameserver in data.get("nameservers", []):
    print("Name server:", nameserver.get("ldhName"))

for entity in data.get("entities", []):
    print("Entity:", entity.get("handle", "not present"))
```

The code uses `json` and `pathlib` from the standard library. `ldhName` is the RDAP field for a domain name in letters, digits, and hyphens form. `events` holds dated actions such as registration and expiration. `nameservers` and `entities` list infrastructure and responsible parties. The `try` block handles a missing or malformed file, which is common when a collection step fails.

Expected output is a short listing of the domain, its dated events, its name servers, and any entity handles. If the file contains an error response rather than a registration record, the parser will still run but the interesting fields will be absent.

## Parsing WHOIS Text

WHOIS output has no standard format, so a parser must be written for a specific registry. The example handles only common field names and documents that limitation in a comment.

```python
import re
from pathlib import Path

path = Path.home() / "recon-lab" / "outputs" / "whois.txt"
wanted = ("registrar", "creation date", "updated date", "expiry date", "name server")

# Shortcut: matches only common English WHOIS field names, extend per registry
pattern = re.compile(r"^\s*([^:]+):\s*(.+)$", re.IGNORECASE)

for line in path.read_text().splitlines():
    match = pattern.match(line)
    if not match:
        continue
    key = match.group(1).strip().lower()
    if any(word in key for word in wanted):
        print(f"{key}: {match.group(2).strip()}")
```

The regular expression captures a field name and a value separated by a colon. The `wanted` tuple filters for the fields that matter in reconnaissance. Because registries use different labels, the comment marks this as a shortcut with a clear limit. For reliable work, prefer RDAP.

## Interpreting Status Codes

Registration records include status codes that describe restrictions on a domain. The most common are client transfer prohibited and server transfer prohibited, which make unauthorised transfers harder. Delete and update prohibitions serve a similar purpose. A domain with several protective codes is more resistant to hijacking than one with none.

The distinction between client and server codes is about who set the restriction. A client code is set by the registrar, often at the registrant's request. A server code is set by the registry itself. Both appear in WHOIS and RDAP records, and both are useful signals when assessing how well an asset is protected.

A domain with no protective codes is not necessarily compromised, but it is easier to transfer if registrar credentials are stolen. A defender can request that the registrar set the appropriate locks. A tester should record the codes as part of the registration evidence rather than treating them as a finding on their own.

## Building a Registration Timeline

A single registration record is a snapshot. Collecting records over time produces a timeline that reveals change. The dates within one record already form a small timeline: creation, last update, and expiry. Combining these with dated DNS and certificate observations gives a richer picture.

```python
from datetime import datetime
from pathlib import Path

base = Path.home() / "recon-lab" / "outputs"
events = []

for path in sorted(base.glob("whois-*.txt")):
    observed = datetime.fromtimestamp(path.stat().st_mtime).date()
    for line in path.read_text().splitlines():
        lowered = line.lower()
        if "updated date" in lowered or "changed date" in lowered:
            events.append((observed, line.strip()))

for observed, line in events:
    print(f"Observed {observed}: {line}")
```

The script uses `datetime` and `pathlib` from the standard library. It reads dated WHOIS files, takes the file modification time as the observation date, and extracts update lines. Expected output is a list of observations showing when a record changed. In a lab with synthetic data the files may all contain the same values, which is itself a useful baseline.

The practical value appears when a change occurs. A name server that changes at the same time as a registration update may indicate a migration. A registrar change close to an expiry date may indicate a routine renewal or an unauthorised transfer. Correlate with other sources before drawing a conclusion.

## Security and Legal Analysis

Registration data is a public source, but it can contain personal information. A practitioner should collect only the fields needed for the assessment and avoid copying contact details into notes unless the engagement requires them. Data protection rules may apply to the storage and use of personal data even when the source is public.

From a defensive viewpoint, organisations can reduce exposure by using privacy services where appropriate, keeping registration contact details current, and monitoring for unauthorised changes. A transfer of a domain to another registrar without internal approval is a serious incident. Status codes such as client transfer prohibited are deliberately set to make such changes harder.

From an attacker's viewpoint, registration data helps decide whether an asset is in scope. A domain registered directly to the organisation is a strong signal. A domain registered to a hosting provider may be shared infrastructure and should be treated carefully.

## Operational Limitations

WHOIS data can be stale or incomplete. Some registries update records only when a registrar submits a change, and privacy masking removes useful fields. RDAP improves consistency but depends on the registry implementing it. Historical data is not provided by either protocol; a separate archive is needed to see earlier values.

Another limitation is that registration data says nothing about the current technical state. A registered domain may have no DNS records, and an address range may be allocated but unused. Registration is a claim of responsibility, not evidence of a running service.

## Choosing Between WHOIS and RDAP

Use WHOIS when a registry does not offer RDAP or when a quick human-readable response is enough. Use RDAP when the result will be parsed, when consistent field names matter, or when authenticated access is needed. RDAP is the better choice for automation because its JSON structure does not change between registries in the way that text layouts do.

A practical approach is to try RDAP first and fall back to WHOIS if the endpoint is unavailable. Record which protocol produced each observation, because the two sources may disagree if one is cached or if a registry implements them differently. A disagreement is worth noting in the evidence rather than silently resolving it.

## Common Errors

One error is treating the registrant organisation as proof of ownership of every address the name resolves to. Hosting providers and content delivery networks break that assumption. Record the hostname as in scope but flag third-party infrastructure.

A second is assuming that a missing WHOIS record means the domain does not exist. Reserved suffixes and newly registered names may not appear in the registry queried. Verify the correct registry and try RDAP.

A third is using the expiry date alone to judge risk. An organisation may deliberately renew for many years, and an approaching expiry does not mean the domain will be lost. Combine it with other observations.

## Advanced Considerations

At scale, registration data is collected on a schedule and compared with previous results. Changes in name servers, status codes, or registrant handles become alerts. Because domain hijacking is a real threat, a change in delegation is particularly important. The automation patterns are covered in [[Reconnaissance-Automation]].

Correlation with other sources is the other advanced step. A registration record, a certificate log entry, and a DNS zone can be joined into a single asset record. When they disagree, the disagreement is a finding worth investigating rather than an error to discard.

## Summary of the Method

Start with the correct registry, query RDAP where possible, save the raw response, extract dates and name servers, and compare those name servers with DNS. Record the protocol used and the retrieval time. Treat masked contacts as expected and personal data as something to minimise. Use registration data to establish responsibility and age, not to prove that a service is running.

## Knowledge Check

- What problem does RDAP solve compared with WHOIS?
- Which registration fields are most useful for establishing the age of an asset?
- Why is a masked registrant name not evidence of a false registration?
- What is the risk of relying on a WHOIS text parser across different registries?

## References

- [RFC 3912: WHOIS Protocol Specification](https://www.rfc-editor.org/rfc/rfc3912) — IETF, 2004. Accessed 2026-11-25.
- [RFC 7480: HTTP Usage in the Registration Data Access Protocol](https://www.rfc-editor.org/rfc/rfc7480) — IETF, 2015. Accessed 2026-11-25.
- [RFC 7481: Security Services for RDAP](https://www.rfc-editor.org/rfc/rfc7481) — IETF, 2015. Accessed 2026-11-25.
- [ICANN Registration Data Lookup](https://lookup.icann.org/) — ICANN, current. Accessed 2026-11-25.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Gather Victim Domain Information T1589](https://attack.mitre.org/techniques/T1589/) — MITRE, current. Accessed 2026-11-25.
- [whois Manual](https://linux.die.net/man/1/whois) — Linux man-pages, current. Accessed 2026-11-25.
