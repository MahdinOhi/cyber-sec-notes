---
title: "Lab: OpenSSL ECC Key Generation"
aliases:
  - openssl genpkey EC Lab
tags:
  - cryptography
  - openssl
  - lab
  - ecc
  - keys
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab: OpenSSL ECC Key Generation

> [!info]+ Key idea
>
> Elliptic-curve keys are much smaller than RSA keys at comparable security. `openssl genpkey` can generate NIST-curve EC keys as well as Ed25519 and X25519 keys. This lab generates all three, inspects them, extracts public keys, and performs a local X25519 derivation with `openssl pkeyutl`.

> [!warning]+ Dummy keys only
>
> These are local throwaway keys. Do not use them in certificates, servers, or any trust relationship. Delete them in the Cleanup step.

## Lab Title

Generating P-256, Ed25519, and X25519 Keys with genpkey

## Objective

You will list available curves, generate an EC key on P-256, generate Ed25519 and X25519 keys, inspect their structures, extract public keys, and derive a shared secret between two local X25519 parties. You will explain which key type is appropriate for signing and which for key agreement.

## Difficulty

Beginner to intermediate. You need the RSA key lab from [[OpenSSL-RSA-Key-Generation]] as a baseline.

## Learning Outcomes

After completing this lab you will be able to:

- List supported curves with `openssl ecparam -list_curves`.
- Generate a P-256 key with `genpkey -algorithm EC` and `-pkeyopt`.
- Generate Ed25519 and X25519 keys with named algorithms.
- Inspect keys with `openssl pkey -text -noout`.
- Extract public keys with `-pubout`.
- Derive an X25519 shared secret with `openssl pkeyutl -derive`; see [[X25519]].

## Prerequisites

- [[Introduction-to-ECC]], [[Curve25519]], [[Ed25519]], and [[X25519]] from Module 3.
- [[OpenSSL-RSA-Key-Generation]] from this category.
- [[C-OpenSSL-X25519]] for the C equivalent.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| OpenSSL CLI | Generate and inspect keys | 3.x |
| Shell | Run commands | any |

## Environment Setup

```bash
mkdir -p ~/crypto-labs/openssl/ecc-keys
cd ~/crypto-labs/openssl/ecc-keys
umask 077
openssl version
openssl ecparam -list_curves | head -20
openssl list -public-key-algorithms | grep -i -E 'EC|X25519|ED25519'
```

`openssl ecparam -list_curves` prints curve names and descriptions. The exact list depends on the build. `prime256v1` is the OpenSSL name for NIST P-256.

## Initial State

An empty directory. No keys exist. All generated keys are local and disposable.

## Step-by-Step Procedure

1. List supported curves and identify prime256v1.
2. Generate a P-256 key with explicit curve and named-curve encoding.
3. Inspect the key and note the public and private components.
4. Generate Ed25519 and X25519 keys.
5. Extract public keys from all three.
6. Generate a second X25519 key pair and derive the shared secret on both sides.
7. Compare the two derived secrets.

## Commands and Code

Generate a P-256 key:

```bash
openssl genpkey -algorithm EC \
  -pkeyopt ec_paramgen_curve:prime256v1 \
  -pkeyopt ec_param_enc:named_curve \
  -out lab_p256.pem
```

`-algorithm EC` selects elliptic-curve key generation. `ec_paramgen_curve:prime256v1` chooses the curve. `ec_param_enc:named_curve` stores the curve by name rather than embedding explicit parameters, which is shorter and interoperable.

Inspect it:

```bash
openssl pkey -in lab_p256.pem -text -noout | head -25
openssl pkey -in lab_p256.pem -pubout -out lab_p256_pub.pem
```

The text output shows the private scalar, the public point in both uncompressed and compressed form, and the ASN.1 OID for the named curve. The public point is roughly 65 bytes uncompressed, compared with a 384-byte RSA modulus at similar security.

Generate Ed25519 and X25519 keys:

```bash
openssl genpkey -algorithm ED25519 -out lab_ed25519.pem
openssl genpkey -algorithm X25519  -out lab_x25519.pem

openssl pkey -in lab_ed25519.pem -text -noout
openssl pkey -in lab_x25519.pem  -text -noout

openssl pkey -in lab_ed25519.pem -pubout -out lab_ed25519_pub.pem
openssl pkey -in lab_x25519.pem  -pubout -out lab_x25519_pub.pem
```

No curve parameter is needed for Ed25519 or X25519 because the curve is fixed by the algorithm. Both use 32-byte private seeds and 32-byte public values. Ed25519 is for signatures; X25519 is for key agreement; see [[C-OpenSSL-Ed25519]] and [[C-OpenSSL-X25519]].

Derive a shared secret locally:

```bash
openssl genpkey -algorithm X25519 -out peer_x25519.pem
openssl pkey -in peer_x25519.pem -pubout -out peer_x25519_pub.pem

openssl pkeyutl -derive -inkey lab_x25519.pem \
  -peerkey peer_x25519_pub.pem -out secret_alice.bin
openssl pkeyutl -derive -inkey peer_x25519.pem \
  -peerkey lab_x25519_pub.pem -out secret_bob.bin

cmp secret_alice.bin secret_bob.bin && echo "shared secrets match"
wc -c secret_alice.bin
```

`openssl pkeyutl -derive` performs the Diffie-Hellman computation. `-inkey` supplies the local private key, `-peerkey` the other party's public key, and `-out` the raw shared secret, which is 32 bytes for X25519. The `cmp` command confirms both sides agree.

## Expected Output

Illustrative output:

```text
shared secrets match
32 secret_alice.bin
```

Key text output varies by version and should not be treated as a fixed vector. The two derived secret files must be identical and exactly 32 bytes.

## Technical Explanation

An EC key consists of a private scalar $d$ and a public point $Q = dG$, where $G$ is the curve's base point. For P-256, the scalar is 32 bytes and the uncompressed public point is 65 bytes. Security is about 128 bits, comparable to 3072-bit RSA, but keys and operations are much smaller and often faster.

Named-curve encoding stores an object identifier for the curve instead of the curve equation and base point. This is the interoperable choice. Explicit parameters are supported but are discouraged because they can hide weak curves.

Ed25519 and X25519 use Curve25519 in different ways. Ed25519 is a signature scheme on the twisted Edwards form and signs the raw message. X25519 is a Diffie-Hellman function on the Montgomery form and produces a shared secret. Their keys are both 32 bytes but are not interchangeable.

`pkeyutl -derive` is the CLI equivalent of `EVP_PKEY_derive`. The raw output is not a symmetric key: it should be passed through a KDF such as HKDF with protocol-specific context; see [[HKDF]] and [[OpenSSL-Hashing]].

### Key sizes and curve choices

A P-256 key gives roughly 128 bits of security, comparable to a 3072-bit RSA key, but with a 32-byte private scalar and a 65-byte uncompressed public point. P-384 raises the security level to about 192 bits and is sometimes required by government profiles; P-521 gives about 256 bits. Larger curves are available but rarely necessary. The curve name matters: OpenSSL calls NIST P-256 `prime256v1`, and using the wrong spelling produces an error rather than a different curve; see [[NIST-Curves]].

Ed25519 and X25519 both target about 128 bits of security and are fixed to Curve25519, so they need no curve parameter. They are not interchangeable: Ed25519 private keys are seeds for deterministic signatures, while X25519 private keys are clamped scalars for Diffie-Hellman. Reusing one key type as the other is not supported and would be unsafe even if it were possible.

Named-curve encoding is the interoperable choice. Explicit parameters embed the curve equation and base point in every certificate, which is larger and can conceal a deliberately weak curve. Verification software increasingly rejects explicit parameters. The `-pkeyopt ec_param_enc:named_curve` flag in the lab makes the choice explicit.

For key storage, the same rules apply as for RSA keys: restrictive file permissions, encryption at rest where appropriate, and deletion of lab keys at the end. ECC keys are small enough to be copied easily, which makes it easy to lose track of copies; see [[Key-Storage]] in `Practical-Implementations/Key-Management/`.

### Verifying key ownership

Generating a key pair is not the same as proving that two parties hold matching keys. A simple local check is to sign a short message with one private key and verify it with the other party's public key, as in [[OpenSSL-Digital-Signatures]]. For X25519 keys, the derivation test in this lab already proves that the public values correspond to the private scalars: a mismatched pair produces different secrets.

Keep this distinction in mind when reading certificates. A certificate contains a public key and a name; the holder proves ownership during the TLS handshake by signing with the corresponding private key. If that signature fails, the certificate may be perfectly valid but presented by the wrong party; see [[Key-Substitution]].

## Mathematical Explanation

For an elliptic curve over a finite field, scalar multiplication computes $dG$ by repeated point addition and doubling. The security rests on the elliptic-curve discrete logarithm problem: recovering $d$ from $Q$ is infeasible for a well-chosen curve.

Diffie-Hellman works because $d_A Q_B = d_A d_B G = d_B Q_A$. Both parties compute the same point and encode its $x$ coordinate as a 32-byte value. X25519 uses a Montgomery ladder that is naturally constant-time and works only with $x$ coordinates.

P-256 has a 256-bit prime field and a base point of prime order approximately $2^{256}$, giving about 128 bits of security. Curve25519 uses the prime $2^{255}-19$ and a base point of order slightly above $2^{252}$, also giving about 128 bits.

## Security Analysis

ECC gives more security per bit than RSA, which is why it dominates modern protocols. The risks are mostly operational: using a non-standard curve, reusing keys across protocols, or confusing signing and agreement keys. OpenSSL's named curves and named algorithms avoid most curve-selection mistakes.

Ed25519 has deterministic nonce generation, which removes a class of failures seen in ECDSA. X25519 accepts all 32-byte public keys and performs the necessary checks internally. Both are strong choices for new designs; see [[ECC-Security-Considerations]].

The derived X25519 secret is unauthenticated. An attacker who can replace public keys can run a man-in-the-middle attack. Combine it with signatures or certificates in a real protocol; see [[Authenticated-Key-Exchange]] and [[OpenSSL-TLS-Testing]].

## Verification

Verify the following:

- The P-256 key reports a 256-bit private scalar and a named curve OID.
- Ed25519 and X25519 keys each contain 32-byte values.
- Public key extraction succeeds for all three key types.
- The two X25519 shared secrets are identical and 32 bytes.
- Regenerating the peer key produces a different shared secret.

## Common Errors

- Using `ec_paramgen_curve:P-256`. OpenSSL expects the name `prime256v1` for NIST P-256.
- Using an Ed25519 key with `pkeyutl -derive`. Ed25519 is for signatures, not agreement.
- Forgetting `umask 077`, leaving private key files world-readable.
- Treating the raw derived secret as a ready-to-use AES key.
- Using `openssl ecparam -genkey` from older tutorials. `genpkey` is preferred in 3.x.

## Troubleshooting

If `genpkey` reports an unsupported curve, check the exact spelling from `openssl ecparam -list_curves`. Some builds disable less common curves.

If `pkeyutl -derive` fails, confirm that `-inkey` is a private X25519 key and `-peerkey` is a public X25519 key. Swapping the two sides in a test produces different secrets rather than an error, so check the result with `cmp`.

## Cleanup

```bash
rm -f lab_p256.pem lab_p256_pub.pem lab_ed25519.pem lab_ed25519_pub.pem \
      lab_x25519.pem lab_x25519_pub.pem peer_x25519.pem peer_x25519_pub.pem \
      secret_alice.bin secret_bob.bin
```

All keys and derived secrets are disposable lab material.

## Knowledge Check

1. What is the OpenSSL name for NIST P-256?
2. Why does `ec_param_enc:named_curve` improve interoperability?
3. What is the difference between Ed25519 and X25519?
4. How large is an X25519 derived secret and can it be used directly as an AES key?
5. What is missing from a bare X25519 exchange that makes it vulnerable to interception?

## References

- [openssl-genpkey command manual page](https://docs.openssl.org/3.0/man1/openssl-genpkey/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [openssl-pkeyutl command manual page](https://docs.openssl.org/3.0/man1/openssl-pkeyutl/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748) — IETF, 2016. Accessed 2026-11-24.
- [RFC 8032: EdDSA](https://www.rfc-editor.org/rfc/rfc8032) — IETF, 2017. Accessed 2026-11-24.
- [FIPS 186-5: Digital Signature Standard, allowed elliptic curves](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf) — NIST, 2023. Accessed 2026-11-24.
