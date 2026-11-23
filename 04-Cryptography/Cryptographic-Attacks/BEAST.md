---
title: BEAST Attack
aliases:
  - Browser Exploit Against SSL/TLS
  - CBC IV prediction attack
tags:
  - cryptography
  - attacks
  - TLS
  - CBC
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# BEAST Attack

> [!info]+ Key idea
>
> BEAST, the Browser Exploit Against SSL/TLS, was a 2011 attack against TLS 1.0 that exploited the predictable initialization vector of chained CBC records. Because the IV for one record is the last ciphertext block of the previous record, an attacker who can inject chosen plaintext next to a secret can guess secret bytes one at a time and check the guess by comparing ciphertext blocks.

> [!note]+ Attack class
>
> This is a protocol design weakness combined with a chosen-plaintext technique, not a break of AES. TLS 1.1 and later use a fresh random IV per record, and TLS 1.3 uses AEAD, so the attack path is gone.

## Definition and overview

In CBC mode, each plaintext block is XORed with the previous ciphertext block before encryption. The first block needs an initialization vector, or IV. In TLS 1.0 and SSLv3, the CBC IV for a record was not chosen freshly; it was taken from the last ciphertext block of the preceding record. This chaining across records made the IV predictable to anyone who observed traffic.

BEAST, presented by Thai Duong and Juliano Rizzo in 2011, turned this predictability into a plaintext recovery attack. The attacker needs the victim's browser to send chosen bytes adjacent to a secret, such as a session cookie, and to observe the resulting ciphertext. By aligning the secret and chosen data to block boundaries and making guesses, the attacker can determine the secret byte by byte.

The attack required a way to inject chosen plaintext into the encrypted request, historically done with JavaScript in a browser and a same-origin technique, and it required many requests. It was publicly demonstrated with a tool called BEAST and drove changes in browser and server behavior.

## History

BEAST was demonstrated in 2011 against TLS 1.0, which was the dominant protocol version at the time. The immediate mitigations were client-side and server-side record splitting, often called 1/n-1 splitting, in which a single byte is sent in its own record so that the following record gets a fresh, attacker-unpredictable IV. Browsers and servers adopted these workarounds.

The structural fix arrived in TLS 1.1, specified in RFC 4346, which required an explicit random IV for every record. TLS 1.2 continued this, and TLS 1.3 removed CBC entirely in favor of AEAD. As of 2026, TLS 1.0 is deprecated and essentially disabled in modern clients, so BEAST is mainly of historical and educational interest.

## Target and affected systems

The target is TLS 1.0 and SSLv3 CBC cipher suites with chained, predictable record IVs:

- TLS 1.0 implementations using CBC mode.
- Browsers that allow script-controlled data to be placed adjacent to sensitive cookies in a request.
- Servers that do not implement record splitting.
- Any protocol that reuses the final ciphertext block of one record as the IV of the next in a chosen-plaintext setting.

TLS 1.1, TLS 1.2 with proper per-record IVs, and all TLS 1.3 configurations are not affected by the classic BEAST attack.

## Conditions required for the attack

BEAST needs:

- A CBC cipher suite where the next record's IV is the previous record's last ciphertext block.
- The attacker must observe ciphertext on the connection.
- The attacker must be able to influence plaintext in the same record adjacent to the secret, so the secret byte and chosen byte fall in the same block under attacker control.
- The attacker must be able to cause many requests with slightly different guesses.
- The secret must be stable across requests, such as a cookie that does not change.

If the IV is random per record, or the attacker cannot place chosen plaintext next to the secret, the attack fails.

## Attacker capabilities and prerequisites

The attacker needs a network position to observe ciphertext, plus a way to inject chosen plaintext into the victim's encrypted requests. In the browser setting this was achieved with JavaScript that issued many requests with controlled content, combined with techniques to align the secret and chosen bytes within a block.

The attacker also needs to know or control the structure of the request so that the target secret byte lands in a predictable block position. The actual guessing is simple: try a candidate byte, check whether the resulting ciphertext matches the expected pattern, and keep the candidate that matches.

No key material is recovered. The attack reveals plaintext bytes, typically a cookie that can then be reused by the attacker.

## Technical and mathematical foundation

CBC encryption of a block uses

\[
C_i = E_K(P_i \oplus C_{i-1})
\]

where the first block uses an IV in place of the previous ciphertext. In TLS 1.0, the IV for record two was the last ciphertext block of record one. Since the attacker observes all ciphertext, the IV of the next record is known in advance.

The attack exploits CBC malleability and block alignment. If the attacker can place chosen bytes so that a secret byte X and a chosen byte G occupy the same plaintext block, the attacker can test a guess for X by constructing G appropriately and checking whether a resulting ciphertext block equals a known value. Because the IV is known, the attacker can compute the necessary relationships.

Consider a simplified view of one block. If the plaintext block contains unknown secret byte X and guessed byte G, the ciphertext block is the encryption of their combination with the known IV. By choosing G so that the block encrypts to a value the attacker can compare across guesses, the attacker gets a yes or no answer for the guess of X. Repeating for each byte position recovers the secret.

A more operational way to describe the original BEAST technique is that the attacker guesses a plaintext block, predicts the next record's IV from the previous ciphertext, and checks whether the produced ciphertext for the chosen plaintext matches the observed ciphertext. A match confirms the guess.

The core problem is that an IV must be unpredictable to the attacker in a chosen-plaintext setting. TLS 1.0 violated this across records. The fix in TLS 1.1 was to include an explicit random IV per record, making prediction impossible.

This is distinct from [[Lucky-Thirteen]], which exploits timing in padding checks rather than IV predictability. Both are CBC-related but attack different weaknesses.

## Attack mechanism

The mechanism is to align a secret with attacker-controlled bytes and brute-force one byte at a time.

```mermaid
flowchart TD
    A["Attacker observes last ciphertext block of record N"] --> B["Predicts IV for record N+1"]
    B --> C["Injects chosen bytes next to secret cookie"]
    C --> D["Guess a secret byte and compute expected ciphertext"]
    D --> E{"Observed ciphertext matches guess?"}
    E -->|"yes"| F["Byte confirmed, move to next byte"]
    E -->|"no"| D
    F --> G["Cookie recovered after repeating for all bytes"]
```

The diagram shows the byte-by-byte nature of the attack. Each guess is checked against observed ciphertext, and the predictable IV makes that check possible.

## Step-by-step conceptual demonstration

Conceptual demonstration of BEAST logic:

1. The victim browser has a session cookie that the attacker wants to recover.
2. The attacker runs script in a context that can issue many encrypted requests with controlled content and observes the resulting TLS records from a network position.
3. The attacker adjusts the request length so that the first unknown cookie byte and a chosen byte occupy the same CBC block.
4. The attacker reads the last ciphertext block of the previous record, which is the IV for the current record under TLS 1.0.
5. For each guess of the cookie byte, the attacker constructs the chosen plaintext so that the resulting ciphertext block would take a predicted value.
6. The attacker sends the request and compares the observed ciphertext block to the prediction.
7. When they match, the guess is correct; the attacker moves to the next byte and repeats.
8. After recovering the whole cookie, the attacker can reuse it to hijack the session.
9. With per-record random IVs, step 4 fails because the attacker cannot predict the IV, so the comparison gives no information.

For a local educational lab, demonstrate the principle with a toy CBC implementation in Python using AES from the `cryptography` library, first with an IV chained from the previous record and then with a fresh random IV. Show that knowing the previous ciphertext block lets the attacker compute relationships in the first case but not the second. Use locally generated keys and data only.

## Impact

- Theft of session cookies and other secrets from encrypted TLS 1.0 connections.
- Session hijacking and unauthorized access to accounts.
- Loss of confidentiality for any secret placed adjacent to attacker-controlled data in a CBC record.
- Historical loss of confidence in TLS 1.0, accelerating adoption of TLS 1.1 and later.

The attack does not reveal the encryption key and does not break AES. It reveals specific plaintext bytes under favorable conditions.

## Detection

- Detect use of TLS 1.0 and CBC cipher suites in network traffic and configuration scans.
- Look for patterns of many small, similarly structured requests from a single client, which may indicate byte-by-byte guessing.
- Monitor for unusual same-origin request patterns associated with known BEAST-style tooling.
- Verify that clients and servers apply record-splitting mitigations if old protocol versions must be tolerated.
- Prefer TLS 1.3, where the attack surface does not exist.

## Prevention

- Disable TLS 1.0 and SSLv3 entirely, and prefer TLS 1.3.
- Use AEAD cipher suites such as AES-GCM or ChaCha20-Poly1305, which do not use CBC.
- If TLS 1.0 cannot be retired immediately, implement 1/n-1 record splitting so the first record contains one byte and the following record receives an unpredictable IV.
- Ensure TLS 1.1 and later use a fresh random IV per record, as required by the specification.
- Avoid placing highly sensitive data adjacent to attacker-influenced content in encrypted records where old protocols are in use.

## Mitigation and incident response

- Disable TLS 1.0 and CBC suites on affected servers, and update clients to prefer modern versions.
- Where old clients must be supported, apply record splitting and isolate the legacy service.
- Treat cookies and tokens transmitted over vulnerable connections as potentially exposed and rotate them.
- Force re-authentication for high-value sessions that used TLS 1.0.
- Verify configuration with a TLS scanner and confirm that only approved versions and suites are available.

## Current relevance and practicality

BEAST is not practical against modern configurations. TLS 1.0 is deprecated and disabled by default in current browsers, TLS 1.1 and 1.2 use random per-record IVs, and TLS 1.3 uses AEAD. It remains relevant historically and as a clear illustration of why IVs must be unpredictable and why CBC is difficult to use correctly.

The attack also illustrates a broader pattern seen in [[CRIME-and-BREACH]]: when an attacker can inject chosen data next to a secret and observe some property of the ciphertext, secrets can leak byte by byte even without breaking encryption.

## Related attacks

- [[Lucky-Thirteen]] exploits CBC padding timing rather than IV predictability.
- [[POODLE]] exploits SSLv3 padding and often begins with a downgrade.
- [[CRIME-and-BREACH]] use compression side channels in a similar chosen-plaintext style.
- [[Downgrade-Attacks-Crypto]] can force victims onto the vulnerable TLS 1.0 path.

## References

- Duong, T. and Rizzo, J. "The BEAST Attack." Ekoparty Security Conference presentation, 2011. https://nvd.nist.gov/vuln/detail/CVE-2011-3389. Accessed 2026-11-24.
- Dierks, T. and Rescorla, E. "RFC 4346: The Transport Layer Security (TLS) Protocol Version 1.1." IETF, 2006. https://www.rfc-editor.org/rfc/rfc4346. Accessed 2026-11-24.
- Dierks, T. and Rescorla, E. "RFC 5246: The Transport Layer Security (TLS) Protocol Version 1.2." IETF, 2008. https://www.rfc-editor.org/rfc/rfc5246. Accessed 2026-11-24.
- Rescorla, E. "RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3." IETF, 2018. https://www.rfc-editor.org/rfc/rfc8446. Accessed 2026-11-24.
- Sheffer, Y., Holz, R. and Saint-Andre, P. "RFC 9325: Recommendations for Secure Use of TLS and DTLS." IETF, 2022. https://www.rfc-editor.org/rfc/rfc9325. Accessed 2026-11-24.
