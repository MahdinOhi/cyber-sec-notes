---
title: Key Backup
aliases:
  - Key Escrow and Recovery
  - Backing Up Cryptographic Keys
tags:
  - cryptography
  - key-management
  - recovery
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Key Backup

> [!info]+ Key idea
>
> A backup makes a key recoverable after loss. That recoverability is also a new attack surface, because every backup copy is an additional place from which the secret can be stolen.

## Introduction and purpose

Key backup is the controlled creation of additional copies of keying material so that data can be recovered after a device failure, an accidental deletion, or the departure of the only person who knew a passphrase. Key escrow is a related arrangement in which a trusted third party holds a copy for recovery purposes, often under defined legal or organisational conditions.

Backup is one of the most uncomfortable parts of key management. A key that has no backup can be lost forever, making all data encrypted under it unrecoverable. A key that has many backups is easier to steal. The design task is to find the smallest amount of recoverability that meets the business need, and to protect those copies more carefully than the live key.

This note connects to [[Key-Storage]], because backup copies must be protected at least as strongly as primary copies, and to [[Key-Destruction]], because a backup that is not wiped when the key is retired quietly defeats destruction.

## The complete key lifecycle in context

Backup is stage 10 in the lifecycle, reached after a key expires or is retired from active use. It also applies to active keys in high-availability systems, where losing the key means losing service.

```mermaid
flowchart TD
    A["1 Plan and policy: algorithm, key size, lifetime"] --> B["2 Generate: unpredictable random keying material"]
    B --> C["3 Register and label: owner, purpose, ID, dates"]
    C --> D["4 Distribute and install: secure channel to authorised entity"]
    D --> E["5 Store and protect: secrets inside a trust boundary"]
    E --> F["6 Use: encrypt, decrypt, sign, verify, derive"]
    F --> G{"7 Rotate: replace at end of crypto period"}
    G -->|"still valid"| F
    G -->|"new key active"| H["8 Retire old key from new operations"]
    H --> I["9 Expire: reach end of lifetime"]
    I --> J["10 Archive or escrow: recovery of old data only"]
    I --> K["11 Revoke: emergency invalidation"]
    K --> L["12 Destroy: cryptographically erase all copies"]
    J --> L
    L --> A
```

The diagram places backup on the path to destruction. That is the critical relationship: a backup is temporary. If copies are created and never tracked, the system eventually has an unknown number of live secrets in unknown places.

## How backup failures defeat strong algorithms

Backup does not weaken the mathematics of AES or RSA. It weakens the assumption that only authorised parties hold the key. Failure patterns include:

- Backups stored unencrypted on a portable drive or in a general-purpose backup system whose operators are not authorised to see keys.
- Recovery material split incorrectly, so that one person can reconstruct the secret alone.
- No inventory of copies, so destruction cannot be verified.
- A recovery key that is never used or tested, and turns out to be invalid when needed.
- Backups restored into a development environment, spreading the production secret into a less controlled setting.

A backup that is easy to steal is equivalent to publishing the key. A backup that cannot be restored is equivalent to losing it. Both are failures of the same control.

## Backup designs

Single-copy encrypted backup is the simplest form. The key is encrypted under a recovery key and stored in a separate location. The recovery key must be held under different controls from the backup itself, or the protection is meaningless.

Split knowledge, often implemented with Shamir's Secret Sharing, divides a secret into $n$ shares such that any $k$ of them can reconstruct it, while $k-1$ shares reveal nothing. The mathematics is based on polynomial interpolation over a finite field: a polynomial of degree $k-1$ is determined by $k$ points, and fewer points leave the constant term unconstrained. This is a genuine information-theoretic property when shares are random and independent.

Threshold schemes are useful for organisation-level recovery because they require cooperation between several people. They are not a substitute for access control on the live key.

Hardware-backed backup uses an HSM or TPM to export a key in encrypted form that can only be imported into another approved module. This keeps the key inside a hardware boundary throughout its life.

Cloud key management services handle backup internally with redundancy across regions; the operator controls access policy rather than copies; see [[Cloud-Key-Management]].

## Practical procedure with code

The example below splits a dummy 32-byte recovery key into five shares with a threshold of three using a small local implementation of Shamir's scheme over GF(256). It is educational code, not a production library, and uses `secrets` for all randomness.

```python
import secrets

# Educational GF(256) arithmetic with AES polynomial x^8+x^4+x^3+x+1.
def gmul(a: int, b: int) -> int:
    p = 0
    for _ in range(8):
        if b & 1:
            p ^= a
        hi = a & 0x80
        a = (a << 1) & 0xFF
        if hi:
            a ^= 0x1B
        b >>= 1
    return p

def eval_poly(coeffs, x):
    y = 0
    for c in reversed(coeffs):
        y = gmul(y, x) ^ c
    return y

def ginv(a: int) -> int:
    for candidate in range(1, 256):
        if gmul(a, candidate) == 1:
            return candidate
    raise ValueError("no inverse")

secret = secrets.token_bytes(32)
n, k = 5, 3
shares = []
for byte_value in secret:
    coeffs = [byte_value] + [secrets.randbelow(256) for _ in range(k - 1)]
    for x in range(1, n + 1):
        shares.append((x, eval_poly(coeffs, x)))

# Each share is a list of 32 byte values with its x coordinate.
by_x = {x: [] for x in range(1, n + 1)}
for x, y in shares:
    by_x[x].append(y)
print("shares created:", len(by_x))
print("first share (hex prefix):", bytes(by_x[1][:6]).hex())

# Reconstruct from any k shares using Lagrange interpolation at x=0.
def reconstruct(chosen):
    result = bytearray(32)
    for i, (xi, yi) in enumerate(chosen):
        basis = 1
        for j, (xj, _) in enumerate(chosen):
            if i != j:
                basis = gmul(basis, gmul(xj, ginv(xi ^ xj)))
        for pos in range(32):
            result[pos] ^= gmul(yi[pos], basis)
    return bytes(result)

chosen = [(x, by_x[x]) for x in (1, 3, 5)]
assert reconstruct(chosen) == secret
print("reconstruction from 3 of 5: ok")
```

Important points. The finite field GF(256) uses the same reduction polynomial as AES, which makes multiplication well-defined and closed. The threshold of three means any three shares reconstruct the secret and any two shares give no information. The shares must be stored separately, ideally with different custodians and in different physical locations, and each share should be labelled with a key identifier.

A simpler production-oriented option is to encrypt the key with a passphrase and store the encrypted file in a protected vault:

```python
from cryptography.hazmat.primitives import serialization
from cryptography.hazmat.primitives.asymmetric import rsa

key = rsa.generate_private_key(public_exponent=65537, key_size=3072)
blob = key.private_bytes(
    encoding=serialization.Encoding.PEM,
    format=serialization.PrivateFormat.PKCS8,
    encryption_algorithm=serialization.BestAvailableEncryption(b"lab-recovery-passphrase-456"),
)
print("encrypted backup bytes:", len(blob))
```

The passphrase shown is a dummy laboratory value. It must be generated with a secure source and stored under separate controls in reality.

## Verification

Verify a backup by actually restoring it in an isolated lab, then compare a hash of the restored key with a hash recorded at creation. Also test that fewer than the threshold number of shares cannot reconstruct the secret, and that every backup copy appears in the inventory. An untested backup is not a backup.

## Security analysis

The main controls are separation, encryption, inventory, and testing. Store backup copies encrypted, in a different trust domain from the live key, with access requiring more than one authorised person. Record the location, format, creation date, and custodian of every copy. Include backups in the destruction procedure so that no copy survives the key.

Be careful with escrow: a third party holding a recovery copy can be compelled or compromised. Threshold schemes reduce that risk because no single custodian holds the whole secret.

## Common errors and troubleshooting

- A share file is corrupted, so reconstruction returns a different secret. Store a hash of the expected secret for verification and keep spare shares.
- Reconstruction fails after changing the ordering of shares. The x coordinates must be kept with the values and used exactly as generated.
- A backup restores successfully into production but exposes the key to developers because the same backup was used for testing. Use separate dummy keys in development.
- Destruction is declared complete but an old backup still exists. Maintain a copy inventory and check it during destruction.

## Summary

Key backup provides recoverability at the cost of additional secret copies. Protect each copy as strongly as the original, separate the recovery secret from the backup, consider threshold sharing for organisational recovery, test restoration regularly, and track every copy so it can be destroyed later. A backup is a temporary extension of the key's life, not a permanent archive.

## References

- [NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management, Part 1: General](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — National Institute of Standards and Technology, May 2020. Accessed 2026-11-24.
- [NIST SP 800-88 Rev. 1: Guidelines for Media Sanitization](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-88r1.pdf) — National Institute of Standards and Technology, September 2014. Accessed 2026-11-24.
- [Shamir, A. (1979). How to Share a Secret](https://dl.acm.org/doi/10.1145/359168.359176) — Adi Shamir, Communications of the ACM, 22(11), 1979. Accessed 2026-11-24.
- [RFC 5958: Asymmetric Key Packages](https://www.rfc-editor.org/rfc/rfc5958) — IETF, 2010. Accessed 2026-11-24.
- [Python secrets module documentation](https://docs.python.org/3/library/secrets.html) — Python Software Foundation, current. Accessed 2026-11-24.
