---
title: Small Exponent Attacks on RSA
aliases:
  - Low exponent RSA attack
  - RSA small e attack
tags:
  - cryptography
  - attacks
  - RSA
  - mathematics
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Small Exponent Attacks on RSA

> [!info]+ Key idea
>
> Small exponent attacks exploit RSA parameters chosen to make encryption fast. A very small public exponent such as e equal to 3, or a very small private exponent d, can turn otherwise secure RSA into something breakable with algebra, lattice reduction, or continued fractions. The modulus is not factored by brute force; the structure of the exponent leaks the message or the key.

> [!note]+ Attack class
>
> This is a mathematical and parameter-choice attack. It does not break RSA in general. With correct padding and a normal exponent such as 65537, these attacks do not apply.

## Definition and overview

RSA allows the public exponent e to be chosen freely as long as it is coprime to the totient. Small values make encryption faster, which motivated early use of e equal to 3. The private exponent d is determined by e and the modulus. Small exponent attacks cover several distinct weaknesses:

- Low public exponent with unpadded or stereotyped messages, where the message raised to e never wraps around the modulus and can be recovered by taking an ordinary root.
- Håstad's broadcast attack, where the same message is sent to several recipients with a small e and different moduli.
- Coppersmith's method, which recovers a message when only part of it is unknown and the unknown part is small relative to the modulus.
- Wiener's attack and its improvement by Boneh and Durfee, which recover the private key when d is unusually small.

All of these are properties of RSA parameter selection and message structure, not of the padding standard when used correctly. The foundational RSA notes are [[RSA-Encryption]], [[RSA-Padding]], and [[RSA-Security]].

## History

RSA originally suggested using e equal to 3 for efficiency, and this choice led to a sequence of attacks in the 1980s and 1990s. Håstad's broadcast attack, published in 1985, showed that sending the same unpadded message to three recipients with e equal to 3 lets an attacker recover it by combining ciphertexts with the Chinese Remainder Theorem.

In 1996, Coppersmith developed methods for finding small roots of polynomials modulo a composite, which gave powerful attacks on stereotyped messages and low-exponent RSA. Wiener's 1990 attack showed that choosing a small private exponent for speed is also dangerous, with a bound later improved by Boneh and Durfee in 2000.

The practical response was to standardize safe choices. Modern RSA uses e equal to 65537, which is large enough to avoid these attacks while being efficient, and always applies padding such as OAEP for encryption or PSS for signatures, described in [[RSA-OAEP]] and [[RSA-PSS]].

## Target and affected systems

The target is RSA parameter and message choices:

- Systems using e equal to 3 with raw or poorly padded RSA encryption.
- Protocols that encrypt the same message to multiple recipients with a small exponent.
- Applications with stereotyped message formats where most of the plaintext is predictable.
- Key generators that choose a small private exponent d to speed up decryption or signing.
- Implementations that reuse a small exponent with related messages.

Systems using e equal to 65537, proper OAEP or PSS padding, and a randomly chosen d of full size are not affected.

## Conditions required for the attack

The conditions differ by attack:

- Direct root attack: e is small and the message m satisfies m to the power e less than n, so no modular reduction occurs. This requires an unpadded or very short message.
- Broadcast attack: the same message is sent to at least e recipients with coprime moduli and a small e.
- Coppersmith stereotyped attack: the message has a known structure with a small unknown part, and e is small.
- Wiener or Boneh-Durfee: the private exponent d is below a threshold relative to n, roughly n to the one-quarter for Wiener and n to the 0.292 for Boneh-Durfee.

If any of these structural conditions is absent, the corresponding attack fails.

## Attacker capabilities and prerequisites

The attacker needs only public information: the ciphertexts, the public exponents, and the public moduli. For the broadcast attack it must collect enough ciphertexts of the same message under different moduli. For the stereotyped attack it must know the structure of the message. For the small-d attacks it only needs the public key.

The computations involve the Chinese Remainder Theorem, integer root finding, lattice reduction, and continued fractions. These are moderate computations, not large cryptanalytic projects. Coppersmith's method uses the LLL lattice reduction algorithm, which is efficient in practice.

## Technical and mathematical foundation

RSA encryption computes the ciphertext as

\[
c = m^e \bmod n
\]

The danger with small e comes from the modular reduction. If the message is short enough that m to the power e is still less than n, then the modulo operation does nothing and the attacker computes an ordinary e-th root of c to recover m. This is why raw RSA with e equal to 3 and a short message is completely insecure.

Håstad's broadcast attack removes the single-recipient restriction. If the same message m is encrypted with e equal to 3 under three pairwise coprime moduli n1, n2, n3, the attacker forms the value m to the power 3 modulo the product n1 times n2 times n3 using the Chinese Remainder Theorem. Because m to the power 3 is smaller than the product of the three moduli, the result is exact and the attacker takes the integer cube root. Generalizing, the attack needs e ciphertexts under coprime moduli.

Coppersmith's method handles stereotyped messages. If the message has the form of a known prefix plus an unknown part x, and x is small enough, the attacker solves a polynomial equation modulo n to find x. For exponent e, the unknown part must be below roughly n raised to one over e. A common example is encrypting a message where most bytes are fixed and only a short identifier varies.

Wiener's attack targets a small private exponent. It uses the continued fraction expansion of e over n to find the fraction k over d that approximates it, exploiting the relation between e, d, and phi of n. It works when d is less than roughly one third of n to the one-quarter. Boneh and Durfee improved the bound to approximately n to the 0.292 using lattice methods.

A small educational note: with e equal to 3 and a message m equal to 5, c equals 125. If n is larger than 125, an ordinary cube root of 125 gives 5 immediately. With proper padding, m is a large random-looking number close to n, so m cubed is far larger than n and reduction destroys the direct-root property.

## Attack mechanism

The mechanism is to convert the small exponent into an equation with a small solution that can be solved without factoring n.

```mermaid
flowchart TD
    A["Small exponent or small d detected"] --> B{"Which structure?"}
    B -->|"one short message"| C["Take ordinary e-th root of c"]
    B -->|"same message to e recipients"| D["CRT combine then integer root"]
    B -->|"known message prefix"| E["Coppersmith finds small unknown part"]
    B -->|"small private exponent"| F["Continued fractions or lattices recover d"]
    C --> G["Message recovered"]
    D --> G
    E --> G
    F --> H["Private key recovered"]
```

Each branch is a different way of exploiting the same root cause: the exponent is small enough that the algebraic structure escapes the protection of the modulus.

## Step-by-step conceptual demonstration

Håstad broadcast with toy values, all educational and insecure:

1. Choose three pairwise coprime moduli, for example n1 equal to 77, n2 equal to 91, and n3 equal to 143. These are too small but show the algebra.
2. Let the message m equal 6 and the exponent e equal 3. Then m to the power 3 equals 216.
3. The three ciphertexts are 216 modulo 77, which is 62; 216 modulo 91, which is 34; and 216 modulo 143, which is 73.
4. The attacker solves the system of congruences c1 modulo n1, c2 modulo n2, c3 modulo n3 using the Chinese Remainder Theorem, obtaining a value modulo 77 times 91 times 143.
5. Because the product of the moduli is far larger than 216, the recovered value is exactly 216.
6. The attacker takes the integer cube root of 216 and obtains 6, the original message.

For a local lab, use Python with the `sympy` library to do the CRT step and integer root. Generate three toy moduli that are pairwise coprime and a message small enough that its cube is below their product. Compare with a properly padded message where the same attack fails because the padded value is large.

For small private exponent, a local lab can generate a deliberately tiny d and apply a continued-fraction routine to e over n to recover it, showing Wiener's idea with small numbers. Note clearly that the threshold and behavior change with real sizes.

## Impact

- Recovery of plaintext without the private key, which breaks confidentiality for affected messages.
- Recovery of the private key through small-d attacks, which breaks all signatures and decryptions under that key.
- Amplification across recipients in the broadcast setting, where one weak pattern compromises many messages.
- Loss of non-repudiation if a recovered private key is used to forge signatures.

The impact is confined to keys or messages that exhibit the weakness; properly generated RSA is unaffected.

## Detection

- Check that public exponents are 65537 unless there is a documented reason otherwise.
- Detect repeated identical messages sent to many recipients by comparing ciphertext patterns where padding is absent.
- Audit key generation to ensure d is chosen randomly and is not trimmed for speed.
- Review message formats for stereotyped structures where a small unknown portion is encrypted with a small exponent.
- Use static analysis or code review to find raw RSA encryption without OAEP.

## Prevention

- Use e equal to 65537 as the standard public exponent.
- Always use OAEP for RSA encryption and PSS for RSA signatures, never raw RSA.
- Ensure the padded message is full-length so that m to the power e always exceeds n.
- Generate d randomly from e and the primes; never choose a small d to improve performance.
- Avoid sending the same message to multiple recipients with a small public exponent.
- Use established libraries and standard key-generation routines.

## Mitigation and incident response

- Replace any key with a small private exponent and reissue certificates that depend on it.
- Migrate any system using e equal to 3 to e equal to 65537 and enforce OAEP or PSS.
- Treat all messages encrypted under the affected parameters as potentially exposed.
- Review protocols that broadcast a common message to many recipients and add proper padding.
- Add key-generation tests that assert d is large enough and that the exponent has the expected value.
- Rotate impacted signing keys and verify past signatures for signs of forgery.

## Current relevance and practicality

These attacks are not practical against modern RSA configured with e equal to 65537, OAEP or PSS padding, and full-size private exponents. They remain relevant for legacy systems, educational implementations, and unusual protocols that use raw RSA for performance. They are also a standard part of cryptography education because they show how subtle parameter choices can collapse a hard problem into simple algebra.

The attacks are mathematical, not implementation bugs, but they are usually enabled by implementation decisions such as choosing e equal to 3 or skipping padding. Related mathematical attacks on RSA are covered in [[RSA-Factorization-Attacks]] and [[Common-Modulus-Attacks]].

## Related attacks

- [[RSA-Factorization-Attacks]] targets the modulus rather than the exponent.
- [[Common-Modulus-Attacks]] exploits reused moduli across different exponents.
- [[Bleichenbacher-Attack]] exploits padding validation rather than parameter size.
- [[Related-Key-Attacks]] is a broader category of parameter-relationship weaknesses.

## References

- Håstad, J. "On Using RSA with Low Exponent in a Public Key Network." CRYPTO '85, 1985. https://doi.org/10.1007/3-540-39799-X_29. Accessed 2026-11-24.
- Coppersmith, D. "Small Solutions to Polynomial Equations, and Low Exponent RSA Vulnerabilities." Journal of Cryptology, 1997. https://doi.org/10.1007/s001460050015. Accessed 2026-11-24.
- Wiener, M. J. "Cryptanalysis of Short RSA Secret Exponents." IEEE Transactions on Information Theory, 1990. https://doi.org/10.1109/18.54902. Accessed 2026-11-24.
- Boneh, D. and Durfee, G. "Cryptanalysis of RSA with Private Key d Less than N to the 0.292." IEEE Transactions on Information Theory, 2000. https://doi.org/10.1109/18.870646. Accessed 2026-11-24.
- Moriarty, K. and Kaliski, B. "RFC 8017: PKCS #1: RSA Cryptography Specifications Version 2.2." IETF, 2016. https://www.rfc-editor.org/rfc/rfc8017. Accessed 2026-11-24.
