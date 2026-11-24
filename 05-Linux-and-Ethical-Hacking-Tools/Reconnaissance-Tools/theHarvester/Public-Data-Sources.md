---
title: Public Data Sources in theHarvester
aliases:
  - theHarvester Certificate and API Sources
  - OSINT Data Sources
tags:
  - linux
  - ethical-hacking
  - reconnaissance
  - theharvester
  - osint
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Public Data Sources in theHarvester

> [!info]+ Key idea
>
> Beyond search engines, theHarvester draws on structured public repositories such as certificate transparency logs, DNS databases, threat-intelligence feeds, code-hosting search, and registration data, each with different coverage, authentication needs, and reliability.

## Why look beyond search engines

Search engines are broad but shallow and fragile. They index what crawlers happen to see and can change access rules without notice. Structured public repositories are narrower but often deeper and more stable. A certificate transparency log records every certificate issued by participating authorities. A DNS database records names observed in real resolver traffic. A registration database records who operates a network. These sources produce findings that search engines rarely surface, and they are central to theHarvester's value.

This note surveys the non-search source families, explains what each can and cannot reveal, and describes how to select and interpret them. The search-engine family is covered in [[Search-Engine-Sources]], and API credential setup in [[API-Configuration]].

## Certificate transparency logs

Certificate transparency, often shortened to CT, is a system that records TLS certificate issuances in public, append-only logs. Its purpose is to make mis-issuance detectable. For reconnaissance, the side effect is valuable: each log entry contains the names a certificate covers. Querying CT logs for an authorized domain can reveal many subdomains, including development and staging hosts that never appear in search results.

theHarvester includes modules that query CT data, historically through public search services such as crt.sh and certificate-transparency APIs. Availability of specific modules changes between versions, so confirm the current names with help. CT data is usually accessible without credentials, which makes it a reliable starting point.

The limits matter. A CT entry proves a certificate was issued at some time; it does not prove the host is currently live. Certificates can be issued for names that were never deployed. Coverage depends on participating certificate authorities and on the log search service being reachable. Treat CT findings as strong leads, then validate with DNS.

## DNS-oriented repositories

Some modules query DNS databases and services that aggregate DNS records or passive DNS observations. These can reveal subdomains, address mappings, and historical records. They are distinct from live DNS resolution: the query goes to a third-party database, so it is passive with respect to the target. theHarvester's DNS integration, including live resolution options, is described in [[DNS-Integration]].

A DNS repository can show names that no longer resolve, which is useful for understanding an organization's history and for spotting assets that should be cleaned up. It can also show address mappings that help correlate infrastructure. Because the data is historical, always confirm current status before drawing conclusions.

## Threat-intelligence and security platforms

Several theHarvester modules connect to security-oriented platforms that publish information about domains, such as reputation feeds, outage reports, or intelligence portals. These sources can reveal subdomains and infrastructure observed during security research. Some require an API key and a free account; others provide limited open access.

The information from such platforms is useful but biased toward what the platform's sensors observed. Absence of a finding means nothing about existence. When a source requires a key, obtain it through legitimate registration and accept the provider's terms. The configuration process is in [[API-Configuration]].

## Code-hosting and developer sources

Public code repositories and paste sites sometimes contain configuration files, scripts, and documentation that mention internal hostnames and addresses. Modules that search these services can find assets that were accidentally exposed by developers. This is a legitimate exposure-discovery use case, provided the search is limited to the authorized domain and the results are handled responsibly.

Code-hosting APIs commonly require authentication and impose rate limits. Findings from this family often include sensitive-looking strings; handle them with care, do not reproduce secrets in reports, and follow your organization's incident process if you discover genuinely exposed credentials. That is a defensive finding, not an invitation to use them.

## Registration and organizational sources

Registration data, delivered through WHOIS or the newer RDAP protocol, supplies information about domain registrations, name servers, IP networks, and autonomous systems. theHarvester can consume some registration-oriented sources through its plugins. This data helps connect a hostname to an organization and a network to a registrant. The Whois path in this domain explains these protocols in depth, starting with [[WHOIS-Fundamentals]] and [[RDAP]].

Modern registration data is heavily redacted for privacy, so much of what older tutorials show is no longer available. Do not attempt to bypass redaction. Use the fields that are legitimately published.

## Selecting sources for a run

Source selection is a trade-off among coverage, speed, credentials, and politeness. A good starting point for a learning exercise is a small set of key-free sources: one certificate source plus one or two DNS or intelligence sources. Once that works and you understand the output, add sources for which you can legitimately obtain keys.

Use the source-selection flag to name specific modules rather than always running `all`. Named selection makes results reproducible and helps you attribute a surprising finding to a particular provider. If you run `all`, record which sources actually responded, because a module requiring a missing key will be skipped silently in some versions.

A representative command selecting a couple of sources, with names that must be confirmed against your version's help, is:

```bash
theHarvester -d lab.example -l 100 -b crtsh,otx -f /tmp/harvest-public
```

Purpose: collect from two named public sources for an authorized lab domain. Syntax: `-d` sets the domain, `-l` caps results, `-b` selects sources by name, and `-f` sets the output base. Required privileges: none. Expected output: findings grouped by category on screen and a report file. Common errors: an unrecognized source name, a source that needs a key, or a provider that is temporarily unavailable. Security implications: queries go to the named providers. Verification: check the help listing for exact source names before running, and compare findings with another source. The source names here are illustrative; confirm them for your release.

## What these sources cannot tell you

No public source can confirm that a service is reachable on a particular port. None can verify that an email-style address is an active, monitored account. None can see assets that generate no public record and have no DNS presence. Sources can disagree, and a disagreement is a prompt for manual validation rather than an error to smooth over. Historical data can be years old. Coverage is shaped by what each provider observes, which is never the whole internet.

Keep this epistemic humility in your reports. Write "the certificate transparency log contains a certificate for this name" rather than "this host is live." Write "a public source lists this email-style string" rather than "this is a verified employee account." Precision here distinguishes professional recon from guesswork.

## Security, privacy, and legal considerations

Each query goes to a third party and may be logged with your API key or address. Respect terms of service and rate limits. Some sources hold personal data; collecting it requires a lawful purpose and proportionate handling, especially under data-protection law. Restrict collection to the authorized domain and avoid exploring unrelated names that appear in results.

When a source reveals an exposed secret in public configuration, the right response is to report it through the proper channel, not to use it. Never incorporate leaked credentials into your testing, and never reproduce real secrets in notes or reports.

## Performance and reliability

Structured sources vary widely in speed. CT log searches are usually quick; API-backed platforms may be slower or rate-limited. Asynchronous execution hides some latency, but a provider under heavy load can still delay a run or produce errors. Set modest limits, monitor verbose output, and disable unreliable sources for routine runs. Cache results where supported so repeated runs do not re-query identical data. Note in your documentation which sources were active, because coverage changes when a provider goes offline.

## Troubleshooting public sources

If a source returns nothing, check that its name is valid in your version, that any required key is configured, and that the provider is reachable. A provider that changed its response format may need a tool update. A rate-limited source may recover after a pause. Compare with another source to distinguish a provider problem from a domain with little public presence. See [[Troubleshooting-Harvester]] for a full diagnostic sequence.

## Summary

Public data sources extend theHarvester beyond search engines with structured, high-value repositories: certificate logs reveal issued names, DNS databases reveal current and historic mappings, intelligence platforms and code-hosting search reveal observed infrastructure, and registration data connects assets to organizations. Each has distinct coverage and limits, and none proves that a finding is live or that an address is verified. Select sources deliberately, configure keys legitimately, respect provider terms, and record which sources contributed to each result.

## Worked example: cross-checking a source mix

A useful exercise is to compare what different public sources say about the same authorized domain and to learn from the disagreements. Choose three families you can use without credentials: a certificate source, a DNS-oriented source, and a security-platform source if one is available in your version. Run each in isolation and save separate reports.

```bash
theHarvester -d lab.example -l 100 -b <certificate-source> -f /tmp/cert-only.json
theHarvester -d lab.example -l 100 -b <dns-source> -f /tmp/dns-only.json
```

Purpose: isolate two sources so their contributions can be compared. Replace the placeholders with valid source names from `theHarvester -h`. Expected output: two reports. Common errors: an unknown source name, a source requiring a key, or a provider that is temporarily unavailable. Verification: confirm each report parses and has a host category.

Now compute the overlap. A short Python script using set operations makes this easy:

```python
import json
from pathlib import Path

def hosts(path):
    with Path(path).open(encoding="utf-8") as handle:
        report = json.load(handle)
    return set(report.get("hosts", []))

a = hosts("/tmp/cert-only.json")
b = hosts("/tmp/dns-only.json")

print("Only in certificate data:", *sorted(a - b), sep="\n  ")
print("Only in DNS data:", *sorted(b - a), sep="\n  ")
print("In both:", *sorted(a & b), sep="\n  ")
```

Purpose: show unique and shared hostnames between two sources. Prerequisites: Python 3.11 or newer and two JSON reports. Expected output: three lists. Common errors: a different category name in the schema, or an empty set because the source failed. Verification: check a few names manually. Security note: use only authorized data and avoid printing personal-style strings.

Interpret the three lists. Names in both sources are the strongest leads. Names only in certificate data may be recently issued or never deployed. Names only in DNS data may predate certificate usage or come from historic observations. Neither list is wrong; they answer different questions. Record the comparison in your notes so a reader understands why you treated findings differently.

This exercise also reveals source health. If one report is empty while the other is rich, check whether the empty source needs a key or has been removed from your version. A silent failure is easy to miss in a combined `all` run.

## When to add credentialed sources

Add an API-backed source when you have a specific question it answers and a legitimate way to obtain access. For example, a threat-intelligence platform may reveal infrastructure observed during research that certificate logs do not show. Before adding it, read the provider's terms, understand its rate limits, and register a dedicated account if permitted. Test it in isolation, compare its unique contribution, and keep it only if the added coverage justifies the credential and quota cost. A large set of configured keys that silently fail is worse than a small verified set.

## Common mistakes and misconceptions

One misconception is that all public sources see the same internet. Each observes a different slice: issuance, publication, DNS traffic, or scanning. Disagreement is expected and informative.

Another mistake is treating a historic observation as current. DNS databases and security platforms may hold old records. Always attach a timestamp and validate when the question is about present state.

A third mistake is over-collecting personal-style data from security platforms. Keep the focus on assets and infrastructure, and handle any contact strings with care.

## Knowledge check

1. What does a certificate transparency source reveal? Answer: names for which certificates were issued, not proof of live hosts.
2. Why compare sources in isolation? Answer: to attribute findings and detect silent failures.
3. What does agreement between two independent sources suggest? Answer: stronger evidence, though still not proof of a live service.
4. Why might a DNS database show a name a certificate source does not? Answer: the name may predate certificate use or come from historic observations.
5. What should you do with a source that needs an unavailable key? Answer: note the coverage gap and leave it disabled.

## Key terms

Certificate transparency log: a public append-only record of issued TLS certificates.
Subject alternative name: the field in a certificate that lists all names the certificate covers.
Passive DNS: a database of DNS observations gathered from many vantage points.
Threat-intelligence platform: a service that publishes security observations about internet resources.
Application programming interface: a defined interface a provider offers for automated queries.
Code-hosting search: searching public repositories for configuration and documentation text.
Registration data: administrative records about domains and network resources.
Coverage bias: the distortion that arises because each source observes a different slice.
Endpoint: the specific URL a client queries for a service.
Access policy: the rules governing who may retrieve data from a provider.

## Study notes

Public sources are not interchangeable views of one database. Each observes a different phenomenon: certificate issuance, web publication, DNS resolution, security scanning, or code committed by developers. That is why comparing sources is so informative and why a single source can never be complete. Select sources for the question you have, verify each one works, and record the set you used. Coverage is a claim in your report, and a claim must be supported.

## Quick reference: source selection by question

| Question | Most useful source family | Key caveat |
|---|---|---|
| Which names have certificates? | Certificate transparency | Issuance is not current deployment |
| Which names were observed in DNS traffic? | DNS database | Observations may be historic |
| Which infrastructure was seen by scanners? | Security platform | Coverage depends on sensors |
| Which hostnames appear in documentation? | Code-hosting or search source | May be examples or stale |
| Who operates a network? | Registration data | Often redacted or generic |
| Which names were published on web pages? | Search engine | Index changes and access rules |

Choosing a source to answer a specific question is more effective than enabling everything. It also makes your report clearer, because you can say which family produced each category of finding. When a source needs an API key, weigh its unique contribution against the credential and quota cost. When a source fails, record the gap rather than quietly proceeding with reduced coverage.

## References

- [theHarvester Documentation](https://theharvester.readthedocs.io/en/latest/) — theHarvester contributors, current. Accessed 2026-11-25.
- [theHarvester Source Repository](https://github.com/laramies/theHarvester) — theHarvester contributors, version 4.11.1, 2026-06-03. Accessed 2026-11-25.
- [Certificate Transparency](https://certificate.transparency.dev/) — Certificate Transparency community, current. Accessed 2026-11-25.
- [RFC 9162: Certificate Transparency Version 2.0](https://www.rfc-editor.org/rfc/rfc9162) — IETF, December 2021. Accessed 2026-11-25.
- [MITRE ATT&CK: Search Open Technical Databases (T1596)](https://attack.mitre.org/techniques/T1596/) — MITRE, current. Accessed 2026-11-25.
- [General Data Protection Regulation (Regulation 2016/679)](https://eur-lex.europa.eu/eli/reg/2016/679/oj) — European Union, 2016. Accessed 2026-11-25.
