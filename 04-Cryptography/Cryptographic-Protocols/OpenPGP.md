---
title: OpenPGP
aliases:
  - PGP
  - OpenPGP Message Format
tags:
  - cryptography
  - protocol
  - email
  - web-of-trust
type: protocol
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# OpenPGP

> [!info]+ Key idea
>
> OpenPGP is a packet-based format for signed and encrypted data with a decentralised trust model. A message carries a randomly generated session key encrypted to each recipient, a symmetric ciphertext, and a signature, while key validity is decided locally through fingerprints and certifications rather than by a certificate authority.

## Purpose and standards status

OpenPGP originated with Philip Zimmermann's Pretty Good Privacy in 1991. The IETF first standardised the message format in RFC 2440, then RFC 4880 in 2007. In July 2024, RFC 9580 obsoleted RFC 4880, RFC 5581, and RFC 6637. This matters for accuracy: notes that call RFC 4880 the current standard are out of date. RFC 9580 introduces version 6 keys and signatures, mandatory-to-implement modern algorithms, AEAD packet formats, and Argon2-based passphrase protection.

The overall email security picture is in [[Secure-Email]], and the comparison with S/MIME is drawn in [[S-MIME]]. This note explains the packet structure, key hierarchy, session-key mechanism, signature model, trust model, and the practical failure modes specific to OpenPGP.

## Architecture, participants, and key hierarchy

The participants are the sender, the recipients, and the key directory or keyserver that distributes public keys. There is no certificate authority. Each user controls a primary key and typically several subkeys with distinct capabilities: a signing subkey, an encryption subkey, and optionally an authentication subkey. The primary key is used mainly to certify subkeys and other people's keys, which lets an operator keep the primary key offline and reduce exposure.

A key is identified by a fingerprint, a hash of the public key material. Older key IDs are the low 64 bits of that fingerprint and are not collision-resistant. Full fingerprints are the correct way to confirm a key. User ID packets bind names and email addresses to the key through certifications, which are signatures made by the key owner or by third parties.

```mermaid
flowchart TD
    A["Primary key kept offline"] --> B["Signing subkey"]
    A --> C["Encryption subkey"]
    A --> D["Certifications of other keys"]
    C --> E["Generate random session key per message"]
    E --> F["Encrypt session key to recipient encryption subkey"]
    F --> G["Encrypt message with AES and AEAD"]
    B --> H["Sign message digest with signing subkey"]
    G --> I["Assemble OpenPGP packet stream"]
    H --> I
```

The separation of capabilities matters. If an encryption subkey is compromised, the primary key can revoke it without replacing the user's whole identity. If the primary key is compromised, every certification and subkey binding is suspect.

## Packet structure and message sequence

An OpenPGP message is a sequence of packets. Important packet types include the Public Key Encrypted Session Key packet, the Symmetric Key Encrypted Session Key packet, the Signature packet, the One-Pass Signature packet, the Public and Secret Key packets, the Compressed Data packet, the Literal Data packet, and the Symmetrically Encrypted and Integrity Protected Data packet.

For an encrypted message the sender generates a fresh session key, encrypts it once per recipient using that recipient's public encryption key, and places the resulting packets at the front of the message. The message is optionally compressed and then encrypted with a symmetric algorithm using a key derived from the session key. The recipient finds the session-key packet that matches their key, decrypts it with their private key, and uses the result to decrypt the body.

For a signed message the sender hashes the literal data and signs the digest with the signing key. A one-pass signature packet may precede the data so that a streaming verifier can begin checking before the whole message arrives. Signing and encryption can be combined: the signer signs first, then encrypts the message and signature together.

ASCII Armor converts the binary packet stream to base64 with a header and checksum so it can pass through text-only channels. It is an encoding, not a cryptographic protection.

## Cryptographic primitives

RFC 9580 supports a range of algorithms. Public-key options include RSA, Ed25519 and Ed448 from RFC 8032, X25519 and X448 from RFC 7748, ECDSA, and ElGamal for legacy compatibility. Symmetric options include AES-128, AES-192, AES-256, and ChaCha20. Hash options include SHA-256, SHA-384, SHA-512, and SHA-3 variants. Integrity protection uses either the older Modification Detection Code or, in version 6 packets, AEAD modes such as OCB, EAX, or GCM.

Passphrase protection of private keys uses a String-to-Key function. RFC 9580 recommends Argon2 from RFC 9106, which is memory-hard and therefore resists GPU and ASIC guessing far better than the older iterated-and-salted S2K. Implementations should reject Simple S2K and be cautious with Salted S2K for low-entropy passphrases.

The hybrid encryption pattern is the same one described in [[Key-Encapsulation]]. With X25519, RFC 9580 derives the key-wrapping key by applying HKDF-SHA-256 to the ephemeral public key, the recipient public key, and the shared secret, with the info string `OpenPGP X25519`, then wraps the session key with AES-128 key wrap from RFC 3394. This construction gives a compact and well-analysed replacement for older RSA and ElGamal encodings.

## Key establishment, authentication, and trust model

There is no live key exchange. Keys are distributed in advance through keyservers, websites, key directories, or direct exchange. The Web Key Directory mechanism is increasingly used to map an email address to a key through a well-known HTTPS path, but the trust decision still belongs to the user.

Authentication is a signature by a key that the recipient has decided to trust. Trust is established by verifying the full fingerprint over an authenticated channel, or by following a chain of certifications from keys the user already trusts. Keysigning parties and trust paths are the traditional mechanisms. This is a decentralised or web-of-trust model: there is no global authority, and no single entity can revoke a key for everyone.

Revocation is possible through a revocation certificate published by the key owner or distributed through keyservers. In practice revocation is slow and unreliable because clients do not always refresh keys. Short key lifetimes and careful primary-key storage are more effective than relying on revocation alone.

## Encryption, integrity, and replay protection

Encryption protects the message body and attachments. As with S/MIME, envelope headers such as Subject are not encrypted by the standard message format, so metadata leaks. The Literal Data packet may contain a filename, which can also reveal information.

Integrity for version 4 messages relies on the Modification Detection Code, a SHA-1 based construct that detects accidental and non-adversarial changes but has weaknesses against a determined attacker. Version 6 SEIPD packets with AEAD provide proper authenticated encryption and should be preferred. When both a signature and encryption are present, the signature is the stronger authenticity mechanism, and the AEAD tag protects the ciphertext from manipulation.

Replay protection is absent. Signatures include a creation time, but there is no challenge, sequence number, or nonce. A signed document or message can be replayed indefinitely and will still verify. Protocols built on OpenPGP must add their own freshness mechanism if they need it.

## Security assumptions and common attacks

OpenPGP assumes users verify full fingerprints, that private keys are stored securely and preferably passphrase-protected with Argon2, that implementations use AEAD and modern algorithms, and that the recipient's device is trustworthy. It assumes keyservers may be hostile and that data from them is untrusted until verified.

Keyserver poisoning is a historical problem in which attackers uploaded keys with forged user IDs or malicious signatures. Clients that automatically import and trust new keys can be misled. Short key IDs amplify the risk because collisions can be produced. Full fingerprint verification and ignoring untrusted certifications are the defences.

EFAIL affected OpenPGP as well as S/MIME. Malleable CBC packets could be modified so that a vulnerable client leaked plaintext through an error path, especially when HTML was rendered. AEAD modes, strict parsing, and not rendering remote content mitigate it.

Metadata leakage, the lack of forward secrecy, and poor revocation are structural limitations. A message encrypted to a long-term encryption subkey can be decrypted years later if that key is obtained. Unlike [[Signal-Protocol-Fundamentals]], OpenPGP does not ratchet keys, so it is better suited to files and archives than to ongoing conversations.

## Defensive configuration and practical implementation

A modern setup uses an Ed25519 primary key with separate Ed25519 signing and X25519 encryption subkeys, Argon2 passphrase protection, AES-256 or ChaCha20 with AEAD for version 6 messages, and full fingerprint verification for all contacts. Legacy algorithms should be disabled for new output even if they remain readable for old data.

The following commands illustrate key generation, fingerprint verification, encryption, and detached signing. The keys shown are illustrative only and no real key material is included:

```bash
gpg --quick-generate-key "Alice <alice@example.com>" ed25519 cert 2y
gpg --quick-add-key FINGERPRINT ed25519 sign 1y
gpg --quick-add-key FINGERPRINT cv25519 encr 1y
gpg --list-keys --with-fingerprint --with-subkey-fingerprints

gpg --armor --encrypt --recipient alice@example.com --output message.asc message.txt
gpg --armor --detach-sign --output message.sig message.txt
gpg --verify message.sig message.txt
```

The `--quick-generate-key` form creates a certification-only primary key, and the two `--quick-add-key` commands add purpose-specific subkeys. That structure lets the primary key stay offline.

## A packet-level walkthrough

Imagine Alice sending an encrypted and signed file to Bob. Her implementation first creates a Literal Data packet containing the file bytes and a filename. It computes a digest of that packet and creates a Signature packet using her signing subkey. The signature packet carries the signature type, the public-key algorithm, the hash algorithm, hashed subpackets including the creation time and issuer fingerprint, and the signature value.

Next it compresses the literal and signature packets into a Compressed Data packet. It generates a random session key for the chosen symmetric cipher and encrypts the compressed data with a fresh random initialisation vector. The result goes into a Symmetrically Encrypted and Integrity Protected Data packet. If the implementation uses a version 6 packet, an AEAD tag authenticates the ciphertext and its associated data.

For each recipient it creates a Public Key Encrypted Session Key packet. With X25519 this contains an ephemeral public key and a wrapped session key derived through HKDF and AES key wrap. Bob's implementation scans the leading session-key packets, finds the one whose fingerprint matches his encryption subkey, derives the wrapping key from his private key and the ephemeral public value, unwraps the session key, and decrypts the body. It then verifies Alice's signature using the public signing subkey identified in the signature packet, after checking that the subkey is bound to a primary key Alice is known to control.

Every step depends on a prior trust decision. Finding a session-key packet does not prove who sent the message; verifying the signature does. Verifying the signature does not prove the key belongs to Alice; fingerprint verification does. Confusing these three steps is the source of many implementation errors.

## What version 6 changes

RFC 9580's version 6 format is more than an editorial update. It mandates stronger algorithms, introduces a new signature packet format with a salt, adds AEAD-protected data packets with explicit chunking, and defines X25519 and X448 encryption using HKDF and RFC 3394 key wrap. Secret-key protection can use Argon2 with explicit memory, iteration, and parallelism parameters. Fingerprints are 32 bytes for version 6 keys rather than 20 bytes for version 4 keys, and key IDs are derived from those fingerprints.

Version 6 packets must be paired correctly: a version 6 public-key encrypted session key packet precedes a version 2 integrity-protected data packet, and older combinations are rejected. This strictness is deliberate. It prevents an attacker from mixing fields from different versions to bypass a check. Implementations remain able to read older packets for archived data, but should not generate them.

Migration is gradual. A long-lived key may need to be regenerated with version 6, and contacts must refresh their copies. During the transition, implementations should communicate clearly about which key version a message used rather than silently falling back to a weaker packet format. The existence of a fallback path is itself an attack surface if an active attacker can force it.

## Web of trust mechanics in practice

The web of trust is often misunderstood as an automatic system. It is not. A user explicitly decides which keys are trusted as introducers, sets a trust depth for each, and computes whether another key has enough valid certifications to be considered valid. A certification is a signature by one key over another key and a user ID. It says that the signer believes the identifier belongs to that key. It does not say that the signer's judgment is correct.

Key signing parties operationalise this. Participants verify each other's government identification, read fingerprints aloud, and sign each other's keys. The resulting certification graph lets a user who trusts a few signers validate many keys indirectly. In practice, most users do not maintain this graph, and keys obtained from keyservers should be treated as unverified until their full fingerprint is confirmed through another channel.

Web Key Directory and similar directory mechanisms improve usability by letting a mail client fetch a key for an address over HTTPS, but they replace one trust decision with another: the operator of the HTTPS site. This is still useful because TLS provides a different and often stronger assurance path than an unauthenticated keyserver, but it is not a substitute for fingerprint verification in high-risk contexts.

## Common implementation errors

Treating a Key ID as a unique identifier is a classic mistake. Version 4 key IDs are 64 bits, and collisions have been demonstrated. Software should use full fingerprints, especially when selecting a key for decryption or verifying a signature.

Accepting a signature without checking that the signing key is bound to the expected primary key is another. A signing subkey certification must be verified; otherwise an attacker can present a subkey with a user ID that looks plausible. Similarly, an implementation must check signature creation times and algorithm preferences before using a key, and must reject deprecated algorithms for new output.

Compression before encryption can leak information when an attacker can influence the plaintext and observe the ciphertext length. Signing after compression rather than before can also cause verification problems. The RFCs specify precise ordering for these operations, and deviating from it creates interoperability bugs and security gaps.

Finally, passphrase protection deserves care. An implementation that still uses iterated-and-salted S2K with a low count for new keys makes offline guessing easy. RFC 9580 recommends Argon2 precisely because memory hardness changes the economics of guessing. Users should also understand that a passphrase protects a private key at rest only; once the key is unlocked in memory, any process with sufficient privileges can use it.

## Relationship to the rest of the vault

OpenPGP is compared with S/MIME in [[S-MIME]] and placed in context in [[Secure-Email]]. Its signature and key-exchange primitives are documented in [[Ed25519]], [[X25519]], [[RSA-OAEP]], and [[Digital-Signatures]]. The passphrase protection uses [[Argon2]]. General end-to-end properties are discussed in [[End-to-End-Encryption]].

## References

- [RFC 9580: OpenPGP](https://www.rfc-editor.org/rfc/rfc9580) — IETF, 2024. Accessed 2026-11-24.
- [RFC 4880: OpenPGP Message Format, obsoleted by RFC 9580](https://www.rfc-editor.org/rfc/rfc4880) — IETF, 2007. Accessed 2026-11-24.
- [RFC 3156: MIME Security with OpenPGP](https://www.rfc-editor.org/rfc/rfc3156) — IETF, 2001. Accessed 2026-11-24.
- [RFC 8032: Edwards-Curve Digital Signature Algorithm (EdDSA)](https://www.rfc-editor.org/rfc/rfc8032) — IETF, 2017. Accessed 2026-11-24.
- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748) — IETF, 2016. Accessed 2026-11-24.
- [RFC 9106: Argon2 Memory-Hard Function for Password Hashing and Proof-of-Work Applications](https://www.rfc-editor.org/rfc/rfc9106) — IETF, 2021. Accessed 2026-11-24.
- [GNU Privacy Guard Documentation](https://www.gnupg.org/documentation/) — GnuPG Project, current. Accessed 2026-11-24.
