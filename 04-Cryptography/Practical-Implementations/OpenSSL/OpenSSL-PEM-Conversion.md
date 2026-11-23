---
title: "Lab: OpenSSL PEM and DER Conversion"
aliases:
  - PEM DER conversion Lab
tags:
  - cryptography
  - openssl
  - lab
  - encoding
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab: OpenSSL PEM and DER Conversion

> [!info]+ Key idea
>
> PEM is Base64 text with header and footer lines; DER is the binary ASN.1 encoding underneath. Converting between them does not change the key or certificate. This lab converts local lab keys and certificates in both directions and explains how to avoid line-ending and format mismatches.

> [!warning]+ Encoding is not encryption
>
> A PEM file with `BEGIN PRIVATE KEY` is still a private key in plain sight. Protect converted key files with permissions and, where appropriate, encryption. See [[OpenSSL-Key-Conversion]].

## Lab Title

Converting Keys and Certificates Between PEM and DER

## Objective

You will convert a certificate and a private key from PEM to DER and back, verify that the converted objects are equivalent, and inspect Base64 text directly. You will also test common failure modes such as wrong `-inform` and Windows line endings.

## Difficulty

Beginner. You need the certificate lab output and basic file commands.

## Learning Outcomes

After completing this lab you will be able to:

- Convert certificates with `openssl x509 -outform DER` and `-inform DER`.
- Convert private keys with `openssl pkey -outform DER` and `-inform DER`.
- Explain the relationship between PEM, Base64, and DER; see [[PEM-and-DER]].
- Verify equivalence by comparing fingerprints or public keys.
- Diagnose format and line-ending errors.
- Recognise common PEM headers such as `CERTIFICATE` and `PRIVATE KEY`.

## Prerequisites

- [[PEM-and-DER]] and [[Key-Formats]] from Module 3.
- [[OpenSSL-Certificate-Generation]] from this category.
- Basic file inspection with `head` and `wc`.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| OpenSSL CLI | Convert formats | 3.x |
| Shell | Run commands | any |
| `xxd` or `od` | Inspect bytes | any |

## Environment Setup

```bash
cd ~/crypto-labs/openssl/certs
ls -l lab_server.crt lab_server.key
head -1 lab_server.crt
head -1 lab_server.key
```

The certificate should begin with `-----BEGIN CERTIFICATE-----` and the key with `-----BEGIN PRIVATE KEY-----`. If the key header says `ENCRYPTED PRIVATE KEY`, supply the passphrase when converting.

## Initial State

A directory containing the lab server certificate and key in PEM format. No DER files exist yet.

## Step-by-Step Procedure

1. Record the SHA-256 fingerprint of the PEM certificate.
2. Convert the certificate to DER.
3. Convert the DER file back to PEM and compare fingerprints.
4. Convert the private key to DER and back.
5. Compare public keys derived from the original and converted private key.
6. Inspect Base64 content with `openssl base64 -d`.
7. Test a wrong-format error and a CRLF line-ending issue.

## Commands and Code

Certificate PEM to DER:

```bash
openssl x509 -in lab_server.crt -outform DER -out lab_server.der
wc -c lab_server.der
```

`-outform DER` writes binary ASN.1 instead of PEM. DER output is typically about a third smaller than PEM text because it omits Base64 expansion and headers.

DER back to PEM:

```bash
openssl x509 -inform DER -in lab_server.der -out lab_server_roundtrip.crt
openssl x509 -in lab_server.crt -noout -fingerprint -sha256
openssl x509 -in lab_server_roundtrip.crt -noout -fingerprint -sha256
```

`-inform DER` tells the command how to parse the input. The two fingerprints must match exactly. This proves the conversion preserved the certificate bytes.

Private key conversion:

```bash
openssl pkey -in lab_server.key -outform DER -out lab_server_key.der
openssl pkey -inform DER -in lab_server_key.der -out lab_server_key_roundtrip.pem

openssl pkey -in lab_server.key -pubout -out original_pub.pem
openssl pkey -in lab_server_key_roundtrip.pem -pubout -out roundtrip_pub.pem
cmp original_pub.pem roundtrip_pub.pem && echo "key unchanged"
```

`openssl pkey` handles private keys of many algorithms. DER output is PKCS#8 DER when the input is PKCS#8 PEM. Comparing derived public keys is a safe way to confirm equivalence without printing the private key.

Inspect Base64 directly:

```bash
grep -v -- '-----' lab_server.crt > cert_body.b64
openssl base64 -d -in cert_body.b64 -out cert_body.der
cmp cert_body.der lab_server.der && echo "PEM body is DER in Base64"
```

PEM is the DER bytes encoded as Base64 and wrapped in header and footer lines. Removing those lines and decoding should reproduce the DER file exactly. This is a useful mental model for debugging.

Test error cases:

```bash
openssl x509 -inform DER -in lab_server.crt -noout -subject
```

This fails because the file is PEM but the command was told it is DER. The inverse mistake, reading DER as PEM, also fails. Match `-inform` to the actual file.

Line endings:

```bash
sed 's/$/\r/' lab_server.crt > lab_server_crlf.crt
openssl x509 -in lab_server_crlf.crt -noout -subject
```

OpenSSL generally tolerates CRLF line endings in PEM. Some other tools do not. If a tool rejects a PEM file that OpenSSL accepts, check with `file` or `xxd` for `0d 0a` sequences.

## Expected Output

Illustrative output:

```text
893 lab_server.der
sha256 Fingerprint=3A:98:5D:A7:...
sha256 Fingerprint=3A:98:5D:A7:...
key unchanged
PEM body is DER in Base64
```

DER size and fingerprint depend on the certificate. The two fingerprints must match, and the two comparison commands must print their success messages.

## Technical Explanation

ASN.1 is a notation for describing data structures, and DER is a specific set of encoding rules that produces one canonical byte sequence for a given value. X.509 certificates and many key formats are encoded with ASN.1 and DER.

PEM wraps Base64-encoded DER in lines beginning with `-----BEGIN` and ending with `-----END`. Base64 maps three bytes to four printable characters, which makes binary data safe for text channels such as email and configuration files. The header states the object type, so a reader knows whether to treat the content as a certificate, a private key, or a CSR.

Converting formats changes only the representation. The underlying public key, signature, and extensions are identical. This is why the fingerprint of the certificate is unchanged and why the derived public key from a converted private key is identical.

OpenSSL commands default to PEM input. If you pass a DER file without `-inform DER`, parsing fails. Similarly, `-outform DER` is needed for binary output. Some commands, such as `openssl pkey`, also support algorithm-specific output options that interact with format; see [[OpenSSL-Key-Conversion]].

### Recognising PEM headers

The header line tells you what the object is, which is more reliable than the filename. Common headers include `CERTIFICATE`, `X509 CERTIFICATE REQUEST`, `PRIVATE KEY` for PKCS#8, `RSA PRIVATE KEY` for PKCS#1, `ENCRYPTED PRIVATE KEY`, `PUBLIC KEY` for SubjectPublicKeyInfo, and `RSA PUBLIC KEY` for the PKCS#1 public form. Choosing the right command follows directly from the header: use `openssl x509` for certificates, `openssl req` for CSRs, and `openssl pkey` for keys of any algorithm.

A frequent source of confusion is that OpenSSL 3.x writes `PRIVATE KEY` where older tutorials show `RSA PRIVATE KEY`. Both are valid and encode the same RSA key; only the wrapper differs; see [[OpenSSL-Key-Conversion]]. Passing a PKCS#8 file to a tool that only understands PKCS#1 produces a parse error, and the fix is a conversion, not a regeneration.

Base64 wrapping also explains why editing a PEM file in a text editor can break it. Removing a header line, inserting a space inside the Base64 body, or converting line endings in an unusual way can change the decoded bytes. If a certificate that worked yesterday fails today, compare its SHA-256 fingerprint with a known copy. If the fingerprint changed, the file was modified; if it did not, the problem is in the tool or its options.

DER files have no header at all. When you receive one, confirm the object type out of band, because the same ASN.1 sequence structure is used across several object types. Use the command that matches the expected type and let its parse result confirm your assumption.

## Mathematical Explanation

Base64 encodes 24 bits of input as four 6-bit symbols chosen from a 64-character alphabet. For input that is not a multiple of three bytes, one or two `=` padding characters are added. The expansion factor is about 4/3, which explains why PEM text is larger than DER.

A fingerprint computed over the DER bytes is stable across PEM and DER representations because both encode the same DER. If you hashed the PEM text instead, line endings and header comments would change the result. This is why tools such as certificate pinning use DER-based fingerprints.

DER is canonical: a given ASN.1 value has exactly one valid DER encoding. BER, the less strict sibling, allows multiple encodings. Canonical encoding matters for signatures because the signature covers the exact bytes of the tbsCertificate structure.

## Security Analysis

Format conversion itself is safe, but it can create copies of private keys in new files. Each copy inherits the directory permissions and may persist in backups. Use `umask 077`, delete intermediate files, and keep track of where key material exists.

PEM headers can be misleading. A file named `certificate.pem` might contain a private key if someone copied the wrong content. Always inspect the first line before using a file. A mismatch between content and filename is a common deployment error.

Encrypted private keys remain encrypted through format conversion if you supply the passphrase correctly. Converting to DER does not decrypt them. Converting with `-nodes` or equivalent options would produce an unencrypted key, so avoid that in production.

## Verification

Verify the following:

- The certificate fingerprint is identical before and after conversion.
- The decoded PEM body equals the DER file byte for byte.
- The public keys derived from the original and converted private key are identical.
- Reading a DER file without `-inform DER` fails.
- CRLF PEM is accepted by OpenSSL.

## Common Errors

- Forgetting `-outform DER` or `-inform DER`.
- Assuming conversion changes the key. It does not.
- Leaving private key DER copies on disk with permissive permissions.
- Comparing PEM files with `cmp` after line-ending conversion. Compare fingerprints or DER bytes instead.
- Using `openssl rsa` for a non-RSA key. Use `openssl pkey` for algorithm-neutral conversions.

## Troubleshooting

If a DER file is rejected, check its size with `wc -c` and inspect the first bytes with `xxd`. A PEM file mistakenly treated as DER starts with ASCII `2D 2D 2D`, not an ASN.1 tag.

If an extracted Base64 body does not decode to the DER file, check for blank lines or trailing spaces added by an editor. Use `grep -v` to remove header and footer lines and verify with `wc -l`.

## Cleanup

```bash
rm -f lab_server.der lab_server_roundtrip.crt lab_server_key.der \
      lab_server_key_roundtrip.pem original_pub.pem roundtrip_pub.pem \
      cert_body.b64 cert_body.der lab_server_crlf.crt
```

Keep the original lab certificate and key for the TLS lab.

## Knowledge Check

1. What is the relationship between PEM, Base64, and DER?
2. Why does a certificate fingerprint stay the same across conversion?
3. Which flag tells OpenSSL the input is DER?
4. Why should you inspect the PEM header rather than trusting the filename?
5. What security risk does converting a private key introduce?

## References

- [PEM and DER format options manual page](https://docs.openssl.org/3.0/man1/openssl-format-options/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [openssl-pkey command manual page](https://docs.openssl.org/3.0/man1/openssl-pkey/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [openssl-x509 command manual page](https://docs.openssl.org/3.0/man1/openssl-x509/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [RFC 7468: Textual Encodings of PKIX, PKCS, and CMS Structures](https://www.rfc-editor.org/rfc/rfc7468) — IETF, 2015. Accessed 2026-11-24.
- [RFC 5280: X.509 Certificate Profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF, 2008. Accessed 2026-11-24.
