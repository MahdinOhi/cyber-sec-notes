---
title: AEAD
aliases:
  - Authenticated Encryption with Associated Data
  - AEAD interface
tags:
  - cryptography
  - symmetric
  - aead
  - protocol
type: protocol
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# AEAD

> [!info]+ Key idea
>
> AEAD is a standard interface for authenticated encryption that authenticates both a secret plaintext and cleartext associated data. RFC 5116 defines its inputs, outputs, parameter limits, and nonce rules, and registers concrete algorithms such as AES-GCM and AES-CCM.

## Introduction

AEAD stands for Authenticated Encryption with Associated Data. The term names both a security notion and a practical interface. As a notion, it means a scheme that encrypts a plaintext while also authenticating additional data that stays in the clear. As an interface, it means a small, uniform API with two operations: authenticated encryption and authenticated decryption.

RFC 5116, published by the IETF in January 2008, defines that interface. Its motivation is practical: if every application designed its own combination of cipher and MAC, the same mistakes would be repeated. An AEAD abstraction lets protocol designers specify "use an AEAD algorithm" and let implementers choose among registered algorithms without changing the protocol logic. TLS 1.3 ([[TLS]]), QUIC, IPsec, and WireGuard all rely on this style of thinking.

## The interface

RFC 5116 defines authenticated encryption with four inputs:

- A secret key $K$, generated uniformly at random or pseudorandomly.
- A nonce $N$, distinct for every invocation under the same key, unless a zero-length nonce is used with a randomised or stateful algorithm.
- A plaintext $P$, which may be empty.
- Associated data $A$, which may be empty.

There is one normal output: a ciphertext $C$ that incorporates the authentication tag and is at least as long as $P$. There is also an error indication if the operation cannot be performed.

Authenticated decryption takes $K$, $N$, $A$, and $C$, and returns either the plaintext $P$ or a special FAIL symbol. It never returns partially decrypted data.

```mermaid
flowchart LR
    K["Secret key K"] --> AE["AEAD encrypt"]
    N["Nonce N"] --> AE
    P["Plaintext P"] --> AE
    A["Associated data A"] --> AE
    AE --> C["Ciphertext C with tag"]
    C --> AD["AEAD decrypt"]
    K2["Same key K"] --> AD
    N2["Same nonce N"] --> AD
    A2["Same A"] --> AD
    AD --> OUT["Plaintext P or FAIL"]
```

The diagram shows why the interface is attractive to application developers. Four inputs in, one authenticated ciphertext out. On decryption, any wrong input produces FAIL rather than a partially trusted result.

## Algorithm parameters

RFC 5116 requires every registered AEAD algorithm to declare five lengths:

- $K\_LEN$: fixed key length in octets.
- $P\_MAX$: maximum plaintext length.
- $A\_MAX$: maximum associated data length.
- $N\_MIN$ and $N\_MAX$: minimum and maximum nonce lengths.
- $C\_MAX$: maximum ciphertext length.

For AEAD_AES_128_GCM the RFC gives $K\_LEN = 16$, $N\_MIN = N\_MAX = 12$, a 16-byte tag, $P\_MAX = 2^{36} - 31$ octets, and a ciphertext exactly 16 octets longer than the plaintext. For AEAD_AES_128_CCM the nonce is also 12 octets, the tag 16 octets, and $P\_MAX = 2^{24} - 1$ octets.

The registry originally contained four entries: AEAD_AES_128_GCM, AEAD_AES_256_GCM, AEAD_AES_128_CCM, and AEAD_AES_256_CCM, with numeric identifiers 1 through 4. Later specifications added others, including ChaCha20-Poly1305 ([[ChaCha20-Poly1305-Implementation]]).

## Why associated data matters

Associated data protects fields that must be read without decrypting. In a network packet, a router needs the destination address and a parser needs the protocol version, but an attacker must not be able to change them. Putting them in $A$ authenticates them without duplicating them inside the encrypted payload.

RFC 5116 gives an IPsec example where AAD includes the security parameters index and sequence number, while the nonce is a salt concatenated with an explicit IV. The plaintext contains the payload and padding fields. This mapping of application fields to AEAD inputs is part of the protocol design and must be specified precisely.

The associativity rule is important: the nonce is authenticated internally by the AEAD algorithm, so it does not have to be repeated in $A$. However, including a record identifier or sequence number in $A$ is often useful for replay protection and for binding a record to its context.

### Encoding rule for AAD

RFC 5116 section 3.3 requires that AAD be an injective function of the underlying data elements. If two different sets of fields can produce the same AAD bytes, an attacker can substitute one set for the other and the receiver will accept it. Fixed-width fields satisfy this automatically. Variable-length strings must carry their length. For example, encode a user ID as a 4-byte length followed by the bytes, rather than concatenating raw IDs.

## Nonce requirements

The uniqueness requirement is the central operational rule of AEAD. RFC 5116 states that nonces provided to distinct encryption invocations must be distinct for a given key, unless every nonce is zero-length. It recommends 12-octet nonces for interoperability.

The RFC also describes a recommended nonce format: a fixed field followed by a counter field, with the counter occupying the final four octets of a 12-byte nonce. Each device sharing a key gets a distinct fixed field, and each message from that device gets a distinct counter value. The counter should start at zero or one and increment. Because a key may be used across reboots, the RFC recommends checkpointing the counter in non-volatile memory, possibly storing a value several steps ahead so that a crash cannot cause reuse.

If an application cannot guarantee unique nonces, RFC 5116 says it must use zero-length nonces with a randomised or stateful AEAD algorithm. In practice, most protocols instead use a misuse-resistant scheme ([[Misuse-Resistant-Encryption]]) or ensure uniqueness with a counter. Random 96-bit nonces are common and acceptable for bounded message counts; see [[Key-and-Nonce-Generation]] for the birthday arithmetic.

## Security properties

A secure AEAD algorithm provides:

- Confidentiality of $P$ against chosen-plaintext attackers.
- Integrity and authenticity of $P$ through $C$.
- Integrity and authenticity of $A$.
- A clear failure signal when any input is wrong.

It does not provide:

- Replay protection, which the application must add using authenticated sequence numbers.
- Key management, which RFC 5116 explicitly leaves out of scope.
- Access control decisions based on authenticated identities.
- Protection against nonce reuse, which the application must prevent.
- Anonymity or traffic-analysis resistance.

## Python example: the AESGCM AEAD interface

The `AESGCM` class in `cryptography` follows the AEAD model directly. It returns ciphertext with the tag appended, and it raises `InvalidTag` on any authentication failure.

```python
import secrets
from cryptography.exceptions import InvalidTag
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

key = AESGCM.generate_key(bit_length=256)
aead = AESGCM(key)

seq = 42
aad = b"proto-v1" + seq.to_bytes(8, "big")
nonce = secrets.token_bytes(12)
ciphertext_with_tag = aead.encrypt(nonce, b"hello", aad)

try:
    plaintext = aead.decrypt(nonce, ciphertext_with_tag, aad)
except InvalidTag:
    plaintext = None
```

The AAD binds the record to protocol version 1 and sequence number 42. If an attacker changes either field, decryption fails. Storing the sequence number in AAD also lets the receiver detect replays by tracking which numbers it has already accepted. The code was not executed here; install `cryptography` and run it locally to confirm the round trip.

## Common mistakes

- Treating the nonce as secret. It is not, and it is normally sent with the ciphertext.
- Reusing a nonce with the same key. For GCM this is catastrophic ([[GCM]]).
- Forgetting to pass identical AAD on decryption. The result is `InvalidTag`.
- Building AAD from variable-length fields without lengths or delimiters.
- Assuming AEAD handles replay protection. It does not.
- Combining multiple AEAD algorithms with one key without domain separation.
- Truncating tags to save bytes. Use the algorithm's standard 16-byte tag unless a constrained protocol standard says otherwise.

## Recommended use cases

Use an AEAD interface whenever a protocol needs both confidentiality and integrity:

- record layers of transport protocols;
- encrypted messaging;
- authenticated file and database fields;
- API tokens and cookies that carry state;
- any network packet where headers must stay visible but must not be changed.

Choose the algorithm based on platform and constraints; see [[AEAD-Comparison]] for a detailed comparison.

## Comparison at a glance

| Property | AEAD interface |
|---|---|
| Specified by | RFC 5116, January 2008 |
| Inputs | Key, nonce, plaintext, associated data |
| Outputs | Ciphertext with tag, or error |
| Decryption outputs | Plaintext or FAIL |
| Nonce length recommended | 12 octets |
| Provides replay protection | No |
| Provides key management | No |
| Example algorithms | AES-GCM, AES-CCM, ChaCha20-Poly1305 |

## References

- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — D. McGrew, IETF, January 2008. Accessed 2026-11-24.
- [RFC 8439: ChaCha20 and Poly1305 for IETF Protocols](https://www.rfc-editor.org/rfc/rfc8439) — Y. Nir and A. Langley, IETF, June 2018. Accessed 2026-11-24.
- [NIST SP 800-38D: Galois/Counter Mode and GMAC](https://doi.org/10.6028/NIST.SP.800-38D) — NIST, November 2007. Accessed 2026-11-24.
- [NIST SP 800-38C: The CCM Mode for Authentication and Confidentiality](https://doi.org/10.6028/NIST.SP.800-38C) — NIST, May 2007. Accessed 2026-11-24.
- [Python cryptography, AEAD classes](https://cryptography.io/en/latest/hazmat/primitives/aead/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
