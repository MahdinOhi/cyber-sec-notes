---
title: Protocol Versioning
aliases:
  - Version Negotiation
  - Protocol Evolution
tags:
  - cryptography
  - protocols
  - standards
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Protocol Versioning

> [!info]+ Key idea
>
> Version negotiation lets peers with different feature sets find a common mode, but it is also an attack surface. TLS 1.3 moved version negotiation into an extension and keeps a legacy field for middleboxes, showing how compatibility and security must be balanced explicitly.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. Why Protocols Need Versions

Protocols evolve. New algorithms replace old ones, new extensions are added, and bugs require changes to message formats. A version number lets an implementation decide which rules apply before it parses the rest of the message.

A versioning scheme must answer three questions.

- How does a client tell a server what it supports?
- How does a server choose a version and communicate that choice?
- How does each side know that the version it sees has not been altered in transit?

The third question is the one most often forgotten. A version field in an unauthenticated first message is just another attacker-controlled value.

---

## 2. Common Versioning Patterns

### 2.1 Single Version Field

The simplest design puts one version number in the first message. The server replies with the version it chose. TLS 1.0 through TLS 1.2 worked this way, with the client offering the highest version it supported and the server selecting one.

This pattern is simple but brittle. Middleboxes that do not understand a new value may reject the connection. Some servers implemented version negotiation incorrectly, leading clients to retry with lower versions. That behavior enabled downgrade attacks.

### 2.2 Version List in an Extension

TLS 1.3 uses the supported_versions extension. The client sends an ordered list of every version it accepts. The server picks one and echoes it. The legacy_version field remains in the ClientHello with the fixed TLS 1.2 value for compatibility, and the real negotiation uses the extension.

This solves two problems. Old servers that ignore unknown extensions see a familiar TLS 1.2 ClientHello and either proceed or fail cleanly. An attacker that removes or modifies the extension changes the transcript and is detected by the Finished checks.

### 2.3 Capability Negotiation Without Versions

Some protocols avoid versions entirely and negotiate individual features. TLS extensions follow this model: each feature has a type number and can be offered independently. The risk is that an old implementation silently ignores a security-critical extension. TLS 1.3 addresses this by making the version itself an extension and by requiring that certain extensions be present.

---

## 3. TLS Version Fields in Detail

A TLS 1.3 ClientHello contains two version-related fields.

- legacy_version is a two-byte field set to `0x0303`, the TLS 1.2 value. It is not used for TLS 1.3 negotiation.
- supported_versions is an extension containing a list of version values in preference order, including `0x0304` for TLS 1.3.

A TLS 1.3 ServerHello also carries legacy_version `0x0303` plus a supported_versions extension containing the selected value. A packet capture that looks only at the record or legacy version will report TLS 1.2 for a TLS 1.3 connection. See [[ClientHello]] and [[ServerHello]].

> [!note]+ Why keep a fake version
>
> Many middleboxes were written when TLS 1.2 was the newest version. They reject records whose version field is unknown. Keeping `0x0303` lets TLS 1.3 traffic pass through them. This is a pragmatic compatibility choice, documented in RFC 8446 Appendix D.

---

## 4. Extension-Based Feature Negotiation

Extensions use a type-length-value format. A client offers extensions in ClientHello; the server may answer in ServerHello, EncryptedExtensions, or a certificate. TLS 1.3 specifies exactly where each extension may appear.

The key TLS 1.3 extensions for negotiation are:

- supported_versions, for the protocol version;
- key_share, for ephemeral key exchange material;
- supported_groups, for the groups the client can use;
- signature_algorithms, for acceptable signature schemes;
- psk_key_exchange_modes, for PSK with or without DHE;
- pre_shared_key, for offered resumption identities;
- early_data, for 0-RTT requests;
- server_name and application_layer_protocol_negotiation, for upper-layer context.

A server that does not understand an extension ignores it, unless the specification says the extension is required. This is why TLS 1.3 makes key_share effectively mandatory for certificate-based handshakes: without it there is no forward-secret key exchange.

---

## 5. Version Intolerance and Fallback

Version intolerance happens when an implementation claims to support a version but fails when that version is used. TLS 1.3 encountered this with middleboxes that accepted a ClientHello advertising TLS 1.3 but broke when a TLS 1.3 ServerHello arrived.

The TLS working group addressed this with several mechanisms.

- Middlebox compatibility mode adds a dummy session_id and a legacy ChangeCipherSpec record so the traffic resembles TLS 1.2 to simple devices.
- HelloRetryRequest lets a server ask the client to retry with a different key share, which also helps when a middlebox interferes with a particular group.
- GREASE (Generate Random Extensions And Sustain Extensibility) reserves values that clients send in extension and cipher-suite lists. Servers should ignore unknown values correctly. If a server rejects a GREASE value, it reveals a broken implementation before a real feature depends on that behavior.

GREASE is an example of designing for evolution: instead of assuming all implementations are correct, the protocol includes harmless probes that expose bad ones.

---

## 6. Security Rules for Versioning

A secure versioning scheme follows a few rules.

- The version choice must be covered by the authenticated transcript.
- Old versions should be removed from implementations, not merely disabled by default, so they cannot be re-enabled by a configuration mistake.
- A capability that changes security semantics must not be silently ignored.
- A party must reject a version it does not support rather than guessing.
- Fallback retries must be explicit and signaled.

RFC 8996 deprecates TLS 1.0 and TLS 1.1. RFC 9325 requires implementations not to negotiate SSL 2, SSL 3, TLS 1.0, or TLS 1.1, requires support for TLS 1.2, and says implementations should support TLS 1.3 and prefer it. New transport protocols that reuse the TLS 1.3 handshake, such as QUIC, use only TLS 1.3.

---

## 7. Versioning in Other Protocols

- SSH exchanges a version banner before any cryptographic negotiation, then uses a KEXINIT packet to list algorithms. The negotiated algorithms enter the exchange hash.
- IPsec and IKEv2 use SA payloads that list proposed transforms and include the chosen transform in authenticated messages.
- HTTP/2 and HTTP/3 use ALPN inside TLS to select the application protocol. A server that selects nothing must send a fatal no_application_protocol alert, as RFC 9325 emphasizes.
- Post-quantum hybrid key exchange is being introduced through new extension values and named groups, so that a peer that does not understand them simply falls back to classical groups.

The common principle is that the list of options and the choice must both be visible in authenticated data.

---

## 8. Inspecting Versions Locally

```bash
# Show the version chosen by OpenSSL for a local server.
openssl s_client -connect localhost:8443 -brief

# Show all offered TLS versions in a Python client context.
python -c "import ssl; c=ssl.create_default_context(); print(c.minimum_version, c.maximum_version)"
```

Objective: observe that negotiation is between a configured range and a server choice. Dependencies: OpenSSL 3.x and Python 3.11. Use a locally generated certificate and a local listener. Expected output: the negotiated protocol is the highest version supported by both peers. Command flags vary by build; check local help. Not executed here.

A Wireshark capture of a TLS 1.3 handshake will show the supported_versions extension in ClientHello. Filtering on `tls.handshake.extensions_supported_version` reveals the real version even though the outer record says TLS 1.2.

---

## 9. Summary

Versioning is necessary for evolution and dangerous because it happens before authentication. TLS 1.3 handles the tension with an explicit supported_versions extension, a decorative legacy version field, authenticated transcripts, middlebox compatibility, and GREASE probes. The general rule is that every version or feature choice must be bound to the final cryptographic checks.

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 9325: Recommendations for Secure Use of Transport Layer Security and Datagram Transport Layer Security](https://www.rfc-editor.org/rfc/rfc9325) — IETF, 2022. Accessed 2026-11-24.
- [RFC 8996: Deprecating TLS 1.0 and TLS 1.1](https://www.rfc-editor.org/rfc/rfc8996) — IETF, 2021. Accessed 2026-11-24.
- [RFC 8447: IANA Registry Updates for TLS and DTLS](https://www.rfc-editor.org/rfc/rfc8447) — IETF, 2018. Accessed 2026-11-24.
- [RFC 8701: GREASE (Generate Random Extensions And Sustain Extensibility)](https://www.rfc-editor.org/rfc/rfc8701) — IETF, 2020. Accessed 2026-11-24.
