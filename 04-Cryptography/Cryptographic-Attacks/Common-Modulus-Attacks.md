---
title: Common Modulus Attacks on RSA
aliases:
  - Common modulus attack
  - Shared modulus RSA attack
tags:
  - cryptography
  - attacks
  - RSA
  - key-management
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Common Modulus Attacks on RSA

> [!info]+ Key idea
>
> A common modulus attack exploits reusing the same RSA modulus n with two different public exponents. If the exponents are coprime, an attacker who sees two ciphertexts of the same message can combine them algebraically to recover the plaintext without factoring n or knowing either private key.

> [!note]+ Attack class
>
> This is a mathematical attack enabled by a key-management error. The RSA mathematics is correct; the mistake is sharing a modulus between different key pairs. A related GCD attack recovers factors when two moduli share one prime.

## Definition and overview

In a common modulus attack, a system generates one modulus n but issues two or more public exponents e1 and e2 with corresponding private exponents, rather than generating a fresh modulus for each key pair. If the same message m is encrypted under both exponents, an attacker who intercepts both ciphertexts can recover m.

The reason this works is that if e1 and e2 are coprime, there exist integers a and b such that a times e1 plus b times e2 equals 1. Raising the two ciphertexts to the powers a and b and multiplying them gives m to the power 1 modulo n, because the exponents combine to one. The attacker never learns d and never factors n.

A closely related failure is when two different moduli share a prime factor. If n1 and n2 have a common prime p, computing the greatest common divisor of the two moduli reveals p immediately, and the moduli are factored. This is a key-generation error rather than exponent reuse, but it is usually discussed alongside the common modulus attack.

## History

Common modulus reuse was recognized as a danger early in RSA's history. Attempts to save memory or certificate size by sharing a modulus between several users were proposed and then shown insecure. The attack is a standard example in cryptography textbooks because it demonstrates the power of the extended Euclidean algorithm in a cryptanalytic setting.

The GCD variant became prominent in large-scale studies of RSA keys collected from the internet. Researchers found that some devices generated weak keys because of poor random number generation, causing different devices to share a prime factor. This allowed researchers to factor many keys by computing pairwise greatest common divisors, an attack known to be efficient at scale.

These incidents reinforced that key generation quality is as important as algorithm choice. Related topics are [[Weak-Random-Number-Generation]] and [[RSA-Implementation-Mistakes]].

## Target and affected systems

The target is RSA key generation and management:

- Systems that intentionally reuse one modulus with multiple exponents to save storage or certificate space.
- Devices whose random number generator produces repeated primes, causing shared factors across moduli.
- Protocols that derive multiple key pairs from a common modulus for different roles or users.
- Implementations that clone a modulus when generating a replacement key but keep the old one.

Properly generated RSA keys with unique random moduli and standard exponents are not affected.

## Conditions required for the attack

The exponent-reuse attack needs:

- The same modulus n used with two public exponents e1 and e2.
- The exponents must be coprime, meaning their greatest common divisor is 1. If they share a large common factor, the direct attack fails or only recovers part of the message.
- The same message m encrypted under both exponents, producing c1 and c2.
- The attacker must obtain both ciphertexts.

The GCD attack needs two moduli that share exactly one prime factor. It does not need the same message or the same exponent.

If each key pair has its own independently generated modulus, neither attack applies.

## Attacker capabilities and prerequisites

The attacker needs only public keys and ciphertexts, which are typically available from certificates and intercepted traffic. The computation uses the extended Euclidean algorithm and modular exponentiation, both fast even for large numbers.

For the GCD variant, the attacker needs a large collection of public moduli. Computing pairwise greatest common divisors across millions of keys is feasible and has been done in research studies to find weak keys in the wild.

No private key, no oracle, and no cryptanalysis of the RSA problem is required.

## Technical and mathematical foundation

RSA encryption gives two ciphertexts:

\[
c_1 = m^{e_1} \bmod n, \qquad c_2 = m^{e_2} \bmod n
\]

If e1 and e2 are coprime, the extended Euclidean algorithm finds integers a and b such that

\[
a \cdot e_1 + b \cdot e_2 = 1
\]

One of a and b will be negative. Computing the expression modulo n means using modular inverses for terms with negative exponents. The recovery is

\[
m \equiv c_1^{a} \cdot c_2^{b} \bmod n
\]

which is valid because it equals

\[
m^{a e_1 + b e_2} \equiv m^1 \equiv m \pmod n
\]

The extended Euclidean algorithm is covered in [[Extended-Euclidean-Algorithm]] and modular inverses in [[Multiplicative-Inverses]].

For the shared-prime variant, if n1 equals p times q1 and n2 equals p times q2, then the greatest common divisor of n1 and n2 is p. Once p is known, dividing each modulus by p gives the other prime and the private keys can be computed. This is why key generation must test that primes are unique.

A small educational example of the exponent attack: let n equal 3233, and let e1 equal 3 and e2 equal 17, which are coprime. Suppose the padded message m equals 1234. The attacker gets c1 equal to 1234 cubed modulo 3233 and c2 equal to 1234 to the 17th modulo 3233. Using the extended Euclidean algorithm on 3 and 17 gives a equals 6 and b equals minus 1, because 6 times 3 minus 17 equals 1. Then m equals c1 to the 6th power times the modular inverse of c2, all modulo 3233. The numbers are educational and insecure.

## Attack mechanism

The mechanism is to combine two encryptions so their exponents collapse to one.

```mermaid
flowchart LR
    A["Two ciphertexts under same n"] --> B["c1 = m^e1 and c2 = m^e2"]
    B --> C["Extended Euclid gives a and b"]
    C --> D["Compute c1^a times c2^b mod n"]
    D --> E["Result equals m"]
    F["Two moduli with shared prime"] --> G["GCD of n1 and n2"]
    G --> H["Factor both moduli"]
```

The upper path recovers the message without the key. The lower path recovers the keys through a shared prime. Both are consequences of reusing or regenerating key material incorrectly.

## Step-by-step conceptual demonstration

Using the educational values from above:

1. Use n equal to 3233 with e1 equal to 3 and e2 equal to 17.
2. Encrypt the message m equal to 1234 under e1 to get c1, and under e2 to get c2. In a lab, compute these with Python.
3. Run the extended Euclidean algorithm on e1 and e2 to find a equals 6 and b equals minus 1.
4. Compute the modular inverse of c2 modulo n, since b is negative.
5. Compute c1 raised to the 6th power modulo n, multiply by the modular inverse of c2, and reduce modulo n.
6. The result is 1234, the original message, recovered without either private exponent.
7. For the GCD variant, take two moduli that share a prime, compute their greatest common divisor, and observe that it reveals the common factor, after which the private keys follow.

A local lab can use the `cryptography` library or plain Python integers with the extended Euclidean algorithm. All moduli and messages should be generated for the lab and labeled educational. Do not use production keys.

## Impact

- Recovery of plaintext without any private key when a modulus is reused with coprime exponents.
- Complete key compromise when moduli share a prime, enabling decryption and signature forgery.
- Loss of confidentiality across all messages encrypted under the affected keys.
- Cascading failure across devices when a faulty random generator causes many moduli to share factors.
- Loss of trust in a service whose key generation is shown to be defective.

## Detection

- Check that every RSA modulus in the system is unique and derived from independent random primes.
- Alert if two certificates or keys share the same modulus with different exponents.
- At scale, compute pairwise greatest common divisors across all public moduli in an inventory to find shared factors.
- Review key-generation code for parameter reuse or cloning of existing keys.
- Monitor random number generator health, since shared primes often indicate an entropy failure.

## Prevention

- Generate a fresh modulus with fresh random primes for every key pair.
- Never reuse a modulus with different exponents, even inside one organization.
- Use maintained key-generation routines from trusted libraries and hardware where available.
- Ensure the random number generator is properly seeded and tested, especially on embedded devices at first boot.
- Validate generated primes for uniqueness and adequate randomness before accepting a key.
- Apply the broader key-management guidance in the key-management section of Module 7 and in [[Secure-Random-Number-Generation]].

## Mitigation and incident response

- Identify all key pairs that share a modulus or a prime and stop using them.
- Revoke certificates tied to the affected keys and issue replacements with fresh moduli.
- Treat all data encrypted under the affected keys as exposed and rotate dependent credentials.
- Investigate the root cause, such as an entropy failure at device provisioning, and fix it before generating replacements.
- Scan the full key inventory for other shared factors using greatest common divisor checks.
- Review signatures made with affected keys for possible forgery.

## Current relevance and practicality

The common modulus attack is not a threat to correctly generated RSA keys, and modern libraries generate fresh moduli by default. It remains practical in two settings: systems with a design flaw that intentionally reuses a modulus, and large fleets of devices with poor randomness where primes collide. The second setting has produced real-world findings in studies of internet-facing RSA keys.

As a mathematical attack it is simple and fast, which makes it a valuable teaching example and a useful check in key auditing tools.

## Related attacks

- [[RSA-Factorization-Attacks]] covers the general problem of factoring the modulus.
- [[Small-Exponent-Attacks]] exploits exponent choices even with unique moduli.
- [[Weak-Random-Number-Generation]] is a common cause of shared primes.
- [[Key-Reuse]] and [[Cross-Protocol-Attacks]] cover broader reuse failures.

## References

- Rivest, R. L., Shamir, A. and Adleman, L. "A Method for Obtaining Digital Signatures and Public-Key Cryptosystems." Communications of the ACM, 1978. https://doi.org/10.1145/359340.359342. Accessed 2026-11-24.
- Moriarty, K. and Kaliski, B. "RFC 8017: PKCS #1: RSA Cryptography Specifications Version 2.2." IETF, 2016. https://www.rfc-editor.org/rfc/rfc8017. Accessed 2026-11-24.
- Lenstra, A. K. et al. "Ron was wrong, Whit is right." IACR Cryptology ePrint Archive, Report 2012/064, 2012. https://eprint.iacr.org/2012/064. Accessed 2026-11-24.
- NIST. "SP 800-56B Revision 2: Recommendation for Pair-Wise Key-Establishment Schemes Using Integer Factorization Cryptography." 2019. https://doi.org/10.6028/NIST.SP.800-56Br2. Accessed 2026-11-24.
- Knuth, D. E. "The Art of Computer Programming, Volume 2: Seminumerical Algorithms." Addison-Wesley, 1997. https://www-cs-faculty.stanford.edu/~knuth/taocp.html. Accessed 2026-11-24.
