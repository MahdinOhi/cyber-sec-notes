---
title: Lab - Nonce Reuse Demonstration
aliases:
  - GCM Nonce Reuse Lab
tags:
  - cryptography
  - cryptanalysis
  - lab
  - nonces
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab - Nonce Reuse Demonstration

> [!info]+ Key idea
>
> Reusing a nonce with the same AES-GCM key destroys confidentiality and can break authenticity. All it takes is one repeated value, and the evidence is visible with a few lines of local code.

## Lab Title

Encrypting two locally chosen messages under the same key and nonce, showing that their XOR is recoverable, and demonstrating the GHASH forged-tag consequence.

## Objective

Create two AES-GCM ciphertexts with an identical nonce, recover the XOR of the plaintexts without the key, explain how this leads to plaintext recovery when one message is known, and implement a local defensive nonce manager that prevents recurrence.

## Difficulty

Advanced. The learner should understand [[GCM]], [[Nonce-Reuse-Symmetric]], and finite-field arithmetic at a conceptual level.

## Learning Outcomes

After finishing this lab the learner can:

- explain why GCM keystreams repeat when a nonce repeats;
- compute and verify the relation $C_1 \oplus C_2 = P_1 \oplus P_2$;
- recover an unknown plaintext when the other plaintext and both ciphertexts are known;
- describe how repeated nonces expose the GHASH authentication subkey;
- implement a unique nonce generator using a random prefix plus a counter;
- explain the operational controls that prevent nonce reuse.

## Prerequisites

- Module 2 notes on [[GCM]], [[Nonces]], [[Counter-Management]], and [[Nonce-Reuse-Symmetric]].
- The file-encryption labs in this module provide useful context.

## Required Software

- Python 3.11+
- `cryptography` 42 or newer
- Standard library `os`, `struct`, `functools`

## Environment Setup

```bash
mkdir -p ~/crypto-lab/nonce-reuse
cd ~/crypto-lab/nonce-reuse
source ~/crypto-lab/file-gcm/.venv/bin/activate
python -c "import cryptography; print('ready')"
```

## Initial State

The directory is empty. All keys, messages, and nonces are generated locally. No external service or real data is involved.

## Step-by-Step Procedure

1. Generate one AES-256 key and one 12-byte nonce.
2. Encrypt two different dummy messages with that same key and nonce.
3. XOR the ciphertexts and compare with the XOR of the plaintexts.
4. Assume one plaintext is known and recover the other.
5. Explain the authentication consequence using the GHASH polynomial.
6. Implement a defensive nonce manager and verify it never repeats.
7. Clean up.

## Commands and Code

Create the vulnerable encryption:

```python
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
import os

key = os.urandom(32)
nonce = os.urandom(12)          # reused on purpose, once only

p1 = b"ATTACK AT DAWN, dummy local message one"
p2 = b"MEET AT NOON, dummy local message twoxx"

aead = AESGCM(key)
blob1 = aead.encrypt(nonce, p1, None)
blob2 = aead.encrypt(nonce, p2, None)
c1, t1 = blob1[:-16], blob1[-16:]
c2, t2 = blob2[:-16], blob2[-16:]
```

The two encryptions use the same keystream. XORing the ciphertexts cancels it:

```python
def xor(a: bytes, b: bytes) -> bytes:
    return bytes(x ^ y for x, y in zip(a, b))

recovered_xor = xor(c1, c2)
expected_xor = xor(p1, p2)
print("C1 xor C2 equals P1 xor P2:", recovered_xor == expected_xor)
print("plaintext XOR prefix:", expected_xor[:16].hex())
```

Because the attacker typically knows or can guess one plaintext, the other follows directly:

```python
known_p1 = p1
recovered_p2 = xor(known_p1, recovered_xor)
print("recovered P2:", recovered_p2)
print("recovery exact:", recovered_p2 == p2)
```

The two plaintexts must have equal length for this byte-wise XOR. That is arranged here by padding the dummy strings to the same length.

A defensive nonce manager combines a random per-key prefix with a strict counter:

```python
class NonceManager:
    def __init__(self, key: bytes):
        self.key = key
        self.prefix = os.urandom(8)
        self.counter = 0
        self.used = set()

    def next_nonce(self) -> bytes:
        if self.counter >= (1 << 32) - 1:
            raise RuntimeError("nonce space exhausted, rotate the key")
        nonce = self.prefix + self.counter.to_bytes(4, "big")
        self.counter += 1
        if nonce in self.used:
            raise RuntimeError("nonce reuse detected")
        self.used.add(nonce)
        return nonce

manager = NonceManager(key)
nonces = [manager.next_nonce() for _ in range(1000)]
print("unique nonces:", len(set(nonces)) == 1000)
print("first nonce:", nonces[0].hex())
```

The `used` set is a lab-level safety net. A production system would persist the counter durably so a crash cannot roll it back; see [[Counter-Management]].

## Expected Output

Illustrative output from a local run:

```text
C1 xor C2 equals P1 xor P2: True
plaintext XOR prefix: 0c111115630a74611a6f0b0f7b6e4855
recovered P2: b'MEET AT NOON, dummy local message twoxx'
recovery exact: True
unique nonces: True
first nonce: 3f8b1c2d9a0e4f6700000000
```

The nonce prefix and XOR bytes differ every run. The equality checks are the meaningful results.

## Technical Explanation

In CTR mode, which GCM uses for confidentiality, encryption is $C = P \oplus S$ where $S$ is the keystream generated from the key and nonce. With the same key and nonce, $S$ is identical for both messages. Therefore:

\[
C_1 \oplus C_2 = (P_1 \oplus S) \oplus (P_2 \oplus S) = P_1 \oplus P_2
\]

The keystream cancels, leaving the XOR of the plaintexts. If an attacker knows one plaintext, the other is one XOR away. If neither is known, statistical and linguistic techniques can still separate them.

The authentication damage is more subtle. GCM computes a hash subkey $H = \text{AES}_K(0^{128})$ and a tag $T = \text{GHASH}_H(A, C) \oplus \text{AES}_K(J0)$, where J0 depends on the nonce. With the same nonce, J0 and therefore $\text{AES}_K(J0)$ repeat. GHASH is a polynomial in $H$ over GF($2^{128}$). Two messages with the same tag and the same nonce give two polynomials in $H$ with a common value, which can be solved to recover $H$. Once $H$ is known, an attacker can forge tags for arbitrary ciphertexts under that key without knowing the key. This is why nonce reuse in GCM is far worse than in plain CTR mode.

## Mathematical Explanation

Let the GHASH polynomial for a message with associated data $A$ and ciphertext blocks $C_i$ be:

\[
G(H) = \sum_{i=1}^{n} C_i \cdot H^{n-i+1} + (\text{len}(A) \| \text{len}(C)) \cdot H
\]

The tag relation is $T = G(H) \oplus E_K(J0)$. With two messages sharing a nonce, $E_K(J0)$ is the same, so subtracting the two tag equations yields a polynomial equation in $H$. Solving it over GF($2^{128}$) reveals $H$ with high probability when the polynomial is not degenerate. The GF($2^{128}$) multiplication used by GHASH is a polynomial multiplication modulo the AES reduction polynomial $x^{128} + x^7 + x^2 + x + 1$.

## Security Analysis

The only safe rule is that a key and nonce pair must never be used twice. This lab deliberately broke that rule on a local key and dummy messages; nothing external was affected. In production, the consequence is immediate loss of confidentiality for all messages sharing the nonce and potential loss of authenticity for the key.

Operational mitigations include using random 96-bit nonces for low volumes, using a random prefix plus a persistent counter for higher volumes, deriving a fresh key per device or per file so nonce spaces do not overlap, and rotating keys before usage bounds are reached; see [[Key-Rotation]] and [[Nonce-Uniqueness-Tests]].

## Verification

Confirm four items. First, the XOR equality holds. Second, the recovered plaintext equals the original second plaintext. Third, the defensive manager produces 1000 distinct nonces. Fourth, forcing the manager's counter back to a previous value and reusing the same prefix triggers the reuse check. That last check is a deliberate negative test.

## Common Errors

- The XOR relation appears false because the two plaintexts have different lengths. Pad them to equal length before encrypting.
- A `ValueError` about nonce length. GCM's recommended nonce is 12 bytes; use exactly that.
- The defensive manager produces a nonce whose counter portion looks wrong. Use big-endian `to_bytes(4, "big")` consistently.
- Confusing reuse of a nonce under different keys, which is safe, with reuse under the same key, which is not.

## Troubleshooting

Print the two ciphertexts and the two plaintexts in hex and verify the XOR equality by hand for the first byte. If the tag equations are being studied, confirm that both encryptions used the same nonce by printing it.

## Cleanup

```bash
rm -f *
cd ~
```

Run only inside the isolated lab directory.

## Knowledge Check

1. Why do two ciphertexts under the same key and nonce reveal the XOR of the plaintexts?
2. What additional damage does nonce reuse cause in GCM compared with plain CTR?
3. What is the recommended nonce length for GCM and why?
4. Why must the counter in a nonce manager be persisted?

Answers: (1) the identical keystream cancels under XOR; (2) it can expose the GHASH subkey and allow tag forgery; (3) 96 bits, which matches GCM's efficient J0 construction; (4) a crash that rolls the counter back would repeat previously used nonces.

## References

- [NIST SP 800-38D: Galois/Counter Mode and GMAC](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-38D.pdf) — National Institute of Standards and Technology, November 2007. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — IETF, 2008. Accessed 2026-11-24.
- [RFC 8439: ChaCha20 and Poly1305 for IETF Protocols](https://www.rfc-editor.org/rfc/rfc8439) — IETF, 2018. Accessed 2026-11-24.
- [Python cryptography AESGCM documentation](https://cryptography.io/en/latest/hazmat/primitives/aead/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [NIST SP 800-38A: Recommendation for Block Cipher Modes of Operation](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
