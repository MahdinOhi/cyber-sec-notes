---
title: Domain Enumeration
aliases:
  - Domain Enumeration
  - Registered Domain Discovery
tags:
  - reconnaissance
  - dns
  - whois
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Domain Enumeration

> [!info]+ Key idea
>
> Domain enumeration identifies the registered domain names associated with an organization and extracts the facts that make those names useful: registrant, dates, name servers, and the DNS records that define how the domain behaves.

> [!warning]+ Authorized use only
>
> Use lab-owned domains or domains you are explicitly permitted to research. All examples use `lab.example.test` as a synthetic name and the private range `192.168.56.0/24`. Do not collected personal registrant data about real individuals.

## Introduction

A domain name is a human-readable label for a network resource. Domain enumeration is the process of discovering which domain names belong to an organization and gathering the metadata attached to them. It is usually the first concrete step in technical reconnaissance because a domain is a stable starting point: unlike an IP address, it tends to persist even when infrastructure changes.

The output of domain enumeration is not just a list of names. It is a set of relationships. A domain points to name servers, those name servers may belong to a hosting provider, and the registration record may show when the name was created and when it expires. Together these facts show how the organization's external presence is structured.

For a defender, the same exercise reveals what an outsider can learn. A domain registered with weak privacy, a name server on a provider that is about to be retired, or an expiring registration can all become risks. Domain enumeration therefore serves both offensive and defensive work.

## Background: How Domains Work

The Domain Name System is a hierarchical, distributed database. At the top are root servers, which delegate to top-level domain servers, which delegate to the authoritative servers for individual zones. A domain such as `lab.example.test` sits in a zone, and that zone contains resource records describing names and services.

Registration and resolution are separate concerns. A registrar handles registration and stores contact and dates in a registry. An authoritative name server answers DNS queries for the zone. An organization can register a domain with one company and host its DNS with another, which is why enumeration checks both sources.

Two protocols expose registration data. WHOIS is an older text protocol that returns a human-readable record. RDAP is a newer HTTP-based protocol that returns structured JSON. Both are described in [[WHOIS-Fundamentals-Method]].

> [!note]+ Synthetic test domains
>
> The suffix `.test` is reserved for testing and will not resolve on the public internet. In a lab, run a local authoritative DNS server on `192.168.56.53` and point the attack VM at it so that lookups succeed without contacting any public service.

## What to Collect

A thorough enumeration records more than the domain name. The useful fields fall into several groups.

- Registration data: registrar, creation date, update date, expiry date, registrant organisation where available, and status flags such as client transfer prohibited.
- Name server data: the authoritative servers listed in the registration record and any differences from the NS records returned by DNS.
- DNS records: A, AAAA, CNAME, MX, TXT, NS, SOA, and PTR records for the domain and its common names.
- Historical data: earlier registration records or DNS values where a trustworthy archive is available.
- Related names: other domains that share name servers, registrant details, or addressing.

Each field should be stored with the source and the time it was observed. Registration data changes slowly, but DNS records can change in minutes.

## The Enumeration Workflow

The workflow moves from a name to metadata to related names. Each step may reveal inputs for the next.

```mermaid
flowchart TD
    A["Seed organization name"] --> B["Find candidate domains"]
    B --> C["Query WHOIS and RDAP"]
    C --> D["Read authoritative DNS records"]
    D --> E["Identify shared infrastructure"]
    E --> F["Correlate related domains"]
    F --> G["Store with source and timestamp"]
```

Candidate domains come from public sources such as the organisation's own website, search results, or a lab-provided list. Registration data confirms whether a candidate is real and provides the name servers. DNS records describe the services. Shared infrastructure, such as the same name servers or the same registrant organisation, can reveal additional related domains.

## Practical: WHOIS and DNS Queries

The following commands use a synthetic domain name and a lab DNS server. They are safe to run in an isolated environment.

```bash
# Query registration data for the lab domain
whois lab.example.test | tee ~/recon-lab/outputs/domain-whois.txt

# Extract the key fields from the record
grep -Ei 'registrar|creation|updated|expiry|name server' \
  ~/recon-lab/outputs/domain-whois.txt

# Ask the lab authoritative server for the zone's records
dig @192.168.56.53 lab.example.test AXFR +noall +answer

# Query the SOA record, which carries administrative metadata
dig @192.168.56.53 lab.example.test SOA +noall +answer

# Query each record type that commonly matters
for TYPE in A AAAA MX NS TXT; do
  echo "--- $TYPE ---"
  dig @192.168.56.53 +short "$TYPE" lab.example.test
done
```

The `tee` command displays output while writing it to a file, which is useful when you want to see the result and preserve it at the same time. The `AXFR` query requests a full zone transfer and works only against a server you control; a public server will refuse it. The `for` loop queries several record types in one pass, and the `echo` line labels each section.

Expected output in the lab is a zone listing with A records for lab hosts and an SOA record naming the lab name server. The WHOIS lookup for a synthetic domain will normally report that no registration exists, which is itself a correct observation. To practise with realistic registration data, use a domain you actually own and that is permitted in the exercise.

## Reading DNS Records Carefully

Each record type carries a different kind of information. Understanding the answer section of `dig` is a core skill.

An A record maps a name to an IPv4 address. An AAAA record does the same for IPv6. A CNAME record says that one name is an alias of another, which often reveals a hosting relationship. An MX record names a mail server and a preference value. An NS record names an authoritative server. A TXT record holds arbitrary text and frequently contains verification tokens and email policy records. The SOA record carries the primary name server, an administrator address, a serial number, and timer values that control refreshes.

> [!tip]+ Watch the answer and authority sections
>
> `dig` separates answers from authority information. An answer is the requested data. Authority information tells you which server is authoritative for the zone. Both are useful, and confusing them leads to incorrect conclusions about ownership.

## Parsing DNS Output with Python

Collecting record types into a structured file makes later comparison easier. The script below reads a saved `dig` output and builds a dictionary of record type to values.

```python
from pathlib import Path

path = Path.home() / "recon-lab" / "outputs" / "domain-dns.txt"
records = {}

for line in path.read_text().splitlines():
    line = line.strip()
    if not line or line.startswith(";"):
        continue
    parts = line.split()
    if len(parts) >= 4:
        record_type = parts[3].upper()
        value = " ".join(parts[4:])
        records.setdefault(record_type, []).append(value)

for record_type in sorted(records):
    print(f"{record_type}: {len(records[record_type])} values")
    for value in records[record_type]:
        print(f"  {value}")
```

The code uses only `pathlib`. It skips comments, which begin with a semicolon in zone-file style output, and treats the fourth whitespace-separated field as the record type. The remaining fields form the value. This works for `dig` output produced without `+short`. For `+short` output the format differs, so the script documents its assumption rather than trying to handle every case.

The expected result is a grouped listing of records by type, which is much easier to compare across runs than raw command output.

## Historical Data and Related Domains

Registration records describe the current state of a domain, but history often matters more. A domain that changed name servers recently may have migrated providers. A registration that was renewed for many years suggests long-term intent. A record that was updated just before an assessment may indicate a response to a previous incident.

Historical DNS data is available from public sources, but quality varies. Some services record answers over many years, while others keep only recent observations. When using such a source, record the observation dates and treat older values as evidence of past state rather than current configuration. A hostname that used to resolve to a lab address but no longer does is a candidate for further research, not a current asset.

Related-domain discovery relies on shared identifiers. Domains that use the same name servers often belong to the same organisation or are managed by the same provider. Domains that share a registrant organisation in registration data may be part of the same group. A shared address range can indicate common hosting. Each of these signals is weak on its own, but two or three together are useful.

> [!warning]+ Shared infrastructure creates false links
>
> Many unrelated domains share a cloud provider or a registrar. Never conclude that two domains belong to the same organisation from a single shared name server. Look for independent corroboration before recording a relationship.

## Practical: A Local Authoritative Lab Server

To practise DNS enumeration without public traffic, run an authoritative server inside the lab. The following example uses a minimal local configuration on `192.168.56.53` inside the private range. It is illustrative and should be adapted to the DNS software installed in your lab.

```ini
; Minimal illustrative zone file for the lab domain
; Replace this with the syntax required by your DNS server
$TTL 300
@   IN SOA  ns1.lab.example.test. hostmaster.lab.example.test. (
            2026112501 ; serial
            3600       ; refresh
            600        ; retry
            604800     ; expire
            300 )      ; negative cache TTL
@   IN NS   ns1.lab.example.test.
ns1 IN A    192.168.56.53
www IN A    192.168.56.10
api IN A    192.168.56.11
@   IN MX   10 mail.lab.example.test.
mail IN A   192.168.56.12
```

The zone declares one authoritative server, a web host, an API host, and a mail host, all inside the private lab range. A short time-to-live of 300 seconds keeps changes quick to propagate during exercises. Point the attack VM's resolver at `192.168.56.53` and the `dig @192.168.56.53` commands in the previous section will return these records without contacting any external server.

Verify the configuration with `dig @192.168.56.53 lab.example.test SOA +noall +answer` and confirm that the serial number matches the file. If the answer comes from a different server, the resolver setting is wrong. Cleanup consists of stopping the test DNS service and restoring the original resolver configuration after the exercise.

## Common Errors and Verification

A common error is confusing a CNAME target with the alias itself. If `www.lab.example.test` is an alias for `frontend.lab.example.test`, the address belongs to the target name. Record both names in the inventory and note which one is the alias.

Another error is assuming that the name servers listed in a registration record match the NS records in the zone. They should agree, but misconfigurations happen. A disagreement is a finding worth recording, because it can cause intermittent resolution failures.

A third error is treating a missing record as an error. A synthetic domain may have no registration, and a lab zone may have no MX record. Absence is only meaningful when compared against an expected configuration.

Verification is straightforward. Query the same name through two different paths, for example the lab server and the local resolver. Compare the answer sections. If they agree, confidence is high. If they differ, look at the authority section and the time-to-live value to understand which answer is authoritative and which is cached.

## Security and Legal Analysis

Domain enumeration is mostly passive and therefore low risk, but the information it yields can be sensitive. Registration records can contain personal contact details. Privacy services hide much of this, but not always. A practitioner should avoid copying personal data into notes unless the engagement requires it and the legal basis is clear.

From a defensive viewpoint, several findings are useful. A domain with an approaching expiry date can be lost if renewal fails. Name servers that differ from the expected provider may indicate a migration or a hijack. TXT records with stale verification tokens show which third-party services were once connected. A domain that resolves to an address outside the organisation's own ranges may be hosted by a provider and should be treated carefully for scoping purposes.

## Operational Limitations

Registration data is often incomplete. Privacy services replace contact details, and some registries return only minimal fields. DNS records can be cached by resolvers, so an answer may reflect an earlier state. Checking the time-to-live value in a `dig` answer helps judge how long a record is likely to persist.

Enumeration also cannot reveal names that are never published. Internal-only zones and split-horizon DNS arrangements can hide a large part of an organisation's structure from an outside observer. Those names may appear in public documents or certificate logs, which is why domain enumeration works best alongside [[Subdomain-Enumeration]] and [[Certificate-Transparency]].

## Common Errors

A frequent error is assuming that a domain's registrant owns every address it resolves to. Cloud hosting and content delivery networks break that assumption. Record the hostname as in scope but flag the infrastructure as third-party.

Another error is treating a missing record as evidence of a problem. A domain may legitimately have no AAAA record or no MX record. Absence is meaningful only when compared with what the organisation expects.

A third is forgetting to record the source and time. Registration data changes slowly but DNS data changes quickly. A finding without a timestamp cannot be used to detect change.

## Advanced Considerations

At larger scale, domain enumeration becomes a monitoring problem. A script queries registration and DNS data on a schedule, stores each result with a timestamp, and reports differences. New name servers, changed address records, or a renewed registration can all be significant. The automation is described in [[Reconnaissance-Automation]].

Correlation across domains is another advanced step. Domains that share name servers, registrant organisations, or address ranges often belong to the same entity. This technique is useful when an organisation has acquired another company and the domains have not been consolidated. Care is needed because shared hosting can also create false relationships.

## Knowledge Check

- Why are registration and DNS considered separate sources of information?
- Which record type reveals an alias, and which carries administrative metadata?
- Why should a hostname that resolves to a cloud provider be flagged rather than assumed in scope?
- What does a DNS time-to-live value tell you about an answer?

## References

- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [RFC 1035: Domain Names, Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-25.
- [RFC 3912: WHOIS Protocol Specification](https://www.rfc-editor.org/rfc/rfc3912) — IETF, 2004. Accessed 2026-11-25.
- [RFC 7480: HTTP Usage in RDAP](https://www.rfc-editor.org/rfc/rfc7480) — IETF, 2015. Accessed 2026-11-25.
- [dig Manual](https://linux.die.net/man/1/dig) — Linux man-pages, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Gather Victim Domain Information T1589](https://attack.mitre.org/techniques/T1589/) — MITRE, current. Accessed 2026-11-25.
- [ICANN Domain Name Registration Data](https://www.icann.org/resources/pages/registration-data) — ICANN, current. Accessed 2026-11-25.
