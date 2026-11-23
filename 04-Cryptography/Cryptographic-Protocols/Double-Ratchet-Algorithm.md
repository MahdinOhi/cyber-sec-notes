---
title: Double Ratchet Algorithm
aliases:
  - Double Ratchet
  - Symmetric and DH Ratchet
tags:
  - cryptography
  - protocol
  - messaging
  - forward-secrecy
type: protocol
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Double Ratchet Algorithm

> [!info]+ Key idea
>
> The Double Ratchet advances keys in two ways at once. A symmetric ratchet gives every message a unique key that can be deleted after use, providing forward secrecy, while a Diffie-Hellman ratchet regularly injects fresh entropy, providing post-compromise security. Together they heal a conversation after many key compromises without any new interactive handshake.

## Purpose and scope

The Double Ratchet Algorithm was published by Trevor Perrin and Moxie Marlinspike and is current at revision 4, dated 2025-11-04. It takes a shared secret from a key-agreement protocol such as X3DH, described in [[Signal-Protocol-Fundamentals]], and turns it into a stream of message keys for a two-party conversation. It is the reason modern messaging can offer both forward secrecy and post-compromise security over an asynchronous, lossy transport.

This note explains the algorithm internals: KDF chains, the symmetric ratchet, the DH ratchet, state variables, skipped-message handling, header encryption, and the post-quantum extensions in the current specification.

## KDF chains and their three properties

A KDF chain is a repeated construction in which a KDF takes a secret chain key and an input, and returns an output key plus a new chain key. The output key is used immediately; the new chain key replaces the old one. Written formally:

$$
(mk,\; ck') = \text{KDF}(ck, \; \text{input})
$$

where $ck$ is the current chain key, $mk$ is the message key, and $ck'$ is the next chain key.

The specification attributes three properties to a well-designed chain. Resilience means output keys look random even if the attacker controls the inputs, provided the chain key is secret. Forward security means that an attacker who learns a later chain key cannot compute earlier outputs, because the KDF is one-way. Break-in recovery means that an attacker who learns a chain key cannot compute future outputs once fresh entropy is added, because the new input is unknown to them. HMAC and HKDF satisfy these properties when instantiated with a secure hash.

## The symmetric ratchet

Each party stores a sending chain and a receiving chain. Advancing a chain one step produces a message key and the next chain key. The input to a symmetric-chain KDF is a constant, so the symmetric ratchet by itself does not provide break-in recovery. Its jobs are to give every message a unique key and to allow old keys to be deleted immediately.

Because message keys are never used to derive other keys, a receiver can store skipped message keys without weakening the rest of the chain. This is what makes out-of-order delivery possible: if message 5 arrives before message 4, the receiver advances its chain, saves the key for message 4, and decrypts message 5. When message 4 arrives later, the saved key is used.

```mermaid
flowchart TD
    A["Root key RK and DH outputs"] --> B["Root chain KDF produces new RK and chain key"]
    B --> C["Sending chain CKs"]
    B --> D["Receiving chain CKr"]
    C --> E["Symmetric step produces message key mk and next CKs"]
    D --> F["Symmetric step produces message key mk and next CKr"]
    E --> G["Encrypt one message with AEAD and delete mk"]
    F --> H["Decrypt one message with AEAD and delete mk"]
    A --> I["New ratchet public key triggers another root chain step"]
    I --> B
```

The diagram shows the two levels. The root chain is advanced only when a new Diffie-Hellman output is available, while the sending and receiving chains advance for every message.

## The Diffie-Hellman ratchet

Each party maintains a current DH ratchet key pair. Every message header carries the sender's current ratchet public key. When a party sees a ratchet public key different from the one it currently stores for the peer, it performs a DH ratchet step: compute a DH output using its own ratchet private key and the new peer public key, generate a fresh ratchet key pair, compute a second DH output with the new pair and the peer public key, and feed both outputs into the root chain in sequence. The two root-chain outputs become the new receiving and sending chain keys.

This produces a ping-pong pattern. Alice introduces a new ratchet key; Bob notices it and responds with one of his own; Alice notices that and introduces another. An attacker who briefly learns a ratchet private key can compute DH outputs until the other party introduces a fresh key they did not observe. At that point the attacker is locked out of future keys. This is post-compromise security.

Forward secrecy comes from the other direction. Once a message key has been used and deleted, learning the current chain key does not let an attacker recompute it, because the chain is one-way.

## Combining the ratchets and state variables

The specification defines the following state variables.

- DHs: the local sending DH ratchet key pair.
- DHr: the peer's current ratchet public key.
- RK: the 32-byte root key.
- CKs and CKr: the sending and receiving chain keys.
- Ns and Nr: message counters for sending and receiving.
- PN: the number of messages in the previous sending chain.
- MKSKIPPED: a dictionary of skipped message keys indexed by ratchet public key and message number.

Initialisation assumes the key-agreement protocol produced a shared secret SK and Bob's initial ratchet public key. Alice generates a fresh ratchet pair, computes a DH output against Bob's key, and feeds it to the root chain to obtain her root key and sending chain key. Bob starts with SK as his root key and no chain keys; his first DH ratchet step creates them.

When sending, the algorithm advances the sending chain, builds a header containing the current ratchet public key, PN, and Ns, and encrypts the plaintext with the message key and the header as associated data. When receiving, the algorithm first checks the skipped-key dictionary, then performs a DH ratchet step if the header carries a new public key, then stores skipped keys as needed and advances the receiving chain to obtain the message key.

A MAX_SKIP constant bounds how many message keys may be stored. If an attacker sends a header with a huge message number, the receiver must not derive millions of skipped keys. The limit should be large enough for real packet loss but small enough to prevent memory exhaustion.

## Forward secrecy and post-compromise security precisely

Forward secrecy means that compromise of current secrets does not expose past messages. In the Double Ratchet, old message keys are deleted, and the chain key update is a one-way function, so an attacker with today's chain key cannot walk backward.

Post-compromise security means that after a compromise ends, the system heals and future messages become secret again. The DH ratchet provides this: once both parties have contributed a fresh, uncompromised DH key pair, the root chain produces keys unknown to the attacker. Recovery is not instantaneous. If an attacker compromises one ratchet private key, they can compute DH outputs until the next fresh key from the other side arrives. Applications that send rarely will heal slowly, which is why the specification recommends regular updates or key refreshes even when traffic is light.

The two properties are complementary. A protocol with only a symmetric ratchet has forward secrecy but no post-compromise security. A protocol with fresh DH on every message has both, but at high bandwidth cost. The Double Ratchet balances them by performing a DH step only when the peer's key changes.

## Header encryption and metadata

The basic ratchet leaves headers in cleartext, so an observer can see ratchet public keys and message ordering. The specification defines a header-encryption variant in which each party holds a current header key and a next header key for each direction. Headers are encrypted with AEAD, and the next header key is derived from the root chain. Successful decryption with the next header key signals that a DH ratchet step is needed.

Header encryption reduces metadata leakage and also prevents an attacker from correlating messages across sessions by their ratchet keys. It complicates delivery, because the recipient must try the current key, the next key, and keys for skipped messages before it can identify the right session and chain.

## Post-quantum evolution in revision 4

Revision 4 of the specification adds three important extensions. The sparse post-quantum ratchet replaces per-message DH public keys with messages from a Sparse Continuous Key Agreement protocol based on a post-quantum KEM such as ML-KEM. Because post-quantum public keys and ciphertexts are much larger than elliptic-curve values, the sparse design produces new shared secrets only occasionally rather than on every message.

The triple ratchet runs a classical Double Ratchet and a sparse post-quantum ratchet in parallel and combines their message keys with a KDF. An attacker must break both assumptions to recover an encryption key. The specification also describes how PQXDH outputs feed into the ratchets and notes that post-compromise security may require more message exchanges when using sparse post-quantum key agreement.

These are current specification features, not settled deployment practice. Applications must check the current revision before implementing them, and post-quantum algorithms must be named correctly: ML-KEM is FIPS 203.

## Security assumptions and common attacks

The algorithm assumes secure deletion of old keys, an unpredictable random generator for fresh ratchet pairs, bounded skipped-key storage, and AEAD encryption with nonces that never repeat under the same message key. It does not protect against an attacker who maintains an active man-in-the-middle position and continuously substitutes their own ratchet keys, nor against a compromised device that can read plaintext directly.

Cryptanalysis of ratchet public keys is mitigated because every DH output is mixed into the root key; if an attacker loses track of one ratchet public key, they may lose the ability to decrypt even if they had partial cryptanalytic capability. Skipped-key exhaustion is a denial-of-service vector bounded by MAX_SKIP. Deferring generation of a new ratchet key weakens post-compromise security. Truncated authentication tags weaken integrity and should not be used. Secure deletion is essential: if deleted keys can be recovered from storage, forward secrecy is defeated in practice.

## Practical implementation guidance

The specification recommends X25519 for ratchet keys, HKDF with SHA-256 for the root chain, HMAC with SHA-256 for symmetric chains using distinct constants for message keys and next chain keys, and an AEAD construction that is misuse-resistant in case a message key is accidentally reused. One concrete recommendation derives 80 bytes with HKDF and splits them into a 32-byte AES key, a 32-byte HMAC key, and a 16-byte IV, then encrypts with AES-256-CBC and appends HMAC-SHA-256 over the associated data and ciphertext.

Implementers should use a maintained cryptographic library, never invent their own chain construction, and write tests against the published test vectors. Negative tests should cover tampered headers, replayed messages, out-of-order delivery, and excessive skipped-message numbers.

## A worked sequence with skipped messages

An example clarifies the interaction between the ratchets. Alice initialises with SK and Bob's signed prekey. She generates a ratchet pair, advances the root chain, and obtains a sending chain key. She sends three messages without receiving anything. Each one advances her sending chain by one step, producing keys for message numbers 0, 1, and 2. She deletes each message key immediately after encryption.

Bob receives message 1 first. His ratchet public key is still the one Alice used, so no DH ratchet step is triggered. He sees message number 1 while his receiving chain is at 0, so he advances two steps, stores the skipped key for message 0, decrypts message 1, and deletes its key. When message 0 arrives later, he retrieves the stored key and decrypts it. When message 2 arrives, the chain is already at 2 and it decrypts normally.

Bob then replies. His message carries a new ratchet public key. Alice sees a key different from the one she stored for Bob, so she advances her root chain twice: once with the DH output using her current private key and Bob's new public key, to derive the new receiving chain, and once after generating a fresh ratchet pair, to derive the new sending chain. She then advances the receiving chain to Bob's message number and decrypts.

If Bob's message had carried message number 4 with a previous-chain length of 3, Alice would first store skipped keys for messages 0, 1, and 2 of the old receiving chain, then perform the DH ratchet, then store skipped keys according to the new message number. The previous-chain length field is what makes this calculation possible after a DH step resets the message counter.

## Security properties compared

| Mechanism | Forward secrecy | Post-compromise security | Cost |
|---|---|---|---|
| Symmetric chain only | Yes | No | One KDF per message |
| DH on every message | Yes | Yes | One DH and one ephemeral key per message |
| Double Ratchet | Yes | Yes | DH only when peer key changes |
| MLS ratchet tree | Yes | Yes | O(log n) per membership change |

The Double Ratchet occupies the middle ground. It achieves both properties with a DH computation only when the peer introduces a new key, which is why it is practical on mobile networks.

## Implementation pitfalls

Skipped-message key storage is the most common source of denial-of-service bugs. A malicious sender can claim a very large message number, forcing the receiver to derive and store many keys. MAX_SKIP bounds this, but the value must be chosen carefully: too small and ordinary packet loss on a lossy network causes legitimate messages to be rejected, too large and an attacker can exhaust memory. Implementations should also evict old skipped keys by age.

Nonce handling deserves attention. Because each message key is used once, a fixed nonce is acceptable under the specification's recommended CBC plus HMAC construction. If an implementation instead uses ChaCha20-Poly1305 with a random nonce, the nonce must have at least 96 random bits from a secure generator. Deriving the nonce from the message key is another valid option, provided the derivation is domain-separated.

State rollback is a subtle problem. If a device restores an old backup of its ratchet state, it may reuse keys that were already used, destroying the uniqueness guarantee. Applications should bind ratchet state to device storage protections and should treat a rollback as a reason to establish a new session. Finally, error handling must discard state changes when decryption fails: the reference pseudocode explicitly rolls back the state object on an exception so that a forged message cannot advance a chain.

## Relationship to the rest of the vault

The key agreement that seeds the ratchet is documented in [[Signal-Protocol-Fundamentals]]. The properties are defined in [[Forward-Secrecy-DH]] and discussed in [[End-to-End-Encryption]]. Group variants are in [[Secure-Group-Communication]]. The primitives are [[HKDF]], [[HMAC]], [[X25519]], and [[AEAD]].

## References

- [The Double Ratchet Algorithm, revision 4](https://signal.org/docs/specifications/doubleratchet/) — Trevor Perrin, Moxie Marlinspike and Rolfe Schmidt, 2025. Accessed 2026-11-24.
- [The X3DH Key Agreement Protocol](https://signal.org/docs/specifications/x3dh/) — Moxie Marlinspike and Trevor Perrin, 2016. Accessed 2026-11-24.
- [RFC 5869: HMAC-based Extract-and-Expand Key Derivation Function (HKDF)](https://www.rfc-editor.org/rfc/rfc5869) — IETF, 2010. Accessed 2026-11-24.
- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748) — IETF, 2016. Accessed 2026-11-24.
- [RFC 7539: ChaCha20 and Poly1305 for IETF Protocols](https://www.rfc-editor.org/rfc/rfc7539) — IETF, 2015. Accessed 2026-11-24.
- [FIPS 203: Module-Lattice-Based Key-Encapsulation Standard](https://csrc.nist.gov/pubs/fips/203/final) — NIST, 2024. Accessed 2026-11-24.
