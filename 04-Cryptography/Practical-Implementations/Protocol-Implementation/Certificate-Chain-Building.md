---
title: Lab - Certificate Chain Building
aliases:
  - Building a Local Certificate Chain
tags:
  - cryptography
  - protocols
  - lab
  - pki
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab - Certificate Chain Building

> [!info]+ Key idea
>
> A certificate chain is a sequence of signatures that connects a leaf certificate to a trust anchor. Building one locally shows exactly what a verifier checks and why a missing intermediate breaks everything.

## Lab Title

Creating a three-level dummy certificate hierarchy with OpenSSL, verifying the chain from leaf to root, and demonstrating what happens when an intermediate certificate is omitted or a signature is corrupted.

## Objective

Build a root certificate authority, an intermediate authority, and a leaf certificate for `localhost`. Verify the chain with OpenSSL and Python, then simulate common chain failures.

## Difficulty

Advanced. The learner should understand [[Public-Key-Infrastructure]], [[Public-Key-Certificates]], and [[Certificate-Verification]] from Module 3.

## Learning Outcomes

After finishing this lab the learner can:

- create a root CA and an intermediate CA with correct basic constraints;
- issue a leaf certificate with a subject alternative name and defined key usages;
- explain the role of certificate extensions such as basicConstraints, keyUsage, and authorityKeyIdentifier;
- verify a chain against a chosen trust anchor;
- diagnose missing-intermediate and expired-certificate failures;
- describe path validation in RFC 5280 terms.

## Prerequisites

- OpenSSL 3.x and Python 3.11+.
- The environment from [[Local-TLS-Server]] is useful but not required.

## Required Software

- OpenSSL 3.x CLI
- Python 3.11+ with `cryptography` 42 or newer
- A text editor for small OpenSSL configuration files

## Environment Setup

```bash
mkdir -p ~/crypto-lab/cert-chain
cd ~/crypto-lab/cert-chain
source ~/crypto-lab/file-gcm/.venv/bin/activate
openssl version
```

## Initial State

The directory is empty. Every certificate and key created here is a dummy lab artefact. The root CA is not added to the operating system trust store at any point.

## Step-by-Step Procedure

1. Write two small OpenSSL configuration files for the root and intermediate CA.
2. Generate the root key and self-signed root certificate.
3. Generate the intermediate key and a certificate signed by the root.
4. Generate the leaf key and a certificate signed by the intermediate.
5. Concatenate the intermediate and leaf into a chain file and verify against the root.
6. Verify with only the leaf presented, then with a corrupted signature.
7. Clean up.

## Commands and Code

Create the root CA configuration as `root.cnf`:

```ini
[req]
distinguished_name = dn
x509_extensions = v3_ca
prompt = no

[dn]
CN = Crypto Lab Root CA
O = Dummy Laboratory

[v3_ca]
basicConstraints = critical, CA:TRUE, pathlen:1
keyUsage = critical, keyCertSign, cRLSign
subjectKeyIdentifier = hash
```

Create `intermediate.cnf`:

```ini
[req]
distinguished_name = dn
x509_extensions = v3_intermediate
prompt = no

[dn]
CN = Crypto Lab Intermediate CA
O = Dummy Laboratory

[v3_intermediate]
basicConstraints = critical, CA:TRUE, pathlen:0
keyUsage = critical, keyCertSign, cRLSign
subjectKeyIdentifier = hash
```

Generate the root:

```bash
openssl req -x509 -newkey rsa:3072 -noenc -days 3 \
  -keyout root.key -out root.crt -config root.cnf
chmod 600 root.key
```

Generate the intermediate key and a certificate signing request, then sign it with the root:

```bash
openssl req -new -newkey rsa:2048 -noenc \
  -keyout intermediate.key -out intermediate.csr -config intermediate.cnf

openssl x509 -req -in intermediate.csr -CA root.crt -CAkey root.key \
  -CAcreateserial -days 2 -out intermediate.crt \
  -extfile intermediate.cnf -extensions v3_intermediate
```

Generate the leaf with explicit extensions in `leaf.ext`:

```ini
basicConstraints = critical, CA:FALSE
keyUsage = critical, digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
subjectAltName = DNS:localhost, IP:127.0.0.1
authorityKeyIdentifier = keyid,issuer
subjectKeyIdentifier = hash
```

```bash
openssl req -new -newkey rsa:2048 -noenc \
  -keyout leaf.key -out leaf.csr -subj "/CN=localhost/O=Crypto Lab"

openssl x509 -req -in leaf.csr -CA intermediate.crt -CAkey intermediate.key \
  -CAcreateserial -days 1 -out leaf.crt -extfile leaf.ext
cat leaf.crt intermediate.crt > chain.pem
chmod 600 leaf.key intermediate.key root.key
```

Verify the chain:

```bash
openssl verify -CAfile root.crt -untrusted intermediate.crt leaf.crt
openssl verify -CAfile root.crt -purpose sslserver leaf.crt
```

The `-untrusted` option supplies the intermediate; `-CAfile` supplies the trust anchor. Both commands should report `leaf.crt: OK`.

Python verification with the `cryptography` library uses an X509 store:

```python
from cryptography import x509
from cryptography.x509.verification import PolicyBuilder, Store
from cryptography.hazmat.primitives import hashes
from pathlib import Path
from datetime import datetime, timezone

with open("root.crt", "rb") as f:
    root = x509.load_pem_x509_certificate(f.read())
leaf = x509.load_pem_x509_certificate(Path("leaf.crt").read_bytes())
intermediate = x509.load_pem_x509_certificate(Path("intermediate.crt").read_bytes())

builder = PolicyBuilder().store(Store([root]))
verifier = builder.build_server_verifier(x509.DNSName("localhost"))
chain = verifier.verify(leaf, [intermediate], datetime.now(timezone.utc))
print("verified chain length:", len(chain))
print("leaf subject:", chain[0].subject.rfc4514_string())
```

The verifier checks signatures, validity times, basic constraints, and the leaf's subject alternative name against `localhost`.

## Expected Output

Illustrative OpenSSL output:

```text
leaf.crt: OK
leaf.crt: OK
```

Illustrative Python output:

```text
verified chain length: 2
leaf subject: CN=localhost,O=Crypto Lab
```

The chain length is two because it lists the leaf and intermediate; the trust anchor is held in the store rather than in the presented chain.

Omitting the intermediate produces a failure:

```bash
openssl verify -CAfile root.crt leaf.crt
```

Expected illustrative output:

```text
CN = Crypto Lab Intermediate CA
error 20 at 0 depth lookup: unable to get local issuer certificate
error leaf.crt: verification failed
```

The verifier cannot build a path because the leaf was signed by the intermediate, which was not supplied.

## Technical Explanation

Path validation starts with the leaf and repeatedly finds an issuer whose subject matches the current certificate's issuer name, then verifies the signature. It stops when it reaches a certificate in the trust store. Each CA certificate must have `basicConstraints CA:TRUE`, and the leaf must have `CA:FALSE`. The `pathlen` constraint limits how many CA certificates may follow: the root allows one intermediate, and the intermediate allows none.

`keyUsage` restricts what a key may do. A CA key needs `keyCertSign`; a leaf for TLS needs `digitalSignature` and possibly `keyEncipherment` for older key exchanges. `extendedKeyUsage` further restricts the leaf to `serverAuth`. The subject alternative name is what modern clients check for hostname identity; the common name alone is not sufficient.

The signature chain relies on the difficulty of forging a signature under a CA private key. If an attacker obtains an intermediate's private key, they can issue certificates for any hostname until that intermediate is revoked; see [[Key-Revocation]].

## Mathematical Explanation

For each link in the chain, the verifier checks:

\[
\text{Verify}_{\text{pk}_{\text{issuer}}}(\sigma, \; \text{TBS}_{\text{child}}) \stackrel{?}{=} \text{Hash}(\text{TBS}_{\text{child}})
\]

where $\sigma$ is the signature on the child certificate, $\text{TBS}_{\text{child}}$ is the to-be-signed portion, and $\text{pk}_{\text{issuer}}$ is the issuer's public key. For RSA with PKCS#1 v1.5 and SHA-256, the signature encodes a hash digest that is compared after modular exponentiation; see [[RSA-Digital-Signatures]]. If any link fails, the whole path fails.

## Security Analysis

This lab builds a private hierarchy and keeps its root in a local file. A real PKI would keep the root offline, protect intermediates in hardware, publish revocation information, and audit every issuance. The lab is deliberately simpler.

Important controls include CA key separation, short lifetimes for lab certificates, explicit path length constraints, and careful verification of name constraints. A CA certificate without `CA:TRUE` must not be accepted as an issuer, and a leaf with `CA:TRUE` is a misconfiguration that can enable misuse.

## Verification

Confirm four results. First, the full chain verifies. Second, omitting the intermediate fails with an issuer-not-found error. Third, changing a byte in the leaf signature causes a verification failure. Fourth, a leaf with the wrong hostname fails when the verifier expects `localhost`. These are the negative tests for path building.

```python
wrong_name = x509.DNSName("example.invalid")
try:
    PolicyBuilder().store(Store([root])).build_server_verifier(wrong_name).verify(
        leaf, [intermediate], datetime.now(timezone.utc))
    print("UNEXPECTED SUCCESS")
except Exception as exc:
    print("wrong hostname rejected:", type(exc).__name__)
```

## Common Errors

- `error 20 at 0 depth lookup` almost always means the intermediate was not supplied or its subject does not match the leaf's issuer.
- `key usage does not allow certificate signing` means a CA certificate was created without `keyCertSign`.
- Python's verifier rejects a certificate with no subject alternative name. Add the SAN extension at issuance.
- A certificate that is "not yet valid" appears because system clocks differ. Use UTC and check `-dates` with `openssl x509`.

## Troubleshooting

Use `openssl x509 -in leaf.crt -noout -text` to inspect extensions, issuer, and subject. Use `openssl verify -show_chain -CAfile root.crt -untrusted intermediate.crt leaf.crt` to see the path the verifier built. Confirm that the serial file was writable when signing.

## Cleanup

```bash
rm -f root.key root.crt root.srl intermediate.key intermediate.csr intermediate.crt intermediate.srl leaf.key leaf.csr leaf.crt chain.pem root.cnf intermediate.cnf leaf.ext
cd ~
```

Confirm no lab CA certificate was added to the system trust store.

## Knowledge Check

1. What is the purpose of the intermediate CA in this lab?
2. Why must a CA certificate have basicConstraints CA:TRUE?
3. What does a pathlen:0 constraint mean?
4. Why does a hostname mismatch cause verification failure even when all signatures are valid?

Answers: (1) it separates the offline root from day-to-day issuance and limits the impact of an intermediate compromise; (2) verifiers use it to decide whether a certificate may issue others; (3) the CA may not issue further CA certificates; (4) identity binding is part of validation, so a valid signature on the wrong name does not authenticate the intended server.

## References

- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List Profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF, 2008. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management, Part 1: General](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — National Institute of Standards and Technology, May 2020. Accessed 2026-11-24.
- [OpenSSL verify command documentation](https://docs.openssl.org/master/man1/openssl-verify/) — OpenSSL Project, current. Accessed 2026-11-24.
- [Python cryptography X.509 verification documentation](https://cryptography.io/en/latest/x509/verification/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
