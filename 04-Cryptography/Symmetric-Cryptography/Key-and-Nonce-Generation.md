---
title: Key and Nonce Generation
aliases:
  - Secure Key Generation
  - Nonce Generation
tags:
  - cryptography
  - symmetric
  - implementation
type: implementation
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Key and Nonce Generation

> [!info]+ Key idea
>
> Symmetric keys must be unpredictable and nonces must be unique under a key. Python's `secrets` module provides the randomness for both, while RFC 5116 provides a practical fixed-field-plus-counter format for nonces when deterministic uniqueness is needed.

## Introduction

Strong algorithms fail when their inputs are generated badly. A 256-bit AES key derived from a dictionary word offers only the entropy of that word. A 96-bit GCM nonce reused because a counter was reset can destroy every message encrypted under that key ([[Nonce-Reuse-Symmetric]]). Key and nonce generation is therefore one of the highest-value topics in practical cryptography.

This note covers:

- cryptographically secure randomness in Python;
- generating and deriving symmetric keys;
- generating unique nonces;
- the RFC 5116 nonce format;
- common operational failures.

## Randomness requirements

A cryptographic random number generator must produce values that an attacker cannot predict even after observing previous outputs. Python's `random` module is a pseudorandom generator designed for simulations; it is not suitable for keys, nonces, tokens, or passwords. The `secrets` module, introduced in Python 3.6, exposes the operating system's cryptographically secure source.

Useful functions include:

- `secrets.token_bytes(n)`: returns $n$ random bytes.
- `secrets.token_hex(n)`: returns $2n$ random hexadecimal characters.
- `secrets.token_urlsafe(n)`: returns a URL-safe text token.
- `secrets.randbelow(n)`: returns a uniform random integer below $n$.
- `secrets.choice(sequence)`: picks an element uniformly.
- `secrets.compare_digest(a, b)`: constant-time comparison, also available as `hmac.compare_digest`.
- `secrets.SystemRandom`: a wrapper around the OS source when an API needs a random object.

`os.urandom(n)` is also cryptographically secure and is used internally by `secrets`. It is appropriate in library code. For application code, `secrets` is usually clearer.

## Generating symmetric keys

For a standalone AEAD key, generate the full number of bytes the algorithm requires:

```python
import secrets
from cryptography.hazmat.primitives.ciphers.aead import (
    AESGCM, AESGCMSIV, ChaCha20Poly1305,
)

aes_key = secrets.token_bytes(32)          # AES-256-GCM
gcm_siv_key = AESGCMSIV.generate_key(bit_length=256)
chacha_key = ChaCha20Poly1305.generate_key()
assert len(aes_key) == 32
```

Each algorithm has its own key length. `AESGCM.generate_key(bit_length=128|192|256)`, `AESGCMSIV.generate_key(bit_length=128|192|256)`, `AESSIV.generate_key(bit_length=256|384|512)`, and `ChaCha20Poly1305.generate_key()` are provided by the library and are preferable to hand-rolled byte generation because they enforce correct lengths.

### Deriving keys instead of generating many random keys

Applications often have one master secret and need many subkeys, for example one per user, device, or purpose. Use a key derivation function such as HKDF ([[HKDF]]):

```python
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.kdf.hkdf import HKDF

master = secrets.token_bytes(32)
hkdf = HKDF(
    algorithm=hashes.SHA256(),
    length=32,
    salt=b"application-salt-v1",
    info=b"file-encryption-key",
)
derived = hkdf.derive(master)
```

The `info` label provides domain separation. Deriving a key for "file encryption" and another for "session tokens" from the same master with different labels prevents cross-protocol reuse. Never use the same key for two different AEAD algorithms, even if their key lengths match.

Keys should be stored and rotated according to a lifecycle policy. See key management in [[Introduction-to-Symmetric-Cryptography]] and the standards references at the end of this note.

## Generating nonces

Nonce requirements depend on the scheme:

- GCM, ChaCha20-Poly1305, CCM: 12 bytes, unique per key.
- Generic AES-CTR in `cryptography`: a full 16-byte initial counter block, unique per key.
- AES-SIV: nonce is passed as an associated data element; 16 bytes is a practical choice.
- XTS: a 16-byte tweak derived from the storage address, not a random nonce.

### Random nonces

For bounded systems, a 96-bit random nonce is simple:

```python
nonce = secrets.token_bytes(12)
```

The birthday bound means collisions become likely around $2^{48}$ messages for 96 bits, but protocols usually impose a far lower cap such as $2^{32}$ messages per key. Enforce the cap programmatically. For 64-bit nonces the situation is much worse, with collisions around $2^{32}$ messages, so avoid short random nonces.

### Counter-based nonces from RFC 5116

RFC 5116 recommends a 12-byte nonce composed of an 8-byte fixed field and a 4-byte counter. The fixed field distinguishes devices sharing a key; the counter increments for each message.

```python
import struct
import secrets

device_id = secrets.token_bytes(8)     # assigned once per encryptor
counter = 0


def next_nonce():
    global counter
    if counter >= 2**32 - 1:
        raise RuntimeError("nonce space exhausted, rotate the key")
    nonce = device_id + struct.pack(">I", counter)
    counter += 1
    return nonce
```

In real code the counter should be stored in non-volatile memory and checkpointed, because a crash after encryption but before the counter is saved can cause reuse. RFC 5116 suggests storing a counter several steps ahead and using the intervening values before the next checkpoint.

A variant splits the 96-bit nonce into per-sender bits and per-message counter bits, which is how some protocols allocate nonce space across many devices. The rule is always the same: the combination must be unique for a given key.

### Nonce construction mistakes to avoid

- deriving the nonce from a timestamp only, especially with coarse resolution;
- using a counter that resets on every process start;
- using a single global counter with multiple encryptors and one key;
- truncating a random value to save a few bytes;
- generating a nonce with `random.randint`;
- reusing a nonce after restoring a virtual machine or container snapshot;
- assuming the receiver's tag check will notice nonce reuse. It will not if both messages are honestly encrypted.

## Key and nonce separation

Several separation rules matter in practice:

- Do not use the same key for different algorithms. Use HKDF with distinct labels.
- Do not use the same key for encryption and MAC in a composed scheme. RFC 5116's AEAD interface deliberately uses one key so that algorithm designers handle internal separation.
- Include a protocol version and record type in AAD so that a ciphertext from one context cannot be replayed into another.
- Treat the nonce as public data; store or transmit it with the ciphertext.
- Authenticate a sequence number as AAD for replay detection, since AEAD itself does not provide it.

## Operational checklist

1. Generate keys with a CSPRNG, never from passwords without a password KDF.
2. Give each key an identifier and an expiry or rotation schedule.
3. Decide the nonce strategy before writing encryption code.
4. Enforce per-key message and byte limits.
5. Persist counter state durably and handle crashes.
6. Coordinate nonce space across all devices sharing a key.
7. Log key identifiers and nonce prefixes for incident response.
8. Rotate the key immediately after any suspected nonce reuse.

## A short round trip

```python
import secrets
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

key = secrets.token_bytes(32)
prefix = secrets.token_bytes(8)        # fixed field
nonce = prefix + (0).to_bytes(4, "big")
aead = AESGCM(key)
sealed = aead.encrypt(nonce, b"record", b"context")
assert aead.decrypt(nonce, sealed, b"context") == b"record"
```

This combines a random fixed field with a deterministic four-byte counter and a securely generated key. It was not executed here; run it locally to confirm.

## Comparison at a glance

| Task | Recommended tool |
|---|---|
| Random key bytes | `secrets.token_bytes`, algorithm `generate_key` |
| Multiple related keys | HKDF with distinct `info` labels |
| Random nonce | `secrets.token_bytes(12)` |
| Deterministic nonce | RFC 5116 fixed field plus counter |
| Constant-time comparison | `secrets.compare_digest` |
| Not acceptable | `random`, timestamps alone, short bit strings |

## References

- [Python secrets module documentation](https://docs.python.org/3/library/secrets.html) — Python Software Foundation, current. Accessed 2026-11-24.
- [Python os.urandom documentation](https://docs.python.org/3/library/os.html#os.urandom) — Python Software Foundation, current. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — D. McGrew, IETF, January 2008, sections 3.1 to 3.3. Accessed 2026-11-24.
- [RFC 4086: Randomness Requirements for Security](https://www.rfc-editor.org/rfc/rfc4086) — D. Eastlake, J. Schiller, S. Crocker, IETF, June 2005. Accessed 2026-11-24.
- [Python cryptography, AEAD classes](https://cryptography.io/en/latest/hazmat/primitives/aead/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [NIST SP 800-38D: Galois/Counter Mode and GMAC](https://doi.org/10.6028/NIST.SP.800-38D) — NIST, November 2007. Accessed 2026-11-24.
