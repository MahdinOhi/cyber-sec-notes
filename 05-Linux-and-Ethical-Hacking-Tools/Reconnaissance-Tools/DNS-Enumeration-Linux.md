---
title: DNS Enumeration on Linux
aliases:
  - DNS Enumeration Linux
  - DNS Information Gathering Linux
tags:
  - reconnaissance
  - dns
  - linux
  - commands
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# DNS Enumeration on Linux

> [!info]+ Key idea
>
> DNS enumeration extracts the records that define how a domain behaves: addresses, aliases, mail servers, name servers, and policy text. On Linux, `dig`, `host`, and Python's standard library turn those records into a structured view of an organization's external naming.

> [!warning]+ Authorized use only
>
> Query only lab-owned zones or records you are permitted to research. Examples use a local authoritative server at `192.168.56.53` inside the private range `192.168.56.0/24`. Do not run zone-transfer requests against servers you do not own.

## Introduction

The Domain Name System is the directory that maps human-readable names to the data needed to reach services. Because the directory is public by design, it is one of the most productive sources in reconnaissance. A few queries can reveal web hosts, mail providers, name servers, and verification tokens that describe how an organisation's systems are arranged.

DNS enumeration is the systematic collection of those records. It differs from simple name resolution in that the goal is completeness and interpretation rather than a single answer. A tester asks not only "what is the address of this name" but "which record types exist, which servers are authoritative, and what do the answers imply about infrastructure".

Linux is well suited to this work. The `dig` command exposes the full structure of a response, `host` offers a shorter view, and Python can parse saved results for comparison over time. This note explains the record types, the query process, and how to interpret the parts of a DNS response that beginners usually overlook.

## DNS Background

DNS is a hierarchical, distributed database. The hierarchy begins at the root, continues through top-level domains, and ends at authoritative zones. A resolver answers a client query by walking this hierarchy or by using a cached answer from an earlier query.

Two concepts are essential. A zone is a portion of the namespace managed by an authoritative server. A resource record is a single entry in that zone. Records have a name, a type, a class, a time-to-live, and a value. The time-to-live, usually shortened to TTL, tells resolvers how long they may cache the answer.

> [!note]+ Authoritative versus recursive
>
> An authoritative server holds the records for a zone and answers from its own data. A recursive resolver fetches answers on behalf of a client and caches them. Adding `@192.168.56.53` to a `dig` command selects the lab authoritative server directly and avoids cached answers from elsewhere.

## Record Types Used in Enumeration

The following table summarises the record types that matter most in reconnaissance.

| Record | Purpose | Recon value |
| --- | --- | --- |
| A | Maps a name to an IPv4 address | Identifies lab hosts and services |
| AAAA | Maps a name to an IPv6 address | Reveals whether IPv6 is in use |
| CNAME | Aliases one name to another | Reveals relationships and hosting patterns |
| MX | Names a mail server with a preference | Shows mail provider and priority order |
| NS | Names an authoritative server | Shows DNS hosting and delegation |
| SOA | Carries zone metadata and timers | Shows primary server and administrator |
| TXT | Holds arbitrary text | Reveals verification tokens and policy records |
| PTR | Maps an address to a name | Supports reverse lookup of a range |
| SRV | Names a service endpoint | Reveals services such as directory or SIP |
| CAA | Restricts certificate authorities | Shows certificate policy |

Not every zone has every record type. Absence is meaningful only when compared with what the organisation expects.

## Querying with dig

`dig` is the most informative DNS client on Linux. Its default output contains a header, a question section, an answer section, an authority section, and statistics. Learning to read that structure is more valuable than memorising flags.

```bash
# Full lookup with all sections visible
dig lab.example.test

# Compact answer section only
dig +noall +answer lab.example.test

# Query a specific lab authoritative server directly
dig @192.168.56.53 lab.example.test A +noall +answer

# Ask for all record types that the server will return
dig @192.168.56.53 lab.example.test ANY +noall +answer

# Request a full zone transfer from the lab server
dig @192.168.56.53 lab.example.test AXFR
```

The `@` symbol specifies the server. In the lab this is the authoritative server you control. `+noall +answer` suppresses everything except the answer section, which is useful in scripts. `ANY` asks for all types, but many servers limit or refuse this query, so it is not reliable for enumeration. `AXFR` requests a zone transfer and should be refused by any correctly configured public server.

Expected output from the lab server is an answer section containing the records defined in its zone. The status line should read `NOERROR`. A status of `NXDOMAIN` means the name does not exist, while `SERVFAIL` means the server could not process the query.

## Querying with host

`host` provides a shorter output format and is convenient for quick checks. It can also perform reverse lookups and query a specific server.

```bash
# Short forward lookup
host www.lab.example.test 192.168.56.53

# Reverse lookup of a lab address
host 192.168.56.10 192.168.56.53

# Look up mail servers
host -t MX lab.example.test 192.168.56.53
```

The `-t` option selects a record type. Reverse lookups use PTR records and depend on the existence of a reverse zone; if none is configured, the command will report that the address has no name. That result is normal in a simple lab and should not be interpreted as an error in the forward zone.

## Reverse DNS and Its Limits

Reverse DNS maps an address back to a name using PTR records in a special reverse zone. It is useful for identifying what a host is supposed to be, but it is not a reliable inventory tool. Many addresses have no PTR record, and some records are stale.

```bash
# Reverse lookup for each address in a small lab range
for OCTET in 10 11 12; do
  host 192.168.56.$OCTET 192.168.56.53 | grep -v 'not found'
done

# Trace the delegation path for the lab domain through the local server
dig @192.168.56.53 lab.example.test +trace
```

The loop queries three specific lab addresses and filters out negative results. `+trace` shows the delegation path from the root downward; against a purely local lab setup it will not reach public roots, so use it only when the lab resolver is configured to participate in the exercise.

## Reading the Answer Carefully

Several details of a DNS response are easy to miss. The TTL tells you how current the answer is likely to be and how long a change will take to propagate. A very short TTL often appears before a planned migration. The authority section names the servers that are authoritative for the zone, which may differ from those in the registration record.

CNAME answers deserve particular care. If `www.lab.example.test` is an alias for `frontend.lab.example.test`, the A record belongs to the target name. A tester should record both names and note the direction of the alias. Chains of CNAME records often reveal which hosting platform is in use.

An NXDOMAIN answer means the queried name does not exist in the zone. An empty answer with a `NOERROR` status means the name exists but has no record of the requested type. Confusing these two leads to incorrect conclusions about whether a host is present.

## Zone Transfers in Detail

A zone transfer replicates a complete zone from a primary server to a secondary server. The protocol is defined so that authorised secondaries can keep a copy of the zone. Because a transfer reveals every record in the zone, servers restrict it to permitted clients.

```bash
# Attempt a transfer against the lab server, showing the full response
dig @192.168.56.53 lab.example.test AXFR

# Show only the transferred records
dig @192.168.56.53 lab.example.test AXFR +noall +answer

# Confirm that a public-style server refuses by using a reserved test name
dig lab.example.test AXFR +noall +answer
```

The first two commands target the lab server and should succeed if transfers are enabled for the tester's address. The third uses a name that has no public authoritative server and will fail, illustrating the expected behaviour for an ordinary zone. A real public server that answers `AXFR` to an arbitrary client is misconfigured, and that misconfiguration is a finding to report rather than to exploit further.

A successful transfer lists every record in the zone with its TTL. This is far more complete than any other enumeration method, which is why it is restricted. In a lab it is an excellent teaching tool because it shows the ground truth against which other methods can be compared. After an exercise, record that a transfer was performed and why, so that the evidence is explainable.

## Mail and Policy Records

Mail-related records often reveal more than expected. An MX record names a mail server and a preference value; the lowest preference is tried first. A TXT record may contain an SPF policy listing the systems permitted to send mail for the domain. DKIM and DMARC records describe signing and policy behaviour.

```bash
# Read mail exchangers with their preference values
dig @192.168.56.53 lab.example.test MX +noall +answer

# Read all text records for the domain
dig @192.168.56.53 lab.example.test TXT +noall +answer

# Read certificate authority authorisation records
dig @192.168.56.53 lab.example.test CAA +noall +answer
```

These queries are passive with respect to the mail providers because they only ask the DNS server. The results show which provider handles mail, which third-party services are verified for the domain, and which certificate authorities are allowed to issue certificates. A tester uses this to understand the external ecosystem; a defender uses it to check that the published policy matches reality.

> [!note]+ Illustrative records only
>
> A synthetic lab zone may not contain SPF, DKIM, DMARC, or CAA records. If a query returns an empty answer, that is a correct observation rather than a failure. Add such records to the lab zone deliberately when studying them.

## Parsing DNS Results with Python

Saved `dig` output can be parsed into a structured inventory. The script below reads answer lines and groups them by record type.

```python
from collections import defaultdict
from pathlib import Path

path = Path.home() / "recon-lab" / "outputs" / "dns.txt"
records = defaultdict(list)

for line in path.read_text().splitlines():
    text = line.strip()
    if not text or text.startswith(";"):
        continue
    parts = text.split()
    if len(parts) < 4:
        continue
    name, ttl, record_class, record_type = parts[:4]
    value = " ".join(parts[4:])
    records[record_type.upper()].append((name, int(ttl), value))

for record_type in sorted(records):
    print(f"[{record_type}] {len(records[record_type])} record(s)")
    for name, ttl, value in records[record_type]:
        print(f"  {name} ttl={ttl} {value}")
```

The script uses `defaultdict` from the standard library to group records. It expects output produced with `dig +noall +answer`, where each line begins with the name, TTL, class, and type. Lines beginning with a semicolon are comments and are skipped. The TTL is converted to an integer for later comparison.

Expected output is a listing grouped by record type with TTL values shown. In the lab this should match the local zone file. If a TTL differs from the configured value, the answer likely came from a cache, and the query should be repeated against the authoritative server directly.

## Security Analysis

DNS enumeration exposes infrastructure decisions. Name servers reveal the DNS provider. Mail exchangers reveal the email provider. TXT records can show which external services are verified for the domain. A tester can use these facts to choose relevant follow-up techniques, while a defender can use them to check that the exposed picture matches the intended one.

From a defensive perspective, several findings matter. A name server that is no longer maintained can be a takeover target. A stale TXT verification token may show a service that was never decommissioned. A mail exchanger pointing to an unexpected provider may indicate misconfiguration.

Detection of adversarial enumeration is limited for passive queries. Active dictionary attacks are more visible because they generate many queries for nonexistent names against an authoritative server. Monitoring query rates and the proportion of NXDOMAIN responses can reveal this behaviour. Rate limiting and response policy zones are common controls.

## Legal and Operational Risks

DNS queries to a public resolver are normally harmless, but a zone transfer request is different. A transfer asks the server for its entire zone and is treated as a probe. Only request one against a server you control. Similarly, high-volume word-list queries can be considered abusive and may violate acceptable-use policies even when the domain is yours.

Operational risk is low for ordinary lookups. The main concern is making decisions based on cached or stale answers. Query the authoritative server directly when accuracy matters, and record the time of each observation.

## Common Errors

One error is using `ANY` and assuming the result is complete. Many modern servers refuse or truncate `ANY` queries precisely because they were abused for amplification attacks. Query specific record types instead.

A second is reading a resolver's cached answer as the current state. Add `@192.168.56.53` to query the lab server directly, and inspect the TTL.

A third is neglecting the authority section. It identifies which server claims to be authoritative and can reveal a delegation that differs from the registration record. That difference is often a finding.

## Verifying an Enumeration Run

Before an enumeration result is used in a report, repeat the important queries against the authoritative server and confirm that the answers match the saved files. Record the command, the server address, and the timestamp. This step catches the two most common errors: a cached answer from a different resolver, and a target name that was mistyped during collection.

It is also worth checking that the lab resolver still points at the intended server. A change made for a previous exercise can persist and silently send queries elsewhere. Compare the result of `cat /etc/resolv.conf` with the documented lab configuration before starting.

## Advanced Considerations

At scale, DNS enumeration is scheduled and compared. Each run stores raw answers with timestamps, and a comparison step reports changed records. A new A record or a changed name server becomes an alert. The automation pattern is covered in [[Reconnaissance-Automation]].

Another advanced topic is passive DNS, which uses large data sets collected by others to show how a name resolved in the past. This is a public source and does not contact the target, but access is often restricted to researchers or paid services. Treat it as a supplementary source and verify important findings directly.

## Knowledge Check

- What does a `NOERROR` status with an empty answer mean compared with `NXDOMAIN`?
- Why should `ANY` queries not be relied on for completeness?
- What information does the SOA record carry?
- How does a TTL help judge whether an answer is fresh?

## References

- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [RFC 1035: Domain Names, Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-25.
- [RFC 1034: Domain Names, Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034) — IETF, 1987. Accessed 2026-11-25.
- [dig Manual](https://linux.die.net/man/1/dig) — Linux man-pages, current. Accessed 2026-11-25.
- [host Manual](https://linux.die.net/man/1/host) — Linux man-pages, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Gather Victim Domain Information T1589](https://attack.mitre.org/techniques/T1589/) — MITRE, current. Accessed 2026-11-25.
- [Python collections Documentation](https://docs.python.org/3/library/collections.html) — Python Software Foundation, current. Accessed 2026-11-25.
