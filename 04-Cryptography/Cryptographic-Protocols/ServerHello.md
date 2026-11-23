---
title: ServerHello
aliases:
  - Server Hello
  - TLS ServerHello
tags:
  - cryptography
  - protocols
  - tls
  - messages
type: protocol
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# ServerHello

> [!info]+ Key idea
>
> ServerHello is the server's answer to the ClientHello offer. It selects the version, cipher suite, and key share, contributes fresh randomness, and may carry the downgrade sentinel and a PSK selection. From this message the client derives the handshake traffic keys that encrypt everything that follows.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. Purpose

The server processes the ClientHello, chooses mutually supported parameters, and responds with ServerHello. In TLS 1.3 this message is the boundary between cleartext and encrypted handshake traffic: once both sides have processed it, they can derive the handshake traffic secrets and all subsequent handshake messages are protected.

The general protocol context is in [[TLS]]; this note examines the message's cryptographic content. RFC 8446 section 4.1.3 defines the format.

---

## 2. Message Structure

```text
struct {
    ProtocolVersion legacy_version = 0x0303;
    Random random;
    opaque legacy_session_id_echo<0..32>;
    CipherSuite cipher_suite;
    uint8 legacy_compression_method = 0;
    Extension extensions<6..2^16-1>;
} ServerHello;
```

| Field | Meaning |
|---|---|
| legacy_version | Always `0x0303` for TLS 1.3, for middlebox compatibility |
| random | 32 bytes: 28 bytes of server randomness plus a downgrade sentinel area |
| legacy_session_id_echo | Echo of the client's compatibility session identifier |
| cipher_suite | The single chosen AEAD and hash pair |
| legacy_compression_method | Always zero |
| extensions | supported_versions, key_share or pre_shared_key, and possibly others |

The choice of cipher_suite must be one the client offered. A server that selects something else has a bug or is being manipulated, and the client must abort. The supported_versions extension selects the actual protocol version, usually `0x0304`.

---

## 3. Server Random and the Downgrade Sentinel

Of the 32 random bytes, the last eight carry a special meaning when a TLS 1.3-capable server negotiates an older version. The pattern is ASCII "DOWNGRD" followed by a version byte.

| Negotiated version | Last eight bytes |
|---|---|
| TLS 1.2 | `44 4F 57 4E 47 52 44 01` |
| TLS 1.1 or below | `44 4F 57 4E 47 52 44 00` |

A TLS 1.3 client that receives a ServerHello indicating TLS 1.2 or below must check these bytes and abort with illegal_parameter if they match. The sentinel is possible because in TLS 1.2 the ServerKeyExchange signature covers both random values when ephemeral ciphers are used, so an attacker cannot remove the sentinel without detection. RFC 8446 notes the limitation that static RSA cipher suites do not have such a signature. See [[Downgrade-Attacks]].

When TLS 1.3 is selected, all 32 bytes are ordinary randomness. They contribute to the transcript hash and therefore to the handshake traffic secrets, the CertificateVerify signature input, and the Finished MAC.

---

## 4. Key Share Selection

If the handshake is certificate-based, ServerHello contains a key_share extension with the server's ephemeral public key in a group the client offered. The server must use the same group as one of the client's shares; it cannot pick an arbitrary supported group unless it sends HelloRetryRequest first.

For X25519, the share is exactly 32 raw bytes. For NIST curves it is an uncompressed point. TLS 1.3 removed point-format negotiation, so the encoding is unambiguous. See [[Key-Share]].

If the server selects a PSK, ServerHello contains a pre_shared_key extension with the index of the chosen identity. The server may also include a key_share to combine the PSK with ephemeral DHE, giving psk_dhe_ke. RFC 9325 recommends this mode for resumption.

---

## 5. HelloRetryRequest

HelloRetryRequest is a special message with the same wire structure as ServerHello but a distinctive random value: the SHA-256 hash of the string "HelloRetryRequest" followed by 24 zero bytes. It is written as:

```text
CF 21 AD 74 E5 9A 61 11 BE 1D 8C 02 1E 65 B8 91
C2 A2 11 16 7A BB 8C 5E 07 9E 09 E2 C8 A8 33 9C
```

The client must distinguish HelloRetryRequest from ServerHello before processing any other field. HelloRetryRequest contains only the parameters needed to correct the mismatch, typically a key_share naming an acceptable group and optionally a cookie.

The client responds with a second ClientHello. The transcript is not restarted: RFC 8446 defines a synthetic message_hash whose body is the hash of the first ClientHello, and the transcript continues from there. This prevents an attacker from removing the first flight without detection. See [[TLS-Handshake]].

A server may send at most one HelloRetryRequest in a handshake. If it still cannot agree, it must abort with handshake_failure.

---

## 6. Deriving Handshake Keys From ServerHello

As soon as the client has processed ServerHello, both sides can compute the DHE shared secret and run the key schedule up to the handshake traffic secrets.

$$
\text{Handshake Secret} =
\text{HKDF-Extract}(\text{Derive-Secret}(\text{Early Secret}, \text{''derived''}, ''), \text{DHE})
$$

$$
\text{client\_handshake\_traffic\_secret} =
\text{Derive-Secret}(\text{Handshake Secret}, \text{''c hs traffic''},
\text{Hash}(\text{ClientHello} \| \text{ServerHello}))
$$

$$
\text{server\_handshake\_traffic\_secret} =
\text{Derive-Secret}(\text{Handshake Secret}, \text{''s hs traffic''},
\text{Hash}(\text{ClientHello} \| \text{ServerHello}))
$$

The two secrets differ because of their labels. From each, a write key and write IV are derived with labels "key" and "iv". The server uses its handshake key to encrypt EncryptedExtensions onward; the client uses its handshake key for its authentication messages. See [[HKDF-in-TLS]].

Because the transcript includes both random values and both key shares, an attacker who modifies any of them changes the keys. The next encrypted message will fail to decrypt, giving an early failure before the Finished check.

---

## 7. ServerHello in Resumption

In a PSK resumption, ServerHello signals the selected PSK and optionally a fresh key share. There is no Certificate or CertificateVerify message in the handshake, because the PSK already authenticates the server. The server's Finished message is the proof that it knows the selected PSK and derived the same secrets.

If the server declines a PSK and performs a full certificate handshake instead, it simply omits pre_shared_key from ServerHello. The client must be prepared for this, which is why RFC 8446 recommends that resuming clients also send a key_share.

---

## 8. Inspecting ServerHello

```bash
openssl s_client -connect localhost:8443 -tls1_3 -msg 2>&1 | Select-String -Pattern "ServerHello|supported versions|key share"
```

Objective: view the ServerHello fields from a local TLS 1.3 server. Dependencies: OpenSSL 3.x and a local listener with a lab certificate. Expected output includes the negotiated cipher and extension names. The exact formatting depends on the OpenSSL build. Not executed here.

In Wireshark, a TLS 1.3 ServerHello can be recognized by the supported_versions extension. If only the legacy version field is examined, the connection appears to be TLS 1.2. To inspect the downgrade sentinel in an older-version negotiation, use a TLS 1.3-capable server configured to accept TLS 1.2 and a TLS 1.2-only client in an isolated lab.

---

## 9. Common Implementation Errors

- Treating legacy_version as the negotiated version and rejecting TLS 1.3 as unknown.
- Selecting a cipher suite that was not offered.
- Using a key share group the client did not offer, instead of sending HelloRetryRequest.
- Confusing HelloRetryRequest with ServerHello and installing keys too early.
- Forgetting to check the downgrade sentinel when negotiating an older version.
- Including extensions in ServerHello that are only legal in EncryptedExtensions.
- Failing to bind the ServerHello bytes into the transcript hash.

Each error either breaks interoperability or removes a security check. [[TLS-Configuration-and-Testing]] covers tools that can reveal them.

---

## 10. Summary

ServerHello completes parameter negotiation and starts encrypted traffic. Its random contributes freshness and may carry a downgrade sentinel, its key share supplies the server's contribution to the forward-secret exchange, and its supported_versions extension carries the real version. The exact bytes of ServerHello, together with ClientHello, determine the handshake traffic keys and are bound into every later authentication check.

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 8447: IANA Registry Updates for TLS and DTLS](https://www.rfc-editor.org/rfc/rfc8447) — IETF, 2018. Accessed 2026-11-24.
- [RFC 9325: Recommendations for Secure Use of Transport Layer Security and Datagram Transport Layer Security](https://www.rfc-editor.org/rfc/rfc9325) — IETF, 2022. Accessed 2026-11-24.
- [RFC 7507: TLS Fallback Signaling Cipher Suite Value for Preventing Protocol Downgrade Attacks](https://www.rfc-editor.org/rfc/rfc7507) — IETF, 2015. Accessed 2026-11-24.
