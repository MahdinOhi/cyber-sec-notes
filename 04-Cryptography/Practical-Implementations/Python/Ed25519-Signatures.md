---
title: "Ed25519 Signatures"
aliases:
  - Python Ed25519 Lab
  - RFC 8032 Signature Vectors
tags:
  - cryptography
  - python
  - ecc
  - signatures
  - lab
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Ed25519 Signatures

> [!info]+ Key idea
>
> Ed25519 is an elliptic-curve signature scheme using the Edwards curve Curve25519. It is fast, deterministic, has small keys and signatures, and is designed to avoid many implementation pitfalls. This lab generates and verifies signatures with the `cryptography` library and reproduces the official RFC 8032 test vector.

> [!warning+] Dummy seed only
>
> The seed in the RFC vector is public test data. Real signing keys must be generated with `secrets.token_bytes(32)` or by the library and stored securely, as described in `Practical-Implementations/Key-Management/`.

## Lab Title

Ed25519 Signatures — signing and verifying messages, reproducing RFC 8032 TEST 1, and detecting tampered signatures.

## Objective

By the end of this lab you will be able to:

1. Generate an Ed25519 private key and extract its public key.
2. Sign a message and verify the signature.
3. Reproduce the RFC 8032 TEST 1 vector byte for byte.
4. Explain why Ed25519 signatures are deterministic.
5. Handle verification failures safely.
6. Compare Ed25519 with ECDSA and RSA-PSS.

## Difficulty

Intermediate. You need [[Digital-Signatures]] and [[Ed25519]] theory.

## Learning Outcomes

After completing this lab you can:

- Describe the EdDSA signing and verification equations at a high level.
- Serialise keys in raw 32-byte form and PEM format.
- Verify a signature over the exact message bytes.
- Explain why signature malleability and nonce reuse are avoided.
- State where Ed25519 is used in practice, including SSH and TLS.

## Prerequisites

- [[Ed25519]], [[EdDSA]], [[Digital-Signatures]], [[Elliptic-Curve-Mathematics]].
- [[RSA-PSS]] for comparison.
- Python 3.11+ with `cryptography` installed.

## Required Software

- Python 3.11+.
- `cryptography` version 42 or newer.
- Terminal and text editor.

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

A fresh directory with an active environment. No key files exist. The RFC vector uses a fixed public seed so results are reproducible.

## Step-by-Step Procedure

1. Confirm the environment and library version.
2. Create `ed25519_signatures.py` with the code below.
3. Run it and confirm the RFC 8032 public key and signature match.
4. Confirm a fresh key signs and verifies correctly.
5. Confirm tampering with the message or signature fails.
6. Confirm signing the same message twice gives the same signature.
7. Complete verification and cleanup.

## Commands and Code

```python
"""Ed25519 signature lab. RFC vector key is public test data only."""

from cryptography.exceptions import InvalidSignature
from cryptography.hazmat.primitives import serialization
from cryptography.hazmat.primitives.asymmetric import ed25519

RFC_SEED = bytes.fromhex(
    "9d61b19deffd5a60ba844af492ec2cc4"
    "4449c5697b326919703bac031cae7f60"
)


def rfc_vector() -> None:
    """Reproduce RFC 8032 TEST 1 with the published seed and empty message."""
    key = ed25519.Ed25519PrivateKey.from_private_bytes(RFC_SEED)
    public_raw = key.public_key().public_bytes(
        encoding=serialization.Encoding.Raw,
        format=serialization.PublicFormat.Raw,
    )
    signature = key.sign(b"")
    print("RFC 8032 TEST 1")
    print("  public key:", public_raw.hex())
    print("  signature:", signature.hex())
    print(
        "  public key matches:",
        public_raw.hex()
        == "d75a980182b10ab7d54bfed3c964073a0ee172f3daa62325af021a68f707511a",
    )
    print(
        "  signature matches:",
        signature.hex()
        == "e5564300c360ac729086e2cc806e828a84877f1eb8e5d974d873e0652249015"
        "55fb8821590a33bacc61e39701cf9b46bd25bf5f0595bbe24655141438e7a100b",
    )
    key.public_key().verify(signature, b"")
    print("  signature verifies: True")


def main() -> None:
    rfc_vector()

    private_key = ed25519.Ed25519PrivateKey.generate()
    public_key = private_key.public_key()
    message = b"Lab document, version 1"
    signature = private_key.sign(message)
    print("\nFresh key round trip")
    print("  public key length:", len(public_key.public_bytes(
        encoding=serialization.Encoding.Raw,
        format=serialization.PublicFormat.Raw,
    )), "bytes")
    print("  signature length:", len(signature), "bytes")
    public_key.verify(signature, message)
    print("  verifies: True")

    try:
        public_key.verify(signature, message + b"!")
        print("  altered message accepted: True")
    except InvalidSignature:
        print("  altered message accepted: False")

    again = private_key.sign(message)
    print("  deterministic signature:", again == signature)

    pem = private_key.private_bytes(
        encoding=serialization.Encoding.PEM,
        format=serialization.PrivateFormat.PKCS8,
        encryption_algorithm=serialization.NoEncryption(),
    )
    print("  PEM header:", pem.decode().splitlines()[0])


if __name__ == "__main__":
    main()
```

Line-by-line notes on the important parts:

- `Ed25519PrivateKey.from_private_bytes(RFC_SEED)` reconstructs a key from a 32-byte seed. The RFC seed is public; this is only for vector testing.
- `public_bytes` with `Encoding.Raw` and `PublicFormat.Raw` returns the 32-byte compressed public key used by Ed25519.
- `key.sign(b"")` produces the RFC TEST 1 signature over the empty message. It is deterministic, so it must match exactly.
- `Ed25519PrivateKey.generate()` uses the operating system's secure random source. No manual seed handling is needed.
- `public_key.verify` raises `InvalidSignature` on failure and returns `None` on success. The lab calls it directly for the valid case and wraps it in `try`/`except` for the negative case.
- Comparing two signatures over the same message demonstrates determinism, a property of EdDSA that avoids the dangerous nonce generation required by ECDSA.

Run it:

```bash
python ed25519_signatures.py
```

## Expected Output

Illustrative output from Python 3.13 with cryptography 50.0.0 follows. The RFC values are fixed and verified; the PEM header is stable.

```text
RFC 8032 TEST 1
  public key: d75a980182b10ab7d54bfed3c964073a0ee172f3daa62325af021a68f707511a
  signature: e5564300c360ac729086e2cc806e828a84877f1eb8e5d974d873e065224901555fb8821590a33bacc61e39701cf9b46bd25bf5f0595bbe24655141438e7a100b
  public key matches: True
  signature matches: True
  signature verifies: True

Fresh key round trip
  public key length: 32 bytes
  signature length: 64 bytes
  verifies: True
  altered message accepted: False
  deterministic signature: True
  PEM header: -----BEGIN PRIVATE KEY-----
```

## Technical Explanation

Ed25519 is an instance of EdDSA over the Edwards curve $-x^2 + y^2 = 1 + d x^2 y^2$ defined over the prime field $p = 2^{255} - 19$. It uses a prime-order subgroup of order $l = 2^{252} + 27742317777372353535851937790883648493$.

Signing derives a deterministic nonce by hashing the private scalar together with the message. This removes the need for a random per-signature nonce, which is the main source of catastrophic failures in ECDSA, as discussed in [[ECDSA]] and [[Weak-Random-Number-Generation]].

Verification checks a curve equation involving the public key, message hash, and signature scalar. The library performs the check in constant time and rejects non-canonical encodings, addressing the malleability concerns that affected earlier designs.

Ed25519 produces 32-byte public keys and 64-byte signatures, smaller than RSA signatures at comparable security. It is widely deployed in SSH, OpenPGP, Signal, and TLS, and is approved for use in TLS 1.3, as described in [[TLS-1.3]].

## Mathematical Explanation

Let $B$ be the base point of the prime-order subgroup, $l$ its order, and $a$ the 32-byte private seed.

Define the variables:

- $h = \text{SHA512}(a)$, split into a 32-byte scalar prefix and a 32-byte hash prefix.
- $s$ is the secret scalar derived from the prefix, with certain bits cleared and set for clamping.
- $A = sB$ is the public key point, encoded as 32 bytes.
- $M$ is the message.

The deterministic nonce is:

$$r = \text{SHA512}(\text{prefix} \| M) \bmod l$$

The signature consists of $R = rB$ and:

$$S = (r + \text{SHA512}(R \| A \| M) \cdot s) \bmod l$$

Verification checks:

$$S B = R + \text{SHA512}(R \| A \| M) \, A$$

Numerical check from RFC 8032 TEST 1: the seed above gives public key $\texttt{d75a9801...707511a}$ and signature $\texttt{e5564300...38e7a100b}$ over the empty message. Both match the lab output byte for byte, confirming correct scalar derivation and encoding.

## Security Analysis

The main implementation risks in signature schemes are nonce reuse and biased nonce generation. Ed25519 avoids both by deriving the nonce deterministically from the secret and message. A faulty random generator cannot cause two signatures to share a nonce, a failure that has broken real ECDSA deployments.

Keys must still be protected. A stolen private key allows perfect forgery, and key generation must use a secure source. The RFC seed is public test data and must never be used to sign anything real.

Signature verification must be constant-time and must reject non-canonical encodings. The `cryptography` library handles both. Applications must verify the exact bytes they intend to authenticate; verifying a different representation of the same logical message is a classic protocol error described in [[Invalid-Signature-Verification]] context.

Ed25519 does not provide confidentiality, only authenticity, integrity, and non-repudiation. Encrypt the message separately if secrecy is required.

A size and deployment comparison helps explain why Ed25519 is often preferred for new protocols:

| Scheme | Public key | Signature | Security basis |
|---|---|---|---|
| Ed25519 | 32 bytes | 64 bytes | Edwards-curve discrete logarithm |
| ECDSA P-256 | 64 bytes uncompressed | 64 bytes | Short-Weierstrass discrete logarithm |
| RSA-2048 PSS | 256 bytes | 256 bytes | Integer factorisation |

Ed25519 also avoids the per-signature random nonce that ECDSA requires, removing an entire category of catastrophic implementation errors. RSA signatures are larger but remain common in certificates because of long-standing infrastructure support.

Key serialisation is another practical consideration. The raw 32-byte form used in the lab is compact but carries no algorithm identifier, so a protocol must state which key type it expects. PEM with PKCS#8, as printed at the end of the lab, embeds algorithm information and is safer for storage. Signing over a canonical encoding of a document, rather than over a human-readable rendering, avoids the classic problem where a verifier checks different bytes from those the signer saw. This is why protocols such as DNSSEC and software bill-of-materials formats define an exact canonical form before signing anything.

## Verification

1. Confirm the RFC public key and signature match the published hex exactly.
2. Confirm the empty-message signature verifies.
3. Confirm a fresh key produces a 32-byte public key and 64-byte signature.
4. Confirm tampering with the message raises `InvalidSignature`.
5. Confirm the same message produces the same signature twice.
6. Confirm the PEM header is `-----BEGIN PRIVATE KEY-----`.
7. Confirm no `random` module is imported.

## Common Errors

- Using a 64-byte seed with `from_private_bytes`; Ed25519 expects 32 bytes.
- Verifying against a modified message representation, such as re-encoded JSON.
- Treating `verify` as returning a Boolean; it returns `None` or raises.
- Using the public RFC seed for real signatures.
- Assuming signatures encrypt the message.

## Troubleshooting

If the RFC vector fails, confirm the seed hex is exactly 32 bytes and that the message is the empty byte string. If verification raises unexpectedly, print the message bytes and confirm no encoding change occurred. If signature lengths differ, confirm the key type is Ed25519 rather than RSA.

## Cleanup

```bash
deactivate
cd ..
rm -rf ed25519-signatures-lab
```

On Windows PowerShell use `Remove-Item -Recurse -Force ed25519-signatures-lab`. No key files are written to disk.

## Knowledge Check

1. What curve and field does Ed25519 use?
2. Why is deterministic nonce generation safer than random nonce generation?
3. What are the public key and signature sizes?
4. Write the verification equation and define its terms.
5. What does a signature prove, and what does it not provide?
6. Where is Ed25519 commonly deployed?

## References

- [RFC 8032: Edwards-Curve Digital Signature Algorithm (EdDSA)](https://www.rfc-editor.org/rfc/rfc8032) — IETF, 2017. Accessed 2026-11-24.
- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748) — IETF, 2016, Curve25519 background. Accessed 2026-11-24.
- [Python cryptography documentation: Ed25519](https://cryptography.io/en/latest/hazmat/primitives/asymmetric/ed25519/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [RFC 8446: TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Accessed 2026-11-24.
- [High-speed high-security signatures](https://ed25519.cr.yp.to/ed25519-20110926.pdf) — D. J. Bernstein, N. Duif, T. Lange, P. Schwabe, B.-Y. Yang, 2011. Accessed 2026-11-24.
