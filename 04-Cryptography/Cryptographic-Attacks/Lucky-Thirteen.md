---
title: Lucky Thirteen Attack
aliases:
  - Lucky 13
  - CVE-2013-0169
tags:
  - cryptography
  - attacks
  - implementation
  - side-channel
  - TLS
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lucky Thirteen Attack

> [!info]+ Key idea
>
> Lucky Thirteen is a timing side-channel attack against TLS and DTLS record processing when CBC mode is used with MAC-then-encrypt. By measuring tiny differences in how long decryption takes for different padding lengths, an attacker can learn plaintext one byte at a time. The name comes from the 13-byte padding case, where the timing difference is most favorable.

> [!note]+ Attack class
>
> This is an implementation side-channel attack, not a mathematical break of AES or CBC. The structure of TLS CBC records makes variable-time padding and MAC checks unavoidable unless the implementation is written to be constant-time, which is difficult. TLS 1.3 removes CBC entirely.

## Definition and overview

In TLS 1.2 and earlier, CBC-based cipher suites used a construction called MAC-then-encrypt. The sender computes a MAC over the plaintext and sequence number, appends padding to reach a block boundary, and encrypts the whole thing with CBC. The receiver decrypts, removes padding, verifies the MAC, and only then releases the plaintext.

The problem is that removing and checking padding can take different amounts of time depending on how much padding there is. A receiver that validates padding byte by byte, or that branches on the number of padding bytes, leaks timing information about the padding. Because the padding is adjacent to the plaintext in the same encrypted record, information about padding validity can be turned into information about plaintext bytes.

Lucky Thirteen, published in 2013 by Nadhem AlFardan and Kenneth Paterson, showed that these timing differences, though tiny, are measurable over a network with enough samples. The attack recovers plaintext from CBC records and can, with enough effort, recover enough information to compromise the MAC key and forge records.

The number 13 comes from the structure of the attack. When the total padding length is 13 bytes, the number of blocks the implementation must process before rejecting an invalid record creates the clearest timing distinction between a good and a bad padding guess.

## History

The Lucky Thirteen attack was published in 2013 and assigned CVE-2013-0169. It built on earlier padding oracle work, especially Vaudenay's 2002 padding oracle attack, but adapted the idea to a timing channel that did not require distinct error messages. TLS implementations had largely fixed the obvious padding oracles by returning uniform errors, but they had not made padding processing constant-time.

The attack affected TLS 1.0 through 1.2 and DTLS, which used MAC-then-encrypt with CBC. The recommended fixes were to process all records in constant time, compute the MAC over all possible padding positions, and use a single error path. Many vendors patched their libraries accordingly.

As with BEAST, the long-term solution came from a protocol change. TLS 1.3 removed CBC and MAC-then-encrypt in favor of AEAD modes such as AES-GCM and ChaCha20-Poly1305, which authenticate ciphertext and have no padding oracle surface.

## Target and affected systems

The target is TLS or DTLS record decryption using CBC with MAC-then-encrypt:

- TLS 1.0, 1.1, and 1.2 implementations using CBC cipher suites.
- DTLS implementations with the same record protection structure.
- Libraries that remove or validate CBC padding in variable time.
- Any protocol that combines CBC encryption with a separately checked MAC and reveals timing differences in padding handling.

Systems using AEAD suites are not affected, and TLS 1.3 is unaffected because it has no CBC suites.

## Conditions required for the attack

Lucky Thirteen needs:

- A CBC-based cipher suite using MAC-then-encrypt.
- A receiver whose padding validation or MAC verification time depends on padding content or length.
- The ability to send many modified ciphertext records and measure the server's response time precisely.
- Knowledge of the record structure so the attacker can manipulate the padding bytes of the last block.
- A large number of samples to average out network jitter.

The original research showed that roughly 2 to the 14 queries per byte were enough to recover plaintext bytes under favorable conditions, with more queries needed for full record recovery or key recovery. The attack is statistical and requires patience.

## Attacker capabilities and prerequisites

The attacker must be able to inject chosen ciphertext records into a target connection and measure response timing. In TLS this typically requires an active man-in-the-middle position so the attacker can modify records in transit and observe when the receiver rejects or accepts them.

The attacker does not need the encryption key or the MAC key. It exploits the fact that the receiver's own processing time reveals whether a guessed plaintext byte produced valid padding. The measurement equipment is ordinary; the challenge is collecting enough samples and filtering network noise.

## Technical and mathematical foundation

To understand the leak, consider the structure of a TLS CBC record before encryption. It contains the plaintext, a MAC over the plaintext and sequence number, and padding. The padding format appends a number of padding bytes, with the last byte giving the padding length.

When the receiver decrypts a record, it must find and verify the padding. A naive implementation inspects the last byte, then checks that many preceding bytes, and may branch differently depending on whether the padding is valid. The time taken depends on the guessed padding length. Since the attacker can change the encrypted last block by XORing chosen bytes into the previous ciphertext block, they can control the decrypted padding bytes in a predictable way while also affecting the adjacent plaintext bytes through CBC's chaining.

CBC has the property that flipping a byte in the previous ciphertext block flips the corresponding byte in the next plaintext block. This lets an attacker target a specific plaintext byte by modifying ciphertext in a controlled way, while simultaneously setting up a padding pattern. If the resulting padding is valid, the receiver performs more work and responds slightly later. If invalid, it fails sooner. That timing difference is the oracle.

The mathematical relationship is simple: for CBC decryption, the plaintext block equals the decryption of the ciphertext block XOR the previous ciphertext block. An attacker who knows the previous ciphertext block can choose a modification so that a target plaintext byte becomes a desired value. The difficulty is not the algebra; it is measuring the tiny timing difference reliably.

A constant-time fix processes all records as if they had maximum padding, computes the MAC over all candidate positions, and uses a single error path with no branches that depend on secret-influenced values. This removes the correlation between padding validity and processing time.

This is a timing side channel, related to [[Timing-Attacks]] and [[Timing-Safe-Comparison-Failures]]. The broader category is [[Side-Channel-Attacks]].

## Attack mechanism

The mechanism is to use CBC malleability to aim a padding guess and timing to read the result.

```mermaid
flowchart LR
    A["Attacker modifies ciphertext block"] -->|"CBC changes next plaintext byte"| S["Server decrypts record"]
    S -->|"padding check takes variable time"| T["Response time differs slightly"]
    T -->|"measure many samples"| O["Classify padding as valid or invalid"]
    O -->|"refine guess byte by byte"| A
    O -->|"enough bytes recovered"| P["Plaintext and possibly MAC key recovered"]
```

The loop is similar to a padding oracle, but the oracle is a timing distribution rather than an explicit error message. This made Lucky Thirteen harder to fix and harder to detect than earlier padding oracles.

## Step-by-step conceptual demonstration

Conceptual walkthrough of the attack on a CBC record:

1. The attacker captures a TLS record whose plaintext contains a secret, such as a cookie.
2. The attacker identifies the block containing the target byte and modifies the preceding ciphertext block so the corresponding plaintext byte takes a guessed value, while arranging the final bytes to form a candidate padding pattern.
3. The attacker sends the modified record to the server and measures the time until the server responds with a decryption failure.
4. If the guessed padding is valid, the server performs additional processing and responds slightly later; if invalid, it fails sooner.
5. The attacker repeats the measurement many times to distinguish the timing distributions despite network jitter.
6. A guess that consistently produces longer processing is likely correct, revealing one byte of plaintext.
7. The attacker shifts to the next byte and repeats until the desired plaintext is recovered.
8. With enough recovered records, the attacker can target the MAC and potentially forge records.
9. In a constant-time implementation, the timing distributions for valid and invalid padding overlap, so no guess can be distinguished.

A local educational lab can simulate the timing difference with a Python function that deliberately sleeps longer for valid padding, then show how averaging repeated measurements classifies the result. Use locally generated data and label it educational. Do not attack real services.

## Impact

- Recovery of plaintext bytes from encrypted CBC records, including cookies and credentials.
- Potential recovery of the MAC key with enough work, enabling record forgery.
- Loss of confidentiality and integrity for affected TLS connections.
- Need for emergency patches across many TLS implementations.
- Historical erosion of trust in CBC-based TLS suites, accelerating the move to AEAD.

The attack is subtle and requires many samples, so it is more of a targeted threat than a casual scanning tool.

## Detection

- Test implementations locally for timing differences between valid and invalid padding, using statistical measurement in a lab.
- Monitor for large numbers of slightly modified records or repeated failed handshakes from a single source.
- Review code for branches that depend on padding length or padding validity.
- Prefer AEAD suites and audit configurations to ensure CBC suites are disabled.
- Track vendor advisories and confirm that constant-time patches are applied.

## Prevention

- Use AEAD cipher suites such as AES-GCM or ChaCha20-Poly1305, which have no CBC padding and no MAC-then-encrypt structure.
- Deploy TLS 1.3, which removes CBC entirely.
- If CBC must be used, implement decryption in constant time: process all blocks, compute the MAC over all possible padding positions, and use a single uniform error path.
- Avoid early returns or branches that depend on secret-derived padding values.
- Use established, patched TLS libraries rather than custom record-processing code.

## Mitigation and incident response

- Apply the vendor patch that makes CBC record processing constant-time, or disable CBC cipher suites immediately.
- Move to TLS 1.3 where possible.
- Treat sensitive data transmitted over affected CBC connections as potentially exposed, especially if an active attacker was positioned on the path.
- Rotate session credentials and cookies for high-value sessions.
- Verify the fix with local timing tests and confirm that AEAD suites are preferred.
- Review other protocol implementations for similar MAC-then-encrypt structures.

## Current relevance and practicality

Lucky Thirteen is not practical against TLS 1.3, which uses AEAD only, and it is mitigated in current TLS 1.2 libraries that implement constant-time record processing. It remains relevant for legacy systems and as a cautionary example of how tiny timing differences can leak cryptographic secrets.

The attack is a classic demonstration of the gap between theoretical security and implementation reality. CBC with MAC-then-encrypt can be implemented securely only with great care, which is one reason modern protocols standardize on AEAD. Related implementation attacks are covered in [[Timing-Attacks]] and [[BEAST]].

## Related attacks

- [[BEAST]] also targets CBC in TLS, but through predictable IVs rather than timing.
- [[POODLE]] exploits SSLv3 padding in a related way.
- [[Timing-Attacks]] explains the measurement technique.
- [[Padding-Oracle-Vulnerabilities]] covers the general oracle family.
- [[Heartbleed]] is another implementation-level TLS flaw.

## References

- AlFardan, N. J. and Paterson, K. G. "Lucky Thirteen: Breaking the TLS and DTLS Record Protocols." IEEE Symposium on Security and Privacy, 2013. https://doi.org/10.1109/SP.2013.42. Accessed 2026-11-24.
- NIST. "CVE-2013-0169 Detail." National Vulnerability Database, 2013. https://nvd.nist.gov/vuln/detail/CVE-2013-0169. Accessed 2026-11-24.
- Dierks, T. and Rescorla, E. "RFC 5246: The Transport Layer Security (TLS) Protocol Version 1.2." IETF, 2008. https://www.rfc-editor.org/rfc/rfc5246. Accessed 2026-11-24.
- Vaudenay, S. "Security Flaws Induced by CBC Padding: Applications to SSL, IPSEC, WTLS." EUROCRYPT 2002, 2002. https://doi.org/10.1007/3-540-46035-7_36. Accessed 2026-11-24.
- Rescorla, E. "RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3." IETF, 2018. https://www.rfc-editor.org/rfc/rfc8446. Accessed 2026-11-24.
