---
title: CRIME and BREACH Attacks
aliases:
  - CRIME attack
  - BREACH attack
  - Compression side channel
tags:
  - cryptography
  - attacks
  - TLS
  - side-channel
  - compression
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# CRIME and BREACH Attacks

> [!info]+ Key idea
>
> CRIME and BREACH are compression side-channel attacks. When a secret and attacker-chosen data are compressed together before encryption, the compressed length depends on how similar they are. An attacker who can inject chosen text and observe the ciphertext length can guess the secret byte by byte: a correct guess compresses better and produces a shorter result. Neither attack breaks the cipher.

> [!note]+ Attack class
>
> These are side-channel attacks against the combination of compression and encryption, not mathematical breaks. CRIME targeted TLS-level compression; BREACH moved the same idea to HTTP-level compression. TLS 1.3 forbids TLS compression, but BREACH remains relevant wherever HTTP gzip is used with reflected secrets.

## Definition and overview

Compression removes redundancy. If an attacker can cause a secret value and a chosen value to appear in the same compressed stream, then a correct guess of the secret will make the chosen value redundant, and the compressed output will be shorter. Because encryption preserves length, the ciphertext length reveals the compressed length. This is the side channel.

CRIME, the Compression Ratio Info-leak Made Easy attack, was presented by Thai Duong and Juliano Rizzo in 2012. It exploited TLS compression, a feature that compressed application data before encryption. The attacker induced the victim's browser to send requests containing both a guessed secret and attacker-controlled data, then observed the length of the resulting TLS records.

BREACH, Browser Reconnaissance and Exfiltration via Adaptive Compression of Hypertext, presented by Yoel Gluck, Neal Harris, and Anthony Klein in 2013, applied the same principle to HTTP-level compression such as gzip. Even after TLS compression was disabled, web servers still compressed HTTP responses, and if a secret such as a CSRF token was reflected in the response body along with attacker-controlled input, the length leak remained.

Both attacks recover secrets gradually, one or a few bytes at a time, by trying guesses and observing length differences.

## History

CRIME was demonstrated in 2012 and assigned CVE-2012-4929. It showed that TLS compression, which had been standardized for bandwidth savings, was dangerous in a setting where an attacker could control part of the plaintext. Browsers and servers responded by disabling TLS compression. RFC 7525 and later guidance recommended turning it off, and TLS 1.3 prohibits it entirely.

BREACH in 2013 showed that disabling TLS compression was insufficient because web applications routinely compressed HTTP responses. If a page reflected a secret token and also echoed attacker input, gzip compression created the same dependency on content. BREACH was assigned CVE-2013-3587. Mitigations included disabling HTTP compression for sensitive responses, randomizing tokens per request, and adding random padding to responses to obscure length.

The two attacks are a good example of how a defense at one layer can be bypassed by moving the side channel to another layer.

## Target and affected systems

CRIME targets TLS compression:

- TLS 1.0, 1.1, and 1.2 connections with TLS compression negotiated.
- Clients that allow script to place chosen data next to secrets in requests.

BREACH targets HTTP compression:

- Web applications using gzip or deflate compression on responses.
- Pages that reflect a secret, such as a CSRF token, in the response body.
- Pages that echo attacker-controlled input in the same compressed response.

Systems that do not compress data containing both secrets and attacker-controlled input are not affected. TLS 1.3 is immune to CRIME because it forbids TLS compression, but it does not protect against BREACH, which operates at the HTTP layer above TLS.

## Conditions required for the attack

Both attacks need:

- Compression applied to data that contains a secret and attacker-influenced content.
- The ability to send many requests with slightly different guesses.
- The ability to observe the length of the compressed, encrypted result.
- A secret that remains stable across requests, or that can be recovered before it changes.
- Some knowledge of the surrounding format so the guess can be aligned with the secret.

For CRIME, the compression happens at the TLS record layer. For BREACH, it happens in the HTTP response. The required condition is the same: content from two sources sharing one compression context, with one source controlled by the attacker.

## Attacker capabilities and prerequisites

The attacker needs to induce the victim's browser to make many requests with attacker-chosen content while carrying a secret such as a cookie or CSRF token. Historically this was done with JavaScript and same-origin techniques. The attacker also needs to observe ciphertext lengths, which is possible from a network position.

The attacker does not need keys, does not break encryption, and does not need to decrypt anything. It only measures lengths. The work is in crafting requests and correlating lengths with guesses.

## Technical and mathematical foundation

Compression algorithms such as DEFLATE replace repeated strings with short references. If the plaintext contains the string "token=abc123" and the attacker supplies the guess "token=abc", the compressor can encode the repeated portion efficiently. A correct guess shares a longer prefix with the secret and therefore produces a shorter output than an incorrect guess.

The information-theoretic view is that compression maps variable-length plaintexts to variable-length ciphertexts, and the length becomes a function of the content. Encryption hides the content but normally preserves length, so the length channel survives. Formally, the attacker observes the length of the ciphertext, which is a deterministic function of the length of the compressed plaintext, which in turn depends on how much of the attacker's guess matches the secret.

The attack procedure is a form of binary or byte-wise search. For a guess of the next secret byte, the attacker observes the compressed length. If the guess is correct, the shared prefix is longer and the output is shorter. By trying candidate bytes and comparing lengths, the attacker identifies the correct byte and moves on.

CRIME's compressed context is the TLS record. BREACH's compressed context is the HTTP response body. In both cases, the critical mistake is compressing data from different trust domains together. A defense that works is to ensure that secrets are never compressed together with attacker-controlled input, or to pad responses to a constant length so that no length information leaks.

This side channel is conceptually similar to [[BEAST]] in that the attacker injects chosen plaintext next to a secret, but the observed property is length rather than ciphertext equality.

## Attack mechanism

The mechanism is guess, compress, measure, repeat.

```mermaid
flowchart TD
    A["Attacker injects guessed string alongside secret"] --> B["Server compresses combined data"]
    B --> C["Encryption preserves compressed length"]
    C --> D["Attacker observes ciphertext length"]
    D --> E{"Length smaller than for other guesses?"}
    E -->|"yes"| F["Guess likely correct"]
    E -->|"no"| A
    F --> G["Fix byte and guess next byte"]
    G --> A
```

The loop recovers one byte at a time. Because compression rewards matching prefixes, each correct byte gives a measurable length reduction.

## Step-by-step conceptual demonstration

A conceptual BREACH-style demonstration:

1. A web page reflected a CSRF token in its compressed response and also echoed an attacker-supplied query parameter.
2. The attacker sends a request with the parameter set to a guessed prefix of the token.
3. The server compresses the response, which now contains both the real token and the guessed prefix.
4. If the guess is correct, the compressor replaces the repeated prefix with a short reference, making the response smaller.
5. The attacker measures the encrypted response length over the network and records it.
6. The attacker tries all plausible next bytes and keeps the one producing the smallest response.
7. Repeating this process recovers the token byte by byte, after which the attacker can forge requests.
8. If the server disables compression for that response, or adds random padding to make all lengths equal, the length signal disappears.

For a local educational lab, create a small Python function that compresses a fixed secret concatenated with a guess using zlib, and print the compressed length for correct and incorrect guesses. This demonstrates the length difference without any network or encryption. Label it educational and use a generated dummy secret.

## Impact

- Theft of session cookies and CSRF tokens, enabling session hijacking and cross-site request forgery.
- Leakage of other secrets reflected in compressed responses, such as anti-CSRF nonces or personalized data.
- Loss of confidentiality without any weakness in the encryption algorithm.
- Need to disable compression or redesign applications, which can affect performance.
- Persistence of BREACH even after TLS compression is disabled, because it lives at the application layer.

## Detection

- Check whether TLS compression is negotiated on TLS 1.2 and earlier connections.
- Test whether sensitive responses are compressed and whether they reflect attacker-controlled input.
- Monitor for many similar requests with varying parameter values from a single source, which may indicate byte-by-byte guessing.
- Review server configuration for gzip or deflate applied to dynamic pages containing tokens.
- Use automated scanners that test for compression side channels in web applications.

## Prevention

For CRIME:

- Disable TLS compression entirely; TLS 1.3 does this by specification.
- Prefer TLS 1.3 and follow RFC 7525 and RFC 9325 guidance.

For BREACH:

- Disable HTTP compression for responses that contain secrets, especially those that reflect user input.
- Ensure secrets are not present in the same compressed context as attacker-controlled data.
- Mask or randomize CSRF tokens per response so a captured token is not reusable.
- Add random padding to compressed responses to hide true lengths, though this has bandwidth costs.
- Separate secrets from reflected content so they are never compressed together.

General:

- Treat compression as a potential side channel whenever data from different trust levels is combined.
- Avoid compressing already-encrypted data for security purposes; compression must happen before encryption to help, which is exactly what creates this risk.

## Mitigation and incident response

- Disable TLS compression immediately if it is still enabled.
- Disable HTTP compression for sensitive endpoints until the application can be redesigned.
- Rotate any tokens or cookies that may have been recovered and invalidate active sessions.
- Rework pages so secrets are not reflected alongside user input in a compressed response.
- Add regression tests that assert sensitive responses are not compressible with attacker input.
- Review other endpoints that combine secrets and user-controlled content.

## Current relevance and practicality

CRIME is not practical against modern TLS 1.3, which forbids TLS compression, and TLS compression has been disabled in mainstream browsers for years. BREACH remains practical against web applications that compress responses containing secrets and reflecting user input, even over TLS 1.3, because HTTP compression is an application-layer feature.

The two attacks are a durable lesson: encryption does not automatically hide everything about plaintext, and length is a powerful side channel. They connect to the broader side-channel themes in [[Side-Channel-Attacks]] and to the specific CBC attacks in [[BEAST]] and [[Lucky-Thirteen]].

## Related attacks

- [[BEAST]] uses chosen plaintext against CBC but observes ciphertext equality rather than length.
- [[Lucky-Thirteen]] is a timing side channel in CBC padding.
- [[POODLE]] exploits SSLv3 padding after a downgrade.
- [[Downgrade-Attacks-Crypto]] can enable older compression-capable protocol versions.

## References

- Duong, T. and Rizzo, J. "CRIME: Compression Ratio Info-leak Made Easy." 2012. https://nvd.nist.gov/vuln/detail/CVE-2012-4929. Accessed 2026-11-24.
- Gluck, Y., Harris, N. and Klein, A. "BREACH: Reviving the CRIME Attack." 2013. https://www.breachattack.com/. Accessed 2026-11-24.
- NIST. "CVE-2013-3587 Detail." National Vulnerability Database, 2013. https://nvd.nist.gov/vuln/detail/CVE-2013-3587. Accessed 2026-11-24.
- Rescorla, E. "RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3." IETF, 2018. https://www.rfc-editor.org/rfc/rfc8446. Accessed 2026-11-24.
- Sheffer, Y. and Holz, R. "RFC 7525: Recommendations for Secure Use of Transport Layer Security and Datagram Transport Layer Security." IETF, 2015. https://www.rfc-editor.org/rfc/rfc7525. Accessed 2026-11-24.
