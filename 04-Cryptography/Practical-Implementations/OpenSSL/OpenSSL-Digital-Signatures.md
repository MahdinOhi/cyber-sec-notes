---
title: "Lab: OpenSSL Digital Signatures"
aliases:
  - openssl dgst sign Lab
tags:
  - cryptography
  - openssl
  - lab
  - signatures
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab: OpenSSL Digital Signatures

> [!info]+ Key idea
>
> A digital signature proves that a specific key signed a specific message. OpenSSL supports RSA-PSS through `openssl dgst -sigopt` and Ed25519 through `openssl pkeyutl -rawin`. This lab creates both kinds of signature over local files, verifies them, and shows that any change to the message or signature causes failure.

> [!warning]+ Signatures are not encryption and dummy keys only
>
> A signature does not hide the message. All keys in this lab are local throwaway keys with no trust value. Do not use them for code signing or any real identity claim.

## Lab Title

Creating and Verifying RSA-PSS and Ed25519 Signatures over Local Files

## Objective

You will sign a local message with RSA-PSS and SHA-256, verify it, then sign the same message with Ed25519 and verify it. You will test modified messages and signatures, explain why RSA-PSS needs a salt while Ed25519 does not, and explain when to use each algorithm.

## Difficulty

Intermediate. You need the key-generation labs from [[OpenSSL-RSA-Key-Generation]] and [[OpenSSL-ECC-Key-Generation]].

## Learning Outcomes

After completing this lab you will be able to:

- Sign with `openssl dgst -sha256 -sign` using RSA-PSS options.
- Verify with `openssl dgst -verify` and matching options.
- Sign and verify with Ed25519 using `openssl pkeyutl -rawin`.
- Explain the role of `-sigopt rsa_padding_mode:pss` and salt length.
- Explain why Ed25519 takes the raw message and no digest.
- Demonstrate that signatures fail on modified data; see [[Digital-Signatures]].

## Prerequisites

- [[Digital-Signature-Fundamentals]], [[RSA-PSS]], and [[EdDSA]] from Module 3.
- [[OpenSSL-RSA-Key-Generation]] and [[OpenSSL-ECC-Key-Generation]] from this category.
- [[C-OpenSSL-Ed25519]] for the C equivalent.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| OpenSSL CLI | Sign and verify | 3.x |
| Shell | Run commands | any |

## Environment Setup

```bash
mkdir -p ~/crypto-labs/openssl/signatures
cd ~/crypto-labs/openssl/signatures
umask 077
printf 'This is a local lab message for signing.\n' > message.txt
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out rsa.pem
openssl pkey -in rsa.pem -pubout -out rsa_pub.pem
openssl genpkey -algorithm ED25519 -out ed.pem
openssl pkey -in ed.pem -pubout -out ed_pub.pem
```

The message is local and invented. The keys are dummy lab keys generated in this directory.

## Initial State

A directory containing `message.txt` and four key files. No signatures exist yet.

## Step-by-Step Procedure

1. Sign `message.txt` with RSA-PSS and SHA-256.
2. Verify the signature with the public key.
3. Change one character in a copy of the message and verify that it fails.
4. Sign with Ed25519 using raw input.
5. Verify the Ed25519 signature.
6. Modify the signature and confirm failure.
7. Explain why verification options must match signing options.

## Commands and Code

RSA-PSS signing:

```bash
openssl dgst -sha256 -sign rsa.pem \
  -sigopt rsa_padding_mode:pss \
  -sigopt rsa_pss_saltlen:digest \
  -sigopt rsa_mgf1_md:sha256 \
  -out rsa_sig.bin message.txt
```

`-sha256` selects the message digest. `-sign rsa.pem` selects the private key and creates a signature. `-sigopt rsa_padding_mode:pss` selects PSS padding instead of the legacy PKCS#1 v1.5 scheme. `-sigopt rsa_pss_saltlen:digest` sets the salt length to the digest length, 32 bytes for SHA-256. `-sigopt rsa_mgf1_md:sha256` sets the mask generation function digest. `-out` names the signature file.

Verify:

```bash
openssl dgst -sha256 -verify rsa_pub.pem \
  -sigopt rsa_padding_mode:pss \
  -sigopt rsa_pss_saltlen:digest \
  -sigopt rsa_mgf1_md:sha256 \
  -signature rsa_sig.bin message.txt
```

`-verify` takes the public key file. `-signature` names the signature file. The remaining options must match the signing command exactly. Success prints `Verified OK`; failure prints `Verification failure` and sets a nonzero exit status.

Test a modified message:

```bash
cp message.txt changed.txt
printf 'X' >> changed.txt
openssl dgst -sha256 -verify rsa_pub.pem \
  -sigopt rsa_padding_mode:pss \
  -sigopt rsa_pss_saltlen:digest \
  -sigopt rsa_mgf1_md:sha256 \
  -signature rsa_sig.bin changed.txt
```

Appending one byte changes the digest, so verification fails. This demonstrates that a signature binds the exact message bytes.

Ed25519 signing:

```bash
openssl pkeyutl -sign -inkey ed.pem -rawin \
  -in message.txt -out ed_sig.bin

openssl pkeyutl -verify -pubin -inkey ed_pub.pem -rawin \
  -in message.txt -sigfile ed_sig.bin
```

`openssl pkeyutl` is the general public-key operation command. `-sign` creates a signature with the private key. `-rawin` tells the command to treat the input as a raw message rather than a digest that needs further processing; for Ed25519 this is exactly right because Ed25519 performs its own hashing. `-verify` checks the signature, `-pubin` indicates that `-inkey` is a public key, and `-sigfile` names the signature file.

Modify the signature:

```bash
cp ed_sig.bin ed_bad.bin
printf '\x00' | dd of=ed_bad.bin bs=1 seek=0 conv=notrunc status=none
wc -c ed_sig.bin
openssl pkeyutl -verify -pubin -inkey ed_pub.pem -rawin \
  -in message.txt -sigfile ed_bad.bin
```

The first byte of the 64-byte signature is flipped. Verification must fail.

## Expected Output

Illustrative output:

```text
Verified OK
Verification failure
Verified OK
Verification failure
64 ed_sig.bin
```

The exact ordering depends on which command you run, but the pattern is: original message and signature succeed, modified message or signature fail. Ed25519 signatures are always 64 bytes.

## Technical Explanation

A signature scheme has three operations: key generation, signing, and verification. Signing uses the private key; verification uses the public key. A valid signature proves that someone with the private key produced it over those exact bytes, assuming the key is genuinely bound to the claimed identity.

RSA-PSS signs a hash of the message after applying randomised padding. The random salt means signing the same message twice produces different signatures, which defeats certain chosen-message attacks. PSS has a security proof under the RSA assumption; PKCS#1 v1.5 signatures lack such a proof and have a long history of implementation issues; see [[RSA-PSS]] and [[RSA-Attacks]].

Ed25519 signs the raw message with a deterministic nonce derived from the private key and the message. There is no caller-supplied digest and no random salt, yet each message has a unique signature because the nonce depends on the message. This removes the nonce-reuse failures that have broken ECDSA implementations; see [[Ed25519]] and [[ECDSA]].

The `-sigopt` parameters are not stored in the signature file. A verifier who uses different options will get `Verification failure` even for an authentic signature. In a real protocol the algorithm and parameters are fixed by the specification or encoded in a certificate, not guessed at verification time.

### Choosing between the two algorithms

RSA-PSS is the right choice when you need compatibility with systems that already use RSA keys, or when you need a signature scheme whose security proof is well understood in the RSA setting. Its signatures are as large as the modulus, 256 bytes for a 2048-bit key, and verification is fast. Ed25519 is usually preferable for new systems: keys and signatures are much smaller, signing is fast, and deterministic nonce generation avoids an entire class of implementation failures; see [[ECC-Security-Considerations]].

Both options require careful parameter selection. For RSA-PSS, fix the hash, MGF1 hash, and salt length in the protocol specification rather than letting each implementation choose. For Ed25519, there are no parameters to choose, which is one of its advantages, but you must pass the raw message and never prehash it. A protocol that prehashes with SHA-256 before Ed25519 is not Ed25519 and will not interoperate with standard implementations.

Signature files contain only the signature, not the message. Store or transmit both, and bind any metadata such as algorithm identifiers and timestamps into the signed content or into a well-defined wrapper such as a CMS structure. Otherwise an attacker can pair a valid signature from one context with a different message from another; see [[Cross-Protocol-Attacks]].

## Mathematical Explanation

For RSA-PSS with message $m$ and hash $H$, the signer computes $h = H(m)$, constructs an encoded message $EM$ using a random salt $s$, and outputs $\sigma = EM^d \bmod n$. The verifier computes $\sigma^e \bmod n$, checks the padding structure, and compares the recovered hash with $H(m)$.

For Ed25519 with private scalar $a$ and public point $A = aB$, the signature is $(R,S)$ where $R = rB$, $h = H(R \parallel A \parallel M)$, and $S = (r + ha) \bmod l$. Verification checks $SB = R + hA$. The message $M$ is the raw input; the hash is internal.

The signature length differs: RSA-PSS signatures are the size of the RSA modulus, 256 bytes for a 2048-bit key, while Ed25519 signatures are 64 bytes. Public keys are 256 bytes versus 32 bytes. This size advantage is one reason ECC is preferred in constrained environments.

## Security Analysis

Signatures provide authenticity and integrity, not confidentiality. The message is visible to anyone. If you need both, sign then encrypt, or use an authenticated cipher with a shared key.

Key protection is critical. A leaked signing private key allows an attacker to produce valid signatures indefinitely. For high-value signing keys, use hardware storage and consider short key lifetimes; see `Practical-Implementations/Key-Management/`.

Do not confuse a signature with a certificate. A certificate binds a public key to an identity using a signature from a certificate authority; see [[OpenSSL-Certificate-Generation]]. A raw signature makes no identity claim by itself.

Verification failures must be treated as fatal. Never accept a message because the signature check "mostly worked" or because a fallback path succeeded. See [[Invalid-Signature-Verification]].

## Verification

Verify the following:

- `Verified OK` for both RSA-PSS and Ed25519 with original data.
- `Verification failure` after appending a byte to the message.
- `Verification failure` after changing a signature byte.
- Ed25519 signature length is 64 bytes.
- RSA-PSS signature length equals the RSA modulus length in bytes.
- Changing `-sigopt rsa_pss_saltlen` on verification breaks RSA-PSS verification even though the signature is genuine.

## Common Errors

- Omitting `-sigopt rsa_padding_mode:pss` on verification, which makes OpenSSL expect PKCS#1 v1.5.
- Using a different salt length on verification than on signing.
- Passing a digest to Ed25519. It must receive the raw message with `-rawin`.
- Using `-verify` with a private key file instead of a public key.
- Assuming a signature file contains the message. It does not; the verifier needs both.

## Troubleshooting

If RSA-PSS verification fails on an apparently valid signature, compare every `-sigopt` value on both commands. Parameter mismatch is the usual cause.

If `pkeyutl` reports that the operation is unsupported, check the algorithm of the key with `openssl pkey -in ed.pem -text -noout`. An RSA key cannot be used with the Ed25519 raw signing flow.

## Cleanup

```bash
rm -f message.txt changed.txt rsa.pem rsa_pub.pem rsa_sig.bin \
      ed.pem ed_pub.pem ed_sig.bin ed_bad.bin
```

All keys and signatures are disposable lab material.

## Knowledge Check

1. What does a signature prove, and what does it not hide?
2. Why does RSA-PSS use a random salt?
3. Why does Ed25519 receive the raw message instead of a digest?
4. What happens if verification uses different PSS options than signing?
5. How large is an Ed25519 signature?

## References

- [openssl-dgst command manual page](https://docs.openssl.org/3.0/man1/openssl-dgst/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [openssl-pkeyutl command manual page](https://docs.openssl.org/3.0/man1/openssl-pkeyutl/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [RFC 8017: PKCS #1 v2.2, RSA-PSS](https://www.rfc-editor.org/rfc/rfc8017) — IETF, 2016. Accessed 2026-11-24.
- [RFC 8032: EdDSA](https://www.rfc-editor.org/rfc/rfc8032) — IETF, 2017. Accessed 2026-11-24.
- [FIPS 186-5: Digital Signature Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf) — NIST, 2023. Accessed 2026-11-24.
