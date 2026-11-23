---
title: Passive Reconnaissance
aliases:
  - Passive Reconnaissance
  - Passive Recon
  - Open-Source Intelligence Gathering
tags:
  - network-security
  - reconnaissance
  - osint
  - information-gathering
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Passive Reconnaissance

> [!info]+ Key idea
>
> Passive reconnaissance collects information about a target without sending any packets to it. Because the target never sees the traffic, passive recon is almost impossible to detect, which makes it the quietest and often the first step in a real attack chain.

> [!warning]+ Authorized use only
>
> This note is for building a personal lab and understanding defensive exposure. Use only information you are allowed to access. Never use gathered data to attack a third party. Active techniques that do touch a target are covered in [[Active-Reconnaissance]] and must stay inside your own lab.

## What passive reconnaissance means

Passive reconnaissance (often shortened to passive recon) is the collection of intelligence through sources that do not involve contacting the target system. Instead of probing a host, the attacker reads information that the target, its owners, or third parties have already published.

Examples include:

- Public DNS records (see [[DNS-Enumeration]]).
- WHOIS registration data (see [[WHOIS-Information]]).
- Search engine results and cached pages.
- Social media and company websites.
- Public vulnerability and breach databases.
- Passive network capture: listening to traffic that passes by, without injecting anything (see [[Packet-Sniffing]]).

The defining property is that no packet is sent to the target. This is why it is called "passive": the observer only receives or reads.

## Why it matters

For an attacker, passive recon is attractive because it carries almost no risk. There is no log entry on the target saying "you were scanned". For a defender, the same property is a problem: you cannot detect what you never see. The best defence is to reduce what is publicly exposed in the first place.

Passive recon also saves time. Before sending a single probe, an attacker can often learn the target's domain names, IP ranges, mail servers, employee names, and technology stack. Active scans then confirm which of those are reachable.

## Prerequisites

- Understanding of DNS and how names resolve to addresses, from [[DNS]].
- Familiarity with the concept of packet capture, from [[Packet-Sniffing]].
- Basic comfort with the Linux command line (Ubuntu 24.04 in the labs).
- Awareness of the related overview in [[Network-Reconnaissance]].

## Network layer and protocols involved

Passive recon does not map neatly to one OSI layer because it is a methodology rather than a single protocol. The underlying protocols that supply the data include:

- DNS (application layer, UDP port 53 normally; see [[DNS]]) for name-to-address records.
- WHOIS (application layer, TCP port 43) for registration data.
- HTTP/HTTPS (application layer) for public web pages and search engines.
- ARP and Ethernet (data link) when passively observing local traffic, because ARP announcements reveal IP-to-MAC mappings.

When the "source" is a packet capture, the observer reads frames at layers 2 through 7 without transmitting. A network interface in promiscuous mode (a mode where it accepts all frames it sees, not only those addressed to it) is typically required.

## What information can be gathered

A thorough passive pass commonly collects:

| Source | Typical information | Relevant note |
|---|---|---|
| WHOIS | Registrant, registrar, name servers, dates | [[WHOIS-Information]] |
| DNS | A, AAAA, MX, NS, TXT, CNAME records; subdomains | [[DNS-Enumeration]] |
| Certificates | Subject names, subject alternative names, issuer | [[TLS]] |
| Search engines | Indexed pages, subdomains, leaked documents | This note |
| Job postings | Technologies in use, internal tool names | This note |
| Packet capture | Live hosts, MAC vendors, conversations | [[Packet-Sniffing]] |

## Communication flow: what happens (and what does not)

The key diagram for passive recon shows that traffic flows between the target and other parties, while the observer only listens or queries public databases.

```mermaid
sequenceDiagram
    participant Observer as "Attacker / observer"
    participant PublicDB as "Public DNS / WHOIS / search"
    participant Target as "Target network"
    Observer->>PublicDB: "Query public records (e.g. dig, whois)"
    PublicDB-->>Observer: "Records returned"
    Target->>PublicDB: "Publishes records earlier (historical)"
    Target->>Target: "Normal traffic to other parties"
    Observer->>Observer: "Listen on local interface (no packets sent)"
    Note over Target: "No packet from observer ever reaches target"
```

In this flow the observer's only outbound queries go to public databases, not to the target. The dashed conceptual line is important: the target has no record of the observer. If the observer is instead capturing local traffic, they receive frames that the target sent to someone else, again without replying.

There is no "abnormal flow" in the sense of malformed packets, because passive recon sends nothing. The closest equivalent is abnormal listening: a network interface placed in promiscuous mode, or a host that silently collects far more traffic than its role requires. Detecting that is difficult and is a topic for [[Packet-Sniffing]].

## Packet-level detail: passive DNS observation

When passive recon is done by sniffing, the analyst reads DNS replies that pass by. A DNS answer record (defined in RFC 1035) contains the fields below.

| Field | Size (bits) | Meaning |
|---|---|---|
| NAME | variable | Domain name being answered, encoded in labels |
| TYPE | 16 | Record type (for example A = 1, MX = 15) |
| CLASS | 16 | Usually IN (Internet, value 1) |
| TTL | 32 | Seconds the answer may be cached |
| RDLENGTH | 16 | Length of the resource data in octets |
| RDATA | variable | The answer itself (for example a 4-byte IPv4 address for A) |

Reading a captured A record reveals a name-to-IP mapping without ever querying the authoritative server. This is the passive counterpart of the active queries in [[DNS-Enumeration]].

## Security weakness that enables passive recon

The root cause is that the internet was designed to be open and self-describing. DNS and WHOIS are public directories; certificates list the names they are valid for; web servers index their own content. These design choices support interoperability but leak structure. There is no protocol bug to patch, only an exposure to manage.

## Impact

Passive recon rarely disrupts anything, but it can be the most valuable phase of an engagement because it is undetectable. Its practical effects:

- It produces a target list without generating a single log entry at the target.
- It can reveal older, forgotten subdomains that run unpatched software.
- It lets an attacker choose which active probes to send, reducing the noise of the later phase.

## Detection methods

Direct detection at the target is generally impossible. Defensive effort focuses on reduction and indirect signals:

- Monitor for certificate transparency log entries you did not authorize (someone registering a look-alike domain).
- Use DNS monitoring services that alert on changes to your records.
- Watch for web-content scraping in server logs (high request rates from single clients), though this shades into active recon.
- Periodically audit what your organization publishes in WHOIS and on public sites.

On a lab network, you can demonstrate the limits of detection by capturing traffic on a span port or hub and showing that a listener generates no packets of its own.

## Prevention and mitigation

- Keep WHOIS data minimal where privacy services are available and legally appropriate.
- Avoid publishing internal hostnames, software versions, or employee contact lists on public pages.
- Use DNS hygiene: remove stale records, restrict zone transfers, and avoid verbose TXT records.
- Track your public footprint with periodic passive audits of the same sources an attacker would use.
- Accept that some exposure is unavoidable and design layers so that a leaked name or IP alone is not catastrophic (defense in depth).

## Authorized lab example

These commands query public data about a domain you own or a reserved lab domain. They do not touch a target host. Replace `lab.example.internal` with a domain you control.

```bash
# Read public DNS records for a domain you own
dig lab.example.internal ANY +noall +answer

# Read WHOIS registration data (requires the whois package)
whois lab.example.internal
```

Purpose: `dig` asks a recursive resolver for the records of a domain; `ANY` requests all types (many servers now limit this). `whois` queries the WHOIS database on TCP port 43. Neither command contacts the target's hosts; they contact DNS resolvers and WHOIS servers. Expected output is a list of DNS records and registration details. Errors such as "command not found: whois" mean the package is missing (`sudo apt install whois`). "SERVFAIL" means the resolver could not answer.

A passive packet-capture demonstration uses tcpdump on your own lab interface:

```bash
# Listen to all traffic on the lab interface without transmitting
sudo tcpdump -i eth0 -n -c 20
```

`-c 20` captures 20 packets then stops. This produces no outbound packets from the capture host. Use `ip link set eth0 promisc on` only if needed and restore with `ip link set eth0 promisc off` afterwards; promiscuous mode may require root and can be noisy.

## Limitations and misconceptions

- Passive recon cannot tell you whether a port is open right now; only active probing can.
- Public data can be stale. A discovered subdomain may no longer exist.
- "No packets sent" does not mean "no risk": simply reading data you are not entitled to can still be unlawful.
- Passive and active are complements, not rivals. Real engagements use both.

## Relationship to the rest of this module

Continue with [[Active-Reconnaissance]] for the traffic-generating counterpart, then the specific techniques [[DNS-Enumeration]] and [[WHOIS-Information]]. [[Network-Reconnaissance]] places both in the wider workflow.

## References

- [MITRE ATT&CK: Gather Target Information](https://attack.mitre.org/techniques/T1589/) — MITRE, current. Accessed 2026-11-23.
- [RFC 1035: Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-23.
- [RFC 3912: WHOIS Protocol Specification](https://www.rfc-editor.org/rfc/rfc3912) — IETF, 2004. Accessed 2026-11-23.
- [NIST SP 800-115: Technical Guide to Information Security Testing and Assessment](https://doi.org/10.6028/NIST.SP.800-115) — NIST, 2008. Accessed 2026-11-23.
- [Wireshark User Guide: Capturing Live Network Data](https://www.wireshark.org/docs/wsug_html_chunked/ChapterCapture.html) — Wireshark, current. Accessed 2026-11-23.
- [tcpdump man page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump project, current. Accessed 2026-11-23.
