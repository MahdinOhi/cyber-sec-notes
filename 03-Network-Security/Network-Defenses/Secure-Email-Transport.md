---
title: Secure Email Transport
aliases:
  - SMTP TLS Security
  - MTA-STS and DANE
tags:
  - network-security
  - email
  - smtp
  - tls
type: defense-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Secure Email Transport

> [!info]+ Key idea
>
> Securing SMTP in transit means encrypting the connection between mail servers and preventing an attacker from stripping that encryption. STARTTLS provides opportunistic encryption, while MTA-STS and DANE add policies that make downgrade detectable or impossible. SPF, DKIM, and DMARC address message authenticity, not transport encryption.

## The problem with SMTP in transit

SMTP was designed in 1982 without encryption or strong authentication. Mail transfer agents (MTAs) relay messages using the Simple Mail Transfer Protocol on port 25, and a message may cross many hops before reaching its destination. An on-path attacker can read the message, modify it, or redirect the connection.

Over time the industry added mechanisms, but they solve different problems. Confusing them is the source of most design errors:

| Mechanism | Protects | Does not protect |
|---|---|---|
| STARTTLS (RFC 3207) | Confidentiality of the SMTP hop when used | Peer authentication by default; downgrade |
| MTA-STS (RFC 8461) | Downgrade resistance via HTTPS policy | Message authenticity |
| DANE for SMTP (RFC 7672) | Peer authentication using DNSSEC | Confidentiality without TLS |
| SPF (RFC 7208) | Authorised sending hosts for a domain | Content integrity or transport |
| DKIM (RFC 6376) | Message integrity with a domain signature | Delivery path confidentiality |
| DMARC (RFC 7489) | Alignment and reporting policy | Encryption |

This note explains the transport controls and clarifies where the authentication mechanisms fit. [[TLS]] provides the underlying protocol background.

## STARTTLS and its weakness

RFC 3207 defines an SMTP extension that upgrades an existing cleartext SMTP connection to TLS. The client sends `EHLO`, the server advertises `STARTTLS`, the client issues `STARTTLS`, and the two sides perform a TLS handshake before continuing SMTP.

| Step | Direction | Command or action |
|---|---|---|
| 1 | Client to server | `EHLO mail.lab.local` |
| 2 | Server to client | `250-STARTTLS` in capability list |
| 3 | Client to server | `STARTTLS` |
| 4 | Server to client | `220 Ready to start TLS` |
| 5 | Both | TLS handshake |
| 6 | Client to server | `EHLO` again, then `MAIL FROM` |

The weakness is that the advertisement is unauthenticated. An active attacker can strip the `STARTTLS` capability from the EHLO response, or block the handshake, causing the client to continue in cleartext. This is called STRIPTLS or a TLS downgrade attack. STARTTLS is also vulnerable to an attacker presenting an untrusted or wrong certificate if the client does not validate it. Historically, many MTAs used opportunistic TLS with no certificate verification, so encryption protected against passive eavesdropping but not against an active attacker.

## MTA-STS

SMTP MTA Strict Transport Security (RFC 8461) lets a domain publish a policy saying that incoming mail must use TLS with a validated certificate. The receiving domain publishes two things:

1. A DNS TXT record at `_mta-sts.<domain>` with `v=STSv1; id=<version>`. The `id` signals a policy change.
2. An HTTPS policy file at `https://mta-sts.<domain>/.well-known/mta-sts.txt`, fetched with certificate validation.

| Field | Example | Meaning |
|---|---|---|
| `version` | `STSv1` | Policy version |
| `mode` | `enforce` | `enforce`, `testing`, or `none` |
| `max_age` | `604800` | Seconds a sender may cache the policy |
| `mx` | `mail.lab.local` | MX hostnames expected to support TLS |

Illustrative policy file:

```text
# Illustrative MTA-STS policy for lab.local
version: STSv1
mode: enforce
max_age: 604800
mx: mail.lab.local
```

A sending MTA that supports MTA-STS checks the DNS record, fetches the policy over HTTPS, and then requires a valid TLS connection to one of the listed MX hosts. If TLS cannot be negotiated, mail is deferred rather than sent in cleartext. The `testing` mode tells senders to report failures without enforcing, which is how an operator validates a deployment before enforcement.

MTA-STS has a trust dependency: DNSSEC is not required, so an attacker who can forge the TXT record and control the HTTPS issuance path could interfere. In practice the HTTPS fetch and public CA validation make this significantly harder than plain STRIPTLS, but DANE provides a stronger model.

## DANE for SMTP

DANE (DNS-Based Authentication of Named Entities) for SMTP is specified in RFC 7672. With DNSSEC validating that the DNS data is authentic, a domain publishes a TLSA record at `_25._tcp.<mx-hostname>` that pins the certificate or public key expected from the mail server.

A TLSA record has four fields:

| Field | Example | Meaning |
|---|---|---|
| Usage | `3` | 3 = DANE-EE (end entity), 2 = DANE-TA (trust anchor) |
| Selector | `1` | 1 = SPKI, 0 = full certificate |
| Matching type | `1` | 1 = SHA-256, 2 = SHA-512 |
| Certificate association data | hex hash | Hash of the selected data |

Example record:

```text
_25._tcp.mail.lab.local. IN TLSA 3 1 1 4a6b... (illustrative hash)
```

Usage 3 with selector 1 and matching type 1, often written `3 1 1`, pins the SHA-256 hash of the end-entity public key. A sending MTA with DNSSEC validation that sees this record must validate the TLS connection against that key; if it cannot, it must not deliver in cleartext. Unlike MTA-STS, DANE does not depend on a public CA, and a DNSSEC-validated record cannot be forged by an on-path attacker.

DANE requires the receiving domain to deploy DNSSEC correctly and the sending MTA to validate it. A broken DNSSEC chain or a stale TLSA record after certificate rotation will stop mail delivery. [[Secure-DNS]] explains DNSSEC validation in detail.

## How the defences combine

```mermaid
flowchart TD
    A["SMTP delivery attempt to MX"] --> B{"STARTTLS advertised?"}
    B -->|"no"| C{"MTA-STS enforce or DANE record?"}
    B -->|"yes"| D["Attempt TLS handshake"]
    C -->|"yes"| E["Defer mail, never send plaintext"]
    C -->|"no"| F["Opportunistic plaintext delivery"]
    D --> G{"Certificate or DANE pin valid?"}
    G -->|"yes"| H["Deliver over encrypted channel"]
    G -->|"no"| E
```

The diagram shows the decision a modern sending MTA makes. Without MTA-STS or DANE, a missing STARTTLS capability leads to plaintext, which is the downgrade weakness. With a policy in place, failure leads to deferral, not plaintext. The two policy mechanisms are complementary: MTA-STS is easier to deploy because it needs only DNS and HTTPS hosting, while DANE is stronger because it is anchored in DNSSEC.

## SPF, DKIM, and DMARC scope

These mechanisms protect identity, not the transport hop.

- SPF (RFC 7208) publishes a TXT record listing hosts allowed to send for a domain. A receiving server checks the envelope sender's domain against the connecting IP. A `-all` qualifier means "fail anything not listed".
- DKIM (RFC 6376) adds a digital signature in a header, computed over selected headers and the body. A receiver verifies it with the public key in DNS, proving that the message was not altered after signing by that domain.
- DMARC (RFC 7489) tells receivers what to do when SPF or DKIM fails and requires identifier alignment with the visible From domain. It also provides aggregate and forensic reports.

They matter for transport security because a strong TLS posture does not stop domain spoofing, and a valid DKIM signature does not stop an on-path attacker from reading the message. A complete email security design uses both layers.

## Reporting and monitoring

TLS Reporting (TLSRPT, RFC 8460) defines failure reports. A domain publishes a DNS TXT record at `_smtp._tls.<domain>` with a `rua` address, and receiving MTAs send daily JSON reports about TLS failures, including the policy type, failure reason, and sending and receiving domains. These reports are how an operator discovers that a peer cannot meet an enforced policy before enforcing it.

DMARC aggregate reports provide parallel visibility into authentication failures. Logs from the MTA itself remain essential:Postfix, for example, records `TLS connection established` or `Untrusted TLS connection` lines that show the negotiated cipher and verification result. [[Firewall-Logging]] covers general log design, and [[Network-Log-Analysis]] covers analysis.

## Practical configuration and verification

Assume a lab Postfix server on Ubuntu 24.04 and a lab domain. Check whether a peer advertises STARTTLS and presents a valid certificate:

```bash
# Purpose: test STARTTLS and certificate validation against a lab MTA (Ubuntu 24.04)
openssl s_client -starttls smtp -connect mail.lab.local:25 \
  -servername mail.lab.local -CAfile /etc/ssl/certs/lab-ca.pem </dev/null
```

Expected output (illustrative, OpenSSL 3.x) includes the SMTP greeting, the TLS handshake, `Verify return code: 0 (ok)`, and the negotiated protocol. A failure to verify means the certificate chain or name is wrong; a connection that stays plaintext means STARTTLS is not offered.

Check the policy records:

```bash
# Purpose: inspect MTA-STS and DANE records for a lab domain (Ubuntu 24.04)
dig +short TXT _mta-sts.lab.local
dig +short TXT _smtp._tls.lab.local
dig +short TLSA _25._tcp.mail.lab.local
curl -sS https://mta-sts.lab.local/.well-known/mta-sts.txt
```

Expected output (illustrative) is a TXT string such as `"v=STSv1; id=20261124"`, a TLSRPT record with a `rua=mailto:` address, a TLSA record with four fields, and the policy file shown earlier. DNS TXT answers are unquoted differently by tool versions; parse accordingly.

On the sending MTA, the Postfix TLS security level controls behaviour:

```ini
# /etc/postfix/main.cf (lab extract)
smtp_tls_security_level = may
smtp_tls_CAfile = /etc/ssl/certs/lab-ca.pem
smtp_tls_loglevel = 1
```

`may` means opportunistic TLS: use it if offered, but allow plaintext. Values include `encrypt` (require TLS without authentication), `verify` (require TLS and a valid certificate), and `dane` (require DANE validation). Raising this setting to `verify` or `dane` before confirming that every peer supports it will stop mail delivery.

> [!warning]+ Access-affecting configuration
>
> Changing `smtp_tls_security_level` from `may` to `verify` or `dane`, or publishing an MTA-STS policy in `enforce` mode, can bounce or defer legitimate mail. Roll out with `testing` mode, read TLSRPT reports, keep a snapshot of `main.cf`, and roll back by restoring `may` or `mode: testing`. Never test enforcement against a production mail flow.

Verify the running configuration with `postfix check` for syntax and `postconf -n` for effective settings. After a change, send a test message between lab domains and confirm from the logs that TLS was negotiated and verified.

## Limitations and failure scenarios

- A stale TLSA record after certificate rotation breaks DANE delivery until the record is updated; publish the new record before switching certificates.
- MTA-STS `max_age` that is too long slows recovery from a bad policy; use a short value during rollout.
- An attacker who controls DNS for a domain without DNSSEC can still interfere with MTA-STS discovery.
- Opportunistic STARTTLS remains common, so a policy of requiring TLS for all inbound mail will cause legitimate senders to defer.
- SPF, DKIM, and DMARC do not protect against a compromised endpoint or a malicious insider.

## Deployment sequence and verification matrix

A transport policy should be rolled out in stages, because a single wrong setting can stop mail delivery.

1. Inventory all MX hosts and the certificates they present, including expiry dates.
2. Enable STARTTLS with a valid certificate on every MX host and confirm opportunistic TLS works with major peers.
3. Publish MTA-STS in `testing` mode with a short `max_age`, and publish the TLSRPT record so failures are reported.
4. Add TLSA records for domains that use DNSSEC, and verify the hashes against the deployed keys or certificates.
5. Read reports and logs, fix the peers that cannot comply, then move MTA-STS to `enforce`.
6. Continue to monitor reports, because peers and certificates change over time.

| Check | Command or source | Expected result |
|---|---|---|
| STARTTLS offered | `openssl s_client -starttls smtp` | TLS negotiated, verification 0 |
| MTA-STS record | `dig TXT _mta-sts.<domain>` | `v=STSv1; id=...` |
| MTA-STS policy | `curl https://mta-sts.<domain>/.well-known/mta-sts.txt` | version, mode, max_age, mx |
| DANE record | `dig TLSA _25._tcp.<mx>` | four fields matching the key |
| Reporting | `dig TXT _smtp._tls.<domain>` | `rua=mailto:` address |
| Enforcement | MTA log for a lab downgrade test | Deferred, not plaintext |

Message authentication is deployed in parallel but independently. SPF uses a TXT record such as `v=spf1 a mx -all`; DKIM publishes a public key at `<selector>._domainkey.<domain>`; DMARC publishes a policy at `_dmarc.<domain>` such as `v=DMARC1; p=none; rua=mailto:dmarc@lab.local`. DMARC should begin at `p=none` for reporting, then move to `quarantine` and `reject` only after the reports show that legitimate mail aligns. A domain that jumps straight to `reject` can lose legitimate mail from third-party senders that were never inventoried.

## Verification checklist

1. Confirm STARTTLS is advertised and the certificate validates.
2. Confirm the MTA-STS DNS record and HTTPS policy file agree.
3. Confirm TLSA records match the deployed certificate or key.
4. Confirm TLSRPT and DMARC reports arrive and are reviewed.
5. Confirm a downgrade attempt in the lab causes deferral when policy is enforced.
6. Confirm rollback restores delivery.

## References

- [RFC 3207: SMTP Service Extension for Secure SMTP over Transport Layer Security](https://www.rfc-editor.org/rfc/rfc3207) — IETF, February 2002. Accessed 2026-11-24.
- [RFC 8461: SMTP MTA Strict Transport Security (MTA-STS)](https://www.rfc-editor.org/rfc/rfc8461) — IETF, September 2018. Accessed 2026-11-24.
- [RFC 7672: SMTP Security via Opportunistic DNS-Based Authentication of Named Entities (DANE) TLS](https://www.rfc-editor.org/rfc/rfc7672) — IETF, October 2015. Accessed 2026-11-24.
- [RFC 8460: SMTP TLS Reporting](https://www.rfc-editor.org/rfc/rfc8460) — IETF, September 2018. Accessed 2026-11-24.
- [RFC 7208: Sender Policy Framework (SPF)](https://www.rfc-editor.org/rfc/rfc7208) — IETF, April 2014. Accessed 2026-11-24.
- [RFC 6376: DomainKeys Identified Mail (DKIM) Signatures](https://www.rfc-editor.org/rfc/rfc6376) — IETF, September 2011. Accessed 2026-11-24.
- [RFC 7489: Domain-based Message Authentication, Reporting, and Conformance (DMARC)](https://www.rfc-editor.org/rfc/rfc7489) — IETF, March 2015. Accessed 2026-11-24.
