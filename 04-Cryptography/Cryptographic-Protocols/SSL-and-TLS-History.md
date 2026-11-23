---
title: SSL and TLS History
aliases:
  - TLS Timeline
  - SSL History
tags:
  - cryptography
  - protocols
  - tls
  - history
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# SSL and TLS History

> [!info]+ Key idea
>
> TLS evolved from SSL through a series of attacks that each removed a design mistake. Understanding the timeline explains why TLS 1.3 forbids so many options: almost every removed feature was once responsible for a real vulnerability.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. Scope

[[TLS]] already provides a high-level version timeline. This note explains the cryptographic evolution: which mechanisms were introduced, which failed, and what lesson each failure taught. The goal is to make the TLS 1.3 design feel inevitable rather than arbitrary.

---

## 2. Before TLS: SSL 1.0 and SSL 2.0

SSL 1.0 was developed at Netscape in 1994 and never published because of serious flaws. SSL 2.0 appeared in 1995 and is historically important as the first widely deployed secure transport protocol.

SSL 2.0 had several weaknesses that a modern reader can recognize as protocol design errors.

- Message authentication used a weak MAC construction and did not cover message lengths properly, allowing modification.
- There was no effective protection against downgrade; an attacker could strip the strongest cipher suites.
- The same key was used for authentication and encryption, violating key separation.
- Handshake messages were not all authenticated, so an attacker could alter negotiation.

SSL 2.0 is prohibited by RFC 6176. DROWN, published years later, showed that an SSLv2-enabled server sharing a private key with a TLS server could be used to attack the TLS server.

---

## 3. SSL 3.0: A Better Design with One Fatal Flaw

SSL 3.0, published in 1996 as RFC 6101, was a substantial redesign. It introduced the record and handshake structure that TLS still uses: a ClientHello with version and cipher suites, a ServerHello, certificate messages, a Finished message, and records with sequence numbers and MACs.

SSL 3.0 also introduced a weakness in how it handled padding errors for CBC (cipher block chaining) mode. The receiver's behavior differed depending on whether padding was invalid, creating a padding oracle. POODLE exploited this in 2014. Because SSL 3.0 had no way to fix the protocol, the only safe response was to disable it entirely, which RFC 7568 did in 2015.

> [!note]+ Lesson one
>
> A protocol that reveals different errors for different internal failures gives the attacker a side channel. TLS 1.3 uses AEAD and uniform failure behavior so that there is no padding decision to leak.

---

## 4. TLS 1.0 and TLS 1.1

TLS 1.0, standardized in 1999 as RFC 2246, was based on SSL 3.0 but replaced the MAC construction with HMAC and introduced a proper pseudorandom function. It still used CBC with an initialization vector derived from the master secret, which made the BEAST attack possible in 2011. BEAST exploited predictable IVs in TLS 1.0 CBC to recover plaintext from chosen-prefix requests.

TLS 1.1, published in 2006 as RFC 4346, added an explicit per-record IV for CBC and improved padding checks. It was a small security patch rather than a redesign.

Both versions were deprecated by RFC 8996 in 2021. RFC 9325 prohibits negotiating either. The lesson is that incremental patches to a flawed design accumulate complexity without eliminating the root cause.

---

## 5. TLS 1.2: Flexibility and Its Cost

TLS 1.2, standardized in 2008 as RFC 5246, was the dominant version for over a decade and remains widely deployed. It introduced several important improvements.

- Support for SHA-256 and later SHA-384 in the PRF.
- AEAD cipher suites such as AES-GCM and ChaCha20-Poly1305.
- Extensible signature algorithm negotiation through the signature_algorithms extension.
- Authenticated encryption with explicit nonce construction for GCM.

TLS 1.2 still allowed a large space of options. Its cipher suite name bundled four choices: key exchange, authentication, encryption, and MAC. Examples include TLS_RSA_WITH_AES_128_CBC_SHA and TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256. Attackers exploited the weak corners of this space.

### 5.1 The Attack Timeline

- BEAST (2011) targeted TLS 1.0 CBC predictable IVs.
- CRIME (2012) exploited TLS compression to recover secrets from compressed traffic.
- Lucky Thirteen (2013) used timing differences in CBC padding checks.
- Heartbleed (2014) was an implementation bug in OpenSSL's heartbeat extension, not a protocol flaw, but it showed how much secret material a single TLS endpoint holds.
- POODLE (2014) forced a downgrade to SSL 3.0 and exploited its padding.
- FREAK (2015) and Logjam (2015) forced export-grade RSA and DH parameters by manipulating negotiation.
- DROWN (2016) used SSLv2 to attack TLS servers sharing keys.
- ROBOT (2017) revived Bleichenbacher's attack against RSA key transport.
- Triple handshake (2014) abused TLS 1.2 session resumption and renegotiation to cause unknown key share situations.

Each of these either removed an option or added an extension: the renegotiation_info extension, extended_master_secret, SCSV, and stricter configuration guidance in RFC 7525 and later RFC 9325.

> [!important+] Lesson two
>
> Flexibility in security negotiation is expensive. Every option is a potential downgrade target and a potential implementation bug. TLS 1.3 responded by deleting most options.

---

## 6. TLS 1.3: A Redesign

TLS 1.3 was standardized in 2018 as RFC 8446. The current specification is RFC 9846 (July 2026), a backward-compatible minor update of RFC 8446 that keeps the version number 1.3. It is not a patch on TLS 1.2; it is a new protocol with the same record and alert framing.

The cryptographic changes are listed in RFC 8446 section 1.2 and include:

- all cipher suites are AEAD, with the key exchange and signature separated from the suite name;
- static RSA and static DH key exchange removed, so all public-key-based exchanges provide forward secrecy;
- all handshake messages after ServerHello encrypted with keys derived from the fresh exchange;
- key derivation redesigned around HKDF with explicit labels;
- ChangeCipherSpec removed except as a middlebox compatibility artifact;
- point format negotiation removed in favor of one format per curve;
- RSA signatures moved to RSASSA-PSS;
- compression, DSA, and custom DHE groups removed;
- version negotiation moved to an extension;
- session resumption and PSK mechanisms unified into one PSK exchange;
- 0-RTT added with explicitly weaker security properties.

The design was informed by the formal analysis discussed in [[Formal-Protocol-Analysis]] and by the operational lessons of the previous twenty years.

---

## 7. Why Version Numbers Skip and Fields Lie

A TLS 1.3 ClientHello carries legacy_version `0x0303`, the TLS 1.2 value, and a supported_versions extension containing `0x0304`. TLS 1.3 records also carry legacy version `0x0303`. This is deliberate: many middleboxes reject unknown version fields. The real negotiation happens in the extension, and the legacy field is decorative. See [[Protocol-Versioning]].

Similarly, a TLS 1.3 server may send an empty ChangeCipherSpec record after ServerHello in compatibility mode. It has no cryptographic meaning. An implementation that treats it as the TLS 1.2 key-change signal will break. These quirks are documented in RFC 8446 Appendix D.

---

## 8. Current Status and Deprecations

As of this writing, the following status applies.

- SSL 2.0 and SSL 3.0 are prohibited by RFC 6176 and RFC 7568.
- TLS 1.0 and TLS 1.1 are deprecated by RFC 8996 and prohibited by RFC 9325.
- TLS 1.2 is required to be supported by RFC 9325 and is considered safe when configured according to that document.
- TLS 1.3 is recommended by RFC 9325 and must be preferred when implemented.
- New transport protocols that reuse the TLS handshake should use only TLS 1.3.

NIST SP 800-52 Rev. 2 from 2019 gives US federal guidance and should be checked for newer revisions before being cited as the latest word. RFC 9325 is the current IETF best current practice and obsoletes RFC 7525.

Post-quantum key exchange and encrypted client hello were evolving areas at the time of writing. The IANA TLS registries and IETF TLS working group should be consulted before treating any specific hybrid group or encrypted hello mechanism as a fixed recommendation.

---

## 9. Reading the History as Design Lessons

| Era | Failure | TLS 1.3 response |
|---|---|---|
| SSL 2.0 | Weak MAC, downgrade, key reuse | AEAD, explicit version extension, labelled keys |
| SSL 3.0 | CBC padding oracle | AEAD only and uniform errors |
| TLS 1.0 | Predictable CBC IV | Explicit nonces and AEAD |
| TLS 1.2 | Compression and legacy suites | Compression removed, small AEAD suite list |
| TLS 1.2 | Export-grade downgrade | Weak parameters removed, sentinels added |
| TLS 1.2 | Renegotiation attacks | Renegotiation removed, KeyUpdate added |
| TLS 1.2 | Cleartext handshake | EncryptedExtensions and encrypted certificate |

The pattern is clear: remove options, authenticate everything, and separate keys.

---

## 10. Summary

Every major TLS version change was driven by a concrete failure of the previous design. SSL 2.0 failed at MACs and key separation, SSL 3.0 and TLS 1.0 at CBC handling, and TLS 1.2 at the sheer breadth of negotiable options. TLS 1.3 kept the useful framing, replaced the cryptography with AEAD and HKDF, encrypted the handshake, and reduced the negotiation surface. [[TLS-1.2]] and [[TLS-1.3]] examine the two modern versions in message-level detail.

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 9325: Recommendations for Secure Use of Transport Layer Security and Datagram Transport Layer Security](https://www.rfc-editor.org/rfc/rfc9325) — IETF, 2022. Accessed 2026-11-24.
- [RFC 5246: The Transport Layer Security (TLS) Protocol Version 1.2](https://www.rfc-editor.org/rfc/rfc5246) — IETF, 2008. Accessed 2026-11-24.
- [RFC 6176: Prohibiting Secure Sockets Layer Version 2.0](https://www.rfc-editor.org/rfc/rfc6176) — IETF, 2011. Accessed 2026-11-24.
- [RFC 7568: Deprecating Secure Sockets Layer Version 3.0](https://www.rfc-editor.org/rfc/rfc7568) — IETF, 2015. Accessed 2026-11-24.
- [RFC 8996: Deprecating TLS 1.0 and TLS 1.1](https://www.rfc-editor.org/rfc/rfc8996) — IETF, 2021. Accessed 2026-11-24.
- [NIST SP 800-52 Rev. 2: Guidelines for the Selection, Configuration, and Use of Transport Layer Security Implementations](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-52r2.pdf) — NIST, 2019. Accessed 2026-11-24.
