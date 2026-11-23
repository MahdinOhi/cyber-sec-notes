---
title: TLS 1.2
aliases:
  - RFC 5246
  - TLS v1.2
tags:
  - cryptography
  - protocols
  - tls
type: protocol
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# TLS 1.2

> [!info]+ Key idea
>
> TLS 1.2 is the previous generation of the protocol. Its cryptographic core is a flexible cipher-suite negotiation, a custom HMAC-based PRF, and a master secret from which working keys are derived. It remains safe when configured carefully, but its design contains the options that TLS 1.3 removed.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. Scope and Status

This note describes the cryptographic mechanics of TLS 1.2, standardized in RFC 5246 in 2008, with later updates relevant to security. The general TLS overview remains in [[TLS]], and the modern redesign is in [[TLS-1.3]]. RFC 9325 requires implementations to support TLS 1.2 and says it is as safe as TLS 1.3 when its recommendations are followed, but TLS 1.3 must be preferred when available.

---

## 2. Cipher Suites

A TLS 1.2 cipher suite is a single 16-bit value that bundles four choices. The name format is:

```text
TLS_<key exchange>_<authentication>_WITH_<encryption>_<MAC>
```

Examples:

- `TLS_RSA_WITH_AES_128_CBC_SHA`: static RSA key transport, AES-128 in CBC mode, HMAC-SHA1.
- `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256`: ephemeral ECDH, RSA signatures, AES-128-GCM, SHA-256 for the PRF.

The combination determines both the handshake and the record protection. This bundling caused a combinatorial explosion of suites and made weak combinations selectable.

RFC 9325 recommends ECDHE with RSA or ECDSA and AES-GCM with SHA-256 or SHA-384. It says implementations should not negotiate static RSA, static DH, or CBC suites without the encrypt_then_mac extension. CBC suites are vulnerable to padding-oracle attacks such as Lucky Thirteen if implemented imperfectly.

---

## 3. The Handshake at Message Level

```mermaid
sequenceDiagram
    participant C as "Client"
    participant S as "Server"
    C->>S: "ClientHello with version cipher suites and extensions"
    S->>C: "ServerHello with chosen suite"
    S->>C: "Certificate"
    S->>C: "ServerKeyExchange with signature for ephemeral suites"
    S->>C: "CertificateRequest optional"
    S->>C: "ServerHelloDone"
    C->>S: "ClientKeyExchange"
    C->>S: "CertificateVerify optional"
    C->>S: "ChangeCipherSpec"
    C->>S: "Finished"
    S->>C: "ChangeCipherSpec"
    S->>C: "Finished"
    Note over C,S: "Application data protected with master secret keys"
```

The distinguishing features compared with TLS 1.3 are the separate ServerKeyExchange and ServerHelloDone messages, the ChangeCipherSpec signal, and the fact that the certificate is sent in cleartext.

ServerKeyExchange carries the server's ephemeral DH or ECDH parameters and a signature over the client random, server random, and those parameters. This signature binds the key exchange to the server identity and both nonces. Static RSA suites omit ServerKeyExchange because the client simply encrypts the premaster secret to the server's RSA public key. That omission is why downgrade protection is weaker for static RSA.

ChangeCipherSpec is a one-byte protocol message that tells the receiver that subsequent records will be protected with the negotiated keys. It is redundant in TLS 1.3 and retained only as a compatibility artifact.

---

## 4. Premaster Secret and Master Secret

In TLS 1.2 the client generates a 48-byte premaster secret.

- For static RSA, the client generates 46 random bytes plus a two-byte version and encrypts them with the server's RSA public key using PKCS#1 v1.5 padding. Bleichenbacher-style attacks targeted this padding.
- For DHE or ECDHE, the premaster secret is the DH shared value, converted to a byte string.

Both sides then compute the master secret with the TLS PRF:

$$
\text{master\_secret} =
\text{PRF}(\text{premaster}, \text{''master secret''},
\text{ClientHello.random} \| \text{ServerHello.random})[0..47]
$$

The PRF is defined using HMAC with the negotiated hash, typically SHA-256. It uses two seeds and an iterative expansion based on the function:

$$
\text{P\_hash}(\text{secret}, \text{seed}) =
\text{HMAC}_{\text{secret}}(\text{seed}) \|
\text{HMAC}_{\text{secret}}(\text{P\_hash}(\text{secret}, \text{seed})) \|
\cdots
$$

$$
\text{PRF}(\text{secret}, \text{label}, \text{seed}) =
\text{P\_hash}(\text{secret}, \text{label} \| \text{seed})
$$

This construction is a predecessor of HKDF. TLS 1.3 replaced it because HKDF has a cleaner analysis and better key separation through explicit labels. See [[HKDF-in-TLS]].

---

## 5. Key Block and Working Keys

TLS 1.2 derives a single key block from the master secret:

$$
\text{key\_block} =
\text{PRF}(\text{master\_secret}, \text{''key expansion''},
\text{ServerHello.random} \| \text{ClientHello.random})
$$

The block is split into a client write MAC key, a server write MAC key, a client write key, a server write key, and initialization vectors where needed. The order is fixed so both sides agree without signalling.

For AEAD suites such as AES-GCM, separate MAC keys are not used; the nonce is constructed from a 4-byte fixed IV from the key block plus an 8-byte explicit nonce that varies per record. RFC 9325 and the analysis behind it recommend limits on record counts to avoid nonce reuse. For CBC suites, the MAC and encryption are separate, and the encrypt-then-mac extension should be negotiated.

> [!warning]+ Legacy construction
>
> The TLS 1.2 PRF and key block are not insecure by themselves, but they lack the labelled separation of HKDF. Do not reuse this design in new protocols. Study it to understand TLS 1.3's improvements.

---

## 6. Finished and Key Confirmation

The Finished message contains 12 bytes of verify_data:

$$
\text{verify\_data} =
\text{PRF}(\text{master\_secret}, \text{label},
\text{Transcript-Hash}(\text{handshake messages}))[0..11]
$$

The label is "client finished" or "server finished" depending on the sender. The transcript hash covers all handshake messages up to but not including Finished, with the CertificateVerify message included when present.

Because the master secret depends on the premaster secret and both randoms, a different transcript produces different verify_data. This is the key-confirmation and transcript-integrity step, the same conceptual role as the TLS 1.3 Finished message described in [[Finished-Messages]].

---

## 7. Certificate Validation

TLS 1.2 uses X.509 certificates and the validation rules in RFC 5280. The client checks the chain, validity dates, intended use, and hostname. TLS 1.2 did not require the certificate to be encrypted, so an observer sees the certificate and its subject names. TLS 1.3 encrypts it; see [[Certificate-Exchange]] and [[Certificate-Verification]].

TLS 1.2 also supports certificate status requests through OCSP stapling, an extension updated by later RFCs. Revocation behavior is deployment-specific and RFC 9325 discusses it.

---

## 8. Renegotiation and Session Resumption

TLS 1.2 supports renegotiation, a new handshake inside an existing connection. It was needed when a server wanted client authentication only after seeing the request. Renegotiation caused the CVE-2009-3555 plaintext injection attack and the later triple-handshake attack. RFC 9325 requires the renegotiation_info extension and extended_master_secret for TLS 1.2 implementations.

Session resumption in TLS 1.2 uses either session identifiers with server-side state or session tickets as specified in RFC 5077. A resumed handshake skips certificate exchange and reuses the master secret. TLS 1.3 replaced both mechanisms with PSKs derived from the resumption master secret; see [[Session-Resumption]].

RFC 9325 recommends rotating ticket-encryption keys regularly and limiting ticket validity, because a long-lived ticket key negates the forward secrecy of the original session.

---

## 9. Configuration Guidance

A secure TLS 1.2 configuration, according to RFC 9325, uses:

- TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256,
- TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384,
- TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256,
- TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384.

In OpenSSL cipher-string notation, a modern TLS 1.2 policy might be:

```bash
openssl ciphers -v 'ECDHE+AESGCM:!aNULL:!MD5:!DSS'
```

Objective: list cipher suites that provide ephemeral key exchange and AEAD. Dependencies: OpenSSL 3.x. Expected output: a list of ECDHE with AES-GCM suites. This command only lists locally available suites; it does not configure a server. Verify exact syntax with local documentation. Illustrative, not executed here.

---

## 10. Summary

TLS 1.2 introduced AEAD and stronger hashes but kept a large, flexible option space. Its PRF, key block, and Finished construction are the direct ancestors of TLS 1.3's HKDF schedule. Its static key transport, renegotiation, and legacy resumption produced most of the attacks that motivated the redesign. [[SSL-and-TLS-History]] explains the incidents, and [[TLS-1.3]] shows the resulting protocol.

---

## 11. Frequently Asked Questions

Is TLS 1.2 still safe? Yes, when configured according to RFC 9325: AEAD suites with ephemeral key exchange, no legacy versions, and proper extensions. RFC 9325 requires support for TLS 1.2 and says it is as safe as TLS 1.3 under those conditions.

Why was static RSA removed in TLS 1.3? Because encrypting the premaster secret under a long-term key provides no forward secrecy and enables Bleichenbacher-style oracle attacks.

What does ServerKeyExchange prove? It carries the server's ephemeral DH parameters and a signature over them and both randoms, binding the exchange to the server identity.

Why is ChangeCipherSpec needed? It signals the switch to protected records. TLS 1.3 removed it except as a middlebox compatibility artifact.

What is extended_master_secret? RFC 7627 fixes the triple-handshake problem by binding the master secret to the handshake transcript. RFC 9325 requires it for TLS 1.2 implementations.

Can TLS 1.2 use 0-RTT? No. That feature is unique to TLS 1.3 and carries explicit security trade-offs.

How many bytes is verify_data? Twelve for TLS 1.2, compared with the full hash length in TLS 1.3.

---

## 12. Review Questions

1. Write the master secret derivation. PRF(premaster, "master secret", ClientHello.random || ServerHello.random) truncated to 48 bytes.

2. Which four choices are bundled in a TLS 1.2 cipher suite? Key exchange, authentication, encryption, and MAC.

3. Which 1.2 feature was replaced by KeyUpdate in 1.3? Renegotiation.

4. What does RFC 9325 recommend about TLS 1.2 CBC suites? Avoid them unless encrypt_then_mac is negotiated.

5. Why did compression get removed? CRIME-style attacks exploited it.

---

## 13. Security Analysis

TLS 1.2's flexibility is its main weakness. Every negotiable option is a potential downgrade target, and every legacy mechanism adds implementation paths that can be attacked. The protocol itself is sound when configured strictly; the attacks in [[SSL-and-TLS-History]] exploit corners of the option space.

The PRF and key block are adequate but less structured than HKDF. Key separation depends on fixed positions in a single block rather than labelled expansions, which makes mistakes more likely. TLS 1.3 addressed this directly.

For deployments that cannot move to TLS 1.3, the priorities are: disable old versions, prefer ECDHE with AES-GCM, require renegotiation_info and extended_master_secret, rotate tickets, and patch libraries. [[TLS-Configuration-and-Testing]] shows how to verify these choices locally.

---

## References

- [RFC 5246: The Transport Layer Security (TLS) Protocol Version 1.2](https://www.rfc-editor.org/rfc/rfc5246) — IETF, 2008. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 9325: Recommendations for Secure Use of Transport Layer Security and Datagram Transport Layer Security](https://www.rfc-editor.org/rfc/rfc9325) — IETF, 2022. Accessed 2026-11-24.
- [RFC 5077: Transport Layer Security Session Resumption Without Server-Side State](https://www.rfc-editor.org/rfc/rfc5077) — IETF, 2008. Accessed 2026-11-24.
- [RFC 7627: Session Hash and Extended Master Secret Extension](https://www.rfc-editor.org/rfc/rfc7627) — IETF, 2015. Accessed 2026-11-24.
- [NIST SP 800-52 Rev. 2: Guidelines for the Selection, Configuration, and Use of Transport Layer Security Implementations](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-52r2.pdf) — NIST, 2019. Accessed 2026-11-24.
