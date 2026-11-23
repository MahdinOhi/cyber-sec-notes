---
title: TLS Cipher Suites
aliases:
  - Cipher Suite Negotiation
  - TLS Cipher Suite Registry
tags:
  - cryptography
  - protocols
  - tls
  - configuration
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# TLS Cipher Suites

> [!info]+ Key idea
>
> A cipher suite tells a TLS peer which authenticated encryption algorithm and hash to use. TLS 1.3 reduced the suite name to exactly that, moving key exchange and authentication into separate extensions, which removes most of the weak combinations that plagued TLS 1.2.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. What a Cipher Suite Names

In TLS 1.2 a cipher suite value bundled four choices: key exchange, authentication, bulk encryption, and MAC. A name such as TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256 encodes all four. This produced hundreds of combinations, many of them weak, and gave downgrade attackers a large menu.

TLS 1.3 separates the concerns.

- The cipher suite names only an AEAD algorithm and a hash.
- Key exchange is negotiated with supported_groups and key_share.
- Authentication is negotiated with signature_algorithms and the certificate.

The TLS 1.3 suites defined in RFC 8446 are:

| Value | Name | AEAD | Hash |
|---|---|---|---|
| 0x1301 | TLS_AES_128_GCM_SHA256 | AES-128-GCM | SHA-256 |
| 0x1302 | TLS_AES_256_GCM_SHA384 | AES-256-GCM | SHA-384 |
| 0x1303 | TLS_CHACHA20_POLY1305_SHA256 | ChaCha20-Poly1305 | SHA-256 |
| 0x1304 | TLS_AES_128_CCM_SHA256 | AES-128-CCM | SHA-256 |
| 0x1305 | TLS_AES_128_CCM_8_SHA256 | AES-128-CCM-8 | SHA-256 |

IANA maintains the registry. RFC 8447 updated the registry structures for TLS 1.3. Implementations must reject unknown values rather than substitute a different suite. [[ClientHello]] lists the fields where suites are offered and selected.

---

## 2. What the Hash Is Used For

The hash in a TLS 1.3 cipher suite is not used for the MAC in the record layer; AEAD handles that. The hash is used for:

- the transcript hash in the key schedule;
- HKDF-Extract and HKDF-Expand;
- the Finished HMAC.

This is why the suite name pairs an AEAD with a hash. TLS_AES_128_GCM_SHA256 uses SHA-256 throughout the key schedule; TLS_AES_256_GCM_SHA384 uses SHA-384. The digest length also determines the size of derived secrets and Finished verify_data.

See [[HKDF-in-TLS]] for the derivations and [[Finished-Messages]] for the final MAC.

---

## 3. Choosing Among the Suites

AES-GCM is the common choice where processors have AES hardware acceleration, which most modern server and desktop CPUs do. ChaCha20-Poly1305 is often faster on devices without AES acceleration and is constant-time in well-reviewed implementations. Many clients therefore offer both and let the server choose based on its own hardware.

AES-CCM is used mainly in constrained environments and some embedded systems. CCM-8 uses a truncated tag and should be limited to contexts where the shorter tag is acceptable; it is not a general-purpose default.

RFC 9325 does not prescribe a single TLS 1.3 suite. It points to RFC 8446 for mandatory-to-implement suites and emphasizes that TLS 1.3 suites are all AEAD and all acceptable when implemented correctly.

---

## 4. Negotiation Security

The client sends an ordered list of acceptable suites; the server selects one. Security depends on two rules.

- The selected value must be in the offered list. A server selecting something else is broken or under attack.
- The offered list and the selected value must be covered by the transcript hash, which feeds the key schedule and Finished. An attacker that removes a suite or changes the list changes the derived keys.

[[Downgrade-Attacks]] explains the general problem, and [[ServerHello]] shows where the chosen suite appears. In TLS 1.3, an attacker cannot force a weak suite because no weak suites exist in the registry for the protocol.

---

## 5. TLS 1.2 Suites in Practice

For deployments that must support TLS 1.2, RFC 9325 recommends:

- TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
- TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
- TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256
- TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384

It says implementations must not negotiate NULL encryption, RC4, export suites, or suites offering less than 112 bits of security. It recommends against static RSA key transport and static DH, and against ephemeral finite-field DHE because of implementation fragility. CBC suites should be avoided unless encrypt_then_mac is negotiated.

A typical OpenSSL policy string might be:

```bash
openssl ciphers -v 'ECDHE+AESGCM:!aNULL:!MD5:!DSS'
```

For TLS 1.3, OpenSSL uses a separate configuration option, often named `Ciphersuites`, with values such as `TLS_AES_128_GCM_SHA256:TLS_CHACHA20_POLY1305_SHA256`. Exact names vary by version; check local documentation. Not executed here.

---

## 6. Registry and Versioning

New TLS 1.3 cipher suites can be registered without changing the handshake structure, as long as they name an AEAD and a hash. This extensibility is useful but also a risk: a newly registered suite might have weak properties. Rely on current best-practice documents and implementation defaults rather than enabling every value in the registry.

GREASE values, described in RFC 8701 and [[Protocol-Versioning]], include reserved cipher suite numbers. Clients send them so that servers which mishandle unknown values are detected before a real new suite depends on that behavior.

---

## 7. Common Errors

- Configuring a TLS 1.3 cipher suite in the TLS 1.2 cipher string, so it is never applied.
- Enabling a broad TLS 1.2 list that includes legacy suites, allowing downgrade to a weak option.
- Assuming the hash in the suite name is the record-layer MAC.
- Mixing suites with different hashes in a way that breaks resumption, since the PSK hash is tied to the original suite.
- Ignoring server preference when a faster or safer suite is available.
- Disabling ChaCha20 on mobile clients where AES acceleration may be absent.

[[TLS-Configuration-and-Testing]] shows how to verify the negotiated suite from the command line.

---

## 8. Summary

TLS 1.3 cipher suites are deliberately small: an AEAD algorithm and a hash. Key exchange and authentication moved to extensions, eliminating the weak combinations of TLS 1.2. The hash drives HKDF and Finished, the AEAD protects records, and the transcript binds the negotiation so it cannot be altered. Secure configuration means offering a short list of modern suites and preferring TLS 1.3.

---

## 9. Worked Example: Reading a Negotiation

Suppose a client offers the following TLS 1.3 suites in order: TLS_AES_128_GCM_SHA256, TLS_CHACHA20_POLY1305_SHA256, and TLS_AES_256_GCM_SHA384. The server selects TLS_CHACHA20_POLY1305_SHA256. What does this tell us?

First, the chosen suite is in the offered list, so the negotiation is valid. The hash associated with the connection is SHA-256, which means all transcript hashes and HKDF operations use SHA-256 and Finished verify_data is 32 bytes. The record AEAD is ChaCha20-Poly1305 with a 16-byte tag and a 12-byte nonce formed from the write IV and sequence number.

Second, the server's choice suggests it may lack AES hardware acceleration, or its operator has expressed a preference for ChaCha20 on this class of device. TLS 1.3 does not standardize a server preference rule; the server simply picks one of the offered values. The choice is included in the transcript hash, so it is authenticated by Finished.

Third, if an attacker had deleted TLS_AES_128_GCM_SHA256 from the ClientHello, the client's Finished would be computed over a different transcript than the server's, and the handshake would fail. There is no weaker TLS 1.3 suite to fall back to, which is the point of the short registry.

For comparison, a TLS 1.2 negotiation that selects TLS_RSA_WITH_AES_128_CBC_SHA would bundle static RSA key transport, a CBC cipher, and SHA-1. That single value carries three legacy decisions and is a downgrade target. RFC 9325 recommends against it. See [[TLS-1.2]].

---

## 10. Security Analysis

The security of a cipher suite negotiation rests on three properties. It must be constrained, so there is no weak option to select; it must be authenticated, so the selection cannot be altered; and it must be implementable without ambiguity, so different stacks derive the same keys.

TLS 1.3 satisfies all three. The registry contains only AEAD suites, the suite value is in the transcript that feeds the key schedule and Finished, and the AEAD and hash are unambiguously specified. TLS 1.2 satisfied the third property but not the first two: a long list of legacy suites could be manipulated, and some suites bundled weak key transport with strong encryption.

The hash choice deserves attention. It is tempting to assume a stronger hash always means a stronger connection, but the hash is used for transcript and HKDF, not directly for record encryption. All TLS 1.3 hashes are secure for these purposes. The practical differences are performance and output length. A suite with SHA-384 produces longer Finished values and longer derived secrets but costs more on short messages.

Configuration mistakes are the main risk. Enabling every suite in a library's default list may allow TLS 1.2 fallback to a CBC suite. Mixing TLS 1.2 and TLS 1.3 policy strings is a frequent error: OpenSSL uses separate options for TLS 1.3 suites and TLS 1.2 ciphers. Confirm the effective configuration with a client that prints the negotiated suite.

---

## 11. Troubleshooting and Common Errors

| Symptom | Likely cause | Fix |
|---|---|---|
| TLS 1.3 suite never selected | Wrong configuration option used | Set the TLS 1.3 ciphersuites option, not the TLS 1.2 cipher string |
| Handshake failure after offering suites | Server has no common suite | Compare lists on both sides |
| Unexpected suite chosen | Server preference or downgrade attempt | Inspect ClientHello and ServerHello in a capture |
| Resumption fails after changing suites | PSK hash tied to original suite | Issue new tickets after suite changes |
| Performance worse than expected | No AES acceleration on device | Offer ChaCha20-Poly1305 ahead of AES-GCM |

To inspect the selected value, run a local client as in [[TLS-Configuration-and-Testing]] and compare with the server's policy. Remember that the registry can change: RFC 8447 updated the TLS parameter registries, and new suites must be treated as evolving rather than automatically trusted.

---

## 12. Frequently Asked Questions

Why did TLS 1.3 shorten cipher suite names? Because bundling key exchange, authentication, encryption, and MAC into one value produced hundreds of combinations, many weak. Separating the choices into extensions removes the weak combinations and lets each negotiation be analyzed independently.

Does the hash in a TLS 1.3 suite name protect records? No. It is used for transcript hashing, HKDF, and the Finished HMAC. Record protection comes from the AEAD algorithm in the suite.

Is AES-256 always stronger than AES-128 in practice? The key is longer, but the connection's overall strength is limited by the weakest component, including key exchange and certificate signatures. AES-128-GCM with a strong exchange is a sound choice; AES-256 costs more and may be slower without hardware support.

Why offer ChaCha20-Poly1305 at all? It is fast and constant-time on devices without AES hardware acceleration, particularly phones and some embedded processors. Many clients list it ahead of AES for that reason.

What are CCM and CCM-8? Authenticated encryption modes used mainly in constrained devices. CCM-8 uses a shorter tag and should be limited to contexts where that is acceptable. They are not general-purpose defaults.

Can a server choose a suite the client did not offer? It must not. A compliant implementation aborts. If it happened, the transcript hash would differ and Finished would fail anyway.

Why do I need a separate TLS 1.3 cipher suite setting? TLS 1.2 and TLS 1.3 use different configuration options in most servers, because the suite names and semantics differ. Setting only the TLS 1.2 list leaves the TLS 1.3 list at its default.

Could a new cipher suite be weak? The registry is open to registration. Rely on current best-practice documents and library defaults rather than enabling every registered value. RFC 8447 describes the registry updates for TLS 1.3.

---

## 13. Review Questions

1. Name the five cipher suites originally defined for TLS 1.3. TLS_AES_128_GCM_SHA256, TLS_AES_256_GCM_SHA384, TLS_CHACHA20_POLY1305_SHA256, TLS_AES_128_CCM_SHA256, and TLS_AES_128_CCM_8_SHA256.

2. Which algorithms were removed from a TLS 1.2 suite name in TLS 1.3? Key exchange and authentication, now negotiated through key_share and signature_algorithms.

3. What role does the transcript hash play in suite negotiation? It binds the offered list and selected value so an attacker cannot change them without failing Finished.

4. Which TLS 1.2 suites does RFC 9325 recommend? ECDHE with RSA or ECDSA and AES-GCM with SHA-256 or SHA-384.

5. Why is suite selection a security decision? Because a weak suite can negate an otherwise strong protocol.

---

## 14. Additional Questions

What happens if a client offers only unknown suites? The server cannot select any and aborts with handshake_failure. It must not substitute a suite from its own list.

Does a cipher suite determine the key exchange group? No. In TLS 1.3 the group comes from supported_groups and key_share. In TLS 1.2 it was part of the suite name. This separation is why the TLS 1.3 list is short.

Which suite should a constrained device prefer? AES-CCM is often used where hardware supports it; ChaCha20-Poly1305 is a good software fallback. Check the device's instruction set and current guidance.

How do I verify the selected suite? Use a local client such as OpenSSL s_client or Python's ssl module as shown in [[TLS-Configuration-and-Testing]]. Record the negotiated value before and after configuration changes.

Can a suite be deprecated without changing the protocol? Yes. IANA can mark values deprecated, but implementations must stop offering them. RFC 9325 is the document to watch for deployment guidance.

Why does the KDF hash matter for resumption? The PSK is tied to a hash algorithm. A resumed connection must use a compatible suite, so changing suites may invalidate outstanding tickets.

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 8447: IANA Registry Updates for TLS and DTLS](https://www.rfc-editor.org/rfc/rfc8447) — IETF, 2018. Accessed 2026-11-24.
- [RFC 9325: Recommendations for Secure Use of Transport Layer Security and Datagram Transport Layer Security](https://www.rfc-editor.org/rfc/rfc9325) — IETF, 2022. Accessed 2026-11-24.
- [RFC 8701: GREASE (Generate Random Extensions And Sustain Extensibility)](https://www.rfc-editor.org/rfc/rfc8701) — IETF, 2020. Accessed 2026-11-24.
- [NIST SP 800-52 Rev. 2: Guidelines for the Selection, Configuration, and Use of Transport Layer Security Implementations](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-52r2.pdf) — NIST, 2019. Accessed 2026-11-24.
