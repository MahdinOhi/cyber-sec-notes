---
title: Hostname Verification and Revocation
aliases:
  - Hostname Verification and Certificate Revocation
  - SAN Matching and OCSP
tags:
  - web-security
  - web-fundamentals
  - pki
  - certificates
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Hostname Verification and Revocation

> [!info]+ Key idea
>
> A valid certificate chain proves that a certificate was issued by a trusted authority, but it does not prove the certificate belongs to the hostname you visited. Hostname verification matches the URL host to the certificate's subject alternative name. Revocation checking then asks whether that certificate was cancelled before its expiry.

## 1. Introduction and Fundamentals

Two questions remain after a chain is validated. First, is this certificate for the site I intended to reach? Second, has the certificate been cancelled? The answers come from hostname verification and revocation checking.

Hostname verification is the process of comparing the hostname in a URL with the identity recorded in the certificate. Without it, any valid certificate for any domain could be used to impersonate any site. An attacker could obtain a legitimate certificate for a domain they own and present it when a user visits a bank, and the chain would still validate. Hostname verification closes that gap.

Revocation is the cancellation of a certificate before its normal expiry. A certificate may need revocation if its private key is stolen, if it was issued incorrectly, or if the subscriber no longer controls the domain. Revocation checking is the process of discovering that cancellation.

The common name field was historically used for hostname verification, but it is now deprecated. The subject alternative name, abbreviated SAN, extension is authoritative. It can hold DNS names, IP addresses, and other identity types in one certificate.

Key terms include SAN (subject alternative name, the extension that lists identities), wildcard (a SAN entry with an asterisk that matches one label), CRL (Certificate Revocation List, a published list of revoked serial numbers), OCSP (Online Certificate Status Protocol, a request and response protocol for revocation status), and OCSP stapling (a mechanism where the server delivers a cached OCSP response during the handshake).

## 2. Hostname Verification Rules

The client compares the hostname it requested with each entry in the SAN extension. The comparison follows rules defined by RFC 6125 and implemented by browser and library vendors.

A exact DNS name matches when the strings are identical, ignoring case. The entry `www.example.com` matches that host and no other. A wildcard entry matches exactly one label. The entry `*.example.com` matches `www.example.com` and `mail.example.com` but not `example.com` itself and not `a.b.example.com`. A wildcard must be the leftmost label; an entry such as `www.*.example.com` is not valid.

An IP address must appear as an IP-type SAN entry. A DNS entry containing digits and dots does not authorize an IP address. A trailing dot in a hostname may be handled differently across clients, which is a known source of inconsistency.

The following diagram shows the decision path for hostname verification.

```mermaid
flowchart TD
  A["Requested hostname from URL"] --> B["Read SAN extension"]
  B --> C{"Exact DNS entry matches?"}
  C -->|"Yes"| D["Hostname accepted"]
  C -->|"No"| E{"Wildcard entry matches one label?"}
  E -->|"Yes"| D
  E -->|"No"| F{"IP entry matches?"}
  F -->|"Yes"| D
  F -->|"No"| G["Reject: hostname mismatch"]
```

In the diagram, the client first looks for an exact match, then a valid wildcard match, then an IP match. If none succeeds, the connection is rejected even though the chain may be perfectly valid.

## 3. Revocation Mechanisms

### 3.1 Certificate Revocation Lists

A Certificate Revocation List is a periodically published document listing the serial numbers of revoked certificates, signed by the CA. A client downloads the list and checks whether the serial number of the certificate under inspection appears in it. Drawbacks are size and freshness. Large CRLs are slow to download, and the update interval leaves a window in which a newly revoked certificate is still accepted.

### 3.2 Online Certificate Status Protocol

OCSP lets a client ask a server whether one specific certificate is revoked. The response is much smaller than a full list and can be more current. The drawback is privacy and reliability: the client contacts a third party, revealing which site it is visiting, and the check adds latency. If the OCSP server is unreachable, the client must decide whether to accept or reject.

### 3.3 OCSP Stapling

OCSP stapling moves the check to the server. The server obtains a time-stamped OCSP response from the CA and includes it, or staples it, in the TLS handshake. The client validates the response without contacting the CA. This improves privacy and latency. A related feature, OCSP Must-Staple, is a certificate extension that requires a stapled response, so a missing response causes rejection.

### 3.4 Soft Fail and Hard Fail

Soft fail means accepting the certificate when revocation status cannot be determined. Most browsers choose soft fail because revocation infrastructure is unreliable and hard fail would cause frequent outages. Hard fail means rejecting the certificate when status is unknown. It is stricter but operationally risky. Security applications may choose hard fail when they control the revocation service.

## 4. Security Analysis

### 4.1 Threats

The main threat in hostname verification is impersonation with a valid certificate for a different name. Attackers also exploit common mistakes such as accepting a wildcard that matches too broadly or comparing hostnames after insufficient normalization. Homograph attacks use Unicode characters that look like Latin letters to craft deceptive domains, but the certificate must still match the deceptive domain, so hostname verification works as designed; the deception is in the user interface.

The main threat in revocation is a stolen key. If an attacker steals a private key, they can impersonate the site until the certificate is revoked and clients learn about it. A long revocation window is therefore dangerous.

### 4.2 Limitations

Revocation checking is widely considered the weakest part of the web PKI. Soft fail means attackers can sometimes block revocation checks. CRLs can be large and stale. OCSP introduces a third-party dependency. These limitations motivated the development of Certificate Transparency and short certificate lifetimes, which reduce reliance on revocation.

### 4.3 Detection and Mitigation

Defenders verify hostname matching with `openssl` and browser tools. They monitor Certificate Transparency logs for unexpected certificates. They configure OCSP stapling and enable Must-Staple where support allows. They keep certificate lifetimes short so that a revoked certificate expires quickly.

## 5. Practical Implementation

### 5.1 Checking Hostname Entries

The following safe command prints the SAN extension of a certificate.

```bash
openssl x509 -in /lab/leaf.pem -noout -ext subjectAltName
```

Purpose: read the DNS and IP entries that a client will use for hostname verification. The `-in` flag names the certificate file. `-noout` suppresses encoded output. `-ext subjectAltName` requests that extension. Dependencies: OpenSSL and a lab PEM certificate. Expected output lists entries such as `DNS:example.com` and `DNS:*.example.com`. This output is illustrative. Common error: an older certificate with no SAN extension produces no output; modern clients reject it. Verification: compare each entry with the URL hostname using the wildcard rules above.

### 5.2 Testing Hostname Mismatch with curl

This command forces a hostname for certificate checking.

```bash
curl --resolve www.example.com:443:127.0.0.1 --cacert /lab/ca.pem https://www.example.com/
```

Purpose: connect to a local server while telling curl that the hostname is `www.example.com`, so the certificate is checked against that name. The `--resolve` flag maps a hostname and port to an address. `--cacert` supplies the lab CA for chain validation. Dependencies: curl, a lab server on port 443, and a lab CA file. Expected behavior: success when the certificate SAN includes `www.example.com`, and a hostname mismatch error otherwise. Common error: omitting `--cacert` causes an untrusted root error. Verification: change the hostname to one not in the SAN and confirm the error.

### 5.3 Checking an OCSP Response

This command queries an OCSP responder for a certificate's status.

```bash
openssl ocsp -issuer /lab/intermediate.pem -cert /lab/leaf.pem -url http://127.0.0.1:8080/ocsp -resp_text
```

Purpose: ask a local OCSP responder whether the leaf certificate is revoked. `-issuer` supplies the issuing certificate. `-cert` names the certificate under test. `-url` gives the responder address on localhost. `-resp_text` prints the decoded response. Dependencies: OpenSSL and a lab OCSP responder. Expected output includes a line such as `Cert Status: good` or `Cert Status: revoked`. This output is illustrative. Common error: a connection failure means the responder is not running. Verification: revoke the lab certificate and confirm the status changes.

### 5.4 A Vulnerable and Secure Python Hostname Check

The vulnerable example disables hostname verification while keeping the rest of TLS.

```python
import http.client
import ssl

context = ssl.create_default_context()
context.check_hostname = False  # Vulnerable: any valid certificate is accepted
conn = http.client.HTTPSConnection("localhost", 8443, context=context)
conn.request("GET", "/")
```

The secure example keeps hostname checking on.

```python
import http.client
import ssl

context = ssl.create_default_context()
conn = http.client.HTTPSConnection("localhost", 8443, context=context)
conn.request("GET", "/")
```

Purpose: show that `check_hostname` is essential even when chain validation works. Disabling it lets a certificate for another host be accepted. Note that turning off `check_hostname` also requires `verify_mode` to be changed in some Python versions, which further weakens the client; do not do this outside a lab. Dependencies: Python 3.7 or newer and a lab server. Expected behavior: the secure version rejects a certificate whose SAN does not include `localhost`. Common error: using an IP address in the URL when the certificate only lists a DNS name. Verification: issue two lab certificates and confirm only the matching one succeeds.

## 6. Advanced Topics

### 6.1 Name Constraints in Practice

Name constraints in a CA certificate limit which hostnames it may issue for. This reduces the damage if an intermediate is compromised. Browser support for name constraints has improved over time, and modern validation enforces them.

### 6.2 Certificate Transparency as a Substitute Signal

Because revocation is unreliable, browsers increasingly depend on Certificate Transparency and short lifetimes. A misissued certificate appears in a public log and can be detected by the domain owner. This does not replace revocation but reduces the window of abuse.

### 6.3 Internationalized Domain Names

Hostnames with non-ASCII characters are encoded using a rule called IDNA (Internationalized Domain Names in Applications), which converts them to an ASCII form beginning with `xn--`. Verification must operate on the encoded form. Different clients historically handled this differently, so internationalized domains need careful testing.

## 7. Common Mistakes and Misconceptions

Believing that a matching common name is enough is outdated. The SAN extension is required.

Thinking a wildcard covers unlimited subdomains is wrong. It matches one label only.

Assuming revocation always works is incorrect. Soft fail means unavailable revocation services can be bypassed.

Disabling hostname checks to fix a development error is dangerous and often becomes permanent. Fix the certificate or the URL instead.

## 8. Worked Examples and Edge Cases

This section tests hostname rules against concrete names and shows how to interpret revocation responses.

### 8.1 Wildcard Matching Table

| Certificate SAN | Requested host | Result | Reason |
|---|---|---|---|
| www.example.com | www.example.com | Match | Exact DNS entry |
| www.example.com | example.com | Fail | Different name |
| *.example.com | mail.example.com | Match | One label substituted |
| *.example.com | example.com | Fail | No label to substitute |
| *.example.com | a.b.example.com | Fail | Two labels, wildcard covers one |
| 192.0.2.10 as IP SAN | 192.0.2.10 | Match | IP-type entry |
| 192.0.2.10 as DNS SAN | 192.0.2.10 | Fail | DNS entry cannot authorize an IP |

The wildcard covers exactly one label. This rule surprises many students. A certificate for `*.example.com` does not cover the apex domain `example.com`, so operators must list both names explicitly.

### 8.2 Testing Matches Locally

The following Python example tests a hostname against SAN entries with the single-label wildcard rule.

```python
from fnmatch import fnmatchcase

def matches(host, san):
    if san.startswith("*."):
        suffix = san[2:]
        return host.endswith("." + suffix) and host.count(".") == suffix.count(".") + 1
    return fnmatchcase(host, san)

for san in ["www.example.com", "*.example.com"]:
    for host in ["www.example.com", "example.com", "a.b.example.com"]:
        print(san, host, matches(host, san))
```

Purpose: demonstrate exact and wildcard matching in a small function. `fnmatchcase` performs case-sensitive comparison for exact entries. The wildcard branch checks the suffix and counts dots to enforce the one-label rule. Dependencies: Python 3. Expected output is illustrative boolean values. Security implication: real clients use additional normalization rules, so this function teaches the concept but must not be used in production validation. Common error: using a naive substring match, which accepts `notexample.com` for `example.com`. Verification: add the `notexample.com` case and confirm it fails.

### 8.3 Interpreting an OCSP Response

```bash
openssl ocsp -issuer /lab/intermediate.pem -cert /lab/leaf.pem -url http://127.0.0.1:8080/ocsp -resp_text
```

Purpose: ask a lab OCSP responder for the status of a certificate. `-issuer` names the issuing certificate. `-cert` names the certificate under test. `-url` points at the responder. `-resp_text` decodes the reply. Expected output includes `Cert Status: good`, `revoked`, or `unknown`. This output is illustrative. Common error: an unreachable responder produces a connection error, which clients typically treat as a soft failure. Verification: revoke the lab certificate and confirm the status changes to `revoked`.

### 8.4 A Vulnerable and Secure Hostname Configuration

A certificate that lists only an internal name fails public hostname checks.

```text
Vulnerable: subjectAltName=DNS:web01.internal
```

A certificate that lists the public hostname and all aliases passes.

```text
Secure: subjectAltName=DNS:www.example.com,DNS:example.com
```

Purpose: show that every name users may type must appear in the SAN extension. Security implication: a missing alias causes outages for legitimate users and pushes them toward ignoring warnings. Verification: use `openssl x509 -ext subjectAltName` to confirm every alias is present.

> [!note]+ Revocation status is a snapshot
>
> An OCSP response has a validity window. A certificate marked good at one moment can be revoked later. Short certificate lifetimes reduce the size of that gap.

## 9. Summary

Hostname verification compares the URL host with the certificate's SAN entries using exact, wildcard, and IP rules. Revocation checking uses CRLs or OCSP to learn whether a certificate was cancelled, with OCSP stapling improving privacy and speed. Soft fail makes revocation imperfect, so short lifetimes and Certificate Transparency provide additional defense. Developers must leave hostname verification enabled and use the correct certificate for the address.

## References

- [RFC 6125: Representation and Verification of Domain-Based Application Service Identity within Internet Public Key Infrastructure Using X.509 Certificates](https://www.rfc-editor.org/rfc/rfc6125) — IETF. 2011. Accessed 2026-11-26.
- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List Profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF. 2008. Accessed 2026-11-26.
- [RFC 6960: Online Certificate Status Protocol (OCSP)](https://www.rfc-editor.org/rfc/rfc6960) — IETF. 2013. Accessed 2026-11-26.
- [RFC 6066: TLS Extensions, including OCSP stapling](https://www.rfc-editor.org/rfc/rfc6066) — IETF. 2011. Accessed 2026-11-26.
- [RFC 7633: X.509v3 Extension for OCSP Must-Staple](https://www.rfc-editor.org/rfc/rfc7633) — IETF. 2015. Accessed 2026-11-26.
- [OpenSSL ocsp documentation](https://docs.openssl.org/master/man1/openssl-ocsp/) — OpenSSL Project. Accessed 2026-11-26.
