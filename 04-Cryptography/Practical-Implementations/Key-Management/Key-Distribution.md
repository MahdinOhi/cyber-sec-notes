---
title: Key Distribution
aliases:
  - Distributing Cryptographic Keys
  - Secure Key Delivery
tags:
  - cryptography
  - key-management
  - protocols
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Key Distribution

> [!info]+ Key idea
>
> A key is useless to a party that does not have it, but a key intercepted during delivery is a gift to the attacker. Key distribution solves the problem of moving secrets to authorised entities without revealing them to anyone else.

## Introduction and purpose

Key distribution is the set of procedures and protocols that deliver keying material from the point of generation or storage to every authorised party that must use it. It is the oldest hard problem in cryptography. Symmetric ciphers are fast and strong, but they require both parties to hold the same secret; getting that secret to both ends is the distribution problem.

Three broad solutions exist. The first is out-of-band delivery, such as a trusted courier or a hardware token handed to an administrator. The second is distribution encrypted under an existing key, called key wrapping or key transport; see [[Key-Wrapping]] and [[Envelope-Encryption]]. The third is key agreement, where the parties jointly compute a shared secret over a public channel using public-key mathematics, as in Diffie-Hellman ([[Diffie-Hellman-Key-Exchange]]) and its elliptic-curve forms.

Modern protocols usually combine these. TLS 1.3, for example, uses an ephemeral key exchange to create session keys and authenticates the peer with certificates, so no long-term symmetric key ever needs to be shipped; see [[TLS-1.3]].

## The complete key lifecycle in context

Distribution is stage 4, immediately after a key is labelled and before it is protected at rest at the receiving end.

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

Distribution is a transition point: the key is exposed in transit in a way it is not when safely sealed in storage. The design goal is to minimise the time and the number of places in which the key exists in a form an intermediary can observe.

## How distribution failures defeat strong algorithms

If an attacker obtains the key while it travels, every later protection collapses. Typical failures include sending a key by ordinary email, pasting it into a chat message, placing it in a shared configuration repository, or transporting it over a channel whose confidentiality relies on the same weak secret being distributed.

A subtle failure is distributing a key without authenticating the recipient. Encrypting a key under a public key that the sender has not verified allows a man-in-the-middle to substitute their own public key and receive the secret. This is why public-key infrastructure and certificate validation exist, and why SSH host keys must be verified out of band; see [[SSH-Host-Key-Verification]].

Another failure is replay: an old, revoked key is delivered again and accepted because the receiver has no freshness check. Nonces and timestamps in key-management protocols, such as those in IKEv2 ([[IKEv2]]), prevent this.

## Approaches in detail

Out-of-band delivery is the strongest conceptually because the secret never crosses an untrusted network. Its limitation is scale: it does not work for thousands of devices. It is appropriate for initial provisioning, such as injecting a master key into an HSM or enrolling a device with a TPM.

Wrapped delivery encrypts the new key under a key-encryption key (KEK) that the recipient already holds. The new key is transmitted as ciphertext; only the recipient can unwrap it. Standards include RFC 3394 (AES Key Wrap) and RFC 5649 for arbitrary lengths. The KEK must be stronger than or equal to the wrapped key, and the two must not be stored together.

Key agreement avoids transmission entirely. In Diffie-Hellman, both parties contribute a random value, exchange public values, and derive the same secret $K = g^{ab} \bmod p$. An eavesdropper sees $g^a$ and $g^b$ but cannot compute $g^{ab}$ without solving the discrete logarithm problem. Unauthenticated Diffie-Hellman is vulnerable to an active man-in-the-middle, so it must be combined with signatures or certificates.

Group and broadcast settings add complexity. A key shared by a group must be updated when a member leaves, otherwise the departing member retains the secret. Protocols such as Kerberos use a trusted key distribution centre to issue short-lived tickets; see [[Kerberos]].

## Practical procedure with code

The example below wraps a freshly generated AES data key under a locally held key-encryption key using AES Key Wrap, then unwraps it. All keys are dummy laboratory values generated locally.

```python
from cryptography.hazmat.primitives.keywrap import aes_key_wrap, aes_key_unwrap
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
import secrets

# The KEK is a 256-bit secret already shared with the recipient.
kek = AESGCM.generate_key(bit_length=256)
# The data key is the value being distributed.
data_key = AESGCM.generate_key(bit_length=128)

wrapped = aes_key_wrap(kek, data_key)
print("data key length:", len(data_key))
print("wrapped length:", len(wrapped))

recovered = aes_key_unwrap(kek, wrapped)
assert recovered == data_key
print("unwrap verified:", recovered == data_key)
```

Important details. AES Key Wrap in RFC 3394 requires the plaintext key to be a multiple of 64 bits and at least 128 bits; the 16-byte example satisfies this. The wrapped output is eight bytes longer than the input because it carries an integrity check value. If the KEK is wrong or the ciphertext is modified, `aes_key_unwrap` raises an exception instead of returning a corrupted key. That failure behaviour is a useful authentication property and is the basis of [[Authentication-Failure-Tests]].

For a locally generated Diffie-Hellman demonstration:

```python
from cryptography.hazmat.primitives.asymmetric import dh

params = dh.generate_parameters(generator=2, key_size=2048)
a_priv = params.generate_private_key()
b_priv = params.generate_private_key()
a_pub = a_priv.public_key()
b_pub = b_priv.public_key()
ka = a_priv.exchange(b_pub)
kb = b_priv.exchange(a_pub)
assert ka == kb
print("shared secret length (bytes):", len(ka))
```

The two parties never transmitted their private values, yet they computed the same secret. In a real protocol the public values must be authenticated, and the raw shared secret must pass through a KDF such as HKDF before use as a key.

## Verification

A distribution procedure is verified by three checks. First, the recipient obtains the correct key: compare a hash of the recovered key with a hash recorded at generation, not the key itself. Second, an unauthorised observer cannot recover it: attempt to unwrap with a different KEK and confirm failure. Third, a modified ciphertext is rejected: flip one byte of the wrapped value and confirm the integrity check fails.

```python
import hashlib
print("data key SHA-256 prefix:", hashlib.sha256(data_key).hexdigest()[:16])
tampered = bytearray(wrapped)
tampered[0] ^= 1
try:
    aes_key_unwrap(kek, bytes(tampered))
    print("ERROR: tampered key accepted")
except Exception as exc:
    print("tampered key rejected:", type(exc).__name__)
```

## Security analysis

Distribution inherits the security of the channel or the wrapping key. If a KEK is used, its strength bounds the whole procedure. If a public-key method is used, certificate validation is the critical step. The following controls are essential:

- Authenticate the recipient before releasing a key. Identity binding is as important as encryption.
- Use fresh nonces or timestamps so captured distributions cannot be replayed.
- Minimise the number of copies made during delivery, and delete temporary files.
- Keep an audit record of which key was sent to which entity at what time.
- Prefer ephemeral key agreement for sessions so that compromise of a long-term key does not reveal past sessions; see [[Forward-Secrecy-DH]].

## Common errors and troubleshooting

- Unwrapping fails with an integrity error: wrong KEK, corrupted bytes, or mismatched key-wrap algorithm.
- Both parties derive different Diffie-Hellman secrets: parameter mismatch or use of different group representations.
- A key arrives but cannot be used: the recipient may lack the algorithm or key size support; check metadata.
- A working distribution that suddenly fails after a certificate change usually indicates a broken trust store or an expired certificate.

## Summary

Key distribution moves secrets without leaking them. The three families are out-of-band delivery, wrapping under an existing key, and authenticated key agreement. Each defends against a different threat model, and all require authentication of the recipient and protection against replay. A strong cipher cannot compensate for a key that was intercepted in transit.

## References

- [NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management, Part 1: General](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — National Institute of Standards and Technology, May 2020. Accessed 2026-11-24.
- [NIST SP 800-56A Rev. 3: Recommendation for Pair-Wise Key-Establishment Schemes Using Discrete Logarithm Cryptography](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-56Ar3.pdf) — National Institute of Standards and Technology, May 2018. Accessed 2026-11-24.
- [RFC 3394: Advanced Encryption Standard (AES) Key Wrap Algorithm](https://www.rfc-editor.org/rfc/rfc3394) — IETF, 2002. Accessed 2026-11-24.
- [RFC 5649: Advanced Encryption Standard (AES) Key Wrap with Padding Algorithm](https://www.rfc-editor.org/rfc/rfc5649) — IETF, 2009. Accessed 2026-11-24.
- [RFC 7296: Internet Key Exchange Protocol Version 2 (IKEv2)](https://www.rfc-editor.org/rfc/rfc7296) — IETF, 2014. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Accessed 2026-11-24.
- [Python cryptography key wrapping documentation](https://cryptography.io/en/latest/hazmat/primitives/keywrap/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
