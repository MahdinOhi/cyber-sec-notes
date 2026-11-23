---
title: Lab - Padding Oracle Local Lab
aliases:
  - Padding Oracle Demonstration Lab
tags:
  - cryptography
  - cryptanalysis
  - lab
  - padding
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab - Padding Oracle Local Lab

> [!info]+ Key idea
>
> A service that reveals whether decrypted padding is valid leaks information about the plaintext. This lab builds a deliberately vulnerable local oracle, uses it to recover a byte, and then fixes it.

## Lab Title

Building an intentionally vulnerable CBC padding oracle on the loopback interface, using it to recover the last byte of a locally encrypted block, and replacing it with authenticated encryption.

## Objective

Implement a local function that distinguishes valid from invalid PKCS#7 padding, wrap it in a toy oracle that accepts attacker-chosen ciphertext, perform one step of a padding-oracle attack, and then demonstrate that an AEAD mode removes the oracle entirely.

## Difficulty

Advanced. The learner should understand [[CBC]], [[Padding-Schemes]], and [[Padding-Oracle-Vulnerabilities]] from Module 2 and Module 6.

## Learning Outcomes

After finishing this lab the learner can:

- describe PKCS#7 padding and how a receiver validates it;
- explain why distinct error messages for padding and MAC failures form an oracle;
- compute how many oracle queries are needed per recovered byte;
- recover one byte of plaintext from a locally generated CBC ciphertext;
- explain why encrypt-then-MAC or AEAD prevents the attack;
- apply the defensive rule of uniform error handling.

## Prerequisites

- Module 2 notes on [[CBC]], [[Padding-Schemes]], and [[Authenticated-Encryption]].
- Module 6 notes on [[Padding-Oracle-Attacks]].

## Required Software

- Python 3.11+
- `cryptography` 42 or newer
- Standard library `os`

## Environment Setup

```bash
mkdir -p ~/crypto-lab/padding-oracle
cd ~/crypto-lab/padding-oracle
source ~/crypto-lab/file-gcm/.venv/bin/activate
python -c "import cryptography; print('ready')"
```

## Initial State

The directory is empty. The oracle is a local Python function, not a network service. It answers queries about locally generated ciphertext only. No real server is probed.

## Step-by-Step Procedure

1. Build a PKCS#7 pad and unpad implementation.
2. Encrypt a dummy plaintext with AES-CBC and a random IV.
3. Build a toy oracle that decrypts one block with an attacker-chosen preceding block and reports only whether padding was valid.
4. Vary the final byte of that preceding block until the oracle accepts, and derive the last plaintext byte of the first block.
5. Count the queries needed and generalise to a full block.
6. Replace CBC-without-MAC by AES-GCM and observe that no padding check exists.
7. Clean up.

## Commands and Code

PKCS#7 padding and the vulnerable oracle:

```python
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
import os

BLOCK = 16

def pad(data: bytes) -> bytes:
    n = BLOCK - (len(data) % BLOCK)
    return data + bytes([n]) * n

def unpad(data: bytes) -> bytes:
    n = data[-1]
    if n < 1 or n > BLOCK or data[-n:] != bytes([n]) * n:
        raise ValueError("bad padding")
    return data[:-n]

key = os.urandom(32)
iv = os.urandom(BLOCK)
plaintext = b"LABSECRETENDINGX"        # exactly 16 bytes, ends in X
padded = pad(plaintext)
enc = Cipher(algorithms.AES(key), modes.CBC(iv)).encryptor()
ct = enc.update(padded) + enc.finalize()
print("ciphertext blocks:", len(ct) // BLOCK)

def vulnerable_oracle(candidate_iv: bytes, block: bytes) -> bool:
    dec = Cipher(algorithms.AES(key), modes.CBC(candidate_iv)).decryptor()
    raw = dec.update(block) + dec.finalize()
    try:
        unpad(raw)
        return True
    except ValueError:
        return False
```

The oracle is deliberately simplistic: it accepts a candidate preceding block and one ciphertext block, and reports only whether padding was valid. That is enough to demonstrate the information leak without implementing a full network protocol.

Recover the last byte of the first plaintext block. CBC decryption gives $P_1 = D_K(C_1) \oplus IV$. Modifying the last byte of the IV changes exactly one byte of $P_1$. The attacker tries values until the decrypted padding is valid.

```python
c_first = ct[:BLOCK]

last_plain = None
for guess in range(256):
    probe = bytearray(iv)
    probe[-1] ^= guess
    if vulnerable_oracle(bytes(probe), c_first):
        # Valid padding of length 1 means decrypted last byte equals 0x01.
        last_plain = guess ^ 0x01
        break

print("queries used:", guess + 1)
print("recovered last byte:", chr(last_plain) if 32 <= last_plain < 127 else hex(last_plain))
print("actual last byte:", chr(plaintext[-1]))
```

When the modified preceding block makes the final plaintext byte equal `0x01`, PKCS#7 validation accepts. The relationship is $P'_{\text{last}} = P_{\text{last}} \oplus g$, so setting $P'_{\text{last}} = 1$ gives $P_{\text{last}} = g \oplus 1$.

The AEAD replacement has no padding check at all:

```python
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
nonce = os.urandom(12)
blob = AESGCM(key).encrypt(nonce, plaintext, None)
try:
    AESGCM(key).decrypt(nonce, blob[:-1] + bytes([blob[-1] ^ 1]), None)
    print("UNEXPECTED SUCCESS")
except Exception as exc:
    print("tampered AEAD rejected:", type(exc).__name__)
```

## Expected Output

Illustrative output from a local run:

```text
ciphertext blocks: 2
queries used: 90
recovered last byte: X
actual last byte: X
tampered AEAD rejected: InvalidTag
```

The number of queries varies because it depends on the actual plaintext byte and the random key. It is uniformly distributed between 1 and 256, so an average of about 128 queries recovers one byte. Full block recovery repeats the process from the end backwards, averaging about $128 \times 16 = 2048$ queries per block.

## Technical Explanation

Padding oracle attacks need three ingredients: a ciphertext under a padded mode such as CBC, a receiver that reveals whether padding was valid, and the ability to submit modified ciphertext repeatedly. The oracle need not print a specific message; a difference in response time, status code, or behaviour is enough.

CBC decryption makes the attack possible because the previous ciphertext block is XORed with the decrypted current block. An attacker who can modify the previous block can change a chosen plaintext byte without knowing the key. By observing whether the resulting padding is valid, the attacker learns the original byte.

The standard defence is not to hide the error message but to remove the oracle. Encrypt-then-MAC verifies the authentication tag before decryption and before any padding check. If the tag fails, the receiver returns one generic error and never reveals padding information. AEAD modes such as AES-GCM combine both steps and have no padding at all.

## Mathematical Explanation

For CBC decryption of block $i$:

\[
P_i = D_K(C_i) \oplus C_{i-1}
\]

The attacker modifies $C_{i-1}$ by XORing a byte $g$. The decrypted plaintext byte becomes $P'_i[j] = P_i[j] \oplus g$. PKCS#7 with one padding byte requires $P'_i[15] = 0x01$, so the correct byte is $P_i[15] = g \oplus 0x01$.

Generalising to a padding length $n$, the attacker first fixes the last byte to 1, then searches for the value that makes the last two bytes `0x02 0x02`, and so on. Each byte takes at most 256 oracle queries. The total work for a block is at most $16 \times 256 = 4096$ queries.

## Security Analysis

This lab contains a deliberately vulnerable construction running entirely on local data. It does not contact any external service. The defensive lesson is that error handling is a security boundary: a precise error can be as dangerous as a leaked key.

Mitigations, in order of preference, are to use an AEAD mode, to use encrypt-then-MAC with a separate key for the MAC, to return a single generic error for all decryption failures, and to rate-limit repeated failed decryptions. Rate limiting reduces the speed of an attack but does not remove the underlying oracle.

## Verification

Confirm four results. First, the recovered last byte equals the actual plaintext byte. Second, the query count is at most 256 for one byte. Third, changing the oracle to return the same message for all failures removes the information leak. Fourth, the AEAD version rejects a modified tag without any padding concept. The third check is the key mitigation exercise.

## Common Errors

- The recovered byte is off by one because the XOR target was `0x00` instead of `0x01`. PKCS#7 uses values from 1 to 16, never zero.
- The oracle always returns false because the wrong ciphertext block was passed. The first block of a two-block CBC ciphertext uses the IV as its predecessor.
- A valid padding result occurs for several guesses. That can happen with multi-byte padding; keep searching or check the full padding pattern.
- The AEAD tamper test succeeds because the tag was not part of the modified bytes. Flip the final byte of the blob, which is the tag.

## Troubleshooting

Print the decrypted raw block for a few guesses to see which padding pattern appears. Confirm `unpad` rejects both zero-length padding and values greater than 16. If no guess succeeds, verify that the key and IV used by the oracle match those used for encryption.

## Cleanup

```bash
rm -f *
cd ~
```

Run only inside the isolated lab directory.

## Knowledge Check

1. What three conditions does a padding oracle attack require?
2. Why can an attacker change one plaintext byte by modifying the previous ciphertext block?
3. How many queries are needed on average to recover one byte?
4. Why does AEAD eliminate this attack?

Answers: (1) padded CBC ciphertext, an information leak about padding validity, and the ability to submit modified ciphertext; (2) CBC XORs the previous ciphertext block into the decrypted block; (3) about 128; (4) it authenticates before decryption and has no padding validation to leak.

## References

- [NIST SP 800-38A: Recommendation for Block Cipher Modes of Operation](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [RFC 8017: PKCS #1, RSA Cryptography Specifications Version 2.2, including padding notes](https://www.rfc-editor.org/rfc/rfc8017) — IETF, 2016. Accessed 2026-11-24.
- [Vaudenay, S. (2002). Security Flaws Induced by CBC Padding](https://www.iacr.org/archive/eurocrypt2002/23320530/cbc02_e02d.pdf) — Serge Vaudenay, EUROCRYPT 2002. Accessed 2026-11-24.
- [NIST SP 800-38D: Galois/Counter Mode and GMAC](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-38D.pdf) — National Institute of Standards and Technology, November 2007. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — IETF, 2008. Accessed 2026-11-24.
