---
title: Introduction to TLS from a Cryptographic Perspective
aliases:
  - TLS Cryptography
  - TLS for Cryptographers
tags:
  - cryptography
  - protocols
  - tls
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Introduction to TLS from a Cryptographic Perspective

> [!info]+ Key idea
>
> TLS is a secure-channel protocol whose cryptographic core is a handshake that authenticates peers, agrees on secrets, and derives separate keys for every direction and purpose. This module explains those mechanics at message level and deliberately leaves the general protocol overview, ports, and deployment context to [[TLS]].

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. Scope: What This Note Does and Does Not Cover

The vault already contains a full TLS protocol note at `01-Networking-Fundamentals/Protocols/TLS.md`, linked here as [[TLS]]. That note explains what TLS is, where it sits in the stack, which applications use it, its version history at a high level, and how to observe it with Wireshark.

This note and the ones that follow answer different questions.

- Which exact messages are exchanged, and in which order?
- How is each secret derived from the previous one?
- What does a signature actually sign?
- Why are there separate handshake and application traffic keys?
- How does the record layer construct its nonce and authenticate the header?
- Which attacks does each design choice prevent?

Read [[TLS]] first if you need the general picture. This note assumes you know what a client, a server, a certificate, and a secure channel are, and focuses on the cryptographic machinery.

---

## 2. TLS in One Paragraph

A TLS connection begins with a handshake. The client offers a set of algorithms and contributes a key share. The server chooses algorithms, contributes its own key share, proves its identity with a certificate and a signature, and both sides derive a set of secrets using HKDF. The handshake ends with MACs that prove both sides derived the same values. After that, application data is protected with AEAD using keys derived from those secrets, sequence-number-based nonces, and the record header as additional data.

TLS 1.3 was originally standardized in RFC 8446 (2018) and is now specified by RFC 9846 (July 2026), which obsoletes RFC 8446 without changing the version number. It simplified the protocol considerably compared with TLS 1.2, removing static RSA key transport, renegotiation, compression, and all non-AEAD cipher suites. It also encrypts all handshake messages after ServerHello.

---

## 3. The Cryptographic Components

TLS combines nearly every primitive studied in Modules 2 to 4.

| Primitive | Role in TLS 1.3 | Related note |
|---|---|---|
| X25519 or P-256 ECDH | Ephemeral key agreement | [[X25519]], [[Elliptic-Curve-Diffie-Hellman]] |
| RSA-PSS, ECDSA, EdDSA | Sign the handshake transcript | [[RSA-PSS]], [[ECDSA]], [[EdDSA]] |
| SHA-256 or SHA-384 | Transcript hashing and HKDF | [[SHA-2]] |
| HKDF | Derive all secrets from shared inputs | [[HKDF]], [[HKDF-in-TLS]] |
| HMAC | Finished verify_data and PSK binders | [[HMAC]] |
| AES-GCM, ChaCha20-Poly1305, AES-CCM | AEAD record protection | [[AEAD-in-TLS]], [[GCM]] |
| X.509 certificates | Bind public keys to names | [[Public-Key-Certificates]], [[Certificate-Verification]] |

This is a hybrid protocol: asymmetric cryptography is used only for authentication and key agreement, while symmetric cryptography protects the bulk data. The rationale is performance and key lifetime, as discussed in [[Session-Keys]].

---

## 4. The Two Subprotocols

TLS consists of a handshake protocol and a record protocol.

The handshake protocol negotiates parameters, authenticates peers, and establishes secrets. Its messages include ClientHello, ServerHello, EncryptedExtensions, Certificate, CertificateVerify, Finished, NewSessionTicket, and KeyUpdate. Each message has a type byte and a three-byte length, and all of them feed the transcript hash. See [[TLS-Handshake]].

The record protocol fragments data into records and protects each one independently. In TLS 1.3 a record contains an opaque content type, a legacy version field, a length, encrypted content, and an authentication tag. The outer content type is always application_data for encrypted records, so the real content type is carried inside the encrypted portion. See [[Protocol-Messages]] and [[AEAD-in-TLS]].

An alert protocol carries closure and error notifications. Alerts are short and are not part of the handshake transcript.

---

## 5. Security Goals and How They Are Met

### 5.1 Server Authentication

The server signs the transcript with the private key corresponding to its certificate. The client validates the certificate chain and the hostname before trusting the public key. In PSK resumption, the server's Finished message proves knowledge of the PSK instead. See [[Certificate-Verification]] and [[PSK]].

### 5.2 Confidentiality and Integrity

Traffic keys derived from the master secret encrypt and authenticate every record. AEAD gives both properties in one primitive. The record header is covered as additional data, so an attacker cannot change the length or outer type without detection.

### 5.3 Key Confirmation

The Finished messages are HMACs over the transcript using keys derived from the handshake secret. They prove that both sides derived the same secrets and saw the same messages. See [[Finished-Messages]].

### 5.4 Forward Secrecy

TLS 1.3 requires ephemeral (EC)DHE for certificate-based handshakes. Static key exchange was removed. Resumption may use PSK alone, which loses forward secrecy, but PSK with (EC)DHE is recommended and is the default in well-configured implementations. See [[Perfect-Forward-Secrecy-TLS]].

### 5.5 Downgrade Protection

The supported_versions extension makes version negotiation explicit, and a TLS 1.3-capable server that negotiates an older version writes a fixed "DOWNGRD" pattern into ServerHello.random. See [[Downgrade-Attacks]].

---

## 6. A First Look at the Message Flow

The diagram below is the full certificate-based TLS 1.3 handshake. Curly braces mark messages protected with handshake traffic keys; square brackets mark application data with application traffic keys.

```mermaid
sequenceDiagram
    participant C as "Client"
    participant S as "Server"
    C->>S: "ClientHello with key_share and supported_versions"
    S->>C: "ServerHello with key_share and supported_versions"
    Note over C,S: "Both sides derive handshake traffic keys"
    S->>C: "EncryptedExtensions"
    S->>C: "Certificate"
    S->>C: "CertificateVerify"
    S->>C: "Finished"
    C->>S: "Certificate and CertificateVerify if requested"
    C->>S: "Finished"
    Note over C,S: "Both sides derive application traffic keys"
    C->>S: "Application Data"
    S->>C: "Application Data"
```

ClientHello and ServerHello are visible in cleartext. Everything from EncryptedExtensions onward is encrypted, including the certificate. This is a major privacy improvement over TLS 1.2, where an observer could read the server's certificate and most extensions. The complete annotated flow, including HelloRetryRequest and 0-RTT, appears in [[TLS-Handshake]] and [[TLS-1.3]].

---

## 7. The Key Schedule at a Glance

TLS 1.3 uses HKDF in a three-stage ladder.

1. HKDF-Extract with a zero salt and the PSK as input produces the early secret. With no PSK, a zero string is used.
2. HKDF-Extract with a derived value as salt and the (EC)DHE shared secret as input produces the handshake secret.
3. HKDF-Extract with a derived value as salt and a zero input produces the master secret.

From the handshake secret come the client and server handshake traffic secrets. From the master secret come the client and server application traffic secrets, the exporter master secret, and the resumption master secret. Each derivation uses a distinct label and a transcript hash. The full diagram and equations are in [[HKDF-in-TLS]].

> [!important]+ Why the ladder matters
>
> Each stage absorbs a new source of entropy while keeping earlier material separated through a salt derived from it. This gives key separation and lets the same schedule handle PSK-only, pure (EC)DHE, and hybrid PSK-DHE handshakes.

---

## 8. How TLS 1.3 Differs from TLS 1.2

The cryptographic differences are summarized here and expanded in [[TLS-1.2]] and [[TLS-1.3]].

| Area | TLS 1.2 | TLS 1.3 |
|---|---|---|
| Key exchange | Static RSA or DH allowed | Ephemeral DHE or ECDHE only |
| Handshake encryption | Mostly cleartext after ServerHello | Everything after ServerHello encrypted |
| Key derivation | Custom PRF using HMAC | HKDF with labelled expand |
| Cipher suites | Bundle key exchange, signature, cipher, MAC | AEAD plus hash only |
| Version negotiation | legacy_version field | supported_versions extension |
| Resumption | Session IDs and tickets | PSK with NewSessionTicket |
| Renegotiation | Supported, source of attacks | Removed; KeyUpdate instead |
| 0-RTT | Not available | Available with weaker properties |
| Compression | Supported | Removed |

---

## 9. Practical Examples in This Module

Several notes include OpenSSL commands and Python code.

- [[Key-Share]] shows a local X25519 key pair generation and shared-secret calculation.
- [[HKDF-in-TLS]] shows HKDF label expansion with the `cryptography` library.
- [[AEAD-in-TLS]] shows AES-GCM encryption and the nonce construction.
- [[Certificate-Verification]] shows chain validation with OpenSSL and Python.
- [[TLS-Configuration-and-Testing]] brings the tools together in a local lab.

All examples are illustrative, use local lab data, and were not executed against live systems. Use self-signed certificates and localhost only.

---

## 10. Summary

TLS is the main worked example of cryptographic protocol design. Its handshake authenticates peers, agrees on secrets, and derives a labelled key hierarchy; its record layer uses AEAD with implicit sequence-number nonces. TLS 1.3 removes legacy algorithms and encrypts nearly all of the handshake, making both analysis and secure implementation simpler. The remaining notes in this module examine each message and each derivation in detail, while [[TLS]] remains the reference for general protocol context.

---

## 11. Frequently Asked Questions

Does TLS define a port? No. Applications choose ports; 443 is a convention for HTTPS. See [[TLS]] for the stack position.

Which parts of the handshake are encrypted in TLS 1.3? Everything after ServerHello. ClientHello and ServerHello are cleartext.

Does TLS hide the hostname? Not in ordinary TLS 1.3, because SNI is sent in ClientHello. Encrypted client hello is an evolving area.

Is a TLS connection the same as user authentication? No. It proves control of a certificate key or PSK, not a human identity.

Why are there separate client and server traffic keys? To prevent reflection attacks and to give key separation; see [[Protocol-Design-Principles]].

What is a PSK? A symmetric secret known to both endpoints, used either from provisioning or from a previous connection.

What does HKDF contribute? It derives all secrets in a labelled, analysable schedule. See [[HKDF-in-TLS]].

---

## 12. Review Questions

1. Name the two TLS subprotocols. The handshake protocol and the record protocol.

2. Which three properties does RFC 9846 state as primary? Authentication, confidentiality, and integrity.

3. What primitive provides server authentication in a certificate handshake? A signature over the transcript with the leaf private key.

4. How does Finished help? It confirms key agreement and transcript integrity.

5. Which version is current? TLS 1.3, originally RFC 8446 and now RFC 9846.

---

## 13. Security Analysis

The cryptographic strength of TLS comes from the way primitives are combined, not from any single algorithm. A certificate signature without transcript binding would authenticate an identity but not the session keys. A key exchange without authentication would be vulnerable to man-in-the-middle. A MAC without key confirmation would not prove that the peer derived the same secret.

TLS 1.3 addresses each gap: CertificateVerify binds identity to the transcript, ephemeral key exchange gives forward secrecy, and Finished confirms the derived secrets. AEAD record protection combines confidentiality and integrity in one step. Resumption and 0-RTT are deliberate optimizations with documented trade-offs.

The remaining risks are largely outside the protocol core: implementation bugs, configuration mistakes, PKI weaknesses, and application-level decisions such as which requests are safe for 0-RTT. [[Common-TLS-Attacks]] and [[TLS-Configuration-and-Testing]] cover these.

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 9325: Recommendations for Secure Use of Transport Layer Security and Datagram Transport Layer Security](https://www.rfc-editor.org/rfc/rfc9325) — IETF, 2022. Accessed 2026-11-24.
- [RFC 5246: The Transport Layer Security (TLS) Protocol Version 1.2](https://www.rfc-editor.org/rfc/rfc5246) — IETF, 2008. Accessed 2026-11-24.
- [RFC 5869: HMAC-based Extract-and-Expand Key Derivation Function (HKDF)](https://www.rfc-editor.org/rfc/rfc5869) — IETF, 2010. Accessed 2026-11-24.
- [NIST SP 800-52 Rev. 2: Guidelines for the Selection, Configuration, and Use of Transport Layer Security Implementations](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-52r2.pdf) — NIST, 2019. Accessed 2026-11-24.
