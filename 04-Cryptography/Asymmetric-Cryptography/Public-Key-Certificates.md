---
title: Public-Key Certificates
aliases:
  - X.509 Certificate
  - Digital Certificate
tags:
  - cryptography
  - asymmetric
  - pki
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Public-Key Certificates

> [!info]+ Key idea
>
> A public-key certificate is a signed data structure that binds a public key to an identity and a set of permissions. X.509 certificates are the standard form used on the web, and validating them means checking signatures, names, dates, constraints, and revocation along a chain to a trusted root.

## What a certificate contains

An X.509 certificate is a structured object defined by ASN.1 and encoded using DER. RFC 5280 specifies the Internet profile. The main fields are the following.

| Field | Meaning |
|---|---|
| Version | The X.509 version, normally version 3 |
| Serial number | A unique identifier assigned by the issuing CA |
| Signature algorithm | The algorithm used to sign the certificate and any parameters |
| Issuer | The distinguished name of the CA that signed the certificate |
| Validity | The notBefore and notAfter timestamps defining the validity window |
| Subject | The distinguished name of the entity the certificate identifies |
| Subject Public Key Info | The algorithm identifier and the public key bits |
| Issuer Unique ID | An optional identifier, rarely used |
| Subject Unique ID | An optional identifier, rarely used |
| Extensions | Additional constraints and information, important in version 3 |
| Signature value | The CA's signature over the encoded certificate body |

The subject public key info is the payload that relying parties actually want. Everything else describes who is allowed to use that key, for what, and until when. The signature value is created by hashing the certificate body and signing the hash with the CA's private key. See [[Digital-Signatures]] and [[PEM-and-DER]] for the encoding details.

A certificate is public data. It contains no secret, and it is normally sent in clear text during a protocol handshake. Its integrity comes from the CA signature, not from encryption.

## Important X.509 extensions

Version 3 extensions carry most of the operational meaning of a modern certificate. A few of the most important are:

- Basic constraints: states whether the subject is a CA and, if so, the maximum path length of subordinate CAs. A leaf certificate must not be usable as a CA.
- Key usage: defines permitted operations such as digital signature, key encipherment, key agreement, certificate signing, and CRL signing.
- Extended key usage: refines usage for applications, for example server authentication, client authentication, code signing, or email protection.
- Subject alternative name: carries the DNS names, IP addresses, or email addresses that the certificate is valid for. Modern practice uses this extension instead of the subject common name for hostname checking.
- Authority key identifier and subject key identifier: identify the signing key and the subject key respectively, helping a relying party build a chain quickly.
- Certificate policies: identify the policy under which the certificate was issued.
- CRL distribution points and authority information access: point to revocation information and to the issuer's certificate.
- Name constraints: restrict the name space within which a CA may issue certificates, used mainly for constrained intermediates.
- Subject key identifier and authority key identifier are especially useful when a CA has several keys in service during a transition.

Extensions can be critical or non-critical. A relying party must understand and process every critical extension or reject the certificate. This rule prevents a certificate from relying on a constraint that the client ignores.

## Certificate chain validation

Validation is the process of deciding whether a certificate should be trusted for a particular use. The algorithm in RFC 5280 has several stages.

Path construction assembles the candidate chain. The relying party starts with the end-entity certificate and uses the authority key identifier and issuer name to find the issuing certificate, repeating until it reaches a certificate in its trust store. Servers usually send intermediate certificates with the leaf to make this step reliable.

Basic certificate processing then checks, for each certificate in the path:

- The signature verifies with the issuer's public key.
- The current time lies within the validity period.
- The certificate has not been revoked, or revocation status is acceptable under local policy.
- The issuer name of the certificate matches the subject name of the supposed issuer.

Constraint processing enforces the rules carried in extensions:

- Basic constraints allow a certificate to issue certificates only if the CA flag is set.
- Path length constraints limit how many CAs may appear below a given CA.
- Key usage must permit certificate signing for a CA and the requested operation for the leaf.
- Name constraints must be respected by all certificates below the constrained CA.
- Unknown critical extensions cause rejection.

Application checks are the final stage. The relying party verifies that the subject alternative name matches the hostname it intended to contact, that the extended key usage includes the intended purpose, and that any application-specific policy is satisfied. A valid certificate for the wrong hostname is not usable.

```mermaid
flowchart TD
    LEAF["Received end entity certificate"] --> BUILD["Build path using issuer names and key identifiers"]
    BUILD --> ROOTCHECK["Reach a locally trusted root or reject"]
    ROOTCHECK --> SIG["Verify each signature from the leaf upward"]
    SIG --> TIME["Check validity dates for every certificate"]
    TIME --> REV["Check revocation status"]
    REV --> CONSTR["Check basic constraints, key usage, path length and name constraints"]
    CONSTR --> CRIT["Reject unknown critical extensions"]
    CRIT --> HOST["Check hostname against subject alternative name"]
    HOST --> PURPOSE["Check extended key usage for the intended purpose"]
    PURPOSE --> TRUST["Certificate accepted for this connection"]
```

Validation is deliberately conservative. Any failure at any stage should cause the certificate to be rejected. Real clients differ in how strictly they implement each stage, and those differences have caused security incidents; see [[Certificate-Validation-Failures]] in the attacks module.

## Certificate requests

A certificate signing request, or CSR, is created by the party that wants a certificate. It contains the public key, the requested subject name and extensions, and a signature made with the corresponding private key. The signature proves that the requester holds the private key, which prevents someone from obtaining a certificate for a key they do not control.

The most common CSR format is PKCS #10, defined in RFC 2986. The following OpenSSL commands generate a key and a request, then display the request for inspection.

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:3072 -out server.key
openssl req -new -key server.key -out server.csr \
  -subj "/CN=www.example.test" \
  -addext "subjectAltName=DNS:www.example.test"
openssl req -in server.csr -noout -text
```

These commands are intended for a local lab using the reserved `.test` domain. The first command generates a 3072-bit RSA private key. The second builds a PKCS #10 request with a common name and a subject alternative name. The third prints the request in readable form so the names and public key can be checked before submission.

A common error is omitting the subject alternative name extension. Modern clients ignore the common name for hostname checks, so a certificate issued from such a request will fail validation. Another error is generating the key on the CA rather than the subscriber, which exposes the private key to the CA.

## Inspecting a certificate

The following Python example loads a DER-encoded certificate and prints selected fields using the `cryptography` library.

```python
from datetime import datetime, timedelta, timezone
from pathlib import Path
from cryptography import x509
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import rsa
from cryptography.x509.oid import NameOID

# Lab setup: create a self-signed certificate and save it as DER.
key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
name = x509.Name([x509.NameAttribute(NameOID.COMMON_NAME, "www.example.test")])
now = datetime.now(timezone.utc)
certificate = (
    x509.CertificateBuilder()
    .subject_name(name)
    .issuer_name(name)
    .public_key(key.public_key())
    .serial_number(x509.random_serial_number())
    .not_valid_before(now)
    .not_valid_after(now + timedelta(days=1))
    .add_extension(
        x509.SubjectAlternativeName([x509.DNSName("www.example.test")]),
        critical=False,
    )
    .sign(key, hashes.SHA256())
)
Path("server.cer").write_bytes(
    certificate.public_bytes(serialization.Encoding.DER)
)

# Inspection: load the DER file and print the fields a relying party sees.
der = Path("server.cer").read_bytes()
cert = x509.load_der_x509_certificate(der)

print("subject:", cert.subject.rfc4514_string())
print("issuer:", cert.issuer.rfc4514_string())
print("serial:", cert.serial_number)
print("not before:", cert.not_valid_before_utc)
print("not after:", cert.not_valid_after_utc)
print("public key bits:", cert.public_key().key_size)
print("sha256 fingerprint:", cert.fingerprint(hashes.SHA256()).hex())

san = cert.extensions.get_extension_for_class(x509.SubjectAlternativeName)
print("DNS names:", san.value.get_values_for_type(x509.DNSName))
```

Objective: show the fields a relying party examines and how to access them programmatically.

Dependencies: Python 3.11 or later with `pip install cryptography`. The example creates its own `server.cer` file in the current directory, so no external certificate is needed.

Important parts: the first section generates a self-signed lab certificate with a subject alternative name and writes it as DER; `load_der_x509_certificate` then parses that binary form, and for PEM files you would use `load_pem_x509_certificate`. The fingerprint is the hash of the whole certificate and provides a compact identifier for comparison. Accessing an extension that is absent raises an exception, so production code should check `x509.ExtensionNotFound`.

Expected output: the subject, issuer, serial number, validity window, key size, fingerprint, and DNS names of the certificate.

Security properties: this code only inspects data. It does not validate a chain, check revocation, or verify that the certificate matches a hostname; a separate verification routine is required. Production limitations: the example assumes the file is trustworthy, and arbitrary certificates should be parsed with care.

## Self-signed certificates and trust anchors

A self-signed certificate is signed with the same private key whose public key it contains. It provides no third-party identity assurance, but it is exactly how a root CA certificate is represented. The difference is context: a root certificate is trusted because it was distributed out of band with an operating system or browser, while a self-signed certificate presented by an unknown server has no such basis.

In a lab, self-signed certificates are useful for testing TLS without a public CA. They should never be accepted in production by disabling verification, because doing so removes protection against man-in-the-middle attacks. Proper lab practice is to generate a small private CA, install its root as a trust anchor in the test client, and leave all validation checks enabled.

## Certificate transparency and fingerprints

Certificate transparency logs provide an append-only public record of issued certificates. Browsers require publicly trusted TLS certificates to be logged, and monitors can watch for certificates issued for domains they control. This does not prevent mis-issuance by a compromised CA in real time, but it makes it visible quickly.

A certificate fingerprint, the hash of its DER encoding, is a convenient short identifier. Pinning an expected fingerprint or public key can defend against mis-issuance, but it complicates rotation and can cause outages if not managed carefully. See Module 5 for certificate pinning.

## Alternative certificate models

The Web of Trust used by OpenPGP does not use X.509 certificates. Instead, users sign each other's public keys, and a verifier decides whether to trust a key based on the signatures and on locally configured trust levels. This model avoids central CAs but requires users to make trust decisions and to attend key-signing events or obtain signatures from people they trust. It remains useful in email and software release signing, where a decentralized trust model is desirable.

## Summary

An X.509 certificate binds a public key to a subject, an issuer, a validity period, and a set of extensions that control how the key may be used. Chain validation verifies signatures, dates, revocation, constraints, and application-specific checks such as hostname matching. Certificates are requested with PKCS #10 and encoded in DER or PEM. Certificate transparency and fingerprints add detection and pinning options. The next notes move from certificates to the formats used to store keys and other cryptographic objects.

## References

- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and CRL Profile](https://www.rfc-editor.org/rfc/rfc5280) — D. Cooper et al., IETF, 2008. Accessed 2026-11-24.
- [RFC 2986: PKCS #10 Certification Request Syntax Specification](https://www.rfc-editor.org/rfc/rfc2986) — M. Nystrom and B. Kaliski, IETF, 2000. Accessed 2026-11-24.
- [RFC 6962: Certificate Transparency](https://www.rfc-editor.org/rfc/rfc6962) — B. Laurie, A. Langley, and E. Kasper, IETF, 2013. Accessed 2026-11-24.
- [RFC 4880: OpenPGP Message Format](https://www.rfc-editor.org/rfc/rfc4880) — J. Callas et al., IETF, 2007. Accessed 2026-11-24.
- [Python cryptography documentation: X.509](https://cryptography.io/en/latest/x509/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [OpenSSL command documentation](https://docs.openssl.org/master/man1/openssl-req/) — OpenSSL Project, current. Accessed 2026-11-24.
