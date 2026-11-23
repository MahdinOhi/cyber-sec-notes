---
title: Finished Messages
aliases:
  - Finished Message
  - verify_data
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

# Finished Messages

> [!info]+ Key idea
>
> The Finished messages are MACs over the entire handshake transcript. They confirm that both peers derived the same traffic secrets, that no handshake message was altered, and in PSK mode they provide authentication by proving knowledge of the shared secret.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. Purpose

Authentication in TLS 1.3 has two layers. CertificateVerify proves possession of a private key, and Finished proves that the resulting key agreement succeeded over an untampered transcript. If a signature authenticates an identity, the Finished message binds that identity to the specific session keys.

Finished is also the key confirmation step described in [[Protocol-Design-Principles]]. Without it, each side could compute a different secret and only discover the problem when application data failed to decrypt, with no clear indication of why.

---

## 2. Computation

For the sender with base key $B$:

$$
\text{finished\_key} = \text{HKDF-Expand-Label}(B, \text{''finished''}, '', \text{Hash.length})
$$

$$
\text{verify\_data} = \text{HMAC}(\text{finished\_key}, \text{Transcript-Hash})
$$

The base keys are:

- server Finished: server_handshake_traffic_secret;
- client Finished: client_handshake_traffic_secret.

The transcript contents differ:

| Side | Transcript covers |
|---|---|
| Server | ClientHello through CertificateVerify, or through EncryptedExtensions in PSK mode |
| Client | Server's transcript plus the server Finished and any client Certificate and CertificateVerify |

The HMAC output length equals the hash output length: 32 bytes for SHA-256 suites and 48 bytes for SHA-384 suites. This is longer than the 12-byte verify_data of TLS 1.2.

The Finished message is itself encrypted with the sender's handshake traffic key, so an attacker cannot read or modify it. A receiver first decrypts the record, then recomputes the expected verify_data from its own transcript and secrets, and compares the values in constant time.

---

## 3. What Finished Proves

A successful Finished check establishes three things.

- Key agreement: the sender used the same (EC)DHE and PSK inputs, so the derived secrets match.
- Transcript integrity: every handshake message seen by the sender matches the receiver's copy byte for byte.
- Role binding: the base key is direction-specific, so a message from the client cannot be replayed as the server's Finished.

Because the transcript includes the supported_versions extension, key shares, cipher suites, certificate, and CertificateVerify signature, any manipulation of those values changes the Finished MAC. This is the general transcript-binding defense described in [[Protocol-Messages]].

In PSK-only handshakes there is no CertificateVerify, so Finished also carries the authentication burden. A server that can produce a valid Finished must know the selected PSK. See [[PSK]].

---

## 4. The Complete Authentication Sequence

```mermaid
sequenceDiagram
    participant C as "Client"
    participant S as "Server"
    Note over S: "Derive server handshake traffic secret"
    S->>C: "CertificateVerify signature over transcript"
    S->>C: "Finished with server finished_key"
    Note over C: "Validate chain verify signature recompute server Finished"
    Note over C: "Derive application traffic secrets from master_secret"
    C->>S: "Finished with client finished_key"
    Note over S: "Recompute client Finished and install application keys"
```

The ordering matters. The server sends its Finished before the client sends its own. The client therefore verifies the server before committing its final authentication value. After verifying the server Finished, the client derives application traffic secrets and can send application data with its Finished flight.

RFC 8446 notes that a server may send application data after its Finished but before receiving the client's Finished. If client authentication is in use, that data is sent to a peer whose identity has not yet been confirmed. Applications that need mutual authentication should wait.

---

## 5. Relationship to the Key Schedule

Finished uses the handshake traffic secrets, not the master secret. This is deliberate. The handshake traffic secrets are available immediately after ServerHello, so the server can authenticate before application secrets are derived.

The master secret is derived after the handshake secret, using HKDF-Extract with a zero input and a salt derived from the handshake secret. Application traffic secrets then use transcript hashes through the server Finished. The client Finished appears only in the resumption master secret derivation, which is why the resumption master secret uses a transcript through the client Finished. See [[HKDF-in-TLS]] for the full diagram.

---

## 6. Failure Handling

A mismatched verify_data must produce a fatal decrypt_error alert and immediate connection closure. The implementation should not reveal which comparison failed. Constant-time comparison prevents timing leaks; Python's `hmac.compare_digest` or OpenSSL's CRYPTO_memcmp are suitable. See [[Timing-Safe-Comparison]].

Common causes of legitimate mismatch are:

- building the transcript without message type and length headers;
- including the Finished message itself in the transcript prematurely;
- forgetting the synthetic message_hash after HelloRetryRequest;
- using the wrong direction's traffic secret;
- mismatched hash algorithms between cipher suite and key schedule.

These are implementation bugs, not attacks, but they have the same observable result. Debugging usually requires key logging and a tool that can reconstruct the transcript.

---

## 7. Comparison With TLS 1.2

| Property | TLS 1.2 | TLS 1.3 |
|---|---|---|
| Construction | PRF over handshake hash | HMAC with labelled finished_key |
| Length | 12 bytes | Hash length, 32 or 48 bytes |
| Base secret | master_secret | Direction-specific handshake traffic secret |
| Encryption | Protected with negotiated keys | Protected with handshake traffic keys |
| Context | Handshake messages excluding Finished | Full transcript including prior Finished where applicable |

TLS 1.2's verify_data is short but still adequate for key confirmation because it is computed from the master secret. TLS 1.3's larger value and labelled key reflect the general shift toward explicit key separation.

---

## 8. Security Analysis

Finished prevents an active attacker from completing a handshake after modifying any earlier message. Suppose an attacker changes the cipher suite in ClientHello to a weaker suite. The server's transcript hash changes, so its Finished MAC is computed over different bytes. The client recomputes with its own transcript and detects the mismatch.

Suppose an attacker tries to reflect the server's Finished back to the server. The server's Finished is keyed with server_handshake_traffic_secret, while the server expects a client Finished keyed with client_handshake_traffic_secret. The MAC cannot match. This directional separation is the defense described in [[Protocol-Participants]].

The security rests on the PRF properties of HMAC and on the collision resistance of the transcript hash, both covered in [[HMAC]] and [[SHA-2]]. RFC 8446 Appendix E discusses these assumptions.

---

## 9. Summary

Finished is the final cryptographic check of the TLS 1.3 handshake. It is an HMAC over the transcript using a labelled key derived from the direction-specific handshake traffic secret. It provides key confirmation, transcript integrity, role binding, and in PSK mode server authentication. Failure is fatal and must be handled uniformly.

---

## 9. Worked Example: Detecting a Modified Extension

Suppose an attacker changes the ALPN value in EncryptedExtensions from `h2` to `http/1.1`. In TLS 1.2 this message was cleartext and could be altered. In TLS 1.3 it is protected with server handshake traffic keys, so the record AEAD tag fails immediately. But imagine the attacker could somehow alter it without breaking the record tag.

The client's transcript hash through the server Finished would now differ from the server's. The server computed its Finished over its own transcript; the client recomputes verify_data using its transcript and the server's finished_key. The values differ, and the client aborts.

Now consider a negotiation change in ClientHello that an attacker makes before the server sees it. The server's transcript includes the changed bytes, and so does the client's, because the client sent the original but the server received the changed version — the client's own transcript is the original. Again the Finished values differ.

This illustrates why Finished is the general integrity backstop for the entire handshake. Every security-relevant value must be in the transcript; anything left out can be changed for free. [[Protocol-Messages]] lists which bytes are included.

---

## 10. Frequently Asked Questions

Is Finished a signature? No. It is a MAC keyed with secret material derived from the handshake. Both parties share that material by the time Finished is sent, so a MAC is sufficient and faster.

Why does the client's Finished cover the server's Finished? So the client can confirm that the server's authentication message was received correctly. Without this, the server could not know whether its Finished arrived intact.

How long is verify_data? It equals the hash output length: 32 bytes with SHA-256 and 48 with SHA-384. TLS 1.2 used 12 bytes.

What is the base key for Finished? The sender's handshake traffic secret, not the master secret. Finished is available before application keys are derived.

Does Finished authenticate the peer's identity? Indirectly. It proves possession of the handshake secrets, which in certificate mode are bound to the identity by CertificateVerify.

What happens if verification fails? A fatal decrypt_error alert and immediate closure. There is no retry.

Can Finished be replayed from another connection? No, because the transcript and secrets are connection-specific. Directional keys also prevent reflecting the server's Finished back to the server.

---

## 11. Review Questions

1. Write the finished_key derivation. HKDF-Expand-Label(base_key, "finished", empty, Hash.length).

2. Write verify_data. HMAC(finished_key, Transcript-Hash(Handshake Context)).

3. Which secret is the base for the server Finished? server_handshake_traffic_secret.

4. What three properties does Finished provide? Key confirmation, transcript integrity, and role binding.

5. How does TLS 1.3 Finished differ from TLS 1.2? Longer MAC, direction-specific base key, and construction with HKDF.

---

## 12. Security Analysis

Finished relies on the pseudorandomness of HMAC and the collision resistance of the transcript hash. RFC 9846 Appendix F summarizes the assumptions. An attacker who cannot forge HMAC values cannot produce a valid Finished without the traffic secret.

The most common implementation failures are transcript construction errors: omitting message headers, including the Finished itself too early, or mishandling the synthetic message_hash after HelloRetryRequest. Each yields a correct MAC over the wrong bytes and a confusing interoperability failure. Constant-time comparison is required to avoid leaking the expected value through timing; see [[Timing-Safe-Comparison]].

Because Finished is encrypted with handshake keys, an attacker cannot read it and adapt. The MAC is also bound to the role through the base key, which is the directional defense described in [[Protocol-Participants]].

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 5869: HMAC-based Extract-and-Expand Key Derivation Function (HKDF)](https://www.rfc-editor.org/rfc/rfc5869) — IETF, 2010. Accessed 2026-11-24.
- [FIPS 198-1: The Keyed-Hash Message Authentication Code (HMAC)](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.198-1.pdf) — NIST, 2008. Accessed 2026-11-24.
- [RFC 5246: The Transport Layer Security (TLS) Protocol Version 1.2](https://www.rfc-editor.org/rfc/rfc5246) — IETF, 2008. Accessed 2026-11-24.
- [RFC 9325: Recommendations for Secure Use of Transport Layer Security and Datagram Transport Layer Security](https://www.rfc-editor.org/rfc/rfc9325) — IETF, 2022. Accessed 2026-11-24.
