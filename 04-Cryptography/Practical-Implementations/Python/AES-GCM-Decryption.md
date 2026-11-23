---
title: "AES-GCM Decryption"
aliases:
  - Python AES-GCM Decryption Lab
  - GCM Tag Verification Lab
tags:
  - cryptography
  - python
  - aes
  - aead
  - lab
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# AES-GCM Decryption

> [!info]+ Key idea
>
> Decryption in GCM does two jobs: it recovers the plaintext and it verifies the authentication tag before releasing anything. This lab decrypts a NIST vector, shows that any change to ciphertext or associated data is rejected, and demonstrates why reusing a nonce destroys both secrecy and integrity.

> [!warning]+ Authorised lab only
>
> The nonce-reuse demonstration uses a throwaway key generated inside the script. It shows how an attacker recovers information from two ciphertexts, but it must never be performed with real keys or real data. Nonces must be unique in every deployment.

## Lab Title

AES-GCM Decryption — verifying tags, rejecting tampering, and demonstrating nonce-reuse failure with the `cryptography` library.

## Objective

By the end of this lab you will be able to:

1. Decrypt AES-GCM ciphertext with the correct key, nonce, and associated data.
2. Explain why the tag is checked before plaintext is returned.
3. Detect tampering of ciphertext and associated data.
4. Demonstrate that nonce reuse reveals the XOR of two plaintexts.
5. Store and retrieve the nonce and tag correctly.
6. State the operational rules for safe GCM decryption.

## Difficulty

Intermediate. You should complete [[AES-GCM-Encryption]] first.

## Learning Outcomes

After completing this lab you can:

- Reassemble the inputs needed for GCM decryption.
- Explain what a failed tag verification means operationally.
- Distinguish confidentiality failure from integrity failure in nonce reuse.
- Handle decryption errors without leaking information to callers.
- Recognise that unverified plaintext must not be acted upon.

## Prerequisites

- [[AES-GCM-Encryption]], [[GCM]], [[AEAD]].
- [[Authenticated-Encryption]], [[Nonce-Reuse-Symmetric]].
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

## Initial State

A fresh directory with an active environment. The NIST vector from [[AES-GCM-Encryption]] is reused, so decryption should reproduce its known plaintext exactly. All other keys are random throwaway values.

## Step-by-Step Procedure

1. Confirm the environment and library version.
2. Create `aes_gcm_decryption.py` with the code below.
3. Run it and confirm the NIST plaintext is recovered.
4. Confirm both tampering tests are rejected.
5. Read the nonce-reuse section and verify the XOR equality.
6. Explain why reusing a nonce is catastrophic rather than merely untidy.
7. Complete verification and cleanup.

## Commands and Code

```python
"""AES-GCM decryption and misuse demonstration. Dummy keys only."""

import secrets

from cryptography.hazmat.primitives.ciphers.aead import AESGCM

NIST_KEY = bytes.fromhex("feffe9928665731c6d6a8f9467308308")
NIST_NONCE = bytes.fromhex("cafebabefacedbaddecaf888")
NIST_CT = bytes.fromhex(
    "42831ec2217774244b7221b784d0d49ce3aa212f2c02a4e035c17e2329aca12e21"
    "d514b25466931c7d8f6a5aac84aa051ba30b396a0aac973d58e091"
    "5bc94fbc3221a5db94fae95ae7121a47"
)
NIST_AAD = bytes.fromhex("feedfacedeadbeeffeedfacedeadbeefabaddad2")
NIST_PT = bytes.fromhex(
    "d9313225f88406e5a55909c5aff5269a86a7a9531534f7da2e4c303d8a318a72"
    "1c3c0c95956809532fcf0e2449a6b525b16aedf5aa0de657ba637b39"
)


def xor_bytes(left: bytes, right: bytes) -> bytes:
    """Return the byte-wise XOR of two equal-length byte strings."""
    if len(left) != len(right):
        raise ValueError("inputs must have equal length")
    return bytes(a ^ b for a, b in zip(left, right))


def decrypt(key: bytes, nonce: bytes, ciphertext: bytes, aad: bytes) -> bytes:
    """Verify the tag and return plaintext, or raise ValueError."""
    return AESGCM(key).decrypt(nonce, ciphertext, aad)


def main() -> None:
    plaintext = decrypt(NIST_KEY, NIST_NONCE, NIST_CT, NIST_AAD)
    print("NIST vector decryption")
    print("  plaintext:", plaintext.hex())
    print("  matches published plaintext:", plaintext == NIST_PT)

    key = secrets.token_bytes(32)
    nonce = secrets.token_bytes(12)
    aad = b"lab-header-v1"
    message = b"Confidential lab message"
    ct = AESGCM(key).encrypt(nonce, message, aad)
    print("\nRound trip with fresh nonce")
    print("  recovered:", decrypt(key, nonce, ct, aad).decode())

    bad_ct = bytearray(ct)
    bad_ct[0] ^= 1
    try:
        decrypt(key, nonce, bytes(bad_ct), aad)
        print("  tampered ciphertext rejected: False")
    except ValueError:
        print("  tampered ciphertext rejected: True")

    try:
        decrypt(key, nonce, ct, b"altered-header")
        print("  tampered AAD rejected: False")
    except ValueError:
        print("  tampered AAD rejected: True")

    # Educational misuse: the SAME key and SAME nonce encrypt two messages.
    reused_nonce = secrets.token_bytes(12)
    m1 = b"Attack at dawn!"  # Both messages are exactly 15 bytes for the XOR check.
    m2 = b"Retreat at dusk"
    c1 = AESGCM(key).encrypt(reused_nonce, m1, None)
    c2 = AESGCM(key).encrypt(reused_nonce, m2, None)
    leaked = xor_bytes(c1[:-16], c2[:-16])
    expected = xor_bytes(m1, m2)
    print("\nNonce reuse demonstration (INSECURE misuse, dummy key only)")
    print("  c1 XOR c2 equals m1 XOR m2:", leaked == expected)
    print("  lesson: a repeated nonce cancels the keystream")


if __name__ == "__main__":
    main()
```

Line-by-line notes on the important parts:

- `NIST_CT` is the ciphertext followed by its 16-byte tag, matching the output of [[AES-GCM-Encryption]].
- `decrypt` is a thin wrapper that makes the verification step explicit. The library raises `ValueError` when the tag fails; it never returns unverified plaintext.
- The two `try`/`except` blocks expect exceptions. If no exception is raised, the printed value is `False` and the lab has failed.
- `xor_bytes` is used only for the teaching demonstration. XOR of two ciphertexts produced with the same keystream equals XOR of the plaintexts.
- The nonce-reuse section uses a fresh dummy key and a deliberately reused nonce. This is the only place in the vault where reuse is intentional, and it is labelled accordingly.

Run it:

```bash
python aes_gcm_decryption.py
```

## Expected Output

Illustrative output from Python 3.13 with cryptography 50.0.0 follows. The NIST plaintext is fixed; other values are illustrative.

```text
NIST vector decryption
  plaintext: d9313225f88406e5a55909c5aff5269a86a7a9531534f7da2e4c303d8a318a721c3c0c95956809532fcf0e2449a6b525b16aedf5aa0de657ba637b39
  matches published plaintext: True

Round trip with fresh nonce
  recovered: Confidential lab message
  tampered ciphertext rejected: True
  tampered AAD rejected: True

Nonce reuse demonstration (INSECURE misuse, dummy key only)
  c1 XOR c2 equals m1 XOR m2: True
  lesson: a repeated nonce cancels the keystream
```

The XOR equality is the core lesson: with a repeated nonce, an attacker who knows one plaintext can recover the other without the key.

## Technical Explanation

GCM decryption first recomputes the expected tag from the received ciphertext and associated data. Only if it matches does the library decrypt and return plaintext. This verify-then-release order prevents an attacker from using the decryptor as an oracle to learn information about the key or plaintext, a property discussed in [[Chosen-Ciphertext-Attacks]].

A failed tag means one of four things: wrong key, wrong nonce, changed ciphertext, or changed associated data. Operationally, the application should treat all four as the same failure and avoid revealing which one occurred, as explained in [[Insecure-Error-Handling]] context.

Nonce reuse is more serious than a simple bug. Because CTR mode XORs plaintext with a keystream determined by (key, nonce), two messages under the same pair share a keystream. XORing the ciphertexts removes it, leaving the XOR of the plaintexts. With knowledge of one message, the other follows directly. GCM also allows tag forgery under nonce reuse, which is why the rule is absolute.

## Mathematical Explanation

For CTR mode with nonce $N$ and key $K$, define the keystream $S$. Encryption is:

$$C = P \oplus S$$

where $S$ is generated from $\text{AES}_K$ applied to successive counter blocks derived from $N$. In the reuse demonstration, the same $K$ and $N$ produce the same $S$ for two messages:

$$C_1 = P_1 \oplus S, \qquad C_2 = P_2 \oplus S$$

XORing eliminates $S$ because $S \oplus S = 0$:

$$C_1 \oplus C_2 = (P_1 \oplus S) \oplus (P_2 \oplus S) = P_1 \oplus P_2$$

Define the variables:

- $P_1, P_2$ are the two plaintexts.
- $C_1, C_2$ are the two ciphertexts.
- $S$ is the reused keystream.

Numerical intuition from the lab: with `Attack at dawn` and `Retreat at dusk`, the XOR of the two ciphertext byte strings equals the XOR of the two plaintext byte strings. The program verifies this equality directly.

Tag verification computes $T' = \text{AES}_K(J_0) \oplus \text{GHASH}_H(A, C)$ and accepts only when $T' = T$, where $T$ is the received tag. Any changed bit in $A$ or $C$ changes the GHASH result by a value related to the block position, so forgery succeeds only with probability about $2^{-128}$ for a 128-bit tag.

## Security Analysis

The main operational risk is not the algorithm but the bookkeeping. Applications must store the nonce next to the ciphertext, keep it unique, and pass the exact associated data used at encryption time. Losing any of these makes decryption impossible; reusing a nonce makes it insecure.

Error handling matters. An API that reveals whether the key, nonce, or tag was wrong helps an attacker. Treat every `ValueError` from GCM decryption as a generic authentication failure and log only safe metadata.

Nonce generation should use `secrets.token_bytes(12)` for random nonces, or a strictly managed counter that can never repeat for a given key. Random 96-bit nonces have a collision probability governed by the birthday bound discussed in [[Birthday-Bound]]; with $2^{32}$ messages under one key, the risk becomes non-negligible, so rotate keys well before that.

A practical rule is to track how many messages a key has protected and rekey at a small fraction of that bound. For example, a system sending one million messages per day under one key would still be far below the risky region, but a high-throughput server sending billions of records should derive a fresh key periodically with [[HKDF-Key-Derivation]]. The cost of rekeying is tiny compared with the cost of a nonce collision.

The same reasoning applies to the associated data. If a protocol includes a sequence number in the AAD, replay detection becomes possible because a recorded ciphertext cannot be accepted twice under a different sequence number. That pattern is used in record protocols such as TLS, described in [[AEAD-in-TLS]].

## Verification

1. Confirm the NIST plaintext hex matches the published value exactly.
2. Confirm the round trip recovers `Confidential lab message`.
3. Confirm both tampering tests print `True`.
4. Confirm the nonce-reuse XOR equality prints `True`.
5. Repeat with a two-byte change in the AAD and confirm rejection.
6. Confirm that removing the tag from `NIST_CT` causes a decryption error.
7. Confirm no real key, token, or credential appears in the script.

## Common Errors

- Passing ciphertext and tag separately when the library expects them concatenated.
- Reusing a nonce, even with different associated data.
- Catching the tag failure and continuing with unverified plaintext.
- Forgetting that associated data must be byte-for-byte identical on decryption.
- Misreading a tag failure as a network problem and retrying indefinitely.

## Troubleshooting

If the NIST vector fails, check the hex concatenation order: ciphertext first, tag last. If the round trip fails, confirm the same nonce and AAD are used. If tampering tests print `False`, check that the modification actually changes a byte and that the exception is `ValueError`.

## Cleanup

```bash
deactivate
cd ..
rm -rf aes-gcm-decryption-lab
```

On Windows PowerShell use `Remove-Item -Recurse -Force aes-gcm-decryption-lab`. All keys are ephemeral.

## Knowledge Check

1. Why does the library verify the tag before returning plaintext?
2. List four causes of tag failure and why they should be reported generically.
3. Show algebraically why nonce reuse cancels the keystream.
4. What else, besides confidentiality, fails under GCM nonce reuse?
5. How does the birthday bound constrain random 96-bit nonces?
6. Why is the nonce-reuse section labelled as insecure misuse?

## References

- [NIST Special Publication 800-38D](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38d.pdf) — NIST, 2007, GCM specification and nonce guidance. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — IETF, 2008. Accessed 2026-11-24.
- [Python cryptography documentation: AESGCM](https://cryptography.io/en/latest/hazmat/primitives/aead/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [Nonce Reuse in GCM and CTR](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38d.pdf) — NIST, 2007, section 9 on uniqueness. Accessed 2026-11-24.
- [Python Documentation: secrets](https://docs.python.org/3/library/secrets.html) — Python Software Foundation, current. Accessed 2026-11-24.
