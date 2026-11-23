---
title: "Lab: OpenSSL Certificate Generation"
aliases:
  - openssl req x509 Lab
tags:
  - cryptography
  - openssl
  - lab
  - certificates
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab: OpenSSL Certificate Generation

> [!info]+ Key idea
>
> An X.509 certificate binds a public key to a name and is signed by a certificate authority. This lab builds a tiny local CA, issues a server certificate for `localhost`, and sets the extensions that make the chain valid. Every name and key is fictional and exists only in this directory.

> [!warning]+ Local lab PKI only
>
> Do not add this CA to any system trust store and do not use these certificates outside the lab. A self-signed lab CA provides no real identity assurance. See [[OpenSSL-Certificate-Verification]] for how trust is established properly.

## Lab Title

Building a Two-Level Local PKI with openssl req and openssl x509

## Objective

You will create a lab root CA key and self-signed certificate, generate a server key and certificate signing request, sign the request with the CA, and configure basic constraints, key usage, and subject alternative names. You will then inspect the resulting chain and explain why each extension matters.

## Difficulty

Intermediate. You need the key generation labs and basic file editing.

## Learning Outcomes

After completing this lab you will be able to:

- Create a self-signed CA certificate with `openssl req -x509`.
- Set CA extensions with `-addext` or a configuration file.
- Generate a CSR with `openssl req -new`.
- Sign a CSR with `openssl x509 -req` and an extension file.
- Explain the role of basicConstraints, keyUsage, extendedKeyUsage, and subjectAltName; see [[Public-Key-Certificates]] and RFC 5280.
- Explain the difference between `openssl x509 -req` and `openssl ca`.

## Prerequisites

- [[Public-Key-Infrastructure]], [[Certificate-Authorities]], and [[Public-Key-Certificates]] from Module 3.
- [[OpenSSL-RSA-Key-Generation]] from this category.
- [[OpenSSL-Certificate-Inspection]] for the next step.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| OpenSSL CLI | Create CA and certificates | 3.x |
| Shell and text editor | Write extension files | any |

## Environment Setup

```bash
mkdir -p ~/crypto-labs/openssl/certs
cd ~/crypto-labs/openssl/certs
umask 077
openssl version
```

All files stay in this directory. The CA private key is sensitive within the lab; protect it with mode 0600.

## Initial State

An empty directory. No CA, no certificates, no trust store. Everything is created below.

## Step-by-Step Procedure

1. Generate the lab CA private key.
2. Create a self-signed CA certificate with CA:TRUE and keyCertSign.
3. Generate the server private key and CSR.
4. Write an extension file for the server certificate.
5. Sign the CSR with the CA and apply the extensions.
6. Inspect both certificates and confirm the chain relationship.
7. Explain what a real CA would add: secure key storage, CRLs, OCSP, and audit.

## Commands and Code

Create the lab root CA:

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:3072 \
  -out lab_ca.key

openssl req -x509 -new -key lab_ca.key -sha256 -days 3650 \
  -subj "/C=XX/O=Lab Only/CN=Lab Root CA" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,cRLSign" \
  -addext "subjectKeyIdentifier=hash" \
  -out lab_ca.crt
```

`openssl req -x509` creates a self-signed certificate instead of a CSR. `-new` starts a new certificate request. `-key` supplies the CA private key. `-sha256` selects the signature hash. `-days 3650` sets the validity period to ten years, long for a lab CA. `-subj` supplies the distinguished name non-interactively; `C=XX` is a deliberately fictional country. `-addext` adds an extension directly on the command line.

The extensions matter. `basicConstraints=critical,CA:TRUE` marks the certificate as a CA, which verification software requires when it is used to sign other certificates. `keyUsage=critical,keyCertSign,cRLSign` restricts the key to signing certificates and revocation lists. `subjectKeyIdentifier=hash` creates an identifier used to match the issuer's key with the CA certificate.

Create the server key and CSR:

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 \
  -out lab_server.key

openssl req -new -key lab_server.key -sha256 \
  -subj "/C=XX/O=Lab Only/CN=localhost" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1" \
  -out lab_server.csr
```

A CSR contains the public key and the requested name, signed by the private key to prove possession. It does not contain the private key. The subject alternative name extension is essential: modern clients use SAN rather than the common name for hostname checks; see [[OpenSSL-Certificate-Verification]].

Write `server_ext.cnf`:

```ini
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth
subjectAltName=DNS:localhost,IP:127.0.0.1
```

`CA:FALSE` prevents the server certificate from acting as a CA. `digitalSignature` and `keyEncipherment` allow the key to be used for TLS. `extendedKeyUsage=serverAuth` restricts it to server authentication. The SAN repeats the values from the CSR because signing tools do not always copy requested extensions automatically.

Sign the CSR:

```bash
openssl x509 -req -in lab_server.csr \
  -CA lab_ca.crt -CAkey lab_ca.key -CAcreateserial \
  -days 30 -sha256 -extfile server_ext.cnf \
  -out lab_server.crt
```

`openssl x509 -req` signs a CSR and produces a certificate. `-CA` supplies the issuing certificate and `-CAkey` the issuing private key. `-CAcreateserial` creates a serial number file if none exists; production CAs manage serials carefully. `-days 30` sets a short validity period. `-extfile` applies the extensions from the file. `-sha256` selects the signature hash; in OpenSSL 3.x the default is usually SHA-256, but stating it is clearer.

Inspect the result:

```bash
openssl x509 -in lab_ca.crt -noout -subject -issuer -dates
openssl x509 -in lab_server.crt -noout -subject -issuer -dates -ext subjectAltName
openssl verify -CAfile lab_ca.crt lab_server.crt
```

The CA certificate has the same subject and issuer because it is self-signed. The server certificate's issuer is the lab CA. Verification should succeed locally because the CA is supplied explicitly.

## Expected Output

Illustrative output:

```text
subject=C=XX, O=Lab Only, CN=Lab Root CA
issuer=C=XX, O=Lab Only, CN=Lab Root CA
subject=C=XX, O=Lab Only, CN=localhost
issuer=C=XX, O=Lab Only, CN=Lab Root CA
X509v3 Subject Alternative Name: DNS:localhost, IP Address:127.0.0.1
lab_server.crt: OK
```

Dates and serial numbers differ on every run. The exact subject formatting depends on the OpenSSL version.

## Technical Explanation

A certificate contains a subject name, an issuer name, a public key, a validity interval, a serial number, and extensions, all signed by the issuer. Verification builds a chain from the end-entity certificate to a trusted root, checking signatures, validity dates, and extensions along the way.

`openssl req -x509` is a convenient way to create a self-signed certificate for a small lab CA. It does not maintain a database of issued certificates, serial numbers, or revocation information. For a real CA, `openssl ca` uses a configuration file with a serial file, an index, and optional CRL generation; see [[OpenSSL-Certificate-Verification]] and `Practical-Implementations/Key-Management/Key-Revocation`.

Extensions are not decorative. Without `CA:TRUE` a certificate cannot validly sign others. Without `subjectAltName` a TLS client will reject the certificate even if the common name matches. Without `extendedKeyUsage=serverAuth` some clients reject the certificate for server use.

The CA private key is the root of trust for this tiny PKI. Anyone who obtains it can issue certificates that this CA's trust store accepts. In the lab it is only a file in a directory; in production it should be offline or in a hardware module.

### What a production CA would add

The two-certificate lab leaves out almost everything that makes a CA trustworthy in practice. A production CA protects its signing key offline or in a hardware module, requires multi-person authorisation for issuance, maintains a database of every certificate it has signed, and publishes revocation information through CRLs or OCSP. It validates the identity of the applicant before signing, which is the entire point of a public certificate authority. The lab CA signs whatever you ask it to sign, which is appropriate only because the names are fictional.

`openssl ca` provides the serial-number file, index database, and CRL generation that `openssl x509 -req` lacks. It uses a configuration file to define policies such as which subject fields are required and how long certificates may live. For a larger local PKI, moving from `x509 -req` to `ca` is the natural next step; see [[OpenSSL-Certificate-Verification]] and `Practical-Implementations/Key-Management/Key-Revocation`.

Validity periods deserve attention. Long-lived certificates reduce operational work but increase the window of exposure if a key is lost. Short-lived certificates, often 90 days or less, are now common on the public web and are usually renewed automatically. The lab uses ten years for the root CA and 30 days for the leaf: a deliberate contrast that reflects the different risk profiles of an offline root and an exposed server key.

## Mathematical Explanation

Certificate signatures use the CA's private key. For an RSA CA, the signature is produced with the private exponent over a hash of the certificate's tbsCertificate structure; verification uses the CA public exponent. For an ECDSA or Ed25519 CA, the corresponding signature algorithm is used. The signature covers every field of the signed portion, so modifying a name, date, or extension invalidates it.

The chain verification process checks each signature recursively:

\[ \text{Verify}(C_i, \text{pubkey of } C_{i+1}) \rightarrow \text{valid} \]

until a self-signed root in the trust store is reached. Each intermediate must have `basicConstraints CA:TRUE` and appropriate key usage.

## Security Analysis

This lab CA has no operational security. Its private key sits on disk, there is no revocation mechanism, and there is no name validation. That is fine for a local TLS experiment and unacceptable for real identity.

Common real-world failures include missing SAN, expired certificates, chains missing an intermediate, weak signature algorithms such as SHA-1, and keys that are too small; see [[Certificate-Validation-Failures]] and [[OpenSSL-Common-Errors]].

Short validity periods reduce exposure if a key is lost. The server certificate uses 30 days; production web certificates are commonly 90 days or less, often renewed automatically.

## Verification

Verify the following:

- The CA certificate has `CA:TRUE` and `keyCertSign`.
- The server certificate has `CA:FALSE` and `serverAuth`.
- Both certificates contain a subject alternative name where appropriate.
- `openssl verify -CAfile lab_ca.crt lab_server.crt` succeeds.
- Changing one byte of the server certificate and re-verifying fails.
- The CA certificate's subject equals the server certificate's issuer.

## Common Errors

- Creating the CA certificate without `CA:TRUE`, causing verification to reject the chain.
- Omitting the SAN, causing hostname verification to fail even when the common name is `localhost`.
- Forgetting `-CAcreateserial`, which produces an error about a missing serial file.
- Using a CA key with a passphrase but not supplying `-passin` when signing.
- Reusing the CA key as the server key. Separate keys limit the impact of a compromise.

## Troubleshooting

If `openssl verify` reports an invalid CA signature, confirm that the correct CA certificate was used and that the server CSR was signed by the matching key.

If a TLS client rejects the certificate with a hostname error, inspect the SAN with `openssl x509 -ext subjectAltName`. The common name alone is not sufficient in modern clients.

## Cleanup

```bash
rm -f lab_ca.key lab_ca.crt lab_server.key lab_server.csr \
      lab_server.crt lab_ca.srl server_ext.cnf
```

Delete all files. The CA key is sensitive even though it is a lab key.

## Knowledge Check

1. Why must the CA certificate have `CA:TRUE`?
2. What is the role of a CSR?
3. Why is subjectAltName required for modern TLS hostname checks?
4. What does `-CAcreateserial` do?
5. How does `openssl x509 -req` differ from a full `openssl ca` workflow?

## References

- [openssl-req command manual page](https://docs.openssl.org/3.0/man1/openssl-req/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [openssl-x509 command manual page](https://docs.openssl.org/3.0/man1/openssl-x509/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate Profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF, 2008. Accessed 2026-11-24.
- [openssl-ca command manual page](https://docs.openssl.org/3.0/man1/openssl-ca/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Rev. 5: Key Management](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — NIST, 2020. Accessed 2026-11-24.
