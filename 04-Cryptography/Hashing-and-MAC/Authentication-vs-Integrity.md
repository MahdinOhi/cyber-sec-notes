---
title: Authentication vs Integrity
aliases:
  - Authentication versus Integrity
  - Integrity vs Authentication
tags:
  - cryptography
  - authentication
  - integrity
  - mac
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Authentication vs Integrity

> [!info]+ Key idea
>
> Integrity says data was not changed; authentication says data came from a specific source. A MAC delivers both at once, which is why the two goals are often confused, but they are logically distinct and a secure system must reason about each separately.

In security engineering, integrity and authentication are listed as separate goals. In cryptographic practice they are often delivered by the same mechanism. A message authentication code proves both that a message was not modified and that it was produced by someone holding the key. This has led to the common shorthand "a MAC provides integrity and authentication". The shorthand is correct but imprecise, and imprecision here causes real design errors: teams sometimes deploy a checksum and call it authentication, or deploy a MAC and assume it proves which human acted. This note separates the concepts and shows how to reason about them.

The formal security goals are introduced in [[Security-Goals]], [[Integrity]], and [[Authentication]] in Module 1. [[Message-Integrity]] and [[Hash-Based-Authentication]] cover the mechanisms in this module.

## Two different questions

Integrity answers the question: is this data the same as the data that was originally produced? It is about the absence of unauthorised change. A file store that detects a flipped bit has integrity. A protocol that detects an inserted packet has integrity. The property belongs to the data, considered as a sequence of bytes.

Authentication answers the question: who or what produced this data, and is that claim trustworthy? It is about identity or origin. A login that confirms a user knows the right password authenticates the user. A MAC that verifies confirms that a key holder produced the message, which is a weaker but still useful form of origin authentication.

The goals are independent in principle. You can have integrity without authentication: a CRC detects accidental corruption but says nothing about who created the data. You can also imagine authentication without full integrity, for example a system that confirms a device's identity at connection setup but then sends unauthenticated data that an attacker can modify in transit. Many real systems are in exactly that position because only the handshake is protected.

A MAC collapses the two questions because the secret key is bound to the data. If the tag verifies, then the data is unchanged and it was processed by a key holder. But the answer is limited: it identifies a key, not a person, and it does not by itself prove that the key holder is currently alive on the connection.

## Why a MAC gives both

Consider the verification equation:

$$
T^{*} = \operatorname{MAC}(K, m')
$$

The receiver computes $T^{*}$ from the received message $m'$ and checks it against the transmitted tag $T$. Two things follow.

If an attacker changes any byte of $m$, the pseudorandom nature of the MAC makes $T^{*}$ differ from $T$ with probability close to one. That is the integrity property.

If an attacker invents a new message but cannot compute the tag, verification fails because the tag depends on the unknown $K$. That is the authentication property: a valid tag is evidence that someone with the key processed that exact message.

This dual guarantee is why MACs are classified as authentication primitives even though their most visible effect is tamper detection. It is also why the name "message authentication code" is accurate: the code authenticates the message, and thereby proves its integrity.

## Where the distinction matters

The difference becomes important when answers to the two questions are needed at different times or by different parties.

If many users must verify a value but none may create it, authentication by MAC fails. Verification requires the key, and anyone holding it can forge. This is why software publishers use digital signatures: the publisher signs with a private key, and millions of users verify with a public key they cannot use to sign. See [[MAC-vs-Digital-Signature]].

If the verifier needs to know which individual acted, a shared key is insufficient. A team of operators holding the same API key produces identical tags. Proper attribution requires per-principal keys or signatures, plus logging tied to those keys.

If the data must remain unchanged for years but the key is rotated, integrity verification may become impossible unless old tags and old keys are archived. This is a records-management problem that has nothing to do with authentication at the moment of verification.

If the system needs to prove freshness, neither integrity nor authentication in the static sense is enough. A valid tagged message from a previous session has integrity and originated with a key holder, but it is stale. Freshness requires nonces and protocol state, as discussed in [[Message-Integrity]].

## A comparison table

| Question | Mechanism that answers it | What it does not answer |
|---|---|---|
| Was the data altered? | CRC for accidents, MAC or signature for attacks | Who altered it, whether it is fresh |
| Did a key holder produce it? | MAC with a shared key | Which key holder, public verifiability |
| Did a specific person produce it? | Digital signature or per-user key | Whether the person was coerced |
| Did a third party record it? | Public signature with non-repudiation | Whether the data was secret |
| Is this a current message? | Nonce or timestamp inside the MAC | Long-term integrity after key rotation |
| Was the data kept secret? | Encryption, preferably AEAD | Any of the above unless AEAD is used |

The last row is a reminder that encryption without authentication gives confidentiality only against passive observers. An attacker who can modify ciphertext can often change plaintext predictably; AEAD solves both at once.

## Common reasoning errors

 Treating a hash as a MAC is the most damaging error. A bare SHA-256 digest detects accidental changes but can be recomputed by an attacker after modification. It provides a weak form of integrity against accidents and no authentication at all. [[Keyed-Hashing-Mistakes]] lists the variants.

Assuming a MAC gives non-repudiation is the second most common. Because the verifier holds the key, they could have produced the tag themselves. A MAC cannot settle a dispute between two parties who both know the secret. Digital signatures can.

Confusing entity authentication with data authentication causes protocol flaws. A device that proves its identity at startup but then sends untagged commands allows an attacker who gains access to the channel to inject arbitrary commands. Every message that matters must be authenticated under a key bound to the authenticated session.

Ignoring what is outside the authenticated string is subtler. If a MAC covers a payload but not the header containing the destination, an attacker can redirect a valid payload. If it covers the body but not the content type, an attacker can change how the body is interpreted. The rule is to authenticate the complete parse tree, not a convenient subset.

Handling verification failures softly defeats both goals. Logging a mismatch and continuing, or returning different errors for a bad tag versus a bad nonce, creates an oracle that an attacker can probe. Verification failure must abort, and external error reporting should be uniform. [[Timing-Safe-Comparison]] explains why even the comparison itself must be constant-time.

## A worked scenario

Suppose a payment service sends an instruction to a bank: "transfer 100 to account 9876". The service and bank share a key $K$.

If the instruction is sent with a plain SHA-256 hash, an attacker can change the amount and recompute the hash. Neither integrity nor authentication survives.

If it is sent with a MAC over the body only, an attacker cannot change the amount, but they can replay the same instruction ten times or change the destination account if that field was not covered. Both goals are partially achieved because the authenticated input was incomplete.

If it is sent with a MAC over the body, a sequence number, a timestamp, the sender and recipient identifiers, and a domain-separation string, then modification, replay across sessions, and redirection are all detected. The bank still cannot prove to a regulator that the payment service, rather than a bank insider with the key, created the instruction. That final requirement needs signatures and audit controls.

This progression illustrates the practical method: start with a MAC for integrity and origin, then add context to make the origin claim meaningful, then add signatures if disputes must be resolvable.

## Relationship to non-repudiation

Non-repudiation is the property that an actor cannot plausibly deny having performed an action, because a third party can verify evidence that only that actor could have produced. A MAC cannot provide it because the verification key is also a signing key. A digital signature can, assuming the private key was protected and the identity binding is sound. [[Non-Repudiation]] in Module 1 and [[MAC-vs-Digital-Signature]] in this module develop the point.

Some protocols attempt to achieve a weak form of non-repudiation with MACs by storing tags in a tamper-evident log whose root is periodically signed. The log provides evidence about when a tag existed, but it still cannot distinguish which key holder created it. The distinction remains.

## Summary

Integrity is about unchanged data; authentication is about origin. They are logically separate but jointly delivered by a MAC because the secret key binds the data to a key holder. That joint guarantee is limited: it identifies a key rather than a person, it says nothing about freshness or secrecy, and it cannot be shown to a third party. Secure design requires authenticating the full context, using nonces for freshness, handling failures strictly, and switching to signatures whenever public verification or non-repudiation is required.

## Formal properties and terminology

Standards bodies define these terms with more precision than everyday usage. Integrity is the property that information has not been modified in an unauthorised manner, including that it has not been accidentally altered. Data origin authentication is the property that the data was originated by a specific entity. Entity authentication is the property that a communicated entity is the one claimed, which usually requires evidence of liveness.

The three are related but not equivalent. A MAC over a stored file gives data-origin authentication at the time the tag was created and integrity thereafter, but it does not authenticate a live entity at verification time. A challenge-response exchange gives entity authentication at that moment, but if the subsequent commands are untagged, it gives no integrity for them.

Non-repudiation adds a fourth property: evidence that a specific entity performed an action, verifiable by a third party. [[Non-Repudiation]] in Module 1 covers the formal treatment. Shared-key mechanisms cannot provide it because the verifier could have produced the evidence itself.

## More examples that separate the goals

A package downloaded over HTTPS with no signature provides integrity against random corruption via TCP checksums and transport-level authentication against an attacker on the network, but the package author is not authenticated. A repository that signs release tags provides data-origin authentication for the tag, but if the repository account is compromised the attacker can sign with a new key. Integrity of the source tree during build requires a separate hash chain.

A log file protected by a MAC under a key held by the logging application detects modification by anyone without the key. An attacker who compromises the application can rewrite both log entries and tags. Moving the key to a separate signing service, or writing entries to append-only storage, separates the goals more effectively.

A database row with a MAC detects changes to the row. It does not prove which administrator changed it, because all applications using the key produce identical tags. Per-application keys and audit logs are needed for attribution.

## When integrity without authentication is enough

There are settings where detecting accidental change is sufficient. A downloaded file with a published SHA-256 hash from the vendor's website detects a corrupted transfer. It does not protect against an attacker who controls both the file and the displayed hash, which is why official distributions sign their checksum files. The same logic applies to backups: a checksum detects bit rot, while a MAC or signature detects tampering.

Understanding which threat is realistic prevents over-engineering. A local manufacturing system with physically controlled media may genuinely only need error detection. An internet-facing service always needs adversarial integrity protection.

## When authentication without full integrity appears

Some protocols authenticate a session at setup and then rely on the transport for per-message integrity. If the transport is TLS with AEAD, the combination is sound because TLS does provide per-record integrity. If the transport is plain TCP, the combination is broken: an attacker who can inject packets after authentication can control the session. This is a common architectural mistake in older industrial and IoT protocols.

Another case is a device that authenticates during provisioning and then accepts commands protected only by a short CRC. The entity authentication was real, but the integrity protection for commands is absent. The correct design carries an AEAD tag on every command, with a sequence number in the associated data.

## Design rules

Treat each goal as a separate requirement to be checked. Ask what data must be unchanged, who must be identified, when the identity must be established, and who must be able to verify. Then choose primitives: a MAC for shared-key integrity and origin, a signature for public verification and non-repudiation, a challenge-response for live peer authentication, and a nonce or counter for freshness.

Bind the goals together by authenticating context. A MAC over a session identifier links data-origin authentication to the authenticated session. Without that link, an attacker can transplant a valid tagged message from another session. [[Hash-Based-Authentication]] shows the use of domain separators and identities in HMAC inputs.

Finally, test the absence of each property. Confirm that a modified message is rejected, that a message from a different key is rejected, that a replayed message is rejected, and that no third party can verify using public data alone. Passing all four tests means the design actually delivers the intended combination of properties.

## Summary of the practical distinction

The shortest useful formulation is that integrity is about the data and authentication is about the source. A MAC happens to deliver both because a secret key is bound to the data. That coincidence is why the two goals are often taught together, but it should not hide the fact that protocols need to reason about freshness, attribution, verifier trust, and dispute resolution separately.

When reviewing a design, ask four questions in order. What exact bytes are covered by the tag? Which key produced it, and who else holds that key? What prevents an old valid tag from being reused? Who needs to verify, and must they be prevented from forging? A clear answer to each question is more valuable than a general claim that the protocol is authenticated and integrity-protected.

## References

- [RFC 2104: HMAC: Keyed-Hashing for Message Authentication](https://www.rfc-editor.org/rfc/rfc2104) — H. Krawczyk, M. Bellare, R. Canetti, IETF, February 1997. Accessed 2026-11-24.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf) — NIST, September 2020, updated 2022. Accessed 2026-11-24.
- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — NIST, August 2015. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — E. Rescorla, IETF, August 2018. Accessed 2026-11-24.
- [Introduction to Modern Cryptography, Chapter 9](https://www.cs.umd.edu/~jkatz/imc.html) — J. Katz, Y. Lindell, CRC Press, 3rd edition, 2020. Accessed 2026-11-24.
