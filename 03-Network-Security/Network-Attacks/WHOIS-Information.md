---
title: WHOIS Information
aliases:
  - WHOIS Information
  - WHOIS Lookup
  - Registration Data
tags:
  - network-security
  - reconnaissance
  - osint
  - dns
type: technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# WHOIS Information

> [!info]+ Key idea
>
> WHOIS is a public directory of domain and IP address registrations. A WHOIS lookup reveals who registered a domain, which registrar and name servers it uses, and important dates, making it a standard first step in reconnaissance.

> [!warning]+ Authorized use only
>
> WHOIS data is public, but using it to plan attacks against a third party is not authorized. Query domains and address blocks you own or are permitted to research, and keep all hands-on probing inside your own lab ranges.

## What WHOIS is

WHOIS (the name is historically written in capitals because it was originally a command) is a query-and-reply protocol specified in RFC 3912. It returns registration records maintained by domain registries and registrars, and by regional internet registries (RIRs) for IP address blocks and autonomous system numbers.

A domain WHOIS record typically includes:

- Registrant contact details (name, organization, address, email), unless redacted for privacy.
- The registrar and its IANA ID.
- Creation, update, and expiry dates.
- The authoritative name servers, which overlap with [[DNS-Enumeration]] findings.
- Domain status codes such as `clientTransferProhibited`.

An IP WHOIS record (from an RIR such as ARIN, RIPE NCC, or APNIC) includes:

- The organization holding the address block.
- The CIDR range and allocation date.
- An abuse contact.
- Sometimes the autonomous system number (ASN) and routing policy.

## Why it matters

WHOIS is valuable because it is authoritative registration data rather than inference. It can confirm ownership, reveal the DNS provider, show how old an asset is (older domains may host neglected systems), and provide abuse contacts that defenders use to report malicious activity. Since GDPR (the EU General Data Protection Regulation) took effect, many registrant fields are redacted, so modern WHOIS is less personal but still structurally useful.

## Prerequisites

- Understanding of domains and DNS, from [[DNS]].
- Basic IP addressing and CIDR, from [[IP]] and [[Subnetting-Fundamentals]].
- Familiarity with the `whois` command on Ubuntu 24.04.

## Network layer, protocol, and packet structure

WHOIS is an application-layer, text-based protocol that traditionally uses TCP port 43. There is no binary packet structure like an IP header; a query is a line of text and a reply is free-form text. RFC 3912 defines the minimal behaviour: the client opens a TCP connection, sends a CRLF-terminated query, reads the response until the server closes, then closes the connection.

| Aspect | Detail |
|---|---|
| OSI layer | Application (layer 7) |
| Transport | TCP |
| Port | 43 (WHOIS); modern RDAP uses HTTPS/TCP 443 |
| Request format | Query string plus CRLF, for example `example.internal\r\n` |
| Response format | Human-readable text with labelled fields |
| Encryption | Traditional WHOIS is cleartext; RDAP over HTTPS is encrypted |

Because the protocol is cleartext and connection-oriented, a WHOIS lookup is observable by network monitoring as a short TCP session to port 43. It does not touch the target domain's hosts.

RDAP (Registration Data Access Protocol, RFC 7484) is the modern JSON-over-HTTPS replacement for WHOIS and is gradually superseding it. Note it as a current trend; many tools now use RDAP behind the scenes.

## Communication flow

```mermaid
sequenceDiagram
    participant Analyst as "Lab analyst"
    participant Registrar as "WHOIS server (TCP 43)"
    participant RDAP as "RDAP server (HTTPS 443)"
    Note over Analyst,Registrar: "Traditional WHOIS"
    Analyst->>Registrar: "TCP SYN to port 43"
    Registrar-->>Analyst: "SYN-ACK"
    Analyst->>Registrar: "Query text + CRLF"
    Registrar-->>Analyst: "Registration text record"
    Analyst->>Registrar: "TCP FIN (close)"
    Note over Analyst,RDAP: "Modern RDAP"
    Analyst->>RDAP: "HTTPS GET /domain/lab.example.internal"
    RDAP-->>Analyst: "JSON registration object"
```

The diagram shows both paths. The traditional path is a cleartext TCP conversation on port 43; the modern path is an ordinary HTTPS request. Neither packet reaches the target network's hosts, so this is passive reconnaissance.

## Normal versus abnormal flow

Normal WHOIS usage is occasional lookups by registrars, researchers, and security tools. Abnormal patterns include:

- Automated high-volume WHOIS queries across many domains (data harvesting).
- Queries used to enumerate a single organization's entire portfolio for targeting.

These are visible at the WHOIS/RDAP server, not at the target, and are usually handled by the registry's rate limiting.

## Attack mechanism (how recon uses it)

An attacker uses WHOIS to:

1. Confirm who owns a domain and whether it belongs to the intended target.
2. Read the name servers to focus [[DNS-Enumeration]] on the correct authoritative servers.
3. Note creation and expiry dates to guess which assets are old or recently acquired.
4. Read the address-block owner and ASN to plan network-level reconnaissance.
5. Find abuse contacts (used legitimately by defenders to report abuse).

## Security weakness and root cause

WHOIS leaks because registration data was designed to be public, a principle inherited from the early internet's openness. Privacy regulations reduced the personal data, but structural data (registrar, name servers, dates, status) remains public. The "weakness" is therefore exposure by design, not a vulnerability.

## Impact

- Reveals the organizational footprint and third-party providers (hosting, DNS, email).
- Supports social engineering if personal data is not redacted.
- Helps an attacker prioritize old or recently changed assets.
- For defenders, WHOIS abuse contacts are a tool for coordinating takedowns.

## Detection methods

Detection is mostly relevant to the registry side and to organizations monitoring their own footprint:

- Registries rate-limit and log bulk WHOIS queries.
- Organizations can monitor for newly registered look-alike domains with WHOIS/RDAP watch services.
- On a lab network, a tcpdump filter shows the lookup as a short TCP flow:

```bash
# Capture traditional WHOIS traffic on the lab interface
sudo tcpdump -i eth0 -n 'tcp port 43'
```

Wireshark display filter: `tcp.port == 43`. For RDAP, filter `tls` or `http.request` depending on decryption.

## Prevention and mitigation

- Use registrar privacy services where legally available to redact personal contact data.
- Keep registration and contact information accurate so abuse reports reach the right team.
- Monitor for look-alike domain registrations and report them through registrars.
- Prefer RDAP over WHOIS where possible for encrypted, structured queries.
- Recognize that registration data is inherently public: avoid placing sensitive information in any field that could be published.

## Authorized lab example

These commands query public registration data. Use a domain and address block you control or that is reserved for documentation.

```bash
# Install the WHOIS client if needed
sudo apt install whois

# Look up a domain you own
whois lab.example.internal

# Look up a private address block (RIR data; RFC 1918 space is reserved)
whois 192.168.56.0

# Query RDAP over HTTPS using curl
curl -s https://rdap.org/domain/lab.example.internal | head -40
```

Purpose: `whois` sends the domain or IP as a text query to the appropriate server. The IP lookup shows which RIR holds the block; RFC 1918 private addresses will show as reserved/non-global, which is expected in a lab. The `curl` command demonstrates RDAP over HTTPS, returning JSON. `head -40` limits the output for readability.

Expected output (illustrative): domain records with Registrar, Name Server, Creation Date, and Expiry Date fields; IP records with the RIR and "private-use" notes; RDAP output as JSON. Errors: `command not found` means the package is missing; "No match for" means the domain is not registered or the query syntax was wrong; a timeout means outbound TCP 43 is blocked.

Verification: run the tcpdump filter above while issuing the WHOIS query and confirm a short TCP session to port 43.

## Limitations and misconceptions

- WHOIS data is often redacted after GDPR; do not expect full personal details.
- WHOIS is being replaced by RDAP; output formats vary between registries.
- Registration data does not prove the domain is actively used or that the registrant operates the hosts.
- Some registries use thin WHOIS, where the registrar record points elsewhere for details.

## Relationship to the rest of this module

WHOIS complements [[DNS-Enumeration]] and feeds [[Network-Mapping]]. It is a passive source described in [[Passive-Reconnaissance]] and introduced in [[Network-Reconnaissance]].

## References

- [RFC 3912: WHOIS Protocol Specification](https://www.rfc-editor.org/rfc/rfc3912) — IETF, 2004. Accessed 2026-11-23.
- [RFC 7484: Finding the Authoritative Registration Data (RDAP) Service](https://www.rfc-editor.org/rfc/rfc7484) — IETF, 2015. Accessed 2026-11-23.
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF, 1996. Accessed 2026-11-23.
- [MITRE ATT&CK: Gather Target Information](https://attack.mitre.org/techniques/T1589/) — MITRE, current. Accessed 2026-11-23.
- [ICANN WHOIS](https://www.icann.org/resources/pages/whois-2012-02-01-en) — ICANN, current. Accessed 2026-11-23.
- [NIST SP 800-115: Technical Guide to Information Security Testing and Assessment](https://doi.org/10.6028/NIST.SP.800-115) — NIST, 2008. Accessed 2026-11-23.
