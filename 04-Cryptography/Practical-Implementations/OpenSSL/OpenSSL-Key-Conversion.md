---
title: "Lab: OpenSSL Key Conversion"
aliases:
  - Key format conversion Lab
tags:
  - cryptography
  - openssl
  - lab
  - keys
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab: OpenSSL Key Conversion

> [!info]+ Key idea
>
> The same RSA or EC key can be stored in several formats: PKCS#1 or PKCS#8 for private keys, SubjectPublicKeyInfo or PKCS#1 for public keys, PEM or DER for encoding, with or without encryption. This lab converts between those forms and verifies that the underlying key never changes.

> [!warning]+ Conversion creates copies of secrets
>
> Every converted private key file is another copy of the secret. Set restrictive permissions and delete intermediates. Use dummy lab keys only; see [[OpenSSL-PEM-Conversion]] for the encoding side.

## Lab Title

Converting RSA and EC Keys Between PKCS#1, PKCS#8, PEM, DER, and Encrypted Forms

## Objective

You will convert a lab RSA private key from PKCS#8 to PKCS#1 and back, produce both public key formats, encrypt and decrypt a key file, and convert EC and Ed25519 keys. You will verify equivalence by comparing public keys and fingerprints.

## Difficulty

Intermediate. You need the key-generation labs and the PEM/DER lab.

## Learning Outcomes

After completing this lab you will be able to:

- Convert PKCS#8 to traditional PKCS#1 with `openssl rsa -traditional`.
- Convert PKCS#1 back to PKCS#8 with `openssl pkcs8 -topk8`.
- Produce SubjectPublicKeyInfo and PKCS#1 RSA public keys.
- Encrypt and decrypt private key files with a passphrase.
- Convert EC and Ed25519 keys with algorithm-neutral commands.
- Explain why `openssl pkey` is preferred for new scripts; see [[Key-Formats]] and [[PKCS-Standards]].

## Prerequisites

- [[Key-Formats]], [[PEM-and-DER]], and [[PKCS-Standards]] from Module 3.
- [[OpenSSL-RSA-Key-Generation]], [[OpenSSL-ECC-Key-Generation]], and [[OpenSSL-PEM-Conversion]] from this category.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| OpenSSL CLI | Convert keys | 3.x |
| Shell | Run commands | any |

## Environment Setup

```bash
mkdir -p ~/crypto-labs/openssl/key-conversion
cd ~/crypto-labs/openssl/key-conversion
umask 077
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out start.pem
head -1 start.pem
```

The header should read `-----BEGIN PRIVATE KEY-----`, indicating PKCS#8. All keys here are disposable lab keys.

## Initial State

A directory containing one PKCS#8 RSA private key. No other files exist.

## Step-by-Step Procedure

1. Convert the PKCS#8 key to traditional PKCS#1.
2. Convert it back to PKCS#8.
3. Produce both public key formats and compare them.
4. Encrypt the private key with a dummy passphrase and decrypt it.
5. Generate and convert an Ed25519 key with `openssl pkey`.
6. Verify that all converted keys yield the same public key.

## Commands and Code

PKCS#8 to PKCS#1:

```bash
openssl rsa -in start.pem -traditional -out traditional.pem
head -1 traditional.pem
```

The `openssl rsa` command with `-traditional` writes `-----BEGIN RSA PRIVATE KEY-----`, the PKCS#1 form. Without `-traditional`, OpenSSL 3.x writes PKCS#8, which can be confusing if you expect the older output.

PKCS#1 back to PKCS#8:

```bash
openssl pkcs8 -topk8 -nocrypt -in traditional.pem -out pkcs8_again.pem
head -1 pkcs8_again.pem
```

`-topk8` converts to PKCS#8. `-nocrypt` leaves the output unencrypted, which is required here because the input is unencrypted and no passphrase is supplied. For encrypted output, omit `-nocrypt` and supply a passphrase.

Public key formats:

```bash
openssl pkey -in start.pem -pubout -out public_spki.pem
openssl rsa -in start.pem -RSAPublicKey_out -out public_pkcs1.pem
head -1 public_spki.pem
head -1 public_pkcs1.pem
```

`-pubout` in `openssl pkey` produces SubjectPublicKeyInfo, the general format used by certificates and most modern protocols. `-RSAPublicKey_out` in `openssl rsa` produces the older PKCS#1 RSA public key format. Their PEM headers differ, but both encode the same modulus and exponent.

Convert PKCS#1 public key to SPKI:

```bash
openssl rsa -RSAPublicKey_in -in public_pkcs1.pem -pubout -out public_from_pkcs1.pem
cmp public_spki.pem public_from_pkcs1.pem && echo "public keys identical"
```

`-RSAPublicKey_in` tells OpenSSL the input is a PKCS#1 RSA public key. The resulting SPKI file should be identical to the one produced directly.

Encrypt and decrypt a private key:

```bash
openssl pkcs8 -topk8 -in start.pem -v2 aes-256-cbc -v2prf hmacWithSHA256 \
  -passout pass:LabOnlyPass -out encrypted.pem
head -1 encrypted.pem

openssl pkcs8 -in encrypted.pem -passin pass:LabOnlyPass \
  -out decrypted.pem
cmp start.pem decrypted.pem && echo "key restored"
```

`-v2 aes-256-cbc` selects the encryption algorithm for the PKCS#8 blob. `-v2prf hmacWithSHA256` selects the pseudorandom function inside PBKDF2. The output header becomes `-----BEGIN ENCRYPTED PRIVATE KEY-----`. Decryption with `-passin` restores the original PEM bytes, so `cmp` succeeds.

Ed25519 with the neutral command:

```bash
openssl genpkey -algorithm ED25519 -out ed_start.pem
openssl pkey -in ed_start.pem -out ed_p8.pem
openssl pkey -in ed_start.pem -pubout -out ed_pub.pem
openssl pkey -in ed_pub.pem -pubin -text -noout
```

`openssl pkey` works across algorithms. `openssl rsa` would not be appropriate for an Ed25519 key. The `-pubin` flag is needed when reading a public key file.

## Expected Output

Illustrative output:

```text
-----BEGIN PRIVATE KEY-----
-----BEGIN RSA PRIVATE KEY-----
-----BEGIN PUBLIC KEY-----
-----BEGIN RSA PUBLIC KEY-----
public keys identical
-----BEGIN ENCRYPTED PRIVATE KEY-----
key restored
```

The exact PEM bytes depend on the generated key. The comparison messages must appear.

## Technical Explanation

PKCS#1 defines RSA-specific key structures. PKCS#8 defines a generic private key container that can hold any algorithm plus attributes and encryption. SubjectPublicKeyInfo is the generic public key container used in X.509 certificates. OpenSSL 3.x prefers the generic formats because they work uniformly across algorithms.

The command choice follows the format. Use `openssl pkey` for algorithm-neutral work, `openssl rsa` when you specifically need PKCS#1 RSA structures, and `openssl pkcs8` when converting private key containers. Using the wrong tool usually produces an error rather than a wrong key, but mismatched public key formats can cause interoperability problems if a protocol expects one specific form.

Encrypted PKCS#8 uses PBKDF2 to derive an encryption key from the passphrase. The `-v2` flag selects the cipher and `-v2prf` the pseudorandom function. Omitting `-v2prf` uses a default that may vary by version; stating it improves reproducibility.

### Choosing a format for a target system

Most modern software accepts PKCS#8 private keys and SubjectPublicKeyInfo public keys. Use those as the default. Convert to PKCS#1 only when a specific legacy application demands the older header, and record which application and version required it. A PKCS#1 RSA public key is also still seen in some SSH and older TLS configurations; check the expected header before converting.

Encryption at rest is a separate decision from encoding. A PKCS#8 file can be encrypted, a PKCS#1 file can be encrypted with a traditional PEM header, and a DER file can hold either form. Do not assume that DER means encrypted or that PEM means plaintext. Read the first line of a PEM file and the algorithm details of an encrypted container before deciding how to handle it.

When scripting conversions, verify success by comparing a derived value rather than by comparing the whole file. Encrypted containers include a random salt, so encrypting the same key twice produces different bytes. The derived public key, however, is identical. The lab demonstrates this with `cmp` on public key files, which is a stable check across conversions; see [[OpenSSL-PEM-Conversion]].

Keep an inventory of every converted key file during a lab. Private keys are easy to duplicate and hard to erase reliably on modern storage. Delete intermediates as soon as the comparison is done, and never leave an unencrypted conversion in a shared directory.

### A final check before distribution

Before sending any converted key to another system, verify two things: that the recipient can parse the format, and that the public key still matches the certificate it will be paired with. The second check catches the most damaging mistake, which is pairing a newly generated key with an old certificate. Compare `openssl pkey -pubout` with `openssl x509 -pubkey` and confirm they are identical; see [[OpenSSL-Certificate-Inspection]].

## Mathematical Explanation

An RSA private key in PKCS#8 wraps the PKCS#1 structure, which contains the modulus $n$, public exponent $e$, private exponent $d$, and CRT parameters. Conversion changes the ASN.1 wrapper but not these integers. That is why comparing derived public keys is a valid equivalence check: the public key $(n,e)$ is identical in every format.

Encrypted PKCS#8 derives a symmetric key from the passphrase with PBKDF2:

\[ DK = \text{PBKDF2}(\text{passphrase}, \text{salt}, c, \text{keyLen}) \]

and encrypts the key structure with a symmetric cipher. An attacker must guess the passphrase and perform $c$ HMAC operations per guess; see [[PBKDF2]].

## Security Analysis

Converting keys multiplies the number of places a secret exists. Each intermediate file may be included in backups, synchronised to cloud storage, or left with loose permissions. Use `umask 077`, delete intermediates promptly, and track where copies exist.

A passphrase is only as strong as its entropy. The dummy passphrase in this lab is deliberately weak and must never protect a real key. For real encrypted keys, use a long random passphrase from a password manager and store it separately from the key file.

Legacy formats are sometimes required by old software. If you must produce PKCS#1 or an unencrypted key, document why and plan to remove the need. Unencrypted private keys on disk are a common finding in security assessments; see [[Insecure-Key-Storage]].

## Verification

Verify the following:

- The traditional key header is `BEGIN RSA PRIVATE KEY`.
- The PKCS#8 header is `BEGIN PRIVATE KEY`.
- The encrypted header is `BEGIN ENCRYPTED PRIVATE KEY`.
- Both public key formats convert to the same SPKI bytes.
- Decrypting the encrypted key reproduces the original file byte for byte.
- The Ed25519 key converts successfully with `openssl pkey`.

## Common Errors

- Using `openssl rsa` on an Ed25519 key. It only handles RSA.
- Omitting `-nocrypt` in a conversion where no passphrase is provided.
- Assuming PKCS#1 and SPKI public keys are textually interchangeable. They have different headers and structures.
- Forgetting `umask 077` and leaving converted keys world-readable.
- Using a weak passphrase for an encrypted key file.

## Troubleshooting

If `openssl rsa` reports "expecting: ANY PRIVATE KEY", the input is not an RSA key. Check the key type with `openssl pkey -in key.pem -text -noout`.

If `pkcs8` reports a decryption error, confirm the passphrase and that the file is actually encrypted. Check the PEM header first.

## Cleanup

```bash
rm -f start.pem traditional.pem pkcs8_again.pem public_spki.pem \
      public_pkcs1.pem public_from_pkcs1.pem encrypted.pem decrypted.pem \
      ed_start.pem ed_p8.pem ed_pub.pem
```

All keys are disposable lab keys. Verify that none remain with `ls -la`.

## Knowledge Check

1. What is the difference between PKCS#1 and PKCS#8?
2. Which command produces SubjectPublicKeyInfo output?
3. Why is comparing derived public keys a valid equivalence check?
4. What do `-v2` and `-v2prf` control in `pkcs8`?
5. Why is `openssl pkey` preferred for new scripts?

## References

- [openssl-pkey command manual page](https://docs.openssl.org/3.0/man1/openssl-pkey/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [openssl-rsa command manual page](https://docs.openssl.org/3.0/man1/openssl-rsa/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [openssl-pkcs8 command manual page](https://docs.openssl.org/3.0/man1/openssl-pkcs8/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [RFC 8017: PKCS #1 v2.2](https://www.rfc-editor.org/rfc/rfc8017) — IETF, 2016. Accessed 2026-11-24.
- [RFC 5958: Asymmetric Key Packages (PKCS#8 v2)](https://www.rfc-editor.org/rfc/rfc5958) — IETF, 2010. Accessed 2026-11-24.
