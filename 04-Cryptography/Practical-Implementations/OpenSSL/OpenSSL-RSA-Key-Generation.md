---
title: "Lab: OpenSSL RSA Key Generation"
aliases:
  - openssl genpkey RSA Lab
tags:
  - cryptography
  - openssl
  - lab
  - rsa
  - keys
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab: OpenSSL RSA Key Generation

> [!info]+ Key idea
>
> `openssl genpkey` is the supported way to generate RSA keys in OpenSSL 3.x. It produces PKCS#8 keys by default, allows explicit key parameters, and can encrypt the private key at rest. This lab generates a 3072-bit lab key, extracts the public key, checks the private key, and explains the legacy command forms you may encounter.

> [!warning]+ Dummy keys only
>
> Every key in this lab is a throwaway local key. Never use a lab key for a real certificate, a real server, or a trust store. Delete it in the Cleanup step.

## Lab Title

Generating, Inspecting, and Extracting RSA Keys with genpkey and pkey

## Objective

You will generate a 3072-bit RSA key with public exponent 65537, encrypt a copy with a dummy passphrase, inspect the key structure, extract the public key, and convert between PKCS#8 and traditional PKCS#1 formats. You will explain the meaning of each option and the differences from `openssl genrsa`.

## Difficulty

Beginner to intermediate. You need file permissions and the digest concepts from [[OpenSSL-Hashing]].

## Learning Outcomes

After completing this lab you will be able to:

- Generate an RSA key with `openssl genpkey -algorithm RSA`.
- Set modulus size and public exponent with `-pkeyopt`.
- Encrypt a private key with `-aes-256-cbc` and a passphrase.
- Inspect a key with `openssl pkey -text -noout` and validate it with `openssl rsa -check`.
- Extract a public key with `openssl pkey -pubout`.
- Explain PKCS#8 versus PKCS#1 PEM formats and the `-traditional` flag; see [[OpenSSL-Key-Conversion]].

## Prerequisites

- [[RSA-Key-Generation]] and [[Key-Formats]] from Module 3.
- [[OpenSSL-Installation-and-Version]] from this category.
- [[C-OpenSSL-RSA]] for the C equivalent.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| OpenSSL CLI | Generate and inspect keys | 3.x |
| Shell | Run commands | any |

## Environment Setup

```bash
mkdir -p ~/crypto-labs/openssl/rsa-keys
cd ~/crypto-labs/openssl/rsa-keys
umask 077
openssl version
```

The `umask 077` setting ensures new key files are owner-readable only. Verify with `ls -l` after generation.

## Initial State

An empty directory. No keys exist yet. All keys generated here are local lab keys with no trust or production value.

## Step-by-Step Procedure

1. Generate a 3072-bit RSA key with default exponent.
2. Generate a second key with an explicit exponent of 65537.
3. Inspect the key text and confirm the modulus size.
4. Validate the key with `openssl rsa -check -noout`.
5. Extract the public key.
6. Generate an encrypted private key with a dummy passphrase.
7. Convert to traditional PKCS#1 format and compare file headers.

## Commands and Code

Generate the key:

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:3072 \
  -out lab_rsa.pem
```

`-algorithm RSA` selects RSA key generation. `-pkeyopt rsa_keygen_bits:3072` sets the modulus size. The `-out` flag names the output file. OpenSSL uses the configured random generator to find the primes; this may take a moment for 3072 bits.

Set the public exponent explicitly:

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:3072 \
  -pkeyopt rsa_keygen_pubexp:65537 -out lab_rsa_e.pem
```

`rsa_keygen_pubexp:65537` selects the Fermat prime 65537, the standard choice. It is large enough to resist small-exponent attacks and has only two set bits, which makes public-key operations efficient; see [[Small-Exponent-Attacks]].

Inspect and validate:

```bash
openssl pkey -in lab_rsa.pem -text -noout | head -20
openssl rsa -in lab_rsa.pem -check -noout
```

`openssl pkey -text` prints the key structure: modulus, public exponent, private exponent, and the two primes with their CRT parameters. `-noout` suppresses the PEM encoding. `openssl rsa -check` performs consistency checks on the key, including whether the primes are valid and whether $n = pq$. It prints `RSA key ok` on success.

Extract the public key:

```bash
openssl pkey -in lab_rsa.pem -pubout -out lab_rsa_pub.pem
openssl pkey -pubin -in lab_rsa_pub.pem -text -noout | head -10
```

`-pubout` writes only the public part in SubjectPublicKeyInfo format. `-pubin` tells `pkey` that the input file contains a public key. The public key is safe to distribute; the private key is not.

Encrypt the private key at rest:

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 \
  -aes-256-cbc -pass pass:LabOnlyPassphrase -out lab_rsa_enc.pem
head -3 lab_rsa_enc.pem
```

`-aes-256-cbc` encrypts the private key file using a key derived from the passphrase. The passphrase here is a dummy lab value. In real use, supply it interactively or from a protected file, never on the command line. The encrypted PEM begins with `-----BEGIN ENCRYPTED PRIVATE KEY-----`.

Convert formats:

```bash
openssl rsa -in lab_rsa.pem -traditional -out lab_rsa_pkcs1.pem
head -1 lab_rsa.pem
head -1 lab_rsa_pkcs1.pem
```

OpenSSL 3.x writes PKCS#8 PEM by default, with the header `-----BEGIN PRIVATE KEY-----`. The `-traditional` flag writes PKCS#1 with `-----BEGIN RSA PRIVATE KEY-----`. Both encode the same key; older tools sometimes require the traditional form; see [[OpenSSL-Key-Conversion]].

## Expected Output

Illustrative output:

```text
RSA key ok
-----BEGIN PRIVATE KEY-----
-----BEGIN RSA PRIVATE KEY-----
```

The key bytes themselves are different on every run. The `head -20` output from `pkey -text` shows a long hexadecimal modulus; do not treat it as a fixed value.

## Technical Explanation

RSA key generation chooses two large random primes $p$ and $q$, computes $n = pq$, and derives the private exponent from the public exponent and Euler's totient. OpenSSL performs primality tests and validation internally, so the `-check` command is a useful sanity check rather than a requirement after successful generation.

The modulus size determines security. NIST guidance treats 2048 bits as the minimum for new RSA keys and recommends 3072 bits for longer-term protection; see [[RSA-Security]] and NIST SP 800-57. The lab uses 3072 for the main key and 2048 only for the short encrypted-key example to keep generation fast.

PKCS#8 is a generic private-key format that can hold keys of many algorithms and supports encryption. PKCS#1 is specific to RSA. OpenSSL 1.1.1 and earlier used PKCS#1 by default for `genrsa`; OpenSSL 3.x uses PKCS#8 for `genpkey`. The `-traditional` flag bridges the gap. The `genrsa` command still exists but is deprecated for new scripts.

File permissions matter because an unencrypted private key file is a complete secret. With `umask 077` the files are created mode 0600. Encrypting the file adds a second layer but moves the secret into a passphrase that must itself be managed.

### Choosing key size and format

Use 3072 bits for new RSA keys that need long-term protection, and 2048 bits only where compatibility or performance forces it. Keys below 2048 bits are not acceptable for new systems. RSA keys grow roughly cubically in generation and private-key operation cost as the modulus size increases, which is why 4096-bit keys are noticeably slower without a proportionate practical gain for most uses; see [[RSA-Security]] and NIST SP 800-57.

For format, prefer PKCS#8 output from `genpkey`. It works across algorithms and is what OpenSSL 3.x expects. Convert to PKCS#1 only for a tool that specifically requires the traditional header; see [[OpenSSL-Key-Conversion]]. If you need an encrypted key file, generate it encrypted from the start rather than encrypting an existing plaintext key, so no unencrypted copy is written to disk.

Generation quality depends on the random generator. OpenSSL aborts if it cannot obtain enough entropy, so a failure here should be investigated rather than retried until it succeeds. On a shared or virtualised machine, confirm that the operating system entropy source is healthy; see [[OpenSSL-Random-Bytes]] and [[Secure-Random-Number-Generation]].

Finally, treat the generated key as a secret from the instant it is created. Set `umask 077` before generation, avoid writing the key to a directory shared with other users, and delete lab keys at the end of the exercise. A key generated correctly but stored carelessly provides no security.

## Mathematical Explanation

For primes $p$ and $q$, the modulus is $n = pq$ and $\phi(n) = (p-1)(q-1)$. The public exponent $e$ must satisfy $\gcd(e, \phi(n)) = 1$, and the private exponent is

\[ d \equiv e^{-1} \pmod{\phi(n)} \]

OpenSSL actually uses $\lambda(n) = \text{lcm}(p-1, q-1)$ in modern implementations, which gives a smaller valid $d$. The CRT parameters stored in the key, $d_p = d \bmod (p-1)$, $d_q = d \bmod (q-1)$, and $q^{-1} \bmod p$, make private-key operations about four times faster.

A 3072-bit modulus gives roughly 128 bits of security against the best known factoring methods. A 2048-bit modulus gives roughly 112 bits. These estimates guide the choice of key size; see [[Cryptographic-Security-Levels]].

## Security Analysis

RSA keys are large and generation is comparatively slow. The random generator must be properly seeded; OpenSSL handles this, and a failure aborts generation. Do not generate keys on a machine with a compromised generator.

Private keys must be protected at rest and in memory. Use mode 0600, consider file encryption, and delete lab keys when finished. In production, hardware security modules or key management services are preferable; see `Practical-Implementations/Key-Management/Hardware-Security-Modules`.

Do not reuse a lab key anywhere real. The fact that a key was generated locally does not make it trustworthy; trust comes from a controlled generation and distribution process.

## Verification

Verify the following:

- `openssl rsa -in lab_rsa.pem -check -noout` prints `RSA key ok`.
- `openssl pkey -in lab_rsa.pem -text -noout` shows a 3072-bit modulus.
- The extracted public key can encrypt data that the private key decrypts; use `openssl pkeyutl` as in [[OpenSSL-Digital-Signatures]].
- The encrypted key file starts with `ENCRYPTED PRIVATE KEY`.
- File modes are 0600.

## Common Errors

- Forgetting `umask 077`, leaving key files readable by other users.
- Using a tiny key size from an old tutorial. Sizes below 2048 bits are unacceptable for new keys.
- Passing the passphrase on the command line in real use, exposing it to process listings.
- Assuming PKCS#1 and PKCS#8 files are different keys. They are different encodings of the same key.
- Using `openssl rsa -pubout` on a PKCS#8 file without `-in` set correctly; prefer `openssl pkey -pubout` for clarity.

## Troubleshooting

If key generation takes unexpectedly long, check the key size. Doubling the modulus size increases factoring difficulty dramatically and generation time measurably.

If a tool rejects the PEM header, convert formats with `-traditional` or re-encode with `openssl pkey`; see [[OpenSSL-PEM-Conversion]].

## Cleanup

```bash
rm -f lab_rsa.pem lab_rsa_e.pem lab_rsa_pub.pem lab_rsa_enc.pem lab_rsa_pkcs1.pem
```

All keys are disposable lab keys. Verify they are gone with `ls -la`.

## Knowledge Check

1. Which command and options generate a 3072-bit RSA key in OpenSSL 3.x?
2. Why is 65537 the usual public exponent?
3. What is the difference between PKCS#8 and PKCS#1 PEM output?
4. What does `openssl rsa -check` verify?
5. Why should passphrases not be supplied on the command line in production?

## References

- [openssl-genpkey command manual page](https://docs.openssl.org/3.0/man1/openssl-genpkey/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [openssl-pkey command manual page](https://docs.openssl.org/3.0/man1/openssl-pkey/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [openssl-rsa command manual page](https://docs.openssl.org/3.0/man1/openssl-rsa/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [RFC 8017: PKCS #1 v2.2](https://www.rfc-editor.org/rfc/rfc8017) — IETF, 2016. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Rev. 5: Key Management Recommendations](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — NIST, 2020. Accessed 2026-11-24.
