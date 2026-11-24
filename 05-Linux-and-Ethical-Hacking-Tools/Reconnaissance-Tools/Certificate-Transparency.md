---
title: Certificate Transparency
aliases:
  - Certificate Transparency
  - CT Logs
tags:
  - reconnaissance
  - tls
  - certificates
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Certificate Transparency

> [!info]+ Key idea
>
> Certificate Transparency is a system that records every publicly trusted TLS certificate in append-only public logs. Because certificates contain hostnames, those logs are one of the most reliable sources of subdomain discovery in reconnaissance.

> [!warning]+ Authorized use only
>
> Query logs for domains you own or are permitted to research. Examples use the synthetic name `lab.example.test`. Never use a discovered hostname as justification to scan a system outside a written scope.

## Introduction

A TLS certificate binds a name to a public key and is used to secure web traffic. Historically, a certificate authority could issue a certificate for a name without the domain owner's knowledge. A mistake or a compromise could therefore produce a valid certificate for a site the attacker did not control. Certificate Transparency was designed to make such issuance visible.

The system requires certificate authorities to submit every certificate they issue to public, append-only logs. The logs are monitored by anyone who cares to watch them. If a certificate appears for a domain that the owner did not request, the owner can detect it and take action. Browsers also require proof of log submission for many certificates, which gives the system real enforcement power.

For reconnaissance, the side effect is extremely useful. A certificate usually contains one or more hostnames, and the logs are public. Querying them for a domain reveals subdomains that were never linked from a website and may not appear in DNS history. This makes Certificate Transparency one of the highest-value passive sources.

## History and Standards

Certificate Transparency was proposed in 2013 and formalised in RFC 6962. The design uses append-only Merkle trees, which are data structures that make it possible to prove that an entry is included and that the log has not been altered retroactively. A signed tree head commits to the state of the log at a point in time.

Adoption grew as browsers began requiring Signed Certificate Timestamps for publicly trusted certificates. The ecosystem now includes multiple independent logs and a range of monitors and search services. The specification later received updates, and related RFCs describe certificate extensions and audit requirements.

> [!note]+ Standards status
>
> RFC 6962 remains the core specification. Supporting documents describe extensions and operational behaviour. Check the IETF TLS working group and the official Certificate Transparency site for the current state before making claims about requirements in a report.

## How the Logs Work

A log accepts certificate submissions from certificate authorities and from others. It returns a signed receipt called a Signed Certificate Timestamp. The certificate is added to an append-only Merkle tree, and the log periodically publishes a signed tree head.

The Merkle tree is a binary structure in which each leaf is a hash of a certificate entry and each parent is a hash of its children. Changing any leaf changes the root, so a signed root is a compact commitment to the entire log. Inclusion proofs allow an auditor to verify that a specific certificate is in the tree. Consistency proofs allow an auditor to verify that a later tree contains all earlier entries.

Three roles are commonly described:

- Log servers, which accept submissions and maintain the append-only tree.
- Monitors, which watch logs and look for certificates of interest.
- Auditors, which verify that logs behave correctly and that certificates have valid receipts.

For reconnaissance, the tester acts as a monitor. The task is to search a log for a domain and collect the names in the matching certificates.

## What a Certificate Contains

A public TLS certificate includes several fields. The subject common name was historically used for the hostname. Modern certificates use the subject alternative name extension, which can hold many names at once. A single certificate may therefore reveal dozens of subdomains.

Name forms include exact names such as `www.lab.example.test` and wildcard names such as `*.lab.example.test`. A wildcard covers one label level but not deeper names. Certificate entries may also contain names for unrelated services if a certificate is shared across platforms.

Certificates have validity periods. A name in an expired certificate is historical evidence and may no longer be in use. That is still valuable in reconnaissance because forgotten deployments often outlive their certificates.

## Querying Certificate Logs

The most convenient public interface is a search service with an API. The following commands query such a service for a lab-owned synthetic name and process the result. The service is a third party, so the query is passive with respect to the target.

```bash
# Create a dated output directory
STAMP=$(date -u +%Y%m%dT%H%M%SZ)
OUT=~/recon-lab/outputs/$STAMP
mkdir -p "$OUT"

# Query a certificate log search service
curl -s 'https://crt.sh/?q=lab.example.test&output=json' \
  > "$OUT/certificates.json"

# Show the number of returned entries
python3 -c 'import json,sys; print(len(json.load(sys.stdin)),"entries")' \
  < "$OUT/certificates.json"

# List distinct names, one per line
python3 -c 'import json,sys; d=json.load(sys.stdin); [print(x["name_value"]) for x in d]' \
  < "$OUT/certificates.json" | sort -u
```

The JSON output contains one record per certificate entry, with `name_value` holding the names separated by newlines. `sort -u` removes duplicates. For a synthetic domain the result is usually empty, which is a correct observation. To practise with real data, use a domain you own and search for it within an authorized exercise.

> [!note]+ Service behaviour
>
> Public search services change rate limits and response formats. The commands reflect the documented JSON interface at the time of writing. Verify the current API description before relying on these queries in automation.

## Parsing Certificate Data with Python

The next step is to normalise the names and separate wildcards from exact names. The script below uses only the standard library.

```python
import json
from pathlib import Path

base = sorted((Path.home() / "recon-lab" / "outputs").glob("*"))[-1]
path = base / "certificates.json"

try:
    records = json.loads(path.read_text())
except (OSError, ValueError) as exc:
    raise SystemExit(f"Cannot read certificate data: {exc}")

exact = set()
wildcard = set()
for record in records:
    for item in record.get("name_value", "").splitlines():
        name = item.strip().lower().rstrip(".")
        if not name:
            continue
        if name.startswith("*."):
            wildcard.add(name[2:])
        else:
            exact.add(name)

all_names = sorted(exact | wildcard)
(base / "ct-hostnames.txt").write_text("\n".join(all_names) + "\n")
print(f"Exact: {len(exact)}, wildcard bases: {len(wildcard)}")
print(f"Wrote {len(all_names)} names to {base / 'ct-hostnames.txt'}")
```

The code lowercases names because DNS names are case-insensitive, removes trailing dots, and strips wildcard prefixes. Wildcard bases are tracked separately because a wildcard does not prove that a specific host exists; it proves that a certificate covered any single label under the base. The output is a deduplicated list suitable for resolution checks in [[Subdomain-Enumeration]].

Expected output is a count of exact and wildcard names plus a written file. In a lab with no real certificates both counts will be zero. Add deliberately generated entries to a local test log if you need data to parse during an exercise.

## Correlating With DNS

Certificate data is most useful when combined with DNS. A name that appears in a certificate and resolves to an address in the lab range is a strong candidate for further investigation. A name that appears only in a certificate may be historical.

```python
import json
import socket
from pathlib import Path

base = sorted((Path.home() / "recon-lab" / "outputs").glob("*"))[-1]
records = json.loads((base / "certificates.json").read_text())

names = set()
for record in records:
    for item in record.get("name_value", "").splitlines():
        name = item.strip().lower().lstrip("*.")
        if name:
            names.add(name)

for name in sorted(names):
    try:
        address = socket.gethostbyname(name)
        print(f"{name}\t{address}")
    except socket.gaierror:
        print(f"{name}\tno address")
```

The script resolves each discovered name through the operating system's resolver. It uses `socket` from the standard library and sends no packets to the resolved addresses. In the lab, any address outside `192.168.56.0/24` should be treated as out of scope until verified.

## Search Services and APIs

Raw logs are large and not designed for interactive searching. Public search services index log entries and expose query interfaces, which is what most reconnaissance work uses. A typical query takes a domain name and returns every certificate record whose name fields contain a matching value.

Results usually include the issued name list, the issuer, the validity dates, and an identifier for the log entry. Some services also return the full certificate in a encoded form, which can be decoded locally when more detail is needed. Because services differ, store the service name and query string with the results.

Rate limits are a practical concern. A broad query for a common word can return a very large response and consume quota. Search for the exact registered domain rather than a partial string, and page through results when the service supports pagination. Cache responses locally so that repeated analysis does not repeat the network request.

> [!tip]+ Evidence discipline
>
> Save the raw API response before parsing it. A parser written today may need to be corrected tomorrow, and the raw response allows that correction without another query.

## Operational Use Cases

Several recurring situations make certificate data especially valuable. A new deployment often obtains a certificate before it appears in search results or DNS caches. A development environment may be issued a certificate even when it is never linked publicly. A company acquisition may show up as certificates for the acquired brand under a shared issuer.

Defenders use the same data for a different purpose. Monitoring for unexpected certificates is a recognised way to detect mis-issuance and domain abuse. A certificate for a name that does not correspond to any known deployment is a prompt to investigate. The same alert can reveal a forgotten internal service that someone else deployed without following process.

Change detection is the natural extension. A script queries the log service on a schedule, stores each result set, and reports new names. New names are often the earliest public signal of a new external service. This makes certificate monitoring one of the most useful components of an external asset discovery pipeline.

## Integrating Certificate Data With Other Sources

Certificate data is strongest when it is one input among several. DNS confirms whether a name currently resolves. Subdomain enumeration supplies candidates that may not have certificates. Registration data shows who controls the parent domain. Autonomous system data shows where resolved addresses are routed. Together these sources turn a list of names into a picture of the external surface.

A practical integration step is to label each hostname by the sources that mention it. A name found in both a certificate and a DNS zone is more credible than one found in only one. A name found only in an expired certificate should be marked as historical. This labelling belongs in the inventory, not in a separate spreadsheet, so that later analysis cannot lose it.

Disagreements are useful. A certificate that covers a name which does not resolve may indicate a deployment that was cancelled. A DNS record with no certificate may indicate an internal-only service or a service using a private certificate. Both are worth investigating, but neither should be treated as a vulnerability without further evidence.

## Security Analysis

Certificate Transparency is a defensive control first and a reconnaissance source second. It detects mis-issuance, which is valuable because a fraudulently issued certificate can be used to impersonate a site. Organisations can monitor logs for their own names and respond quickly to unexpected entries.

From an attacker's perspective, the logs remove some of the secrecy of subdomain naming. A staging server that was never linked publicly may still appear in a certificate. This is why certificate hygiene matters: every public certificate reveals a name.

Detection of adversarial log queries is not practical because logs are public. The defensive response is to know your own exposed names and to monitor for new ones. That turns a source of attacker information into an early warning system.

## Legal and Operational Risks

Querying public logs is low risk, but the data can reveal names that the organisation considered private. A tester must stay within scope when following up. A wildcard certificate entry does not authorize scanning every possible subdomain.

Another consideration is rate limiting. Large automated queries can burden a public search service. Use modest request rates and cache results locally. In an authorized engagement, record which service was used and when.

## Limitations

Certificate Transparency only covers publicly trusted certificates. Self-signed certificates and certificates issued by private authorities are usually absent. A host with no TLS service will not appear. Names that were never included in a certificate, such as internal-only hosts, are invisible.

Log data can be incomplete or inconsistent across search services. Some services index only a subset of logs, and entries can be delayed. Treat a negative result as absence of evidence rather than evidence of absence.

## Common Errors

A common error is treating a wildcard name as a confirmed host. Another is ignoring validity dates and assuming that every historical name is live. A third is failing to deduplicate names across many certificate records, which inflates the apparent size of the surface.

A fourth is assuming that a certificate name belongs to the organisation named in the subject. Shared certificates and hosting platforms can include many unrelated names. Verify ownership before scoping.

## Advanced Considerations

At scale, log monitoring is continuous. A service watches for new entries matching your domains and alerts on them. The same pipeline can feed an external asset inventory. The automation pattern is covered in [[Reconnaissance-Automation]] and the output format in [[Reconnaissance-Reporting]].

An advanced defensive practice is to publish your own monitoring expectations and to use CAA records to restrict which certificate authorities may issue for your domains. That reduces the chance of mis-issuance in the first place.

## Summary of the Method

Collect certificate records for an owned domain, normalise names by lowercasing and removing wildcards, deduplicate them, and record which source produced each entry. Resolve the names through the lab resolver to separate live assets from historical ones. Store the raw response so that a later parser change does not require a new query. Treat a wildcard entry as a base name rather than a confirmed host.

Because the log is append-only, a name that appeared once remains visible even after a certificate is revoked or expires. That permanence is what makes the source valuable for historical research. It also means that a name removed from a service may continue to appear in results for years, so always combine log data with a fresh DNS lookup before treating a name as live.

## Knowledge Check

- What problem was Certificate Transparency designed to solve?
- Why is a wildcard entry weaker evidence than an exact hostname?
- What does a Merkle tree allow an auditor to prove?
- Why is a log query considered passive reconnaissance?

## References

- [RFC 6962: Certificate Transparency](https://www.rfc-editor.org/rfc/rfc6962) — IETF, 2013. Accessed 2026-11-25.
- [Certificate Transparency Official Site](https://certificate.transparency.dev/) — Certificate Transparency community, current. Accessed 2026-11-25.
- [crt.sh Certificate Search](https://crt.sh/) — crt.sh project, current. Accessed 2026-11-25.
- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate](https://www.rfc-editor.org/rfc/rfc5280) — IETF, 2008. Accessed 2026-11-25.
- [MITRE ATT&CK: Gather Victim Domain Information T1589](https://attack.mitre.org/techniques/T1589/) — MITRE, current. Accessed 2026-11-25.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [Python json Documentation](https://docs.python.org/3/library/json.html) — Python Software Foundation, current. Accessed 2026-11-25.
