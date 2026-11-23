---
title: ClientHello
aliases:
  - Client Hello
  - TLS ClientHello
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

# ClientHello

> [!info]+ Key idea
>
> ClientHello is the first TLS message and the client's complete offer: versions, cipher suites, key shares, signature algorithms, and resumption identities. Almost every security property of the handshake depends on this message, which is why its exact bytes are hashed into every later secret.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. Purpose

The ClientHello tells the server what the client can do and contributes the client's fresh randomness and ephemeral key share. It is sent in cleartext, so everything in it is visible to an observer and mutable by an active attacker. TLS 1.3 accepts this exposure but makes every byte part of the transcript, so later cryptographic checks detect modification.

The message is defined in RFC 8446 section 4.1.2. The general TLS overview in [[TLS]] explains where it fits in the protocol stack; this note explains its fields and cryptographic role.

---

## 2. Message Structure

```text
struct {
    ProtocolVersion legacy_version = 0x0303;
    Random random;
    opaque legacy_session_id<0..32>;
    CipherSuite cipher_suites<2..2^16-2>;
    opaque legacy_compression_methods<1..2^8-1>;
    Extension extensions<8..2^16-1>;
} ClientHello;
```

The fields are described below.

| Field | Size | Meaning |
|---|---|---|
| legacy_version | 2 bytes | Fixed `0x0303`; not used for TLS 1.3 negotiation |
| random | 32 bytes | Fresh client nonce, feeds transcript and key schedule |
| legacy_session_id | 0 to 32 bytes | Compatibility artifact; not the TLS 1.3 session identifier |
| cipher_suites | even-length vector | AEAD and hash pairs the client accepts |
| legacy_compression_methods | 1 byte or more | Contains only null in TLS 1.3 |
| extensions | variable | All negotiation data, including the real version list |

The legacy fields exist to pass through middleboxes that expect TLS 1.2 framing. A TLS 1.3 implementation must not interpret legacy_version or legacy_session_id as security-relevant.

---

## 3. The Client Random

The 32-byte random value has four roles.

- It makes the handshake fresh, so two handshakes between the same peers produce different keys even with the same PSK and static parameters.
- It is included in the transcript hash, which feeds the key schedule and the Finished MAC.
- It contributes to the X25519 or DHE secret indirectly: the secret comes from the key share, but the transcript binding prevents an attacker from mixing shares from different handshakes.
- It is used in 0-RTT anti-replay checks and appears in the client_early_traffic_secret derivation through the ClientHello transcript.

The value must come from a cryptographically secure generator. `secrets.token_bytes(32)` in Python or RAND_bytes in OpenSSL is appropriate. The Python `random` module is not. See [[Nonces-and-Challenges]].

---

## 4. Cipher Suites in TLS 1.3

TLS 1.3 cipher suites contain only an AEAD algorithm and a hash used for the key schedule and Finished HMAC. The five original TLS 1.3 suites are:

| Value | Name | AEAD | Hash |
|---|---|---|---|
| 0x1301 | TLS_AES_128_GCM_SHA256 | AES-128-GCM | SHA-256 |
| 0x1302 | TLS_AES_256_GCM_SHA384 | AES-256-GCM | SHA-384 |
| 0x1303 | TLS_CHACHA20_POLY1305_SHA256 | ChaCha20-Poly1305 | SHA-256 |
| 0x1304 | TLS_AES_128_CCM_SHA256 | AES-128-CCM | SHA-256 |
| 0x1305 | TLS_AES_128_CCM_8_SHA256 | AES-128-CCM-8 | SHA-256 |

The list is deliberately short. Key exchange and authentication are negotiated separately through key_share and signature_algorithms. This separation is one of the main structural differences from TLS 1.2 described in [[TLS-1.2]].

IANA maintains the registry, updated for TLS 1.3 by RFC 8447. An implementation must reject unknown suites rather than substitute a different one. [[Cipher-Suites]] explains selection policy.

---

## 5. Extensions in ClientHello

Extensions are type-length-value records. The important ones in ClientHello are described below.

### 5.1 supported_versions

Contains an ordered list of supported versions, with `0x0304` for TLS 1.3. This is the real version negotiation field. The server selects one value and echoes it in its own supported_versions extension. See [[Protocol-Versioning]].

### 5.2 key_share

Contains one or more KeyShareEntry values: a named group plus an ephemeral public key. A typical client sends X25519 and possibly secp256r1. If the server has no matching group, it sends HelloRetryRequest. See [[Key-Share]].

### 5.3 supported_groups

Lists the groups the client can use for key exchange. It is distinct from key_share: a client may be willing to use a group without pre-generating a share for it.

### 5.4 signature_algorithms

Lists the signature schemes the client can verify in CertificateVerify, such as ecdsa_secp256r1_sha256, rsa_pss_rsae_sha256, rsa_pss_pss_sha256, and ed25519. A separate signature_algorithms_cert extension can restrict algorithms used in certificates. This extension shapes the choice in [[Certificate-Verification]].

### 5.5 psk_key_exchange_modes

States whether the client supports psk_ke (PSK only) or psk_dhe_ke (PSK with ephemeral DHE). RFC 9325 recommends psk_dhe_ke because it preserves forward secrecy.

### 5.6 pre_shared_key

Contains a list of PSK identities and binders. Each binder is a MAC over the ClientHello prefix using a key derived from that PSK. The extension must appear last in ClientHello because its binder covers all preceding bytes, including all other extensions. See [[PSK]].

### 5.7 Other Extensions

- server_name carries the requested hostname and is needed for virtual hosting, but leaks the name in cleartext.
- application_layer_protocol_negotiation lists application protocols such as `h2` or `http/1.1`.
- early_data indicates that the client wishes to send 0-RTT data with an offered PSK.
- cookie carries a value from a previous HelloRetryRequest.
- padding adds bytes to obscure length, though it is not widely used.
- GREASE values are unknown-but-reserved numbers inserted to detect implementations that reject unknown values incorrectly.

[[TLS-Extensions]] describes the extension framework in detail.

---

## 6. The PSK Binder

If the client offers a PSK, the pre_shared_key extension includes a binder for each identity. The binder key is derived from the early secret:

$$
\text{binder\_key} =
\text{Derive-Secret}(\text{Early Secret}, \text{''res binder''}, '')
$$

For PSKs established out of band the label is "ext binder". The binder itself is:

$$
\text{binder} = \text{HMAC}(\text{binder\_key},
\text{Transcript-Hash}(\text{ClientHello prefix}))
$$

The ClientHello prefix ends immediately before the binder list, so it includes the PSK identities but not the binders. This self-referential structure is why pre_shared_key must be the final extension. A server that knows the PSK recomputes the binder over the received prefix and compares it in constant time.

The binder authenticates the client's knowledge of the PSK but does not provide forward secrecy. An observer can test guessed PSKs against the binder offline, so PSKs must have high entropy. See [[PSK]] and [[Timing-Safe-Comparison]].

---

## 7. ClientHello and the Early Secret

Even before the server replies, the client can derive early-secret values if it is using a PSK or in a pure certificate handshake with a zero PSK.

$$
\text{Early Secret} = \text{HKDF-Extract}(0, \text{PSK or zeros})
$$

$$
\text{client\_early\_traffic\_secret} =
\text{Derive-Secret}(\text{Early Secret}, \text{''c e traffic''}, \text{ClientHello})
$$

This is the key used to encrypt 0-RTT early data. Its dependence only on the ClientHello and the PSK is exactly why early data is vulnerable to replay. See [[HKDF-in-TLS]] and [[Replay-Protection]].

---

## 8. A Byte-Level Walkthrough

Consider a minimal conceptual ClientHello. The actual byte values below are illustrative, not a real handshake.

```text
01 00 00 a6                         handshake type 1, length 166
03 03                               legacy_version TLS 1.2
<32 bytes>                          random
00                                  legacy_session_id length zero
00 06 13 01 13 02 13 03             three TLS 1.3 cipher suites
01 00                               one compression method, null
00 9a                               extensions length
00 2b 00 03 02 03 04                supported_versions: TLS 1.3
00 33 00 26 ...                     key_share: X25519 share
00 0d 00 04 02 03 04                signature_algorithms, abbreviated
```

Objective: show how fields are length-delimited so the parser knows where each ends. The handshake header length covers the whole body. Each extension has a two-byte type and two-byte length. Real ClientHellos are larger and include more extensions. The values shown are illustrative and were not generated from a running client.

A parser must check every declared length against the remaining bytes before reading. RFC 8446 requires that extensions not be duplicated and that known extensions appear only in the permitted messages.

---

## 9. Parsing With Python

The following educational snippet extracts the cipher suites from a ClientHello body. It is not a full TLS parser.

```python
import struct


def parse_client_hello(body: bytes) -> dict:
    if len(body) < 2 + 32 + 1:
        raise ValueError("truncated fixed fields")
    legacy_version, random = struct.unpack_from(">H32s", body, 0)
    pos = 34
    sid_len = body[pos]
    pos += 1
    if pos + sid_len > len(body):
        raise ValueError("bad session id length")
    session_id = body[pos:pos + sid_len]
    pos += sid_len
    suites_len = struct.unpack_from(">H", body, pos)[0]
    pos += 2
    if suites_len % 2 or pos + suites_len > len(body):
        raise ValueError("bad cipher suites length")
    suites = struct.unpack_from(">" + "H" * (suites_len // 2), body, pos)
    return {
        "legacy_version": hex(legacy_version),
        "random": random.hex(),
        "session_id": session_id.hex(),
        "cipher_suites": [hex(s) for s in suites],
    }
```

Objective: demonstrate boundary checks while reading attacker-controlled bytes. Dependencies: Python 3.11 standard library. The function rejects truncated fields, odd suite lengths, and over-long vectors. It stops before extensions; a full parser would loop over type-length-value records. Illustrative code, not executed here. Use a maintained library for real TLS; a hand-written parser is a security risk.

---

## 10. Privacy and Fingerprinting

ClientHello is the only substantial cleartext handshake message in TLS 1.3. Its combination of cipher suites and extensions forms a fingerprint that can identify an implementation or operating system. SNI reveals the requested hostname in ordinary deployments.

Encrypted client hello is being standardized to hide these fields, but it is an evolving area and should be tracked via current IETF documents rather than assumed. Operators should not assume that TLS 1.3 hides the destination hostname today. See [[TLS-Extensions]] for the extension framework and [[Common-TLS-Attacks]] for cross-protocol concerns such as ALPACA.

---

## 11. Summary

ClientHello is a compact but security-critical message. Its random provides freshness, its cipher suites and extensions define the negotiation, its key_share starts the forward-secret exchange, and its optional binder authenticates a PSK offer. Because the whole message is hashed into the transcript, an attacker cannot alter any field without being detected by Finished. Careful length validation and explicit extension rules are essential in implementations.

---

## 12. Frequently Asked Questions

Why is legacy_version fixed at 0x0303? Middleboxes written for TLS 1.2 reject unknown version fields. Real version negotiation happens in supported_versions. See [[Protocol-Versioning]].

Why does the client not send shares for every group? It would waste bandwidth and reveal capabilities. X25519 and one fallback are typical.

What is the binder covering? All ClientHello bytes up to but not including the binder list. That is why pre_shared_key must be the last extension.

Can an attacker remove an extension without detection? No. The whole message is hashed into the transcript, and Finished fails if bytes differ.

Why is SNI a privacy problem? It reveals the requested hostname in cleartext. Encrypted client hello is an evolving solution.

What is GREASE doing in a ClientHello? It inserts reserved unknown values so servers that mishandle unknowns are detected early.

Is the random value predictable? It must come from a CSPRNG. A predictable random weakens freshness and key separation.

---

## 13. Review Questions

1. List five TLS 1.3 ClientHello extensions. supported_versions, key_share, supported_groups, signature_algorithms, and pre_shared_key.

2. What is the legacy_session_id in TLS 1.3? A compatibility artifact with no security role.

3. How large is ClientHello.random? 32 bytes.

4. Which extension carries PSK binders? pre_shared_key.

5. What does the transcript hash cover? The exact handshake message bytes including type and length headers.

---

## 14. Security Analysis

ClientHello is entirely attacker-visible and attacker-modifiable, yet it carries the offers that determine security. TLS 1.3 does not try to hide it; instead it hashes every byte into the transcript and confirms the hash with Finished. This is a clean illustration of the principle that authentication can protect integrity without confidentiality.

The parser is the main risk. Length fields, extension ordering, duplicate extensions, and unknown values must be handled exactly. A parser that accepts conflicting duplicates gives an attacker a way to make two implementations see different offers. [[Protocol-Messages]] covers the general rules.

Fingerprinting is an unavoidable privacy leak. The set and order of extensions identify an implementation. Encrypted client hello aims to reduce it but is not a settled deployment default.

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 8447: IANA Registry Updates for TLS and DTLS](https://www.rfc-editor.org/rfc/rfc8447) — IETF, 2018. Accessed 2026-11-24.
- [RFC 9325: Recommendations for Secure Use of Transport Layer Security and Datagram Transport Layer Security](https://www.rfc-editor.org/rfc/rfc9325) — IETF, 2022. Accessed 2026-11-24.
- [RFC 8701: GREASE (Generate Random Extensions And Sustain Extensibility)](https://www.rfc-editor.org/rfc/rfc8701) — IETF, 2020. Accessed 2026-11-24.
- [NIST SP 800-52 Rev. 2: Guidelines for the Selection, Configuration, and Use of Transport Layer Security Implementations](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-52r2.pdf) — NIST, 2019. Accessed 2026-11-24.
