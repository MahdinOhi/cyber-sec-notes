---
title: Weak Diffie-Hellman Parameter Attacks
aliases:
  - Weak DH parameters
  - Small subgroup attack
tags:
  - cryptography
  - attacks
  - Diffie-Hellman
  - mathematics
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Weak Diffie-Hellman Parameter Attacks

> [!info]+ Key idea
>
> Weak Diffie-Hellman parameter attacks exploit poorly chosen group parameters or missing validation of peer public values. If the prime is too small, not prime, has a smooth order, or if an attacker submits a public value like 0, 1, or a small-subgroup element, the shared secret can become predictable or leak information about the private key. The mathematics of DH is sound; the parameters or validation are not.

> [!note]+ Attack class
>
> This is a mathematical and parameter-validation attack family, distinct from the export-downgrade attack in [[Logjam]]. Modern protocols such as TLS 1.3 use standardized groups and validate public keys, which removes most of these issues.

## Definition and overview

Diffie-Hellman security depends on the structure of the group in which it operates. A finite-field DH group is defined by a prime p and a generator g. If p is too small, the discrete logarithm problem is easy. If p minus one is smooth, meaning it has only small factors, the Pohlig-Hellman algorithm computes discrete logarithms efficiently. If the prime is not actually prime, the group structure changes in exploitable ways.

A second class of problems comes from not validating the peer's public value. A malicious peer can send a value such as 1, which makes the shared secret 1 regardless of the private exponent, or a value of small order, which restricts the shared secret to a small set and leaks information about the private exponent modulo that small order. These are called small-subgroup attacks.

Proper parameter selection and public-key validation are therefore essential. The foundational material is in [[Diffie-Hellman-Key-Exchange]] and [[Finite-Field-Diffie-Hellman]].

## History

Weak DH parameters have been a known concern since the early analysis of Diffie-Hellman. The Pohlig-Hellman algorithm, published in 1978, showed that groups whose order is smooth are easy to attack. The concept of safe primes, where p equals 2q plus 1 for a large prime q, became a standard recommendation to avoid small subgroups.

In 2015, the Logjam research highlighted that many internet servers used 1024-bit or smaller groups, often reused, prompting a move to 2048-bit and larger groups. In 2016, the DROWN-related and other studies continued to emphasize parameter quality.

In elliptic-curve settings, invalid-curve and small-order point attacks have similarly shown that accepting arbitrary points can leak private keys. Modern curves and protocols such as X25519 include validation and cofactor handling to prevent these issues.

## Target and affected systems

The target is any DH implementation with weak parameters or missing validation:

- Systems using small primes, non-prime moduli, or groups with smooth order.
- Implementations that accept arbitrary peer public values without checking they are in the valid range.
- Protocols that allow an attacker to choose or influence the group parameters.
- Systems using non-safe primes where small subgroups exist.
- Elliptic-curve implementations that accept points of small order or points not on the curve.

TLS 1.3 with standardized groups or X25519 is not affected by the classic forms, because the groups are fixed, reviewed, and public keys are validated.

## Conditions required for the attack

Conditions depend on the variant:

- Small modulus or smooth order: the group parameters are weak enough that discrete logarithms can be computed.
- Small-subgroup attack: the implementation accepts a peer public value of small order and uses the resulting shared secret without validation.
- Invalid public value: the implementation accepts values such as 0, 1, p minus 1, or values outside the valid range, leading to predictable shared secrets.
- Parameter injection: the protocol lets the attacker choose the group, so they can supply a group they can break.

If strong standardized groups are used and all peer public values are validated, these attacks fail.

## Attacker capabilities and prerequisites

The attacker must be able to participate as a peer in the exchange and send chosen public values, or exploit weak parameters that the legitimate server already uses.

For Pohlig-Hellman and small-modulus attacks, the attacker needs computational resources that depend on the parameter weakness; small primes are trivial, smooth orders are moderate. For small-subgroup attacks, the attacker sends specially crafted values and observes how the victim behaves or what shared secret is derived. No private key is needed.

In a protocol where the attacker can choose parameters, the prerequisite is simply that the protocol accepts attacker-supplied groups without validation.

## Technical and mathematical foundation

DH derives a shared secret as g to the power ab modulo p. Security requires that computing a from g to the power a be infeasible.

Pohlig-Hellman algorithm exploits the factorization of the group order. If p minus one factors into small primes, the discrete logarithm can be computed modulo each small prime and combined with the Chinese Remainder Theorem. To prevent this, p should be a safe prime, meaning p equals 2q plus 1 with q also prime. Then the only subgroups have order 2 or q, and a generator of order q avoids the small-subgroup issue entirely.

A small-subgroup attack works as follows. If the group contains a subgroup of small order t, an attacker sends a public value h of order t. The honest party computes h to the power a, which lies in that small subgroup. By observing the resulting shared secret or how it is used, the attacker learns a modulo t. Repeating with several small subgroups and combining results with the Chinese Remainder Theorem can reveal much of the private exponent.

Invalid public values are even simpler. If a peer sends 1, the shared secret is 1. If it sends 0, the secret is 0. If it sends p minus 1, the secret depends only on the parity of the private exponent. A correct implementation rejects any value outside the range from 2 to p minus 2 and, for safe-prime groups, checks that the value has order q.

For elliptic curves, the analogous issues are points of small order and points not on the curve, which are why modern protocols validate points or use curves with cofactor one and built-in checks. X25519, described in [[X25519]], includes specific handling to avoid small-order pitfalls.

The contrast with [[Logjam]] is useful. Logjam focused on export-grade downgrade and common 1024-bit groups; this note focuses on structural parameter quality and public-value validation.

## Attack mechanism

The mechanism is exploit a structural weakness in the group or in the validation of peer values.

```mermaid
flowchart TD
    A["Weak parameters or missing validation"] --> B{"Which weakness?"}
    B -->|"small or smooth group"| C["Compute discrete log with Pohlig-Hellman"]
    B -->|"small-subgroup value"| D["Learn private exponent modulo subgroup order"]
    B -->|"invalid public value"| E["Force predictable shared secret"]
    C --> F["Recover shared secret or key"]
    D --> F
    E --> F
```

Each branch turns a different mistake into key material or a predictable secret.

## Step-by-step conceptual demonstration

Small-subgroup concept with educational values:

1. Choose a group whose order has a small factor t, for example t equal to 5.
2. The attacker sends a public value h that generates a subgroup of order 5.
3. The honest party computes the shared secret h to the power a, which is one of only five possible values.
4. By observing which value is produced, the attacker learns a modulo 5.
5. Repeating with other small subgroup factors and combining with the Chinese Remainder Theorem reveals a modulo their product, which can be a large portion of the private exponent.
6. In a safe-prime group with a generator of order q, no small subgroups exist, so the attack has nothing to exploit.

Invalid-value concept:

1. A protocol accepts a peer public value without checking its range.
2. The attacker sends 1.
3. The honest party computes 1 to the power a, which is 1.
4. The attacker knows the shared secret is 1 and derives the session keys.
5. A correct implementation rejects 1 and aborts.

For a local educational lab, use a small prime and brute-force discrete logarithms to show how a smooth p minus one makes recovery easy, then repeat with a safe prime of modest size to show the contrast. Label all values educational and insecure.

## Impact

- Recovery of the shared secret and decryption of the session.
- Leakage of private exponent bits through small-subgroup attacks, potentially enabling full key recovery.
- Impersonation and session hijacking when a predictable shared secret is derived.
- Loss of forward secrecy guarantees when parameters are weak enough to break per session.
- Broad impact when many systems reuse the same weak group and precomputation is possible.

## Detection

- Audit DH parameters for adequate size, primality, and safe-prime structure.
- Check that peer public values are validated to be in the allowed range and, where appropriate, have the expected order.
- Monitor for connections that present unusual public values such as 0, 1, p minus 1, or small-order elements.
- Test parameter handling with negative inputs during development.
- Prefer standard groups so that parameter quality is not left to implementers.

## Prevention

- Use standardized, reviewed groups from RFC 3526 or RFC 7919, or use elliptic-curve DH with X25519.
- Require primes of at least 2048 bits for finite-field DH and prefer 3072 bits for long-term security.
- Use safe primes and generators of order q so small subgroups do not exist.
- Validate every peer public value: reject values outside 2 to p minus 2 and check subgroup membership where required.
- Never accept attacker-supplied group parameters without rigorous validation.
- Deploy TLS 1.3, which fixes the groups and validates key shares.

## Mitigation and incident response

- Replace weak or non-standard groups with standardized strong groups or X25519.
- Add strict public-value validation and reject malformed shares.
- Treat sessions established with weak parameters as potentially compromised and rotate transmitted credentials.
- Check whether a shared weak group was used across many systems, increasing the chance of precomputation.
- Update protocol implementations to remove support for parameter negotiation where it is not needed.
- Verify the fix with negative tests that submit invalid public values.

## Current relevance and practicality

Weak DH parameter attacks are not practical against modern TLS 1.3 configurations, which use standardized groups or X25519 and validate key shares. They remain relevant in legacy systems, custom protocols that negotiate parameters, and implementations that skip public-key validation. They are also a standard part of cryptographic education because they show that a mathematically sound protocol can fail through poor parameters and missing checks.

## Related attacks

- [[Logjam]] exploits export-grade downgrade and reused 1024-bit groups.
- [[Shor-Algorithm]] solves discrete logarithms in polynomial time on a large quantum computer.
- [[Quantum-Cryptanalysis]] covers the long-term threat to Diffie-Hellman.
- [[Invalid-Signature-Verification]] is the analogous validation failure for signatures.
- [[Protocol-Confusion]] can arise when parameters cross protocol boundaries.

## References

- Pohlig, S. and Hellman, M. "An Improved Algorithm for Computing Logarithms over GF(p) and Its Cryptographic Significance." IEEE Transactions on Information Theory, 1978. https://doi.org/10.1109/TIT.1978.1055518. Accessed 2026-11-24.
- Gillmor, D. "RFC 7919: Negotiated Finite Field Diffie-Hellman Ephemeral Parameters for Transport Layer Security." IETF, 2016. https://www.rfc-editor.org/rfc/rfc7919. Accessed 2026-11-24.
- Kivinen, T. and Kojo, M. "RFC 3526: More Modular Exponential (MODP) Diffie-Hellman Groups for Internet Key Exchange." IETF, 2003. https://www.rfc-editor.org/rfc/rfc3526. Accessed 2026-11-24.
- Langley, A., Hamburg, M. and Turner, S. "RFC 7748: Elliptic Curves for Security." IETF, 2016. https://www.rfc-editor.org/rfc/rfc7748. Accessed 2026-11-24.
- Rescorla, E. "RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3." IETF, 2018. https://www.rfc-editor.org/rfc/rfc8446. Accessed 2026-11-24.
