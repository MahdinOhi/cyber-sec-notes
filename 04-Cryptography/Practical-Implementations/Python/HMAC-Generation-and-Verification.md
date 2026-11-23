---
title: "HMAC Generation and Verification"
aliases:
  - Python HMAC Lab
  - RFC 4231 HMAC Test Vectors
tags:
  - cryptography
  - python
  - hmac
  - lab
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# HMAC Generation and Verification

> [!info]+ Key idea
>
> HMAC is a keyed hash that gives message authentication: a receiver holding the same secret key can verify both that a message was not changed and that it came from someone with the key. This lab generates and verifies HMAC-SHA256 values with the standard library and checks them against RFC 4231 vectors.

> [!warning]+ Dummy keys only
>
> The keys here are fixed test values published in RFC 4231. They are public and provide no security. Real keys must be random, secret, and managed as described in `Practical-Implementations/Key-Management/`.

## Lab Title

HMAC Generation and Verification — implementing keyed message authentication with `hmac`, verifying RFC 4231 vectors, and testing constant-time comparison.

## Objective

By the end of this lab you will be able to:

1. Generate an HMAC-SHA256 tag with `hmac.new`.
2. Verify a tag with `hmac.compare_digest`.
3. Reproduce official RFC 4231 test vectors.
4. Explain the ipad/opad construction and why it resists length extension.
5. Distinguish HMAC from a plain hash and from a digital signature.
6. State key-length and nonce requirements for HMAC.

## Difficulty

Intermediate. You need SHA-256 from [[SHA-256-Hashing]] and the theory in [[HMAC]].

## Learning Outcomes

After completing this lab you can:

- Write the HMAC formula and define every term.
- Explain why `hash(key + message)` is insecure.
- Verify tags without leaking timing information.
- Choose an appropriate key size and hash function.
- Explain what HMAC does and does not prove about the sender.

## Prerequisites

- [[HMAC]], [[Keyed-Hashing]], [[Hash-Based-Authentication]].
- [[SHA-256-Hashing]], [[Timing-Safe-Comparison]], [[MAC-vs-Digital-Signature]].
- Python 3.11+ with the standard library.

## Required Software

- Python 3.11+.
- Terminal and text editor. No third-party packages.

## Environment Setup

```bash
python3 --version
python3 -m venv .venv
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

`hmac` and `hashlib` ship with Python.

## Initial State

A fresh directory with an active environment. No files or keys are created. The RFC vectors provide fixed public keys and messages.

## Step-by-Step Procedure

1. Confirm the environment is active.
2. Create `hmac_lab.py` with the code below.
3. Run it and confirm the RFC 4231 vectors match.
4. Observe that a changed message fails verification.
5. Confirm that equality comparison is constant-time.
6. Complete verification and cleanup.

## Commands and Code

```python
"""HMAC generation and verification lab. Standard library only."""

import hashlib
import hmac


def make_tag(key: bytes, message: bytes) -> bytes:
    """Return the raw 32-byte HMAC-SHA256 tag for a message."""
    return hmac.new(key, message, hashlib.sha256).digest()


def verify_tag(key: bytes, message: bytes, tag: bytes) -> bool:
    """Verify a tag in constant time."""
    expected = make_tag(key, message)
    return hmac.compare_digest(expected, tag)


def check_vectors() -> None:
    """Verify two official RFC 4231 HMAC-SHA256 vectors."""
    cases = [
        (
            bytes.fromhex("0b" * 20),
            b"Hi There",
            "b0344c61d8db38535ca8afceaf0bf12b881dc200c9833da726e9376c2e32cff7",
        ),
        (
            b"Jefe",
            b"what do ya want for nothing?",
            "5bdcc146bf60754e6a042426089575c75a003f089d2739839dec58b964ec3843",
        ),
    ]
    print("RFC 4231 HMAC-SHA256 vectors")
    for key, message, expected in cases:
        tag = make_tag(key, message)
        print(f"  message: {message!r}")
        print(f"  tag:", tag.hex())
        print(f"  matches published value: {tag.hex() == expected}")
        print(f"  verifies: {verify_tag(key, message, tag)}")


def main() -> None:
    check_vectors()

    key = bytes.fromhex("0b" * 20)  # Public RFC test key, not a real secret.
    message = b"Critical lab parameter: level=3"
    tag = make_tag(key, message)
    print("\nGeneration and verification")
    print("  key length:", len(key), "bytes")
    print("  tag length:", len(tag), "bytes")
    print("  valid tag verifies:", verify_tag(key, message, tag))
    print("  altered message verifies:", verify_tag(key, message + b"!", tag))
    print("  wrong key verifies:", verify_tag(b"wrong-key", message, tag))

    # compare_digest returns a bool; ordinary == is not constant time.
    print("  compare_digest result type:", type(hmac.compare_digest(tag, tag)).__name__)


if __name__ == "__main__":
    main()
```

Line-by-line notes on the important parts:

- `hmac.new(key, message, hashlib.sha256)` implements the HMAC construction with SHA-256 as the underlying hash. The `digest()` call returns 32 raw bytes; `hexdigest()` would return 64 hexadecimal characters.
- `verify_tag` recomputes the expected tag and uses `hmac.compare_digest`, which compares in time independent of how many bytes match. This prevents timing attacks described in [[Timing-Safe-Comparison]].
- `check_vectors` uses the first two HMAC-SHA256 vectors from RFC 4231, both public. Reproducing them proves correct key handling and hash selection.
- The negative tests change the message and the key. Both must fail; a `True` here would be a serious bug.
- No nonce or counter is needed. HMAC is deterministic: the same key and message always produce the same tag.

Run it:

```bash
python hmac_lab.py
```

## Expected Output

Illustrative output from Python 3.13 follows. The RFC values are fixed and verified.

```text
RFC 4231 HMAC-SHA256 vectors
  message: b'Hi There'
  tag: b0344c61d8db38535ca8afceaf0bf12b881dc200c9833da726e9376c2e32cff7
  matches published value: True
  verifies: True
  message: b'what do ya want for nothing?'
  tag: 5bdcc146bf60754e6a042426089575c75a003f089d2739839dec58b964ec3843
  matches published value: True
  verifies: True

Generation and verification
  key length: 20 bytes
  tag length: 32 bytes
  valid tag verifies: True
  altered message verifies: False
  wrong key verifies: False
  compare_digest result type: bool
```

The two published tags match exactly, and all negative checks fail as required.

## Technical Explanation

HMAC is defined as $H((K' \oplus \text{opad}) \| H((K' \oplus \text{ipad}) \| M))$, where $K'$ is the key padded or hashed to the block size, and ipad and opad are fixed byte patterns. The nested hash structure gives HMAC a security proof based on the underlying hash's properties, and it is not vulnerable to the length-extension attack that breaks naive `hash(key + message)` schemes.

HMAC provides integrity and authenticity relative to a shared secret, but not non-repudiation: either party holding the key could have produced the tag. A digital signature such as [[Ed25519-Signatures]] provides non-repudiation because only the signer holds the private key, as discussed in [[MAC-vs-Digital-Signature]].

HMAC does not require a nonce or random padding, so it is deterministic. Applications that need replay protection must include a counter or timestamp in the authenticated message, as described in [[Replay-Protection]].

## Mathematical Explanation

Let $H$ be a cryptographic hash with block length $B$ and output length $L$. For SHA-256, $B = 64$ bytes and $L = 32$ bytes.

Define the variables:

- $K$ is the secret key, padded with zeros to $B$ bytes to form $K'$.
- $M$ is the message.
- $\text{ipad} = \texttt{0x36}$ repeated $B$ times.
- $\text{opad} = \texttt{0x5c}$ repeated $B$ times.

The HMAC construction is:

$$\text{HMAC}_K(M) = H\big((K' \oplus \text{opad}) \; \| \; H((K' \oplus \text{ipad}) \| M)\big)$$

where $\|$ denotes concatenation and $\oplus$ is byte-wise XOR.

Numerical check from RFC 4231 test case 2 with key `Jefe` and message `what do ya want for nothing?`:

$$\text{HMAC-SHA256} = \texttt{5bdcc146bf60754e6a042426089575c7}
\texttt{5a003f089d2739839dec58b964ec3843}$$

The lab reproduces this exactly, confirming correct implementation.

The inner hash processes the message with a key-dependent prefix; the outer hash processes that result with a different key-dependent prefix. An attacker who can see tags cannot recover $K'$ from them without breaking the hash, and the nested structure blocks length extension.

## Security Analysis

Key quality matters more than message length. RFC 2104 recommends a key of at least $L$ bytes, and NIST SP 800-107 recommends at least 112 bits for new systems. Use `secrets.token_bytes(32)` to generate a key, store it securely, and rotate it periodically. Never derive an HMAC key from a low-entropy password without a KDF such as [[Argon2id-Password-Hashing]].

Tag comparison must be constant time. Using `==` on bytes can exit early at the first differing byte, leaking information about the correct tag through timing, which is the failure described in [[Timing-Safe-Comparison-Failures]] context.

HMAC-SHA256 remains secure. SHA-1-based HMAC is still considered acceptable in some contexts because HMAC's proof does not rely on collision resistance, but new systems should prefer SHA-2 or SHA-3, as discussed in [[Hash-Comparison]].

It helps to be precise about what each primitive provides:

| Primitive | Secret | Detects change | Proves origin | Non-repudiation |
|---|---|---|---|---|
| SHA-256 hash | None | Yes, if digest is trusted | No | No |
| HMAC | Shared key | Yes | To key holders only | No |
| Digital signature | Private key | Yes | To anyone with public key | Yes |

Tag truncation is sometimes considered to save bandwidth. A 64-bit tag limits forgery to roughly $2^{64}$ trials, which is still large but has been judged insufficient for high-value protocols. Keep the full 256-bit output of HMAC-SHA256 unless a standard explicitly specifies otherwise.

Key rotation should be planned from the start. Because HMAC is deterministic, rotating the key changes every tag, so verifiers must know which key to try. Including a key identifier alongside the tag is a common solution, but that identifier must itself be covered by the MAC so an attacker cannot swap it to select a weaker key. During a rotation window a verifier may accept two identifiers, after which the old one is retired. That approach is used in webhook authentication and signed API requests, where the receiver must validate old messages while senders move to the new key.

## Verification

1. Confirm both RFC 4231 tags match the published hex exactly.
2. Confirm the valid tag verifies and both negative cases fail.
3. Confirm the tag length is 32 bytes.
4. Confirm the same key and message always produce the same tag.
5. Confirm changing one message byte changes the tag completely.
6. Confirm `hmac.compare_digest` returns a Boolean.
7. Confirm no plain `==` is used to compare tags in the verify function.

## Common Errors

- Using `hash(key + message)` instead of HMAC; this is vulnerable to length extension.
- Comparing tags with `==` in a security-sensitive path.
- Passing a string key instead of bytes, which raises a `TypeError`.
- Reusing a published RFC test key in real traffic.
- Assuming HMAC provides non-repudiation; it does not.

## Troubleshooting

If a vector fails, print `key.hex()` and `message` to confirm they match the RFC values. If a `TypeError` mentions strings, encode all inputs to bytes. If a negative test returns `True`, check that the message or key was actually changed.

## Cleanup

```bash
deactivate
cd ..
rm -rf hmac-lab
```

On Windows PowerShell use `Remove-Item -Recurse -Force hmac-lab`. No real keys or files were created.

## Knowledge Check

1. Write the HMAC formula and define ipad and opad.
2. Why is `hash(key + message)` insecure?
3. What does HMAC prove, and what does it not prove?
4. Why is `compare_digest` required?
5. What key length does NIST recommend for new HMAC deployments?
6. Why does HMAC not need a nonce?

## References

- [RFC 4231: Identifiers and Test Vectors for HMAC-SHA-224, HMAC-SHA-256, HMAC-SHA-384, and HMAC-SHA-512](https://www.rfc-editor.org/rfc/rfc4231) — IETF, 2005. Accessed 2026-11-24.
- [RFC 2104: HMAC, Keyed-Hashing for Message Authentication](https://www.rfc-editor.org/rfc/rfc2104) — IETF, 1997. Accessed 2026-11-24.
- [NIST Special Publication 800-107 Rev. 1](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-107r1.pdf) — NIST, 2012. Accessed 2026-11-24.
- [Python Documentation: hmac](https://docs.python.org/3/library/hmac.html) — Python Software Foundation, current. Accessed 2026-11-24.
- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — NIST, 2015. Accessed 2026-11-24.
