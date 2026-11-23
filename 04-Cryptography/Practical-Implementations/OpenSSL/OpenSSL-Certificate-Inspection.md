---
title: "Lab: OpenSSL Certificate Inspection"
aliases:
  - openssl x509 inspect Lab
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

# Lab: OpenSSL Certificate Inspection

> [!info]+ Key idea
>
> A certificate is a structured ASN.1 object containing names, a public key, validity dates, and extensions. `openssl x509` and `openssl asn1parse` expose those fields so you can verify what a certificate actually says instead of trusting its filename. This lab reads the lab certificates created in [[OpenSSL-Certificate-Generation]].

> [!warning]+ Reading is not validating
>
> Inspecting fields does not prove that a chain is trusted or that a hostname matches. Use [[OpenSSL-Certificate-Verification]] and TLS-specific checks after inspection.

## Lab Title

Reading X.509 Fields, Extensions, and Raw ASN.1 with openssl x509 and asn1parse

## Objective

You will print subject, issuer, validity dates, serial number, fingerprint, public key, and extensions from local lab certificates. You will decode the raw ASN.1 structure, identify the signature algorithm, and explain what each field contributes to trust decisions.

## Difficulty

Beginner to intermediate. You need the certificate lab and basic text output reading.

## Learning Outcomes

After completing this lab you will be able to:

- Use `openssl x509 -noout -text`, `-subject`, `-issuer`, `-dates`, `-serial`, and `-fingerprint`.
- Extract a specific extension with `-ext subjectAltName`.
- Print a certificate's public key with `-pubkey`.
- Explore the encoded structure with `openssl asn1parse`.
- Identify common extensions and their purpose; see [[Public-Key-Certificates]].
- Explain the difference between a fingerprint and a serial number.

## Prerequisites

- [[OpenSSL-Certificate-Generation]] from this category.
- [[Public-Key-Certificates]] and [[PEM-and-DER]] from Module 3.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| OpenSSL CLI | Read certificates | 3.x |
| Shell | Run commands | any |

## Environment Setup

```bash
cd ~/crypto-labs/openssl/certs
ls -l
```

You should see `lab_ca.crt` and `lab_server.crt` from the previous lab. If not, complete that lab first. All commands below are read-only.

## Initial State

A directory containing the local lab CA certificate and server certificate and their keys. No changes are made to the certificates in this lab.

## Step-by-Step Procedure

1. Print the full human-readable certificate.
2. Print selected fields with dedicated flags.
3. Extract the subject alternative name extension.
4. Print the public key and identify its algorithm and size.
5. Compute a SHA-256 fingerprint.
6. Decode the ASN.1 structure with `asn1parse`.
7. Explain what a verifier checks in each field.

## Commands and Code

Full text view:

```bash
openssl x509 -in lab_server.crt -noout -text
```

`-in` names the input certificate. `-noout` suppresses the PEM encoding, leaving only the human-readable text. `-text` prints all fields, including the signature algorithm, issuer, validity, subject, public key, and extensions. The output is long; pipe it to `less` if needed.

Selected fields:

```bash
openssl x509 -in lab_server.crt -noout -subject
openssl x509 -in lab_server.crt -noout -issuer
openssl x509 -in lab_server.crt -noout -dates
openssl x509 -in lab_server.crt -noout -serial
openssl x509 -in lab_server.crt -noout -fingerprint -sha256
```

`-subject` prints the distinguished name of the certificate holder. `-issuer` prints the name of the CA that signed it. `-dates` prints `notBefore` and `notAfter`. `-serial` prints the serial number assigned by the CA. `-fingerprint -sha256` prints the SHA-256 hash of the entire DER-encoded certificate, which is a compact way to identify that exact document.

Extensions and public key:

```bash
openssl x509 -in lab_server.crt -noout -ext subjectAltName
openssl x509 -in lab_server.crt -noout -ext basicConstraints,keyUsage,extendedKeyUsage
openssl x509 -in lab_server.crt -noout -pubkey
```

`-ext` takes a comma-separated list of extension names. `-pubkey` prints the public key in SubjectPublicKeyInfo PEM format. Redirect it to a file if you want to use it with `pkeyutl` or another tool.

Inspect the CA certificate:

```bash
openssl x509 -in lab_ca.crt -noout -subject -issuer -dates
openssl x509 -in lab_ca.crt -noout -ext basicConstraints,keyUsage
```

For a self-signed CA, subject and issuer are identical, and basicConstraints shows `CA:TRUE`.

Decode the raw structure:

```bash
openssl asn1parse -in lab_server.crt -i | head -40
openssl asn1parse -in lab_ca.crt -inform PEM -i | head -20
```

`openssl asn1parse` decodes ASN.1 notation. `-i` indents nested structures, making the sequence and set boundaries visible. `-inform PEM` states the input format explicitly; PEM is the default. A certificate is a SEQUENCE of three elements: the tbsCertificate, the signatureAlgorithm, and the signatureValue.

To view the DER bytes directly:

```bash
openssl x509 -in lab_server.crt -outform DER -out lab_server.der
openssl asn1parse -inform DER -in lab_server.der -i | head -20
```

This connects inspection to the PEM and DER formats in [[OpenSSL-PEM-Conversion]].

## Expected Output

Illustrative output, abbreviated:

```text
subject=C=XX, O=Lab Only, CN=localhost
issuer=C=XX, O=Lab Only, CN=Lab Root CA
notBefore=Nov 24 00:00:00 2026 GMT
notAfter=Dec 24 00:00:00 2026 GMT
serial=1A2B3C4D5E6F7081
sha256 Fingerprint=3A:98:5D:A7:...
X509v3 Subject Alternative Name: DNS:localhost, IP Address:127.0.0.1
```

Dates, serial, and fingerprint differ on every run. The subject and issuer values come from the names used when the certificates were created.

## Technical Explanation

An X.509 certificate is a signed statement by an issuer about a subject's public key. The tbsCertificate, or "to be signed" portion, contains version, serial number, signature algorithm identifier, issuer, validity, subject, subject public key info, and optional extensions. The issuer signs the DER encoding of that structure.

The serial number uniquely identifies a certificate issued by a CA. It is not a security property by itself; a fingerprint is a hash of the entire certificate and changes if any byte changes. Fingerprints are used for pinning and for comparing copies.

Extensions define how a certificate may be used. `basicConstraints` says whether the subject is a CA. `keyUsage` lists permitted key operations. `extendedKeyUsage` narrows use to purposes such as server authentication. `subjectAltName` holds the DNS names and IP addresses that hostname checking compares against. A certificate without SAN may be rejected by modern clients even if the common name looks correct.

`asn1parse` reveals the underlying encoding. PEM is Base64-encoded DER with header and footer lines. Converting to DER and parsing shows the raw structure. This is useful when a tool reports an encoding error or when you want to confirm which algorithm identifier is present.

### A field-by-field reading guide

When you inspect an unfamiliar certificate, read it in a fixed order. Start with the signature algorithm: SHA-1 or MD5 based signatures are a red flag for a modern certificate. Next read the issuer and subject, then the validity window, then the public key algorithm and size. A 1024-bit RSA key or a key on a deprecated curve is a problem even if the chain is otherwise valid. Finally read the extensions.

Among the extensions, `basicConstraints` tells you whether the subject may act as a CA, and a leaf certificate marked `CA:TRUE` is a serious misconfiguration. `keyUsage` and `extendedKeyUsage` restrict how the key may be used; a certificate intended for a web server should normally include `serverAuth` and `digitalSignature` or `keyEncipherment`. `subjectAltName` must contain the names clients will actually connect to, and IP addresses must be encoded as IP entries rather than DNS strings.

`asn1parse` is most useful when a tool reports an encoding problem. It shows the exact tag and length of each element, which can reveal a malformed extension or an unexpected OID. It is also a good way to see that a PEM file is only Base64 wrapping: the parsed structure is identical whether you feed it PEM or DER.

These inspection habits are valuable during incident response. A certificate that looks correct at a glance can still have a wildcard SAN, an issuer you do not recognise, or a validity window that extends far beyond policy; see [[Certificate-Validation-Failures]].

## Mathematical Explanation

The fingerprint is computed as

\[ F = \text{SHA256}(\text{DER}(\text{certificate})) \]

so it is a 256-bit value printed as 64 hexadecimal characters. Changing one byte of the certificate changes the fingerprint with overwhelming probability. The signature over the tbsCertificate uses the issuer's private key; verification uses the issuer's public key and the stated signature algorithm.

The serial number is an integer assigned by the CA. Its uniqueness matters for revocation lists, which identify revoked certificates by serial number. Random serial numbers are recommended to reduce certain attack surfaces; sequential serials leak issuance volume.

## Security Analysis

Inspection itself is safe, but what you see may be attacker-controlled. A certificate can contain any name the issuer was willing to sign. Trust depends on the chain and on the relying party's policy, not on the text printed by `x509 -text`.

Check these fields during incident response: the issuer, the validity window, the SAN list, the signature algorithm, and the basic constraints. Unexpected wildcard SANs, very long validity, or a missing CA flag can indicate a misissued certificate. See [[Certificate-Validation-Failures]].

Do not confuse the fingerprint with the public key. The fingerprint identifies one certificate document; a renewed certificate for the same key has a different fingerprint but the same public key.

## Verification

Verify the following:

- The server certificate's issuer matches the CA certificate's subject.
- The server certificate has `CA:FALSE` and the CA has `CA:TRUE`.
- SAN contains `DNS:localhost` and `IP Address:127.0.0.1`.
- The SHA-256 fingerprint has 64 hexadecimal characters.
- `asn1parse` shows three top-level elements in the certificate structure.

Compare the fingerprint printed by OpenSSL with Python or another tool to confirm the hash is over the DER bytes, not the PEM text.

## Common Errors

- Forgetting `-noout`, which floods the output with PEM text.
- Expecting the serial number to be a fingerprint. They serve different purposes.
- Looking only at the common name and ignoring SAN.
- Using `-ext` with an extension name that is misspelled; OpenSSL prints an error or nothing.
- Reading a DER file with `x509` without `-inform DER`.

## Troubleshooting

If a field is missing from `-text` output, confirm that the extension was present in the extension file at signing time. Extensions cannot be added after signing without invalidating the signature.

If `asn1parse` produces an error, the file may be Base64 PEM with extra text around it, or it may be DER. Use `file lab_server.crt` to determine the format, then set `-inform` accordingly.

## Cleanup

```bash
rm -f lab_server.der
```

The lab certificates and keys are left in place for the verification and TLS labs. No file in this lab contained secret material.

## Knowledge Check

1. Which field identifies the CA that issued a certificate?
2. What is a fingerprint and how is it computed?
3. Why is subjectAltName more important than the common name in modern TLS?
4. What are the three top-level elements of an X.509 certificate?
5. Does successful inspection prove that a certificate is trusted? Explain.

## References

- [openssl-x509 command manual page](https://docs.openssl.org/3.0/man1/openssl-x509/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [openssl-asn1parse command manual page](https://docs.openssl.org/3.0/man1/openssl-asn1parse/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate Profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF, 2008. Accessed 2026-11-24.
- [PEM and DER key formats in [[PEM-and-DER]]](https://docs.openssl.org/3.0/man1/openssl-pkey/) — see the OpenSSL pkey manual page for format options. Accessed 2026-11-24.
