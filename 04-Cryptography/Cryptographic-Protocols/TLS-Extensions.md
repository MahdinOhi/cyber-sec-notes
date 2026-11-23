---
title: TLS Extensions
aliases:
  - TLS Extension Framework
  - Encrypted Extensions
tags:
  - cryptography
  - protocols
  - tls
type: protocol
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# TLS Extensions

> [!info]+ Key idea
>
> TLS extensions are type-length-value blocks that carry negotiation data without changing the base message format. TLS 1.3 relies on them for version negotiation, key shares, signatures, and resumption, and moves many responses into EncryptedExtensions so they cannot be read or altered on the path.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. The Extension Mechanism

Extensions were introduced for TLS 1.0 and became essential in TLS 1.3. Each extension is encoded as:

```text
struct {
    ExtensionType extension_type;   /* uint16 */
    opaque extension_data<0..2^16-1>;
} Extension;
```

IANA maintains the registry of extension types, updated for TLS 1.3 by RFC 8447. A client includes extensions in ClientHello; a server may answer in ServerHello, EncryptedExtensions, Certificate, or post-handshake messages depending on the extension.

The base message does not change when a new extension is defined. This is valuable for evolution, but it is also a risk: an old implementation may silently ignore an extension whose absence changes security. TLS 1.3 mitigates this by making the version itself an extension and by requiring specific extensions for specific modes.

---

## 2. Rules of Behavior

RFC 8446 specifies strict rules.

- An extension must appear only in the messages where it is defined. A signature_algorithms extension in ServerHello is invalid.
- Duplicate extensions are forbidden. Accepting one of two conflicting values creates an ambiguity an attacker can exploit.
- Unknown extensions in ClientHello are ignored by the server. Unknown extensions in ServerHello or EncryptedExtensions are fatal for the client, because the server should not send something the client did not offer.
- Extensions that affect the cryptographic parameters must be covered by the transcript hash.

[[Protocol-Messages]] explains the general type-length-value encoding and the parser checks needed.

---

## 3. The Core TLS 1.3 Extensions

| Type | Name | Purpose |
|---|---|---|
| 0x0000 | server_name | Requested hostname for virtual hosting |
| 0x000d | signature_algorithms | Signature schemes acceptable in CertificateVerify |
| 0x0010 | application_layer_protocol_negotiation | Application protocol selection |
| 0x002a | early_data | Request or accept 0-RTT |
| 0x002b | supported_versions | Real version list and selection |
| 0x002c | cookie | Value from HelloRetryRequest |
| 0x002d | psk_key_exchange_modes | psk_ke or psk_dhe_ke |
| 0x002f | certificate_authorities | Acceptable CA distinguished names |
| 0x0030 | oid_filters | Certificate extension constraints |
| 0x0031 | post_handshake_auth | Permission for post-handshake authentication |
| 0x0033 | key_share | Ephemeral public keys |
| 0x0029 | pre_shared_key | PSK identities and binders |
| 0x0012 | signature_algorithms_cert | Algorithms acceptable in certificates |
| 0x000a | supported_groups | Named groups for key exchange |
| 0x0015 | padding | Length obfuscation |

The most security-critical ones are supported_versions, key_share, signature_algorithms, and pre_shared_key. Each has a dedicated note: [[Protocol-Versioning]], [[Key-Share]], [[Certificate-Verification]], and [[PSK]].

---

## 4. EncryptedExtensions

EncryptedExtensions is a TLS 1.3 message that carries server responses to extensions not needed for key establishment. It is encrypted with server_handshake_traffic_secret, so an observer cannot read it and an active attacker cannot modify it.

Extensions that must be in ServerHello include supported_versions, key_share, pre_shared_key, and cookie, because they determine the keys. Everything else belongs in EncryptedExtensions. Examples include ALPN selection and the early_data acknowledgement.

The separation has a privacy benefit. In TLS 1.2 an observer could read server-chosen extensions; in TLS 1.3 most of them are hidden. It also has a security benefit: an attacker cannot strip an ALPN selection without invalidating the AEAD tag.

---

## 5. Server Name Indication

The server_name extension lets a client request a hostname when many sites share an IP address. It is sent in cleartext in ordinary TLS 1.3 and leaks the destination domain. RFC 9325 says implementations must support SNI where the upper-layer protocol benefits from it, and it recommends that servers abort with unrecognized_name if they do not recognize the presented name.

Encrypted client hello is an IETF effort to hide SNI and other ClientHello fields. It is evolving and should be tracked through current specifications rather than treated as a deployed default. [[ClientHello]] discusses the fingerprinting implications.

---

## 6. ALPN and Cross-Protocol Attacks

application_layer_protocol_negotiation lets client and server agree on `h2`, `http/1.1`, or another application protocol. RFC 9325 requires implementations to support ALPN and says a server that supports none of the offered protocols must send a fatal no_application_protocol alert.

The ALPACA attack showed that a server with multiple services on one certificate could be tricked into interpreting messages from one protocol as another if ALPN was not enforced. Clients should abort if the server acknowledges an extension but selects nothing sensible. See [[Common-TLS-Attacks]].

---

## 7. GREASE

GREASE (RFC 8701) reserves a set of extension types, cipher suites, groups, and signature algorithms that clients include in their offers. A correct server ignores unknown values; a broken one rejects them. By sending GREASE values, clients detect broken implementations before a real new feature is deployed.

This is a clever form of protocol evolution: instead of assuming all implementations follow the specification, the protocol continuously tests them with harmless unknowns. [[Protocol-Versioning]] covers the broader compatibility problem.

---

## 8. Extension Privacy and Fingerprinting

The combination of extensions in a ClientHello identifies an implementation. Clients can be fingerprinted by their extension order and set. Padding extensions can obscure lengths but are not widely used.

TLS 1.3 reduces exposure by encrypting server extension responses, but the client's list remains visible. Applications that need stronger privacy should follow current work on encrypted client hello rather than inventing a private encoding.

---

## 9. Inspection Example

```bash
openssl s_client -connect localhost:8443 -tls1_3 -alpn h2 -servername localhost
```

Objective: cause a local client to send ALPN and SNI extensions and observe the negotiated values. Dependencies: OpenSSL 3.x and a local server configured for the same ALPN identifier. Expected output: the negotiated ALPN protocol and certificate subject. The exact output depends on the build and server configuration. Not executed here.

Wireshark shows the extension types by name for registered values. A TLS 1.3 capture will show supported_versions and key_share in ClientHello, and an encrypted EncryptedExtensions message that cannot be read without key logging.

---

## 10. Summary

Extensions provide TLS with a flexible negotiation framework. TLS 1.3 depends on them for version, key exchange, signatures, and resumption, and moves non-critical responses into encrypted messages. Strict rules about placement, duplicates, and unknown values keep the framework from becoming an attack surface, while GREASE probes help maintain interoperability as new extensions are added.

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 8447: IANA Registry Updates for TLS and DTLS](https://www.rfc-editor.org/rfc/rfc8447) — IETF, 2018. Accessed 2026-11-24.
- [RFC 9325: Recommendations for Secure Use of Transport Layer Security and Datagram Transport Layer Security](https://www.rfc-editor.org/rfc/rfc9325) — IETF, 2022. Accessed 2026-11-24.
- [RFC 8701: GREASE (Generate Random Extensions And Sustain Extensibility)](https://www.rfc-editor.org/rfc/rfc8701) — IETF, 2020. Accessed 2026-11-24.
- [RFC 7301: Transport Layer Security Application-Layer Protocol Negotiation Extension](https://www.rfc-editor.org/rfc/rfc7301) — IETF, 2014. Accessed 2026-11-24.
