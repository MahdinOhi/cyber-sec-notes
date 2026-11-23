---
title: POODLE Attack
aliases:
  - Padding Oracle On Downgraded Legacy Encryption
  - CVE-2014-3566
tags:
  - cryptography
  - attacks
  - TLS
  - padding-oracle
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# POODLE Attack

> [!info]+ Key idea
>
> POODLE, the Padding Oracle On Downgraded Legacy Encryption attack, exploited SSLv3's weak CBC padding. Because SSLv3 did not verify the bytes of the padding and browsers would fall back to SSLv3 when TLS failed, an attacker could downgrade a connection and then decrypt one byte of plaintext at a time by manipulating padding and watching whether the connection continued.

> [!note]+ Attack class
>
> This is a protocol weakness in SSLv3 combined with a downgrade path, not a break of modern TLS or of the block cipher. SSLv3 is obsolete and disabled in current software, so POODLE is historical but important as an example of downgrade plus padding-oracle composition.

## Definition and overview

SSLv3 used CBC encryption with a padding scheme that had a critical weakness: it checked only the last padding byte, which indicated the padding length, and did not verify the values of the other padding bytes. A MAC-then-encrypt construction was used, so a record with a valid padding length would pass to MAC verification, while an invalid one would fail earlier.

POODLE, published by Bodo Möller, Thai Duong, and Krzysztof Kotowicz of Google in 2014, combined two facts. First, SSLv3's padding was exploitable as an oracle. Second, many browsers and servers still supported SSLv3 and would fall back to it when a TLS handshake failed, which an attacker could trigger. Once on SSLv3, the attacker could repeatedly adjust a record's last block so that a chosen plaintext byte landed in the padding position. If the resulting padding was accepted, the connection continued, revealing that the guessed plaintext byte had the value needed to form valid padding.

Because the last byte of an SSLv3 CBC block is used as the padding length, the attacker can only learn bytes that happen to land in that position. By shifting the record boundary, the attacker can move different secret bytes into position and recover them one at a time. Each byte requires on average 256 attempts.

## History

POODLE was disclosed in October 2014 with the advisory "This POODLE Bites: Exploiting the SSL 3.0 Fallback" and assigned CVE-2014-3566. It showed that a protocol considered obsolete but still widely enabled for compatibility was actively dangerous.

The immediate mitigations were to disable SSLv3 on servers and clients and to implement TLS_FALLBACK_SCSV, defined in RFC 7507, which prevents a client's fallback to a lower version from being accepted when the server supports a higher one. Browsers removed SSLv3 support entirely in the following years. TLS 1.3 does not include SSLv3 or any of the affected constructions.

A variant called POODLE against TLS was also discussed, relating to how some TLS implementations handled padding, but the primary and widely exploited issue was SSLv3.

## Target and affected systems

The target is SSLv3 with CBC cipher suites, reached through fallback:

- Servers that still accept SSLv3 connections.
- Clients that fall back to SSLv3 after a failed TLS handshake.
- Any implementation whose SSLv3 CBC padding checks only the final padding byte.
- Systems where an attacker can trigger handshake failures to force fallback.

TLS 1.0, 1.1, 1.2, and 1.3 connections that do not fall back to SSLv3 are not affected by the classic POODLE attack. TLS 1.3 is entirely immune.

## Conditions required for the attack

POODLE needs:

- SSLv3 enabled on both client and server, or at least accepted by the server.
- An attacker able to trigger handshake failures so the client falls back to SSLv3.
- A CBC cipher suite under SSLv3.
- An attacker on-path who can modify encrypted records and observe whether the connection continues or fails.
- A secret whose bytes can be moved into the last block position by controlling record boundaries, such as a session cookie.

If SSLv3 is disabled or fallback is prevented, the attack cannot start.

## Attacker capabilities and prerequisites

The attacker needs an active man-in-the-middle position to force the downgrade and manipulate records. It must be able to cause the client to retry with SSLv3, modify the encrypted record so that a chosen ciphertext block replaces the last block, and observe whether the server accepts the record or closes the connection.

The attacker does not need keys and does not break the cipher. The attack requires many connections, roughly 256 requests per recovered byte on average, and works on whichever secret bytes can be positioned in the final block.

## Technical and mathematical foundation

SSLv3 CBC padding works as follows. Before encryption, the sender appends padding so the total length is a multiple of the block size. The last byte of the padding contains the padding length, and unlike later TLS versions, SSLv3 did not specify or check the values of the other padding bytes. The receiver looks at the final byte, removes that many bytes, and checks the MAC.

The attack exploits CBC's block structure. In CBC decryption, the plaintext of a block is the decrypted ciphertext XOR the previous ciphertext block. If an attacker replaces the last ciphertext block of a record with an earlier ciphertext block that contains a known plaintext block position, the resulting final plaintext block is predictable except for one byte of secret. Specifically, the attacker can arrange that the last byte of the final plaintext block equals the XOR of a known value with the secret byte they want to learn.

If that resulting last byte happens to equal the padding length that SSLv3 will accept, the record passes the padding check and the MAC is evaluated. If it does not, the record fails early. Since the attacker can vary the known value, they can try all 256 possibilities for the secret byte until the connection continues. At that point, the accepted value reveals the secret byte.

The core algebraic relation for the final block is that the attacker chooses a ciphertext block C such that the decrypted plaintext's last byte equals the accepted padding value. Because the previous ciphertext block is known and the secret byte is fixed, the attacker can solve for the needed ciphertext by trying values and observing acceptance.

The weakness is that the padding check accepts a broad range of plaintext values as valid padding, creating an oracle. This is the same general idea as [[Bleichenbacher-Attack]] but applied to a symmetric CBC padding format. Related material is in [[Padding-Oracle-Vulnerabilities]] and the conceptual cousins [[Lucky-Thirteen]] and [[BEAST]].

## Attack mechanism

The mechanism is downgrade, then padding manipulation with an acceptance oracle.

```mermaid
flowchart TD
    A["Attacker blocks TLS handshakes"] --> B["Client falls back to SSLv3"]
    B --> C["Attacker captures CBC record with secret"]
    C --> D["Replace last block to target one secret byte"]
    D --> E{"Connection continues?"}
    E -->|"yes"| F["Guess accepted, secret byte revealed"]
    E -->|"no"| D
    F --> G["Shift boundary and repeat for next byte"]
```

The two stages are essential. Without the downgrade, SSLv3 is not used; without the padding weakness, the manipulated record would not create a usable oracle.

## Step-by-step conceptual demonstration

Conceptual walkthrough using an authorized lab framing:

1. The attacker interferes with the initial TLS handshake so the client retries with SSLv3.
2. The victim sends a request containing a cookie encrypted under SSLv3 CBC.
3. The attacker captures a record and identifies the ciphertext block containing the target cookie byte.
4. The attacker replaces the record's final ciphertext block with a chosen block so that the final plaintext byte becomes a function of the guessed secret byte.
5. The attacker tries different known values, effectively guessing the secret byte, and sends the modified record.
6. If the server continues the connection, the padding was accepted, meaning the guess produced a valid padding length, revealing the secret byte.
7. By adjusting the request length, the attacker moves the next secret byte into the final block and repeats.
8. After about 256 attempts per byte on average, the cookie is recovered.
9. With SSLv3 disabled or TLS_FALLBACK_SCSV in place, step 1 fails and the attack never starts.

For a local educational lab, build a toy model of SSLv3-style padding that accepts any final byte as a length and show how an attacker can learn a hidden byte by trying values until the record is accepted. Use locally generated data and label the model as educational, not a real SSLv3 implementation.

## Impact

- Theft of session cookies and credentials from downgraded connections.
- Session hijacking and unauthorized access.
- Demonstration that obsolete protocol support can compromise modern users through fallback.
- Operational cost of emergency disabling of SSLv3 across large infrastructures.
- Erosion of confidence in fallback mechanisms as a compatibility strategy.

The attack is limited to secrets that can be positioned in the target block and to connections that can be downgraded.

## Detection

- Monitor for SSLv3 usage in network traffic and configuration scans; any SSLv3 connection is suspicious in a modern environment.
- Look for repeated failed TLS handshakes followed by an SSLv3 connection from the same client, which is the downgrade signature.
- Verify that TLS_FALLBACK_SCSV is supported by clients and honored by servers.
- Alert on many similar requests with manipulated trailing ciphertext blocks.
- Use external scanners to confirm SSLv3 is disabled everywhere.

## Prevention

- Disable SSLv3 entirely on all servers and clients.
- Implement TLS_FALLBACK_SCSV so a fallback connection is rejected when the server supports a higher version.
- Remove fallback behavior from clients where possible, preferring failure over retrying weaker protocols.
- Use TLS 1.3, which has no CBC, no SSLv3, and authenticated negotiation with downgrade detection.
- Disable CBC cipher suites in TLS 1.2 where they are not needed.
- Follow the configuration guidance in [[TLS-Misconfiguration]] and [[Downgrade-Attacks-Crypto]].

## Mitigation and incident response

- Disable SSLv3 immediately and verify with a scanner that it is no longer accepted.
- Deploy TLS_FALLBACK_SCSV support on clients and servers.
- Treat cookies and credentials transmitted over SSLv3 during the exposure window as compromised and rotate them.
- Force re-authentication for affected sessions.
- Audit configuration management for other legacy protocol support that could enable similar downgrade chains.
- Update clients to modern versions that do not fall back to obsolete protocols.

## Current relevance and practicality

POODLE is not practical against modern configurations. SSLv3 is disabled by default in current browsers and servers, TLS_FALLBACK_SCSV and TLS 1.3 downgrade protection prevent forced fallback, and TLS 1.3 has no CBC. It remains relevant historically as a clear example of composing a downgrade with a padding oracle, and as a reminder that obsolete protocol support is a liability rather than a convenience.

The attack connects the themes of [[Downgrade-Attacks-Crypto]] and [[Lucky-Thirteen]], showing how protocol and implementation weaknesses combine.

## Related attacks

- [[Downgrade-Attacks-Crypto]] is the first stage that makes POODLE possible.
- [[Lucky-Thirteen]] is a timing-based padding side channel in TLS CBC.
- [[BEAST]] is another CBC attack enabled by TLS 1.0 design.
- [[Bleichenbacher-Attack]] is the analogous padding oracle in RSA.
- [[Weak-Cipher-Suite-Negotiation]] can leave CBC suites available.

## References

- Möller, B., Duong, T. and Kotowicz, K. "This POODLE Bites: Exploiting the SSL 3.0 Fallback." Google Security Advisory, 2014. https://www.openssl.org/~bodo/ssl-poodle.pdf. Accessed 2026-11-24.
- NIST. "CVE-2014-3566 Detail." National Vulnerability Database, 2014. https://nvd.nist.gov/vuln/detail/CVE-2014-3566. Accessed 2026-11-24.
- Rescorla, E. and Schoenwaelder, J. "RFC 7507: TLS Fallback Signaling Cipher Suite Value for Preventing Protocol Downgrade Attacks." IETF, 2015. https://www.rfc-editor.org/rfc/rfc7507. Accessed 2026-11-24.
- Rescorla, E. "RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3." IETF, 2018. https://www.rfc-editor.org/rfc/rfc8446. Accessed 2026-11-24.
- Turner, S. and Polk, T. "RFC 6176: Prohibiting Secure Sockets Layer (SSL) Version 2.0." IETF, 2011. https://www.rfc-editor.org/rfc/rfc6176. Accessed 2026-11-24.
