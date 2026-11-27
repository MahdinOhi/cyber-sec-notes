---
title: openssl for Certificates
aliases:
  - OpenSSL Certificate Inspection
  - s_client Certificate Analysis
tags:
  - osint
  - tool
  - tls
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# openssl for Certificates

> [!info]+ Key idea
>
> OpenSSL can retrieve a public TLS certificate and print its fields. An analyst reads the subject, alternative names, issuer, validity dates and fingerprint to identify hostnames and prove what a server presented at a moment in time. A certificate is a public claim, not proof that a service is live or correctly operated.

Transport Layer Security, or TLS, is the protocol that encrypts web traffic and authenticates servers with certificates. The `openssl` command-line tool can connect to a TLS service and inspect the certificate it presents. This is a core skill in [[TLS-Certificate-Inspection]] and complements [[Certificate-Transparency]] and [[curl-for-Website-OSINT]]. This note explains the commands, the fields and the limits of certificate evidence.

## 1. Fundamentals: definition, purpose and importance

A TLS certificate is a public document that binds a name to a public key. A certificate authority, or CA, signs the document to state that it verified the name according to its rules. A browser trusts the certificate if the signer is in its trust store and the name matches the site.

The `openssl` tool is an open-source implementation of cryptographic protocols. Its `s_client` subcommand acts as a TLS client. Its `x509` subcommand parses and prints certificate data. Combined in a pipeline, they let an analyst retrieve and read a certificate without a browser.

Why does this matter in OSINT? Certificates reveal hostnames through subject alternative names, or SAN entries. A single certificate may list dozens of names, including staging hosts and legacy domains that are not linked from the website. The issuer reveals which CA the operator uses. The validity dates show when the certificate was issued and when it expires. The fingerprint allows exact comparison with a record from a transparency log.

Terminology. The subject is the name the certificate was issued to. The subject alternative name extension lists all names the certificate covers. The issuer is the CA that signed it. Not before and not after are the validity dates. A fingerprint is a hash of the whole certificate. Server Name Indication, or SNI, is a TLS extension that tells the server which hostname the client wants.

A basic retrieval command:

```bash
echo | openssl s_client -connect example.test:443 -servername example.test 2>/dev/null | openssl x509 -noout -subject -issuer -dates
```

Expected output shows subject, issuer and dates. Common errors include a connection timeout and a certificate verification failure.

## 2. Technical internals: TLS handshake and certificate fields

When `s_client` connects, it performs a TLS handshake. The client sends a hello message with supported versions and the SNI value. The server chooses a version and sends its certificate chain. The client can validate the chain against the local trust store. The `x509` command then parses the leaf certificate, which is the server's own certificate, and prints requested fields.

The SNI value matters. A server may host many sites on one address and choose a certificate based on SNI. If the analyst omits `-servername`, the server may return a default certificate that is unrelated to the target. Always set it to the hostname under investigation.

The most useful `x509` options follow. `-text` prints all extensions. `-noout` suppresses the encoded certificate block. `-subject` prints the subject. `-issuer` prints the issuer. `-dates` prints validity dates. `-ext subjectAltName` prints the SAN list. `-fingerprint -sha256` prints the SHA-256 fingerprint. `-pubkey` prints the public key.

The chain can be inspected with `s_client -showcerts`. The chain includes intermediate certificates sent by the server. The root is usually not sent. An analyst should not assume that the presented chain is complete or correct; validation by `openssl` with `-verify_return_error` gives a clearer answer.

Certificate Transparency logs record certificates at issuance. A log entry includes the certificate and a signed timestamp. Comparing a live certificate with a log entry can show when a hostname first appeared. See [[Certificate-Transparency]] for the log workflow.

The following flowchart shows the retrieval path.

```mermaid
flowchart TD
  A["Choose owned or authorized host"] --> B["s_client with SNI"]
  B --> C["Receive certificate chain"]
  C --> D["x509 parses leaf certificate"]
  D --> E["Read subject, SAN, issuer, dates"]
  E --> F["Compare with transparency log"]
  F --> G["Record with timestamp"]
```

The diagram shows that a live certificate is one observation and a log entry is another. Agreement makes a stronger record.

## 3. Verification and analysis: reliability and false positives

A live certificate proves only that a server presented that document to this client at this time. It does not prove that the server belongs to the domain owner. A content delivery network may present its own certificate. A misconfigured server may present a certificate for an unrelated name. A shared host may present a default certificate.

Common false positives include assuming that every SAN name is an active website, treating the subject common name as the only name in use, and reading a recent issue date as evidence of a new service. Certificates are routinely renewed, so a recent date usually reflects the renewal cycle, not a deployment.

Corroboration improves reliability. Compare SAN names with DNS answers from [[dig-Command]] and with [[Subdomain-Discovery]]. Compare the issuer and fingerprint with a transparency log entry. Compare the hostname with the canonical URL in [[Website-Metadata]]. Compare with an archived capture in [[Public-Web-Archives]] to see when a hostname was used for web content.

Confidence labels apply. Observed fact: the server presented a certificate with a specific fingerprint at a stated time. Source claim: the certificate asserts a name and issuer. Corroborated finding: the same fingerprint appears in a transparency log. Analytical assessment: the hostnames probably belong to one organization. Unverified assumption: every SAN name hosts a public site. Avoid the last one.

Ethical boundaries. Connecting to a public TLS service is direct collection and may be logged. Do it on owned or authorized hosts. Do not scan large address ranges to collect certificates. Do not use certificate data to locate private individuals. Respect rate limits and service terms.

## 4. Practical implementation: commands and code

Examples use an owned or authorized domain. All output shown is illustrative and was not captured in this environment. Commands are `NOT_TESTED`.

Retrieve and print the subject alternative names:

```bash
echo | openssl s_client -connect example.test:443 -servername example.test 2>/dev/null \
  | openssl x509 -noout -ext subjectAltName
```

The backslash continues the command on a new line. `2>/dev/null` hides handshake diagnostics. Expected output is a list of DNS names. Common errors include an empty list when the certificate has no SAN extension and a handshake failure.

Print the SHA-256 fingerprint:

```bash
echo | openssl s_client -connect example.test:443 -servername example.test 2>/dev/null \
  | openssl x509 -noout -fingerprint -sha256
```

The fingerprint is stable for one exact certificate and changes on renewal. Expected output is a colon-separated hex string. Use it to compare a live certificate with a log record.

Check the issuer and dates:

```bash
echo | openssl s_client -connect example.test:443 -servername example.test 2>/dev/null \
  | openssl x509 -noout -issuer -dates -serial
```

The serial number identifies the certificate within the CA's system. Expected output is three lines. Common errors include a missing date field on unusual certificates.

Inspect a saved certificate file:

```bash
openssl x509 -in certificate.pem -noout -text | head -n 60
```

The `-in` flag reads a file. `head` limits output. Expected output begins with the certificate version and serial number.

A Python script can parse saved certificate text for reporting. It reads a local file and performs no network access.

```python
from pathlib import Path

text = Path("certificate.txt").read_text(encoding="utf-8", errors="replace")
labels = ("Subject:", "Issuer:", "Not Before:", "Not After :")
for line in text.splitlines():
    if any(line.strip().startswith(label) for label in labels):
        print(line.strip())
```

The objective is to extract key fields from saved text. `startswith` tolerates the spacing used by OpenSSL. Expected output is up to four lines. Common errors include different spacing in newer OpenSSL versions. The limit is that text parsing is fragile; production tools use a certificate library.

## 5. Advanced: automation, OPSEC and enterprise self-audit

Automation should save the raw certificate in PEM format and record the retrieval time and SNI value. Store the fingerprint as the primary identifier. Compare fingerprints across runs; a change means renewal or replacement.

Multi-source workflows combine live certificates with transparency logs and DNS. A hostname that appears in a certificate but not in DNS may be staged or retired. A certificate issued before a domain registration change may reflect the previous operator. These are assessments that need corroboration.

Operational security is straightforward. A TLS connection reaches the target. Use a research network where policy allows and keep the number of connections small. Do not scan address ranges for certificates.

Enterprise self-audit uses OpenSSL to verify that public certificates cover the intended hostnames, that chains are complete and that expiry dates are tracked. A common failure is a forgotten hostname that is absent from the SAN list, which breaks access for some users. Another is an expired certificate on a legacy service.

Common mistakes and misconceptions. A valid certificate does not mean the site is safe. A SAN name does not guarantee a live service. `-k` hides verification errors. The subject common name is no longer the primary name field. Record these limits.

## 6. OpenSSL background

The OpenSSL project began in the late 1990s as an open implementation of SSL and TLS. It became the default cryptographic library on many systems. The command-line tool exposes most of the library's functions, including certificate retrieval and parsing. Its output format has changed across versions, so an analyst should record the version used.

## 7. Components and responsibilities

| Component | Role | Analyst value |
|---|---|---|
| `s_client` | Performs TLS handshake | Retrieves presented chain |
| SNI | Selects the site | Determines which certificate is returned |
| `x509` | Parses one certificate | Prints fields in readable form |
| Trust store | Holds trusted roots | Determines validation result |
| Transparency log | Records issuance | Provides historical evidence |

The table separates collection from interpretation. A certificate field is a claim; validation is a separate judgement.

## 8. Worked scenario

An analyst examines an owned domain. A live certificate shows three SAN names and a fingerprint. A transparency log contains the same fingerprint with an issuance date one week earlier. DNS answers for two of the three names; the third has no address record. The report records the fingerprint match as corroborated, the DNS absence as an observation, and makes no claim that the third name hosts a live service.

## Supplementary discussion

### Reading a full certificate

A full certificate text output is long. Read it in a fixed order. Start with version and serial number. Read the issuer and validity dates. Read the subject and then the subject alternative names. Read the public key algorithm and size. Finish with extensions such as key usage, extended key usage and basic constraints.

The subject alternative name list is usually the most useful field for OSINT. It may contain many names. Record them all, including names that are not currently used for web traffic.

### Certificate fields and meaning

| Field | Meaning | Evidence value |
|---|---|---|
| Serial number | CA-local identifier | High for matching records |
| Issuer | Signing authority | High for CA identification |
| Not before and not after | Validity window | High for the document |
| Subject alternative names | Covered names | High for names in certificate |
| Fingerprint | Hash of whole certificate | Strongest exact match |
| Signature algorithm | Signing method | Technical context |

### A longer worked case

An analyst retrieves a certificate from an owned host with the correct SNI value. The subject alternative names list three hostnames. The fingerprint matches a transparency log record from the previous week. Two of the names resolve in DNS. The third has no address record.

The analyst records the fingerprint match as corroborated because the log and the live server agree. The DNS results are recorded as current observations. The report states that the third name appears in the certificate but that no current address was found. It does not claim the name is inactive, because DNS coverage is incomplete.

A second connection without the SNI option returns a default certificate for a different name. The analyst records this as a configuration observation and keeps it separate from the target finding.

### Defensive perspective

Operators should track every public certificate and its expiry date. Confirm that all intended hostnames appear in the SAN list, that the chain served by the server is complete and that unused names are removed when they are no longer needed.

A valid certificate does not make a site safe. It confirms that a CA signed a name. Treat it as one layer of evidence, not a trust verdict.

## Glossary
- Leaf certificate: The certificate presented by the server itself.
- Subject alternative name: The extension listing all names a certificate covers.
- Issuer: The certificate authority that signed a certificate.
- Fingerprint: A hash of the whole certificate used for exact comparison.
- SNI: Server Name Indication, the extension that selects a site on a shared server.
- Chain: The leaf certificate plus intermediates sent by the server.
- Validity window: The period between the not before and not after dates.

## Review questions
1. Why set the SNI value?

   Answer: A shared server chooses a certificate based on the requested hostname.
2. Which field is best for exact comparison?

   Answer: The SHA-256 fingerprint.
3. Does a valid certificate prove a site is safe?

   Answer: No. It confirms that a CA signed a name.

## References

- [OpenSSL documentation — s_client](https://docs.openssl.org/master/man1/openssl-s_client/) — OpenSSL Project. Accessed 2026-11-27.
- [OpenSSL documentation — x509](https://docs.openssl.org/master/man1/openssl-x509/) — OpenSSL Project. Accessed 2026-11-27.
- [RFC 5280 — Internet X.509 Public Key Infrastructure Certificate](https://www.rfc-editor.org/rfc/rfc5280) — IETF. Accessed 2026-11-27.
- [RFC 6066 — TLS Extensions, including Server Name Indication](https://www.rfc-editor.org/rfc/rfc6066) — IETF. Accessed 2026-11-27.
- [Certificate Transparency](https://certificate.transparency.dev/) — CT project. Accessed 2026-11-27.
- [RFC 6962 — Certificate Transparency](https://www.rfc-editor.org/rfc/rfc6962) — IETF. Accessed 2026-11-27.
