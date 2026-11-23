---
title: Message Integrity
aliases:
  - Data Integrity
  - Integrity Protection
tags:
  - cryptography
  - hashing
  - mac
  - integrity
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Message Integrity

> [!info]+ Key idea
>
> Message integrity means detecting unauthorised changes to data. Error-detection codes catch accidents, while cryptographic MACs and signatures catch deliberate tampering. Integrity never repairs data by itself, and it must be bound to the right context to be meaningful.

Integrity is one of the classic security goals alongside confidentiality and authentication. A system has message integrity when a receiver can determine whether the data they received is exactly the data that was sent, with no insertion, deletion, reordering, or substitution. If a change is detected, the receiver rejects the data. If no change is detected, the receiver accepts it as authentic, subject to the strength of the mechanism.

This note explains how integrity is achieved at different layers, why ordinary checksums are not enough, how MACs and AEAD provide strong integrity, and which protocol details most often undermine an otherwise sound construction. Related conceptual comparisons live in [[Authentication-vs-Integrity]] and [[MAC-vs-Digital-Signature]].

## Detection, not correction

Cryptographic integrity is a detection mechanism. It produces a verdict: unchanged or changed. It does not locate the altered bits, reconstruct the original, or continue operating after tampering is found. Error-correcting codes, used in memory and deep-space communication, can repair a limited number of flipped bits, but they are designed for random physical errors, not for an intelligent adversary who can recompute a checksum after modifying the data.

The distinction matters because attackers adapt. A parity bit or a CRC (cyclic redundancy check, a short checksum computed from a polynomial division of the data) detects many random transmission errors but is trivially defeated by an attacker: modify the data, recompute the CRC, attach the new value. [[Hash-Properties]] describes the stronger properties of cryptographic hashes, and [[Message-Authentication-Codes]] explains why a key is needed.

## Layers of integrity protection

Integrity appears at several layers of a system, and each layer protects against a different threat.

At the physical and link layer, error-detection codes guard against noise. They are not security controls.

At the network layer, protocols such as IPsec can authenticate each packet. At the transport layer, TCP has a checksum that covers the header and payload, but it is unkeyed and generally not considered a security mechanism. TLS provides authenticated encryption for application data, which is the dominant protection for web traffic.

At the application layer, developers add MACs over messages, database records, configuration files, and tokens. This is where most design mistakes happen, because the application must decide what to include in the authenticated input and how to handle failure.

At the storage layer, file systems such as ZFS and Btrfs use checksums to detect silent corruption, and some support authenticated metadata. These mechanisms usually assume the disk is trustworthy rather than malicious.

## How a MAC provides integrity

A MAC is a keyed checksum. The sender computes $T=\operatorname{MAC}(K,m)$ and transmits $(m,T)$. The receiver recomputes $T^{*}=\operatorname{MAC}(K,m')$ from the received bytes and compares. If an attacker modifies $m$ to $m'$, they cannot produce the matching $T'$ without $K$, so the comparison fails with overwhelming probability.

The guarantee has two parts. First, any change to the message, however small, changes the tag with overwhelming probability because a good MAC behaves pseudorandomly. Second, the attacker cannot compute a new tag for the modified message because they lack the key. Together these give strong integrity against an active attacker.

The tag must cover everything that matters. Suppose a protocol authenticates only the body of a message but not the sender, the recipient, the sequence number, or the timestamp. An attacker can then take a valid message-tag pair and deliver it to the wrong recipient, replay it, or reorder messages. These are integrity failures even though the body bytes were never altered. The correct design authenticates a structured input:

$$
T = \operatorname{MAC}\bigl(K,\ \text{version} \parallel \text{sender} \parallel \text{recipient} \parallel \text{seq} \parallel \text{timestamp} \parallel \text{length} \parallel m\bigr)
$$

Each variable is a byte string, $\parallel$ is concatenation, and including explicit lengths prevents ambiguity when fields have variable size. This pattern is called domain separation and is used throughout modern protocols; see [[HKDF]] for the same idea in key derivation.

```mermaid
flowchart TD
    DATA["Message and context fields"] --> CANON["Build canonical authenticated input with lengths"]
    KEY["Secret key K"] --> MAC["Compute MAC over input"]
    CANON --> MAC
    MAC --> TAG["Tag T"]
    CANON --> SEND["Transmit data plus tag"]
    TAG --> SEND
    SEND --> NET["Untrusted channel, attacker may modify"]
    NET --> RECV["Receiver gets data prime and tag prime"]
    RECV --> RECOMP["Recompute MAC from received bytes"]
    KEY --> RECOMP
    RECOMP --> CMP{"Constant time comparison"}
    CMP -->|match| ACCEPT["Accept as unchanged"]
    CMP -->|mismatch| REJECT["Reject and alert"]
```

The diagram shows that integrity checking is a comparison at the receiver, not a property of the channel. The channel is assumed hostile. The only trusted elements are the key and the comparison logic.

## Authenticated encryption

When both secrecy and integrity are needed, the correct primitive is authenticated encryption with associated data (AEAD). It encrypts the plaintext and computes a tag over the ciphertext plus the associated data in one construction. Examples are AES-GCM (whose tag is a GMAC, see [[GMAC]]) and ChaCha20-Poly1305 (whose tag is a Poly1305 value, see [[Poly1305]]).

The natural but dangerous alternative is to encrypt with a mode such as CBC and then append an HMAC. This "encrypt-then-MAC" construction can be secure, but only if the MAC covers the ciphertext, the IV, and all metadata, and only if verification happens before decryption. Getting any of this wrong leads to padding oracle attacks, in which an attacker learns plaintext bit by bit from differences in error handling. Module 2's [[Padding-Oracle-Vulnerabilities]] covers the mechanism. AEAD avoids the issue by defining the composition once and for all.

> [!warning]+ Unauthenticated encryption is not integrity
>
> A cipher such as AES-CTR or AES-CBC with no MAC provides confidentiality only against a passive observer. An active attacker can flip chosen bits in a CTR ciphertext, producing predictable changes in the plaintext. Always use AEAD or a properly analysed composition.

## Integrity at rest

Databases and configuration stores need integrity too. Common approaches include storing a MAC per record, using a signed journal, or writing data to an append-only log with hash chaining. Hash chaining means each new entry includes the hash of the previous entry, so modifying an old entry breaks every later hash. This is the basis of transparency logs and many audit trails.

The key for at-rest integrity must be stored separately from the data. If an attacker who can modify the database can also read the key from the same configuration file, the MAC provides no protection. [[Pepper]] discusses the server-side secret storage problem in the password context, and the same reasoning applies here.

File integrity monitoring tools compare current hashes of system files against a trusted baseline. They are useful for detecting change, but if an attacker can rewrite the baseline database, the protection disappears. Storing the baseline offline or signing it with a key held elsewhere is necessary.

## What integrity does not imply

Integrity does not imply confidentiality. A MAC leaves the message in cleartext. Integrity does not identify a person; it identifies a key holder. If a key is shared by a team, the receiver knows a team member acted but not which one.

Integrity does not imply freshness. A correctly tagged message from last year still verifies today. Freshness must be added with nonces, timestamps with clock-skew handling, or sequence numbers, and those values must be inside the authenticated input.

Integrity does not imply public verifiability. A MAC can be verified only by someone with the key, and anyone with the key can forge it. Digital signatures solve that case; see [[MAC-vs-Digital-Signature]].

Finally, integrity checking is only as good as the decision made on failure. If the application logs a tag mismatch and then processes the data anyway, the mechanism is decorative. Verification failure must abort processing, and error messages should not distinguish between different failure causes in a way that helps an attacker.

## Verification in code

```python
import hashlib
import hmac
import os
import struct

KEY = os.urandom(32)   # In production, load from a secure key store.

def seal(sender: bytes, recipient: bytes, seq: int, body: bytes) -> bytes:
    context = b"msg-v1" + sender + recipient + struct.pack(">Q", seq) + struct.pack(">Q", len(body))
    tag = hmac.new(KEY, context + body, hashlib.sha256).digest()
    return tag + body

def unseal(sender: bytes, recipient: bytes, seq: int, blob: bytes) -> bytes:
    tag, body = blob[:32], blob[32:]
    context = b"msg-v1" + sender + recipient + struct.pack(">Q", seq) + struct.pack(">Q", len(body))
    expected = hmac.new(KEY, context + body, hashlib.sha256).digest()
    if not hmac.compare_digest(tag, expected):
        raise ValueError("integrity check failed")
    return body
```

The `struct.pack(">Q", ...)` calls encode sequence numbers and lengths as fixed-width big-endian integers so that field boundaries are unambiguous. The constant `b"msg-v1"` separates this protocol from any other that might use the same key. `hmac.compare_digest` avoids a timing side channel; see [[Timing-Safe-Comparison]]. The example is educational: a real protocol should use AEAD when confidentiality is also needed and should manage keys through a proper key lifecycle.

## Summary

Message integrity is the ability to detect unauthorised modification. Unkeyed checksums detect accidents but not attackers. A MAC gives strong integrity because modification changes the tag and an attacker without the key cannot compute a replacement. To be useful, the tag must cover all security-relevant context, including identities, sequence numbers, lengths, and nonces. Prefer AEAD when confidentiality is also required, keep integrity keys separate from data, treat verification failure as fatal, and remember that integrity alone gives neither freshness, confidentiality, nor public verifiability.

## Integrity versus error detection

A CRC is computed by treating the data as a polynomial and dividing by a fixed generator polynomial, then appending the remainder. It is excellent at detecting burst errors caused by noise, which is why Ethernet and many storage formats use it. But an attacker who can modify both the data and the CRC can choose a new polynomial whose remainder matches. There is no secret involved, so the computation offers no barrier to an adversary.

A cryptographic hash improves on this because finding a second message with the same digest is hard, but it is still public. An attacker simply recomputes the digest after changing the data. Adding a secret key turns the digest into a MAC and makes recomputation infeasible. This progression is the conceptual core of this note.

The distinction is sometimes blurred by the phrase "cryptographic checksum". A checksum implies error detection; a MAC implies adversarial tamper detection. They are different tools with different threat models. Using the wrong one is a common cause of vulnerabilities in protocols that were designed by engineers without cryptographic review.

## Integrity in databases and files

Application-level integrity often protects records rather than messages. A row in a database can carry a MAC over its other columns, computed with an application key the database administrator does not possess. If an attacker with SQL access changes a salary or a balance, the MAC no longer matches. The scheme works only if the key is stored outside the database and if the MAC covers all security-relevant columns, including primary keys and foreign keys.

For files, an HMAC over the contents can be stored alongside the file or in a separate manifest. If the file is large, computing the tag incrementally avoids loading it all into memory. The tag must cover the file name and metadata as well, or an attacker can swap two valid files between directories or users. [[Keyed-Hashing]] shows a streaming HMAC function that handles the content.

At scale, recomputing one MAC over an entire dataset is inconvenient. Merkle trees solve this by hashing small blocks, pairing the hashes, and repeating until a single root remains. Authenticating one block then needs only the sibling hashes along the path to the root, which is logarithmic in the number of blocks. Certificate transparency, version-control systems, and distributed storage use this structure. [[Merkle-Damgard-Construction]] introduces the underlying hash chaining idea.

## Integrity and update systems

Software update mechanisms are a high-stakes integrity application. A typical design signs a manifest with a private key, and the manifest lists hashes of the individual update files. The installer verifies the signature once, then checks each file hash. This gives public verifiability at the root of trust and fast bulk verification afterwards. A MAC cannot replace the signature, because every client would need the forging key; see [[MAC-vs-Digital-Signature]].

The framework also needs protections against rollback: an attacker who replays an old but validly signed update can reinstall vulnerable code. Including a monotonic version number in the signed manifest and storing the last seen version locally addresses this. Freshness metadata and key rotation complete the design. [[Non-Repudiation]] discusses the legal aspect of signed updates.

## Formal view of integrity

A secure MAC gives integrity in the following sense. Consider an adversary who can request tags for messages of its choice and then outputs a pair $(m',T')$. The MAC is secure if the probability that $m'$ was not queried and $\operatorname{Verify}(K,m',T')$ accepts is negligible. This is the EUF-CMA definition from [[Message-Authentication-Codes]].

The definition is about detection, not prevention. It says the attacker cannot produce a new valid pair, not that the attacker cannot delete a message, delay it, or replay an old one. Those are separate properties that protocols must add. A system that uses a MAC and claims "tamper-proof" is overstating the guarantee; "tamper-evident" is the accurate term.

## Practical verification checklist

A verifier should follow a strict sequence. Parse the received structure with a parser that rejects trailing or ambiguous data. Check that the tag has the expected length. Recompute the tag over the canonical byte representation of the authenticated fields, including lengths and context values. Compare with a constant-time function. On any failure, abort without revealing which check failed.

Additional checks depend on the protocol. Sequence numbers must be greater than the last accepted value. Timestamps must fall within an acceptable window. Nonces must not have been seen before. The sender and recipient identifiers must match the current session. Each of these is a separate condition, and all must be covered by the MAC or by an authenticated state variable.

Testing should include negative cases: a flipped bit in every field, a truncated tag, a tag from another message, a replayed message, and a message with reordered fields. A test suite that only verifies happy paths will miss most integrity bugs.

## References

- [RFC 2104: HMAC: Keyed-Hashing for Message Authentication](https://www.rfc-editor.org/rfc/rfc2104) — H. Krawczyk, M. Bellare, R. Canetti, IETF, February 1997. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — D. McGrew, IETF, January 2008. Accessed 2026-11-24.
- [NIST SP 800-38D: GCM and GMAC](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38d.pdf) — NIST, November 2007. Accessed 2026-11-24.
- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — NIST, August 2015. Accessed 2026-11-24.
- [RFC 6962: Certificate Transparency](https://www.rfc-editor.org/rfc/rfc6962) — B. Laurie, A. Langley, E. Kasper, IETF, June 2013. Accessed 2026-11-24.
- [Python `hmac` module documentation](https://docs.python.org/3/library/hmac.html) — Python Software Foundation, current. Accessed 2026-11-24.
