---
title: Signal Protocol Fundamentals
aliases:
  - Signal Protocol
  - X3DH Overview
tags:
  - cryptography
  - protocol
  - messaging
  - key-agreement
type: protocol
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Signal Protocol Fundamentals

> [!info]+ Key idea
>
> The Signal Protocol combines X3DH, an asynchronous authenticated key agreement, with the Double Ratchet, which keeps deriving fresh message keys. X3DH gets a conversation started even when the recipient is offline; the ratchet then provides forward secrecy and post-compromise security for every message that follows.

## Purpose and scope

The Signal Protocol is a family of specifications developed by Open Whisper Systems, now the Signal Technology Foundation. Its principal components are X3DH, described in a 2016 specification, the Double Ratchet Algorithm, and Sesame, a session-management layer. The specifications are public and have been widely deployed in Signal, WhatsApp, and other messaging systems. Recent revisions add PQXDH and post-quantum ratcheting as evolution paths.

This note explains how the pieces fit together and describes X3DH in detail. The internal operation of the ratchet is documented separately in [[Double-Ratchet-Algorithm]]. The general properties of end-to-end encryption are in [[End-to-End-Encryption]], and group messaging is in [[Secure-Group-Communication]].

## Architecture, participants, and keys

Three participants appear. Alice wants to send a first message to Bob. Bob may be offline, so he has previously published key material to a server. The server stores and delivers messages and prekey bundles but is not trusted with plaintext.

Each user has a long-term identity key pair. In the original X3DH specification the identity key is an X25519 key pair; the same key can produce XEdDSA signatures used to sign prekeys. Bob also has a signed prekey, which he rotates periodically, and a stock of one-time prekeys, each used exactly once. Alice generates a fresh ephemeral key pair for each X3DH run.

The server holds Bob's identity key, his signed prekey and its signature, and a pool of one-time prekeys. When Alice asks for a prekey bundle, the server removes one one-time prekey from the pool, if any remain, and gives the bundle to Alice.

```mermaid
flowchart TD
    A["Bob publishes identity key, signed prekey and one-time prekeys"] --> B["Server stores bundle and message queue"]
    B --> C["Alice fetches prekey bundle while Bob is offline"]
    C --> D["Alice verifies signed prekey signature"]
    D --> E["Alice computes DH1 through DH4 and derives SK"]
    E --> F["Alice sends initial message with identity key, ephemeral key and ciphertext"]
    F --> G["Bob retrieves message, recomputes SK and initializes ratchet"]
```

The async property is the reason for the prekey architecture. Unlike TLS, there is no live handshake in which both parties contribute fresh randomness at the same moment.

## X3DH key agreement in detail

Alice verifies the signature on Bob's signed prekey using Bob's identity key. This step is essential: without it, a malicious server could supply a forged prekey and later compromise Bob's identity key to compute the session secret. The signature is an XEdDSA signature over the encoded signed prekey.

Alice generates an ephemeral key pair and computes two, three, or four Diffie-Hellman values:

$$
\begin{aligned}
DH1 &= DH(IK_A, SPK_B) \\
DH2 &= DH(EK_A, IK_B) \\
DH3 &= DH(EK_A, SPK_B) \\
DH4 &= DH(EK_A, OPK_B) \quad \text{if a one-time prekey was supplied}
\end{aligned}
$$

Here $IK$ denotes an identity key, $SPK$ a signed prekey, $EK$ an ephemeral key, and $OPK$ a one-time prekey. The subscripts identify the party. The shared secret is:

$$
SK = \text{KDF}(DH1 \parallel DH2 \parallel DH3 \;[\parallel DH4])
$$

The KDF is HKDF with a domain-separation prefix of 32 bytes of 0xFF for X25519, a zero salt of hash length, and an application-specific info string. The prefix separates X3DH key derivation from XEdDSA signing, which uses the same keys.

The roles of the four DH values are distinct. DH1 and DH2 provide mutual authentication: DH1 can only be computed by someone with Bob's signed prekey private key and by Alice with her identity private key; DH2 can only be computed by someone with Bob's identity private key and by Alice with her ephemeral private key. DH3 and DH4 provide forward secrecy, because they depend on short-lived keys. If a one-time prekey was used and then deleted, later compromise of Bob's identity and signed prekey does not expose this session secret.

Alice also constructs associated data $AD = \text{Encode}(IK_A) \parallel \text{Encode}(IK_B)$, optionally with usernames or certificates appended. The initial ciphertext is encrypted with a key derived from $SK$ using $AD$ as associated data, so an attacker who swaps identity keys in transit cannot produce a valid ciphertext.

Bob retrieves the message, loads the private keys corresponding to the prekey identifiers, recomputes the same DH values and $SK$, and attempts to decrypt the initial ciphertext. If decryption succeeds, he deletes the one-time prekey private key and the intermediate DH values. The protocol is then complete and the parties move to the ratchet.

## Cryptographic primitives

The original X3DH specification uses X25519 or X448 for DH, SHA-256 or SHA-512 for hashing, HKDF for key derivation, and XEdDSA for signing prekeys. The initial ciphertext uses an AEAD scheme with the associated data described above. The Double Ratchet recommendation uses X25519 for ratchet keys, HKDF with SHA-256 for the root chain, HMAC with SHA-256 for symmetric chains, and an AEAD construction built from AES-256-CBC plus HMAC-SHA-256 or from ChaCha20-Poly1305. The mathematical properties of X25519 are in [[X25519]] and those of HKDF in [[HKDF]].

Modern Signal deployments add PQXDH, which combines X25519 with ML-KEM, the NIST post-quantum key encapsulation standard in FIPS 203. The two shared secrets are combined through a KDF so that an attacker must break both the elliptic-curve assumption and the lattice assumption to recover the initial secret. The current Double Ratchet specification also describes a sparse post-quantum ratchet and a triple ratchet that combine classical and post-quantum message keys.

## Authentication, trust model, and identity

X3DH authenticates keys, not people. Each party receives a cryptographic guarantee that the peer controls the private key corresponding to the identity key used. Whether that identity key belongs to the person the user thinks it does is a separate question, answered by comparing safety numbers or scanning QR codes out of band.

The trust model is therefore trust on first use with explicit verification. The server is not trusted with content and, if the parties verify identity keys, cannot mount a man-in-the-middle attack. A malicious server can still deny service, refuse to hand out one-time prekeys, or try to drain the one-time prekey pool. The defence against draining is rate limiting on bundle requests.

Unknown key-share or identity-misbinding attacks are possible if a user presents another person's identity fingerprint as their own. Including usernames and phone numbers in the associated data makes this harder, but cannot eliminate a determined lie.

## Encryption, integrity, and replay protection

Every message in the resulting session is encrypted with a unique key from the Double Ratchet. Integrity is provided by the AEAD tag, with the message header included as associated data so an attacker cannot change the ratchet public key, chain counters, or previous-chain length without detection.

Replay protection has several layers. The initial X3DH message is protected by the ratchet: if it is replayed, Bob derives the same initial secret but the ratchet quickly moves to fresh DH-derived keys, and the X3DH specification explicitly requires the post-X3DH protocol to randomise the encryption key before Bob sends data. Within the ratchet, message numbers and skipped-message keys detect duplicates and support out-of-order delivery. Prekeys are single use, and one-time prekey private keys are deleted after use.

## Security properties and assumptions

X3DH provides mutual authentication of keys, forward secrecy, cryptographic deniability, and asynchronous operation. Deniability means there is no publishable signature over message content that a third party could use as proof of who wrote it; DH-based authentication leaves no such transcript. This is a deliberate design goal inherited from Off-the-Record messaging.

The assumptions are that X25519 is hard, that the signed prekey signature is verified, that identity keys are compared out of band if real-world authentication matters, that the recipient securely deletes used one-time prekey private keys, and that the post-X3DH protocol introduces fresh randomness promptly. Compromise of an identity private key allows impersonation in new sessions. Compromise of prekey private keys can expose older or newer session secrets depending on which keys were used and whether they were deleted.

The protocol does not hide metadata. The server sees which accounts exchange messages and when. It does not provide post-compromise security on its own; that comes from the ratchet.

## Common attacks and defensive measures

Prekey exhaustion forces sessions to rely only on the signed prekey, weakening initial forward secrecy. Servers should rate-limit bundle fetches and clients should replenish one-time prekeys promptly. Failure to verify the signed prekey enables a malicious server to substitute prekeys. A replayed initial message can be mitigated by the ratchet and by deleting used prekeys. Identity misbinding is defended by verifying safety numbers that include both identity keys and account identifiers.

Implementation errors are the larger risk. Nonces must never repeat with the same message key, skipped-message keys must be bounded, old chain keys must be securely deleted, and the ratchet must generate fresh DH keys regularly. These are covered in [[Double-Ratchet-Algorithm]].

## Practical implementation sketch

The following Python fragment illustrates only the DH combination step of X3DH using the `cryptography` library. It is educational and omits signature verification, key encoding, HKDF domain separation, and secure deletion, so it must not be used as a production protocol:

```python
from cryptography.hazmat.primitives.asymmetric.x25519 import X25519PrivateKey

ik_a = X25519PrivateKey.generate()
ek_a = X25519PrivateKey.generate()
# Public keys spk_b, ik_b and opk_b would be deserialized from the bundle.
dh1 = ik_a.exchange(spk_b)
dh2 = ek_a.exchange(ik_b)
dh3 = ek_a.exchange(spk_b)
dh4 = ek_a.exchange(opk_b)
shared = dh1 + dh2 + dh3 + dh4
```

A real implementation passes `shared` through the specified HKDF construction, derives an encryption key from the result, encrypts the initial message with associated data, and then erases the ephemeral private key and the individual DH outputs.

## Sesame and session management

X3DH and the Double Ratchet specify what happens inside one session. Sesame is the layer that decides which session to use when a message arrives, especially when a user has several devices. Each device has its own identity key and its own set of prekeys, and the server publishes a bundle per device. A sender may encrypt a first message to all of a recipient's devices, creating one session with each.

Sesame introduces state machines that track whether a session is active, stale, or needs to be re-established. When a device comes back online after months and receives an old message encrypted with a session key it no longer has, it cannot decrypt it. Sesame allows the client to mark that session as needing a fresh X3DH run rather than endlessly trying to derive an unavailable key. It also defines when an obsolete session may be archived, so that an attacker cannot force a client to fall back to a weak or compromised session.

Multi-device operation changes deniability and verification. Each device has its own identity key fingerprint, and a safety number usually represents the set of a contact's devices. Adding a new device changes the number, which is the signal to the user that verification should be repeated. An attacker who can add a device to a victim's account without detection can read future messages, so device-management events must be visible and auditable.

## A complete session timeline

Suppose Bob has published an identity key, a signed prekey, and five one-time prekeys. Alice fetches a bundle containing one one-time prekey, verifies the signed prekey's XEdDSA signature, and aborts if it fails. She generates an ephemeral key, computes the four DH values, derives SK through the specified HKDF construction, and encrypts a first message with a key derived from SK and the associated data containing both identity keys. She sends her identity key, ephemeral key, prekey identifiers, and ciphertext to the server, then deletes her ephemeral private key and the DH outputs.

The server stores the message and deletes the one-time prekey from Bob's bundle. When Bob comes online, he fetches the message, loads the private keys for the referenced signed and one-time prekeys, recomputes SK, and tries to decrypt the initial ciphertext. Success confirms that Alice controlled the identity key used and that the message was not modified. Bob deletes the one-time prekey private key and the DH values.

Both parties now initialise the Double Ratchet with SK and Bob's signed prekey as the initial ratchet public key. Alice generates a new ratchet pair and derives her first sending chain key. When Bob replies, his message carries a new ratchet public key, which causes Alice to perform a DH ratchet step before decrypting. From that point on, the conversation's security is governed by the ratchet rather than by X3DH.

If an attacker replays Alice's initial message before the one-time prekey is deleted, Bob may derive the same SK twice. The X3DH specification explicitly warns that the post-X3DH protocol must randomise the encryption key before Bob sends data, which the DH ratchet does. This is why X3DH is never used alone.

## Security properties at a glance

| Property | Provided by | Limitation |
|---|---|---|
| Mutual key authentication | DH1 and DH2 | Requires out-of-band identity verification |
| Forward secrecy | Ephemeral keys and DH3, DH4 | Depends on secure deletion of used prekeys |
| Deniability | DH-based authentication | Lost if a participant cooperates with an observer |
| Asynchrony | Published prekey bundles | Needs a server but does not trust it with content |
| Post-compromise security | Double Ratchet DH steps | Requires regular key updates and message flow |

The table shows that X3DH establishes the session but does not by itself deliver every property a modern messaging system needs. The ratchet and the application's verification procedures complete the picture.

## Deployment and testing considerations

Implementations should validate the DH and KDF steps against the published examples before adding transport or storage. Negative tests matter as much as positive ones: a signature on the signed prekey that fails must abort the run, a bundle missing a signed prekey must be rejected, and a one-time prekey must never be reused after a successful decrypt. Clients should also test the case where a prekey bundle is replayed, because that is where the requirement to randomise the post-X3DH key becomes observable.

Server-side rate limiting is part of the security design. An attacker who can drain a target's one-time prekey pool forces all later sessions to rely on the longer-lived signed prekey, weakening initial forward secrecy. Servers should cap bundle requests per account and clients should monitor their remaining pool and replenish it early. These are operational controls, but they directly affect the cryptographic property being claimed.

Finally, implementations should not treat X3DH as a general purpose key exchange. It is designed for one asynchronous initial message and assumes that a ratcheting protocol will take over immediately. Using the resulting SK as a long-lived encryption key is unsafe, because replay of the initial message would cause catastrophic key reuse.

## Relationship to the rest of the vault

The ratchet that follows X3DH is documented in [[Double-Ratchet-Algorithm]]. The wider context is [[End-to-End-Encryption]] and [[Secure-Group-Communication]]. The primitives are [[X25519]], [[HKDF]], [[Ed25519]], and [[AEAD]]. Metadata and transport concerns belong in `03-Network-Security/` and `07-Web-Security/`.

## References

- [The X3DH Key Agreement Protocol](https://signal.org/docs/specifications/x3dh/) — Moxie Marlinspike and Trevor Perrin, revision 1, 2016. Accessed 2026-11-24.
- [The Double Ratchet Algorithm](https://signal.org/docs/specifications/doubleratchet/) — Trevor Perrin, Moxie Marlinspike and Rolfe Schmidt, revision 4, 2025. Accessed 2026-11-24.
- [The Sesame Protocol](https://signal.org/docs/specifications/sesame/) — Moxie Marlinspike, 2016. Accessed 2026-11-24.
- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748) — IETF, 2016. Accessed 2026-11-24.
- [RFC 8032: Edwards-Curve Digital Signature Algorithm (EdDSA)](https://www.rfc-editor.org/rfc/rfc8032) — IETF, 2017. Accessed 2026-11-24.
- [RFC 5869: HMAC-based Extract-and-Expand Key Derivation Function (HKDF)](https://www.rfc-editor.org/rfc/rfc5869) — IETF, 2010. Accessed 2026-11-24.
- [FIPS 203: Module-Lattice-Based Key-Encapsulation Standard](https://csrc.nist.gov/pubs/fips/203/final) — NIST, 2024. Accessed 2026-11-24.
