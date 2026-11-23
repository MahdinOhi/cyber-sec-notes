---
title: Keyed Hashing Mistakes
aliases:
  - Keyed Hash Pitfalls
  - HMAC Mistakes
tags:
  - cryptography
  - hashing
  - mac
  - implementation
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Keyed Hashing Mistakes

> [!info]+ Key idea
>
> Most failures in keyed hashing come from using a raw hash as a MAC, building a custom keyed construction, comparing tags unsafely, or reusing keys and nonces across contexts. The standard primitives are sound; the mistakes happen at the boundaries around them.

This note is a catalogue of the errors that appear repeatedly in real code and protocol designs. It is organised around the primitive itself, the key, the message, the verification step, and the surrounding protocol. Each entry explains the mechanism of failure and the concrete fix. The goal is to make the reader recognise these patterns during review rather than after deployment.

Related material: [[Keyed-Hashing]] explains the safe and unsafe constructions, [[HMAC]] gives the correct formula, [[Timing-Safe-Comparison]] covers verification, and [[Password-Hashing]] explains why password handling is a different problem.

## Mistake 1: using a plain hash as a MAC

The most common error is computing $H(K\parallel m)$ or $H(m\parallel K)$ and calling it an authentication tag. For the prefix form, the key is not actually hidden from the computation: a Merkle-Damgård hash exposes its internal state, so an observer can extend the message and compute a valid tag for the extended message without knowing $K$. For the suffix form, the attacker cannot recompute the digest directly, which is why developers are tempted to use it. The real problems are:

- $H(K\parallel m)$ is vulnerable to length extension for Merkle-Damgård hashes. An observer who knows the tag can append data and compute the new tag without knowing $K$.
- $H(m\parallel K)$ lacks a security proof and is vulnerable to offline collision-based attacks for weak hashes. It also exposes the internal state after the secret suffix in some settings.
- Both constructions mix the key with data in a single hash pass, offering no protection if the hash's compression function has structural weaknesses.

Fix: use HMAC with a standard hash, or CMAC/GMAC/Poly1305 as appropriate. [[HMAC]] explains why the nested construction solves the problem.

## Mistake 2: implementing HMAC by hand incorrectly

Some developers write the inner and outer hashes manually. Typical defects include using the wrong pad bytes, failing to hash keys longer than the block size, not padding a short key to the full block length, using a different hash for the inner and outer passes, or reusing a mutable hash object across messages.

Fix: call `hmac.new(key, msg, hashlib.sha256)` from the standard library. It handles key normalisation and both hash passes. Validate the implementation once against the official RFC 4231 vectors, then never touch it again.

## Mistake 3: comparing tags with `==`

Normal equality on byte strings exits at the first differing byte. The resulting timing difference can reveal the tag one byte at a time. This is described in detail in [[Timing-Safe-Comparison]].

Fix: use `hmac.compare_digest(received, expected)` and present a single generic failure message.

## Mistake 4: truncating tags too far

A 32-byte HMAC tag gives about $2^{256}$ forgery resistance. Truncating to 4 bytes gives $2^{32}$, which is reachable by a determined attacker with modest hardware. Short tags are sometimes chosen to save bandwidth in constrained protocols, but the security loss is direct and severe.

Fix: keep at least 16 bytes (128 bits) for new systems. If a protocol mandates truncation, document the exact forgery probability and bound the number of verification attempts through rate limiting.

## Mistake 5: reusing a MAC key across protocols

A key used for HMAC in one protocol should not be used in another. Suppose the same key protects API requests and session cookies. An attacker who can obtain a valid tag for a chosen string in the first context may be able to present that string and tag in the second context, where it verifies. Cross-protocol attacks of this kind have broken real systems.

Fix: derive separate subkeys from a master secret with domain-separation labels, for example using HKDF with distinct `info` strings; see [[HKDF]]. Include a domain separator in the authenticated input as well.

## Mistake 6: reusing a nonce with a nonce-based MAC

[[GMAC]] and [[Poly1305]] are nonce-sensitive. Reusing a nonce under the same key cancels the masking term and lets an attacker recover the authentication key, after which they can forge arbitrary tags. In GCM this also destroys confidentiality. In Poly1305 the one-time key is reused and the multiplier $r$ can be solved algebraically.

Fix: generate a fresh 96-bit nonce from a cryptographically secure generator for every message, or use a strictly managed counter. Never derive the nonce from the message, and never let a retry reuse the original nonce with different plaintext. [[Nonce-Reuse-Symmetric]] covers the general problem.

## Mistake 7: authenticating the wrong bytes

A MAC protects exactly the string passed to it. If the protocol authenticates the body but not the address fields, an attacker can redirect it. If it authenticates the ciphertext but not the IV or nonce, an attacker can change the decryption result. If it authenticates a parsed representation rather than the raw bytes received, differences in parsing can be exploited.

Fix: build a canonical authenticated input that includes every security-relevant field with explicit lengths: protocol version, sender, recipient, sequence number, timestamps, content type, nonce, and payload. Concatenation without lengths is ambiguous; use fixed-width encodings or length prefixes.

## Mistake 8: verifying after decryption

Encrypting with CBC and then appending an HMAC can be secure, but only if the MAC is checked before the plaintext is used and if the MAC covers the IV and ciphertext. Many implementations decrypt first, parse the padding, and verify later. Differences in error messages or behaviour then create a padding oracle, allowing an attacker to recover plaintext without the key.

Fix: use AEAD such as AES-GCM or ChaCha20-Poly1305, which verifies before releasing plaintext. If composing manually is unavoidable, follow the encrypt-then-MAC pattern strictly and test negative cases. [[AEAD]] and [[Padding-Oracle-Vulnerabilities]] explain the reasoning.

## Mistake 9: treating a MAC as a password hash

HMAC and CMAC are fast by design. An attacker who steals a database of password values protected by HMAC-SHA-256 can test billions of guesses per second on GPUs. Salting alone does not fix this; the function must be deliberately slow and preferably memory-hard.

Fix: use Argon2id, scrypt, bcrypt, or PBKDF2 with appropriate work factors; see [[Password-Hashing]] and [[Work-Factors]].

## Mistake 10: using a hash as a KDF for high-entropy secrets incorrectly

Deriving multiple keys by computing $H(secret\parallel\text{label})$ for different labels may seem acceptable, but it lacks the extract stage that makes HKDF robust when the input secret has uneven entropy distribution. It also makes domain separation easy to get wrong.

Fix: use HKDF from RFC 5869, which separates extraction from expansion and takes an explicit `info` parameter for context; see [[HKDF]].

## Mistake 11: using weak hash functions

HMAC-MD5 is not known to be trivially forgeable, and HMAC-SHA1 remains surprisingly resilient, but using broken hashes in new systems is unnecessary risk. Collision attacks on MD5 and SHA-1 are practical, and the deprecation of these hashes is widely recognised.

Fix: use HMAC-SHA-256, HMAC-SHA-384, HMAC-SHA-512, or HMAC-SHA-3. [[MD5]] and [[SHA-1]] explain the attacks.

## Mistake 12: key material of poor quality

A 256-bit HMAC key provides 256-bit security only if it has 256 bits of entropy. Keys built from a password, a timestamp, or Python's `random` module are far weaker. A key drawn from a small search space can be brute-forced offline from a single observed tag.

Fix: generate keys with `secrets.token_bytes(32)`, `os.urandom(32)`, or a hardware security module, or derive them from a strong secret using a KDF. Never use `random` for security values; see [[Secure-Random-Number-Generation]].

## Mistake 13: logging or echoing secrets and tags

Logging a MAC key is catastrophic. Logging valid tags is also risky: an attacker with log access may replay them, and in some protocols observed tags accelerate attacks. Debug endpoints that return the expected tag for a chosen message are effectively signing oracles.

Fix: log key identifiers rather than keys, redact tags in public logs, and never expose a tag-generation endpoint without authentication and rate limiting.

## Mistake 14: ignoring replay

A MAC proves that a message was produced by a key holder at some point, not that it is new. A captured valid message can be resent. Systems that rely on MACs without sequence numbers or timestamps are vulnerable to replay.

Fix: include a monotonically increasing sequence number or a fresh nonce inside the authenticated input, track received values, and reject duplicates. [[Message-Integrity]] and [[Hash-Based-Authentication]] discuss the protocol-level view.

## Mistake 15: accepting attacker-controlled algorithm identifiers

Formats such as JSON Web Tokens include an algorithm name in the token. If the verifier trusts that field, an attacker can select a different algorithm, such as an unsecured mode or a MAC with a key the attacker controls. Algorithm confusion has caused real vulnerabilities.

Fix: pin the expected algorithm and key type in the verifier configuration, and reject any token whose header does not match.

## Quick reference

| Mistake | Consequence | Fix |
|---|---|---|
| Plain hash as MAC | Forgery, length extension | HMAC or standard MAC |
| `==` on tags | Byte-by-byte recovery | `hmac.compare_digest` |
| Short tags | Practical forgery | At least 128 bits |
| Key reuse across protocols | Cross-protocol forgery | HKDF with domain separation |
| Nonce reuse in GMAC or Poly1305 | Authentication key recovery | Fresh nonce per message |
| Wrong authenticated input | Redirection, replay | Authenticate full context with lengths |
| Verify after decrypt | Padding oracle | AEAD |
| HMAC as password hash | Fast offline guessing | Argon2id, scrypt, PBKDF2 |
| Weak randomness | Key brute force | `secrets` or `os.urandom` |

## Summary

The standard MAC primitives are robust; the surrounding engineering is where failures occur. Never replace HMAC with a hand-built keyed hash, never compare tags with `==`, never reuse MAC keys across protocols or nonces within a nonce-based MAC, and always authenticate the complete context including lengths and freshness values. Use AEAD rather than composing encryption and authentication, use a real password KDF for passwords, and pin algorithm identifiers on the verifier side.

## More mistakes seen in the wild

Using a MAC key as an encryption key is a variant of the key-reuse problem. HMAC-SHA-256 and AES-256 keys are both 32 random-looking bytes, which makes accidental sharing easy. A key used in both roles may be exposed through one algorithm's output or may enable a cross-protocol attack. Derive separate keys with HKDF and labelled `info` strings.

Authenticating the hash of a message instead of the message itself can be safe only if the hash is collision resistant and the verifier recomputes the same hash from the exact received bytes. Signing a hash is standard practice for signatures. For MACs it is usually unnecessary and introduces a place where the representation can be manipulated. Authenticate the bytes you actually send.

Accepting multiple tag lengths from the same protocol confuses the comparison logic. A verifier that compares only the supplied length lets an attacker submit a short tag and succeed with probability $2^{-8\ell}$. Fix the tag length in the specification and reject anything else before comparison.

Generating a nonce with Python's `random` module defeats nonce-based MACs. The generator is not cryptographically secure and its state can be predicted from outputs. Use `secrets.token_bytes(12)` or `os.urandom(12)`. [[Secure-Random-Number-Generation]] explains why.

Catching verification exceptions and continuing is a protocol-level failure. If `InvalidTag` from an AEAD is treated as a recoverable network error and the ciphertext is passed to a parser anyway, the authentication is decorative. Treat every verification failure as fatal for that message.

## A review checklist

When reading code that uses keyed hashing, ask the following questions in order.

1. Is the primitive standard, and is it called through a maintained library?
2. Is the key at least 128 bits, generated securely, and used only for this purpose?
3. Is there a fresh nonce where the construction requires one?
4. Does the authenticated input include all security-relevant context and explicit lengths?
5. Is the tag at least 128 bits and fixed in length?
6. Is verification constant-time and fatal on failure?
7. Are error messages uniform across failure causes?
8. Is replay prevented by nonces, sequence numbers, or timestamps inside the authenticated input?
9. Are keys and tags kept out of logs?
10. Is there a plan for key rotation and algorithm migration?

A failure at any step is a real issue. The primitive may be mathematically perfect while the system remains trivially exploitable.

## Why standards keep winning

Every mistake in this note has been made in a real product at some point. The reason standards exist is to encapsulate the accumulated lessons: HMAC's nested structure encodes the answer to length extension, GCM's length block encodes the answer to field ambiguity, Argon2's parameter set encodes the answer to hardware acceleration, and `compare_digest` encodes the answer to timing leaks. Using the standard is not a lack of creativity; it is the application of decades of cryptanalysis. [[Cryptographic-Standards-and-Recommendations]] in Module 1 explains how standards are developed and why following them matters.

## Where mistakes usually originate

These errors rarely come from misunderstanding the mathematics. They come from treating a keyed hash as an ordinary hash with an extra argument, from copying code that was written for a different protocol, and from optimising away checks that seemed redundant. A review culture that asks about key lifetime, nonce uniqueness, authenticated context, and failure handling catches more issues than a review that checks only the algorithm name.

## A short case study

Consider an API that signs requests with HMAC-SHA-256. The developer computes the tag over the request path and body but forgets the HTTP method and the timestamp. An attacker who observes a signed GET request can replay it as a POST request to the same path, because the tag does not cover the method. Without a timestamp, the request can also be replayed indefinitely. The HMAC implementation is correct; the protocol is not.

The fix is to define a canonical string that includes method, path, sorted parameters, relevant headers, body hash, and a timestamp, and to reject requests outside a narrow time window with a seen-nonce cache. This pattern appears in many cloud API signing schemes and illustrates the rule that a MAC protects exactly the bytes it covers.

## Where to look first in a review

Start with the key: where does it come from, how many bits does it have, and is it used anywhere else? Then look at the message: what is included in the authenticated input, and are lengths and context unambiguous? Then the nonce, if the construction needs one. Then the comparison and failure path. This order finds the highest-impact issues first.

## References

- [RFC 2104: HMAC: Keyed-Hashing for Message Authentication](https://www.rfc-editor.org/rfc/rfc2104) — H. Krawczyk, M. Bellare, R. Canetti, IETF, February 1997. Accessed 2026-11-24.
- [RFC 5869: HKDF](https://www.rfc-editor.org/rfc/rfc5869) — H. Krawczyk, P. Eronen, IETF, May 2010. Accessed 2026-11-24.
- [NIST SP 800-38D: GCM and GMAC](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38d.pdf) — NIST, November 2007. Accessed 2026-11-24.
- [RFC 8439: ChaCha20 and Poly1305 for IETF Protocols](https://www.rfc-editor.org/rfc/rfc8439) — Y. Nir, A. Langley, IETF, June 2018. Accessed 2026-11-24.
- [Python `hmac` module documentation](https://docs.python.org/3/library/hmac.html) — Python Software Foundation, current. Accessed 2026-11-24.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-24.
