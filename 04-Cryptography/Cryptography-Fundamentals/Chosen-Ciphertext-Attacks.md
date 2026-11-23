---
title: Chosen-Ciphertext Attacks
aliases:
  - CCA
  - CCA2
  - Chosen Ciphertext Attack
tags:
  - cryptography
  - fundamentals
  - attacks
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Chosen-Ciphertext Attacks

> [!info]+ Key idea
>
> A chosen-ciphertext attack is a formal model in which the attacker can submit ciphertexts and learn something about the decryption result. It is the strongest classical attack model and the standard target for encryption used in interactive protocols. Defences require authenticated encryption and uniform error handling, not just secrecy.

## The model stated precisely

In a chosen-ciphertext attack, abbreviated CCA, the attacker has access to a decryption oracle. They can submit a ciphertext $c$ of their choosing and receive some information about $D(k, c)$, typically the plaintext or at least whether decryption succeeded. The key $k$ is not revealed.

The information leaked by the oracle matters. In the strongest version the attacker sees the full plaintext. In a more restricted but still powerful version they learn only a single bit, such as "padding valid" or "padding invalid." Even that single bit can be enough to recover plaintext through repeated adaptive queries; see [[Padding-Oracle-Attacks]].

The model is realistic because implementations often expose such oracles unintentionally. A server that returns a specific error message for a malformed ciphertext, that behaves differently when a MAC check fails, or that reveals timing differences between cases is giving the attacker a decryption oracle; see [[Insecure-Error-Handling]] and [[Timing-Attacks]].

> [!important]+ Chosen ciphertext is active
>
> Unlike the passive models, the attacker influences the system. This is why CCA security is closely tied to integrity: a scheme that rejects all modified ciphertexts gives the attacker no useful information beyond rejection; see [[Passive-and-Active-Attacks]].

## CCA1 and CCA2

Two variants are distinguished by adaptivity.

CCA1, sometimes called a lunchtime attack, lets the attacker query the decryption oracle before receiving the challenge ciphertext. After the challenge is issued, the oracle is removed. This models an attacker who has temporary access to a decryption device.

CCA2, or adaptive chosen-ciphertext attack, lets the attacker continue querying the decryption oracle after receiving the challenge, with the single restriction that they may not submit the exact challenge ciphertext. This is the standard notion and is strictly stronger; see [[Adversary-Models]].

The restriction prevents the trivial win of asking the oracle to decrypt the challenge. Everything else is allowed, including modified versions of it.

The IND-CCA2 game is as follows.

1. The challenger generates a key.
2. The attacker queries encryption and decryption oracles.
3. The attacker submits two equal-length messages $m_0$ and $m_1$.
4. The challenger returns $c^{*} = E(k, m_b)$ for a hidden random bit $b$.
5. The attacker continues querying, but cannot ask for $D(k, c^{*})$.
6. The attacker guesses $b'$ and wins if $b' = b$.

The advantage is defined in the same way as for CPA:

$$\text{Adv}_{\text{CCA}} = \left| \Pr[b' = b] - \frac{1}{2} \right|$$

Here $b$ is the hidden bit and $b'$ the guess. A scheme is IND-CCA2 secure if no efficient attacker has more than negligible advantage; see [[Computational-Security]].

CCA2 security implies CPA security, because an attacker with less access is a special case. The reverse does not hold; see [[Chosen-Plaintext-Attacks]].

```mermaid
flowchart TD
    A["Attacker submits chosen ciphertext"] --> B["Decryption oracle processes it"]
    B --> C{"What information is returned?"}
    C -->|"Full plaintext"| D["Strong oracle"]
    C -->|"Valid or invalid bit"| E["Padding or tag oracle"]
    C -->|"Timing difference"| F["Timing side channel"]
    D --> G["Adaptive queries recover plaintext"]
    E --> G
    F --> G
    G --> H["CCA security requires this to be infeasible"]
```

The diagram shows that the oracle need not reveal the plaintext to be dangerous. A one-bit response repeated many times can reconstruct it. This is why uniform errors and constant-time verification matter; see [[Timing-Safe-Comparison]].

## Classic examples

Bleichenbacher's attack against RSA with PKCS version 1.5 encryption is the canonical CCA example. A server that revealed whether decrypted padding was valid allowed an attacker to submit crafted ciphertexts and gradually narrow down the plaintext. The attack recovered the premaster secret in a TLS session; see [[Bleichenbacher-Attack]] and [[RSA-OAEP]].

Padding-oracle attacks against CBC mode work similarly. By flipping bits in a ciphertext block and observing whether padding is valid, an attacker recovers the plaintext block byte by byte; see [[Padding-Oracle-Vulnerabilities]] and [[CBC]].

Chosen-ciphertext attacks against unauthenticated public-key encryption are especially relevant because anyone can generate ciphertexts using the public key. This makes it easy to produce valid-looking inputs to the oracle; see [[Public-Key-Encryption]].

In symmetric settings the attacker needs a way to get modified ciphertexts decrypted, which a protocol with distinct error messages can provide. This is one reason network protocols must treat decryption failures carefully; see [[Authentication-Failure-Handling]].

## Why authenticated encryption solves the problem

Authenticated encryption appends a tag computed over the ciphertext and associated data. An attacker who modifies a ciphertext produces an invalid tag, and the receiver rejects it. Crucially, the receiver should reveal only that verification failed and nothing about where or why.

This turns the decryption oracle into a constant function that always says "invalid" for attacker-generated ciphertexts. The attacker gains no information from adaptive queries; see [[AEAD]], [[GCM]], and [[Authenticated-Encryption]].

The tag must be verified before any plaintext is used or interpreted. If a system decrypts first, checks padding, then checks the tag, it may still leak information through padding errors; see [[Padding-Oracle-Attacks]]. The correct order is verify tag, then decrypt.

> [!warning]+ A tag alone is not enough if errors are verbose
>
> If the implementation returns different timings or messages for different failure reasons, the tag check itself can become an oracle. Use constant-time comparison and one generic error; see [[Timing-Safe-Comparison]] and [[Insecure-Error-Handling]].

## An educational oracle demonstration

The following code illustrates how a one-bit padding-style oracle can leak information. It uses a deliberately toy construction and must not be used for real encryption. The purpose is to show the mechanism of adaptive queries, not to implement a practical attack.

```python
# EDUCATIONAL ONLY - toy illustration of a decryption oracle leak.
# Objective: show that a one-bit validity response leaks information.
# Dependencies: Python 3.11 standard library only.

SECRET = b"LAB"  # toy secret, not real data
MASK = bytes([0x20, 0x20, 0x20])  # toy reversible mask


def encrypt_toy(secret: bytes) -> bytes:
    return bytes(a ^ b for a, b in zip(secret, MASK))


def oracle_returns_first_byte(ciphertext: bytes, guess: int) -> bool:
    """Toy oracle: is the first decrypted byte equal to the guess?"""
    plaintext = bytes(a ^ b for a, b in zip(ciphertext, MASK))
    return plaintext[0] == guess


if __name__ == "__main__":
    captured = encrypt_toy(SECRET)
    recovered = []
    for guess in range(32, 127):
        if oracle_returns_first_byte(captured, guess):
            recovered.append(guess)
    print("leaked first byte:", bytes(recovered).decode("ascii"))
```

Installation is unnecessary. The function simulates a receiver that answers a yes-or-no question about decrypted data. An attacker who can ask many such questions recovers one byte. Real padding-oracle attacks use a more subtle construction, but the principle of adaptive one-bit queries is the same; see [[Padding-Oracle-Attacks]].

Common errors include thinking the attacker must see the full plaintext, and forgetting that the oracle may be hidden in timing rather than messages. Production limitation: this toy uses no real cryptography. A real defence is an AEAD scheme with uniform failures; see [[AEAD]].

## Defences against chosen-ciphertext attacks

The following controls are effective.

Use authenticated encryption so that modified ciphertexts are rejected; see [[AEAD]].

Verify before decrypting or using data, so that parsing errors cannot leak; see [[Padding-Oracle-Attacks]].

Return uniform errors and avoid revealing which check failed; see [[Insecure-Error-Handling]].

Use constant-time comparisons for tags and MACs; see [[Timing-Safe-Comparison]].

Use schemes with CCA security proofs, such as RSA-OAEP for public-key encryption; see [[RSA-OAEP]].

Limit the number of failed decryption attempts where possible, to slow oracle use.

Bind ciphertexts to contexts with associated data so that a value from one session cannot be used in another; see [[AEAD]].

> [!tip]+ Evaluating a scheme
>
> Ask what happens when the attacker sends a random ciphertext, a truncated ciphertext, a ciphertext with a flipped bit, and a valid ciphertext from another session. If the responses differ in a way that reveals information, the system has an oracle.

## CCA security and standards

Modern standards require authenticated encryption for new designs. AES-GCM, ChaCha20-Poly1305 and AES-CCM are CCA-secure when nonces are unique; see [[GCM]], [[ChaCha20-Poly1305-Implementation]], and [[CCM]]. RSA-OAEP is the CCA-secure replacement for older RSA padding; see [[RSA-OAEP]] and [[Introduction-to-RSA]].

TLS 1.3 uses AEAD for all record protection and removes older modes that supported oracle attacks; see [[TLS-1.3]] and [[Common-TLS-Attacks]]. These changes reflect hard-won experience with chosen-ciphertext vulnerabilities in earlier protocols.

## Relationship to non-malleability

CCA security is closely related to non-malleability. A malleable scheme lets an attacker transform a ciphertext into another whose plaintext is meaningfully related to the original, without knowing the plaintext; see [[Integrity]].

In a CCA game, a malleable scheme is vulnerable: the attacker can modify the challenge ciphertext, submit the modification to the decryption oracle, and infer information about the original plaintext from the answer. The only restriction is that the exact challenge cannot be queried, which a modification easily avoids.

The relationship is not identical in every setting, but in practice IND-CCA2 security is the standard way to obtain non-malleability for encryption; see [[Chosen-Plaintext-Attacks]] for the weaker CPA notion. This is why protocols use AEAD rather than raw encryption; see [[AEAD]].

## CCA security in public-key encryption

Public-key encryption makes chosen-ciphertext attacks easy to mount, because anyone can construct ciphertexts using the public key. A server that decrypts submitted values and reveals any detail about the result effectively operates a decryption oracle for the whole world.

RSA with PKCS version 1.5 encryption was vulnerable for exactly this reason. Bleichenbacher's attack used millions of oracle queries to recover a session key; see [[Bleichenbacher-Attack]]. The replacement, RSA-OAEP, was designed with a proof in the random oracle model and strict rules about error handling; see [[RSA-OAEP]] and [[RSA-Padding]].

Key-encapsulation mechanisms used in post-quantum schemes are also analysed in the CCA model. A KEM that is only CPA secure may be vulnerable when a decapsulation failure reveals information; see [[ML-KEM]] and [[Key-Encapsulation]].

## Practical design rules

Several rules follow directly from the CCA model.

Never expose a general-purpose decryption service that returns plaintext or detailed errors to untrusted parties; see [[Insecure-Error-Handling]].

Authenticate before parsing. Verify the AEAD tag first, then interpret the plaintext; see [[Authentication-Failure-Handling]].

Use constant-time comparison for tags and MACs; see [[Timing-Safe-Comparison]].

Return a single generic failure for all verification errors. Do not distinguish bad tag, bad padding and bad length; see [[Padding-Oracle-Attacks]].

Bind ciphertexts to context using associated data, so a valid ciphertext from one session cannot be used in another; see [[AEAD]].

Limit the amount of data encrypted under one key and rotate keys; see [[Keys-and-Keyspaces]].

Use maintained libraries rather than implementing padding and verification logic by hand; see [[Cryptographic-Standards-and-Recommendations]].

> [!important]+ CCA security is a property of the whole interface
>
> A CCA-secure algorithm can be deployed in a CCA-insecure way. Review error messages, timing and failure behaviour as part of the cryptographic design; see [[Side-Channel-Attacks]].

## Limits of the model

CCA proofs do not cover physical attacks. A device that leaks timing or power information gives the attacker a different kind of oracle; see [[Timing-Attacks]] and [[Power-Analysis]].

CCA proofs assume honest key generation and proper randomness. A predictable nonce can break AEAD completely; see [[Weak-Random-Number-Generation]] and [[Nonce-Reuse-Symmetric]].

CCA proofs assume the scheme is used as specified. Reusing a key across protocols or contexts enables cross-protocol attacks; see [[Cross-Protocol-Attacks]].

CCA security does not provide non-repudiation or protect against endpoint compromise; see [[Non-Repudiation]].

## CCA security in standardised designs

Modern standards require CCA-resistant constructions for interactive use. Authenticated encryption modes such as GCM and ChaCha20-Poly1305 reject modified ciphertexts before releasing plaintext; see [[GCM]], [[ChaCha20]], and [[AEAD]]. Key-encapsulation mechanisms are specified with decapsulation failure behaviour in mind, because a failure that reveals why it occurred can become an oracle; see [[ML-KEM]] and [[Key-Encapsulation]].

Public-key encryption schemes intended for new systems are required to resist adaptive chosen-ciphertext attacks; see [[RSA-OAEP]] and [[Public-Key-Encryption]]. Older schemes such as PKCS version 1.5 encryption are deprecated specifically because they failed this model; see [[Bleichenbacher-Attack]] and [[Cryptographic-Standards-and-Recommendations]].

Protocols reinforce these properties by authenticating the full transcript and using uniform error messages; see [[TLS-1.3]], [[Finished-Messages]], and [[Authentication-Failure-Handling]]. The combination of a CCA-secure scheme and careful protocol design is what makes modern encrypted connections resistant to manipulation.

## Chosen ciphertext and protocol failures

Chosen-ciphertext attacks are often protocol failures rather than weaknesses in the underlying cipher. A CCA-secure algorithm used with verbose error messages can become an oracle; see [[Insecure-Error-Handling]]. A decryption endpoint that returns plaintext to unauthenticated callers gives the attacker exactly the capability the model describes; see [[Authentication]].

Historical TLS versions illustrate the pattern. RSA with PKCS version 1.5 encryption was CCA-insecure, and server behaviour revealed enough information to mount Bleichenbacher's attack. The fix required both a new padding scheme and careful error handling; see [[Bleichenbacher-Attack]] and [[RSA-OAEP]].

Modern protocols avoid these problems by authenticating before decrypting and by making all failures look identical to the requester; see [[AEAD]] and [[Authentication-Failure-Handling]]. The lesson generalises: a security proof covers the algorithm, but the deployed interface determines which oracle the attacker actually has; see [[Adversary-Models]] and [[Protocol-Design-Principles]].

## Testing for oracle behaviour

A practical way to expose chosen-ciphertext weaknesses is to test an implementation as an attacker would. Submit random ciphertexts, truncated ciphertexts, ciphertexts with single-bit changes, and valid ciphertexts from another session. Record whether the responses differ in content, timing or status code; see [[Insecure-Error-Handling]] and [[Timing-Attacks]].

If any difference depends on the submitted value, the implementation has an oracle, even if the underlying scheme is CCA-secure on paper. The fix is to verify authentication first, return one generic error, and keep timing constant; see [[Authentication-Failure-Handling]] and [[Timing-Safe-Comparison]]. Negative tests of this kind belong in every test suite for decryption code; see [[Cryptographic-Algorithms]].

The model is therefore a bridge between abstract security and concrete implementation quality. A scheme with a strong CCA proof can still be deployed insecurely; a scheme without one should not be used where decryption is observable. See [[Adversary-Models]] and [[Threat-Models]] for the broader framing.

## Summary

A chosen-ciphertext attack gives the attacker a decryption oracle, often returning only a single bit of information. Adaptive variants allow queries after seeing the challenge and are the standard threat model for interactive encryption. Classic examples include Bleichenbacher's attack and padding-oracle attacks. Defences rely on authenticated encryption, verification before use, uniform errors and constant-time comparison.

This completes the four classical attack models. The next notes turn to randomness, which is the foundation that keys and nonces depend on, beginning with [[Randomness-and-Entropy]].

## References

- [Introduction to Modern Cryptography](https://web.cs.ucdavis.edu/~rogaway/classes/227/spring05/book/main.pdf) — Bellare and Rogaway, lecture-note draft, 2005. Accessed 2026-11-24.
- [RFC 8017: PKCS #1: RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — Internet Engineering Task Force, 2016. Accessed 2026-11-24.
- [NIST SP 800-38D: Galois/Counter Mode](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38d.pdf) — National Institute of Standards and Technology, 2007. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — Internet Engineering Task Force, 2008. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — Internet Engineering Task Force, 2018. Accessed 2026-11-24.
- [Handbook of Applied Cryptography, Chapter 1](https://cacr.uwaterloo.ca/hac/about/chap1.pdf) — Menezes, van Oorschot and Vanstone, CRC Press, 1996. Accessed 2026-11-24.
