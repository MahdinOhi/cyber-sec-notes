---
title: Bleichenbacher Attack
aliases:
  - Bleichenbacher padding oracle
  - PKCS#1 v1.5 padding oracle attack
tags:
  - cryptography
  - attacks
  - RSA
  - padding-oracle
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Bleichenbacher Attack

> [!info]+ Key idea
>
> The Bleichenbacher attack is an adaptive chosen-ciphertext attack against RSA encryption using PKCS#1 v1.5 padding. If a server reacts differently to a correctly padded decrypted value than to an incorrectly padded one, that difference is a padding oracle. By sending many carefully blinded versions of a target ciphertext and watching the oracle, an attacker can recover the encrypted premaster secret and decrypt the session.

> [!note]+ Attack class
>
> This is a padding-oracle attack against an RSA encryption implementation, not a break of RSA itself and not a factoring attack. RSA remains mathematically secure; the leak is the server's behavior when it validates PKCS#1 v1.5 padding. TLS 1.3 removes RSA key exchange entirely.

## Definition and overview

RSA encryption with PKCS#1 v1.5 padding formats a message into a block before exponentiation. The encoded block has the structure: a leading zero byte, a byte equal to 0x02, at least eight nonzero padding bytes, a zero separator byte, and then the message. On decryption, the implementation removes the padding and checks that this structure is correct.

A Bleichenbacher oracle exists when the receiver behaves differently depending on whether the decrypted block has valid padding. In older TLS, a server receiving a malformed RSA-encrypted premaster secret would send a specific alert, while a well-formed one would continue the handshake. That difference, observable over the network, is enough to attack.

Because RSA is multiplicative, an attacker can multiply a target ciphertext by the encryption of a chosen factor to produce a related ciphertext whose plaintext is a known multiple of the original plaintext. Each oracle response tells the attacker whether the resulting plaintext begins with the 0x00 0x02 prefix. Over many adaptive queries, the attacker narrows the range of possible plaintexts until the premaster secret is known. From it, all session keys are derived.

The general padding-oracle concept is covered in [[Padding-Oracle-Vulnerabilities]] and [[Chosen-Ciphertext-Attacks-Crypto]]. The modern RSA padding standard that fixes this is OAEP, described in [[RSA-OAEP]].

## History

The attack was published by Daniel Bleichenbacher in 1998 at CRYPTO, in a paper titled "Chosen Ciphertext Attacks Against Protocols Based on the RSA Encryption Standard PKCS #1". It showed that the then-common PKCS#1 v1.5 encryption scheme was vulnerable when implementations leaked padding validity. TLS versions up to 1.2 supported RSA key exchange using this padding and were therefore exposed.

The standard response was to change server behavior so that a decryption failure does not produce a distinguishable outcome. TLS 1.0 and later specified that on a bad premaster secret the server should generate a random premaster secret and continue the handshake, causing the client's Finished message to fail later in a way that reveals nothing about the padding. Implementations also moved toward constant-time handling and, eventually, OAEP and AEAD-based designs.

The attack refused to die. In 2017, Hanno Böck, Juraj Somorovsky, and Craig Young showed in the ROBOT attack that many implementations still leaked enough information through timing or subtle behavior differences to be exploitable. This is covered in [[ROBOT-Attack]]. TLS 1.3, published in 2018, eliminated RSA key exchange, closing the path entirely for that protocol.

## Target and affected systems

The target is RSA decryption with PKCS#1 v1.5 padding where padding validity is observable. Affected systems include:

- TLS 1.0, 1.1, and 1.2 servers that support RSA key exchange and leak padding validity through alerts or timing.
- Any protocol that decrypts PKCS#1 v1.5 padded data and reveals whether padding was correct.
- Applications that expose a decryption error message or a distinct failure path for malformed padding.
- Hardware or libraries that validate padding in variable time.

Systems using OAEP, or protocols that do not use RSA for key transport, are not affected by this specific attack. TLS 1.3 is unaffected because it uses ephemeral Diffie-Hellman key agreement instead of RSA key transport.

## Conditions required for the attack

The attack needs:

- A target ciphertext encrypted under the server's RSA public key with PKCS#1 v1.5 padding, typically an encrypted premaster secret from a recorded TLS handshake.
- An oracle that reveals whether a submitted ciphertext decrypts to a block with valid 0x00 0x02 padding. The oracle need only distinguish valid from invalid; it does not reveal the plaintext.
- The ability to send many adaptive chosen ciphertexts and observe the oracle responses.
- Patience and resources: the original attack required on the order of a million queries, though optimized variants reduce this.

If the oracle is perfectly constant-time and returns the same observable behavior for all failures, the attack fails. If the protocol uses OAEP, the structure and security argument are different and this attack does not apply.

## Attacker capabilities and prerequisites

The attacker is an active adversary who can send many chosen ciphertexts to the victim and classify each response as a padding success or failure. It also records at least one legitimate RSA ciphertext whose plaintext it wants to recover.

The attacker does not need the private key and does not factor the modulus. It needs the public key and the ability to perform many modular multiplications and a search procedure. The computation is moderate; the cost is the number of oracle queries and the time to collect them.

## Technical and mathematical foundation

PKCS#1 v1.5 encryption padding produces a block of k bytes, where k is the byte length of the modulus:

\[
EM = 0x00 \; || \; 0x02 \; || \; PS \; || \; 0x00 \; || \; M
\]

Here PS is a string of at least eight nonzero random bytes, and M is the message. The total length is k. Define B as 2 to the power of 8 times k minus 2. A correctly padded block, interpreted as an integer s, satisfies

\[
2B \le s \le 3B - 1
\]

because the first meaningful byte is 0x02. The second byte being 0x02 places s in the interval starting at 2 times 256 to the power k minus 2. Finding a blinded ciphertext whose plaintext falls in this interval is the oracle's job to reveal.

RSA multiplicativity is the core property. If c is the target ciphertext, then for any integer s, the value

\[
c' = c \cdot s^e \bmod n
\]

decrypts to m times s modulo n, because

\[
(c \cdot s^e)^d \equiv m \cdot s \pmod n
\]

By choosing s, the attacker controls a multiplicative factor of the underlying plaintext and asks the oracle whether the resulting value starts with 0x00 0x02. Each positive answer constrains m to an interval, and the attacker iteratively narrows the intervals.

The attack proceeds in phases. First the attacker finds an initial multiplier s0 such that the blinded plaintext has valid padding. Then it searches for further multipliers that produce valid padding while reducing the size of the solution interval, stepping through ranges of multipliers roughly around 2B, 3B, and so on. When the interval collapses to a single value, the plaintext is recovered. For TLS, that plaintext is the premaster secret, from which the master secret and all record keys are derived using the handshake transcript.

The crucial security lesson is that RSA encryption is not secure by itself. It must be combined with a padding scheme that is proven secure against chosen-ciphertext attacks, such as OAEP, or used in a protocol that never reveals padding validity. PKCS#1 v1.5 encryption lacks that property.

## Attack mechanism

The mechanism is an adaptive search driven by an oracle.

```mermaid
flowchart TD
    A["Record target ciphertext c"] --> B["Choose blinding factor s"]
    B --> C["Compute c' = c times s^e mod n"]
    C --> D["Send c' to oracle"]
    D --> E{"Valid PKCS#1 v1.5 padding?"}
    E -->|"no"| B
    E -->|"yes"| F["Narrow interval of possible m"]
    F --> G{"Interval fully determined?"}
    G -->|"no"| B
    G -->|"yes"| H["Recover plaintext m"]
```

The loop is the essence of the attack. Each oracle answer is one bit of information, but because RSA multiplication lets the attacker steer the plaintext, that bit is enough to shrink the search space dramatically over time.

## Step-by-step conceptual demonstration

Using an educational framing with a toy setup is not practical because real PKCS#1 v1.5 blocks are large, so the demonstration is conceptual:

1. The attacker records a TLS handshake and stores the RSA-encrypted premaster secret c.
2. The attacker submits a random ciphertext to the server and observes that invalid padding produces a distinct alert, confirming an oracle.
3. The attacker chooses a multiplier s1, computes c times s1 to the e modulo n, and submits it.
4. If the server reports invalid padding, the attacker tries another multiplier. When one produces valid padding, the attacker knows that m times s1 modulo n lies in the interval from 2B to 3B minus 1.
5. The attacker now varies s around values that multiply the plaintext by small integers, searching for responses that shrink the interval containing m.
6. Each successful response divides or narrows the range of possible m. Thousands to millions of queries are needed depending on the implementation and optimization.
7. When the interval contains a single integer, that integer is the premaster secret.
8. The attacker derives the master secret from the premaster secret using the recorded handshake randomness and decrypts all traffic in the session.

For a local educational lab, demonstrate only the underlying principle: implement a tiny RSA decryption oracle in Python that reveals whether a padded block starts with a chosen prefix, then show how multiplying a ciphertext by a factor changes the plaintext predictably. Use a small modulus generated for the lab and label all values insecure. A full Bleichenbacher attack should not be attempted against any real system; this note is explanatory.

## Impact

- Recovery of the premaster secret and decryption of the entire recorded TLS session.
- Theft of credentials, cookies, and sensitive data transmitted in the session.
- Ability to impersonate the server or client within that session.
- For protocols that reuse RSA keys for signing, related oracle behavior can enable signature forgery, a concern highlighted by ROBOT.
- Large-scale exposure when a popular server implementation is vulnerable, since a single flaw affects all its connections.

## Detection

- Look for unusually large numbers of failed RSA key exchange handshakes from a single source, especially with malformed encrypted premaster secrets.
- Monitor for a high rate of specific TLS alerts related to decryption or handshake failure.
- In TLS 1.2 deployments, check that servers implement the random-premaster countermeasure and do not reveal padding validity.
- Use timing analysis in testing to see whether decryption failure paths have distinguishable durations.
- Track research and scanning activity, since public scanners can identify vulnerable servers at scale.

## Prevention

- Implement the TLS countermeasure: on a decrypt or padding failure, generate a random premaster secret and continue the handshake so the failure is only detected later through the Finished message, which reveals nothing about padding.
- Ensure RSA decryption and padding checks run in constant time to remove timing oracles.
- Prefer RSA-OAEP for encryption, which is designed to resist chosen-ciphertext attacks.
- Use ephemeral Diffie-Hellman key exchange instead of RSA key transport; TLS 1.3 does this exclusively.
- Never expose different error messages or status codes for different padding failures.
- Follow the guidance in RFC 8017 for RSA padding and RFC 9325 for TLS deployment.

## Mitigation and incident response

- Verify that the server pads failures with random data and that error paths are constant-time.
- Move to TLS 1.3, which removes RSA key exchange and the vulnerable padding path.
- If RSA key exchange must be used temporarily, confirm the countermeasure is active and monitor for scanning.
- Treat sessions from a vulnerable period as potentially exposed and rotate credentials transmitted in them.
- Patch the TLS library and recheck with a known oracle-detection test in a lab.
- Replace PKCS#1 v1.5 encryption with OAEP in any custom protocol.

## Current relevance and practicality

The classic Bleichenbacher attack is not practical against a correctly configured TLS 1.3 connection, which does not use RSA key exchange. It is also mitigated in compliant TLS 1.2 implementations that use the random-premaster countermeasure and constant-time processing. It remains practically relevant against legacy TLS 1.2 servers, custom protocols using PKCS#1 v1.5 encryption, and implementations that leak padding validity through timing, as the ROBOT research demonstrated.

The attack is historically important because it changed how the industry thinks about error handling. It established that even a single bit of information about padding validity can destroy the security of RSA encryption, and it motivated the principle that error paths must be indistinguishable from success paths.

## Related attacks

- [[ROBOT-Attack]] is the modern rediscovery of exploitable Bleichenbacher oracles.
- [[Padding-Oracle-Vulnerabilities]] covers the general oracle concept.
- Vaudenay-style padding oracle attacks against CBC are the symmetric analogue.
- [[Chosen-Ciphertext-Attacks-Crypto]] is the adversary model.
- [[RSA-OAEP]] is the padding scheme designed to resist this attack.

## References

- Bleichenbacher, D. "Chosen Ciphertext Attacks Against Protocols Based on the RSA Encryption Standard PKCS #1." CRYPTO '98, 1998. https://doi.org/10.1007/BFb0055716. Accessed 2026-11-24.
- Moriarty, K. and Kaliski, B. "RFC 8017: PKCS #1: RSA Cryptography Specifications Version 2.2." IETF, 2016. https://www.rfc-editor.org/rfc/rfc8017. Accessed 2026-11-24.
- Dierks, T. and Rescorla, E. "RFC 5246: The Transport Layer Security (TLS) Protocol Version 1.2." IETF, 2008. https://www.rfc-editor.org/rfc/rfc5246. Accessed 2026-11-24.
- Rescorla, E. "RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3." IETF, 2018. https://www.rfc-editor.org/rfc/rfc8446. Accessed 2026-11-24.
- Manger, J. "A Chosen Ciphertext Attack on RSA Optimal Asymmetric Encryption Padding as Standardized in PKCS #1 v2.0." CRYPTO 2001, 2001. https://doi.org/10.1007/3-540-44647-8_15. Accessed 2026-11-24.
