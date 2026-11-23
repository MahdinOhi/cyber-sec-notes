---
title: Invalid Signature Verification
aliases:
  - Improper signature verification
  - Signature verification bypass
tags:
  - cryptography
  - attacks
  - signatures
  - implementation
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Invalid Signature Verification

> [!info]+ Key idea
>
> Invalid signature verification happens when a system accepts a digital signature that should have been rejected, or checks the wrong data, the wrong key, or the wrong format. The signature scheme itself may be mathematically sound; the failure is in the verification logic. The result is that an attacker can claim an identity or authorize an action without ever possessing the legitimate signing key.

> [!note]+ Attack class
>
> This is an implementation failure, not a mathematical break of the signature algorithm. It includes accepting a signature over the wrong message, mis-parsing the signed structure, accepting a malleable or non-canonical encoding, or treating a verification error as a non-fatal condition.

## Definition and overview

A digital signature is meant to prove that a specific key signed a specific message. Verification is the process of checking that proof. An invalid verification failure occurs when the verifier returns a positive result for a signature that is not valid for the claimed message and key, or when it accepts a signature that is valid but applied to the wrong context.

There are several distinct ways this goes wrong:

- The verifier checks the signature over a different representation of the message than the one that will be used, so a valid signature on harmless data authorizes harmful data.
- The verifier accepts malformed encodings, such as non-canonical DER or extra trailing bytes, creating signature malleability.
- The verifier accepts a signature made with a key that is not authorized for that purpose, because key usage or algorithm identifiers are not checked.
- The verifier treats a parsing or verification error as a warning and continues.
- The verifier uses a comparison that leaks timing information or accepts a partial match.

These are implementation and protocol binding errors. The underlying mathematics of RSA, ECDSA, or EdDSA is unchanged. The foundational material is in [[Digital-Signature-Fundamentals]], [[RSA-Digital-Signatures]], and [[ECDSA]].

## History

Signature verification bugs have appeared in many high-profile settings. Transaction malleability in early Bitcoin was caused in part by the possibility of altering ECDSA signature encodings without invalidating them, which changed the transaction identifier even though the signature was still accepted. This complicated early exchange implementations.

The "alg none" class of attacks against JSON Web Tokens is another well-known example: an attacker edits a token header to declare that no signature algorithm is used, and a vulnerable verifier accepts the token without checking any signature at all. Confusion between asymmetric and symmetric algorithms, where a token signed with RSA is verified as if it used HMAC with the public key as the secret, has also been exploited.

In TLS and certificate validation, failures to check key usage and algorithm constraints have allowed misused keys to be accepted. In smart contracts and code signing, careless verification of the signed payload has allowed attackers to reuse a valid signature for a different action. The common theme is that the cryptographic primitive works, but the data it is bound to is not what the application assumes.

## Target and affected systems

The target is any system that relies on signatures for authentication or authorization:

- Authentication tokens such as JWTs and SAML assertions.
- Software update and code-signing verification.
- Blockchain and cryptocurrency transaction validation.
- Certificate and document signature verification.
- API request signing and webhook verification.
- Secure boot and firmware signature checking.

Applications that parse complex structured data before verifying the signature are especially at risk, because a parser can normalize or reinterpret the content in ways that change its meaning after the signature was computed over the original bytes.

## Conditions required for the attack

An invalid signature verification attack succeeds when:

- The attacker can submit a signature and signed data to a verifier.
- The verifier has a flaw in how it selects the key, the algorithm, the signed bytes, or the encoding.
- The attacker can construct data that passes the flawed check but produces an unauthorized effect.
- The verifier acts on the result, such as granting access or accepting a transaction.

The attacker does not need a legitimate signing key. They need a valid signature on some other data, a malleated version of an existing signature, or a way to make the verifier skip the check entirely.

## Attacker capabilities and prerequisites

The attacker needs the ability to craft inputs to the verifier. Depending on the flaw, this can be as simple as editing a JSON header field, or as involved as finding a second preimage or a carefully crafted encoding ambiguity.

Common prerequisites include:

- Possessing a valid signature over some benign data that can be reused in a different context.
- Knowing the public key and the verification algorithm, which are normally public.
- Understanding the parser or protocol well enough to exploit a discrepancy between what is signed and what is executed.

No private key is required. This is what makes the class so dangerous: it bypasses the very property signatures are meant to provide.

## Technical and mathematical foundation

A signature scheme has a signing algorithm and a verification algorithm. For RSA with PKCS#1 v1.5, verification checks that the signature exponentiated by the public exponent modulo n produces an encoded block with a specific structure including a hash digest. For ECDSA, verification checks an elliptic-curve relation involving the message hash and the signature components. For EdDSA, verification checks a similar equation over a twisted Edwards curve.

The mathematics assumes the verifier uses the exact bytes that were signed, the correct public key, and the correct algorithm. Verification bugs violate these assumptions.

Signature malleability is a good example. In ECDSA, if the pair (r, s) is a valid signature, then (r, n minus s) is also valid for the same message, where n is the order of the group. Both pass the mathematical check, but they are different byte strings. If an application uses the signature bytes as a unique identifier, an attacker can create a second valid identity without a new signing operation. Modern practice addresses this with canonical signature requirements, such as low-s normalization.

Parsing ambiguity is another example. If a signature covers a JSON object but the verifier parses the object and then re-serializes it before interpreting fields, two different byte sequences may map to the same meaning, or vice versa. An attacker can craft a signed object whose meaning changes after parsing, a problem often called a signature-stripping or canonicalization bug.

Algorithm confusion arises when the verifier trusts an algorithm identifier supplied by the attacker. If an attacker can switch the verifier from an asymmetric algorithm to a symmetric one using a publicly known value as the secret, the attacker can forge signatures. This is why verifiers must fix the allowed algorithm and key type in configuration rather than accepting whichever identifier the input contains.

## Attack mechanism

The mechanism is cause the verifier to accept under the wrong assumptions.

```mermaid
flowchart LR
    A["Attacker crafts input"] --> B["Verifier selects key and algorithm"]
    B --> C{"Checks match expected context?"}
    C -->|"no"| D["Signature accepted"]
    C -->|"yes"| E["Signature rejected"]
    D --> F["Unauthorized action performed"]
    A -->|"changes header or encoding"| B
```

The decision node is where the failure lives. If the verifier binds the signature to the exact expected message, key, algorithm, and purpose, the attack is rejected. If any of those bindings is missing, the attacker can slip through.

## Step-by-step conceptual demonstration

Consider a simplified token-based login system with a deliberately flawed verifier. This is an educational example only.

1. A legitimate user obtains a token signed by the server with RSA, containing the role "user".
2. The attacker edits the token header to say that the algorithm is "none" and removes the signature.
3. A flawed verifier reads the header, sees "none", and skips verification, granting the "user" role. If the attacker also edits the payload to say "admin", the verifier accepts the new role.
4. A correct verifier instead fixes the allowed algorithm to RSA, attempts verification with the configured public key, and rejects the modified token because the signature is missing or invalid.
5. A second flaw is demonstrated by taking a valid signature over the bytes of a harmless request and reusing it with a different request whose parsed meaning is harmful but whose signed representation is ambiguous. A correct verifier signs and verifies the exact serialized bytes and rejects any mismatch.
6. A third flaw is shown by changing a valid ECDSA signature from (r, s) to (r, n minus s). If the system treats signature bytes as a unique transaction identifier, the same action appears twice. A correct system enforces canonical low-s signatures.

A local lab can implement the "alg none" case with a small script that builds and verifies toy tokens, first with a verifier that trusts the header and then with one that fixes the algorithm. The keys and tokens should be generated locally and used only in the lab.

## Impact

- Authentication bypass and privilege escalation, as in the role-change example.
- Authorization of transactions or contracts that the signer never approved.
- Duplicate transactions due to signature malleability.
- Acceptance of revoked or unauthorized keys if usage constraints are not checked.
- Repudiation problems, because a system cannot reliably prove who signed what.
- In code signing, installation of malicious software that appears legitimately signed.

The impact is often severe because signatures are a root of trust. Once verification can be bypassed, every control built on top of it is unreliable.

## Detection

- Perform negative testing: submit signatures with wrong messages, wrong keys, wrong algorithms, malformed encodings, and missing fields, and assert that all are rejected.
- Log and alert on verification errors, unexpected algorithm identifiers, and non-canonical encodings.
- Monitor for duplicate signature identifiers that differ only in encoding, which may indicate malleability exploitation.
- Use fuzzing against parsers and signature verifiers to discover encoding ambiguities.
- Review dependency versions, since many verification libraries have released fixes for malleability and confusion bugs.
- In blockchain contexts, monitor for non-canonical signatures at validation time.

## Prevention

- Never trust an algorithm identifier supplied by untrusted input; fix the allowed algorithm and key in configuration.
- Verify the signature over the exact bytes that will be interpreted, and avoid re-serialization between verification and use.
- Use canonical encodings and enforce them during verification, rejecting non-canonical forms.
- Validate the full structure: key usage, validity, issuer, and purpose, in addition to the raw signature equation.
- Treat any verification or parsing error as fatal and abort the operation.
- Use maintained, well-reviewed libraries instead of custom verification code.
- Enforce low-s normalization for ECDSA where malleability matters.
- Use domain separation so a signature valid in one context cannot be used in another, for example by including the protocol name and role in the signed data.

## Mitigation and incident response

- Patch or reconfigure the verifier to enforce the correct algorithm, key, and byte-level binding, and deploy immediately.
- Invalidate tokens or credentials that may have been forged and force re-authentication.
- Review logs for accepted requests with unusual algorithm identifiers, encodings, or signature forms.
- If signatures authorize financial or contractual actions, investigate those actions individually and consider reversal.
- Add regression tests for every verification flaw discovered, and run them in continuous integration.
- Where malleability affected identifiers, migrate to canonical identifiers that do not depend on signature bytes.

## Current relevance and practicality

Signature verification bugs remain practical and are regularly found in applications, especially those that implement token formats or parse complex signed documents. Modern libraries and specifications have closed many classic gaps: JWT libraries now default to rejecting "none", many blockchains enforce canonical signatures, and TLS certificate verification is mature. But custom implementations and legacy systems continue to exhibit the problem.

The attack is not practical against a verifier that fixes the algorithm and key, verifies exact bytes, enforces canonical encodings, and treats all errors as fatal. Its continued relevance shows that the security of a signature depends on the entire verification pipeline, not just the elliptic-curve or modular arithmetic.

## Related attacks

- [[Certificate-Validation-Failures]] is a specific and very common instance of this class.
- [[Key-Substitution]] is the key-management counterpart.
- Invalid-curve attacks, where a point is not validated, are related implementation failures in elliptic-curve verification.
- [[Timing-Safe-Comparison-Failures]] covers comparison leaks in verification code.

## References

- NIST. "FIPS 186-5: Digital Signature Standard (DSS)." 2023. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf. Accessed 2026-11-24.
- Moriarty, K. and Kaliski, B. "RFC 8017: PKCS #1: RSA Cryptography Specifications Version 2.2." IETF, 2016. https://www.rfc-editor.org/rfc/rfc8017. Accessed 2026-11-24.
- Jones, M., Bradley, J. and Sakimura, N. "RFC 7519: JSON Web Token (JWT)." IETF, 2015. https://www.rfc-editor.org/rfc/rfc7519. Accessed 2026-11-24.
- Yasskin, P. "RFC 7518: JSON Web Algorithms (JWA)." IETF, 2015. https://www.rfc-editor.org/rfc/rfc7518. Accessed 2026-11-24.
- Josefsson, S. and Schaad, J. "RFC 8032: Edwards-Curve Digital Signature Algorithm (EdDSA)." IETF, 2017. https://www.rfc-editor.org/rfc/rfc8032. Accessed 2026-11-24.
- Bernstein, D. J. et al. "High-speed high-security signatures." Journal of Cryptographic Engineering, 2012. https://doi.org/10.1007/s13389-012-0027-2. Accessed 2026-11-24.
