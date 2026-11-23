---
title: "Certificate Inspection"
aliases:
  - Python X.509 Certificate Inspection Lab
  - Self-Signed Certificate Fields
tags:
  - cryptography
  - python
  - pki
  - certificates
  - lab
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Certificate Inspection

> [!info]+ Key idea
>
> An X.509 certificate binds an identity to a public key and is signed by an issuer. This lab generates a local self-signed certificate and parses it field by field with the `cryptography` library, so you can see subject, issuer, validity, extensions, and signature algorithm without trusting a remote site.

> [!warning+] Local lab certificate only
>
> The certificate is self-signed with a throwaway key and names `lab.local`. It proves nothing about identity on a public network. Real trust requires a validated chain to a trusted root, as described in [[Certificate-Verification]] and [[Public-Key-Infrastructure]].

## Lab Title

Certificate Inspection — generating a self-signed X.509 certificate and reading its fields and extensions programmatically.

## Objective

By the end of this lab you will be able to:

1. Generate a self-signed certificate with `cryptography`.
2. Serialise it to PEM and parse it back with `x509.load_pem_x509_certificate`.
3. Read subject, issuer, serial number, validity window, and version.
4. Inspect the public key type and size.
5. Read Subject Alternative Name, Basic Constraints, and Key Usage extensions.
6. Explain how inspection differs from validation.

## Difficulty

Intermediate. You need [[Public-Key-Certificates]] and [[PEM-and-DER]].

## Learning Outcomes

After completing this lab you can:

- Describe the main fields of an X.509 version 3 certificate.
- Explain why the Subject Alternative Name extension matters more than the common name.
- Distinguish a CA certificate from an end-entity certificate using Basic Constraints.
- Explain what Key Usage and Extended Key Usage restrict.
- State why parsing a certificate does not establish trust.

## Prerequisites

- [[Public-Key-Certificates]], [[Certificate-Authorities]], [[PEM-and-DER]], [[Public-Key-Infrastructure]].
- [[RSA-Digital-Signatures]] for the signature algorithm background.
- Python 3.11+ with `cryptography` installed.

## Required Software

- Python 3.11+.
- `cryptography` version 42 or newer.
- Optional: OpenSSL CLI for a cross-check with `openssl x509 -text`.

## Environment Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install "cryptography>=42"
```

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install "cryptography>=42"
```

Validated with cryptography 50.0.0.

## Initial State

A fresh directory with an active environment. No certificate or key exists. The script creates them in memory, prints the parsed fields, and does not write files.

## Step-by-Step Procedure

1. Confirm the environment and library version.
2. Create `certificate_inspection.py` with the code below.
3. Run it and identify each printed field.
4. Confirm subject and issuer are identical, proving the certificate is self-signed.
5. Confirm the SAN extension contains `lab.local`.
6. Complete verification and cleanup.

## Commands and Code

```python
"""Local X.509 certificate generation and inspection lab."""

import datetime

from cryptography import x509
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import rsa
from cryptography.x509.oid import ExtensionOID, NameOID


def make_certificate() -> tuple[x509.Certificate, bytes]:
    """Create a self-signed lab certificate and return it with its PEM bytes."""
    key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
    subject = x509.Name([
        x509.NameAttribute(NameOID.COMMON_NAME, "lab.local"),
        x509.NameAttribute(NameOID.ORGANIZATION_NAME, "Crypto Lab"),
    ])
    now = datetime.datetime.now(datetime.timezone.utc)
    cert = (
        x509.CertificateBuilder()
        .subject_name(subject)
        .issuer_name(subject)
        .public_key(key.public_key())
        .serial_number(x509.random_serial_number())
        .not_valid_before(now - datetime.timedelta(days=1))
        .not_valid_after(now + datetime.timedelta(days=7))
        .add_extension(
            x509.SubjectAlternativeName([x509.DNSName("lab.local")]),
            critical=False,
        )
        .add_extension(x509.BasicConstraints(ca=False, path_length=None), critical=True)
        .add_extension(
            x509.KeyUsage(
                digital_signature=True,
                content_commitment=False,
                key_encipherment=True,
                data_encipherment=False,
                key_agreement=False,
                key_cert_sign=False,
                crl_sign=False,
                encipher_only=False,
                decipher_only=False,
            ),
            critical=True,
        )
        .sign(key, hashes.SHA256())
    )
    return cert, cert.public_bytes(serialization.Encoding.PEM)


def inspect(pem: bytes) -> None:
    """Parse PEM bytes and print the key certificate fields."""
    cert = x509.load_pem_x509_certificate(pem)
    print("Certificate inspection (local self-signed lab certificate)")
    print("  version:", cert.version)
    print("  subject:", cert.subject.rfc4514_string())
    print("  issuer:", cert.issuer.rfc4514_string())
    print("  self-signed:", cert.subject == cert.issuer)
    print("  serial number bit length:", cert.serial_number.bit_length())
    print("  signature algorithm:", cert.signature_algorithm_oid._name)
    print("  public key type:", type(cert.public_key()).__name__)
    print("  public key size:", cert.public_key().key_size, "bits")
    print("  valid for days:", (cert.not_valid_after_utc - cert.not_valid_before_utc).days)
    san = cert.extensions.get_extension_for_oid(ExtensionOID.SUBJECT_ALTERNATIVE_NAME)
    print("  SAN DNS names:", san.value.get_values_for_type(x509.DNSName))
    bc = cert.extensions.get_extension_for_oid(ExtensionOID.BASIC_CONSTRAINTS)
    print("  BasicConstraints ca:", bc.value.ca)
    ku = cert.extensions.get_extension_for_oid(ExtensionOID.KEY_USAGE)
    print("  KeyUsage digital_signature:", ku.value.digital_signature)
    print("  KeyUsage key_encipherment:", ku.value.key_encipherment)


def main() -> None:
    _, pem = make_certificate()
    inspect(pem)
    print("\nPEM header:", pem.decode().splitlines()[0])


if __name__ == "__main__":
    main()
```

Line-by-line notes on the important parts:

- `x509.CertificateBuilder` assembles the certificate. Setting issuer equal to subject makes it self-signed.
- `serial_number(x509.random_serial_number())` uses a secure random 159-bit positive integer, as required for publicly issued certificates.
- `not_valid_before` and `not_valid_after` define a one-week lab window. Real certificates have strict validity policies.
- `SubjectAlternativeName` holds DNS names. Modern clients ignore the common name for hostname checks and require the SAN extension.
- `BasicConstraints(ca=False)` marks this as an end-entity certificate, not a CA. A CA certificate would set `ca=True` and a path length.
- `KeyUsage` restricts what the key may do. Here it may sign and encipher but not sign other certificates.
- `.sign(key, hashes.SHA256())` self-signs with the generated RSA key. The signature covers the entire certificate structure.

Run it:

```bash
python certificate_inspection.py
```

To cross-check with OpenSSL, first write the PEM to a file in your own copy of the script, then run:

```bash
openssl x509 -in lab_cert.pem -noout -text
```

## Expected Output

Illustrative output from Python 3.13 with cryptography 50.0.0 follows. The serial number is random and deliberately omitted; all other values are stable for the code shown.

```text
Certificate inspection (local self-signed lab certificate)
  version: Version.v3
  subject: O=Crypto Lab,CN=lab.local
  issuer: O=Crypto Lab,CN=lab.local
  self-signed: True
  serial number bit length: 159
  signature algorithm: sha256WithRSAEncryption
  public key type: RSAPublicKey
  public key size: 2048 bits
  valid for days: 8
  SAN DNS names: ['lab.local']
  BasicConstraints ca: False
  KeyUsage digital_signature: True
  KeyUsage key_encipherment: True

PEM header: -----BEGIN CERTIFICATE-----
```

The validity window is eight days because the script sets the start one day in the past and the end seven days in the future.

## Technical Explanation

An X.509 certificate is a signed data structure containing a version, serial number, signature algorithm identifier, issuer name, validity period, subject name, subject public key information, and optional extensions. Version 3 introduced extensions, which is why they carry most of the operational meaning today.

Inspection is not validation. Reading fields tells you what the certificate claims. Validation answers whether those claims are trustworthy by building a chain to a trusted root, checking signatures, validity dates, revocation status, name constraints, and the requested purpose. That process is implemented in [[Certificate-Verification]] and used by every TLS client.

The Subject Alternative Name extension replaced the common name for hostname verification. A certificate whose SAN does not contain the requested hostname must be rejected, even if the common name matches. This is a common source of real-world certificate errors.

Basic Constraints and Key Usage prevent a leaf certificate from acting as a CA. Without them, an attacker who obtains a leaf key might issue convincing subordinate certificates. Critical extensions must be understood and honoured by the verifier.

The most common extensions and their practical meaning are:

| Extension | Purpose | Typical setting for a web server |
|---|---|---|
| Subject Alternative Name | Hostnames the certificate is valid for | DNS names of the service |
| Basic Constraints | Whether the key may sign certificates | `ca=False` |
| Key Usage | Allowed operations for the key | digital signature, key encipherment |
| Extended Key Usage | Allowed application purposes | server authentication |
| Authority Key Identifier | Identifies the issuer key | Present on issued certificates |
| Subject Key Identifier | Identifies this key | Present on CA certificates |

A verifier must check that an extension marked critical is understood; if it is not, the certificate must be rejected. The library does not make that policy decision for you when you only parse a certificate, which is another reason inspection is not validation.

## Mathematical Explanation

A certificate signature is produced over the DER encoding of the to-be-signed structure $T$:

$$S = \text{Sign}_{K_{\text{issuer}}}(\text{SHA256}(T))$$

Define the variables:

- $T$ is the DER-encoded certificate body excluding the signature.
- $K_{\text{issuer}}$ is the issuer's private key.
- $S$ is the signature value stored in the certificate.

A verifier recomputes $\text{SHA256}(T)$ and checks $S$ with the issuer's public key. For RSA with PKCS#1 v1.5, this verifies that $S^e \bmod n$ matches the encoded digest. For the lab certificate, subject and issuer are the same, so the same key signs and verifies.

The serial number is a 159-bit positive integer generated randomly. Its role is uniqueness, not secrecy. Validity is expressed as two UTC timestamps; the parser converts them to timezone-aware datetimes through `not_valid_before_utc` and `not_valid_after_utc`.

Extensions are encoded with object identifiers. For example, Subject Alternative Name uses the OID 2.5.29.17, Basic Constraints 2.5.29.19, and Key Usage 2.5.29.15. The library resolves these through `ExtensionOID`.

## Security Analysis

A self-signed certificate provides no identity assurance. An attacker can generate an identical-looking certificate for any name. It is useful only for local labs, development servers, and pinning exercises where the key is deliberately trusted out of band.

Parsing untrusted certificates must be done with a maintained library. Hand-written ASN.1 parsers have produced numerous vulnerabilities, including buffer overflows and type confusion. The `cryptography` library performs strict DER decoding and rejects malformed encodings.

Certificate lifetimes matter. Long-lived certificates increase exposure if a key is stolen. Short lifetimes, automated renewal, and revocation checking are standard mitigations, as discussed in `Practical-Implementations/Key-Management/Key-Expiration.md` and `Practical-Implementations/Key-Management/Key-Revocation.md`.

In a real TLS connection, hostname verification is as important as chain validation. A valid certificate for the wrong hostname must be rejected; this is what stops a valid certificate for one site being reused for another.

## Verification

1. Confirm `subject` and `issuer` are identical and `self-signed` is `True`.
2. Confirm the serial number bit length is 159.
3. Confirm the signature algorithm is `sha256WithRSAEncryption`.
4. Confirm the public key is 2048 bits.
5. Confirm the SAN contains exactly `lab.local`.
6. Confirm `BasicConstraints ca` is `False`.
7. Confirm both Key Usage flags printed are `True`.

## Common Errors

- Confusing inspection with validation and treating parsed fields as trusted.
- Expecting the common name to be used for hostname checks; modern clients require SAN.
- Setting `ca=True` on an end-entity certificate.
- Forgetting to mark critical extensions as critical.
- Using a self-signed certificate for a public service without explicit trust configuration.

## Troubleshooting

If an extension lookup raises `ExtensionNotFound`, confirm the extension was added in the builder. If a `ValueError` mentions dates, confirm validity uses timezone-aware UTC datetimes. If OpenSSL output differs, confirm both tools read the same PEM bytes.

## Cleanup

```bash
deactivate
cd ..
rm -rf certificate-inspection-lab
```

On Windows PowerShell use `Remove-Item -Recurse -Force certificate-inspection-lab`. No key or certificate files were written.

## Knowledge Check

1. List the main fields of an X.509 version 3 certificate.
2. Why is the SAN extension more important than the common name?
3. What does `BasicConstraints ca=False` mean?
4. How is a certificate signature computed and verified?
5. Why is inspection not validation?
6. Why are self-signed certificates suitable only for labs?

## References

- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and CRL Profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF, 2008. Accessed 2026-11-24.
- [Python cryptography documentation: X.509](https://cryptography.io/en/latest/x509/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [OpenSSL x509 command documentation](https://docs.openssl.org/master/man1/openssl-x509/) — OpenSSL Project, current. Accessed 2026-11-24.
- [FIPS 186-5: Digital Signature Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf) — NIST, 2023. Accessed 2026-11-24.
- [NIST Special Publication 800-57 Part 1 Rev. 5](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — NIST, 2020. Accessed 2026-11-24.
