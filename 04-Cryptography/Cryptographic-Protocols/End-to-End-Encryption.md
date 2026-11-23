---
title: End-to-End Encryption
aliases:
  - E2EE
  - End to End Encryption
tags:
  - cryptography
  - protocol
  - messaging
  - privacy
type: protocol
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# End-to-End Encryption

> [!info]+ Key idea
>
> End-to-end encryption means that only the communicating endpoints hold the keys that can decrypt message content. Servers may relay, store, and index ciphertext, but they never possess the decryption keys. Achieving this requires not just encryption but also key verification, forward secrecy, post-compromise security, and honest client software.

## Purpose and scope

End-to-end encryption, usually abbreviated E2EE, is a property rather than a single protocol. It first appeared in messaging with Off-the-Record messaging in 2004, was popularised for email and files by OpenPGP and S/MIME, and became mainstream in messaging through the Signal Protocol and its derivatives. The IETF Messaging Layer Security protocol, specified in RFC 9420, extends comparable guarantees to groups.

This note explains the common cryptographic architecture behind these systems: key distribution, hybrid encryption, ratcheting, verification, and metadata limits. Protocol-specific details are in [[Signal-Protocol-Fundamentals]], [[Double-Ratchet-Algorithm]], [[OpenPGP]], [[S-MIME]], and [[Secure-Group-Communication]].

## Architecture, participants, and the trust boundary

The participants are the communicating endpoints and a service provider that stores and forwards messages. In an E2EE system the service provider is treated as untrusted with respect to content. It may be honest but curious, compelled by law to disclose data, or compromised by an attacker. The design assumes any data the server holds could be read by an adversary.

The trust boundary therefore sits at the endpoints. Plaintext exists only in the clients' memory and local storage. Everything crossing the network is ciphertext. This shifts security responsibilities: the server cannot fix a bad client, and a compromised client defeats the entire design.

```mermaid
flowchart LR
    A["Alice client: plaintext and keys"] --> B["Ciphertext over network"]
    B --> C["Server stores and forwards ciphertext"]
    C --> D["Ciphertext over network"]
    D --> E["Bob client: decrypt with private keys"]
    E --> F["Out-of-band fingerprint verification"]
```

The diagram shows the crucial asymmetry. The server sees only ciphertext, but it still sees who talks to whom and when unless additional metadata protections are added.

## Cryptographic primitives and key establishment

E2EE systems are hybrid. Public-key cryptography solves the bootstrap problem of agreeing on a secret without a prior shared secret; symmetric cryptography protects the bulk data efficiently. Key agreement may be interactive, as in X3DH, or asynchronous through published prekeys and KeyPackages. File and email systems use public-key wrapping of a random session key, as described in [[Key-Encapsulation]].

Message confidentiality and integrity use AEAD so that tampering is detected before plaintext is released. Forward secrecy requires ephemeral keys and one-way key derivation; post-compromise security requires fresh entropy introduced after a compromise. The Double Ratchet provides both for pairwise messaging, and MLS ratchet trees provide both for groups.

Modern designs add post-quantum hybrid key agreement. Signal's PQXDH combines X25519 with ML-KEM, FIPS 203, so that an attacker must break both assumptions. The same principle appears in hybrid TLS designs documented in the TLS notes of this module.

## Authentication and key verification

Encryption without authentication is useless against an active attacker who can substitute keys. E2EE systems must give users a way to bind a public key to a person. Approaches include safety-number comparison, QR-code scanning, Web of Trust certifications, X.509 certificates, and key-transparency logs.

Safety numbers are short representations of a hash of both parties' identity keys. Comparing them out of band detects a man in the middle. The comparison is a human process, so systems must make it easy and must explain what a mismatch means. OpenPGP and S/MIME rely on fingerprints and certificate chains respectively, as described in [[OpenPGP]] and [[S-MIME]].

Key transparency is a newer approach. A service publishes an append-only, cryptographically verifiable log of the mapping between accounts and public keys, and clients check that the key they received is consistent with the log. This makes equivocation detectable: a server that shows different keys to different users would need to maintain inconsistent logs. Transparency does not prevent a malicious server from lying to a single user who never checks, so clients must audit.

## Encryption, integrity, and freshness

Each message is encrypted with a distinct key. In ratcheted systems the key comes from a chain and the header is authenticated as associated data. In file systems a fresh random session key is generated per object. Nonce reuse must be impossible: because each key is used once, constraints are easier to satisfy than in long-lived transport sessions, but accidental reuse through a bad random generator remains catastrophic.

Freshness comes from message counters, ratchet sequence numbers, timestamps, or a combination. Replay of a recorded ciphertext is detected because the counter is already used or the key no longer exists. Email systems are weaker here, as described in [[Secure-Email]], because signed messages carry no challenge.

## Metadata, traffic analysis, and server equivocation

E2EE protects content, not metadata. The service typically learns account identifiers, contact graphs, message timing, sizes, and device information. Even when message headers are encrypted, packet timing and length can reveal activity. Protecting metadata requires additional systems such as padding, cover traffic, mix networks, or onion routing, all with significant bandwidth and latency costs.

Server equivocation is another gap. A malicious server can present different key material to different users and relay messages between them, and users who never compare fingerprints will not notice. Key transparency and routine verification are the defenses. The server can also control group membership and deliver selective messages unless membership is cryptographically enforced, as in MLS.

## Security assumptions and common attacks

The core assumption is that endpoints are trustworthy at the moment of encryption and decryption. Malware, a malicious client update, a compromised operating system, or a physically seized device can read plaintext regardless of the protocol. This is why reproducible builds, code signing, and secure boot matter to E2EE as much as the cryptography itself.

Attacks specific to E2EE include key substitution, failure to verify fingerprints, downgrade to weaker algorithms, replay of old messages, and exploitation of decryption error paths as in EFAIL. Side channels in implementations can leak plaintext through compression or error messages. Social engineering remains effective: persuading a user to scan the wrong QR code bypasses the cryptography entirely.

Another concern is harvest-now-decrypt-later. An adversary who records ciphertext today may decrypt it in the future if they obtain the relevant private keys or develop a cryptographically relevant quantum computer. Forward secrecy protects past sessions against key theft, and post-quantum hybrid agreement addresses the quantum case for new sessions. Archived PGP-encrypted email is particularly exposed because it lacks forward secrecy.

## Defensive design and practical implementation

A well-designed E2EE system uses authenticated key exchange, per-message keys, forward secrecy, post-compromise security, out-of-band verification, key transparency, secure deletion of old keys, bounded skipped-key storage, and post-quantum hybrid agreement where available. It should fail closed: if verification fails, the message is not displayed as trusted.

For a lab exercise, the following Python code illustrates the idea of hybrid encryption using only standard primitives. It is educational, not a production protocol, because it omits authentication of the public key, key confirmation, and secure key storage:

```python
import os
from cryptography.hazmat.primitives.asymmetric.x25519 import (
    X25519PrivateKey, X25519PublicKey,
)
from cryptography.hazmat.primitives.ciphers.aead import ChaCha20Poly1305
from cryptography.hazmat.primitives import serialization, hashes
from cryptography.hazmat.primitives.kdf.hkdf import HKDF

recipient_priv = X25519PrivateKey.generate()
recipient_pub = recipient_priv.public_key().public_bytes(
    encoding=serialization.Encoding.Raw,
    format=serialization.PublicFormat.Raw,
)
sender_ephemeral = X25519PrivateKey.generate()
shared = sender_ephemeral.exchange(
    X25519PublicKey.from_public_bytes(recipient_pub)
)
key = HKDF(
    algorithm=hashes.SHA256(), length=32, salt=None, info=b"e2ee-demo"
).derive(shared)
nonce = os.urandom(12)
ciphertext = ChaCha20Poly1305(key).encrypt(nonce, b"secret message", None)
```

The example shows why public-key distribution alone is insufficient: nothing here proves that `recipient_pub` belongs to the intended person. That proof is the role of verification and transparency described above.

## Historical development

End-to-end encryption in messaging began with Off-the-Record messaging in 2004, which introduced deniable authenticated key exchange and forward secrecy for chat. OpenPGP and S/MIME brought encryption to email and files, but their lack of forward secrecy and heavy key-management burden made them awkward for casual conversation. The Signal Protocol, published in stages from 2013 onward, combined X3DH with the Double Ratchet and showed that strong security could be invisible to users. Its specifications are public, and similar designs were adopted by several large messaging services.

The next major step was group encryption. Early group messaging reused sender keys distributed over pairwise channels, which worked but healed poorly. RFC 9420 standardised MLS in 2023, giving groups efficient asynchronous key establishment with forward secrecy and post-compromise security. At the same time, post-quantum concerns pushed systems toward hybrid key agreement: ML-KEM, standardised as FIPS 203 in 2024, is combined with X25519 so that an attacker must defeat both assumptions.

This history matters because each generation fixed a specific weakness of the previous one. Email encryption solved content confidentiality but not forward secrecy. Ratcheted messaging solved forward secrecy but initially only for pairs. MLS solved the group case. Post-quantum hybrid agreement addresses a future adversary rather than a current one.

## Comparing E2EE systems

| System | Main use | Key establishment | Forward secrecy | Post-compromise security | Metadata protection |
|---|---|---|---|---|---|
| OpenPGP | Files and email | Published public keys | No | No | Weak |
| S/MIME | Enterprise email | X.509 certificates | No | No | Weak |
| Signal Protocol | Pairwise messaging | X3DH plus Double Ratchet | Yes | Yes | Header encryption optional |
| MLS | Group messaging | KeyPackages and ratchet trees | Yes | Yes | Depends on delivery service |
| OSCORE | Constrained IoT | EDHOC | Yes | Via rekeying | CoAP options partially hidden |

The table is a design summary. Real deployments vary: some messaging applications use sender keys for groups rather than MLS, and some IoT deployments use pre-shared keys rather than EDHOC.

## Key verification and user experience

Cryptographic verification is only useful if people can perform it correctly. Safety numbers are usually displayed as a string of digits or a QR code. A QR code is easier for co-located users, but it requires physical proximity or a trusted image channel. Comparing digits over a voice call works remotely, but users rarely do it. Systems must therefore make verification optional for low-risk contacts while making it prominent when a contact's key changes.

A key change is the critical event. If a contact's identity key changes, the application should not silently accept the new key. It should warn the user, offer to verify the new fingerprint, and explain the possible causes: a reinstalled app, a new device, or an attacker. This is where many implementations fail, because a warning that appears too often is ignored and a warning that never appears provides no defence.

Key transparency reduces the burden by making the server's account-to-key mapping publicly auditable. Clients can check inclusion proofs and consistency proofs, detecting equivocation without asking every user to compare fingerprints. Transparency is not a replacement for verification in very high-risk settings, but it raises the cost of a mass interception attack substantially.

## Server-side and regulatory considerations

An E2EE provider cannot comply with a request for plaintext it never possesses, but it can comply with requests for metadata, account records, and stored ciphertext. Some systems add client-side scanning or exceptional-access mechanisms. These features fundamentally change the property being claimed: if a client or server can obtain plaintext under some condition, the system is no longer end-to-end encrypted in the strict sense. The design trade-off belongs to policy and law, but the cryptographic description must remain honest about it.

Backup is another difficult area. Encrypted backups must be keyed by something the user controls; if the provider holds the backup key, the backup defeats E2EE. Cloud backup designs sometimes derive a key from a user-chosen passphrase and store an encrypted copy of the key material, which preserves the property at the cost of requiring the user to remember a strong secret.

## Trust models compared

The choice of trust model determines what a user must do to be safe. In a hierarchical PKI, the user trusts a set of certificate authorities and relies on them to issue certificates correctly. This scales well and supports revocation, but a single mis-issuing authority can impersonate anyone. In a web of trust, the user decides which keys to trust and follows certifications from those keys. This avoids a central point of failure but places a heavy burden on the user. In trust on first use, the user accepts whatever key appears first and is warned only if it changes. This is simple and usable, but the first connection is unprotected.

Key transparency adds a fourth model. Instead of trusting a specific authority or the user's memory, the system makes key publication publicly auditable. A user who checks inclusion proofs detects equivocation; independent monitors detect a service that tries to present different histories to different audiences. Transparency works best when combined with one of the other models rather than replacing them.

| Model | User burden | Central failure point | Typical example |
|---|---|---|---|
| Hierarchical PKI | Low | Certificate authorities | S/MIME, TLS |
| Web of trust | High | None | OpenPGP |
| Trust on first use | Very low | First-contact attacker | SSH, many messaging apps |
| Key transparency | Moderate | Log operator if unmonitored | Modern messaging directories |

No model eliminates the need for endpoints to be secure. They differ in how they detect a lying server or a substituted key.

## Failure modes that are not cryptographic

Many real E2EE failures have nothing to do with the primitives. A client that stores plaintext in an unencrypted database, syncs message history to a cloud service without encryption, or logs keys to a crash-reporting service defeats the design. A user who screenshots a message and stores it in a photo library has moved the plaintext outside the protected channel. A backup that includes private keys protected only by a short passphrase reintroduces a guessing attack.

Interface design is equally important. If a client displays a decrypted message before verification completes and later fails to retract it, an attacker can inject chosen content. If a warning about a changed key is dismissible in one click with no explanation, users will dismiss it. If group membership is shown ambiguously, a user may believe a conversation is private when a new member has already joined.

These failure modes are why the design principle is that the secure path must also be the easy path. A system that requires perfect user behaviour to be secure will fail in practice, no matter how strong the underlying cryptography is.

## Relationship to the rest of the vault

Pairwise messaging is detailed in [[Signal-Protocol-Fundamentals]] and [[Double-Ratchet-Algorithm]]. Group messaging is in [[Secure-Group-Communication]]. Email-specific E2EE is in [[Secure-Email]], [[S-MIME]], and [[OpenPGP]]. The security properties are defined in [[Confidentiality]], [[Forward-Secrecy-DH]], and [[Authentication]]. Web client concerns belong in `07-Web-Security/` and platform security in `02-System-Security/`.

## References

- [RFC 9420: The Messaging Layer Security (MLS) Protocol](https://www.rfc-editor.org/rfc/rfc9420) — IETF, 2023. Accessed 2026-11-24.
- [The Double Ratchet Algorithm, revision 4](https://signal.org/docs/specifications/doubleratchet/) — Trevor Perrin and contributors, 2025. Accessed 2026-11-24.
- [The X3DH Key Agreement Protocol](https://signal.org/docs/specifications/x3dh/) — Moxie Marlinspike and Trevor Perrin, 2016. Accessed 2026-11-24.
- [Off-the-Record Communication, or, Why Not to Use PGP](https://doi.org/10.1145/1029179.1029200) — Nikita Borisov, Ian Goldberg and Eric Brewer, ACM WPES 2004. Accessed 2026-11-24.
- [RFC 9580: OpenPGP](https://www.rfc-editor.org/rfc/rfc9580) — IETF, 2024. Accessed 2026-11-24.
- [FIPS 203: Module-Lattice-Based Key-Encapsulation Standard](https://csrc.nist.gov/pubs/fips/203/final) — NIST, 2024. Accessed 2026-11-24.
