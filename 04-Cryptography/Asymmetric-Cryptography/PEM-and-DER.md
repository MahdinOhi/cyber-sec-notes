---
title: PEM and DER
aliases:
  - PEM Encoding
  - DER Encoding
tags:
  - cryptography
  - asymmetric
  - encoding
type: implementation
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# PEM and DER

> [!info]+ Key idea
>
> DER is a canonical binary encoding for ASN.1 structures, and PEM is a text wrapper that base64-encodes DER bytes between labelled begin and end lines. Most keys and certificates are defined as ASN.1 structures, encoded as DER, and distributed as PEM files.

## The encoding stack

When a library loads a file named `private.pem` or `certificate.crt`, several layers are involved.

1. The logical structure is defined in ASN.1. For an RSA public key the structure says there are two integer fields, the modulus and the exponent.
2. That structure is encoded into bytes using DER, which produces a unique byte sequence for a given value.
3. The bytes may be base64-encoded and wrapped in text lines with begin and end markers, producing PEM.
4. Optionally, a private key may be encrypted before the PEM wrapping, using a password-based scheme whose parameters are recorded in the PEM headers.

Understanding these layers prevents a common category of errors: treating a PEM file as if it were the key itself, or assuming that a base64 decoding step completes the parsing. After base64 decoding, the result is still a structured binary object that must be parsed according to its ASN.1 definition.

## ASN.1 in brief

ASN.1, Abstract Syntax Notation One, is a standard notation for describing data structures. It is defined by ITU-T recommendations X.680 and related documents. A simple ASN.1 definition for an RSA public key looks like this:

```text
RSAPublicKey ::= SEQUENCE {
    modulus           INTEGER,  -- n
    publicExponent    INTEGER   -- e
}
```

The `SEQUENCE` means an ordered collection of fields. `INTEGER` is a signed arbitrary-precision integer type. Comments begin with two hyphens. The definition says nothing about how the bytes are laid out; that is the job of an encoding rule.

Other ASN.1 types that appear constantly in cryptography are `OCTET STRING` for raw bytes, `OBJECT IDENTIFIER` for algorithm names, `BIT STRING` for key bits and signatures, `BOOLEAN`, `NULL`, `CHOICE` for alternatives, and `OPTIONAL` for fields that may be absent.

## BER, CER, and DER

ASN.1 has several encoding rules.

- BER, Basic Encoding Rules, allows more than one valid encoding for the same value. Lengths may be definite or indefinite, and SET elements may appear in different orders.
- CER, Canonical Encoding Rules, restricts BER to a canonical form but allows indefinite lengths for constructed values, which suits streaming.
- DER, Distinguished Encoding Rules, is a restricted form of BER with exactly one encoding for each value. Definite lengths are required, SET elements are sorted, and minimal encodings are used.

DER is the encoding used for certificates, signatures, and most keys, because a signature is computed over a specific byte sequence. If multiple encodings were allowed, a verifier could not reliably reconstruct the exact bytes that were signed. This is the reason DER exists and why strict parsers reject BER-style variations where DER is required.

ASN.1 encoding uses tag-length-value, or TLV, triples. The tag identifies the type, the length gives the number of content octets, and the value carries the content.

| Tag byte | Type |
|---|---|
| `0x02` | INTEGER |
| `0x03` | BIT STRING |
| `0x04` | OCTET STRING |
| `0x05` | NULL |
| `0x06` | OBJECT IDENTIFIER |
| `0x30` | SEQUENCE, constructed |
| `0x31` | SET, constructed |

Lengths in DER use the shortest possible form. For lengths below 128, a single octet gives the length directly. For longer values, the first octet has its high bit set and the remaining bits give the number of following octets that encode the length. For example, `0x81 0x90` means a length of 144, while `0x82 0x01 0x00` means 256. Indefinite length, encoded as `0x80`, is not allowed in DER.

INTEGER values are encoded as two's-complement big-endian octets with the smallest possible number of octets. If the high bit of the first content octet is set and the number is positive, a leading `0x00` octet is added to avoid interpreting it as negative. This is why RSA modulus and signature values sometimes have a leading zero in their DER representation.

## A worked DER example

Consider a tiny RSA public key with modulus $n = 17$ and public exponent $e = 3$. This is educational only and utterly insecure. The ASN.1 structure is a SEQUENCE of two INTEGERs.

The INTEGER 17 is encoded as `02 01 11`, where `02` is the INTEGER tag, `01` is the length, and `11` hexadecimal is 17 decimal. The INTEGER 3 is `02 01 03`. The SEQUENCE content is therefore six octets long, giving:

```text
30 06 02 01 11 02 01 03
```

Reading this byte by byte:

- `30` starts a SEQUENCE.
- `06` says the content is six octets.
- `02 01 11` is the modulus 17.
- `02 01 03` is the exponent 3.

Base64-encoding these eight bytes gives the PEM body `MAYCARECAQM=`. A complete PEM file would place that body between begin and end markers with the appropriate label. A real RSA key uses a much longer SEQUENCE with a leading algorithm identifier when stored as SubjectPublicKeyInfo, but the TLV principle is identical.

For negative numbers or numbers with the high bit set, the leading-zero rule matters. The INTEGER 255 is encoded as `02 02 00 FF`, not `02 01 FF`, because the latter would be read as negative one.

## PEM: making binary safe for text

PEM, Privacy-Enhanced Mail, is a text format defined historically in RFC 1421 and now used widely for keys, certificates, and certificate requests. Its structure is simple:

```pem
-----BEGIN LABEL-----
Header: value
base64 encoded DER lines
-----END LABEL-----
```

The begin and end lines must match. Common labels include `PUBLIC KEY`, `PRIVATE KEY`, `ENCRYPTED PRIVATE KEY`, `RSA PRIVATE KEY`, `CERTIFICATE`, `CERTIFICATE REQUEST`, and `X509 CRL`. The label tells a parser which ASN.1 structure to expect inside; using the wrong label is a common conversion error.

The base64 body is normally wrapped at 64 characters per line. Whitespace is generally ignored by parsers, but hand-edited files with stray characters are a frequent source of failures. PEM is not encryption: anyone who reads the file can decode the bytes. For private keys, encryption must be applied to the DER structure before base64 encoding, or the key must be stored in protected hardware.

Legacy encrypted PEM files can carry headers such as `Proc-Type: 4,ENCRYPTED` and `DEK-Info: AES-256-CBC,...`, which describe an older encryption scheme. These are deprecated in favour of encrypted PKCS #8, but they are still encountered. They do not name a modern password-based key derivation function and should be migrated when possible.

## Encoding versus format

It is worth separating two ideas that are often conflated. DER is an encoding: a rule for turning a structure into bytes. PEM is a transport wrapper: base64 plus text markers. A key format such as PKCS #8 or SubjectPublicKeyInfo is a structure that can be encoded as DER and wrapped in PEM. The following combinations all occur.

| Structure | Encoding | Typical file |
|---|---|---|
| SubjectPublicKeyInfo | DER, base64 in PEM | `PUBLIC KEY` file |
| PKCS #8 PrivateKeyInfo | DER, base64 in PEM | `PRIVATE KEY` file |
| X.509 Certificate | DER, base64 in PEM | `CERTIFICATE` file |
| X.509 Certificate | DER only | `.cer` or `.crt` binary file |

A tool that says it expects PEM will generally reject a binary DER file, and vice versa. The `openssl` command-line tool accepts an `-inform` or `-outform` argument to select the form when the extension is ambiguous.

## Commands for examining encodings

```bash
openssl pkey -in private.pem -outform DER -out private.der
openssl pkey -inform DER -in private.der -text -noout
openssl base64 -d -in public.pem -out public.der
xxd -l 32 public.der
openssl asn1parse -in certificate.pem -i | head -n 30
```

The first command converts a PEM private key to DER. The second reads the DER file back and prints the key components. The third strips the PEM wrapper using base64 decoding; note that the begin and end lines must be removed first or the decoder will complain. The fourth displays the first 32 bytes, where the SEQUENCE tag and length are visible. The fifth parses the ASN.1 structure of a certificate and prints a nested view, with indentation showing the nesting of sequences and objects.

Common errors include feeding a PEM file to `openssl asn1parse` without removing or skipping the text wrapper, confusing the `-inform` and `-outform` flags, and using `base64 -d` on a file that contains encrypted PEM headers.

## Strict parsing and security

Encoding details have security consequences.

- A parser that accepts non-canonical DER for signed data may verify a signature over bytes different from those a human inspected. This is the basis of signature malleability concerns and of the canonical-encoding rules in protocols.
- A parser that accepts trailing bytes after a valid structure may allow an attacker to smuggle extra data past one component while another component reads it.
- INTEGER encodings with unnecessary leading zeros are invalid DER. Accepting them can allow two different encodings of the same key, complicating fingerprinting and revocation.
- PEM labels are not integrity-protected. A file can be renamed or relabelled, so code should verify that the parsed structure matches the expected type rather than trusting the label.
- Base64 decoders differ in how they treat whitespace and padding. Use a maintained library rather than a hand-written decoder.

Certificate and key parsing has been a rich source of vulnerabilities in real software, which is why modern libraries expose high-level loaders that perform strict checks.

## Where these encodings appear

- X.509 certificates are DER structures usually distributed as PEM files. See [[Public-Key-Certificates]].
- PKCS #8 private keys and SubjectPublicKeyInfo public keys use DER inside PEM. See [[Key-Formats]].
- PKCS #10 certificate requests use DER inside PEM. See [[PKCS-Standards]].
- CRLs and OCSP responses use DER, sometimes wrapped in PEM for storage.
- JSON Web Keys are an alternative that avoids ASN.1 entirely for web protocols.

## Summary

DER is the canonical binary encoding of ASN.1 structures and gives each value exactly one byte representation, which is essential for signing. PEM base64-encodes DER and wraps it in labelled text lines for easy transport. The tag-length-value structure explains how keys and certificates are laid out, and the rules for lengths and integers explain apparently odd leading zero bytes. Strict parsing matters because encoding flexibility can undermine signature and key identity. The next note surveys the PKCS standards that define many of these structures.

## References

- [RFC 7468: Textual Encodings of PKIX, PKCS, and CMS Structures](https://www.rfc-editor.org/rfc/rfc7468) — S. Josefsson and S. Leonard, IETF, 2015. Accessed 2026-11-24.
- [RFC 8017: PKCS #1 RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — K. Moriarty et al., IETF, 2016. Accessed 2026-11-24.
- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and CRL Profile](https://www.rfc-editor.org/rfc/rfc5280) — D. Cooper et al., IETF, 2008. Accessed 2026-11-24.
- [ITU-T X.690: ASN.1 encoding rules, BER, CER and DER](https://www.itu.int/rec/T-REC-X.690) — ITU-T, current. Accessed 2026-11-24.
- [OpenSSL asn1parse documentation](https://docs.openssl.org/master/man1/openssl-asn1parse/) — OpenSSL Project, current. Accessed 2026-11-24.
- [Python cryptography documentation: Serialization](https://cryptography.io/en/latest/hazmat/primitives/asymmetric/serialization/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
