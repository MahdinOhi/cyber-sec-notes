---
title: "X25519 Key Exchange"
aliases:
  - Python X25519 Lab
  - RFC 7748 Diffie-Hellman Vectors
tags:
  - cryptography
  - python
  - ecc
  - key-exchange
  - lab
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# X25519 Key Exchange

> [!info]+ Key idea
>
> X25519 is a Diffie-Hellman key agreement scheme built on the Montgomery curve Curve25519. Two parties exchange 32-byte public keys and independently compute the same shared secret. This lab reproduces the RFC 7748 vectors, derives a symmetric key with HKDF, and explains why the exchange must be authenticated.

> [!warning]+ Unauthenticated exchange is vulnerable
>
> A bare Diffie-Hellman exchange does not prove who is on the other end and is vulnerable to a man-in-the-middle attack. The RFC private keys here are public test data. Real deployments authenticate the exchange with signatures or certificates, as in [[TLS-1.3]].

## Lab Title

X25519 Key Exchange — computing a shared secret with the `cryptography` library, verifying RFC 7748 vectors, and deriving an authenticated session key.

## Objective

By the end of this lab you will be able to:

1. Generate X25519 key pairs and serialise public keys.
2. Compute a shared secret with `exchange`.
3. Reproduce the official RFC 7748 Alice and Bob vectors.
4. Derive a symmetric key from the shared secret with HKDF.
5. Explain why the raw shared secret must not be used directly as a key.
6. State why authentication is required to prevent man-in-the-middle attacks.

## Difficulty

Intermediate. You need [[X25519]], [[Diffie-Hellman-Key-Exchange]], and [[HKDF]].

## Learning Outcomes

After completing this lab you can:

- Describe the Montgomery ladder and why it is constant-time.
- Explain why both parties compute the same value.
- Derive separate client-to-server and server-to-client keys with labels.
- Recognise the need for ephemeral keys and forward secrecy.
- Avoid common misuses such as using the raw shared secret directly.

## Prerequisites

- [[X25519]], [[Curve25519]], [[Elliptic-Curve-Diffie-Hellman]], [[Key-Agreement]].
- [[HKDF-Key-Derivation]], [[Man-in-the-Middle-DH]].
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

A fresh directory with an active environment. No key files are created. The RFC vector supplies fixed public private keys for Alice and Bob.

## Step-by-Step Procedure

1. Confirm the environment and library version.
2. Create `x25519_key_exchange.py` with the code below.
3. Run it and confirm the RFC public keys and shared secret match.
4. Confirm two fresh parties derive the same secret.
5. Confirm labelled HKDF outputs differ by direction.
6. Complete verification and cleanup.

## Commands and Code

```python
"""X25519 key exchange lab. RFC vector keys are public test data only."""

from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import x25519
from cryptography.hazmat.primitives.kdf.hkdf import HKDF

ALICE_PRIVATE = bytes.fromhex(
    "77076d0a7318a57d3c16c17251b26645"
    "df4c2f87ebc0992ab177fba51db92c2a"
)
BOB_PRIVATE = bytes.fromhex(
    "5dab087e624a8a4b79e17f8b83800ee6"
    "6f3bb1292618b6fd1c2f8b27ff88e0eb"
)


def raw_public(private: x25519.X25519PrivateKey) -> bytes:
    """Return the 32-byte raw public key."""
    return private.public_key().public_bytes(
        encoding=serialization.Encoding.Raw,
        format=serialization.PublicFormat.Raw,
    )


def derive_key(shared: bytes, label: bytes) -> bytes:
    """Derive a labelled 32-byte symmetric key from a shared secret."""
    return HKDF(algorithm=hashes.SHA256(), length=32, salt=None, info=label).derive(shared)


def rfc_vector() -> None:
    """Reproduce the RFC 7748 section 5.2 Alice and Bob exchange."""
    alice = x25519.X25519PrivateKey.from_private_bytes(ALICE_PRIVATE)
    bob = x25519.X25519PrivateKey.from_private_bytes(BOB_PRIVATE)
    alice_pub, bob_pub = raw_public(alice), raw_public(bob)
    alice_shared = alice.exchange(x25519.X25519PublicKey.from_public_bytes(bob_pub))
    bob_shared = bob.exchange(x25519.X25519PublicKey.from_public_bytes(alice_pub))
    print("RFC 7748 key exchange")
    print("  Alice public:", alice_pub.hex())
    print("  Bob public:", bob_pub.hex())
    print("  Alice public matches:", alice_pub.hex()
          == "8520f0098930a754748b7ddcb43ef75a0dbf3a0d26381af4eba4a98eaa9b4e6a")
    print("  Bob public matches:", bob_pub.hex()
          == "de9edb7d7b7dc1b4d35b61c2ece435373f8343c85b78674dadfc7e146f882b4f")
    print("  shared secret:", alice_shared.hex())
    print("  shared matches RFC:", alice_shared.hex()
          == "4a5d9d5ba4ce2de1728e3bf480350f25e07e21c947d19e3376f09b3c1e161742")
    print("  both sides agree:", alice_shared == bob_shared)


def main() -> None:
    rfc_vector()

    alice = x25519.X25519PrivateKey.generate()
    bob = x25519.X25519PrivateKey.generate()
    shared_a = alice.exchange(bob.public_key())
    shared_b = bob.exchange(alice.public_key())
    print("\nFresh ephemeral exchange")
    print("  public key length:", len(raw_public(alice)), "bytes")
    print("  shared secret length:", len(shared_a), "bytes")
    print("  both sides agree:", shared_a == shared_b)

    c2s = derive_key(shared_a, b"lab client to server v1")
    s2c = derive_key(shared_b, b"lab server to client v1")
    print("  directional keys differ:", c2s != s2c)
    print("  derived key length:", len(c2s), "bytes")


if __name__ == "__main__":
    main()
```

Line-by-line notes on the important parts:

- `X25519PrivateKey.from_private_bytes` loads a 32-byte scalar. The RFC values are public test data.
- `raw_public` returns the 32-byte encoded public key. X25519 public keys are compressed u-coordinates.
- `exchange` performs scalar multiplication of the peer public key by the local private scalar. Both sides obtain the same 32-byte value because scalar multiplication is commutative in the group, as explained in [[X25519]].
- `derive_key` uses HKDF-SHA256 with a label so that traffic in each direction gets a different key. Sending the raw shared secret straight to AES-GCM would be a serious mistake.
- `X25519PrivateKey.generate()` uses the system's secure random generator for fresh ephemeral keys.

Run it:

```bash
python x25519_key_exchange.py
```

## Expected Output

Illustrative output from Python 3.13 with cryptography 50.0.0 follows. The RFC values are fixed and verified; the fresh exchange outputs are stable in structure.

```text
RFC 7748 key exchange
  Alice public: 8520f0098930a754748b7ddcb43ef75a0dbf3a0d26381af4eba4a98eaa9b4e6a
  Bob public: de9edb7d7b7dc1b4d35b61c2ece435373f8343c85b78674dadfc7e146f882b4f
  Alice public matches: True
  Bob public matches: True
  shared secret: 4a5d9d5ba4ce2de1728e3bf480350f25e07e21c947d19e3376f09b3c1e161742
  shared matches RFC: True
  both sides agree: True

Fresh ephemeral exchange
  public key length: 32 bytes
  shared secret length: 32 bytes
  both sides agree: True
  directional keys differ: True
  derived key length: 32 bytes
```

The RFC shared secret matches exactly, confirming correct scalar handling and public-key encoding.

## Technical Explanation

X25519 uses the Montgomery curve $v^2 = u^3 + 486662 u^2 + u$ over the field $2^{255}-19$. It only needs the u-coordinate, so public keys are 32 bytes. The scalar multiplication uses the Montgomery ladder, which performs the same sequence of operations regardless of the secret bits, providing strong resistance to timing side channels.

The shared secret produced by `exchange` is not uniformly distributed and must be processed by a KDF. HKDF extracts and expands it into keys suitable for AEAD encryption. Using different labels gives independent keys for each direction of a connection, as implemented in [[HKDF-in-TLS]] and [[TLS-1.3]].

X25519 is used in TLS 1.3, WireGuard, Signal, and SSH. It offers about 128 bits of security with small keys and fast computation. A related construction, X448, offers a higher security level.

Crucially, Diffie-Hellman alone does not authenticate. An attacker who can intercept and replace public keys can establish separate secrets with both parties. Authentication through signatures or certificates is required, as discussed in [[Man-in-the-Middle-DH]].

## Mathematical Explanation

Let $n = 2^{255}-19$ be the field prime. Curve25519 in Montgomery form is:

$$v^2 = u^3 + 486662 u^2 + u \pmod n$$

Define the variables:

- $d_A$ and $d_B$ are the private scalars of Alice and Bob.
- $u_A = X25519(d_A, 9)$ and $u_B = X25519(d_B, 9)$ are the public keys, where 9 is the standard base point u-coordinate.
- $Z = X25519(d_A, u_B) = X25519(d_B, u_A)$ is the shared secret.

The equality follows from the commutativity of scalar multiplication in the prime-order subgroup:

$$d_A(d_B B) = d_B(d_A B) = (d_A d_B)B$$

where $B$ is the base point. The u-coordinate of this point is the shared value.

Numerical check from RFC 7748: Alice's private scalar produces public key $\texttt{8520f009...b4e6a}$, Bob's produces $\texttt{de9edb7d...882b4f}$, and both compute shared secret $\texttt{4a5d9d5b...161742}$. The lab reproduces all three exactly.

HKDF then computes:

$$\text{PRK} = \text{HMAC}(0^{32}, Z), \qquad K_{\text{dir}} = \text{HMAC}(\text{PRK}, label \| \texttt{0x01})$$

with different labels yielding the two directional keys.

## Security Analysis

Using ephemeral keys for each session gives forward secrecy: compromising a long-term key later does not reveal past session keys, as explained in [[Forward-Secrecy-DH]]. Static X25519 keys lack this property.

The raw shared secret must never be used directly. It may contain small-subgroup contributions or non-uniform bits. HKDF with a proper salt and labels produces safe keys; RFC 7748 notes that all-X25519 shared secrets should be checked for low-order points, which the library handles.

Authentication is essential. A TLS 1.3 handshake signs or MACs the transcript including the key share, binding the exchange to the peer's identity, as described in [[Authenticated-Key-Exchange]]. Without that step, this lab demonstrates only the mathematics, not a secure protocol.

Private scalars must be generated securely and erased after use where possible. Python's immutable bytes make reliable erasure difficult, which is one reason high-assurance systems use native libraries with explicit memory clearing.

A comparison with classical finite-field Diffie-Hellman shows why X25519 is widely preferred:

| Property | X25519 | Finite-field DH |
|---|---|---|
| Public key size | 32 bytes | Typically 256 bytes or more |
| Private scalar size | 32 bytes | Typically 256 bits |
| Security level | About 128 bits | Depends on prime size |
| Side-channel design | Constant-time ladder | Requires careful implementation |
| Parameter choice | Fixed curve, no weak groups | Must validate received parameters |

Finite-field DH allows an attacker to send malicious group parameters, which is why protocols that use it must validate them, as discussed in [[Weak-DH-Parameter-Attacks]]. X25519 fixes the curve and rejects low-order points internally, removing that entire class of protocol error.

Finally, the shared secret is only the starting point. Real protocols combine it with the handshake transcript, derive directional keys with HKDF, and authenticate the exchange with signatures or certificates. Skipping any of those steps leaves a connection that is encrypted but not authenticated.

## Verification

1. Confirm the RFC public keys and shared secret match the published hex exactly.
2. Confirm both parties compute the same secret.
3. Confirm public keys and shared secrets are 32 bytes.
4. Confirm the two labelled HKDF outputs differ.
5. Confirm the derived key length is 32 bytes.
6. Run twice and confirm fresh ephemeral keys produce different shared secrets.
7. Confirm no `random` module is imported.

## Common Errors

- Using the raw shared secret as an AES key without HKDF.
- Using the same label for both directions, causing key reuse.
- Assuming the exchange authenticates the peer; it does not.
- Reusing static private keys when forward secrecy is required.
- Passing a 64-byte value to `from_private_bytes`; X25519 expects 32 bytes.

## Troubleshooting

If the RFC vector fails, confirm the private key hex strings are exactly 32 bytes and copied correctly. If a `ValueError` appears in `exchange`, confirm the peer key is an `X25519PublicKey` object. If directional keys are equal, check the label strings.

## Cleanup

```bash
deactivate
cd ..
rm -rf x25519-key-exchange-lab
```

On Windows PowerShell use `Remove-Item -Recurse -Force x25519-key-exchange-lab`. No persistent keys were created.

## Knowledge Check

1. Write the curve equation for Curve25519 in Montgomery form.
2. Why do both parties compute the same shared secret?
3. Why must the shared secret pass through HKDF?
4. What is the man-in-the-middle problem with unauthenticated DH?
5. How does ephemeral key exchange provide forward secrecy?
6. Why is the Montgomery ladder resistant to timing attacks?

## References

- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748) — IETF, 2016. Accessed 2026-11-24.
- [RFC 8446: TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Accessed 2026-11-24.
- [Python cryptography documentation: X25519](https://cryptography.io/en/latest/hazmat/primitives/asymmetric/x25519/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [Curve25519: new Diffie-Hellman speed records](https://cr.yp.to/ecdh/curve25519-20060209.pdf) — D. J. Bernstein, 2006. Accessed 2026-11-24.
- [RFC 5869: HKDF](https://www.rfc-editor.org/rfc/rfc5869) — IETF, 2010. Accessed 2026-11-24.
